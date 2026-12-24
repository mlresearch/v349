---
title: 'CTI-REALM: A Benchmark to Evaluate Agent Performance on Security Detection
  Rule Generation Capabilities'
crossref: camlis26
abstract: CTI-REALM (Cyber Threat Real World Evaluation and LLM Benchmarking) is a
  benchmark designed to evaluate AI agents’ ability to interpret cyber threat intelligence
  (CTI) and develop detection rules. The benchmark provides a realistic environment
  that replicates the security analyst workflow. This enables agents to examine CTI
  reports, execute queries, understand schema structures, and construct detection
  rules. Evaluation involves emulated attacks of varying complexity across Linux systems,
  cloud platforms, and Azure Kubernetes Service (AKS), with ground truth data for
  accurate assessment. Agent performance is measured through both final detection
  results and trajectory-based rewards that capture decision-making effectiveness.
  This work demonstrates the potential of AI agents to support labor-intensive aspects
  of detection engineering. Our comprehensive evaluation of 16 frontier models shows
  that Claude Opus 4.6 (High) achieves the highest overall reward (0.637), followed
  by Claude Opus 4.5 (0.624) and the GPT-5 family, while expert-authored detections
  score 0.920. Per-category analysis reveals that model rankings shift substantially
  across environments. An ablation study confirms that CTI-specific tools consistently
  improve agent performance, and a variance analysis across repeated runs demonstrates
  result stability. Finally, a memory augmentation study shows that seeded context
  can close 33% of the performance gap between smaller and larger models.
layout: inproceedings
series: Proceedings of Machine Learning Research
publisher: PMLR
issn: 2640-3498
id: chakraborty26a
month: 0
tex_title: "{CTI}-{REALM}: A Benchmark to Evaluate Agent Performance on Security Detection
  Rule Generation Capabilities"
firstpage: 332
lastpage: 356
page: 332-356
order: 332
cycles: false
bibtex_author: Chakraborty, Arjun and Ho, Sandra and Cook, Adam and Mel{\'e}ndez,
  Manuel
author:
- given: Arjun
  family: Chakraborty
- given: Sandra
  family: Ho
- given: Adam
  family: Cook
- given: Manuel
  family: Meléndez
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
pdf: https://raw.githubusercontent.com/mlresearch/v349/main/assets/chakraborty26a/chakraborty26a.pdf
extras:
- label: Supplementary PDF
  link: https://raw.githubusercontent.com/mlresearch/v349/main/assets/chakraborty26a/chakraborty26a-supp.pdf
# Format based on Martin Fenner's citeproc: https://blog.front-matter.io/posts/citeproc-yaml-for-bibliographies/
---
