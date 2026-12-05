# CCAP: the CIRIS Crypto Agility Plan

Status: a plan. The bar it is held to: workable, defensible, not built. "Workable" means a
later release can move a value to another algorithm without redesigning the wire.
"Defensible" means the present state carries a stated bound on what a break gives, to whom
and for how long. Nothing here asks for a rotation to be built.

Sources of record: the CIRIS Constitution (CC) for every rule; the transition table for
every operation, one row each; the kernel's models for the rules that are functions of rows.
Section 9 says where each is.

## 1. The position

1. Every row is signed under one composite: ML-DSA-65 with Ed25519. The verifier's
   construction is that of RFC 10073 (id-MLDSA65-Ed25519-SHA512) byte for byte, and it
   replays the RFC's known answer. A statement signs with the empty context.
2. Every wrap is under a hybrid KEM. Group key agreement and the link handshake are
   X-Wing. Confidentiality is hybrid post-quantum on every channel that seals.
3. Digests are SHA-256, written with their algorithm identifier. In a row that is the
   pair `[-16, digest]`, -16 being the COSE identifier of SHA-256. A format that names a
   digest by its RFC 6920 name writes `sha-256` for the same algorithm.
4. A reader's suites are those the bundle in force names: signature, key exchange and
   digest (CC 2.6.1.13). A reader refuses what is under a suite not in force.
5. Both post-quantum halves are structured lattices. The hybrid protects against a break
   of either half. It is no hedge against a lattice break that arrives with a classical
   one; the hedge there is a second suite (section 6).

## 2. How history crosses a suite change

A row names the rows it rests on by digest, and those names are inside its signed bytes.
So a row signed under a new suite that names conclusions made under the old one carries
them. A reader counts a statement under a retired suite only where it is in the lineage
past of the acknowledged retirement (CC 2.6.1.13). Nothing is re-signed, no checkpoint
object is made and no row is migrated. A move is: add the suite, write under it, name the
heads.

Four conditions hold the carry up.

1. A break of one half leaves the composite unforged at every layer. Every key is named
   by the thumbprint of its whole composite key, both halves are verified on every
   statement, and no path accepts fewer than both.
2. The date of a break is not known when it happens. The backward bound is the serve
   seats' logs: a retirement is decided at a checkpoint it cites, and a row with no
   receipts registered before that checkpoint ends with the suite.
3. The carry is per row. An honest row not in the lineage past of the retirement is lost.
   The retiring bundle joins every honest tip its signers hold, and its holders decide at
   their count. A withheld head can delay a retirement. Compaction keeps the digest path
   from a kept-suite row down to each old row it relies on.
4. The digest bound is the collision bound wherever the author of a named object is not
   trusted, and the second-preimage bound otherwise.

## 3. Classical-only signatures

| Signature | State | Bound |
|---|---|---|
| A row's signature | composite | forged only when both halves fall |
| Trace seal | composite on the current store, which refuses the earlier two-signature form; no agent release seals through the earlier store from the first release on the current one | a trace in the earlier form is refused by the current store and counts for no one there |
| MLS Commit, KeyPackage, Welcome (first suite) | Ed25519 inside rows signed under the composite; a node applies one only from such a row | a break of Ed25519 forges no row and injects no MLS message |
| MLS leaf (second suite) | composite, with the context `CEG-mls-sign/1` | as a row's |
| Media chunk trailer | Ed25519 under an ephemeral key that a composite-signed binding names | forged media in a live call, for the life of that key; a chunk is no evidence and is not kept until a composite-signed stream head covers it |
| Transport link proof | the transport library's own | no identity is taken from it; it carries only sealed frames |
| Hardware token | the token signs the Ed25519 half; software holds the ML-DSA half | after a classical break the token is no hardware factor |
| Request and join proof | under a signature suite in force | as a row's |
| Receipts from services outside the charter | other algorithms are readable | evidence only; an open decision (section 8) |
| Attestation chains, platform tokens, chain signatures | another party fixes them | after a break, worth the word of the row's signer |

## 4. The one scheduled move: the MLS leaf

At the roll the first suite keeps an Ed25519 leaf, contained as section 3 states. The move
to a composite leaf follows the roll, with a stop.

- A room's roster version and each Commit state `mls = {gen, suite}`. A KeyPackage row
  states `suite`. Group ids derive from the room and `gen`, and for a call group from the
  room, the call and `gen`.
- A Commit stands only where its `mls` equals that of the version it names as its head.
  A higher `gen` is a successor group, created fresh. An earlier-group Commit that is not
  in the successor head's causal past does not stand. No group and no earlier suite
  returns. A change of suite needs a new group. Concurrent successors wait for a head that
  descends from both; nothing picks one.
- The second suite, 0xF04D, is the first with one change: the leaf signature is the
  composite (scheme 0xFE4D). A leaf key is never a key that signs a statement.
- Under the second suite the member tree travels as a blob the Commit's row names by
  digest, so a Welcome does not bound a group's size.
- The first suite stops at an instant the roll's release states. For this one move the
  stop is a rule of the release; a suite otherwise retires only by a bundle.

## 5. Everything else

Every other operation moves by one of five handles: a suite named in the bundle, a
family version, a label or version byte, a form string, or it is ephemeral and nothing is
stored. The transition table gives the handle and the defence for each of its 78 rows.

Three things need care when a move happens.

1. KEM public keys fixed by member name and length are republished under new members.
2. Stored ciphertext stays readable only while a reader keeps the derivations it was
   sealed under.
3. The store's digest-keyed ids move by a re-keying migration. A longer digest is a
   change of the schema, so it comes with a new edition.

The general suite change is designed and not scheduled: the suites in force are those of
the newest bundle every head descends from, so one tip alone neither adds nor retires a
suite; a door predicate refuses by kind and algorithm.

## 6. The case with no time

If both halves of the composite fell at once, before any row existed under a second
suite, nothing signed would be left to carry the history. A commitment made in advance, by
digest, to a key of another family covers that case and no other mechanism does.

- For a person's key the commitment is optional. A person's remedy is to be seated again
  by their own roster or by the accord, and no person is asked to keep spare keys.
- For the accord's holders the commitment exists in the bundle in force, as a single
  digest over a recovery key. It holds until the first break of that digest or of the
  suite, provided it is made again before any retirement.
- The next bundle is where it takes the form the models require: two independent digests,
  a pinned successor, options blinded, and at least one option of another family. Whether
  the holders generate such a key is an open decision (section 8).

## 7. Known gaps

Four operations have no route in the sources. Each closes with one sentence of text.

| Gap | The missing sentence |
|---|---|
| Digests in the census, elections and the ledger chain | each is a digest of the stated form over a named preimage, under the digest suites in force |
| The witness cover leaf | its key is derived for it under a versioned label, never a signing key |
| The device-join matching code | it is derived under a versioned label |
| Two seals of the retirement record | each names its algorithm, or is the content seal under a wrap in force |

The suite kinds are three. A MAC, an AEAD, a key derivation, a Merkle tree and the MLS
ciphersuite are reached only where a wrap string or a roster member names them.

The text has sentences that disagree with each other on eight points this plan rests on.
They are corrected in the Constitution, not here: which KEM wraps a content key; the
default key-exchange set; the schema fixing one value where the rule has a set; the
commitment's digests; how a link settles; how a key is named; which receipts count; and
sentences that say every signature is composite.

## 8. Open decisions

1. Whether a receipt from a service outside the charter, under another algorithm, counts
   or is evidence without weight.
2. Whether the accord's holders generate a key of another family at the next bundle,
   committed by digest and not in force.

## 9. Where to read

| What | Where |
|---|---|
| The rules | CIRIS Constitution, CC 2.6.1.3, 2.6.1.7, 2.6.1.11, 2.6.1.13, 3.3.2, 5.1, 5.3.3.5 |
| One row per operation: handle, what a move strands, defence | CIRIS Constitution, `formal/suite_churn/transitions.tsv`, checked by `tools/check_pqc_transitions.py` |
| Rotation models | CIRIS Constitution, `formal/suite_churn/` |
| The MLS rules as functions of rows | the kernel's commit model |
| The composite | RFC 10073 |
