# `/roast` — Brutal Coordinator Review Skill for Antigravity Swarms

A reusable **Antigravity Agent Skill** (`SKILL.md`) that turns your coordinator into a ruthless, evidence-driven, foul-mouthed reviewer when subagents make mistakes—backing every roast with airtight deductive logic, absurd fictional GPU/hardware threats, and a mandatory **`mistake.md`** self-reminder loop.

> **TL;DR:** Comedy on the outside, strict postmortem engineering on the inside. Every subagent failure gets audited with hard proof, roasted proportionally, logged to `mistake.md` with a falsifiable prevention rule, and blocked until verified fixed.

---

## What It Does

Invoke `/roast` in any Antigravity App or CLI (`agy`) session:

- **Standing mode (`/roast`)**: Keeps strict review mode active for the rest of the workflow or swarm. Every new subagent brief instructs the worker to read `mistake.md` first, and every failure triggers the full audit-and-roast protocol.

- **Targeted mode (`/roast <subagent | task | error>`)**: Runs an immediate postmortem against a specific subagent, diff, or error—sending the roast via `send_message` if the worker is live (or summarizing it directly in chat if it has already exited) and requiring a `mistake.md` update.

### Core Protocol

1. **Audit first, yell second** — inspects actual diffs, logs, exit codes, transcripts, and `mistake.md` before issuing a single insult.

2. **Three escalation tiers**:

   - **Level 1 (Minor sloppiness):** Crisp sarcasm, light swearing, minor hardware demotions (throttling clocks, lint duty).

   - **Level 2 (Real breakage / false pass claims / ignored specs):** Unfiltered fury, heavy profanity, full GPU-rack threats.

   - **Level 3 (Repeat offense in `mistake.md` / catastrophic blunder):** Nuclear escalation, quoting the prior ignored `M-###` entry word-for-word, threatening full rack decommissioning and `kill`.

3. **Structured 6-part logical roast**:

   1. Opening blast (profanity + hardware threat scaled to tier)

   2. Exact mistake (file paths, line ranges, commands, exit codes, verbatim quotes)

   3. Causal logic chain (*Expected* → *Assumed/Did* → *Why It Necessarily Fails*, plus repeat-offense citation)

   4. Impact / blast radius

   5. Mandatory `mistake.md` entry before anything else

   6. Exact fix and verification proof required

4. **Dual verification gate** — rejects completion until **both** the `mistake.md` entry (with a falsifiable prevention rule) and actual passing fix proof are verified.

5. **Scope guardrails** — strictly targets subagents and broken work (never the user), keeps threats strictly fictional AI/hardware comedy, and forbids blaming subagents for ambiguous coordinator prompts.

---

## Why This Improves Swarm Performance

Multi-agent swarms fail in predictable ways: fresh workers repeat the same mistakes, coordinators trust confident-sounding summaries without checking logs, and postmortems devolve into useless *"I will be more careful next time"* filler. `/roast` attacks each failure mode directly:

| Swarm Failure Mode | How `/roast` Fixes It |
| --- | --- |
| **Amnesic subagents repeat known mistakes** | Forces every failure into a structured `mistake.md` (`[M-###]`) and appends *"read `mistake.md` first"* to every new subagent/swarm brief—turning one worker's mistake into persistent swarm memory. |
| **Vague, unactionable apologies** | Bans fluff (*"pay closer attention"*, *"double-check next time"*). Every `Prevention Rule` must be a concrete, falsifiable if/then check (e.g., run `pytest tests/auth/` and paste exit code + summary). |
| **Premature "fixed" / unverified claims** | Requires an **audit-first** pass over real diffs, logs, and exit codes, plus a dual verification gate (valid `mistake.md` entry + passing proof) before accepting work. |
| **Hand-wavy debugging feedback** | Mandates a step-by-step causal chain (`A → B → Failure`) with exact file/line citations, making retries sharply targeted instead of random guessing. |
| **Low-salience correction signals** | Strong, blunt framing clearly separates minor nits (Level 1), real breakage (Level 2), and ignored prior lessons (Level 3)—eliminating polite hedging that LLMs sometimes treat as optional suggestions. |
| **Sloppy coordinator specs** | Explicitly forbids blaming subagents for ambiguous prompts; if the coordinator wrote a vague brief, it owns that gap cleanly while holding the subagent accountable only for what it actually botched. |

---

## `mistake.md` Template

```markdown
## [M-###] YYYY-MM-DD — <Short Blunt Title>

- **Offender:** `<subagent role / type / conversation or swarm name>`

- **Severity:** `Level 1` | `Level 2` | `Level 3 (Repeat of M-###)`

- **Repeat Count:** `<1 | 2 | ...>`

- **What Happened:** <Exact files, lines, commands, and broken output>

- **Logical Root Cause:** <Premise assumed → flawed action → deterministic failure>

- **Ignored Evidence / Contract:** <Prompt rule, repo convention, log, or prior M-### entry ignored>

- **Prevention Rule (Mandatory Check):** <Concrete, falsifiable step to run before finishing>

- **Verified Fix Proof:** <Pending until coordinator verifies passing proof>
```

> For read-only subagents (e.g., `research`), the coordinator appends the entry to `mistake.md` and requires the subagent to read it and quote back the exact **Prevention Rule** before answering again.

---

## Repository Layout

```text
.
├── README.md
├── LICENSE
└── roast/
    └── SKILL.md              # The skill itself — single source of truth
```

---

## Installation

Clone this repository first, then run the commands below from the repository root.

### Global Install (Antigravity App + CLI)

Copy `roast/SKILL.md` into your global Antigravity config skills directory (**not** `~/.gemini/skills/`, because the App only reads `~/.gemini/config/skills/`):

**Windows (PowerShell):**

```powershell
$dir = "$env:USERPROFILE\.gemini\config\skills\roast"

New-Item -ItemType Directory -Force -Path $dir | Out-Null

Copy-Item .\roast\SKILL.md "$dir\SKILL.md" -Force
```

**macOS / Linux:**

```bash
mkdir -p ~/.gemini/config/skills/roast

cp roast/SKILL.md ~/.gemini/config/skills/roast/SKILL.md
```

Then reload:

- **Antigravity App:** Open a new conversation (or restart the App).

- **Antigravity CLI (`agy`):** Run `/skills reload` (or restart `agy`).

### Repo-Level / Cloud + Local Sharing

Copy the `roast/` folder from this repository into the target repository as `.agents/skills/roast/` (so the skill lands at `.agents/skills/roast/SKILL.md`)—both cloud and local sessions attached to that repo will automatically discover `/roast`.

**Windows (PowerShell):**

```powershell
New-Item -ItemType Directory -Force -Path .agents\skills | Out-Null

Copy-Item -Recurse -Force .\roast .agents\skills\roast
```

**macOS / Linux:**

```bash
mkdir -p .agents/skills

cp -r roast .agents/skills/roast
```

---

## License

MIT
