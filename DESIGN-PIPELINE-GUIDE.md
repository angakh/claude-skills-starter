# Design Pipeline Guide

A guide for product managers and designers who want to use the `/design-pipeline` command to turn a PRD into a reviewed interactive prototype — without needing to know how to code.

---

## What Is This?

`/design-pipeline` is a command you run inside **Claude Code** (Anthropic's AI coding assistant) that automates a four-step design workflow:

1. A product manager role reads your PRD and writes structured user stories
2. A UX designer role turns those stories into a detailed UX spec
3. A prototype builder role creates a working interactive demo
4. A design reviewer role checks the prototype against the acceptance criteria — and kicks it back for fixes if anything is missing

You provide a PRD. The pipeline produces a folder of files you can share directly with stakeholders.

---

## What Is Claude Code?

Claude Code is a command-line tool made by Anthropic that runs AI agents to help with software and product work. You type commands into a terminal (Mac: Terminal or iTerm, Windows: PowerShell or Git Bash) and Claude does the work.

If you don't have Claude Code set up, ask your engineering team — it takes about 5 minutes to install.

---

## Before You Start

You need one thing: **a PRD file** saved somewhere in the project folder.

The PRD can be in any format, but it should describe:
- What the feature is for
- Who uses it
- What it should do
- Any constraints or requirements

Save it as a `.md` file (Markdown). Example: `docs/requirements/DS-01-search-filters.md`

If you're not sure how to write a PRD, even a rough bulleted document will work — the pipeline is designed to interpret and structure it for you.

---

## How to Run It

Open a terminal in the project folder and type:

```
/design-pipeline DS-01 docs/requirements/DS-01-search-filters.md
```

That's it. Replace:
- `DS-01` with your own story ID (any short identifier you choose)
- `docs/requirements/DS-01-search-filters.md` with the path to your PRD file

### Choosing a Mode

There are two output modes for the prototype:

| Mode | What you get | Best for |
|------|-------------|----------|
| `simple` (default) | A single HTML file you open in a browser | Quick reviews, sharing via email or Slack |
| `advanced` | A Vite React app you run locally | Higher-fidelity demos, developer handoff |

To use simple mode (default — you don't need to type anything extra):
```
/design-pipeline DS-01 docs/requirements/DS-01-search-filters.md
```

To use advanced mode:
```
/design-pipeline DS-01 docs/requirements/DS-01-search-filters.md advanced
```

---

## What Gets Created

Everything lands in `docs/designs/DS-01/` (using your story ID):

```
docs/designs/DS-01/
├── pm-user-stories.md       ← User stories with acceptance criteria
├── pm-ux-spec.md            ← Screens, flows, and component details
├── prototype/
│   └── index.html           ← Interactive demo (simple mode)
│   └── (or a React app)     ← Interactive demo (advanced mode)
└── pm-design-review.md      ← Review verdict and gap analysis
```

Files prefixed with `pm-` are intended to be shared with the product team.

---

## What Happens at Each Step

### Step 1 — User Stories
The pipeline reads your PRD and writes structured user stories in the standard format:

> *As a [user], I want [goal], so that [value]*

Each story includes acceptance criteria in Given/When/Then format, plus notes on expected UI flows, key visual states (empty, loading, error, success), and interaction points.

**Output:** `pm-user-stories.md`

---

### Step 2 — UX Spec
The UX designer role reads the user stories and produces a detailed specification including:
- **User flows** — step-by-step paths through the feature
- **Screen inventory** — every screen, panel, and modal needed
- **Layout specs** — what appears where on each screen
- **Component inventory** — every button, form, card, modal, etc. with all their states
- **Interaction notes** — what happens when a user clicks, submits, or encounters an error

**Output:** `pm-ux-spec.md`

---

### Step 3 — Prototype
The prototype builder reads the stories and spec, then creates a working demo.

**Simple mode:** A single `index.html` file. Open it by double-clicking — no installation needed. All interactions (tab switching, modals, form states, loading indicators) work in the browser with mock data.

**Advanced mode:** A React app in the `prototype/` folder. Ask a developer to run `npm install && npm run dev` to start it, or follow the `README.md` inside the prototype folder.

Both modes use hardcoded mock data — no backend or login required.

**Output:** `prototype/index.html` (or a full React project)

---

### Step 4 — Design Review
The reviewer reads the acceptance criteria, the UX spec, and the prototype, then checks:

- Is every Given/When/Then scenario represented in the demo?
- Are all user flows navigable?
- Are all components present with all their states?
- Do interactions behave as specified?
- Are empty, error, and loading states included?

The review produces a verdict:

- **Ready for Stakeholder Review** — no blocking gaps found
- **Needs Revision** — blocking gaps were found (see below)

**Output:** `pm-design-review.md`

---

## Automatic Revision Loop

If the reviewer finds blocking gaps, the pipeline doesn't just stop — it figures out who is responsible and re-runs from that step:

| Type of gap | Who owns it | What gets re-run |
|-------------|-------------|-----------------|
| Prototype didn't implement something the spec clearly defined | Prototype Builder (Step 3) | Steps 3 → 4 |
| Spec was too vague for the prototype to get it right | UX Designer (Step 2) | Steps 2 → 3 → 4 |
| Stories lacked the detail needed to write a good spec | Product Manager (Step 1) | Steps 1 → 2 → 3 → 4 |

The pipeline will do this automatically up to **2 revision cycles**. If gaps still remain after 2 cycles, it stops and flags the output for human review — it won't loop forever.

Each revision overwrites the previous version of the file. The review document notes which revision it is (e.g., `Design Review — DS-01 (Revision 2)`).

---

## Reading the Final Review

Open `pm-design-review.md`. It contains:

- **Verdict** — Ready or Needs Revision
- **What's Done Well** — 1–3 strengths
- **Blocking Gaps** — must be fixed before sharing with stakeholders, each tagged with the responsible step
- **Polish Suggestions** — optional improvements, not required
- **Acceptance Criteria Checklist** — a row-by-row status of every scenario

---

## Sharing the Outputs

For a **simple mode** prototype: attach `prototype/index.html` to a Slack message or email. Recipients open it in any browser — no setup required.

For an **advanced mode** prototype: share the `prototype/` folder with a developer who can run it, or ask them to deploy it to a staging URL.

The `pm-user-stories.md` and `pm-ux-spec.md` files are clean Markdown — they render nicely in GitHub, Notion, Confluence, or any Markdown viewer.

---

## Example

You have a PRD for a new search filters feature saved at `docs/requirements/DS-01-search-filters.md`.

Run:
```
/design-pipeline DS-01 docs/requirements/DS-01-search-filters.md
```

When it finishes, you'll see a summary like:

```
=== Design Pipeline Complete ===

Story ID:  DS-01
PRD:       docs/requirements/DS-01-search-filters.md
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

Open `docs/designs/DS-01/prototype/index.html` in a browser and you have a working demo.

---

## Troubleshooting

**"I can't find the prototype file."**
Look inside `docs/designs/<your-story-id>/prototype/`. In simple mode it's `index.html`. In advanced mode there's a whole folder — ask a developer to run it.

**"The review says 'Max revisions reached'."**
The pipeline tried twice to fix blocking gaps automatically. Open `pm-design-review.md`, read the remaining gaps, and decide whether to update your PRD and re-run, or address the gaps manually.

**"The stories don't match what I had in mind."**
Edit `pm-user-stories.md` directly, then ask Claude to re-run from Step 2: *"Re-run the design pipeline for DS-01 starting from the UX spec step."*

**"I want to change the prototype."**
In simple mode, open `prototype/index.html` in any text editor and edit the HTML/CSS/JS directly. In advanced mode, edit the React components in `prototype/src/components/`.

**"Can I use my own folder structure?"**
The output path `docs/designs/<STORY_ID>/` is hardcoded in the skill. To change it, edit `.claude/commands/design-pipeline.md` and find/replace `docs/designs/` with your preferred path.
