# Content Bot: Open-Source Skills, MCP Servers and Tools for Organic SaaS Social Content (Hermes Agent)

Scope: resources that give a Hermes Agent (NousResearch/hermes-agent) "content" bot knowledge and tools for social copywriting, content calendars, visuals, carousels, short-form video, and scheduling/publishing to Instagram, Facebook, TikTok, LinkedIn, and X. The products are Invitation Link and Partita (SaaS). The stack is Railway, Vercel, Supabase, a Telegram gateway, and Composio MCP.

Method note: the GitHub API was blocked in this session (both `gh` and unauthenticated api.github.com returned "access not enabled"). Star counts and licenses come from WebFetch of the github.com repo pages, as rendered on 2026-12-04. Last-commit dates were mostly not visible in the rendered pages, so maturity is inferred from star, fork, and commit counts unless a date is given.

## Q1. Which open-source social schedulers/publishers can an agent drive (API/MCP)? Self-hostable on Railway?

### Takeaway
Postiz is the clear first choice. It covers all five target networks and has a public API, a Node SDK, an MCP server, and an agent CLI. It ships a `railway.toml`, but it is AGPL-3.0. TryPost is a newer AGPL alternative with an 80+ tool MCP server. Mixpost (MIT, Laravel) is permissively licensed, but its Lite edition does not document an API or an MCP server. Every self-hosted option needs your own developer apps registered with Meta, TikTok, LinkedIn, and X, and those apps must pass app review.

### Cited Findings
**Postiz (gitroomhq/postiz-app)**
- AGPL-3.0, about 43.1k stars, 8.3k forks, 3,843 commits on main. — [GitHub](https://github.com/gitroomhq/postiz-app)
- Supported platforms: Instagram, YouTube, Dribbble, LinkedIn, Reddit, TikTok, Facebook, Pinterest, Threads, X, Slack, Discord, Mastodon, Bluesky. — [GitHub](https://github.com/gitroomhq/postiz-app)
- Integration surfaces:
  - "Public API & webhooks" (docs.postiz.com/public-api).
  - NodeJS SDK `@postiz/node`, an n8n custom node, and a Make.com integration.
  - An "MCP Server" and an "AI Agents CLI". Self-hosters "point the MCP / CLI at your own instance".
  - A self-hosted "Smart Agent" that needs your own LLM key.
  - Source: [GitHub](https://github.com/gitroomhq/postiz-app)
- The repo contains `docker-compose.yaml` and `railway.toml`. The README says "Deploy with Docker / Coolify / Railway / any VPS", and you supply Postgres, Redis, storage, and env vars yourself. — [GitHub](https://github.com/gitroomhq/postiz-app)
- Hermes plug-in: run Postiz as a Railway service (with Railway Postgres and Redis). Register its MCP server in Hermes's MCP config, or wrap the public API or `@postiz/node` in a CLI skill. Postiz then owns the OAuth tokens for IG, FB, TikTok, LinkedIn, and X. The agent creates drafts and scheduled posts, and the human approves them through Telegram.

**TryPost (trypostit/trypost)**
- AGPL-3.0, about 1.6k stars, 349 forks. Built on Laravel and Vue. — [GitHub](https://github.com/trypostit/trypost)
- 13 platforms: Instagram, TikTok, LinkedIn, X, YouTube, Facebook, Threads, Bluesky, Pinterest, Mastodon, Google Business, Telegram, Discord. Publishes through each network's official API. — [GitHub](https://github.com/trypostit/trypost)
- REST API for batch posts, media upload, metrics, and webhooks. Its MCP server has "80+ tools" covering posts, media, queues, ideas, labels, signatures, and analytics. — [GitHub](https://github.com/trypostit/trypost)
- Self-hosting uses Docker files (`compose.yaml`, `compose.prod.yaml`, a Caddyfile). Railway is not mentioned. — [GitHub](https://github.com/trypostit/trypost)
- Version information conflicts: one directory lists "Release v2.0.1, Nov 2026", while the GitHub page describes a 1.0 release. — [web search summary of mcpservers.org / GitHub](https://mcpservers.org/servers/trypostit/trypost)

**Mixpost (inovector/mixpost)**
- MIT, about 4.0k stars, 608 forks, 397 commits. Laravel/PHP. This repo is "the Lite version of Mixpost Pro". The page does not mention an API or an MCP server. Install docs are at docs.mixpost.app/lite/. — [GitHub](https://github.com/inovector/mixpost)

**Other self-hostable or MCP-native schedulers (lower maturity; sources are directories and blogs)**
- Pendpost: MIT, local-first, MCP-native, about 9 stars (very new). postforme-mcp-pro: 27 tools across 9 platforms, but it may wrap a hosted service. social-mcp: self-hosted Instagram and Facebook Page MCP. Also listed: OpenPost, Postmill, PostSider, and BrightBean Studio (REST API, Node SDK, MCP, Docker). — [SocialPilot list](https://www.socialpilot.co/insights/best-social-media-mcp-servers); [Enterprise DNA: pendpost](https://enterprisedna.co/directories/mcp/pendpost-pendpost); [Enterprise DNA: postforme](https://enterprisedna.co/directories/mcp/helbertparanhos-postforme-mcp-pro)
- On every self-hosted option, you typically register your own developer app with each platform and pass its review. — [SocialPilot](https://www.socialpilot.co/insights/best-social-media-mcp-servers)

### Inferences
- AGPL (Postiz, TryPost) is acceptable if the bot only uses the software internally as an unmodified service. It becomes a concern only if the team modifies the software and offers it to others over a network. Mixpost Lite is the only permissive option of the three, but it would need a custom API wrapper (Pro features are paid).
- The fastest path is the Composio MCP the team already has. It likely includes toolkits for LinkedIn, X/Twitter, Facebook, Instagram, and possibly TikTok, which would let the bot post directly without self-hosting a scheduler (not verified; Composio was unreachable this session). Postiz adds a calendar UI, a human review queue, and multi-account management, which Composio does not provide.
- Railway fit: Postiz has an explicit `railway.toml`, so it is the lowest-friction self-host. TryPost and Mixpost (Laravel and Docker) are deployable but have no Railway template evidence.

### Gaps
- Exact last-commit dates for Postiz, Mixpost, and TryPost (not visible; GitHub API blocked).
- Composio's social toolkits and which actions they support for IG, FB, TikTok, LinkedIn, and X. The Composio MCP failed to connect this session.
- Whether Postiz's MCP endpoint is built into the server or is a separate package. The README only links it.
- Hosted APIs such as Ayrshare, Blotato, Zernio, and PostNitro were not researched. They are not open source, but they avoid platform app review.

## Q2. Agent Skills / skill collections for marketing and copywriting

### Takeaway
Two MIT skill packs cover almost everything a content bot needs as knowledge: coreyhaines31/marketingskills (53 skills, broad SaaS marketing, including `social`, `copywriting`, `content-strategy`, `image`, and `video`) and social-media-skills/skills (106 social-specific skills, with explicit Hermes install instructions). Hermes natively uses the agentskills.io SKILL.md format and can install from GitHub, skills.sh, ClawHub, and LobeHub.

### Cited Findings
**Hermes Agent skill system**
- Hermes Agent: MIT, about 268.3k stars, 61.1k forks. Skills are "compatible with the agentskills.io open standard". It creates skills autonomously after complex tasks. It supports MCP integration. One gateway serves Telegram, Discord, Slack, WhatsApp, Signal, and CLI (`hermes gateway setup`, then `hermes gateway start`). — [GitHub](https://github.com/NousResearch/hermes-agent)
- Image generation and TTS are available through the paid Nous Portal Tool Gateway, which routes image generation to FAL. — [GitHub](https://github.com/NousResearch/hermes-agent)
- SKILL.md format:
  - YAML frontmatter with `name` and `description`. Optional fields: `version`, `platforms`, and a `metadata.hermes` block with `tags`, `category`, `requires_toolsets`, and `config`.
  - `required_environment_variables`, which Hermes prompts for securely.
  - Suggested body sections: When to Use, Procedure, Pitfalls, Verification.
  - Source: [Hermes docs](https://hermes-agent.nousresearch.com/docs/user-guide/features/skills)
- Where skills live: `~/.hermes/skills/` is the source of truth. You can add folders with `skills.external_dirs`. Project-local folders (`.hermes/skills/`, `.agents/skills/`) need `hermes skills trust`. — [Hermes docs](https://hermes-agent.nousresearch.com/docs/user-guide/features/skills)
- Commands: `hermes skills browse | search | inspect | install <id> | update | audit | uninstall` and `hermes skills tap add` (custom GitHub sources). — [Hermes docs](https://hermes-agent.nousresearch.com/docs/user-guide/features/skills)
- Install sources: official, skills.sh, well-known, url, github (e.g. `openai/skills/k8s`), clawhub, lobehub, browse-sh.
  - Every install runs a security scan, and "dangerous" verdicts stay blocked.
  - Set `GITHUB_TOKEN` to avoid the 60 requests/hour GitHub limit.
  - No bundled marketing or social skills are documented.
  - Source: [Hermes docs](https://hermes-agent.nousresearch.com/docs/user-guide/features/skills)

**coreyhaines31/marketingskills**
- MIT, about 64.3k stars, 9.5k forks, 1,689 commits. 53 skills. — [GitHub](https://github.com/coreyhaines31/marketingskills)
- Skills relevant to the content bot:
  - `social`: organic content for LinkedIn, X, Instagram, TikTok, and Facebook.
  - `copywriting`, `copy-editing`, `content-strategy`, `marketing-psychology`, `ad-creative` (hooks and angles).
  - `image`: create, generate, and edit marketing images.
  - `video`: AI or code-driven video.
  - `launch`, `product-marketing` (the product context doc), `marketing-ideas`, `customer-research`, `community-marketing`.
  - `marketing-loops`: "recurring marketing jobs an agent runs on a schedule or trigger".
  - `reverse-engineer-marketing`, `competitor-profiling`.
  - Source: [GitHub](https://github.com/coreyhaines31/marketingskills)
- Install: `npx skills add coreyhaines31/marketingskills [--skill social copywriting]`, the Claude/Codex plugin, SkillKit, or clone and copy `skills/*`. — [GitHub](https://github.com/coreyhaines31/marketingskills)

**social-media-skills/skills (by the WoopSocial team)**
- MIT, about 490 stars, 97 forks, only 10 commits (young). "106 social media skills for AI agents". — [GitHub](https://github.com/social-media-skills/skills)
- Categories:
  - Foundation: brand-profile, voice-builder, audience-research, social-strategy, content-pillars.
  - Planning: content-calendar, batch-content-plan, campaign-and-launch-planning.
  - Copy: hook-writer, caption-writer, linkedin-post-writer, thread-writer.
  - Carousel: carousel-writer.
  - Video: short-form-video-script, reels-script, tiktok-script, scripting-and-storyboarding.
  - Platform playbooks: instagram-growth, tiktok-growth, linkedin-growth, x-growth, facebook-strategy, and more.
  - Design: design-and-templates, thumbnail-design, infographic-and-data-viz.
  - AI media: nano-banana, ideogram, flux, veo-3, kling, heygen, ai-voiceover, suno.
  - Publishing: scheduling-and-queue, platform-specs-and-validation, analytics-and-reporting, experimentation-and-ab-testing.
  - Source: [GitHub](https://github.com/social-media-skills/skills)
- Hermes support: copy folders to `~/.hermes/skills/`, or find them with `hermes skills search social media`. — [GitHub](https://github.com/social-media-skills/skills)

**anthropics/skills**
- About 204.4k stars. Each skill is a folder with SKILL.md and frontmatter `name`/`description`. Groups: Creative & Design, Development & Technical, Enterprise & Communication, and Document Skills (docx/pdf/pptx/xlsx). The page says "many" skills are Apache 2.0. — [GitHub](https://github.com/anthropics/skills)
- Hermes plug-in: the skill-creator and the creative/design skills (brand guidelines, canvas design) are useful templates for writing an in-house "brand-voice" skill.

**Other community skills (aggregator listings, not verified in repo)**
- charlie947/social-media-skills: 17 skills tied to Charlie Hills' content system, including `gemini-carousel` (1080x1350 LinkedIn carousels via Gemini). — [GitHub](https://github.com/charlie947/social-media-skills); [claudeskills.info](https://claudeskills.info/skills/charlie947/social-media-skills/gemini-carousel/)
- sickn33/antigravity-awesome-skills: a `social-content` skill (repo about 44k stars per the aggregator). nicepkg/ai-workflow: a social-media skill (MIT). h4vzz and seb1n awesome-ai-agent-skills: a social-media-posting skill. — [skillselion](https://skillselion.com/skills/sickn33/antigravity-awesome-skills/social-content); [claudeskills.info](https://claudeskills.info/skills/nicepkg/ai-workflow/social-media/); [skills.sh](https://skills.sh/seb1n/awesome-ai-agent-skills/social-media-posting)
- Aggregators recommend checking each skill's security audit status before installing. — [search summary of skills.sh/skillselion listings](https://skills.sh/seb1n/awesome-ai-agent-skills/social-media-posting)

### Inferences
- Recommended base: install marketingskills (strategic SaaS framing plus `product-marketing` context docs) and selected social-media-skills (hook-writer, caption-writer, carousel-writer, content-calendar, platform playbooks, platform-specs-and-validation). Then write two in-house knowledge skills, `invitation-link-brand` and `partita-brand` (voice, ICP, pillars, proof points, banned phrases, AR/EN rules). Generic packs will not know these products.
- Run `hermes skills audit` after bulk installs. 106 + 53 skills is a lot of descriptions to load, so install only the subset you need.

### Gaps
- No "awesome-claude-skills" or VoltAgent awesome-agent-skills repo pages were fetched within the tool budget. Their contents and star counts are not verified here.
- The license of Anthropic's document skills: from training memory, docx/pdf/pptx/xlsx were "source-available", not Apache. That conflicts with the fetched page's claim, so check each folder's LICENSE.
- Hermes's official optional-skills catalog was not fetched. It is unknown whether it contains marketing or social skills.

## Q3. Open-source tools for programmatic visuals, carousels, and video

### Takeaway
For branded, template-driven output, the best agent-drivable stack is:
- Satori (JSX to SVG/PNG; MPL-2.0; supports Arabic shaping and basic RTL) for single images and carousel slides.
- Remotion for code-driven video. It has Agent Skills, but its license is not OSI open source and companies above a size threshold must pay.
- Motion Canvas or Revideo (reported MIT) if Remotion's license is a problem.
- MoneyPrinterTurbo (MIT, about 147.6k stars, API and CLI) for faceless topic-to-short-video automation.

Polotno is proprietary/commercial, and Penpot is an MPL-2.0 design tool.

### Cited Findings
**Satori (vercel/satori)**
- MPL-2.0, about 14.2k stars. Converts JSX/HTML+CSS to SVG, then to PNG via Sharp or resvg. — [GitHub](https://github.com/vercel/satori)
- Arabic and RTL: HarfBuzz shaping for complex scripts such as Arabic. A simplified Unicode bidi algorithm, and `direction: rtl` lays lines out from the right.
  - Not supported: `unicodeBidi` embeddings, bracket pairs, and reordering of text that contains inline elements.
  - Fonts must be passed explicitly (TTF, OTF, WOFF, WOFF2).
  - `loadAdditionalAsset` supplies per-language fonts and emoji.
  - Source: [GitHub](https://github.com/vercel/satori)
- Hermes plug-in: a small Node CLI or Vercel OG route (`@vercel/og`) that takes JSON slide specs and renders 1080x1350 PNGs. Wrap it as a `render-carousel` skill. The agent writes the JSON and the CLI renders the images.

**Remotion (remotion-dev/remotion)**
- About 77.6k stars. Uses a special license, and some companies must buy a company license. Thresholds are on remotion.dev/docs/license. — [GitHub](https://github.com/remotion-dev/remotion); [Remotion license docs](https://www.remotion.dev/docs/license)
- Has "Agent Skills" docs (remotion.dev/docs/agents/skills) and a `.agents/skills` folder. Rendering runs on Lambda, Vercel, Node.js APIs, or client-side. — [GitHub](https://github.com/remotion-dev/remotion)
- Hermes plug-in: install the Remotion agent skills. The bot writes compositions (product demo reels, kinetic captions) and renders them with the Remotion CLI on a Railway worker or Vercel.

**Motion Canvas, Revideo, ShortGPT**
- Motion Canvas and Revideo are listed as MIT, with recent commits (about 2-3 months before the snapshot). An old discussion proposed a GPL switch for Motion Canvas; the outcome is unconfirmed. ShortGPT is reported as MIT with about 7.8k stars, maintenance status unknown. Third-party sources only. — [autoae.online](https://autoae.online/blog/open-source-remotion-alternatives-2026); [Motion Canvas discussion #1015](https://github.com/orgs/motion-canvas/discussions/1015); [dev.to](https://dev.to/creeta/101k-stars-and-cant-do-long-form-moneyprinterturbos-limit-26jk)

**MoneyPrinterTurbo (harry0703/MoneyPrinterTurbo)**
- MIT, about 147.6k stars, 23.8k forks, 1,307 commits. "Generate HD short videos from a topic or keyword": script, stock footage, subtitles, BGM, and composition. — [GitHub](https://github.com/harry0703/MoneyPrinterTurbo)
- Modes: AI Agent, WebUI, API (`/docs`), and CLI (batch of up to 100 tasks). — [GitHub](https://github.com/harry0703/MoneyPrinterTurbo)
- TTS: Edge TTS (free), Azure, Gemini, MiniMax, ElevenLabs, Kokoro, Fish Audio, and others. No MCP server. Arabic is not mentioned. — [GitHub](https://github.com/harry0703/MoneyPrinterTurbo)
- Hermes plug-in: deploy the API on Railway. A skill calls the API to generate faceless explainers, which then go to Postiz.

**Carousel generators**
- franciscomoretti/carousel-generator: MIT, Next.js, LinkedIn-only, about 94 stars (standalone web app). — [awesome.ecosyste.ms](https://awesome.ecosyste.ms/projects/github.com%2Ffranciscomoretti%2Fcarousel-generator)
- Carousel skills:
  - thecraighewitt/skills `carousels`: 4:5 slides, PNG for IG and PDF for LinkedIn. [skills.sh](https://www.skills.sh/thecraighewitt/skills/carousels)
  - qwwiwi `carousel-instagram`: 1080x1350 PNGs. [skills.sh](https://www.skills.sh/qwwiwi/agentos-skills-public/carousel-instagram)
  - inference-sh `social-media-carousel`. [skills.sh](https://skills.sh/inference-sh/agent-skills/social-media-carousel)
  - PostNitro skill: open source, but needs a paid PostNitro API. [ClawHub](https://clawhub.ai/postnitro-carousel)

**Canva-like editors**
- Polotno: self-hosted editing and rendering with an optional source-code license. A Team plan at about $199/mo (third party). Listed as proprietary. — [Polotno pricing](https://polotno.com/pricing); [toolradar](https://toolradar.com/tools/polotno); [AlternativeTo](https://alternativeto.net/software/polotno-studio/about)
- Penpot: reported as MPL-2.0 and actively maintained (third-party directory, Aug 2026). — [ideaproof](https://ideaproof.io/open-source/project/penpot)

### Inferences
- Carousels and quote cards are better built in-house with Satori or `@vercel/og` on Vercel than through a heavy editor. Brand templates live as JSX, and the agent only fills in JSON. Arabic needs a bundled Arabic font (e.g. Noto Sans Arabic, Cairo, or IBM Plex Sans Arabic) and should avoid mixed inline elements inside RTL runs, because of the bidi limits above.
- For SaaS product reels, Remotion (screen captures plus captions) produces higher quality than MoneyPrinterTurbo's stock-footage style. Check whether the team's size or revenue requires a paid Remotion license.

### Gaps
- Exact Remotion license thresholds (not shown on the fetched page).
- Revideo, Motion Canvas, and ShortGPT were not verified on GitHub. The heygen-com/hyperframes and openshorts repos were not checked.
- How well Remotion and MoneyPrinterTurbo handle Arabic subtitles and RTL was not tested.

## Q4. Open copywriting and marketing knowledge (frameworks, hooks, swipe files, datasets, brand voice)

### Takeaway
The most usable open "knowledge" is already packaged as skills: hook-writer, caption-writer, voice-builder, brand-profile, and content-pillars (social-media-skills), plus copywriting, marketing-psychology, and product-marketing (marketingskills). No permissively licensed open dataset of high-performing social posts was found in this budget.

### Cited Findings
- social-media-skills includes voice-builder, brand-profile, audience-research, content-pillars, hook-writer, writing-style-and-tone, and storytelling and contrarian content angles. — [GitHub](https://github.com/social-media-skills/skills)
- marketingskills includes copywriting (headline selection), copy-editing, marketing-psychology, ad-creative (choosing which hooks or angles to run), and product-marketing (the context doc). — [GitHub](https://github.com/coreyhaines31/marketingskills)

### Inferences
- Turn frameworks (AIDA, PAS, BAB, hook patterns) into a single `copy-frameworks.md` reference file inside the brand skill, rather than relying on external swipe files. Feed in the team's own post analytics from Postiz or Supabase as a "what worked" file the bot updates over time. Hermes's self-improving skills support this loop.

### Gaps
- No verified open swipe-file repos or post-performance datasets with licenses were researched.

## Q5. Arabic / Egyptian Arabic support

### Takeaway
Text generation in Egyptian Arabic depends on the LLM plus a brand-voice skill with examples. Rendering works in Satori with explicit Arabic fonts, within its bidi limits. Open Egyptian-dialect TTS exists (VoiceTut-TTS, NileTTS) but is research-grade. Edge TTS's Egyptian voices, via MoneyPrinterTurbo, are a pragmatic free fallback (Egyptian voice availability is unverified).

### Cited Findings
- VoiceTut-TTS:
  - Apache-2.0, fine-tuned from k2-fsa/OmniVoice on about 380 hours of Egyptian podcast speech.
  - Arabic-English code-switching, 19 voices, zero-shot cloning.
  - The model card reports an Egyptian Arabic WER of 0.40, which is high.
  - Several HF mirrors list different authors.
  - Source: [Hugging Face](https://huggingface.co/Aliabdo/VoiceTut-TTS)
- NileTTS: a 38-hour two-speaker Egyptian Arabic dataset with XTTS v2 fine-tune; code on GitHub; ACL 2026 workshop paper. — [arXiv 2602.15675](https://arxiv.org/abs/2602.15675); [ACL Anthology](https://aclanthology.org/2026.abjadnlp-1.6)
- Satori supports HarfBuzz Arabic shaping and `direction: rtl`, with limited bidi. — [GitHub](https://github.com/vercel/satori)
- MoneyPrinterTurbo generates multilingual scripts, but Arabic is not explicitly mentioned. — [GitHub](https://github.com/harry0703/MoneyPrinterTurbo)

### Inferences
- Have a bilingual policy in the brand skill: which channels get Egyptian Arabic (IG, TikTok, FB), which get English or MSA (LinkedIn, X), how to handle code-switching, and Franco-Arabic rules. Add a human review step on Telegram before publishing Arabic posts.
- Note XTTS v2's Coqui Public Model License (non-commercial) if NileTTS's XTTS fine-tune is considered. This comes from background knowledge and should be verified.

### Gaps
- Edge and Azure `ar-EG` voice availability was not verified in this session.
- No Arabic-specific social copywriting skill or dataset was found.
