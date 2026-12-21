---
title: A Neural Model to Jointly Predict and Explain Truthfulness of Statements
subtitle: ''
summary: ''
authors:
- Erik Brand
- Kevin Roitero
- Michael Soprano
- Afshin Rahimi
- Gianluca Demartini
tags: []
categories: []
date: '2022-12-28'
publication_date: '2022-12-28'
lastmod: 2022-07-09 15:00:00.000000000 +01:00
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
  Automated fact-checking (AFC) systems exist to combat disinformation, however, their complexity usually
  makes them opaque to the end-user, making it difficult to foster trust in the system. In this article,
  we introduce the E-BART model with the hope of making progress on this front. E-BART is able to provide
  a veracity prediction for a claim and jointly generate a human-readable explanation for this decision.
  We show that E-BART is competitive with the state-of-the-art on the e-FEVER and e-SNLI tasks. In
  addition, we validate the joint-prediction architecture by showing (1) that generating explanations
  does not significantly impede the model from performing well in its main task of veracity prediction,
  and (2) that predicted veracity and explanations are more internally coherent when generated jointly
  than separately. We also calibrate the E-BART model, allowing the output of the final model to be
  correctly interpreted as the confidence of correctness. Finally, we also conduct an extensive human
  evaluation on the impact of generated explanations and observe that: Explanations increase human
  ability to spot misinformation and make people more skeptical about claims, and explanations generated
  by E-BART are competitive with ground truth explanations.
publication:
  name: "*Journal of Data and Information Quality, July 2022. Journal Ranks: Journal
    Citation Reports (JCR) Q3 (2021), Scimago (SJR) Q2 (2021).*"
identifiers:
  doi: 10.1145/3546917
links:
- type: code
  url: https://github.com/CR380R/E-BART
- type: pdf
  url: https://dl.acm.org/doi/pdf/10.1145/3546917
---
