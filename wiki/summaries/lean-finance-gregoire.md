---
title: "Can a Computer Check Your Proof? Lean for Financial Economists (Grégoire)"
tags: [summary, finance-econometrics, lean, formal-verification, theory, proofs]
sources:
  - "[[raw/Clippings/Can a Computer Check Your Proof? Lean for Financial Economists.md]]"
date_updated: 2026-12-22
date_published: 2026-11
---

- **Author/Source**: Vincent Grégoire, Vincent Codes Finance (with a [companion video](https://www.youtube.com/watch?v=1S13Tce0Wfo))
- **Original**: [https://vincent.codes.finance/posts/lean-finance/](https://vincent.codes.finance/posts/lean-finance/)

- **Key Ideas**
  - **As AI makes proofs cheap, checking them becomes the bottleneck.** Lean is a programming language and proof assistant: if the file compiles, the proof is correct. Grégoire's analogy is "a unit test that covers the entire input space."
  - **Lean checks the proof, not the statement.** You still have to trust the kernel and *the statement of the theorem*. Verification moves the reading "from hundreds of lines of proof to a few lines of statement."
  - **Worked example:** a machine-checked proof of the one-period Kyle (1985) equilibrium, about 310 lines written by Claude Code, with downloadable files. It covers the insider's best response, Gaussian conditioning for the market maker, and the fixed point as an "if and only if."
  - **The first version compiled but proved the wrong thing.** It *assumed* the insider's condition and the price slope instead of deriving them. Lean could not catch this. Reviews by two other models (Fable 5.2 and GPT-6.2 Astra) did.
  - **Hallucinations surface immediately.** The agent called a lemma that doesn't exist, Lean rejected it, and the agent fixed it in one iteration.
  - **Mathlib has gaps that matter for finance:** Itô's lemma, Girsanov and SDEs, the multivariate linear-Gaussian toolbox and Kalman filter, HJB and optimal stopping, and econometric asymptotics beyond the one-dimensional CLT.

- **Summary**

The post opens with a tour of AI and mathematics from 2024 to 2026, explaining why nearly every major result now comes with a Lean certificate. It then argues that finance theory is a good fit for a narrower reason. Finance derivations are not deep mathematics, but they are long, tedious to check and easy to get wrong through a flipped sign, a hidden division by zero or a second-order condition that fails for some parameters. The proposed workflow is: AI writes the derivation, AI writes the Lean proof, Lean checks it, and the researcher reads the statements.

The Kyle example is annotated line by line for readers with no Lean background. Grégoire also shows what failure looks like: a false claim about posterior variance reduces to the unprovable goal `3 = 2`. The first version took well under an hour, though the correct one needed the extra review round. The limits section is candid. Continuous-time asset pricing is mostly out of reach with Mathlib alone, Lean will not check numerical solutions, proofs need maintenance as Mathlib changes, and a verified equilibrium says nothing about whether the assumptions describe a real market.

- **Relevance to Economics Research**

This is the most practical introduction to formal verification in the wiki for theorists in finance and economics. First-order conditions, fixed points, comparative statics and closed forms can be checked today in minutes or hours. Grégoire suggests a Lean proof should be the default for new derivations, especially AI-written ones, and expects Lean packages to become as normal as sharing code. The lesson of the failed first draft applies well beyond Lean: a passing check only means something if you have read what was checked, and an independent model is good at spotting the mismatch.

- **Related Concepts**
  - [[concepts/formal-verification]]
  - [[concepts/verifying-ai-output]]
  - [[concepts/llm-reasoning]]
  - [[concepts/reproducibility-transparency]]

- **Related Summaries**
  - [[summaries/vibe-research]]
  - [[summaries/vibe-research-2]]
  - [[summaries/koren-theorist-toolbox]]
  - [[summaries/theory-core-uses-markus-166-1]]
  - [[summaries/ai-creativity-markus-166-2]]
  - [[summaries/verifying-llm-output]]
