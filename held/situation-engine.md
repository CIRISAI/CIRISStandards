# Held: the situation engine

This is the worked example of the rule in `MISSION.md`, section 1.3: what is public
about a capability, and what is held.

## What is public

| | |
|---|---|
| What it would be | software that runs a situation written in HSL under a chosen cut and shows it |
| State | **not built. No code exists. Building is held.** |
| Why it is held | the order of work (`MISSION.md`, 1.2), and the tier below |
| Buckets (CC 7.3.2) | B and C |
| Its description language | HSL, public (`hsl/`) |
| Its Creator Intent Statement | exists as a draft, held privately by the steward |
| Digest of that statement | `sha-256` `dd3a27d0419ff9ac00df4a483f5f38e8881383d391165a21a14a1e7841aef571` (draft 1, 5 December 2026) |
| Tier (CC 7.3.3), computed for the creator to accept or change | Contribution Weight 4 (sole architect); Intent Weight 3 (purposefully designed toward foreseen outcomes); CIS 7; Risk Magnitude 5 (worst case: irreversible or systemic harm, assessed independently of probability); 7 × 5 = 35, divided by 7, gives Stewardship Tier 5, "Mandatory WA sign-off". RM ≥ 4 opens the Catastrophic-Risk Evaluation. The Intent Weight is the creator's own to state: at 2 the tier is still 5, at 1 it is 4 |
| Review so far | none. No Wise Authority has been asked to sign, and none has signed |
| The one line that is already fixed | "Do not design the system to bring about consciousness or sentience in it" (CC 7.3.4 C) |

## What is held, and why

The statement's hazard analysis: the specific ways the capability could be misused, and
the design choices that answer each. A list of how a thing goes wrong is a guide to
making it go wrong. It goes to the reviewers the steward names, and to no one else, until
the steward decides otherwise.

## What the digest is for

Anyone can later check that a statement shown to them is the one that was held on this
date: its SHA-256 is the value above. When the statement changes, this page gains the
new digest and keeps the old one in the repository's history. The digest proves the
bytes were fixed. It proves nothing about whether the analysis is good.

## What would change this page

A reviewer named and their finding recorded; the steward's acceptance or change of the
tier; a decision to build, with the conditions attached; or a decision not to build.
