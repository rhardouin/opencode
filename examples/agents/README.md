# OpenCode Example Agents

Ready-to-use agent configurations for common development tasks. Copy any of these to your `.opencode/agent/` directory (project-specific) or `~/.config/opencode/agent/` (global) to start using them.

---

## Available Agents

### 🐛 Debug Agent
**File:** `debug.md`
**Mode:** Subagent
**Purpose:** Analyzes code for bugs, errors, and unexpected behavior

**Key Features:**
- Read-only analysis (no code changes)
- Systematic debugging approach
- Edge case identification
- Clear explanation of issues and fixes
- Access to git history and test runners

**Best For:**
- Investigating bugs and errors
- Analyzing unexpected behavior
- Understanding code issues
- Getting fix recommendations

**Usage:**
```
@debug help me understand why this function returns undefined
```

---

### 📚 Documentation Agent
**File:** `docs.md`
**Mode:** Subagent
**Purpose:** Writes and maintains technical documentation

**Key Features:**
- Clear, structured documentation
- Practical code examples
- Consistent style and formatting
- API reference generation
- Tutorial and conceptual docs

**Best For:**
- Writing new documentation
- Updating existing docs
- Creating API references
- Generating tutorials
- Maintaining doc consistency

**Usage:**
```
@docs write documentation for this new API endpoint
```

---

### ✅ Test Agent
**File:** `test.md`
**Mode:** Subagent
**Purpose:** Generates comprehensive tests for code

**Key Features:**
- Test coverage for critical functionality
- Edge case and error testing
- Multiple testing framework support
- Best practice patterns
- Readable, maintainable tests

**Best For:**
- Writing unit tests
- Adding test coverage
- Testing edge cases
- Following test conventions
- Verifying functionality

**Usage:**
```
@test write tests for the UserService class
```

---

### 🔒 Security Agent
**File:** `security.md`
**Mode:** Subagent
**Purpose:** Performs security audits and identifies vulnerabilities

**Key Features:**
- OWASP Top 10 coverage
- Common vulnerability patterns
- Security best practices
- Clear severity assessment
- Actionable recommendations

**Best For:**
- Security audits
- Vulnerability scanning
- Code security review
- Compliance checks
- Risk assessment

**Usage:**
```
@security audit this authentication code for vulnerabilities
```

---

## Installation

### Project-Specific (Recommended)
Copy to your project's `.opencode/agent/` directory:

```bash
cp examples/agents/debug.md .opencode/agent/
cp examples/agents/docs.md .opencode/agent/
cp examples/agents/test.md .opencode/agent/
cp examples/agents/security.md .opencode/agent/
```

### Global (All Projects)
Copy to your global config directory:

```bash
cp examples/agents/debug.md ~/.config/opencode/agent/
cp examples/agents/docs.md ~/.config/opencode/agent/
cp examples/agents/test.md ~/.config/opencode/agent/
cp examples/agents/security.md ~/.config/opencode/agent/
```

---

## Usage

All example agents are configured as **subagents**, which means you can invoke them in two ways:

### 1. Explicit Invocation
Use `@agent-name` to directly invoke an agent:
```
@debug help me find the issue in this function
@docs document this API
@test write tests for this component
@security check for vulnerabilities
```

### 2. Automatic Invocation
Primary agents can automatically invoke subagents based on context and task requirements. Just describe what you need, and the primary agent may delegate to the appropriate subagent.

---

## Customization

These agents are starting points. Feel free to customize them:

1. **Adjust Temperature:** Change creativity level (0.0 = deterministic, 1.0 = creative)
2. **Modify Tools:** Enable/disable specific tools based on your needs
3. **Update Permissions:** Fine-tune bash command permissions
4. **Customize Prompts:** Adapt the system prompt to your workflow
5. **Change Model:** Use different models for different agents

See `../custom-mode-template.md` for detailed configuration options.

---

## Configuration Reference

### Common Settings

| Setting | Debug | Docs | Test | Security |
|---------|-------|------|------|----------|
| **Mode** | subagent | subagent | subagent | subagent |
| **Temperature** | 0.0 | 0.3 | 0.2 | 0.0 |
| **Write** | ❌ | ✅ | ✅ | ❌ |
| **Edit** | ❌ | ✅ | ❌ | ❌ |
| **Bash** | Selective | ❌ | Selective | Selective |

### Bash Permissions

**Debug Agent:**
- ✅ `git diff*`, `git log*`, `git status`, `git show*`
- ✅ Test runners (`npm test`, `pytest`, etc.)
- ❓ All other commands (asks for permission)

**Test Agent:**
- ✅ Test runners and package managers
- ❓ All other commands (asks for permission)

**Security Agent:**
- ✅ `git diff*`, `git log*`
- ❓ All other commands (asks for permission)

**Docs Agent:**
- ❌ No bash access (file operations only)

---

## Tips

### Getting the Most from These Agents

1. **Be Specific:** Provide context and clear requirements
   ```
   Good: "@debug This function should return a sorted array but returns undefined when the input is empty"
   Bad: "@debug fix this"
   ```

2. **Provide Context:** Share relevant code and background
   ```
   @security audit this authentication middleware - we're using JWT tokens and Redis for sessions
   ```

3. **Iterate:** Refine based on agent output
   ```
   User: @test write tests for UserService
   Agent: [writes tests]
   User: @test add edge cases for empty inputs and null values
   ```

4. **Combine Agents:** Use multiple agents in sequence
   ```
   @debug help me understand this bug
   [once fixed]
   @test write tests to prevent this regression
   ```

### When to Use Which Agent

- **Bug investigation:** @debug
- **New tests needed:** @test
- **Documentation missing/outdated:** @docs
- **Security concern:** @security
- **Multiple aspects:** Start with @debug, then delegate

---

## Creating Your Own Agents

Want to create custom agents for your specific needs? Check out:

1. **Template:** `../custom-mode-template.md` - Comprehensive guide with inline documentation
2. **Schema:** `packages/opencode/src/config/config.ts:385-420`
3. **Docs:** `packages/web/src/content/docs/agents.mdx`

Example custom agents you might create:
- **Performance agent:** Profile and optimize code
- **Refactor agent:** Improve code structure
- **API design agent:** Design REST/GraphQL APIs
- **Database agent:** Write and optimize SQL queries
- **Deploy agent:** Handle deployment tasks

---

## Troubleshooting

### Agent Not Found
Make sure you've copied the agent file to the correct directory:
- Project: `.opencode/agent/`
- Global: `~/.config/opencode/agent/`

### Agent Not Working as Expected
1. Check the YAML frontmatter is valid
2. Verify tool permissions match your needs
3. Review the system prompt for clarity
4. Adjust temperature if output quality varies

### Want Different Behavior
Edit the agent's `.md` file:
- Modify the YAML frontmatter for configuration
- Update the system prompt for behavior changes
- Restart OpenCode to pick up changes

---

## Contributing

Have an agent configuration you'd like to share? Submit a PR to the OpenCode repository!

Good candidates for new example agents:
- Specialized for specific languages or frameworks
- Common workflows in your domain
- Productivity-enhancing patterns
- Novel use cases

---

## Learn More

- [OpenCode Documentation](https://opencode.ai/docs)
- [Agent Configuration Guide](https://opencode.ai/docs/agents)
- [Custom Tools](https://opencode.ai/docs/custom-tools)
- [Permissions System](https://opencode.ai/docs/permissions)
