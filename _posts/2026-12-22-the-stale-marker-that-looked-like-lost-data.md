---
image: /assets/og/2026-12-22-the-stale-marker-that-looked-like-lost-data.jpg
diff_image: /assets/img/2026-12-22-the-stale-marker-that-looked-like-lost-data.webp
pr_repo: grafana/mimir
pr_number: 17851
pr_outcome: "open since 2026-12-22 · fixes #16936"
layout: post
title: "The stale marker that looked like lost data"
date: 2026-12-22
author: Miguel Santos
tags: [mimir]
---

At work we push metrics to a Mimir that another team runs, and out-of-order rejects are one of those things that show up in our pipeline and never quite get explained. So [grafana/mimir#16936](https://github.com/grafana/mimir/issues/16936) caught my eye. It says the `sample-out-of-order` discard reason fires every time a pod restarts or a readiness probe flaps, and most of those rejects are not real samples at all. They are staleness markers.

## Where the markers come from

When a scrape target goes away, Prometheus and Alloy write a staleness marker for each of its series: a special NaN value that tells queries "this series ended here". If the target comes back within a couple of scrape intervals, the new scrape can push real samples before the old loop gets to send its marker. The marker then arrives with an older timestamp than data the ingester already has, and it gets rejected as out of order. That behaviour is known upstream, in [prometheus/prometheus#13302](https://github.com/prometheus/prometheus/issues/13302) and [grafana/alloy#7468](https://github.com/grafana/alloy/issues/7468).

Rejecting it is fine. The series already has newer samples, so nothing is lost. The problem is that it is counted in `cortex_discarded_samples_total` with the same reason as a real out-of-order sample, so an alert on that reason cannot tell "a rollout happened" from "we are dropping data".

## Why the counter could not tell

The ingester handles append errors in `SoftAppendErrorProcessor`. Each error kind has its own callback, and the out-of-order one bumps the stats and the discarded counter. But `ProcessErr` only gets the error, the timestamp and the labels. The value is not there, so there was no way to know the rejected sample was a stale marker.

I added a second entry point for float samples that takes the value too:

```go
func (e *SoftAppendErrorProcessor) ProcessFloatErr(err error, ts int64, v float64, labels []mimirpb.LabelAdapter) bool {
	if value.IsStaleNaN(v) && errors.Is(err, storage.ErrOutOfOrderSample) {
		e.commonCallback()
		e.errOutOfOrderStaleMarker(ts, labels)
		return true
	}
	return e.ProcessErr(err, ts, labels)
}
```

Everything that is not an out-of-order stale marker falls through to the old path. The new callback counts the sample under a new reason, `sample-out-of-order-stale-marker`, and returns the same `newSampleOutOfOrderError` as before. That part mattered to me: the client sees exactly the same error, so nothing changes for Prometheus, Alloy or anyone parsing the response. Only the metric label moves.

The float push loop now calls `ProcessFloatErr` with the sample value. The block builder builds the same processor, so it just gets one more empty callback.

## Testing it

I added a case to `TestIngester_Push`: push a sample at timestamp 10, then a stale NaN at timestamp 9 for the same series. The expected metrics say one discarded sample with `reason="sample-out-of-order-stale-marker"`, and the expected error is the usual out-of-order one.

On the old code the test fails because the discard lands under `sample-out-of-order`. With the change it passes, and lint is clean.

I also added the case to the runbook. The out-of-order section now lists "a target went away and came back quickly" as a cause, and there is a short new section for the new reason saying it is harmless and can be left out of alerts. That is the part someone will actually read at 3am, so it felt as important as the code.

## What is not covered yet

Native histograms have stale markers too, as a histogram whose sum is the stale NaN. The Copilot review on the PR pointed that out, and it is right. The histogram loop still goes through `ProcessErr`, so an out-of-order histogram stale marker is still counted as a plain out-of-order sample. I kept the first version to floats, which is what the issue describes, and the histogram case is the next change on the same PR or a follow-up, whichever the maintainers prefer.

## What I took from it

The fix was mostly about where the information was. The ingester knew the value when the append failed, but the code that counted the failure had been built without it. Passing one more argument, only on the path that needs it, was enough.

The change is in [grafana/mimir#17851](https://github.com/grafana/mimir/pull/17851).
