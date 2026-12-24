---
title: 'Hardening ML Malware Classifiers Against Adversarial Evasion: Systematic Benchmarking
  and Covariate Shift Correction'
crossref: camlis26
abstract: 'Static machine learning malware classifiers are routinely targeted by semantics-preserving
  file modifications that lower a model’s decision value without altering what the
  file does when it runs. We report a production-scale study of this threat. First,
  we describe a modular attack framework in which each file format is handled by an
  independently installable generator that parses, modifies and reconstructs files
  in memory; generators exist for Windows PE, macOS MachO, Linux ELF, PDF and shellcode,
  and everything we measure here concerns the three binary executable formats. Second,
  we benchmark evasion against deployed PE, MachO and ELF classifiers using a four-stage
  search that reduces an effectively unbounded attack space to one optimized configuration
  per format. Optimized configurations raise PE evasion from 9.8% to 38.4% on files
  the classifier never trained on, against 16.6% on files it did; MachO shows the
  same in-sample to out-of-sample gap (0.1% to 15.0%) while ELF stays below 0.6% throughout.
  Because the deployed classifiers had already been augmented against our baseline
  configuration, this separates two failure modes: a novel attack on augmented files
  raises evasion 6.8$\times$ over the trained-against rate, novel files under the
  trained-against attack raise it 4.0$\times$ (and 142$\times$ on MachO), and varying
  both together is worse than either alone though less than their product (15.7$\times$
  for PE). Aggregate rates conceal sharply concentrated weaknesses: renaming every
  section, one attack on its own, evades over 90% of one PE subpopulation. Third,
  we propose covariate shift correction as a cheap alternative to adversarial corpus
  augmentation: an adversarial detector trained on the classifier’s own feature space
  supplies density-ratio importance weights for weighted empirical risk minimization,
  leaving the training corpus unchanged. On a held-out adversarial evaluation set
  the corrected classifier attains 0.99346 AUC against 0.99288 for the unweighted
  baseline and 0.99271  for a baseline augmented with 2.6M synthetic adversarial files,
  an 8–10% reduction in ranking error with no measurable cost on unmodified files,
  and without a  single adversarial file in training. Finally, applying the detector
  to a production corpus confirms that adversarially modified malware is already in  circulation,
  the precondition the correction relies on: of its 100 highest-confidence hits, 78
  of the 97 valid files genuinely used static evasion, and the  review surfaced evasion
  techniques our framework had not implemented.'
layout: inproceedings
series: Proceedings of Machine Learning Research
publisher: PMLR
issn: 2640-3498
id: chipiristeanu26a
month: 0
tex_title: 'Hardening {ML} Malware Classifiers Against Adversarial Evasion: Systematic
  Benchmarking and Covariate Shift Correction'
firstpage: 300
lastpage: 331
page: 300-331
order: 300
cycles: false
bibtex_author: Chipiristeanu, Daniel and Ion, David and Rozimovschii, Denis and Nechita,
  Mihai and Oprea, Stefan Antoniu
author:
- given: Daniel
  family: Chipiristeanu
- given: David
  family: Ion
- given: Denis
  family: Rozimovschii
- given: Mihai
  family: Nechita
- given: Stefan Antoniu
  family: Oprea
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
pdf: https://raw.githubusercontent.com/mlresearch/v349/main/assets/chipiristeanu26a/chipiristeanu26a.pdf
extras: []
# Format based on Martin Fenner's citeproc: https://blog.front-matter.io/posts/citeproc-yaml-for-bibliographies/
---
