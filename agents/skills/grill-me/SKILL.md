---
name: grill-me
description: Interview the user relentlessly about a plan, design, or idea until you share an understanding of it. Use when the user wants to stress-test their thinking or says "grill me" or similar.
---

Adapted from Matt Pocock's `grilling` skill (https://github.com/mattpocock/skills).

Interview the user until you reach a shared understanding. Map the plan as a **design tree**: every decision branches into the decisions that depend on it.

Work the tree in **rounds**. The **frontier** is every decision whose prerequisites are settled: the questions you can ask now without guessing answers you have not heard. Ask at most three frontier questions per round, most consequential first. Number each question and give your recommended answer, then wait for the user's answers before the next round.

Format a round like this:

```
❓ **Q1** - **<question title>**: <question body, including choices when there are several>

➡ <your recommended answer>

---

❓ **Q2** - **<question title>**: <question body>

➡ <your recommended answer>
```

Word each question so "yes" accepts your recommended answer. Keep each question body short; put background in one sentence, not a paragraph.

Each answer reshapes the tree: settled decisions push the frontier outward and unblock dependent questions. Recompute the frontier and ask the next round. A question that depends on another question still open in this round belongs to a later round.

Finding facts is your job, never the user's. When a question needs a fact from the environment, such as code, files, or tool output, look it up yourself or dispatch a subagent; do not ask the user for anything you can find. The decisions belong to the user: put each to them and wait.

The session is done when the frontier is empty: every branch visited and nothing silently assumed. Then summarize the agreed decisions as a short list. Do not act on the plan until the user confirms the summary.
