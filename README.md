# Claude Skills Starter

A curated collection of 13 slash commands (skills) for [Claude Code](https://claude.com/claude-code) that supercharge your development workflow. This is a **fork-and-customize template**, not a maintained package - copy what you need and adapt it to your project.

## What is This?

Claude Code supports custom slash commands (called "skills") that extend Claude's capabilities with project-specific workflows. This repository provides battle-tested skills that handle common development tasks: testing, quality checks, git workflows, dependency management, and more.

These skills are designed to work seamlessly with Claude's multi-agent capabilities, allowing you to run multiple operations in parallel (e.g., `/quality` while working on code, or checking `/overview` while investigating a bug).

## Who is This For?

- **Experienced Claude Code users** who want to level up their workflow automation
- **Teams** looking for standardized development commands
- **Newcomers** who want to learn by example how to write effective skills

## Quick Start

### macOS/Linux

1. **Copy the `.claude` folder to your project:**
   ```bash
   cp -r .claude /path/to/your/project/
   ```

2. **Make scripts executable:**
   ```bash
   chmod +x .claude/commands/scripts/*.sh
   ```

3. **Customize for your project:**
   - Edit the `CUSTOMIZE THESE FOR YOUR PROJECT` section in each script
   - See [CUSTOMIZING.md](CUSTOMIZING.md) for detailed guidance

4. **Use in Claude Code:**
   ```
   /test
   /quality
   /overview
   ```

### Windows

1. **Install Git Bash** (if not already installed):
   - Download from [git-scm.com](https://git-scm.com/download/win)
   - Or use WSL if you prefer

2. **Copy the `.claude` folder to your project:**
   ```bash
   # Using Git Bash or WSL:
   cp -r .claude /c/path/to/your/project/

   # Or using PowerShell:
   Copy-Item -Recurse .claude C:\path\to\your\project\

   # Or just drag and drop the .claude folder in Windows Explorer
   ```

3. **Scripts are ready to use** (no chmod needed on Windows)

4. **Customize for your project:**
   - Edit the `CUSTOMIZE THESE FOR YOUR PROJECT` section in each script
   - See [CUSTOMIZING.md](CUSTOMIZING.md) for detailed guidance

5. **Use in Claude Code:**
   ```
   /test
   /quality
   /overview
   ```

## Included Skills

| Command | Description |
|---------|-------------|
| `/clean` | Reset project to clean state (kill servers, clear caches) |
| `/commit` | Smart commit workflow with quality checks and auto-staging |
| `/deps` | Check outdated packages and security vulnerabilities |
| `/pr-create` | Create PR with auto-generated description from commits |
| `/pr-fetch` | Fetch PR branch locally, show diff, and run tests |
| `/quality` | Run lint, typecheck, and tests in sequence with fail-fast behavior |
| `/scaffold` | Generate boilerplate (components, APIs, tests, utils) |
| `/overview` | Pre-compute comprehensive project context (git, deps, coverage, builds) |
| `/test` | Auto-detect and run tests with coverage |
| `/update-docs` | Update documentation based on changes made to commands and project structure |
| `/verify` | Start dev server, run health checks, verify app is working |
| `/design-pipeline` | PRD → user stories → UX spec → interactive prototype → design review |

**Advanced variant:** `/pr-create-ga` - Create PR with GitHub Actions integration for automated review workflows

## How It Works

This repository uses a **dual-file architecture** for slash commands:

- **Markdown files** (`.claude/commands/*.md`) - Command definitions that Claude Code recognizes
- **Bash scripts** (`.claude/commands/scripts/*.sh`) - Implementation logic with your tested code

When you type `/test`, Claude reads `test.md` which instructs it to execute `scripts/test.sh`. This separation allows:

- ✅ **Claude Code compatibility** - Markdown files with YAML frontmatter are recognized as commands
- ✅ **Preserved logic** - Your bash scripts remain intact and testable
- ✅ **Easy customization** - Edit script configuration blocks without touching command definitions
- ✅ **Script reusability** - Scripts can call each other (e.g., `/commit` calls `/quality`)

## Documentation

- **[SKILLS.md](SKILLS.md)** - Detailed documentation for each skill including examples and multi-agent use cases
- **[CUSTOMIZING.md](CUSTOMIZING.md)** - Guide to customizing and creating your own skills

## Philosophy

This is a **template repository**, not a maintained package:

- **Fork and customize** - These skills are starting points, not finished products
- **No dependencies** - Pure bash scripts that work anywhere
- **No updates** - Once you copy these, they're yours to maintain
- **Learn by reading** - Each script is documented and follows consistent patterns

We intentionally keep this simple and self-contained so you can understand, modify, and maintain your own skills without external dependencies.

## Multi-Agent Workflows

These skills are designed to work with Claude's parallel agent execution. Examples:

- Run `/quality` in the background while Claude works on code changes
- Check `/status` while investigating a bug
- Run `/test` on one part while `/pr-create` prepares your PR

See [SKILLS.md](SKILLS.md) for specific multi-agent patterns for each skill.

## Requirements

Different skills have different requirements depending on your stack:

- **Git workflows** (`/commit`, `/pr-create`, `/pr-fetch`): Requires `gh` (GitHub CLI)
- **Node.js projects**: Works with npm, yarn, or pnpm
- **Python projects**: Works with pip, pytest
- **Go projects**: Works with standard Go tooling
- **Rust projects**: Works with Cargo

Skills gracefully detect what's available and provide helpful error messages when tools are missing.

## Contributing

This is a template repository - we're not accepting contributions for new skills. Instead:

1. Create your own skills
2. Share them with the community
3. Fork this repo and make it your own

If you find a bug in the existing skills, feel free to open an issue.

## License

MIT - Use freely, modify as needed, no attribution required.

## Acknowledgments

Built for the Claude Code community. These skills emerged from real-world usage patterns and common pain points in daily development workflows.

---

**Ready to supercharge your workflow?** Start with `/overview` to see your project at a glance, then explore the other skills as you need them.
