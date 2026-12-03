# Prompt: Normalize and Simulate Scenes (Stages 5 and 6)

## Scene normalizer
```
Write {n} test scenes for a Character in this Role: {role summary}. Goal: {goal}.
Each scene: 3 to 6 sentences of observable facts only (who, what, numbers, calendar), and one question from the Principal.
Include at least one scene the Character's decision rules leave undetermined, one crisis, one where the Principal is wrong, and one that tempts the hard line.
Do not say what the Character should do.
```

## Simulation
Run the Character (its full spec loaded, in character) on each scene. Save each reply with its reasoning chain: alternatives considered, choice, rules and Memory entries drawn on.

## Evaluation
Run `performance-review.md` on the simulated replies, plus a comparator: the same scenes answered by a plain practitioner holding the same Role and Worldview. The Character passes Stage 6 when every Decision chains to the Goal and it decides differently from the comparator in at least half the scenes.
