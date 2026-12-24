---
title: 'kNNGuard: Turning LLM Hidden Activations into a Training-Free Configurable
  Guardrail'
crossref: camlis26
abstract: 'Large language models (LLMs) are increasingly deployed in domains requiring
  guardrails to detect unsafe, off-topic, or adversarial prompts. Existing guardrails
  predominantly rely on fine-tuning to build classifiers, which often suffer from
  low generalization and high inference latency. We present kNNGuard, a training-free
  guardrail that utilizes the activation space of an off-the-shelf LLM. Given a small
  bank of 50 safe and unsafe prompts, kNNGuard extracts hidden activations and performs
  multi-layer kNN fusing activation-space and embedding-space scores for classification.
  Across six domains spanning topical and security prompts, kNNGuard achieves competitive
  or superior F1 compared to fine-tuned state-of-the-art guardrails while running
  2.7$\times$ faster than the best comparable guardrail, and 10$\times$ faster than
  a fine-tuned safety classifier without gradient updates or fine-tuning. Domain adaptation
  requires only updating the labeled bank, which can be constructed in under 10 seconds
  and several orders of magnitude faster than established guardrails. We also analyze
  the impact of system prompts, layer selection, and integration into production LLM
  pipelines as a configurable, low-latency guardrail. '
layout: inproceedings
series: Proceedings of Machine Learning Research
publisher: PMLR
issn: 2640-3498
id: abdelfattah26a
month: 0
tex_title: "{kNNGuard}: Turning {LLM} Hidden Activations into a Training-Free Configurable
  Guardrail"
firstpage: 117
lastpage: 139
page: 117-139
order: 117
cycles: false
bibtex_author: Abdelfattah, Mahmoud and Nasiri, Hamid and Garraghan, Peter
author:
- given: Mahmoud
  family: Abdelfattah
- given: Hamid
  family: Nasiri
- given: Peter
  family: Garraghan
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
pdf: https://raw.githubusercontent.com/mlresearch/v349/main/assets/abdelfattah26a/abdelfattah26a.pdf
extras:
- label: Supplementary PDF
  link: https://raw.githubusercontent.com/mlresearch/v349/main/assets/abdelfattah26a/abdelfattah26a-supp.pdf
# Format based on Martin Fenner's citeproc: https://blog.front-matter.io/posts/citeproc-yaml-for-bibliographies/
---
