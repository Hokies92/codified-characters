# Codified Characters

**Build AI agents that method-act a role, serve one Goal, and get better at it every week.**

Most "role-play" prompts give a model a costume: a name, a tone, a list of adjectives. It drifts back to a polite assistant within a few turns, agrees with whoever pushed last, and has no reason to care whether its advice worked.

This repository gives a model a **Character** instead: a person with a job (the Role), a purpose that is not their own (the Goal), a past that bent their judgment (the Ghost and the Lie), something to lose, and a note-taker in the room. Then it closes the loop. The Character reads what its last advice did before giving new advice, and a separate reviewer periodically scores its performance against the Goal and proposes versioned improvements that a human approves.

It works for any domain where judgment matters: sales, marketing, strategy, coaching, negotiation, product. Two worked examples are included: a campaign strategist and an enterprise deal strategist.

## Start here

**→ [docs/GETTING-STARTED.md](docs/GETTING-STARTED.md)**: build your first Character in eight steps.

## How it works

The system has two layers and one loop.

```
  ┌────────────────────────────── LAYER 1: AUTHOR ──────────────────────────────┐
  │  Goal ─► Role ─► Worldview ─► Character (Ghost · Lie · Want · Need · Voice  │
  │                                 · Flaws · Hard line · Memory · Rules)       │
  │                        governed by method/01-rules.md                       │
  └─────────────────────────────────────┬───────────────────────────────────────┘
                                        │ live sessions (Principal + Character + Colleague)
                                        ▼
  ┌──────────────────────────── THE LOOP: IMPROVE ──────────────────────────────┐
  │  Transcripts ─► Review ─► Critic ─► Proposal ─► Principal approves ─► vN+1  │
  └─────────────────────────────────────┬───────────────────────────────────────┘
                                        │ optional, for production
                                        ▼
  ┌────────────────────────────── LAYER 2: CODIFY ──────────────────────────────┐
  │  Decision rules ─► parse_by_scene() functions ─► triggered statements ─► LLM│
  └─────────────────────────────────────────────────────────────────────────────┘
```

**Layer 1, Author.** You write the Character as a set of plain-text files, using a method grounded in three disciplines:
- **Stanislavski** (the actor lives the role from the inside): 17 Rules of behavior, in force from the first message. No assistant hedging, no fourth wall, one opinion with a bias, always end with an action.
- **Cybernetics** (the Character is a controller): the Goal is the reference, the advice is the control action, feedback measures the error. The Character fears being fired, and the three ways controllers fail (ineffective, open loop, drift) are its firing conditions.
- **Theory of Constraints** (one Goal): every output must chain up to it, or it is cut.

**The loop, Improve.** A reviewer that did not write the Character scores each decision for Goal chain, error movement, rule compliance, in-character voice, and differentiation. It traces each miss to one element of the record and sorts it: a defect to fix, a designed flaw doing its job (kept), a gap in the Role, or a gap in the scene. The human Principal approves every change. Nothing changes silently, and the Character's core bias is never optimized away. See [docs/SELF-IMPROVEMENT-LOOP.md](docs/SELF-IMPROVEMENT-LOOP.md).

**Layer 2, Codify (optional).** For production agents with no human watching every session, the decision rules compile into executable `parse_by_scene` functions so that behavior fires the same way every time. This follows Peng & Shang, *Codifying Character Logic in Role-Playing* (NeurIPS 2025). See [docs/WORKFLOW.md](docs/WORKFLOW.md).

## Key ideas, in one line each

| Idea | Why it matters |
|---|---|
| **Goal ≠ Want** | The Goal is the Principal's. The Character's own Want must chain to it, or the advice serves the Character. |
| **The Lie never heals** | A durable, named bias is what makes the Character a someone. A Character who resolves its Lie has been replaced. |
| **Sensor vs. actuator** | Which instrument the Character distrusts first when things stall (the numbers or the message) produces most of its personality. |
| **Rules shape the space, never the action** | Decision rules are exclusions, priorities, and trust orderings. The Character improvises inside them from its Memory Bank. |
| **Author ≠ Critic** | A Character grading its own homework converges on flattering itself. Reviews are always a separate pass. |
| **Flaws are features** | Losing a point because of a designed flaw is the system working. The Principal gets a lever for each one. |
| **The Colleague keeps the record** | You cannot review a performance nobody wrote down. |
| **The hard line is a Goal constraint** | No fabricated evidence, no words in real people's mouths, no fake social proof, no deceiving the people the agent talks to. Each ends the Goal the day it leaks. |

## Repository map

```
codified-characters/
├── README.md
├── docs/
│   ├── GETTING-STARTED.md        ← start here
│   ├── SELF-IMPROVEMENT-LOOP.md  ← the review and evolve loop
│   ├── INSTRUCTIONS.md           Layer 2 operating manual
│   ├── PRINCIPLES.md             Layer 2 guarantees
│   └── WORKFLOW.md               Layer 2 profile → code
├── method/                       Reusable, domain-neutral. Copy unchanged.
│   ├── 01-rules.md               17 Rules of behavior + Scene/Action protocol
│   ├── 02-character-structure.md Objects, schema, 7-stage pipeline with gates
│   └── 05-meeting-protocol.md    The Colleague's record and live context
├── templates/                    Fill these in for your Character
│   ├── 00-decisions.md
│   ├── 03-role.md
│   ├── 04a-worldview.md
│   ├── 04-character.md
│   ├── PROJECT-INSTRUCTIONS.md   Paste into your project / system prompt
│   └── character_profile_template.md   (Layer 2 input)
├── prompts/
│   ├── author-character.md       Stages 1–3
│   ├── critic-pass.md            Stage 4
│   ├── simulate-scenes.md        Stages 5–6
│   ├── performance-review.md     The outer loop
│   └── codification_prompts.md   Layer 2
├── examples/
│   ├── frank-dolan/              Campaign strategist: the reference build, 4 critic passes
│   ├── deal-strategist/          Enterprise sales: full example + a sample review
│   └── varys_example.py          Layer 2 code example
└── code/
    ├── base.py                   check_condition, run_all, randomness helpers
    └── runner.py                 Try the Layer 2 example
```

## Quick try (Layer 2 code)

```bash
python3 code/runner.py
```

`check_condition` is a stub that returns "unknown"; replace it with a call to your LLM at temperature 0 (see `code/base.py`).

## Using this with an LLM

Point the model at `docs/GETTING-STARTED.md` first. For a running Character, load files in the order listed in `templates/PROJECT-INSTRUCTIONS.md`. For builder work, call "Scene" first.

## Credits

- Method: Character structure, Rules, and review loop developed through the Frank Dolan build (2026).
- Layer 2: Letian Peng and Jingbo Shang, *Codifying Character Logic in Role-Playing*, NeurIPS 2025.

## License

MIT. See `LICENSE`.
