# Mapping an audit practice: where does an audit job's time go?

I was asked to record and document the audit department's whole workflow, because management could see very little of how a job moved from start to finish. Many audit jobs were running late and taking a lot of time, and management wanted to know where that time was going. I interviewed every role, drew the work across three business units as swimlane diagrams (drawings that show who does each step), and checked each problem staff raised against the department's own job records. The result was a clear map of the process and a proposal for the first phase of automation. I did the work alone, between October and November 2026.

**The headline finding:** most late jobs lost their time outside the audit work itself, before the job started or in review.

[![Cover: Mapping an audit practice, end to end. Click to watch the 1:15 walkthrough.](docs/images/video-cover.png)](https://audit-workflow-case-study.pages.dev/media/walkthrough.mp4)

🎬 **[Watch the 1:15 walkthrough](https://audit-workflow-case-study.pages.dev/media/walkthrough.mp4)** (narrated, with captions): the problem, the approach, then the solution. Also in this repo as [site/media/walkthrough.mp4](site/media/walkthrough.mp4).

> **About the data:** the firm, its people, its clients and its internal systems are not named. The demo explorer and every screenshot on this page use an invented firm. The firm's counts stay with the firm: this page shows the method and a few rounded shares.

| | |
|---|---|
| 📖 **[Read the case study](https://audit-workflow-case-study.pages.dev/)** | the full story on one page: problem, approach, evidence, proposal |
| 🖱️ **[Try the demo explorer](https://audit-workflow-case-study.pages.dev/demo/)** | the real tool, built from a fictional firm, in your browser, no login |
| 📘 **[User guide](docs/GUIDE.md)** | every view of the explorer and what it is for |
| 🛠️ **[Technical architecture](docs/ARCHITECTURE.md)** | how a draw.io file becomes a clickable website |

## By the numbers

| | |
|---|---|
| Roles interviewed | 7, from senior manager to junior staff |
| Business units mapped | 3 |
| Workflow pages | 16 |
| Steps · decisions · hand-offs (where work passes between teams) | 394 · 85 · 124 |
| Problems raised by staff | 118, each traced to who raised it |
| Job records checked | a full year |
| Problem groups | each with one root cause (the underlying reason) |
| Proposal | a 6-step order of work for Phase 1 |

## Before and now

| | Before | Now |
|---|---|---|
| **Seeing a whole job** | each team saw only its own part, in its own log | one map of 16 pages, joined by lettered hand-offs, that anyone can follow |
| **Where the process lived** | in people's heads and in separate drawing files | a website: click any step, any file, any hand-off |
| **Why jobs ran late** | opinions | 118 problems raised by staff, each checked against the department's own records |
| **Which files and systems a step uses** | unknown until someone asked | one list: every Excel file, system and chat, and every page that uses it |
| **What to fix first** | a long wish list | problem groups with one root cause each, and a suggested order of work |

## The finding

![Most late jobs lost their time outside the audit work: 38% before the job started, 14% in the audit work and 47% in review.](docs/images/finding.png)

Most late jobs lost their time outside the audit work itself: nearly half in review, and more than a third before the job started.

## How the project ran

![The six stages of the project, and the five steps used to find and rank the problems](docs/images/approach.png)

## Where the evidence came from

```mermaid
flowchart LR
  subgraph PEOPLE["From people"]
    REC["Recorded interviews<br/>and walkthroughs"]
    CHAT["Written follow-ups<br/>over chat"]
    MGR["Manager review<br/>comments"]
  end
  subgraph DATA["From the department's records"]
    JL["Job records<br/>a full year"]
    FEE["Fee records"]
    TIME["Time reports"]
  end
  MAP["Swimlane map<br/>16 pages, 394 steps"]
  PP["118 problems<br/>raised by staff"]
  REC --> MAP
  CHAT --> MAP
  MGR --> MAP
  MAP --> PP
  JL --> PP
  FEE --> PP
  TIME --> PP
  PP --> RC["Problem groups<br/>by root cause"]
```

| Source | What it gave | How it was used |
|---|---|---|
| Recorded interviews and walkthroughs | who does each step, with which file or system, and how long it takes | transcribed by two speech-to-text models; passages where they disagreed were listened to again |
| Written follow-ups | answers to gaps found while drawing | added to the drawings |
| Manager review comments | corrections to the drawings | tracked on the drawing with numbered tags, answered row by row |
| Job records | dates for every stage of every job in the year | the middle (median) number of days per stage, and the share of late jobs |
| Fee records | when each fee was confirmed | share of jobs started before the fee was agreed |
| Time reports | hours booked per stage | how much of the job is real audit work |

Only counts and medians left the firm. This page shows a few rounded shares, not the counts. No client data, recordings or transcripts are in this repository.

## The process explorer

A 16-page PDF of swimlanes is hard to use, so a Python build turns the draw.io drawings into a website. Managers can click any step, follow a job across teams one box at a time, and see every page that uses a given file or system. It is a plain website: there is no server and no database. The Python build writes ordinary files, Cloudflare Pages serves them, and the browser does the rest. The demo below is built from a fictional firm that follows the same drawing rules.

![Walking through the flow: from the big picture into the fee proposal page, one box at a time, with the YES and NO answers at each decision](docs/images/walk-through.gif)

### See the whole job

**Big picture**: every workflow page on one map, joined by the lettered hand-offs drawn on the swimlanes

<img src="docs/images/01-big-picture.png" alt="Big picture" width="860">

**Pick a page**: its steps and decisions, and the pages it comes from and goes to

<img src="docs/images/02-page-selected.png" alt="A page selected on the big picture" width="860">

**Pick a hand-off**: what passes between two teams, and where to go next

<img src="docs/images/03-hand-off.png" alt="A hand-off selected on the big picture" width="860">

### Follow a job, step by step

**Click any step**: the drawing with the real symbols: Excel files in the multi-document shape, systems as logo cylinders

<img src="docs/images/04-drawing-step.png" alt="A step selected on a drawing" width="607">

**Walk through**: one box at a time, page after page, with no scrolling or zooming

<img src="docs/images/05-walk-through.png" alt="The walk-through card" width="730">

### Find every file and system

**Files and systems**: every Excel file, document, system and chat the drawings mention

<img src="docs/images/06-files-and-systems.png" alt="Files and systems list" width="840">

**Show it on the map**: the pages that use the job log, lit up across both workflows

<img src="docs/images/08-where-a-file-is-used.png" alt="Where a file is used, on the big picture" width="860">

**Search**: pages, hand-offs, files and steps from one box

<img src="docs/images/09-search.png" alt="Search results" width="444">

### On a phone

<table>
<tr>
<td width="40%" align="center"><img src="docs/images/11-phone.png" alt="The explorer on a phone" width="320"></td>
<td>The same explorer, laid out for a small screen, here in the middle of a walk-through, so a manager can check a step away from their desk.</td>
</tr>
</table>

## Solution proposal

![Solution proposal: the biggest problem groups with their fixes, and a suggested order of work](docs/images/solution.png)

## What's in this repository

```
site/                 The public website
├── index.html        The case study page
├── media/            The 1:15 narrated walkthrough and its cover image
└── demo/             The process explorer, built from a fictional sample firm

tooling/              The code behind the project
├── explorer/         Turns draw.io swimlane drawings into the explorer website
├── examples/         The fictional sample drawings the demo is built from
├── transcription/    Cross-checks interview transcripts from two speech-to-text models
└── analysis/         Charts for the problem analysis (priority matrix, 5 Whys, fishbones)

docs/                 User guide, technical architecture and the images on this page
```

## Tech stack

| Tool | Its job here |
|---|---|
| **draw.io** | the swimlane drawings, and the page export the explorer uses |
| **Python** | reads the drawings and builds the explorer's data and pages |
| **HTML, CSS, JavaScript** | the explorer itself, with no framework and no build step |
| **Whisper and Qwen3-ASR** | two speech-to-text models, compared chunk by chunk |
| **Cloudflare Pages** | hosts the case study and the demo |
| **Claude** | an AI coding assistant that helped write and test the code |

## Confidentiality

Published with the manager's agreement, in anonymised form. This repository holds no recordings, transcripts, spreadsheets, internal documents or real drawings. The interviews, the analysis and the decisions are my own.

## Made by

**Christine Lee** (trisglenanne9)
