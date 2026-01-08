# Customizing Skills

A comprehensive guide to customizing existing skills and creating your own for Claude Code.

## Table of Contents

1. [Anatomy of a Well-Designed Skill](#anatomy-of-a-well-designed-skill)
2. [The Configuration Block Pattern](#the-configuration-block-pattern)
3. [Exit Codes and Error Handling](#exit-codes-and-error-handling)
4. [Visual Feedback Best Practices](#visual-feedback-best-practices)
5. [Customizing Existing Skills](#customizing-existing-skills)
6. [Creating New Skills](#creating-new-skills)
7. [Testing Your Skills](#testing-your-skills)
8. [Advanced Patterns](#advanced-patterns)

---

## Anatomy of a Well-Designed Skill

Every skill in this collection follows a consistent structure:

```bash
#!/bin/bash
# /<skill-name> - One line description
# Usage: /<skill-name> [arguments]

# ============================================
# CUSTOMIZE THESE FOR YOUR PROJECT
# ============================================
VARIABLE_NAME="default_value"
ANOTHER_SETTING=true
# ============================================

set -e  # Exit on error (use carefully)

echo "🚀 Starting <action>..."

# Main logic with clear step indicators
echo "Step 1/3: Doing first thing..."
# ... implementation ...

echo "Step 2/3: Doing second thing..."
# ... implementation ...

echo "Step 3/3: Doing final thing..."
# ... implementation ...

# Exit codes
if [ $? -eq 0 ]; then
    echo "✅ Success message"
    exit 0
else
    echo "❌ Failure message with actionable info"
    exit 1
fi
```

### Key Components

1. **Shebang and Header**: Clear description and usage
2. **Configuration Block**: All customizable values in one place
3. **Error Handling**: `set -e` for critical sections, explicit checks elsewhere
4. **Visual Feedback**: Emojis and step counters for clarity
5. **Exit Codes**: 0 for success, non-zero for failure

---

## Understanding the Command Structure

This repository uses a **dual-file architecture**:

```
.claude/
└── commands/
    ├── test.md              ← Markdown wrapper (Claude Code recognizes this)
    ├── quality.md           ← Markdown wrapper
    ├── commit.md            ← Markdown wrapper
    └── scripts/
        ├── test.sh          ← Bash implementation (your logic here)
        ├── quality.sh       ← Bash implementation
        └── commit.sh        ← Bash implementation
```

### How It Works

1. **You type:** `/test`
2. **Claude reads:** `.claude/commands/test.md`
3. **Claude executes:** `bash .claude/commands/scripts/test.sh`

### Why This Structure?

- **Compatibility**: Claude Code requires `.md` files with YAML frontmatter
- **Separation of Concerns**: Command definition (what) vs implementation (how)
- **Testability**: You can run scripts directly: `bash .claude/commands/scripts/test.sh`
- **Maintainability**: Edit configuration blocks in scripts without touching `.md` files

### Customizing Commands

To customize a command's behavior, edit the bash script in `.claude/commands/scripts/`:

```bash
# Example: .claude/commands/scripts/test.sh
# ============================================
# CUSTOMIZE THESE FOR YOUR PROJECT
# ============================================
COVERAGE_THRESHOLD=90  # Change this
TIMEOUT=600           # Or this
# ============================================
```

The markdown wrapper (`.claude/commands/test.md`) rarely needs changes unless you're modifying how arguments are passed.

---

## The Configuration Block Pattern

The configuration block is the heart of customization:

```bash
# ============================================
# CUSTOMIZE THESE FOR YOUR PROJECT
# ============================================
# Description of what this does
VARIABLE_NAME="default_value"

# Another setting
ENABLE_FEATURE=true

# Numeric values
TIMEOUT=300
THRESHOLD=80
# ============================================
```

### Best Practices

- **Group related settings** together
- **Use descriptive names** in SCREAMING_SNAKE_CASE
- **Provide sensible defaults** that work for most projects
- **Add comments** explaining non-obvious settings
- **Keep it at the top** for easy discovery

### Example: Customizing /test

```bash
# ============================================
# CUSTOMIZE THESE FOR YOUR PROJECT
# ============================================
COVERAGE_THRESHOLD=80  # Minimum coverage percentage
TIMEOUT=300           # Test timeout in seconds
# ============================================
```

To customize for your project:

```bash
# ============================================
# CUSTOMIZE THESE FOR YOUR PROJECT
# ============================================
COVERAGE_THRESHOLD=90  # We want higher coverage
TIMEOUT=600           # Our tests are slower
# ============================================
```

---

## Exit Codes and Error Handling

Proper exit codes enable skill composition and error handling.

### Exit Code Standards

- **0**: Success - everything worked as expected
- **1**: General failure - something went wrong
- **2**: Misuse - wrong arguments or usage
- **Other codes**: Specific error conditions (optional)

### When to Use `set -e`

```bash
# ✅ Good: Use for critical workflows where any failure should stop
set -e
compile_code
run_tests
deploy

# ❌ Bad: Don't use when you want to handle errors gracefully
set -e
run_optional_check  # Might fail, but we want to continue
run_another_thing   # This won't run if above fails
```

### Explicit Error Handling

```bash
# ✅ Good: Explicit error handling
if some_command; then
    echo "✅ Command succeeded"
else
    echo "❌ Command failed, but continuing..."
    # Handle error or continue
fi

# ✅ Good: Check exit code
some_command
if [ $? -ne 0 ]; then
    echo "❌ Failed"
    exit 1
fi
```

### Providing Actionable Error Messages

```bash
# ❌ Bad: Vague error
echo "Failed"

# ✅ Good: Specific and actionable
echo "❌ Tests failed"
echo "   Fix failing tests and try again"
echo "   Run 'npm test' to see details"
```

---

## Visual Feedback Best Practices

Good visual feedback helps users understand what's happening.

### Emoji Usage Guide

| Emoji | Meaning | Usage |
|-------|---------|-------|
| 🚀 | Starting/Launching | Beginning of operations |
| ✅ | Success | Operation completed successfully |
| ❌ | Failure | Operation failed |
| ⚠️ | Warning | Non-critical issue |
| 📝 | Info | Informational message |
| 🔍 | Searching/Checking | Looking for something |
| 🧪 | Testing | Running tests |
| 📦 | Dependencies | Package/dependency related |
| 🏗️ | Building | Build/compilation related |
| 🧹 | Cleaning | Cleanup operations |
| 💡 | Suggestion | Helpful hint |

### Step Indicators

```bash
# ✅ Good: Numbered steps show progress
echo "Step 1/4: Checking dependencies..."
echo "Step 2/4: Running tests..."
echo "Step 3/4: Building application..."
echo "Step 4/4: Generating report..."

# ✅ Good: Indentation for sub-items
echo "Step 1/2: Installing packages..."
echo "  Installing react..."
echo "  Installing typescript..."
```

### Progress Indication

```bash
# ✅ Good: Show what's happening
echo "Waiting for server to start..."
for i in {1..30}; do
    if check_server; then
        break
    fi
    echo -ne "  Waited ${i}s...\r"
    sleep 1
done

# ✅ Good: Summary at the end
echo "==========================================​"
echo ""
echo "✅ Operation complete!"
echo "   Files processed: 42"
echo "   Time taken: 3.2s"
```

---

## Customizing Existing Skills

### Example 1: Customizing /quality for Python

Original (JavaScript/TypeScript):
```bash
LINT_COMMAND="npm run lint"
TYPECHECK_COMMAND="npm run typecheck"
TEST_COMMAND="npm test"
```

Customized for Python:
```bash
LINT_COMMAND="ruff check ."
TYPECHECK_COMMAND="mypy ."
TEST_COMMAND="pytest"
```

### Example 2: Customizing /verify for Different Ports

Original:
```bash
HEALTH_CHECK_URL="http://localhost:3000"
```

For a different framework:
```bash
# Django default
HEALTH_CHECK_URL="http://localhost:8000"
HEALTH_CHECK_PATH="/api/health/"

# Or Rails
HEALTH_CHECK_URL="http://localhost:3000"
HEALTH_CHECK_PATH="/health"

# Or Go
HEALTH_CHECK_URL="http://localhost:8080"
```

### Example 3: Customizing /commit Workflow

Adding a ticket number check:
```bash
# In the commit section, before creating the commit:
if ! echo "$COMMIT_MSG" | grep -q '\[TICKET-[0-9]\+\]'; then
    echo "⚠️  No ticket reference found"
    echo "   Add [TICKET-XXX] to your commit message"
    read -p "   Continue anyway? (y/N): " confirm
    if [ "$confirm" != "y" ]; then
        exit 1
    fi
fi
```

### Example 4: Adding Bun Support

If you use [Bun](https://bun.sh) as your JavaScript runtime, here's how to add support to various skills:

**For /test:**
```bash
# Add Bun detection to the detect_and_run_tests function:

# Check for Bun
if [ -f "bun.lockb" ]; then
    echo "📝 Detected: Bun"
    echo "Step 1/2: Running tests with coverage..."
    bun test --coverage
    return $?
fi
```

**For /quality:**
```bash
# Update commands in configuration:
LINT_COMMAND="bun run lint"
TYPECHECK_COMMAND="bun run typecheck"
TEST_COMMAND="bun test"
```

**For /deps:**
```bash
# Add Bun outdated check:
if [ -f "bun.lockb" ]; then
    echo "🔍 Checking Bun dependencies..."
    echo ""

    if [ "$CHECK_OUTDATED" = true ]; then
        echo "Step 1/2: Checking for outdated packages..."
        # Bun doesn't have built-in outdated command yet
        # You can use npm outdated or check manually
        echo "💡 Check package.json and compare with latest versions"
        echo ""
    fi
fi
```

**For /verify and other skills:**
```bash
# Replace npm/node commands with bun:
DEV_COMMAND="bun run dev"  # instead of "npm run dev"
```

**Quick reference for Bun commands:**
- `npm install` → `bun install`
- `npm test` → `bun test`
- `npm run dev` → `bun run dev`
- Lock file: `package-lock.json` → `bun.lockb`

---

## Creating New Skills

### Skill Template

Use this template as a starting point:

```bash
#!/bin/bash
# /<skill-name> - Brief description of what this does
# Usage: /<skill-name> [optional-args]

# ============================================
# CUSTOMIZE THESE FOR YOUR PROJECT
# ============================================
CONFIG_VALUE="default"
ENABLE_FEATURE=true
# ============================================

set -e

echo "🚀 Starting <skill-name>..."
echo ""

# Validate arguments if needed
if [ -z "$1" ] && [ "$REQUIRES_ARGS" = true ]; then
    echo "❌ Usage: /<skill-name> <required-arg>"
    exit 2
fi

# Main logic
echo "Step 1/2: Doing main work..."
# ... your implementation ...

if [ $? -eq 0 ]; then
    echo "✅ Step complete"
else
    echo "❌ Step failed"
    exit 1
fi

echo ""
echo "Step 2/2: Finishing up..."
# ... more implementation ...

echo ""
echo "✅ <skill-name> complete!"
exit 0
```

### Example: Creating a /format Skill

```bash
#!/bin/bash
# /format - Format code using project formatter
# Usage: /format [path]

# ============================================
# CUSTOMIZE THESE FOR YOUR PROJECT
# ============================================
FORMATTER="prettier"  # or "black", "gofmt", "rustfmt"
FORMAT_COMMAND="npx prettier --write"
CHECK_ONLY=false  # Set to true for dry-run
# ============================================

set -e

echo "🎨 Formatting Code..."
echo ""

TARGET="${1:-.}"

# Detect formatter if not specified
if [ "$FORMATTER" = "auto" ]; then
    if [ -f "package.json" ]; then
        FORMATTER="prettier"
        FORMAT_COMMAND="npx prettier --write"
    elif [ -f "pyproject.toml" ]; then
        FORMATTER="black"
        FORMAT_COMMAND="black"
    elif [ -f "go.mod" ]; then
        FORMATTER="gofmt"
        FORMAT_COMMAND="gofmt -w"
    elif [ -f "Cargo.toml" ]; then
        FORMATTER="rustfmt"
        FORMAT_COMMAND="cargo fmt"
    fi
fi

echo "Step 1/2: Using formatter: $FORMATTER"
echo ""

echo "Step 2/2: Formatting files in: $TARGET"

if [ "$CHECK_ONLY" = true ]; then
    $FORMAT_COMMAND --check "$TARGET"
    echo "✅ Format check complete (no changes made)"
else
    $FORMAT_COMMAND "$TARGET"
    echo "✅ Files formatted!"
fi

exit 0
```

### Example: Creating a /db-migrate Skill

```bash
#!/bin/bash
# /db-migrate - Run database migrations
# Usage: /db-migrate [up|down|status]

# ============================================
# CUSTOMIZE THESE FOR YOUR PROJECT
# ============================================
MIGRATION_TOOL="prisma"  # or "alembic", "flyway", "migrate"
DB_URL="postgresql://localhost:5432/mydb"
BACKUP_BEFORE_MIGRATE=true
# ============================================

set -e

ACTION="${1:-up}"

echo "🗄️  Database Migration: $ACTION"
echo ""

# Backup database if enabled
if [ "$BACKUP_BEFORE_MIGRATE" = true ] && [ "$ACTION" = "up" ]; then
    echo "Step 1/3: Creating backup..."
    # Add your backup logic here
    echo "✅ Backup created"
    echo ""
    TOTAL_STEPS=3
else
    TOTAL_STEPS=2
fi

# Check migration status
CURRENT_STEP=$((TOTAL_STEPS - 1))
echo "Step $CURRENT_STEP/$TOTAL_STEPS: Checking migration status..."

case "$MIGRATION_TOOL" in
    "prisma")
        npx prisma migrate status
        ;;
    "alembic")
        alembic current
        ;;
    *)
        echo "⚠️  Unknown migration tool: $MIGRATION_TOOL"
        ;;
esac

echo ""

# Run migration
echo "Step $TOTAL_STEPS/$TOTAL_STEPS: Running migration: $ACTION..."

case "$MIGRATION_TOOL" in
    "prisma")
        if [ "$ACTION" = "up" ]; then
            npx prisma migrate deploy
        elif [ "$ACTION" = "status" ]; then
            npx prisma migrate status
        fi
        ;;
    "alembic")
        if [ "$ACTION" = "up" ]; then
            alembic upgrade head
        elif [ "$ACTION" = "down" ]; then
            alembic downgrade -1
        elif [ "$ACTION" = "status" ]; then
            alembic current
        fi
        ;;
esac

if [ $? -eq 0 ]; then
    echo ""
    echo "✅ Migration complete!"
    exit 0
else
    echo ""
    echo "❌ Migration failed"
    echo "   Check database connection and migration files"
    exit 1
fi
```

---

## Testing Your Skills

### Manual Testing

```bash
# 1. Make script executable
chmod +x .claude/commands/your-skill.sh

# 2. Test directly
./.claude/commands/your-skill.sh

# 3. Test with Claude Code
# In Claude Code session, run:
/your-skill
```

### Test Checklist

- [ ] Does it run without errors?
- [ ] Are error messages clear and actionable?
- [ ] Do exit codes work correctly?
- [ ] Does the configuration block work?
- [ ] Is the output readable and helpful?
- [ ] Does it handle edge cases (no args, missing files, etc.)?
- [ ] Works on different operating systems?

### Common Issues

**Issue**: Script works directly but not in Claude Code
```bash
# Solution: Check shebang and permissions
#!/bin/bash  # Make sure this is first line
# Then: chmod +x script.sh
```

**Issue**: Variables not being set
```bash
# ❌ Bad: No quotes
DIR=/path/with spaces

# ✅ Good: Use quotes
DIR="/path/with spaces"
```

**Issue**: `set -e` causing premature exit
```bash
# ❌ Bad: Exits immediately if this fails
set -e
optional_command

# ✅ Good: Handle explicitly
optional_command || true  # Continue even if fails
# Or:
if optional_command; then
    echo "Worked"
else
    echo "Didn't work, but that's okay"
fi
```

---

## Advanced Patterns

### Detecting Project Type

```bash
detect_project_type() {
    if [ -f "package.json" ]; then
        echo "node"
    elif [ -f "Cargo.toml" ]; then
        echo "rust"
    elif [ -f "go.mod" ]; then
        echo "go"
    elif [ -f "pyproject.toml" ] || [ -f "requirements.txt" ]; then
        echo "python"
    else
        echo "unknown"
    fi
}

PROJECT_TYPE=$(detect_project_type)
echo "📝 Detected: $PROJECT_TYPE project"
```

### Conditional Logic Based on Files

```bash
# Run different commands based on what exists
if [ -f "package-lock.json" ]; then
    INSTALL_CMD="npm ci"
elif [ -f "yarn.lock" ]; then
    INSTALL_CMD="yarn install --frozen-lockfile"
elif [ -f "pnpm-lock.yaml" ]; then
    INSTALL_CMD="pnpm install --frozen-lockfile"
else
    INSTALL_CMD="npm install"
fi
```

### Parallel Execution

```bash
# Run multiple commands in parallel
echo "Running checks in parallel..."

npm run lint &
PID_LINT=$!

npm run typecheck &
PID_TYPE=$!

# Wait for all
wait $PID_LINT
LINT_EXIT=$?

wait $PID_TYPE
TYPE_EXIT=$?

# Check results
if [ $LINT_EXIT -ne 0 ]; then
    echo "❌ Lint failed"
fi

if [ $TYPE_EXIT -ne 0 ]; then
    echo "❌ Type check failed"
fi

if [ $LINT_EXIT -eq 0 ] && [ $TYPE_EXIT -eq 0 ]; then
    echo "✅ All checks passed"
    exit 0
else
    exit 1
fi
```

### Interactive Prompts

```bash
# Ask for confirmation
read -p "This will delete everything. Continue? (y/N): " confirm
if [ "$confirm" != "y" ]; then
    echo "Cancelled"
    exit 0
fi

# Select from options
echo "Choose environment:"
echo "  1) development"
echo "  2) staging"
echo "  3) production"
read -p "Selection: " choice

case $choice in
    1) ENV="development" ;;
    2) ENV="staging" ;;
    3) ENV="production" ;;
    *) echo "Invalid choice"; exit 1 ;;
esac
```

### Logging and Debugging

```bash
# Enable debug mode
DEBUG=false

debug_log() {
    if [ "$DEBUG" = true ]; then
        echo "🔍 DEBUG: $1"
    fi
}

# Use it
debug_log "Current directory: $(pwd)"
debug_log "PATH: $PATH"
```

### Cleanup Handlers

```bash
# Always cleanup on exit
TEMP_FILE=$(mktemp)
SERVER_PID=""

cleanup() {
    echo "Cleaning up..."
    rm -f "$TEMP_FILE"
    if [ -n "$SERVER_PID" ]; then
        kill $SERVER_PID 2>/dev/null
    fi
}

# Register cleanup
trap cleanup EXIT

# Now your code here...
# Cleanup will always run, even on errors
```

---

## Best Practices Summary

1. **Configuration First**: Put all customizable values in the config block
2. **Clear Feedback**: Use emojis, step counters, and descriptive messages
3. **Proper Exit Codes**: 0 for success, non-zero for failures
4. **Actionable Errors**: Tell users what went wrong AND how to fix it
5. **Graceful Degradation**: Detect what's available and adapt
6. **Document Usage**: Include usage in comments and error messages
7. **Test Thoroughly**: Test success paths, error paths, and edge cases
8. **Keep It Simple**: Don't over-engineer - solve the problem at hand

---

## Getting Help

- Review existing skills in `.claude/commands/` for examples
- Check [SKILLS.md](SKILLS.md) for detailed skill documentation
- Test incrementally - start simple and add features
- Use `bash -x ./script.sh` to debug

---

## Next Steps

1. **Start small**: Customize one existing skill for your project
2. **Create your first skill**: Use the template and patterns above
3. **Share with your team**: Skills are great for team standardization
4. **Iterate**: Refine based on real usage

Happy customizing! 🚀
