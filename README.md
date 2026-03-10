# AI-Supported 6th Grade Science Learning

## Intention

This repo is a practical experiment in using AI to support real school learning from real curriculum files.

Many schools are still not fully embracing AI in day-to-day teaching and learning. This project takes the opposite approach: it treats AI as a careful study partner that can organize materials, explain difficult ideas, quiz adaptively, and help parents or students move faster than a static worksheet-only workflow.

The goal is not to replace teachers or curriculum. The goal is to:

- stay grounded in the actual school unit materials
- make learning more interactive and adaptive
- give students richer feedback than ordinary homework usually provides
- let parents use local files and AI together in a structured way

## What This Repo Does

This folder turns a downloaded 6th grade science course bundle into an AI-assisted learning workspace.

It currently includes:

- downloaded Everett Public Schools / OpenSciEd science materials in [`downloads/`](./downloads)
- a standalone adaptive quiz for Unit 6.1 in [`light-matter-quiz.html`](./light-matter-quiz.html)
- a local Codex skill for science tutoring in [`.codex-local/skills/science-coach/SKILL.md`](./.codex-local/skills/science-coach/SKILL.md)
- a local agent definition for that skill in [`.codex-local/skills/science-coach/agents/openai.yaml`](./.codex-local/skills/science-coach/agents/openai.yaml)

This repo is essentially doing three things:

1. collecting curriculum assets locally
2. converting those assets into interactive learning experiences
3. defining an AI workflow that can teach, quiz, and assess from those same local materials

## Why This Matters

Traditional school workflows often look like this:

- read a packet
- answer fixed questions
- wait for grading

This repo explores a different workflow:

- inspect the real unit materials
- explain the phenomenon behind the lesson
- ask adaptive questions
- detect misconceptions
- give immediate reasoning-based feedback
- stretch the student when they are ready

That is the core value of AI here: not just answering questions, but building a responsive learning loop around the curriculum.

## Repository Layout

```text
.
├── README.md
├── light-matter-quiz.html
├── downloads/
│   ├── 01-everett-middle-school-course-catalog-2026-27.pdf
│   ├── 02-openscied-middle-school-scope-sequence.pdf
│   ├── 6.1/
│   ├── 6.2/
│   ├── 6.3/
│   ├── 6.4/
│   ├── 6.5/
│   ├── 6.6/
│   └── README.md
├── viewer/
│   ├── bundle.js
│   ├── course-data.js
│   └── files/
└── .codex-local/
    └── skills/
        └── science-coach/
            ├── SKILL.md
            ├── agents/
            │   └── openai.yaml
            └── references/
```

## Skills And Agents In This Folder

There is currently one local skill and one local agent config in this repo.

### 1. `science-coach` skill

Path:

- [`.codex-local/skills/science-coach/SKILL.md`](./.codex-local/skills/science-coach/SKILL.md)

Purpose:

- personalized science tutoring from local curriculum files
- unit planning
- adaptive quizzing
- safe home-experiment prompting
- mastery checks
- parent summaries

What it is designed to do:

- inspect local PDFs, HTML unit pages, handouts, and lesson files first
- extract the storyline and major concepts of a unit
- teach through prediction, evidence, reasoning, and explanation
- quiz adaptively instead of asking only fixed questions
- separate curriculum-core ideas from optional enrichment
- end with next steps and a short mastery summary

Good example prompts for this skill:

- `Use $science-coach to start Unit 6.1 from this folder.`
- `Use $science-coach to quiz on Light & Matter.`
- `Use $science-coach to make a parent summary for Unit 6.1.`
- `Use $science-coach to create a safe home experiment for this unit.`

### 2. Local `openai` agent config

Path:

- [`.codex-local/skills/science-coach/agents/openai.yaml`](./.codex-local/skills/science-coach/agents/openai.yaml)

Purpose:

- provides the display name and default prompt wiring for the `science-coach` skill
- acts as a lightweight launcher/config layer for the skill

Current behavior:

- display name: `Science Coach`
- short description: `Start a science unit end-to-end`
- default prompt: start from local materials, diagnose, teach, enrich carefully, suggest safe experiments, quiz adaptively, and summarize mastery

### 3. Skill reference files

Paths:

- [`.codex-local/skills/science-coach/references/session-modes.md`](./.codex-local/skills/science-coach/references/session-modes.md)
- [`.codex-local/skills/science-coach/references/mastery-rubric.md`](./.codex-local/skills/science-coach/references/mastery-rubric.md)
- [`.codex-local/skills/science-coach/references/experiments.md`](./.codex-local/skills/science-coach/references/experiments.md)

Purpose:

- define session modes such as teach / quiz / lab / parent-summary
- define how mastery is judged
- keep experiment suggestions safe and structured

## How To Use This Repo

### Open the quiz directly

The quiz is self-contained.

Open:

- [`light-matter-quiz.html`](./light-matter-quiz.html)

What it does:

- quizzes Unit 6.1 Light & Matter
- gives immediate feedback
- explains what was correct and what was not
- includes an adaptive challenge ladder with harder questions

### Use the local curriculum files

Browse:

- [`downloads/`](./downloads)

This contains the source PDFs and unit pages that the AI workflow can read from.

### Use the science skill with Codex

If you are using Codex with local skills enabled, point it at this folder and ask for things like:

- `Use $science-coach to teach Unit 6.1 from this repo.`
- `Use $science-coach to continue from the downloaded science folder.`
- `Use $science-coach to run an adaptive review on Light & Matter.`
- `Use $science-coach to build a 3-session study plan from these files.`

## Design Principles

This repo is built around a few simple rules:

- curriculum first, AI second
- explanation over memorization
- adaptive difficulty over one-size-fits-all worksheets
- immediate feedback over delayed correction
- safe experiments only
- parent visibility into progress

## Current Status

Implemented:

- local science content archive
- Unit 6.1 standalone quiz
- adaptive harder questions on the same unit
- local science tutoring skill
- local agent configuration for that skill

Natural next steps:

- add more unit quizzes for 6.2 to 6.6
- connect quiz results to a saved mastery history
- add parent dashboards or student progress reports
- add guided lesson sessions that use the `science-coach` skill end-to-end

## Notes

- This repo is a learning/tooling workspace, not an official school repository.
- The AI layer here is meant to augment curriculum, not replace teacher judgment.
- The strongest use case is parent-supported or self-directed learning from real school materials.
