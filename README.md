# Yizhe Sun

Building verifiable AI-driven research harnesses — combining agent orchestration, primary-source auditing, adversarial review, and formal proof checking, stress-tested on Mathlib-closed Lean 4 formalizations (analytic number theory: pair correlation and negative moments of $\zeta(s)$, plus functional analysis & matrix inequalities).

[![ORCID](https://img.shields.io/badge/ORCID-0009--0005--6505--5461-A6CE39?logo=orcid&logoColor=white)](https://orcid.org/0009-0005-6505-5461) · **X:** [`@RoySun11`](https://x.com/RoySun11) · **Email:** `syzroy@gmail.com` · **Preprint Archive:** [`syz51/math`](https://github.com/syz51/math)

---

## 1. Open-Source AI Agent & Verification Infrastructure

Standalone CLIs and daemons built to catch silent agent failure (hallucinated citations, context loss across restarts, and spec drift):

- **[`claimcheck`](https://github.com/syz51/claimcheck)** — deterministic Rust CLI that fails builds when prose quotes, numbers, or citations contradict their primary source text.
- **[`research-factory`](https://github.com/syz51/research-factory)** — contract gates, provenance checks, and quality pipelines for AI research repositories (paired with [`papers`](https://github.com/syz51/papers) and [`prov`](https://github.com/syz51/prov)).
- **[`agent-board`](https://github.com/syz51/agent-board)** — durable cross-machine work queue, file leases, and handoffs for multi-agent coding sessions (with [`agentprof`](https://github.com/syz51/agentprof) and [`ciwatch`](https://github.com/syz51/ciwatch)).
- **[`agent-desktop`](https://github.com/syz51/agent-desktop)** — fast AX-tree computer-use daemon and MCP server across macOS and Linux Tailscale fleets.

---

## 2. Formalized Mathematics in Lean 4

Mathlib-closed Lean 4 (`v4.36.0` on current releases) formalizations structured for fast external audit: raw-Mathlib top-level statements in `lean/Headline.lean`, explicit assumption/prerequisite audits in `lean/DEPARTURES.md`, high-precision FLINT/Arb numerical cross-checks, and public multi-kernel CI (`lake comparator`, Rust `nanoda_bin` & `con-ron`, Lean `con-leche` & `lean4lean`, standard axioms `propext`, `Classical.choice`, `Quot.sound` only).

- **Critical $k = 1/2$ Negative Moments under RH:** [`rh-critical-khalf-micro-window-mvt`](https://github.com/syz51/rh-critical-khalf-micro-window-mvt) ([Hexagon](https://hexagonmath.org/2612.01608) · [Zenodo](https://doi.org/10.5281/zenodo.24990953) · [Palomar](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-09-000044&version=1) · [`Headline.lean`](https://github.com/syz51/rh-critical-khalf-micro-window-mvt/blob/main/lean/Headline.lean)) — sharp $O(\delta^{-1/4})$ upper bound across $c/\log T \le \delta \le 1/2$, closing the critical endpoint of Bui–Florea–Heycock (2026) down to $1/\log T$ ($\delta = o(1/\log T)$ open).
- **Rigid Alternative Hypothesis under RH:** [`rh-zero-hardgap-alternative-hypothesis`](https://github.com/syz51/rh-zero-hardgap-alternative-hypothesis) ([Hexagon](https://hexagonmath.org/2612.01269) · [Zenodo](https://doi.org/10.5281/zenodo.25079658) · [`Headline.lean`](https://github.com/syz51/rh-zero-hardgap-alternative-hypothesis/blob/main/lean/Headline.lean)) — Chowla-free asymptotic refutation of rigid zero-hard-gap Alternative-Hypothesis lattices, smooth/Gevrey shell-energy closures, and unconditional $W^{1,1}$ regularity barrier under RH.
- **Zero-RH Analysis & Matrix Inequalities:** [`hardy-h6-backward-shift-norm`](https://github.com/syz51/hardy-h6-backward-shift-norm) ([Zenodo](https://doi.org/10.5281/zenodo.24857837) · [Palomar](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-06-000042&version=1)) & full preprint archive in [`syz51/math`](https://github.com/syz51/math).

*Transparency note:* I build and run the AI-assisted research and formal-verification pipeline rather than verifying proofs by hand myself, and I take responsibility for everything posted under my name. Every numbered theorem is machine-checked directly from standard Mathlib definitions so statement fidelity and prior art can be audited in `Headline.lean` and `DEPARTURES.md`.
