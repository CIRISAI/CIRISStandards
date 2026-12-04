# HSL: the Holon Situation Language

Spec string `ciris/hsl/0`. Internet-Draft `draft-moore-ciris-hsl-00`. Version 0, not
frozen. Nothing is signed. The draft has not been submitted.

**Source of record:** [CIRISAI/CIRISHolon](https://github.com/CIRISAI/CIRISHolon), at
commit `de840ae4`. This directory points at it and copies nothing, so there is one copy
to keep current.

## What it is

HSL states a situation: which things there are, in what context a claim about them is
made, who reads them together and in what order, what the readers hold as a set, what
certifies that, and what was staked before the run. A statement is data. A reference
compiler checks it against closed vocabularies and a fixed set of checks and answers
`holds`, `pending` or `fails`, with the set of reasons.

It has five statements.

| Statement | What it says |
|---|---|
| Thing | what exists, with its status and what backs it |
| Cut | the context a claim is made in, named by digest. A claim under one cut is not evidence under another |
| Read | a set of readers, their order, and the joint: what the set holds that no member holds |
| Certificate | a bound for one reader, or for the set, with its evidence |
| Stake | a claim frozen before its run. `not_scored` is a legitimate state |

It has two rules. A statement says only what the declarer can back, and says which kind
of backing it is. And nothing about a set is read from silence: where nobody measured
what a set of readers holds together, the declarer writes `not_measured`, and no check
treats that as "nothing".

## Why it is a base piece

The other pieces here say how a statement is signed, carried and kept. HSL says what a
statement about a system may claim, and what it may not. It is where a safety claim is
written down before the capability it is about is built or run:

- a claim names the exact context it holds in, so it cannot be carried silently to
  another version, policy or setting;
- "independent" is a measured property of a set of readers, never an assumption;
- a certificate for a set of parts is a statement of its own, not the sum of
  certificates for the parts;
- a stake exists, with its bytes fixed, before the run that scores it.

## Where to read

| What | Where, in CIRISHolon |
|---|---|
| The design | `standard/HSL-DRAFT.md` |
| What it asks of the CEG draft | `standard/HSL-CEG-05-ADDENDUM.md` |
| The Internet-Draft | `ietf/draft-moore-ciris-hsl.md`, built as `ietf/draft-moore-ciris-hsl-00.txt` |
| The schema | `standard/hsl.cddl` |
| The closed vocabularies | `standard/vocabulary.json` |
| The reference compiler | `standard/tools/holonc.py` (88 reasons; 167 known answers) |
| The known answers | `standard/vectors/` |
| The register | `standard/registry/` (67 things and one cut), listed in `standard/HOLONS.md` |

## How it meets the other pieces

- **CEG.** An HSL statement is an unsigned blob named by the digest of its stored
  bytes. Each claim is carried as one row of the family `holon:claim`. How a claim is
  carried is CEG's to rule; admitting a family is the steward's.
- **CCAP.** HSL writes a digest as `{ "alg": "sha-256", "value": ... }`, the RFC 6920
  name; a row writes `[-16, digest]` for the same algorithm (CCAP, section 1). Every
  HSL statement and every evidence file is an object whose author is not trusted, so
  the bound on naming one by digest is the collision bound (CCAP, section 2).
- **Trace context.** A policy version is a cut. A stage is a reader. A policy row is
  what that reader is shown and what is kept from it.

## Owed, to agree with CCAP

Four edits to the draft, none of which changes a statement's shape:

1. HSL's list of digest names is the set it can parse. Which form is in force is the
   bundle's to say.
2. A claim that rests on a retired digest form holds only where the row that carries
   it is carried forward under CCAP section 2. Otherwise it is refused.
3. Governed, "staked before scored" means the stake's row is in the causal past of the
   score's row. The comparison of two written dates is the ungoverned form only.
4. The collision bound, stated in the draft itself.

## What it does not do

HSL is a language for stating and checking claims. It runs nothing. Passing its checks
means the checks passed over the files read; it does not mean the evidence supports the
claim, and it does not mean the claim is true of the world.
