# Yizhe Sun

I design and build verification-first AI research infrastructure — stress-testing it on end-to-end Mathlib-closed Lean 4 formalizations (active focus on pair correlation of Riemann zeros and the Hilbert–Pólya program).

[![ORCID](https://img.shields.io/badge/ORCID-0009--0005--6505--5461-A6CE39?logo=orcid&logoColor=white)](https://orcid.org/0009-0005-6505-5461) · **X:** [`@RoySun11`](https://x.com/RoySun11) · **Email:** `syzroy@gmail.com` · **Paper Index (14 preprints):** [`syz51/math`](https://github.com/syz51/math)

---

## 1. Verification-First AI Research Infrastructure

Open-source Rust and Python building blocks for durable, observable, and epistemically auditable autonomous research agents. The standalone primitives below are public today; the end-to-end math research harness built on top of them is currently being extracted for open-source release.

- **Epistemic & Provenance Gates:** [`research-factory`](https://github.com/syz51/research-factory) (quality gates & contracts), [`claimcheck`](https://github.com/syz51/claimcheck) (primary-source quote, number & citation verification), [`papers`](https://github.com/syz51/papers) (Crossref/OpenAlex/arXiv/DBLP literature CLI), [`prov`](https://github.com/syz51/prov) (artifact lineage & manifests), [`ireval`](https://github.com/syz51/ireval).
- **Multi-Agent Systems & Telemetry:** [`agent-board`](https://github.com/syz51/agent-board) (durable cross-machine work board), [`agent-desktop`](https://github.com/syz51/agent-desktop) (Rust computer-use daemon & MCP server), [`agentprof`](https://github.com/syz51/agentprof) (session/cost/failure profiler), [`ciwatch`](https://github.com/syz51/ciwatch).

---

## 2. Formalized Mathematics in Lean 4

14 active Zenodo-published, Mathlib-closed preprints (`Lean v4.36.0` on current releases) with zero `sorry`, standard axioms only (`propext`, `Classical.choice`, `Quot.sound`), explicit `DEPARTURES.md` scope audits (`Bucket B = 0`), high-precision FLINT/Arb cross-checks, and public multi-kernel CI (up to 5 independent kernels across C++, Rust, and Lean: `lake comparator`, `nanoda_bin`, `con-ron`, `con-leche`, `lean4lean`).

- **Start Here — Alternative Hypothesis under RH:** [`rh-zero-hardgap-alternative-hypothesis`](https://github.com/syz51/rh-zero-hardgap-alternative-hypothesis) ([Zenodo DOI](https://doi.org/10.5281/zenodo.25079658) · 2-minute [`Headline.lean`](https://github.com/syz51/rh-zero-hardgap-alternative-hypothesis/blob/main/lean/Headline.lean)) — Chowla-free asymptotic refutation of rigid zero-hard-gap Alternative-Hypothesis lattices, smooth/Gevrey shell-energy closures, and unconditional W¹˒¹ regularity barrier under RH.
- **RH Negative Moments (Gonek–Hejhal):** [`rh-critical-khalf-micro-window-mvt`](https://github.com/syz51/rh-critical-khalf-micro-window-mvt) ([Hexagon](https://hexagonmath.org/2612.01608) · [DOI](https://doi.org/10.5281/zenodo.24990953) · [Palomar](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-09-000044&version=1)) & [`rh-m2-multiscale-bulk-tail2-b2-collapse`](https://github.com/syz51/rh-m2-multiscale-bulk-tail2-b2-collapse) ([DOI](https://doi.org/10.5281/zenodo.24996920)).
- **Discontinuous Adaptive Coherence Limits:** [`rh-omniscient-block-phase-ballot-bessel`](https://github.com/syz51/rh-omniscient-block-phase-ballot-bessel) ([DOI](https://doi.org/10.5281/zenodo.25076608)).
- **Analysis & Matrix Inequalities (Zero RH):** [`hardy-h6-backward-shift-norm`](https://github.com/syz51/hardy-h6-backward-shift-norm) ([DOI](https://doi.org/10.5281/zenodo.24857837) · [Palomar](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-06-000042&version=1)) & full 14-paper catalog in [`syz51/math`](https://github.com/syz51/math).

*Transparency note:* I build and run the AI-assisted research and formal-verification pipeline rather than verifying proofs by hand myself, and I take responsibility for everything published under my name. Every numbered theorem is machine-checked from standard Mathlib definitions so statement fidelity and prior art can be audited directly in `Headline.lean` and `DEPARTURES.md`.
