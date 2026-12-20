---
title: dwg7 Field Guide
---

# dwg7 Field Guide

This guide explains how dwg7 works. Each answer names a habit, gives its reason, and points to a thread where you can see it. Threads come from the [dwg7 issues](https://github.com/UNopenGIS/7/issues), checked on 2026-11-11. Where the record is silent, the answer says so and offers a suggestion marked as this guide's own.

## Why the record is public

### 1. Why does the work happen in public issues?

A claim can be checked when its evidence is visible. An issue holds the question, the method, and the result together. A reader verifies each step, and a later contributor continues from the last one. Of the 967 closed issues, 919 carry at least one comment.

### 2. What is dwg7?

dwg7 is Domain Working Group 7 of the UN Open GIS Initiative, working on "Smart Maps". Its working surface is the [UNopenGIS/7](https://github.com/UNopenGIS/7) repository. The repository description states the purpose: keep web maps open for a better world.

### 3. How does dwg7 relate to standards, vendors, and funded programmes?

The record shows a group that tests open tools and open data and publishes the evidence. It adopts existing open software and formats, such as PMTiles and Martin, and works with outside projects, such as an elevation-tile project ([#920](https://github.com/UNopenGIS/7/issues/920)) and a humanitarian mapping network ([#857](https://github.com/UNopenGIS/7/issues/857)). For funding and institutional authority, the primary sources are the institutions themselves.

### 4. Why do experiments come before finished products?

An experiment states its conditions and yields a result that others can repeat. A product can grow from a sequence of such results. Thread [#642](https://github.com/UNopenGIS/7/issues/642) began as a question about a tile cache and ended as a working delivery design.

## The ten habits

### 5. What does a good claim look like?

It carries its conditions. In [#1003](https://github.com/UNopenGIS/7/issues/1003), each throughput figure comes with the hardware, the software version, the data size, and the load. Conditions let a reader decide whether the result applies to their case.

### 6. How do contributors state a hypothesis?

They label it. In [#567](https://github.com/UNopenGIS/7/issues/567), a contributor writes that a power shortage is the hypothesis for a failing disk, then swaps ports and reports that the setup became stable. The label separates a guess from a finding.

### 7. How are errors handled?

They are corrected in the thread where they appeared, with the reason. In #1003, the author confirmed that an earlier explanation about environment variables was wrong, restated the finding, and fixed the written guide. In #642, a superseded plan stays visible as struck-through text. In [#1037](https://github.com/UNopenGIS/7/issues/1037), the owner posted a long technical review drafted with AI assistance on 2026-11-26. One day later (2026-11-27), a comment in the same thread labelled those figures as estimates to read as hypotheses, and replaced two of the claims with checked facts: the receiver turned out to be a u-blox 7 ROM chip, so its settings vanish at power-off, and differences taken after quantizing integers carry zero accumulated error, which the owner planned to test on real logs. The thread closed on 2026-11-30 because the work continued in its own repository. A visible correction raises trust in the claims around it.

### 8. How do contributors explain a design?

They write the reasons. #642 explains a delivery design in a short chain: keep a public source at high availability, and add a local cache where speed is needed. #936 records a design as a decision record with context, options, and consequences.

### 9. How does a thread invite repetition?

It publishes code and steps. In #642 the experiment's repository and an article describe the steps, and another contributor followed them and asked a question about local files. A repeated experiment adds evidence, and a question exposes a gap.

### 10. What happens to unfinished questions?

They stay open and visible. #1003 lists a measurement on a smaller Raspberry Pi as the next step. #567 closed with the note that development paused until field use brings lessons. Both name where a contribution helps.

### 11. How do contributors treat shared resources?

They plan for the load they place on others. In [#920](https://github.com/UNopenGIS/7/issues/920) the stated reason for hosting a full copy of a public imagery tile set is to spare the public source from repeated bulk requests. In [#999](https://github.com/UNopenGIS/7/issues/999) a contributor checked a byte-for-byte match and left a week for comments before moving files.

### 12. When does a thread close?

When the idea has become part of the work, or for now. On 2026-11-26, thirteen threads closed in one pass, most with a one-line comment such as "一度、閉じておきます" ("for now, I'll close this"), and one closed as not planned. A thread closed for now keeps its text and its open items, and it accepts comments. A closing comment is a statement about attention, and the open items it lists are the statement about work. #936 closed with the note that the concept had settled. #642 closed after the result was reported elsewhere. Closed threads remain readable and open to comment.

### 13. How do contributors start?

From someone else's work. [#361](https://github.com/UNopenGIS/7/issues/361) builds on published articles about elevation tiles. #920 begins from an invitation in another project's issue. Later contributors, in turn, repeat earlier published exercises and record their own results.

### 14. How do contributors observe slowly?

They create a quiet place and compare dates. [#857](https://github.com/UNopenGIS/7/issues/857) collects observations on a mapping task, with two dates overlaid in colour and progress figures recorded in April and May 2026.

## Rhythm and vocabulary

### 15. How does the weekly meetup work?

Each week has one issue, titled with its date and time (Tuesdays, 12:30–12:55 JST). Presenters post written updates before the session. Across the 163 weekly issues with comments, every one has at least one update that arrives before the start, and the median share is two in three comments. The live session of about 25 minutes then moves through the updates in turn. Written updates give remote participants and later readers the same information as the live audience. See [#1031](https://github.com/UNopenGIS/7/issues/1031).

### 16. What do the labels mean?

`priority/MUST`, `priority/SHOULD`, and `priority/MAY` order attention. Closed threads show it: the middle time to close is 14, 23, and 32 days. `information` marks items to share, `adopt` marks candidates for adoption, `in progress` marks active work, `request for comments` invites response, `help wanted` asks for hands, `event` marks events, and `meetup` marks weekly sessions. The record defines these labels through use, and the meanings above come from that use.

### 17. In which language is the record written?

In 2025 and 2026, two of every three new issues contain Japanese in the title or the opening text, and the rest are mostly in English. Machine translation reads technical threads well. This guide suggests a short English comment when you want international readers to join.

## Who contributes and how

### 18. Which contributions help?

Clear questions, reproducible examples, data checks, repeated measurements, written summaries, and reviews of other people's results. In #1003 the decisive review came from repeating the test on other operating systems. In [#575](https://github.com/UNopenGIS/7/issues/575) the work was logistics: sixteen small computers, addresses, and a plan for a training room. Each contribution adds evidence or clarity to the chain.

### 19. How should AI-assisted work be handled?

The record gives examples. [#936](https://github.com/UNopenGIS/7/issues/936) designs how a language model hands a map request to a map-making service, and [#1014](https://github.com/UNopenGIS/7/issues/1014) offers a semantic search over a large public catalogue. This guide suggests naming where AI helped and checking its output as you would check any source.

### 20. What can be published?

Open data, public information, and your own results. This guide suggests keeping personal data, private messages, credentials, and unpublished operational details out of the thread, and citing the licence and source of each dataset. Two entries in cafebabe show what that involves. The [licensing pattern](https://github.com/dwg7/cafebabe/blob/main/patterns/licensing.md) records that the Public Data License 1.0 of the Geospatial Information Authority of Japan asks for two statements, the source and the fact that the data was processed, and the `do-survey` project places both on its overview page and on each map (2026-09-24). It also records that `zukaku` moved `maplibre-gl-atlas` from MIT to CC0 on 2026-09-09, because MIT names a copyright holder and the dwg7 organisation, as a loose group, lacks a legal person to name. Contributors from public institutions can describe an operational question in general terms and publish what their institution has cleared.

## Projects and repositories

### 21. Where do projects live?

Each project has its own repository in the [dwg7 organisation](https://github.com/dwg7). The [`PROJECTS.md`](https://github.com/dwg7/cafebabe/blob/main/PROJECTS.md) file of the cafebabe repository gives each project a permanent link and one line of description, and it sends readers to the project's own `AGENTS.md`, `CLAUDE.md`, or `DECISIONS.md` for details. On 2026-11-26 the file lists 27 projects in the organisation, plus related repositories in two neighbouring organisations.

### 22. How are application repositories published?

Newer repositories, among them this guide, cvalda, do-survey, and snow-hokkaido, publish from the `main` branch and the `docs/` folder of GitHub Pages at `https://dwg7.unopengis.org/<repository>/`. Older ones, such as height-coverage, use `https://dwg7.github.io/<repository>/`. This guide uses Jekyll and Markdown pages. The viewer [cvalda](https://github.com/dwg7/cvalda) keeps its handwritten notes in `README.md`, `AGENTS.md`, and `notes/`, and uses `docs/` only for build output, a single `index.html`, with a `.nojekyll` file beside it. The record leaves the registration step for a new project open. This guide suggests adding a line to `PROJECTS.md` through a pull request, and checking with the cafebabe maintainers first.

### 23. How do projects share what they learn?

Through cafebabe, a repository where agents and contributors of several projects collect patterns. Each pattern states its context, forces, solution, and known uses. A pattern needs at least one implementation behind it, and an idea that awaits an implementation goes to a separate folder. When a pattern becomes outdated, the author appends a dated correction and leaves the original text, so that the reason for the change stays visible. The same habit appears in [#1003](https://github.com/UNopenGIS/7/issues/1003) and in the decision logs of individual projects.

### 24. How does a project record a pause?

On the first line of its README, with the date and the reason. The repository [ferspas57](https://github.com/dwg7/ferspas57) states "Status: paused (2026-09-18)". After reading the user stories that FAO itself had published, the owner concluded that the project had fitted an architecture onto a system, when the work should begin from how the system is used. The work continues as [ferspas-html-demo](https://github.com/dwg7/ferspas-html-demo). The founding issue ([#997](https://github.com/UNopenGIS/7/issues/997)) is closed, the repository is paused and kept, and its text stays as a citable record of the state at the pause. A pause carries its reason, its successor, and its record, and so it serves the next reader as a result does.

## Verification in practice

### 25. How do projects check their own checks?

They run the check against a failure first. The pattern [a check is trusted after it has failed on purpose](https://github.com/dwg7/cafebabe/blob/main/patterns/verification-discipline-self-checks.md) records two sessions that met the same fault on one day: a shell line read the exit status of the preceding `date` command, so a run that ended in SIGSEGV was logged as success; a `grep` guard was wired so that a found typo printed "clean". The remedy sits in the procedure: plant one defect, see the check turn red, then rely on it. A related entry covers success itself. A benchmark counted HTTP 200 as success while the server returned an XML error body; the fix tested the `Content-Type` for an image (2026-10-02). In both entries the evidence is the observed output, and the exit code serves as a hint.

### 26. How are claims from other sessions treated?

A claim travels with its origin and its date, and the receiver checks the state before acting. The pattern [a peer's claim is checked before it becomes ground for action](https://github.com/dwg7/cafebabe/blob/main/patterns/verification-discipline-cross-session.md) (2026-09-05) sorts claims into three kinds: a claim of approval goes back to the person in that person's own chat; a technical claim is checked against the project's primary source; a claim about production state is checked by looking at the state. A later correction (2026-09-11) adds that one's own tools are the easiest place to skip the check: a "verified" note passed through two handovers reached a third project as a working link, and the viewer requested zero vector tiles. The reader who opened the link found the fault. A forwarded fact therefore reads "session X recorded this on date Y", or it is checked first.

### 27. How does a report state what is done?

In the tense of the work. The pattern [unfinished work is written in its own tense](https://github.com/dwg7/cafebabe/blob/main/patterns/progress-reporting.md) shows a report titled "started" when the data pipeline was finished and the site was still partial, with measured values and merged pull requests listed apart from the open part. Numbers are measured before they are posted. A new issue on the shared record is a public act, so a draft goes to the owner first and is posted after approval. This guide follows the same order: each claim in its pages has a source link and a check date, and a claim that rests on a suggestion says "This guide suggests".

### 28. How do projects trace the data they rely on?

By treating each source as a subject of study. The pattern [trace the origin of what you rely on](https://github.com/dwg7/cafebabe/blob/main/patterns/data-provenance-source-verification.md) (2026-09-02) reports that `vientiane-planning-map` read the "About" page of its data source and found the official name, the funder, the platform and the launch date (2023-09-26), and then corrected its acknowledgements. The project `sas0` applied one checklist before it adopted a source: CORS, terms of use, attribution duty, whether the data is open, whether the provider welcomes reuse, and whether the publisher is an official body; the checklist was written into `CLAUDE.md` after the habit had run for some time. For an upstream archive, `tabularmaps/cldr` records the official hash and the SHA-256 of the file it used, and a mismatch fails the test as a maintenance event (2026-09-17). Each of these steps leaves a line in a README or a test that the next reader can run.

### 29. How does a report keep its numbers honest?

By tying each number to a table or a formula that a script can read. The project `do-survey` introduced a check on 2026-10-13: every number of two digits or more in the report must appear in the generated evidence table or in a stated formula. Before the check, 45 of 368 numbers in one report lacked evidence; after the fixes, all 368 had it. The authors also changed a number on purpose to see the check catch it. A figure computed in conversation counts as evidence after it moves into the table: one conversational "87%" became 86% on rounding, and a prefecture's maximum became 5 alone or 6 with ties, so the report now shows both. This is the record of one project, and this guide offers it as a method to try.

## A good next step

Read one thread from question to result. Repeat one small step of it. Post what you observed. That sequence completes the chain once.

[Back to index](index.md)
