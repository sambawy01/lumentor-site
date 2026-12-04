# Knowledge, Skills and Eval Architecture for a Hermes Agent Specialist Bot Team

Researched 2026-12-04. Deployment context: Hermes on Railway, Telegram gateway, Supabase memory plugin, Langfuse tracing, Composio MCP key.

## Q1. What does Hermes Agent support natively (profiles, SOUL.md, skills install/hub, curator, memory, MCP, toolsets, kanban, cron), and are there official/community Hermes skill repos?

### Takeaway
Hermes gives each specialist bot a full, isolated "home" (profile = own SOUL.md, config/model, .env/bot token, skills, memory, cron). Skills follow the agentskills.io standard and install from a multi-source hub (`hermes skills install ...`), including anthropics/skills and skills.sh, with a security scanner. The agent also writes its own skills, and a curator prunes them. Self-improvement of skills offline is the official NousResearch/hermes-agent-self-evolution repo (DSPy + GEPA, Phase 1 only).

### Cited Findings
**Core / license**
- Hermes Agent is MIT-licensed, by Nous Research. It has 40+ tools organized into toolsets (`hermes tools`), gateways for Telegram/Discord/Slack/WhatsApp/Signal/Email (`hermes gateway setup` / `hermes gateway start`), a built-in natural-language cron scheduler that delivers to any platform, and model switching via `hermes model` or `/model provider:model`. Providers include Nous Portal, OpenRouter, OpenAI and custom endpoints. — [GitHub README](https://github.com/NousResearch/hermes-agent)
- Built-in memory is agent-curated MEMORY.md + USER.md with periodic nudges, plus FTS5 session search with LLM summarization for cross-session recall. — [GitHub README](https://github.com/NousResearch/hermes-agent)

**Profiles (one per specialist bot)**
- A profile is a separate Hermes home with its own config.yaml, .env, SOUL.md, memory, sessions, skills, cron jobs and gateway state. `hermes profile create coder` also creates a `coder` command alias. `--clone` copies config, .env, SOUL.md, skills and curated memory, but not sessions. Bot credentials are cloned only with `--clone-channels`. — [Profiles docs](https://raw.githubusercontent.com/NousResearch/hermes-agent/main/website/docs/user-guide/profiles.md)
- Per-profile model: `coder config set model.default anthropic/claude-sonnet-4`. Each profile runs its own gateway process, so each can have its own Telegram bot token. Reusing a token across profiles is blocked with an error. — [Profiles docs](https://raw.githubusercontent.com/NousResearch/hermes-agent/main/website/docs/user-guide/profiles.md)
- SOUL.md defines a profile's personality and instructions. It "guides the model but does not enforce a workspace boundary". Profiles isolate Hermes state, not the filesystem, so set an absolute `terminal.cwd`. — [Profiles docs](https://raw.githubusercontent.com/NousResearch/hermes-agent/main/website/docs/user-guide/profiles.md)
- "Never point two agent processes at the same profile." Agents that need shared memory should use an external memory provider. — [Profiles docs](https://raw.githubusercontent.com/NousResearch/hermes-agent/main/website/docs/user-guide/profiles.md)
- `hermes update` syncs new bundled skills to every profile and never overwrites user-modified skills. — [Profiles docs](https://raw.githubusercontent.com/NousResearch/hermes-agent/main/website/docs/user-guide/profiles.md)

**Skills system**
- SKILL.md frontmatter has `name`, `description`, `version`, `platforms`, `metadata.hermes.tags/category`, `requires_toolsets`/`requires_tools` (hide the skill unless those are present), `fallback_for_toolsets`, `metadata.hermes.config` (non-secret settings stored in config.yaml under `skills.config`), and `required_environment_variables` (secrets prompted securely). Recommended body sections are When to Use, Procedure, Pitfalls and Verification. Optional folders are `references/`, `templates/`, `scripts/`, `examples/` and `assets/`. — [Hermes Skills docs](https://hermes-agent.nousresearch.com/docs/user-guide/features/skills?format=md)
- Progressive disclosure in Hermes works in three levels. L0 `skills_list()` returns name, description and category (about 3k tokens total). L1 `skill_view(name)` loads the full skill. L2 `skill_view(name, path)` loads a single reference file. The system prompt stays fixed for prompt caching. — [Hermes Skills docs](https://hermes-agent.nousresearch.com/docs/user-guide/features/skills?format=md)
- Up to 5 `/skill` tokens can load in one message. `/learn` builds a skill from a directory, URL, described workflow or large source, and large sources become "knowledge-base skills". Skill bundles (`hermes bundles create`) group skills under one slash command. — [Hermes Skills docs](https://hermes-agent.nousresearch.com/docs/user-guide/features/skills?format=md)
- Hub sources are `official/...`, `skills-sh/...`, `well-known:` URLs, raw SKILL.md URLs, GitHub (`openai/skills/k8s`), clawhub, lobehub and browse-sh. Default GitHub taps include openai/skills, anthropics/skills, huggingface/skills and NVIDIA/skills. — [Hermes Skills docs](https://hermes-agent.nousresearch.com/docs/user-guide/features/skills?format=md)
- Commands: `hermes skills browse --source official`, `search`, `inspect`, `install` (`--force`, `--name`), `list --source hub`, `check`, `update` (skips locally edited skills unless `--force`), `audit`, `uninstall`, `reset --restore`, `publish skills/x --to github --repo owner/repo`, and `hermes skills tap add myorg/skills-repo`. Set `GITHUB_TOKEN` to raise the rate limit from 60 to 5,000/hr. — [Hermes Skills docs](https://hermes-agent.nousresearch.com/docs/user-guide/features/skills?format=md)
- The official optional catalog uses `hermes skills install official/<category>/<skill>`. — [Optional Skills Catalog](https://hermes-agent.nousresearch.com/docs/reference/optional-skills-catalog/)
- Skills Guard scans every hub install for exfiltration, prompt injection, destructive commands and supply-chain signals. Trust levels are builtin, official, trusted and community. `--force` never overrides a `dangerous` verdict. Project-local skills are scanned too, and dangerous ones are quarantined. — [Hermes Skills docs](https://hermes-agent.nousresearch.com/docs/user-guide/features/skills?format=md)
- Agent self-authoring: the `skill_manage` tool supports create, patch, delete, write_file and remove_file. A linter warns on oversized bodies (over about 24k chars) and references sprawl (over 60 files). Config gates are `skills.write_approval` (default false), `skills.guard_agent_created` and `memory.write_approval`. `skills.external_dirs` adds shared skill folders. Precedence is project → ~/.hermes/skills → create_dir → external_dirs. — [Hermes Skills docs](https://hermes-agent.nousresearch.com/docs/user-guide/features/skills?format=md)
- Skill-hub counts conflict: 691 (official docs, per search snippet), 672 (fast.io) and "90,000+" (agent37, which likely counts all of skills.sh). — [fast.io](https://fast.io/resources/hermes-agent-skills-hub-marketplace/); [agent37](https://www.agent37.com/blog/hermes-skills-hub)

**Curator (skill hygiene)**
- The curator maintains only agent-created skills. It tracks view, use and patch counts. After 14 days unused a skill goes stale, and after 30 days it is archived to `~/.hermes/skills/.archive/`. It never auto-deletes. It runs when idle (default every 7 days, after 2h idle), not on cron. Optional LLM consolidation (`curator.consolidate`, off by default) merges near-duplicates into umbrella skills. — [Curator docs](https://hermes-agent.nousresearch.com/docs/user-guide/features/curator)
- Pinned skills and skills referenced by cron jobs are skipped. Hub-installed skills are always exempt. `/learn` skills (`created_by: learn`) are left alone. **Pin** blocks archival and deletion. **Lock** (`hermes curator lock <skill>`) blocks all agent writes, even under `--yolo`. `hermes curator rollback` restores snapshots. Each run writes a REPORT.md to `~/.hermes/logs/curator/<ts>/`. The review model is set in `auxiliary.curator`. — [Curator docs](https://hermes-agent.nousresearch.com/docs/user-guide/features/curator)

**Memory providers**
- External providers are Honcho, OpenViking, Mem0 (OSS mode supports pgvector/Qdrant), Hindsight (embedded Postgres), Holographic (SQLite), Supermemory, ByteRover and RetainDB (both "Hermes Labs, unsupported"), and Memori. "Only one external provider can be active at a time." Built-in MEMORY.md/USER.md stays active alongside it. Select with `hermes memory setup` or `memory.provider` in config.yaml. Custom providers go through the "Memory Provider Plugins" developer guide. — [Memory Providers docs](https://hermes-agent.nousresearch.com/docs/user-guide/features/memory-providers)
- No official Supabase memory provider is listed. The user's Supabase memory plugin is therefore custom or third-party (or Mem0 OSS on Supabase pgvector). — [Memory Providers docs](https://hermes-agent.nousresearch.com/docs/user-guide/features/memory-providers)

**MCP (Composio) and per-bot tool scoping**
- MCP servers go under `mcp_servers` in config.yaml (per profile). Keys include `url`/`headers`, `command`/`args`/`env`, `enabled`, `timeout` (300s default), `lazy`, `trust: untrusted` (approval for every tool call), `spend_limit`/`tool_costs` (experimental), and `tools.include`/`tools.exclude` fnmatch filters. Include wins if both are set. `/reload-mcp` reconnects. — [MCP Config Reference](https://hermes-agent.nousresearch.com/docs/reference/mcp-config-reference)
- Composio's guide config is `mcp_servers: composio: url: "https://connect.composio.dev/mcp"` with an `x-consumer-api-key` header. Check this against the current dashboard. — [Composio Hermes guide](https://composio.dev/toolkits/composio/framework/hermes-agent)

**Kanban (multi-agent coordination)**
- Kanban is a durable board (`~/.hermes/kanban.db`) shared across all profiles. Each task is assigned to a named profile. A dispatcher inside the gateway claims tasks and spawns the assigned profile as a separate process. Workers use `kanban_*` tools. Tasks can pin skills, a model or a provider, and have parent/child dependencies. Statuses are triage | todo | ready | running | blocked | review | done | archived. — [Kanban docs](https://hermes-agent.nousresearch.com/docs/user-guide/features/kanban)
- Human-in-the-loop: the `review` status, `hermes kanban request-review <id>`, unblock with a comment, and escalation to `triage` on repeated blocks. Tasks created from a gateway chat (e.g. Telegram) auto-subscribe that chat to completed, blocked and crashed events. Cron can drive the board via `hermes kanban create ... --assignee <profile> --idempotency-key`. — [Kanban docs](https://hermes-agent.nousresearch.com/docs/user-guide/features/kanban)

**Langfuse**
- There is an official Langfuse plugin: one span per turn, one generation per LLM call, and one observation per tool call or subagent. Install with `hermes plugins install langfuse` (formerly the bundled `observability/langfuse`). Env vars are `HERMES_LANGFUSE_PUBLIC_KEY`, `..._SECRET_KEY` and `..._BASE_URL`. Failures are a silent no-op. Options include environment and release tags, a sample rate, and a max-chars limit (12000 default). — [Langfuse Hermes integration](https://langfuse.com/integrations/other/hermes); [Hermes plugin page](https://hermes-agent.nousresearch.com/docs/plugins/langfuse)
- Alternative: hermes-otel fans traces out to any OTLP backend. — [hermes-otel](https://hermes-agent.nousresearch.com/docs/plugins/hermes_otel)

**Self-evolution repo**
- NousResearch/hermes-agent-self-evolution (MIT) uses DSPy + GEPA. Only Phase 1 (SKILL.md evolution) is implemented. Tool descriptions, system prompt, code (Darwinian Evolver, AGPL v3, external CLI) and a continuous loop are planned. Run with `python -m evolution.skills.evolve_skill --skill <name> --iterations 10 --eval-source synthetic|sessiondb`. Guardrails: the full pytest suite must pass, skills are capped at 15KB, there is a semantic-drift check, and all changes come as PRs for human review. Cost is about $2–10 per run, with no GPU. — [GitHub](https://github.com/NousResearch/hermes-agent-self-evolution)
- The "ICLR 2026 Oral" label circulating in blogs refers to the GEPA paper, not Hermes itself. — [wikidocs analysis](https://wikidocs.net/435920) (secondary)

### Inferences
- Map each specialist bot to a Hermes profile with its own Telegram bot token, SOUL.md, model, skill set and `mcp_servers.composio.tools.include` allowlist. Use Kanban as the inter-bot work queue and Telegram subscriptions as the approval surface.
- On Railway, every profile needs its own gateway process (or service) and a persistent volume for `~/.hermes`. Otherwise skills, memory and the curator state are lost on redeploy.
- Put shared company skills (brand voice, product facts) in one git repo and point every profile's `skills.external_dirs` at it, or add it as a tap. That gives one source of truth per fact.
- Turn on `skills.write_approval: true` (and possibly `memory.write_approval`) for customer-facing bots, so self-authored skills need your sign-off. Lock hand-curated brand skills with `hermes curator lock`.

### Gaps
- I could not confirm an official "awesome-hermes" list. Hermes Atlas (hermesatlas.com) appears to be a community directory but was not reviewed.
- The cron CLI syntax and the precise toolset names per profile (`hermes tools`) were not fetched in detail.
- The Supabase memory plugin's provenance and quality are unknown, since it is not in the official provider list.

## Q2. Which skill collections are most relevant for business agents? Licenses and quality.

### Takeaway
The highest-value packs for a business bot team are anthropics/knowledge-work-plugins (role plugins: sales, marketing, support, finance, legal, PM, data, productivity), coreyhaines31/marketingskills (53 MIT marketing/growth skills with a shared product-marketing context file), and anthropics/skills (a default Hermes tap). Treat awesome lists such as VoltAgent/awesome-agent-skills as discovery indexes, not install sources. Audit every community skill.

### Cited Findings
- **anthropics/knowledge-work-plugins** has 11 plugins: productivity, sales, customer-support, product-management, marketing, legal, finance, data, enterprise-search, bio-research and cowork-plugin-management. Each plugin contains `skills/` (domain knowledge), `commands/`, `.mcp.json` (connectors such as HubSpot, Slack, Notion, Ahrefs, Klaviyo, Intercom) and plugin.json. Everything is markdown or JSON with no code. The README explicitly encourages swapping connectors and adding company terminology and processes to the skill files. — [README](https://raw.githubusercontent.com/anthropics/knowledge-work-plugins/HEAD/README.md)
- The knowledge-work-plugins license is listed as Apache-2.0 by aggregators. I did not verify it against the repo's LICENSE file. — [theresanaiforthat](https://theresanaiforthat.com/company/anthropics/repository/knowledge-work-plugins/)
- **coreyhaines31/marketingskills** is MIT ("Use these however you want") and has 53 skills: CRO, pricing, copywriting, cold-email, SEO/ai-seo/programmatic-seo, ads, analytics/attribution, A/B testing, referrals, churn-prevention, launch, PR, revops, sales-enablement, prospecting and more. The `product-marketing` skill maintains `.agents/product-marketing.md`, which all other skills read first. Install with `npx skills add coreyhaines31/marketingskills` or by clone and copy. — [README](https://raw.githubusercontent.com/coreyhaines31/marketingskills/main/README.md)
- marketingskills has about 57.8k stars and was updated 2026-10-22 (point-in-time snapshots that disagree). — [Star History](https://www.star-history.com/coreyhaines31/marketingskills); [Enterprise DNA](https://enterprisedna.co/directories/skills/marketingskills)
- **VoltAgent/awesome-agent-skills** is MIT and indexes 1000+ agent skills. It had about 15.7k stars as of April 2026. — [Star History](https://star-history.com/voltagent/awesome-agent-skills)
- **anthropics/skills** is a default Hermes GitHub tap, so it is installable directly with `hermes skills install anthropics/skills/<skill>`. — [Hermes Skills docs](https://hermes-agent.nousresearch.com/docs/user-guide/features/skills?format=md)
- The skills.sh marketplace is directly addressable as `skills-sh/<owner>/<repo>/<skill>`. — [Hermes Skills docs](https://hermes-agent.nousresearch.com/docs/user-guide/features/skills?format=md)
- Anthropic's security guidance: skills can introduce vulnerabilities or exfiltration. Install only from trusted sources, and audit scripts, dependencies and network-reaching instructions. — [Anthropic engineering blog](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills)
- The Supabase MCP server itself recommends `npx skills add supabase/agent-skills` for dev/security guidance (relevant to a dev or ops bot). — Supabase MCP server instructions (tool-provided, this session)

### Inferences
- **Marketing/content bot:** marketingskills (copywriting, content-strategy, social, seo-audit, ai-seo, emails, launch), with `product-marketing.md` doubling as your brand/positioning file. Add the knowledge-work marketing plugin's brand-voice skill.
- **Sales/outreach bot:** knowledge-work sales plus marketingskills cold-email, prospecting and sales-enablement.
- **Support bot:** the knowledge-work customer-support plugin. **Finance/ops bot:** the finance and productivity plugins. **Research/analyst bot:** the data and enterprise-search plugins.
- knowledge-work-plugins are Claude-Cowork-shaped (`commands/` plus `.mcp.json`). In Hermes, import only the `skills/` folders and recreate the connectors as Composio `tools.include` lists.
- Prefer forking packs into your own repo (a tap) and pinning them, rather than tracking upstream live. `hermes skills update` skips locally edited skills anyway.

### Gaps
- I did not verify licenses for anthropics/skills (believed mixed: most Apache-2.0, document skills source-available), knowledge-work-plugins (Apache-2.0 per aggregators only) or obra/superpowers (believed MIT). Check each LICENSE file before redistribution.
- obra/superpowers is mainly software-engineering workflow skills (TDD, planning, debugging) and is relevant only to a dev bot. Not researched in depth.
- I have no independent quality benchmarks for any skill pack. Star counts are the only signal found.

## Q3. Best practices for structuring per-agent knowledge (skills vs RAG/memory vs static files vs tools), progressive disclosure, freshness

### Takeaway
Use four layers. (1) SOUL.md holds identity, role boundaries and tone (always loaded, short). (2) Skills hold procedures and stable domain knowledge (loaded on demand through progressive disclosure; reference files for depth). (3) A memory provider or RAG holds volatile, high-volume or per-customer facts. (4) MCP tools (Composio) hold live data and actions, scoped per bot. Keep knowledge fresh through git-versioned skill repos, the curator, and scheduled refresh jobs.

### Cited Findings
- Agent Skills spec: `name` max 64 chars (lowercase, hyphens, matches the directory), `description` max 1024 chars and must say what the skill does and when to use it. Metadata is about 100 tokens per skill at startup. The SKILL.md body should be under 5,000 tokens and under 500 lines. Resources load only as needed. Keep references one level deep. Validate with `skills-ref validate ./my-skill`. — [agentskills.io spec](https://agentskills.io/specification)
- Anthropic: only name and description are preloaded, so the description drives triggering. Split rarely co-used contexts into separate files. Use scripts for deterministic work (the agent can run a script without loading it into context). Start by evaluating the agent on representative tasks and build skills to fill observed gaps. Refine the name and description when triggering is wrong. Have the agent record successful approaches and mistakes. — [Anthropic engineering blog](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills)
- Hermes keeps the system prompt fixed, and skill changes are announced in the next message. This preserves prompt caching. — [Hermes Skills docs](https://hermes-agent.nousresearch.com/docs/user-guide/features/skills?format=md)
- `/learn` turns large sources (docs or a URL) into "knowledge-base skills", which is a native alternative to standing up RAG for moderately sized corpora. — [Hermes Skills docs](https://hermes-agent.nousresearch.com/docs/user-guide/features/skills?format=md)
- The marketingskills pattern is one shared context file (`.agents/product-marketing.md`) that every skill reads first. This is a concrete example of a "static brand/context file" layer. — [marketingskills README](https://raw.githubusercontent.com/coreyhaines31/marketingskills/main/README.md)
- Memory providers differ. Mem0 does LLM fact extraction plus semantic search and dedup. Hindsight is a knowledge graph with entity resolution. Honcho does user modeling. Only one external provider can be active. — [Memory Providers docs](https://hermes-agent.nousresearch.com/docs/user-guide/features/memory-providers)
- Freshness mechanics: the curator stales and archives unused agent skills (14/30 days). `hermes skills check`/`update` handle hub skills. `hermes skills publish ... --to github` and taps allow git-based distribution. Kanban and cron jobs can use `--idempotency-key` for recurring refresh tasks. — [Curator docs](https://hermes-agent.nousresearch.com/docs/user-guide/features/curator); [Skills docs](https://hermes-agent.nousresearch.com/docs/user-guide/features/skills?format=md); [Kanban docs](https://hermes-agent.nousresearch.com/docs/user-guide/features/kanban)
- Tool scoping: `tools.include` allowlists per MCP server, and `trust: untrusted` forces approval on every call. — [MCP Config Reference](https://hermes-agent.nousresearch.com/docs/reference/mcp-config-reference)
- A third-party post argues for treating Hermes skills as code in git. — [DEV Community](https://dev.to/techlatestnet/git-for-agent-memory-why-you-should-treat-hermes-skills-like-code-4ki3)

### Inferences (recommended architecture for a solo founder)
- **Shared company layer** (one git repo, mounted via `skills.external_dirs` or a tap; lock with curator): `company-context` (what Lumentor sells, ICP, pricing, offers), `brand-voice` (tone, banned phrases, examples), `product-marketing.md` (marketingskills format), plus a glossary and FAQ as `references/` files. Keep each SKILL.md under 500 lines.
- **Per-role layer** (per profile): SOUL.md (under about 1 page: role, what it owns, what it must escalate, output formats, "ask for approval before sending externally"). Add 5–15 curated skills from the packs above and a Composio `tools.include` list limited to that role's apps.
- **Volatile facts:** the Supabase memory plugin (or Mem0/pgvector) for customer and lead facts, past decisions and conversation history. Do not put these in skills.
- **Live data:** Composio tools (CRM, email, calendar, analytics) rather than copying data into skills.
- **Freshness:** a weekly cron task per bot ("review last week's Langfuse low scores and propose skill patches as a kanban review card"). Allow agent-created skills only with `write_approval`. Run the curator with `consolidate: true` once you trust it.

### Gaps
- I found no rigorous public comparison of skills vs RAG vs memory for business-agent accuracy. The guidance above is synthesized from vendor docs.
- Railway-specific persistence for `~/.hermes` (volumes, multiple gateway processes per service) was not researched.

## Q4. Evaluation and feedback loops (Langfuse, LLM-as-judge, Telegram human feedback, promptfoo/DeepEval, self-improving skills)

### Takeaway
Langfuse is the hub. Hermes traces flow in natively, and every quality signal (your Telegram approve/reject, LLM-as-judge, code checks) is stored as a score on the trace. Low-scored traces go into datasets and experiments. Those datasets feed skill rewrites, either by hand, by Hermes self-authoring, or offline through hermes-agent-self-evolution (GEPA) with PR review.

### Cited Findings
- In Langfuse, human annotation, LLM judges, programmatic checks and end-user feedback all store results as scores (name, value, data type boolean/numeric/categorical/text, optional comment). — [Langfuse Evaluation Overview](https://langfuse.com/docs/scores/overview); [User feedback to datasets](https://langfuse.com/resources/engineering/user-feedback-to-evaluation-datasets)
- Annotation queues let experts score traces and sessions. They can be driven via API. You can measure LLM-judge vs human agreement in Score Analytics to calibrate the judge. — [Annotation Queues](https://langfuse.com/docs/evaluation/evaluation-methods/annotation-queues)
- Datasets and experiments: compare experiments side by side on the same dataset, refine datasets from production traces, and add failing production cases back. `langfuse/experiment-action` fails CI when scores drop. Some batch LLM-as-judge features require the v4 preview toggle. — [Langfuse Core Concepts](https://langfuse.com/docs/evaluation/core-concepts)
- Langfuse cautions that thumbs-down feedback can reflect latency or tone rather than correctness, so read a sample before building datasets from it. — [User feedback to datasets](https://langfuse.com/resources/engineering/user-feedback-to-evaluation-datasets)
- Hermes' Langfuse plugin supplies the trace structure (turn span, generation per LLM call, tool observations) and release/environment tags, which you can use to tag skill versions. — [Langfuse Hermes integration](https://langfuse.com/integrations/other/hermes)
- hermes-agent-self-evolution can build eval sets from real sessions (`--eval-source sessiondb`) or synthetically. GEPA reads execution traces to understand *why* something failed. The output is a PR, gated by tests and size limits. — [GitHub](https://github.com/NousResearch/hermes-agent-self-evolution); [DEV summary](https://dev.to/docdavkitty/hermes-agent-self-evolution-nous-research-ships-genetic-prompt-optimization-with-dspy-gepa-2i3g)
- The Kanban `review` status plus Telegram chat subscriptions give a native human-approval checkpoint for bot outputs. — [Kanban docs](https://hermes-agent.nousresearch.com/docs/user-guide/features/kanban)

### Inferences (a loop a solo founder can run)
1. **Trace everything:** enable the Langfuse plugin on every profile. Set `release` to the skills repo git SHA and `environment` to the profile name.
2. **Capture your judgment cheaply:** when you approve, edit or reject a bot draft in Telegram (or a kanban `review` card), write a Langfuse score (`human_approval` boolean, plus a comment with the reason or your edit). This likely needs a small custom hook or plugin, because I found no built-in Telegram-to-Langfuse score bridge.
3. **Automated judges:** add 2–4 Langfuse LLM-as-judge evaluators per role (brand-voice adherence, factual grounding against company-context, task completion, safety/claims). Calibrate them against your approvals in Score Analytics.
4. **Datasets:** each week, add rejected or edited traces to a per-role Langfuse dataset (aim for 20–50 items per role). Run experiments when you change a skill, SOUL.md or model.
5. **Improve:** patch the skill by hand, or run `evolve_skill --eval-source sessiondb` on your worst skill monthly (about $2–10 per run). Merge only via PR after the dataset experiment shows no regression.
6. **Optional offline harness:** promptfoo or DeepEval for CI-style regression tests of SOUL.md and skills. These are not researched here, and Langfuse experiments plus the GitHub Action may suffice.

### Gaps
- promptfoo, DeepEval and OpenAI Evals were not researched in this pass, so I have no sourced specifics on their fit with Hermes.
- I found no documentation of a native Telegram feedback-to-Langfuse-score feature in Hermes.
- I found no documented success rates or case studies for hermes-agent-self-evolution on business (non-coding) skills.

## Q5. Model choice per role (DeepSeek default; when to use stronger models)

### Takeaway
Hermes supports per-profile models, per-task model pinning in Kanban, and a separate auxiliary model for the curator. A cheap default (DeepSeek) is therefore easy to mix with stronger models on specific roles or tasks. I found no sourced benchmarks comparing these models for business-agent roles.

### Cited Findings
- Per-profile model: `<profile> config set model.default <provider/model>`. — [Profiles docs](https://raw.githubusercontent.com/NousResearch/hermes-agent/main/website/docs/user-guide/profiles.md)
- Kanban tasks can pin a model or provider per task. — [Kanban docs](https://hermes-agent.nousresearch.com/docs/user-guide/features/kanban)
- The curator review model is configurable via the `auxiliary.curator` slot (default: the main model). — [Curator docs](https://hermes-agent.nousresearch.com/docs/user-guide/features/curator)
- Providers include Nous Portal (300+ models), OpenRouter, OpenAI and custom endpoints. `/model provider:model` switches mid-chat. — [GitHub README](https://github.com/NousResearch/hermes-agent)
- The self-evolution pipeline runs on API calls (about $2–10 per run), so the optimizer model is a separate cost choice. — [self-evolution repo](https://github.com/NousResearch/hermes-agent-self-evolution)

### Inferences
- Use DeepSeek as the default for high-volume, low-risk roles: research summarization, internal ops, drafting, cron digests.
- Use a stronger model (Claude Sonnet/Opus-class, GPT-class) on: customer-facing final copy and sales emails, the orchestrator or planner profile that creates and assigns kanban tasks, LLM-as-judge evaluators (the judge should be at least as strong as the judged model), and GEPA optimization runs. Pinning per kanban task lets the cheap bot escalate only hard tasks.
- Decide model upgrades with data: run the same Langfuse dataset experiment on DeepSeek vs a stronger model per role, and upgrade only where approval rate or judge scores differ materially.

### Gaps
- I found no sourced benchmarks for DeepSeek vs Claude/GPT on business-agent tasks, tool calling in Hermes, or late-2026 pricing. Model pricing and capabilities should be checked separately.
