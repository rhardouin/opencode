# `/context` Command Implementation Plan

This plan synthesizes the best architectural decisions from **Kimi Plan v2** (native reuse of `Session.getUsage`) and the detailed data/UX verification strategy from **Claude Plan v2**.

## 1. Goal Description

Implement a `/context` command in the TUI to visualize token usage.
- **Problem**: Users have no visibility into how their context window is being consumed (files vs messages vs tools).
- **Solution**: A modal dialog showing a "defrag-style" grid visualization of token usage, powered by the application's native accounting logic.

> [!IMPORTANT]
> This plan serves as the **Executive Summary** and **Implementation Checklist**.
> For detailed engineering specifications (types, error handling, edge cases), strictly refer to **[Kimi Plan v2](kimi__context_command_specs-2.md)**.


## 2. Architecture

### 2.1 Core Philosophy: "Native & Two-Tier"
We reject checking separate "token counting" libraries. Instead, we use:
1.  **Tier 1 (Authoritative)**: Use `Session.getUsage()` (from `src/session/index.ts`) for all high-level numbers (Total, Input, Output, Cache). This guarantees our numbers **exactly match** billing/logging.
2.  **Tier 2 (Visualization)**: Use `Token.estimate()` (4 chars/token heuristic) *only* to calculate the relative proportions of individual files/messages for the grid display. These estimates are normalized to sum up to the Tier 1 limits.

### 2.2 Data Flow
```mermaid
graph TD
    A[User types /context] --> B[Intercept in prompt/index.tsx]
    B --> C[Open DialogContext]
    C --> D[ContextAccounting.compute]
    D --> E{Get Usage}
    E -->|Tier 1| F[Session.getUsage]
    E -->|Tier 2| G[Scan Message Parts]
    G --> H[Token.estimate]
    F & H --> I[ContextBreakdown Object]
    I --> J[Render ContextGrid]
```

## 3. Implementation Details

### 3.1 New Modules

#### [NEW] `src/context/types.ts`
Shared interfaces for the visualization layer.
```typescript
export interface ContextSource {
    id: string; // part ID or file path
    type: "system" | "user" | "assistant" | "file" | "tool" | "reasoning";
    label: string;
    tokens: number; // Normalized estimate
    rawEstimate: number; // Raw heuristic
}

export interface ContextBreakdown {
    actual: { input: number; output: number; total: number; limit: number };
    sources: ContextSource[];
    // ...
}
```

#### [NEW] `src/context/accounting.ts`
The specific logic to bridge `Session` data with the Visualization.
- **Dependencies**: `Session.getUsage`, `MessageV2`, `Token.estimate`.
- **Functions**:
    - `compute(sessionID)`: Fetches messages, calls `Session.getUsage` for the truth, then scans parts to build the `sources` array.
    - `getOrCompute(...)`: Adds a simple memory cache (LRU) to prevent scanning massive histories on every keystroke.

#### [NEW] `src/cli/cmd/tui/component/context-grid.tsx`
The visual component.
- Renders the "cell grid" (like Kimi/Claude v2 designs).
- Uses `createMemo` to cheaply recalculate cells when window size changes.
- **Visuals**:
    - `█` (files)
    - `░` (empty space)
    - `▒` (system prompt)

### 3.2 Modified Files

#### [MODIFY] `src/config/config.ts`
Add configuration for colors and grid preferences.
```typescript
context: z.object({
  autoRefresh: z.boolean().default(false),
  grid: z.object({
    width: z.number().optional(), // Auto if undefined
    density: z.enum(["compact", "comfortable"]).default("compact"),
  }),
})
```

#### [MODIFY] `src/cli/cmd/tui/component/prompt/autocomplete.tsx`
Register the slash command so it appears in the popup.

#### [MODIFY] `src/session/prompt.ts`
Intercept the command to prevent sending "/context" to the LLM.

## 4. Verification Plan

### 4.1 Automated Tests
- **Unit Tests (`src/context/accounting.test.ts`)**:
    - Mock `Session.getUsage` returning 1000 tokens.
    - Create a fake session with 1 text message (500 chars).
    - Assert `compute()` returns exactly 1000 tokens total, with the message source allocated ~125 tokens (normalized).
- **Grid Layout Tests**:
    - Verify grid cells generate correctly for 0%, 50%, and 100% usage.

### 4.2 Manual Verification
1.  **Accuracy Check**: Open a session, run `/context`. Compare numbers to the debug logs/billing view.
2.  **Reactive Check**: Keep dialog open, send a message in another window/tab (if possible) or wait for a background tool to finish. Verify the grid updates (via `BusEvent`).
3.  **Stress Test**: Load a large session (50+ files). Ensure `/context` opens in <200ms.
