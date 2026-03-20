# Forge Studio — Web UI Design Spec

**Date:** 2026-03-21
**Status:** Draft
**Scope:** v1 — local single-user, architecture ready for future multi-user/cloud

---

## 1. Overview

Forge Studio is a unified web application that hosts multiple creative-writing optimization tools. Each tool follows the same pattern: **left input → center config/criteria → right results**. v1 ships the "Script Forge" plugin (screenplay optimization). Future plugins: Storyboard Revision, Scene/Character Prompt Generation.

### Architecture

```
forge-studio/
├── frontend/           # Next.js app (React, TypeScript, shadcn/ui)
├── server/             # FastAPI gateway
└── plugins/
    └── script-forge/   # Adapter to existing script-forge Python package
```

- **frontend/** — Next.js 14+ (App Router), TypeScript, Tailwind CSS, shadcn/ui, Recharts for charts
- **server/** — FastAPI, serves REST API, manages plugin lifecycle, streams round results via SSE
- **plugins/** — Each plugin is a Python module conforming to a `ForgePlugin` protocol

### Key Decisions

| Decision | Choice | Rationale |
|---|---|---|
| Frontend framework | Next.js (React) | Best agent code generation quality, easiest auth/cloud path |
| Backend framework | FastAPI | Already Python ecosystem, async SSE support |
| Component library | shadcn/ui + Tailwind | Free, composable, dark theme built-in |
| Chart library | Recharts | React-native, SVG-based, supports click interactions |
| Layout | Fixed 3-column | All info visible simultaneously, fits the workflow |
| Communication | REST + SSE | REST for CRUD, SSE for streaming round results |
| v1 deployment | Local only | `forge-studio start` launches both server + frontend |

---

## 2. UI Layout

### 2.1 Top Bar (48px)

| Element | Position | Behavior |
|---|---|---|
| Logo "Forge Studio" | Left | Static |
| Plugin tabs | Left, after logo | "剧本优化" (active), "分镜修改", "场景提示词" (greyed if no plugin) |
| Status indicator | Right | Idle / "Running · Round 5/10" with pulsing dot |

### 2.2 Left Panel — Input (30% width)

- **File upload zone** — Drag-and-drop or click to upload `.docx` file
- **File badge** — Shows filename, size, remove button after upload
- **Textarea** — Editable text preview of the uploaded screenplay. Backend parses docx → text on upload, user can edit before running. This is the canonical input.
- **Behavior:** Upload replaces textarea content. Manual edits are preserved until next upload.

### 2.3 Center Panel — Config (22% width)

**Top section: Criteria**
- Upload zone for `.docx` / `.md` criteria file (smaller)
- Textarea for criteria text (editable, same as left panel pattern)

**Separator line**

**Bottom section: Parameters**

| Parameter | Control | Default | Options |
|---|---|---|---|
| Model | Dropdown | Sonnet | Sonnet, Opus, Haiku |
| Rounds | Number input | 10 | 1–100 |
| Reasoning Effort | Dropdown | Medium | Low, Medium, High |
| Mode | Dropdown | Auto | Auto, Macro, Micro |
| Keep Threshold | Number input | 1 | 0–10 |

**Start/Stop button** — Full-width, green "▶ START" / red "⏹ STOP" toggle

### 2.4 Right Panel — Results (48% width)

#### 2.4.1 Score Summary Cards (top)

Three metric cards in a row:
- **当前总分** — Large number, green
- **累计提升** — Delta from baseline, yellow with +/- sign
- **轮次** — "Current / Max", blue

#### 2.4.2 Trend Chart (middle)

**Layout:** Left 2/3 = line chart, Right 1/3 = dimension bar chart

**Line chart (Recharts `AreaChart`):**
- X-axis: Round numbers (R1, R2, ...)
- Y-axis: Total score
- Area fill with gradient (teal, 30% opacity)
- Data points colored by status: green (keep), red (discard), yellow (running)
- **Click interaction:** Clicking a data point updates the right-side dimension bar chart to show that round's scores. Active point gets a highlight ring.
- Horizontal dashed grid lines for reference

**Dimension bar chart (right side):**
- One horizontal bar per scoring dimension
- Bar fill shows current score, dashed vertical line shows initial (baseline) score
- Color: green if improved from baseline, yellow if weakest dimension
- Label: dimension name (left), score "N/M" (right)
- Header: "Round N 维度分数" (updates on point click)
- Default: shows latest completed round

#### 2.4.3 Round Timeline (bottom, scrollable)

Vertical list of round cards, newest first:

**Round card (collapsed):**
- Left border color: green (keep), red (discard), yellow (running)
- Content: Round number | Status badge | Target dimension + focus | Delta (+N / -N)

**Round card (expanded, on click):**
- Description of what was modified and why
- Dimension score tags showing before→after for changed dimensions

---

## 3. Plugin Architecture

### 3.1 ForgePlugin Protocol

```python
from typing import Protocol, AsyncIterator

class RoundResult:
    """Emitted after each optimization round."""
    round_number: int
    status: str          # "keep" | "discard" | "error"
    total_before: int
    total_after: int
    delta: int
    target_dimension: str
    description: str
    scores_before: dict[str, int]
    scores_after: dict[str, int]
    max_total: int

class ForgePlugin(Protocol):
    name: str            # e.g. "script-forge"
    display_name: str    # e.g. "剧本优化"

    async def initialize(self, input_text: str, criteria_text: str, config: dict) -> dict:
        """Set up workspace, return initial state (e.g. sequence info)."""
        ...

    async def run(self, config: dict) -> AsyncIterator[RoundResult]:
        """Run optimization loop, yielding results per round."""
        ...

    async def stop(self) -> None:
        """Gracefully stop the running loop."""
        ...

    async def get_current_text(self) -> str:
        """Return current optimized text (for left panel live update)."""
        ...

    async def export(self) -> bytes:
        """Export result as docx bytes."""
        ...
```

### 3.2 Script-Forge Plugin

The v1 plugin wraps the existing `script-forge` Python package:

- `initialize()` — Creates a temp workspace, writes input text to a temp docx, calls `split_screenplay()`, `derive_all()`, `git_init()`
- `run()` — Calls `run_loop()` in a background thread, wraps each round's `ExperimentRecord` into `RoundResult`, yields via async queue
- `stop()` — Sets a stop flag that the loop checks between rounds
- `get_current_text()` — Reads and concatenates `sequences/*.md` from workspace
- `export()` — Calls `export_to_docx()`, returns bytes

---

## 4. API Design

### 4.1 REST Endpoints

```
POST   /api/plugins/{name}/init     — Upload input + criteria text, get session ID
POST   /api/plugins/{name}/run      — Start optimization (returns immediately)
POST   /api/plugins/{name}/stop     — Stop running loop
GET    /api/plugins/{name}/status   — Get current state
GET    /api/plugins/{name}/text     — Get current optimized text
GET    /api/plugins/{name}/export   — Download result docx
GET    /api/plugins/{name}/stream   — SSE stream of round results
DELETE /api/plugins/{name}/session  — Clean up workspace
```

### 4.2 SSE Event Format

```
event: round
data: {"round_number": 5, "status": "keep", "total_before": 74, "total_after": 78, "delta": 4, "target_dimension": "对白质量", "description": "...", "scores_before": {...}, "scores_after": {...}, "max_total": 100}

event: complete
data: {"total_rounds": 10, "final_score": 82, "total_improvement": 16}

event: error
data: {"message": "Claude CLI not found", "round": 6}
```

### 4.3 File Upload

`POST /api/upload` — Multipart form upload for `.docx` files. Returns extracted text.

```json
{"text": "第一集 死神来了\n\n场景一：殡仪馆 · 夜\n...", "filename": "screenplay.docx", "size_kb": 156}
```

---

## 5. Frontend Structure

```
frontend/
├── app/
│   ├── layout.tsx              # Root layout with TopBar
│   ├── page.tsx                # Redirect to default plugin
│   └── [plugin]/
│       └── page.tsx            # Plugin workspace page
├── components/
│   ├── top-bar.tsx             # Logo + plugin tabs + status
│   ├── input-panel.tsx         # Left: upload + textarea
│   ├── config-panel.tsx        # Center: criteria + params + start/stop
│   ├── results-panel.tsx       # Right: scores + chart + timeline
│   ├── score-cards.tsx         # Three metric cards
│   ├── trend-chart.tsx         # Recharts area chart + dimension bars
│   ├── round-timeline.tsx      # Round card list
│   └── file-upload.tsx         # Drag-and-drop upload zone
├── hooks/
│   ├── use-sse.ts              # SSE connection hook
│   └── use-plugin.ts           # Plugin state management
├── lib/
│   └── api.ts                  # API client functions
└── types/
    └── index.ts                # Shared TypeScript types
```

### State Management

Use React context + `useReducer` for plugin state. No external state library needed for v1.

```typescript
interface PluginState {
  status: 'idle' | 'initializing' | 'running' | 'complete' | 'error';
  inputText: string;
  criteriaText: string;
  config: PluginConfig;
  rounds: RoundResult[];
  baselineScores: Record<string, number> | null;
  selectedRound: number | null;  // For chart click interaction
  currentRound: number;
  maxRounds: number;
}
```

---

## 6. Data Flow

```
User uploads .docx
  → POST /api/upload → returns text
  → Frontend displays text in left panel textarea

User edits criteria + sets config, clicks START
  → POST /api/plugins/script-forge/init {input_text, criteria_text, config}
  → Returns {session_id, sequences: [...]}
  → POST /api/plugins/script-forge/run {session_id}
  → Frontend connects to GET /api/plugins/script-forge/stream?session={id}

Each round completes
  → SSE event: round result
  → Frontend appends to rounds[], updates chart + timeline + score cards
  → If user clicks a chart data point → selectedRound updates → dimension bars re-render

User clicks STOP
  → POST /api/plugins/script-forge/stop
  → SSE event: complete

User clicks Export
  → GET /api/plugins/script-forge/export → downloads .docx
```

---

## 7. Startup

v1 is local-only. Single command to start everything:

```bash
forge-studio start [--port 3000]
```

This:
1. Starts FastAPI server on port 8000 (or configurable)
2. Starts Next.js dev server on port 3000
3. Opens browser to `http://localhost:3000`

For production build: `forge-studio build` bundles Next.js static export, FastAPI serves it directly from a single port.

---

## 8. Project Setup

```toml
# pyproject.toml (root)
[project]
name = "forge-studio"
dependencies = [
    "fastapi>=0.110",
    "uvicorn>=0.29",
    "python-multipart>=0.0.9",
    "script-forge>=0.1.0",       # local dependency
]

[project.scripts]
forge-studio = "forge_studio.cli:app"
```

```json
// frontend/package.json
{
  "dependencies": {
    "next": "^14",
    "react": "^18",
    "recharts": "^2",
    "@radix-ui/react-*": "latest",
    "tailwindcss": "^3",
    "class-variance-authority": "latest",
    "lucide-react": "latest"
  }
}
```

---

## 9. Scope Boundaries

### v1 In Scope
- Script-Forge plugin only (other tabs visible but disabled)
- Fixed 3-column layout
- File upload + textarea editing for input and criteria
- 5 config parameters (model, rounds, reasoning effort, mode, keep threshold)
- Real-time SSE streaming of round results
- Interactive trend chart (click point → dimension breakdown)
- Expandable round timeline
- Export to docx
- Local-only, single user

### v1 Out of Scope
- Storyboard / Scene-prompt plugins (tab placeholders only)
- Multi-user auth / login
- Cloud deployment
- Database (state lives in script-forge workspace on disk)
- Live left-panel text update during run (v2 — show modified sequences in real-time)
- Undo/redo for text edits
- Dark/light theme toggle (dark only for v1)
- Internationalization
- Mobile responsive layout

---

## 10. Testing Strategy

### Backend
- Unit tests: Plugin protocol compliance, API endpoint responses, SSE event format
- Integration test: Full init → run 1 round → stop → export flow with MockBackend

### Frontend
- Component tests: Each panel renders correctly with mock data
- Hook tests: `use-sse` correctly parses SSE events, reconnects on error
- E2E (Playwright): Upload file → configure → start → wait for 1 round result → verify chart updates → stop → export

---

## 11. Error Handling

| Error | Handling |
|---|---|
| Claude CLI not found | SSE error event, frontend shows alert banner, suggests installing Claude |
| Upload non-docx file | Frontend validation, reject before upload |
| Backend crash mid-round | SSE connection drops, frontend shows "Connection lost, retrying..." with auto-reconnect |
| Score parsing failure | Round marked as "error" status, timeline shows error card, loop continues |
| Workspace lock conflict | API returns 409 Conflict, frontend shows "Another session is running" |
