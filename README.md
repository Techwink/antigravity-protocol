# Antigravity Operating Protocol Plugin

Opt-in Antigravity plugin enforcing evidence-first RCA, the explicit `implement` execution gate, strict Semantic Versioning, and Git commit safeguards—without affecting trial, demo, or scratch projects.

## Setup on Each Machine

Clone this repository into your home directory (`~/antigravity-protocol`):

```bash
git clone <your-github-repo-url> ~/antigravity-protocol
```

On Windows PowerShell:

```powershell
git clone <your-github-repo-url> "$env:USERPROFILE\antigravity-protocol"
```

## Enable in a Specific Project

Create `.agents/plugins.json` in the root of any project where you want this protocol active:

```json
{
  "entries": [
    { "path": "~/antigravity-protocol/plugins" }
  ]
}
```

- Projects **with** `.agents/plugins.json` load `operating-protocol` from Turn 1.
- Trial, demo, or scratch projects **without** `.agents/plugins.json` stay unaffected.
- If you do not want `.agents/plugins.json` tracked in a shared team repository, add `.agents/plugins.json` to `.git/info/exclude` (or your global gitignore).

## Updating Across Machines

1. Edit `plugins/operating-protocol/rules/AGENTS.md` or skills under `plugins/operating-protocol/skills/`, and bump `"version"` in `plugins/operating-protocol/plugin.json`.
2. Commit and push to GitHub.
3. Run `git pull` inside `~/antigravity-protocol` on your other machines.

## Bundled Skills (Auto-Triggered by `AGENTS.md`)

You do not need to invoke these manually—`AGENTS.md` triggers them at the appropriate stage:

- **`office-hours`**: Pre-PRD scope & MVP interrogation before writing a feature PRD.
- **`cso-security`**: Targeted STRIDE / OWASP Top 10 security audit for auth, API, DB, input, or dependency changes.
- **`ui-qa`**: Live browser verification via Antigravity's native `browser` subagent when web UI/routes change.

## Optional Companion Plugin (`egm`)

For high-risk or complex architectural PRDs, install the Elephant-Goldfish Model (`egm`) plugin on new machines to run fresh-context subagent reviews (`/egm:egm-review`) alongside this protocol:

- Repository: `https://github.com/google/elephant-goldfish-model`
- CLI install (if `agy` CLI is available): `agy plugin install https://github.com/google/elephant-goldfish-model`

## Optional Content & Outreach Skills (`marketingskills`, Way 2)

For projects that generate SMS, WhatsApp, email, or marketing copy, clone `coreyhaines31/marketingskills` into `~/marketingskills` on each machine:

```bash
git clone https://github.com/coreyhaines31/marketingskills.git ~/marketingskills
```

Then enable only the relevant skills in that project's `.agents/skills.json` (and update via `git pull` inside `~/marketingskills`):

```json
{
  "entries": [
    {
      "path": "~/marketingskills/skills",
      "include_only": ["copywriting", "cold-email", "emails", "sms"]
    }
  ]
}
```

*(Note: **Section 2.3 Anti-Ban Gate** in `AGENTS.md` always overrides any external skill's outreach suggestions.)*
