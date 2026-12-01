# Antigravity Operating Protocol Plugin

Opt-in Antigravity plugin enforcing evidence-first RCA, `office-hours` + PRD-first workflow, `implement` execution gate, 3rd-party anti-ban safeguards, domain-relevant communication templates, 3-tier verification, strict Semantic Versioning, and Git commit safeguards—without affecting trial, demo, or scratch projects.

## Prerequisites (Fresh Windows 11 Machine)

Windows 11 Home does not include Git by default. If you only have Antigravity and Chrome installed, install **Git for Windows** first (in PowerShell), then reopen PowerShell:

```powershell
winget install --id Git.Git -e --source winget
```

- If this repository is private, the first `git clone` will prompt you to sign in to GitHub in Chrome via Git Credential Manager.
- Keep `%USERPROFILE%\.gemini\GEMINI.md` empty/absent so trial and demo projects stay unaffected.

## Enable in a Specific Project

Inside the root of any Git project (`git init` first if it is a brand-new folder), clone this repository into `.agents/plugins/operating-protocol` and exclude `.agents/` locally so it is never committed:

**Windows PowerShell:**
```powershell
git clone https://github.com/Techwink/antigravity-protocol.git .agents\plugins\operating-protocol
Add-Content -Path ".git\info\exclude" -Value ".agents/" -Encoding ascii
```

**macOS / Linux (Bash):**
```bash
git clone https://github.com/Techwink/antigravity-protocol.git .agents/plugins/operating-protocol
echo ".agents/" >> .git/info/exclude
```

- **Start a new Antigravity chat** (or reopen the project) after cloning so `operating-protocol` loads from Turn 1.
- Trial, demo, or scratch projects **without** `.agents/plugins/operating-protocol/` stay completely unaffected.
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

**Windows PowerShell:**
```powershell
git clone https://github.com/google/elephant-goldfish-model.git "$env:USERPROFILE\.gemini\config\plugins\egm"
```

**macOS / Linux / Antigravity CLI:**
```bash
git clone https://github.com/google/elephant-goldfish-model.git ~/.gemini/config/plugins/egm
# Or, if agy CLI is installed:
agy plugin install https://github.com/google/elephant-goldfish-model
```
