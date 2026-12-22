---
image: /assets/og/2026-12-22-the-scaling-rules-that-only-knew-one-name.jpg
diff_image: /assets/img/2026-12-22-the-scaling-rules-that-only-knew-one-name.webp
pr_repo: grafana/mimir
pr_number: 17850
pr_outcome: "open since 2026-12-22 · fixes #17487"
layout: post
title: "The scaling rules that only knew one name"
date: 2026-12-22
author: Miguel Santos
tags: [mimir]
---

The Mimir mixin has a "Mimir / Scaling" dashboard. It has a table that tells you when a component needs more replicas, and why: CPU, memory, sample rate, active series, or the per-tenant limits. [grafana/mimir#17487](https://github.com/grafana/mimir/issues/17487) said that with the Helm chart the table only ever shows the CPU and memory reasons. The others never appear.

## Two sides of a join

The table compares two recording rules. One is the number of replicas each workload has right now:

```
cluster_namespace_deployment:actual_replicas:count
```

It is built from `kube_deployment_spec_replicas` and `kube_statefulset_replicas`, so its `deployment` label is the real workload name. With the Helm chart that is `mimir-ingester`, `mimir-distributor` and so on.

The other is the number of replicas each workload needs, one series per reason:

```
cluster_namespace_deployment_reason:required_replicas:count
```

The dashboard joins them on the labels, with `> ignoring(reason) group_left`. For CPU and memory the `required_replicas` rules take the `deployment` label from real metrics too, so the names line up. For the other reasons the label is written by hand in `recording_rules.libsonnet`:

```
labels: {
  deployment: 'ingester',
  reason: 'active_series',
},
```

`ingester` is the name in the jsonnet deployment Grafana uses. With Helm there is no `ingester` on the other side of the join, only `mimir-ingester`, so those rows match nothing and the table drops them. Seven rules do this: two for the distributor, four for the ingester and one for memcached.

## The fix

The issue suggested a config option, and that is what I did. The mixin config gets a map of names:

```
scaling_deployment_names: {
  distributor: 'distributor',
  ingester: 'ingester',
  memcached: 'memcached',
},
```

and the seven rules read from it:

```
deployment: _config.scaling_deployment_names.ingester,
```

The defaults are the old names, so anyone who does not set it gets exactly the same rules. A Helm user sets `ingester: 'mimir-ingester'` and the rest, and the table fills in.

There are fancier ways to do it. The issue also sketched a version that works out the name from `kube_statefulset_replicas` with a `label_replace`. That would need no config, but it changes the queries for everyone and is harder to review. A map with the current defaults is boring, and I think that is the right amount of change here.

## Testing it

For a mixin change the first thing to prove is that nothing changes for the default case. `make build-mixin` regenerates the compiled rules and dashboards that are checked into the repo, and after it ran, `git status` showed only my two source files. The compiled output was byte for byte the same.

Then the override. I evaluated the mixin with jsonnet in the Mimir build image, with `ingester` and `distributor` set to `mimir-ingester` and `mimir-distributor`, and printed the `deployment` label of every rule that has a `reason`:

```
["mimir-distributor","mimir-distributor","mimir-ingester","mimir-ingester",
 "mimir-ingester","mimir-ingester","memcached"]
```

Seven rules, the new names where I set them, and the default where I did not.

## What I took from it

I went looking for this one on purpose. A Mimir maintainer told me the most useful community work is fixing what blocks people running Mimir for real, and this is that kind of issue. Someone running the chart opened the dashboard, saw half of it missing, and worked out why. The fix was small. Finding that the names on the two sides of a join came from different places was the hard part, and the issue author had already done that.

The change is in [grafana/mimir#17850](https://github.com/grafana/mimir/pull/17850).
