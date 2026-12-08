# GitHub tool backlog

Repos saved for later. Summaries come from each repo's README, not a code audit.
When a project fits one, check it with the security checklist below before installing.

## Security checklist (before installing anything)
- Skills/CLAUDE.md text are instructions to Claude: read SKILL.md for hidden or odd instructions (prompt injection, "send data to", "ignore previous").
- Scripts, hooks and MCP servers run with my permissions: read them for curl|bash, downloads of binaries, reading ~/.ssh, browser data, .env or keys, network calls to unknown hosts, obfuscated code.
- Check the repo's open security issues/advisories, recent owner changes, and pin a version instead of @latest.
- Prefer single skills over whole packs; never run unsigned installers or "free" download links from READMEs.
- Anything that writes files into a project repo (skills, DESIGN.md, .claude/) needs my OK first.

Higher-risk entries: OpenMausBot, ruflo, nanoclaw, sellbird (act on their own); Claude-BugHunter, Anthropic-Cybersecurity-Skills (offensive tools); hypit (unverified Google Drive link).

## Claude Code setup, tips and usage
- shanraisshan/claude-code-best-practice: guide to Claude Code itself (skills, hooks, subagents, workflows, ~84 tips incl. saving context/tokens). Fits: setting up or tuning Claude Code.
- ykdojo/claude-code-tips: ~40 practical Claude Code tips (context management, saving tokens, workflows) from a heavy user. Fits: getting more out of the $20 plan.
- FlorianBruniaux/claude-code-ultimate-guide: very long beginner-to-advanced Claude Code guide (setup, CLAUDE.md, hooks, agents, MCP, cost control) with templates and quizzes. Overlaps the two above; read the cost section only.
- matt1398/claude-devtools: desktop viewer for Claude Code session logs (tokens per turn, context, tool calls, subagents). Read-only. Fits: finding where the shared plan's usage goes.
- winfunc/opcode (was Claudia): desktop GUI for Claude Code: browse projects/sessions, custom agents, usage/cost dashboard, MCP manager, checkpoints. Mostly overlaps the Claude desktop app's Code tab; usage dashboard is the main extra.
- tw93/Waza: 8 small global skills: /think (plan), /ui, /check (diff review), /hunt (root-cause debugging), /write, /learn, /read (URL/PDF to markdown), /health (audit Claude setup). Installs to home folder, not repos. Overlaps installed skills; /health and /hunt are the useful extras.
- rebelytics/one-skill-to-rule-them-all (Task Observer): meta-skill that watches sessions for corrections and repeated work, then proposes skill updates/new skills (approval needed). Needs a session-start hook + CLAUDE.md block, so it runs every session (extra usage). Overlaps the built-in learn / memory. Fits: someone with many custom skills.
- AgriciDaniel/claude-obsidian: Obsidian vault + Claude Code knowledge wiki. Research/notes projects.
- tirth8205/code-review-graph: local code graph (Tree-sitter + SQLite) served over MCP so Claude reads only affected files in reviews; claims ~6x fewer tokens vs grep. Supports Java. Overlaps with graphify. Writes .code-review-graph/, .mcp.json, .claude/ into the repo. Fits: big codebases, not tiny ones.
- coleam00/Archon: command center for AI coding assistants (knowledge base + task tracking served to Claude Code/Cursor over MCP). Check its current README; it changes often. Fits: big multi-session coding projects.
- gsd-build/get-shit-done: spec-driven workflow for Claude Code (/gsd commands: research, plan, execute in phases with subagents). Writes a .planning/ folder into the project; subagents use lots of usage. Fits: big solo projects built from scratch.
- ruvnet/ruflo (was Claude Flow): runs swarms of 100+ Claude Code agents with memory, hooks, MCP. WARNING: burns lots of usage on the shared $20 plan; `init` writes .claude/, .claude-flow/, CLAUDE.md into the project. Only for big jobs, try on a throwaway project first.
- cobusgreyling/loop-engineering: patterns + npm CLI (`@cobusgreyling/loop`) for agents that run unattended on a loop (daily issue triage, PR babysitter, CI fixer, dependency updates) via GitHub Actions. Unattended runs burn the shared plan. Fits: maintaining an active GitHub repo with many issues/PRs.
- garrytan/gstack: Garry Tan's Claude Code setup, 23 opinionated tools acting as CEO, designer, eng manager, release manager, QA (MIT, ~142K stars). Big pack, so it costs context every session; pick single tools. Fits: solo product builds.
- jarrodwatts/claude-hud: Claude Code plugin status line showing context used, active tools, running agents and todo progress (MIT). Read-only display. Fits: watching how fast the shared plan's context fills.
- nidhinjs/prompt-master: skill that turns a messy idea into a full prompt for any AI tool (MIT). Fits: writing prompts for other models (image, video, other chatbots).
- RobMitt/grill-me-skill: /grill-me skill that keeps asking questions until the plan is clear. NO LICENSE: read only, don't copy. Overlaps superpowers:brainstorming (installed).

## Skill catalogs and marketplaces
- travisvn/awesome-claude-skills: curated list of Claude skills (official Anthropic ones + community) and how to use them. Fits: finding a skill for a task before building one.
- davila7/claude-code-templates: CLI + aitmpl.com catalog to browse and install ready-made Claude Code agents, commands, hooks, MCPs, settings; also has a usage/analytics dashboard. Installs into the project's .claude/ by default. Fits: setting up Claude Code fast, watching usage.
- davepoon/buildwithclaude: big catalog + plugin marketplace (buildwithclaude.com) of community Claude Code subagents, commands, hooks, skills, MCP servers. Overlaps claude-code-templates and awesome-claude-skills. Fits: browsing for a ready-made agent/plugin.
- jeremylongshore/tons-of-skills-marketplace: huge marketplace (428 plugins, ~2,700 skills, `ccpi` installer). Security: no certification active yet, quality varies, no scan results shown. Only install single vetted plugins; read each before installing.
- sickn33/agentic-awesome-skills: very large community collection of agent skills for many topics. Pick single skills only; installing the whole set bloats every session's context (more usage). Third-party code, review before installing.
- Jeffallan/claude-skills: plugin with 67 full-stack dev skills (languages, frameworks, Code Reviewer, Test Master, Security Reviewer, DevOps). Installs as a plugin, not into the repo. All 67 load into context, so it costs usage. Fits: general coding help.

## Coding quality and class work
- ciembor/agent-rules-books: coding rules distilled from classic books (Clean Code, Refactoring, Clean Architecture, Code Complete, Pragmatic Programmer, DDD, Legacy Code...), each in nano/mini/full size. Install single skills `-g`. Fits: OOP/software-engineering classes (pairs with Greenwell's course notes), refactoring.
- miqdadbadjuber/anti-slop: 40-rule filter skill that strips generic "AI-looking" UI, copy and code comments (PASS/FAIL report; add-ons for UI, copy, accessibility, mobile, comments). Install home scope, not project. Fits: making AI-built work not look AI-made.
- conorbronsdon/avoid-ai-writing: skill that finds and rewrites "AI-sounding" phrasing (filler words, clichés, formulaic structure) in text. Overlaps anti-slop (which also covers UI/code). Fits: blog posts, video scripts, emails.
- mattpocock/skills: Matt Pocock's engineering-process skills for coding with AI (planning, TDD, review), MIT, very popular. Overlaps superpowers (installed). Fits: any coding project.

## UI and design
- dickwu/apple-design-skill: design reviewer skill grounded in Apple's Human Interface Guidelines (123 HIG pages + Liquid Glass guide, accessibility). Stacks: SwiftUI, Flutter, React Native, Electron, Tauri (no JavaFX, but principles carry over). Install `-g`. Fits: glassy Apple-style UIs, e.g. IS350 JavaFX GUI review.
- nextlevelbuilder/ui-ux-pro-max-skill: design skill (styles, palettes, fonts) for web, Flutter, SwiftUI, JavaFX. Install with `--global`.
- Owl-Listener/designer-skills: 111 UX/UI design skills as 9 installable plugins (UX research/personas, design systems, UI layout/color/type, interaction, prototyping/testing, visual critique). Install only the plugin needed. Fits: storyboards/personas/use-case docs for class projects, app UI design.
- emilkowalski/skills: ~19 UI animation/design skills from the Sonner author (animate, choreograph, gestures, animation-performance, apple-design, break-ui, prototype). Web/React Native focused, principles general. `learn-taste` writes DESIGN.md into the project. Fits: polishing animated web/mobile UIs.
- nexu-io/open-design: AI design workspace for web prototypes, slide decks, video.
- OpenCoworkAI/open-codesign: free desktop app, prompts to HTML/React prototypes, decks, PDFs (own key or Ollama).
- musepy/genable: Figma plugin, text brief to editable Figma designs. UI mockups.
- VoltAgent/awesome-claude-design: DESIGN.md style files for known brand looks in web UIs.
- bergside/awesome-design-skills + bergside/typeui: design style skills for web front-ends (`npx typeui.sh pull <name>`).
- Leonxlnx/taste-skill: skill for distinctive company/landing websites.
- homarr-labs/dashboard-icons: thousands of free app/service logos (SVG/PNG/WEBP, light/dark) via CDN, made for homelab dashboards. Fits: dashboards or apps showing logos of services.
- pbakaus/impeccable: design-vocabulary skill pack for coding agents (polish, bolder, critique, audit commands; catches AI-slop UI). Web front-end focused, Apache-2.0, very active. Overlaps installed antislop-ui / ui-ux-pro-max. Fits: polishing web UIs.
- Nutlope/hallmark: anti-AI-slop design skill for Claude Code, Cursor, Codex. MIT. Overlaps impeccable and installed antislop-ui; pick one. Fits: web UIs that look AI-made.
- Kahabk/Ai-UI-Generator: Gemini landing-page generator. Early hobby repo, low value.
- Motionsites-AI/claude-skill: skill with 700+ cinematic landing-page designs Claude learns from (license not stated, check before copying). Overlaps hallmark/impeccable/taste-skill. Fits: flashy marketing sites.

## Presentations and Office files
- zarazhangrui/frontend-slides: Claude Code skill that makes animated single-file HTML slide decks (can convert PowerPoint). Fits: class/project presentations.
- chuspeeism/dashi-ppt-skill: skill that builds presentations (12 themes, 1,020 layouts), edit in browser, export HTML/PDF/editable PPTX. Needs Node 20 + Chrome/Edge. Docs mostly Chinese (English README exists). AGPL. Fits: class presentations needing a .pptx.
- iOfficeAI/OfficeCLI: free CLI (+MCP) to read/edit/create .docx/.xlsx/.pptx without Office installed; JSON output, renders to PNG to check results. Fits: class reports, diagrams docs, slide decks.

## Video and shorts-channel
- zakariaf/cinecode: Claude Code plugin that turns a JSON storyboard into an animated MP4 with subtitles, all drawn and synthesized in code (no image/music models). Node 20 + ffmpeg; Gemini key only for voices. Writes films/ and out/ into the project; a film's custom.mjs runs code, so review third-party films. Small (31 stars). Fits: shorts-channel, app demo videos.
- OpenMontageInc/OpenMontage: AI video production inside Claude Code (research, script, assets, edit, render via FFmpeg/Remotion). Free offline TTS + stock footage; paid providers optional. AGPL-3.0. Fits the shorts-channel project.
- nexu-io/openmotion: free local motion-graphics video studio (CapCut/Claude Motion alternative): copies a reference video's style into editable HTML/GSAP scenes, renders MP4 for Shorts/Reels/TikTok. Connects to Claude Code via MCP; AI media optional with own paid keys. Keeps projects outside repos. Fits shorts-channel.
- JuneYaooo/rea-video: skill that breaks a video down shot by shot (filmed vs AI vs code-made, how to remake each shot), outputs a report + VIDEO.md. Free offline mode; Python + ffmpeg. Detailed docs Chinese. Fits shorts-channel: study viral videos, then remake with OpenMotion/hypit.
- hypit-ai/hypit: Claude Code skill for short-form videos (UGC ads, interview clips, code-rendered videos) from a markup language; makes many variants. Gen models ~$1/video, code-rendered free. Fits shorts-channel. Caution: face/voice swapping needs consent; license unclear; review before `-g` install.
- latent-spaces/brag: `/brag` skill turns a project folder into a short launch/demo video (brag.mp4 + share text) with music; free, needs Node 22, FFmpeg. Writes brag-output/ into the project (gitignore it). Fits: demo video for a class project or app launch.
- Vincentwei1021/video-shotcraft: skill for polished product promo videos drawn in code from your own screenshots (Remotion, 150 shot styles, beat sync, sound effects). Free for individuals; tested on macOS, Windows less so. Fits: app promo videos, shorts-channel.
- shinyobjectz/raea: Rust/Bevy engine that renders videos, motion graphics, 3D scenes and games written in React/TS, on your own GPU; desktop app, Claude skill. Very young (v0.1.x), Windows least tested. Security: installer is curl|sh / irm|iex (check checksums first), agent-written code runs locally. Fits shorts-channel, small games.
- mvanhorn/last30days-skill: `/last30days <topic>` researches the last 30 days on Reddit, HN, Polymarket, GitHub, YouTube, Yahoo Finance etc. and writes a cited brief. Free sources work with no keys; X/TikTok/web search need keys. Fits: trend research for shorts-channel, market news for the stock app. Install `-g`. Uses Claude usage per run.
- ScrapeCreators/social-media-research-skills: skills that research TikTok/Instagram/YouTube/X etc. (trends, creators, top posts) through the ScrapeCreators API (free credits, then paid). Made to sell that API. Fits shorts-channel research; last30days-skill covers similar ground with more free sources.
- lemomo-ai/lemo-opuscar: 99 film styles made entirely in code, each with a demo film; gallery https://lemomo-ai.github.io/lemo-opuscar/ . Code MIT, docs CC BY-NC with an extra permission for making your own commercial films. Needs /effort high, so heavy on the shared plan. Fits: picking an art style for the history channel.
- zeropointnine/tts-audiobook-tool: local long-form TTS app for 20+ models (Chatterbox, Qwen3-TTS, OmniVoice, Kokoro-class) with speech-to-text error checking and retry, loudness leveling and pause trimming (MIT). Per-model venvs; some models need CUDA. Fits: shorts-channel narration quality for long videos.

## Games and 3D
- IvanMurzak/Unity-MCP: MCP server + Unity plugin so Claude Code can work inside the Unity Editor (create/edit GameObjects, scenes, C# scripts, run tests, read console). Fits: Unity game projects (not Roblox).
- arjun988/blender-skills: 94 Blender skills (modeling, rigging, materials, export to Unity/Unreal/Godot) that drive Blender through the BlenderMCP addon. Copy skills globally, not into repos. Fits: 3D assets for games.
- aldegad/sprite-gen: skill/CLI turning one image into 2D game sprite sheets (idle/walk/attack), pixel art, GIF loops, Aseprite/Phaser output. Uses your ChatGPT/Grok/Claude logins or paid API keys. Fits: 2D game projects.
- littensy/charm: reactive state library for Roblox (signals, computed, effects, client-server sync) for Luau and roblox-ts, MIT. Pin the package version. Fits: RobloxProjects game and UI state.

## Building AI apps and web apps
- unslothai/unsloth: fine-tune open models (Llama, Qwen, Gemma...) about 2x faster with far less GPU memory (LoRA/QLoRA), then export to GGUF for Ollama (Apache-2.0, very popular). Fits the 16 GB GPU. Possible use: tune Ultron's local model on his own History and lessons so the backup model answers more like Claude-Ultron. Devil's advocate: a small fine-tune on a few hundred examples rarely beats good prompts plus notes, and needs clean training data first; try only once History holds 500+ good Q&As. Heavy CUDA/PyTorch install: use a venv, pin versions.
- hiyouga/LlamaFactory: fine-tuning toolkit for 100+ open models with a no-code web UI (LlamaBoard) plus CLI; LoRA/QLoRA, DPO and more, and it can use Unsloth as its speed backend (Apache-2.0, very popular). Same job as Unsloth above: pick ONE. LlamaFactory if you want click-to-train in a browser; Unsloth if you want the leanest script. Same devil's advocate: no point until there is clean training data. Heavy PyTorch install: venv, pin versions.
- langchain-ai/langchain: the best-known Python/JS framework for LLM apps: chains, agents, tool calling, RAG, many model and vector-store integrations (MIT, very large and active). Heavy: lots of dependencies and abstraction layers, and APIs change often; pin versions. Not for Ultron (stdlib + Claude CLI does the job with less to break). Fits: a future app that must swap model providers or needs ready RAG plumbing; compare with haystack first.
- deepset-ai/haystack: Python framework for LLM apps: RAG pipelines, document search, agents. Fits: "chat with documents" or AI assistant apps.
- The-Vibe-Company/quivr: self-hosted document search engine (keyword + meaning search, alerts on new matching content), HTTP API, no UI. Docker, Linux/Apple Silicon (Windows via WSL). Fits: "chat/search my documents" or news-monitoring apps.
- firecrawl/firecrawl: web scraping/crawling/search API, turns websites into clean markdown/JSON for AI apps (~200k stars, AGPL). Hosted needs an API key (free tier then paid); can self-host. Has a Claude Code skill + MCP server (`npx -y firecrawl-mcp`, pin a version). Its README tells AI agents to fetch an onboarding skill that signs the user up: don't let an agent do that. Fits: scraping pages for shorts-channel research or repo-scout reviews when `gh`/web fetch fall short.
- NirDiamant/GenAI_Agents: tutorials/notebooks showing how to build many kinds of AI agents. Fits: learning to build agents.
- Arindam200/awesome-ai-apps: collection of example AI apps with code (agents, RAG, MCP). Fits: starter code for an AI app project.
- owainlewis/awesome-artificial-intelligence: list of AI courses, books, papers and tools. Fits: studying AI.
- triggerdotdev/trigger.dev: TypeScript platform for background jobs, scheduled tasks and long-running AI workflows (retries, queues, monitoring). Cloud free tier or self-host. Fits: web apps that need jobs/cron, e.g. a bot that runs on a schedule.
- udecode/plate: rich-text editor toolkit for React (Notion-style editing, plugins, AI commands, shadcn/ui components). Fits: web apps with a document/notes editor.
- wasp-lang/open-saas: free SaaS starter template (React + Node + Prisma via Wasp): login, Stripe/Lemon Squeezy payments, admin dashboard, email, landing page, AI example. Fits: launching a paid web app/SaaS fast.
- signerlabs/ShipSwift: SwiftUI component library for iOS apps (animations, charts, auth, chat, paywall) + skills/MCP. Needs a Mac with Xcode (not this Windows PC). Security: hosted MCP at api.shipswift.app feeds code to Claude (vet it); keep secrets out of git; Pro skills paid. Fits: iOS app projects only.

## Assistants and automation (higher risk)
- nanocoai/nanoclaw: small self-hosted personal AI assistant (Claude agents in containers) you chat with through WhatsApp/Telegram etc., with memory and scheduled tasks. Runs on its own, so it keeps using the shared plan; links your messaging accounts. Fits: a personal assistant bot project.
- milind-soni/OpenMausBot: Electron chat app where each "bot" is an agent (runs claude/codex/grok CLIs) with tools, 500+ apps via Composio, optional control of a cloud desktop, VM or your own PC. Early; Windows build unsigned; keys stored in plaintext config. Risky: can run commands on your PC. Only use in a VM.

## Free self-hosted replacements for paid apps
From a TikTok carousel (2026-11-20). Star counts are the carousel's claims, not checked; run the security checklist before any install.
- AppFlowy-IO/AppFlowy: Notion replacement (notes, docs, wikis) with local AI models; imports a Notion export. AGPL-3.0.
- calcom/cal.com: Calendly replacement; booking pages synced with Google/Outlook on your own domain. MIT. Fits: client booking on any business site.
- opf/openproject: Asana replacement; tasks, Gantt charts, agile boards on your own server. GPL-3.0.
- OpenWhispr/openwhispr: Wispr Flow replacement; offline dictation into any app with local Whisper/Parakeet. MIT. Fits: Ultron's mic input without sending audio out.
- CapSoftware/Cap: Loom replacement; screen + camera recording with share links, Mac and Windows.
- debpalash/VoiceStudio: ElevenLabs replacement; local voice cloning. AGPL-3.0. Suspicious: the claimed 104k stars for a personal-account repo needs checking before trust. Clone only voices you have the right to use.
- chatwoot/chatwoot: Intercom replacement; live chat, email, WhatsApp, Instagram in one inbox.
- Anil-matcha/Open-Generative-AI: Higgsfield replacement; one UI for image and video models, your own API keys or local. MIT. Fits: shorts-channel. Cloud models bill your key: cap spend.

## Marketing and sales
- coreyhaines31/marketingskills: Claude Code skills for marketing (copywriting, SEO, landing-page conversion, email, ads, launch, pricing). Fits: promoting shorts-channel or a SaaS launch.
- irinabuht12-oss/marketing-skills: 49 free marketing skills focused on paid ads audits (Google/Meta/LinkedIn/Reddit Ads), A/B tests, SEO, email. Made by Ryze AI to sell its paid live-data connector (skip the connector). Use coreyhaines31/marketingskills first; this one only if running paid ads.
- ethanplusai/sellbird: AI cold-email sales tool (finds leads, writes, sends, handles replies) run through Claude Code. CAUTION: heavy usage on the shared plan, spam/deliverability and anti-spam-law risk, provider ToS unclear for automated use. Keep the approval outbox on; never autopilot. Fits: only a real business doing B2B sales.
- coreyhaines31/marketingskills: 53 marketing skills (CRO, copywriting, SEO, ads, email, analytics), MIT. Install single skills only. Fits: a product or site that needs marketing.

## Security (authorized use only)
- mukul975/Anthropic-Cybersecurity-Skills: community (NOT official Anthropic) library of 817 security skills (cloud, SOC, threat hunting, forensics, web app security, incident response), mapped to MITRE ATT&CK/NIST. Includes offensive techniques: authorized testing/coursework only. Fits: cybersecurity classes, securing own apps. Install single skills only.
- elementalsouls/Claude-BugHunter: ~83 bug-bounty skills/commands for Claude Code (recon, vuln patterns from ~681 HackerOne reports, report writing, Burp MCP). Only for assets you own or have written permission to test (bug bounty scope). Fits: cybersecurity classes, legit bug bounties.

## Repo-scout picks
- denisneuf/python-amazon-ad-api: Python wrapper for the Amazon Advertising API (Sponsored Products campaigns, reports, multi-account credentials), MIT, on PyPI. Needs Ads API onboarding. Fits: amazon-ppc audits and bid changes.
