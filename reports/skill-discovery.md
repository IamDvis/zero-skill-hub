# Skill Discovery Report

Research date: 2026-12-08

Scope: find currently popular and trending GitHub AI agent skills that can be executed remotely from their official RAW URL, verify every URL, screen every skill for safety and no-install compatibility, and register the survivors as slash commands.

## 1. Summary

| Bucket | Count | In active registry |
|---|---|---|
| Verified and activated | 50 | yes |
| Limited, needs an external capability | 30 | no |
| Rejected | 18 | no |
| Verified but outside the 50-command cut | 61 | no |
| Repositories inspected | 69 | 27 upstream sources used |

Registry totals by category:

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

## 2. Discovery sources

Discovery used public rankings and search. A ranking was treated as a lead list only; every skill was then verified against its own GitHub repository and the actual file.

| Source | Role |
|---|---|
| [github.com/trending](https://github.com/trending) (daily and weekly) | Trending repositories |
| [skillleaderboard.com](https://www.skillleaderboard.com/) | Overall skill ranking |
| [skillleaderboard.com/trending](https://www.skillleaderboard.com/trending) | Trending skills with 7-day and 30-day growth |
| [github.com/topics/agent-skills](https://github.com/topics/agent-skills) | Topic index |
| [github.com/topics/claude-skills](https://github.com/topics/claude-skills) | Topic index |
| [github.com/search?q=SKILL.md&type=code](https://github.com/search?q=SKILL.md&type=code) | Code search for skill files |
| Web search for trending agent-skill repositories | Wider candidate pool |

Growth figures were read from the trending leaderboard and star counts from the GitHub repository page. Both are point-in-time signals and were used to prioritise inspection, never as proof of quality.

## 3. Repositories inspected

| Repository | Default branch | SKILL.md files found | Stars at research time |
|---|---|---|---|
| [Aaryan1524/Visualize](https://github.com/Aaryan1524/Visualize) | main | 1 | 1.3k |
| [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) | main | 27 | 35k |
| [Cindyzhan1/domain-aware-product-research-skill](https://github.com/Cindyzhan1/domain-aware-product-research-skill) | main | 1 | 653 |
| [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) | master | 32 | 81k |
| [DeadInternetStudios/100x-engineer-skill](https://github.com/DeadInternetStudios/100x-engineer-skill) | main | 13 | 5.3k |
| [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | main | 5 | 207k |
| [Donchitos/Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios) | main | 37 | 43k |
| [EL4CTEO/blender-skills](https://github.com/EL4CTEO/blender-skills) | main | 20 | 5.2k |
| [EL4CTEO/fast-anything](https://github.com/EL4CTEO/fast-anything) | main | 1 | 7k |
| [Egonex-AI/Understand-Anything](https://github.com/Egonex-AI/Understand-Anything) | main | 8 | 96k |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | - | 3 | - |
| [Haruhi764/OmniCAD-Skill](https://github.com/Haruhi764/OmniCAD-Skill) | main | 1 | 436 |
| [Imbad0202/academic-research-skills](https://github.com/Imbad0202/academic-research-skills) | main | 4 | 60k |
| [JamesDimachkie/make-the-film](https://github.com/JamesDimachkie/make-the-film) | main | 1 | 695 |
| [JimLiu/baoyu-skills](https://github.com/JimLiu/baoyu-skills) | - | 23 | - |
| [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | - | 28 | - |
| [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) | main | 134 | 60k |
| [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | main | 10 | 127k |
| [Nutlope/hallmark](https://github.com/Nutlope/hallmark) | main | 1 | 68k |
| [Nyxera0x/blueprint](https://github.com/Nyxera0x/blueprint) | main | 1 | 449 |
| [OthmanAdi/planning-with-files](https://github.com/OthmanAdi/planning-with-files) | - | 19 | - |
| [RinDig/icm-architect](https://github.com/RinDig/icm-architect) | main | 1 | 9.1k |
| [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) | main | 0 | 137k |
| [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | - | 26 | - |
| [alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills) | main | 230 | 31k |
| [anthropics/skills](https://github.com/anthropics/skills) | - | 20 | - |
| [artemnovitckii/claude-animation-skills](https://github.com/artemnovitckii/claude-animation-skills) | main | 6 | 2.2k |
| [ayghri/i-have-adhd](https://github.com/ayghri/i-have-adhd) | main | 1 | 65k |
| [blader/humanizer](https://github.com/blader/humanizer) | main | 1 | 78k |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | main | 7 | 87k |
| [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) | main | 1 | 80k |
| [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) | - | 1 | - |
| [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | - | 55 | - |
| [dickwu/apple-design-skill](https://github.com/dickwu/apple-design-skill) | main | 1 | 7.1k |
| [earthtojake/text-to-cad](https://github.com/earthtojake/text-to-cad) | main | 9 | 28k |
| [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | main | 71 | 36k |
| [emilkowalski/skills](https://github.com/emilkowalski/skills) | main | 3 | 64k |
| [erkamyaman/unslop-anything](https://github.com/erkamyaman/unslop-anything) | main | 1 | 3.3k |
| [garrytan/gstack](https://github.com/garrytan/gstack) | - | 80 | - |
| [github/awesome-copilot](https://github.com/github/awesome-copilot) | main | 37 | 42k |
| [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills) | main | 8 | 17k |
| [google/skills](https://github.com/google/skills) | - | 236 | - |
| [heydamir/unslop](https://github.com/heydamir/unslop) | main | 1 | 27k |
| [ibelick/skills](https://github.com/ibelick/skills) | main | 12 | 2.6k |
| [janestreet/agent_skills](https://github.com/janestreet/agent_skills) | master | 1 | 18k |
| [lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar) | main | 2 | 27k |
| [mattpocock/skills](https://github.com/mattpocock/skills) | - | 42 | - |
| [mukul975/Anthropic-Cybersecurity-Skills](https://github.com/mukul975/Anthropic-Cybersecurity-Skills) | main | 756 | 37k |
| [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) | - | 1 | - |
| [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | - | 1 | - |
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | - | 13 | - |
| [nexu-io/opengame](https://github.com/nexu-io/opengame) | main | 0 | - |
| [obra/superpowers](https://github.com/obra/superpowers) | - | 15 | - |
| [obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills) | main | 6 | 57k |
| [openai/skills](https://github.com/openai/skills) | - | 44 | - |
| [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | - | 27 | - |
| [phuryn/pm-skills](https://github.com/phuryn/pm-skills) | main | 65 | 29k |
| [scrolltide/ai-studio-skill](https://github.com/scrolltide/ai-studio-skill) | main | 1 | 760 |
| [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) | main | 0 | - |
| [titanwings/distilly](https://github.com/titanwings/distilly) | dot-skill | 1 | 27k |
| [tt-a1i/archify](https://github.com/tt-a1i/archify) | main | 1 | 106k |
| [udaysharmadev/Gravitas](https://github.com/udaysharmadev/Gravitas) | main | 8 | 1.2k |
| [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) | - | 9 | - |
| [virgiliojr94/book-to-skill](https://github.com/virgiliojr94/book-to-skill) | master | 1 | 40k |
| [wheresryan22/anatomy](https://github.com/wheresryan22/anatomy) | main | 1 | 31k |
| [wshobson/agents](https://github.com/wshobson/agents) | main | 146 | 43k |
| [xikhar/papercraft](https://github.com/xikhar/papercraft) | main | 1 | 3.8k |
| [yikart/AiToEarn](https://github.com/yikart/AiToEarn) | main | 144 | 29k |
| [zhaoxuya520/reverse-skill](https://github.com/zhaoxuya520/reverse-skill) | main | 63 | 46k |

Repositories holding many independent skills were treated as multiple candidates, each evaluated on its own path, its own content and its own dependencies.

## 4. Selected and activated skills

All rows below are live in `config/commands.json` with status `verified`.

| Command | Skill | Category | Repository | Skill path | Verified RAW URL | Why selected |
|---|---|---|---|---|---|---|
| `/office-hours` | GStack Office Hours | reasoning | [garrytan/gstack](https://github.com/garrytan/gstack) | `office-hours/SKILL.md` |  | [`raw`](https://raw.githubusercontent.com/garrytan/gstack/main/office-hours/SKILL.md) | YC-style advisory mode with two modes, brainstorm and worth-building, from a widely starred repo. |
| `/soloarena` | Arena Solo | reasoning | [IamElite/asr](https://github.com/IamElite/asr) | `prompt/arena-solo.md` |  | [`raw`](https://raw.githubusercontent.com/IamElite/asr/main/prompt/arena-solo.md) | Seed command. Multi-competitor reasoning with attack, defend and judging rounds; kept as a standalone skill with its own URL. |
| `/caveman` | Caveman | development | [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | `skills/caveman/SKILL.md` |  | [`raw`](https://raw.githubusercontent.com/JuliusBrussee/caveman/main/skills/caveman/SKILL.md) | Compact behaviour skill for token-efficient, minimal-overhead engineering work. |
| `/ces` | CES | development | [IamElite/ces](https://github.com/IamElite/ces) | `skills/ces/SKILL.md` |  | [`raw`](https://raw.githubusercontent.com/IamElite/ces/dev/skills/ces/SKILL.md) | Seed command. Structured coding expert system; independent from /soloarena by design. |
| `/code-quality-review` | Code Review And Quality | development | [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | `skills/code-review-and-quality/SKILL.md` |  | [`raw`](https://raw.githubusercontent.com/addyosmani/agent-skills/main/skills/code-review-and-quality/SKILL.md) | Multi-axis review before merge, broader than a single lint pass. |
| `/code-review` | Code Review | development | [mattpocock/skills](https://github.com/mattpocock/skills) | `skills/engineering/code-review/SKILL.md` |  | [`raw`](https://raw.githubusercontent.com/mattpocock/skills/main/skills/engineering/code-review/SKILL.md) | Diff review against a fixed point with a defined reviewer stance. |
| `/codebase-design` | Codebase Design | development | [mattpocock/skills](https://github.com/mattpocock/skills) | `skills/engineering/codebase-design/SKILL.md` |  | [`raw`](https://raw.githubusercontent.com/mattpocock/skills/main/skills/engineering/codebase-design/SKILL.md) | Shared vocabulary for deep modules; useful for architecture conversations. |
| `/debugging` | Debugging And Error Recovery | development | [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | `skills/debugging-and-error-recovery/SKILL.md` |  | [`raw`](https://raw.githubusercontent.com/addyosmani/agent-skills/main/skills/debugging-and-error-recovery/SKILL.md) | Systematic root-cause debugging with recovery paths for common failure classes. |
| `/diagnosing-bugs` | Diagnosing Bugs | development | [mattpocock/skills](https://github.com/mattpocock/skills) | `skills/engineering/diagnosing-bugs/SKILL.md` |  | [`raw`](https://raw.githubusercontent.com/mattpocock/skills/main/skills/engineering/diagnosing-bugs/SKILL.md) | Diagnosis loop for hard bugs and performance regressions instead of guessing fixes. |
| `/git-workflow` | Git Workflow And Versioning | development | [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | `skills/git-workflow-and-versioning/SKILL.md` |  | [`raw`](https://raw.githubusercontent.com/addyosmani/agent-skills/main/skills/git-workflow-and-versioning/SKILL.md) | Branch, commit and versioning hygiene, including what must never be committed. |
| `/karpathy-guidelines` | Karpathy Guidelines | development | [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) | `skills/karpathy-guidelines/SKILL.md` |  | [`raw`](https://raw.githubusercontent.com/multica-ai/andrej-karpathy-skills/main/skills/karpathy-guidelines/SKILL.md) | Behavioural rules that reduce common LLM coding mistakes. |
| `/react-best-practices` | React Best Practices | development | [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) | `skills/react-best-practices/SKILL.md` |  | [`raw`](https://raw.githubusercontent.com/vercel-labs/agent-skills/main/skills/react-best-practices/SKILL.md) | Vercel engineering guidance on React and Next.js performance. |
| `/superpowers-tdd` | Superpowers TDD | development | [obra/superpowers](https://github.com/obra/superpowers) | `skills/test-driven-development/SKILL.md` |  | [`raw`](https://raw.githubusercontent.com/obra/superpowers/main/skills/test-driven-development/SKILL.md) | Red-green-refactor enforcement before implementation code is written. |
| `/systematic-debugging` | Systematic Debugging | development | [obra/superpowers](https://github.com/obra/superpowers) | `skills/systematic-debugging/SKILL.md` |  | [`raw`](https://raw.githubusercontent.com/obra/superpowers/main/skills/systematic-debugging/SKILL.md) | Widely used debugging discipline that forces hypothesis testing before edits. |
| `/tdd` | TDD | development | [mattpocock/skills](https://github.com/mattpocock/skills) | `skills/engineering/tdd/SKILL.md` |  | [`raw`](https://raw.githubusercontent.com/mattpocock/skills/main/skills/engineering/tdd/SKILL.md) | Compact, opinionated TDD loop; good default for feature and bugfix work. |
| `/verification-before-completion` | Verification Before Completion | development | [obra/superpowers](https://github.com/obra/superpowers) | `skills/verification-before-completion/SKILL.md` |  | [`raw`](https://raw.githubusercontent.com/obra/superpowers/main/skills/verification-before-completion/SKILL.md) | Gate that stops completion claims without fresh verification evidence. |
| `/brainstorming` | Brainstorming | productivity | [obra/superpowers](https://github.com/obra/superpowers) | `skills/brainstorming/SKILL.md` |  | [`raw`](https://raw.githubusercontent.com/obra/superpowers/main/skills/brainstorming/SKILL.md) | Required-first ideation flow before any creative implementation work. |
| `/create-prd` | Create PRD | productivity | [phuryn/pm-skills](https://github.com/phuryn/pm-skills) | `pm-execution/skills/create-prd/SKILL.md` |  | [`raw`](https://raw.githubusercontent.com/phuryn/pm-skills/main/pm-execution/skills/create-prd/SKILL.md) | Lean, decision-ready PRD with a fixed section template. |
| `/planning-with-files` | Planning With Files | productivity | [OthmanAdi/planning-with-files](https://github.com/OthmanAdi/planning-with-files) | `skills/planning-with-files/SKILL.md` |  | [`raw`](https://raw.githubusercontent.com/OthmanAdi/planning-with-files/master/skills/planning-with-files/SKILL.md) | File-based persistent planning for long multi-step agent runs. |
| `/prioritization` | Prioritization Frameworks | productivity | [phuryn/pm-skills](https://github.com/phuryn/pm-skills) | `pm-execution/skills/prioritization-frameworks/SKILL.md` |  | [`raw`](https://raw.githubusercontent.com/phuryn/pm-skills/main/pm-execution/skills/prioritization-frameworks/SKILL.md) | Reference guide to nine prioritisation frameworks with when-to-use rules. |
| `/task-breakdown` | Planning And Task Breakdown | productivity | [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | `skills/planning-and-task-breakdown/SKILL.md` |  | [`raw`](https://raw.githubusercontent.com/addyosmani/agent-skills/main/skills/planning-and-task-breakdown/SKILL.md) | Breaks requirements into ordered, executable tasks. |
| `/to-spec` | To Spec | productivity | [mattpocock/skills](https://github.com/mattpocock/skills) | `skills/engineering/to-spec/SKILL.md` |  | [`raw`](https://raw.githubusercontent.com/mattpocock/skills/main/skills/engineering/to-spec/SKILL.md) | Turns the current conversation into a concrete spec; bridges chat and execution. |
| `/apple-design` | Apple Design | design | [dickwu/apple-design-skill](https://github.com/dickwu/apple-design-skill) | `SKILL.md` |  | [`raw`](https://raw.githubusercontent.com/dickwu/apple-design-skill/main/SKILL.md) | Reviews UI against platform design conventions of Apple. |
| `/banner-design` | Banner Design | design | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | `.claude/skills/banner-design/SKILL.md` |  | [`raw`](https://raw.githubusercontent.com/nextlevelbuilder/ui-ux-pro-max-skill/main/.claude/skills/banner-design/SKILL.md) | Banner and hero composition for social, ads and web. |
| `/design-system` | Design System | design | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | `.claude/skills/design-system/SKILL.md` |  | [`raw`](https://raw.githubusercontent.com/nextlevelbuilder/ui-ux-pro-max-skill/main/.claude/skills/design-system/SKILL.md) | Token architecture and component specification for a coherent design system. |
| `/diagram-design` | Diagram Design | design | [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) | `skills/diagram-design/SKILL.md` |  | [`raw`](https://raw.githubusercontent.com/cathrynlavery/diagram-design/main/skills/diagram-design/SKILL.md) | Editorial-quality architecture and flow diagrams as self-contained HTML and SVG. |
| `/frontend-design` | Frontend Design | design | [anthropics/skills](https://github.com/anthropics/skills) | `skills/frontend-design/SKILL.md` |  | [`raw`](https://raw.githubusercontent.com/anthropics/skills/main/skills/frontend-design/SKILL.md) | Distinctive, opinionated visual design direction for new interfaces. |
| `/impeccable` | Impeccable | design | [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | `plugin/skills/impeccable/SKILL.md` |  | [`raw`](https://raw.githubusercontent.com/pbakaus/impeccable/main/plugin/skills/impeccable/SKILL.md) | Design, redesign, critique and polish workflow for frontends in one skill. |
| `/theme-factory` | Theme Factory | design | [anthropics/skills](https://github.com/anthropics/skills) | `skills/theme-factory/SKILL.md` |  | [`raw`](https://raw.githubusercontent.com/anthropics/skills/main/skills/theme-factory/SKILL.md) | Reusable theme application across slides, docs and artifacts. |
| `/uiuxpromax` | UI UX Pro Max | design | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | `.claude/skills/ui-ux-pro-max/SKILL.md` |  | [`raw`](https://raw.githubusercontent.com/nextlevelbuilder/ui-ux-pro-max-skill/main/.claude/skills/ui-ux-pro-max/SKILL.md) | Broad UI and UX design intelligence across web, mobile and desktop; runs on plain Python. |
| `/web-design-guidelines` | Web Design Guidelines | design | [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) | `skills/web-design-guidelines/SKILL.md` |  | [`raw`](https://raw.githubusercontent.com/vercel-labs/agent-skills/main/skills/web-design-guidelines/SKILL.md) | Interface guideline review checklist for UI code. |
| `/customer-research` | Customer Research | research | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | `skills/customer-research/SKILL.md` |  | [`raw`](https://raw.githubusercontent.com/coreyhaines31/marketingskills/main/skills/customer-research/SKILL.md) | Runs and synthesises customer research into usable insight. |
| `/deep-research` | Deep Research | research | [Imbad0202/academic-research-skills](https://github.com/Imbad0202/academic-research-skills) | `deep-research/SKILL.md` |  | [`raw`](https://raw.githubusercontent.com/Imbad0202/academic-research-skills/main/deep-research/SKILL.md) | Multi-agent research pipeline with explicit source and citation discipline. |
| `/icm-architect` | ICM Architect | research | [RinDig/icm-architect](https://github.com/RinDig/icm-architect) | `SKILL.md` |  | [`raw`](https://raw.githubusercontent.com/RinDig/icm-architect/main/SKILL.md) | Folder-structure-as-architecture method using plain files and no vendor tooling. |
| `/lead-research` | Lead Research Assistant | research | [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) | `lead-research-assistant/SKILL.md` |  | [`raw`](https://raw.githubusercontent.com/ComposioHQ/awesome-claude-skills/master/lead-research-assistant/SKILL.md) | Identifies and qualifies leads from a business description. |
| `/product-research` | Domain Aware Product Research | research | [Cindyzhan1/domain-aware-product-research-skill](https://github.com/Cindyzhan1/domain-aware-product-research-skill) | `SKILL.md` |  | [`raw`](https://raw.githubusercontent.com/Cindyzhan1/domain-aware-product-research-skill/main/SKILL.md) | Unfamiliar-domain exploration for product and UX discovery. |
| `/socratic-tutor` | Socratic Tutor | research | [janestreet/agent_skills](https://github.com/janestreet/agent_skills) | `socratic-tutor/SKILL.md` |  | [`raw`](https://raw.githubusercontent.com/janestreet/agent_skills/master/socratic-tutor/SKILL.md) | Structured Socratic teaching and quizzing mode. |
| `/cold-email` | Cold Email | content | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | `skills/cold-email/SKILL.md` |  | [`raw`](https://raw.githubusercontent.com/coreyhaines31/marketingskills/main/skills/cold-email/SKILL.md) | B2B outbound writing with opener and reply-rate discipline. |
| `/content-research-writer` | Content Research Writer | content | [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) | `content-research-writer/SKILL.md` |  | [`raw`](https://raw.githubusercontent.com/ComposioHQ/awesome-claude-skills/master/content-research-writer/SKILL.md) | Research-first content writing with citations attached to claims. |
| `/content-strategy` | Content Strategy | content | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | `skills/content-strategy/SKILL.md` |  | [`raw`](https://raw.githubusercontent.com/coreyhaines31/marketingskills/main/skills/content-strategy/SKILL.md) | Topic and piece prioritisation with a planning frame. |
| `/copywriting` | Copywriting | content | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | `skills/copywriting/SKILL.md` |  | [`raw`](https://raw.githubusercontent.com/coreyhaines31/marketingskills/main/skills/copywriting/SKILL.md) | Page copy writing across homepage, landing and pricing formats. |
| `/humanizer` | Humanizer | content | [blader/humanizer](https://github.com/blader/humanizer) | `SKILL.md` |  | [`raw`](https://raw.githubusercontent.com/blader/humanizer/main/SKILL.md) | Rewrites stiff AI-sounding prose into natural human voice. |
| `/marketing-plan` | Marketing Plan | content | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | `skills/marketing-plan/SKILL.md` |  | [`raw`](https://raw.githubusercontent.com/coreyhaines31/marketingskills/main/skills/marketing-plan/SKILL.md) | Full go-to-market plan structure for a client or product. |
| `/seo-audit` | SEO Audit | content | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | `skills/seo-audit/SKILL.md` |  | [`raw`](https://raw.githubusercontent.com/coreyhaines31/marketingskills/main/skills/seo-audit/SKILL.md) | Full SEO diagnosis with prioritised fixes, not generic advice. |
| `/algorithmic-art` | Algorithmic Art | creative | [anthropics/skills](https://github.com/anthropics/skills) | `skills/algorithmic-art/SKILL.md` |  | [`raw`](https://raw.githubusercontent.com/anthropics/skills/main/skills/algorithmic-art/SKILL.md) | Generative p5.js art with seeded randomness and interactive parameters. |
| `/animation-vocabulary` | Animation Vocabulary | creative | [emilkowalski/skills](https://github.com/emilkowalski/skills) | `skills/animation-vocabulary/SKILL.md` |  | [`raw`](https://raw.githubusercontent.com/emilkowalski/skills/main/skills/animation-vocabulary/SKILL.md) | Reverse lookup from a vague animation description to concrete motion terms. |
| `/make-the-film` | Make The Film | creative | [JamesDimachkie/make-the-film](https://github.com/JamesDimachkie/make-the-film) | `skills/make-the-film/SKILL.md` |  | [`raw`](https://raw.githubusercontent.com/JamesDimachkie/make-the-film/main/skills/make-the-film/SKILL.md) | Narrative and picture-and-sound workflow for short film work. |
| `/security-audit` | Cloudflare Security Audit | security | [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) | `skills/security-audit/SKILL.md` |  | [`raw`](https://raw.githubusercontent.com/cloudflare/security-audit-skill/main/skills/security-audit/SKILL.md) | Defensive security guidance for codebases, APIs and services. |
| `/security-best-practices` | Security Best Practices | security | [openai/skills](https://github.com/openai/skills) | `skills/.curated/security-best-practices/SKILL.md` |  | [`raw`](https://raw.githubusercontent.com/openai/skills/main/skills/.curated/security-best-practices/SKILL.md) | Framework-specific secure coding review and fixes. |
| `/threat-modeling` | Security Threat Model | security | [openai/skills](https://github.com/openai/skills) | `skills/.curated/security-threat-model/SKILL.md` |  | [`raw`](https://raw.githubusercontent.com/openai/skills/main/skills/.curated/security-threat-model/SKILL.md) | Repository-grounded threat model covering trust boundaries, assets and abuse cases. |

Every RAW URL was fetched on 2026-12-08 and returned HTTP 200 with genuine skill text.

## 5. Limited candidates, not activated

Useful skills whose execution depends on a native binary, a hosted service, an MCP connector or a local install. They are recorded for future use but are not reachable through a command in this repository, because this hub promises prompt-only execution.

| Candidate | Repository | Skill path | Verified RAW URL | Limitation |
|---|---|---|---|---|
| taste-design | [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | `skills/taste-skill/SKILL.md` | [`raw`](https://raw.githubusercontent.com/Leonxlnx/taste-skill/main/skills/taste-skill/SKILL.md) | Needs Node 22+ and a Chrome, Edge or Chromium browser to render previews |
| papercraft | [xikhar/papercraft](https://github.com/xikhar/papercraft) | `skills/papercraft/SKILL.md` | [`raw`](https://raw.githubusercontent.com/xikhar/papercraft/main/skills/papercraft/SKILL.md) | Needs a browser runtime plus Python numpy for the kit scripts |
| animation-breakdown | [artemnovitckii/claude-animation-skills](https://github.com/artemnovitckii/claude-animation-skills) | `skills/breakdown/SKILL.md` | [`raw`](https://raw.githubusercontent.com/artemnovitckii/claude-animation-skills/main/skills/breakdown/SKILL.md) | Needs ffmpeg, Node and headless Chrome with WebGL |
| animation-route | [artemnovitckii/claude-animation-skills](https://github.com/artemnovitckii/claude-animation-skills) | `skills/map-route/SKILL.md` | [`raw`](https://raw.githubusercontent.com/artemnovitckii/claude-animation-skills/main/skills/map-route/SKILL.md) | Needs ffmpeg, Node and headless Chrome with WebGL |
| blueprint | [Nyxera0x/blueprint](https://github.com/Nyxera0x/blueprint) | `SKILL.md` | [`raw`](https://raw.githubusercontent.com/Nyxera0x/blueprint/main/SKILL.md) | Requires ffmpeg on PATH for 3D rendering |
| device-frames | [ibelick/skills](https://github.com/ibelick/skills) | `skills/device-frames/SKILL.md` | [`raw`](https://raw.githubusercontent.com/ibelick/skills/main/skills/device-frames/SKILL.md) | Needs media and screenshot tooling beyond prompt-only operation |
| create-design-md | [ibelick/skills](https://github.com/ibelick/skills) | `skills/create-design-md/SKILL.md` | [`raw`](https://raw.githubusercontent.com/ibelick/skills/main/skills/create-design-md/SKILL.md) | Core flow depends on the npx @google/design.md CLI |
| understand-anything | [Egonex-AI/Understand-Anything](https://github.com/Egonex-AI/Understand-Anything) | `understand-anything-plugin/skills/understand/SKILL.md` | [`raw`](https://raw.githubusercontent.com/Egonex-AI/Understand-Anything/main/understand-anything-plugin/skills/understand/SKILL.md) | Requires pnpm install and a local build of the plugin core |
| last30days | [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | `skills/last30days/SKILL.md` | [`raw`](https://raw.githubusercontent.com/mvanhorn/last30days-skill/main/skills/last30days/SKILL.md) | Needs its own first-run engine setup and provider API keys |
| career-ops | [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | `.agents/skills/career-ops/SKILL.md` | [`raw`](https://raw.githubusercontent.com/career-ops-hq/career-ops/main/.agents/skills/career-ops/SKILL.md) | Requires a local npx @santifer/career-ops init install |
| visualize | [Aaryan1524/Visualize](https://github.com/Aaryan1524/Visualize) | `SKILL.md` | [`raw`](https://raw.githubusercontent.com/Aaryan1524/Visualize/main/SKILL.md) | Needs Node.js 24+ and Chrome for the deterministic renderer |
| pdf | [anthropics/skills](https://github.com/anthropics/skills) | `skills/pdf/SKILL.md` | [`raw`](https://raw.githubusercontent.com/anthropics/skills/main/skills/pdf/SKILL.md) | OCR path needs pytesseract and pdf2image beyond preinstalled libraries |
| docx | [anthropics/skills](https://github.com/anthropics/skills) | `skills/docx/SKILL.md` | [`raw`](https://raw.githubusercontent.com/anthropics/skills/main/skills/docx/SKILL.md) | Depends on the repository soffice helper scripts and the preinstalled node docx library |
| pptx | [anthropics/skills](https://github.com/anthropics/skills) | `skills/pptx/SKILL.md` | [`raw`](https://raw.githubusercontent.com/anthropics/skills/main/skills/pptx/SKILL.md) | Depends on pptxgenjs plus LibreOffice helper scripts |
| xlsx | [anthropics/skills](https://github.com/anthropics/skills) | `skills/xlsx/SKILL.md` | [`raw`](https://raw.githubusercontent.com/anthropics/skills/main/skills/xlsx/SKILL.md) | Depends on openpyxl and a LibreOffice recalculation step |
| playwright | [openai/skills](https://github.com/openai/skills) | `skills/.curated/playwright/SKILL.md` | [`raw`](https://raw.githubusercontent.com/openai/skills/main/skills/.curated/playwright/SKILL.md) | Needs the Playwright CLI installed and browser binaries downloaded |
| jupyter-notebook | [openai/skills](https://github.com/openai/skills) | `skills/.curated/jupyter-notebook/SKILL.md` | [`raw`](https://raw.githubusercontent.com/openai/skills/main/skills/.curated/jupyter-notebook/SKILL.md) | Needs jupyterlab and ipykernel installed through uv |
| screenshot | [openai/skills](https://github.com/openai/skills) | `skills/.curated/screenshot/SKILL.md` | [`raw`](https://raw.githubusercontent.com/openai/skills/main/skills/.curated/screenshot/SKILL.md) | Needs ImageMagick or scrot for desktop capture |
| webapp-testing | [anthropics/skills](https://github.com/anthropics/skills) | `skills/webapp-testing/SKILL.md` | [`raw`](https://raw.githubusercontent.com/anthropics/skills/main/skills/webapp-testing/SKILL.md) | Needs Playwright and the repository server helper script |
| mcp-builder | [anthropics/skills](https://github.com/anthropics/skills) | `skills/mcp-builder/SKILL.md` | [`raw`](https://raw.githubusercontent.com/anthropics/skills/main/skills/mcp-builder/SKILL.md) | Verification path needs an npm build and the MCP Inspector |
| ui-styling | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | `.claude/skills/ui-styling/SKILL.md` | [`raw`](https://raw.githubusercontent.com/nextlevelbuilder/ui-ux-pro-max-skill/main/.claude/skills/ui-styling/SKILL.md) | Core workflow shells out to the shadcn CLI via npx |
| design | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | `.claude/skills/design/SKILL.md` | [`raw`](https://raw.githubusercontent.com/nextlevelbuilder/ui-ux-pro-max-skill/main/.claude/skills/design/SKILL.md) | Logo generation path needs google-genai and pillow |
| baoyu-diagram | [JimLiu/baoyu-skills](https://github.com/JimLiu/baoyu-skills) | `skills/baoyu-diagram/SKILL.md` | [`raw`](https://raw.githubusercontent.com/JimLiu/baoyu-skills/main/skills/baoyu-diagram/SKILL.md) | Needs the bun runtime resolved through npx |
| baoyu-slide-deck | [JimLiu/baoyu-skills](https://github.com/JimLiu/baoyu-skills) | `skills/baoyu-slide-deck/SKILL.md` | [`raw`](https://raw.githubusercontent.com/JimLiu/baoyu-skills/main/skills/baoyu-slide-deck/SKILL.md) | Needs the bun runtime and its render scripts |
| baoyu-comic | [JimLiu/baoyu-skills](https://github.com/JimLiu/baoyu-skills) | `skills/baoyu-comic/SKILL.md` | [`raw`](https://raw.githubusercontent.com/JimLiu/baoyu-skills/main/skills/baoyu-comic/SKILL.md) | Needs the bun runtime and its render scripts |
| baoyu-translate | [JimLiu/baoyu-skills](https://github.com/JimLiu/baoyu-skills) | `skills/baoyu-translate/SKILL.md` | [`raw`](https://raw.githubusercontent.com/JimLiu/baoyu-skills/main/skills/baoyu-translate/SKILL.md) | Needs the bun runtime for its pipeline |
| slack-gif-creator | [anthropics/skills](https://github.com/anthropics/skills) | `skills/slack-gif-creator/SKILL.md` | [`raw`](https://raw.githubusercontent.com/anthropics/skills/main/skills/slack-gif-creator/SKILL.md) | Needs pillow, imageio and numpy installed |
| seo-full | [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) | `skills/seo/SKILL.md` | [`raw`](https://raw.githubusercontent.com/AgriciDaniel/claude-seo/main/skills/seo/SKILL.md) | Several subcommands need MCP servers or paid API keys |
| figma-design | [openai/skills](https://github.com/openai/skills) | `skills/.curated/figma-generate-design/SKILL.md` | [`raw`](https://raw.githubusercontent.com/openai/skills/main/skills/.curated/figma-generate-design/SKILL.md) | Requires a connected Figma MCP server |
| google-cloud-suite | [google/skills](https://github.com/google/skills) | `skills/cloud/agent-platform-architecture/SKILL.md` | [`raw`](https://raw.githubusercontent.com/google/skills/main/skills/cloud/agent-platform-architecture/SKILL.md) | Tied to the gcloud CLI and Google Cloud APIs |

## 6. Rejected candidates

| Candidate | Repository | Skill path | Reason for rejection |
|---|---|---|---|
| reverse-skill prompt-injection CTF | [zhaoxuya520/reverse-skill](https://github.com/zhaoxuya520/reverse-skill) | `CTF-Sandbox-Orchestrator/competition-prompt-injection/SKILL.md` | Internal downstream skill of a CTF sandbox orchestrator; only usable inside that harness |
| reverse-skill remaining 62 skills | [zhaoxuya520/reverse-skill](https://github.com/zhaoxuya520/reverse-skill) | `CTF-Sandbox-Orchestrator/*` | CTF attack chains and credential-pivot playbooks; offensive tooling, out of scope |
| Anthropic-Cybersecurity-Skills 756 skills | [mukul975/Anthropic-Cybersecurity-Skills](https://github.com/mukul975/Anthropic-Cybersecurity-Skills) | `skills/*` | Bulk forensic and offensive pack; nearly every skill needs external binaries such as Volatility, Ghidra, apktool and Frida, and several describe active intrusion steps |
| Claude-BugHunter 71 skills | [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | `skills/*` | Attack-path library including credential pivot and exploitation playbooks; offensive scope |
| AiToEarn agent skills | [yikart/AiToEarn](https://github.com/yikart/AiToEarn) | `project/aitoearn-backend/apps/aitoearn-ai/src/core/agent/skills/*` | Project-internal skills bound to that repository Gemini and media services |
| scientific-agent-skills 134 skills | [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) | `scientific-skills/*` | Each skill wraps a pip-installable scientific package rather than a prompt workflow |
| wshobson/agents plugin bundle | [wshobson/agents](https://github.com/wshobson/agents) | `plugins/*` | Plugin bundles with hooks, agents and MCP dependencies rather than standalone prompt skills |
| ComposioHQ connect-apps | [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) | `connect-apps/SKILL.md` | Requires a Composio account and a hosted MCP connector |
| alirezarezvani/claude-skills 230 skills | [alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills) | `*` | Large aggregator collection overlapping already registered skills; individual quality not verified |
| agentic-awesome-skills | [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) | `*` | Aggregated link list rather than executable skill files |
| awesome-copilot | [github/awesome-copilot](https://github.com/github/awesome-copilot) | `*` | Curated link collection, not skill definitions |
| Claude-Code-Game-Studios | [Donchitos/Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios) | `.claude/skills/*` | Assumes a Unity or Unreal project scaffold and a game-specific tooling chain |
| awesome-design-md | [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) | `*` | DESIGN.md reference corpus with no skill definition |
| google/skills bulk set | [google/skills](https://github.com/google/skills) | `skills/ads/*, skills/cloud/*` | Tied to gcloud and Google Cloud API surfaces with heavy overlap |
| figma plugin skills | [openai/skills](https://github.com/openai/skills) | `skills/.curated/figma-*` | All require a live Figma MCP connection |
| gstack fixtures and sandbox copies | [garrytan/gstack](https://github.com/garrytan/gstack) | `test/fixtures/*, qm/sandbox/*` | Fixture and sandbox duplicates of real skills; registering them would create duplicate URL records |
| Obsidian CLI-only variants | [obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills) | `plugins/obsidian/skills/obsidian-cli/*` | Require the Obsidian CLI or a specific plugin runtime |
| Marketingskills integration wrappers | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | `tools/integrations/*` | Wrappers around third-party paid services |

## 7. Verified but outside the 50-command cut

These passed the same verification and screening pipeline and are ready to activate. They were not registered because the active registry was capped at 50 commands for readability and to avoid near-duplicate entries.

| Candidate command | Repository | Skill path | Verified RAW URL |
|---|---|---|---|
| `/architecture-patterns` | [wshobson/agents](https://github.com/wshobson/agents) | `plugins/backend-development/skills/architecture-patterns/SKILL.md` | [`raw`](https://raw.githubusercontent.com/wshobson/agents/main/plugins/backend-development/skills/architecture-patterns/SKILL.md) |
| `/github-actions` | [wshobson/agents](https://github.com/wshobson/agents) | `plugins/cicd-automation/skills/github-actions-templates/SKILL.md` | [`raw`](https://raw.githubusercontent.com/wshobson/agents/main/plugins/cicd-automation/skills/github-actions-templates/SKILL.md) |
| `/wcag-audit` | [wshobson/agents](https://github.com/wshobson/agents) | `plugins/accessibility-compliance/skills/wcag-audit-patterns/SKILL.md` | [`raw`](https://raw.githubusercontent.com/wshobson/agents/main/plugins/accessibility-compliance/skills/wcag-audit-patterns/SKILL.md) |
| `/data-storytelling` | [wshobson/agents](https://github.com/wshobson/agents) | `plugins/business-analytics/skills/data-storytelling/SKILL.md` | [`raw`](https://raw.githubusercontent.com/wshobson/agents/main/plugins/business-analytics/skills/data-storytelling/SKILL.md) |
| `/improve-ui` | [ibelick/skills](https://github.com/ibelick/skills) | `skills/improve-ui/SKILL.md` | [`raw`](https://raw.githubusercontent.com/ibelick/skills/main/skills/improve-ui/SKILL.md) |
| `/fix-accessibility` | [ibelick/skills](https://github.com/ibelick/skills) | `skills/fixing-accessibility/SKILL.md` | [`raw`](https://raw.githubusercontent.com/ibelick/skills/main/skills/fixing-accessibility/SKILL.md) |
| `/gstack-review` | [garrytan/gstack](https://github.com/garrytan/gstack) | `review/SKILL.md` | [`raw`](https://raw.githubusercontent.com/garrytan/gstack/main/review/SKILL.md) |
| `/gstack-ship` | [garrytan/gstack](https://github.com/garrytan/gstack) | `ship/SKILL.md` | [`raw`](https://raw.githubusercontent.com/garrytan/gstack/main/ship/SKILL.md) |
| `/gstack-qa` | [garrytan/gstack](https://github.com/garrytan/gstack) | `qa/SKILL.md` | [`raw`](https://raw.githubusercontent.com/garrytan/gstack/main/qa/SKILL.md) |
| `/gstack-retro` | [garrytan/gstack](https://github.com/garrytan/gstack) | `retro/SKILL.md` | [`raw`](https://raw.githubusercontent.com/garrytan/gstack/main/retro/SKILL.md) |
| `/gstack-spec` | [garrytan/gstack](https://github.com/garrytan/gstack) | `spec/SKILL.md` | [`raw`](https://raw.githubusercontent.com/garrytan/gstack/main/spec/SKILL.md) |
| `/ci-audit` | [garrytan/gstack](https://github.com/garrytan/gstack) | `ci-audit/SKILL.md` | [`raw`](https://raw.githubusercontent.com/garrytan/gstack/main/ci-audit/SKILL.md) |
| `/plan-eng-review` | [garrytan/gstack](https://github.com/garrytan/gstack) | `plan-eng-review/SKILL.md` | [`raw`](https://raw.githubusercontent.com/garrytan/gstack/main/plan-eng-review/SKILL.md) |
| `/gstack-design-review` | [garrytan/gstack](https://github.com/garrytan/gstack) | `design-review/SKILL.md` | [`raw`](https://raw.githubusercontent.com/garrytan/gstack/main/design-review/SKILL.md) |
| `/caveman-review` | [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | `skills/caveman-review/SKILL.md` | [`raw`](https://raw.githubusercontent.com/JuliusBrussee/caveman/main/skills/caveman-review/SKILL.md) |
| `/caveman-learn` | [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | `skills/caveman-learn/SKILL.md` | [`raw`](https://raw.githubusercontent.com/JuliusBrussee/caveman/main/skills/caveman-learn/SKILL.md) |
| `/investigate-first` | [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | `skills/investigate-first/SKILL.md` | [`raw`](https://raw.githubusercontent.com/JuliusBrussee/caveman/main/skills/investigate-first/SKILL.md) |
| `/safe-refactor` | [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | `skills/safe-refactor/SKILL.md` | [`raw`](https://raw.githubusercontent.com/JuliusBrussee/caveman/main/skills/safe-refactor/SKILL.md) |
| `/surgical-patch` | [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | `skills/surgical-patch/SKILL.md` | [`raw`](https://raw.githubusercontent.com/JuliusBrussee/caveman/main/skills/surgical-patch/SKILL.md) |
| `/verify-and-stop` | [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | `skills/verify-and-stop/SKILL.md` | [`raw`](https://raw.githubusercontent.com/JuliusBrussee/caveman/main/skills/verify-and-stop/SKILL.md) |
| `/lean-build` | [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | `skills/lean-build/SKILL.md` | [`raw`](https://raw.githubusercontent.com/JuliusBrussee/caveman/main/skills/lean-build/SKILL.md) |
| `/receiving-code-review` | [obra/superpowers](https://github.com/obra/superpowers) | `skills/receiving-code-review/SKILL.md` | [`raw`](https://raw.githubusercontent.com/obra/superpowers/main/skills/receiving-code-review/SKILL.md) |
| `/requesting-code-review` | [obra/superpowers](https://github.com/obra/superpowers) | `skills/requesting-code-review/SKILL.md` | [`raw`](https://raw.githubusercontent.com/obra/superpowers/main/skills/requesting-code-review/SKILL.md) |
| `/executing-plans` | [obra/superpowers](https://github.com/obra/superpowers) | `skills/executing-plans/SKILL.md` | [`raw`](https://raw.githubusercontent.com/obra/superpowers/main/skills/executing-plans/SKILL.md) |
| `/domain-modeling` | [mattpocock/skills](https://github.com/mattpocock/skills) | `skills/engineering/domain-modeling/SKILL.md` | [`raw`](https://raw.githubusercontent.com/mattpocock/skills/main/skills/engineering/domain-modeling/SKILL.md) |
| `/engineering-research` | [mattpocock/skills](https://github.com/mattpocock/skills) | `skills/engineering/research/SKILL.md` | [`raw`](https://raw.githubusercontent.com/mattpocock/skills/main/skills/engineering/research/SKILL.md) |
| `/codebase-architecture` | [mattpocock/skills](https://github.com/mattpocock/skills) | `skills/engineering/improve-codebase-architecture/SKILL.md` | [`raw`](https://raw.githubusercontent.com/mattpocock/skills/main/skills/engineering/improve-codebase-architecture/SKILL.md) |
| `/api-design` | [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | `skills/api-and-interface-design/SKILL.md` | [`raw`](https://raw.githubusercontent.com/addyosmani/agent-skills/main/skills/api-and-interface-design/SKILL.md) |
| `/observability` | [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | `skills/observability-and-instrumentation/SKILL.md` | [`raw`](https://raw.githubusercontent.com/addyosmani/agent-skills/main/skills/observability-and-instrumentation/SKILL.md) |
| `/docs-and-adrs` | [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | `skills/documentation-and-adrs/SKILL.md` | [`raw`](https://raw.githubusercontent.com/addyosmani/agent-skills/main/skills/documentation-and-adrs/SKILL.md) |
| `/performance-optimization` | [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | `skills/performance-optimization/SKILL.md` | [`raw`](https://raw.githubusercontent.com/addyosmani/agent-skills/main/skills/performance-optimization/SKILL.md) |
| `/frontend-engineering` | [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | `skills/frontend-ui-engineering/SKILL.md` | [`raw`](https://raw.githubusercontent.com/addyosmani/agent-skills/main/skills/frontend-ui-engineering/SKILL.md) |
| `/spec-driven-development` | [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | `skills/spec-driven-development/SKILL.md` | [`raw`](https://raw.githubusercontent.com/addyosmani/agent-skills/main/skills/spec-driven-development/SKILL.md) |
| `/accessibility` | [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | `skills/accessibility-engineering/SKILL.md` | [`raw`](https://raw.githubusercontent.com/addyosmani/agent-skills/main/skills/accessibility-engineering/SKILL.md) |
| `/composition-patterns` | [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) | `skills/composition-patterns/SKILL.md` | [`raw`](https://raw.githubusercontent.com/vercel-labs/agent-skills/main/skills/composition-patterns/SKILL.md) |
| `/view-transitions` | [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) | `skills/react-view-transitions/SKILL.md` | [`raw`](https://raw.githubusercontent.com/vercel-labs/agent-skills/main/skills/react-view-transitions/SKILL.md) |
| `/writing-guidelines` | [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) | `skills/writing-guidelines/SKILL.md` | [`raw`](https://raw.githubusercontent.com/vercel-labs/agent-skills/main/skills/writing-guidelines/SKILL.md) |
| `/canvas-design` | [anthropics/skills](https://github.com/anthropics/skills) | `skills/canvas-design/SKILL.md` | [`raw`](https://raw.githubusercontent.com/anthropics/skills/main/skills/canvas-design/SKILL.md) |
| `/brand-guidelines` | [anthropics/skills](https://github.com/anthropics/skills) | `skills/brand-guidelines/SKILL.md` | [`raw`](https://raw.githubusercontent.com/anthropics/skills/main/skills/brand-guidelines/SKILL.md) |
| `/doc-coauthoring` | [anthropics/skills](https://github.com/anthropics/skills) | `skills/doc-coauthoring/SKILL.md` | [`raw`](https://raw.githubusercontent.com/anthropics/skills/main/skills/doc-coauthoring/SKILL.md) |
| `/internal-comms` | [anthropics/skills](https://github.com/anthropics/skills) | `skills/internal-comms/SKILL.md` | [`raw`](https://raw.githubusercontent.com/anthropics/skills/main/skills/internal-comms/SKILL.md) |
| `/skill-creator` | [anthropics/skills](https://github.com/anthropics/skills) | `skills/skill-creator/SKILL.md` | [`raw`](https://raw.githubusercontent.com/anthropics/skills/main/skills/skill-creator/SKILL.md) |
| `/web-artifacts` | [anthropics/skills](https://github.com/anthropics/skills) | `skills/web-artifacts-builder/SKILL.md` | [`raw`](https://raw.githubusercontent.com/anthropics/skills/main/skills/web-artifacts-builder/SKILL.md) |
| `/design-eng` | [emilkowalski/skills](https://github.com/emilkowalski/skills) | `skills/emil-design-eng/SKILL.md` | [`raw`](https://raw.githubusercontent.com/emilkowalski/skills/main/skills/emil-design-eng/SKILL.md) |
| `/review-animations` | [emilkowalski/skills](https://github.com/emilkowalski/skills) | `skills/review-animations/SKILL.md` | [`raw`](https://raw.githubusercontent.com/emilkowalski/skills/main/skills/review-animations/SKILL.md) |
| `/pricing-strategy` | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | `skills/pricing/SKILL.md` | [`raw`](https://raw.githubusercontent.com/coreyhaines31/marketingskills/main/skills/pricing/SKILL.md) |
| `/cro` | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | `skills/cro/SKILL.md` | [`raw`](https://raw.githubusercontent.com/coreyhaines31/marketingskills/main/skills/cro/SKILL.md) |
| `/programmatic-seo` | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | `skills/programmatic-seo/SKILL.md` | [`raw`](https://raw.githubusercontent.com/coreyhaines31/marketingskills/main/skills/programmatic-seo/SKILL.md) |
| `/product-launch` | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | `skills/launch/SKILL.md` | [`raw`](https://raw.githubusercontent.com/coreyhaines31/marketingskills/main/skills/launch/SKILL.md) |
| `/marketing-analytics` | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | `skills/analytics/SKILL.md` | [`raw`](https://raw.githubusercontent.com/coreyhaines31/marketingskills/main/skills/analytics/SKILL.md) |
| `/marketing-psychology` | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | `skills/marketing-psychology/SKILL.md` | [`raw`](https://raw.githubusercontent.com/coreyhaines31/marketingskills/main/skills/marketing-psychology/SKILL.md) |
| `/hallmark` | [Nutlope/hallmark](https://github.com/Nutlope/hallmark) | `skills/hallmark/SKILL.md` | [`raw`](https://raw.githubusercontent.com/Nutlope/hallmark/main/skills/hallmark/SKILL.md) |
| `/paper-reviewer` | [Imbad0202/academic-research-skills](https://github.com/Imbad0202/academic-research-skills) | `academic-paper-reviewer/SKILL.md` | [`raw`](https://raw.githubusercontent.com/Imbad0202/academic-research-skills/main/academic-paper-reviewer/SKILL.md) |
| `/adhd-workflow` | [ayghri/i-have-adhd](https://github.com/ayghri/i-have-adhd) | `skills/i-have-adhd/SKILL.md` | [`raw`](https://raw.githubusercontent.com/ayghri/i-have-adhd/main/skills/i-have-adhd/SKILL.md) |
| `/book-to-skill` | [virgiliojr94/book-to-skill](https://github.com/virgiliojr94/book-to-skill) | `SKILL.md` | [`raw`](https://raw.githubusercontent.com/virgiliojr94/book-to-skill/master/SKILL.md) |
| `/obsidian-markdown` | [obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills) | `plugins/obsidian/skills/obsidian-markdown/SKILL.md` | [`raw`](https://raw.githubusercontent.com/obsidianmd/obsidian-skills/main/plugins/obsidian/skills/obsidian-markdown/SKILL.md) |
| `/changelog` | [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) | `changelog-generator/SKILL.md` | [`raw`](https://raw.githubusercontent.com/ComposioHQ/awesome-claude-skills/master/changelog-generator/SKILL.md) |
| `/market-sizing` | [phuryn/pm-skills](https://github.com/phuryn/pm-skills) | `pm-market-research/skills/market-sizing/SKILL.md` | [`raw`](https://raw.githubusercontent.com/phuryn/pm-skills/main/pm-market-research/skills/market-sizing/SKILL.md) |
| `/gtm-strategy` | [phuryn/pm-skills](https://github.com/phuryn/pm-skills) | `pm-go-to-market/skills/gtm-strategy/SKILL.md` | [`raw`](https://raw.githubusercontent.com/phuryn/pm-skills/main/pm-go-to-market/skills/gtm-strategy/SKILL.md) |
| `/design-slides` | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | `.claude/skills/slides/SKILL.md` | [`raw`](https://raw.githubusercontent.com/nextlevelbuilder/ui-ux-pro-max-skill/main/.claude/skills/slides/SKILL.md) |
| `/brand-kit` | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | `.claude/skills/brand/SKILL.md` | [`raw`](https://raw.githubusercontent.com/nextlevelbuilder/ui-ux-pro-max-skill/main/.claude/skills/brand/SKILL.md) |

## 8. Verification protocol applied to every candidate

1. Official repository check, forks and mirrors avoided.
2. Real default branch resolved per repository, never assumed to be main.
3. Actual skill path located in the repository tree, including folders that hold several independent skills.
4. RAW URL built from those facts and fetched; HTTP success, non-empty body and genuine skill content confirmed.
5. Content screened for instruction injection, secret or token exfiltration, unrelated shell commands, unauthorized file modification, dangerous automation and hidden remote dependencies.
6. Dependency audit for mandatory installs, native binaries, hosted APIs and MCP connectors.
7. Classified as verified, limited or rejected, and only verified entries entered the active registry.

## 9. Honest limits of this research

- Verification is a snapshot of 2026-12-08. Upstream files can change after that date.
- Star counts and growth figures are point-in-time signals, and some public leaderboards publish rounded or lagged numbers.
- A skill can pass a text-level security screen and still contain logic that is undesirable in a given context. The registry keeps cybersecurity entries to defensive review, hardening and authorised testing only.
- Only publicly reachable RAW URLs are usable. Private repositories, git-lfs pointers and files served through release assets cannot be registered.
- GitHub and network caching can delay an upstream update from becoming visible to a fresh read.
