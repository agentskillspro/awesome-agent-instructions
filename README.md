# Awesome Agent Instructions

A curated list of formats, tools and research for agent instruction files: AGENTS.md, CLAUDE.md, GEMINI.md, Cursor rules, Copilot instructions and their relatives.

Coding agents read a plain-text file in the repository before they start work: `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `.cursor/rules`, `.github/copilot-instructions.md` and others. The file tells the agent how to build and test the project, which conventions to follow and what to avoid. These files are now part of the codebase, so they have the same problems as code: each agent wants its own format, the files drift out of date when the code changes, and nobody reviews them. This list collects the formats and official documentation, tools that generate and keep one set of instructions in sync across agents, linters and CI checks for instruction files, reference collections, and the research on whether these files help. It does not cover Agent Skills (`SKILL.md`); see [awesome-agent-skill-tooling](https://github.com/agentskillspro/awesome-agent-skill-tooling) for those.

Entries are ordered alphabetically within each section. Entries marked "(maintained by the list authors)" are projects by the maintainers of this list, and entries marked "(maintained by the list authors' affiliates)" come from organisations run by the same people; see [Disclosure](#disclosure).

## Contents

- [Formats and official documentation](#formats-and-official-documentation)
- [Generators and sync tools](#generators-and-sync-tools)
- [Linters and CI checks](#linters-and-ci-checks)
- [Reference collections](#reference-collections)
- [Research](#research)
- [Related lists](#related-lists)

## Formats and official documentation

- [AGENTS.md](https://github.com/agentsmd/agents.md) - Open, vendor-neutral format for guiding coding agents with a Markdown file at the root of a repository, and the source of agents.md.
- [Claude Code memory (CLAUDE.md)](https://code.claude.com/docs/en/memory) - Anthropic documentation for CLAUDE.md files, how Claude Code loads them from the user, project and subdirectory levels, and imports.
- [Codex and AGENTS.md](https://developers.openai.com/codex/guides/agents-md) - OpenAI documentation for how Codex discovers and merges AGENTS.md files.
- [Cursor rules](https://cursor.com/docs/context/rules) - Cursor documentation for project rules in `.cursor/rules`, user rules and AGENTS.md support.
- [Gemini CLI context files (GEMINI.md)](https://github.com/google-gemini/gemini-cli/blob/main/docs/cli/gemini-md.md) - Gemini CLI documentation for GEMINI.md context files and how they are loaded hierarchically.
- [GitHub Copilot repository instructions](https://docs.github.com/en/copilot/how-tos/configure-custom-instructions/add-repository-instructions) - GitHub documentation for `.github/copilot-instructions.md`, path-specific instruction files and AGENTS.md support in Copilot.
- [Kiro steering](https://kiro.dev/docs/steering/) - Kiro documentation for steering files that give the agent persistent project knowledge.
- [Windsurf memories and rules](https://docs.windsurf.com/windsurf/cascade/memories) - Windsurf documentation for Rules in `.windsurf/rules/` and the `.windsurfrules` file, and Memories that Cascade saves from conversations.

## Generators and sync tools

- [ai-rules](https://github.com/block/ai-rules) - Block's tool for managing rules, commands and skills for several coding agents from one source.
- [ai-rulez](https://github.com/Goldziher/ai-rulez) - Tool for authoring, generating and validating agent rules, skills and MCP configuration for many coding agents from one definition.
- [faf-cli](https://github.com/Wolfe-Jam/faf-cli) - CLI that keeps a repository's agent context in one typed file and writes AGENTS.md, CLAUDE.md, GEMINI.md and .cursorrules from it.
- [LynxPrompt](https://github.com/GeiserX/LynxPrompt) - Self-hosted platform and CLI for generating, storing and sharing AI coding tool rules and configuration files.
- [Ruler](https://github.com/intellectronica/ruler) - Applies one set of rules to every coding agent by writing each agent's instruction file from a single source.
- [rulesync](https://github.com/dyoshikawa/rulesync) - CLI that generates and syncs rules, commands and other configuration for many coding agents from one set of files.
- [Spec Kit](https://github.com/github/spec-kit) - GitHub's toolkit for spec-driven development that sets up a project's agent instruction and specification files.
- [vibe-rules](https://github.com/FutureExcited/vibe-rules) - CLI for saving, loading and distributing AI rules across editors and coding agents.

## Linters and CI checks

- [blogus](https://github.com/agentskillspro/blogus) - Locks the prompts, SKILL.md files, AGENTS.md and LLM calls a repository ships and fails CI when they change without review (maintained by the list authors).
- [ctxlint](https://github.com/YawLabs/ctxlint) - Linter for agent context files such as CLAUDE.md and AGENTS.md that checks them against the codebase for stale paths and wrong commands.
- [harness-eval](https://github.com/redhat-community-ai-tools/harness-eval) - Lints, reviews and security-audits a coding agent harness, including its instruction files, skills, hooks and MCP configuration.

## Reference collections

- [agent-rules](https://github.com/lirantal/agent-rules) - Rules and instructions for agentic coding tools such as Cursor, Claude Code, Gemini CLI and Cline.
- [agentic-coding](https://github.com/sammcj/agentic-coding) - Rules, templates and instruction files for agentic coding tools.
- [ai-prompts](https://github.com/instructa/ai-prompts) - Collection of prompts and rule files for Cursor, Cline, Windsurf and GitHub Copilot.
- [Awesome Copilot](https://github.com/github/awesome-copilot) - GitHub's community collection of custom instructions, prompts and agents for GitHub Copilot.
- [awesome-cursorrules](https://github.com/PatrickJS/awesome-cursorrules) - Large collection of Cursor rule files for different languages and frameworks.

## Research

- [Do Context Files Help Coding Agents? A Two-Agent Ablation Study on Real Repositories](https://arxiv.org/abs/2607.27250) - Paper (2026) that measures how much repository context files change the results of two coding agents.
- [Do They Do as They Are Told? Investigating Coding Agents' Adherence to Explicit Instructions in Context Files](https://arxiv.org/abs/2611.13709) - Paper (2026) that tests how often coding agents follow explicit rules written in context files.
- [Evaluating AGENTS.md: Are Repository-Level Context Files Helpful for Coding Agents?](https://arxiv.org/abs/2602.11988) - Paper (2026) that evaluates whether AGENTS.md files improve coding agent performance.
- [Stale Instruction Files Override the Code in Coding Agents: A One-Sentence Fix](https://arxiv.org/abs/2610.30571) - Paper (2026) showing that out-of-date instruction files mislead agents, with a simple mitigation.
- [Toward an Evidence-Based Template for Agent Instruction Files: An Empirical Study of Adoption, Consistency, and Maintenance](https://arxiv.org/abs/2611.02383) - Paper (2026) that studies the adoption, consistency and maintenance of instruction files and proposes a template.
- [When "Do Not" Is Not Deny: Security Rules in CLAUDE.md vs Built-In Controls](https://arxiv.org/abs/2608.23550) - Paper (2026) comparing security rules written in CLAUDE.md with Claude Code's built-in permission controls.
- [When Instruction Files Go Stale: Documentation Debt and Hidden Cost in Coding Agents](https://arxiv.org/abs/2611.09802) - Paper (2026) on the cost of instruction files that fall behind the code.

## Related lists

- [awesome-agent-skill-tooling](https://github.com/agentskillspro/awesome-agent-skill-tooling) - Tools for building, checking and distributing Agent Skills (maintained by the list authors).
- [awesome-agents-md](https://github.com/Ischca/awesome-agents-md) - Real-world AGENTS.md files, templates and guides.
- [awesome-claude-md](https://github.com/josix/awesome-claude-md) - Example CLAUDE.md files from public projects.
- [awesome-llm-testing](https://github.com/goodput-dev/awesome-llm-testing) - Tools for testing LLM applications (maintained by the list authors' affiliates).
- [awesome-prompt-languages](https://github.com/agentskillspro/awesome-prompt-languages) - Prompt languages, file formats and structured generation tools (maintained by the list authors).

## Disclosure

Entries marked "(maintained by the list authors)" are maintained by agentskillspro, which also maintains this list. Entries marked "(maintained by the list authors' affiliates)" are maintained by other organisations run by the same people. All of them are held to the same inclusion criteria as every other entry and are not given priority in ordering.

## Contributing

Contributions are welcome. Please read the [contribution guidelines](CONTRIBUTING.md) first.

## License

To the extent possible under law, the contributors have waived all copyright and related rights to this list under [CC0-1.0](https://creativecommons.org/publicdomain/zero/1.0/). Linked projects keep their own licences.
