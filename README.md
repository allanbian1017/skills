# Agent Skills Repository

Original AI agent skills for software delivery, engineering analysis, agent governance, and financial valuation. Each skill is a self-contained, standards-compliant folder that any agent supporting `SKILL.md` can discover and run.

---

## Installation

Install any skill with the [`skills`](https://github.com/vercel-labs/skills) CLI:

```bash
# Pick skills interactively
npx skills add allanbian1017/skills

# Install a specific skill
npx skills add allanbian1017/skills --skill write-prd
```

---

## Repository Layout

```
.
├── skills/
│   ├── development/    # Planning, implementation orchestration, code review, issue investigation
│   ├── engineering/    # Execution tracing, root cause analysis, evolution history
│   ├── productivity/   # Agent rules governance, skill refactoring, technical analysis
│   ├── financial/      # Bond and equity valuation
│   └── deprecated/     # Retired skills kept for reference only
├── scripts/            # Repository tooling (e.g. verify_skill_references.py)
├── tests/              # Naming and reference validation tests
├── AGENTS.md           # Steering rules for agents working in this repo
└── CLAUDE.md           # Pointer to AGENTS.md for Claude Code
```

Every skill follows the same anatomy:

```
skills/<category>/<skill-name>/
├── SKILL.md       # Required: YAML frontmatter (name, description) + instructions
├── README.md      # Optional: human-readable documentation
├── references/    # Optional: guides, rubrics, templates loaded on demand
└── scripts/       # Optional: deterministic helper scripts
```

---

## Skills Catalog

### Development — [`skills/development/`](skills/development)

| Skill | Description | Invocation |
|:------|:------------|:-----------|
| [`write-prd`](skills/development/write-prd) | Interactively draft and iterate on a Product Requirements Document until approved. | `/write-prd <idea>` |
| [`request-feature`](skills/development/request-feature) | Run the planning pipeline: PRD → RFC → architecture review → task list. No code changes. | `/request-feature <idea>` |
| [`implement-task`](skills/development/implement-task) | Take the next planned task end-to-end: tests, implementation, CI, review loop, merged PR. | `/implement-task <feature>` |
| [`code-review`](skills/development/code-review) | Review code against style rubrics, spec compliance, and bug/security checklists. | `Use @code-review` |
| [`investigate-issue`](skills/development/investigate-issue) | Triage a bug, prove the root cause with an RCA and a failing test, then fix with TDD. | `/investigate-issue <issue>` |

See the [development category README](skills/development#readme) for pipeline details.

### Engineering — [`skills/engineering/`](skills/engineering)

| Skill | Description | Invocation |
|:------|:------------|:-----------|
| [`flow-tracer`](skills/engineering/flow-tracer) | Trace execution paths through a codebase and output sequence diagrams. | `trace the flow of <target>` |
| [`rca`](skills/engineering/rca) | Evidence-backed root cause analysis with quantitative hypothesis testing. | `run rca on <issue>` |
| [`evolution-log`](skills/engineering/evolution-log) | Generate, update, or audit a narrative project history (Problem → Options → Decision → Result). | `update my evolution log` |

### Productivity — [`skills/productivity/`](skills/productivity)

| Skill | Description | Invocation |
|:------|:------------|:-----------|
| [`agent-rules-reviewer`](skills/productivity/agent-rules-reviewer) | Audit and streamline `AGENTS.md` / `CLAUDE.md` using a 3-tier rules architecture. | `review AGENTS.md` |
| [`skill-context-refactor`](skills/productivity/skill-context-refactor) | Refactor a skill into a lean `SKILL.md` spine (<200 lines) with on-demand references. | `refactor skill <name>` |
| [`tech-deconstructor`](skills/productivity/tech-deconstructor) | Break a paper, RFC, or architecture into problem, options, solution, and results. | `deconstruct this paper` |

### Financial — [`skills/financial/`](skills/financial)

| Skill | Description | Invocation |
|:------|:------------|:-----------|
| [`bond-valuation-skill`](skills/financial/bond-valuation-skill) | Relative valuation of bond ETFs and bonds with duration/credit/FX scenarios and entry thresholds. | `analyze TLT` |
| [`equity-valuation`](skills/financial/equity-valuation) | Judge whether a public company is overvalued using 5-year fundamentals, scenarios, and a 10% hurdle. | `分析 2454` / `Is NVDA overvalued?` |

### Deprecated — [`skills/deprecated/`](skills/deprecated)

`devcontainer-bridge`, `newsletter-summary`, and `process-delegate-tasks` are retired and kept for reference only. Do not use them in new workflows.

---

## Development Pipeline

The development skills chain into a single feature-delivery flow. Steps in the implementation loop use external skills (see below).

```mermaid
flowchart LR
    Idea([Feature Idea]) --> prd["/write-prd"]
    prd --> rfc["/request-feature"]
    rfc --> planning["planning-and-task-breakdown"]
    planning --> orchestrator["/implement-task"]

    subgraph Loop ["Implementation Loop (Isolated Worktree)"]
        direction TB
        incremental["incremental-implement"] --> tdd["test-driven-development"]
        tdd --> git_master["git-master"] --> review["code-review"]
    end

    orchestrator --> Loop --> PR([Merged PR])
```

---

## External Skill Dependencies

These skills are not bundled here. Install them alongside this repository so agents can discover both collections by name.

| Skill | Purpose | Invocation |
|:------|:--------|:-----------|
| `planning-and-task-breakdown` | Implementation planning and vertically sliced task breakdown. | `Use @planning-and-task-breakdown` |
| `incremental-implement` | Isolated worktrees, atomic commits, PR lifecycle, and CI gate. | `/incremental-implement <task>` |
| `test-driven-development` | Red → Green → Refactor and bug reproduction guidance. | `Use @test-driven-development` |
| `git-master` | Atomic commits, rebase/squash, and git history analysis. | `Use @git-master` |
| `architecture-decision-records` | Architecture Decision Record templates and guidance. | `create ADR for <decision>` |
| `documentation` | Documentation workflow bundle. | `/documentation` |
| `grill-me` | Design interviews with local preference learning. | `/grill-me` |
| `caveman` | Compressed communication mode. | `/caveman` |
| `insight` | Analyze agent conversations and suggest workflow improvements. | `/insight` |
| `agent-browser` | Browser automation CLI skill (the CLI must be installed separately). | `browse <url>` |
| `memory-engine` | Deprecated memory management skill, retained for reference. | `/memory-engine <command>` |

The development pipeline requires `planning-and-task-breakdown`, `incremental-implement`, `test-driven-development`, and `git-master`.

---

## Using Skills in Agent Environments

### Google Antigravity

1. **Global**: symlink skills into `~/.gemini/antigravity/skills/` (or `~/.gemini/config/skills/`).
2. **Workspace**: open this repository as a workspace, or link skills into a project's `.agent/skills/`.
3. **Trigger**: use the slash command (e.g. `/implement-task`) or mention `@skill-name`.

### Claude Code

Claude Code reads [`CLAUDE.md`](CLAUDE.md), which points to [`AGENTS.md`](AGENTS.md). Reference skills by path, e.g. `skills/development/write-prd/SKILL.md`.

### Other Agents (Cursor, Codex, OpenHands)

Copy or link skill folders into the project root or `.agent/skills/`. The `SKILL.md` frontmatter (`name`, `description`) is enough for discovery.

---

## Contributing

1. **Keep `SKILL.md` lean**: follow [`skill-context-refactor`](skills/productivity/skill-context-refactor). Keep the spine under 200 lines and move large guides or schemas into `references/`.
2. **Use scripts for precision**: put calculations, statistics, and multi-file parsing in `scripts/` instead of relying on LLM arithmetic.
3. **Use kebab-case names**: skill directory and frontmatter names must be kebab-case (enforced by `tests/test_skill_naming.py`).
4. **Keep references valid**: every `skills/<category>/<skill>` link must resolve. Check with:
   ```bash
   python scripts/verify_skill_references.py
   ```
5. **Run tests before opening a PR**: `python -m unittest discover -s tests -v`. CI runs the same command on every pull request.

Markdown-only skills don't need code-level tests. Focus automated tests on executable scripts.
