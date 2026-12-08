# CIRIS Standards

The CIRIS standards, end to end, in one place. Each piece has one owner and one source
of record; this repository holds the piece or points at it.

| Piece | What it is | State here |
|---|---|---|
| CEG | The signed row: its header, encoding, names, signature, keys, suites and admission (`draft-moore-scitt-ciris-ceg`) | [`ceg/`](ceg/): -05 as built at the Constitution's tag `v1.0-rc23-pre13`, not submitted; a copy, with the Constitution repository as source of record |
| Trace | The signed reasoning trace of an agent (`draft-moore-scitt-ciris-trace`) | [`trace/`](trace/): working source, not final. It describes trace format 4.0.0 from a development branch and is re-pointed when CIRISAgent 3.0 is tagged |
| Trace context | The record of what each model call was shown (`draft-moore-scitt-ciris-trace-context`) | [`trace-context/`](trace-context/): working source, not final, on the same terms |
| Capacity scoring | How an agent's traces become a capacity row (`crc-v1e`, the projection for trace format 4.0.0) | [`capacity-scoring/`](capacity-scoring/): a copy; the source of record is RATCHET `release/calibration/crc-v1e/README.md`. Specification only: no floors, no window length and no decision rule are set, so it states evidence and no score |
| HSL | The Holon Situation Language (`draft-moore-ciris-hsl`) | [`hsl/README.md`](hsl/README.md), pointing at its source of record |
| CCAP | The CIRIS Crypto Agility Plan | [`ccap/CCAP.md`](ccap/CCAP.md) |

Held: [`held/situation-engine.md`](held/situation-engine.md), a capability that is not built, with what is public about it and the digest of what is not.

The rules themselves are the CIRIS Constitution's. Where a piece here and the
Constitution differ, the Constitution governs and the piece is corrected.

## License and ethical use

CIRISStandards is licensed under the **GNU AGPL-3.0** (see `LICENSE`). This project is intended
for **ethical use cases only**, as understood by the
[CIRIS Constitution](https://github.com/CIRISAI/CIRISConstitution). We state precisely how
that intention binds, because pretending a copyright license can carry it would be false:

- **The code license is pure AGPL-3.0, with no added restrictions.** The AGPL grants its
  freedoms without discrimination by field of use, and its terms (§7, §10) do not permit
  bolting an ethics clause onto it; a license modified to do so would no longer be the AGPL
  and would be incompatible with the ecosystem this project belongs to. The AGPL's network
  copyleft is itself the structural safeguard we rely on most: anyone operating a modified
  CIRISStandards as a service must offer its source to that service's users.
- **The name is where the ethics gate is enforceable.** "CIRISStandards" and the CIRIS marks
  (CIRIS is a trademark of CIRIS L3C) may be used only by deployments consistent with the
  CIRIS Constitution. Forks are welcome under the AGPL; calling an unethical deployment by
  this project's name is not.
- **The community is governed by the Constitution.** Contribution, maintainer support,
  partnership, and any commercial licensing beyond the AGPL are extended only to
  Constitution-aligned uses, at the maintainers' discretion.

If your use case needs a grant the AGPL does not give, the ethical-use review IS the
licensing conversation: contact the maintainers.
