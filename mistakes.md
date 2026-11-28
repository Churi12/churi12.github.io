---
layout: page
title: Things I got wrong
permalink: /mistakes/
description: The mistakes I made while contributing upstream, and what I changed because of them.
---
The posts on this blog mostly end well. This page is for the parts that did not. Each item says what happened and what I do differently now.

## I fixed a bug someone had already fixed

In July I sent [argo-cd#28905](https://github.com/argoproj/argo-cd/pull/28905), which made the notification controller read the AppProject from the informer cache. A month later it was closed in favour of [#28815](https://github.com/argoproj/argo-cd/pull/28815). That PR did the same thing, did it better, had been opened six days before mine, and fixed a second bug I had walked past.

I had checked for existing work. I read the issue and followed its links. But the two PRs cited different issues, so nothing connected them. A plain search for PRs touching the same files would have found it in a minute.

**Now:** before I write a fix, I search open PRs by the files and the function I am about to change, not only by the issue. The full story is in the postscript of [the cache was right there]({% post_url 2026-07-26-the-cache-was-right-there-just-not-reachable %}).

## My green PR broke master

[argo-cd#28904](https://github.com/argoproj/argo-cd/pull/28904) merged at 07:40 UTC, 18 minutes after [#28518](https://github.com/argoproj/argo-cd/pull/28518). Both had passed CI, but against trees that did not contain the other one. Together they panicked a test on master. I fixed it the same day in [#28979](https://github.com/argoproj/argo-cd/pull/28979) and [#28984](https://github.com/argoproj/argo-cd/pull/28984).

**Now:** when a PR has been in review for a while, I rebase it on a fresh master and run the tests again before it goes in. The details are in [two green PRs, one broken master]({% post_url 2026-07-30-two-green-prs-one-broken-master %}).

## The example in my docs did not work

For [airflow-operator#829](https://github.com/stackabletech/airflow-operator/pull/829) I tested the mechanism properly. I rendered the generated Python logging config and ran it through `dictConfig`. Then I wrote an example on top of it for the docs, and that one I only read. The reviewer ran it, and it did not do what the text said.

**Now:** if I put an example in docs, I run that exact example, not a version of it that I believe is the same. See [the log level that only looked configurable]({% post_url 2026-07-29-the-log-level-that-only-looked-configurable %}).

## I changed a shared CRD for one product

On the same airflow work, my first version added a new field to a CRD in operator-rs, which every Stackable operator shares, to solve something only Airflow needed. It worked, with tests and regenerated CRDs. The maintainer pointed out that `loggers` with `airflow.task` was already the knob users would expect. I closed that PR and the fix became 3 files in 1 repository, with no CRD change and no release to wait for.

**Now:** before I add a new setting, I check whether an existing one should already mean what I want.

## I said CI had not run when it had

On [istio#60720](https://github.com/istio/istio/pull/60720) I wrote in a public comment that no CI had run on the PR. I had checked the GitHub check-runs API, which was empty. Istio reports its jobs through the commit statuses API instead, and those were green. I posted a correction.

**Now:** I look at the PR page itself, or at both APIs, before I say anything about CI in public.
