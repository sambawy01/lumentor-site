# Media Buyer Bot: MCP servers, SDKs, open-source tools, skills and safety design for paid acquisition (Hermes Agent)

Research date: 2026-12-04. Note on method: the GitHub API was not reachable from this session, so star counts come from GitHub web pages fetched today (no last-commit dates were visible on those pages). Many secondary sources are vendor blogs selling competing MCP products; that is flagged where relevant.

## 1. Which Meta / Google / TikTok (and Snap/LinkedIn) Ads MCP servers exist, and which are read-only vs write? Composio toolkits?

### Takeaway
By late 2026 all three major platforms have an **official** MCP server: Meta (hosted, open beta since Apr 29 2026, read+write, with admin "rules" guardrails), Google (open-source `googleads/google-ads-mcp`, Apache-2.0, read + gated mutate via propose/confirm checksum), and TikTok (hosted TikTok for Business MCP, read+write). Best open-source candidates for a self-hosted Hermes bot: `googleads/google-ads-mcp` (Apache-2.0), `cohnen/mcp-google-ads` (MIT, read-oriented), `cesteral/mcp-open-advertising` (Apache-2.0, 13 platforms incl. Snapchat/LinkedIn, young/low stars), `pipeboard-co/meta-ads-mcp` (BSL 1.1, not permissive until 2029).

### Cited Findings

**Meta (Facebook/Instagram)**
- Meta launched "Ads AI Connectors" in open beta on April 29, 2026: an official hosted MCP server (most sources: `mcp.facebook.com/ads`) plus an npm CLI; auth via Meta Business OAuth; free during beta; ~29 tools; can create/edit campaigns, ad sets, ads, catalogs and pull reporting — [contextbolt](https://contextbolt.com/blog/meta-ads-mcp/); [usecarly](https://www.usecarly.com/blog/meta-ads-mcp/); [adsuploader](https://adsuploader.com/blog/meta-ads-mcp). Endpoint conflict: one source says `mcp.ads.meta.com` — [get-ryze](https://www.get-ryze.ai/blog/meta-official-mcp-what-it-does-and-how-to-install). Verify against Meta docs.
- Rollout is phased; accounts with `is_ads_mcp_enabled=false` cannot use it yet — [adsuploader](https://adsuploader.com/blog/meta-ads-mcp) (vendor blog).
- July 16 2026: Meta added "ads MCP server rules" (admin guardrails) and support for connecting any AI app through your own developer app — [contextbolt](https://contextbolt.com/blog/meta-ads-mcp/).
- A commentary notes `ads_update_entity` edits existing campaigns/ad sets/ads and nothing in the docs limits it to paused objects — [theadspend](https://theadspend.com/blog/what-meta-ads-mcp-can-and-cant-do) (interpretation, not confirmed).
- **pipeboard-co/meta-ads-mcp**: https://github.com/pipeboard-co/meta-ads-mcp — License **Business Source License 1.1** (converts to Apache-2.0 on 2029-01-01; no competing hosted service); **~1.4k stars, 289 forks, 551 commits**; not Meta's official server. Primarily hosted remote (`meta-ads.mcp.pipeboard.co`, free tier + paid), also local (needs own Meta developer app). **Write tools**: `create_campaign`, `create_adset` (budgets, bids, targeting), `create_ad`, `create_ad_creative`, `update_ad_creative`, `upload_ad_image`, `update_ad`, `update_adset`, `create_budget_schedule`. Safety: new objects default to `PAUSED`; claims "explicit confirmation on every write" (confirmation link returned); no dry-run or account spend-cap features found — [GitHub](https://github.com/pipeboard-co/meta-ads-mcp). Also published on PyPI as `meta-ads-mcp` — [PyPI](https://pypi.org/project/meta-ads-mcp).
- Other Meta MCP servers seen in listings (not evaluated): `byadsco/meta-ads-mcp` — [GitHub](https://github.com/byadsco/meta-ads-mcp/); Civic Meta Ads server redacts balance/spend-cap fields from responses — [Civic docs](https://docs.civic.com/civic/reference/servers/meta-ads); comparison roundups list 14–20 Meta servers — [adkit](https://adkit.so/resources/best-mcp-for-meta-ads), [get-ryze](https://www.get-ryze.ai/blog/best-mcp-for-meta-ads) (vendor rankings, treat with caution).

**Google Ads**
- **googleads/google-ads-mcp** (official, Google Ads API team): https://github.com/googleads/google-ads-mcp — **Apache-2.0, ~1.3k stars, 401 forks, 189 commits**. Open-sourced October 2025 as read-only initially — [Google Ads dev blog](https://developers.google.com/ads/blog/posts/2025/10/open-source-google-ads-api-mcp-server). Current README tools: read `search_search` (GAQL), `metadata_get_resource_metadata`, `customers_list_accessible_customers`; mutate `assets_create_asset`, `assets_upload_video_asset`, `labels_manage_labels`, `labels_manage_label_associations`. Mutations use a two-step **Propose & Confirm**: propose runs with `validate_only=True` (default) and returns a checksum; confirm must repeat identical params + checksum. `tools_config.yaml` (or `GOOGLE_ADS_MCP_TOOLS_CONFIG`) enables/disables tool categories → read-only deployment possible. Structured audit logging with redaction. Deploy via `pipx` stdio (ADC auth), Docker/Podman (hardening guidance), or Cloud Run with FastMCP OAuth proxy; MCC via `login_customer_id` — [GitHub](https://github.com/googleads/google-ads-mcp); [Developer guide](https://developers.google.com/google-ads/api/docs/developer-toolkit/mcp-server).
- Note: the official server currently does NOT expose campaign/budget creation tools (only assets and labels as mutate) — [GitHub](https://github.com/googleads/google-ads-mcp).
- **cohnen/mcp-google-ads**: https://github.com/cohnen/mcp-google-ads — **MIT, ~728 stars, 158 forks, only 19 commits**; tools `list_accounts`, `execute_gaql_query`, `get_campaign_performance`, `get_ad_performance`, `run_gaql` — effectively read-only; needs OAuth client or service account + Google Ads developer token (test tokens limited; production needs approval) — [GitHub](https://github.com/cohnen/mcp-google-ads).
- Other: `locomotive-agency/google-ads-mcp` — [GitHub](https://github.com/locomotive-agency/google-ads-mcp) (not evaluated).

**TikTok**
- Official **TikTok for Business MCP Server**: agent can create campaigns, pull reports, adjust budgets, refine audiences — [TikTok Ads help center](https://ads.tiktok.com/resources/help/article/about-tiktok-for-business-mcp-server?lang=en); listed as a Claude connector — [Claude connectors](https://claude.com/connectors/tiktok-for-business); TikTok blog on its "agentic hub" (skills + MCP) — [TikTok blog](https://ads.tiktok.com/business/en-US/blog/tiktok-agentic-hub-ai-agents-skills-mcp). Third-party listings give endpoint `business-api.tiktok.com/open_mcp/tt-ads-mcp-flat` (~400 tools; a "layered" variant exists for models that struggle with many tools), browser OAuth with no developer app needed, announced TikTok World 2026 — [mcpplaygroundonline](https://mcpplaygroundonline.com/mcp-servers/tiktok) (unverified against TikTok docs).
- **AdsMCP/tiktok-ads-mcp-server**: https://github.com/AdsMCP/tiktok-ads-mcp-server — local (uv), OAuth, tokens in `~/.tiktok_ads_mcp/tokens.json`, hosted version available — [mcpservers.org](https://mcpservers.org/servers/adsmcp/tiktok-ads-mcp-server).
- **getmcpads-com/tiktok-ads-mcp-server**: 27 read tools, 277 metrics, 5 write tools that require a second confirmed call; `npx -y @getmcpads/tiktok-ads-mcp-server` — [mcpservers.org](https://mcpservers.org/servers/getmcpads-com/tiktok-ads-mcp-server) (vendor listing).

**Multi-platform (incl. Snapchat, LinkedIn)**
- **cesteral/mcp-open-advertising**: https://github.com/cesteral/mcp-open-advertising — **Apache-2.0, ~8 stars, 1,303 commits**; 13 servers / 290+ tools: Google Ads (20), Meta (28), TikTok (29), LinkedIn (23), Snapchat (25), Pinterest (24), Microsoft Ads (28), DV360, TTD, CM360, SA360, Amazon DSP, DBM. 12 write-capable, 51 destructive tools. Safety: MCP **elicitation gates** on deletes, bulk status changes, bid and **budget changes**; append-only JSONL audit log with redaction; SHA-256 tool definition hashes; preview/validation tools for Google/Meta/DV360. Budget caps/approval workflows are reserved for the commercial "Cesteral Intelligence" product — [GitHub](https://github.com/cesteral/mcp-open-advertising). OX Security scan scored its TikTok server risk 0/100 (not a full audit) — [OX](https://www.ox.security/ox-radar/mcp/io-github-cesteral-tiktok-mcp/).

**Composio toolkits**
- Composio has separate toolkits: `metaads` (~50 tools, OAuth2 or API key) — [Composio](https://composio.dev/toolkits/metaads); `googleads` (per-call `customer_id` for MCC child accounts) — [Composio docs](https://docs.composio.dev/kb/guide/toolkits-googleads.md); `tiktok_ads` — [Composio](https://composio.dev/toolkits/tiktok_ads.md); `linkedin_ads` — [Composio](https://composio.dev/toolkits/linkedin_ads/framework/ai-sdk); `pinterest_ads` — [Composio](https://composio.dev/toolkits/pinterest_ads.md); and **Adyntel** (3 tools: search Meta ads, TikTok ads, Google ads by domain — competitor research) — [Composio](https://composio.dev/toolkits/adyntel.md). Composio sessions yield an MCP URL usable by any MCP client — [Composio](https://composio.dev/toolkits/metaads/framework/google-adk).

### Inferences
- For a small SaaS in Egypt: start with **official** servers (Meta hosted MCP, `googleads/google-ads-mcp`, TikTok for Business MCP) because they carry platform-side guardrails (Meta rules, Google propose/confirm) and no third-party token custody. Use `cohnen/mcp-google-ads` or the official Google server with mutate categories disabled for a pure-reporting bot.
- `pipeboard-co/meta-ads-mcp` is the most popular community Meta server but its BSL license and hosted token custody conflict with the "prefer permissive" constraint; prefer Meta's official server.
- `cesteral/mcp-open-advertising` is the only permissive option found covering Snapchat + LinkedIn, but low stars = low community validation; pin a version and keep it read-only at first.
- Composio is a fast path (one MCP URL, managed OAuth) but adds a third party holding ad-account tokens; tool-level allowlisting still needed.

### Gaps
- Last-commit dates for all GitHub repos could not be read (GitHub API blocked in session; web pages did not show dates).
- Exact tool list of Meta's official MCP server and confirmed endpoint URL not read from Meta's own docs (doc page 404'd).
- No dedicated, verified Snapchat or LinkedIn official MCP server found.

## 2. Official SDKs and competitor-research APIs (Meta Ad Library, Google Ads Transparency)

### Takeaway
SDKs: `facebook/facebook-python-business-sdk`, `googleads/google-ads-python`, `tiktok/tiktok-business-api-sdk` (MIT). Competitor research is weak outside Europe: Meta's Ad Library API returns commercial ads only if delivered in EU/UK, and Google has no official Transparency Center API (BigQuery table covers EEA/Turkey only) — so Egypt-targeted competitor ads mostly require the web UIs or paid scrapers/Adyntel.

### Cited Findings
- TikTok official SDK repo https://github.com/tiktok/tiktok-business-api-sdk (Python, Java, JS); PyPI `tiktok-business-api-sdk-official`, license MIT — [GitHub](https://github.com/tiktok/tiktok-business-api-sdk); [libraries.io](https://libraries.io/pypi/tiktok-business-api-sdk-official).
- Meta Marketing API deprecations: Advantage+ Shopping (ASC) and Advantage+ App (AAC) campaigns can no longer be created/duplicated/updated from v25.0, applying to all API versions May 19 2026; migrate via `migrate_to_advantage_plus` field; remaining ASC/AAC campaigns paused in v26.0 (est. Sept 2026) — [Meta v25 changelog](https://developers.facebook.com/documentation/ads-commerce/marketing-api/marketing-api-changelog/version25.0); [Meta blog Feb 2026](https://developers.facebook.com/blog/post/2026/02/13/asc-and-aac-deprecation-mapi-v25/); [Meta blog Oct 2025](https://developers.facebook.com/blog/post/2025/10/08/upcoming-asc-and-aac-mapi-deprecation-migration-options-to-advantage-plus/). v26.0: HEF campaigns must set `advantage_audience` with constrained targeting; Web+App `web_only` destination deprecations, both applying Oct 27 2026 — [Meta v26 changelog](https://developers.facebook.com/documentation/ads-commerce/marketing-api/marketing-api-changelog/version26.0).
- Meta Ad Library API covers social-issue/election/political ads plus ads delivered to EU and associated territories — [Meta Ad Library tools](https://transparency.meta.com/researchtools/ad-library-tools). Commercial ads that ran only outside EU/UK are not in the API; `ad_type=ALL` still returns only political ads outside EU/UK; spend/reach largely absent for commercial ads; needs identity verification + `ads_read` token — [shortsintel](https://www.shortsintel.com/guides/meta-ad-library-api) (vendor guide).
- Meta stopped political/social-issue ads in the EU (Oct 2025) — [Meta dev blog](https://developers.facebook.com/blog/post/2025/10/06/prohibiting-ads-about-social-issues-elections-or-politics-from-running-in-the-eu-due-to-regulation/).
- Google Ads Transparency Center BigQuery public table (`creative_stats`, `removed_creative_stats`) reportedly contains EEA/Turkey data only, while the website is global; users report access-denied errors — [Google dev forum](https://discuss.google.dev/t/querying-public-google-ads-transparency-center-table-doesnt-show-all-the-needed-data/177804). Political ads dataset is separately on BigQuery — [Google Cloud blog](https://cloud.google.com/blog/topics/developers-practitioners/how-get-started-political-ads-transparency-report-dataset).
- Third-party Apify actors scrape Transparency Center by advertiser/domain (~$120 per 100k ads in one listing) — [Apify](https://apify.com/devilscrapes/google-ads-transparency.md). Composio Adyntel toolkit searches Meta/TikTok/Google ads by domain — [Composio](https://composio.dev/toolkits/adyntel.md).

### Inferences
- For Egypt competitors, the bot should use human-browsed Meta Ad Library / Google Ads Transparency Center / TikTok Creative Center pages (or a paid tool like Adyntel) rather than relying on official APIs; scraping may breach platform terms.
- Any SDK-based custom tooling must target Marketing API v25+/v26 and Advantage+ campaign structure; older tutorials using ASC are obsolete.

### Gaps
- Stars/licenses of `facebook/facebook-python-business-sdk` and `googleads/google-ads-python` not verified this session (believed to be Facebook platform license-style and Apache-2.0 respectively — unverified).
- Google Ads API version sunset schedule not checked.
- TikTok Creative Center / Commercial Content API availability for MENA not checked.

## 3. Open-source measurement: MMM / attribution / CAC

### Takeaway
LightweightMMM is deprecated in favor of Google **Meridian**; Meta **Robyn** (R, ridge regression) and **PyMC-Marketing** (Bayesian, also CLV) are the active alternatives. For a small SaaS with little spend history, MMM is mostly premature; first-party CAC from Stripe + UTM data is the practical base.

### Cited Findings
- Google deprecated LightweightMMM after Meridian's 2024 release; repo recommends switching; same input data — [Google Meridian migrate docs](https://developers.google.com/meridian/docs/migrate); [Search Engine Land](https://searchengineland.com/mmm-tools-explained-467284).
- Meridian: Bayesian, geo-hierarchical; Robyn: R-based ridge regression with automated hyperparameter search returning candidate models; PyMC-Marketing: fully Bayesian with custom priors, plus CLV and customer-choice models — [Search Engine Land](https://searchengineland.com/mmm-tools-explained-467284); [AdExchanger](https://www.adexchanger.com/measurement/open-source-mmm-is-having-a-moment-and-sorry-about-the-new-acronym/).
- Running multiple MMMs for paid media decisions is recommended practice by some practitioners — [Search Engine Land](https://searchengineland.com/use-multiple-marketing-mix-models-paid-media-decisions-487681).

### Inferences
- Hermes integration: these are Python/R libraries, so plug in as a CLI/script skill run in a sandbox (not an MCP server). Monthly MMM only becomes meaningful with ~1–2 years of weekly multi-channel spend data.
- CAC/attribution for small SaaS: join ad spend (from MCP reporting) with signups/payments by UTM in a warehouse/spreadsheet; this is a custom skill rather than an off-the-shelf repo.

### Gaps
- Repo URLs/licenses/stars for Robyn (github.com/facebookexperimental/Robyn), Meridian (github.com/google/meridian), PyMC-Marketing (github.com/pymc-labs/pymc-marketing) not verified this session; prior knowledge suggests MIT / Apache-2.0 / Apache-2.0 respectively — confirm.
- No open-source multi-touch attribution tool was researched in depth.

## 4. Agent skills, playbooks and MENA/Egypt benchmarks

### Takeaway
`coreyhaines31/marketingskills` (MIT) has a strong `ads` (aka `paid-ads`) skill compatible with the agentskills.io format Hermes uses; Snyk flags it because it can change budgets. Egypt benchmarks are thin: Meta CPM roughly $1.5–4 and CPC ~$0.26 per agency blogs; treat as directional.

### Cited Findings
- `coreyhaines31/marketingskills` — MIT; paid-ads skill at `skills/ads/SKILL.md` (mirrored as `paid-ads`); covers Google, Meta, LinkedIn, X; install `npx skills add coreyhaines31/marketingskills`; Tessl review 18/20; Snyk: medium finding (budget changes via APIs = financial execution), low finding (links to setup guides in an unofficial repo) — [Tessl](https://tessl.io/registry/skills/github/coreyhaines31/marketingskills/ads); [Tessl security](https://tessl.io/registry/skills/github/coreyhaines31/marketingskills/paid-ads/security); [skills.sh](https://www.skills.sh/coreyhaines31/marketingskills/paid-ads).
- Hermes Agent skills follow the agentskills.io open standard and live in `~/.hermes/skills/` — [Hermes docs](https://hermes-agent.nousresearch.com/docs/user-guide/features/skills).
- TikTok publishes its own agent "skills" alongside its MCP ("agentic hub") — [TikTok blog](https://ads.tiktok.com/business/en-US/blog/tiktok-agentic-hub-ai-agents-skills-mcp).
- Egypt Meta benchmarks: CPM ~$1.58, CPC ~$0.26, CTR 3.24% (no clear date) — [Vaizle](https://insights.vaizle.com/facebook-ad-benchmarks/); Egypt Meta CPM $1.5–3.5 (June 2025) — [Digital Boom](https://adigitalboom.com/?p=34918); Egypt typical CPM $2–4, finance $3–6 vs UAE $8–15, KSA $6–12; claims Ramadan +30–50% (unsourced) — [Digital Boom glossary](https://adigitalboom.com/glossary/cpm). Statista country CPM data paywalled — [Statista](https://statista.com/statistics/829495/cpm-facebook-countries).

### Inferences
- Bundle as a Hermes skill: marketingskills `ads` + a custom "egypt-mena-benchmarks.md" knowledge file (with these ranges and a note to replace with own account data after 2–4 weeks) + a custom creative-testing skill.
- Meta/Google/TikTok official skills directories may be better-maintained than community playbooks; check them.

### Gaps
- No reliable Egypt/MENA benchmarks for Google Ads CPC, TikTok CPM, or SaaS CAC found.
- No dedicated open-source creative-testing framework repo found in this pass.

## 5. Safety: hard budget caps and human approval when an LLM touches ad accounts

### Takeaway
Use defense in depth: (1) platform-level caps the agent cannot change (Meta account spending limit + campaign `spend_cap`, Google account budget, prepaid balances); (2) platform agent guardrails (Meta ads MCP rules: `absolute_max`, `percentage_change`, deny `create_campaign`/`edit_status`); (3) MCP-level gating (Google propose/confirm checksum, Cesteral elicitation, PAUSED defaults); (4) Hermes-level controls (tool `include` allowlist, `trust: untrusted` → every call asks, `spend_limit`); (5) separate read-only and write bots/credentials.

### Cited Findings
- **Meta ads MCP rules** (per ad account): deny actions `create_campaign`, `create_ad_set`, `create_ad`, `edit_targeting`, `edit_creative`, `edit_status`, or `all`; `edit_budget` limits via `percentage_change`, `absolute_change`, `absolute_max` with `budget_dimension` daily/lifetime/both (default both); catalog `active_spend_gate`; set in Business Suite or via REST `.../act_<ID>/ads_mcp_rules` (v25.0); status active/paused; limited availability (error 10 / 403 if not enrolled). No approval-rule type documented — [Meta rules best practices](https://developers.facebook.com/documentation/ads-commerce/ads-ai-connectors/ads-mcp-server/ads-mcp-server-rules-best-practices).
- Meta campaign `spend_cap` = integer in currency subunits; campaign won't spend beyond it; account `amount_spent` measured against account `spend_cap` — [Meta Ad Account ref](https://developers.facebook.com/documentation/ads-commerce/marketing-api/reference/ad-account); [Meta campaign ref](https://developers.facebook.com/documentation/ads-commerce/marketing-api/reference/ad-campaign-group). When the campaign spending limit is reached all ad sets/ads stop — [Madgicx](https://madgicx.com/mcp/meta-ads-account-spending-limit). Changing `spend_cap` does not update `updated_time` (sync pitfall) — [Fivetran](https://fivetran.com/docs/connectors/applications/facebook-ads/troubleshooting/updates-campaign-history).
- Vendor advice: set account-level spending limits on every ad account before connecting an agent — [theadspend](https://theadspend.com/blog/is-meta-ads-mcp-safe).
- Google official MCP: mutate requires propose (`validate_only=True`) → checksum → confirm; mutate categories can be disabled in `tools_config.yaml`; audit logging — [GitHub](https://github.com/googleads/google-ads-mcp).
- Cesteral: elicitation prompts for budget/bid/status/delete changes; JSONL audit log — [GitHub](https://github.com/cesteral/mcp-open-advertising). Pipeboard: PAUSED-by-default creation and confirmation links — [GitHub](https://github.com/pipeboard-co/meta-ads-mcp). getmcpads TikTok: write tools need a second confirmed call — [mcpservers.org](https://mcpservers.org/servers/getmcpads-com/tiktok-ads-mcp-server).
- **Hermes Agent MCP controls**: servers under `mcp_servers` in `~/.hermes/config.yaml` (stdio `command/args/env` or remote `url/headers`, `${VAR}` substitution from `~/.hermes/.env`; stdio gets only explicit env); per-server `tools.include` (allowlist, wins) / `exclude`, glob patterns; `enabled: false`; `trust: untrusted` → every tool call asks approval; `spend_limit` → calls exceeding limit always ask, even on `trust: full`, and are **refused in unattended contexts like cron**; YOLO / `approvals.mode: off` do not bypass the spend-limit check; `hermes mcp configure <name>` re-selects tools — [Hermes MCP docs](https://hermes-agent.nousresearch.com/docs/user-guide/features/mcp). CLI: `hermes mcp add|list|test|configure` — [Hermes docs](https://hermes-agent.nousresearch.com/docs).

### Inferences
- Recommended Hermes setup: (a) "analyst" profile with read-only tools only (`include: [search_*, get_*, list_*, *insights*]`), runs on cron for daily pacing/anomaly reports; (b) "operator" profile with write tools, `trust: untrusted`, invoked only on-demand so every write hits human approval (via Telegram/Slack gateway). Never give write tools to cron jobs.
- Hard caps must live at the platform (Meta account spending limit set by a human admin whose token the bot does not hold; Meta MCP rule `absolute_max` + `percentage_change` e.g. ≤20%/day; Google account budget; TikTok account budget/prepaid balance in EGP/USD). LLM-side checks are a second layer only.
- Optional proxy pattern: a thin custom MCP wrapper that exposes only `propose_change` (writes a diff to an approval queue) and a human-triggered `apply_change`, enforcing a JSON policy (max daily budget, max % change, allowed objectives, PAUSED-only creation) before calling the SDK. Log everything append-only.
- Use separate system-user tokens with least privilege (Meta Business system user with `ads_read` for analyst; `ads_management` only for operator).

### Gaps
- Google Ads AccountBudget/budget-order API details and TikTok account-level budget API not verified this session.
- Whether Meta's official MCP offers a draft/approval step natively is unconfirmed (one vendor claimed no draft step).
- `spend_limit` semantics in Hermes appear designed for "costed tools" (e.g., paid API calls); whether it can meter ad-budget changes (which are parameters, not tool costs) is unclear — likely requires a custom wrapper.
