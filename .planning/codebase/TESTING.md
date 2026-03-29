# Testing Patterns

**Analysis Date:** 2026-03-27

## Test Framework

**Runner:**
- No test framework detected
- No jest.config.js, vitest.config.js, or mocha.opts found
- Project does not use automated unit tests

**Assertion Library:**
- Not applicable — no test framework in place

**Run Commands:**
```bash
# No test scripts configured in package.json
# Manual verification through CLI tools only
```

## Testing Strategy

**Approach:** Integration testing via CLI execution and hook verification

**Test Methods:**
- Hook execution is validated by running commands that trigger hooks
- Update check hook (`gsd-check-update.js`) writes cache files that are read by statusline hook
- Context monitor hook (`gsd-context-monitor.js`) validates metrics bridge file format
- Prompt guard hook (`gsd-prompt-guard.js`) performs regex pattern matching on content
- Workflow guard hook (`gsd-workflow-guard.js`) checks config.json existence and parse validity

## Hook Testing Patterns

**Hook Execution Flow:**

The GSD system validates hooks through live execution with these test-like patterns:

**1. Update Check Hook (`C:/Users/intra/claude cowork/.claude/hooks/gsd-check-update.js`):**
- Spawns background process to check npm registry
- Writes result to cache file: `~/.claude/cache/gsd-update-check.json`
- Validates cache format before statusline reads it
- Detects stale hooks by comparing version headers in hook files

**Example cache validation:**
```javascript
const result = {
  update_available: latest && installed !== latest,
  installed,
  latest: latest || 'unknown',
  checked: Math.floor(Date.now() / 1000),
  stale_hooks: staleHooks.length > 0 ? staleHooks : undefined
};
fs.writeFileSync(cacheFile, JSON.stringify(result));
```

**2. Context Monitor Hook (`C:/Users/intra/claude cowork/.claude/hooks/gsd-context-monitor.js`):**
- Reads context metrics from bridge file: `/tmp/claude-ctx-{session_id}.json`
- Validates threshold comparisons with constants:
  - `WARNING_THRESHOLD = 35%` remaining context
  - `CRITICAL_THRESHOLD = 25%` remaining context
- Tracks debounce state in `/tmp/claude-ctx-{session_id}-warned.json`
- Tests severity escalation (WARNING → CRITICAL bypasses debounce)

**Debounce test pattern:**
```javascript
const DEBOUNCE_CALLS = 5;  // min tool uses between warnings
const isCritical = remaining <= CRITICAL_THRESHOLD;
const currentLevel = isCritical ? 'critical' : 'warning';
const severityEscalated = currentLevel === 'critical' && warnData.lastLevel === 'warning';

if (!firstWarn && warnData.callsSinceWarn < DEBOUNCE_CALLS && !severityEscalated) {
  // Don't emit warning yet
  process.exit(0);
}
```

**3. Prompt Guard Hook (`C:/Users/intra/claude cowork/.claude/hooks/gsd-prompt-guard.js`):**
- Tests file content against 13 injection patterns (array in `INJECTION_PATTERNS`)
- Validates invisible Unicode detection: `[\u200B-\u200F\u2028-\u202F\uFEFF\u00AD]`
- Only scans `.planning/` directory writes
- Returns advisory warnings (non-blocking)

**Pattern test structure:**
```javascript
const INJECTION_PATTERNS = [
  /ignore\s+(all\s+)?previous\s+instructions/i,
  /you\s+are\s+now\s+(?:a|an|the)\s+/i,
  // ... 11 more patterns
];

for (const pattern of INJECTION_PATTERNS) {
  if (pattern.test(content)) {
    findings.push(pattern.source);
  }
}
```

**4. Workflow Guard Hook (`C:/Users/intra/claude cowork/.claude/hooks/gsd-workflow-guard.js`):**
- Tests config.json existence and validity
- Validates file path patterns against allowlist
- Checks context type (`tool_input?.is_subagent` or `session_type === 'task'`)

## File I/O Testing Patterns

**Core Module Tests (`C:/Users/intra/claude cowork/.claude/get-shit-done/bin/lib/core.cjs`):**

Functions are validated through usage patterns in command modules:

**`findProjectRoot()` validation:**
- Tests walk-up logic with `.planning/config.json` detection
- Validates sub_repos list checking: `.planning/config.json` contains sub_repos array
- Tests `.git` heuristic for multi-repo detection
- Prevents walking above home directory

**Test-like validation:**
```javascript
function findProjectRoot(startDir) {
  // Test 1: Early return if startDir already has .planning/
  if (fs.existsSync(path.join(resolved, '.planning'))) {
    return startDir;
  }

  // Test 2: Check parent .planning/config.json for sub_repos list
  const config = JSON.parse(fs.readFileSync(configPath, 'utf-8'));
  const subRepos = config.sub_repos || [];
  if (Array.isArray(subRepos) && subRepos.includes(topSegment)) {
    return parent;
  }

  // Test 3: Check legacy multiRepo flag
  if (config.multiRepo === true && isInsideGitRepo(parent)) {
    return parent;
  }
}
```

**`normalizeMd()` validation:**
- Tests markdownlint violation fixes (MD022, MD031, MD032, MD012, MD047)
- Validates blank line insertion around headings and code blocks
- Tests line ending normalization (`\r\n` → `\n`)

**Markdown normalization test patterns:**
```javascript
function normalizeMd(content) {
  // Test 1: Normalize line endings
  let text = content.replace(/\r\n/g, '\n');

  // Test 2: MD022 — Blank line before headings
  if (/^#{1,6}\s/.test(trimmed) && prevTrimmed !== '') {
    result.push('');
  }

  // Test 3: MD031 — Blank line before fenced code blocks
  if (/^```/.test(trimmed) && prevTrimmed !== '') {
    result.push('');
  }
}
```

## Configuration Testing

**Config Loading (`C:/Users/intra/claude cowork/.claude/get-shit-done/bin/lib/config.cjs`):**

Config validation through runtime checks:

**`isValidConfigKey()` pattern:**
```javascript
function isValidConfigKey(keyPath) {
  if (VALID_CONFIG_KEYS.has(keyPath)) return true;
  // Allow agent_skills.<agent-type> with any agent type string
  if (/^agent_skills\.[a-zA-Z0-9_-]+$/.test(keyPath)) return true;
  return false;
}
```

**Deprecated key migration:**
- Validates `depth` → `granularity` migration
- Maps old values: `{ quick: 'coarse', standard: 'standard', comprehensive: 'fine' }`
- Tests `multiRepo` boolean → `sub_repos` array conversion

**Sub-repos sync validation:**
```javascript
const currentSubRepos = parsed.sub_repos || [];
const detected = detectSubRepos(cwd);
if (JSON.stringify(sorted) !== JSON.stringify(detected)) {
  parsed.sub_repos = detected;  // Auto-sync with filesystem
}
```

## Data Structure Validation

**JSON Parsing Safety:**
- All JSON.parse() wrapped in try-catch
- Malformed config falls back to defaults
- Silent failures prevent breaking tools

**Example from context monitor:**
```javascript
try {
  const config = JSON.parse(fs.readFileSync(configPath, 'utf8'));
  if (config.hooks?.context_warnings === false) {
    process.exit(0);  // Feature disabled
  }
} catch (e) {
  // Ignore config parse errors
}
```

## Regex Pattern Testing

**Injection Pattern Validation:**
- 13 patterns tested against user content before it enters agent context
- Tested on Write/Edit operations only
- Pattern coverage includes:
  - Prompt override: `ignore previous instructions`, `disregard`, `forget`
  - Role injection: `you are now`, `pretend`
  - System tags: `<system>`, `[SYSTEM]`, `[INST]`, `<<SYS>>`
  - Instruction extraction: `print system prompt`, `show instructions`

**Pattern test setup:**
```javascript
const INJECTION_PATTERNS = [
  /ignore\s+(all\s+)?previous\s+instructions/i,
  /ignore\s+(all\s+)?above\s+instructions/i,
  // ... 11 more patterns
];

for (const pattern of INJECTION_PATTERNS) {
  if (pattern.test(content)) {
    findings.push(pattern.source);
  }
}
```

## Process Execution Testing

**Child Process Validation:**
- Timeout guards on stdin: `setTimeout(() => process.exit(0), 3000)` or `10000`
- Detached processes on Windows: `spawn(..., { detached: true })`
- Process cleanup: `child.unref()` allows parent to exit
- Stream suppression: `stdio: 'ignore'` prevents blocking

**Example from update check:**
```javascript
const stdinTimeout = setTimeout(() => process.exit(0), 10000);
process.stdin.setEncoding('utf8');
process.stdin.on('data', chunk => input += chunk);
process.stdin.on('end', () => {
  clearTimeout(stdinTimeout);
  // Process input...
});
```

## Error Case Validation

**Null/Missing File Handling:**
```javascript
function safeReadFile(filePath) {
  try {
    return fs.readFileSync(filePath, 'utf-8');
  } catch {
    return null;
  }
}
```

**Cross-platform Path Testing:**
- `toPosixPath()` normalizes separators for consistency
- Handles Windows backslashes: `p.split(path.sep).join('/')`
- Git operations use `path.sep` for platform compatibility

## Manual Testing Evidence

**Hook Integration Points:**
- Update check writes cache, statusline reads cache
- Context monitor bridge file updated by statusline, read by monitor
- Workflow guard reads config.json, validates file paths
- Prompt guard scans content before state files are written

**Configuration Tests (via CLI):**
- `/gsd:new-project` builds config with user choices + global defaults + hardcoded defaults
- `/gsd:settings` validates config key paths against `VALID_CONFIG_KEYS`
- Config migration runs automatically on load
- Sub-repos list auto-syncs with filesystem

## Coverage Gaps

**What's NOT tested:**
- No automated unit tests for helper functions
- No regression tests for markdown normalization edge cases
- No tests for Windows-specific path handling (manual verification only)
- No load tests for large `.planning/` files
- No integration tests for multi-repo detection with complex nested structures

**Recommended testing approach:**
- Add Jest or Node tap for unit tests on `core.cjs` utility functions
- Test markdown normalization with various input formats
- Validate hook timeout behavior on slow systems
- Test config migration with real project layouts

---

*Testing analysis: 2026-03-27*
