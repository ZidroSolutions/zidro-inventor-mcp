<p align="center">
  <img src="assets/01_overview.png" alt="Zidro Solutions PRO — Native Autodesk Inventor MCP Server & AI CAD Automation" width="100%" />
</p>

<h1 align="center">Zidro Inventor MCP — Native Autodesk® Inventor® MCP Server</h1>

<p align="center">
  <strong>Connect Claude, Cursor, Antigravity, Codex, Windsurf, Kiro & VS Code directly to Autodesk® Inventor® 2026–2027 over local MCP — with 25 native CAD tools, Background Inventor Mode, Zidro Rewind version history, and zero token markup.</strong>
</p>

<p align="center">
  <a href="https://zidrosolutions.com"><img src="https://img.shields.io/badge/Website-zidrosolutions.com-0A66C2?style=flat-square" alt="Website" /></a>
  <a href="https://zidrosolutions.com/download"><img src="https://img.shields.io/badge/Free%20Trial-14%20Days%20(No%20Card)-2EA043?style=flat-square" alt="14-Day Free Trial" /></a>
  <img src="https://img.shields.io/badge/Autodesk%20Inventor-2026%20%7C%202027%20(x64)-F9A825?style=flat-square" alt="Inventor 2026 & 2027" />
  <img src="https://img.shields.io/badge/MCP%20Tools-25%20Native%20CAD%20Tools-7C3AED?style=flat-square" alt="25 MCP Tools" />
  <img src="https://img.shields.io/badge/Execution-100%25%20Local%20(127.0.0.1)-111827?style=flat-square" alt="100% Local" />
</p>

---

## Why Zidro Inventor MCP?

Most "AI CAD" tools generate static cloud meshes (`.stl`/`.step`) with no feature tree, no constraints, and no connection to your engineering standards.

**Zidro Solutions PRO** embeds a native **.NET 8 (x64) Model Context Protocol (MCP) server** directly inside **Autodesk® Inventor® 2026 and 2027**. Your AI coding or desktop client drives real, native Inventor `.ipt`, `.iam`, `.idw`, and `.dwg` documents on your local Windows workstation:

- **Zero Token Markup (Bring Your Own AI Subscription):** Plug in the AI tools you already pay for — **Antigravity, Cursor, Claude Desktop, Claude Code, OpenAI Codex, Kiro, Windsurf, or VS Code (Copilot)** — in **1 click**.
- **25 Native CAD Tools:** Inspect geometry, modify parameters, run transactional iLogic/API builds, insert real **ISO/DIN/PN/ANSI Content Center** fasteners, run 3D interference checks, generate calibrated 2D drawings, and batch-export production packages.
- **Smart Plan Gate & Background Inventor Mode:** Review and approve AI execution checklists before changes run, and offload long 3D modeling or 2D drawing jobs to an **isolated Background Inventor instance** while you keep modeling undisturbed.
- **Zidro Rewind (Local Version History & 3D Diff):** Automatic local snapshots before AI edits, 1-click transactional rollback of single parts or full assemblies, and 3D Diff Highlight inside Inventor — no Vault/PDM required.
- **100% Local & Private:** Your `.ipt`, `.iam`, `.idw`, and `.dwg` files never leave your computer. The MCP server binds strictly to loopback (`127.0.0.1`) with a locally generated 192-bit bearer token and DNS-rebinding protection.

---

## Live Showcase (Built Inside Autodesk Inventor 2026)

| 32-Part OHV 141 Engine + AI Manager | Calibrated 2D Engineering Drawing (`.zidroprofile`) |
| :---: | :---: |
| ![OHV 141 Engine in Inventor AI Manager](assets/02_ohv141_ai_manager.png) | ![Calibrated 2D Drawing in Inventor](assets/03_calibrated_2d_drawing.png) |
| **Zidro Rewind (Local Version History & 3D Diff)** | **Export Hub (PDF Book + TOC, DXF, STEP, BOM & ZIP)** |
| ![Zidro Rewind Version History](assets/04_zidro_rewind.png) | ![Zidro Export Hub](assets/05_export_hub.png) |

---

## Quick Setup (60 Seconds)

### 1. Install Zidro Solutions PRO
Download and run the lightweight per-user installer (no admin rights required):
- **Download (14-Day Free Trial, no credit card):** https://zidrosolutions.com/download
- **Documentation & Quickstart Videos:** https://zidrosolutions.com/documentation

Open **Autodesk Inventor 2026 or 2027** → if prompted by the *Add-in Manager Security Alert*, uncheck **Block**, check **Loaded/Unloaded** and **Load Automatically**, and click **OK**. Open any `.ipt`/`.iam` file, switch to the **Zidro PRO** tab, and click **Start 14-Day Free Trial**.

### 2. 1-Click MCP Auto-Connect (Recommended)
Open **Zidro PRO → Application Settings → AI**, choose **External AI App (MCP)** (or **Both**), and click **Auto-Connect All** (or connect a specific client). Zidro automatically backs up existing configs (`.zidro.bak`) and injects only the `zidro-inventor` entry for:

| AI Client | Config Path (Auto-Managed) | Transport |
| :--- | :--- | :--- |
| **Antigravity** | `~/.gemini/config/mcp_config.json` | Streamable HTTP (`url`) |
| **Cursor** | `~/.cursor/mcp.json` | Streamable HTTP (`url`) |
| **Claude Code** | `~/.claude.json` | Streamable HTTP (`type: "http"`) |
| **Claude Desktop** | `%APPDATA%\Claude\claude_desktop_config.json` | `mcp-remote` bridge |
| **OpenAI Codex** | `~/.codex/config.toml` | Streamable HTTP (`[mcp_servers.zidro-inventor]`) |
| **Kiro** | `~/.kiro/settings/mcp.json` | Streamable HTTP (`url`) |
| **Windsurf** | `~/.codeium/windsurf/mcp_config.json` | Streamable HTTP (`serverUrl`) |
| **VS Code (Copilot)** | `%APPDATA%\Code\User\mcp.json` | Streamable HTTP (`servers`, `type: "http"`) |

Reload MCP in your AI client and run `zidro_ping` to verify live connectivity.

---

## Manual MCP Configuration

Default local endpoint (token is generated locally inside **Zidro Settings → AI → MCP**):

```text
http://127.0.0.1:47391/mcp/<YOUR_LOCAL_TOKEN>
```

<details>
<summary><strong>Antigravity / Cursor / Kiro (JSON)</strong></summary>

```json
{
  "mcpServers": {
    "zidro-inventor": {
      "url": "http://127.0.0.1:47391/mcp/<YOUR_LOCAL_TOKEN>"
    }
  }
}
```
</details>

<details>
<summary><strong>Claude Code (CLI one-liner)</strong></summary>

```bash
claude mcp add --transport http zidro-inventor http://127.0.0.1:47391/mcp/<YOUR_LOCAL_TOKEN>
```
</details>

<details>
<summary><strong>Claude Desktop (JSON via mcp-remote)</strong></summary>

```json
{
  "mcpServers": {
    "zidro-inventor": {
      "command": "cmd",
      "args": [
        "/c",
        "npx",
        "-y",
        "mcp-remote",
        "http://127.0.0.1:47391/mcp/<YOUR_LOCAL_TOKEN>"
      ]
    }
  }
}
```
</details>

<details>
<summary><strong>OpenAI Codex (TOML — <code>~/.codex/config.toml</code>)</strong></summary>

```toml
[mcp_servers.zidro-inventor]
url = "http://127.0.0.1:47391/mcp/<YOUR_LOCAL_TOKEN>"
```
</details>

<details>
<summary><strong>VS Code (<code>%APPDATA%\Code\User\mcp.json</code>)</strong></summary>

```json
{
  "servers": {
    "zidro-inventor": {
      "type": "http",
      "url": "http://127.0.0.1:47391/mcp/<YOUR_LOCAL_TOKEN>"
    }
  }
}
```
</details>

<details>
<summary><strong>Windsurf (<code>~/.codeium/windsurf/mcp_config.json</code>)</strong></summary>

```json
{
  "mcpServers": {
    "zidro-inventor": {
      "serverUrl": "http://127.0.0.1:47391/mcp/<YOUR_LOCAL_TOKEN>"
    }
  }
}
```
</details>

---

## Available MCP Tools (25 Native CAD Tools)

> Full parameter tables and schema details: see **[docs/TOOLS.md](docs/TOOLS.md)**.

### 1. Connection, Planning & Execution Control (5 tools)
| Tool | Description |
| :--- | :--- |
| `zidro_ping` | Instant zero-queue health check verifying live MCP connectivity, port, execution mode, and queue depth. |
| `zidro_get_status` | Returns Inventor version, active document, open documents, license status, theme/language, and active plan/Rewind state. |
| `zidro_plan_tasks` | Publishes live engineering checklists to Inventor's AI Manager and requests user approval via Smart Plan Gate (`Start in Inventor` vs `Start in Background`). |
| `zidro_set_execution_mode` | Queries or requests switching between `foreground` and isolated `background` Inventor execution. |
| `zidro_get_guide` | Returns copy-pasteable engineering cookbooks & API schemas (`ilogic`, `zpart`, `drawings`, `assembly`, `all`). |

### 2. Inspection, Diagnostics & Visual Verification (5 tools)
| Tool | Description |
| :--- | :--- |
| `inventor_inspect_model` | Reads exact model facts: `overview`, `features`, `sketches`, `sketch_health`, `parameters`, `iproperties`, `holes`, `assembly_tree`, `constraints`, `occurrences_detailed`. |
| `inventor_inspect_api` | Queries live `.NET` reflection over `Autodesk.Inventor.Interop.dll`, installed Material/Appearance libraries, and native Inventor Thread Tables (ISO Metric, TR, UNC/UNF, Pipe). |
| `inventor_check_interference` | Runs Inventor's native 3D interference/collision analysis on assemblies and returns colliding pairs, overlap volumes (mm³), and centroids (with optional `ignore_threaded`). |
| `zidro_capture_screenshot` | Captures high-res 3D/2D viewport screenshots with custom `camera`, `up_axis`, `eye_mm`/`target_mm`, `crop_view`, `region_sheet_mm`, and `zoom_factor`. |
| `zidro_record` | Native Windows Media Foundation H.264 `.mp4` recorder for Inventor viewport animations and kinematic reviews. |

### 3. Document & Model Automation (6 tools)
| Tool | Description |
| :--- | :--- |
| `inventor_new_document` | Creates a new metric Part (`.ipt`), Assembly (`.iam`), or Drawing (`.idw`/`.dwg`) and optionally saves it in one call. |
| `inventor_open_document` | Opens any `.ipt`, `.iam`, `.idw`, or `.dwg` by absolute file path (visible or background). |
| `inventor_save_or_close` | Saves, saves-as, closes, or safely batch-saves AI-modified documents (always skipping read-only library files). |
| `inventor_set_parameter` | Fast direct parameter expression update + model rebuild with zero VB compilation overhead. |
| `inventor_model_actions` | Fast tree & viewport operations: `find_parts`, `audit_model`, `select`, `highlight`, `zoom`, `hide`, `show`, `isolate`, `show_all`, `suppress`, `unsuppress`. |
| `inventor_run_ilogic` | Executes VB.NET / iLogic inside an undoable Inventor transaction with automatic semantic MODEL DIFF (and optional synchronized `.mp4` animation recording). |

### 4. Standard Parts & Read-Only Company Libraries (2 tools)
| Tool | Description |
| :--- | :--- |
| `inventor_content_center` | Searches and places real ISO / DIN / PN / ANSI Content Center bolts, screws, nuts, washers, bearings, keys, circlips, and pins with cached instant search and batch placement. |
| `inventor_company_library` | Searches and inserts company/project library components (`.ipt`, `.iam`, `.step`) mounted strictly **Read-Only** for AI safety. |

### 5. 2D Technical Drawings & Batch Production Exports (2 tools)
| Tool | Description |
| :--- | :--- |
| `zidro_draw_2d` | Deterministic 2D Technical Drawing Engine with **51 commands** (views, sections, details, tolerances, GD&T, surface finish, `simplify_gear`, Parts Lists, balloons, batch mode) respecting your calibrated `.zidroprofile` company templates. |
| `zidro_export_hub` | One-click batch release package generator: loose PDFs, merged **PDF Drawing Book** (with Table of Contents & watermark), sheet-metal flat-pattern DXFs, STEP, DWG, STL, Excel/CSV BOMs, `.zip` archives, and pre-flight missing/outdated 2D drawing audits. |

### 6. Zidro Rewind Version History & ZPart Configurators (5 tools)
| Tool | Description |
| :--- | :--- |
| `zidro_history` | Lists local Zidro Rewind snapshots (`v1`, `v2`, `v3`...) for a file or project with timestamps, authors, and change summaries. |
| `zidro_diff` | Computes compact semantic CAD diffs between Rewind versions (features, parameters, mass/bbox delta, constraints, drawing views/dims). |
| `zidro_restore` | Atomically rolls back a part or entire assembly with dependencies to any saved Rewind snapshot. |
| `zidro_zpart_inspect` | Inspects ZPart / ZAssembly no-code parametric configurator metadata on `.ipt`/`.iam` files. |
| `zidro_zpart_edit` | Builds, validates, and compiles visual no-code ZPart configurators (sliders, dropdowns, Excel variant tables, Part Number formulas). |

---

## Example Engineering Prompts

See **[docs/PROMPTS.md](docs/PROMPTS.md)** for 12 complete copy-pasteable engineering workflows. A few quick favorites:

- **Inspect & Audit an Assembly:**
  > *"Inspect the active Inventor assembly, run a 3D interference check ignoring properly seated threads, list any underconstrained components, and capture an isometric screenshot highlighting colliding parts."*
- **Insert Real ISO Content Center Hardware:**
  > *"Find the 6 M8 counterbored holes on the mounting flange, search Inventor Content Center for ISO 4762 M8x25 socket head cap screws and ISO 7089 M8 washers, and place them seated flush with zero interference."*
- **Generate a Calibrated 2D Manufacturing Drawing in the Background:**
  > *"Switch to Background Mode and create a complete 2D manufacturing drawing for `BilletBrakeRotor.ipt` using our calibrated company profile: front view, full section A-A, shaded isometric view, critical tolerances, Ra 1.6 surface finish symbols, and verify no overlapping dimensions via screenshot."*
- **Safe Experiment + Instant Rollback:**
  > *"Increase the main housing wall thickness from 8 mm to 10 mm, update the assembly, check mass delta and interference with `zidro_diff`. If anything clashes, restore the previous Zidro Rewind snapshot immediately."*
- **One-Click Release Package:**
  > *"Scan the active assembly with `zidro_export_hub`, report any parts missing 2D drawings, then export a merged PDF Drawing Book with Table of Contents, sheet-metal DXF flat patterns, STEP files, Excel BOM, and pack everything into a release `.zip`."*

---

## Security & Local Architecture

- **100% Local Execution:** All CAD modeling, file reads, Zidro Rewind snapshots, and exports happen locally inside your Windows x64 Autodesk Inventor process. No CAD files are uploaded to Zidro servers.
- **Hardened Localhost MCP:** Binds exclusively to `127.0.0.1` (never LAN/internet), enforces `Host` header validation against browser DNS rebinding, and authenticates every call with a locally generated 192-bit token.
- **Smart Plan Gate & Read-Only Libraries:** Multi-file or destructive jobs require explicit approval inside Inventor's AI Manager; mounted company libraries are strictly read-only.
- **Offline Capable:** Non-AI modules (ZPart/ZAssembly Studio, Zidro Rewind, Export Hub, SmartLock) work completely offline (3-day offline license grace period once activated).

---

## Requirements, Trial & Licensing

- **Host CAD:** Autodesk® Inventor® **2026** or **2027** (64-bit) on **Windows 10 / 11 (x64)**
- **UI Languages:** English, Polish, German (Dark & Light themes)
- **Free Trial:** Full-featured **14-day Free Trial** (no credit card required, activated directly inside Inventor)
- **Plans:** Individual & multi-seat team PRO subscriptions (`$29/mo` or `$290/yr` per seat) and verified Student Edition (`$10/mo`, non-commercial) — see **[zidrosolutions.com/pricing](https://zidrosolutions.com/pricing)**

---

## Links & Support

- **Homepage:** https://zidrosolutions.com
- **Download Installer:** https://zidrosolutions.com/download
- **Full Documentation:** https://zidrosolutions.com/documentation
- **Pricing & Licensing:** https://zidrosolutions.com/pricing
- **Changelog:** https://zidrosolutions.com/changelog
- **Support:** support@zidrosolutions.com

> *Note: This repository contains the public MCP documentation, tool catalog, client configuration templates, and prompt recipes for Zidro Solutions PRO. The Zidro Solutions PRO Autodesk Inventor add-in is proprietary software distributed via [zidrosolutions.com](https://zidrosolutions.com) and the Autodesk App Store.*
