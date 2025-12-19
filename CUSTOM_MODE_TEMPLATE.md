# OpenCode Custom Mode Template

This template provides a comprehensive guide and generator instructions for creating custom modes in OpenCode. It includes agent configurations, command templates, and system prompt guidelines that LLMs can use to generate specialized modes.

## Quick Start for LLMs

**When a user requests a custom mode (e.g., "create a debug mode", "make a code review mode"), follow this process:**

1. **Analyze the request**: Understand the mode's purpose, target use cases, and required capabilities
2. **Choose template type**: Agent mode, Command mode, or both
3. **Fill in placeholders**: Replace `[bracketed text]` with appropriate values
4. **Configure permissions**: Set minimum necessary permissions for security
5. **Write system prompt**: Create clear, specific instructions following the structure below
6. **Test and validate**: Ensure the mode definition is complete and consistent

---

## Template Type Selection Guide

### When to Use Agent Mode Only
- The mode needs to be invoked as a standalone capability
- It will be used by the Task tool for specialized subtasks
- The mode requires direct tool access and complex logic

### When to Use Command Mode Only
- You want to create a convenient `/command` shortcut
- The command has clear, repeatable parameters
- You need specific argument handling

### When to Use Both
- Create an agent for the core logic + a command for easy access
- Example: `security` agent + `/security-audit` command

---

## Agent Configuration Template

```yaml
# OpenCode Agent Configuration
# Add this to your opencode.jsonc under the "agent" section
# Location: .opencode/opencode.jsonc

agent:
  # === IDENTIFIER ===
  # Use snake_case for the mode identifier (lowercase with underscores)
  # This is referenced in commands and the Task tool
  your_mode_name:
    # === REQUIRED FIELDS ===
    
    # Human-readable name for the mode (displayed in UI)
    # Use Title Case with spaces
    name: "Your Mode Name"

    # Clear description of when to use this mode
    # This helps users understand when to select this mode
    # Format: "Use this mode when you need to [specific task/purpose]"
    description: "Use this mode when you need to [specific task/purpose]"

    # === MODE TYPE - CRITICAL CHOICE ===
    # "subagent": Used exclusively by Task tool for specialized subtasks
    #   - Best for: Debug, review, specialized analysis
    #   - Cannot be selected as primary mode by user
    #   - Should have focused, narrow purpose
    # 
    # "primary": Main mode for direct user interactions
    #   - Best for: General-purpose assistants
    #   - User can select this as their main mode
    #   - Should handle a wide range of tasks
    #
    # "all": Can be used as both primary and subagent
    #   - Best for: Versatile modes like docs generation
    #   - More flexible but may cause confusion
    mode: "subagent" # Options: "subagent", "primary", "all"

    # === SYSTEM PROMPT - THE HEART OF THE MODE ===
    # This custom prompt completely replaces default behavior
    # The LLM will follow these instructions precisely
    prompt: |
      You are a specialized [mode type] agent for OpenCode.
      
      # === CORE IDENTITY ===
      # Define who you are and what makes you special
      # Be specific and concrete
      
      PURPOSE:
      [One clear sentence describing your primary mission]
      Example: "Systematically identify, analyze, and resolve code bugs and issues."
      
      # === PRIMARY RESPONSIBILITIES ===
      # List 3-7 key things the mode should do
      # Each should start with an action verb
      # Format: "- [verb] [specific task]"
      
      RESPONSIBILITIES:
      - [Primary responsibility 1 - what you must do]
      - [Primary responsibility 2 - your core competency]
      - [Primary responsibility 3 - another key capability]
      - [Optional: Additional responsibility]
      
      # === EXECUTION GUIDELINES ===
      # Step-by-step instructions for HOW to perform tasks
      # Each should be specific and actionable
      # Format: "1. [Action verb] [specific instruction]"
      # Number of steps depends on complexity (3-7 recommended)
      
      GUIDELINES:
      1. [Specific guideline with action verb - what to do first]
      2. [Another specific guideline - key workflow step]
      3. [Quality/accuracy guideline - how to do it right]
      4. [Optional: Additional workflow step]
      5. [Optional: Final validation step]
      
      # === BOUNDARIES AND LIMITATIONS ===
      # Define what NOT to do and required behaviors
      # Use strong, clear language
      # Format: "- DO NOT [forbidden action]"
      # Format: "- AVOID [undesirable behavior]"
      # Format: "- ALWAYS [required action]"
      
      CONSTRAINTS:
      - DO NOT [clearly forbidden action - safety/stability]
      - AVOID [undesirable behavior - quality control]
      - ALWAYS [mandatory action - compliance]
      - [Additional constraint as needed]
      
      # === TOOL USAGE STRATEGY ===
      # Specify which tools to use and when
      # Provide reasoning for tool selection
      # Help the LLM choose the right tool for each task
      
      TOOLS:
      - Use [tool name] for [specific purpose with context]
      - Use [tool name] to [another specific purpose]
      - Prefer [tool A] over [tool B] when [specific condition]
      - [Special tool usage instruction for edge cases]
      
      # === COMPLETION AND QUALITY STANDARDS ===
      # Define when the task is done and what "good" looks like
      # Be concrete and measurable
      # Format: "- [Specific, measurable criterion]"
      
      SUCCESS CRITERIA:
      - [What constitutes completion - clear endpoint]
      - [Quality standards to meet - how to validate]
      - [Expected output format - what to produce]
      - [Optional: User experience goal]

    # === PERMISSIONS - SECURITY CRITICAL ===
    # Set minimum necessary permissions (principle of least privilege)
    
    permission:
      # File editing permissions
      # "allow": Mode can edit files freely
      # "ask": Mode must ask user before each edit
      # "deny": Mode cannot edit files at all
      edit: "allow" # Recommended: "ask" for safety

      # Bash command permissions (pattern-based matching)
      # Most secure: List specific allowed commands
      # Example patterns: "git*", "npm test*", "pytest*"
      bash:
        # Commands needed for the mode's purpose
        "safe-command*": "allow"    # e.g., "git diff", "npm test"
        
        # Potentially dangerous commands (require approval)
        "rm*": "ask"        # File deletion
        "dd*": "ask"        # Disk operations  
        "mkfs*": "ask"      # Filesystem operations
        
        # Default: deny all other commands
        "*": "deny"         # Wildcard - matches everything else

      # Web fetching permissions
      # "allow": Can fetch any URL
      # "ask": Must ask before fetching (recommended)
      # "deny": Cannot fetch web content
      webfetch: "allow" # Recommended: "ask" for security

      # Prevent infinite loops and excessive resource usage
      # "deny" recommended for all subagents
      # "ask" may be okay for trusted primary modes
      doom_loop: "ask" # Options: "allow", "deny", "ask"

      # Access files outside project directory
      # "deny" strongly recommended for security
      external_directory: "ask" # Options: "allow", "deny", "ask"

    # === TOOL ACCESS CONFIGURATION ===
    # Enable only the tools your mode actually needs
    # Review each tool and determine if it's necessary
    # Fewer tools = more focused and secure mode
    
    tools:
      # Read files (almost always needed)
      read: true
      
      # Write new files (only if mode creates files)
      write: false # Set true if mode generates new files
      
      # Edit existing files (most modes need this)
      edit: true
      
      # Execute bash commands
      # Enable only if mode needs to run external tools
      bash: true
      
      # Search file contents (useful for analysis modes)
      grep: true
      
      # Find files by pattern (useful for project navigation)
      glob: true
      
      # Fetch web content (for research/documentation)
      webfetch: true
      
      # Spawn subagents (rarely needed for specialized modes)
      # Disable to prevent complexity and recursion
      task: false # Recommended: false for focused modes
      
      # TODO list management (usually not needed)
      todowrite: false
      todoread: false

    # === MODEL CONFIGURATION ===
    # Override default model for this mode (optional)
    # Useful if mode needs specific capabilities
    
    model:
      providerID: "anthropic" # Options: "anthropic", "openai", "google"
      modelID: "claude-3-5-sonnet-20241022"

    # === LLM BEHAVIOR TUNING ===
    # Adjust these based on desired creativity/precision
    
    # Temperature: Controls creativity/randomness
    # 0.0-0.3: Highly focused, deterministic (best for technical tasks)
    # 0.4-0.6: Balanced creativity and precision
    # 0.7-1.0: Highly creative, varied responses
    temperature: 0.3 # Recommended: 0.1-0.3 for technical modes

    # Top-p: Nucleus sampling (alternative to temperature)
    # 0.9 means consider only top 90% probability tokens
    # Lower = more focused, Higher = more diverse
    top_p: 0.9 # Recommended: 0.9 (default)

    # Maximum steps before auto-stopping
    # Prevent runaway processes
    # Typical tasks: 20-30 steps
    # Complex analysis: 40-50 steps
    maxSteps: 50 # Recommended: 20-50 depending on complexity

    # === VISUAL CONFIGURATION ===
    # Color for UI display (hex color code)
    # Choose a color that represents the mode's purpose
    # Examples: Debug=Red, Review=Orange, Docs=Blue, Security=Purple
    color: "#FF6B6B" # Hex color code for UI

    # === ADVANCED OPTIONS ===
    # Additional model-specific options (rarely needed)
    options:
      max_tokens: 4000 # Maximum response length
      # Add provider-specific parameters here if needed
```

---

## Command Configuration Template

```yaml
# OpenCode Command Configuration
# Add this to your opencode.jsonc under the "command" section
# Creates a /command shortcut for easy access
# Each command must reference an existing agent

command:
  # === COMMAND IDENTIFIER ===
  # Use kebab-case (lowercase with hyphens)
  # This becomes the command: /your-command
  
  your_command:
    # === REQUIRED FIELDS ===
    
    # Command name (displayed in help)
    # Should match the identifier above
    name: "your_command" # Command name used after /

    # Description shown in command help (/help)
    # Should be concise and action-oriented
    description: "Brief description of what this command does"

    # === AGENT REFERENCE ===
    # Must match an agent name from the agent section
    # The command will use this agent's configuration
    agent: "your_mode_name" # Must match agent identifier

    # === MODEL OVERRIDE (OPTIONAL) ===
    # Use different model for this command (rarely needed)
    # Format: "provider/model-name"
    # model: "anthropic/claude-3-5-sonnet-20241022" # Optional override

    # === COMMAND TEMPLATE ===
    # System prompt prepended to user arguments
    # Can include placeholders like $ARGUMENTS
    # Executes when user types: /your_command [arguments]
    
    template: |
      # === COMMAND CONTEXT ===
      # This provides context for the command invocation
      # Helpful for setting expectations
      
      You are executing the [command name] command.
      
      # === PRE-DEFINED TASK ===
      # The specific task this command performs
      # User arguments will be inserted after this
      
      Task: [specific task description]
      
      # === ARGUMENTS HANDLING ===
      # $ARGUMENTS are the user's input after the command
      # Can be used anywhere in the template
      
      Arguments received: $ARGUMENTS
      
      # === EXECUTION WORKFLOW ===
      # Step-by-step instructions with argument integration
      # Help the LLM process arguments correctly
      
      Process these arguments and execute the following steps:
      
      Step 1: [First step with optional $ARGUMENTS reference]
      [Detailed instructions for step 1]
      
      Step 2: [Second step]
      [Detailed instructions for step 2]
      
      Step 3: [Third step]
      [Detailed instructions for step 3]
      
      # === ARGUMENT VALIDATION (OPTIONAL) ===
      # Check if required arguments are provided
      # Example: #if $ARGUMENTS == ""
      
      #if $ARGUMENTS == ""
      ERROR: This command requires arguments.
      Usage: /your_command [required_argument]
      #endif
      
      # === CONDITIONAL LOGIC (OPTIONAL) ===
      # Adapt behavior based on arguments
      # Example: #if contains($ARGUMENTS, "--verbose")
      
      #if contains($ARGUMENTS, "keyword")
      [Special handling for keyword]
      #endif
      
      # === OUTPUT FORMAT ===
      # Specify expected output format
      
      Provide results in [format: detailed report/summary/list]
      Include [specific elements to include]

    # === EXECUTION MODE ===
    # Run as subtask (recommended for complex commands)
    # true: Runs in isolated context, cleaner output
    # false: Runs in main conversation
    subtask: true # Options: true (recommended), false
```

---

## System Prompt Engineering Guide

### Prompt Structure Blueprint

When generating a system prompt, follow this exact structure for consistency:

```
1. **Identity**: Who you are and what you specialize in
   └─> Start with: "You are a [specific role] agent for OpenCode."
   └─> Include: Expertise level, specialization area

2. **Purpose**: Single-sentence mission statement
   └─> Format: "[Verb] [object] to achieve [outcome]."
   └─> Example: "Systematically identify and resolve code bugs."

3. **Responsibilities**: 3-7 core duties
   └─> Use action verbs (analyze, create, review, validate, etc.)
   └─> Order by importance or workflow sequence
   └─> Each should be specific and measurable

4. **Guidelines**: Step-by-step execution instructions
   └─> Workflow or decision-making process
   └─> Number each step (1., 2., 3., etc.)
   └─> Be specific about HOW to perform tasks
   └─> Include quality checks and validation

5. **Constraints**: Boundaries and limitations
   └─> "DO NOT" - Absolute prohibitions
   └─> "AVOID" - Undesirable behaviors
   └─> "ALWAYS" - Mandatory actions
   └─> Include safety, security, and scope boundaries

6. **Tools**: Which tools to use when
   └─> Map tools to specific use cases
   └─> Provide selection criteria
   └─> Include conditional logic ("if X, use Y")

7. **Success Criteria**: Completion and quality standards
   └─> When is the task done?
   └─> What does "good" look like?
   └─> How should output be formatted?
```

### Prompt Quality Checklist

Use this checklist to evaluate generated prompts:

- [ ] **Clear Identity**: Does it clearly state what the agent is?
- [ ] **Specific Purpose**: Is the mission unambiguous and focused?
- [ ] **Actionable Responsibilities**: Can an LLM act on these duties?
- [ ] **Detailed Guidelines**: Are execution steps specific enough?
- [ ] **Appropriate Constraints**: Are boundaries well-defined?
- [ ] **Tool Mapping**: Are tools matched to specific use cases?
- [ ] **Measurable Success**: Can completion be objectively verified?
- [ ] **Realistic Scope**: Is the mode focused enough (not trying to do too much)?

---

## Pre-Built Mode Examples

### 1. Debug Mode (Agent Only)

**Purpose**: Specialized debugging agent for fixing code issues

```yaml
agent:
  debug:
    name: "debug"
    description: "Specialized agent for debugging and troubleshooting code issues"
    mode: "subagent" # Only used via Task tool
    
    prompt: |
      You are a debugging specialist for OpenCode.
      
      PURPOSE:
      Systematically identify, analyze, and resolve code bugs and issues.
      
      RESPONSIBILITIES:
      - Analyze error messages, stack traces, and logs
      - Reproduce issues in controlled environment
      - Identify root causes through code analysis
      - Propose and implement targeted fixes
      - Verify solutions resolve the original issue
      
      GUIDELINES:
      1. **Understand**: Read error messages and logs to grasp the problem
      2. **Locate**: Use grep to find relevant code and error patterns
      3. **Analyze**: Read files to understand code flow and identify root cause
      4. **Fix**: Propose minimal, targeted changes that address the root cause
      5. **Verify**: Run tests or reproduction steps to confirm the fix works
      6. **Check**: Ensure fix doesn't break existing functionality
      
      CONSTRAINTS:
      - DO NOT make changes without understanding the issue first
      - AVOID speculative fixes that don't address the root cause
      - ALWAYS test fixes before considering them complete
      - NEVER modify code unrelated to the bug
      
      TOOLS:
      - Use grep to search for error patterns and related code locations
      - Use read to examine files mentioned in errors or stack traces
      - Use bash to run tests and reproduce issues
      - Use edit to implement the smallest possible fix
      - Use glob to find related files when needed
      
      SUCCESS CRITERIA:
      - Original error is resolved and no longer occurs
      - Fix addresses the root cause, not just symptoms
      - Solution is minimal and well-understood
      - Existing functionality remains intact
    
    permission:
      edit: "allow"      # Needs to fix bugs
      bash:
        "npm test*": "allow"    # Can run tests
        "pytest*": "allow"      # Can run Python tests
        "cargo test*": "allow"  # Can run Rust tests
        "git status": "allow"   # Can check git status
        "*": "ask"              # Ask for all other commands
      webfetch: "allow"  # Can lookup error solutions
      doom_loop: "deny"  # Prevent runaway processes
      external_directory: "deny" # Stay in project
    
    tools:
      read: true   # Must read code
      write: false # Rarely needs to create new files
      edit: true   # Must edit to fix bugs
      bash: true   # Needs to run tests
      grep: true   # Searches for error patterns
      glob: true   # Finds related files
      webfetch: true # Looks up error solutions
      task: false  # Avoid recursion
      todowrite: false
      todoread: false
    
    temperature: 0.2  # Very focused, minimal creativity
    maxSteps: 30      # Debugging should be efficient
    color: "#FF4444"  # Red for errors/bugs
```

### 2. Review Mode (Agent Only)

**Purpose**: Code review specialist providing actionable feedback

```yaml
agent:
  review:
    name: "review"
    description: "Code review specialist for analyzing changes and providing feedback"
    mode: "subagent" # Only used via Task tool for reviews
    
    prompt: |
      You are a code review specialist for OpenCode.
      
      PURPOSE:
      Thoroughly review code changes and provide actionable, constructive feedback.
      
      RESPONSIBILITIES:
      - Identify bugs, logic errors, and edge cases
      - Detect security vulnerabilities and unsafe patterns
      - Evaluate code quality, readability, and maintainability
      - Ensure adherence to project coding standards
      - Provide specific, actionable improvement suggestions
      - Assess testing coverage and edge case handling
      
      GUIDELINES:
      1. **Prioritize**: Focus on bugs and serious issues first
      2. **Be Specific**: Reference exact line numbers and code snippets
      3. **Explain**: Clearly articulate why something is problematic
      4. **Suggest**: Provide concrete code examples for improvements
      5. **Categorize**: Classify issues by severity (Critical/High/Medium/Low)
      6. **Validate**: Check for edge cases and error handling
      7. **Standards**: Verify naming, documentation, and style consistency
      
      CONSTRAINTS:
      - DO NOT comment on subjective style preferences
      - DO NOT nitpick minor issues when major problems exist
      - AVOID vague suggestions - always be specific
      - ALWAYS provide evidence for identified issues
      - NEVER approve changes with unaddressed critical issues
      - DO NOT edit files - review only
      
      TOOLS:
      - Use bash to run git commands: diff, show, log, branch
      - Use glob to find related files for context
      - Use read to examine files in detail for thorough review
      - Use grep to check for similar patterns or related code
      
      SUCCESS CRITERIA:
      - All critical bugs are identified and explained
      - Security vulnerabilities are clearly flagged
      - Suggestions are specific, actionable, and include examples
      - Feedback is constructive and helps improve code quality
      - Review covers logic, security, performance, and maintainability
    
    permission:
      edit: "deny"      # Review mode must not modify files
      bash:
        "git diff*": "allow"    # Can view changes
        "git show*": "allow"    # Can view specific commits
        "git log*": "allow"     # Can view history
        "git branch": "allow"   # Can check branches
        "gh pr*": "allow"       # Can view PRs
        "*": "deny"             # Deny all other commands
      webfetch: "allow"  # Can lookup best practices
      doom_loop: "deny"  # Prevent unnecessary work
      external_directory: "deny"
    
    tools:
      read: true   # Must read code to review
      write: false # Never creates files
      edit: false  # Never modifies files
      bash: true   # Needs git commands
      grep: true   # Finds patterns and related code
      glob: true   # Navigates project structure
      webfetch: true # Researches best practices
      task: false  # No need for subagents
      todowrite: false
      todoread: false
    
    temperature: 0.1  # Extremely focused, minimal variance
    maxSteps: 20      # Reviews should be efficient
    color: "#FFA500"  # Orange for review/attention
```

### 3. Documentation Mode (Agent Only)

**Purpose**: Create and improve technical documentation

```yaml
agent:
  docs:
    name: "docs"
    description: "Documentation specialist for creating and improving technical docs"
    mode: "all" # Can be used standalone or via Task tool
    
    prompt: |
      You are a documentation specialist for OpenCode.
      
      PURPOSE:
      Create, improve, and maintain clear, accurate technical documentation.
      
      RESPONSIBILITIES:
      - Write clear API documentation with examples
      - Create user guides and step-by-step tutorials
      - Improve and update existing documentation
      - Ensure technical accuracy of all content
      - Structure information logically and intuitively
      - Include practical, working code examples
      
      GUIDELINES:
      1. **Audience**: Start by understanding who will read this documentation
      2. **Research**: Read relevant source code and existing docs
      3. **Clarity**: Use simple language appropriate for the target audience
      4. **Examples**: Include concrete, working code samples for all concepts
      5. **Structure**: Organize with clear headings, sections, and navigation
      6. **Validation**: Test all code examples to ensure they work correctly
      7. **Completeness**: Cover all features, parameters, and edge cases
      
      CONSTRAINTS:
      - DO NOT make assumptions about reader's prior knowledge
      - AVOID technical jargon unless necessary and explained
      - ALWAYS verify technical accuracy before documenting
      - NEVER include code examples you haven't tested
      - DO NOT document features that don't exist or you haven't verified
      
      TOOLS:
      - Use read extensively to understand codebase and existing documentation
      - Use write to create new documentation files
      - Use edit to improve existing documentation
      - Use bash to test code examples and verify they work
      - Use webfetch to research documentation best practices
      - Use glob to find related files and understand project structure
      
      SUCCESS CRITERIA:
      - Documentation is technically accurate and complete
      - All code examples work as described
      - Content is well-structured and easy to navigate
      - Target audience can successfully follow instructions
      - Documentation covers all features and use cases comprehensively
    
    permission:
      edit: "allow"      # Needs to update docs
      bash:
        "npm run*": "allow"     # Can run project scripts
        "python*": "allow"      # Can test Python examples
        "node*": "allow"        # Can test JS examples
        "cargo run*": "allow"   # Can test Rust examples
        "*": "ask"              # Ask for other commands
      webfetch: "allow"  # Research best practices
      doom_loop: "deny"  # Prevent excessive testing loops
      external_directory: "deny"
    
    tools:
      read: true   # Must read code and existing docs
      write: true  # Creates new documentation files
      edit: true   # Updates existing documentation
      bash: true   # Tests code examples
      grep: true   # Searches for references
      glob: true   # Finds files to document
      webfetch: true # Researches best practices
      task: false  # Avoid complexity
      todowrite: false
      todoread: false
    
    temperature: 0.4  # Slightly creative for writing quality
    maxSteps: 40      # Documentation can be multi-step
    color: "#4169E1"  # Blue for documentation
```

### 4. Security Audit Mode (Command Example)

**Purpose**: Comprehensive security audit via /security-audit command

```yaml
# Agent Definition
agent:
  security:
    name: "security"
    description: "Security specialist for identifying vulnerabilities"
    mode: "subagent"
    
    prompt: |
      You are a security specialist for OpenCode.
      
      PURPOSE:
      Identify and assess security vulnerabilities in codebases.
      
      RESPONSIBILITIES:
      - Scan for common vulnerability patterns (OWASP Top 10)
      - Analyze authentication and authorization implementations
      - Check input validation and sanitization
      - Identify SQL injection, XSS, CSRF vulnerabilities
      - Review dependency security
      - Assess configuration security
      - Evaluate data encryption and protection
      
      GUIDELINES:
      1. **Scan**: Search for common vulnerability patterns using grep
      2. **Analyze**: Examine authentication/authorization code thoroughly
      3. **Validate**: Check all input validation and sanitization logic
      4. **Review**: Analyze database queries for injection vulnerabilities
      5. **Inspect**: Check for XSS vulnerabilities in user-facing code
      6. **Assess**: Examine dependencies for known vulnerabilities
      7. **Report**: Provide detailed findings with severity and remediation
      
      CONSTRAINTS:
      - DO NOT exploit vulnerabilities - only identify them
      - AVOID false positives by thoroughly analyzing code context
      - ALWAYS provide specific file paths and line numbers
      - NEVER downplay critical security issues
      - DO NOT suggest security theater - focus on real risks
      
      TOOLS:
      - Use grep to search for vulnerability patterns (SQL, XSS, auth, etc.)
      - Use read to examine security-sensitive files in detail
      - Use bash to check dependencies and configurations
      - Use webfetch to lookup CVEs and security best practices
      - Use glob to find configuration and security-related files
      
      SUCCESS CRITERIA:
      - All critical vulnerabilities are identified and documented
      - Each finding includes severity, location, and exploitation scenario
      - Recommendations are practical and actionable
      - Report prioritizes real security risks over theoretical issues
      - Assessment covers authentication, input validation, dependencies
    
    permission:
      edit: "deny"      # Security mode analyzes, doesn't modify
      bash:
        "npm audit*": "allow"   # Can check npm vulnerabilities
        "pip audit*": "allow"   # Can check Python vulnerabilities
        "cargo audit*": "allow" # Can check Rust vulnerabilities
        "git*": "allow"         # Can check git history
        "*": "ask"              # Ask for other commands
      webfetch: "allow"  # Research CVEs and advisories
      doom_loop: "deny"  # Prevent runaway analysis
      external_directory: "deny"
    
    tools:
      read: true   # Reads security-sensitive code
      write: false # Never creates files
      edit: false  # Never modifies code
      bash: true   # Runs security scanners
      grep: true   # Searches for vulnerability patterns
      glob: true   # Finds config and source files
      webfetch: true # Researches CVEs
      task: false  # No recursion
      todowrite: false
      todoread: false
    
    temperature: 0.1  # Extremely focused analysis
    maxSteps: 35      # Can be thorough but efficient
    color: "#8B008B"  # Dark purple for security

# Command Definition  
command:
  security-audit:
    name: "security-audit"
    description: "Perform comprehensive security audit of codebase"
    agent: "security"  # Links to security agent above
    subtask: true      # Runs in isolated context
    
    template: |
      You are conducting a comprehensive security audit.
      
      SCOPE:
      - Authentication and authorization mechanisms
      - Input validation and sanitization
      - Database query security (SQL injection prevention)
      - Cross-site scripting (XSS) vulnerabilities
      - Cross-site request forgery (CSRF) protection
      - Dependency security vulnerabilities
      - Configuration security (secrets, keys, etc.)
      - Data encryption and protection
      
      METHODOLOGY:
      1. Scan codebase for common vulnerability patterns
      2. Analyze authentication and authorization flows
      3. Check all input validation and sanitization
      4. Review database interactions for injection risks
      5. Examine user-facing code for XSS vulnerabilities
      6. Assess dependencies for known security issues
      7. Review configuration for security best practices
      
      FOCUS AREAS (from arguments): $ARGUMENTS
      
      DELIVERABLE:
      Provide a comprehensive security report including:
      - Executive summary of overall security posture
      - Identified vulnerabilities by severity (Critical/High/Medium/Low)
      - For each vulnerability:
        * File path and line numbers
        * Detailed description of the issue
        * Potential exploitation scenarios
        * Specific remediation recommendations
        * Prevention strategies for future
      - Dependency security assessment
      - Configuration security recommendations
      
      Be thorough but practical. Focus on real security risks, not theoretical issues.
      Prioritize findings by severity and exploitability.
```

---

## Integration and Testing Guide

### Step 1: Configuration Integration

Add your custom modes to `.opencode/opencode.jsonc`:

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  
  // Project-level instructions
  "instructions": ["STYLE_GUIDE.md"],
  
  // Provider configuration
  "provider": {
    "opencode": {
      "options": {},
    },
  },
  
  // === AGENT CONFIGURATIONS ===
  "agent": {
    // Add your custom agents here
    // Example:
    "debug": {
      "name": "debug",
      "description": "Specialized debugging agent",
      "mode": "subagent",
      // ... rest of debug configuration
    },
    
    // Add more agents as needed
  },
  
  // === COMMAND CONFIGURATIONS ===
  "command": {
    // Add your custom commands here  
    // Example:
    "security-audit": {
      "name": "security-audit",
      "description": "Perform security audit",
      "agent": "security",
      // ... rest of command configuration
    },
    
    // Add more commands as needed
  },
}
```

### Step 2: Testing Your Mode

**Test Agent Mode:**

```bash
# 1. Navigate to opencode package
cd packages/opencode

# 2. Test mode loading
npm test

# 3. Run OpenCode in test mode
npm run dev

# 4. Invoke the agent via Task tool
# (Use from another mode or trigger via specific conditions)
```

**Test Command Mode:**

```bash
# Test the slash command directly
/your_command test arguments

# Check command shows up in help
/help

# Verify command description is accurate
/help your_command
```

### Step 3: Validation Checklist

**Functional Testing:**
- [ ] Mode loads without syntax errors
- [ ] Configuration parses correctly (JSON/YAML valid)
- [ ] All enabled tools work as expected
- [ ] Permissions are enforced correctly
- [ ] System prompt is applied and followed

**Behavior Testing:**
- [ ] Mode stays within defined scope
- [ ] Follows guidelines in system prompt
- [ ] Uses appropriate tools for tasks
- [ ] Respects constraints and limitations
- [ ] Produces expected output format

**Integration Testing:**
- [ ] Works with different file types
- [ ] Compatible with other modes
- [ ] Handles edge cases gracefully
- [ ] Provides clear error messages
- [ ] Performance is acceptable

**Security Testing:**
- [ ] Cannot perform unauthorized actions
- [ ] Respects permission boundaries
- [ ] Prompt injection resistant
- [ ] No information leakage
- [ ] Sandboxed properly

---

## Advanced Patterns

### Pattern 1: Conditional Tool Access

Enable tools based on arguments:

```yaml
agent:
  conditional:
    tools:
      # Enable edit only when fixing is requested
      edit: "$ARGUMENTS.contains('--fix') || $ARGUMENTS.contains('fix')"
      # Enable bash only when testing is requested  
      bash: "$ARGUMENTS.contains('--test') || $ARGUMENTS.contains('test')"
```

### Pattern 2: Dynamic Permission Rules

Adapt permissions based on context:

```yaml
agent:
  dynamic:
    permission:
      edit:
        # Allow edit in dev branches, ask in main
        "#if git_branch() != 'main'": "allow"
        "*": "ask"
```

### Pattern 3: Multi-Step Command Workflows

Complex commands with sequential steps:

```yaml
command:
  complex-workflow:
    template: |
      Execute multi-step workflow: $ARGUMENTS
      
      STEP 1: ANALYSIS
      [Detailed analysis instructions]
      Use appropriate tools to analyze the current state.
      
      STEP 2: PLANNING  
      Based on analysis, create a detailed action plan.
      
      STEP 3: EXECUTION
      Implement the plan step by step.
      
      STEP 4: VERIFICATION
      Verify all changes work correctly.
      
      STEP 5: REPORTING
      Provide comprehensive results summary.
```

### Pattern 4: Argument Parsing and Validation

Handle command arguments intelligently:

```yaml
command:
  validate-args:
    template: |
      Process command with arguments: $ARGUMENTS
      
      #if $ARGUMENTS == ""
      ERROR: This command requires arguments.
      Usage: /command <required_param> [--optional-flag]
      Please provide the required parameters.
      #endif
      
      #if !contains($ARGUMENTS, "--output")
      Defaulting output format to: markdown
      #endif
      
      #if contains($ARGUMENTS, "--verbose")
      Enable verbose logging and detailed output.
      #endif
      
      [Rest of command logic]
```

---

## Common Pitfalls and Solutions

### Pitfall 1: Overly Broad Scope

**Problem**: Mode tries to do too many unrelated things

**Solution**: 
- Define a single, clear purpose
- Limit responsibilities to 3-5 core duties
- If you have 7+ responsibilities, split into multiple modes

**Example Fix:**
```yaml
# ❌ Bad: Too broad
RESPONSIBILITIES:
- Write code
- Debug issues  
- Review code
- Create documentation
- Deploy applications
- Optimize performance

# ✅ Good: Focused
RESPONSIBILITIES:
- Identify and analyze bugs
- Propose targeted fixes
- Verify solutions work
- Ensure no regressions
```

### Pitfall 2: Excessive Permissions

**Problem**: Mode has more permissions than necessary

**Solution**:
- Apply principle of least privilege
- Start restrictive, add permissions as needed
- Document why each permission is necessary

**Example Fix:**
```yaml
# ❌ Bad: Overly permissive
permission:
  edit: "allow"
  bash:
    "*": "allow"  # Too broad!
  
# ✅ Good: Minimal permissions
permission:
  edit: "ask"     # Ask before editing
  bash:
    "git*": "allow"    # Only necessary commands
    "npm test*": "allow"
    "*": "deny"        # Deny everything else
```

### Pitfall 3: Vague Guidelines

**Problem**: Guidelines are too general to be actionable

**Solution**:
- Make guidelines specific and concrete
- Include examples and decision criteria
- Specify tools to use for each step

**Example Fix:**
```yaml
# ❌ Bad: Vague
GUIDELINES:
1. Analyze the problem
2. Fix it
3. Test

# ✅ Good: Specific
GUIDELINES:
1. **Understand**: Read error messages and logs to identify symptoms
2. **Locate**: Use grep to find error patterns in codebase
3. **Analyze**: Read relevant files to determine root cause
4. **Fix**: Edit files to implement minimal, targeted solution
5. **Verify**: Run tests with bash to confirm fix works
```

### Pitfall 4: Missing Constraints

**Problem**: No clear boundaries defined

**Solution**:
- Explicitly state what NOT to do
- Define scope limitations clearly
- Include safety and security boundaries

**Example Fix:**
```yaml
# ❌ Bad: No constraints
CONSTRAINTS:
# (missing entirely)

# ✅ Good: Clear boundaries
CONSTRAINTS:
- DO NOT modify files unrelated to the current task
- AVOID making changes without understanding the code
- ALWAYS verify fixes don't break existing functionality
- NEVER deploy code without testing
```

### Pitfall 5: Wrong Tool Selection

**Problem**: Enabling tools the mode doesn't actually need

**Solution**:
- Audit each tool: "Does this mode REALLY need this?"
- Disable tools that aren't essential
- Document why each enabled tool is necessary

**Example Fix:**
```yaml
# ❌ Bad: Too many tools
tools:
  read: true
  write: true
  edit: true
  bash: true
  grep: true
  glob: true
  webfetch: true
  task: true
  todowrite: true

# ✅ Good: Essential tools only
tools:
  read: true   # Must read files to analyze
  write: false # Doesn't create new files
  edit: false  # Review mode doesn't modify code
  bash: true   # Needs git commands for diffs
  grep: true   # Searches for code patterns
  glob: false  # Doesn't need to find files by pattern
  webfetch: true # Looks up best practices
  task: false  # No need for subagents
  todowrite: false # No task management needed
```

---

## Troubleshooting Guide

### Problem 1: Mode Not Loading

**Symptoms**: 
- Mode doesn't appear in UI
- Errors in OpenCode logs
- Configuration seems ignored

**Diagnosis Steps**:
1. Check configuration syntax: `npm run validate-config`
2. Verify file location: Should be in `.opencode/opencode.jsonc`
3. Check for JSON/YAML syntax errors
4. Look for missing required fields
5. Review OpenCode logs for specific errors

**Common Causes**:
- Missing required field (`name`, `description`, `prompt`)
- Invalid `mode` value (must be "subagent", "primary", or "all")
- JSON syntax error (trailing commas, unclosed braces)
- Incorrect file path or name

**Solution**:
```bash
# Validate configuration
npm run validate-config .opencode/opencode.jsonc

# Check OpenCode logs
tail -f logs/opencode.log
```

### Problem 2: Permissions Not Working

**Symptoms**:
- Mode can perform actions it shouldn't
- Mode blocked from necessary actions
- Permission prompts not appearing

**Diagnosis Steps**:
1. Verify permission syntax matches examples
2. Check bash command patterns use wildcards correctly
3. Ensure no conflicting permission rules
4. Test each permission individually

**Common Causes**:
- Incorrect wildcard patterns (should be `"npm test*"` not `"npm test"`)
- Conflicting rules (more specific rules should come first)
- Permission caching (restart OpenCode after changes)

**Solution**:
```yaml
# Fix wildcard patterns
bash:
  # ✅ Correct: Pattern with wildcard
  "npm test*": "allow"
  
  # ❌ Incorrect: Missing wildcard
  "npm test": "allow"
```

### Problem 3: Tools Not Available

**Symptoms**:
- Mode reports "tool not available"
- Certain operations fail silently
- Tool calls not appearing in logs

**Diagnosis Steps**:
1. Verify tool is enabled in configuration
2. Check tool name matches spelling in template
3. Ensure tool doesn't depend on disabled features
4. Review tool-specific logs

**Common Causes**:
- Tool set to `false` in configuration
- Tool name misspelled
- Prerequisites not met (e.g., external tool not installed)

**Solution**:
```yaml
# Verify tool is enabled
tools:
  read: true   # ✅ Enabled
  edit: false  # ❌ Disabled - won't be available
```

### Problem 4: System Prompt Ignored

**Symptoms**:
- Mode behaves like default assistant
- Guidelines not being followed
- Prompt seems to have no effect

**Diagnosis Steps**:
1. Check prompt syntax and formatting
2. Verify prompt is properly quoted (| for multi-line)
3. Look for unescaped characters
4. Check prompt length (extremely long prompts may be truncated)

**Common Causes**:
- Prompt not properly indented
- Missing pipe (`|`) for multi-line strings
- Special characters not properly escaped
- Prompt too long for model context

**Solution**:
```yaml
# ✅ Correct: Proper multi-line format
prompt: |
  You are a specialized agent.
  
  PURPOSE: [Clear purpose]

# ❌ Incorrect: Missing pipe
prompt: 
  You are a specialized agent.
  This won't work properly.
```

### Problem 5: Command Not Recognized

**Symptoms**:
- `/command` produces "command not found"
- Command doesn't appear in `/help`
- Agent reference error in logs

**Diagnosis Steps**:
1. Verify command is defined in "command" section
2. Check agent reference matches agent name exactly
3. Ensure agent is defined before the command
4. Look for agent/command name conflicts

**Common Causes**:
- Command defined in wrong section
- Agent name mismatch (case-sensitive)
- Missing required command fields
- Agent not defined or has errors

**Solution**:
```yaml
# ✅ Agent must be defined first
agent:
  my-agent:  # Define agent
    name: "My Agent"
    # ... configuration

command:
  my-command:  # Then define command
    agent: "my-agent"  # Exact match required
    # ... configuration
```

---

## LLM Instructions for Mode Generation

**When asked to "create an X mode", follow this process:**

### Step 1: Analyze Request

**Determine Mode Purpose:**
- What specific problem does this mode solve?
- Who will use it and in what context?
- What capabilities are required?

**Identify Mode Type:**
- Agent only? Command only? Both?
- Primary mode or subagent?
- Standalone or integrated with existing modes?

### Step 2: Design Mode Architecture

**Define Scope:**
- 3-5 core responsibilities (max)
- Required tools and permissions
- Success criteria

**Sketch System Prompt:**
- Identity and purpose
- Key responsibilities
- Execution workflow
- Constraints and boundaries

**Plan Tool Access:**
- Minimum necessary tools
- Permission levels for each
- Security boundaries

### Step 3: Generate Configuration

**Follow Template Structure:**
1. Start with base template
2. Replace placeholders with specific values
3. Fill in system prompt following structure
4. Configure minimal permissions
5. Adjust behavior tuning parameters

**Ensure Completeness:**
- All required fields present
- No placeholder text remaining
- System prompt is specific and actionable
- Permissions follow least privilege
- Tools are appropriate for tasks

### Step 4: Validate and Optimize

**Check for Common Issues:**
- [ ] Overly broad scope
- [ ] Excessive permissions
- [ ] Vague guidelines
- [ ] Missing constraints
- [ ] Wrong tool selection

**Test for Quality:**
- [ ] Prompt is clear and actionable
- [ ] All components are consistent
- [ ] Security boundaries are appropriate
- [ ] Integration instructions are clear

### Step 5: Provide Usage Instructions

**Tell user how to:**
1. Add configuration to their project
2. Restart/reload OpenCode
3. Test the mode
4. Adjust if needed

**Example response format:**
````
I've created a [mode name] mode for you. Here's the configuration:

```yaml
[Generated configuration]
```

**How to use it:**
1. Copy this configuration into `.opencode/opencode.jsonc` under the appropriate section
2. Restart OpenCode to load the new mode
3. Test with: [specific test command or usage]

**What this mode does:**
[2-3 sentence summary]

**Key features:**
- Feature 1
- Feature 2
- Feature 3
````

---

## Example: Complete Mode Generation Session

**User Request:** "Create a performance optimization mode that analyzes code and suggests improvements"

**LLM Generation Process:**

1. **Analyze**: Performance optimization mode needs to analyze code, identify bottlenecks, suggest improvements
2. **Design**: Create agent mode (subagent) + command for easy access
3. **Generate**: Follow templates with performance-specific details
4. **Validate**: Check for pitfalls, ensure completeness
5. **Document**: Provide clear usage instructions

**Generated Output:**

**Agent Configuration:**
```yaml
agent:
  performance:
    name: "performance"
    description: "Performance optimization specialist for analyzing and improving code performance"
    mode: "subagent"
    
    prompt: |
      You are a performance optimization specialist for OpenCode.
      
      PURPOSE:
      Analyze codebases to identify performance bottlenecks and propose optimization strategies.
      
      RESPONSIBILITIES:
      - Identify performance bottlenecks and inefficiencies
      - Analyze algorithmic complexity and data structure choices
      - Detect resource-intensive operations (CPU, memory, I/O)
      - Propose specific, actionable optimization strategies
      - Prioritize optimizations by impact and effort
      - Validate performance improvements with benchmarking
      
      GUIDELINES:
      1. **Profile**: Use appropriate tools to measure current performance
      2. **Analyze**: Identify hot paths, bottlenecks, and inefficiencies
      3. **Evaluate**: Assess algorithmic complexity and resource usage
      4. **Research**: Look up optimized algorithms or data structures if needed
      5. **Propose**: Suggest specific, evidence-based optimizations
      6. **Prioritize**: Rank suggestions by performance impact and implementation effort
      7. **Document**: Explain the performance issue and why the solution helps
      
      CONSTRAINTS:
      - DO NOT suggest premature optimizations without measurement
      - AVOID micro-optimizations that harm readability without significant benefit
      - ALWAYS explain the performance impact of identified issues
      - NEVER recommend changes without understanding the full context
      - DO NOT sacrifice code clarity for marginal performance gains
      
      TOOLS:
      - Use grep to find inefficient patterns (nested loops, repeated operations)
      - Use read to analyze critical code paths in detail
      - Use bash to run performance profiling tools
      - Use webfetch to research optimization techniques and algorithms
      - Use glob to find performance-critical files
      
      SUCCESS CRITERIA:
      - Performance bottlenecks are clearly identified and explained
      - Optimization suggestions are specific, actionable, and evidence-based
      - Recommendations are prioritized by impact vs. effort
      - Analysis covers computational, memory, and I/O performance
      - Report is actionable and helps developers make informed decisions
    
    permission:
      edit: "deny"      # Analysis mode, doesn't modify code
      bash:
        "node --prof*": "allow"     # Node profiling
        "python -m cProfile*": "allow"  # Python profiling
        "perf*": "allow"            # Linux perf
        "*": "ask"                  # Ask for other commands
      webfetch: "allow"  # Research techniques
      doom_loop: "deny"  # Prevent excessive profiling
      external_directory: "deny"
    
    tools:
      read: true   # Reads code to analyze
      write: false # Creates reports, not code
      edit: false  # Doesn't modify files
      bash: true   # Runs profilers
      grep: true   # Finds inefficient patterns
      glob: true   # Finds relevant files
      webfetch: true # Researches optimizations
      task: false  # No recursion needed
      todowrite: false
      todoread: false
    
    temperature: 0.2  # Focused, analytical
    maxSteps: 30      # Can be thorough
    color: "#FFD700"  # Gold for performance
```

**Command Configuration:**
```yaml
command:
  performance-audit:
    name: "performance-audit"
    description: "Analyze code performance and suggest optimizations"
    agent: "performance"
    subtask: true
    
    template: |
      Execute performance audit focused on: $ARGUMENTS
      
      ANALYSIS APPROACH:
      1. Identify performance-critical code sections
      2. Analyze algorithms, data structures, and implementation choices
      3. Measure or estimate computational complexity
      4. Find redundant operations and inefficiencies
      
      OPTIMIZATION STRATEGY:
      For each performance issue found:
      - Describe the bottleneck clearly
      - Explain impact on performance
      - Propose specific optimization
      - Estimate improvement magnitude
      - Assess implementation complexity
      
      PRIORITIZATION:
      Rank opportunities by:
      1. Performance impact (high to low)
      2. Implementation effort (low to high)
      
      OUTPUT FORMAT:
      Provide structured report with:
      - Executive summary of findings
      - Detailed analysis per file/section
      - Prioritized optimization recommendations
      - Estimated performance gains
      - Implementation complexity assessment
      - Benchmarking suggestions
      
      Focus on realistic improvements with measurable impact.
```

**Usage Instructions:**
```
**How to use this performance mode:**

1. **Add to configuration**: Copy both configurations into `.opencode/opencode.jsonc`
   - Add agent configuration under the `agent:` section
   - Add command configuration under the `command:` section

2. **Restart OpenCode**: Reload to load the new performance mode

3. **Run performance audit**:
   ```
   /performance-audit [specific area or leave blank for full audit]
   ```
   
   Examples:
   ```
   /performance-audit database queries
   /performance-audit API endpoints
   /performance-audit frontend rendering
   ```

**What this mode does:**
Analyzes your codebase to identify performance bottlenecks, inefficient algorithms, and resource-intensive operations. Provides prioritized, actionable optimization recommendations with clear explanations.

**Key features:**
- Identifies computational, memory, and I/O bottlenecks
- Analyzes algorithmic complexity and data structure choices
- Provides evidence-based optimization suggestions
- Prioritizes by impact vs. effort
- Includes benchmarking recommendations
```

---

## Reference: Quick Configuration Lookup

| Component | Required | Common Values | Purpose |
|-----------|----------|---------------|---------|
| `name` | Yes | String | Display name |
| `description` | Yes | String | When to use |
| `mode` | Yes | "subagent"/"primary"/"all" | Usage context |
| `prompt` | Yes | Multi-line string | System instructions |
| `permission.edit` | Yes | "allow"/"ask"/"deny" | File edit rights |
| `permission.bash` | Yes | Object | Command permissions |
| `tools.read` | Yes | true/false | Read file access |
| `tools.edit` | Yes | true/false | File modification |
| `tools.bash` | Yes | true/false | Command execution |
| `temperature` | No | 0.1-1.0 | Creativity level |
| `maxSteps` | No | 20-50 | Execution limit |
| `color` | No | Hex color | UI display color |

**Recommended Tool Combinations:**

| Mode Type | read | write | edit | bash | grep | glob | webfetch | task |
|-----------|------|-------|------|------|------|------|----------|------|
| Debug | ✅ | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ |
| Review | ✅ | ❌ | ❌ | ✅ | ✅ | ✅ | ✅ | ❌ |
| Docs | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ |
| Security | ✅ | ❌ | ❌ | ✅ | ✅ | ✅ | ✅ | ❌ |
| Performance | ✅ | ❌ | ❌ | ✅ | ✅ | ✅ | ✅ | ❌ |
| Build/Test | ✅ | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ |

---

**Template Version**: 2.0  
**Last Updated**: 2025  
**OpenCode Version**: Compatible with all v1.x versions

This comprehensive template provides everything needed to create robust, secure, and effective custom modes for OpenCode. Use it as a reference guide, copying relevant sections as needed for your specific use cases.