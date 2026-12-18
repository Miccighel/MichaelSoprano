---
title: Information Analysis and Processing for Training (Master's Degree, 2026/2027)
subtitle: Science in Preventive and Adapted Physical Activity · University of Udine
summary: Data quality, relational database design and SQL for sport, with a cycling race database built and queried in SQLite.
date: '2026-09-28T10:00:00+02:00'
course_updated: '2026-12-17'
draft: false
url: /post/information-analysis-for-training-masters/2026-2027/
course_parent: /post/information-analysis-for-training-masters/
course_edition: '2026/2027'
course_hidden: true
authors: [admin]
---

## About this edition

I used a training log to introduce data quality and a football championship to explain database design. The main practical case was a cycling race database. Students worked with the requirements, compared possible designs and used SQLite to produce a report on results from four stages of the *Giro della Regione Friuli Venezia Giulia*. Familiarity with spreadsheets and basic descriptive statistics is useful.

- **Degree:** Master's Degree in Science in Preventive and Adapted Physical Activity, University of Udine
- **Course:** *Sistemi di Analisi ed Elaborazione delle Informazioni per l'Allenamento* (MM2542)
- **Part of the integrated course:** *Discipline Motorie 1*
- **Instructor:** Michael Soprano, also chair of the integrated course
- **Workload:** 3 CFU, 24 teaching hours
- **Period:** 5 November to 17 December 2026, first teaching period of the first year
- **Language:** Italian

[Course in the Uniud Course Catalogue](https://uniud.coursecatalogue.cineca.it/corsi/2026/10996/insegnamenti/2026/21817-2/2026/9999?coorte=2026&schemaid=13835&adCodRadice=MM2549)

## Programme

### Module 1: Data quality and organisation

- **Interpreting a dataset.** Decide what one row represents: an athlete, a session or a measurement. Distinguish the population from the sample and use data types, measurement scales, units and metadata to interpret the values.
- **Checking and preparing data.** In a training log, check for missing values, duplicates, inconsistent formats and unusual measurements. Convert durations to a common unit, but do not replace a missing or unusual value without evidence. Keep the original data and document the changes so someone else can repeat them.
- **Organising records.** Store athlete details separately from training sessions and link them with identifiers. This avoids entering the same fact repeatedly and makes it possible to check that each session refers to an existing athlete.

### Module 2: Relational database design

- **Requirements and conceptual design.** Decide what a database needs to record before choosing how to build it. An entity and relationship (ER) diagram describes entities, their attributes and identifiers, and the links between them. Cardinality sets the minimum and maximum number of links, including whether participation is optional.
- **Relationships and hierarchies.** In a football championship, minutes played describe a player’s appearance in a particular match. Other examples cover recursive relationships and relationships among three entities. Training sessions illustrate hierarchies: swimming and running share basic session details but have different measurements.
- **Relational schemas and keys.** Translate entities, relationships and hierarchies into tables. Distinguish a table’s schema from its contents, define allowed values and interpret `NULL`. Primary keys identify rows; foreign keys link records.
- **Normalisation.** Use functional dependencies and the first three normal forms to spot and remove repeated facts about players, matches and teams. Check that the original information can still be reconstructed and that the design meets the requirements.
- **Cycling database design exercise.** In the *Pedale Udinese* group exercise, students drew an ER diagram for riders, groups and races, translated it into tables and checked the first three normal forms. They compared a basic design with an extended one that stores annual registrations and individual time bonuses separately. The SQL module uses the extended design.

### Module 3: Managing and querying databases

- **SQLite and DBeaver.** Open a SQLite database in DBeaver, inspect its tables and relationships, and run and save SQL scripts.
- **Tables and integrity constraints.** Create and modify tables in SQL. Define data types, required values and keys. In the cycling database, groups’ references update when a club’s identifier changes, but a club cannot be deleted while groups still refer to it.
- **Loading and changing data.** Insert, update and delete rows using a sample of results from four stages of the *Giro della Regione Friuli Venezia Giulia* in 2022 and 2023, with simulated sprint bonuses. Import rider records from CSV and check that riders were registered for the season of their race.
- **Queries and reports.** Select, filter and sort rows. Use `JOIN` to combine tables, `GROUP BY` to group results by stage and `HAVING` to filter groups. The report lists each stage’s date, location and distance, how many riders in the sample were classified, and their average time.
- **Exporting results.** Export the report to CSV in DBeaver and check the column types and decimal separator when importing it into Excel with Power Query. This builds on the import and analysis work in the [Bachelor’s course](/post/information-analysis-for-training-bachelors/2026-2027/#programme).

## Materials

Students can find the slides, recordings and exercises in the course group on Microsoft Teams. The *Pedale Udinese* exercise includes the requirements, ER diagrams and relational schemas for both designs. The SQL materials include empty and populated SQLite databases, scripts for creating tables, loading and checking data, and running queries, as well as CSV files for importing rider records and reviewing the exported race report.

For further reading, the recommended book is *Basi di dati. Progettazione concettuale, logica e SQL* by Giorgio M. Di Nunzio and Emanuele Di Buccio. The official SQLite and DBeaver documentation are useful references for practical work.

## Assessment

The written exam lasts two hours. It has four open questions on the theory and one ER design exercise. Each theory answer is marked out of 10; the combined mark is then halved, so the four answers contribute up to 20 points. The design exercise is worth 11 points. A total of 31 points earns 30/30 with honours.
