# CIRIS Accord

The canonical source of the **CIRIS Accord** — the constitutional layer of the CIRIS ethical-AI framework, governing the ethical operation of autonomous systems from narrow tools to recursive ASI.

**Current version**: 1.3-RC2 — Release Candidate ASI alignment proposal (open to adversarial review)
**Issued**: 2025-04-16 (1.0) · 2026-06-10 (1.3-RC2)
**Auto-expires**: 2027-06-10 — stewardship and renewal per Book VIII, Chapter 9

## This repository is the source of truth

Before this repo existed, the Accord text lived in three drifting renderings (the ciris.ai website mdx, an assembled canonical txt, and the agent-shipped compressed txt) whose version headers disagreed. This repo consolidates them. The website and the agent-shipped copy are now **derived artifacts** that should be regenerated from this source.

## Structure

| Path | Content |
|---|---|
| `accord/00_introduction.md` | Version, scope, Final-status requirements, review cadence |
| `accord/01_foreword.md` · `02_genesis.md` | Foreword + Genesis of Ethical Agency |
| `accord/03_book_I.md` … `11_book_IX.md` | Books I–IX (principles → mathematics of coherence) |
| `accord/annexes/` | Annexes A–J (all operationalized as of 1.3) |
| `accord/90_formulas.md` | All explicit formulas, in the corrected forms |
| `accord/91_addenda.md` | Addendum 1 — ASI-Readiness Status & Regulatory Cross-Walk Binding |
| `accord/92_backmatter.md` | Call for adversarial review + change record |

## Versioning

- **1.2-Beta** — the consolidated baseline imported here (formerly scattered across renderings).
- **1.3-RC2** — the backwards-pass release, promoted to Release Candidate: J/C formula correction (CCA-validated form), σ attestation requirement, truth-inclusion assumption, OMV side-constraint restatement, forward citations to formal artifacts, the Book VIII Ch 9 stewardship & renewal chapter, Annexes F–I operationalized, Addendum 1 (ASI-readiness binding). RC reflects text completeness; the four Introduction requirements gate Final status. See [CHANGELOG.md](CHANGELOG.md).

Where Book IX and the formally verified artifacts disagree, the formal artifact is authoritative:
- CCA preprint (Lean 4), v3: DOI [10.5281/zenodo.18217688](https://doi.org/10.5281/zenodo.18217688)
- Coherence Ratchet formal results, carried in *Corridor Dynamics in Coordinated Systems*: concept DOI [10.5281/zenodo.20300773](https://doi.org/10.5281/zenodo.20300773)

## How to propose changes

Open an issue or PR. A public comment window opens every 12 months — or within 30 days of any material safety/governance incident. Per **Book VIII, Chapter 9**, the Accord is currently **founder-stewarded**: the steward maintains and renews the text unilaterally, with that arrangement declared openly and kept honest by the public change record and the expiry freshness mark. Stewardship attaches to the work, not the person — anyone willing may pick the document up and carry it forward. Single-steward simplicity ends when a real need arises (multiple independent production deployments, a seated WA Board, or contention the steward cannot fairly adjudicate alone).

## License and ethical use

CIRISAccord is licensed under the **GNU AGPL-3.0** (see `LICENSE`). This project is intended
for **ethical use cases only**, as understood by the
[CIRIS Constitution](https://github.com/CIRISAI/CIRISConstitution). We state precisely how
that intention binds, because pretending a copyright license can carry it would be false:

- **The code license is pure AGPL-3.0, with no added restrictions.** The AGPL grants its
  freedoms without discrimination by field of use, and its terms (§7, §10) do not permit
  bolting an ethics clause onto it; a license modified to do so would no longer be the AGPL
  and would be incompatible with the ecosystem this project belongs to. The AGPL's network
  copyleft is itself the structural safeguard we rely on most: anyone operating a modified
  CIRISAccord as a service must offer its source to that service's users.
- **The name is where the ethics gate is enforceable.** "CIRISAccord" and the CIRIS marks
  (CIRIS is a trademark of CIRIS L3C) may be used only by deployments consistent with the
  CIRIS Constitution. Forks are welcome under the AGPL; calling an unethical deployment by
  this project's name is not.
- **The community is governed by the Constitution.** Contribution, maintainer support,
  partnership, and any commercial licensing beyond the AGPL are extended only to
  Constitution-aligned uses, at the maintainers' discretion.

If your use case needs a grant the AGPL does not give, the ethical-use review IS the
licensing conversation: contact the maintainers.
