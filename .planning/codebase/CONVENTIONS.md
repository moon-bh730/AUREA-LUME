# Coding Conventions

**Analysis Date:** 2026-03-27

## Naming Patterns

**Files:**
- CommonJS module files use `.cjs` extension: `core.cjs`, `config.cjs`, `state.cjs`
- Hooks use kebab-case with `gsd-` prefix: `gsd-check-update.js`, `gsd-context-monitor.js`, `gsd-prompt-guard.js`
- Markdown documentation uses UPPERCASE: `STATE.md`, `ROADMAP.md`, `VALIDATION.md`
- Workflow files use kebab-case: `execute-phase.md`, `plan-phase.md`, `new-project.md`
- Agent definition files use kebab-case with `gsd-` prefix: `gsd-codebase-mapper.md`, `gsd-executor.md`

**Functions:**
- Use camelCase: `toPosixPath()`, `detectSubRepos()`, `findProjectRoot()`, `reapStaleTempFiles()`
- Command functions prefixed with `cmd`: `cmdStateLoad()`, `cmdConfigGet()`, `cmdPhaseAdd()`, `cmdMilestoneComplete()`
- Helper/utility functions use descriptive camelCase: `stateExtractField()`, `isValidConfigKey()`, `isGitIgnored()`, `normalizeMd()`
- Boolean checkers: `isInsideFencedBlock()`, `isClosingFence()`, `isGitIgnored()` (prefix with `is`)

**Variables:**
- Local variables use camelCase: `configPath`, `tmpDir`, `staleHooks`, `inProgress`
- Constants use UPPERCASE_SNAKE_CASE: `AUTO_COMPACT_BUFFER_PCT`, `WARNING_THRESHOLD`, `CRITICAL_THRESHOLD`, `VALID_CONFIG_KEYS`
- Private/internal flags use underscore prefix: `_auto_chain_active` (in config objects)
- State/metadata fields use snake_case: `session_id`, `remaining_percentage`, `used_pct`, `update_available`

**Types:**
- Configuration object keys use snake_case in JSON: `model_profile`, `commit_docs`, `phase_naming`, `branching_strategy`
- Nested config uses dot notation for paths: `workflow.research`, `git.branching_strategy`, `planning.commit_docs`, `agent_skills.<agent-type>`

## Code Style

**Formatting:**
- No explicit formatter detected (no .prettierrc, eslint config)
- Consistent 2-space indentation observed throughout
- Line endings normalized to LF for cross-platform consistency

**Linting:**
- No linter configuration found in project
- Code follows implicit Node.js/JavaScript conventions
- JSDoc comments used for function documentation (see patterns below)

## Import Organization

**Order:**
1. Built-in Node.js modules (`fs`, `path`, `os`, `child_process`, `crypto`)
2. Local/relative imports (require('./core.cjs'), require('./model-profiles.cjs'))
3. Function declarations follow after imports

**Path Aliases:**
- No path aliases detected
- Uses relative requires: `require('./core.cjs')`, `require('./frontmatter.cjs')`
- Module resolution follows CommonJS standard with `.cjs` extension

**Example from `C:/Users/intra/claude cowork/.claude/get-shit-done/bin/lib/config.cjs`:**
```javascript
const fs = require('fs');
const path = require('path');
const { output, error, planningRoot } = require('./core.cjs');
const {
  VALID_PROFILES,
  getAgentToModelMapForProfile,
  formatAgentToModelMapAsTable,
} = require('./model-profiles.cjs');
```

## Error Handling

**Patterns:**
- Silent failures with empty catch blocks: `catch { /* intentionally empty */ }`
- Comment explicitly marking intended silent errors
- Try-catch wraps risky I/O operations (file reads, child process spawns)
- Early exit on validation failures: `if (!value) { process.exit(1); }`
- Non-critical operations fail silently to prevent cascading failures

**Examples:**
```javascript
try {
  const stat = fs.statSync(fullPath);
  // ... process stat ...
} catch {
  // File may have been removed between readdir and stat — ignore
}

try {
  const versionMatch = content.match(/\/\/ gsd-hook-version:\s*(.+)/);
  const hookVersion = versionMatch[1].trim();
} catch (e) {
  // No version header at all — definitely stale
}
```

## Logging

**Framework:** `console` (implicit via `process.stdout.write()`, `process.stderr.write()`)

**Patterns:**
- Direct stdout/stderr writes: `fs.writeSync(1, data)`, `fs.writeSync(2, 'Error: ' + message)`
- Prefer `fs.writeSync()` over `process.stdout.write()` for reliable flushing before exit
- Buffering guard: blocks until kernel accepts bytes instead of async write
- Silent failures in non-critical paths — never log errors in hooks
- Context and metrics written to bridge files for inter-process communication: `/tmp/claude-ctx-{session_id}.json`

**Example from statusline hook:**
```javascript
fs.writeSync(1, data);  // Blocks until kernel accepts bytes
// Instead of: process.stdout.write(data);
```

## Comments

**When to Comment:**
- Explain the "why" not the "what" — code structure explains what it does
- Document non-obvious algorithm choices or workarounds
- Note issue numbers for context: `// See #775` or `// See #1162`
- Mark intentional silent failures: `/* intentionally empty */`
- Document timeout guards and cross-platform concerns

**JSDoc/TSDoc:**
- Function documentation uses JSDoc blocks
- Parameters documented with type annotations: `@param {string} prefix`
- Return types documented: `@return {boolean}` or implicit in function
- Multi-line descriptions for complex functions

**Example from `core.cjs`:**
```javascript
/**
 * Walk up from `startDir` to find the project root that owns `.planning/`.
 *
 * In multi-repo workspaces, Claude may open inside a sub-repo (e.g. `backend/`)
 * instead of the project root. This function prevents `.planning/` from being
 * created inside the sub-repo by locating the nearest ancestor that already has
 * a `.planning/` directory.
 *
 * Detection strategy (checked in order for each ancestor):
 * 1. Parent has `.planning/config.json` with `sub_repos` listing this directory
 * 2. Parent has `.planning/config.json` with `multiRepo: true` (legacy format)
 * 3. Parent has `.planning/` and current dir has its own `.git` (heuristic)
 *
 * Returns `startDir` unchanged when no ancestor `.planning/` is found (first-run
 * or single-repo projects).
 */
function findProjectRoot(startDir) {
```

## Function Design

**Size:** No strict limit observed; functions range from 5-50 lines, with longer functions handling complex orchestration

**Parameters:**
- Prefer explicit parameters over options objects for simple functions
- Options objects for complex configuration: `{ maxAgeMs = 5 * 60 * 1000, dirsOnly = false } = {}`
- Destructuring used in function bodies for clarity

**Return Values:**
- Early exit pattern for guard clauses: `if (!valid) { process.exit(1); }`
- Return raw values from helpers, objects from command functions
- Null returned for missing values: `return null;`
- Command functions return via `output()` helper instead of explicit return

**Example of parameter handling:**
```javascript
function reapStaleTempFiles(prefix = 'gsd-', { maxAgeMs = 5 * 60 * 1000, dirsOnly = false } = {}) {
  // Default parameters with destructured options object
}

function loadConfig(cwd) {
  const get = (key, nested) => {
    // Helper closure captures cwd context
    if (parsed[key] !== undefined) return parsed[key];
    if (nested && parsed[nested.section] && parsed[nested.section][nested.field] !== undefined) {
      return parsed[nested.section][nested.field];
    }
    return undefined;
  };
}
```

## Module Design

**Exports:**
- CommonJS module.exports used throughout
- Exports are object literals with named functions
- No default exports (all named)

**Example from `core.cjs`:**
```javascript
module.exports = {
  toPosixPath,
  detectSubRepos,
  findProjectRoot,
  reapStaleTempFiles,
  output,
  error,
  safeReadFile,
  loadConfig,
  // ... more exports
};
```

**Barrel Files:**
- Not used in this project
- Each module (`core.cjs`, `config.cjs`, `state.cjs`) exports its own functions
- Imported selectively via destructuring: `const { output, error } = require('./core.cjs')`

## String Handling

**Templates:**
- Template literals used for multi-line strings and interpolation
- Shell commands use template literals with escape sequences: `` `\`npm view\`...` ``
- ANSI escape codes for colored output: `\x1b[32m`, `\x1b[0m`, `\x1b[33m`

**Example:**
```javascript
ctx = ` \x1b[32m${bar} ${used}%\x1b[0m`;  // Green color for low context use
```

## Regular Expressions

**Patterns:**
- Injection detection patterns compiled as constants: `INJECTION_PATTERNS` array
- Markdown pattern matching for heading/code block detection: `/^#{1,6}\s/`, `/^```/`
- Config key validation with dynamic patterns: `/^agent_skills\.[a-zA-Z0-9_-]+$/`
- Flags used: `i` for case-insensitive, `m` for multiline

## Async Patterns

**Concurrency:**
- Child processes spawned with `spawn()` for background tasks
- Detached processes on Windows: `detached: true` for proper cleanup
- Process streams suppressed: `stdio: 'ignore'` to prevent blocking
- No promises or async/await used (CommonJS, Node.js synchronous approach)

**Example from update check:**
```javascript
const child = spawn(process.execPath, ['-e', `...`], {
  stdio: 'ignore',
  windowsHide: true,
  detached: true  // Required on Windows for proper process detachment
});
child.unref();  // Allow parent to exit without waiting
```

---

*Convention analysis: 2026-03-27*
