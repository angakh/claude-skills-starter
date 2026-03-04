> **Note:** These are slash commands (user-invoked via `/command`), not Claude Agent Skills (automatic). See [Claude Code documentation](https://code.claude.com/docs/en/skills) for the difference.

# Skills Documentation

Detailed documentation for each skill in the claude-skills-starter collection.

## Table of Contents

1. [/test](#test) - Auto-detect and run tests with coverage
2. [/quality](#quality) - Run lint, typecheck, and tests
3. [/overview](#overview) - Pre-compute project context
4. [/commit](#commit) - Smart commit workflow
5. [/pr-create](#pr-create) - Create pull request
6. [/pr-create-ga](#pr-create-ga) - Create PR with GitHub Actions integration
7. [/pr-fetch](#pr-fetch) - Fetch PR branch locally
8. [/verify](#verify) - Start app and run health checks
9. [/deps](#deps) - Check dependencies and security
10. [/scaffold](#scaffold) - Generate boilerplate code
11. [/clean](#clean) - Reset project to clean state
12. [/update-docs](#update-docs) - Update documentation based on project changes
13. [/design-pipeline](#design-pipeline) - PRD → user stories → UX spec → prototype → design review

---

## /test

**Auto-detect and run tests with coverage**

### Description

Automatically detects your project's test framework and runs tests with coverage reporting. Supports Jest, Vitest, pytest, Go test, and Cargo test out of the box.

### When to Use

- Before committing code
- After making changes to verify nothing broke
- To generate coverage reports
- As part of CI/CD workflows locally

### Example Invocation

```bash
/test
/test src/components  # Run tests for specific path
/test users.test.ts   # Run specific test file
```

### Example Output

```
🧪 Running tests...
📝 Detected: Jest
Step 1/2: Running tests with coverage...
PASS src/components/Button.test.tsx
PASS src/utils/helpers.test.ts

Test Suites: 2 passed, 2 total
Tests:       15 passed, 15 total
Coverage:    87.5%

Step 2/2: Checking coverage threshold...
📊 Coverage report available at: coverage/index.html

✅ All tests passed!
```

### What to Customize

```bash
COVERAGE_THRESHOLD=80  # Minimum coverage percentage
TIMEOUT=300           # Test timeout in seconds
```

### Multi-Agent Use Case

Run `/test` in the background while Claude is making code changes, or run it after changes to verify everything still works. Combine with `/quality` for comprehensive checks.

**Pattern:**
```
User: "Fix the authentication bug and make sure tests pass"
Claude: [Makes changes] + [Runs /test in parallel]
```

---

## /quality

**Run lint, typecheck, and tests in sequence**

### Description

Runs a complete quality check suite in order: lint → typecheck → tests. Fails fast at the first error, making it easy to identify which step failed.

### When to Use

- Before pushing code
- Before creating a PR
- As a pre-commit hook
- When you want comprehensive validation

### Example Invocation

```bash
/quality
```

### Example Output

```
🔍 Running quality checks...

Step 1/3: Linting code...
✅ Lint passed

Step 2/3: Type checking...
✅ Type check passed

Step 3/3: Running tests...
✅ Tests passed

✅ All quality checks passed!
```

### What to Customize

```bash
RUN_LINT=true
RUN_TYPECHECK=true
RUN_TESTS=true
LINT_COMMAND="npm run lint"
TYPECHECK_COMMAND="npm run typecheck"
TEST_COMMAND="npm test"
```

### Multi-Agent Use Case

Run `/quality` before committing to ensure all checks pass. Often combined with `/commit` which can automatically run quality checks.

**Pattern:**
```
User: "Make these changes and commit if quality checks pass"
Claude: [Makes changes] → [Runs /quality] → [Runs /commit]
```

---

## /overview

**Pre-compute comprehensive project context**

### Description

Generates a complete status report of your project including git status, branch info, modified files, dependencies, build artifacts, and test coverage. Designed to give Claude (or you) full context in one command.

### When to Use

- At the start of a session to get oriented
- Before making significant changes
- To check if dependencies need updating
- To verify build status

### Example Invocation

```bash
/overview
```

### Example Output

```
📊 Project Status Report
==========================================​

🔍 Git Status:
  Branch: feature/user-auth
  Tracking: origin/feature/user-auth
  Status: ⚠️  Ahead of remote (need to push)

  Modified files:
  M  src/auth/login.ts
  M  src/auth/login.test.ts
  ?? src/auth/types.ts

  Last commit:
  a3f8c2d - Add login validation (2 hours ago)

==========================================​

📦 Dependencies:
  ✅ node_modules installed
  ⚠️  Lock file has changes (run npm install)

==========================================​

🏗️  Build Artifacts:
  ✅ dist/ exists (2.3M)
  ⚠️  Build may be stale

==========================================​

🧪 Test Coverage:
  ✅ Coverage report available
     View at: coverage/index.html

==========================================​

✅ Status report complete
```

### What to Customize

```bash
SHOW_COVERAGE=true
SHOW_DEPENDENCIES=true
SHOW_BUILD_ARTIFACTS=true
BUILD_DIR="dist"  # or build, out, target, etc.
```

### Multi-Agent Use Case

Run `/overview` at the beginning of multi-step tasks to give Claude complete context. Particularly useful before refactoring or debugging sessions.

**Pattern:**
```
User: "Help me debug the authentication flow"
Claude: [Runs /overview to understand current state] → [Investigates based on context]
```

---

## /commit

**Smart commit workflow with quality checks**

### Description

Guides you through a smart commit workflow: checks for changes, runs quality checks, suggests commit message prefixes based on files changed, stages changes, and creates the commit.

### When to Use

- After completing a feature
- When you want quality checks before committing
- To get commit message suggestions
- For consistent commit workflows

### Example Invocation

```bash
/commit
/commit "feat: add user authentication"
```

### Example Output

```
📝 Smart Commit Workflow

Step 1/5: Checking for changes...
✅ Changes detected

Step 2/5: Reviewing changes...
M  src/auth/login.ts
M  src/auth/login.test.ts
A  src/auth/types.ts

💡 Suggested prefix: feat

Step 3/5: Running quality checks...
✅ Quality checks passed

Step 4/5: Staging changes...
✅ All changes staged

Step 5/5: Creating commit...
✅ Committed: a3f8c2d

📝 Ready to push when you're ready
   Run: git push

✅ Commit workflow complete!
```

### What to Customize

```bash
RUN_QUALITY_CHECKS=true
AUTO_PUSH=false
QUALITY_CHECK_COMMAND="./.claude/commands/quality.sh"
```

### Multi-Agent Use Case

Combine with other skills in a complete feature workflow. Often used as the final step after making changes and verifying quality.

**Pattern:**
```
User: "Implement feature X, test it, and commit"
Claude: [Implements] → [Runs /test] → [Runs /commit]
```

---

## /pr-create

**Create pull request with auto-generated description**

### Description

Pushes your current branch, generates a PR description from your commits, runs final quality checks, and creates a GitHub pull request using the gh CLI.

### When to Use

- After completing a feature on a branch
- When ready to request code review
- To automate PR creation workflow

### Example Invocation

```bash
/pr-create
/pr-create develop  # Specify base branch
```

### Example Output

```
🚀 Creating Pull Request

  From: feature/user-auth
  To:   main

Step 1/4: Running final quality checks...
✅ Quality checks passed

Step 2/4: Pushing branch to remote...
✅ Branch pushed

Step 3/4: Generating PR description...
✅ Description generated

Step 4/4: Creating pull request...

✅ Pull request created!

   https://github.com/user/repo/pull/123
```

### What to Customize

```bash
DEFAULT_BASE_BRANCH="main"  # or master, develop, etc.
RUN_FINAL_CHECKS=true
FINAL_CHECK_COMMAND="./.claude/commands/quality.sh"
AUTO_OPEN_BROWSER=false
```

### Multi-Agent Use Case

Final step in a complete feature workflow. Often follows `/commit` after pushing local commits.

**Pattern:**
```
User: "Finish this feature and create a PR"
Claude: [Completes work] → [Runs /quality] → [Runs /commit] → [Runs /pr-create]
```

---

## /pr-create-ga

**Create PR with GitHub Actions integration**

### Description

An advanced variant of `/pr-create` that includes GitHub Actions webhook integration. Creates a pull request with auto-generated description and optionally triggers automated review workflows via GitHub Actions.

### When to Use

- When you have automated review workflows set up in GitHub Actions
- For projects with CI/CD pipelines that need to be triggered on PR creation
- When you want to integrate PR creation with custom automation
- For teams using GitHub Actions for automated code review, security scanning, or deployment previews

### Example Invocation

```bash
/pr-create-ga
/pr-create-ga develop  # Specify base branch
```

### Example Output

```
🚀 Creating Pull Request (with GitHub Actions)

  From: feature/user-auth
  To:   main

Step 1/5: Running final quality checks...
✅ Quality checks passed

Step 2/5: Pushing branch to remote...
✅ Branch pushed

Step 3/5: Generating PR description...
✅ Description generated

Step 4/5: Creating pull request...
✅ Pull request created: #123

Step 5/5: Triggering GitHub Actions workflow...
✅ Workflow triggered: pr-review.yml

   https://github.com/user/repo/pull/123
```

### What to Customize

```bash
DEFAULT_BASE_BRANCH="main"
RUN_FINAL_CHECKS=true
FINAL_CHECK_COMMAND="./.claude/commands/scripts/quality.sh"
AUTO_OPEN_BROWSER=false

# GitHub Actions webhook configuration
ENABLE_GA_WEBHOOK=false  # Set to true to enable
GA_WEBHOOK_URL=""  # Your GitHub Actions webhook URL
GA_WORKFLOW_ID="pr-review.yml"  # The workflow to trigger
```

### Multi-Agent Use Case

Use when you have sophisticated CI/CD pipelines that need to be triggered immediately upon PR creation. The webhook integration allows for custom automation beyond standard GitHub PR triggers.

**Pattern:**
```
User: "Create a PR and trigger the review workflow"
Claude: [Runs /quality] → [Runs /pr-create-ga] → [Workflow triggers automated review]
```

**Advanced Pattern:**
```
User: "Complete feature with full automation"
Claude: [Implements feature] → [Runs /test] → [Runs /commit] → [Runs /pr-create-ga]
       → [GitHub Actions runs security scan, deploys preview, notifies team]
```

---

## /pr-fetch

**Fetch and checkout PR branch locally**

### Description

Fetches a PR by number, checks out its branch locally, shows diff summary, and optionally runs tests to verify the PR state.

### When to Use

- Before reviewing a PR
- To test someone else's changes locally
- To collaborate on a feature branch
- To verify CI results locally

### Example Invocation

```bash
/pr-fetch 123
```

### Example Output

```
🔍 Fetching PR #123

Step 1/5: Verifying PR exists...
✅ PR found

Step 2/5: Fetching PR details...
  Title: Add user authentication
  Author: developer
  Branch: feature/user-auth

Step 3/5: Checking out PR branch...
✅ Checked out PR #123

Step 4/5: Diff summary...

📊 Changes vs main:
 src/auth/login.ts      | 45 +++++++++++++++++++++
 src/auth/login.test.ts | 32 +++++++++++++++
 src/auth/types.ts      | 12 ++++++
 3 files changed, 89 insertions(+)

Step 5/5: Running tests to verify PR...
✅ Tests passed on PR branch

✅ PR #123 ready for review

   Current branch: feature/user-auth
   View PR: gh pr view 123 --web
```

### What to Customize

```bash
RUN_TESTS_AFTER_FETCH=true
TEST_COMMAND="./.claude/commands/test.sh"
SHOW_DIFF_SUMMARY=true
```

### Multi-Agent Use Case

Use when reviewing PRs or collaborating. Claude can fetch the PR and analyze the changes while you review.

**Pattern:**
```
User: "Review PR #123"
Claude: [Runs /pr-fetch 123] → [Analyzes code] → [Provides review comments]
```

---

## /verify

**Start app and run health checks**

### Description

Starts your development server, waits for it to be ready, runs basic health checks (connectivity, response time, status code), and reports the results. Automatically cleans up processes when done.

### When to Use

- After making significant changes
- To verify the app starts correctly
- Before deploying
- To check if recent changes broke startup

### Example Invocation

```bash
/verify
```

### Example Output

```
🔍 Verifying Application

Step 1/4: Starting development server...
  PID: 12345
  Waiting for server to be ready...

Step 2/4: Waiting for server (max 30s)...
✅ Server is ready!

Step 3/4: Running health checks...
  ✅ HTTP connectivity
  ✅ Response time: 0.123s
  ✅ Status code: 200

Step 4/4: Verification summary...

  Server URL: http://localhost:3000
  Server PID: 12345
  Health: ✅ PASSING

✅ Verification complete! (server will be stopped)
```

### What to Customize

```bash
DEV_COMMAND="npm run dev"  # or "npm start", "cargo run", "go run ."
HEALTH_CHECK_URL="http://localhost:3000"
HEALTH_CHECK_PATH="/"  # or "/health", "/api/health"
MAX_WAIT_TIME=30  # seconds
CLEANUP_ON_EXIT=true
```

### Multi-Agent Use Case

Run after making infrastructure or configuration changes to ensure nothing broke. Can run in background while Claude continues working.

**Pattern:**
```
User: "Update the server config and verify it still works"
Claude: [Updates config] → [Runs /verify] → [Reports results]
```

---

## /deps

**Check for outdated packages and security vulnerabilities**

### Description

Checks for outdated dependencies and security vulnerabilities across different package managers (npm, pip, Go modules, Cargo). Does NOT auto-update - just reports what needs attention.

### When to Use

- Weekly/monthly dependency health checks
- Before major releases
- After security advisories
- To plan dependency updates

### Example Invocation

```bash
/deps
```

### Example Output

```
📦 Dependency Health Check

🔍 Checking npm dependencies...

Step 1/2: Checking for outdated packages...
⚠️  Outdated packages found:

Package        Current  Wanted  Latest
react          18.2.0   18.3.1  19.0.0
typescript     5.0.4    5.0.4   5.6.3

Step 2/2: Running security audit...
⚠️  Security vulnerabilities found: 2

┌─────────────────────────────────────┐
│ Moderate      │ Prototype Pollution │
├─────────────────────────────────────┤
│ Package       │ lodash              │
│ Vulnerable    │ <4.17.21            │
└─────────────────────────────────────┘

💡 Fix with: npm audit fix

==========================================​

⚠️  Action required: Review and update dependencies
```

### What to Customize

```bash
CHECK_OUTDATED=true
CHECK_SECURITY=true
SHOW_DETAILS=true
```

### Multi-Agent Use Case

Run periodically or before releases. Can run in background while Claude works on other tasks.

**Pattern:**
```
User: "Check if we have any dependency issues"
Claude: [Runs /deps] → [Reports findings] → [Suggests update strategy]
```

---

## /scaffold

**Generate boilerplate code**

### Description

Quickly generates boilerplate for common patterns: React components with tests, API endpoints, test files, and utility functions. Detects your project's TypeScript/JavaScript preference.

### When to Use

- Starting a new component
- Adding a new API endpoint
- Creating utility functions
- Setting up test files

### Example Invocation

```bash
/scaffold component Button
/scaffold api users
/scaffold test auth-utils
/scaffold util formatDate
```

### Example Output

```
🏗️  Scaffolding component: Button

Creating React component...
  Component: src/components/Button.tsx
  Test: src/components/Button.test.tsx

✅ Component scaffolded!

Files created:
  - src/components/Button.tsx
  - src/components/Button.test.tsx

✅ Scaffolding complete!
```

### What to Customize

```bash
COMPONENT_DIR="src/components"
API_DIR="src/api"
TEST_DIR="src/__tests__"
UTIL_DIR="src/utils"
USE_TYPESCRIPT=true
```

### Multi-Agent Use Case

Use at the start of implementing new features. Claude can scaffold and then immediately start implementing.

**Pattern:**
```
User: "Create a new LoginForm component"
Claude: [Runs /scaffold component LoginForm] → [Implements component logic]
```

---

## /clean

**Reset project to clean state**

### Description

Comprehensive cleanup that kills dev servers, removes build artifacts, clears caches, and optionally removes dependency directories. Perfect for "turn it off and on again" moments.

### When to Use

- When builds are acting weird
- After switching branches with different dependencies
- To free up disk space
- When starting fresh after experiments

### Example Invocation

```bash
/clean
/clean --force  # Include dependency cleanup
```

### Example Output

```
🧹 Cleaning Project

Step 1/4: Killing dev server processes...
  Killing process on port 3000...
✅ Dev servers killed

Step 2/4: Skipping dependency cleanup (disabled)

Step 3/4: Cleaning build artifacts...
  Removing dist/...
  Removing .next/...
✅ Build artifacts cleaned

Step 4/4: Cleaning cache...
  Removing node_modules/.cache/...
  Removing coverage reports...
  Removing log files...
✅ Cache cleaned

==========================================​

✅ Project cleaned!
```

### What to Customize

```bash
KILL_DEV_SERVERS=true
CLEAN_DEPENDENCIES=false  # Set to true to remove node_modules
CLEAN_BUILD_ARTIFACTS=true
CLEAN_CACHE=true
BUILD_DIRS=("dist" "build" "out" ".next" "target")
CACHE_DIRS=("node_modules/.cache" ".cache" "__pycache__")
```

### Multi-Agent Use Case

Run when things get weird or before switching contexts. Usually a standalone command.

**Pattern:**
```
User: "Clean everything and rebuild"
Claude: [Runs /clean --force] → [Runs install commands] → [Runs build]
```

---

## /update-docs

**Update documentation based on project changes**

### Description

A hybrid command that combines bash automation with Claude's intelligence to keep documentation in sync with your project structure. The bash script handles mechanical updates (command counts, file paths, tables), while Claude generates comprehensive documentation for new or missing commands.

### When to Use

- After adding new slash commands to `.claude/commands/`
- When command descriptions or configurations change
- After restructuring the command architecture
- Before creating a PR that includes documentation changes
- Periodically to ensure docs stay in sync with code

### Example Invocation

```bash
/update-docs
```

### Example Output

```
📚 Updating Documentation...

Step 1/5: Analyzing command structure...
  Found 12 markdown command files
  Found 12 bash scripts
✅ Structure analyzed

Step 2/5: Updating README.md...
  ✓ Updated command count to 12
  ✓ Updated command table
✅ README.md updated (2 changes)

Step 3/5: Updating CUSTOMIZING.md...
✅ CUSTOMIZING.md updated (0 changes)

Step 4/5: Analyzing SKILLS.md coverage...
  ⚠️  Commands missing detailed documentation in SKILLS.md:
     - /new-command: Description of new command

  ℹ️  Claude will need to generate documentation for these commands.
✅ SKILLS.md analysis complete

Step 5/5: Generating summary...

⚠️  CLAUDE ACTION REQUIRED:
The following commands need detailed documentation in SKILLS.md:
  - /new-command

Claude will now:
  1. Read the command's .md and .sh files
  2. Generate comprehensive documentation
  3. Add it to SKILLS.md following existing patterns
  4. Update the Table of Contents
```

### What to Customize

```bash
# Which documentation files to update
DOCS_TO_UPDATE=("README.md" "CUSTOMIZING.md" "SKILLS.md")

# Auto-commit changes after updating (default: false for safety)
AUTO_COMMIT_DOCS=false

# Show detailed progress messages
VERBOSE=true
```

### How It Works

This command uses a **two-phase approach**:

**Phase 1: Bash Script (Mechanical Updates)**
- Scans `.claude/commands/*.md` to discover all commands
- Updates command counts in README.md (e.g., "10 essential" → "12 essential")
- Regenerates command tables from current command descriptions
- Updates file paths for the dual-file architecture
- Adds architecture explanation sections if missing
- Identifies which commands lack detailed documentation

**Phase 2: Claude (Content Generation)**
- Reads command definitions and implementations
- Generates comprehensive documentation following SKILLS.md patterns
- Includes: Description, When to Use, Examples, Customization, Multi-Agent patterns
- Updates Table of Contents
- Ensures consistency across all documentation files

### Multi-Agent Use Case

Run after making changes to commands or before finalizing documentation updates. Often used in combination with `/commit` to ensure docs are updated before committing.

**Pattern:**
```
User: "I added a new command, update the docs"
Claude: [Runs /update-docs] → [Reviews output] → [Generates missing docs] → [Runs /commit]
```

**Advanced Pattern:**
```
User: "Refactor the command structure and update all docs"
Claude: [Makes structural changes] → [Runs /update-docs] → [Reviews diffs] → [Runs /quality] → [Runs /commit]
```

### Tips

- **Review before committing**: The script creates `.backup` files so you can review changes with `git diff` or `diff file.md file.md.backup`
- **Customize for your project**: Edit the bash script to add your own documentation update patterns
- **Extend the script**: Add custom update functions following the patterns in the script
- **Safe by default**: `AUTO_COMMIT_DOCS=false` prevents accidental commits

---

## /design-pipeline

**PRD → user stories → UX spec → interactive prototype → design review**

### Description

A four-step linear pipeline that transforms a PRD into a reviewed interactive prototype. Each step plays a distinct role: product manager writes user stories, UX designer produces a spec, prototype builder builds the demo, and a design reviewer evaluates it against acceptance criteria. If the reviewer finds blocking gaps, it kicks back to the responsible step and re-runs — up to 2 revision cycles — before surfacing results for human review.

All output files are prefixed with `pm-` for easy sharing with product managers. The prototype folder is excluded from this prefix.

Unlike the other skills in this collection, `/design-pipeline` is **markdown-only** — it contains no bash script. All logic runs entirely through Claude's reasoning.

### When to Use

- Turning a PRD into a shareable prototype without involving developers
- Validating feature ideas with stakeholders before engineering starts
- Producing structured user stories and a UX spec as design artifacts
- Getting a fast interactive demo from a written brief

### Example Invocation

```bash
/design-pipeline DS-01 docs/requirements/DS-01-feature.md
/design-pipeline DS-01 docs/requirements/DS-01-feature.md simple    # default
/design-pipeline DS-01 docs/requirements/DS-01-feature.md advanced  # Vite React app
```

### Output Structure

```
docs/designs/<STORY_ID>/
├── pm-user-stories.md       ← Step 1: user stories with Given/When/Then AC
├── pm-ux-spec.md            ← Step 2: flows, screens, components, interactions
├── prototype/
│   └── index.html           ← Step 3: simple mode (self-contained, double-click to open)
│   └── (or Vite React app)  ← Step 3: advanced mode (npm install && npm run dev)
└── pm-design-review.md      ← Step 4: verdict + acceptance criteria checklist
```

### Example Output

```
=== Design Pipeline Complete ===

Story ID:  DS-01
PRD:       docs/requirements/DS-01-feature.md
Mode:      simple
Revisions: 1 revision cycle(s) completed

1. User Stories     → docs/designs/DS-01/pm-user-stories.md
   3 stories written with acceptance criteria

2. UX Spec          → docs/designs/DS-01/pm-ux-spec.md
   5 screens defined, 3 user flows documented

3. Prototype        → docs/designs/DS-01/prototype/index.html
   Mode: simple — open index.html in a browser

4. Design Review    → docs/designs/DS-01/pm-design-review.md
   Verdict: Ready for Stakeholder Review
   Blocking gaps remaining: 0

Status: Ready for stakeholder review
```

### Modes

| Mode | Output | How to open |
|------|--------|-------------|
| `simple` (default) | Single self-contained `index.html` | Double-click in Finder/Explorer |
| `advanced` | Vite React project in `prototype/` | `npm install && npm run dev` |

### Revision Loop

If the design reviewer finds blocking gaps, it identifies which step is responsible and re-runs from there:

| Gap type | Owner | Re-runs |
|----------|-------|---------|
| Spec was clear, prototype missed it | Step 3 (Prototype Builder) | Steps 3 → 4 |
| Spec was ambiguous or incomplete | Step 2 (UX Designer) | Steps 2 → 3 → 4 |
| Stories lacked detail for a good spec | Step 1 (Product Manager) | Steps 1 → 2 → 3 → 4 |

Maximum 2 revision cycles. After that, remaining gaps are flagged for human review.

### What to Customize

This skill has no bash script — to customize behavior, edit `.claude/commands/design-pipeline.md` directly:

```
docs/designs/          # Change output root path (find/replace throughout the file)
simple                 # Change default mode
2                      # Change max revision cycles
```

### Non-Technical User Guide

See [DESIGN-PIPELINE-GUIDE.md](DESIGN-PIPELINE-GUIDE.md) for a plain-language walkthrough aimed at product managers and designers who are new to Claude Code.

### Multi-Agent Use Case

This skill runs sequentially, not in parallel — each step depends on the previous step's output. It is best used as a standalone pipeline rather than combined with other skills concurrently.

**Pattern:**
```
User: "Turn this PRD into a prototype we can show stakeholders"
Claude: [Runs /design-pipeline] → [Returns prototype + review in one pass]
```

---

## General Multi-Agent Patterns

### Parallel Execution
```
User: "Check the project status and run tests"
Claude: [Runs /status and /test in parallel]
```

### Sequential Workflow
```
User: "Implement feature, test, and commit"
Claude: [Implements] → [Runs /test] → [Runs /quality] → [Runs /commit]
```

### Background Monitoring
```
User: "Refactor this code"
Claude: [Starts /verify in background] → [Makes changes] → [Checks /verify results]
```

### Context Gathering
```
User: "Help me debug this"
Claude: [Runs /status] → [Runs /deps] → [Analyzes with full context]
```

---

## Tips for Effective Use

1. **Chain skills for workflows**: `/quality` → `/commit` → `/pr-create`
2. **Use status first**: Run `/status` to give Claude context before complex tasks
3. **Customize thresholds**: Adjust coverage, timeout, and check settings for your project
4. **Combine with Claude's tools**: Skills complement Claude's code analysis and modification
5. **Run in parallel**: Take advantage of multi-agent execution for independent tasks

## Next Steps

- Read [CUSTOMIZING.md](CUSTOMIZING.md) to learn how to adapt these skills
- Check the `examples/` directory for advanced patterns
- Create your own skills following these patterns
