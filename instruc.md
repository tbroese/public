# Project Objective: HITL Cache-and-Replay Desktop Test Runner

We are replacing a brittle Blue Prism suite (Notepad, DOORS Classic, JT2go, and a partial Cameo flow) with a code-owned, Human-in-the-Loop (HITL) cache-and-replay test runner.

## Critical Architectural Constraints
1. **DO NOT rewrite the OS automation layer in Python.** Keep the existing C# / .NET desktop agent on the dev Citrix machine as the OS execution and UI Automation (UIA) / Win32 worker.
2. **Separate Intent from Binding.** Do NOT ask an LLM to generate or rewrite whole JSON test scripts from scratch. Store ordered step intents (`assert_window`, `hotkey`, `click_anchor`, `type_text`, `wait_ocr_or_pixel`) separately from their resolved UI bindings (`uia_attrs`, `bbox`, `template_png`, `screen_hash`).
3. **Deterministic-first execution.** Execute cached bindings with zero LLM calls whenever confidence >= 0.85. Only pause for human input (`interrupt`) or invoke a cheap fallback on cache miss or verification failure.
4. **Target UI Reference.** Model the browser workbench UI after **Playwright Trace Viewer** (`trace.playwright.dev`): dark-mode, high information density, `1px solid` hairline borders, `4px–6px` border radii, monospace tabular numbers for scores/timings, and zero decorative gradients or oversized cards.
5. **Scope Exclusion.** Do NOT build automated Citrix session launching right now (we connect manually to the instances). Focus strictly on executing tests inside the connected session.

---

## Target Architecture
- **Local Worker (Existing C# / .NET):** Exposes lightweight local primitives (`capture_window`, `find_candidates`, `click_point`, `send_keys`, `crop_region`).
- **Control Plane (FastAPI + LangGraph + SQLite):** Runs the step loop, stores checkpoints for `interrupt()` / `Command(resume=...)`, manages the workflow cache, and streams `RunEvent` updates over WebSocket.
- **Observability (Langfuse):** Optional callback wrapper on fallback steps to log `cache_hit`, selector confidence scores, and token usage.
- **Browser Workbench (React / Next.js + Tailwind CSS):** 4-region fixed-viewport (`100vh`) shell matching Playwright Trace Viewer.

---

## Execution Plan (Execute Sequentially & Verify Each Phase)

### Phase 1: Formalize the C# / .NET Worker Contract
Inspect the existing C# / .NET desktop agent codebase and ensure it exposes clean, deterministic endpoints (local HTTP or stdio) with exact DPI-aware window coordinates (`GetDpiForWindow` / `GetWindowRect`):
1. `GET /worker/window` → returns `{ hwnd, title, app_name, dpi, rect }`.
2. `POST /worker/capture` → returns window screenshot PNG + dimensions `{ width, height }`.
3. `POST /worker/candidates` → returns lightweight UIA element candidates (`role`, `name`, `automation_id`, `bbox`, `relative_path`) plus a lightweight `ui_signature` (`window_title`, `active_app`, `landmarks[]`).
4. `POST /worker/action` → executes `click_point`, `invoke_uia`, `type_text`, `hotkey`, or `assert_window` and returns post-action state.
5. `POST /worker/resolve-point` → given `(x, y)` relative to the captured screenshot, returns the underlying UIA element fingerprint and a cropped `template_png` anchor for cache storage.

*Verification:* Run a standalone smoke test against **Notepad** proving capture → candidate lookup → click/type → post-action verification without any LLM calls.

---

### Phase 2: Build the Step Schema & Replay Cache (Zero LLM Required Yet)
Create the strict data contract and SQLite/JSON replay cache so working steps never drift when another step fails:
1. Define a strict step schema supporting: `assert_window`, `hotkey`, `click_anchor`, `type_text`, `wait_ocr_or_pixel`.
2. Define a multi-attribute selector scorer weighting `role`, `accessible_name`, `app_name`, and `relative_path` (0.0–1.0 confidence).
3. Support app-specific fallback strategies:
   - **Notepad:** UIA (`role` + `name`) / hotkeys.
   - **DOORS Classic:** Window handle + menu/accelerator hotkeys + anchored template/OCR check.
   - **Cameo:** Keyboard navigation (`Ctrl+F`, `Tab`, hotkeys) + saved icon/button crops on cache miss.
   - **JT2go:** Focus window + toolbar hotkeys / relative toolbar anchors + screenshot crop verification.
4. Store `{{variable_name}}` placeholders instead of raw text values for sensitive/dynamic inputs.

*Verification:* Execute a cached Notepad flow twice in a row with zero LLM calls and verify confidence >= 0.85 on every step.

---

### Phase 3: Wire FastAPI + LangGraph Control Plane & WebSocket Stream
Build the backend orchestration layer around the worker contract:
1. Create a LangGraph `StateGraph` with nodes: `capture_state` → `lookup_cache` → (`execute_cached` | `ask_human` → `compile_and_save`).
2. Use `SqliteSaver` as the checkpointer so `interrupt()` pauses survive cleanly while waiting for a human.
3. Expose REST endpoints:
   - `POST /api/tests/run` → starts a run and returns `{ thread_id }`.
   - `POST /api/tests/{thread_id}/resume` → resumes a paused run via `Command(resume=payload)`.
   - `POST /api/tests/{thread_id}/abort` → cleanly aborts an active run.
   - `GET /api/tests` → lists saved tests with pass rate and cache-hit %.
   - `PATCH /api/steps/{step_id}/selector` → updates a saved fingerprint directly.
4. Expose `WS /ws/runs/{thread_id}` emitting typed JSON envelopes (`step_started`, `step_completed`, `hitl_interrupt`, `run_finished`) including `screenshot_url`, `bounding_box`, `confidence`, `mode` (`cached` | `llm_fallback` | `error`), and `tokens_used`.

*Verification:* Trigger a run via `curl`/`POST`, intentionally trigger a low-confidence pause, resume via `/resume` with a mock click payload, and confirm the graph completes and persists the new cache entry.

---

### Phase 4: Build the Playwright Trace Viewer–Inspired Workbench UI
Build a React/Next.js + Tailwind CSS frontend using `react-resizable-panels` (or equivalent) with a 4-region `100vh` layout:
- **Palette:** `#0F1115` canvas, `#161920` panels, `#1E222B` elevated rows, `#262B36` `1px` borders, `#10B981` cached, `#F59E0B` HITL pause, `#3B82F6` LLM fallback, `#EF4444` error.
- **Typography:** `Inter`/`Geist` (`12px–13px`) for UI, `JetBrains Mono`/`Geist Mono` (`11px–12px`, `tabular-nums`) for scores, timings, and JSON.
- **Regions:**
  1. **Top Bar (40px):** Suite/Test selector, Run/Record toggle, Variables drawer trigger, `Run` button, token/cache-hit badge.
  2. **Horizontal Timeline Scrubber (48px):** Proportional filmstrip with colored ticks (green = cached, blue = LLM, amber diamond = HITL pause, red = error).
  3. **Left Pane (260px):** `ActionsTimeline` with filter chips (`All`, `Fallbacks`, `HITL`, `Errors`) and compact `28px–32px` step rows.
  4. **Center Pane (flex-1):** `ViewportCanvas` showing screenshot, `Before` | `Action` | `After` tabs, `1.5px` bounding box overlay, and **Click-to-Teach** crosshair mode during `hitl_interrupt` with an inline bottom `HitlActionBar` (`Save to cache` & `Mask as variable` checkboxes).
  5. **Right Pane (340px):** Tabbed `InspectorPane` (`Selector` with editable attributes + confidence breakdown, `State` before/after diff, `Trace` with Langfuse deep-link).

*Verification:* Render the workbench against live WebSocket events from Phase 3 and confirm clicking on the paused screenshot sends scaled `(x, y)` coordinates to `/resume` and clears the HITL frame.

---

### Phase 5: Recreate Blue Prism Smoke Flows & Add Test Generation Hooks
1. Recreate **Notepad**, **DOORS Classic**, **JT2go**, and partial **Cameo** smoke checkpoints using the working workbench + HITL Click-to-Teach cache.
2. Add **Langfuse** tracing on fallback steps only, logging `cache_hit` (0/1) and `confidence` scores.
3. Add a lightweight `Record → YAML/JSON Template` export so verified flows can be parameterized for generating variation tests (missing file, slow modal, read-only module) without regenerating fragile selectors.

---

## Working Rules for This Session
- Work strictly one phase at a time. Pause and report verification results before moving to the next phase.
- Never overwrite working selectors in existing test definitions when fixing a single failing step.
- Commit to Git after each verified phase with a clear message.
- Keep diffs minimal and scoped to the current phase.
Quick Tip for Steering Devin Mid-Run
Since Devin uses an iterative think–act–observe loop and accepts mid-turn steering through its guide input box, if you see it start building unnecessary Playwright browser wrappers or rewriting your C# agent during Phase 1, drop a short steering message right away: "Keep the existing C#/.NET agent as-is; only add the minimal local HTTP endpoints listed in Phase 1."
