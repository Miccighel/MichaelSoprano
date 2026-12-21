---
title: How Many Crowd Workers Do I Need? On Statistical Power When Crowdsourcing Relevance
  Judgments
subtitle: ''
summary: ''
authors:
- Kevin Roitero
- David La Barbera
- Michael Soprano
- Gianluca Demartini
- Stefano Mizzaro
- Tetsuya Sakai
tags:
- relevance assessment
- statistical analysis
- crowdsourcing
categories: []
date: '2023-05-22'
publication_date: '2023-08-18'
lastmod: 2023-05-22 15:00:00.000000000 +01:00
featured: false
draft: false
image:
  caption: ''
  focal_point: ''
  preview_only: false
projects: []
publishDate: '2021-09-15T15:00:00+01:00'
publication_types:
- article-journal
abstract: >-
  To scale the size of Information Retrieval collections, crowdsourcing has
  become a common way to collect relevance judgments at scale. Crowdsourcing experiments
  usually employ 100–10,000 workers, but such a number is often decided in a heuristic
  way. The downside is that the resulting dataset does not have any guarantee of meeting
  predefined statistical requirements as, for example, have enough statistical power
  to be able to distinguish in a statistically significant way between the relevance
  of two documents.

  We propose a methodology adapted from literature on sound topic
  set size design, based on t-test and ANOVA, which aims at guaranteeing the resulting
  dataset to meet a predefined set of statistical requirements. We validate our approach
  on several public datasets.

  Our results show that we can reliably estimate the recommended
  number of workers needed to achieve statistical power, and that such estimation
  is dependent on the topic, while the effect of the relevance scale is limited. Furthermore,
  we found that such estimation is dependent on worker features such as agreement.
  Finally, we describe a set of practical estimation strategies that can be used to
  estimate the worker set size, and we also provide results on the estimation of document
  set sizes.
publication:
  name: "*ACM Transactions on Information Systems. Journal Ranks: Journal Citation
    Reports (JCR) Q1 (2021), Scimago (SJR) Q1 (2021).*"
identifiers:
  doi: 10.1145/3597201
links:
- type: materials
  url: https://github.com/KevinRoitero/how-many-crowd-workers
- type: code
  url: https://github.com/Miccighel/Crowd-Size-Gen-EA
- type: pdf
  url: https://dl.acm.org/doi/pdf/10.1145/3597201
---
