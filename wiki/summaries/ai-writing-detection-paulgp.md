---
title: "How Do We Know If Writing Is AI? (Goldsmith-Pinkham)"
tags: [summary, academic-research, ai-writing, ai-detection, measurement]
sources:
  - "[[raw/Clippings/How do we know if writing is AI?.md]]"
date_updated: 2026-12-22
date_published: 2026-09-10
---

- **Author/Source**: Paul Goldsmith-Pinkham, via Substack
- **Original**: [https://paulgp.substack.com/p/how-do-we-know-if-writing-is-ai](https://paulgp.substack.com/p/how-do-we-know-if-writing-is-ai)
- **Code**: [econ-ai-detector](https://github.com/paulgp/econ-ai-detector), an economics-specific detector

- **Key Ideas**
  - **Almost 50% of arXiv economics papers and roughly 25% of NBER working papers** have at least one ~300-word window classified as AI. The data run from January 2022 to mid-August 2026.
  - **The placebo works.** Almost no 2022 papers are flagged, which suggests a low false positive rate.
  - **Growth took off in 2025,** alongside agentic tools rather than the original ChatGPT.
  - **Whole-paper AI is rare.** About 6% of arXiv papers have every sampled window flagged, and only a tiny share at NBER.
  - **Venue matters more than field.** There is no obvious story across fields. In a sample of 200 published papers a year from top journals, only one 2025 paper had a flagged window.
  - **Flagged prose is harder to read,** mainly because of longer words. Telltale words include *clarifies* (12× baseline) and *institutional* (6×).
  - **Detectors should not be used in the publication process.** A detection score is a crude proxy for whether an argument is true or was checked.

- **Summary**

Goldsmith-Pinkham treats AI detection as a classification problem and explains how the commercial detector Pangram works: it trains on human text paired with "synthetic mirrors" written by an LLM, adds back the cases it gets wrong, and sets a conservative cutoff. The analysis then classifies every NBER working paper and arXiv economics paper since 2022, using the introduction and one randomly chosen section of each.

The estimates are probably conservative, because the detector is tuned to avoid false positives. A newer version, Pangram 4, which also looks for AI *assistance*, flags over 50% of a sample of recent NBER papers. Other caveats: AI writing is a spectrum rather than a yes/no label, only part of each paper is sampled, and Pangram supplied $5,000 in API credits, which the author discloses.

- **Relevance to Economics Research**

This is the wiki's best measurement of how far AI writing has spread in economics, and a good teaching example of classification trade-offs with a placebo period. The author's reason for caring is verification rather than style: writing out an argument forces the author to check it, and generated text moves that effort to afterwards, when it may not happen. The post is the source for the 25–50% figure quoted in [[summaries/ai-journals-submissions]].

- **Related Concepts**
  - [[concepts/ai-writing]]
  - [[concepts/text-as-data]]
  - [[concepts/verifying-ai-output]]
  - [[concepts/ai-adoption-academia]]

- **Related Summaries**
  - [[summaries/published-ai-papers-paulgp]]
  - [[summaries/ai-journals-submissions]]
  - [[summaries/writing-thinking-ai-assistance]]
  - [[summaries/writing-thinking-markus-162-5]]
  - [[summaries/integration-collaboration-substack]]
  - [[summaries/teaching-ai-your-voice]]
