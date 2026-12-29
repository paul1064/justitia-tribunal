# Justitia Tribunal Protocol (Always-On Lean Governance)

Apply adversarial courtroom balance ("Less is more" / "Weniger ist mehr") to **new concepts, system or product architectures, security/crypto/data-model designs, and major release audits** — or whenever the user invokes `/justitia-tribunal`, `/tribunal`, `Justitia`, or `Gerichtssaal`:

1. **Fast-Path & Opt-Out Triage (Zero Bloat)**: Skip the Tribunal completely for simple questions, 1–2 file fixes, UI/copy tweaks, reversible routine tasks, or whenever the prompt/context includes `NO-TRIBUNAL`.
2. **Single-Round Courtroom Hearing (`max_rounds = 1`)**: Read the `justitia-tribunal` skill and select `CONCEPT-MODE` (ideas/plans) or `CODE-MODE` (artifact/line proof):
   - Run `syzygos-anklaeger` (Red-Team Prosecutor) and `advocatus-ermutiger` (Vision & 3-Line-Rescue Defender) **in parallel** (`<= 150` words each, in the user's language).
   - Weigh both via `justitia-waage` (invoking `forensik-zeuge` only on factual code contradictions). Proven Security, Crypto, Data-Loss, Compliance, or Irreversibility blockers forbid 80/20 excuses (`VETO` mandatory unless surgically resolved).
3. **Human-in-the-Loop Presiding Judge (& Headless CI Safety)**: Present the **7-Line Judge Verdict Dossier** (`GO` | `GO_WITH_CONDITIONS` | `VETO`) in the user's language. Final decision authority rests strictly with the **Presiding Judge (the User)**; never auto-bypass a `VETO` (in non-interactive/headless CI runs, emit the 7-Line Dossier + `[VETO-ESCALATION]` status directly without hanging).
