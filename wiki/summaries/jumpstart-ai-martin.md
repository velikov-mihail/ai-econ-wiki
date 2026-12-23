---
title: "Jump-Starting AI Agents: A Practical Quick Start for Economists (Martin)"
tags: [summary, foundations-setup, getting-started, project-folders, plain-text]
sources:
  - "[[raw/Clippings/Jump-starting AI agents - A practical quick start for economists.md]]"
date_updated: 2026-12-22
date_published: 2026-10
---

- **Author/Source**: Simon Martin (University of Vienna), GitHub repo and slides, version 0.1
- **Original**: [https://github.com/simonmartinecon/jumpstart-ai](https://github.com/simonmartinecon/jumpstart-ai) ([PDF slides](https://github.com/simonmartinecon/jumpstart-ai/blob/main/slides.pdf))

- **Key Ideas**
  - **The basics give you "maybe 90–95% of the gains."** Martin advises ignoring skills and GitHub integration at first. A $20/month plan and VS Code are enough.
  - **Project = folder.** One folder holds the literature, data, code, writing samples and output, and you return to it every session.
  - **Two control files.** `instructions.md` is the contract (scope, stages, output, style, checks) and takes 10–15 minutes to write. `status.md` logs progress. The agent reads both at the start of each session.
  - **Plain text for active work.** Use `.tex`, `.md`, `.csv` and `.do`; keep `.docx`, `.xlsx` and `.pdf` for pure inputs and final output. It is faster, uses fewer tokens and makes changes visible.
  - **No copy/paste, and script everything.** Point the agent at files and have it write into them. Every table, figure and number should come from code: change the do-file, not the table.
  - **One citation rule:** "NEVER cite (add to the .bib file) any document that is not in literature/."
  - **You stay in charge.** You should be able to explain and defend every part of the output.

- **Summary**

These short slides aim to get an economist working on their own project right after skimming them. They contrast chatbots with agents, correct two misconceptions (that coding agents are only for programmers, and only for empirical work), and present the agent as a capable research assistant that needs context and clear instructions. The model is described as strong at working with material you supply and weak at recalling facts, hence the advice to provide sources and compute in code.

The rest covers working habits: settle decisions before a long task so the agent doesn't stop midway, use it as a sparring partner, start fresh sessions because instructions fade as a chat grows, and supply writing samples to avoid generic prose. The slides were built with the same method, and the repo includes the `instructions.md` behind them. Martin presents it all as a personal take and leaves ethics, data policy and copyright out of scope.

- **Relevance to Economics Research**

This is one of the shortest usable onboarding guides in the wiki and a good handout for coauthors or students who have never used an agent. The examples are native to economics (Stata, `esttab`, LaTeX tables), and the "change the do-file, not the table" rule doubles as good replication practice. Note that `instructions.md` is Martin's own convention: Claude Code loads `CLAUDE.md` automatically, while a file with another name has to be mentioned in the prompt, as Martin does.

- **Related Concepts**
  - [[concepts/claude-md-files]]
  - [[concepts/context-management]]
  - [[concepts/reproducibility-transparency]]
  - [[concepts/citation-hallucination]]
  - [[concepts/human-in-the-loop]]

- **Related Summaries**
  - [[summaries/matray-ai-guide]]
  - [[summaries/claude-code-101-bilal]]
  - [[summaries/getting-started-economists]]
  - [[summaries/ai-project-folders]]
  - [[summaries/backman-vscode-guide]]
  - [[summaries/korinek-2023]]
