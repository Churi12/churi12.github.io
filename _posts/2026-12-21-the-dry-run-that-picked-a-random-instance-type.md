---
image: /assets/og/2026-12-21-the-dry-run-that-picked-a-random-instance-type.jpg
diff_image: /assets/img/2026-12-21-the-dry-run-that-picked-a-random-instance-type.webp
pr_repo: aws/karpenter-provider-aws
pr_number: 10084
pr_outcome: "closed by me 2026-12-24 · carried into #10109"
layout: post
title: "The dry-run that picked a random instance type"
date: 2026-12-21
author: Miguel Santos
tags: [karpenter]
---

Karpenter checks an EC2NodeClass before it lets any NodePool use it. Part of that check is a `RunInstances` dry-run: it asks EC2 whether it would be allowed to launch an instance, without launching one. If the dry-run fails with an authorization error, the NodeClass goes not ready, and every NodePool on it stops provisioning.

In a sandbox account we have an SCP that denies large instance sizes, 8xlarge and up. The NodePools on our default NodeClass allow up to 32 vCPU, so 8xlarge types are in their list, but in practice Karpenter launches the cheapest type that fits, and those are small. One morning the NodeClass went not ready. Every NodePool on it logged `ignoring nodepool, not ready`, consolidation kept evicting pods, and the new pods sat Pending. The error was an `UnauthorizedOperation` on `ec2:RunInstances` for a `c8i.8xlarge`.

Nothing was trying to launch a `c8i.8xlarge`. The validation was.

## Which type gets dry-run

The validation builds the list of instance types that are compatible with the NodeClass and its NodePools, and dry-runs only the first one:

```go
// pass 1 instance type in EnsureAll to only create 1 launch template
launchTemplates, err := v.launchTemplateProvider.EnsureAll(ctx, nodeClass, nodeClaim, instanceTypes[:1], ...)
```

That list comes from the instance type provider, which builds it like this:

```go
for name := range p.instanceTypesInfo {
```

`instanceTypesInfo` is a Go map. Go randomizes map iteration order on purpose, so "the first compatible type" is a different type on each run. Most runs it was something small and the SCP allowed it. Some runs it was an 8xlarge, and the whole NodeClass failed.

It also did not fix itself quickly. The validation result is cached for 30 minutes (`ValidationTTL`), so one unlucky pick kept the NodeClass down for that long.

## The fix

The workaround on our side was easy: exclude the big sizes in the NodePool requirements. But the real problem is that validation was testing a type that a launch would never use. When Karpenter launches, it orders the candidates by price. Core already has a helper for that, `OrderByPrice`, so the validation now uses it too:

```go
// The dry-run uses the first instance type, so pick the cheapest on-demand one, like a real launch would.
return cloudprovider.InstanceTypes(getAMICompatibleInstanceTypes(compatibleInstanceTypes, nodeClass)).OrderByPrice(
	scheduling.NewRequirements(scheduling.NewRequirement(karpv1.CapacityTypeLabelKey, corev1.NodeSelectorOpIn, karpv1.CapacityTypeOnDemand)),
), nil
```

The dry-run is on-demand, so the order uses on-demand prices. Now the type it tests is stable between runs, and it is the type a real launch would try first.

## A test that passed when it should not

My first test used `m5.8xlarge` and `t3.large` in a NodePool and expected the dry-run to use `t3.large`. It passed on the old code. The fake environment in the tests does not know `m5.8xlarge`, so the only compatible type was `t3.large`, and there was nothing to choose between.

I switched to `m5.xlarge` and `t3.large`, two types the fake does know, with `t3.large` the cheaper one. Because the old order is random, a single run proves nothing. I ran the test 8 times on each version. The old code failed 6 of 8 runs. The new code passed 8 of 8.

The tests in this repo need envtest, a local API server, so that took a moment to set up too: `setup-envtest use 1.34.x` and `KUBEBUILDER_ASSETS` pointing at the result.

## What I took from it

A check is only useful if it tests what will actually happen. This one tested a random type out of a list, and because the result took down every NodePool on the NodeClass, a random pick became an outage.

And when a bug depends on Go map order, run the test more than once against the old code. One green run on the broken version tells you nothing.

The issue is [aws/karpenter-provider-aws#10085](https://github.com/aws/karpenter-provider-aws/issues/10085) and the change is in [aws/karpenter-provider-aws#10084](https://github.com/aws/karpenter-provider-aws/pull/10084).

Postscript, 2026-12-24: the maintainers wanted a more general fix, so I closed #10084 and carried the cheapest type change into [#10109](https://github.com/aws/karpenter-provider-aws/pull/10109). The follow up is in [the denied size that stopped every NodePool](/2026/12/the-denied-size-that-stopped-every-nodepool/).
