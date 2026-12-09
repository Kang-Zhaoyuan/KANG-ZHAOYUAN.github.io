---
title: Chinese Report Polishing
summary: De-AI Chinese academic writing skill and multi-agent review workflow tailored for STEM lab reports.
role: Agent workflows and technical writing
tags: [Python, Agent Skill, NLP, Technical Writing]
cover: /media/report-polishing-architecture.png?v=6
coverEn: /media/report-polishing-architecture-en.png?v=6
repo: https://github.com/Kang-Zhaoyuan/Chinese-Report-Polishing
---
## Overview
An agent skill and workflow designed specifically for Chinese STEM undergraduate lab reports, aiming to eliminate generic "AI-flavored" filler words and restore concise, rigorous, and fact-oriented technical writing.

## Architecture & Mechanisms
- **Three-tier role isolation**: An Orchestrator executes static scan scripts and coordinates workflow; a persistent Writer maintains context across iterations; and disposable Specialist Reviewers perform targeted audits.
- **Six staged review pipelines**: Progresses through overall structure, redundancy, paragraph logic, syntax & wording, paragraph structure, and text & figure duplication based on a structured error taxonomy.
- **Document parsing and optional Word typesetting**: Automated prose scanning (`check_prose.py`), Word layout engine (`word_layout_engine.py`), and layout verification (`check_layout.py`).
- **Human-in-the-loop arbitration**: Flags persistent disagreements for human review to ensure factual integrity.

The diagram above illustrates the multi-agent role isolation and six-stage review architecture.
