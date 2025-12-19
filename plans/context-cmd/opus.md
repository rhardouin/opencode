# `/context` Command Implementation Plan (Claude Opus 4.5)

## Overview

Add a new `/context` command to opencode that provides detailed visualization of context window usage in the TUI. The command displays a grid-based breakdown of all context sources (messages, files, system prompts, tool outputs, cached content) within a modal dialog.

**Key Design Decisions:**
- Uses **actual API token counts** from `MessageV2.Assistant.tokens` where available (accurate)
- Falls back to **4-chars/token heuristic** for content breakdown estimates
- Displays as **modal dialog overlay** (like `/help`, `/status`)
- Shows **full breakdown**: system prompts, messages, files, tool I/O, reasoning, cached content

---

## 1. Architecture

### 1.1 Integration with Existing Infrastructure

```
┌─────────────────────────────────────────────────────────────────┐
│                        /context Command                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                   │
│  autocomplete.tsx ──► dialog-command.tsx ──► ContextDialog       │
│       (slash cmd)        (cmd registry)        (modal view)      │
│                                                                   │
│  ┌─────────────────┐    ┌─────────────────┐    ┌──────────────┐ │
│  │   useSync()     │───►│ ContextAccounting│───►│ ContextGrid  │ │
│  │ (message data)  │    │  (compute/cache) │    │ (visualize)  │ │
│  └─────────────────┘    └─────────────────┘    └──────────────┘ │
│                                                                   │
│  Data Sources:                                                    │
│  • sync.data.message[sessionID] → MessageV2.WithParts[]          │
│  • MessageV2.Assistant.tokens → actual API token counts          │
│  • sync.data.provider[].models[].limit.context → model limit     │
│  • SystemPrompt.* → system prompt content for estimation         │
│                                                                   │
└─────────────────────────────────────────────────────────────────┘
```

### 1.2 Token Data Strategy

**Two-tier approach:**

| Layer | Source | Accuracy | Use Case |
|-------|--------|----------|----------|
| **Actual** | `MessageV2.Assistant.tokens` | 100% | Total usage, percentage, warnings |
| **Estimated** | `Token.estimate()` (4 chars/token) | ~80% | Per-source breakdown, grid coloring |

The actual API tokens tell us the real usage. The estimates break it down by source for visualization.

### 1.3 Data Flow

```
Session Messages
      │
      ▼
┌─────────────────────────────────────────┐
│         ContextAccounting.compute()      │
├─────────────────────────────────────────┤
│ 1. Get actual tokens from last assistant │
│    message: msg.tokens.input/output/etc  │
│                                          │
│ 2. Estimate breakdown by scanning parts: │
│    - System prompt → estimate size       │
│    - User text parts → estimate          │
│    - File attachments → estimate         │
│    - Tool inputs → estimate              │
│    - Tool outputs → estimate             │
│    - Reasoning → estimate                │
│                                          │
│ 3. Normalize estimates to match actual   │
│    total (scaling factor)                │
│                                          │
│ 4. Cache result with invalidation key    │
└─────────────────────────────────────────┘
      │
      ▼
   ContextBreakdown
      │
      ▼
┌─────────────────────────────────────────┐
│           ContextGrid.render()           │
├─────────────────────────────────────────┤
│ Map sources → grid cells → colors        │
└─────────────────────────────────────────┘
```

---

## 2. Module & File Structure

### 2.1 New Files to Create

| File | Purpose | LOC Est. |
|------|---------|----------|
| `packages/opencode/src/context/accounting.ts` | Context scanning, token estimation, caching, export | ~300 |
| `packages/opencode/src/cli/cmd/tui/component/dialog-context.tsx` | Modal dialog wrapper with header/footer/keybinds | ~200 |
| `packages/opencode/src/cli/cmd/tui/component/context-grid.tsx` | Grid visualization with legend | ~250 |

### 2.2 Files to Modify

| File | Changes | Lines Affected |
|------|---------|----------------|
| `packages/opencode/src/cli/cmd/tui/component/prompt/autocomplete.tsx` | Add `/context` slash command entries | ~20 |
| `packages/opencode/src/cli/cmd/tui/routes/session/index.tsx` | Register `context.*` commands | ~30 |
| `packages/opencode/src/cli/cmd/tui/app.tsx` | Add global `context.show` command | ~10 |
| `packages/opencode/src/util/token.ts` | Add `estimatePart()` and `estimateSystemPrompt()` | ~50 |
| `packages/opencode/src/config/config.ts` | Add context config schema | ~25 |

---

## 3. Data Structures

### 3.1 Context Source Types

```typescript
// packages/opencode/src/context/accounting.ts

export namespace ContextAccounting {
  export type SourceCategory =
    | "system_prompt"      // Provider prompt + env + custom rules
    | "user_message"       // User text input
    | "assistant_message"  // Assistant text output
    | "file_attachment"    // Files attached by user (@file)
    | "tool_input"         // Tool call arguments
    | "tool_output"        // Tool results (not compacted)
    | "tool_output_compacted" // Tool results (compacted/pruned)
    | "reasoning"          // Extended thinking content
    | "cache_read"         // Prompt cache (read)
    | "cache_write"        // Prompt cache (write)

  export interface ContextSource {
    id: string
    category: SourceCategory
    label: string              // Human-readable label
    estimatedTokens: number    // Heuristic estimate
    messageID?: string         // Link to message if applicable
    partID?: string            // Link to part if applicable
    truncated?: boolean        // If content was truncated in estimation
  }

  export interface CategorySummary {
    tokens: number
    count: number
    percentage: number
    color: string              // Theme color key
  }

  export interface ContextBreakdown {
    // Actual API token counts (authoritative)
    actual: {
      input: number
      output: number
      reasoning: number
      cache: { read: number; write: number }
      total: number
    }

    // Model context limit
    limit: number
    limitKnown: boolean

    // Usage metrics
    usedPercentage: number
    remainingTokens: number

    // Breakdown by source (estimated, normalized to actual)
    sources: ContextSource[]
    categories: Record<SourceCategory, CategorySummary>

    // Warnings
    warnings: ContextWarning[]

    // Metadata
    sessionID: string
    messageCount: number
    lastMessageID: string
    lastUpdated: number
  }

  export interface ContextWarning {
    level: "info" | "warning" | "critical"
    code: string
    message: string
  }
}
```

### 3.2 Grid Model

```typescript
// packages/opencode/src/cli/cmd/tui/component/context-grid.tsx

export interface GridCell {
  index: number
  category: ContextAccounting.SourceCategory | "empty"
  sourceID?: string
}

export interface GridDimensions {
  width: number           // Cells per row
  height: number          // Number of rows
  totalCells: number      // Total grid cells
  tokensPerCell: number   // Tokens represented by each cell
  filledCells: number     // Cells representing used context
}
```

---

## 4. UI Design

### 4.1 Dialog Layout (ASCII Mockup)

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                              Context Usage                                    │
│                         125,432 / 200,000 (63%)                              │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                               │
│  ████████████████████████████████████████████████████████████░░░░░░░░░░░░░░  │
│  ████████████████████████████████████████████████████████████░░░░░░░░░░░░░░  │
│  ████████████████████████████████████████████████████████████░░░░░░░░░░░░░░  │
│  ██████████████████████████████████████████░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░  │
│                                                                               │
│  Legend:                                                                      │
│  ■ System      ■ User       ■ Assistant   ■ Files                            │
│  ■ Tool In     ■ Tool Out   ■ Reasoning   ░ Available                        │
│                                                                               │
├──────────────────────────────────────────────────────────────────────────────┤
│  BREAKDOWN                                         TOKENS        %           │
│  ─────────────────────────────────────────────────────────────────           │
│  System Prompt                                     12,450      9.9%          │
│  User Messages (8)                                  3,200      2.6%          │
│  Assistant Messages (7)                            45,320     36.1%          │
│  File Attachments (3)                              18,500     14.8%          │
│  Tool Inputs (42)                                   8,200      6.5%          │
│  Tool Outputs (38)                                 35,762     28.5%          │
│  Reasoning                                          2,000      1.6%          │
│  ─────────────────────────────────────────────────────────────────           │
│  Cache: 45,000 read / 12,000 write                                           │
│                                                                               │
├──────────────────────────────────────────────────────────────────────────────┤
│  ⚠ Warning: 63% context used. Consider using /compact if conversation grows. │
├──────────────────────────────────────────────────────────────────────────────┤
│  [r] Refresh    [e] Export    [Esc] Close                                    │
└──────────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Warning Thresholds

| Threshold | Level | Message |
|-----------|-------|---------|
| < 50% | None | - |
| 50-75% | Info | "Context is filling up. Tool outputs will be pruned automatically." |
| 75-90% | Warning | "Consider using /compact to summarize the conversation." |
| > 90% | Critical | "Context nearly full. Compaction recommended to continue." |

### 4.3 Color Mapping

```typescript
const CATEGORY_COLORS: Record<SourceCategory, keyof Theme> = {
  system_prompt: "info",
  user_message: "primary",
  assistant_message: "secondary",
  file_attachment: "accent",
  tool_input: "warning",
  tool_output: "success",
  tool_output_compacted: "border",    // Dimmed
  reasoning: "textMuted",
  cache_read: "info",
  cache_write: "warning",
}
```

---

## 5. Function Signatures

### 5.1 Context Accounting Module

```typescript
// packages/opencode/src/context/accounting.ts

import { MessageV2 } from "@/session/message-v2"
import { Provider } from "@/provider/provider"
import { Token } from "@/util/token"

export namespace ContextAccounting {
  // Main computation function
  export function compute(input: {
    sessionID: string
    messages: MessageV2.WithParts[]
    model: Provider.Model
    systemPromptContent?: string[]  // From SystemPrompt.* functions
  }): ContextBreakdown

  // Get from cache or compute
  export function getOrCompute(
    sessionID: string,
    messages: MessageV2.WithParts[],
    model: Provider.Model
  ): ContextBreakdown

  // Force refresh (invalidates cache)
  export function refresh(sessionID: string): Promise<ContextBreakdown>

  // Check if cache is stale
  export function isCacheValid(
    sessionID: string,
    messageCount: number,
    lastMessageID: string
  ): boolean

  // Clear cache for session
  export function invalidateCache(sessionID: string): void

  // Export functions
  export function exportJSON(breakdown: ContextBreakdown): string
  export function exportCSV(breakdown: ContextBreakdown): string
  export function exportMarkdown(breakdown: ContextBreakdown): string

  export async function exportToFile(
    breakdown: ContextBreakdown,
    filePath: string
  ): Promise<void>

  // Warning generation
  export function generateWarnings(breakdown: ContextBreakdown): ContextWarning[]
}
```

### 5.2 Token Estimation Extensions

```typescript
// packages/opencode/src/util/token.ts

export namespace Token {
  // Existing
  export function estimate(input: string): number

  // New: Estimate tokens for a message part
  export function estimatePart(part: MessageV2.Part): {
    category: ContextAccounting.SourceCategory
    tokens: number
  }

  // New: Estimate system prompt size
  export function estimateSystemPrompt(content: string[]): number

  // New: Get actual tokens from assistant message
  export function getActualTokens(msg: MessageV2.Assistant): {
    input: number
    output: number
    reasoning: number
    cache: { read: number; write: number }
    total: number
  }
}
```

### 5.3 Grid Component

```typescript
// packages/opencode/src/cli/cmd/tui/component/context-grid.tsx

import { ContextAccounting } from "@/context/accounting"

export interface ContextGridProps {
  breakdown: ContextAccounting.ContextBreakdown
  maxWidth?: number   // Default: terminal width - padding
  maxHeight?: number  // Default: 6 rows
}

export function ContextGrid(props: ContextGridProps): JSX.Element

// Compute grid dimensions based on context size
export function computeGridDimensions(
  breakdown: ContextAccounting.ContextBreakdown,
  maxWidth: number,
  maxHeight: number
): GridDimensions

// Generate grid cells from breakdown
export function generateGridCells(
  breakdown: ContextAccounting.ContextBreakdown,
  dimensions: GridDimensions
): GridCell[][]
```

### 5.4 Dialog Component

```typescript
// packages/opencode/src/cli/cmd/tui/component/dialog-context.tsx

export interface ContextDialogProps {
  sessionID: string
  onClose: () => void
}

export function ContextDialog(props: ContextDialogProps): JSX.Element

// Sub-components
function ContextHeader(props: { breakdown: ContextBreakdown }): JSX.Element
function ContextLegend(props: { categories: CategorySummary[] }): JSX.Element
function ContextBreakdownList(props: { breakdown: ContextBreakdown }): JSX.Element
function ContextWarnings(props: { warnings: ContextWarning[] }): JSX.Element
function ContextFooter(props: { onRefresh: () => void; onExport: () => void }): JSX.Element
```

---

## 6. Algorithms

### 6.1 Context Computation Algorithm

```typescript
function compute(input: ComputeInput): ContextBreakdown {
  const { messages, model, systemPromptContent } = input

  // 1. Get actual token counts from last assistant message
  const lastAssistant = messages
    .filter(m => m.info.role === "assistant")
    .findLast(m => m.info.tokens.output > 0)

  const actual = lastAssistant ? {
    input: lastAssistant.info.tokens.input,
    output: lastAssistant.info.tokens.output,
    reasoning: lastAssistant.info.tokens.reasoning,
    cache: lastAssistant.info.tokens.cache,
    total: lastAssistant.info.tokens.input +
           lastAssistant.info.tokens.output +
           lastAssistant.info.tokens.reasoning +
           lastAssistant.info.tokens.cache.read
  } : { input: 0, output: 0, reasoning: 0, cache: { read: 0, write: 0 }, total: 0 }

  // 2. Estimate breakdown by source
  const sources: ContextSource[] = []
  let totalEstimated = 0

  // System prompt
  if (systemPromptContent) {
    const est = Token.estimateSystemPrompt(systemPromptContent)
    sources.push({ id: 'system', category: 'system_prompt', label: 'System Prompt', estimatedTokens: est })
    totalEstimated += est
  }

  // Messages and parts
  for (const msg of messages) {
    for (const part of msg.parts) {
      const { category, tokens } = Token.estimatePart(part)
      sources.push({
        id: part.id,
        category,
        label: getLabelForPart(part),
        estimatedTokens: tokens,
        messageID: msg.info.id,
        partID: part.id,
      })
      totalEstimated += tokens
    }
  }

  // 3. Normalize estimates to match actual input tokens
  // This ensures the grid accurately reflects real usage
  const scaleFactor = totalEstimated > 0 ? actual.input / totalEstimated : 1
  for (const source of sources) {
    source.estimatedTokens = Math.round(source.estimatedTokens * scaleFactor)
  }

  // 4. Aggregate by category
  const categories = aggregateByCategory(sources)

  // 5. Calculate usage metrics
  const limit = model.limit.context || 200_000  // Default fallback
  const usedPercentage = limit > 0 ? (actual.total / limit) * 100 : 0
  const remainingTokens = Math.max(0, limit - actual.total)

  // 6. Generate warnings
  const warnings = generateWarnings({ usedPercentage, limit, actual })

  return {
    actual,
    limit,
    limitKnown: model.limit.context > 0,
    usedPercentage,
    remainingTokens,
    sources,
    categories,
    warnings,
    sessionID: input.sessionID,
    messageCount: messages.length,
    lastMessageID: lastAssistant?.info.id ?? '',
    lastUpdated: Date.now(),
  }
}
```

### 6.2 Grid Cell Generation

```typescript
function generateGridCells(
  breakdown: ContextBreakdown,
  dimensions: GridDimensions
): GridCell[][] {
  const { width, height, tokensPerCell, filledCells } = dimensions
  const grid: GridCell[][] = []

  // Sort sources by visual order (system first, then chronological)
  const orderedSources = sortSourcesForDisplay(breakdown.sources)

  let cellIndex = 0
  let sourceIndex = 0
  let tokensInCurrentSource = 0

  for (let row = 0; row < height; row++) {
    const rowCells: GridCell[] = []

    for (let col = 0; col < width; col++) {
      if (cellIndex >= filledCells) {
        // Empty cell (remaining context)
        rowCells.push({ index: cellIndex, category: 'empty' })
      } else {
        // Find which source this cell belongs to
        while (sourceIndex < orderedSources.length) {
          const source = orderedSources[sourceIndex]
          const sourceCells = Math.ceil(source.estimatedTokens / tokensPerCell)

          if (tokensInCurrentSource < sourceCells) {
            rowCells.push({
              index: cellIndex,
              category: source.category,
              sourceID: source.id,
            })
            tokensInCurrentSource++
            break
          } else {
            sourceIndex++
            tokensInCurrentSource = 0
          }
        }
      }
      cellIndex++
    }
    grid.push(rowCells)
  }

  return grid
}
```

---

## 7. Command Interface

### 7.1 Slash Commands

Add to `autocomplete.tsx`:

```typescript
{
  display: "/context",
  description: "show context usage breakdown",
  onSelect: () => command.trigger("context.show"),
},
{
  display: "/context refresh",
  aliases: ["/ctx refresh"],
  description: "refresh context breakdown",
  onSelect: () => command.trigger("context.refresh"),
},
{
  display: "/context export",
  aliases: ["/ctx export"],
  description: "export context breakdown to file",
  onSelect: () => command.trigger("context.export"),
},
```

### 7.2 Command Registration

Add to `session/index.tsx`:

```typescript
command.register(() => [
  {
    title: "Show Context",
    value: "context.show",
    keybind: "context_show",
    category: "session",
    onSelect: (dialog) => {
      if (!route.sessionID) {
        toast.show({ variant: "warning", message: "No active session" })
        return
      }
      dialog.setSize("large")
      dialog.replace(<ContextDialog sessionID={route.sessionID} onClose={() => dialog.clear()} />)
    },
  },
  {
    title: "Refresh Context",
    value: "context.refresh",
    category: "session",
    onSelect: async () => {
      if (!route.sessionID) return
      await ContextAccounting.refresh(route.sessionID)
      toast.show({ variant: "info", message: "Context refreshed" })
    },
  },
  {
    title: "Export Context",
    value: "context.export",
    category: "session",
    onSelect: async () => {
      if (!route.sessionID) return
      const breakdown = ContextAccounting.getOrCompute(route.sessionID, messages(), model)
      const path = `./context-${Date.now()}.json`
      await ContextAccounting.exportToFile(breakdown, path)
      toast.show({ variant: "success", message: `Exported to ${path}` })
    },
  },
])
```

---

## 8. Configuration

### 8.1 Config Schema

Add to `config.ts`:

```typescript
context: z.object({
  // Warning thresholds (percentage)
  warningThreshold: z.number().min(0).max(100).default(75),
  criticalThreshold: z.number().min(0).max(100).default(90),

  // Grid display
  grid: z.object({
    maxWidth: z.number().min(20).max(120).default(76),
    maxHeight: z.number().min(2).max(20).default(6),
    cellChar: z.string().length(1).default("█"),
    emptyChar: z.string().length(1).default("░"),
  }).default({}),

  // Export defaults
  export: z.object({
    format: z.enum(["json", "csv", "md"]).default("json"),
    directory: z.string().default("."),
    includeSourceDetails: z.boolean().default(true),
  }).default({}),

  // Auto-refresh in dialog (0 = disabled)
  autoRefreshMs: z.number().min(0).max(60000).default(0),
}).default({})
```

### 8.2 Default Keybinds

```typescript
{
  "context_show": "ctrl+shift+c",  // Global: open context dialog
  // Dialog-local keybinds handled in component
}
```

---

## 9. Error Handling

### 9.1 Error Cases

| Scenario | Detection | Handling |
|----------|-----------|----------|
| No active session | `!route.sessionID` | Toast: "No active session" |
| No messages | `messages.length === 0` | Show empty state in dialog |
| Unknown model limit | `model.limit.context === 0` | Show tokens without %, use 200K default for grid |
| Token estimation fails | `try/catch` in `estimatePart` | Return 0, log warning, continue |
| Export write fails | `try/catch` in `exportToFile` | Toast error message |
| Large session (>1000 msgs) | Message count check | Show loading indicator, process in chunks |

### 9.2 Empty State UI

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                              Context Usage                                    │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                               │
│                                                                               │
│                    Start a conversation to see context usage                  │
│                                                                               │
│                                                                               │
├──────────────────────────────────────────────────────────────────────────────┤
│  [Esc] Close                                                                  │
└──────────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Performance

### 10.1 Caching Strategy

```typescript
// In-memory LRU cache
const cache = new Map<string, {
  breakdown: ContextBreakdown
  messageCount: number
  lastMessageID: string
  computedAt: number
}>()

const MAX_CACHE_SIZE = 10  // Keep last 10 sessions
const CACHE_TTL_MS = 30_000  // 30 seconds

function isCacheValid(sessionID: string, currentMsgCount: number, lastMsgID: string): boolean {
  const entry = cache.get(sessionID)
  if (!entry) return false
  if (Date.now() - entry.computedAt > CACHE_TTL_MS) return false
  if (entry.messageCount !== currentMsgCount) return false
  if (entry.lastMessageID !== lastMsgID) return false
  return true
}
```

### 10.2 Performance Budgets

| Operation | Budget | Strategy |
|-----------|--------|----------|
| `compute()` | < 50ms | Simple char/4 heuristic, no external tokenizer |
| Grid render | < 16ms | Pre-computed cells, `createMemo()` for derived values |
| Dialog open | < 100ms | Cache hit path, lazy system prompt estimation |
| Export JSON | < 10ms | Direct serialization |
| Export CSV/MD | < 50ms | Simple string building |

### 10.3 Large Session Handling

For sessions with >500 messages:
- Show loading indicator
- Process in batches of 50 messages
- Yield to event loop between batches
- Update progress indicator

---

## 11. Testing Plan

### 11.1 Unit Tests

**File**: `packages/opencode/src/context/accounting.test.ts`

```typescript
describe("ContextAccounting", () => {
  describe("compute", () => {
    it("returns zero for empty session")
    it("uses actual tokens from last assistant message")
    it("estimates system prompt tokens correctly")
    it("categorizes user text parts as user_message")
    it("categorizes assistant text parts as assistant_message")
    it("categorizes file parts as file_attachment")
    it("categorizes tool inputs correctly")
    it("categorizes completed tool outputs correctly")
    it("marks compacted tool outputs as tool_output_compacted")
    it("categorizes reasoning parts correctly")
    it("normalizes estimates to match actual total")
    it("calculates usage percentage correctly")
    it("handles unknown model limit with fallback")
  })

  describe("generateWarnings", () => {
    it("returns no warnings below 50%")
    it("returns info warning at 50-75%")
    it("returns warning at 75-90%")
    it("returns critical warning above 90%")
    it("warns when model limit is unknown")
  })

  describe("cache", () => {
    it("returns cached result when valid")
    it("invalidates cache when message count changes")
    it("invalidates cache when last message ID changes")
    it("invalidates cache after TTL expires")
    it("evicts oldest entries when cache is full")
  })

  describe("export", () => {
    it("exports valid JSON")
    it("exports CSV with correct columns")
    it("exports readable markdown")
    it("writes to file successfully")
    it("handles write errors gracefully")
  })
})
```

### 11.2 Component Tests

**File**: `packages/opencode/src/cli/cmd/tui/component/context-grid.test.tsx`

```typescript
describe("ContextGrid", () => {
  it("renders correct number of cells")
  it("fills cells proportionally to token counts")
  it("uses correct colors for each category")
  it("renders empty cells for remaining context")
  it("handles empty breakdown gracefully")
  it("respects maxWidth and maxHeight props")
})

describe("ContextDialog", () => {
  it("displays header with usage percentage")
  it("shows breakdown list with all categories")
  it("displays warnings when applicable")
  it("handles r key for refresh")
  it("handles e key for export")
  it("handles Esc key for close")
  it("shows empty state for new session")
})
```

### 11.3 Integration Tests

**File**: `packages/opencode/src/context/accounting.integration.test.ts`

```typescript
describe("Context Integration", () => {
  it("computes breakdown for real session with multiple messages")
  it("handles session with large file attachments")
  it("handles session with many tool calls")
  it("handles compacted session correctly")
  it("export files can be parsed back")
})
```

### 11.4 CLI Behavior Tests

```typescript
describe("/context command", () => {
  it("opens dialog when session is active")
  it("shows toast when no session")
  it("/context refresh updates display")
  it("/context export creates file")
})
```

---

## 12. Documentation

### 12.1 Files to Update

| File | Changes |
|------|---------|
| `README.md` | Add `/context` to command list |
| `docs/commands.md` | Full command reference |
| `docs/configuration.md` | Add context config section |

### 12.2 New Documentation

**File**: `docs/context-visualization.md`

Contents:
1. Overview - What is context and why it matters
2. Using `/context` - Opening and navigating the dialog
3. Understanding the grid - What colors mean
4. Reading the breakdown - Category explanations
5. Warnings and thresholds - When to compact
6. Exporting data - Formats and use cases
7. Configuration options - Customizing behavior
8. Troubleshooting - Common issues

### 12.3 Assets to Create

| Asset | Purpose |
|-------|---------|
| `docs/images/context-dialog.png` | Screenshot of full dialog |
| `docs/images/context-grid-detail.png` | Annotated grid explanation |
| `docs/samples/context-export.json` | Example JSON export |
| `docs/samples/context-export.md` | Example markdown export |

---

## 13. Implementation Phases

### Phase 1: Core Accounting Module
1. Create `context/accounting.ts` with `ContextBreakdown` types
2. Implement `compute()` function with token estimation
3. Implement caching logic
4. Add `Token.estimatePart()` to `util/token.ts`
5. Add unit tests

### Phase 2: Grid Visualization
1. Create `context-grid.tsx` with `GridCell` types
2. Implement `computeGridDimensions()` and `generateGridCells()`
3. Implement grid rendering with theme colors
4. Add component tests

### Phase 3: Dialog Component
1. Create `dialog-context.tsx` with full layout
2. Implement header, breakdown list, warnings, footer
3. Add keybind handling (r, e, Esc)
4. Add component tests

### Phase 4: Command Integration
1. Register `/context` in `autocomplete.tsx`
2. Register `context.*` commands in `session/index.tsx`
3. Add keybind to `app.tsx`
4. Add CLI behavior tests

### Phase 5: Export & Config
1. Implement `exportJSON`, `exportCSV`, `exportMarkdown`
2. Implement `exportToFile`
3. Add config schema to `config.ts`
4. Add integration tests

### Phase 6: Polish & Documentation
1. Add empty state UI
2. Add loading indicator for large sessions
3. Performance optimization
4. Write documentation
5. Create screenshots

---

## 14. Critical Files Reference

### Files to Create
- `packages/opencode/src/context/accounting.ts` - Core accounting logic
- `packages/opencode/src/cli/cmd/tui/component/dialog-context.tsx` - Dialog UI
- `packages/opencode/src/cli/cmd/tui/component/context-grid.tsx` - Grid visualization

### Files to Modify
- `packages/opencode/src/cli/cmd/tui/component/prompt/autocomplete.tsx:207-356` - Slash commands
- `packages/opencode/src/cli/cmd/tui/routes/session/index.tsx:241-300` - Command registration
- `packages/opencode/src/cli/cmd/tui/app.tsx:238-424` - Global keybind
- `packages/opencode/src/util/token.ts:1-7` - Token estimation
- `packages/opencode/src/config/config.ts` - Config schema

### Reference Files (for patterns)
- `packages/opencode/src/cli/cmd/tui/ui/dialog.tsx` - Dialog component pattern
- `packages/opencode/src/cli/cmd/tui/ui/toast.tsx` - Toast notification pattern
- `packages/opencode/src/cli/cmd/tui/routes/session/sidebar.tsx:39-49` - Existing context calculation
- `packages/opencode/src/session/compaction.ts:33-41` - Overflow detection
- `packages/opencode/src/session/system.ts` - System prompt generation
- `packages/opencode/src/cli/cmd/stats.ts:222-288` - ASCII rendering pattern

---

## Appendix: Plan Comparison & Grading

### Comparison with Final Implementation Plan

| Aspect | Claude Plan (This) | Final Plan |
|--------|-------------------|------------|
| **Length** | ~950 lines, comprehensive | ~100 lines, concise |
| **Philosophy** | Detailed implementation spec | High-level architecture synthesis |
| **Approach** | Bottom-up (all details) | Top-down (key decisions only) |

### Detailed Scores

| Category | Claude Plan | Final Plan |
|----------|-------------|------------|
| Architecture | A | A- |
| Data Structures | A+ | B |
| UI/UX Design | A+ | C |
| Algorithms | A+ | B- |
| Performance | A | B |
| Testing | A | B+ |
| Configuration | A | B- |
| Documentation | A | D |
| Implementation Phases | A | F |
| Codebase Integration | A- | B+ |
| **Overall GPA** | **A (3.9)** | **B- (2.7)** |

### Key Insights from Final Plan

The Final Plan correctly identified using `Session.getUsage()` as the native source for Tier 1 token data, which is architecturally superior to reading directly from `MessageV2.Assistant.tokens`. This plan should be updated to incorporate that insight.

### Recommendation

Merge the `Session.getUsage()` insight from Final Plan into this plan's Section 1.2 Token Data Strategy.
