# Codebase Structure

**Analysis Date:** 2026-03-27

## Directory Layout

```
.claude/
├── agents/                          # Claude agent definitions (17 agents)
│   ├── gsd-codebase-mapper.md
│   ├── gsd-executor.md
│   ├── gsd-planner.md
│   ├── gsd-plan-checker.md
│   └── ... (14 more agents)
├── commands/gsd/                    # CLI command definitions (57 commands)
│   ├── execute-phase.md
│   ├── new-project.md
│   ├── map-codebase.md
│   └── ... (54 more commands)
├── hooks/                           # Git/Claude hooks (5 hooks)
│   ├── gsd-check-update.js
│   └── ... (4 more hooks)
├── get-shit-done/                   # Main GSD tool (v1.29.0)
│   ├── VERSION                      # Version file (1.29.0)
│   ├── bin/
│   │   ├── gsd-tools.cjs            # Main CLI binary (entry point)
│   │   └── lib/                     # Core library modules (17 .cjs files)
│   │       ├── core.cjs             # Shared utilities, path resolution, git (45KB)
│   │       ├── state.cjs            # STATE.md parsing and field operations (39KB)
│   │       ├── init.cjs             # Workflow bootstrapping (52KB)
│   │       ├── profile-output.cjs   # Output rendering (41KB)
│   │       ├── phase.cjs            # Phase CRUD and listing (33KB)
│   │       ├── commands.cjs         # Standalone utilities (33KB)
│   │       ├── verify.cjs           # Plan/summary validation (34KB)
│   │       ├── config.cjs           # Config CRUD (15KB)
│   │       ├── profile-pipeline.cjs # Model resolution (18KB)
│   │       ├── roadmap.cjs          # ROADMAP.md parsing (12KB)
│   │       ├── frontmatter.cjs      # YAML parsing (14KB)
│   │       ├── milestone.cjs        # Milestone ops (10KB)
│   │       ├── security.cjs         # Path safety (14KB)
│   │       ├── uat.cjs              # UAT checkpoint rendering (10KB)
│   │       ├── template.cjs         # Template scaffolding (7.1KB)
│   │       ├── workstream.cjs       # Workstream tracking (17KB)
│   │       └── model-profiles.cjs   # Model mappings (3.3KB)
│   ├── commands/gsd/                # Workflow command files (30+ files)
│   │   ├── workstreams.md
│   │   └── ... (duplicates of .claude/commands/gsd/)
│   ├── workflows/                   # Workflow definitions (30+ files)
│   │   ├── execute-phase.md
│   │   ├── discuss-phase.md
│   │   ├── do.md
│   │   ├── map-codebase.md
│   │   └── ... (26 more workflows)
│   ├── templates/                   # Boilerplate templates
│   │   ├── codebase/                # Codebase analysis templates (7 templates)
│   │   │   ├── stack.md
│   │   │   ├── architecture.md
│   │   │   ├── structure.md
│   │   │   ├── conventions.md
│   │   │   ├── testing.md
│   │   │   ├── integrations.md
│   │   │   └── concerns.md
│   │   ├── research-project/        # Research phase templates
│   │   │   ├── ARCHITECTURE.md
│   │   │   ├── FEATURES.md
│   │   │   ├── SUMMARY.md
│   │   │   └── ... (2 more)
│   │   ├── milestone.md             # Milestone completion template
│   │   ├── phase-prompt.md          # Phase-specific prompts
│   │   ├── summary.md               # SUMMARY.md template
│   │   ├── plan-prompt.md
│   │   ├── discussion-log.md
│   │   ├── UAT.md                   # User acceptance testing template
│   │   └── ... (20 more templates)
│   └── references/                  # Reference docs
│       ├── model-profiles.md
│       ├── git-integration.md
│       ├── phase-argument-parsing.md
│       ├── tdd.md
│       ├── ui-brand.md
│       └── ... (10 more references)
├── package.json                     # CommonJS metadata (type: commonjs)
└── [.gemini, .opencode]/            # Parallel tool versions (same structure)

.planning/
└── codebase/                        # Output directory for analysis documents
    ├── STACK.md                     # Technology stack analysis
    ├── INTEGRATIONS.md              # External service integrations
    ├── ARCHITECTURE.md              # This document
    ├── STRUCTURE.md                 # This file
    ├── CONVENTIONS.md               # Coding conventions
    ├── TESTING.md                   # Testing patterns
    └── CONCERNS.md                  # Technical debt and issues
```

## Directory Purposes

**`.claude/agents/`:**
- Purpose: Define specialized Claude agents with distinct responsibilities
- Contains: 17 markdown agent definition files
- Key files:
  - `gsd-codebase-mapper.md` (16.5KB): Analyzes codebase, produces STACK/ARCHITECTURE/etc documents
  - `gsd-executor.md` (21KB): Implements phase tasks, writes code/tests
  - `gsd-planner.md` (45KB): Creates PLAN.md from research and requirements
  - `gsd-plan-checker.md` (26KB): Validates plan structure before execution
  - `gsd-debugger.md` (43KB): Diagnoses failures and edge cases
  - `gsd-phase-researcher.md` (26KB): Deep research on phase topic
  - `gsd-ui-auditor.md`, `gsd-ui-researcher.md`, `gsd-ui-checker.md` (10-14KB each): UI-specific analysis
  - 9 more specialized agents for assumed analysis, verification, user profiling, etc.

**`.claude/commands/gsd/`:**
- Purpose: Define user-facing CLI commands with metadata and execution context
- Contains: 57 markdown command definition files
- Structure: Frontmatter (name, description, allowed-tools) + body (objective, process, success criteria)
- Examples:
  - `execute-phase.md`: Run a phase, invoke executor agent
  - `plan-phase.md`: Create plan from research
  - `new-project.md`: Initialize new project
  - `map-codebase.md`: Spawn 4 parallel mapper agents
  - `debug.md`: Troubleshoot failures
  - `help.md`: Display command help

**`.claude/get-shit-done/bin/`:**
- Purpose: CLI implementation
- `gsd-tools.cjs`: Single entry point; 100+ commands dispatched to handlers
- `lib/`: 17 specialized modules implementing command handlers

**`.claude/get-shit-done/bin/lib/`:**
- Purpose: Core functionality, modular by concern
- `core.cjs`: All shared utilities (path resolution, git, state loading, constants)
  - Used by: Every other module
  - Exports: ~50+ functions covering path, git, config, state operations
- `state.cjs`: STATE.md parsing and field extraction
  - Functions: `cmdStateLoad`, `cmdStateGet`, `cmdStateUpdate`, `stateExtractField`, `stateReplaceField`
  - Used by: Workflow state progression, agent context injection
- `phase.cjs`: Phase CRUD and listing
  - Functions: `cmdPhasesList`, `cmdPhaseAdd`, `cmdPhaseRemove`, `cmdPhaseComplete`
  - Used by: Phase management workflows
- `init.cjs`: Workflow initialization
  - Functions: `cmdInitExecutePhase`, `cmdInitPlanPhase`, `cmdInitResearchPhase`
  - Used by: Workflow bootstrapping to prepare agent context
- `profile-output.cjs`: Render state in multiple formats (JSON, table, bar chart)
  - Functions: `renderTable`, `renderProgressBar`, `renderJson`
  - Used by: Health checks, progress display
- `verify.cjs`: Plan and summary validation
  - Functions: `verifyPlanStructure`, `verifySummaryStructure`, `verifyReferences`
  - Used by: Quality gates, plan checking
- `config.cjs`: Config CRUD and validation
  - Functions: `cmdConfigGet`, `cmdConfigSet`, `cmdConfigPatch`, `buildNewProjectConfig`
  - Used by: Settings workflows, project setup
- Other modules: `roadmap`, `frontmatter`, `milestone`, `uat`, `security`, `template`, `workstream`, `profile-pipeline`, `model-profiles`, `commands`

**`.claude/get-shit-done/workflows/`:**
- Purpose: Define multi-step processes that orchestrate agents and CLI calls
- Contains: 30+ markdown files
- Patterns:
  - Each workflow: Single responsibility (execute phase, plan phase, research, etc.)
  - Step structure: Numbered steps with agent invocations or CLI calls
  - Context flow: `gsd-tools.cjs init <type>` prepares context, injected into agent prompts
  - Error handling: Checkpoints validate step completion before advancing
- Key workflows:
  - `execute-phase.md` (34KB): Main execution loop (read PLAN → agent implements → write SUMMARY)
  - `discuss-phase.md` (44KB): Collaborative discussion with planning
  - `plan-phase.md` (23KB): Plan creation from research
  - `do.md` (4.6KB): Router - maps freeform intent to best command

**`.claude/get-shit-done/templates/`:**
- Purpose: Boilerplate scaffolding for new projects and phases
- `codebase/`: 7 templates for codebase analysis (STACK.md, ARCHITECTURE.md, etc.)
- `research-project/`: 5 templates for research-focused projects
- Markdown templates: SUMMARY.md, PLAN.md, UAT.md, CONTEXT.md, phase prompts
- Includes: Frontmatter schemas, section structure examples

**`.claude/get-shit-done/references/`:**
- Purpose: Reference documentation on GSD concepts and integration points
- Examples:
  - `model-profiles.md`: How agent→model mapping works
  - `git-integration.md`: Git branch strategies and commit patterns
  - `tdd.md`: Test-driven development guidance
  - `ui-brand.md`: UI/UX guidelines for GSD output
  - `phase-argument-parsing.md`: Phase number normalization rules
  - `user-profiling.md`: User type categorization for workflow optimization

## Key File Locations

**Entry Points:**

- `C:/Users/intra/claude cowork/.claude/get-shit-done/bin/gsd-tools.cjs`: Main CLI entry point
  - Usage: `node gsd-tools.cjs <command> [args] [--raw] [--pick field]`
  - 400+ lines implementing dispatcher, argument routing, output formatting
  - Loads all lib modules on demand

- `C:/Users/intra/claude cowork/.claude/commands/gsd/<command>.md`: User-facing command definitions
  - Example: `execute-phase.md` → runs when user invokes `/gsd:execute-phase 1`
  - Frontmatter: name, description, allowed-tools, argument-hint
  - Body: objective, process, success_criteria

- `C:/Users/intra/claude cowork/.claude/get-shit-done/workflows/<workflow>.md`: Multi-step orchestration
  - Example: `execute-phase.md` chains init → agent invocation → verification
  - Referenced by command definitions via `<execution_context>`

**Configuration:**

- `.planning/config.json`: Project-level settings (git strategy, model profile, etc.)
  - Created by: `/gsd:new-project`
  - Keys: `model_profile`, `parallelization`, `commit_docs`, `git.*`, `workflow.*`

- `C:/Users/intra/claude cowork/.claude/get-shit-done/bin/lib/model-profiles.cjs`: Agent→model mappings
  - Exports: `MODEL_PROFILES` object with profile names and agent assignments
  - Example: `{ planner: "claude-opus", executor: "claude-haiku" }`

- `C:/Users/intra/claude cowork/.claude/get-shit-done/bin/lib/core.cjs`: Constants and hardcoded defaults
  - Defines: Planning directory structure, valid phase name patterns, git hooks

**Core Logic:**

- `C:/Users/intra/claude cowork/.claude/get-shit-done/bin/lib/state.cjs`: STATE.md operations
  - Main functions: Extract fields, update fields, replace with fallback, begin phase
  - Used for: Phase progression, state snapshots

- `C:/Users/intra/claude cowork/.claude/get-shit-done/bin/lib/phase.cjs`: Phase management
  - Main functions: List phases, add phase, remove phase, mark complete
  - Handles: Phase numbering (1, 1.1, 1.2, 2), sorting, archiving

- `C:/Users/intra/claude cowork/.claude/get-shit-done/bin/lib/init.cjs`: Workflow initialization
  - Main functions: `cmdInitExecutePhase`, `cmdInitPlanPhase`, `cmdInitResearchPhase`
  - Returns: Context object with paths, models, phase info for agent injection

**Testing:**

- No test files detected in `.claude/get-shit-done/` (unit tests not visible)
- QA via: Agent validation, workflow verification steps, success criteria checks

## Naming Conventions

**Files:**

- **CLI binary**: `gsd-tools.cjs` (kebab-case, .cjs for CommonJS)
- **Library modules**: `<domain>.cjs` (kebab-case, domain-specific: state, phase, config, etc.)
- **Commands**: `<action>.md` (kebab-case, imperative verbs: execute-phase, new-project)
- **Workflows**: `<action>.md` or `<action>-<object>.md` (kebab-case: execute-phase, discuss-phase)
- **Agents**: `gsd-<role>.md` (kebab-case, `gsd-` prefix: gsd-executor, gsd-planner)
- **Templates**: `<type>.md` (PascalCase for output: PLAN.md, SUMMARY.md, STATE.md)
- **References**: `<topic>.md` (kebab-case: git-integration, model-profiles)

**Directories:**

- **Phase directories**: `<number>[-name]/`
  - Examples: `1-setup/`, `2-research/`, `1.1-api-design/`, `1.2-db-schema/`
  - Numbering: Integers (1, 2, 3) or decimals (1.1, 1.2, 2.1) for sub-phases
  - Sorting: Numeric (not lexicographic) via `comparePhaseNum()`
  - Naming: Optional after number, kebab-case, descriptive

- **Config/metadata**: Uppercase (`.planning/`, `ROADMAP.md`, `STATE.md`, `MILESTONES.md`)
- **Functional**: Lowercase (`.claude/`, `bin/`, `lib/`, `workflows/`, `templates/`, `agents/`, `commands/`)

**Functions/Exports:**

- **Handler functions**: `cmd<Domain><Action>` (camelCase with Cmd prefix)
  - Examples: `cmdStateLoad`, `cmdPhaseAdd`, `cmdConfigGet`
  - Pattern: Takes `(cwd, ...args, raw)` as last parameter

- **Utility functions**: camelCase without prefix
  - Examples: `findProjectRoot`, `normalizePhaseName`, `comparePhaseNum`

- **Internal helpers**: camelCase with `Internal` suffix for private exports
  - Examples: `findPhaseInternal`, `resolveModelInternal`, `generateSlugInternal`

**Variables:**

- **Paths**: camelCase with descriptive suffix
  - Examples: `planningDir`, `phaseDir`, `configPath`, `statePath`
- **Config**: camelCase, underscores for nested paths
  - Examples: `model_profile`, `git.branching_strategy`, `workflow.research`
- **Booleans**: Prefixed with `is`, `has`, `should`, `can`
  - Examples: `isPathSafe`, `hasPhases`, `shouldCommit`, `canParallelize`

**Types/Constants:**

- **Model profiles**: `MODEL_PROFILES` (UPPER_SNAKE_CASE)
- **Valid keys**: `VALID_CONFIG_KEYS` (UPPER_SNAKE_CASE)
- **Regex patterns**: Defined inline or as module constants
- **Default values**: `DEFAULT_*` pattern (UPPER_SNAKE_CASE)

## Where to Add New Code

**New CLI Command:**

1. **Command definition**:
   - Create: `.claude/commands/gsd/<command>.md`
   - Template: Frontmatter (name, description, allowed-tools) + body with objective/process/criteria

2. **Workflow implementation** (if multi-step):
   - Create: `.claude/get-shit-done/workflows/<command>.md`
   - Reference in command definition via `<execution_context>`
   - Orchestrate steps: init context → invoke agents → verify results

3. **Handler function** (if standalone):
   - Add to: `bin/lib/<domain>.cjs` (pick appropriate domain: config, phase, state, etc.)
   - Function signature: `function cmd<Domain><Action>(cwd, ...args, raw)`
   - Export in: Dispatch table at bottom of module (or create new domain module if none fit)

4. **CLI routing**:
   - Add case in: `bin/gsd-tools.cjs` main switch statement
   - Route to handler: Import and call function

**New Agent:**

1. Create: `.claude/agents/gsd-<role>.md`
   - Template: Role definition, responsibilities, input/output format
   - Size: Typically 10-50KB with detailed instructions

2. Register in: `bin/lib/model-profiles.cjs`
   - Add agent type to MODEL_PROFILES
   - Assign default models per profile

3. Invoke from: Workflow using agent syntax
   - Prepare context via `gsd-tools.cjs init <type>`
   - Embed context in agent prompt

**New Workflow:**

1. Create: `.claude/get-shit-done/workflows/<action>.md`
   - Structure: Numbered steps, agent invocations, CLI calls, verification checkpoints
   - Use context injection: `$CONTEXT.phase_dir`, `$CONTEXT.executor_model`, etc.

2. Reference from: Command definition via `<execution_context>`
   - Or invoke inline from another workflow

**New Template:**

1. Create: `.claude/get-shit-done/templates/<name>.md`
   - Subdirectory: `templates/codebase/` for analysis, `templates/research-project/` for research
   - Include: Frontmatter schema, example sections, placeholder text

2. Register usage in: `bin/lib/template.cjs`
   - Add template loading/filling function if not already present

**Utilities:**

- **Shared helpers**: Add to `bin/lib/core.cjs` if used by multiple modules
- **Domain-specific**: Add to existing module (e.g., `state.cjs` for state functions)
- **New domain**: Create `bin/lib/<domain>.cjs` if none fit

**Configuration:**

- **New config key**:
  - Add to: `VALID_CONFIG_KEYS` set in `bin/lib/config.cjs`
  - Document in: `bin/lib/config.cjs` comment block

## Special Directories

**`.planning/` (Project workspace):**
- Purpose: Stores all project planning and state
- Generated: Yes (created by `/gsd:new-project`)
- Committed: Yes (git-tracked, except `.planning/todos/pending/` and temporary files)
- Contains:
  - `config.json`: Project settings
  - `STATE.md`: Current project state
  - `ROADMAP.md`: Phase definitions and requirements
  - `MILESTONES.md`: Shipped milestones archive
  - `phases/`: Phase directories with PLAN.md, SUMMARY.md, etc.
  - `todos/`: Pending and completed action items
  - `codebase/`: Analysis documents (STACK.md, ARCHITECTURE.md, etc.)
  - `discussions/`: Historical discussion logs
  - `archived-phases/`: Completed phases from milestones

**`.claude/get-shit-done/` (GSD tool installation):**
- Purpose: Built-in GSD framework (version-locked)
- Generated: No (distributed with Claude)
- Committed: Yes (all agents, workflows, templates, references)
- Structure: Parallel tools (`.claude`, `.gemini`, `.opencode`) maintain same layout

**`.claude/hooks/` (Git integration):**
- Purpose: Git hooks for commit workflow (if enabled)
- Generated: Yes (created by setup)
- Committed: No (in `.gitignore` typically)
- Examples: `gsd-workflow-guard.js` prevents commits during active phases

---

*Structure analysis: 2026-03-27*
