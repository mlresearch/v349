---
title: How Much Does the Harness Matter, and for Whom? A Multi-Model Study of Context
  in LLM-Driven Vulnerability Discovery
crossref: camlis26
abstract: 'Large language models can now find real security vulnerabilities in production
  code, and growing evidence suggests that the agent harness (tools, context, bundled
  infrastructure) substantially affects model capability (Big Sleep Team, 2024; DARPA,
  2025). How much this matters, how that varies across models, and which model-and-harness
  pairings are worth their cost remain unclear, since most studies use few top-tier
  models on public, already-patched vulnerabilities they may have seen in training
  (Wang et al., 2025a). We address this with a multi-model, cost-aware study using
  an open-source agent harness (Ubl, 2026). The harness statically screens code and
  uses an LLM agent to investigate candidates. A review pipeline then applies model
  self-revalidation, root-cause mapping, independent source review, and an isolated
  proof-of-concept (PoC) confirmation. We run 24 model–runner configurations on a
  real production codebase (codename Conduit1) whose vulnerabilities were non-public
  at scan time. We find that no single model–harness configuration covers all the
  observed findings. Across 265 confirmed security root causes observed, the largest
  two-run set covers 60.4%, and 14.3% are found by exactly one model, so complete
  coverage comes from a combination of models. Secondly, the value of structured program
  context depends on the model: moving from a minimal prompt (A0) to an engineered
  prompt with a CodeQL-derived call graph raises criticality-weighted yield by 20–86%
  for smaller and mid-tier models but only 2% for the frontier model, with the same
  direction of effect appearing on a held-out CyberGym subset. Thirdly, the frontier
  models achieve low false-report rates but not uniquely higher raw yield: strong
  lower-cost models can achieve similar performance at an order of magnitude lower
  cost. Together, these results argue against a one-size-fits-all recipe: the value
  of the context and tools an agent is given is a property of the model, harness,
  and task together, and the largest returns come from matching them.'
layout: inproceedings
series: Proceedings of Machine Learning Research
publisher: PMLR
issn: 2640-3498
id: galea-curmi26a
month: 0
tex_title: How Much Does the Harness Matter, and for Whom? A Multi-Model Study of
  Context in {LLM}-Driven Vulnerability Discovery
firstpage: 32
lastpage: 68
page: 32-68
order: 32
cycles: false
bibtex_author: Galea Curmi, Ganni and Wilde, Ben
author:
- given: Ganni
  family: Galea Curmi
- given: Ben
  family: Wilde
date: 2026-12-24
address:
container-title: Proceedings of the 2026 Conference on Applied Machine Learning for
  Information Security
volume: '349'
genre: inproceedings
issued:
  date-parts:
  - 2026
  - 12
  - 24
pdf: https://raw.githubusercontent.com/mlresearch/v349/main/assets/galea-curmi26a/galea-curmi26a.pdf
extras: []
# Format based on Martin Fenner's citeproc: https://blog.front-matter.io/posts/citeproc-yaml-for-bibliographies/
---
