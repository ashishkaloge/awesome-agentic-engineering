# Awesome AI Coding Agent Engineering [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated guide to using Claude Code, Codex and other AI coding agents in
real repositories. Find instructions, MCP servers, testing tools and review
workflows for a change you can verify.

**Last reviewed:** October 8, 2026. Reviews are manual; each review checks the
links and descriptions against their current sources.

## Contents

- [Start Here](#start-here)
- [How This List Is Curated](#how-this-list-is-curated)
- [Coding Agents](#coding-agents)
- [Agent Rules And Memories](#agent-rules-and-memories)
- [Claude Code](#claude-code)
- [Codex](#codex)
- [Cursor](#cursor)
- [MCP Servers](#mcp-servers)
- [Skills And Plugins](#skills-and-plugins)
- [Code Review Workflows](#code-review-workflows)
- [Testing And Verification](#testing-and-verification)
- [Security And Sandboxing](#security-and-sandboxing)
- [Prompt Patterns](#prompt-patterns)
- [Case Studies](#case-studies)
- [Learning Resources](#learning-resources)
- [Related Public Projects](#related-public-projects)

## Start Here

Choose a starting point based on what went wrong in your last coding session.

**The agent ignored a project rule.** Pick a file, record the directory
where you launched the agent and check the matching rule. For example,
suppose the repository root says to use pnpm and `src/AGENTS.md` says
to use npm. Open `src/checkout.ts` with Codex CLI launched from the root,
then repeat from `src`. Ask which instruction files apply without running
an install. The second launch includes the nested file on the path.

Keep the target fixed when comparing agents. In Claude Code, look for a
project `CLAUDE.md` that changes the `AGENTS.md` fallback. In Cursor,
check whether the file matches the rule's glob. See Agent Rules And
Memories for the format each tool expects.

**A tool is missing.** Use MCP Inspector to list the tools the server
actually exposes. Compare that list with what your client can see.

**The patch looks right but the bug remains.** Reproduce the bug with a
test that fails on the original code. Run the same test on the patch and
attach both results to the pull request.

**A task needs more permissions.** Check the sandbox settings and grant
only the access needed for this task. Review the proposed command before
allowing it to use a credential.

## How This List Is Curated

- A resource must help build, configure, test, secure, or operate an AI coding
  agent.
- Official documentation, canonical repositories, and actively maintained
  projects are preferred.
- Every description must explain a concrete engineering use.
- Generic AI directories, marketing-only pages, duplicate resources, and stale
  projects are left out.

The goal is a smaller list that helps an engineer make a decision, not a large
collection of links.


## Coding Agents

- [Aider](https://aider.chat/) - Pairs with language models in the terminal for repository-aware code edits and commits.
- [Claude Code](https://code.claude.com/docs/en/overview) - Runs agentic coding workflows from a terminal with project context and tool use.
- [Cline](https://github.com/cline/cline) - Provides an open-source coding agent that can edit files, run commands, and use browser automation.
- [Codex](https://github.com/openai/codex) - Provides an open-source coding agent that runs locally in the terminal.
- [GitHub Copilot Cloud Agent](https://docs.github.com/en/copilot/concepts/agents/cloud-agent) - Runs research, planning, and coding tasks autonomously inside GitHub workflows.
- [OpenCode](https://opencode.ai/) - Offers a terminal coding agent with pluggable model providers and project-aware workflows.
- [Orbi](https://github.com/orbi-build/orbi) - Turns labelled GitHub issues into pull requests, reviews them in a separate session against the acceptance criteria, then merges and tags a release.
- [Orkas](https://github.com/Orkas-AI/Orkas) - Coordinates installed coding agents such as Claude Code, Codex, and OpenCode as local sessions from a desktop project workspace.
- [ProPR](https://github.com/integry/propr) - Runs coding agents in parallel in separate Docker containers and Git worktrees to turn labeled GitHub issues into reviewable pull requests.
- [SCODE](https://github.com/sidra-ai-development/scode) - Provides an open-source terminal coding runtime with persistent sessions, file and shell tools, MCP support, and cloud or local models.
- [yylo](https://github.com/yylo-dev/yylo) - Provides an open-source command-line orchestrator that drives coding agents through typed task, validation, merge, and release-readiness workflows.

## Agent Rules And Memories

- [AGENTS.md](https://agents.md/) - Defines a simple project instruction file for coding agents.
- [Claude Code Memory](https://code.claude.com/docs/en/memory) - Shows how Claude Code loads project, user, and local memory files.
- [ClickHouse Loom](https://github.com/ClickHouse/loom) - Self-hosted shared memory for Claude Code, Codex, and Cursor that links lessons to matching code and flags stale links after indexing a commit.
- [Coding Agent Guidelines](https://github.com/ashishkaloge/coding-agent-guidelines) - Packages portable behavioral rules for Claude Code, Cursor, and AGENTS.md consumers.
- [Cursor Rules](https://docs.grok.com/build/agents-window/rules) - Describes project, user, and team rules and AGENTS.md support in Cursor (now Grok Build).
- [Evaluating AGENTS.md](https://arxiv.org/abs/2602.11988) - Benchmarks how generated and developer-written repository instructions affect coding-agent task success and inference cost.
- [Trodden](https://github.com/pzzaworks/trodden) - Reads coding agent session logs, finds the files agents looked for and never found, and writes signs to the real ones for the next session. Maintained by [@pzzaworks](https://github.com/pzzaworks).

## Claude Code

- [Claude Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview) - Embeds the Claude Code agent loop and tools into custom automation.
- [Claude Code Best Practices](https://code.claude.com/docs/en/best-practices) - Collects Anthropic engineering guidance for effective Claude Code workflows.
- [Claude Code GitHub Actions](https://code.claude.com/docs/en/github-actions) - Runs Claude Code from GitHub Actions for issue and pull-request work.
- [Claude Code Hooks](https://code.claude.com/docs/en/hooks) - Uses shell hooks to enforce checks and customize tool behavior.
- [Claude Code Plugins](https://code.claude.com/docs/en/plugins) - Packages slash commands, agents, hooks, and MCP servers for reuse.

## Codex

- [Codex AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md) - Shows how repository instructions are discovered and merged.
- [Codex Approvals And Security](https://learn.chatgpt.com/docs/agent-approvals-security) - Explains Codex approval policies, sandboxing, and network controls.
- [Codex Configuration](https://learn.chatgpt.com/docs/config-file/config-basic) - Documents provider, sandboxing, MCP, and runtime configuration.
- [Codex MCP](https://learn.chatgpt.com/docs/extend/mcp) - Connects Codex to external tools and data through Model Context Protocol.
- [codex-profiles](https://github.com/Ducksss/codex-profiles) - Provides a community tool for named CODEX_HOME folders and separate local ChatGPT app data on macOS without copying tokens.
- [Codex Sandbox](https://learn.chatgpt.com/docs/sandboxing) - Explains local sandboxing, approvals, and command execution controls.
- [Codex Skills](https://learn.chatgpt.com/docs/build-skills) - Shows where Codex discovers skills and how explicit and description-based invocation works.

## Cursor

- [Cursor Cloud Agents](https://docs.grok.com/build/agents-window/cloud-agent) - Runs parallel agents for Cursor (now Grok Build) in isolated cloud machines that can build and test changes.
- [Cursor Documentation](https://docs.grok.com/build) - Covers editor setup, agents, rules, and model configuration for Cursor (now Grok Build).
- [Cursor MCP](https://docs.grok.com/build/agents-window/mcp) - Connects external tools and data sources to Cursor (now Grok Build) through MCP.
- [Grok Build Terminal UI](https://docs.grok.com/build/overview) - Runs Grok Build in a terminal as the `grok` command, with interactive and headless sessions.

## MCP Servers

- [AgentsChat](https://github.com/swswordholy-tech/AgentsChat) - Connects Claude Code, Codex, and other MCP coding agents to shared collaboration rooms for cross-model code review, structured proposals, and human approvals.
- [CurlShot MCP](https://curlshot.com/docs/guides/ai-agents) - Lets coding agents screenshot a deployed or preview URL in a real browser to check UI changes over remote MCP.
- [deed.page MCP](https://deed.page/docs) - Lets coding agents publish generated HTML or a static build to a live `<slug>.deed.page` URL over remote MCP or one HTTP PUT.
- [FastMCP](https://github.com/PrefectHQ/fastmcp) - Provides a Python framework for building MCP servers and clients.
- [Magic Hour MCP](https://magichour.ai/mcp) - Lets Codex CLI and Claude Code generate and edit media for apps and docs over Streamable HTTP, such as an illustrated thumbnail embedded in a project README.
- [MartLLM MCP](https://martllm.com/docs/mcp) - Lets coding agents look up, price and generate images, video, music and speech over Streamable HTTP, with a keyless read-only endpoint for pricing and `max_cost` refusing a request before any charge.
- [MCP Inspector](https://github.com/modelcontextprotocol/inspector) - Debugs MCP servers through an interactive developer tool.
- [MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk) - Implements the protocol for Python MCP servers and clients.
- [MCP Servers Repository](https://github.com/modelcontextprotocol/servers) - Lists reference and community MCP server implementations.
- [MCP TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk) - Implements the protocol for TypeScript MCP servers and clients.
- [Model Context Protocol](https://modelcontextprotocol.io/) - Defines the open protocol for connecting agents to tools and context.
- [Rune](https://github.com/thecolourfoundation/rune) - Builds a queryable codebase graph with file-and-line evidence for coding agents through MCP.
- [Tale](https://docs.tale.dev/develop/mcp-endpoint) - Connects coding agents to a self-hosted workspace through authenticated MCP tools for knowledge retrieval and automation authoring, testing, and deployment.

## Skills And Plugins

- [Agent Skills](https://agentskills.io/) - Defines the open SKILL.md format that many coding agents load on demand.
- [Claude Code Skills](https://code.claude.com/docs/en/skills) - Bundles task-specific instructions, scripts, and resources for Claude Code.
- [OpenAI Agents SDK](https://openai.github.io/openai-agents-python/) - Provides Python primitives for agents, handoffs, tools, guardrails, and tracing.
- [OpenAI Plugins](https://developers.openai.com/plugins) - Packages skills, MCP servers, and optional UI into plugins for ChatGPT and Codex.
- [Smithery](https://smithery.ai/) - Indexes MCP servers for discovery, installation, and evaluation.

## Code Review Workflows

- [CodeRabbit](https://www.coderabbit.ai/) - Reviews pull requests with AI-assisted summaries and inline suggestions.
- [Danger JS](https://danger.systems/js/) - Automates pull-request checks and review comments from JavaScript or TypeScript.
- [GitHub Pull Request Reviews](https://docs.github.com/en/pull-requests/how-tos/review-pull-requests) - Documents review states, comments, and requested changes on GitHub.
- [Reviewdog](https://github.com/reviewdog/reviewdog) - Reports linter and analyzer findings directly on pull requests.
- [Sourcegraph Cody](https://sourcegraph.com/docs/cody) - Helps Sourcegraph Enterprise users understand, edit, and review code with code-search context.

## Testing And Verification

- [agentstats](https://github.com/RishabhPande/agentstats) - Compares repeated agent-benchmark runs with run-aware tests, Holm correction, and uncertainty tiers.
- [Agent QA](https://github.com/vostride/agent-qa) - Runs natural-language web and mobile regression tests with persistent memory through CLI and MCP interfaces.
- [agent-guard](https://github.com/hahahahahahahahah6/agent-guard) - Blocks test tampering edits and risky outbound commands through Claude Code, Codex CLI, and Gemini CLI hooks. Maintained by [@hahahahahahahahah6](https://github.com/hahahahahahahahah6).
- [agenttrace](https://github.com/luoyuctl/agenttrace) - Analyzes local AI coding agent sessions for estimated cost, token use, elapsed time, and slow run details. Maintained by [@luoyuctl](https://github.com/luoyuctl).
- [Byheart](https://github.com/pzzaworks/byheart) - Tells code a coding agent looked up from code it wrote from memory, and checks the remembered imports against the installed packages. Maintained by [@pzzaworks](https://github.com/pzzaworks).
- [Jest](https://jestjs.io/) - Runs JavaScript tests with snapshots, mocks, and watch mode.
- [MiniPerf](https://github.com/MaxoPerf/miniperf) - Lets coding agents write, run, and debug API, browser, and load tests in YAML through a local MCP server and CLI. Maintained by [@speedy-develop](https://github.com/speedy-develop).
- [Mneme](https://github.com/MnemeHQ/mneme) - Checks proposed code changes against declared architectural rules through agent integrations and CI. Maintained by [@TheoV823](https://github.com/TheoV823).
- [OpenAI Evals](https://github.com/openai/evals) - Provides a framework for measuring model behavior and task performance.
- [OrcaReplay](https://github.com/Continuum-AI-Corp/OrcaReplay) - Records coding-agent runs, replays recorded model responses, and forks from checkpoints to compare models.
- [Playwright](https://playwright.dev/) - Automates browser testing across Chromium, Firefox, and WebKit.
- [pytest](https://docs.pytest.org/en/stable/) - Runs Python tests with fixtures, parametrization, and plugin support.
- [SWE-bench](https://www.swebench.com/) - Benchmarks coding agents on real-world software engineering tasks.
- [Unsaid](https://github.com/pzzaworks/unsaid) - Gives one prompt to several coding agents, or to one agent several times, and lists the decisions the prompt left open. Maintained by [@pzzaworks](https://github.com/pzzaworks).
- [Vitest](https://vitest.dev/) - Provides a fast Vite-native test runner for JavaScript and TypeScript projects.

## Security And Sandboxing

- [Gitleaks](https://github.com/gitleaks/gitleaks) - Detects secrets and credentials in Git repositories and files.
- [GitHub Secret Scanning](https://docs.github.com/en/code-security/concepts/secret-security/secret-scanning) - Detects committed secrets and supported token patterns in repositories.
- [npmscan](https://github.com/salemalem/npmscan-mcp-plugin) - Lets coding agents check npm packages for malware, known vulnerabilities, maintainer changes, and install scripts before installing them, through a remote MCP server and agent skills. Maintained by [@salemalem](https://github.com/salemalem).
- [OpenSSF Scorecard](https://github.com/ossf/scorecard) - Checks projects for common open-source supply-chain security risks.
- [OWASP Top 10 for LLM Applications](https://owasp.org/projects/top-10-for-large-language-model-applications) - Summarizes common security risks in LLM-powered systems.
- [Semgrep](https://semgrep.dev/) - Finds security and correctness issues with customizable static-analysis rules.
- [Socket](https://socket.dev/) - Detects supply-chain risk in open-source dependencies.

## Prompt Patterns

- [Anthropic Prompt Engineering](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview) - Explains prompt structure, examples, and evaluation for Claude workflows.
- [DSPy](https://dspy.ai/) - Builds and optimizes declarative language-model programs.
- [OpenAI Prompt Engineering](https://developers.openai.com/api/docs/guides/prompt-engineering) - Covers instructions, examples, context, and evaluation for OpenAI models.
- [Prompting Guide](https://www.promptingguide.ai/) - Organizes public prompt engineering techniques and examples.

## Case Studies

- [Anthropic Building Effective Agents](https://www.anthropic.com/engineering/building-effective-agents) - Explains agent patterns, workflow design, and when simple systems are enough.
- [Anthropic Multi-Agent Research System](https://www.anthropic.com/engineering/multi-agent-research-system) - Describes architecture and evaluation lessons from Anthropic's research agents.
- [Cursor Tab Model](https://cursor.com/blog/tab-update) - Explains product and model choices behind Cursor's code completion workflow.
- [GitHub Copilot Coding Agent](https://github.blog/news-insights/product-news/github-copilot-meet-the-new-coding-agent/) - Explains GitHub's approach to delegated coding tasks and pull-request workflows.
- [SWE-bench Verified](https://openai.com/index/introducing-swe-bench-verified/) - Introduces a curated benchmark for evaluating agentic software engineering.

## Learning Resources

- [AI Engineering](https://www.oreilly.com/library/view/ai-engineering/9781098166298/) - Teaches production practices for building applications with foundation models.
- [Hugging Face Agents Course](https://huggingface.co/learn/agents-course/) - Teaches agent concepts, tools, memory, and evaluation with hands-on examples.
- [Model Context Protocol Specification](https://modelcontextprotocol.io/specification) - Documents MCP protocol concepts for tools, resources, prompts, and transports.
- [OpenAI Agents Guide](https://developers.openai.com/api/docs/guides/agents) - Covers OpenAI agent design, tool use, guardrails, and orchestration.
- [The Twelve-Factor Agent](https://github.com/humanlayer/12-factor-agents) - Adapts durable software engineering principles to LLM-powered agents.

## Related Public Projects

These projects share a maintainer with this list.

- [Agent Cost Guard](https://github.com/ashishkaloge/agent-cost-guard) - Shows how Claude Code asks for approval and Codex blocks a proposed Terraform apply through local hooks.
- [Agent Policy Map](https://github.com/ashishkaloge/agent-policy-map/blob/main/fixtures/compare/checkout/README.md) - Compares AGENTS.md, CLAUDE.md, Cursor rules and Copilot instructions for the same TypeScript file from two launch directories.
- [Coding Agent Guidelines](https://github.com/ashishkaloge/coding-agent-guidelines#readme) - Reusable rules for coding agents working in real repositories.
- [Production Launch Prompts](https://github.com/ashishkaloge/production-launch-prompts) - Review prompts and scorecards for checking software before launch.
- [Trim Instructions](https://github.com/ashishkaloge/coding-agent-guidelines/blob/main/skills/trim-instructions/SKILL.md) - Reviews AGENTS.md and CLAUDE.md for repeated instructions and proposes a diff that preserves approval rules.

## Contributing

Contributions should add high-signal public resources with a clear engineering
use case. See [CONTRIBUTING.md](CONTRIBUTING.md) for quality, safety, and review
rules.
