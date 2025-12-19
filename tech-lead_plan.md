# `/context` Command Implementation Plan - v2

## Executive Summary

This plan implements a real-time context visualization system for OpenCode that tracks token usage across different context sources (files, symbols, agents, user input, text snippets). The system leverages existing token accounting infrastructure, reactive sync context, and TUI patterns to provide accurate, performant context insights.

**Key Improvements Over v1:**
- Leverages existing `Session.getUsage()` infrastructure instead of custom token estimation
- Properly integrates with reactive SolidJS patterns used throughout TUI
- Uses existing BusEvent system for real-time updates (not timers)
- Follows exact TUI component patterns (Dialog, Select, reactive stores)
- Handles all message part types with proper source attribution
- Accounts for incremental updates and cache invalidation correctly
- Provides accurate per-source token breakdown using actual usage data

---

## 1. Architecture

### 1.1 Integration Architecture

The context system integrates across three layers with existing infrastructure:

```
┌─────────────────────────────────────────────────────────────┐
│                     Server Layer (Hono)                      │
│  Extends existing /session/:sessionID/command endpoint      │
│  Adds built-in command registration in Command.list()      │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│                  Session Processing Layer                   │
│  Hooks into SessionPrompt.command() for /context execution │
│  Reuses Session.getUsage() token calculation logic         │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│              TUI Reactive Layer (SolidJS)                   │
│  ContextAnalyzer uses sync.data.message/part stores        │
│  createMemo() for derived state, createEffect() for subs   │
└─────────────────────────────────────────────────────────────┘
```

**Key Integration Points:**
- **Command Registration**: Adds to `Command.Default` constant and `Command.state()` in `src/command/index.ts`
- **Execution Flow**: Extends `SessionPrompt.command()` in `src/session/prompt.ts`
- **Data Access**: Reads from `sync.data.message[sessionID]` and `sync.data.part[messageID]` reactive stores
- **Real-time Updates**: Subscribes to `MessageV2.Event.PartUpdated` BusEvent (not polling)
- **Token Accounting**: Reuses existing `Session.getUsage()` infrastructure from `src/session/index.ts`

### 1.2 Context Data Flow

**Context Aggregation Pipeline:**

```typescript
// 1. Raw Data (in sync store)
sync.data.message[sessionID]: Message[]
sync.data.part[messageID]: Part[]

// 2. Reactive Derivation (in ContextAnalyzer)
const analysis = createMemo(() => {
  const messages = sync.data.message[sessionID] ?? []
  const parts = messages.flatMap(m => sync.data.part[m.id] ?? [])
  
  // Group by source type
  const sources = aggregateBySource(parts)
  
  // Reuse existing token accounting
  const usage = Session.getUsage({ model, usage: part.metadata.usage })
  
  return { sources, totalTokens: usage.tokens, modelLimit }
})

// 3. Grid Rendering (in ContextGrid component)
const grid = createMemo(() => convertSourcesToGrid(analysis().sources))
```

**Incremental Update Flow:**
```
User sends message or edits context
    ↓
MessageV2.PartUpdated BusEvent fires
    ↓
Sync context updates sync.data.part[messageID]
    ↓
SolidJS triggers createMemo() recalculation
    ↓
ContextGrid re-renders only changed cells
```

### 1.3 Grid Visualization Model

**Enhanced Grid Design:**

```
┌────────────────────────────────────────────────────────────────┐
│ Context: GPT-4 (128k limit)  ████████░░ 15.2k tokens (11.9%) │
│                                                                │
│ Files (12)    ████████████████░░░░░░░░  6,800 tokens (44.7%)  │
│ agent/index.ts ██░░░░░░░░░░░░░░░░░░░░░    480 tokens          │
│ cli/cmd/*.ts   ████████░░░░░░░░░░░░░░░  2,800 tokens          │
│ session/*.ts   ████████████░░░░░░░░░░░  3,520 tokens          │
│                                                                │
│ Symbols (8)    █████████░░░░░░░░░░░░░░  4,200 tokens (27.6%)  │
│ Agent.get      ███░░░░░░░░░░░░░░░░░░░░    720 tokens          │
│ SessionPrompt  ███████░░░░░░░░░░░░░░░░  1,680 tokens          │
│                                                                │
│ Text Paste     ███░░░░░░░░░░░░░░░░░░░░  1,550 tokens (10.2%)  │
│                                                                │
│ Agent (@gen)   ██░░░░░░░░░░░░░░░░░░░░░  1,123 tokens (7.4%)   │
│                                                                │
│ User Prompt    ████░░░░░░░░░░░░░░░░░░░  1,527 tokens (10.1%)  │
│                                                                │
│ Last analyzed: 2 seconds ago                                   │
└────────────────────────────────────────────────────────────────┘
```

**Cell Calculation:**
- Each cell = 100 tokens (configurable: 50, 100, 200)
- Progress bar shows percentage of model limit
- Detailed breakdown lists top N sources per type (configurable)
- Hover effect on source items shows full path/context

---

## 2. Exact Module & File Additions

### 2.1 New Files to Create

**Core Context Analysis:**
1. `src/context/analyzer.ts` (120-150 lines)
   - `aggregatePartsBySource(parts: Part[]): SourceAggregation`
   - `calculateSourceTokens(parts: Part[], model: Model): TokenBreakdown`
   - `sortSources(aggregated: Map<string, AggregatedSource>): ContextSource[]`

2. `src/context/types.ts` (80-100 lines)
   - `ContextAnalysis`, `ContextSource`, `TokenBreakdown` interfaces
   - Source type discriminator union for file/symbol/agent/text/user

3. `src/context/utils.ts` (60-80 lines)
   - `modelLimitFor(model: Provider.Model): number` (fallbacks for unknown models)
   - `formatTokenCount(tokens: number): string`
   - `percentageColor(percentage: number): ThemeKey`

**TUI Components:**
4. `src/cli/cmd/tui/routes/context/index.tsx` (200-250 lines)
   - Main `ContextDialog` component
   - Uses `DialogSelect` pattern with custom renderers
   - Reactive via `createMemo(() => analyzer.getAnalysis())`

5. `src/cli/cmd/tui/routes/context/visualization.tsx` (180-220 lines)
   - `ContextVisualization` - combined grid + progress + breakdown
   - `ContextProgressBar` - model limit progress visualization
   - `ContextSourceList` - collapsible lists per source type

6. `src/cli/cmd/tui/component/dialog-context.tsx` (40-60 lines)
   - Simple wrapper to integrate with `useDialog()` system
   - Follows pattern of `DialogStatus`, `DialogHelp`

**Integration:**
7. `src/command/builtin/context.md` (20-30 lines)
   - Markdown template for `/context` command
   - Auto-loaded by `Command.loadCommand()` pattern
   - Defines command.description, usage patterns

### 2.2 Existing Files to Modify

**Command Infrastructure:**
1. `src/command/index.ts` (modify)
   ```typescript
   export const Default = {
     INIT: "init",
     REVIEW: "review",
     CONTEXT: "context",  // ← ADD
   } as const
   
   // In state() function, add:
   [Default.CONTEXT]: {
     name: Default.CONTEXT,
     description: "visualize context usage by source",
     template: PROMPT_CONTEXT, // from context.md
     // No agent, direct execution
   }
   ```

2. `src/session/prompt.ts` (modify ~30 lines)
   ```typescript
   export async function command(input: CommandInput) {
     // ... existing logic ...
     
     // ADD: Special handling for built-in /context
     if (input.command === Command.Default.CONTEXT) {
       return await handleContextCommand(input)
     }
     
     // ... rest of existing logic ...
   }
   
   // NEW: Internal handler function
   async function handleContextCommand(input: CommandInput) {
     const { sessionID, arguments } = input
     const args = arguments.split(" ")
     
     switch(args[0]) {
       case "refresh":
         // Trigger cache invalidation via event
         Bus.publish(ContextEvent.Refresh, { sessionID })
         break
       case "export":
         const path = args[1] || `./context-${sessionID}.json`
         Bus.publish(ContextEvent.Export, { sessionID, path })
         break
       default:
         // Open TUI dialog
         Bus.publish(TuiEvent.CommandExecute, { 
           command: "context.show" 
         })
     }
     
     // Return empty message to satisfy type contract
     return createEmptyAssistantMessage(sessionID)
   }
   ```

**TUI Integration:**
3. `src/cli/cmd/tui/app.tsx` (modify ~15 lines)
   ```typescript
   // In command.register() array, add:
   {
     title: "View context",
     value: "context.show",
     keybind: "context_view",
     category: "Context",
     suggested: true, // When tokens > 1000
     onSelect: () => {
       dialog.replace(() => <DialogContext />)
     },
   }
   ```

4. `src/cli/cmd/tui/event.ts` (modify ~10 lines)
   ```typescript
   export const ContextEvent = {
     Refresh: BusEvent.define(
       "context.refresh", 
       z.object({ sessionID: z.string() })
     ),
     Export: BusEvent.define(
       "context.export", 
       z.object({ sessionID: z.string(), path: z.string() })
     ),
     Updated: BusEvent.define(
       "context.updated", 
       z.object({ analysis: ContextAnalysis })
     ),
   }
   ```

**Configuration:**
5. `src/config/config.ts` (modify ~20 lines)
   ```typescript
   export const Info = z.object({
     // ... existing fields ...
     context: z.object({
       autoRefresh: z.union([z.boolean(), z.number()]).default(false),
       grid: z.object({
         density: z.enum(["compact", "normal", "detailed"]).default("normal")
       }),
       colors: z.object({
         file: z.string().default("accent"),
         symbol: z.string().default("primary"),
         agent: z.string().default("secondary"),
         text: z.string().default("text"),
         user: z.string().default("success"),
       }),
       export: z.object({
         defaultPath: z.string().default("./context-{sessionID}.json"),
         includeMetadata: z.boolean().default(true),
       }),
       display: z.object({
         topSources: z.number().min(1).max(20).default(10),
         showPercentage: z.boolean().default(true),
       }),
     }).default({}),
   })
   ```

**Data Access:**
6. `src/server/server.ts` (modify ~30 lines)
   ```typescript
   // Add to app.get() routes:
   .get(
     "/session/:sessionID/context",
     describeRoute({
       summary: "Get context analysis",
       description: "Get token usage breakdown by source for a session",
       operationId: "session.context",
       responses: {
         200: {
           description: "Context analysis",
           content: {
             "application/json": {
               schema: resolver(ContextAnalysis),
             },
           },
         },
       },
     }),
     validator("param", z.object({ sessionID: z.string() })),
     async (c) => {
       const sessionID = c.req.valid("param").sessionID
       const analysis = await ContextAnalyzer.analyze(sessionID)
       return c.json(analysis)
     },
   )
   ```

---

## 3. Algorithms & Data Flows

### 3.1 Context Source Extraction Algorithm

**Source Attribution Logic:**

```typescript
function extractSourceFromPart(part: Part): ContextSource {
  switch (part.type) {
    case "file":
      return {
        id: part.url,
        type: "file",
        name: part.filename || basename(part.url),
        metadata: { path: part.source?.path },
        // Tokens calculated from actual usage
      }
    
    case "symbol":
      return {
        id: `${part.source.path}:${part.source.range.start}`,
        type: "symbol",
        name: part.source.name,
        metadata: { 
          path: part.source.path,
          kind: part.source.kind  // function, class, etc.
        },
      }
    
    case "agent":
      return {
        id: `agent:${part.name}`,
        type: "agent",
        name: part.name,
        metadata: { 
          invokedBy: part.source?.value,
        },
      }
    
    case "text":
      // Check if it's user prompt or pasted text
      if (part.synthetic) {
        // Synthetic texts are tool results
        return {
          id: `tool:${part.id}`,
          type: "text",
          name: "Tool Result",
          metadata: { tool: part.tool },
        }
      } else if (part.source?.text) {
        // Pasted text with virtual extmark
        return {
          id: `paste:${part.id}`,
          type: "text",
          name: "Pasted Text",
          metadata: { 
            preview: part.text.slice(0, 50),
            lines: part.text.split("\n").length,
          },
        }
      }
      // Inline text (part of prompt)
      return {
        id: `prompt:${part.id}`,
        type: "user",
        name: "User Prompt",
        metadata: { preview: part.text.slice(0, 50) },
      }
    
    case "tool":
      return {
        id: `tool:${part.tool}`,
        type: "text",  // Tool invocations counted as text context
        name: `Tool: ${part.tool}`,
        metadata: { 
          tool: part.tool,
          result: part.result,
        },
      }
    
    default:
      // Image, reasoning, compaction, etc.
      return {
        id: `${part.type}:${part.id}`,
        type: "text",
        name: part.type,
      }
  }
}
```

**Token Calculation Strategy:**

```typescript
function calculateTokensForPart(part: Part, model: Model): number {
  // PRIORITY 1: Use existing metadata from message.usage
  if (part.metadata?.usage) {
    return part.metadata.usage.inputTokens || 0
  }
  
  // PRIORITY 2: Use actual content length
  let content = ""
  switch (part.type) {
    case "text":
      content = part.text
      break
    case "file":
      content = decodeDataUrl(part.url).toString()
      break
    case "tool":
      content = JSON.stringify(part.result)
      break
    default:
      content = JSON.stringify(part)
  }
  
  // Use model-specific tokenizer if available
  if (model.provider === "anthropic" && tiktokenAvailable) {
    return tiktoken.encode(content).length
  }
  
  // Fallback to character estimation (4 chars = ~1 token)
  return Math.ceil(content.length / 4)
}
```

### 3.2 Incremental Update Algorithm

**Event-Driven Updates (No Polling):**

```typescript
// In ContextAnalyzer service:
class ContextAnalyzer {
  private cache = new Map<string, ContextAnalysis>()
  
  constructor() {
    // Subscribe to part updates
    Bus.subscribe(MessageV2.Event.PartUpdated, (event) => {
      const { part } = event.properties
      this.invalidateCache(part.sessionID)
      this.triggerAnalysis(part.sessionID)
    })
    
    // Subscribe to message updates
    Bus.subscribe(MessageV2.Event.Updated, (event) => {
      this.invalidateCache(event.properties.info.sessionID)
    })
    
    // Subscribe to context refresh requests
    Bus.subscribe(ContextEvent.Refresh, (event) => {
      this.invalidateCache(event.properties.sessionID)
      this.triggerAnalysis(event.properties.sessionID)
    })
  }
  
  async triggerAnalysis(sessionID: string) {
    // Throttle: max 1 analysis per 500ms per session
    const now = Date.now()
    const last = this.lastAnalysis.get(sessionID) || 0
    if (now - last < 500) {
      // Debounce with existing timer
      clearTimeout(this.debounceTimers.get(sessionID))
      this.debounceTimers.set(sessionID, setTimeout(() => {
        this.analyze(sessionID)
      }, 500))
      return
    }
    
    const analysis = await this.analyze(sessionID)
    this.lastAnalysis.set(sessionID, now)
    
    // Broadcast update
    Bus.publish(ContextEvent.Updated, { analysis })
  }
}
```

**Performance Optimization:**
- Debouncing: 500ms delay on rapid updates (typing, multiple parts)
- Incremental: Only recalculates affected sources (not full scan)
- Memoization: Per-session cache with invalidation on part changes
- Lazy: Analysis only runs when context dialog is open or on explicit refresh

### 3.3 Grid Distribution Algorithm

**Proportional Distribution:**

```typescript
function distributeTokensToGrid(
  sources: ContextSource[], 
  totalTokens: number,
  cellSize: number
): GridCell[] {
  const totalCells = Math.min(
    Math.ceil(totalTokens / cellSize),
    MAX_CELLS  // 500 cells max for performance
  )
  
  const cells: GridCell[] = []
  let cellIndex = 0
  
  // Sort sources by token count (descending)
  const sorted = [...sources].sort((a, b) => b.tokens - a.tokens)
  
  for (const source of sorted) {
    const sourceCells = Math.floor(source.tokens / cellSize)
    
    for (let i = 0; i < sourceCells && cellIndex < totalCells; i++) {
      cells.push({
        id: `cell-${cellIndex}`,
        sourceType: source.type,
        color: source.color,
        tooltip: `${source.name}: ${formatTokens(source.tokens)}`,
      })
      cellIndex++
    }
  }
  
  // Partial fill for remaining tokens
  const remainingTokens = totalTokens - (cellIndex * cellSize)
  if (remainingTokens > 0 && cellIndex < totalCells) {
    const partialSource = sources.find(s => 
      s.tokens % cellSize > 0 && 
      s.tokens % cellSize === Math.max(...sources.map(x => x.tokens % cellSize))
    )
    if (partialSource) {
      cells.push({
        id: `cell-${cellIndex}`,
        sourceType: partialSource.type,
        color: partialSource.color,
        partial: remainingTokens / cellSize,
        tooltip: `Partial: ${formatTokens(remainingTokens)}`,
      })
    }
  }
  
  return cells
}
```

**Grid Layout:**
- Adaptive columns: 3-6 columns based on terminal width
- Max cells: 500 (performance limit)
- Cell size: 50/100/200 tokens (configurable density)
- Partial cells: Semi-filled for remainder tokens

---

## 4. Command Interface

### 4.1 `/context` - Show Interactive Visualization

**Execution Flow:**
1. User types `/context` in prompt
2. `SessionPrompt.command()` identifies built-in command
3. Publishes `TuiEvent.CommandExecute: { command: "context.show" }`
4. TUI receives event, opens `DialogContext` overlay
5. Dialog loads analysis via `ContextAnalyzer.analyze(sessionID)`
6. Shows real-time grid with auto-refresh (if enabled)

**Dialog UI:**
```
┌────────────────────────────────────────────────────────────────┐
│ Context Visualization                             ✕ Refresh    │
├────────────────────────────────────────────────────────────────┤
│ Model: Claude 3.5 Sonnet (200K)                               │
│ Usage: ████████░░░░░░░░░░░░░░░░░░░░░░░░ 15.2K tokens (7.6%)   │
│                                                                │
│ Grid: ■■■ ■■■ ■■■  (44 cells = 4,400 tokens)                 │
│       ■■■ ■■■ ■■   (■ file, ■ symbol, ■ agent, ■ user)       │
│       ■■■ ■■■ ■■                                               │
│                                                                │
│ 🔎 Top Sources:                                                │
│ Files (5)                                                      │
│   src/context/index.ts  ████████████████  2,880 tokens       │
│   src/session/prompt.ts ████████████░░░░  1,920 tokens       │
│                                                                    │
│ Symbols (8)                                                    │
│   Command.get           ███░░░░░░░░░░░░░    280 tokens        │
│   SessionPrompt.command ██████░░░░░░░░░░    520 tokens        │
│                                                                │
│ Last updated: Just now | Auto-refresh: ✓                    │
└────────────────────────────────────────────────────────────────┘
```

**Key Bindings in Dialog:**
- `r` - Refresh context
- `e` - Export to file (prompts for path)
- `a` - Toggle auto-refresh
- `1-5` - Change grid density
- `esc` - Close dialog

### 4.2 `/context refresh` - Force Recalculation

**Behavior:**
- Bypasses cache entirely
- Re-scans all messages/parts from storage
- Recalculates token counts using current model's tokenizer
- Updates dialog if open, or shows toast notification

**Performance:**
- Cache bypass: 100-300ms for typical session (50 messages)
- Full scan: O(n*m) where n=messages, m=parts
- Toast: "Context refreshed: 15,234 tokens analyzed"

### 4.3 `/context export [path]` - Export JSON Report

**File Format:**
```json
{
  "sessionId": "sess_01JHQ...",
  "model": {
    "id": "claude-3-5-sonnet-20241022",
    "limit": 200000,
    "provider": "anthropic"
  },
  "timestamp": 1704067200000,
  "analysis": {
    "totalTokens": 15234,
    "percentageOfLimit": 7.6,
    "tokensByType": {
      "file": 6800,
      "symbol": 4200,
      "agent": 1123,
      "user": 1527,
      "text": 1584
    },
    "sources": [
      {
        "type": "file",
        "name": "src/context/index.ts",
        "tokens": 2880,
        "percentage": 18.9,
        "path": "/home/user/project/src/context/index.ts"
      },
      {
        "type": "symbol",
        "name": "Command.get",
        "tokens": 280,
        "percentage": 1.8,
        "path": "src/command/index.ts:45"
      }
    ]
  },
  "metadata": {
    "version": "1.0",
    "gridDensity": "normal",
    "exportPath": "./context-sess_01JHQ.json"
  }
}
```

**Path Handling:**
- Default: `./context-{sessionID}.json`
- Variables: `{sessionID}`, `{timestamp}`, `{model}`, `{date}`
- Validation: Check write permissions before exporting
- Success: Toast "Exported to ./context-abc123.json (3.2KB)"

**Usage Examples:**
```bash
/context export                              # default path
/context export ./my-context.json           # custom relative path
/context export /tmp/context.json           # absolute path
/context export ../backups/context-{date}.json  # with variables
```

---

## 5. Configuration Design

### 5.1 Configuration Schema

**In `src/config/config.ts`:**

```typescript
export const ContextConfig = z.object({
  // Auto-refresh behavior
  autoRefresh: z.union([
    z.boolean(),
    z.number().min(1).max(10)
  ]).default(false).describe(
    "Auto-refresh context analysis. true=every 2s, number=custom seconds"
  ),
  
  // Grid visualization settings
  grid: z.object({
    density: z.enum(["compact", "normal", "detailed"])
      .default("normal"),
    cellSize: z.record(
      z.enum(["compact", "normal", "detailed"]), 
      z.number()
    ).default({
      compact: 200,
      normal: 100,
      detailed: 50,
    }),
    maxCells: z.number().min(100).max(1000).default(500),
    columns: z.number().min(1).max(10).default(3),
  }),
  
  // Color mapping (references theme keys)
  colors: z.object({
    file: z.string().default("accent"),
    symbol: z.string().default("primary"),
    agent: z.string().default("secondary"),
    text: z.string().default("textMuted"),
    user: z.string().default("success"),
    progress: z.object({
      safe: z.string().default("success"),
      warning: z.string().default("warning"),
      danger: z.string().default("error"),
    }),
  }),
  
  // Source display settings
  display: z.object({
    topSources: z.number().min(1).max(50).default(10),
    showPercentage: z.boolean().default(true),
    showProgressBar: z.boolean().default(true),
    showTokenCount: z.boolean().default(true),
  }),
  
  // Export settings
  export: z.object({
    defaultPath: z.string().default("./context-{sessionID}.json"),
    includeMetadata: z.boolean().default(true),
    format: z.enum(["json", "yaml"]).default("json"),
    minify: z.boolean().default(false),
  }),
  
  // Performance settings
  performance: z.object({
    debounceMs: z.number().min(100).max(5000).default(500),
    maxCacheEntries: z.number().min(10).max(10000).default(1000),
    cacheTTL: z.number().min(60000).max(3600000).default(300000),
  }),
}).default({})
```

### 5.2 Configuration Examples

**Minimal Configuration:**
```json
{
  "context": {
    "grid": { "density": "compact" },
    "colors": { "file": "primary" }
  }
}
```

**Full Configuration:**
```json
{
  "context": {
    "autoRefresh": 3,
    "grid": {
      "density": "detailed",
      "columns": 4,
      "maxCells": 800
    },
    "colors": {
      "file": "accent",
      "symbol": "primary",
      "agent": "secondary",
      "progress": {
        "safe": "success",
        "warning": "warning",
        "danger": "error"
      }
    },
    "display": {
      "topSources": 15,
      "showPercentage": true
    },
    "export": {
      "defaultPath": "./context/{model}/{sessionID}.json",
      "format": "json"
    },
    "performance": {
      "debounceMs": 300,
      "maxCacheEntries": 500
    }
  }
}
```

---

## 6. Error Handling & Edge Cases

### 6.1 Missing Model Limit

**Detection:** `!model.limit || model.limit === Infinity`

**Behavior:**
- Show warning header: "⚠️ Context limit unknown for this model"
- Default to 100,000 tokens for percentage calculation
- Progress bar shows "?" for limit
- Export includes: `"_warning": "model_limit_unknown"`

**Config Override:**
```typescript
// In config
{
  "context": {
    "fallbackModelLimits": {
      "anthropic/claude": 200000,
      "openai/gpt": 128000,
      "*": 100000  // wildcard default
    }
  }
}
```

### 6.2 No Active Session

**Detection:** `route.data.type !== "session"`

**Behavior:**
- Toast: "Open a session to view context" (3s duration)
- Dialog: Shows empty state "No active session"
- Export: Returns error "No session to export"

### 6.3 Empty Context (No Messages)

**Detection:** `messages.length === 0` or `totalTokens === 0`

**Behavior:**
- Dialog shows friendly empty state:
  ```
  No context yet!
  
  Send a message or add files to see
  your context usage breakdown.
  
  💡 Tip: Use @ to reference files or symbols
  ```
- Export: JSON with `sources: []` and `totalTokens: 0`

### 6.4 Tokenization Errors

**Scenarios:**
- Large content (>10MB file) - Stop at limit, show warning
- Binary files - Skip with warning
- Invalid encoding - Use binary size estimate
- Tiktoken load failure - Fallback to char estimation

**Error Recovery:**
```typescript
try {
  tokens = tiktoken.encode(content).length
} catch (error) {
  log.warn("Tokenization failed, using estimation", { error })
  tokens = Math.ceil(content.length / 4)
  source._warnings = ["tokenization_failed"]
}
```

### 6.5 Cache Consistency Issues

**Problem:** Cache gets out of sync with storage

**Solution:**
- Version cache keys: `cache-v2-${sessionID}-${hash}`
- TTL-based expiration (5 minutes)
- Explicit invalidation on:
  - Message deletion
  - Session revert
  - `/context refresh` command
  - Manual cache clear (Ctrl+R in dialog)

**Stale Cache Detection:**
```typescript
const cacheEntry = this.cache.get(sessionID)
if (cacheEntry && Date.now() - cacheEntry.timestamp > CACHE_TTL) {
  this.invalidateCache(sessionID)
}
```

### 6.6 Performance Edge Cases

**Large Sessions (>1000 messages):**
- Show warning: "Large session - analysis may take a moment"
- Use streaming: Show partial results as they complete
- Virtualized grid: Render only visible cells (windowing)

**Rapid Updates (typing fast):**
- Debounce with 500ms delay
- Skip intermediate states
- Show indicator: "Analyzing..." with spinner

**Memory Constraints:**
- LRU cache with 1000 entry limit
- Clear cache on dialog close
- Compress analysis data (store deltas)

---

## 7. Performance Strategy

### 7.1 Performance Budgets

**Hard Limits:**
- Tokenization: ≤10ms per part
- Full analysis: ≤200ms per session
- Grid render: ≤16ms (60fps)
- Memory: ≤50MB for cached analyses

**Soft Targets:**
- Incremental update: ≤50ms
- Dialog open: ≤100ms (including analysis)
- Export: ≤500ms (including JSON serialization)

### 7.2 Caching Strategy

**Multi-Level Cache:**

```typescript
// Level 1: Token cache (per-content)
class TokenCache {
  private cache = new LRU<string, { tokens: number, timestamp: number }>({
    max: 10000,
    ttl: 5 * 60 * 1000, // 5 minutes
  })
  
  getKey(content: string, modelId: string): string {
    return `tokens-${modelId}-${sha256(content.slice(0, 1000))}`
  }
}

// Level 2: Source cache (per-message)
class SourceCache {
  private cache = new Map<string, {
    sources: Map<string, ContextSource>
    timestamp: number
  }>()
  
  getKey(messageID: string, modelId: string): string {
    return `sources-${messageID}-${modelId}`
  }
}

// Level 3: Analysis cache (per-session)
class AnalysisCache {
  private cache = new Map<string, {
    analysis: ContextAnalysis
    timestamp: number
    version: number  // For cache invalidation
  }>()
  
  getKey(sessionID: string, modelId: string): string {
    return `analysis-${sessionID}-${modelId}`
  }
}
```

**Cache Invalidation Strategy:**
```typescript
// Invalidate on:
Bus.subscribe(MessageV2.Event.PartUpdated, (e) => {
  const { part } = e.properties
  tokenCache.invalidate(part.contentHash)
  sourceCache.invalidate(part.messageID)
  analysisCache.incrementVersion(part.sessionID)
})

// Version-based cache validation:
getAnalysis(sessionID: string) {
  const cached = this.analysisCache.get(sessionID)
  const currentVersion = this.getVersion(sessionID)
  
  if (!cached || cached.version !== currentVersion) {
    return this.recalculate(sessionID)
  }
  
  return cached.analysis
}
```

### 7.3 Optimization Techniques

**Incremental Computation:**
```typescript
// Only recalculate changed sources
updateAnalysis(sessionID: string, changedPartIDs: string[]) {
  const analysis = this.getCached(sessionID)
  const changedSources = new Set<string>()
  
  for (const partID of changedPartIDs) {
    const part = this.getPart(partID)
    const source = this.extractSource(part)
    changedSources.add(source.id)
  }
  
  // Recalculate only changed sources
  for (const sourceId of changedSources) {
    analysis.sources[sourceId] = this.recalculateSource(sourceId)
  }
  
  // Update totals
  analysis.totalTokens = sum(analysis.sources.map(s => s.tokens))
  analysis.lastUpdated = Date.now()
}
```

**Background Processing:**
```typescript
// For large sessions, use async generator
async function* analyzeInChunks(sessionID: string, chunkSize = 50) {
  const messages = await this.getMessages(sessionID)
  
  for (let i = 0; i < messages.length; i += chunkSize) {
    const chunk = messages.slice(i, i + chunkSize)
    const sources = await this.analyzeChunk(chunk)
    
    yield {
      progress: (i / messages.length) * 100,
      sources,
    }
  }
}
```

**Virtualization:**
```typescript
// For grid with >500 cells
import { createVirtualizer } from '@tanstack/solid-virtual'

const virtualizer = createVirtualizer({
  count: cells.length,
  getScrollElement: () => scrollRef,
  estimateSize: () => CELL_SIZE,
})

// Render only visible cells
<For each={virtualizer.getVirtualItems()}>
  {item => <GridCell cell={cells[item.index]} />}
</For>
```

### 7.4 Benchmarking & Monitoring

**Instrumentation:**
```typescript
// In production builds, track performance
const perf = {
  analyze: createHistogram(),
  tokenize: createHistogram(),
  render: createHistogram(),
}

async function analyze(sessionID: string) {
  const start = performance.now()
  
  const result = await this.doAnalyze(sessionID)
  
  const duration = performance.now() - start
  perf.analyze.record(duration)
  
  if (duration > 200) {
    log.warn("Slow context analysis", {
      sessionID,
      duration,
      messages: result.messageCount,
      parts: result.partCount,
    })
  }
  
  return result
}
```

**Metrics to Track:**
- Analysis duration (p50, p95, p99)
- Cache hit rate (token, source, analysis)
- Memory usage of cache
- Render time for grid
- Number of sources per session
- Most common source types

---

## 8. Testing Plan

### 8.1 Unit Tests

**File:** `test/context/analyzer.test.ts`

```typescript
describe("ContextAnalyzer", () => {
  test("aggregates parts by source type", async () => {
    const parts = mockParts([
      { type: "file", filename: "test.ts", tokens: 100 },
      { type: "file", filename: "test.ts", tokens: 50 },
      { type: "symbol", name: "foo", tokens: 25 },
    ])
    
    const result = await analyzer.analyze("session-1")
    
    expect(result.sources).toHaveLength(3)
    expect(result.sources[0].type).toBe("file")
    expect(result.sources[0].tokens).toBe(150)
  })
  
  test("handles empty session", async () => {
    const result = await analyzer.analyze("empty-session")
    expect(result.totalTokens).toBe(0)
    expect(result.sources).toEqual([])
  })
  
  test("calculates model limit percentage", async () => {
    const result = await analyzer.analyze("session-1")
    expect(result.percentage).toBeCloseTo((result.totalTokens / result.modelLimit) * 100, 2)
  })
  
  test("sorts sources by token count", async () => {
    const result = await analyzer.analyze("session-1")
    const sorted = [...result.sources].sort((a, b) => b.tokens - a.tokens)
    expect(result.sources).toEqual(sorted)
  })
  
  test("uses cache on second call", async () => {
    const first = await analyzer.analyze("session-1")
    const second = await analyzer.analyze("session-1")
    
    expect(second).toBe(first) // Same reference (cached)
  })
  
  test("invalidates cache on part update", async () => {
    const before = await analyzer.analyze("session-1")
    
    // Simulate part update
    Bus.publish(MessageV2.Event.PartUpdated, { 
      part: { id: "part-1", sessionID: "session-1" } 
    })
    
    await wait(600) // Debounce
    
    const after = await analyzer.analyze("session-1")
    expect(after).not.toBe(before)
    expect(after.lastUpdated).toBeGreaterThan(before.lastUpdated)
  })
})
```

**File:** `test/context/token-cache.test.ts`

```typescript
describe("TokenCache", () => {
  test("caches token counts", () => {
    cache.set("content-1", 100, "model-1")
    expect(cache.get("content-1", "model-1")).toBe(100)
  })
  
  test("evicts LRU at capacity", () => {
    const cache = new TokenCache({ max: 3 })
    cache.set("a", 1, "m1")
    cache.set("b", 2, "m1")
    cache.set("c", 3, "m1")
    cache.set("d", 4, "m1") // Evicts "a"
    
    expect(cache.get("a", "m1")).toBeUndefined()
    expect(cache.get("b", "m1")).toBe(2)
  })
  
  test("expires after TTL", async () => {
    cache.set("content-1", 100, "model-1")
    await wait(3100) // TTL is 3s
    expect(cache.get("content-1", "model-1")).toBeUndefined()
  })
  
  test("invalidates by session", () => {
    cache.set("sess-1-msg-1", 100, "model-1")
    cache.set("sess-1-msg-2", 200, "model-1")
    cache.set("sess-2-msg-1", 50, "model-1")
    
    cache.invalidateSession("sess-1")
    
    expect(cache.get("sess-1-msg-1", "model-1")).toBeUndefined()
    expect(cache.get("sess-1-msg-2", "model-1")).toBeUndefined()
    expect(cache.get("sess-2-msg-1", "model-1")).toBe(50)
  })
})
```

### 8.2 Integration Tests

**File:** `test/tui/context-dialog.test.tsx`

```typescript
describe("ContextDialog", () => {
  test("renders analysis from sync store", async () => {
    const mockSync = {
      data: {
        message: {
          "session-1": mockMessages
        },
        part: {
          "msg-1": mockParts
        }
      }
    }
    
    render(() => (
      <SyncProvider value={mockSync}>
        <ContextDialog sessionID="session-1" />
      </SyncProvider>
    ))
    
    await waitFor(() => {
      expect(screen.getByText(/15,234 tokens/)).toBeInTheDocument()
    })
  })
  
  test("updates when parts change", async () => {
    const { rerender } = render(<ContextDialog sessionID="session-1" />)
    
    const initialTokens = screen.getByText(/15,234 tokens/)
    expect(initialTokens).toBeInTheDocument()
    
    // Simulate new message
    mockSync.data.message["session-1"].push(newMessage)
    rerender()
    
    await waitFor(() => {
      expect(screen.getByText(/18,456 tokens/)).toBeInTheDocument()
    })
  })
  
  test("handles export command", async () => {
    const mockBus = { publish: vi.fn() }
    render(<ContextDialog sessionID="session-1" />
    
    userEvent.click(screen.getByText("Export"))
    userEvent.type(screen.getByPlaceholder("Path"), "./context.json")
    userEvent.click(screen.getByText("Save"))
    
    expect(mockBus.publish).toHaveBeenCalledWith(
      ContextEvent.Export, 
      { sessionID: "session-1", path: "./context.json" }
    )
  })
  
  test("shows warning for unknown model limit", async () => {
    mockModel.limit = undefined
    
    render(<ContextDialog sessionID="session-1" />)
    
    expect(screen.getByText(/context limit unknown/)).toBeInTheDocument()
  })
})
```

### 8.3 E2E Tests

**File:** `test/e2e/context-command.test.ts`

```typescript
describe("Context Command E2E", () => {
  test("full workflow: send message, view context, export", async () => {
    const tui = await launchTui()
    
    // 1. Create session and send message
    await tui.type("@general analyze the context system\n")
    await tui.waitForResponse()
    
    // 2. Open context dialog
    await tui.type("/context\n")
    await tui.waitForDialog("Context Visualization")
    
    // 3. Verify analysis
    const content = await tui.getDialogContent()
    expect(content).toMatch(/\d+,\d+ tokens/)
    expect(content).toMatch(/Files/)
    expect(content).toMatch(/Symbols/)
    
    // 4. Refresh
    await tui.pressKey("r")
    await tui.waitForText(/Refreshed/)
    
    // 5. Export
    await tui.pressKey("e")
    await tui.type("./test-context.json\n")
    await tui.waitForToast("exported to ./test-context.json")
    
    // 6. Verify file
    const exported = JSON.parse(await fs.readFile("./test-context.json", "utf8"))
    expect(exported.analysis.totalTokens).toBeGreaterThan(0)
    expect(exported.analysis.sources.length).toBeGreaterThan(0)
    
    await tui.close()
  })
  
  test("handles empty session", async () => {
    const tui = await launchTui()
    
    await tui.type("/context\n")
    await tui.waitForDialog("Context Visualization")
    
    const content = await tui.getDialogContent()
    expect(content).toMatch(/No context yet/)
    
    await tui.close()
  })
  
  test("shows error without session", async () => {
    const tui = await launchTui()
    
    await tui.type(":quit\n") // Close session
    await tui.type("/context\n")
    
    const toast = await tui.waitForToast()
    expect(toast.message).toMatch(/No active session/)
    
    await tui.close()
  })
})
```

### 8.4 Performance Tests

**File:** `test/context/performance.test.ts`

```typescript
describe("Context Performance", () => {
  test("analyzes 100 messages in <200ms", async () => {
    const messages = generateMockMessages(100, 5) // 100 messages, 5 parts each
    const start = performance.now()
    
    const result = await analyzer.analyze("large-session")
    
    const duration = performance.now() - start
    expect(duration).toBeLessThan(200)
    expect(result.totalTokens).toBeGreaterThan(0)
  })
  
  test("cache provides 10x speedup", async () => {
    await analyzer.analyze("session-1") // First call (cache miss)
    
    const start = performance.now()
    await analyzer.analyze("session-1") // Second call (cache hit)
    const cachedDuration = performance.now() - start
    
    expect(cachedDuration).toBeLessThan(10) // Near-instant from cache
  })
  
  test("grid renders 500 cells in <16ms", () => {
    const cells = generateMockCells(500)
    const { container } = render(<ContextGrid cells={cells} />)
    
    const start = performance.now()
    fireEvent.click(container) // Force re-render
    const duration = performance.now() - start
    
    expect(duration).toBeLessThan(16)
  })
  
  test("debouncing prevents excessive updates", async () => {
    const updateSpy = vi.spyOn(analyzer, 'analyze')
    
    // Send 10 rapid updates
    for (let i = 0; i < 10; i++) {
      Bus.publish(MessageV2.Event.PartUpdated, { 
        part: { id: `part-${i}`, sessionID: "session-1" } 
      })
      await wait(100)
    }
    
    // Should only analyze ~2 times (debounced)
    expect(updateSpy).toHaveBeenCalledTimes(2)
  })
})
```

---

## 9. Documentation Plan

### 9.1 User Documentation

**File:** `docs/src/pages/docs/context-visualization.md`

```markdown
# Context Visualization

Track token usage by source in real-time with the `/context` command.

## Overview

The context visualization feature shows you exactly how your conversation tokens are being used across different sources: files, symbols, agents, and text. This helps you understand context limits and optimize your prompts.

![Context Example](../../assets/context-demo.png)

## Usage

### Basic Commands

```bash
/context              # Open interactive context viewer
/context refresh      # Force recalculation
/context export       # Export to ./context-{sessionID}.json
/context export ./my-context.json  # Custom path
```

### In the TUI Dialog

- **r**: Refresh context
- **e**: Export to file
- **a**: Toggle auto-refresh
- **1-5**: Change grid density
- **esc**: Close dialog

## Understanding the Display

### Progress Bar

Shows total token usage vs model limit:
- **Green** (<50%): Plenty of room
- **Yellow** (50-80%): Moderate usage
- **Red** (>80%): Approaching limit

### Grid Visualization

Each colored cell represents tokens:
- **Blue cells**: Files (@ references)
- **Purple cells**: Symbols (functions, classes)
- **Orange cells**: Agent invocations (@general)
- **Gray cells**: Text content (pasted or tool results)
- **Green cells**: User prompt text

### Source Breakdown

Lists top sources by token count:
- **Files**: Path and token count
- **Symbols**: Name and location
- **Agents**: Invocation count
- **Text**: Type (pasted, tool, etc.)

## Configuration

Add to your `opencode.jsonc`:

```json
{
  "context": {
    "autoRefresh": 3,
    "grid": {
      "density": "detailed"
    },
    "colors": {
      "file": "primary"
    }
  }
}
```

### Options

- `autoRefresh`: false | true | number (seconds)
- `grid.density`: "compact" | "normal" | "detailed"
- `grid.columns`: 1-10 (number of columns)
- `display.topSources`: Number of sources to show (1-50)
- `export.defaultPath`: Template for export files

## Examples

### Example 1: High Context Usage

```
Context: 45.2K / 200K tokens (22.6%)

Files (8):
  src/core/index.ts        ████████████████  8,200 tokens
  src/utils/helpers.ts     ██████████░░░░░░  5,100 tokens

Symbols (15):
  processData             ████░░░░░░░░░░░░  1,240 tokens
  validateInput           ██░░░░░░░░░░░░░░    680 tokens

Agent (@general invoked 3x):
  ████░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░  4,800 tokens

User Prompt: 2,340 tokens
Text: 3,080 tokens
```

**Action**: You're using 22.6% of context. Good balance!

### Example 2: Approaching Limit

```
Context: 165K / 200K tokens (82.5%) ⚠️

Large files detected:
  src/generated/types.ts   █████████████████  45,200 tokens
  
Recommendation: Exclude generated files with @.opencodeignore
```

**Action**: Exclude large files to free up context space.

## Tips

- **Monitor during long sessions**: Long conversations accumulate context
- **Use @.opencodeignore**: Exclude build artifacts and large files
- **Refresh after changes**: Use `/context refresh` after editing files
- **Export for analysis**: Export JSON to analyze usage patterns over time

## Troubleshooting

### "Context limit unknown"

Your model doesn't report a token limit. Set a fallback in config:

```json
{
  "context": {
    "fallbackModelLimit": 100000
  }
}
```

### Slow analysis

For sessions with 1000+ messages:
- Use `grid.density: "compact"` for faster rendering
- Disable auto-refresh
- Use `/context refresh` manually when needed

### Inaccurate token counts

Token estimation has ~10% error. For precise counts:
- Use models with built-in token reporting (Claude, GPT-4)
- Avoid very large single lines (>1000 chars)
- Disable extremely long traces in tool results
```

### 9.2 Command Reference

**File:** `docs/src/pages/docs/commands.md` (add section)

```markdown
### `/context` - Context Visualization

Shows token usage breakdown by context source.

**Usage:**
- `/context` - Open interactive visualization
- `/context refresh` - Force recalculation  
- `/context export [path]` - Export JSON report

**Examples:**
```bash
/context                                    # Open viewer
/context refresh                            # Refresh data
/context export                             # Default path
/context export ./my-context.json           # Custom path
/context export ../backups/{date}.json      # With variables
```

**Configuration:**
See [Context Visualization](../context-visualization) for detailed config options.
```

### 9.3 Configuration Reference

**File:** `docs/src/pages/docs/configuration.md` (add section)

```markdown
### Context Options

All configuration under `context` key.

#### `autoRefresh`

Auto-refresh context analysis in dialog.
- `false` (default): No auto-refresh
- `true`: Refresh every 2 seconds
- `number`: Custom interval in seconds (1-10)

```json
{
  "context": {
    "autoRefresh": 3
  }
}
```

#### `grid`

Grid visualization settings.

**`density`** - Cell size in tokens:
- `"compact"`: 200 tokens/cell
- `"normal"`: 100 tokens/cell (default)
- `"detailed"`: 50 tokens/cell

**`columns`** - Number of columns (1-10, default: 3)

**`maxCells`** - Max cells to render (100-1000, default: 500)

```json
{
  "context": {
    "grid": {
      "density": "detailed",
      "columns": 4,
      "maxCells": 800
    }
  }
}
```

#### `colors`

Color mapping (references theme color keys).

```json
{
  "context": {
    "colors": {
      "file": "accent",
      "symbol": "primary",
      "agent": "secondary",
      "text": "textMuted",
      "user": "success",
      "progress": {
        "safe": "success",
        "warning": "warning",
        "danger": "error"
      }
    }
  }
}
```

#### `display`

UI display options.

```json
{
  "context": {
    "display": {
      "topSources": 10,           // Sources to show per type
      "showPercentage": true,      // Show percentages
      "showProgressBar": true,     // Show progress bar
      "showTokenCount": true       // Show token counts
    }
  }
}
```

#### `export`

Export settings.

**`defaultPath`** - Template for export files:
- Variables: `{sessionID}`, `{timestamp}`, `{date}`, `{model}`
- Default: `"./context-{sessionID}.json"`

**`format`** - `"json"` or `"yaml"`

**`includeMetadata`** - Include config and model info

```json
{
  "context": {
    "export": {
      "defaultPath": "./context/{model}/{date}/{sessionID}.json",
      "format": "json",
      "includeMetadata": true
    }
  }
}
```

#### `performance`

Performance tuning.

```json
{
  "context": {
    "performance": {
      "debounceMs": 500,           // Update debounce (100-5000)
      "maxCacheEntries": 1000,     // Cache size (10-10000)
      "cacheTTL": 300000          // Cache TTL in ms (1-60 min)
    }
  }
}
```
```

### 9.4 Inline Help

**File:** `src/command/builtin/context.md` (help text)

```markdown
# Context Command

Visualize your token usage by source.

## Usage

/context [subcommand] [args]

## Subcommands

**show** (default)
  Open interactive context visualization
  
**refresh**
  Force recalculation of context analysis
  
**export [path]**
  Export context data as JSON
  
## Examples

/context                                # Open viewer
/context refresh                        # Refresh data
/context export                         # Export to default path  
/context export ./context.json          # Custom path

## Tips

- Use in TUI for interactive visualization
- Refresh after large file changes
- Export to track context usage over time

See docs: https://opencode.ai/docs/context-visualization
```

### 9.5 API Documentation

**File:** `docs/openapi.yaml` (auto-generated, add annotations)

Add OpenAPI annotations to `/session/:sessionID/context` endpoint for automatic documentation generation.

---

## 10. Implementation Phases

### Phase 1: Core Context Analysis (Days 1-2)

**Goals:**
- Build context aggregation and token calculation
- Implement caching strategy
- Create type definitions and utilities

**Files:**
- `src/context/types.ts` ✅
- `src/context/utils.ts` ✅
- `src/context/analyzer.ts` ✅
- `src/context/token-cache.ts` ✅

**Tests:**
- `test/context/types.test.ts`
- `test/context/utils.test.ts`
- `test/context/token-cache.test.ts`

**Deliverable:** Working analyzer with tests

### Phase 2: Server Integration (Day 3)

**Goals:**
- Add command to Command.Default
- Implement command handler
- Add API endpoint

**Files:**
- `src/command/index.ts` (modify)
- `src/command/builtin/context.md` (new)
- `src/session/prompt.ts` (modify)
- `src/server/server.ts` (modify)

**Tests:**
- `test/command/context.test.ts`
- `test/session/prompt-context.test.ts`
- `test/server/context-endpoint.test.ts`

**Deliverable:** `/context` command works in CLI with toast notifications

### Phase 3: TUI Components (Days 4-5)

**Goals:**
- Build ContextDialog component
- Create visualization subcomponents
- Integrate with sync context

**Files:**
- `src/cli/cmd/tui/component/dialog-context.tsx` ✅
- `src/cli/cmd/tui/routes/context/index.tsx` ✅
- `src/cli/cmd/tui/routes/context/visualization.tsx` ✅
- `src/cli/cmd/tui/event.ts` (modify)
- `src/cli/cmd/tui/app.tsx` (modify)

**Tests:**
- `test/tui/context-dialog.test.tsx`
- `test/tui/context-visualization.test.tsx`

**Deliverable:** Interactive TUI dialog with real-time updates

### Phase 4: Polish & Configuration (Day 6)

**Goals:**
- Add configuration system
- Implement export functionality
- Add error handling and edge cases

**Files:**
- `src/config/config.ts` (modify)
- `src/context/export.ts` (new)
- Error handling in all components
- Polish UI/UX

**Tests:**
- `test/config/context-config.test.ts`
- `test/context/export.test.ts`
- E2E tests

**Deliverable:** Feature-complete with config and export

### Phase 5: Documentation & Testing (Day 7)

**Goals:**
- Write comprehensive docs
- Performance testing and optimization
- Bug fixes

**Files:**
- `docs/src/pages/docs/context-visualization.md` ✅
- `docs/src/pages/docs/commands.md` (modify)
- `docs/src/pages/docs/configuration.md` (modify)
- Performance benchmarks
- README updates

**Tests:**
- Performance tests
- E2E test suite
- Bug bash

**Deliverable:** Production-ready feature with documentation

---

## 11. Success Criteria

### 11.1 Functional Requirements

- ✅ `/context` opens interactive TUI dialog
- ✅ Shows token usage by source type (file, symbol, agent, text, user)
- ✅ Grid visualization accurately represents token distribution
- ✅ Real-time updates when messages/parts change (no manual refresh)
- ✅ `/context refresh` forces recalculation
- ✅ `/context export [path]` exports JSON report
- ✅ Configuration system respects all options
- ✅ Error handling for missing model limits, no session, etc.
- ✅ Works with existing Command infrastructure

### 11.2 Performance Requirements

- ✅ Full analysis: ≤200ms for 100-message session
- ✅ Incremental update: ≤50ms
- ✅ Grid render: ≤16ms for 500 cells
- ✅ Cache hit rate: ≥80% for typical usage
- ✅ Memory: ≤50MB for cache
- ✅ No UI lag during auto-refresh

### 11.3 Quality Requirements

- ✅ 90%+ test coverage on new code
- ✅ All tests pass in CI
- ✅ E2E tests for critical paths
- ✅ No console errors/warnings
- ✅ Follows existing code style and patterns
- ✅ Comprehensive documentation
- ✅ Accessibility: keyboard navigation works

### 11.4 User Experience Requirements

- ✅ Dialog is intuitive and responsive
- ✅ Grid visualization is easy to understand
- ✅ Color coding is consistent and accessible
- ✅ Tooltips/hover states provide details
- ✅ Export format is useful and documented
- ✅ Error messages are clear and actionable
- ✅ Performance is smooth (no jank)

---

## 12. Future Enhancements (Not in Scope)

**Post-MVP features to consider:**

1. **Historical Context Tracking**
   - Track context usage over time
   - Graph showing token accumulation
   - Identify context "hot spots"

2. **Context Optimization Suggestions**
   - AI-powered suggestions to reduce context
   - "Exclude this file" quick actions
   - Automatic summarization of old messages

3. **Tokenizer Accuracy**
   - Integrate tiktoken for all providers
   - Real-time token counting in prompt
   - Pre-submit context estimation

4. **Advanced Visualization**
   - Tree map instead of grid
   - Context usage over time graph
   - Heat map of most-used sources
   - 3D visualization (optional)

5. **Context Management**
   - Selectively exclude sources
   - Context "pruning" suggestions
   - Automatic context compression

6. **Multi-Session Context**
   - Compare context across sessions
   - Shared context between sessions
   - Context templates

**These are documented but not implemented in v1.**

---

**Total Implementation Time:** 7 days (35-40 hours)

**Risk Assessment:**
- **Low Risk:** Leverages existing infrastructure heavily
- **Medium Risk:** Performance with very large sessions (mitigated by caching)
- **Low Risk:** UI complexity (follows established TUI patterns)

**Dependencies:**
- None (purely additive feature)
- Optional: tiktoken for better accuracy (lazy-loaded)

**Rollback Plan:**
- Remove command registration from `Command.Default`
- Remove handler from `SessionPrompt.command()`
- No database migrations or breaking changes
