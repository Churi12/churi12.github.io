---
image: /assets/og/2026-12-24-the-denied-size-that-stopped-every-nodepool.jpg
diff_image: /assets/img/2026-12-24-the-denied-size-that-stopped-every-nodepool.webp
pr_repo: aws/karpenter-provider-aws
pr_number: 10109
pr_outcome: "open since 2026-12-24 · fixes #10108"
layout: post
title: "The denied size that stopped every NodePool"
date: 2026-12-24
author: Miguel Santos
tags: [karpenter]
---

This is the second part of [the dry-run that picked a random instance type](/2026/12/the-dry-run-that-picked-a-random-instance-type/). There I made the EC2NodeClass validation dry run the cheapest instance type instead of a random one, so an SCP that denies large sizes would stop failing it by luck.

The maintainer answer on the issue was fair. Validation is working as expected: if a policy denies something the NodePools allow, Karpenter should say so. What they did not like was that one denied type takes down the whole NodeClass. Their idea was to split validation into hard failures, which stop the NodeClass, and soft ones, which only warn. They accepted the issue "until we have mega issue". So I wrote that issue, with the cases I could find, and then a PR for the first and most common one.

## What the dry run actually tells you

The `ec2:RunInstances` dry run sends one request with one instance type, one AMI, one subnet and one launch template. If any part of it is denied, you get `UnauthorizedOperation`. The error does not say which part. The message is encoded, and decoding it needs `sts:DecodeAuthorizationMessage`, which the Karpenter role normally does not have.

So when the dry run fails, Karpenter cannot tell "this role cannot launch anything" from "this role cannot launch this one size". Today both mean the same thing: `ValidationSucceeded` goes `False`, every NodePool on the NodeClass stops, and the result sits in a cache for 25 to 35 minutes.

## What CloudTrail showed

Before writing code I wanted to know if the case was real outside my own head, so I went through CloudTrail in our sandbox account for the day the NodeClass went down. Over about a day there were 9 validation runs that dry ran an 8xlarge type, 7 different ones from c families, and all of them got `UnauthorizedOperation` from `RunInstances`. The `CreateFleet` dry runs for the same types passed.

The real launches in the same window told the other half. Every real `CreateFleet` call carried 60 instance type overrides, and none of them was above xlarge, because Karpenter orders by price and truncates to 60. The validation was failing on a type that no launch was ever going to send.

## The fix

The idea is small. If the first type is denied, try a couple more before giving up:

- the first type is still the cheapest one, from the earlier fix;
- up to two more types, from other instance families, that use the same AMI;
- if one of them is allowed, validation passes and Karpenter emits a `RunInstancesDeniedForInstanceTypes` warning event that names the denied types and the allowed one;
- if all of them are denied, validation fails exactly as before.

Other families matter because a policy can deny a whole family, not only a size. Same AMI matters because the dry run reuses the launch template of the first type, and that template has the AMI in it.

Three types is a guess, but a deliberate one. Each try is another dry run per subnet, and validation runs for every NodeClass. Three is enough to tell "denies some" from "denies everything" without turning validation into a scan.

## Two things the review caught

The first review round came from Copilot, and both points were right.

One: with `volumeSize` CEL expressions, each instance type gets its own block device mappings. The retry used the template of the first type, so a policy that denies big volumes could pass for a type whose real volume is bigger. Now, when the NodeClass has those expressions, validation only checks the first type, same as before the PR.

Two: my loop skipped any non auth error on a retried type. That was meant for `Unsupported`, when a type is not offered in the subnet zones. But it also skipped timeouts and connection errors, and then the first denial was cached as if the others had been checked. Now only `Unsupported` is skipped. Anything else goes through the normal error handling, so it requeues or returns an error, and nothing is cached.

## Tests that tested nothing

The fake EC2 in the test suite knows 17 instance types. My first tests used c5, r5 and 8xlarge types, which it does not have, so the candidate list was always one type long and the retry code never ran. They passed on the old code and on the new code, which should have been the hint.

I rewrote them with types the fake has, behind a small wrapper around the fake EC2 API that denies types by a rule and records which ones were tried. Then every test had to fail on upstream main first. The family test and the all denied test failed every time, the large sizes test failed in 1 of 3 runs, because the old order was random. With the change, all 9 tests pass in 10 of 10 runs, and the two tests for the review points fail on the code before them.

## What I took from it

When a check says no, it should say no to the right thing. A dry run with one type answers a narrow question, and treating its answer as the answer for the whole NodeClass is where the outage came from.

And when a maintainer says "working as expected, but", the but is the work. Arguing with the first half would have gone nowhere. Writing down the cases for the second half gave them something to say yes to.

The design issue is [aws/karpenter-provider-aws#10108](https://github.com/aws/karpenter-provider-aws/issues/10108) and the change is in [aws/karpenter-provider-aws#10109](https://github.com/aws/karpenter-provider-aws/pull/10109).
