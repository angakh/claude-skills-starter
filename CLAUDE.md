# Claude Skills Starter - Project Memory

This repository contains a collection of reusable slash commands (skills) for Claude Code that automate common development workflows.

## Project Structure

This project uses a **dual-file architecture**:

```
.claude/
└── commands/
    ├── test.md              ← Command definitions (Claude Code recognizes these)
    ├── quality.md
    ├── commit.md
    └── scripts/
        ├── test.sh          ← Bash implementations (your logic here)
        ├── quality.sh
        └── commit.sh
```

## Common Commands

### Testing and Quality
- `npm test` - Run tests (not applicable - this is a bash-only project)
- `bash .claude/commands/scripts/test.sh` - Test the test command script
- `bash .claude/commands/scripts/quality.sh` - Run quality checks
- `bash .claude/commands/scripts/update-docs.sh` - Update documentation

### Git Workflow
- All commands are in `.claude/commands/scripts/`
- Scripts are designed to be run via slash commands: `/test`, `/quality`, `/commit`, etc.
- Scripts can also be run directly: `bash .claude/commands/scripts/test.sh`

## Code Style

### Bash Scripts
- Use `#!/bin/bash` shebang
- Include usage comments at the top
- Use `set -e` for fail-fast behavior
- Always include a customization block at the top:
  ```bash
  # ============================================
  # CUSTOMIZE THESE FOR YOUR PROJECT
  # ============================================
  VARIABLE_NAME="default_value"
  # ============================================
  ```
- Use descriptive variable names in SCREAMING_SNAKE_CASE
- Add comments explaining complex logic
- Use `echo` for user-facing messages with emoji prefixes (🧪, ✅, ❌, ⚠️, 📊)
- Prefer explicit over implicit (e.g., `[ "$VAR" = true ]` not `[ $VAR ]`)

### Markdown Files
- Command definitions in `.claude/commands/*.md` use YAML frontmatter
- Required fields: `description`, `allowed-tools`
- Optional fields: `argument-hint`
- Keep descriptions concise (one line)
- Body should explain what the script does and how to use it

### Documentation
- README.md - Project overview and quick start
- CUSTOMIZING.md - Detailed customization guide
- SKILLS.md - Comprehensive documentation for each command
- Each command should be documented in SKILLS.md with:
  - Description
  - When to Use
  - Example Invocation
  - Example Output
  - What to Customize
  - Multi-Agent Use Case (if applicable)

## Workflow

### Adding a New Command
1. Create `.claude/commands/new-command.md` with YAML frontmatter
2. Create `.claude/commands/scripts/new-command.sh` with implementation
3. Make script executable: `chmod +x .claude/commands/scripts/new-command.sh`
4. Test the script: `bash .claude/commands/scripts/new-command.sh`
5. Run `/update-docs` to update documentation
6. Add detailed documentation to SKILLS.md

### Modifying Existing Commands
1. Edit the bash script in `.claude/commands/scripts/`
2. Test your changes
3. Update SKILLS.md if behavior changed significantly
4. Run `/update-docs` to sync README and other docs

### Testing Changes
- Test scripts directly: `bash .claude/commands/scripts/script-name.sh`
- Test via Claude Code: `/command-name`
- Verify documentation is accurate after changes

## Important Notes

- **This is a template repository** - Users fork and customize for their needs
- **Cross-platform support** - Scripts work on macOS, Linux, and Windows (Git Bash)
- **No external dependencies** - Pure bash with graceful fallbacks
- **Auto-detection** - Scripts detect project type (Node.js, Python, Go, Rust)
- **Customization-first** - Every script has a clear customization block
- **Documentation-driven** - Keep docs in sync with code

## Repository Etiquette

- Keep scripts focused on one task
- Maintain backward compatibility when possible
- Update documentation when changing behavior
- Test on multiple platforms before committing
- Use conventional commit messages: `feat:`, `fix:`, `docs:`, `refactor:`

## Common Pitfalls

- Don't hardcode paths - use relative paths or variables
- Don't assume tools are installed - check with `command -v`
- Don't use bash-specific features without checking shell
- Don't modify `.md` files when you only need to change behavior (edit `.sh` instead)
- Don't forget to update SKILLS.md when adding new commands

## When Working on This Project

- If adding a new command, follow the dual-file architecture pattern
- If modifying documentation, run `/update-docs` to ensure consistency
- If changing script behavior, update the customization block comments
- If fixing bugs, consider if other scripts have the same issue
- Always test scripts both directly and via Claude Code slash commands

