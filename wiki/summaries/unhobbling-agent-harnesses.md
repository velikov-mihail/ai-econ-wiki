---
title: "Unhobbling Agent Harnesses (Martin)"
tags: [summary, ai-agents, harness-design, prompt-engineering, cost]
sources:
  - "[[raw/Clippings/Unhobbling agent harnesses  claude.dev Blog.md]]"
date_updated: 2026-12-22
date_published: 2026-12-08
---

- **Author/Source**: Lance Martin (Anthropic), claude.dev blog
- **Original**: [https://claude.dev/blog/unhobbling-agent-harnesses/](https://claude.dev/blog/unhobbling-agent-harnesses/)

- **Key Ideas**
  - **Structure that helped older models can hobble newer ones.** The right amount of harness (instructions, tools, budgets and checks around the model) shifts with each release.
  - **Verification rituals add cost without benefit.** Telling Opus 5.5 to re-check each order after a refund raised cost about 23% with no gain. A reviewer on *every tool call* raised it about 89%.
  - **Check finished work instead,** against clear completion criteria, and send specific failures back with a retry limit.
  - **Give goals and reasons, not steps,** unless the order or completeness of steps matters. Claude Code removed over 80% of its system prompt for newer models with no measurable loss on coding evaluations.
  - **Prefer general tools** (shell, SQL) to many narrow ones, and offer sub-agents rather than requiring them. Forced delegation raised cost about 55%.
  - **Show real limits.** With a visible 6,000-token budget, the agent finished only 41% of late tasks, against 100% with 40,000. Showing elapsed time helps it pace the work.
  - **Drop the boosters.** "Be extra careful" raised cost 11%. Use the effort setting instead of IMPORTANT, MUST and CRITICAL.

- **Summary**

The article groups common mistakes into three types: patching weaknesses the model no longer has, telling it how to solve a problem, and hiding or distorting information about time and budget. Each comes with a recommended replacement. It also introduces audit commands: `/doctor prompt-audit` for a Claude Code setup, and `/claude-api prompt-audit` and `/claude-api harness-audit` for custom agents.

Most of the numbers come from Anthropic's own toy support-desk benchmark, and the audit test used problems the authors planted themselves, which they call illustrative. The advice is specific to recent Claude models. The authors recommend running your own before-and-after evaluation.

- **Relevance to Economics Research**

For researchers with a `CLAUDE.md`, skills or a multi-agent pipeline built a year ago, this is a prompt to simplify and re-test. It should not be read as "stop verifying." What it removes is *self-checking instructions and mid-task reviews*, while it keeps checks on finished work. Independent review, replication in a second language and reading the output yourself (see [[concepts/verifying-ai-output]]) address a different problem: whether a result is right for your question. Benchmarks with known answers don't measure that.

- **Related Concepts**
  - [[concepts/agentic-workflows]]
  - [[concepts/claude-md-files]]
  - [[concepts/multi-agent-systems]]
  - [[concepts/prompt-engineering]]
  - [[concepts/cost-and-budget]]

- **Related Summaries**
  - [[summaries/rethinking-cc-best-practices]]
  - [[summaries/agents-vs-skills]]
  - [[summaries/prompts-swarms-markus-166-4]]
  - [[summaries/bitter-lesson]]
  - [[summaries/cost-reality]]
