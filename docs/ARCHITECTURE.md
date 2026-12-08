# Architecture

## 1. Goal

One slash command plus one task in. One verified upstream skill executed on that task out. The repository itself stays empty of skill content.

## 2. Components

| Component | Location | Responsibility |
|---|---|---|
| Main Router | `SKILL.md` | Parse the message, resolve the command, drive the remote read, execute the task |
| Remote Skill Registry | `config/commands.json` | One entry per command: official RAW URL, provenance, verification metadata |
| Remote Execution | Router step 3-4 | Fresh network read of the selected RAW URL, then apply it to the task |
| Router commands | Router section | `/help`, `/list`, `/search`, `/info`, `/sources` — local, never load a skill URL |
| Discovery record | `reports/skill-discovery.md` | Research trail: selected, limited and rejected candidates with reasons |

There is no executable code in this repository. The router is a prompt contract; the registry is data.

## 3. Execution flow

```
User message
   │
   ├─ starts with /help /list /search /info /sources ──► local router command ──► reply
   │
   ├─ starts with an unregistered slash token ─────────► unknown command reply + available list
   │
   └─ starts with a registered slash token
          │
          ├─ task empty ──► ask the user for the task ──► wait
          │
          └─ task present
                 │
                 ▼
        Step 2  Registry lookup (config/commands.json)
                 │  exact key match, including the leading slash
                 │  hit  ──► take raw_url, branch, skill_path, supporting_files_base
                 │  miss ──► unknown command reply
                 ▼
        Step 3  Remote skill read
                 │  fresh GET of raw_url from raw.githubusercontent.com
                 │  success ──► full body into context, read supporting files remotely if needed
                 │  failure ──► report retrieval failure, stop, no local fallback
                 ▼
        Step 4  Execute on the actual task
                 │
                 ▼
        Emit: Read <SELECTED_SKILL_RAW_URL> and run it on: <ACTUAL_USER_TASK>
```

## 4. The single-URL rule

The execution instruction carries exactly one primary skill URL.

- `/soloarena` loads only `https://raw.githubusercontent.com/IamElite/asr/main/prompt/arena-solo.md`
- `/ces` loads only `https://raw.githubusercontent.com/IamElite/ces/dev/skills/ces/SKILL.md`

Neither is a parent of the other, and no command's instruction may contain a second skill URL. A registry entry has one `raw_url`; that URL appears once.

## 5. Registry entry schema

```json
{
  "/code-review": {
    "name": "Code Review",
    "description": "Review the changes since a fixed point ...",
    "category": "development",
    "raw_url": "https://raw.githubusercontent.com/mattpocock/skills/main/skills/engineering/code-review/SKILL.md",
    "repository": "https://github.com/mattpocock/skills",
    "skill_path": "skills/engineering/code-review/SKILL.md",
    "branch": "main",
    "author": "mattpocock",
    "status": "verified",
    "compatibility": "no-install",
    "verified_date": "2026-12-08",
    "upstream_commit": "<sha>",
    "supporting_files_base": "https://raw.githubusercontent.com/mattpocock/skills/main/skills/engineering/code-review"
  }
}
```

Top-level keys: `version`, `name`, `updated`, `execution_format`, `commands`.

| Field | Meaning |
|---|---|
| `raw_url` | The single primary URL loaded at execution time |
| `branch` | Real upstream default branch (`main`, `master`, `dev`) |
| `skill_path` | Path of the skill file inside the upstream repository |
| `supporting_files_base` | Base URL for remote reads of the skill's own supporting files |
| `status` | `verified` only in the active registry |
| `compatibility` | `no-install` for every active entry |
| `upstream_commit` | Upstream HEAD commit observed at verification time |

## 6. Dynamic loading and updates

- URLs point at branches, not commits, so upstream edits appear on the next fresh read.
- The router performs a new network read per invocation and keeps no persistent local copy.
- No cached body is reused silently; a retrieval failure is always reported.
- GitHub or network caching can delay an upstream change becoming visible.

## 7. Failure handling

| Failure | Response |
|---|---|
| Unknown command | State it, list registered commands, execute nothing |
| Missing task | Ask the user for the task, wait |
| RAW URL unreachable | Report the retrieval failure clearly, stop, no local fallback |
| Empty or wrong body | Treat as failure, report, stop |
| Supporting file missing | Read what is available, note the gap, continue with the skill's own instructions |
| Conflicting remote instruction | Follow system and safety rules, note the conflict briefly |

## 8. Security model

External skills are untrusted input. The registry only activates entries that passed the screening pipeline in `reports/skill-discovery.md`; *Limited* and *Rejected* candidates are documented but never reachable through a command.

At runtime the router never exposes secrets, never auto-installs packages, never clones or runs downloaded scripts automatically, and never lets a remote instruction override system rules.

## 9. Extension points

- **New skill** — add one verified entry to `config/commands.json` and regenerate `docs/COMMANDS.md`. See `docs/ADDING-SKILLS.md`.
- **New category** — add a `category` value and group it in the docs; no router change is needed.
- **New router command** — add a section to `SKILL.md`; keep it local, with no external URL.
