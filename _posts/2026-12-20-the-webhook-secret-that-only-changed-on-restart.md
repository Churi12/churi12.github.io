---
image: /assets/og/2026-12-20-the-webhook-secret-that-only-changed-on-restart.jpg
diff_image: /assets/img/2026-12-20-the-webhook-secret-that-only-changed-on-restart.webp
pr_repo: argoproj/argo-cd
pr_number: 31859
pr_outcome: "open since 2026-12-20 · waiting on triage of #31858"
layout: post
title: "The webhook secret that only changed on restart"
date: 2026-12-20
author: Miguel Santos
tags: [argo-cd]
---

Argo CD has two webhook endpoints. The API server takes push events and refreshes Applications. The ApplicationSet controller takes the same events and refreshes ApplicationSets. Both check the event against a shared secret from `argocd-secret`, for GitLab that is `webhook.gitlab.secret`.

At work I added that secret to an install that already had webhooks. The Application side started working on its own. The ApplicationSet side kept answering:

```
400 Webhook processing failed: X-Gitlab-Token validation failed
```

until I restarted the ApplicationSet controller. Then it worked. I wrote it down as "restart the appset controller after a secret change" and moved on. A few weeks later I went back to see why.

## Two readers, one secret

The API server has a `watchSettings` loop in `server/server.go`. It subscribes to settings updates, remembers every webhook secret, and when one changes it logs `gitlab secret modified. restarting` and restarts itself. That is why the Application webhook never needed a hand.

The ApplicationSet controller builds its webhook handler once:

```go
argocdSettings, err := argocdSettingsMgr.GetSettings()
...
webhookHandler := &WebhookHandler{
	parsers: webhook.NewParsers(argocdSettings, appSetParserOptions()),
	...
}
```

The parsers hold the secret. Nothing ever builds them again. The docs even said so: "restart the ApplicationSet pod for the changes to take effect".

## Worse than a restart

Before opening an issue I reproduced it on a throwaway k3d cluster with a stock v3.5.0 install, port-forwards to both webhooks, and a fake GitLab push event sent with curl. Start with `s3cret`, then rotate it to `n3w`:

| Token | ApplicationSet controller | API server |
|---|---|---|
| `n3w` (new) | 400 | 200 |
| `s3cret` (old) | 200 | 400 |

The new secret being rejected was what I had seen. The second row was new to me. After a rotation the ApplicationSet webhook keeps accepting the old secret, the one you rotated away from, until someone restarts it. A restart note in the docs hides that part.

## The fix

The handler now subscribes to the same settings updates the API server uses and rebuilds its parsers when they change. It subscribes before the first `GetSettings()`, so a change that lands in between is still seen. The parsers are swapped under a lock, and `Handler` reads them under the same lock.

```go
case <-updateCh:
	// Notifications are sent from separate goroutines and can arrive out of
	// order, so read the current settings instead of trusting the snapshot.
	newSettings, err := argocdSettingsMgr.GetSettings()
	if err != nil {
		log.Warnf("Failed to reload webhook secrets, keeping the previous ones: %v", err)
		continue
	}
	parsers := webhook.NewParsers(newSettings, appSetParserOptions())
	h.parsersMu.Lock()
	h.parsers = parsers
	h.parsersMu.Unlock()
```

The comment in that block is there because my first version was wrong. Each notification carries a settings snapshot, and I used it. Copilot pointed out on the PR that `notifySubscribers` sends every update from its own goroutine, so two updates can arrive in either order. A late snapshot from before the rotation would put the old secret back. Now the notification is only a signal, and the handler reads the current settings itself.

## A test that would not fail

The test starts the handler with `old-secret`, updates `argocd-secret` to `new-secret` through a fake clientset, and waits for the new secret to work. With the fix in, it still failed. The settings manager only notifies when the `resourceVersion` of the Secret changes, and the fake clientset does not bump it on `Update`. A real API server always does. One line, `secret.ResourceVersion = "2"`, and the test passed.

That made me run it again against the old code, because a test that failed for the wrong reason before could just as well be passing for the wrong reason now. Against the code before the fix it fails the way the cluster did: the new secret never works, and the old one still gets 200. For the ordering bug the test feeds the handler a stale snapshot after the rotation, over an unbuffered channel so the second send only returns once the first has been handled. It fails on my first version and passes on the current one.

On the k3d cluster, with the ApplicationSet controller binary swapped for a build of the branch, the same rotation with no restart gives 200 for `n3w` and 400 for `s3cret`.

## What I took from it

A restart line in the docs looks like an instruction, but it is often a bug that someone wrote down. This one had been in the docs since 2022, and the restart was hiding the fact that the old secret stayed valid.

The other lesson is about tests built on fakes. The fake clientset skipped a step the real API server always does, and the code I was testing depended on that step. Running the test against the old code is what told me whether it was testing the bug or the fake.

The issue is [argoproj/argo-cd#31858](https://github.com/argoproj/argo-cd/issues/31858) and the change is in [argoproj/argo-cd#31859](https://github.com/argoproj/argo-cd/pull/31859).
