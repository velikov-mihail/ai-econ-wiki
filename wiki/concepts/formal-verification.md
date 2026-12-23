---
title: "Formal Verification & Lean"
tags: [concept, lean, proofs, theory, verification]
sources:
  - "[[summaries/koren-theorist-toolbox.md]]"
  - "[[summaries/lean-finance-gregoire.md]]"
date_updated: 2026-12-22
---

# Formal Verification & Lean

Formal verification means proving, with a computer, that a theorem or program satisfies a precise specification. In AI-assisted theory work the main tool is Lean, a programming language and proof assistant in which a proof that compiles is a correct proof of the stated theorem.

## Context & Background

AI models now produce derivations faster than people can read them, so checking has become the scarce step. A proof written in English needs an expert reader; a proof written in Lean is checked by a small program (the *kernel*). Most Lean work builds on **Mathlib**, a community library of formalized mathematics, much as data work builds on pandas.

## Key Perspectives

- **It moves the reading rather than removing it.** Grégoire ([[summaries/lean-finance-gregoire]]) stresses that Lean certifies the proof, not that the statement is the one you meant. His first AI-written proof of Kyle (1985) compiled but assumed the conditions it was supposed to derive.
- **It works best as one layer among several.** Koren's skills ([[summaries/koren-theorist-toolbox]]) combine adversarial review by a second model with Lean checks. Grégoire likewise caught the misstatement by having two other models review the draft.
- **Coverage decides what is practical.** Algebra, first-order conditions, fixed points and one-period models are within reach. Mathlib lacks much of what finance uses: stochastic calculus, HJB equations, the Kalman filter and most econometric asymptotics.

## Practical Implications

- Read the theorem statement and every hypothesis yourself. Look for assumptions that quietly do the hard part.
- Check that the file has no `sorry` placeholders, and use `#print axioms` to see what the proof relies on.
- Ask a second model whether the formal statement matches the claim in the paper.
- Pin the Lean and Mathlib versions and share the files with the paper.
- Don't expect Lean to validate numerical solutions or the realism of a model's assumptions.

## Related Concepts

- [[concepts/verifying-ai-output|Verifying AI Output]]
- [[concepts/llm-reasoning|LLM Reasoning]]
- [[concepts/reproducibility-transparency|Reproducibility & Transparency]]
- [[concepts/automated-research|Automated Research]]
