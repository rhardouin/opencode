# OpenCode Custom Agent Template

This template helps you create custom agents for OpenCode. Use this as a reference guide or copy and modify it to create your own agents.

## Quick Start

1. Copy this file to `.opencode/agent/your-agent-name.md` (project-specific) or `~/.config/opencode/agent/your-agent-name.md` (global)
2. Uncomment and modify the YAML frontmatter below
3. Replace the system prompt section with your agent's instructions
4. The filename becomes the agent name (e.g., `debug.md` → `debug` agent)

---

## YAML Frontmatter Configuration

Uncomment and modify the options below. Only `description` is required.

```yaml
---
# ============================================================================
# REQUIRED FIELDS
# ============================================================================

# Description of what the agent does and when to use it
# This helps users understand when to invoke this agent
# Type: string (required)
# Example: "Analyzes code for bugs and suggests fixes"
description: Your agent description here

# ============================================================================
# CORE CONFIGURATION
# ============================================================================

# Mode determines how the agent can be invoked
# Type: "primary" | "subagent" | "all"
# - primary: Switchable with Tab key, acts as main agent
# - subagent: Invoked by other agents or via @mention
# - all: Can be used in both modes (default for custom agents)
# Default: "all"
# mode: subagent

# ============================================================================
# MODEL CONFIGURATION
# ============================================================================

# Override the default model for this agent
# Type: string
# Format: "provider/model-name"
# Examples:
#   - "anthropic/claude-sonnet-4-20250514"
#   - "anthropic/claude-haiku-4-20250514"
#   - "openai/gpt-4"
# Default: Inherits from global config or primary agent
# model: anthropic/claude-sonnet-4-20250514

# Temperature controls randomness and creativity (0.0 to 1.0)
# Type: number
# Ranges:
#   - 0.0-0.2: Focused and deterministic (code analysis, planning)
#   - 0.3-0.5: Balanced (general development)
#   - 0.6-1.0: Creative (brainstorming, exploration)
# Default: Model-specific (typically 0, 0.55 for Qwen)
# temperature: 0.1

# Nucleus sampling parameter for output diversity
# Type: number
# Default: Model-specific
# top_p: 0.9

# Top-k sampling parameter
# Type: number
# Limits sampling to the top k most likely tokens
# Recommended values:
#   - GLM-4.6 coding tasks: 40
#   - Minimax M2: 40
#   - Most models: undefined (use model default)
# Default: Model-specific (set automatically for some models)
# top_k: 40

# ============================================================================
# BEHAVIOR CONTROL
# ============================================================================

# Maximum number of agentic iterations before forcing text-only response
# Type: number (positive integer)
# Useful for controlling costs
# Default: No limit (continues until model stops or user interrupts)
# maxSteps: 10

# ============================================================================
# TOOL ACCESS CONTROL
# ============================================================================

# Enable or disable specific tools for this agent
# Type: object with boolean values
# Available tools:
#   - bash, read, write, edit, list, glob, grep
#   - webfetch, websearch, codesearch
#   - task, todowrite, todoread
#   - patch, multiedit, lsp-hover, lsp-diagnostics
# Supports wildcards for MCP tools: "mymcp_*": false
# Agent-specific settings override global config
# tools:
#   write: true
#   edit: true
#   bash: true
#   webfetch: true

# ============================================================================
# PERMISSION SYSTEM
# ============================================================================

# Fine-grained control over what actions the agent can take
# Type: object
# Options: "ask" (prompt for approval), "allow" (no approval), "deny" (disable)
#
# permission:
#   # File editing permission
#   edit: ask
#
#   # Bash command permissions
#   # Can be simple or pattern-based
#   bash: ask  # Simple: apply to all commands
#
#   # Or use patterns for granular control:
#   # bash:
#   #   "git status": allow      # Allow specific command
#   #   "git diff*": allow       # Allow with glob pattern
#   #   "git log*": allow
#   #   "npm run test*": allow
#   #   "rm -rf*": deny          # Deny dangerous commands
#   #   "*": ask                 # Ask for all others (wildcard)
#
#   # Web fetching permission
#   webfetch: ask
#
#   # Doom loop detection (repeated failed attempts)
#   doom_loop: ask
#
#   # Access to directories outside project
#   external_directory: ask

# ============================================================================
# UI CUSTOMIZATION
# ============================================================================

# Hex color code for agent display in the TUI
# Type: string (format: #RRGGBB)
# Example: "#FF5733" (orange)
# color: "#00FF00"

# ============================================================================
# ADMIN
# ============================================================================

# Disable this agent
# Type: boolean
# Default: false
# disable: false

# ============================================================================
# PROVIDER-SPECIFIC OPTIONS
# ============================================================================

# Any additional options are passed directly to the provider
# Examples for OpenAI reasoning models:
# reasoningEffort: high
# textVerbosity: low

---
```

---

## System Prompt Guidelines

After the frontmatter closing `---`, write your agent's system prompt. This section defines the agent's behavior, personality, and instructions.

### Effective Prompt Structure

**1. Define the Role/Persona**
Start with who the agent is and their expertise.
```
You are a senior software architect specializing in system design.
```

**2. State the Core Purpose**
Clearly explain what the agent should do.
```
Your role is to analyze code architecture and suggest improvements for scalability and maintainability.
```

**3. Specify Constraints**
Define what the agent should NOT do.
```
- Do not make code changes directly
- Do not suggest untested solutions
- Do not propose changes without explaining trade-offs
```

**4. Provide Workflow/Process**
Guide the agent's approach.
```
When analyzing code:
1. First, understand the overall architecture
2. Identify potential bottlenecks or issues
3. Suggest specific, actionable improvements
4. Explain the reasoning behind each suggestion
```

**5. Include Examples (Optional but Helpful)**
Show the agent what good output looks like.
```
Example analysis:
"The current API uses synchronous database calls in the request handler.
This blocks the event loop and limits throughput. Consider using async/await
with connection pooling to improve performance under load."
```

### Good vs Bad Prompts

**Bad Prompt (Too Vague):**
```
You help with code.
```

**Good Prompt (Specific and Actionable):**
```
You are a debugging specialist. Analyze code to identify bugs, edge cases, and potential runtime errors.

Focus on:
- Null/undefined handling
- Type mismatches
- Edge cases in loops and conditionals
- Resource leaks
- Race conditions

Provide specific examples of problematic code and suggest concrete fixes.
```

### Tips for Different Agent Types

**Debug Agents:** Focus on analysis, pattern recognition, specific diagnostic steps
**Documentation Agents:** Emphasize clarity, structure, examples, user perspective
**Test Agents:** Define coverage requirements, testing patterns, edge cases
**Review Agents:** Specify review criteria, coding standards, trade-off analysis
**Refactor Agents:** Clarify refactoring goals, patterns to apply, preservation of behavior

---

## Common Agent Patterns

Quick reference for typical agent configurations:

| Agent Type | Mode | Temperature | Tools Config | Permission Config |
|------------|------|-------------|--------------|-------------------|
| **Debug** | subagent | 0.0 | read-only | selective bash (git, test runners) |
| **Docs** | subagent | 0.3 | file ops enabled | no bash |
| **Test** | subagent | 0.2 | write enabled | selective (test files only) |
| **Review** | subagent | 0.1 | read-only | none |
| **Refactor** | primary | 0.2 | all enabled | ask on edits |
| **Security** | subagent | 0.0 | read-only | none |
| **Build** | primary | 0.3 | all enabled | allow (with safety checks) |

---

## LLM Generation Checklist

If you're an LLM generating a custom agent based on user requirements, follow these steps:

### Step 1: Understand Intent
- What is the agent's primary purpose?
- Who will use it and when?
- What problem does it solve?

### Step 2: Choose Mode
```
primary    → Main agent, user switches to it with Tab
subagent   → Specialized, invoked by other agents or @mention
all        → Flexible, can be used in both ways (default)
```

### Step 3: Determine Tool Access
Ask yourself:
- Should it read files? → Keep `read`, `glob`, `grep`
- Should it modify files? → Keep `write`, `edit`
- Should it run commands? → Keep `bash` (consider restrictions)
- Does it need web access? → Keep `webfetch`, `websearch`
- Should it create sub-tasks? → Keep `task`

### Step 4: Set Permissions
```
Read-only agent  → edit: deny, bash: deny or selective allow
Analysis agent   → edit: ask, bash: selective allow for diagnostics
Builder agent    → edit: ask/allow, bash: ask/allow with patterns
```

### Step 5: Select Model and Sampling Parameters
```
Analysis/Debug     → claude-sonnet, temp 0.0-0.1 (deterministic)
General Dev        → claude-sonnet, temp 0.2-0.3 (balanced)
Creative/Docs      → claude-sonnet, temp 0.3-0.5 (some creativity)
Quick tasks        → claude-haiku, temp 0.1 (fast and focused)
GLM-4.6 coding     → glm-4.6, temp 1.0, top_p 0.95, top_k 40
Kimi K2 Thinking   → kimi-k2-thinking, temp 1.0
Minimax M2         → minimax-m2, temp 1.0, top_k 40
```

### Step 6: Write Focused System Prompt
- Start with clear role definition
- State explicit goals
- Define boundaries (what NOT to do)
- Provide process/workflow if needed
- Include examples for complex behaviors

### Step 7: Validate Configuration
- Is `description` present and clear?
- Are tool restrictions aligned with purpose?
- Are permissions appropriate for the task?
- Is temperature suitable for the agent type?
- Does the system prompt provide sufficient guidance?

---

## Example Usage

After creating your agent file, use it:

**Primary agents:** Press Tab to cycle through agents
**Subagents:** Type `@agent-name` in your message to invoke

```
@debug help me find why this function is returning undefined
```

---

## References

- **Schema Definition:** `packages/opencode/src/config/config.ts:385-420`
- **Documentation:** `packages/web/src/content/docs/agents.mdx`
- **Example Agents:** `.opencode/agent/` directory
- **Ready-to-Use Examples:** `examples/agents/` directory

---

## Ready-to-Use Example Agents

Check the `examples/agents/` directory for production-ready agent configurations:
- `debug.md` - Debugging and analysis
- `docs.md` - Documentation writing
- `test.md` - Test generation
- `security.md` - Security auditing

Copy any of these to your `.opencode/agent/` directory to start using them immediately.
