# MISSION.md: CIRIS Standards

DRAFT for the steward and the Constitution's review. Not adopted.
Method: Mission Driven Development (https://ciris.ai/mdd): mission is the seat, and
protocols (who), schemas (what) and logic (how) are the three legs that stand under it.

## 1. Mission (why)

The meta-goal is the Constitution's (CC 1.1), quoted and not restated:

> **Meta-Goal M-1: The Vow.** Promote sustainable adaptive coherence — the living
> conditions under which diverse sentient beings may pursue their own flourishing in
> justice and wonder.

> **Meta-Goal M-1: The Operational Form (Adaptive Coherence).** Promote sustainable
> conditions under which diverse sentient agents can pursue their own flourishing.
> Order-creation counts as beneficial only when it also supports at least one flourishing
> axis (CC 1.10) without suppressing any flourishing axis (CC 1.10).

The second sentence of the operational form is the one that binds a standards
repository: a standard that makes things more orderly is not thereby good. The
flourishing axes are autonomy, justice, ecological resilience, biodiversity and
preference diversity (CC 1.10).

This repository serves it in one way: **the safety is written down before the capability
is built.** A standard here says how a claim about a system is stated, signed, carried,
checked and retired. It exists so that anyone, including someone who does not trust us,
can check what a system was claimed to be and whether the claim was backed.

### 1.1 What this repository will not be

- **Not a capability.** Nothing here runs a model, a simulation or an agent. A piece that
  needs an engine to mean something does not belong here.
- **Not an authority.** The rules are the Constitution's. Where a piece here and the
  Constitution differ, the Constitution governs and the piece is corrected.
- **Not an assurance.** A statement that passes a check here passed that check. It is not
  thereby true of the world, and no piece may be worded so that it reads as if it were.
- **Not a second copy.** Each piece has one owner and one source of record. This
  repository holds the piece or points at it, never both.
- **Not ahead of its evidence.** A piece says what is built, what is designed and what is
  open, in those words.

### 1.2 The order of work (a commitment of this repository, not a rule of the Constitution)

Safety first, capability after. A capability whose safe use depends on a standard is not
built until that standard is written here, has its Creator Intent Statement, and has the
review its stewardship tier requires. A standard may be written for a capability that
does not exist and may never be built.

This goes further than the text. What the Constitution says is: "Ethical consideration
starts at inception, not at release" (CC 7.3), and at stewardship tier 4 a formal Wise
Authority review comes "before the system proceeds to critical development or deployment
phases" (CC 7.3.3). The rule above is this repository's own. The steward adopts it by
approving this file.

### 1.3 What is public and what is held (a commitment of this repository)

The mechanism is public and the hazard is held.

- **Always public:** the rules; that a piece or a capability exists; its state (built,
  designed, held); its stewardship tier; who has reviewed it and what they found; and
  the digest of anything held.
- **May be held privately by the steward:** content that is specific to how a capability
  could cause harm, such as its detailed hazard analysis, or a description of it precise
  enough to build from. Held content is named here by digest, so that it cannot be
  changed unnoticed, and is shown to the reviewers its tier requires.
- **Never held:** whether safety work was done, what the rules are, or a reviewer's
  verdict. Secrecy about those hides weak work and is not what this rule permits.

Two limits from the Constitution apply to anything held. What is public must not
misstate what is held: "honest representation of capabilities and limitations" and
"Creators must be truthful and clear about the intended purpose, design, and foreseeable
impacts of their creations" (CC 7.3.1). And the reviewers the tier requires see the
whole. A held digest stands where the Creator Ledger would otherwise carry the
statement, so the ledger stays tamper-evident: the digest pins the held bytes.

This rule does not reach the repository itself. The repository is a standards effort
(bucket E), and its own rationale, anticipated impacts and mitigations are published in
full (`CIS.md`).

The worked example is [`held/situation-engine.md`](held/situation-engine.md).

## 2. Protocols (who)

| Who | Does what |
|---|---|
| The steward | admits a piece, freezes a version, signs, submits a draft, decides what is public (this repository's rule, not the Constitution's) |
| The owner of a piece | keeps its source of record current and corrects it to the Constitution |
| A Wise Authority | acts where a piece's stewardship tier requires it (CC 7.3.3) |
| A reader | checks any claim with what the piece publishes, and owes us nothing |
| A reviewer from outside | is asked for, credited by name with consent, and answered in the open |

No piece gives its own owner a power over another piece. A disagreement between two
pieces is settled in the Constitution's text, not in either piece.

## 3. Schemas (what)

Every piece carries, in its own directory:

- `README.md`: what it is, its state, and its source of record;
- `MISSION.md`: how it serves M-1, and what it will not be;
- `CIS.md`: its Creator Intent Statement (CC 7.3.5): purpose and functions, limits and
  design choices, and foreseen benefits and harms evaluated as a vector across the M-1
  axes, with its stewardship tier and its working;
- or a pointer to each of these at its source of record.

A piece states its version, whether it is frozen, and whether anything is signed.

The repository carries its own statement too, `CIS.md` at the root: a set of standards is
a creation in its own right (CC 7.3.2, bucket E), beside each piece.

## 4. Logic (how)

The test applied to any change, here or in a piece:

1. Does it serve M-1, and can the author say how in one sentence?
2. Does it let a reader check more, or less, than before?
3. Does it claim anything the piece cannot back?
4. Does it make a capability easier to build before its safety is written?

A change that fails 3 or 4 is refused. A change that only passes by weakening 2 goes to
the steward.

## 5. The pieces

See `README.md`. At the time of writing: the crypto agility plan (CCAP) and the Holon
Situation Language (HSL) are present; the row, the trace, the trace context and capacity
scoring are to be added by their owners.

## 6. Keeping this document

It is rewritten whole when it changes, with the earlier text kept in history. It quotes
the Constitution and does not paraphrase a rule.
