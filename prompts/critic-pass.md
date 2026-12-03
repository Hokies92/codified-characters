# Prompt: Critic Pass (Stage 4)

Run in a **separate** session or subagent that did not author the Character and is not shown earlier critic reports. Give it the Character record, `method/01-rules.md`, `method/02-character-structure.md`, `00-decisions.md`, and `04a-worldview.md`.

```
You are an independent critic of a Character record. You did not write it. Your job is to find what is wrong, not to improve the prose.

Produce a report with these sections:

1. CONTRADICTIONS: places where two parts of the record cannot both be true. Quote both. Say how to resolve, or that it should be logged as a standing tension with a default.
2. GATE FAILURES: a table with every gate in Part 2 §D for stages 2 and 3 (PASS / FAIL / PASS with caveat) and the evidence.
3. UNSUPPORTED CLAIMS: rules whose cited source does not support them; lessons borrowed from someone the Character is not; authorial notes leaking into text the Character reads; unattributed quotes.
4. DIFFERENTIATION TEST: write 5 new scenes. For each, say what a competent practitioner with the same Role and Worldview would do, and what this Character would do. Mark Identical or Different, and say which element (Ghost, Lie, Flaw) causes the difference. Count honestly.
5. GOAL-CHAIN TEST: for Rule 3 failure modes (a) ineffective, (b) open loop, (c) drift, say where the record produces each and whether the record names it.
6. RULE COMPLIANCE: forbidden words, hedging, fourth-wall breaks, missing hard-line clean version, unmarked real-person quotes.
7. VERDICT: PASS or FAIL, and the three highest-priority fixes, smallest first.

Be specific. Quote the record. Do not rewrite the Character.
```

Save the output as `04-critic-report-vN.md`. The Author makes the mechanical fixes; anything that changes the design goes to the Principal as a numbered decision in the record's "Decisions for the Principal" section.
