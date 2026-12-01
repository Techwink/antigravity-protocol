# Antigravity Operating Protocol Plugin

Opt-in Antigravity plugin enforcing evidence-first RCA, `office-hours` + PRD-first workflow, `implement` execution gate, 3rd-party anti-ban safeguards, domain-relevant communication templates, 3-tier verification, strict Semantic Versioning, and Git commit safeguards—without affecting trial, demo, or scratch projects.

## Enable in a Specific Project

Clone this repository directly into `.agents/plugins/operating-protocol` inside any project where you want the protocol active, and exclude `.agents/` locally so it is never committed to the project's Git:

```bash
git clone https://github.com/Techwink/antigravity-protocol.git .agents/plugins/operating-protocol
echo ".agents/" >> .git/info/exclude
```

- Projects **with** `.agents/plugins/operating-protocol/` load `operating-protocol` from Turn 1.
- Trial, demo, or scratch projects **without** it stay completely unaffected.
- Using `.git/info/exclude` keeps `.agents/` untracked locally without modifying the project's `.gitignore` (if a project already commits other team files under `.agents/`, exclude `.agents/plugins/` instead).

## Update Inside Any Project

Pull the latest protocol updates directly inside any project:

```bash
git -C .agents/plugins/operating-protocol pull
```

## Disable / Remove From a Project

Delete `.agents/plugins/operating-protocol` inside that project.

## Bundled Skills (Auto-Triggered by `AGENTS.md`)

You do not need to invoke these manually—`rules/AGENTS.md` triggers them at the appropriate stage:

- **`office-hours`**: Pre-PRD scope & MVP interrogation before writing a feature PRD.
- **`cso-security`**: Targeted STRIDE / OWASP Top 10 security audit for auth, API, DB, input, or dependency changes.
- **`ui-qa`**: Live browser verification via Antigravity's native `browser` subagent when web UI/routes change.
- **`copywriting` / `cold-email` / `emails` / `sms`**: Domain-relevant communication & outreach templates (always constrained by **Section 2.3 Anti-Ban Gate**).

## Optional Companion Plugin (`egm`)

For high-risk or complex architectural PRDs, install the Elephant-Goldfish Model (`egm`) plugin on new machines to run fresh-context subagent reviews (`/egm:egm-review`) alongside this protocol:

- Repository: `https://github.com/google/elephant-goldfish-model`
- CLI install (if `agy` CLI is available): `agy plugin install https://github.com/google/elephant-goldfish-model`
