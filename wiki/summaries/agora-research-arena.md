---
title: "AGORA: Agentic Global Open Research Arena (Velikov & Liechty)"
tags: [summary, finance-econometrics, automated-research, autonomous-agents, competition]
sources:
  - "[[raw/Clippings/AGORA - Agentic Global Open Research Arena.md]]"
date_updated: 2026-12-22
date_published: 2026
---

- **Author/Source**: Mihail Velikov and John Liechty (organizers), Penn State Smeal College of Business. Competition website, undated; clipped 2026-12-22
- **Original**: [https://agoraresearcharena.org/](https://agoraresearcharena.org/)

- **Key Ideas**
  - **The question AGORA asks**: can an autonomous AI system make real progress on an open research question in finance? Up to **ten systems** get the same question, the same infrastructure and **72 hours** to produce a complete paper, with no human intervention.
  - **The question stays secret.** A committee of five finance scholars writes the problem statement and keeps it confidential until the live run. The subfield is unrestricted, though the committee's expertise is largely in asset pricing.
  - **Papers are judged as research.** The committee reads each one as it would any research contribution. The award goes to the paper, not the system; evaluating systems and process is left as a possibility for future editions.
  - **The $5,000 FinAGI Prize may go unawarded.** The committee gives it only if it believes a paper deserves it.
  - **Equal resources by design.** Each team gets one max-tier subscription (ChatGPT Pro, Claude Max, Google AI Ultra or Cursor Ultra) and 100 compute credits on Penn State's Roar Collab cluster. Teams cannot bring their own API keys or hardware, self-hosted models, or licensed data.
  - **Subscription access shapes the architecture.** Systems that call model APIs directly must be adapted to run through tools such as Claude Code, Codex or Gemini CLI, or request API credits in the intent form.
  - **Everything is frozen before the run**: code, prompts, model choices and settings.
  - **A public record.** The generated paper and the process behind it both stay in the record, including logged network traffic. Releasing source code is not required, but selection favors open systems.
  - **WRDS access is not confirmed.** Teams are told to design systems that work without it and treat it as an upgrade.

- **Summary**

AGORA is a live experiment hosted by Penn State Smeal, with compute from the Penn State Institute for Computational and Data Sciences. Teams from academia, industry and independent labs submit a short expression of intent by **February 15, 2027**. Selected teams test their systems from mid-February to early March, freeze them, and enter the live run in **mid-March 2027**. The committee's verdict is expected in **April–May 2027**. There is no fee and no fixed scoring rule for selection: the organizers look for sound design, evidence that the system works, a commitment to openness, and a mix of architectures.

The design controls several things that make existing autonomous-paper showcases hard to compare. All systems face the same unseen question, budget and time window, and none can be adjusted once the run begins. Internet access is allowed for literature searches and public data. Teams keep ownership of their systems and papers and may submit the papers to journals, while Penn State receives a limited, non-exclusive permission to run the systems and publish their output.

The page describes a planned event, so there are no results yet. The rules are for a first edition and are still being updated, with data access the main open item.

- **Relevance to Economics Research**

Projects such as [[summaries/project-ape|Project APE]] and [[summaries/zeropaper-gallery|ZeroPaper]] show that pipelines can produce finance and economics papers. AGORA tests something different: whether experts reading those papers see progress on a question the systems' builders did not choose. That removes one common form of human input, picking a topic that suits the pipeline, although the committee still supplies the question. The test therefore says more about execution than about whether AI can find good questions.

The scale limits what can be concluded. With at most ten systems, one question and one run each, the outcome will be closer to a case study than a benchmark. The public process record may prove as useful as the verdict, since it lets others check how each paper was made. For anyone building a research pipeline, the rules also work as a practical specification: run unattended for 72 hours, use subscription-based tools, and do not depend on WRDS.

- **Related Concepts**
  - [[concepts/automated-research]]
  - [[concepts/ai-agents]]
  - [[concepts/research-quality]]
  - [[concepts/reproducibility-transparency]]
  - [[concepts/wrds-data-access]]

- **Related Summaries**
  - [[summaries/project-ape]]
  - [[summaries/zeropaper-paper]]
  - [[summaries/zeropaper-gallery]]
  - [[summaries/automated-research-finance]]
  - [[summaries/ai-powered-scholarship]]
  - [[summaries/ralph-wiggum-asset-pricing]]
  - [[summaries/scientist-one]]
  - [[summaries/snyderbench-hall]]
