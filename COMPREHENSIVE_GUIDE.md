# Claude Code Project Index - Comprehensive Guide

## Table of Contents
1. [What Is This?](#what-is-this)
2. [Why Does This Exist?](#why-does-this-exist)
3. [How Does It Work?](#how-does-it-work)
4. [Where Is Everything?](#where-is-everything)
5. [Architecture Deep Dive](#architecture-deep-dive)
6. [Usage Patterns & Workflows](#usage-patterns--workflows)
7. [Technical Implementation](#technical-implementation)
8. [Extending & Customizing](#extending--customizing)

---

## What Is This?

**Claude Code Project Index** is an intelligent codebase indexing system that gives Claude Code "architectural awareness" of your project. Think of it as giving Claude a comprehensive map of your codebase before it starts working.

### The Core Concept

When you work on a codebase, Claude Code normally:
- Has no overview of the project structure
- Doesn't know what functions/classes exist
- Can't see relationships between code files
- Might duplicate existing functionality
- Doesn't know where to place new code

**This tool solves that by creating a compressed JSON index** that contains:
- All functions and classes with signatures
- Call graphs (what calls what)
- Directory structure
- Import dependencies
- Documentation structure
- File purposes and directory organization

### Key Features

1. **Automatic Generation**: Add `-i` to any prompt to auto-create/update the index
2. **Smart Caching**: Remembers your preferred size, only regenerates when files change
3. **Size Control**: Target specific token sizes (1k-100k for Claude, up to 800k for external AI)
4. **Multi-Language Support**: Full parsing for Python/JS/TS/Shell, tracking for 20+ languages
5. **Three Usage Modes**: Direct reference, subagent analysis, or clipboard export
6. **Hook Integration**: Automatically maintains index as you work

---

## Why Does This Exist?

### The Problem: Architectural Blindness

Claude Code operates on individual files and lacks holistic project understanding. This leads to:

**Code Duplication**: Creating functions that already exist elsewhere
```python
# You ask: "Create a function to parse user input"
# Claude creates parse_user_input() in utils.py
# But parse_input() already exists in validators.py!
```

**Misplaced Code**: Putting code in the wrong location
```python
# Claude adds authentication logic to routes.py
# When it should go in auth/middleware.py (following project structure)
```

**Broken Dependencies**: Not understanding what depends on what
```python
# You ask: "Refactor the process_data function"
# Claude changes the signature
# Breaks 15 callers across 8 files that it didn't know about
```

**Inefficient Navigation**: Wasting tokens searching for relevant code
```
User: "Fix the authentication bug"
Claude: "Let me search... checking routes... checking models... checking utils..."
# Uses up context window just finding the auth code
```

### The Solution: Architectural Awareness

With PROJECT_INDEX, Claude knows:
- **What exists**: All functions, classes, and their purposes
- **Where things are**: File organization and directory structure
- **How it connects**: Call graphs and dependencies
- **What to avoid**: Dead code, deprecated functions, test files

This enables:
- ✅ Intelligent code placement
- ✅ Avoiding duplication
- ✅ Understanding impact of changes
- ✅ Finding relevant code instantly
- ✅ Following existing patterns

---

## How Does It Work?

### The Big Picture

```
┌─────────────────────────────────────────────────────────────┐
│  YOU: "fix the auth bug -i"                                 │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│  UserPromptSubmit Hook (i_flag_hook.py)                     │
│  • Detects -i flag                                          │
│  • Checks if PROJECT_INDEX.json needs regeneration          │
│  • Generates/updates index if needed                        │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│  PROJECT_INDEX.json Created/Updated                         │
│  • Scans all code files (respects .gitignore)               │
│  • Extracts functions, classes, signatures                  │
│  • Builds call graphs and dependency maps                   │
│  • Compresses to fit target token size                      │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│  Claude Code Main Agent                                     │
│  • Receives clean prompt: "fix the auth bug"                │
│  • Knows to use index-analyzer subagent                     │
│  • Gets strategic guidance on where to look                 │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│  index-analyzer Subagent                                    │
│  • Reads PROJECT_INDEX.json                                 │
│  • Identifies auth-related functions                        │
│  • Traces call graphs and dependencies                      │
│  • Returns: "Check auth/middleware.py:authenticate()..."    │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│  Claude Works on Fix                                        │
│  • Reads correct files immediately                          │
│  • Understands what calls the function                      │
│  • Knows impact of changes                                  │
│  • Fixes bug efficiently                                    │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│  Stop Hook (stop_hook.py)                                   │
│  • Session ends                                             │
│  • Automatically regenerates index with latest changes      │
│  • Ready for next session                                   │
└─────────────────────────────────────────────────────────────┘
```

### The Three Usage Modes

#### Mode 1: Direct Reference (Small Projects)
```bash
@PROJECT_INDEX.json what functions call authenticate_user?
```

**How it works**:
- You reference PROJECT_INDEX.json directly in prompts
- Claude's main agent reads the entire index
- Best for small projects where index fits comfortably in context

**When to use**:
- Index < 20k tokens
- Simple queries about code structure
- Quick lookups

#### Mode 2: Subagent Analysis (Medium Projects)
```bash
claude "refactor the auth system -i"
```

**How it works**:
1. Hook generates/updates index
2. Main agent invokes index-analyzer subagent
3. Subagent analyzes index separately
4. Returns only relevant findings to main agent
5. Main agent works with focused context

**When to use**:
- Index 20k-100k tokens
- Complex refactoring or feature work
- Need deep call graph analysis

#### Mode 3: Clipboard Export (Large Projects)
```bash
claude "analyze architecture -ic200"
```

**How it works**:
1. Hook generates large index (up to 800k tokens)
2. Copies index + instructions to clipboard
3. You paste into external AI (Gemini, ChatGPT, Claude.ai)
4. External AI analyzes and provides insights
5. You paste insights back to Claude Code

**When to use**:
- Index > 100k tokens
- Architectural reviews
- Need larger context windows
- Working with AI that supports 200k+ tokens

---

## Where Is Everything?

### Repository Structure

```
claude-code-project-index/
├── 📄 README.md              # User-facing quick start guide
├── 📄 LICENSE                # MIT License
├── 📄 CLAUDE.md              # Project instructions for Claude
├── 📄 PROJECT_INDEX.json     # Self-referential index
├── 📄 .gitignore             # Git ignore patterns
│
├── 🔧 install.sh             # Installation script
├── 🔧 uninstall.sh           # Uninstallation script
│
├── 📁 scripts/               # Core implementation
│   ├── project_index.py      # Main indexer (builds PROJECT_INDEX.json)
│   ├── index_utils.py        # Shared parsing utilities
│   ├── i_flag_hook.py        # UserPromptSubmit hook (-i flag detector)
│   ├── stop_hook.py          # Stop hook (auto-refresh)
│   ├── find_python.sh        # Python version finder
│   └── run_python.sh         # Python execution wrapper
│
└── 📁 agents/                # Claude Code agents
    └── index-analyzer.md     # Deep analysis subagent
```

### Installation Locations

When installed via `install.sh`, files are copied to:

```
~/.claude-code-project-index/     # Main installation
├── scripts/                      # All Python and shell scripts
│   ├── project_index.py
│   ├── index_utils.py
│   ├── i_flag_hook.py
│   ├── stop_hook.py
│   ├── find_python.sh
│   └── run_python.sh
├── .python_cmd                   # Saved Python command
├── install.sh
├── uninstall.sh
└── README.md

~/.claude/settings.json           # Hook configuration
~/.claude/commands/index.md       # /index command definition
~/.claude/agents/index-analyzer.md # Subagent for analysis
```

### Generated Files (Per Project)

```
your-project/
├── PROJECT_INDEX.json            # Generated index
└── .clipboard_content.txt        # Clipboard export (when using -ic)
```

---

## Architecture Deep Dive

### Component 1: Index Generation (project_index.py)

**Purpose**: Scan codebase and create compressed JSON index

**Process**:
1. **Discovery**: Find files using `git ls-files` or manual scan
2. **Parsing**: Extract signatures based on file type
3. **Analysis**: Build call graphs and dependency maps
4. **Compression**: Apply progressive compression to meet size target
5. **Output**: Write minified JSON to PROJECT_INDEX.json

**Key Functions**:
- `build_index()` - Main orchestrator (line 109)
- `generate_tree_structure()` - Create directory tree (line 40)
- `convert_to_enhanced_dense_format()` - Compress to dense format (line 404)
- `compress_if_needed()` - Progressive compression (line 529)

**Compression Strategy**:
```python
# Progressive compression steps:
1. Reduce tree to 10 items
2. Truncate docstrings to 40 chars
3. Remove docstrings entirely
4. Remove documentation map
5. Emergency: Keep most important files only
```

### Component 2: Language Parsers (index_utils.py)

**Purpose**: Extract structured information from source code

**Supported Languages**:

| Language | Extension | Extracts | Status |
|----------|-----------|----------|--------|
| Python | .py | Functions, classes, methods, docstrings, calls, imports | Full parsing |
| JavaScript | .js, .jsx | Functions, classes, methods, calls, imports | Full parsing |
| TypeScript | .ts, .tsx | + Type aliases, interfaces, enums | Full parsing |
| Shell | .sh, .bash | Functions, variables, source imports | Full parsing |
| Go, Rust, Java, etc. | Various | File listing only | Track only |

**Extraction Examples**:

Python function:
```python
def authenticate_user(username: str, password: str) -> Optional[User]:
    """Verify user credentials and return User object."""
    # Implementation...
```

Becomes:
```json
{
  "authenticate_user": {
    "line": 42,
    "signature": "(username: str, password: str) -> Optional[User]",
    "doc": "Verify user credentials and return User object.",
    "calls": ["hash_password", "get_user_from_db"],
    "called_by": ["login_handler", "api_authenticate"]
  }
}
```

**Key Parser Functions**:
- `extract_python_signatures()` - Parse Python files (line 161)
- `extract_javascript_signatures()` - Parse JS/TS files (line 545)
- `extract_shell_signatures()` - Parse shell scripts (line 928)
- `extract_function_calls_*()` - Build call graphs

### Component 3: Hook System

#### UserPromptSubmit Hook (i_flag_hook.py)

**Purpose**: Detect `-i` flag and manage index generation

**Flow**:
```python
# Line 566-777
1. Parse prompt for -i or -ic flag
2. Extract target size (or use remembered size)
3. Find project root
4. Check if regeneration needed:
   - No index exists?
   - Files changed (hash mismatch)?
   - Different size requested?
5. Generate/update index if needed
6. For -ic: Copy to clipboard
7. For -i: Prepare for subagent
8. Return modified context to Claude
```

**Smart Caching**:
```python
# Only regenerates when necessary
def should_regenerate_index(project_root, index_path, requested_size_k):
    # Check file hash
    current_hash = calculate_files_hash(project_root)
    last_hash = index['_meta']['files_hash']

    if current_hash != last_hash:
        return True, "Files changed"

    # Check size difference
    if abs(requested_size_k - last_target) > 2:
        return True, "Different size"

    return False, "Using cached index"
```

**Size Memory**:
```python
# Remembers your last -i size
-i50    # First use: 50k
-i      # Next use: remembers 50k
-i75    # Updates to 75k
-i      # Now remembers 75k
```

#### Stop Hook (stop_hook.py)

**Purpose**: Auto-refresh index after session ends

**Process**:
1. Find PROJECT_INDEX.json in current/parent directories
2. Locate project_index.py script
3. Run indexer silently
4. Notify user of refresh

**Why?**: Captures all changes made during the session, ensuring the index is always current.

### Component 4: Subagent (index-analyzer.md)

**Purpose**: Deep analysis of PROJECT_INDEX.json using ultrathinking

**Capabilities**:
- Trace complete call graphs
- Identify dead code
- Map dependencies
- Provide strategic recommendations
- Impact analysis

**Ultrathinking Framework**:
```markdown
1. Understanding Intent
   - What is user really trying to accomplish?
   - What level of understanding needed?

2. Code Relationship Analysis
   - Call graphs (calls + called_by)
   - Dependencies (imports)
   - Impact radius
   - Patterns

3. Strategic Recommendations
   - Which files to read first
   - Minimum set of files needed
   - Where to place new code
   - What patterns to follow
```

**Output Format**:
```markdown
## 🧠 Code Intelligence Analysis

### ESSENTIAL CODE PATHS
- **auth/middleware.py**
  - `authenticate()` [line 42] - Main auth entry point
  - Called by: login_handler, api_authenticate
  - Calls: verify_token, get_user

### ARCHITECTURAL INSIGHTS
- Uses JWT token pattern
- Session stored in Redis
- Auth middleware runs on all /api/* routes

### STRATEGIC RECOMMENDATIONS
1. Start by reading: auth/middleware.py:authenticate()
2. Check callers in: routes/api.py, routes/auth.py
3. Safe to modify: Token validation logic
4. Avoid changing: Function signature (15 callers)
```

---

## Usage Patterns & Workflows

### Workflow 1: Initial Setup

```bash
# Install globally
curl -fsSL https://raw.githubusercontent.com/ericbuess/claude-code-project-index/main/install.sh | bash

# Navigate to your project
cd ~/my-project

# First use - creates index
claude "understand the codebase structure -i"

# Index is created at ~/my-project/PROJECT_INDEX.json
# Future sessions auto-update this index
```

### Workflow 2: Feature Development

```bash
# You want to add a new feature
claude "add rate limiting to API endpoints -i"

# Behind the scenes:
# 1. Hook checks if index exists/current
# 2. Regenerates if files changed
# 3. Claude gets index-aware context
# 4. Subagent analyzes: "API endpoints in routes/api.py, middleware in middleware/"
# 5. Claude implements following existing patterns
```

### Workflow 3: Bug Fixing

```bash
# Quick bug fix
claude "fix the authentication timeout issue -i"

# What happens:
# 1. Index identifies auth-related code
# 2. Subagent traces: authenticate() -> verify_token() -> check_expiry()
# 3. Provides call graph showing all auth flow
# 4. Claude fixes issue with full context
```

### Workflow 4: Refactoring

```bash
# Large refactoring task
claude "refactor database layer to use async -i75"

# Process:
# 1. Generates 75k token index (larger for complex task)
# 2. Subagent identifies all DB functions
# 3. Maps call graph: which functions call DB functions
# 4. Shows impact: "23 functions need updating across 8 files"
# 5. Claude refactors systematically
```

### Workflow 5: Architecture Review

```bash
# Need deep analysis for external AI
claude "comprehensive architecture review -ic200"

# Flow:
# 1. Generates 200k token index
# 2. Copies to clipboard with analysis instructions
# 3. You paste to Gemini/ChatGPT (larger context)
# 4. External AI provides architectural insights
# 5. You paste insights back to Claude Code
# 6. Claude implements recommendations
```

### Workflow 6: Code Exploration

```bash
# Understanding unfamiliar codebase
claude "explain how the user authentication system works -i"

# Result:
# 1. Subagent traces auth flow
# 2. Identifies: login -> authenticate -> verify -> session
# 3. Maps all involved files and functions
# 4. Shows you the complete authentication pipeline
```

### Workflow 7: Manual Index Creation

```bash
# Create/update index manually
/index

# Or via command line
cd ~/my-project
python3 ~/.claude-code-project-index/scripts/project_index.py
```

---

## Technical Implementation

### Index Format (Dense Compressed)

**Standard Format** (readable):
```json
{
  "indexed_at": "2025-01-15T10:30:00",
  "root": "/home/user/project",
  "files": {
    "auth/middleware.py": {
      "language": "python",
      "parsed": true,
      "functions": {
        "authenticate": {
          "line": 42,
          "signature": "(request: Request) -> Optional[User]",
          "doc": "Verify user credentials",
          "calls": ["verify_token", "get_user"],
          "called_by": ["login_handler"]
        }
      }
    }
  }
}
```

**Compressed Format** (actual):
```json
{
  "at": "2025-01-15T10:30:00",
  "root": ".",
  "f": {
    "auth/middleware.py": [
      "p",
      ["authenticate:42:(request:Request)>Optional[User]:verify_token,get_user:Verify user credentials"]
    ]
  },
  "g": [
    ["authenticate", "verify_token"],
    ["authenticate", "get_user"],
    ["login_handler", "authenticate"]
  ]
}
```

**Compression Savings**: ~50% size reduction

**Field Mappings**:
- `at` = indexed_at
- `f` = files
- `g` = call graph edges
- `d` = documentation map
- `deps` = dependencies
- `p` = python, `j` = javascript, `t` = typescript, `s` = shell

**Function Format**:
```
name:line:signature:calls:docstring
authenticate:42:(request:Request)>Optional[User]:verify_token,get_user:Verify credentials
```

### Metadata Tracking

```json
{
  "_meta": {
    "generated_at": 1705315800,
    "target_size_k": 50,
    "actual_size_k": 47,
    "files_hash": "a1b2c3d4e5f6g7h8",
    "compression_ratio": "94.0%",
    "last_interactive_size_k": 50
  }
}
```

**Fields**:
- `generated_at`: Timestamp for staleness check
- `target_size_k`: Requested token size
- `actual_size_k`: Actual index size
- `files_hash`: Hash of file paths + mtimes
- `compression_ratio`: How much of target used
- `last_interactive_size_k`: Remembered -i size

### Token Size Calculation

```python
# Rough estimation: 4 characters ≈ 1 token
target_size_k = 50  # 50k tokens
target_bytes = 50 * 1000 * 4  # 200,000 bytes

# Progressive compression to fit
while len(json.dumps(index)) > target_bytes:
    compress_more()
```

**Size Limits**:
- `-i` mode: 1k - 100k tokens (leaves room for Claude's reasoning)
- `-ic` mode: 1k - 800k tokens (for external AI)
- Default: 50k tokens

### Call Graph Construction

**Two-phase process**:

Phase 1: Extract calls
```python
def extract_function_calls_python(body: str, all_functions: Set[str]):
    calls = set()
    # Find: function_name(
    for match in re.finditer(r'\b(\w+)\s*\(', body):
        func = match.group(1)
        if func in all_functions:
            calls.add(func)
    return calls
```

Phase 2: Build bidirectional graph
```python
# Forward: what this calls
calls_map = {
    "authenticate": ["verify_token", "get_user"]
}

# Reverse: what calls this
called_by_map = {
    "verify_token": ["authenticate"],
    "get_user": ["authenticate", "refresh_session"]
}
```

### Gitignore Integration

**Priority**:
1. Hardcoded IGNORE_DIRS (security)
2. Project .gitignore patterns
3. git ls-files (if available)

**Pattern Matching**:
```python
def matches_gitignore_pattern(path, patterns, root):
    # Check directory names
    for part in path.parts:
        if fnmatch(part, pattern):
            return True

    # Check full paths
    if fnmatch(str(path), pattern):
        return True

    # Check wildcards
    if fnmatch(str(path), f'**/{pattern}'):
        return True
```

### Python Version Detection

**find_python.sh** searches for:
1. Virtual environment Python
2. Common commands (python3, python)
3. Versioned commands (python3.13 down to python3.8)
4. Homebrew locations (macOS)
5. Returns newest version ≥ 3.8

**Saved for reuse**:
```bash
echo "$PYTHON_CMD" > ~/.claude-code-project-index/.python_cmd
```

---

## Extending & Customizing

### Adding Language Support

**Full parsing** (extracts functions/classes):

1. Add to `PARSEABLE_LANGUAGES` in index_utils.py:
```python
PARSEABLE_LANGUAGES = {
    '.py': 'python',
    '.rb': 'ruby',  # Add Ruby
}
```

2. Create parser function:
```python
def extract_ruby_signatures(content: str) -> Dict:
    result = {
        'functions': {},
        'classes': {},
    }
    # Parse Ruby code
    return result
```

3. Add to project_index.py:
```python
if file_path.suffix == '.rb':
    extracted = extract_ruby_signatures(content)
```

**File tracking only**:

Just add to `CODE_EXTENSIONS`:
```python
CODE_EXTENSIONS = {
    '.py', '.js',
    '.go',  # Add Go tracking
}
```

### Customizing Compression

Modify `compress_if_needed()` in project_index.py:

```python
def compress_if_needed(dense_index, target_size):
    # Add custom compression step

    # Step 6: Remove call graph for non-core files
    core_files = ['auth/', 'api/', 'models/']
    for path in list(dense_index['f'].keys()):
        if not any(path.startswith(core) for core in core_files):
            # Remove calls from this file
            if len(file_data) > 1:
                # Keep functions but remove call info
                pass
```

### Adding Project-Specific Ignore Patterns

Create `.gitignore` entries:
```bash
# Already ignored by default:
node_modules/
__pycache__/
.venv/

# Add custom ignores:
legacy/
deprecated/
backup/
```

Or modify `IGNORE_DIRS` in index_utils.py:
```python
IGNORE_DIRS = {
    '.git', 'node_modules', '__pycache__',
    'legacy',  # Custom ignore
}
```

### Customizing Index Content

**Filter by file patterns**:
```python
def should_index_file(path, root_path):
    # Only index src/ and lib/
    rel_path = path.relative_to(root_path)
    if not (str(rel_path).startswith('src/') or
            str(rel_path).startswith('lib/')):
        return False

    # Original checks...
    return True
```

**Add custom metadata**:
```python
def build_index(root_dir):
    index = {
        # Standard fields...
        'custom': {
            'project_type': 'web_api',
            'framework': 'fastapi',
            'version': '1.0.0'
        }
    }
```

### Adjusting Timeouts

For large projects, increase timeouts:

**i_flag_hook.py** (line 204):
```python
timeout=30,  # Change to 60 for large projects
```

**stop_hook.py** (line 68):
```python
timeout=10   # Change to 30 for large projects
```

### Custom Subagent Prompts

Edit `~/.claude/agents/index-analyzer.md`:

```markdown
## YOUR PRIMARY DIRECTIVE

For this project specifically:
1. Always check security implications
2. Focus on API endpoint patterns
3. Verify database migration compatibility
4. Check for breaking changes in public API

[Rest of agent definition...]
```

### Size Optimization Strategies

**For very large projects**:

1. **Selective indexing**:
```python
# Only parse files in critical directories
CRITICAL_DIRS = ['src/core', 'src/api', 'src/models']

def should_index_file(path, root):
    rel = path.relative_to(root)
    if not any(str(rel).startswith(d) for d in CRITICAL_DIRS):
        return False
    return True
```

2. **Reduce detail level**:
```python
# Skip docstrings entirely
def truncate_doc(doc, max_len=0):  # Changed from 80 to 0
    return ''
```

3. **Limit depth**:
```python
# Shallower tree
MAX_TREE_DEPTH = 3  # Changed from 5
```

### Creating Custom Commands

Add alongside `/index`:

`~/.claude/commands/analyze-deps.md`:
```markdown
---
name: analyze-deps
description: Deep dependency analysis using PROJECT_INDEX
---

Run the index-analyzer subagent to analyze dependencies:

1. Read PROJECT_INDEX.json
2. Build complete dependency graph
3. Identify circular dependencies
4. Find unused dependencies
5. Suggest optimization opportunities
```

### Integration with CI/CD

**Pre-commit hook** (validate index is current):
```bash
#!/bin/bash
# .git/hooks/pre-commit

if [ -f PROJECT_INDEX.json ]; then
    python3 ~/.claude-code-project-index/scripts/project_index.py
    git add PROJECT_INDEX.json
fi
```

**GitHub Action** (generate index on PR):
```yaml
name: Generate Index
on: pull_request
jobs:
  index:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Generate index
        run: |
          curl -fsSL https://raw.githubusercontent.com/ericbuess/claude-code-project-index/main/install.sh | bash
          /index
      - name: Upload index
        uses: actions/upload-artifact@v2
        with:
          name: project-index
          path: PROJECT_INDEX.json
```

---

## Troubleshooting Guide

### Index Not Generating

**Symptom**: `-i` flag doesn't create PROJECT_INDEX.json

**Checks**:
```bash
# 1. Verify hooks installed
cat ~/.claude/settings.json | grep i_flag_hook

# 2. Check Python
python3 --version  # Need 3.8+

# 3. Manual generation
python3 ~/.claude-code-project-index/scripts/project_index.py

# 4. Check for errors
tail -f ~/.claude/logs/*  # If logs exist
```

### Index Too Large

**Symptom**: Index exceeds 100k tokens

**Solutions**:
```bash
# 1. Use smaller target
claude "your task -i30"  # Target 30k instead of 50k

# 2. Ignore more directories
echo "tests/" >> .gitignore
echo "docs/" >> .gitignore

# 3. Customize compression
# Edit compress_if_needed() to be more aggressive
```

### Performance Issues

**Symptom**: Indexing takes too long

**Solutions**:
```bash
# 1. Reduce MAX_FILES limit
# Edit project_index.py line 35:
MAX_FILES = 5000  # Down from 10000

# 2. Use git ls-files (faster)
# Ensure you're in a git repository

# 3. Skip large directories
echo "vendor/" >> .gitignore
echo "third_party/" >> .gitignore
```

### Clipboard Not Working

**Symptom**: `-ic` doesn't copy to clipboard

**Solutions**:
```bash
# 1. Install pyperclip
pip install pyperclip

# 2. For SSH sessions, content saved to file
cat .clipboard_content.txt | pbcopy  # macOS
cat .clipboard_content.txt | xclip   # Linux

# 3. Use VM Bridge for unlimited clipboard over SSH
# See: https://github.com/ericbuess/vm-bridge
```

---

## Best Practices

### When to Use Each Mode

| Scenario | Mode | Flag | Token Size |
|----------|------|------|------------|
| Quick code lookup | Direct | `@PROJECT_INDEX.json` | < 20k |
| Feature development | Subagent | `-i` | 30-50k |
| Large refactoring | Subagent | `-i75` | 50-75k |
| Architecture review | Clipboard | `-ic200` | 100-200k |
| Multi-project analysis | Clipboard | `-ic500` | 200-500k |

### Optimizing Index Size

**For your first index**:
```bash
# Start with default
claude "understand codebase -i"

# Check actual size in _meta
cat PROJECT_INDEX.json | grep actual_size_k

# Adjust if needed
claude "refactor auth -i75"  # If you need more detail
```

**Size recommendations**:
- **< 1000 files**: `-i30` (30k tokens)
- **1000-5000 files**: `-i50` (50k tokens) - default
- **5000-10000 files**: `-i75` (75k tokens)
- **> 10000 files**: `-ic200` (use clipboard mode)

### Maintaining Index Quality

1. **Let hooks handle it**: Don't manually regenerate unless needed
2. **Clean .gitignore**: Ensure test files, builds excluded
3. **One index per project**: Don't commit PROJECT_INDEX.json to git
4. **Regenerate on major changes**: After big refactors, run `/index`

### Security Considerations

**Never index**:
- Secrets, API keys, passwords
- `.env` files (auto-ignored)
- `credentials.json` (auto-ignored)
- Private configuration

**Default protections**:
```python
IGNORE_DIRS = {
    '.git',        # Git internals
    '.env',        # Environment files
    '.claude',     # Claude configuration (may have API keys)
    'node_modules', # Dependencies
    '__pycache__',  # Python cache
}
```

---

## FAQ

**Q: Does this work with monorepos?**
A: Yes, but you may want to create separate indexes per package. Customize `should_index_file()` to filter by package.

**Q: Can I commit PROJECT_INDEX.json to git?**
A: You can, but it's not recommended. The index is regenerated frequently and will cause merge conflicts. Better to let each developer generate their own.

**Q: How often is the index regenerated?**
A: Only when needed:
- Files changed (detected by hash)
- Different size requested
- Manual regeneration with `/index`
- After each session (via Stop hook)

**Q: Can I use this with other AI tools?**
A: Yes! Use `-ic` to export to clipboard, then paste into any AI tool (ChatGPT, Gemini, etc.)

**Q: What if my project has 100,000 files?**
A: The indexer has a MAX_FILES limit (default 10,000). You'll need to either:
- Increase MAX_FILES and use `-ic800` for external AI
- Customize to only index core directories
- Use better .gitignore patterns

**Q: Does this slow down Claude Code?**
A: No. The hook runs before Claude processes your prompt and typically takes 1-5 seconds for normal projects.

**Q: Can I modify the index manually?**
A: Not recommended - it will be overwritten on next regeneration. Instead, customize the generation scripts.

---

## Project Philosophy

### Community-Driven

This is **not a product** - it's a personal tool shared with the community. The philosophy:

1. **Fork and customize** - Make it yours
2. **Claude can fix it** - Let AI help you modify it
3. **Share improvements** - Help others with your changes
4. **No support burden** - Fix issues yourself with Claude's help

### "Unbobbling" Approach

> "The whole point of this tool is that Claude Code can unbobble it for you!"

When you hit issues, don't wait for updates:
```bash
cd ~/.claude-code-project-index
# Then ask Claude:
# "The indexer hangs on my 5000 file project - fix it"
# "Add support for Ruby files"
# "Make it skip test files"
```

Claude Code can rewrite this tool in minutes to match your needs.

### Beta Status

This tool is in beta because:
- It's optimized for the creator's workflow
- Not all edge cases handled
- Performance varies by project size
- Language support limited to what creator needed

**But that's okay** - fork it and improve it for your use case!

---

## Credits & License

**Created by**: Eric Buess
- Twitter/X: [@EricBuess](https://x.com/EricBuess)
- YouTube: [@EricBuess](https://www.youtube.com/@EricBuess)
- GitHub: [ericbuess](https://github.com/ericbuess)

**License**: MIT License

**Related Projects**:
- [Claude Code Docs Mirror](https://github.com/ericbuess/claude-code-docs)
- [VM Bridge](https://github.com/ericbuess/vm-bridge) - Unlimited clipboard over SSH/mosh

---

## Summary

**What**: Intelligent codebase indexing for Claude Code
**Why**: Gives Claude architectural awareness to prevent duplication and misplacement
**How**: Automated hooks + compressed JSON index + deep analysis subagent
**Where**: Installs to `~/.claude-code-project-index/`, generates per-project indexes

**Three usage modes**:
1. **Direct** (@PROJECT_INDEX.json) - Small projects
2. **Subagent** (-i flag) - Medium projects
3. **Clipboard** (-ic flag) - Large projects

**Key innovation**: Combines automatic maintenance, smart caching, progressive compression, and deep call graph analysis to give Claude the context it needs without overwhelming the context window.

Fork it. Customize it. Make it yours. And most importantly - let Claude Code help you improve it for your specific needs!
