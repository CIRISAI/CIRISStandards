# Creator Intent Statement: the Holon Situation Language

DRAFT for the steward and the Constitution's review (CC 7.3). Not adopted. The tier below
is a computation offered to the creator, who makes and logs the assessment.

Creation: HSL, spec string `ciris/hsl/0`, version 0, not frozen.
Buckets (CC 7.3.2): B, informational (a language and a checker; no autonomous part;
it runs nothing), and E, since it is offered as a common form for others to adopt.
"If a creation spans multiple buckets, all relevant duties apply."
Creator: Eric Moore. The tier is computed for this one creator. The AI models that
drafted and checked the language worked as tools under his direction and are not
parties to the assessment.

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
- Predictions shown to have existed before their results, as far as the carriage allows:
  ungoverned, a stake's digest and date are one declarer's word; governed, the stake's
  row is in the causal past of the score's row.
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

## Benefits and harms across the M-1 axes (CC 1.10)

The vector is not collapsed to one number.

| Axis | Foreseen benefit | Foreseen harm |
|---|---|---|
| Autonomy | a person relying on a system can see what was claimed, in what context, and on what backing | a `holds` read as "safe" replaces a person's own judgment |
| Justice | the same checks apply to every declarer, and a party who distrusts us can run them | the closed vocabulary is set by one steward; whoever cannot state a claim in it is unheard |
| Ecological resilience | none claimed | none foreseen from the language itself |
| Biodiversity | none claimed | none foreseen from the language itself |
| Preference diversity | a claim names its cut, so differing contexts are kept apart instead of averaged | one common form can crowd out other ways of describing a system |

Order against flourishing (M-1, operational form): HSL makes claims more orderly. That is
a benefit only through the autonomy and justice rows above. Where it produces order and
no reader can check more than before, it has done no good.

## The duties of its buckets (CC 7.3.4)

- **B: "Verify factual claims embedded within the creation; clearly label speculation,
  opinion, or generated content."** The language's own text labels what is built, what is
  designed and what is weak (its section "What is not claimed, and what is weak"). The
  register's statements each carry a status word from a closed list (`measured`,
  `proved`, `wager`, `illustration` and the rest), which is that labelling. Not met: the
  language and its draft were drafted by AI models under direction; the documents say so
  in their credits, and no per-sentence mark exists.
- **B: "Assess potential for stochastic harm."** The foreseen route is false assurance at
  scale: many readers each giving a little too much weight to a passed check. Not
  measured. Mitigations are in the wording (`holds` is defined as the checks passing and
  nothing more) and in the second rule. No study of how readers take the word exists.
- **E: "Publish the rationale, anticipated impacts (evaluated as a vector across the M-1
  axes, CC 1.10), and mitigation strategies for the collective action within 30 days of
  initiation."** This statement and `MISSION.md` are that publication, once adopted and
  public. HSL was named on 4 December 2026.
- **E: "a duty to monitor for and remediate significant unforeseen negative harms."**
  Owed. The route today is the issue tracker of the source of record. No monitoring
  beyond that exists.

## Stewardship (CC 7.3.3)

Computed by the Constitution's keeper for the creator to accept or change.

- Contribution Weight 4: "Sole architect or originator of the core concept/system".
- Intent Weight 3: "Creation purposefully designed and directed towards the specific
  foreseen outcomes". The risks are named and addressed above.
- Creator Influence Score: 7.
- Risk Magnitude 3, "Major: significant but recoverable harm": for a language that runs
  nothing, the worst foreseeable case is a system relied on because its description
  passed. The harm of software that runs a described world belongs to that software, a
  separate creation with its own magnitude.
- Stewardship Tier: ceil((7 x 3) / 7) = 3, Substantial: "Initiation of a high-scrutiny
  pathway within the PDMA, potentially requiring ethics consultations or preliminary WA
  information briefings."

**The creator's open choice.** If giving a harmful capability its specification format is
itself judged severe, Risk Magnitude is 4, "Hazardous". Then the tier is
ceil(28 / 7) = 4, High: "Formal WA review and comment within the PDMA process before the
system proceeds to critical development or deployment phases", and "any system assessed
at RM ≥ 4 opens the Catastrophic-Risk Evaluation".

Either way: "All ST calculations, including CIS and initial RM assessments, along with
the Creator Intent Statement, must be logged in a tamper-evident 'Creator Ledger'." That
entry is the steward's to make.
