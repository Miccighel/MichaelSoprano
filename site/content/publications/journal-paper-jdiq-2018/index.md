---
title: 'Reproduce and Improve: An Evolutionary Approach to Select a Few Good Topics
  for Information Retrieval Evaluation'
subtitle: ''
summary: ''
authors:
- Kevin Roitero
- Michael Soprano
- Andrea Brunello
- Stefano Mizzaro
tags:
- topic selection
- evolutionary algorithms
- reproducibility
- test collections
- few topics
- topic sets
categories: []
date: '2018-09-01'
publication_date: '2018-09-29'
lastmod: 2021-03-15 15:36:39.000000000 +01:00
featured: false
draft: false
image:
  caption: ''
  focal_point: ''
  preview_only: false
projects: []
publishDate: '2021-03-15T14:36:38.653339Z'
publication_types:
- article-journal
abstract: >-
  Effectiveness evaluation of information retrieval systems by means of a test collection is a widely
  used methodology. However, it is rather expensive in terms of resources, time, and money; therefore,
  many researchers have proposed methods for a cheaper evaluation. One particular approach, on which we
  focus in this article, is to use fewer topics: in TREC-like initiatives, usually system effectiveness
  is evaluated as the average effectiveness on a set of n topics (usually, n = 50, but more than 1,000
  have been also adopted); instead of using the full set, it has been proposed to find the best subsets
  of a few good topics that evaluate the systems in the most similar way to the full set. The
  computational complexity of the task has so far limited the analysis that has been performed. We
  develop a novel and efficient approach based on a multi-objective evolutionary algorithm. The higher
  efficiency of our new implementation allows us to reproduce some notable results on topic set
  reduction, as well as perform new experiments to generalize and improve such results. We show that our
  approach is able to both reproduce the main state-of-the-art results and to allow us to analyze the
  effect of the collection, metric, and pool depth used for the evaluation. Finally, differently from
  previous studies, which have been mainly theoretical, we are also able to discuss some practical topic
  selection strategies, integrating results of automatic evaluation approaches.
publication:
  name: "*Journal of Data and Information Quality. Journal Rank: Scimago (SJR) Q2
    (2018)*"
identifiers:
  doi: 10.1145/3239573
links:
- type: pdf
  url: https://dl.acm.org/doi/pdf/10.1145/3239573
- type: code
  url: https://github.com/Miccighel/NewBestSub
---
