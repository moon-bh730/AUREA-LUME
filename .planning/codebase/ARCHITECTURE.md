# Architecture

**Analysis Date:** 2026-03-27

## Pattern Overview

**Overall:** CLI Tool with Workflow Engine and Modular Library

GSD (Get Shit Done) is a Node.js CLI tool that orchestrates multi-phase project workflows. It combines command routing, state management, and agent invocation through a centralized CLI binary (`gsd-tools.cjs`) that dispatches to 17 specialized library modules.

**Key Characteristics:**
- **Command-driven**: Monolithic CLI entry point (`bin/gsd-tools.cjs`) routes operations to function handlers
- **Modular libraries**: 17 `.cjs` modules in `bin/lib/` handle domain-specific concerns
- **Workflow templates**: Markdown-based workflows in `workflows/` define multi-step processes
- **Agent invocation**: Commands invoke Claude agents defined in `.claude/agents/` with specific prompts
- **State persistence**: Project state stored in frontmatter-enabled markdown files (`.planning/STATE.md`, `ROADMAP.md`, etc.)

## Layers

**CLI Layer:**
- Purpose: Route user commands to appropriate handlers, parse arguments, manage output formatting
- Location: `bin/gsd-tools.cjs`
- Contains: Command dispatcher, argument parsing, output formatting (JSON/raw/table modes)
- Depends on: All lib modules
- Used by: Direct user invocation via `node gsd-tools.cjs`

**Core Library Layer:**
- Purpose: Shared utilities, path resolution, git integration, constants
- Location: `bin/lib/core.cjs` (45KB)
- Contains:
  - Project root detection (handles multi-repo workspaces)
  - Path normalization and planning directory structure
  - Git operations (commits, branch detection)
  - State file parsing and cache management
  - Configuration loading and merging
- Depends on: Node.js stdlib (fs, path, child_process)
- Used by: All other lib modules

**Domain Modules Layer:**
- Purpose: Implement specific workflows and business logic
- Location: `bin/lib/*.cjs` (17 modules total)
- Key modules:
  - `state.cjs` (39KB): STATE.md parsing, field extraction, phase progression
  - `phase.cjs` (33KB): Phase CRUD, listing, status tracking
  - `profile-output.cjs` (41KB): Render project state in multiple formats (JSON/table/bar)
  - `profile-pipeline.cjs` (18KB): Model profile resolution for agent type mapping
  - `init.cjs` (52KB): Workflow bootstrapping (phase initialization, context injection)
  - `commands.cjs` (33KB): Standalone utilities (slugs, timestamps, TODOs)
  - `roadmap.cjs` (12KB): ROADMAP.md parsing and phase lookup
  - `verify.cjs` (34KB): Plan/summary structure validation, reference checking
  - `frontmatter.cjs` (14KB): YAML frontmatter CRUD operations
  - `milestone.cjs` (10KB): Milestone completion, archiving
  - `uat.cjs` (10KB): UAT checkpoint rendering
  - `security.cjs` (14KB): File access validation, secret scanning
  - `config.cjs` (15KB): Config CRUD, validation, profile merging
  - `model-profiles.cjs` (3.3KB): Model profile definitions (agent→model mappings)
  - `template.cjs` (7.1KB): Template filling and scaffolding
  - `workstream.cjs` (17KB): Parallel workstream tracking

**Template & Workflow Layer:**
- Purpose: Define multi-step workflows and boilerplate structures
- Location:
  - `templates/`: 30+ markdown templates for SUMMARY, PLAN, UAT, etc.
  - `workflows/`: 30+ markdown workflows defining step-by-step processes
  - `commands/gsd/`: 57 command definition files (CLI interface definitions)
- Contains:
  - Phase execution workflows (research → plan → execute → verify)
  - Scaffolding templates for new projects
  - Agent prompts embedded in workflow markdown
- Depends on: CLI, core library
- Used by: User commands

**Agent Interface Layer:**
- Purpose: Define specialized Claude agents and their responsibilities
- Location: `.claude/agents/` (17 agent definitions)
- Key agents:
  - `gsd-codebase-mapper.md`: Analyzes codebases, writes STACK/ARCHITECTURE/etc
  - `gsd-planner.md`: Creates PLAN.md from research + requirements
  - `gsd-executor.md`: Executes phase tasks, writes code/tests
  - `gsd-plan-checker.md`: Validates plan structure before execution
  - `gsd-phase-researcher.md`: Research-focused analysis
  - `gsd-debugger.md`: Investigates failures and issues
  - `gsd-ui-auditor.md`, `gsd-ui-researcher.md`, `gsd-ui-checker.md`: UI-specific analysis
  - Plus 9 others for specialized tasks
- Depends on: Workflows that invoke them, CLI state injection
- Used by: Workflow execution (via /claude command invocation)

## Data Flow

**Command Execution Flow:**

1. **User invokes command**
   - Shell: `node gsd-tools.cjs <command> [args]`
   - CLI parser extracts command name and arguments

2. **Core initialization**
   - `core.cjs::findProjectRoot()` walks up directory tree to locate `.planning/`
   - Handles multi-repo workspaces (sub-repos with own `.git`)
   - Sets `cwd` for all subsequent operations

3. **Config loading**
   - `core.cjs::loadConfig(cwd)` reads `.planning/config.json`
   - Merges: hardcoded defaults → user-level `~/.gsd/defaults.json` → per-project config
   - Returns unified config object

4. **Command dispatch**
   - `gsd-tools.cjs` matches command to handler in appropriate module
   - Example: `state load` → `state.cjs::cmdStateLoad(cwd, raw)`
   - Example: `phase add` → `phase.cjs::cmdPhaseAdd(cwd, description, options, raw)`

5. **Handler execution**
   - Domain module reads/modifies `.planning/` files (STATE.md, ROADMAP.md, config.json)
   - May invoke git operations via `core.cjs::execGit()`
   - Returns structured result object

6. **Output formatting**
   - `core.cjs::output(result, raw, stringValue)` handles formatting
   - JSON mode: `JSON.stringify(result, null, 2)`
   - Raw mode: Plain string (efficient for piping)
   - Table mode: Tabular rendering via `profile-output.cjs`

7. **Exit**
   - Success: exit code 0
   - Failure: `error()` function writes to stderr and exits 1

**Workflow Invocation Flow:**

1. **User runs workflow command**
   - `.claude/commands/gsd/<command>.md` defines entry point
   - Frontmatter specifies description, allowed-tools, argument-hint

2. **Claude reads command markdown**
   - Command contains `<execution_context>` pointing to workflow file
   - CLI tool calls within workflow context

3. **Workflow executes initialization**
   - `gsd-tools.cjs init <type> --phase N --name S` prepares state
   - Returns context object: file paths, models, phase info, etc.
   - Injected into agent prompts as `$CONTEXT`

4. **Agent invocation**
   - Workflow spawns specialized agent (e.g., `gsd-executor`)
   - Provides context + phase-specific instructions
   - Agent reads files, writes code, invokes CLI commands

5. **State progression**
   - Agent updates `.planning/STATE.md` via CLI
   - `gsd-tools.cjs state begin-phase` or `state update field value`
   - Triggers git commits if configured

6. **Completion**
   - Workflow collects agent output, validates via CLI verification
   - Updates progress, archives if milestone complete

**State Management:**

- **Root state file**: `.planning/STATE.md` (frontmatter + markdown body)
  - Frontmatter keys: `phase`, `status`, `current_phase_name`, `deployed_version`, `milestones_complete`, `archived_milestones`
  - Body: Free-form status notes and context
  - Modified by: `state.cjs::cmdStateUpdate()`, `cmdStateBeginPhase()`, `cmdStateReplaceField()`

- **Project roadmap**: `.planning/ROADMAP.md` (phase sections with requirements)
  - Structure: `## Phase 1 — Phase Name` → requirements list → summary status table
  - Modified by: `phase.cjs::cmdPhaseAdd()`, `roadmap.cjs` functions

- **Phase directories**: `.planning/phases/1-phase-name/`
  - Contains: `PLAN.md`, multiple `*-SUMMARY.md` files, optional `CONTEXT.md`, `VERIFICATION.md`, `UAT.md`
  - Naming: `<number>[-optional-name]/`
  - Numbering: integers (1, 2, 3) or decimals (1, 1.1, 1.2, 2) for sub-phases

- **Configuration**: `.planning/config.json` (git-tracked)
  - Keys: `model_profile`, `parallelization`, `commit_docs`, git branch templates, etc.
  - Merged with defaults at load time

- **Milestone tracking**: `.planning/MILESTONES.md` (archived completed milestones)
  - Format: `## v1.0 Feature Release (Shipped: 2026-03-20)`
  - Auto-generated by `milestone.cjs::cmdMilestoneComplete()`

- **TODOs**: `.planning/todos/pending/*.md` (tracked action items)
  - Structure: YAML frontmatter (title, area, created) + body
  - Moved to `completed/` when done

## Key Abstractions

**Model Profile:**
- Purpose: Map agent types (e.g., "gsd-planner") to specific Claude models based on user preference
- Examples: `model-profiles.cjs` defines mappings like `{ planner: "claude-opus", executor: "claude-haiku" }`
- Pattern: `resolveModelInternal(cwd, agentType)` looks up agent → model in profile
- Used for: Optimizing cost/speed tradeoffs in agent selection

**Phase Progression:**
- Purpose: Track workflow through numbered phases (1, 2, 1.1, 1.2, 2.1, etc.)
- Examples: `phase.cjs::comparePhaseNum()` handles numeric and decimal sorting
- Pattern: Phases stored as directories, numbered in filename
- Used for: Sequential task execution, milestone grouping, progress tracking

**Frontmatter Extraction:**
- Purpose: Parse YAML frontmatter from markdown files without full markdown parsing
- Examples: `frontmatter.cjs` extracts/reconstructs YAML blocks at file start
- Pattern: Regex-based `---\n...\n---` parsing
- Used for: STATE.md fields, PLAN.md metadata, SUMMARY.md results

**Sub-repo Detection:**
- Purpose: Support monorepos where `.planning/` lives at workspace root, code in `backend/`, `frontend/`, etc.
- Examples: `core.cjs::detectSubRepos()` scans for `.git` directories
- Pattern: `config.json::sub_repos` array lists known sub-repos
- Used for: Multi-service projects, avoiding `.planning/` duplication

**Summary Verification:**
- Purpose: Validate SUMMARY.md structure against expected schema
- Examples: `verify.cjs::verifySummaryStructure()` checks required sections
- Pattern: Schema templates in `verify.cjs` define must_haves, artifacts, key_links
- Used for: Quality gates before phase completion

## Entry Points

**CLI Binary:**
- Location: `bin/gsd-tools.cjs`
- Triggers: Direct node invocation, shell alias (if installed)
- Responsibilities:
  - Parse command and arguments
  - Find project root
  - Load config
  - Dispatch to handler
  - Format output
- Example: `node gsd-tools.cjs state load --raw`

**Command Definitions:**
- Location: `.claude/commands/gsd/*.md`
- Triggers: User runs `/gsd:<command>` in Claude
- Responsibilities:
  - Provide command description and interface
  - Define allowed tools
  - Point to workflow implementation
  - Document usage and when to use
- Example: `/gsd:execute-phase 1` loads `execute-phase.md`

**Workflow Executors:**
- Location: `.claude/get-shit-done/workflows/*.md`
- Triggers: Command definition points to workflow
- Responsibilities:
  - Define multi-step process
  - Initialize context via `gsd-tools.cjs init`
  - Invoke agents with prompts
  - Coordinate CLI calls between steps
  - Collect results and verify completion
- Example: `workflows/execute-phase.md` orchestrates phase execution

**Agent Invocations:**
- Location: `.claude/agents/*.md`
- Triggers: Workflow spawns agent with context
- Responsibilities:
  - Accept context (file paths, phase info, models)
  - Implement specialized logic (research, planning, code execution)
  - Read/modify project files
  - Report results back to workflow
- Example: `gsd-executor` reads PLAN.md, implements tasks, writes SUMMARY.md

## Error Handling

**Strategy:** Defensive with clear error reporting

**Patterns:**

- **File operations**: Try-catch with empty fallback
  ```javascript
  try {
    const content = fs.readFileSync(path, 'utf-8');
  } catch {
    // Return empty or default, continue operation
  }
  ```

- **Config resolution**: Multi-tier fallback
  - Try exact key → try nested path → try with .git detection → use hardcoded default
  - Example: `loadConfig()` tries `.planning/config.json`, then defaults

- **Path validation**: `security.cjs` checks for directory traversal attacks
  - `isPathSafe()` prevents `../../../etc/passwd` style escapes
  - Walks symlinks to canonical path before comparison

- **Git safety**: Check git state before operations
  - `execGit()` validates branch exists before checkout
  - Commit messages sanitized to prevent injection

- **Agent context validation**: Check required fields before invocation
  - `init.cjs` validates phase exists before returning executor context
  - Returns `{ found: false }` if phase not found

- **User-facing errors**: `error()` function provides context
  - Writes to stderr with color coding
  - Includes suggestion (e.g., "Did you mean X?")
  - Exits with code 1

## Cross-Cutting Concerns

**Logging:**
- Approach: Console output via `core.cjs::output(result, raw, stringValue)`
  - Raw mode: Plain text for machine consumption
  - JSON mode: Structured for parsing
  - Table mode: Human-readable via `profile-output.cjs`
- No persistent logs; all state in `.planning/` files

**Validation:**
- Approach: Multi-level validation
  - Config keys: `config.cjs::isValidConfigKey()` whitelist validation
  - Path safety: `security.cjs::isPathSafe()` prevents traversal attacks
  - Summary structure: `verify.cjs` schema validation
  - Phase numbers: `core.cjs::comparePhaseNum()` handles numeric sorting

**Authentication:**
- Approach: Git identity required for commits
  - `execGit()` uses system git config (user.name, user.email)
  - No API keys stored (external integrations like Brave Search use env vars)

**Multi-repo Support:**
- Approach: `.planning/config.json::sub_repos` array + parent detection
  - `findProjectRoot()` walks up to find parent with `.planning/`
  - Sub-repos detected via `.git` presence
  - Commits routed to sub-repo via `commit-to-subrepo` command

**Backwards Compatibility:**
- Approach: Legacy key mapping + migration helpers
  - `config.cjs::CONFIG_KEY_SUGGESTIONS` provides hints for old keys
  - Frontmatter parsing handles both bold (`**Field:**`) and plain (`Field:`) formats
  - Phase number normalization handles integers and decimals

---

*Architecture analysis: 2026-03-27*
