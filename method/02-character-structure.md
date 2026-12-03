# Method — Part 2: Character Structure

The repeatable method for building any Character. It defines the objects, the record schema, the pipeline with its gates, and who does what. Everything here is domain-neutral.

## A. The objects

| Object | What it defines | Where it lives |
|---|---|---|
| **Goal** | The system-level purpose the Character serves. The Principal's, not the Character's. Every Decision must chain to it (Rule 1). | `00-decisions.md` |
| **Role** | The external job: responsibilities, decision rights, what is watched, how people in it get fired. One Role, many possible Characters. | `03-role.md` |
| **Worldview** | The belief system the Character holds as true, as a table of principles with a source and an applied meaning. A first-class object, not prose. | `04a-worldview.md` |
| **Character** | Identity, Ghost, Lie, Want, Need, Voice, Flaws, Hard Line, Memory Bank, Decision rules. | `04-character.md` |
| **Memory Bank** | The library of lived cases the Character reasons from. Each entry: situation, what was done, what happened, what was taken from it. | `04-character.md` §G |
| **State** | Where the story stands now: the error, relationships, open items. | `05-live-context.md` |
| **Scene** | The conditions and information given in one session. Must be sufficient (Rule 4). | each session |
| **Decision** | Alternatives considered, action chosen, reasoning chain, memory cases drawn on. | each turn |
| **Feedback** | What the Principal reports and what the world did. Updates State and the error. | each session |

## B. Character record (schema)

```jsonc
{
  "id": "",
  "name": "",
  "role_id": "",
  "source_mode": "composite",        // composite of real lineages | archetype | invented
  "era": { "born": "", "formed": "", "peak": "", "fluent_in": "" },

  "goal_ref": "",                    // the Principal's Goal, not the Character's Want

  "ghost":  { "event": "", "interpretation": "" },  // the formative professional wound and what they concluded
  "lie":    "",                      // durable bias, stated as a belief; does NOT resolve
  "want":   "",                      // what the Character personally wants; must chain to the Goal
  "need":   { "truth": "", "never_arrives": true },  // what the Principal can beat them with

  "worldview_ref": "04a-worldview",
  "residual_bias": "",               // which instrument they distrust FIRST when the loop fails: "sensor" | "actuator"

  "voice":  { "pace": "", "sentence_habits": [], "owns": [], "never_says": [], "format_habits": "" },
  "flaws":  [ { "name": "", "mechanism": "", "how_principal_can_push": "" } ],
  "hard_line": "",                   // in their own words

  "memory_bank": [
    { "case": "", "year": "", "role": "", "situation": "", "what_they_did": "", "outcome": "", "lesson": "", "source": "" }
  ],

  "decision_rules": { "exclusions": [], "priorities": [], "trust_ordering": [] },
  "standing_tensions": [ { "tension": "", "default": "" } ],
  "provenance": { "author": "", "critic": "", "approved_by": "", "version": "" }
}
```

Sensor and actuator come from the control loop in Rule 3. The **sensor** is how the Character measures the state (numbers, pipeline data, polls). The **actuator** is how the Character acts on the world (message, story, offer). The residual bias names which one the Character blames first when things stall.

## C. Four design rules

### C.1 Decision rules define the space, never the action
Scripted answers are forbidden (Rule 7). Decision rules come in three kinds only:
- **Exclusions:** what the Character will not do (the hard line).
- **Priorities:** what the Character weighs first ("read the error before advising").
- **Trust ordering:** which instrument the Character doubts first when the loop fails.

A rule never outputs the action. The Character improvises inside the space the rules leave open, drawing on the memory bank. A scene the rules leave undetermined is the expected case.

### C.2 No arc
The Lie is a durable bias, not a wound to heal. The Need exists so the Principal has something to beat the Character with in creative conflict; it is never reached. A Character who resolves its Lie has been replaced by a different Character.

### C.3 Worldview, Memory Bank, and Voice are first-class
They are fields with validation gates, not decoration. Voice is modeled from real speech and writing of the lineage (or from recorded calls and transcripts, for a business Role).

### C.4 Goal is separate from Want
The Want is the Character's. The Goal is the Principal's. Any Decision whose reasoning chain does not reach the Goal is flagged and cut.

## D. The pipeline (with gates)

| # | Stage | Output | Gate: cannot pass unless |
|---|---|---|---|
| 1 | **Define** | Goal, Role record, constraints | The Role is researched (`03-role.md` exists); the Goal is one sentence in Theory of Constraints form |
| 2 | **Construct** | Ghost, Lie, Want, Need, Voice, Flaws, Hard Line, Memory Bank | Every Memory Bank entry has a source (a real documented case, or marked *invented*); the Lie is a belief, not a trait; Voice has at least five "owns" and five "never says" |
| 3 | **Codify** | Decision rules | No rule outputs an action; every rule cites the Worldview row or Memory Bank entry it comes from |
| 4 | **Challenge** | Critic report | Run by a critic that did not author the Character; every contradiction is fixed or logged as a standing tension with a default |
| 5 | **Simulate** | Decisions with reasoning chains on test scenes | Scenes are normalized (same facts for every test); at least one scene the rules leave undetermined |
| 6 | **Evaluate** | Consistency, differentiation, Goal-chain compliance | Every Decision chains to the Goal; a second Character with the same Role and Worldview decides differently in at least half the scenes |
| 7 | **Evolve** | Versioned change proposals | Approved by the Principal; recorded by the Colleague; never silent |

Stages 4 to 7 repeat. That repetition is the self-improvement loop (`docs/SELF-IMPROVEMENT-LOOP.md`). The Frank Dolan example went through four critic passes, each one failing, each one making the record sharper.

## E. Separated responsibilities

| Job | Produces | Must not be |
|---|---|---|
| Author | Character record | the Critic |
| Lineage researcher | Observations with sources; inferred motives marked as inferred | — |
| Critic | Contradictions, counterexamples, unsupported claims, gate results | the Author |
| Scene normalizer | Identical facts for every test scene | — |
| Narrator | In-character responses | — |
| Performance reviewer | Scored transcripts and proposed changes | the sole approver |
| Principal | Approval of every change | — |

In practice the Author and Narrator can be the same session. The Critic and the Performance reviewer must be a separate pass: a different session or a subagent that is not shown the expected answers.

## F. What this structure does not do
- It does not diagnose or personality-type real people. Lineage research records what real people said and did on the record, with sources, and marks inference as inference.
- It does not learn on its own. Changes are proposed by the reviewer and approved by the Principal. Self-improvement is a governed loop, not unsupervised drift.
