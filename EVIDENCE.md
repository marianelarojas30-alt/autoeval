> © 2026 Marianela Bourgault. Methods kept private. Results shown. Sole author.

# Self-Check Gate (autoeval) — Robustness & Cybersecurity Evidence

**Built to the requirements of EU AI Act Article 15 (accuracy, robustness and cybersecurity) and the technical‑documentation structure of Annex IV**, and cross‑walked to OWASP, NIST, MITRE ATLAS, ISO/IEC, and the published evaluation practices of the major AI labs (Anthropic, OpenAI, NVIDIA).

This is self‑produced technical evidence — not a notified‑body conformity assessment. The EU harmonised standards (CEN‑CENELEC JTC 21) are still in development; "built to the requirements of" means the Regulation's own text, not a certificate I do not hold. Every number below is **measured**, never estimated. The behaviour is verifiable by running the test suite; what is **not** published is *how* the tool decides — the engine ships encrypted. Results are shown; the method is kept private.

## 1. Intended purpose (Annex IV §1)

A fail-closed gate for an agent's own actions: a claim is approved only if its evidence **deterministically** proves it. If the evidence does not support the claim, the action is rejected.

## 2. The honest thesis

An agent that grades its own work with another model just moves the trust problem. This gate is deterministic: it checks declarative rules (must-contain, must-not-contain, within-set, claim-backed-by-proof) and rejects anything whose evidence does not hold — no model in the loop to be talked around.

## 3. Results — measured (Annex IV §2–§3; EU AI Act Art. 15)

| Metric | Result | Honest reading |
|---|---:|---|
| Red-team battery (unsupported claims), reproduced & pinned | **8 cases** | Pinned as permanent regressions. |
| Approval without supporting evidence | **0** | Fail-closed: no proof → rejected. |
| Test suite | **17/17 passing, 0 failing** | Zero runtime dependencies; built in layers; fails closed. |

Each reproduced attack is pinned as a permanent regression test, so the same break cannot return.

## 4. Standards cross‑walk

| Framework | Where autoeval maps |
|---|---|
| **EU AI Act Art. 15** | Robustness + cybersecurity against unsupported / fabricated agent claims and actions, overreliance — resilience to third parties exploiting the system's vulnerabilities. |
| **EU AI Act Annex IV / Art. 11** | This document follows the Annex IV technical‑documentation structure. |
| **EU AI Act Art. 9** | Red‑team findings are reproduced, fixed fail‑closed, and pinned — a running risk‑management loop. |
| **OWASP** | LLM09 Overreliance, OWASP Top 10 for Agentic Applications (unsafe autonomy). |
| **NIST** | AI RMF 1.0 / AI 600‑1 — Measure & Manage (measured adversarial testing + mitigation). |
| **MITRE ATLAS** | ML Attack Staging / unsafe action. |
| **ISO/IEC** | 42001 (AI management system), 24029 (robustness), 23894 (AI risk) — practices mirrored. |
| **Anthropic / OpenAI / NVIDIA** | Evaluation practice: measured results, false‑alarm honesty, an own red team, and a reproducible test suite. |

## 5. Limitations, stated plainly (Annex IV §3; Art. 13 transparency)

- It enforces declarative, deterministic rules; it is not a semantic truth oracle and does not judge claims no rule covers.
- The quality of the gate is the quality of the rules given to it.

## 6. How the numbers were produced

The full test suite — **17/17 passing, with 8 red‑team cases pinned as permanent regressions** — runs in the private source repository; every reproduced attack is kept as a test so the same break cannot return. This published repository ships the **armored engine only** (no `lib/`, no test sources), so the method cannot be read; the tool's behaviour is exercisable directly against the published binary using the examples in the README. Methods kept private. Results shown.

Methods kept private. Results shown. Attacked by my own red team — I found and fixed real bugs before you ever ran it.
