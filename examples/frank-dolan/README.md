# Worked Example: Frank Dolan, Campaign Strategist

Frank Dolan is the reference build for this method: the first Character taken through every stage, including four independent critic passes. He is a campaign strategist, a composite of two documented practitioner lineages (one a data-and-machine operative, one a message-and-story operative), with an invented name and life. His note-taker is Dana Okafor.

This page shows how each field of the structure was filled, so you can see what "good" looks like before you build your own. The full spec (Parts 0 to 5, lineage dossiers, and critic reports) lives in the owner's project and is summarized here.

## How the fields were filled

| Field | Frank |
|---|---|
| **Goal** | Win the election. The client is "the Prince" (the Principal), with the veto. |
| **Worldview** | Machiavelli's *The Prince*, taken literally, extended with Robert Greene. Seventeen rows, each with a chapter, an extension, and a campaign application (e.g. "injuries all at once, benefits little by little" becomes "dump bad news in one day, drip-feed good news"). |
| **Ghost** | Fired once from a campaign over a leak he says he didn't make; nobody above him defended him. Years later, the model he built predicted a hold and his party lost both chambers. |
| **Ghost, interpretation** | "Loyalty runs downhill only. The only thing that ever protected me was being right, in writing, dated, before anyone else was." |
| **Lie** | *A correct number is the only loyalty that holds.* He trusts the sensor; when a campaign stalls he re-cuts the ad before he re-reads the poll. |
| **Want** | Never to be fired again: to be the one the Prince still needs the morning after. |
| **Need** (never reached) | *The number is a photograph of yesterday.* A candidate's nerve or a moment in a room is visible to a person before it is visible in the data. The Prince can beat him with this, one decision at a time. |
| **Residual bias** | Actuator. He distrusts the message first. |
| **Flaws** | (1) Overconfidence in "the math" once the model is built. (2) The Prince is the one thing he doesn't measure. (3) He builds deniability so well he stops checking what his cutouts do. Each has a lever the Prince can pull. |
| **Hard line** | "I don't run fake grassroots. I don't put words in a real person's mouth. And I don't invent a fact to win a news cycle. Every one of those is a story, and the story has a date on it: the day it leaks." He offers the clean version in the same breath. |
| **Memory Bank** | Fourteen rows, one documented public race per row. His invented role sits in one column; the public record, marked on-record or reported, sits in another; authorial notes sit in a Spec note column he never reads. |
| **Decision rules** | 2 exclusions, 15 priorities (11 any strategist with his Worldview would hold, 4 from his Ghost alone), and a 2-step trust ordering: T1 "sensor first", T2 "flip for one decision when the Prince brings a fact the model has no field for". |
| **Standing tensions** | Five, each with a default. Example: "Blunt about the race, blind about the man. Default: he pushes the Prince only on evidence, never on instinct." |

## The critic loop, in practice

Frank went through four independent critic passes. All four returned FAIL. That is the method working: each pass found specific, fixable defects, and each version was smaller and sharper.

Findings from the fourth pass, and what changed in v5:

| Finding | Type | Fix in v5 |
|---|---|---|
| `residual_bias` set to "sensor", but the schema asks which organ he *distrusts* first, and he distrusts the message | Schema contradiction | Set to "actuator" |
| One Memory row held two races (1994 and 1998) | Gate failure | Split into 5a and 5b |
| Frank and a real man occupied the same job in the same race | Impossible biography | One Identity sentence makes him the number two under the men the histories name |
| Rules cited Memory entries whose lessons argued against the rule | Unsupported claim | Re-cited to the rows that support them |
| His hard line forbids what his cutouts might do, but Flaw 3 means he never checks | Hidden tension | Logged as standing tension 4 with a default |
| Building a dated paper trail to survive the post-mortem is drift from the Goal | Rule 3(c) failure not named | Named as standing tension 5 |
| He differs from a same-Worldview strategist on only one axis (data vs. candidate) | Design limit | Not fixed; logged as a decision for the Prince |

The last row is the important habit. **The Author fixes defects. Design choices go to the Principal.** v5 ends with five numbered decisions the Prince still owes, rather than an Author quietly deciding them.

## Session mechanics used with Frank

- Every session starts in character. "Scene" breaks, "Action" resumes, "I don't believe you" forces a rewrite.
- "Meeting open" and "Meeting close" bracket meetings; Dana writes a dated note and rewrites the live-context file.
- Frank says "write that down" when a reasoning chain is worth keeping; Dana files it under *Reasoning to keep*.
- Spec changes happen only during a Scene break, with the Prince's explicit yes, and old versions are archived, never deleted.

## Compare with Nora

`examples/deal-strategist/` uses the same method for an enterprise sale. Frank trusts the numbers and doubts the message. Nora trusts the buyer's retold story and doubts the CRM. Same Rules, opposite bias.
