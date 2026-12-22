# GlassDesk

A human-in-the-loop desktop AI agent that starts with vision-guided workspace organization and scales into a multi-capability agent platform. GlassDesk captures screenshots to understand your current environment, uses a Vision-Language Model (VLM) to propose concrete actions, and—upon your approval—executes them through **Model Context Protocol (MCP)** tools.

---

## Core Concept & Workflow

1. **Observe (Screenshot Capture):** Capture the active window or full desktop on demand, via global hotkey, or on an explicit user trigger.
2. **Understand (Vision LLM):** Send the screenshot (plus lightweight metadata such as active app or target root) to a VLM to spot clutter, stray exports, duplicates, or messy project layouts.
3. **Propose (Action Plan):** Return a structured, human-readable plan of doable actions (e.g., *move PDFs to `Receipts/2026/`, group screenshots by date, archive build artifacts*).
4. **Approve (Human-in-the-Loop Gate):** Display a dry-run diff and risk tags before any mutation happens.
5. **Execute (MCP Tools):** Dispatch approved calls to MCP servers (`fs.*` first, expanding into `git.*`, `browser.*`, `notes.*`, and custom tools), then optionally verify the outcome.

---

## Key Features

* **Vision-First Workspace Organization (v0.1 Foundation):** Detects visual and structural clutter rather than relying only on file extensions.
* **Extensible MCP Capability Bus:** Built to grow from filesystem cleanup into arbitrary MCP servers, workflows, and automations.
* **Dry-Run & Diff Preview:** Shows exact source paths, destinations, rename rules, and rollback metadata prior to execution.
* **Safety Guardrails:**
  * Allowlisted workspace roots (system paths blocked by default).
  * Explicit confirmation for destructive actions (deletes, overwrites, cross-drive moves).
  * Append-only transaction ledger for one-click undo.
* **Privacy Controls:** Optional window-only capture, region redaction/blur before inference, and support for local or API-backed VLMs.

---

## Proposed Architecture

```text
+---------------------------------------------------------------+
|                        GlassDesk UI                           |
|  [Capture / Hotkey]  [Screenshot Preview]  [Action Approval]  |
+-------------------------------+-------------------------------+
                                |
                                v
+---------------------------------------------------------------+
|                     Agent Orchestrator                        |
|  - Capture Service (Screen / Window)                          |
|  - Redaction / Privacy Filter                                 |
|  - Planner (VLM structured JSON output)                       |
|  - Policy Engine (Allowlists, Dry-Run, Undo Ledger)           |
+---------------+-------------------------------+---------------+
                |                               |
                v                               v
+-------------------------------+   +---------------------------+
|     Vision LLM Provider       |   |        MCP Client         |
|  (Cloud VLM or Local VLM)     |   |  stdio / Streamable HTTP  |
+-------------------------------+   +-------------+-------------+
                                                  |
                                                  v
                                    +---------------------------+
                                    |  Capability MCP Servers   |
                                    |  - fs.* (MVP)             |
                                    |  - git.*, browser.*, ...  |
                                    +---------------------------+
```

---

## Suggested Tech Stack

* **Desktop Shell:** Tauri or Electron (global hotkeys, native screenshot APIs, system tray)
* **Backend / Orchestrator:** Python or TypeScript (Node.js)
* **Vision LLM Layer:** Provider-agnostic client supporting structured outputs (JSON Schema) for action proposals
* **Tool Protocol:** MCP SDK (starting with a workspace/filesystem server, then pluggable capability servers)
* **State & Audit Log:** SQLite or JSONL transaction log for undo/rollback

---

## Example Action Proposal (Schema)

```json
{
  "session_id": "2026-12-20T01-15-00Z",
  "summary": "Detected 14 unorganized files in Downloads and 3 duplicate screenshots on Desktop.",
  "requires_approval": true,
  "actions": [
    {
      "id": "act_1",
      "tool": "fs.create_dir",
      "params": { "path": "~/Downloads/Invoices/2026-12" },
      "risk": "low"
    },
    {
      "id": "act_2",
      "tool": "fs.move_file",
      "params": {
        "from": "~/Downloads/inv_8841.pdf",
        "to": "~/Downloads/Invoices/2026-12/inv_8841.pdf"
      },
      "risk": "low"
    }
  ]
}
```

---

## Project Structure (Draft)

```text
glassdesk/
├── apps/
│   └── desktop/               # Tray app, hotkey listener, approval UI
├── packages/
│   ├── agent-core/            # Capture, redaction, VLM planner, policy engine
│   └── mcp-fs-server/         # Initial MCP server for safe FS ops + undo log
├── capabilities/              # Future MCP integrations (git, browser, notes)
├── docs/
│   └── security-model.md
└── README.md
```

---

## Getting Started (Planned)

1. **Clone & Install:**

   ```bash
   git clone <your-repo-url>
   cd glassdesk
   ```
2. **Configure Environment:**

   ```bash
   cp .env.example .env
   # Set VLM_API_KEY (or local model endpoint) and GLASSDESK_ALLOWED_ROOTS
   ```
3. **Run MCP Server & Desktop App:**

   ```bash
   # Start in dev mode with dry-run enabled by default
   ```

---

## Roadmap & Milestones

* \[ \] **MVP (v0.1):** Manual screenshot capture, VLM action suggestions, approval modal, `fs.move_file` & `fs.create_dir` via MCP with undo log.
* \[ \] **v0.2:** Region/window redaction, workspace presets (Downloads, Design Exports, Code Repos), conflict resolution UI.
* \[ \] **v0.3:** Multi-step workspace actions + local VLM support.
* \[ \] **v0.4:** Extensible MCP capability registry (`git.*`, `browser.*`, task/note tools) and signed audit exports.