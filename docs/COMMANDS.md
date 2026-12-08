# Command Catalogue

50 registered commands. Every row maps one slash command to exactly one official upstream RAW URL.

Live source of truth: `config/commands.json`. Verification date: 2026-12-08.

## How to call

```
/<command> <your actual task>
```

The command token selects the skill. Everything after it is the task, and the task alone is what the skill is run on.

```
/soloarena Design a scalable Telegram bot architecture
/ces Fix my existing FastAPI application
/security-audit Review this repository for hardcoded credentials
```

## Reasoning (2)

| Command | Skill | Upstream | Description |
|---|---|---|---|
| `/office-hours` | GStack Office Hours | [garrytan/gstack](https://github.com/garrytan/gstack) | YC Office Hours — two modes. Use for: brainstorm this, is this worth building. (gstack) |
| `/soloarena` | Arena Solo | [IamElite/asr](https://github.com/IamElite/asr) | Advanced multi-competitor reasoning, attack, defend and final judging workflow. |

## Development (14)

| Command | Skill | Upstream | Description |
|---|---|---|---|
| `/caveman` | Caveman | [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | Terse caveman voice: answer first, fluff gone, every technical fact kept. Use for /caveman, "caveman mode", "talk like caveman", "be brief", "less... |
| `/ces` | CES | [IamElite/ces](https://github.com/IamElite/ces) | Use for software engineering tasks: debug and fix bugs, build features, inspect code, refactor, review code, work with APIs, databases, Telegram bo... |
| `/code-quality-review` | Code Review And Quality | [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | Conducts multi-axis code review. Use before merging any change. Use when reviewing code written by yourself, another agent, or a human. Use when yo... |
| `/code-review` | Code Review | [mattpocock/skills](https://github.com/mattpocock/skills) | Review the changes since a fixed point (commit, branch, tag, or merge-base) along two axes: Standards (does the code follow this repo's documented... |
| `/codebase-design` | Codebase Design | [mattpocock/skills](https://github.com/mattpocock/skills) | Shared vocabulary for designing deep modules. Use when the user wants to design or improve a module's interface, find deepening opportunities, deci... |
| `/debugging` | Debugging And Error Recovery | [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | Guides systematic root-cause debugging. Use when tests fail, builds break, something that worked yesterday broke, behavior doesn't match expectatio... |
| `/diagnosing-bugs` | Diagnosing Bugs | [mattpocock/skills](https://github.com/mattpocock/skills) | Diagnosis loop for hard bugs and performance regressions. Use when the user says "diagnose"/"debug this", or reports something broken/throwing/fail... |
| `/git-workflow` | Git Workflow And Versioning | [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | Structures git workflow practices. Use when making any code change. Use when committing, branching, resolving conflicts, splitting uncommitted work... |
| `/karpathy-guidelines` | Karpathy Guidelines | [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) | Behavioral guidelines to reduce common LLM coding mistakes. Use when writing, reviewing, or refactoring code to avoid overcomplication, make surgic... |
| `/react-best-practices` | React Best Practices | [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) | React and Next.js performance optimization guidelines from Vercel Engineering. This skill should be used when writing, reviewing, or refactoring Re... |
| `/superpowers-tdd` | Superpowers TDD | [obra/superpowers](https://github.com/obra/superpowers) | Use when implementing any feature or bugfix, before writing implementation code |
| `/systematic-debugging` | Systematic Debugging | [obra/superpowers](https://github.com/obra/superpowers) | Use when encountering any bug, test failure, or unexpected behavior, before proposing fixes |
| `/tdd` | TDD | [mattpocock/skills](https://github.com/mattpocock/skills) | Test-driven development. Use when the user wants to build features or fix bugs test-first, mentions "red-green-refactor", or wants integration tests. |
| `/verification-before-completion` | Verification Before Completion | [obra/superpowers](https://github.com/obra/superpowers) | Use when about to claim work is complete, fixed, or passing, before committing or creating PRs - requires running verification commands and confirm... |

## Productivity (6)

| Command | Skill | Upstream | Description |
|---|---|---|---|
| `/brainstorming` | Brainstorming | [obra/superpowers](https://github.com/obra/superpowers) | You MUST use this before any creative work - creating features, building components, adding functionality, modifying behavior, or planning anything... |
| `/create-prd` | Create PRD | [phuryn/pm-skills](https://github.com/phuryn/pm-skills) | Create a lean, decision-ready Product Requirements Document with an 8-section template: summary, contacts, background, objective, market segments,... |
| `/planning-with-files` | Planning With Files | [OthmanAdi/planning-with-files](https://github.com/OthmanAdi/planning-with-files) | Persistent file-based planning for multi-step AI-agent work. Keeps task_plan.md, findings.md, and progress.md on disk; lifecycle hooks inject selec... |
| `/prioritization` | Prioritization Frameworks | [phuryn/pm-skills](https://github.com/phuryn/pm-skills) | Reference guide to 9 prioritization frameworks with formulas, when-to-use guidance, and templates — RICE, ICE, Kano, MoSCoW, Opportunity Score, and... |
| `/task-breakdown` | Planning And Task Breakdown | [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | Breaks work into ordered tasks. Use when you have a spec or clear requirements and need to break work into implementable tasks. Use when a task fee... |
| `/to-spec` | To Spec | [mattpocock/skills](https://github.com/mattpocock/skills) | Turn the current conversation into a spec and publish it to the project issue tracker: no interview, just synthesis of what you've already discussed. |

## Design (9)

| Command | Skill | Upstream | Description |
|---|---|---|---|
| `/apple-design` | Apple Design | [dickwu/apple-design-skill](https://github.com/dickwu/apple-design-skill) | Reviews and improves iOS, macOS, and cross-platform UI/UX designs using Apple's Human Interface Guidelines. Evaluates accessibility, typography, co... |
| `/banner-design` | Banner Design | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | Design banners for social media, ads, website heroes, creative assets, and print. Multiple art direction options with optional generated or supplie... |
| `/design-system` | Design System | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | Token architecture, component specifications, and slide generation. Three-layer tokens (primitive→semantic→component), CSS variables, spacing/typog... |
| `/diagram-design` | Diagram Design | [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) | Create branded architecture, architecture delta, IT current-state, flowchart, sequence, state machine, ER/data model, steps, timeline, git graph, s... |
| `/frontend-design` | Frontend Design | [anthropics/skills](https://github.com/anthropics/skills) | Guidance for distinctive, intentional visual design when building new UI or reshaping an existing one. Helps with aesthetic direction, typography,... |
| `/impeccable` | Impeccable | [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | Use to design, redesign, critique, audit, polish or animate a frontend: websites, landing pages, dashboards, app UI, components, native iOS/Android... |
| `/theme-factory` | Theme Factory | [anthropics/skills](https://github.com/anthropics/skills) | Toolkit for styling artifacts with a theme. These artifacts can be slides, docs, reportings, HTML landing pages, etc. There are 10 pre-set themes w... |
| `/uiuxpromax` | UI UX Pro Max | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | UI/UX design intelligence for web, mobile, and desktop. This skill should be used when designing, building, reviewing, or fixing interfaces, includ... |
| `/web-design-guidelines` | Web Design Guidelines | [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) | Review UI code for Web Interface Guidelines compliance. Use when asked to "review my UI", "check accessibility", "audit design", "review UX", or "c... |

## Research (6)

| Command | Skill | Upstream | Description |
|---|---|---|---|
| `/customer-research` | Customer Research | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | When the user wants to run or synthesize customer research, or asks what customer quotes, reviews, or feedback really mean, what is safe to conclud... |
| `/deep-research` | Deep Research | [Imbad0202/academic-research-skills](https://github.com/Imbad0202/academic-research-skills) | Universal deep research agent team. 13-agent pipeline for rigorous academic research on any topic. 8 modes: full research, quick brief, paper revie... |
| `/icm-architect` | ICM Architect | [RinDig/icm-architect](https://github.com/RinDig/icm-architect) | Design a process, idea or body of knowledge into an ICM (Interpretable Context Methodology) workspace, where folder structure is the agent architec... |
| `/lead-research` | Lead Research Assistant | [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) | Identifies high-quality leads for your product or service by analyzing your business, searching for target companies, and providing actionable cont... |
| `/product-research` | Domain Aware Product Research | [Cindyzhan1/domain-aware-product-research-skill](https://github.com/Cindyzhan1/domain-aware-product-research-skill) | Help UX and Product Designers explore unfamiliar complex domains, discover hidden feature candidates, business rules and edge cases, and understand... |
| `/socratic-tutor` | Socratic Tutor | [janestreet/agent_skills](https://github.com/janestreet/agent_skills) | Structured Socratic tutoring when the user explicitly asks to be taught, quizzed, or drilled to mastery on a topic: diagnostic placement, a skill m... |

## Content (7)

| Command | Skill | Upstream | Description |
|---|---|---|---|
| `/cold-email` | Cold Email | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | When the user wants to write or run B2B cold outbound, or asks whether an opener, reason to reach out, or email works or why nobody replies: cold e... |
| `/content-research-writer` | Content Research Writer | [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) | Assists in writing high-quality content by conducting research, adding citations, improving hooks, iterating on outlines, and providing real-time f... |
| `/content-strategy` | Content Strategy | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | When the user wants to plan content, or asks which topic or piece to prioritize, what to write about, or why posts bring no customers: topic cluste... |
| `/copywriting` | Copywriting | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | When the user wants to write or rewrite page copy (homepage, landing, pricing, feature), or asks which headline, promise, or message to lead with.... |
| `/humanizer` | Humanizer | [blader/humanizer](https://github.com/blader/humanizer) | Rewrite AI-sounding text so it reads like the writer without changing what it says. Use when editing or reviewing prose for AI tells: not-X-but-Y c... |
| `/marketing-plan` | Marketing Plan | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | When the user wants a full marketing or go-to-market plan for a client, an advised company, or their own product, or asks how to sequence or priori... |
| `/seo-audit` | SEO Audit | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | When the user wants to audit or diagnose SEO, or asks why traffic dropped, a page won't rank, or whether a setup like canonicals, hreflang, or redi... |

## Creative (3)

| Command | Skill | Upstream | Description |
|---|---|---|---|
| `/algorithmic-art` | Algorithmic Art | [anthropics/skills](https://github.com/anthropics/skills) | Creating algorithmic art using p5.js with seeded randomness and interactive parameter exploration. Use this when users request creating art using c... |
| `/animation-vocabulary` | Animation Vocabulary | [emilkowalski/skills](https://github.com/emilkowalski/skills) | Reverse-lookup glossary that turns a vague description of a web animation or motion effect into its exact term ("the bouncy thing when a popover op... |
| `/make-the-film` | Make The Film | [JamesDimachkie/make-the-film](https://github.com/JamesDimachkie/make-the-film) | How to work when making a short film or motion piece with picture and sound from an open brief, such as a one-line prompt, a launch film, a title s... |

## Security (3)

| Command | Skill | Upstream | Description |
|---|---|---|---|
| `/security-audit` | Cloudflare Security Audit | [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) | Security guidance and vulnerability review for codebases, APIs, services, CLI tools, libraries, and daemons. Use for security questions, focused re... |
| `/security-best-practices` | Security Best Practices | [openai/skills](https://github.com/openai/skills) | Perform language and framework specific security best-practice reviews and suggest improvements. Trigger only when the user explicitly requests sec... |
| `/threat-modeling` | Security Threat Model | [openai/skills](https://github.com/openai/skills) | Repository-grounded threat modeling that enumerates trust boundaries, assets, attacker capabilities, abuse paths, and mitigations, and writes a con... |

## Router commands

| Command | Behaviour |
|---|---|
| `/help` | Usage instructions for the hub |
| `/list` | Every registered command grouped by category |
| `/search <keyword>` | Search names, categories and descriptions |
| `/info <command>` | Full details for one command |
| `/sources <command>` | Repository, skill path and verified RAW URL |

These five run inside the router and never load an external skill URL.

## Totals

| Category | Commands |
|---|---|
| reasoning | 2 |
| development | 14 |
| productivity | 6 |
| design | 9 |
| research | 6 |
| content | 7 |
| creative | 3 |
| security | 3 |
| **Total** | **50** |

