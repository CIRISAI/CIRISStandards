# Creator Intent Statement: the Holon Situation Language

DRAFT for the steward and the Constitution's review (CC 7.3). Not adopted. The stewardship
tier is not computed here; it is to be computed from CC 7.3.3 by the Constitution's
keeper and entered below with its working.

Creation: HSL, spec string `ciris/hsl/0`, version 0, not frozen.
Bucket (CC 7.3.2): B, informational. It is a language and a checker. It has no
autonomous part and runs nothing.
Creator: Eric Moore, with AI models under his direction.

## Purpose and functionalities

- To state a situation as data: things, the cut a claim is made in, reads by sets of
  readers in an order, certificates, and stakes frozen before a run.
- To refuse, by a named reason, a statement that claims more than it backs.
- To make the context of a claim explicit and checkable, so that a claim is not carried
  to a version, policy or setting it was not made in.
- To make "what do these parts hold together" a required statement, with "not measured"
  a word the declarer must write.
- To give a safety claim a form in which it can exist before the capability it is about.

## Limitations and design choices

- It describes; it does not run. An engine that executes a described situation is a
  separate creation and is outside this statement.
- `holds` is a statement about checks over files. It is not truth about the world.
- The language does not define how a joint is measured. A weak measure can be declared
  honestly and pass.
- Several checks rest on the declarer's word and say so: a shared source named for a
  joint, that two cuts share one process, that a cited file bounds a reach.
- Readers of two different things are not forced to be read together.
- A statement is unsigned. Signing, carriage and retirement belong to CEG and CCAP.
- The author of a statement or of an evidence file is not trusted, so naming either by
  digest is bounded by collision resistance.
- Version 0 is not frozen; nothing should depend on it yet.

## Anticipated benefits

- Safety claims that name their exact context and cannot be silently reused elsewhere.
- Independence of auditors, witnesses or stages shown by measurement, not assumed.
- Certificates about a whole system that are statements in their own right.
- Predictions that provably existed before their results.
- A common form for claims about very different systems, so one checker reads them all.

## Anticipated risks

- **False assurance.** A reader takes `holds` for "true" or "safe". The formal look of a
  checked statement can lend weight to weak evidence.
- **Choosing the cut to fit the claim.** A declarer picks the context in which a claim
  passes and is silent about the others.
- **Honest-looking gaps.** `not_measured` is legitimate, and a system can be described
  almost entirely in it while appearing documented.
- **Use as the description language of a harmful capability.** HSL can describe any
  situation, including one a simulator would run. It gives that capability a
  specification format. It does not give it an engine, and it requires the description
  to carry its cut, its readers and its stakes in the open.
- **Capture of the vocabulary.** Whoever controls the closed lists controls what can be
  said. The lists are published and the steward's power over them is stated.
- **Reliance before freeze.** Someone builds on version 0 and is broken by a change.

## Stewardship

Tier: to be computed (CC 7.3.3), with creator weight, intent weight and risk magnitude
shown. Review required at that tier: to be stated. Creator Ledger entry: to be made by
the steward.
