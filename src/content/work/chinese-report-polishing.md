---
title: Chinese Report Polishing
summary: A six-stage agent workflow for drafting and reviewing Chinese STEM lab reports.
role: Agent workflows and technical writing
tags: [Python, Agent Skill, Technical Writing]
cover: /media/report-polishing-architecture.en.png
coverZh: /media/report-polishing-architecture.zh.png
repo: https://github.com/Kang-Zhaoyuan/Chinese-Report-Polishing
---
## Overview

An agent skill for drafting and reviewing Chinese science and engineering lab reports. It checks the source instructions, code, and run data, then reviews the report through six stages: overall structure, redundancy, paragraph logic, syntax and wording, paragraph structure, and text–figure consistency. Word formatting is optional.

## Workflow

- **Three-tier roles**: an orchestrator verifies materials and coordinates each stage; a persistent writer-refiner maintains the draft and review records; a specialist reviewer independently audits each review round.
- **Six sequential review stages**: the workflow moves from macro-level requirements to redundancy, logic, wording, paragraph organization, and figure–text consistency.
- **Document tooling**: Python scripts parse Word documents, extract text, run stage-specific scans, and export visual assets for figure review. Optional tools apply and check Word layout rules.
- **Human arbitration**: unresolved disagreements on the same issue are frozen for human judgment after two review rounds.
