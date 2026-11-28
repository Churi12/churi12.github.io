---
layout: page
title: About
permalink: /about/
---
<img class="about-photo" src="https://avatars.githubusercontent.com/u/86805870?s=240&v=4" alt="Miguel Santos" width="120" height="120">

I am Miguel Santos, an infrastructure engineer. My job is to keep a Kubernetes platform on AWS boring for the teams who ship on it. Day to day that means Argo CD for delivery, Karpenter for nodes, External Secrets for credentials, Istio in between, and Loki, Mimir, Tempo and Alloy to tell me what is actually happening. A good part of my week goes into the automation around merge request deployments and the monitoring that tells us when something drifts.

## Why I go upstream

When one of these tools surprises me, I would rather read the source until I understand why than add a workaround and move on. Sometimes the cause is a real bug, so I send the fix. Sometimes the code is right and the docs are wrong, so I fix the docs. Either way, I write it up here afterwards, because the explanation is usually the part that took longest to find.

So far that has added up to 20 merged pull requests across 8 projects. A few are still waiting for review, and one I should not have opened at all. That one is on the list of [things I got wrong]({{ '/mistakes/' | relative_url }}), next to the others.

## How to read this blog

Every post starts from something concrete that broke or confused me. The image at the top of a post is the real diff from the pull request it led to. The line under the image says how it went: how long it took to merge, who approved it, or that it is still open. If you only care about one tool, the `--tool=` filter on the [front page]({{ '/' | relative_url }}) narrows the list.

My code and the rest of my open source work are on [GitHub](https://github.com/churi12).
