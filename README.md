# AI projects

I'm Wasim, a Robotics & Automation Engineer (AGV/AMR) at STILL Materials Handling UK. I'm also doing two things with AI: **learning AI** (how LLMs, RAG, evals and machine learning actually work) and **building with AI** (making real software with AI coding agents).

This repo explains the projects I've built that way: what each one does, how it works, and which tools it uses. The diagrams are my own. **There is no private code here.** Verso and the AI short-video pipeline live in private repos. The only open-source part so far is [versovoice-obsidian](https://github.com/wasg99/versovoice-obsidian).

All of these were built with AI coding agents (mainly Claude Code). I directed the work, set the rules and checks, and reviewed and merged the results. I'm now learning the code underneath, part by part.

| Project | What it is | Status |
| --- | --- | --- |
| [Verso](#verso-ai-linkedin-ghostwriter) | AI LinkedIn ghostwriter (RAG, Claude, Next.js) | Paused since Nov 2026 |
| [AI short-video pipeline](#ai-short-video-pipeline) | AI agents that research, script, voice and render short videos | Running since Oct 2026 |
| [AI coding setup](#ai-coding-setup-overnight-agent-github-pull-requests-and-telegram) | Overnight agent that opens pull requests; I merge by hand | Running since Nov 2026 |
| [WIN EPC website](#win-epc-solar-website-personal-practice-project) | Personal practice project: learning to build a website with AI | Done, Jun 2026 |

---

## Verso: AI LinkedIn ghostwriter

A solo-built SaaS that writes LinkedIn posts from a user's own documents, notes and past posts, and refuses to state a fact it can't source. It ran with live Stripe billing (verified end to end) and has been paused since November 2026.

![How Verso writes your posts](images/verso-how-it-works.png)

- Retrieval-augmented generation (RAG) over a private, encrypted knowledge base (PostgreSQL 16 + pgvector, Voyage embeddings), plus live web research.
- Claude Opus, Sonnet and Haiku routed per task. Every paid AI call is metered to the cent, with spend ceilings per plan.
- Multi-tenant security: Postgres Row-Level Security and AES-256-GCM encryption at rest.
- Admin "Mission Control" console with watchdogs, Sentry monitoring, and a Chrome extension.
- Stack: Next.js 16, React 19, strict TypeScript, Drizzle ORM, Better Auth, Tailwind v4, Vercel + Neon, Stripe.
- About 60k lines of code across 490 TypeScript files, 60 API routes and 36 database migrations.
- Open-source part: the [Obsidian plugin](https://github.com/wasg99/versovoice-obsidian) that turns notes in your vault into post drafts.

![What each tool does in Verso](images/verso-tech-explained.png)

---

## AI short-video pipeline

An automated short-video factory running two channels. AI researches a topic, writes and critiques the script, voices it, renders animated 3D video in code, checks it and posts it.

![How AI agents make a short video](images/ai-shorts-pipeline.png)

- Claude Opus, Sonnet and Haiku assigned per step; ElevenLabs voice; whisper.cpp word-level timing for synced captions.
- Rendering with Remotion and three.js, finished with ffmpeg; Python tooling on a dedicated Linux machine.
- Quality controls: two sources per factual claim (one primary), fresh-context AI critics that never review their own work, automated plan checks and -14 LUFS loudness targets.
- Human approval gates: I pick the topic, approve each video and approve any rule change.
- October to December 2026: 182 videos logged, 660+ written production rules and 180+ audits.

![One dashboard to run the video factory (illustration, example numbers)](images/ai-shorts-control-room.png)

![What each tool does in ai-shorts](images/ai-shorts-tech-explained.png)

---

## AI coding setup: overnight agent, GitHub pull requests and Telegram

My personal AI-assisted development setup, built around VS Code and Claude Code.

![An AI night shift that can't merge](images/ai-setup-night-shift.png)

- Notes live in a plain markdown Obsidian vault in a private git repo, uploaded to NotebookLM for reading and research.
- A scheduled GitHub Actions night shift picks one task, works on it and opens a pull request.
- Before it may open a pull request it must pass typecheck, the full test suite and the linter. If any of the three fails, it opens nothing.
- It can never merge: there is no merge step, and I merge every pull request by hand. It is also fenced out of interface code, database migrations, workflow files and dependencies.
- A free-tier model does the read-only file lookups. On the real 129-file repo, 11 small calls found 26 of 26 targets in 8.5 seconds with no false positives, where one large call found 73% and invented a file.
- Telegram: I get a message when a pull request opens, and a morning brief at 08:00.
- Lessons so far: a task that shipped twice (fixed by closing the task inside the same pull request) and a 25-turn limit that stopped work mid-task (raised to 120).
- Three merged pull requests so far, all test coverage. Extra running cost: $0.

![What each tool does in my setup](images/ai-setup-tech-explained.png)

---

## WIN EPC solar website (personal practice project)

A personal project to learn how to build a complete website with AI agents: an 11-page English and Italian site for a utility-scale solar EPC business, live at [win-epc.com](https://win-epc.com).

![How I built a website with AI agents](images/win-ai-workflow.png)

- Built in plain HTML, CSS and JavaScript with GSAP animation, deployed on Netlify.
- Took the accessibility audit score from 92 to 100, using a custom WCAG contrast checker.
- Self-hosted fonts and a design system of 24 tokens.

![Everything I used, and why](images/win-tech-stack.png)

![What each tool does in my practice website](images/win-tech-explained.png)

---

📫 [LinkedIn](https://www.linkedin.com/in/wasimasghar-eng) · [GitHub profile](https://github.com/wasg99)
