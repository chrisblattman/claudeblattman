---
description: People, guides and tools that shaped this site, with practical resources for professionals and additional material for researchers.
---
# Resources and Influences

A curated collection of the resources, tools, and reference implementations that shaped this project. Each entry includes a brief summary of what's useful and why I found it worth your time.

Thanks to [Anup Malani](https://www.law.uchicago.edu/faculty/malani) for being my first tutor on the basics — he's the one who got me started with Claude Code and showed me what was possible.

---

## Reference Implementations

These are the projects and posts that most influenced how I built my system. If you want to see how other people are doing this, start here.

<h3 id="aniket-panjwani">Aniket Panjwani — AI Economist</h3>

Aniket's advice has been an important influence on how I use AI. His [guide to agentic coding](https://aieconomist.io/guides/agentic-coding-for-economists) covers working with agents, organizing project context and improving recurring workflows. Its examples focus on economists, but many of the habits apply more broadly.

[Aniket Me](https://github.com/chrisblattman/claudeblattman/blob/main/skills/aniket-me/README.md) is a skill I developed to apply his public advice to the work you give your agent. It includes links to the original sources and works with Claude Code and Codex. It is an independent adaptation, not Aniket himself or an endorsement by him.

<h3 id="boris-tane-how-i-use-claude-code">Boris Tane — How I Use Claude Code</h3>

[:octicons-link-external-16: boristane.com](https://boristane.com/blog/how-i-use-claude-code/)

A developer's opinionated workflow with Claude Code. The Research → Plan → Annotate → Implement structure he describes became the backbone of how I think about multi-step tasks. His use of persistent markdown files as shared state between Claude and the user directly influenced my CLAUDE.md approach. Well-written and confident — one of the first posts that made me think this was more than a toy.

<h3 id="pedro-santanna-claude-code-my-workflow">Pedro Sant'Anna — Claude Code My Workflow</h3>

[:octicons-link-external-16: psantanna.com](https://psantanna.com/claude-code-my-workflow/)

The closest thing to what I'm building, but for econometrics. Pedro is an academic (economics) who built an ambitious system with 10 agents and 19 commands. His MEMORY.md pattern for persistent learning across sessions was an early influence. His research-specific slash commands showed me what was possible. Fair warning: the complexity can be overwhelming for beginners — I deliberately kept my system simpler.

<h3 id="mike-murchison-claude-chief-of-staff">Mike Murchison — Claude Chief of Staff</h3>

[:octicons-link-external-16: GitHub](https://github.com/mimurchison/claude-chief-of-staff)

A four-pillar structure (Communicate, Learn, Deepen Relationships, Achieve Goals) for using Claude as an executive assistant. The Goals.yaml as a single source of truth, the `/gm` morning briefing command, and the idea of CLAUDE.md as "your AI operating system" all shaped my approach. My `/morning-brief` and `/checkin` skills descend directly from this repo.

<h3 id="dave-killeen-dex">Dave Killeen — Dex</h3>

[:octicons-link-external-16: GitHub](https://github.com/davekilleen/Dex)

An extension of Murchison's Chief of Staff pattern that adds structured pillars (`pillars.yaml`), session learnings capture, and usage logging. If Murchison's repo is the architecture, Dex is the operational layer. I used it alongside the original when designing my session capture (`/done`) and goal alignment (`/goals-review`) skills. Discovered February 2026.

<h3 id="obie-fernandez-building-a-personal-cto-operating-system">Obie Fernandez — Building a Personal CTO Operating System</h3>

[:octicons-link-external-16: Medium](https://obie.medium.com/building-a-personal-cto-operating-system-with-claude-code-b3fb9c4933c7)

A real workflow where Claude Code acts as an EA for a CTO: managing priorities, shipping work, and maintaining an operational cadence. What's useful here isn't the CTO-specific parts — it's the pattern of encoding your daily rhythm into skills so Claude runs your system instead of you running Claude. The "operating system" framing influenced how I think about the whole EA layer.

<h3 id="chris-wiles-claude-code-showcase">Chris Wiles — Claude Code Showcase</h3>

[:octicons-link-external-16: GitHub](https://github.com/ChrisWiles/claude-code-showcase)

A full example of a `.claude/` directory structure with hooks, skills, agents, commands, and GitHub workflows. If you want to see what a well-organized Claude Code project looks like before building your own, this is the best single reference. I used it as a structural template when organizing my own skills and hooks directories.

<h3 id="ethan-mollick-one-useful-thing">Ethan Mollick — One Useful Thing</h3>

[:octicons-link-external-16: oneusefulthing.org](https://www.oneusefulthing.org/)

Ethan's blog is the gold standard for writing about AI for non-technical professionals. His Models / Apps / Harnesses framework helped me think about where different tools fit. Key insight that stuck with me: "the shift from chatbot to agent is the most important change since ChatGPT launched." If you read one person on AI and work, make it Ethan.

---

## Official Documentation

<h3 id="claude-code">Claude Code</h3>

[:octicons-link-external-16: docs.anthropic.com](https://code.claude.com/docs/en/overview)

The official setup, configuration, and usage guide. Start here if you're installing Claude Code for the first time. Covers CLAUDE.md, MCP integrations, slash commands, and the permission model. The docs have improved significantly — they're now genuinely useful as a reference.

<h3 id="claude-code-best-practices">Claude Code Best Practices</h3>

[:octicons-link-external-16: code.claude.com](https://code.claude.com/docs/en/best-practices)

Anthropic's comprehensive best practices guide: context management, CLAUDE.md conventions, subagent patterns, parallel sessions, and common failure modes. If you read one official guide, make it this one.

<h3 id="anthropic-skills-repository">Anthropic Skills Repository</h3>

[:octicons-link-external-16: github.com/anthropics/skills](https://github.com/anthropics/skills)

Anthropic's official collection of example Agent Skills — the first-party reference for skill structure, YAML frontmatter conventions, and the `SKILL.md` format. Useful as a template when building your own.

<h3 id="anthropic-prompt-engineering-guide">Anthropic Prompt Engineering Guide</h3>

[:octicons-link-external-16: docs.anthropic.com](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering)

Anthropic's own guide to writing effective prompts. More technical than this site goes, but worth reading if you want to understand the mechanics. I adapted several patterns from here into my prompt formatting skills.

<h3 id="mcp-model-context-protocol">MCP (Model Context Protocol)</h3>

[:octicons-link-external-16: modelcontextprotocol.io](https://modelcontextprotocol.io/)

The protocol that lets Claude Code talk to Gmail, Google Calendar, Google Docs, and other services. Understanding MCP is essential if you want to build integrations beyond what I've packaged. The spec is well-documented; the ecosystem is growing fast.

<h3 id="mkdocs-material">MkDocs Material</h3>

[:octicons-link-external-16: squidfunk.github.io](https://squidfunk.github.io/mkdocs-material/)

The framework this site is built with. If you want to build something similar — a documentation site for your own tools or research — Material is the best option I've found. Free, well-maintained, and the configuration is all YAML (no JavaScript required).

---

## AI for Economists

This site focuses on project management, communication, and workflow automation. But the biggest wave of AI adoption in economics is around **data analysis, statistical coding, and empirical methods** — topics that go beyond the [data analysis example](workflows/data-analysis.md) on this site. These are the essential resources for that side of the work.

<h3 id="anton-korinek-generative-ai-for-economic-research">Anton Korinek — Generative AI for Economic Research</h3>

[:octicons-link-external-16: JEL Paper (AEA)](https://www.aeaweb.org/articles?id=10.1257/jel.20231736) · [:octicons-link-external-16: AI Agents Update (NBER, 2025)](https://www.nber.org/papers/w34202) · [:octicons-link-external-16: Substack](https://genaiforecon.substack.com)

The authoritative academic treatment. Korinek's 2023 *Journal of Economic Literature* paper identifies six use case domains for LLMs in economics (ideation, writing, background research, data analysis, coding, mathematical derivations) and has been updated twice — most recently with an NBER working paper on AI agents for autonomous literature reviews, econometric coding, and data analysis. If you read one academic paper on this topic, make it this one.

<h3 id="scott-cunningham-mixtapetools">Scott Cunningham — MixtapeTools</h3>

[:octicons-link-external-16: GitHub](https://github.com/scunning1975/MixtapeTools) · [:octicons-link-external-16: Substack](https://causalinf.substack.com)

A GitHub repo of tools for coding, teaching, and presentations with AI assistance — includes a "Referee 2" audit protocol for verifying empirical code across R/Stata/Python, a PDF reading skill for parsing academic papers, and a CLAUDE.md template for Claude Code sessions. Cunningham (author of *Causal Inference: The Mixtape*) also writes regularly about AI and causal inference on Substack.

<h3 id="awesome-econ-ai-stuff">Awesome Econ AI Stuff</h3>

[:octicons-link-external-16: meleantonio.github.io](https://meleantonio.github.io/awesome-econ-ai-stuff/)

14+ curated AI skills across 7 categories (Analysis, Data, Theory, Writing, Communication, Literature, Ideation) designed for Claude Code, Cursor, and GitHub Copilot. Includes skills that automate DiD/IV/RD coding in Stata and LaTeX paper writing. The closest thing to a skill library specifically for empirical economists.

<h3 id="more-resources">More Resources</h3>

| Resource | Focus |
|----------|-------|
| [Jesse Lastunen — AI for Economists](https://sites.google.com/view/lastunen/ai-for-economists) | Worked prompt examples across Korinek's six domains, with real LLM outputs and usefulness ratings |
| [Guide2EconRA (GitHub)](https://github.com/Alalalalaki/Guide2EconRA) | Comprehensive resource collection for economics RAs — Python/R/Julia/Stata, causal inference, ML, reproducibility |
| [AEI — AI Tools for Economists](https://www.aei.org/technology-and-innovation/ai-tools-for-economists-and-policy-analysts/) | Practical tool comparison (ChatGPT, Claude, Gemini, NotebookLM, Cursor) written for policy economists |

Know a resource that should be here? [Send a quick note](mailto:claudeblattman+feedback@gmail.com?subject=AI%20for%20economists%20resource) — I'm always looking for what I've missed.

---

## Further Reading

Resources for thinking about AI in research and professional work more broadly.

| Resource | Why it's worth reading |
|----------|----------------------|
| [Simon Willison's Blog](https://simonwillison.net/) | The most technically literate and honest AI blog. Simon builds tools and explains what works without hype. |
| [Claude Code projects on GitHub](https://github.com/topics/claude-code) | Community projects, extensions, and configurations tagged with "claude-code" on GitHub. |
| [r/ClaudeAI](https://www.reddit.com/r/ClaudeAI/) | Active subreddit for Claude users. Good for troubleshooting and discovering new patterns. |
| [awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) | Curated index of Claude Code skills, hooks, slash commands, and CLAUDE.md patterns. The closest thing to a package manager catalog for the ecosystem. |
| [awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills) | 380+ curated skills from official dev teams (Anthropic, Vercel, Stripe, Cloudflare) and community. Cross-tool compatible. Quality-vetted. |
| [Claude Code Ultimate Guide](https://github.com/FlorianBruniaux/claude-code-ultimate-guide) | 20,000+ lines, 16 specialized guides, 41 diagrams. The most comprehensive community reference for Claude Code architecture and workflows. CC BY-SA 4.0 licensed. |
| [LangChain Executive AI Assistant](https://github.com/langchain-ai/executive-ai-assistant) | Production-ready Gmail-monitoring AI agent framework. Their "draft-only" pattern and human-in-the-loop review influenced how I built inbox triage. |

---

<h2 id="contributing">Contributing</h2>

Found a resource that should be here? Have a correction? [Send a suggestion](mailto:claudeblattman+feedback@gmail.com).
