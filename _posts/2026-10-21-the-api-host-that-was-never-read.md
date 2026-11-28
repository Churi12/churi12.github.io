---
image: /assets/og/2026-10-21-the-api-host-that-was-never-read.jpg
diff_image: /assets/img/2026-10-21-the-api-host-that-was-never-read.webp
pr_repo: external-secrets/external-secrets
pr_number: 7160
pr_outcome: "open since 2026-10-21 · waiting on review"
layout: post
title: "The API host that was never read"
date: 2026-10-21
author: Miguel Santos
tags: [external-secrets]
---

External Secrets Operator has a provider for Onboardbase, a secrets manager you can use as a service or run yourself. The `SecretStore` spec has a field for the second case:

```yaml
spec:
  provider:
    onboardbase:
      apiHost: https://onboardbase.internal.example.com/api/v1/
      project: my-project
      environment: production
```

The API docs describe `apiHost` as the host "for selfhosted installation". A user reported that it did nothing. Every request went to the public API, wherever `apiHost` pointed.

## Where the value stopped

The field was there in the CRD, it had a default, and the provider loaded it into its config. It just never got further. The client constructor took two arguments and set its own base URL:

```go
func NewOnboardbaseClient(onboardbaseAPIKey, onboardbasePasscode string) (*OnboardbaseClient, error) {
	...
	if err := client.SetBaseURL("https://public.onboardbase.com/api/v1/"); err != nil {
		return nil, &APIError{Err: err, Message: "setting base URL failed"}
	}
```

It had been like that since the provider was added. Nobody noticed because the default value of `apiHost` is the same public URL. Everyone who did not set it got the right behaviour by accident, and the people who did set it were exactly the ones it failed.

## The fix

The constructor takes `apiHost`, the provider passes `store.APIHost` from its only call site, and an empty value falls back to the public API, the same default the CRD sets:

```go
if apiHost == "" {
	apiHost = DefaultAPIHost
}
if err := client.SetBaseURL(apiHost); err != nil {
	return nil, &APIError{Err: err, Message: "setting base URL failed"}
}
```

The test points `apiHost` at an `httptest` TLS server and checks that `Authenticate` reaches it on the right path. With the hard-coded URL put back, the request goes to the public API and the test fails. That is what I wanted from it: it fails for the bug in the issue, not just for some bug.

## Two review rounds about the key

The Onboardbase API key goes in a request header called `api_key`. Before the fix, the client only ever talked to one https URL, so the key had only one place to go. Once the URL comes from the user, that is no longer true, and both review rounds were about where the key can end up.

The first came from CodeRabbit: an `apiHost` with `http://` would send the key in cleartext. Other providers in the repo already handle this for their URLs (passbolt and senhasegura reject anything that is not https), so I did the same:

```go
// the API key is sent in a header, so never send it over cleartext
if client.baseURL.Scheme != "https" {
	return nil, &APIError{Message: fmt.Sprintf("apiHost must use https, got %q", apiHost)}
}
```

The second one was less obvious. The https check only covers the first request. Go's `http.Client` follows redirects by default, and when it does, it copies the request headers to the new request. It strips a few sensitive ones, `Authorization` and `Cookie`, when the redirect goes to a different domain. A custom header like `api_key` is not on that list. So a server at `apiHost` that answers with a redirect to another host, or to plain http, gets the key sent there as well.

I wanted to see that happen before fixing it, so the test uses two TLS servers. The first one redirects to the second, and the second records any `api_key` it receives. Without a redirect policy it fails like this:

```
api_key "secret-key" reached the redirect target on another host
```

The fix is a `CheckRedirect` that only follows redirects that stay on https and on the same host:

```go
func sameHostHTTPSRedirect(req *http.Request, via []*http.Request) error {
	if len(via) >= 10 {
		return errors.New("stopped after 10 redirects")
	}
	if req.URL.Scheme != "https" || req.URL.Host != via[0].URL.Host {
		return fmt.Errorf("refusing redirect to %s, only same host https redirects are followed", req.URL.Redacted())
	}
	return nil
}
```

The ten redirect limit is the one Go uses by default. Setting your own `CheckRedirect` replaces the default policy, so if you leave it out you lose the limit.

## What I took from it

A small bug fix can change what the code trusts. Hard-coding the URL was a bug, but it also meant the key could only ever go to one host. Making that host configurable fixed the issue and widened where the key could go, first through `http://` and then through a redirect. Neither of those is in the issue, and neither shows up in a diff that is only about which URL is used. When a fix moves a value from a constant to user input, it is worth listing what that constant was quietly guaranteeing.

The change is in [external-secrets/external-secrets#7160](https://github.com/external-secrets/external-secrets/pull/7160).
