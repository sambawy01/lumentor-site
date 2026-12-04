# Analyst Bot: open-source knowledge and tooling for SaaS metrics and product/web analytics (Hermes Agent)

Research date: 2026-12-04. Star counts and last-push dates came from the ungh.cc GitHub mirror (https://ungh.cc/repos/OWNER/REPO), because direct GitHub API access was blocked in this session. Licenses came from each repo's LICENSE file on raw.githubusercontent.com (https://raw.githubusercontent.com/OWNER/REPO/HEAD/LICENSE). "Pushed" is the last commit date in the format YYYY-MM.

## How each item plugs into Hermes Agent (applies to every section)

### Takeaway
Hermes Agent works with three integration types: MCP servers (stdio or HTTP) declared in `~/.hermes/config.yaml` with per-server tool allowlists, Agent Skills that follow the agentskills.io standard, and curated memory and context files. Everything below maps onto one of these.

### Cited Findings
- NousResearch/hermes-agent: MIT license, about 268k stars, pushed 2026-12. The README says it is "Compatible with the agentskills.io open standard", has `skills/` and `optional-skills/` directories, creates skills on its own after complex tasks, and keeps agent-curated memory with FTS5 session recall. Imports from OpenClaw land in `~/.hermes/skills/openclaw-imports/` and bring over `MEMORY.md`, `USER.md` and `SOUL.md`. Sources: [hermes-agent README](https://github.com/NousResearch/hermes-agent) and [ungh](https://ungh.cc/repos/NousResearch/hermes-agent).
- MCP config lives under `mcp_servers:` in `~/.hermes/config.yaml`:
  - Stdio servers use `command`, `args`, `env` and `cwd`. HTTP servers use `url`, `headers` and `client_cert`.
  - Also supported: `timeout`, `connect_timeout` and `enabled: false`.
  - `${VAR}` placeholders are filled from `~/.hermes/.env`.
  - Tool filtering: `tools: {include: [...], exclude: [...]}` with glob patterns (include wins), plus `prompts: false` and `resources: false`.
  - CLI: `hermes mcp add <name> --url <url>` or `hermes mcp add <name> --command npx --args ...`.

  Source: [Hermes MCP docs](https://hermes-agent.nousresearch.com/docs/user-guide/features/mcp).

### Inferences
- The `tools.include` allowlist is the main guardrail for an analyst bot. Allow only read and query tools (for example PostHog `execute-sql` and `read-data-schema`, Postgres `execute_sql`), even when the server also offers write tools.
- SKILL.md-format skills (Anthropic knowledge-work-plugins, coreyhaines31/marketingskills) should drop into Hermes's skills directory because both follow the Agent Skills format. I did not test this in Hermes.

### Gaps
- I did not verify the exact skills directory path for user-added skills (most likely `~/.hermes/skills/`) or how Hermes handles Claude-plugin-specific frontmatter or `.mcp.json` files inside plugin folders.

---

## Q1. Product and web analytics (open source with APIs or MCP): which suit a small SaaS and self-host on Railway?

### Takeaway
PostHog is the only one with a first-party, feature-rich MCP server: HogQL SQL, insights, funnels and a read-only mode. Use it hosted (PostHog Cloud) rather than self-hosted. For lightweight, privacy-first web traffic, Umami (MIT) is the most permissive and Railway-friendly option, and Plausible (AGPL) has a good MIT MCP server maintained by Sentry. OpenPanel and Rybbit are AGPL, have one-click Railway templates, and I found no MCP server for either.

### Cited Findings

**Inventory**

| Tool | Repo | License | Stars | Pushed | Agent interface |
|---|---|---|---|---|---|
| PostHog | [PostHog/posthog](https://github.com/PostHog/posthog) | MIT outside `ee/` (ee has its own license) | 41.4k | 2026-12 | Official MCP (hosted); HogQL SQL API |
| Umami | [umami-software/umami](https://github.com/umami-software/umami) | MIT | 40.6k | 2026-12 | REST API; community MCP servers |
| Plausible CE | [plausible/analytics](https://github.com/plausible/analytics) | AGPL-3.0 (flag) | 30.0k | 2026-12 | Stats API; MCP by getsentry |
| Matomo | [matomo-org/matomo](https://github.com/matomo-org/matomo) | GPL-3.0 | 22.1k | 2026-12 | Heavier PHP/MySQL stack; no MCP researched |
| Rybbit | [rybbit-io/rybbit](https://github.com/rybbit-io/rybbit) | AGPL-3.0 (flag) | 13.4k | 2026-12 | No MCP found |
| OpenPanel | [Openpanel-dev/openpanel](https://github.com/Openpanel-dev/openpanel) | AGPL-3.0 (flag) | 7.3k | 2026-12 | No MCP found |

Sources: the ungh and LICENSE URLs above.

**PostHog MCP**
- Docs: [PostHog MCP docs](https://posthog.com/docs/model-context-protocol) and [tools reference](https://posthog.com/docs/model-context-protocol/tools).
- The MCP server code now lives in the monorepo at `services/mcp` ([README](https://raw.githubusercontent.com/PostHog/posthog/master/services/mcp/README.md)). The standalone [PostHog/mcp](https://github.com/PostHog/mcp) repo has 152 stars and its last push was 2026-01, so treat it as superseded.
- Tools include `execute-sql` (HogQL with joins, CTEs and window functions), `read-data-schema` (events and properties), insight tools, and query tools such as trends and funnels. There is also a [data-warehouse SQL over MCP guide](https://posthog.com/docs/data-warehouse/run-sql-mcp).
- Read-only mode: add `?readonly=true` to the URL or send the `x-posthog-read-only: true` header. This hides every create, update and delete tool. The default connection is read-write, so read-only must be turned on deliberately. Tools can be narrowed by feature category or by exact name. These read-only and filtering details came from search snippets, including a third-party blog, so confirm exact parameter names in the [PostHog MCP FAQ](https://posthog.com/docs/model-context-protocol/faq).

**Plausible MCP**
- [getsentry/plausible-mcp](https://github.com/getsentry/plausible-mcp): MIT, 52 stars, pushed 2026-11.
- Queries traffic and conversions and compares periods.
- A hosted instance is available (each user sends their own Bearer API key), or it can be self-hosted on Cloudflare Workers. `PLAUSIBLE_BASE_URL` can point at a self-hosted Plausible.
- Source: [mcpservers listing / search](https://mcpservers.org/servers/Macawls/umami-mcp-server) and ungh.

**Umami MCP**
- [Macawls/umami-mcp-server](https://mcpservers.org/servers/Macawls/umami-mcp-server): Go, 35 stars, pushed 2026-08.
  - Tools: website list, summary stats, pageview time series, metric breakdowns by URL, referrer and browser, and realtime active visitors.
  - Works with Umami Cloud and self-hosted Umami, and can also run over HTTP.
- [alurith/umami-mcp-server](https://mcpservers.org/servers/alurith/umami-mcp-server): Python via `uvx`, read-only, supports Umami 3.x. It has 0 stars, so it is immature.
- Neither is official.

**Railway templates**
- OpenPanel ([template](https://railway.com/deploy/openpanel-3)): ClickHouse, Redis and Postgres (multi-service, roughly seven services). It is AGPL, and its pitch is "no event caps, seat limits or feature gates".
- Rybbit ([template](https://railway.com/deploy/rybbit-analytics)): Fastify backend, Next.js client, ClickHouse, Railway Postgres and a Caddy proxy.

**Vercel Web Analytics**
- The Vercel MCP already connected in this environment exposes `aggregate_pageviews`, `count_pageviews`, `aggregate_events` and `count_events` tools. This is an observation from this session's tool list, not a documented source, and the product is not open source. It is a zero-setup traffic source for a site already on Vercel.

### Inferences
- **Best fit for a small SaaS on Supabase, Vercel and Railway:** PostHog Cloud (free tier, official MCP, funnels, cohorts, retention and HogQL), with Umami self-hosted on Railway (Postgres-backed, MIT) as an option for simple marketing-site traffic. PostHog self-hosting is heavy (ClickHouse, Kafka and more). In my understanding (not re-verified here), PostHog positions its self-hosted "hobby" deploy as small-scale only, so it is not a good Railway target.
- **License risk:** AGPL tools (Plausible, OpenPanel, Rybbit) are fine to self-host unmodified for internal use. AGPL obligations apply if you modify them and offer them over a network.
- **Without an MCP server:** OpenPanel and Rybbit would need a thin custom MCP or HTTP tool wrapper around their REST APIs.

### Gaps
- No official MCP server was found for Umami, Matomo, OpenPanel or Rybbit, and the Rybbit and OpenPanel searches found none at all.
- I did not verify PostHog's current free-tier quotas or self-host limits in 2026.
- I did not check whether Umami's built-in API key support covers the self-hosted edition (the alurith server uses username and password for self-hosted).

---

## Q2. SaaS revenue metrics (MRR, churn, LTV): OSS tools, billing engines, Stripe MCP, and Paymob/Fawry

### Takeaway
No mature open-source Baremetrics or ChartMogul equivalent exists. The OSS options are young projects (Tidemill) or "compute it yourself in SQL/BI" approaches. The realistic stack has three layers:
1. Payment-provider webhooks land events in Supabase tables (subscriptions, invoices, payments).
2. Verified MRR, churn and LTV SQL views or functions are defined there, optionally exposed through a semantic layer.
3. The provider's MCP server is used only for live lookups.

Stripe and Paymob both have official MCP servers. Fawry has REST APIs but no official MCP server was found.

### Cited Findings

**Stripe MCP**
- Hosted at `mcp.stripe.com`. It uses OAuth, or a restricted API key as a Bearer token. Stripe strongly recommends restricted keys, and the tools that appear depend on the key's permissions.
- Agent keys are created via "Create restricted key", setting each resource to None, Read or Write.
- Stripe's docs give conflicting deadlines for when full-access secret keys and non-agent restricted keys stop working on Stripe MCP: 2027-01-11 in one version, 2026-11-30 in another. Check the live docs.
- Source: [Stripe MCP docs](https://docs.stripe.com/mcp).
- Toolkit repo: [stripe/ai](https://github.com/stripe/ai) (formerly stripe/agent-toolkit): MIT, 2.1k stars, pushed 2026-12.
- Stripe also has a doc on [analyzing Stripe data with AI](https://docs.stripe.com/data/analyze-with-ai.md). I found it but did not read it in detail.

**Paymob**
- Official hosted MCP server at `https://mcp.paymob.com/mcp`. It requires a Paymob Dashboard account, can "take real actions" on the account, and has setup steps for Claude Code, Codex and VS Code. Source: [Paymob MCP docs](https://developers.paymob.com/paymob-docs/ai-solutions/model-context-protocol-mcp).
- Community option: "Egypt Payments MCP" (wishpool) creates EGP hosted-checkout links from a Paymob key. Source: [mcp.so](https://mcp.so/servers/egypt-payments-mcp).

**Fawry and Fawaterak**
- Fawry has server APIs for payment requests, card and wallet charges, refunds and orders, but I found no Fawry MCP server. Source: [apis.io Fawry](https://apis.io/providers/fawry/).
- A third-party `@theyahia/fawaterak-mcp` npm package wraps Fawaterak, an aggregator that covers Fawry, cards, wallets and Meeza. Source: [pkgstats](https://www.pkgstats.com/pkg:@theyahia/fawaterak-mcp).

**Lago (open-source billing)**
- [getlago/lago](https://github.com/getlago/lago): AGPL-3.0 (flag), 11.0k stars, pushed 2026-12.
- Its MCP server ([getlago/lago-agent-toolkit](https://github.com/getlago/lago-agent-toolkit)) is MIT, written in Rust, has 14 stars and was pushed 2026-11.
  - It inherits the permissions of its Lago API key.
  - It is mostly read, with one write action (retrying a failed payment).
  - Natural-language MRR questions are answered by Lago's analytics agent service, configured via `LAGO_AGENT_API_URL`.
  - Sources: [Lago MCP docs](https://docs.getlago.com/guide/ai-agents/mcp-server) and [Lago blog](https://getlago.com/blog/connect-claude-mcp-billing-data).
- Lago's REST API has `GET /analytics/mrr`. Source: [glama connector listing](https://glama.ai/mcp/connectors/io.usefulapi/lago).
- Metabase's Lago guide warns that the MCP is "great for live lookups — not for scheduled or audited revenue reporting." Source: [Metabase × Lago](https://www.metabase.com/integrations/lago).

**Other billing engines**
- Kill Bill: [killbill/killbill](https://github.com/killbill/killbill), Apache-2.0, 5.9k stars, pushed 2026-12. A mature Java billing engine, heavy for a small team. Source: ungh/LICENSE.
- OpenMeter (usage metering): [openmeterio/openmeter](https://github.com/openmeterio/openmeter), Apache-2.0, 2.5k stars. Source: ungh/LICENSE.
- Flexprice (usage billing): [flexprice/flexprice](https://github.com/flexprice/flexprice), AGPL-3.0 (flag), 6.9k stars. Source: ungh/LICENSE.

**Open-source MRR analytics**
- Tidemill ([ondraz/tidemill](https://github.com/ondraz/tidemill)):
  - MIT, 1 star, pushed 2026-11, early stage.
  - Computes MRR, churn, retention, LTV and trials with breakdowns by plan, country and currency.
  - Storage is Postgres. It ingests Stripe webhooks through Kafka (Redpanda in dev) and can read Lago or Kill Bill databases directly.
  - Interfaces: FastAPI REST, a CLI and notebooks. A `.mcp.json` is present but no MCP server is described.
  - Source: [Tidemill README](https://github.com/ondraz/tidemill).
- Other options found (ChurnLens, a Stripe metrics-dashboard project licensed AGPL, MetricMint) are small or marketing-heavy. StripeFlow is paid, not OSS. Source: [search results](https://www.positioniseverything.net/tools/churnlens/).
- A Railway template "Metabase SaaS Metrics" exists with MRR, ARR, active subscriptions and net new MRR KPI cards. Source: [Railway](https://railway.com/deploy/metabase-saas-metrics).
- Lago's wiki has a worked MRR SQL example: [Stripe Data vs Open-Source Alternatives: an MRR example](https://github.com/getlago/lago/wiki/Stripe-Data-vs-Open%E2%80%90Source-Alternatives:-a-MRR-example).

### Inferences
- With the payment provider still undecided, the analyst bot should not depend on any provider's analytics. Normalize all providers (Stripe, Paddle, Paymob, Fawry) into provider-agnostic Supabase tables, for example `subscriptions`, `subscription_events`, `invoices`, `payments` and `fx_rates`, with EGP/USD conversion handled explicitly. Then compute MRR movements (new, expansion, contraction, churn, reactivation) in SQL.
- Tidemill's MRR and churn logic (MIT) is a useful reference implementation to copy into SQL or Python, but it is too immature to depend on.
- Only allowlist read tools from the Paymob and Stripe MCP servers in Hermes. Both can move money or take real actions.

### Gaps
- Paddle: I did not research its MCP or API in this pass.
- I did not verify whether Paymob's MCP exposes read-only reporting tools (transactions and subscription lists) or a read-only mode.
- I found no open-source, widely adopted Baremetrics clone.

---

## Q3. BI and semantic layers an agent can query safely (and text-to-SQL MCP servers)

### Takeaway
For a small team on Supabase Postgres, the most practical safe-querying pattern has two parts:
- A read-only Postgres MCP (crystaldba postgres-mcp in `--access-mode=restricted`, or Supabase MCP with `read_only=true&project_ref=...`) connected as a dedicated read-only role limited to curated analytics views.
- Optionally, a semantic layer (Cube Core with Apache/MIT licensing, or dbt MetricFlow under Apache-2.0) so that metrics are defined once.

Metabase is the strongest human-facing BI tool but is AGPL. Evidence (MIT) and Lightdash (MIT core) are permissive "BI as code" options.

### Cited Findings

**Inventory**

| Tool | Repo | License | Stars | Pushed |
|---|---|---|---|---|
| Metabase | [metabase/metabase](https://github.com/metabase/metabase) | AGPL, or commercial for enterprise code (flag) | 50.8k | 2026-12 |
| Cube | [cube-js/cube](https://github.com/cube-js/cube) | Apache-2.0 / MIT dual | 21.3k | 2026-12 |
| dbt MetricFlow | [dbt-labs/metricflow](https://github.com/dbt-labs/metricflow) | Apache-2.0 | 1.9k | 2026-11 |
| dbt MCP | [dbt-labs/dbt-mcp](https://github.com/dbt-labs/dbt-mcp) | Apache-2.0 | 626 | 2026-12 |
| Evidence | [evidence-dev/evidence](https://github.com/evidence-dev/evidence) | MIT | 7.2k | 2026-12 |
| Lightdash | [lightdash/lightdash](https://github.com/lightdash/lightdash) | MIT outside `packages/backend/src/ee` | 6.3k | 2026-12 |
| Wren AI | [Canner/WrenAI](https://github.com/Canner/WrenAI) | Apache-2.0 core/sdk/skills, CC-BY-4.0 docs; future AGPL modules announced | 18.5k | 2026-12 |
| Vanna | [vanna-ai/vanna](https://github.com/vanna-ai/vanna) | MIT | 23.8k | 2026-02 (slower activity) |
| Supabase MCP | [supabase/mcp](https://github.com/supabase/mcp) (moved from supabase-community) | Apache-2.0 | 3.0k | 2026-12 |
| Postgres MCP Pro | [crystaldba/postgres-mcp](https://github.com/crystaldba/postgres-mcp) | MIT | 3.5k | 2026-11 |
| Google MCP Toolbox for Databases | [googleapis/mcp-toolbox](https://github.com/googleapis/mcp-toolbox) | Apache-2.0 | 17.0k | 2026-12 |

Sources: ungh and LICENSE files.

**Wren AI**
- The Wren Engine repo ([Canner/wren-engine](https://github.com/Canner/wren-engine)) states it "has been merged into Canner/WrenAI under the core/ directory".
- WrenAI's LICENSE says it "may, in the future, introduce modules licensed under ... AGPL-3.0-only".
- Source: [WrenAI LICENSE](https://raw.githubusercontent.com/Canner/WrenAI/HEAD/LICENSE).

**Cube**
- The same metric definitions are served over SQL, REST, GraphQL, MDX/DAX and an MCP server.
- An official MCP launched in the 2026-01-30 changelog. It has 30 tools, including data-model editing, on Premium and Enterprise plans, which means Cube Cloud, not Core.
- Community MCP servers ([mcp-cube-server on PyPI](https://pypi.org/project/mcp-cube-server/), mob999/cube_mcp) target a self-hosted Cube REST API at `localhost:4000`.
- The official [cubedevinc/cube-mcp-server](https://github.com/cubedevinc/cube-mcp-server) has 13 stars and is a chat bridge to Cube's AI agent; it needs an API key, tenant and agent ID.
- Sources: [Cube MCP docs](https://docs.cube.dev/docs/integrations/mcp-server), [Cube changelog](https://cube.dev/changelog/2026-01-30-changelog-launch) and [Cube analytics MCP article](https://cube.dev/articles/analytics-mcp-server).

**Supabase MCP**
- `read_only=true` runs queries as a read-only Postgres user and disables mutating tools such as `apply_migration` and `deploy_edge_function`. Supabase recommends it on by default.
- `project_ref` scopes the server to one project.
- `features=` limits tool groups, for example database and docs.
- Supabase says the MCP is meant for development and testing and should "never" be connected to production data. If it must be, use read-only, scoping and restricted features.
- Sources: [Supabase MCP docs](https://supabase.com/docs/guides/ai-tools/mcp) and [README](https://raw.githubusercontent.com/supabase/mcp/main/README.md).

**Postgres MCP Pro (crystaldba)**
- `--access-mode=restricted` runs SQL inside read-only transactions with an execution-time limit.
- It parses SQL with pglast and rejects COMMIT and ROLLBACK, so an agent cannot escape the read-only transaction.
- The authors warn that unsafe procedural languages could bypass this.
- Tools: `list_schemas`, `list_objects`, `get_object_details`, `execute_sql`, `explain_query`, `get_top_queries` and health/index analysis.
- Install with Docker, pipx or `uvx postgres-mcp`. It takes `DATABASE_URI` and supports Postgres 15+.
- Source: [postgres-mcp README](https://github.com/crystaldba/postgres-mcp).

### Inferences
- **Defense in depth for Supabase:** Create a Postgres role such as `analyst_ro` with `SELECT` only on an `analytics` schema of curated views, and set `default_transaction_read_only=on` and a `statement_timeout`. Connect postgres-mcp (restricted) using that role, preferably through a read replica or the session pooler.
- **Supabase MCP:** Its own production warning makes it better suited to schema and docs work than to the bot's production metric queries.
- **Semantic layer:** At small scale, a set of Postgres views or SQL functions (`metrics.mrr(month)`, `metrics.churn(month)`) gives most of the semantic-layer benefit without a new service.
  - Cube Core on Railway is the next step if multiple consumers need the same metrics. It runs as a Node service and can use the Supabase connection string.
  - dbt with MetricFlow needs dbt Cloud for the hosted Semantic Layer API. That is my understanding and was not re-verified here, so self-hosted MetricFlow is mostly CLI-based.

### Gaps
- I did not verify whether Metabase ships an official MCP server in 2026 (a repo guess was not found via ungh), or the status of a Lightdash MCP.
- I did not verify which dbt-mcp tools work without dbt Cloud.

---

## Q4. Knowledge sources: canonical SaaS metric definitions, agent skills for analytics, forecasting

### Takeaway
For knowledge files, load:
- Skok's "SaaS Metrics 2.0" (LTV, CAC, churn, MRR; LTV > 3×CAC).
- The a16z metric primers.
- ChartMogul's and Baremetrics' metric glossaries.

For skills, Anthropic's `knowledge-work-plugins/data` (Apache-2.0) and coreyhaines31/marketingskills (MIT, about 64k stars) give ready-made SKILL.md workflows. Forecasting can use Prophet or Nixtla statsforecast as Python tools.

### Cited Findings

**Metric definitions**
- David Skok, "SaaS Metrics 2.0" (forEntrepreneurs.com) is the canonical essay on LTV, CAC, churn and MRR/ARR. ChartMogul calls it "the go-to reference for entrepreneurs and VCs alike". Source: [ChartMogul blog](https://chartmogul.com/blog/david-skok-on-choosing-the-right-metrics-for-the-right-growth-stage/).
- Rule of thumb: LTV > 3× CAC, with CAC = adjusted sales & marketing spend / number of new customers. Source: [Fool discussion summarizing Skok](https://discussion.fool.com/t/understanding-saas/49232) and a [spreadsheet derived from the essay](https://docs.google.com/spreadsheets/d/1MVI8toAkrlmpVEFX2___L8f7R2OLcmFOe43h4F47mLU/edit). These are secondary sources; read the original at forentrepreneurs.com.
- a16z's 2014 "Understanding SaaS: a valuation primer" cites Skok. Source: [a16z](https://a16z.com/2014/05/13/understanding-saas-valuation-primer/). The a16z "16 Startup Metrics" piece is a known primer, but I did not retrieve it in this pass.

**Anthropic knowledge-work-plugins**
- [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins): Apache-2.0, 37.6k stars, pushed 2026-12.
- The `data` plugin's skills are `sql-queries`, `data-exploration`, `data-visualization`, `statistical-analysis`, `data-validation` and `interactive-dashboard-builder`.
- Its commands are `/analyze`, `/explore-data`, `/write-query`, `/create-viz`, `/build-dashboard` and `/validate`. `/validate` covers QA of methodology, accuracy and bias before sharing.
- Connectors are placeholders in `.mcp.json` and `CONNECTORS.md`.
- Source: [data plugin](https://github.com/anthropics/knowledge-work-plugins/tree/main/data).

**coreyhaines31/marketingskills**
- [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills): MIT, 64.3k stars, pushed 2026-12.
- Relevant skills: `analytics` (set up or audit analytics, check that a metric is calculated correctly; this appears to be the current name of what was "analytics-tracking"), `conversion-tracking`, `attribution`, `ab-testing`, `churn-prevention`, `pricing` and `paywalls`. There is no forecasting skill.
- Install: `npx skills add coreyhaines31/marketingskills --skill analytics attribution ab-testing churn-prevention pricing ...`
- Source: [marketingskills README](https://github.com/coreyhaines31/marketingskills).

**Supabase agent skills**
- Supabase recommends its own agent skills with `npx skills add supabase/agent-skills`. Source: Supabase MCP server instructions; see also [Supabase AI skills docs](https://supabase.com/docs/guides/getting-started/ai-skills.md).

**Forecasting libraries**
- [facebook/prophet](https://github.com/facebook/prophet) (now meta/prophet): 20.5k stars, pushed 2026-11.
- [Nixtla/statsforecast](https://github.com/Nixtla/statsforecast): 5.0k stars, pushed 2026-11.
- Source: ungh. Licenses were not re-fetched this pass; both are generally known as MIT/Apache-family, so verify.

### Inferences
- **Knowledge file:** Build a `saas-metrics-definitions.md` with exact formulas and the team's conventions:
  - MRR normalization of annual plans (÷12).
  - Whether trials, discounts and taxes count.
  - Logo vs revenue churn, gross vs net revenue retention, cohort definition (month of first paid invoice).
  - EGP vs USD reporting currency.

  Use Skok, a16z and ChartMogul as references, and give the bot this file rather than relying on its own recall of definitions.
- **Skills:** Install the Anthropic `data` skills (`sql-queries`, `data-validation`, `statistical-analysis`) and marketingskills `analytics`, `attribution` and `ab-testing` as Hermes skills.

### Gaps
- I did not fetch ChartMogul's or Baremetrics' glossary pages, Skok's original essay text, or a16z "16 Startup Metrics", so exact definitions are not quoted here.
- I found no dedicated open-source "SaaS forecasting" agent skill.

---

## Q5. Patterns to avoid hallucinated numbers

### Takeaway
Numbers should only ever come from tool calls against governed definitions. In practice:
1. Read-only DB roles and read-only MCP modes.
2. Curated views, SQL functions or a semantic layer, so the bot calls `mrr(month)` instead of writing ad-hoc SQL over raw tables.
3. Tool allowlists in Hermes.
4. A validation step (Anthropic `/validate`) that reconciles against a second source, for example the provider dashboard, before reporting.

### Cited Findings
- Cube markets its AI Context Layer as making answers "traceable to named definitions and their sources". Source: [Cube AI Context Layer](https://cube.dev/product/ai-context-layer).
- Lago routes MRR questions to a dedicated analytics service instead of letting the LLM aggregate raw data. Source: [Lago MCP docs](https://docs.getlago.com/guide/ai-agents/mcp-server).
- Metabase cautions that billing MCPs suit live lookups, not audited revenue reporting. Source: [Metabase × Lago](https://www.metabase.com/integrations/lago).
- Available read-only enforcement:
  - Supabase MCP: `read_only` runs as a read-only PG user. Source: [Supabase](https://supabase.com/docs/guides/ai-tools/mcp).
  - postgres-mcp restricted mode: read-only transactions plus a timeout plus COMMIT/ROLLBACK parsing. Source: [crystaldba](https://github.com/crystaldba/postgres-mcp).
  - PostHog MCP: `readonly=true`. Source: [PostHog FAQ](https://posthog.com/docs/model-context-protocol/faq).
  - Stripe: restricted or agent keys scope the tools exposed. Source: [Stripe MCP](https://docs.stripe.com/mcp).
- Hermes `tools.include` allowlists exist per MCP server. Source: [Hermes MCP docs](https://hermes-agent.nousresearch.com/docs/user-guide/features/mcp).
- Anthropic data plugin: `data-validation` skill and `/validate` command for pre-delivery QA. Source: [knowledge-work-plugins/data](https://github.com/anthropics/knowledge-work-plugins/tree/main/data).

### Inferences
- **Recommended Hermes analyst-bot config:**
  - **postgres-mcp (restricted)** as role `analyst_ro`, with `tools.include: [execute_sql, list_objects, get_object_details]`, reading the `analytics.*` views: `mrr_monthly`, `mrr_movements`, `cohort_retention`, `ltv`, `cac_by_channel` and `cost_per_product`.
  - **PostHog MCP** (`readonly=true`, insights and sql features) for funnels, traffic sources and retention.
  - **Stripe or Paymob MCP** with read-only restricted keys for spot-checks.
  - **Knowledge file** with metric definitions.
  - **Skills:** Anthropic data plus marketingskills analytics.
- **Reporting rules for the bot:**
  - Always cite the query or view and its timestamp for every number.
  - Never compute MRR in free text.
  - Reconcile totals against the payment provider's payout and balance data monthly.
- **Unit economics and cost per product:** Store infrastructure and vendor costs (Railway, Vercel and Supabase invoices, LLM API spend) in an `analytics.costs` table tagged by product. Usage could come from the Vercel and Railway MCPs connected in this environment. Then gross margin and cost per product become SQL views like any other metric. No dedicated open-source tool for this was found.

### Gaps
- I found no published benchmark comparing hallucination rates for semantic-layer vs raw text-to-SQL agents in this pass.
- I did not find an off-the-shelf open-source "FinOps per product" tool suited to a Railway, Vercel and Supabase stack.
