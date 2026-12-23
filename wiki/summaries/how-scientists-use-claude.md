---
title: "How Scientists Use Claude (Anthropic)"
tags: [summary, academic-research, ai-adoption, research-productivity, measurement]
sources:
  - "[[raw/Clippings/How scientists use Claude.md]]"
date_updated: 2026-12-22
date_published: 2026-11-04
---

- **Author/Source**: Johannes Hermle, Ben Jones, Lukas Althoff and coauthors, Anthropic research report
- **Original**: [https://www.anthropic.com/research/how-researchers-use-claude](https://www.anthropic.com/research/how-researchers-use-claude)

- **Key Ideas**
  - **Scale:** 207,049 research sessions on consumer plans (August–September 2026), sorted by a language model into 34 fields and 7,262 tasks from the SciNet taxonomy, plus a survey of 528 scientists.
  - **Scientists mostly use Claude to analyze data and write.** Data analysis is 33.7% of Claude sessions and 48.1% of Claude Code sessions, against 27.6% of researcher time. Writing is 32.0% of Claude sessions against 16.0% of time.
  - **The tasks they rate most important get the least use.** Ideation (4.2% and 2.1% of sessions) and data gathering (about 12%) are underused relative to time spent.
  - **Use tracks capability.** The 20% of tasks best suited to AI get two to four times the use that researcher time would predict. Capability is highly correlated (0.78) with how well a task suits reinforcement learning, meaning success is easy to verify, simulate and score quickly.
  - **Economics stands out:** it is the exception among the social sciences in having high relative use of Claude Code.
  - **Acceleration scenarios (not forecasts):** with current capabilities widely adopted, output rises from 1.35× (arts) to 2.02× (statistics). If 75% of non-physical steps were automated, economics would reach about 6×. With all of them automated, fields with little physical work reach about 15–16× and bench sciences 3–4×.
  - **Expectations:** about 40% of surveyed researchers expect AI to carry out full projects by 2030; 16% say never.

- **Summary**

The report links three measurements: what scientists use Claude for, how they spend their time, and how well AI could in principle do each task. Usage is concentrated where AI is strong, both across tasks and across fields. Health researchers use Claude less than capability alone would predict, possibly because of regulation, while text- and code-based fields use it more. Specialized tools shift the mix: on Claude Science, ideation is 8% of sessions.

The acceleration estimates use an ideas production function in which tasks are complements, so whatever AI can't do becomes the bottleneck. In the full-automation case the ceiling is set by an assumed cost (AI costs about one-sixteenth of a researcher's time per task), so the 15–16× figure largely reflects that assumption.

**Read with care:** Anthropic is studying its own product. Capability scores, time shares and session labels all come largely from LLM classifiers. The survey covers active AI users, mainly in the life and health sciences, and consumer-plan data leave out enterprise and API use.

- **Relevance to Economics Research**

This is both evidence about economists' AI use and a template for economic measurement: a task-based taxonomy, revealed usage compared with time shares, and a calibrated production function. The verifiability finding is the most useful in practice. It explains why data analysis and coding moved first and why choosing questions lags, which matches the SnyderBench result in [[summaries/snyderbench-hall]].

- **Related Concepts**
  - [[concepts/research-productivity]]
  - [[concepts/ai-adoption-academia]]
  - [[concepts/hard-vs-easy-tasks]]
  - [[concepts/automated-research]]
  - [[concepts/data-analysis-with-ai]]

- **Related Summaries**
  - [[summaries/how-scientists-use-claude-code]]
  - [[summaries/snyderbench-hall]]
  - [[summaries/ai-10x-research]]
  - [[summaries/thread-arindube]]
  - [[summaries/aiesi-post-training]]
