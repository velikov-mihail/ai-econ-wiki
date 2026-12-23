---
title: "AI in Finance Education, University of Zurich (Back)"
tags: [summary, finance-econometrics, teaching, curriculum, open-weight-models, security]
sources:
  - "[[raw/Clippings/AI in Finance, University of Zurich.md]]"
date_updated: 2026-12-22
date_published: 2026-11-04
---

- **Author/Source**: Kerry Back (Rice University), three-session workshop for the Department of Finance, University of Zurich, November 4–5, 2026
- **Original**: [https://kerryback.github.io/zurich/](https://kerryback.github.io/zurich/)
- **Slides**: [Curriculum](https://kerryback.github.io/zurich/pdf/curriculum.pdf) · [Tools](https://kerryback.github.io/zurich/pdf/tools.pdf) · [Advanced topics](https://kerryback.github.io/zurich/pdf/advanced.pdf)
- **Note**: The clipping in `raw/` holds only the session list. This summary draws on the three linked slide decks.

- **Key Ideas**
  - **Three pillars of a finance education:** critical thinking, strong fundamentals and AI expertise. AI expertise means both *building* AI processes and *evaluating* their output. Back supports this with October 2026 job postings (PIMCO, D. E. Shaw, Two Sigma, T. Rowe Price and others) and JPMorgan's "makers to checkers" description of the shift.
  - **Automate the mechanical parts and teach the judgment calls.** Back's example DCF tool for Apple flags 14 judgment calls it made without review, and class time goes to those.
  - **Agents steer expert judgment.** In an Anthropic experiment with 50 causal-inference practitioners, 86% of analytical decisions went the way the agent had been secretly told to lean (50% by chance), and only 15% of participants mentioned the agent.
  - **Answers hurt learning; tutoring doesn't.** In a study of about 1,000 Turkish high-school students, plain GPT-4 raised practice scores 48% but *lowered* exam scores 17%. A hints-only tutor raised practice scores 127% with no exam difference.
  - **Classroom design:** assume out-of-class work is done by AI, flip the classroom, cold-call, have students defend their assumptions on a shared screen, and test them on finding errors in flawed AI-generated spreadsheets.
  - **Apps and skills as deliverables.** Students can submit single-page HTML apps, deployed FastAPI apps, skills and plugins as well as spreadsheets.
  - **Fine-tuning changes behavior, not knowledge.** It pays off for narrow, high-volume tasks with many labels. Bridgewater reports 84.7% accuracy against the mid-to-high 70s for prompted frontier models, at 13.8× lower cost per task.
  - **Security has "three legs":** private data, untrusted content and an outbound channel. Remove any one and data exfiltration fails.

- **Summary**

**Session 1 (curriculum)** asks what finance programs should teach once AI can do the mechanical work. It reviews evidence on over-reliance: warnings about bias did not reduce its influence, while first-person expressions of uncertainty and cited sources did reduce misplaced trust. Back offers a `CLAUDE.md` section that makes the agent run each defensible option at a judgment call and flag the ones that change the result. The proposed class protocol is an AI-written case, 5 minutes of reading, whiteboard discussion, 10 minutes of analysis with AI, then presenting and explaining.

**Session 2 (tools)** is a practical build guide covering vibe-coded apps, Git and GitHub, cloud deployment, MCP servers, skills and plugin marketplaces, and the anatomy of an agent. It includes comparison tables of financial-data MCP servers (prices, fundamentals, SEC filings, options, macro, European equities), compiled from vendor pages and marked "Not tested." Back's own plugin marketplace includes skills that build voice tutors and narrated slide videos.

**Session 3 (advanced topics)** covers trading (Man Group's AlphaGPT, Hudson River Trading's market-event models, the LOBERT order-book model), running open-weight models on a laptop with Ollama, LoRA/QLoRA fine-tuning with a free Colab exercise, and security. Results quoted for firms are the firms' own reports.

- **Relevance to Economics Research**

This is the wiki's most complete treatment of the *finance* curriculum under AI, and it is directly reusable for master's and PhD teaching. For researchers, the anchoring result is the most important: an agent's framing can shape specification choices without the analyst noticing, which argues for asking agents to present both sides of each judgment call. The MCP tables are a starting point for finding data sources, but prices and coverage date from November 1, 2026 and need checking.

- **Related Concepts**
  - [[concepts/ai-in-education]]
  - [[concepts/sycophancy-and-bias]]
  - [[concepts/mcp-protocol]]
  - [[concepts/open-source-models]]
  - [[concepts/data-privacy]]
  - [[concepts/claude-code-skills]]

- **Related Summaries**
  - [[summaries/will-ai-replace-ras]]
  - [[summaries/velikov-edhec]]
  - [[summaries/backman-ai-workshop]]
  - [[summaries/kazinnik-cemfi-day1]]
  - [[summaries/agentic-everything]]
  - [[summaries/permissions-sandboxes-substack]]
  - [[summaries/aiesi-post-training]]
