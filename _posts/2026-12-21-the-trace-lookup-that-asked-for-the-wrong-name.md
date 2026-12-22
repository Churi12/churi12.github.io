---
image: /assets/og/2026-12-21-the-trace-lookup-that-asked-for-the-wrong-name.jpg
diff_image: /assets/img/2026-12-21-the-trace-lookup-that-asked-for-the-wrong-name.webp
pr_repo: kiali/kiali
pr_number: 10741
pr_outcome: "merged in 1 day · approved by josunect"
layout: post
title: "The trace lookup that asked for the wrong name"
date: 2026-12-21
author: Miguel Santos
tags: [kiali]
pr_status: merged
---

In Istio ambient mode, L7 traffic goes through a waypoint proxy, and the waypoint is what writes the spans. Since Istio 1.31.5 and 1.32.1 those spans are stored under the hostname of the Service the request went to, something like `myapp-stable.demo.svc.cluster.local`. Kiali has a Traces tab on the Service page that is supposed to show them.

[kiali/kiali#10738](https://github.com/kiali/kiali/issues/10738) said that tab was empty when the Service is not named after its app label. The common case is Argo Rollouts. A canary Rollout needs two Services, `myapp-stable` and `myapp-canary`, both selecting the pods by `app: myapp`. No Service is called `myapp`, and nothing shows up.

## Where the name comes from

The lookup is built in `GetServiceTracingName` in `business/services.go`. Before it gets to the waypoint part, it reads the app label out of the Service selector:

```go
appLabelName, found := in.conf.GetAppLabelName(svc.Selectors)
...
app := svc.Selectors[appLabelName]
```

and then, for a Service behind a waypoint:

```go
lookupName = fmt.Sprintf("%s.%s.%s", app, namespace, identityDomain)
```

So the Service page for `myapp-stable` asks the tracing backend for `myapp.demo.svc.cluster.local`. That name has no spans. The spans are under `myapp-stable`. For a Service with no app label at all, `app` is empty and the lookup becomes `.demo.svc.cluster.local`.

That made sense before. The older waypoint spans used the app name, so building the lookup from the app label matched. When Istio switched to the Service hostname, this line was left behind.

## The fix

On the Service page we already have the Service, so the lookup can use its name:

```go
// Waypoint spans carry the hostname of the Service that received the request,
// which is not always named after the app label.
lookupName = fmt.Sprintf("%s.%s.%s", svc.Name, namespace, identityDomain)
```

Same change for the variant without the namespace. For a Service named after its app label, nothing changes, the two strings are the same.

I left the workload and app pages out. A workload can sit behind several Services, `stable` and `canary` both select the same pods, so there is no single right name to query there. That needs a decision from the maintainers, and I said so in the PR instead of guessing.

## Testing it

The test builds a fake cluster with a waypoint and two Services that use it. One is `ratings-stable`, selecting `app: ratings`. The other is `ratings-api`, selecting on a label that is not the app label at all. On master the lookups come out as `ratings.bookinfo.svc.cluster.local` and `.bookinfo.svc.cluster.local`. With the fix they are `ratings-stable.bookinfo.svc.cluster.local` and `ratings-api.bookinfo.svc.cluster.local`.

I only tested it with unit tests, not on a live mesh, and I wrote that in the PR. A day later another contributor ran master on a kind cluster with Istio 1.32.1 ambient and Jaeger, a `myapp-stable` and a `myapp-canary` Service, and traffic to the stable one. Jaeger had 20 traces under `myapp-stable.demo.svc.cluster.local` and none under `myapp.demo.svc.cluster.local`, and the Kiali Service pages for both looked up the `myapp` name and found nothing. That matches what the test says.

They also found something I did not know. The spans only get the Service hostname when tracing is set up through a `Telemetry` resource. With only `meshConfig.defaultConfig.tracing.zipkin` they land under `waypoint.demo`.

## What I took from it

When an upstream project changes what it writes, the code that reads it does not always follow. Istio changed the span name in a patch release, and the reader in another project kept building the old one. The fix was one argument, but it only showed up for people whose Service names and app labels did not match.

The issue is [kiali/kiali#10738](https://github.com/kiali/kiali/issues/10738) and the change is in [kiali/kiali#10741](https://github.com/kiali/kiali/pull/10741), now merged.
