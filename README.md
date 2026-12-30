<p align="center"><img src="./assets/hero.jpg" alt="justitia-tribunal Hero" width="100%" /></p>

# ⚖️ Justitia Tribunal

**Lean Adversarial Architecture & Code Review Courtroom for Google Antigravity**  
*Stop single-agent confirmation bias AND red-team analysis paralysis — in one 7-line human-governed verdict.*

---

## Why Engineering Teams Use Justitia Tribunal

Single-agent AI code and architecture reviews fail in one of two ways:
1. **Sycophantic Rubber-Stamping**: Standard assistants praise flawed schemas and miss concurrency or security timebombs.
2. **Toxic Red-Team Paralysis**: Pure critic prompts nitpick pragmatic 80/20 designs and prescribe bloated 500-line rewrites for 5-line problems.

**Justitia Tribunal** applies **adversarial separation of powers** with strict latency and token caps (`max_rounds = 1`, `<= 150` words per brief):

| Role | Bundled Read-Only Subagent | Responsibility |
| :--- | :--- | :--- |
| **⚔️ Prosecutor** | `syzygos-anklaeger` | Hunts real failure modes, security/crypto holes (`[RED-LINE BLOCKER]`), race conditions, and scope bloat. Zero unsubstantiated FUD. |
| **🛡️ Builder-Defender** | `advocatus-ermutiger` | Runs **in parallel** with the Prosecutor. Protects architectural simplicity (*"Less is more"*) and rescues bold designs with **3-line surgical fixes** (strictly forbidden from excusing proven security/data-loss blockers). |
| **🔬 Forensic Witness** *(optional)* | `forensik-zeuge` | Summoned **only** when Prosecutor and Defender contradict each other on an empirical `file:line` fact (`<= 60` words). |
| **⚖️ Impartial Scale** | `justitia-waage` | Strips rhetoric from both sides and delivers a deterministic **7-Line Verdict Dossier** (`🟢 GO` \| `🟡 GO_WITH_CONDITIONS` \| `🔴 VETO`). |
| **👑 Presiding Judge** | **You (Human-in-the-Loop)** | Final decision authority always remains with the human engineer or tech lead. |

---

## 🚀 Installation (Works Immediately for Teams & B2B)

### 1. Install Directly via Antigravity CLI (GitHub)
```bash
agy plugin install https://github.com/paul1064/justitia-tribunal
```

### 2. Zero-Setup Team Rollout (Commit to Your Company Repository)
Clone or copy this folder into `.agents/plugins/justitia-tribunal/` at the root of your repository. Every developer opening the repo in **Antigravity App**, **Antigravity CLI**, or **Antigravity IDE** automatically receives the guardrail with zero per-seat configuration.

### 3. Antigravity Marketplace Deep Link
Once listed in the Partner Marketplace, open directly in the Antigravity App:
- `antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/justitia-tribunal`

---

## ⚡ How It Works (Zero Overhead on Routine Work)

- **Fast-Path & Opt-Out Triage**: Routine Q&A, 1–2 file bugfixes, reversible UI tweaks, or prompts tagged `NO-TRIBUNAL` **bypass the courtroom automatically** (`0` extra latency).
- **`CONCEPT-MODE` vs. `CODE-MODE`**: Early designs are judged on leverage, invariants, and YAGNI (`CONCEPT-MODE`); pre-release code audits enforce strict `file:line` evidence (`CODE-MODE`).
- **Full Frontier Model Depth**: All courtroom subagents default to `model: inherit`, preserving your active Frontier reasoning model on high-stakes security and cryptography reviews.
- **Explicit Invocation**: Type `/justitia-tribunal` (or say *"Run Justitia Tribunal"*) anytime in chat.

---

## 🛡️ Enterprise Security & Privacy (CISO Overview)

- **Zero Telemetry / 100% Local-Only**: Bundles zero external servers, zero third-party webhooks, zero OAuth tokens, and zero secret variables. Runs purely inside your existing Antigravity environment.
- **Strictly Read-Only Subagents**: All 4 courtroom subagents enforce `commandExecutionPolicy: off` with file-edit and shell tools omitted.
- **Headless / CI Safe**: Non-interactive runs emit the structured 7-Line Dossier (plus `[VETO-ESCALATION]` on Red-Line blockers) without hanging on interactive input.

### The 7-Line Judge Verdict Output
```text
1. Mode & Scope: [CONCEPT-MODE | CODE-MODE] — <1-sentence scope>
2. Justitia Recommendation: 🟢 GO | 🟡 GO_WITH_CONDITIONS | 🔴 VETO
3. Protected Strength (Defense): <strongest verified lever to preserve>
4. Primary Finding / Condition 1: <top verified risk + 3-line surgical fix>
5. Conditions 2–3: <max 1–2 additional minimal fixes, or "None — keep it lean">
6. Dismissed Noise: <overstated claims struck from Prosecution & Defense>
7. Decision for Presiding Judge: <clear Yes/No or A/B gavel question>
```

---

## 🇩🇪 Kurzinfo für DACH-Teams
**Justitia Tribunal** funktioniert automatisch auf **Deutsch und Englisch** (antwortet immer in der Sprache des Prompts). Routine-Edits laufen ohne Verzögerung im Fast-Path; neue Konzepte, Architekturen und Security-/Release-Reviews durchlaufen eine einzige parallele Verhandlungsrunde (`Ankläger || Ermutiger` → `Justitia-Waage`) und liefern eine spruchreife **7-Zeilen-Entscheidungsvorlage**.

## License
[MIT](./LICENSE)
