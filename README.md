# Yizhe Sun

Building verifiable AI-driven research harnesses — combining agent orchestration, primary-source auditing, adversarial review, and formal proof checking, stress-tested on Mathlib-closed Lean 4 formalizations (analytic number theory: unconditional $\mathrm{GL}_2$ low-lying zeros, plus RH pair correlation and negative moments of $\zeta(s)$; and functional analysis & matrix inequalities).

[![ORCID](https://img.shields.io/badge/ORCID-0009--0005--6505--5461-A6CE39?logo=orcid&logoColor=white)](https://orcid.org/0009-0005-6505-5461) · **X:** [`@RoySun11`](https://x.com/RoySun11) · **Hexagon:** [Profile](https://hexagonmath.org/users/user_3d81d066-3494-4af9-a4c2-a75bccce1ae8) · **Preprint Archive:** [`syz51/math`](https://github.com/syz51/math) · **Email:** `syzroy@gmail.com`

---

## 1. Open-Source AI Agent & Verification Infrastructure

Standalone Rust CLIs and daemons built to catch silent agent failure (hallucinated citations, context loss across restarts, and spec drift) — with prebuilt Linux/macOS releases and SLSA build provenance across the research CLI suite:

- **[`claimcheck`](https://github.com/syz51/claimcheck)** — zero-LLM Rust CLI that fails builds when prose quotes, numbers, or citations contradict their primary source text, with `claimcheck init` scaffolding from BibTeX and local source folders.
- **[`research-factory`](https://github.com/syz51/research-factory)** — contract gates, provenance checks, and quality pipelines for AI research repositories (paired with [`papers`](https://github.com/syz51/papers), [`prov`](https://github.com/syz51/prov), and [`ireval`](https://github.com/syz51/ireval)).
- **[`agent-board`](https://github.com/syz51/agent-board)** — durable cross-machine work queue, file leases, and handoffs for multi-agent coding sessions (with [`agentprof`](https://github.com/syz51/agentprof) and [`ciwatch`](https://github.com/syz51/ciwatch)).
- **[`agent-desktop`](https://github.com/syz51/agent-desktop)** — fast AX-tree computer-use daemon and MCP server across macOS and Linux Tailscale fleets.

---

## 2. Formalized Mathematics in Lean 4

Mathlib-closed Lean 4 (`v4.36.0` on current releases) formalizations structured for fast external audit: raw-Mathlib top-level statements in `lean/Headline.lean`, explicit assumption/prerequisite audits in `lean/DEPARTURES.md`, high-precision FLINT/Arb numerical cross-checks, and public multi-kernel CI (`lake comparator`, Rust `nanoda_bin` & `con-ron`, Lean `con-leche` & `lean4lean`, standard axioms `propext`, `Classical.choice`, `Quot.sound` only).

- **Unconditional $\mathrm{GL}_2$ Low-Lying Zeros (Zero RH / Zero Deligne):** [`gl2-holomorphic-natural-low-lying-zeros`](https://github.com/syz51/gl2-holomorphic-natural-low-lying-zeros) ([Hexagon](https://hexagonmath.org/2612.02858) · [Zenodo](https://doi.org/10.5281/zenodo.25281371) · [`Headline.lean`](https://github.com/syz51/gl2-holomorphic-natural-low-lying-zeros/blob/main/lean/Headline.lean)) — unconditional holomorphic $\Gamma_0(q)$ natural-vs-harmonic de-weighting transfer to $(-35/16, 35/16)$ (given smooth-AFE harmonic-head convergence, with end-to-end unsplit off-diagonal decay on $(-8/5, 8/5)$), alongside companion [`gl2-gamma1-unconditional-three-level-density`](https://github.com/syz51/gl2-gamma1-unconditional-three-level-density) ([Hexagon](https://hexagonmath.org/2612.02860), unconditional harmonic unitary one-level density to $(-3, 3)$).
- **Critical $k = 1/2$ Negative Moments under RH:** [`rh-critical-khalf-micro-window-mvt`](https://github.com/syz51/rh-critical-khalf-micro-window-mvt) ([Hexagon](https://hexagonmath.org/2612.01608) · [Zenodo](https://doi.org/10.5281/zenodo.24990953) · [Palomar](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-09-000044&version=1) · [`Headline.lean`](https://github.com/syz51/rh-critical-khalf-micro-window-mvt/blob/main/lean/Headline.lean)) — sharp $O(\delta^{-1/4})$ upper bound across $c/\log T \le \delta \le 1/2$, closing the critical endpoint of Bui–Florea–Heycock (2026) down to $1/\log T$ ($\delta = o(1/\log T)$ open).
- **Rigid Alternative Hypothesis under RH:** [`rh-zero-hardgap-alternative-hypothesis`](https://github.com/syz51/rh-zero-hardgap-alternative-hypothesis) ([Hexagon](https://hexagonmath.org/2612.01269) · [Zenodo](https://doi.org/10.5281/zenodo.25079658) · [`Headline.lean`](https://github.com/syz51/rh-zero-hardgap-alternative-hypothesis/blob/main/lean/Headline.lean)) — Chowla-free asymptotic refutation of rigid zero-hard-gap Alternative-Hypothesis lattices, smooth/Gevrey shell-energy closures, and unconditional $W^{1,1}$ regularity barrier under RH.
- **Zero-RH Analysis & Matrix Inequalities:** [`hardy-h6-backward-shift-norm`](https://github.com/syz51/hardy-h6-backward-shift-norm) ([Hexagon](https://hexagonmath.org/2612.03108) · [Zenodo](https://doi.org/10.5281/zenodo.24857837) · [Palomar](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-06-000042&version=1) · [`Headline.lean`](https://github.com/syz51/hardy-h6-backward-shift-norm/blob/main/lean/Headline.lean)) & full preprint archive in [`syz51/math`](https://github.com/syz51/math).

*Transparency note:* I build and run the AI-assisted research and formal-verification pipeline rather than verifying proofs by hand myself, and I take responsibility for everything posted under my name. All runs operate under standard commercial subscriptions on a tight budget — not private clusters or unlimited token sweeps — and every numbered theorem is machine-checked directly from standard Mathlib definitions so statement fidelity and prior art can be audited in `Headline.lean` and `DEPARTURES.md`.
