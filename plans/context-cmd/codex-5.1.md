# `/context` Command Implementation Plan

## 1. Architecture
1.1 Built‑in command integration  
- Add `/context`, `/context refresh`, `/context export` as first‑class builtins (TUI palette + slash autocomplete + CLI subcommand) that are intercepted locally; they must not hit the LLM prompt path.  
- Extend server API with dedicated endpoints under `/session/:sessionID/context*` and emit new Bus events (`context.updated`, `context.error`) so TUI stays in sync via existing SSE subscription.  
- Keep a thin SDK surface (generated) that the TUI provider calls; command palette triggers SDK instead of invoking prompt transport.

1.2 Context data layer  
- Introduce a `ContextUsage` service that owns session-scoped accounting state, consumes `MessageV2.Event.*` (message/part updates/removals, session delete), and exposes `get/refresh/export/invalidate`.  
- `ContextAnalyzer` transforms `MessageV2` parts into typed sources (text/reasoning/file/symbol/agent/system/tool/user/other), extracts tokenizable strings, and aggregates counts.  
- `ContextCache` provides per-part token caches and per-session snapshot caches (with TTL + LRU bounds) to avoid repeated tokenization and full recomputes.

1.3 TUI grid view  
- Add a dialog-style view mounted in the session route that renders: header (totals vs model limit), token grid, legend/table, and footer hints.  
- `ContextUsageProvider` (Solid context) wraps SDK calls, tracks loading/stale/error state per session, subscribes to `context.updated` SSE, and exposes derived grid cells.  
- Grid rendering is pure/derived (no IO) and respects density/colors from config; must remain cheap for frequent updates.

## 2. Module & File Additions
2.1 New files (core)  
- `packages/opencode/src/context/types.ts`: shared enums/interfaces (`ContextSourceType`, `ContextSource`, `ContextSnapshot`, `ContextTotals`, `ContextGridCell`, flags such as `approximate`, `truncated`, `unsupported`).  
- `packages/opencode/src/context/tokenizer.ts`: tokenizer facade `countTokens(text, model?): TokenCountResult` with model-specific path (if available) and heuristic fallback (~chars/4) and `hashText(text)` helper.  
- `packages/opencode/src/context/cache.ts`: TTL+LRU caches with APIs `getTokens(key)`, `setTokens(key, value)`, `getSnapshot(sessionID, modelKey)`, `setSnapshot(...)`, `invalidate(sessionID)`; configurable limits.  
- `packages/opencode/src/context/analyzer.ts`: `analyze({ sessionID, model, force?, previousSnapshot? }): Promise<ContextSnapshot>` that streams messages, maps parts→sources, tokenizes, aggregates, and returns snapshot metadata.  
- `packages/opencode/src/context/grid.ts`: pure helper `buildGrid(snapshot, cfg): { cells, columns, rows, percent }` to map totals to cells respecting density/overflow.  
- `packages/opencode/src/context/export.ts`: `exportSnapshot({ snapshot, path?, format }): Promise<{ path; payload }>` for json/md serialization.  
- `packages/opencode/src/context/index.ts`: `ContextUsage` namespace exposing `get`, `refresh`, `export`, `onMessageEvent`, and publishing Bus events.

2.2 New files (TUI)  
- `packages/opencode/src/cli/cmd/tui/context/context-usage.tsx`: Solid provider hooking SDK, caching per-session snapshots, exposing `state`, `load`, `refresh`, `export`, and listening to SSE.  
- `packages/opencode/src/cli/cmd/tui/routes/session/dialog-context.tsx`: dialog shell wiring header/grid/legend and action buttons.  
- `packages/opencode/src/cli/cmd/tui/routes/session/context-header.tsx`, `context-grid.tsx`, `context-legend.tsx`: focused render pieces with responsive layout.  
- `packages/opencode/src/cli/cmd/context.ts` (optional CLI surface) exposing `opencode context [refresh|export]` for headless usage.

2.3 Existing files to modify  
- `packages/opencode/src/server/server.ts`: add routes `GET /session/:sessionID/context`, `POST /session/:sessionID/context/refresh`, `POST /session/:sessionID/context/export`; wire validators + OpenAPI schemas + error responses.  
- `packages/opencode/src/cli/cmd/tui/app.tsx`: wrap with `ContextUsageProvider`; attach SSE listener for `context.updated/context.error`.  
- `packages/opencode/src/cli/cmd/tui/routes/session/index.tsx`: register command palette entries (open/refresh/export), mount dialog, and handle toast feedback.  
- `packages/opencode/src/cli/cmd/tui/component/prompt/autocomplete.tsx`: add slash completions for `/context`, `/context refresh`, `/context export`.  
- `packages/opencode/src/cli/cmd/tui/component/prompt/index.tsx`: intercept `/context*` submissions before LLM send; delegate to context handler (no message creation).  
- `packages/opencode/src/cli/cmd/tui/event.ts`: add typed event(s) if needed (or reuse `CommandExecute`) to trigger context actions.  
- `packages/opencode/src/config/config.ts`: extend schema with `context` settings and defaults; plumb to runtime config.  
- `packages/opencode/src/session/message-v2.ts`: only export helper to derive tokenizable text per part if needed (no shape changes).  
- `packages/opencode/src/cli/cmd/export.ts` (if CLI surface added): route to new SDK endpoints.  
- `packages/opencode/src/sdk` (generated): regenerate after server changes to surface context endpoints/events.

2.4 Key function signatures & boundaries  
- `ContextUsage.get({ sessionID, model?, force? }): Promise<ContextSnapshot>`  
- `ContextUsage.refresh({ sessionID, model? }): Promise<ContextSnapshot>` (forces recompute + cache update)  
- `ContextUsage.export({ sessionID, path?, format? }): Promise<{ path: string; snapshot: ContextSnapshot }>`  
- `ContextAnalyzer.analyze({ sessionID, model?, previousSnapshot? }): Promise<ContextSnapshot>`  
- `Tokenizer.countTokens(text, model?): { tokens: number; method: "model" | "estimate"; hash: string }`  
- `ContextGrid.build(snapshot, cfg): { cells: ContextGridCell[]; columns: number; rows: number; percent: number }`  
- TUI provider state: `{ status: "idle" | "loading" | "ready" | "error"; snapshot?: ContextSnapshot; stale: boolean; error?: string }` with methods `load(sessionID)`, `refresh(sessionID)`, `export(sessionID, path?, format?)`.

## 3. Algorithms & Data Flows
3.1 Context source scanning pipeline  
- Trigger: explicit `/context` or `/context refresh`, auto-refresh on Bus events (`message.updated`, `message.part.updated/removed`, `session.deleted`).  
- Model resolution: prefer last assistant message `assistant.model` metadata; else current UI-selected model; else config default; extract `limit.context` for utilization.  
- Fetch: stream `MessageV2` history via `MessageV2.stream(sessionID)` (or cached from `Session.messages`) to avoid full-array load.  
- Source extraction rules:  
  - Text/reasoning parts: use part text (skip `ignored`), mark `approximate` if fallback used.  
  - File/symbol parts: prefer `source.text.value`; if absent and mime text, optionally read file from `url` gated by size limit; fallback to zero with `unsupported`.  
  - Agent parts: tokenize `source.value` when present.  
  - System/tool metadata: optionally include assistant system prompts from message metadata if needed; tag as `system`/`tool`.  
  - Deduplicate sources by `{type, identifier}` (path for file/symbol, name for agent, message+part for text) and accumulate tokens.  
- Aggregation: sum tokens per source, compute totals (input/output/reasoning if present), compute percent vs limit (null-safe), sort sources by tokens desc, stamp `lastUpdated`, `stale=false`.  
- Emit: persist snapshot to cache and publish Bus `context.updated` with `{ sessionID, totals, percent, limitKnown: boolean, approximate: boolean }`.

3.2 Token accounting, caching, incremental recompute  
- Token cache key: `sha256(modelKey + ":" + partID + ":" + contentHash)`; value includes `tokens`, `method`, `approximate`, `truncated`.  
- Snapshot cache: map `[sessionID][modelKey] -> ContextSnapshot`; mark `stale` on relevant Bus events; lazily recompute on next `get` unless `auto_refresh=false`.  
- Incremental recompute: if previous snapshot present, only reprocess changed/removed parts and adjust aggregates instead of full scan; fall back to full scan on errors or missing data.  
- Guardrails: configurable max bytes read per part (e.g., 512 KB) and max tokens per part (e.g., 200k); set `truncated` flag when enforced.  
- Fallback estimation: `ceil(len/4)`; carry `approximate=true` into UI/export.

3.3 Grid rendering model  
- Inputs: `totalTokens`, `limit?`, `sources[]`, `tokensPerCell`, `maxColumns/maxRows`, `colorMap`.  
- Cell count: if `limit` known, `ceil(limit / tokensPerCell)` else `ceil(totalTokens / tokensPerCell)`; enforce at least one row; if rows exceed `maxRows`, cap and add `overflow` indicator.  
- Mapping: iterate sources by tokens desc; fill cells with remaining tokens; partial cells allowed; store `sourceId/sourceType/color/state`.  
- Overflow: when `totalTokens > limit`, mark excess cells `state="over"` for styling; percent capped at 200% for display.  
- Legend: derive unique source types present; show per-source tokens and flags (`~` for approximate, `!` for truncated/unsupported).

3.4 Data propagation to UI  
- TUI provider loads snapshot via SDK, stores in context, and subscribes to `context.updated` to refresh state when server recomputes (auto-refresh).  
- Dialog components subscribe to provider; re-render when `snapshot.lastUpdated` or `stale` changes; show spinners during `loading` and badges for `stale/approximate/limit-unknown`.

## 4. Command Interface
- `/context`: open dialog; if cached snapshot fresh → render; if stale and `auto_refresh=true` → trigger refresh then render when ready; otherwise show last snapshot with `stale` badge. Errors: no active session → toast + keep prompt; missing snapshot due to empty history → show “no context yet”.  
- `/context refresh`: force recompute (bypass snapshot cache, but token cache still used unless `force` flag is true); show spinner and replace snapshot on success; on failure, retain old snapshot and show toast.  
- `/context export [path?] [--format md|json]`: export latest snapshot (refresh first if stale unless `auto_refresh=false` and user declines). Default path `${worktree}/.opencode/context/<sessionID>.json`. On success show toast with path; on failure (bad path, no snapshot, IO error) show error and do not create partial file.  
- CLI parity (if `opencode context` added): `opencode context [--refresh] [--export path --format md|json] --session <id?>`; prints summary table or writes file; exit non-zero on errors.

## 5. Configuration Design
- Add `context` block to config schema:  
  - `auto_refresh`: boolean | number (ms throttle). Default `true` (on Bus events) with 2s debounce.  
  - `grid`: `{ tokens_per_cell: number; max_columns?: number; max_rows?: number }` default `256`, `max_columns` derived from terminal width when unset.  
  - `colors`: partial map `{ file, symbol, agent, text, reasoning, system, tool, user, other, overflow }` using theme tokens or hex; fallback palette provided.  
  - `export`: `{ directory?: string; format?: "json" | "md"; include_sources?: boolean }` defaults `.opencode/context`, `json`, include sources=true.  
  - `tokenizer`: `{ prefer_model?: boolean; fallback_ratio?: number; max_bytes?: number; max_tokens?: number }` to tune heuristics/guardrails.  
- Surface config through TUI provider (for grid + badges) and server analyzer (for tokenizer/auto-refresh).

## 6. Error Handling
- Missing model limit: set `limit=null`, percent=`null`, render badge “limit unknown”; export includes `limit:null`.  
- No active session: slash handler/palette short-circuits with toast and preserves prompt text.  
- Tokenizer fallback/unsupported content: mark `approximate` or `unsupported` on sources; UI legend shows indicators; export preserves flags.  
- Export path errors: check writability before write; on failure return clear error; do not leave temp files.  
- SSE disconnect: provider marks state `stale` and shows notice; manual refresh still works.  
- Session deleted while dialog open: close dialog, navigate home, toast info.  
- Invalid session/model ids in server routes: respond 404/400 with structured error; TUI shows toast.

## 7. Performance Strategy
- Token cache + snapshot cache with size caps (e.g., 5k token entries, 200 snapshots) and TTL (e.g., 5m) to bound memory.  
- Avoid re-reading large files: cache file hash by path+mtime; reuse token count when unchanged; stream files and truncate at `max_bytes`.  
- Incremental recompute for changed parts only; fall back to full recompute when prior snapshot missing or invalid.  
- TUI rendering O(cells); cap cells via `max_rows` and density; memoize derived grid so only updates on snapshot change.  
- Debounce auto-refresh to avoid thrash during bursty message updates.

## 8. Testing Plan
- Unit tests (`packages/opencode/test/context/*.test.ts`):  
  - Tokenizer: model vs fallback paths, hash stability, truncation flags, guardrails.  
  - Cache: eviction on TTL/size, invalidate on session events.  
  - Analyzer: grouping per part type, ignored/synthetic handling, approximate flags, truncation behavior.  
  - Grid: tokens→cells mapping, overflow styling, unknown limit behavior.  
- Integration tests:  
  - Server routes: happy/404/400 paths, refresh bypass cache, export writes file and respects default directory.  
  - Bus events: `context.updated` emitted after refresh and on message updates (mock Storage/MessageV2).  
  - TUI (headless renderer): dialog open, stale badge, refresh spinner, legend indicators for approximate/overflow.  
- CLI behavior: slash interception doesn’t send prompt; `opencode context --refresh` forces recompute; export path handling (relative vs absolute).

## 9. Documentation Plan
- Update `packages/opencode/README.md` with `/context` command description and config snippet.  
- Update TUI help (`packages/opencode/src/cli/cmd/tui/ui/dialog-help.tsx`) if it enumerates commands.  
- Add docs page/section in `packages/docs` (commands/how-to) covering usage, config keys, sample grid screenshot/ASCII, and approximate-count note.  
- Regenerate OpenAPI + SDK docs after adding routes; mention need to regenerate `@opencode-ai/sdk/v2`.  
- Add sample export JSON/MD snippet in docs or `specs/` for reference.
