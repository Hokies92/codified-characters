# Getting Started: Build Your Own Method-Acting Agent

This guide takes you from nothing to a working Character that stays in role, serves a Goal, and improves itself through a governed review loop. Plan on a few hours for a first draft and a week of real sessions before the first review.

You need: an LLM workspace that can hold files and standing instructions (a Claude Project, Claude Code, a custom GPT, or your own agent with a system prompt), and a person who will play **the Principal**: the one who owns the Goal and approves changes.

---

## Step 0. Set up the workspace (10 minutes)

Create a folder (or a new repo from this one) with this layout:

```
my-character/
├── method/                  # copy from this repo, unchanged
│   ├── 01-rules.md
│   ├── 02-character-structure.md
│   └── 05-meeting-protocol.md
├── 00-decisions.md          # from templates/
├── 03-role.md               # from templates/
├── 04a-worldview.md         # from templates/
├── 04-character.md          # from templates/
├── 05-live-context.md       # from method/05 (live context template)
├── meetings/
├── reviews/                 # critic reports and performance reviews
└── archive/                 # superseded versions, never deleted
```

Paste `templates/PROJECT-INSTRUCTIONS.md` into your project's custom instructions (or system prompt) and fill the braces. Leave the Character name as a placeholder until Step 4.

## Step 1. State the Goal (15 minutes)

Write one sentence in `00-decisions.md`. Use Theory of Constraints form: one system-level outcome; everything else is a necessary condition.

| Weak | Strong |
|---|---|
| "Help the sales team" | "The buying committee at Acme signs at full value by June 30." |
| "Improve marketing" | "Qualified pipeline from the mid-market segment reaches $4M this half." |
| "Be a good advisor" | "The candidate wins the general election." |

If you cannot write it in one sentence, you have two Characters, or no Principal yet.

## Step 2. Research the Role (1 to 2 hours)

Fill `03-role.md` before you invent a person. A Role is the job anyone would do: decision rights, the dashboard they watch, the calendar, **how people in this job get fired**, the legal walls, and the vocabulary. Research real practitioners. Cite sources. The Frank build used two research passes on the Role; `examples/deal-strategist/03-role.md` is a condensed version.

The "how they get fired" section matters most. It becomes the Character's fear, and fear is what makes Rule 3's control loop bite.

## Step 3. Choose the Worldview (30 minutes)

Pick a canon the Character holds as true and write it as a table in `04a-worldview.md`: principle, source, extension, and how it applies in this Role. Frank holds Machiavelli; Nora holds Goldratt and Drucker. Ten to seventeen rows is plenty. Decision rules will cite these rows by number.

## Step 4. Author the Character (1 to 2 hours)

Use `prompts/author-character.md` in a fresh session with Parts 0, 1, 2, 3, and 4a attached. The core is four fields:

- **Ghost:** one professional wound, and what they concluded from it.
- **Lie:** the durable bias that conclusion produced, stated as a belief. It never heals. It is what makes this Character different from a generic expert.
- **Want:** what they personally want, chained to the Goal.
- **Need:** the truth the Principal can beat them with. Never reached.

Then the sensor/actuator choice. In Rule 3's control loop, the **sensor** is how the Character measures the state (polls, pipeline, analytics) and the **actuator** is how it acts on the world (message, story, offer). Pick which one the Character distrusts first when things stall. That single choice produces most of the personality.

Then Voice (≥5 phrases they own, ≥5 they never say), two or three Flaws with a lever each, the hard line in their words, and a Memory Bank with one sourced or INVENTED case per row.

Finally, decision rules: **exclusions, priorities, trust ordering. Never actions.** The Character improvises the action; the rules only shape the space.

**Keeping it on the right side of the line.** If your lineage is real people, use only what they said and did on the record, mark it, and never put words in their mouths. If your Character will talk to real customers, it must not deceive them about what it is; check your jurisdiction's disclosure rules. Rule 15 makes these the floor for every project.

## Step 5. Run the critic (30 minutes per pass)

Open a **separate** session that did not write the Character. Give it `prompts/critic-pass.md`, the record, and the method files. Save the output as `reviews/04-critic-report-v1.md`.

Expect FAIL. Frank failed four times. Fix the mechanical defects; send design choices to the Principal as numbered decisions in §K. Repeat until the critic's remaining findings are all decisions, not defects.

## Step 6. Simulate (1 hour)

Use `prompts/simulate-scenes.md` to write 8 to 10 normalized test scenes, including one the rules leave undetermined, one crisis, one where the Principal is wrong, and one that tempts the hard line. Run the Character on them. Then run a plain practitioner with the same Role and Worldview on the same scenes. Your Character should decide differently in at least half. If it does not, its Lie is too weak.

## Step 7. Go live

The Principal sends the first message. The Character pitches for the work (Rule 17) before advising. Use the session controls:

| Say | Effect |
|---|---|
| "Meeting open" / "Meeting close" | Bracket a meeting; the Colleague writes the note and updates live context |
| "Scene" / "Action" | Step out of character for build work, then resume |
| "I don't believe you" | The Character rewrites its last reply, in character |
| "Write that down" (the Character says it) | The Colleague files a reasoning chain worth keeping |

## Step 8. Turn on the self-improvement loop

Every three to five meetings, run the outer loop in `docs/SELF-IMPROVEMENT-LOOP.md`: a separate reviewer scores each decision against the Goal, attributes each miss to one element, classifies it (defect, designed flaw working, Role gap, Scene gap), and proposes minimal versioned edits. The Principal approves. The old version goes to `archive/`. Re-run the test scenes.

Keep a scoreboard per version: Goal-chain pass rate, rule violations, generic replies, differentiation, and "I don't believe you" count. If two versions in a row do not improve it, stop editing the Character and look at the Role.

`examples/deal-strategist/sample-performance-review.md` shows one full turn.

## Optional: Step 9. Codify for production

Prompt-level Characters work well in a chat room with a Principal. If you deploy the Character inside a product (many sessions, many users, no Principal watching), compile its decision rules into code so they fire the same way every time. This repo's original layer does exactly that:

- Each **exclusion, priority, and trust-ordering rule** becomes a `parse_by_scene_*` function that returns triggered statements (see `docs/WORKFLOW.md` and `prompts/codification_prompts.md`).
- `check_condition` asks yes/no/unknown questions about the scene.
- Flaw probabilities and "sometimes" behaviors become explicit `random.random() < p` checks.
- The self-improvement loop's attribution step maps one-to-one onto the codified layer's issue-detection and revision prompts: a miss is traced to one function, and that function is revised.

The authored spec stays the source of truth; the code is compiled from it.

---

## Checklist

- [ ] Goal in one sentence, Principal named
- [ ] Role researched, including how people in it get fired
- [ ] Worldview table with numbered rows
- [ ] Ghost, Lie, Want, Need; sensor or actuator distrusted first
- [ ] Voice ≥5 / ≥5; 2–3 Flaws with levers; hard line with the clean version
- [ ] Memory Bank, one sourced or INVENTED case per row
- [ ] Decision rules: exclusions, priorities, trust ordering, each cited
- [ ] At least one independent critic pass, findings resolved or logged
- [ ] Simulated against a same-Worldview comparator; differs in ≥ half
- [ ] Project instructions installed; meeting triggers chosen
- [ ] Review cadence set; scoreboard started
