# Arm five Hermes bots with scoped skills

Each bot gets its knowledge in four separate layers, and its write power is capped by the platform it acts on, not by the model. Hermes Agent already supplies the structure for this. Every bot runs as its own **profile**, with its own SOUL.md, model, Telegram token, skills, memory and cron jobs. A shared **Kanban board** lets the Telegram PA hand tasks to the specialists and send their output back to the owner for review ([Profiles docs](https://raw.githubusercontent.com/NousResearch/hermes-agent/main/website/docs/user-guide/profiles.md); [Kanban docs](https://hermes-agent.nousresearch.com/docs/user-guide/features/kanban)).

Most of the knowledge already exists as installable Agent Skills:

- **coreyhaines31/marketingskills** (MIT, 53 skills) for content, media and analyst.
- **social-media-skills/skills** (MIT, 106 skills) for content.
- **anthropics/knowledge-work-plugins** (Apache-2.0), whose `data` plugin suits the analyst.
- **obra/superpowers** (MIT) for tech.

The tools come from official MCP servers: Meta, Google and TikTok for ads; Railway, Vercel, Supabase and GitHub for ops; PostHog, Stripe and Paymob for analytics. Postiz is the self-hosted publisher.

What generic packs cannot supply is the part that matters most: product facts for Invitation Link and Partita, an Egyptian-Arabic voice policy, Egypt/MENA benchmarks and governed metric definitions. Those must be written in-house as a locked, git-versioned "company pack". Safety comes from layers. The platform enforces hard caps the bot's token cannot change. MCP servers run read-only where they support it. Hermes `tools.include` allowlists and `trust: untrusted` force a human tap on every write. Langfuse turns every Telegram approval or rejection into a score, and those scores drive the weekly skill revisions.

## Hermes already gives each bot an isolated home and a shared work queue

The way Hermes is built settles most of the structural decisions. A profile is "a separate Hermes home with its own config.yaml, .env, SOUL.md, memory, sessions, skills, cron jobs and gateway state". Each profile runs its own gateway process, and Hermes refuses to start a profile that reuses another profile's Telegram bot token ([Profiles docs](https://raw.githubusercontent.com/NousResearch/hermes-agent/main/website/docs/user-guide/profiles.md)). So the owner's five bots should be five profiles with five tokens. On Railway, each needs its own gateway process and a persistent volume for `~/.hermes`. Without the volume, skills, memory and curator state are lost on every redeploy. That last point is inferred from the docs; Railway volume behaviour was not tested. Two limits matter. SOUL.md "guides the model but does not enforce a workspace boundary". And the docs say plainly: "never point two agent processes at the same profile" ([Profiles docs](https://raw.githubusercontent.com/NousResearch/hermes-agent/main/website/docs/user-guide/profiles.md)).

The PA leads through **Kanban**. This is a durable board in `~/.hermes/kanban.db` that all profiles share. Each task is assigned to a named profile, and a dispatcher inside the gateway starts that profile as a separate process to do it. A task can pin specific skills, a model or a provider, and can depend on parent tasks. Its statuses include `review` and `blocked`. A task created from a Telegram chat automatically subscribes that chat to the task's completed, blocked and crashed events ([Kanban docs](https://hermes-agent.nousresearch.com/docs/user-guide/features/kanban)). The concierge therefore needs very few domain skills. Its job is to turn the owner's Telegram requests into Kanban tasks for `content`, `media`, `tech` or `analyst`, chase blocked tasks, and bring `review` cards back to the owner. Cron can feed the same board, using `--idempotency-key` to avoid duplicates, so recurring jobs such as a weekly content plan or a daily pacing check follow the same approval path.

Knowledge should be split into four layers, each with a different job:

| Layer | What goes there | Hermes mechanism | Per-bot or shared |
|---|---|---|---|
| Identity | Role, what it owns, what it must escalate, output formats, "ask before acting externally" (about one page) | SOUL.md, always loaded | Per bot |
| Procedures and stable knowledge | Playbooks, frameworks, runbooks, metric definitions, brand voice | Skills (SKILL.md, loaded on demand) | Shared company pack plus 5–15 role skills |
| Volatile facts | Past decisions, leads, campaign history, owner preferences | MEMORY.md/USER.md plus one external memory provider (the custom Supabase plugin) | Per bot, with a shared store if needed |
| Live data and actions | Ads accounts, analytics, deploy logs, publishing | MCP servers (Composio and official vendor servers) behind `tools.include` | Per bot |

Skills are the right home for procedures because Hermes loads them progressively. Level 0 `skills_list()` costs about 3k tokens for names and descriptions. Level 1 loads the full skill, and level 2 loads one reference file. The system prompt stays fixed, so prompt caching survives ([Hermes Skills docs](https://hermes-agent.nousresearch.com/docs/user-guide/features/skills?format=md)). The Agent Skills spec caps descriptions at 1,024 characters and recommends SKILL.md bodies under 5,000 tokens and 500 lines, with references kept one level deep ([agentskills.io spec](https://agentskills.io/specification)). Only the description decides whether a skill triggers, so a mistriggering skill needs its description rewritten, not more body text ([Anthropic engineering](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills)). For larger documents, `/learn` converts a URL or directory into a "knowledge-base skill". This is a native substitute for a RAG stack at moderate scale ([Hermes Skills docs](https://hermes-agent.nousresearch.com/docs/user-guide/features/skills?format=md)).

The company pack should live in one git repo, mounted into every profile through `skills.external_dirs` or added as a tap. It holds `company-context` (ICP, pricing and offers for both products), `invitation-link-brand`, `partita-brand`, a bilingual voice policy, a glossary and a FAQ. The `product-marketing.md` context file that marketingskills expects every skill to read first can double as the positioning file ([marketingskills README](https://raw.githubusercontent.com/coreyhaines31/marketingskills/main/README.md)).

Hermes's **curator** archives agent-created skills after 30 days without use. It never touches hub-installed skills. `hermes curator lock <skill>` blocks all agent writes to a skill, even under `--yolo` ([Curator docs](https://hermes-agent.nousresearch.com/docs/user-guide/features/curator)). Lock the brand skills. Set `skills.write_approval: true` on the customer-facing bots, so a skill the agent writes itself needs the owner's sign-off.

On memory, only **one external provider can be active at a time**, and no official Supabase provider exists. The owner's Supabase plugin is therefore custom code. Its quality and its isolation between profiles should be checked before the specialists are allowed to write to it ([Memory Providers docs](https://hermes-agent.nousresearch.com/docs/user-guide/features/memory-providers)).

Toolset restrictions shape the content and media bots. With terminal, code_execution and file toolsets disabled, they cannot run `npx`, render images or call SDKs locally. That is the right security posture. It also means every capability they use must arrive as an MCP server or an HTTP service: Postiz, a rendering service, the ads servers. Skills must be installed by the operator through `hermes skills install` on their behalf. Skill frontmatter such as `requires_toolsets` hides a skill whose tools are absent ([Hermes Skills docs](https://hermes-agent.nousresearch.com/docs/user-guide/features/skills?format=md)), so check after installing that the skills you need are actually visible in these two profiles.

## Four specialist loadouts, built from proven packs plus in-house knowledge

### Content: marketingskills and social-media-skills for craft, Postiz for publishing, Satori for visuals

The content bot's craft knowledge comes from two MIT packs. **coreyhaines31/marketingskills** (about 64.3k stars, 1,689 commits) contributes `social`, `copywriting`, `copy-editing`, `content-strategy`, `marketing-psychology`, `launch`, `image`, `video` and `marketing-loops`. That last skill covers recurring jobs an agent runs on a schedule ([GitHub](https://github.com/coreyhaines31/marketingskills)). Star snapshots vary: another tracker showed about 57.8k ([Star History](https://www.star-history.com/coreyhaines31/marketingskills)).

**social-media-skills/skills** (MIT, about 490 stars, only 10 commits) is narrower and younger. It documents Hermes installation and contributes hook-writer, caption-writer, carousel-writer, content-calendar, short-form video scripts, per-platform growth playbooks and platform-specs-and-validation ([GitHub](https://github.com/social-media-skills/skills)). With 159 skills across the two packs, install only a subset and run `hermes skills audit` afterwards. Treat an index such as VoltAgent/awesome-agent-skills (MIT, about 15.7k stars) as a place to discover skills, not a source to install from ([Star History](https://star-history.com/voltagent/awesome-agent-skills)).

For publishing, **Postiz** (gitroomhq/postiz-app) is the strongest open-source choice. It has about 43.1k stars and 3,843 commits. It covers Instagram, Facebook, TikTok, LinkedIn, X and nine more networks. It offers a public API, the `@postiz/node` SDK, an MCP server and an agent CLI, and ships a `railway.toml` ([GitHub](https://github.com/gitroomhq/postiz-app)). Its AGPL-3.0 licence is acceptable when it runs unmodified for internal use. Postiz keeps the OAuth tokens, so the bot only drafts and schedules, and its calendar doubles as a human review queue.

TryPost (AGPL, about 1.6k stars, an MCP server with 80+ tools) is the alternative ([GitHub](https://github.com/trypostit/trypost)). Mixpost Lite is MIT but documents no API or MCP server ([GitHub](https://github.com/inovector/mixpost)). Every self-hosted option needs your own developer apps approved by Meta, TikTok, LinkedIn and X ([SocialPilot](https://www.socialpilot.co/insights/best-social-media-mcp-servers)). Composio's social toolkits avoid self-hosting. Which posting actions they cover was not verified.

For visuals, build template-driven rendering in-house. **vercel/satori** (MPL-2.0, about 14.2k stars) turns JSX into SVG/PNG. It shapes Arabic with HarfBuzz and supports `direction: rtl`. It does not support bidi embeddings or reordering inline elements inside RTL runs, and fonts must be supplied explicitly ([GitHub](https://github.com/vercel/satori)). A small Vercel route that accepts a JSON slide spec and returns 1080×1350 PNGs suits a bot without terminal access well: the bot writes JSON and the service renders it.

For video, **Remotion** (about 77.6k stars) has its own Agent Skills, but its licence is not OSI-approved and larger companies must buy a licence ([GitHub](https://github.com/remotion-dev/remotion); [licence](https://www.remotion.dev/docs/license)). **MoneyPrinterTurbo** (MIT, about 147.6k stars) produces faceless short videos through an API ([GitHub](https://github.com/harry0703/MoneyPrinterTurbo)). Neither project documents Arabic support.

Arabic is the gap no pack fills. No Arabic social-copywriting skill or dataset was found, so the brand skills must encode a channel policy themselves: Egyptian Arabic for IG, TikTok and FB, English or MSA for LinkedIn and X, plus rules for code-switching and Franco-Arabic, with worked examples. For voice-over, Egyptian TTS exists but is research-grade. **VoiceTut-TTS** (Apache-2.0) reports an Egyptian Arabic word error rate of 0.40 ([Hugging Face](https://huggingface.co/Aliabdo/VoiceTut-TTS)), and **NileTTS** is a 38-hour dataset ([arXiv](https://arxiv.org/abs/2602.15675)). Every Arabic post should therefore pass through a Telegram review card before it is published.

### Media: official ads MCP servers behind platform caps, with marketingskills `ads` as the playbook

By late 2026 all three ad platforms run **official MCP servers**. Prefer them to community servers, because they come with platform-side guardrails and no third party holds the tokens.

- **Meta** launched a hosted Ads MCP server in open beta on April 29, 2026. It has about 29 tools covering campaign creation, editing and reporting ([contextbolt](https://contextbolt.com/blog/meta-ads-mcp/)). The endpoint URL differs between secondary sources, so confirm it in Meta's own docs.
- **googleads/google-ads-mcp** (Apache-2.0, about 1.3k stars) offers GAQL reads and a small set of mutations, asset and label tools only. Every mutation goes through a propose/confirm cycle with a checksum. A `tools_config.yaml` file can switch off mutation entirely ([GitHub](https://github.com/googleads/google-ads-mcp)).
- **TikTok for Business** runs a hosted read/write MCP server ([TikTok Ads help](https://ads.tiktok.com/resources/help/article/about-tiktok-for-business-mcp-server?lang=en)).

Among community servers, **pipeboard-co/meta-ads-mcp** is popular (about 1.4k stars). Its licence is BSL 1.1, which does not become Apache until 2029, and its hosted version holds your tokens ([GitHub](https://github.com/pipeboard-co/meta-ads-mcp)). **cesteral/mcp-open-advertising** (Apache-2.0) covers 13 platforms including Snapchat and LinkedIn and gates budget changes behind elicitation prompts. It has only about 8 stars ([GitHub](https://github.com/cesteral/mcp-open-advertising)), so pin a version and keep it read-only.

Composio offers `metaads`, `googleads` and `tiktok_ads` toolkits, plus **Adyntel**, which looks up competitors' ads by domain ([Composio](https://composio.dev/toolkits/adyntel.md)). That matters because the official competitor APIs barely cover Egypt. Meta's Ad Library API returns commercial ads only if they were delivered in the EU or UK ([Meta](https://transparency.meta.com/researchtools/ad-library-tools)). Google's Transparency Center BigQuery table reportedly holds only EEA and Turkey data ([Google forum](https://discuss.google.dev/t/querying-public-google-ads-transparency-center-table-doesnt-show-all-the-needed-data/177804)).

The playbook is marketingskills' `ads` skill (Tessl review score 18/20). Snyk flags a medium risk in it, because changing budgets through an API is a financial action ([Tessl](https://tessl.io/registry/skills/github/coreyhaines31/marketingskills/ads); [Snyk via Tessl](https://tessl.io/registry/skills/github/coreyhaines31/marketingskills/paid-ads/security)).

Two in-house knowledge files are needed.

The first is an `egypt-mena-benchmarks.md` file, seeded with directional agency figures: Egypt Meta CPM of about $1.5–4 and CPC of about $0.26 ([Vaizle](https://insights.vaizle.com/facebook-ad-benchmarks/); [Digital Boom](https://adigitalboom.com/glossary/cpm)). Replace them with the account's own data after two to four weeks.

The second is an API-changes note. Meta's Marketing API v25 stopped creating Advantage+ Shopping and App campaigns, effective for all versions from May 19, 2026 ([Meta changelog](https://developers.facebook.com/documentation/ads-commerce/marketing-api/marketing-api-changelog/version25.0)). Older tutorials will mislead the bot.

Marketing mix modelling is premature for a small SaaS. LightweightMMM is deprecated in favour of Google Meridian ([Google](https://developers.google.com/meridian/docs/migrate)). Practical CAC instead comes from joining ad spend with signups by UTM, which is work for the analyst.

### Tech: four official stack MCP servers in read mode, superpowers for debugging discipline

The ops bot's stack has official servers throughout. They differ in one important way: only Supabase and GitHub have a true read-only switch.

| Server | Read-only mechanism | Source |
|---|---|---|
| **Supabase** (`supabase/mcp`, Apache-2.0, about 3.0k stars) | `?read_only=true` runs SQL as a read-only Postgres user; `project_ref` scopes it to one project; `features=` limits tool groups | [Supabase MCP docs](https://supabase.com/docs/guides/getting-started/mcp) |
| **GitHub** (`github/github-mcp-server`, MIT, about 35k stars) | `--read-only`, plus the `actions`, `dependabot`, `code_security` and `secret_protection` toolsets | [GitHub](https://github.com/github/github-mcp-server) |
| **Vercel** (hosted, 200+ tools) | None documented. The server gets "the same access as your Vercel user account" | [Vercel MCP docs](https://vercel.com/docs/mcp/vercel-mcp) |
| **Railway** (hosted) | None documented. Safety relies on OAuth scoping and destructive-action hints | [Railway MCP docs](https://docs.railway.com/reference/mcp-server) |

For Vercel and Railway, the Hermes allowlist has to enforce read-only. Include only reads: Vercel `get_runtime_errors`, `get_runtime_logs` and `list_deployments`; Railway `get-logs`, `get-service-metrics`, `http-error-rate` and `get-deployment-diagnosis`. Exclude `*delete*`, `*create*`, `set_*`, `update_*` and `*secret*`.

Add a second, `trust: untrusted` entry that exposes only Vercel `request_rollback` and Railway `redeploy`. Every recovery action then needs a tap in Telegram. Env-var changes, production migrations, point-in-time restores and DNS changes stay off the bot entirely.

For error tracking, **GlitchTip** (MIT) works with existing Sentry SDKs, runs in 256–512 MB and has a one-click Railway template ([GlitchTip](https://github.com/rh-cssre/glitchtip-backend); [Railway template](https://railway.com/deploy/glitchtip-railway)). It has no MCP server. Sentry SaaS with its official MCP ([getsentry/sentry-mcp](https://github.com/getsentry/sentry-mcp)) is the integrated alternative.

For uptime, **Gatus** (Apache-2.0, YAML config) or **Uptime Kuma** work. Uptime Kuma has community MCP servers such as DavidFuchs/mcp-uptime-kuma ([Docker Hub](https://hub.docker.com/r/davidfuchs/mcp-uptime-kuma)). A monitor running on the same Railway account as the app shares its failure domain, so pair it with an external checker.

The community **avivsinai/langfuse-mcp** covers traces, sessions, exceptions and scores. The official Langfuse MCP server focuses on prompt management ([GitHub](https://github.com/avivsinai/langfuse-mcp); [Langfuse changelog](https://langfuse.com/changelog/2025-11-20-native-mcp-server.md)). With it, the tech bot can also watch the bots themselves.

For skills, **obra/superpowers** (MIT, about 333k stars) installs with `hermes plugins install obra/superpowers --enable`. It brings systematic-debugging and verification-before-completion ([GitHub](https://github.com/obra/superpowers)). Add `supabase/agent-skills`, which Supabase itself recommends, and a runbook skill whose first rule is "consult the runbook before touching infrastructure" ([Anthropic cookbook](https://platform.claude.com/cookbook/managed-agents-sre-incident-responder)).

Community SRE packs such as bregman-arie/devops-sre-skills ([GitHub](https://github.com/bregman-arie/devops-sre-skills)) are worth reading but their licences are unverified. Copy their ideas rather than installing them. Security scanning (OSV-Scanner and Trivy, both Apache-2.0; Gitleaks, MIT) is better run as GitHub Actions, with results read through the GitHub MCP server, than by giving the bot a shell ([osv-scanner](https://github.com/google/osv-scanner)).

### Analyst: numbers only from governed SQL views, never from free-text arithmetic

The analyst's central rule: **every number comes from a tool call against a governed definition**. The data path should look like this:

1. Payment webhooks from Stripe, Paymob or Fawry land in provider-neutral Supabase tables.
2. MRR, churn, cohort retention, LTV, CAC-by-channel and cost-per-product are defined once as views in an `analytics` schema.
3. The bot queries those views through **crystaldba/postgres-mcp** (MIT, about 3.5k stars) running in `--access-mode=restricted`. That mode runs every query in a read-only transaction with a time limit, and parses SQL to reject COMMIT and ROLLBACK ([GitHub](https://github.com/crystaldba/postgres-mcp)).
4. It connects as a dedicated `analyst_ro` role with SELECT on those views only.

Supabase's own MCP server says it should "never" be connected to production data, which makes it better suited to schema and docs work ([Supabase](https://supabase.com/docs/guides/ai-tools/mcp)).

For product analytics, use **PostHog Cloud**. Its official MCP server provides HogQL `execute-sql`, funnels and insights, and has a `readonly=true` mode. The default connection is read-write, so read-only must be switched on deliberately ([PostHog MCP](https://posthog.com/docs/model-context-protocol)). For marketing-site traffic, Vercel's own analytics tools are already available on the connected Vercel MCP. Umami (MIT, about 40.6k stars) is the permissive option to self-host on Railway ([GitHub](https://github.com/umami-software/umami)).

Billing MCP servers are for spot-checks only. Stripe recommends restricted keys with per-resource Read access ([Stripe MCP](https://docs.stripe.com/mcp)). Paymob's official MCP server at `mcp.paymob.com` "can take real actions" ([Paymob](https://developers.paymob.com/paymob-docs/ai-solutions/model-context-protocol-mcp)). Fawry has no MCP server. Metabase's warning applies to all of them: billing MCPs are "great for live lookups — not for scheduled or audited revenue reporting" ([Metabase × Lago](https://www.metabase.com/integrations/lago)).

There is no mature open-source Baremetrics equivalent. Tidemill (MIT) has the right MRR logic, but it has one star, so use it as reference code to copy ([GitHub](https://github.com/ondraz/tidemill)).

Install the Anthropic **`data` plugin**'s skills: `sql-queries`, `statistical-analysis` and `data-validation`, plus the `/validate` pre-delivery QA step. Import only the `skills/` folders ([knowledge-work-plugins/data](https://github.com/anthropics/knowledge-work-plugins/tree/main/data)). Add marketingskills' `analytics`, `attribution`, `ab-testing` and `churn-prevention`. Then write a `saas-metrics-definitions.md` that fixes the team's own conventions: annual plans ÷12, how trials and discounts are treated, logo churn versus revenue churn, cohort by first paid invoice, and EGP/USD reporting. Ground it in Skok's "SaaS Metrics 2.0" and its LTV > 3×CAC rule of thumb ([ChartMogul on Skok](https://chartmogul.com/blog/david-skok-on-choosing-the-right-metrics-for-the-right-growth-stage/)).

## Hard caps belong to the platforms; Hermes only adds approval gates

The most important safety finding is a limit of Hermes. Its MCP controls are real but cannot cap ad spend. The available controls are:

- `tools.include`/`exclude` globs (include wins);
- `trust: untrusted`, which prompts for approval on every call;
- `spend_limit`, which prompts even on fully trusted servers, cannot be bypassed by YOLO mode, and refuses outright in unattended contexts such as cron ([Hermes MCP docs](https://hermes-agent.nousresearch.com/docs/user-guide/features/mcp)).

`spend_limit` meters declared *tool costs*. A daily budget is a parameter inside a tool call, not a tool cost, so Hermes cannot police a request to raise it from $20 to $2,000. **The cap has to live where the bot's token cannot reach it.**

The media bot needs those caps in place before it connects to anything:

1. A Meta account spending limit, set by a human admin, and campaign `spend_cap` values, which stop all delivery once reached ([Meta Ad Account reference](https://developers.facebook.com/documentation/ads-commerce/marketing-api/reference/ad-account)).
2. **Meta ads MCP rules** on each ad account. These can deny `create_campaign`, `edit_status` or everything, and can bound `edit_budget` by `absolute_max` and `percentage_change` ([Meta rules guide](https://developers.facebook.com/documentation/ads-commerce/ads-ai-connectors/ads-mcp-server/ads-mcp-server-rules-best-practices)).
3. Google's propose/confirm checksum on every mutation.
4. TikTok account budgets or a prepaid balance.

Inside Hermes, run media as two modes with separate credentials. The default mode is read-only: a Meta system user with only `ads_read`, and include-lists limited to `get_*`, `list_*` and `*insights*`. This is what runs on cron for daily pacing and anomaly reports. The write path is available on demand only, as a `trust: untrusted` server holding the `ads_management` token. Never give write tools to a cron job.

The cleanest long-term pattern is a thin custom MCP wrapper with two tools. `propose_change` writes a diff to the Kanban review queue and enforces a JSON policy: maximum daily budget, maximum percentage change, PAUSED-only creation. `apply_change` runs only when a human triggers it. No such repo exists; this would be about a day of custom work. It is an inference from the notes, not a tested product.

The same pattern applies to every bot:

| Bot | Autonomous (tier 0) | One-tap Telegram approval (tier 1) | Never via bot (tier 2) |
|---|---|---|---|
| PA | Create, route and chase Kanban tasks; summarise | Send external email or messages through Composio | Payments, account settings |
| Content | Draft copy, render visuals, create Postiz drafts | Schedule or publish posts | Delete posts; change connected accounts |
| Media | Read insights; pacing and anomaly reports | Pause an ad; budget change inside Meta rule limits | Raise caps, new campaigns without review, billing |
| Tech | Read logs, metrics, advisors; open GitHub issues | Vercel rollback/promote, Railway redeploy/restart | Env vars and secrets, prod migrations, PITR, DNS |
| Analyst | Read-only SQL on `analytics.*`, PostHog read | None needed | Any write to billing providers |

**Untrusted content** is the second threat, and the vendors themselves flag it.

- Vercel warns that prompt injection can exfiltrate deployment logs ([Vercel](https://vercel.com/docs/mcp/vercel-mcp)).
- Supabase warns that injected text in data such as support tickets can steer the agent, and that confirmations "are guardrails, not guarantees" ([Supabase](https://supabase.com/docs/guides/getting-started/mcp)).
- Skills themselves can carry exfiltration ([Anthropic](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills)).

Hermes's Skills Guard scans every hub install, and `--force` cannot override a "dangerous" verdict ([Hermes Skills docs](https://hermes-agent.nousresearch.com/docs/user-guide/features/skills?format=md)). Even so, fork packs into the owner's own tap and pin them rather than tracking upstream. Keep tools that read comments, DMs or competitor pages on bots that have no write tools.

The PA carries the most risk. It holds the Composio key, which reaches 1,000+ apps. Give it a narrow `tools.include` list, and give each specialist its own Composio include-list scoped to its own apps. Composio's documented Hermes config is a single `connect.composio.dev/mcp` URL with an `x-consumer-api-key` header ([Composio](https://composio.dev/toolkits/composio/framework/hermes-agent)). Without filters, every profile using that key could reach every connected app.

## Langfuse scores close the loop from Telegram approvals to skill rewrites

Langfuse is already in place and suits this job. The official Hermes plugin (`hermes plugins install langfuse`) creates one span per turn, one generation per LLM call and one observation per tool call. It also supports release and environment tags ([Langfuse Hermes integration](https://langfuse.com/integrations/other/hermes)). Set `environment` to the profile name and `release` to the git SHA of the company-pack skills repo. Every trace then records which bot and which skill version produced it.

In Langfuse, human annotations, LLM judges and programmatic checks are all stored as **scores** on traces ([Langfuse evaluation](https://langfuse.com/docs/scores/overview)). The loop:

1. **Capture approvals.** When the owner approves, edits or rejects a draft on a Telegram review card, write a `human_approval` score with the reason or the edit attached. No built-in Telegram-to-Langfuse bridge was found, so this needs a small hook.
2. **Add LLM judges.** Two to four per role: brand-voice adherence, grounding against company-context, claims safety, and "every number cites a view" for the analyst. Calibrate them against the owner's approvals in Score Analytics ([Annotation queues](https://langfuse.com/docs/evaluation/evaluation-methods/annotation-queues)).
3. **Build datasets.** Each week, add rejected and edited traces to a dataset per role, aiming for 20–50 items. Rerun experiments whenever a skill, SOUL.md or model changes. `langfuse/experiment-action` can fail CI when scores drop ([Langfuse concepts](https://langfuse.com/docs/evaluation/core-concepts)).

Langfuse itself cautions that thumbs-down feedback often reflects latency or tone rather than correctness. Read a sample before turning rejections into training data ([Langfuse](https://langfuse.com/resources/engineering/user-feedback-to-evaluation-datasets)).

Skill changes then go through one of three routes:

- the owner edits the skill by hand;
- Hermes authors a revision itself, gated by `write_approval`;
- monthly, **NousResearch/hermes-agent-self-evolution** (MIT) runs on the worst-performing skill.

The third option evolves SKILL.md files with DSPy and GEPA, using real sessions (`--eval-source sessiondb`). It caps skills at 15 KB, checks for semantic drift, and delivers every change as a PR for human review, at about $2–10 per run ([GitHub](https://github.com/NousResearch/hermes-agent-self-evolution)). Only Phase 1 is implemented, and no case studies on business (non-coding) skills were found. Treat it as an experiment.

**Model choice** should follow this data, not guesswork. Hermes sets the model per profile (`<profile> config set model.default ...`), per Kanban task, and separately for the curator through `auxiliary.curator` ([Profiles docs](https://raw.githubusercontent.com/NousResearch/hermes-agent/main/website/docs/user-guide/profiles.md); [Curator docs](https://hermes-agent.nousresearch.com/docs/user-guide/features/curator)).

Keep DeepSeek as the default for high-volume, low-risk work: tech log triage, analyst SQL drafting, research summaries and cron digests. Use a stronger frontier model in four places:

- the PA, whose planning and routing errors spread to every other bot;
- final customer-facing copy, especially Egyptian Arabic;
- media write proposals;
- the LLM judges, because a judge should be at least as strong as the model it grades.

Pinning the model per Kanban task lets a cheap bot escalate only its hard tasks. No benchmark comparing DeepSeek with Claude- or GPT-class models on Hermes tool-calling or Arabic copy was found. Decide upgrades by running the same Langfuse dataset on both models and switching only where approval rates differ materially.

## Install in five waves, cheapest safeguards first

The order below puts guardrails and shared knowledge ahead of capability. Each later wave assumes the previous one is live. Star counts are snapshots from early December 2026.

| Wave | Bot | Item | URL | License | Maturity | How it plugs into Hermes |
|---|---|---|---|---|---|---|
| 0 | All | Langfuse plugin | [langfuse.com/integrations/other/hermes](https://langfuse.com/integrations/other/hermes) | Plugin (Langfuse MIT core) | Official | `hermes plugins install langfuse`; tag env=profile, release=skills SHA |
| 0 | All | Company pack (in-house) | own git repo | Private | — | `skills.external_dirs` or tap; `hermes curator lock` |
| 0 | All | Per-profile Composio `tools.include` | [composio.dev Hermes guide](https://composio.dev/toolkits/composio/framework/hermes-agent) | Commercial | Production | `mcp_servers.composio` with allowlists |
| 1 | Analyst | crystaldba/postgres-mcp | [github.com/crystaldba/postgres-mcp](https://github.com/crystaldba/postgres-mcp) | MIT | ~3.5k stars | stdio, `--access-mode=restricted`, role `analyst_ro` |
| 1 | Analyst | knowledge-work-plugins `data` | [github.com/anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins) | Apache-2.0 | ~37.6k stars | Import `skills/` only; recreate connectors as MCP |
| 1 | Analyst | PostHog MCP | [posthog.com/docs/model-context-protocol](https://posthog.com/docs/model-context-protocol) | MIT (outside `ee/`) | Official | HTTP with `readonly=true` |
| 1 | Tech | Supabase MCP | [github.com/supabase/mcp](https://github.com/supabase/mcp) | Apache-2.0 | ~3.0k stars, official | `read_only=true&project_ref=…&features=database,debugging,docs` |
| 1 | Tech | GitHub MCP | [github.com/github/github-mcp-server](https://github.com/github/github-mcp-server) | MIT | ~35k stars, official | `--read-only` plus security toolsets |
| 1 | Tech | Vercel and Railway MCP | [vercel.com/docs/mcp](https://vercel.com/docs/mcp/vercel-mcp); [docs.railway.com](https://docs.railway.com/reference/mcp-server) | Hosted | Official | Read include-list; rollback/redeploy in a `trust: untrusted` entry |
| 1 | Tech | obra/superpowers | [github.com/obra/superpowers](https://github.com/obra/superpowers) | MIT | ~333k stars | `hermes plugins install obra/superpowers --enable` |
| 2 | Content | coreyhaines31/marketingskills | [github.com/coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | MIT | ~64k stars | Fork to tap; install `social`, `copywriting`, `content-strategy`, `product-marketing` (plus `ads` for media, `analytics` for analyst) |
| 2 | Content | social-media-skills/skills | [github.com/social-media-skills/skills](https://github.com/social-media-skills/skills) | MIT | ~490 stars, young | Copy a subset into `~/.hermes/skills/`; audit |
| 2 | Content | Postiz | [github.com/gitroomhq/postiz-app](https://github.com/gitroomhq/postiz-app) | AGPL-3.0 | ~43k stars | Railway service via `railway.toml`; its MCP in content's `mcp_servers` |
| 2 | Content | vercel/satori render route | [github.com/vercel/satori](https://github.com/vercel/satori) | MPL-2.0 | ~14k stars | Custom Vercel endpoint the bot calls; Arabic fonts bundled |
| 3 | Media | Meta Ads MCP rules + spend caps | [Meta rules guide](https://developers.facebook.com/documentation/ads-commerce/ads-ai-connectors/ads-mcp-server/ads-mcp-server-rules-best-practices) | Platform | Beta | Set by a human admin before connecting |
| 3 | Media | googleads/google-ads-mcp | [github.com/googleads/google-ads-mcp](https://github.com/googleads/google-ads-mcp) | Apache-2.0 | ~1.3k stars, official | Mutations disabled in `tools_config.yaml` at first |
| 3 | Media | Meta and TikTok official MCP | [TikTok help](https://ads.tiktok.com/resources/help/article/about-tiktok-for-business-mcp-server?lang=en) | Hosted | Official, 2026 | Read include-list; write server `trust: untrusted`, on demand only |
| 3 | Media | Composio Adyntel | [composio.dev/toolkits/adyntel](https://composio.dev/toolkits/adyntel.md) | Commercial | 3 tools | Competitor ads by domain |
| 4 | Tech | GlitchTip + Gatus/Uptime Kuma | [Railway GlitchTip template](https://railway.com/deploy/glitchtip-railway) | MIT / Apache-2.0 | Mature | Railway services; Uptime Kuma community MCP |
| 4 | Tech/PA | avivsinai/langfuse-mcp | [github.com/avivsinai/langfuse-mcp](https://github.com/avivsinai/langfuse-mcp) | Unverified | Community | `--tools traces,scores` so bots can read their own quality |
| 4 | Analyst | Stripe / Paymob MCP (read keys) | [docs.stripe.com/mcp](https://docs.stripe.com/mcp); [Paymob](https://developers.paymob.com/paymob-docs/ai-solutions/model-context-protocol-mcp) | MIT toolkit / hosted | Official | Restricted read keys; spot-check only |
| 5 | All | hermes-agent-self-evolution | [github.com/NousResearch/hermes-agent-self-evolution](https://github.com/NousResearch/hermes-agent-self-evolution) | MIT | Phase 1 only | Monthly `evolve_skill` runs; merge via PR |

The PA appears mostly in wave 0. Its leverage comes from Kanban routing, a narrow Composio allowlist and the strongest model, not from installed skills. The anthropics/knowledge-work-plugins `productivity` plugin is a reasonable optional addition for it ([README](https://raw.githubusercontent.com/anthropics/knowledge-work-plugins/HEAD/README.md)).

Content and media come after analyst and tech for a reason. Both publish or spend externally, and both depend on Meta, TikTok, LinkedIn and X app reviews that can take weeks. Wave 1 gives the analyst the measurement baseline that later shows whether content and media are working.

Several facts are still unverified and should be confirmed before the relevant wave:

- the licence files for knowledge-work-plugins and the various SRE packs;
- the official endpoint URL for Meta's Ads MCP;
- whether Paymob's MCP has a read-only mode;
- which posting actions Composio's social toolkits support;
- Remotion's company-licence thresholds;
- whether `ar-EG` Edge or Azure voices are available.

## Conclusion

Ready-made knowledge is plentiful. The scarce part is a small layer of company-specific truth: product facts, an Egyptian-Arabic voice policy, metric definitions and local benchmarks. No hub supplies it, and every installed pack depends on it. That layer should be the owner's first engineering asset, versioned in git, locked against agent edits, and measured through Langfuse release tags. The 50+ skill packs are interchangeable inputs. The company pack and the Telegram approval data are what accumulate value over time.

The safety conclusion runs against intuition. Hermes's own controls (allowlists, untrusted trust levels, spend limits) are approval mechanisms, not limits on what an approved call can do. Real ceilings exist only where the platforms provide them: Meta MCP rules and spend caps, Google's propose/confirm, Supabase's read-only role, Postgres read-only transactions. The design principle for this team is therefore to give each bot credentials whose worst case the owner can tolerate, then let the PA and Kanban decide how much of that worst case a human must see first.
