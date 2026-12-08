# Adding a new skill

The rule that governs everything below: **the repository stores metadata only**. A new entry is a row of URLs and labels, never a copy of the skill.

## 1. Find the official source

- Start from a discovery source: GitHub Trending, `github.com/topics/agent-skills`, a skill leaderboard, or a search.
- A leaderboard is a discovery list, not a verification source.
- Confirm the repository is the original upstream, not a fork, a copy or a suspicious mirror.
- Note the owner, the repository, the default branch and the exact path of the skill file.

## 2. Resolve the branch and path

- Read the real default branch (`main`, `master`, `dev`, …). Never assume `main`.
- Locate the actual `SKILL.md` inside the repository tree. A repository may hold many independent skills, each with its own path.
- Never derive a RAW URL from the repository name alone.

## 3. Build and verify the RAW URL

```
https://raw.githubusercontent.com/OWNER/REPOSITORY/BRANCH/PATH/TO/SKILL.md
```

Fetch it and confirm:

- the response is successful;
- the body is real, non-empty skill text with meaningful frontmatter;
- the URL points at the raw file, not at a directory or an HTML page;
- the content is a skill, not a licence, a changelog or a template.

A URL that fails any check is not registered.

## 4. Screen for security and quality

Check the body for:

- instruction injection aimed at the agent, not the task;
- requests for secrets, tokens, passwords or environment values;
- mandatory package installation or a native binary the environment may not have;
- shell commands unrelated to the skill's purpose;
- unauthorized file modification or deletion;
- dangerous automation such as wiping data, changing credentials or publishing content;
- remote dependencies that fetch and execute further code.

Then classify:

| Status | Meaning |
|---|---|
| `verified` | Self-contained, runs from prompt instructions, safe to activate |
| `limited` | Genuinely useful but needs an external capability (native binary, MCP server, hosted API, paid key, local build). Document it in the discovery report, keep it out of the active registry |
| `rejected` | Malicious, offensive-only, project-specific, broken, or low value. Document the reason |

Cybersecurity skills are accepted only for defensive review, hardening and authorised testing.

## 5. Generate the command name

- lowercase, short, memorable;
- unique across the registry;
- it should suggest the skill's purpose;
- on collision, pick a distinct alternative rather than overwriting;
- never shadow a router command (`/help`, `/list`, `/search`, `/info`, `/sources`) or an existing entry.

## 6. Add the registry entry

Insert one object under `commands` in `config/commands.json`:

```json
"/your-command": {
  "name": "Skill Display Name",
  "description": "One line taken from the skill's own frontmatter.",
  "category": "development",
  "raw_url": "https://raw.githubusercontent.com/OWNER/REPO/BRANCH/PATH/SKILL.md",
  "repository": "https://github.com/OWNER/REPO",
  "skill_path": "PATH/SKILL.md",
  "branch": "BRANCH",
  "author": "OWNER",
  "status": "verified",
  "compatibility": "no-install",
  "verified_date": "YYYY-MM-DD",
  "upstream_commit": "<sha at verification time>",
  "supporting_files_base": "https://raw.githubusercontent.com/OWNER/REPO/BRANCH/PATH/TO/DIR"
}
```

Rules: one `raw_url` per entry, no duplicate URL records, no skill body in the registry.

## 7. Update the docs

- Regenerate the catalogue table in `docs/COMMANDS.md`.
- Add the skill to `reports/skill-discovery.md`: repository, verified RAW URL, generated command, category and the reason it was selected.
- Update the category counts in `README.md` if a category total changes.

## 8. Test

Run the validation checklist:

1. Invoke the new command with a real task. Only its own RAW URL may load.
2. Invoke a different command. That command's URL must load instead — no carry-over.
3. Invoke an unknown command. Expect the unknown-command reply.
4. Invoke the new command with no task. Expect a request for the task.
5. Point a temporary entry at an unreachable URL and confirm a clear retrieval failure with no local fallback.
6. Validate the registry: valid JSON, unique commands, unique RAW URLs, no broken mappings, no rejected skill in the active list.
7. Audit the repository: no cloned skill, no downloaded skill body, no installed dependency, no cached skill content.

## 9. Commit

Only metadata, router text and documentation change. Never commit a fetched skill file.
