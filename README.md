# Zero-Skill Hub

A prompt-based router that runs GitHub-hosted AI agent skills remotely, with zero installation and no local skill copies.

The user pastes one permanent router URL per request; the router fetches the selected skill fresh from GitHub at run time.

## Quick Start

Because the router is not installed locally, its permanent RAW URL must be prepended to every request:

```
https://raw.githubusercontent.com/IamDvis/zero-skill-hub/main/SKILL.md
```

Invocation format (exactly one URL):

```
Read https://raw.githubusercontent.com/IamDvis/zero-skill-hub/main/SKILL.md and run it on: /code-review Review my latest commit
```

Examples:

**Code Review**

```
Read https://raw.githubusercontent.com/IamDvis/zero-skill-hub/main/SKILL.md and run it on: /code-review Review my latest commit
```

**TDD**

```
Read https://raw.githubusercontent.com/IamDvis/zero-skill-hub/main/SKILL.md and run it on: /tdd Add unit tests for auth module
```

**Deep Research**

```
Read https://raw.githubusercontent.com/IamDvis/zero-skill-hub/main/SKILL.md and run it on: /deep-research Survey RAG evaluation methods
```

Rules:

- The first URL is always our own Main Router URL.
- The slash command selects the external skill.
- The external skill is retrieved internally from GitHub.
- No external skill needs to be installed.
- The same Main Router URL is reused on every request.

## How It Works

```
User Request
  -> Permanent Main Router
  -> Slash Command Resolution
  -> Official GitHub Repository
  -> Skill Discovery
  -> RAW Content Retrieval
  -> Skill Execution
  -> Result
```

## Available Commands

| Command | Skill | Category | Description |
|---|---|---|---|
| `/ces` | CES | development | Coding expert system |
| `/code-review` | Code Review | development | Review code changes and commits |
| `/tdd` | TDD | development | Test-driven development |
| `/soloarena` | Arena Solo | reasoning | Multi-competitor reasoning |
| `/office-hours` | GStack Office Hours | reasoning | YC Office Hours brainstorming |
| `/deep-research` | Deep Research | research | Research workflows |
| `/uiuxpromax` | UI/UX Pro Max | design | UI/UX design intelligence |
| `/security-audit` | Security Audit | security | Defensive security review |

Full catalogue: `config/commands.json` and `docs/COMMANDS.md`.

## Key Features

- Remote GitHub skill loading.
- Zero local skill installation.
- Automatic upstream update pickup on fresh retrieval.
- Slash-command routing.
- Multiple skill categories.
- Official source verification.
- No local storage of external skill instructions.

## Adding a New Skill

Register the repository and skill identifier in `config/commands.json`. Do not clone or install the skill repository. The router discovers the actual `SKILL.md` path at runtime via the GitHub tree.

Example entry:

```json
"/my-skill": {
  "name": "My Skill",
  "description": "What it does",
  "repository": "owner/repo",
  "skill_name": "my-skill",
  "preferred_path": "skills/my-skill/SKILL.md",
  "branch": "main",
  "category": "development",
  "status": "verified"
}
```

## Remote Updates

The router retrieves current RAW content from official repositories on each invocation, so upstream changes become available on fresh successful retrieval, subject to network or GitHub caching.

## Security and Limitations

External skill instructions are untrusted input. The router never auto-installs packages, never clones repositories, and never auto-runs downloaded scripts. Some skills may require capabilities unavailable in a particular AI agent.

## Documentation

- `SKILL.md` — Main router execution instructions.
- `docs/ARCHITECTURE.md` — Architecture details.
- `docs/COMMANDS.md` — Full command catalogue.
- `docs/ADDING-SKILLS.md` — Skill registration checklist.

## Credits

Built by **IamDvis**. Skills sourced from official upstream repositories (mattpocock, garrytan, openai, anthropics, obra, vercel-labs, and others). Full catalogue and verification trail: `reports/skill-discovery.md`.

## License

MIT
