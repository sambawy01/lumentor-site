# Tech Ops Bot: MCP servers, open-source tools, skills and knowledge for keeping small SaaS reliable (Hermes Agent; Railway, Vercel, Supabase, GitHub, Langfuse)

Research date: 2026-12-04. Method note: the GitHub REST API (gh and curl) was blocked in this research session, so star counts come from fetching the GitHub repository pages (snapshot as of fetch) or from secondary sources where flagged. A few tool names are also confirmed by the live MCP tool catalogs connected to this research session (Railway, Vercel, Supabase), labeled "observed in session tool list".

## How these plug into Hermes Agent (integration baseline)

### Takeaway
Hermes Agent (MIT, ~268k stars) loads MCP servers from `~/.hermes/config.yaml` under `mcp_servers` (stdio or HTTP/OAuth), supports per-server tool `include`/`exclude` globs and a `trust` level that forces approval on every call, and uses agentskills.io-compatible skills plus plugins; it has a built-in cron scheduler and a gateway to Telegram/Discord/Slack/WhatsApp/Signal/Email, which makes it a reasonable host for a read-mostly ops bot.

### Cited Findings
- Hermes Agent: MIT license, ~268k stars, ~61.1k forks; "Connect any MCP server"; skills are "procedural memory" the agent can create and improve; "Compatible with the agentskills.io open standard"; has a Skills Hub — [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)
- Hermes has "Command approval" as a security feature and an importable command allowlist — [hermes-agent README](https://github.com/NousResearch/hermes-agent)
- Built-in cron scheduler with natural-language tasks running unattended and delivering output to any platform (e.g. daily reports) — [hermes-agent README](https://github.com/NousResearch/hermes-agent)
- Single gateway process for Telegram, Discord, Slack, WhatsApp, Signal, CLI (Email also listed); `hermes gateway setup` / `hermes gateway start` — [hermes-agent README](https://github.com/NousResearch/hermes-agent)
- MCP config: stdio form `mcp_servers: <name>: {command, args, env}`; HTTP form `{url, headers}`; other keys `cwd`, `timeout`, `connect_timeout`, `enabled`, `auth: oauth`; `${VAR}` placeholders resolve from env incl. `~/.hermes/.env` — [Hermes MCP docs](https://hermes-agent.nousresearch.com/docs/user-guide/features/mcp)
- Per-tool filtering: `tools: {include: [...], exclude: [...], prompts: false, resources: false}`; "include wins" if both; glob patterns allowed (e.g. `exclude: ["*_radar_*"]`); tools registered as `mcp_<server>_<tool>`; interactive `hermes mcp add` / `hermes mcp configure <name>` — [Hermes MCP docs](https://hermes-agent.nousresearch.com/docs/user-guide/features/mcp)
- On `trust: untrusted` servers every tool call prompts for approval; servers can declare `tool_costs` and a `spend_limit` that prompts even on `trust: full`; `/yolo`, `--yolo`, `approvals.mode: off` skip the untrusted prompt (not the spend-limit prompt) — [Hermes MCP docs](https://hermes-agent.nousresearch.com/docs/user-guide/features/mcp)
- `hermes import-agent claude-code` migrates skills from Claude Code; bundled `github/*` skills drive the `gh` CLI — [Hermes MCP docs](https://hermes-agent.nousresearch.com/docs/user-guide/features/mcp)
- obra/superpowers documents a Hermes install path: `hermes plugins install obra/superpowers --enable` — [obra/superpowers](https://github.com/obra/superpowers)

### Inferences
- Recommended pattern: register each vendor MCP twice conceptually — a default "read" server entry with `tools.include` limited to list/get/logs/metrics tools (`trust: full`), and either no write tools at all or a separate `trust: untrusted` entry exposing only rollback/redeploy so every mutating call requires a human tap in Telegram/Slack.
- Exclude globs like `["*delete*", "*create*", "set_*", "update_*", "*_secret*"]` are a cheap first guardrail given Vercel exposes 200+ tools.
- Skills (SKILL.md) are the right vehicle for runbooks/post-mortem templates; knowledge files (Google SRE chapters, danluu list) belong in the skill's references folder.

### Gaps
- Did not find Hermes docs page describing the full `trust` key semantics or default approval mode, nor the exact `hermes skills install` command and skills directory path (the MCP page does not cover it).

## Official/community MCP servers for the stack (capabilities and read-only modes)

### Takeaway
All four stack vendors (Vercel, Railway, Supabase, GitHub) ship official remote MCP servers with OAuth; only Supabase (`read_only=true`, `project_ref`, `features=`) and GitHub (`--read-only`, toolsets) have a true read-only switch. Vercel and Railway rely on OAuth scoping plus client-side confirmation/destructive hints, so the Hermes include/exclude list must do the read-only enforcement. Sentry, Grafana, Better Stack, Cloudflare and Langfuse also have official MCPs.

### Cited Findings

**Vercel MCP (official, remote, hosted — no OSS repo/license)**
- Endpoint `https://mcp.vercel.com`, OAuth, Streamable HTTP, latest MCP Authorization spec; available on all plans; subject to Vercel AI Product Terms — [Vercel MCP docs](https://vercel.com/docs/mcp/vercel-mcp)
- Capabilities: search docs, manage projects/deployments, analyze deployment logs, query Web Analytics; tool access depends on OAuth grant and team permissions — [Vercel MCP docs](https://vercel.com/docs/mcp/vercel-mcp)
- No read-only flag documented; "Connecting to Vercel MCP grants the AI system you're using the same access as your Vercel user account"; recommends "Always enable human confirmation"; warns about prompt injection exfiltrating deployment logs — [Vercel MCP docs](https://vercel.com/docs/mcp/vercel-mcp)
- Vercel describes a read-only pattern via "Vercel Connect" for an agent to diagnose failed deployments — [Vercel MCP docs](https://vercel.com/docs/mcp/vercel-mcp) (links to /kb/guide/software-factory-vercel-mcp)
- Server-instruction text: 200+ tools across deployments (build logs, promotions, rollbacks, rolling releases), insights (runtime errors/logs, observability, usage/billing), config (env vars, domains, DNS, firewall), and "For production errors, start with get_runtime_errors, then get_runtime_logs" — observed in session tool list (Vercel MCP server instructions); relevant ops tool names include `get_runtime_errors`, `get_runtime_logs`, `list_deployments`, `get_deployment`, `list_deployment_events`, `request_rollback`, `request_promote`, `list_security_vulnerabilities`, `get_firewall_config`, `get_active_attack_status`, `create_drain`.
- CLI fallback: `vercel` CLI; docs searchable without login via `npx vercel@latest docs search` — [Vercel MCP docs](https://vercel.com/docs/mcp/vercel-mcp)

**Railway MCP (official)**
- Remote at `mcp.railway.com` via `railway mcp` (CLI >= 5.44.0) or direct OAuth over Streamable HTTP; `railway mcp local` runs a smaller in-process server for egress-restricted machines; old `@railway/mcp-server` npm package deprecated — [Railway MCP docs](https://docs.railway.com/reference/mcp-server)
- Remote tool groups: account, projects, feature flags, observability (RailQL, dashboards), databases (backups, HA, PITR, extensions, indexes, major upgrades), deployments (`redeploy`, `accept-deploy`), `railway-agent` for multi-step work, cloud agent tasks, automations — [Railway MCP docs](https://docs.railway.com/reference/mcp-server)
- No read-only mode documented; safety = OAuth workspace/project scoping, short-lived revocable tokens, project tokens not accepted, destructive hints (`accept-deploy`, `delete-automation`), preview-then-`confirm: true` on local server; advises restricting to non-critical environments — [Railway MCP docs](https://docs.railway.com/reference/mcp-server)
- Read-side ops tools observed: `get-logs`, `get-service-metrics`, `http-error-rate`, `http-response-time`, `get-deployment-diagnosis`, `list-deployments`, `get-database-stats`, `audit-database`, `list-monitors`, `list-traces`, `environment-status` — observed in session tool list (Railway MCP)

**Supabase MCP (official) — github.com/supabase-community/supabase-mcp, Apache-2.0, ~3.0k stars**
- Hosted `https://mcp.supabase.com/mcp`; local CLI `http://localhost:54321/mcp`; browser OAuth or scoped PAT for CI — [Supabase MCP docs](https://supabase.com/docs/guides/getting-started/mcp)
- `?read_only=true` runs SQL as a read-only Postgres user; `?project_ref=<id>` scopes to one project and disables account-level tools; `?features=` selects groups (Database, Debugging, Development, Edge Functions, Account, Docs, Branching, Feedback, Storage [off by default], Notebooks) — [Supabase MCP docs](https://supabase.com/docs/guides/getting-started/mcp)
- Warns of prompt injection via data (e.g. support tickets); "shouldn't be given to customers"; recommends branching to test changes — [Supabase MCP docs](https://supabase.com/docs/guides/getting-started/mcp)
- License Apache-2.0, ~3.0k stars; AI SDK `readOnly: true` excludes mutating tools — [supabase-community/supabase-mcp](https://github.com/supabase-community/supabase-mcp)
- DB-health tools observed: `get_advisors` (security/performance advisors), `query_logs`, `list_migrations`, `list_extensions`, `execute_sql`, `get_issues` — observed in session tool list (Supabase MCP). Supabase also recommends `npx skills add supabase/agent-skills` — Supabase MCP server instructions observed in session.

**GitHub MCP (official) — github.com/github/github-mcp-server, MIT, ~35.0k stars**
- Remote `https://api.githubcopilot.com/mcp/`; `--read-only` skips all write tools even if requested; toolsets incl. `actions`, `code_security`, `dependabot`, `secret_protection`, `security_advisories`, `pull_requests`, `issues`, `repos`; defaults `context, repos, issues, pull_requests, users` — [github/github-mcp-server](https://github.com/github/github-mcp-server)

**Sentry MCP (official) — github.com/getsentry/sentry-mcp, ~987 stars**
- Remote `https://mcp.sentry.dev/mcp`; stdio via `sentry mcp` CLI (or legacy `@sentry/mcp-server` npx); AI search tools `search_errors`, `search_traces`, `search_logs`, `search_issues` need an LLM provider key; self-hosted via `SENTRY_HOST`; Seer (root-cause AI) excluded by default on self-hosted; scoping via `--skills`/`--disable-skills` or `?skills=`, and `<org>/<project>` constraint; no read-only mode documented — [getsentry/sentry-mcp](https://github.com/getsentry/sentry-mcp)

**Grafana MCP (official) — github.com/grafana/mcp-grafana, Apache-2.0, ~3.7k stars**
- Tools: Prometheus PromQL, Loki LogQL + patterns, Grafana Incident (search/create/update), alert rules, OnCall schedules/alert groups; `--disable-write` removes all write tools; `--disable-<category>`; transports stdio/sse/streamable-http — [grafana/mcp-grafana](https://github.com/grafana/mcp-grafana)

**Better Stack MCP (official, remote, closed-source SaaS)**
- Remote at mcp.betterstack.com; covers Uptime (monitors, incidents, on-call, status pages) and Telemetry (logs, metrics, dashboards, error tracking); OAuth recommended, else API token; all tools exposed by default, restrict via custom header — [Better Stack MCP docs](https://betterstack.com/docs/getting-started/integrations/mcp.md)
- Case study: Claude Code used it to find intermittent timeouts from production logs — [Better Stack case study](https://betterstack.com/community/blog/case-study-upheal/)

**Cloudflare MCP (official) — github.com/cloudflare/mcp-server-cloudflare, Apache-2.0, ~4.5k stars**
- Recommended: Cloudflare API MCP Server `https://mcp.cloudflare.com/mcp` (broad API via code execution); Observability, Radar, DNS Analytics, Audit Logs, Workers Bindings servers now deprecated; `/sse` returns 410 — [cloudflare/mcp-server-cloudflare](https://github.com/cloudflare/mcp-server-cloudflare)

**Langfuse MCP (already deployed)**
- Official native MCP at `https://cloud.langfuse.com/api/public/mcp` (Nov 2025), 5 prompt-management tools incl. writes — [Langfuse changelog](https://langfuse.com/changelog/2025-11-20-native-mcp-server.md)
- Community `avivsinai/langfuse-mcp` covers traces, observations, sessions, exceptions, prompts, datasets, scores, metrics; selectable groups `--tools traces,prompts` — [avivsinai/langfuse-mcp](https://github.com/avivsinai/langfuse-mcp); claim that official server lacks traces is secondhand — [search summary of comparison pages](https://glama.ai/mcp/servers/@avivsinai/landfuse-mcp/tree/bdb1ba0686a5e9fe208b145771ed650600b0541f)

### Inferences
- Priority wiring for the stack: Supabase (`read_only=true&project_ref=...&features=database,debugging,docs`), GitHub (`--read-only` plus `actions,dependabot,code_security,secret_protection` toolsets), Vercel and Railway via OAuth with Hermes `include` lists of read tools; rollback/redeploy exposed only behind `trust: untrusted`.
- For self-hosted Langfuse, the community langfuse-mcp is the one that helps the ops bot (LLM error traces, latency); official one is prompt-centric.

### Gaps
- Sentry MCP license not shown on page fetched (LICENSE.md linked; likely FSL/Apache but unverified).
- Exact Vercel read-only/OAuth-scope options beyond team/project app install not documented.

## Self-hostable open-source monitoring suitable for Railway (and which have APIs/MCP)

### Takeaway
Best permissive fits: Gatus (Apache-2.0, YAML config-as-code, status page) and Uptime Kuma (community MCP servers exist) for uptime; GlitchTip (MIT, Sentry-SDK compatible, includes uptime checks, runs in 256–512MB, has a Railway template) for errors; SigNoz (official MCP) for OTel logs/metrics/traces. OpenStatus is AGPL-3.0 (flag).

### Cited Findings
- Uptime Kuma community MCPs: DavidFuchs/mcp-uptime-kuma (TypeScript, Uptime Kuma v2, stdio or streamable HTTP, reads monitor status/heartbeats via Socket.IO, on npm/Docker Hub); Camusama/uptime-kuma-mcp-server (Python, `uvx`, monitor management); GryfAi mcp-uptime-kuma-open (read-only ops) — [Docker Hub davidfuchs/mcp-uptime-kuma](https://hub.docker.com/r/davidfuchs/mcp-uptime-kuma); [PyPI uptime-kuma-mcp-server](https://pypi.org/project/uptime-kuma-mcp-server/); [mcpservers.org GryfAi](https://mcpservers.org/servers/gryfai/mcp-uptime-kuma-open)
- Gatus: Apache-2.0 (AlternativeTo says MIT — outlier), YAML config, Docker/binary, HTTP/TCP/ICMP/DNS checks, built-in status page — [openalternative compare](https://openalternative.co/compare/gatus/vs/openstatus); [openapps.pro](https://openapps.pro/apps/gatus)
- OpenStatus: AGPL-3.0, self-host via Docker, monitoring-as-code YAML, status pages; Gatus and OpenStatus each roughly 8.6k–10.8k stars (secondary) — [openalternative compare](https://openalternative.co/compare/gatus/vs/openstatus); [productcompass](https://www.productcompass.pm/p/open-source-uptime-monitoring)
- GlitchTip: MIT ("use it for anything you'd like and even sell it"), Sentry SDKs work by changing DSN, single Django app, 256MB all-in-one / 512MB standard, includes uptime monitoring; Railway one-click template exists — [GlitchTip backend](https://github.com/rh-cssre/glitchtip-backend); [Railway template](https://railway.com/deploy/glitchtip-railway); [bugsink comparison](https://www.bugsink.com/blog/glitchtip-vs-sentry-vs-bugsink/)
- Sentry self-hosted is BSL (not OSI) — [DEV Community](https://dev.to/selfhostingsh/sentry-2417)
- GlitchTip MCP: no official/community server found; but because GlitchTip implements Sentry's API surface partially, Sentry MCP compatibility is unverified. A skills.sh GlitchTip skill exists — [skills.sh glitchtip](https://skills.sh/lu1sdv/skillsmd/glitchtip)
- SigNoz official MCP: query metrics, logs, traces, alerts, dashboards; hosted for SigNoz Cloud, Go binary (stdio/HTTP) + API key for self-hosted; versions v0.0.3 to v0.10.0; some alert tools need SigNoz >= v0.120.0 — [SigNoz MCP docs](https://signoz.io/docs/ai/signoz-mcp-server.md); [pkg.go.dev](https://pkg.go.dev/github.com/SigNoz/signoz-mcp-server)
- OpenObserve MCP and GlitchTip MCP: no results found — [search, no source]
- Railway's own MCP exposes monitors (`list-monitors`, `create-monitor`), traces, HTTP error-rate/latency metrics — observed in session tool list (Railway MCP); may reduce need for separate APM on Railway.

### Inferences
- Minimal stack for a small SaaS: Gatus or Uptime Kuma on Railway (external probes of Vercel frontend + Railway APIs + Supabase REST), GlitchTip for errors (or Sentry SaaS free tier with official MCP), Railway/Vercel native logs via their MCPs, Langfuse for LLM paths. SigNoz only if you outgrow native logs (heavier: ClickHouse).
- Caution: running uptime monitoring on the same Railway account as the app it monitors shares a failure domain; pair with an external free checker or Better Stack.

### Gaps
- Could not verify current stars/licenses directly for Uptime Kuma (widely reported MIT), SigNoz (MIT core + enterprise dirs, unverified), Highlight (acquired by LaunchDarkly in 2025 per memory; unverified), OpenObserve (AGPL-3.0 per memory; unverified) because the GitHub API was blocked. Checkly alternatives not researched in depth.

## Agent skills, runbooks, post-mortem and security tooling

### Takeaway
obra/superpowers (MIT, ~333k stars, explicit Hermes install) supplies systematic-debugging and verification-before-completion; a growing set of community SRE SKILL.md packs exists (bregman-arie/devops-sre-skills "safe-by-default", paulip114/sre-practice-skills, SkillMedev/incident-response-command); Anthropic's cookbook has an SRE incident-responder reference. Security: OSV-Scanner and Trivy (Apache-2.0), Gitleaks (MIT), GitHub Dependabot via GitHub MCP; Renovate is AGPL-3.0 (flag; usually fine as hosted app/CLI, not embedded).

### Cited Findings
- obra/superpowers: MIT, ~332.8k stars; skills: systematic-debugging (root-cause-tracing, defense-in-depth, condition-based-waiting), verification-before-completion, test-driven-development, writing-plans, dispatching-parallel-agents, writing-skills; Hermes: `hermes plugins install obra/superpowers --enable` — [obra/superpowers](https://github.com/obra/superpowers)
- Anthropic cookbook: SRE incident responder on Managed Agents; sample skill rule "consult the runbook before touching infrastructure"; skill = folder with SKILL.md + scripts/references — [Anthropic cookbook](https://platform.claude.com/cookbook/managed-agents-sre-incident-responder); also "The site reliability agent" — [cookbook](https://platform.claude.com/cookbook/claude-agent-sdk-03-the-site-reliability-agent)
- Community SRE skill packs (licenses/maintenance unverified, from search snippets): bregman-arie/devops-sre-skills (safe-by-default runbooks, schema, validation) — [repo](https://github.com/bregman-arie/devops-sre-skills); paulip114/sre-practice-skills (8 skills incl. sre-incident-response) — [repo](https://github.com/paulip114/sre-practice-skills); SkillMedev/incident-response-command (triage, runbooks, status pages, postmortems, error budgets) — [repo](https://github.com/SkillMedev/incident-response-command); ajinb/cloudandsre-skills (guardrails per skill, portable) — [repo](https://github.com/ajinb/cloudandsre-skills); incident-response SKILL.md in alirezarezvani/claude-skills — [repo](https://github.com/alirezarezvani/claude-skills/blob/main/engineering-team/skills/incident-response/SKILL.md)
- Vendor skills: Supabase recommends `npx skills add supabase/agent-skills`; Vercel offers `npx plugins add vercel/vercel-plugin` — observed in session Supabase MCP instructions; [Vercel MCP docs frontmatter](https://vercel.com/docs/mcp/vercel-mcp)
- Security scanners: OSV-Scanner (Google, Apache-2.0, checks deps against OSV.dev; stars 6.3k–10.5k by snapshot) — [google/osv-scanner](https://github.com/google/osv-scanner); [appsecsanta](https://appsecsanta.com/open-source-tools); Trivy Apache-2.0, ~32k–39k stars by snapshot; Gitleaks MIT ~25k–31k; Renovate AGPL-3.0 — [agentdeals comparison](https://agentdeals.dev/security-free-tier-comparison-2026); [appsecsanta research](https://appsecsanta.com/research/state-of-open-source-appsec-tools-2026)
- GitHub MCP exposes `dependabot`, `code_security`, `secret_protection`, `security_advisories` toolsets (read alerts from the bot) — [github/github-mcp-server](https://github.com/github/github-mcp-server); Vercel MCP has `list_security_vulnerabilities`; Supabase `get_advisors` gives security advisors — observed in session tool lists

### Inferences
- Plug-in mode: superpowers and SRE packs = skills; OSV-Scanner/Trivy/Gitleaks = CLIs the bot runs in a sandbox (or as GitHub Actions whose results the bot reads via GitHub MCP — safer than giving shell); Dependabot (GitHub-native, free) is simpler than self-hosting Renovate for a small team.
- Knowledge files: Google SRE book chapters on postmortem culture and incident management (sre.google, free online) and danluu/post-mortems (curated public postmortems) are natural references for a postmortem skill; awesome-sre (dastergon) and punkpeye/awesome-mcp-servers for discovery.

### Gaps
- Could not fetch/verify license/stars for anthropics/skills, danluu/post-mortems, dastergon/awesome-sre, Google SRE book license (sre.google, content free to read; license not verified), or community SRE skill packs.
- Did not verify any recent supply-chain incidents affecting scanner GitHub Actions; check before pinning actions (pin by SHA regardless).

## Patterns for safe autonomous ops agents

### Takeaway
Vendor guidance converges on: least-privilege scoping (project-scoped, read-only where available), human confirmation for mutating/destructive tools, treat all fetched data (logs, tickets) as potential prompt injection, and test changes in branches/non-critical environments first.

### Cited Findings
- Vercel: MCP gets full user access; enable human confirmation; prompt-injection exfiltration example; confused-deputy protection via per-client consent — [Vercel MCP docs](https://vercel.com/docs/mcp/vercel-mcp)
- Supabase: use project scoping, read-only, restricted feature groups esp. for prod; branching for testing; confirmations "are guardrails, not guarantees"; keep manual approval — [Supabase MCP docs](https://supabase.com/docs/guides/getting-started/mcp)
- Railway: destructive tool hints; preview then `confirm: true`; restrict to trusted users and non-critical environments; review `redeploy`, `accept-deploy`, `railway-agent` — [Railway MCP docs](https://docs.railway.com/reference/mcp-server)
- GitHub `--read-only`; Grafana `--disable-write`; Sentry/Better Stack tool-subset scoping — [github-mcp-server](https://github.com/github/github-mcp-server); [mcp-grafana](https://github.com/grafana/mcp-grafana); [sentry-mcp](https://github.com/getsentry/sentry-mcp); [Better Stack MCP](https://betterstack.com/docs/getting-started/integrations/mcp.md)
- Hermes: `trust: untrusted` = approve every call; include/exclude globs; command approval + allowlist — [Hermes MCP docs](https://hermes-agent.nousresearch.com/docs/user-guide/features/mcp); [hermes-agent](https://github.com/NousResearch/hermes-agent)
- "Consult the runbook before touching infrastructure" as a skill rule — [Anthropic cookbook](https://platform.claude.com/cookbook/managed-agents-sre-incident-responder)

### Inferences
- Suggested tiers for the bot: Tier 0 (autonomous): read logs/metrics/errors/advisors, open GitHub issues, post status to Slack/Telegram. Tier 1 (one-tap approval in chat): Vercel `request_rollback`/`request_promote`, Railway `redeploy`/`restart-service`, create Dependabot-fix PR. Tier 2 (never via bot): delete, env var/secret changes, DB migrations on prod, PITR restore, domain/DNS changes.
- Dry-run equivalents: Supabase branches, Railway local server preview/confirm, Vercel preview deployments before promote.
- Never let the bot echo env values or secrets; Vercel instructions already say not to decrypt env values unless requested.

### Gaps
- No single authoritative open-source "safe ops agent policy" standard found; patterns above are synthesized from vendor guidance.
