---
title: "Rethinking Claude Code Best Practices (Hallie)"
tags: [summary, claude-code-skills, long-running-sessions, permissions, hooks, verification]
sources:
  - "[[raw/Clippings/Rethinking Claude Code best practices.md]]"
date_updated: 2026-12-22
date_published: 2026-12-16
---

- **Author/Source**: Lydia Hallie (Claude Code team, Anthropic), claude.dev blog
- **Original**: [https://claude.dev/blog/rethinking-claude-code-best-practices/](https://claude.dev/blog/rethinking-claude-code-best-practices/)

- **Key Ideas**
  - **Best practice has moved from the prompt to the setup.** Sessions now run for hours, so wherever you step out of the loop something else must take over: the *model*, the *harness* (Claude Code) or the *environment* it runs in.
  - **Prune your CLAUDE.md.** Keep only what Claude can't see from the files, and give the reason for each rule. Remove folder tours, "think hard," capitalized IMPORTANT/MUST, step-by-step instructions and old fixes. Pushing newer models hard "can even work against you." `/doctor prompt-audit` finds outdated lines.
  - **"Never" in CLAUDE.md is still a request.** A rule that must hold belongs in a deny rule, a hook or a CI check.
  - **Auto mode beats tired humans.** In an Anthropic study with 1,053 testers, about 14% of people caught a planted dangerous command; auto mode blocked 89%. It lowers risk but doesn't remove it.
  - **Test for a deny rule:** "if Claude gets this wrong once, can you take it back?"
  - **Permissions decide whether a command runs; a sandbox limits what it can reach.** Cloud sessions go further by keeping your files and keys off the machine entirely.
  - **Define "done" as checks that pass or fail.** Write acceptance tests first, review them, block Claude from editing them, and run them from a Stop hook (exit code 2 sends Claude back to work).
  - **Split the roles:** a fresh agent finds problems, the working agent fixes them, and rules written beforehand decide what merges.

- **Summary**

The article goes through four jobs people used to do by hand and says what replaces each. *Steering* passes to the model, *approving* to auto mode, *checking* to tests, hooks, CI and a fresh reviewer, and *starting sessions* to an orchestrating session. Each part includes settings files, ready-to-paste prompts and a frank list of gaps. Bash deny rules match only the text of a command, for example, and the sandbox "isn't a security boundary." A long closing prompt has Claude audit a repo against the whole list.

The advice is written for software teams that use GitHub pull requests, and by the company that makes the tool. Several features mentioned (Projects, Claude Ship) are in beta or limited to certain plans, and settings change quickly, so check the documentation before copying them.

- **Relevance to Economics Research**

Most researchers don't need CODEOWNERS or cloud threads. Four ideas transfer directly. (1) Trim an old `CLAUDE.md` when you change models. (2) Add deny rules for things you can't undo, such as overwriting raw data or discarding uncommitted work. (3) Write the checks before the analysis (row counts, merge rates, known benchmark numbers, a full rebuild of the paper) and have a hook run them. (4) Have a fresh session review the result. The pruning advice also revises older guidance in this wiki that recommends long, emphatic instruction files.

- **Related Concepts**
  - [[concepts/claude-md-files]]
  - [[concepts/agent-sandboxing]]
  - [[concepts/verifying-ai-output]]
  - [[concepts/claude-code]]
  - [[concepts/human-in-the-loop]]
  - [[concepts/agentic-workflows]]

- **Related Summaries**
  - [[summaries/unhobbling-agent-harnesses]]
  - [[summaries/your-claude-md]]
  - [[summaries/claude-code-hacks]]
  - [[summaries/permissions-sandboxes-substack]]
  - [[summaries/econ-yolobox]]
  - [[summaries/verifying-llm-output]]
  - [[summaries/integration-collaboration-substack]]
