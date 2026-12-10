<p align="center">
  <img src="https://raw.githubusercontent.com/sovana-lab/.github/main/brand/sovana-logo.svg" alt="SOVANA" width="460" />
  <br />
  <img src="https://raw.githubusercontent.com/sovana-lab/.github/main/brand/vanmenh-mark.svg" alt="VẬN MỆNH" width="64" />
</p>

<h1 align="center">Sovana Lab — SOVANA™ × VẬN MỆNH™</h1>

<p align="center">
  <strong>Deterministic Eastern Astrology, Astronomical Ephemeris (NASA JPL DE440s), Bi-Temporal Vietnam GIS &amp; AI Agent / MCP Ecosystem</strong>
</p>

<p align="center">
  <a href="https://vanmenh-tuvi.vercel.app"><img src="https://img.shields.io/badge/Live%20App-vanmenh--tuvi.vercel.app-D9381E.svg" alt="Live App" /></a>
  <a href="https://vanmenh-tuvi.vercel.app/agents"><img src="https://img.shields.io/badge/Remote%20MCP-vanmenh--tuvi.vercel.app%2Fapi%2Fmcp-6366F1.svg" alt="Remote MCP" /></a>
  <a href="https://www.npmjs.com/package/sovana-mcp"><img src="https://img.shields.io/npm/v/sovana-mcp?color=10B981&label=npm%20sovana-mcp" alt="npm sovana-mcp" /></a>
  <a href="https://github.com/sovana-lab/sovana/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-AGPL--3.0--only-blue.svg" alt="AGPL-3.0-only License" /></a>
  <a href="https://github.com/sovana-lab/sovana/blob/main/TRADEMARK.md"><img src="https://img.shields.io/badge/trademark-SOVANA%E2%84%A2%20%7C%20V%E1%BA%ACN%20M%E1%BB%86NH%E2%84%A2-D9381E.svg" alt="Trademark Policy" /></a>
</p>

<p align="center">
  <a href="https://vanmenh-tuvi.vercel.app">Live Web App</a> ·
  <a href="https://vanmenh-tuvi.vercel.app/agents">AI Agents &amp; MCP Guide</a> ·
  <a href="https://github.com/sovana-lab/sovana">Core Engine (<code>sovana</code>)</a> ·
  <a href="https://github.com/sovana-lab/vanmenh">Web App (<code>vanmenh</code>)</a> ·
  <a href="https://github.com/sovana-lab/sovana/discussions">Discussions</a>
</p>

<p align="center">
  <a href="https://github.com/sovana-lab/.github/releases/download/media-v1/sovana-lab-intro-1080p.mp4" title="Watch the 60s SOVANA × VẬN MỆNH Ecosystem Tour (1080p MP4)">
    <img src="https://raw.githubusercontent.com/sovana-lab/.github/main/brand/intro-video-poster.png" alt="Watch the 60s SOVANA × VẬN MỆNH Ecosystem Intro Video (1080p)" width="780" />
  </a>
  <br />
  <sub>▶ <strong>60s Ecosystem Walkthrough (1080p · Audio):</strong> <a href="https://github.com/sovana-lab/.github/releases/download/media-v1/sovana-lab-intro-1080p.mp4">Watch / Download MP4</a></sub>
</p>

---

## Ecosystem Repositories

| Repository | Role | Highlights |
|---|---|---|
| **[`sovana-lab/sovana`](https://github.com/sovana-lab/sovana)** | Core Polyglot Engine, MCP Server &amp; Cross-Harness Plugin | NASA JPL `DE440s` binary ephemeris (`1900–2100`, `73,414` days, `58,904 B`), pre-1975 Vietnam North/South timezones (`UTC+7`/`UTC+8`), bi-temporal `63 ↔ 34` Vietnam GIS (`Nghị quyết 202/2025/QH15`), 3 Zi Wei silos (`nam-phai`, `toan-thu`, `bac-phai-phi-tinh`), BaZi (*Cùng Thông Bảo Giám*), Chu Dịch (*Tăng San Bốc Dịch*), 3-mode *Hợp Bàn*, *Trạch Nhật*, TS ↔ Python ↔ Rust RFC 8785 SHA-256 lockstep, and **`sovana-mcp`** |
| **[`sovana-lab/vanmenh`](https://github.com/sovana-lab/vanmenh)** | Free Community PWA &amp; Serverless HTTP Oracle | Live at **[vanmenh-tuvi.vercel.app](https://vanmenh-tuvi.vercel.app)** — zero-database, zero-retention React/Vite Offline-First PWA (Sơn Mài &amp; Hoàng Giấy themes, 6-chapter reading, 100-year 10-Đại-Vận scrubber, A4 archival PDF print, 3-mode *Hợp Bàn*, *Chọn Ngày Tốt*, local-only *Lục Hào* journal) + stateless Vercel `/api/*`, `/api/mcp`, `/skill.md`, `/llms.txt` |

---

## Why SOVANA?

LLMs cannot reliably compute lunisolar dates, solar terms, historical timezones, or star placements — and most existing East Asian calendar libraries hardcode `UTC+8` (Beijing) or flat `GMT+7`, silently breaking Vietnamese historical and astronomical edge cases:

| Real-World Edge Case | Typical Library | SOVANA |
|---|---|---|
| **Pre-1975 South Vietnam births** (`1960–1975` RVN `UTC+8` vs DRV `UTC+7`, `1945 UTC+9`) | Hardcodes `UTC+7` → shifts night births by 1 shichen | Statutory historical timezone regime resolver split along the 17th parallel |
| **VN `UTC+7` (`Quyết định 121-CP`) vs CN `UTC+8` lunar divergences** (`1968`, `1985`, `2007`, `2030`) | Treats Beijing lunar calendar as Vietnam lunar calendar | Dual-calendar NASA JPL **`DE440s`** ephemeris (`58.9 KB` binary, `73,414` days), automatically flags `2,874` divergent days |
| **Vietnam 2025 Administrative Merger** (`Nghị quyết 202/2025/QH15`: `63 → 34` provinces) | Unmapped or stale province list | Bidirectional GIS: **63 legacy provinces (696 legacy districts) ↔ 34 post-2025 provinces** + `26` historical aliases + `24` special zones |
| **True Solar Time &amp; Geodesics** | Uses civil clock time directly | Meeus Equation of Time + longitude meridian offset + WGS-84 Vincenty geodesic azimuth |
| **Cross-School Integrity** | Mixes *Nam Phái*, *Toàn Thư*, and *Phi Tinh* rules silently | Compiles isolated `nam-phai`, `toan-thu`, and `bac-phai-phi-tinh` silos with explicit `empiricalForks` |
| **AI Agent Hallucination Control** | Prompts ask LLM to calculate dates/stars | Zero-dependency MCP server (`npx -y sovana-mcp@0.7.0` stdio &amp; Remote HTTP `/api/mcp`), 6 *Thầy Số* skills, 6 slash commands, 2 subagents &amp; RFC 8785 SHA-256 digests |

---

## Quickstart

### 1. Live Web App &amp; Zero-Install Remote MCP
- **Human Web App:** [https://vanmenh-tuvi.vercel.app](https://vanmenh-tuvi.vercel.app)
- **Remote MCP Endpoint (Streamable HTTP, `None` auth):** `https://vanmenh-tuvi.vercel.app/api/mcp`
- **AI Agents &amp; MCP Guide:** [https://vanmenh-tuvi.vercel.app/agents](https://vanmenh-tuvi.vercel.app/agents) · [`/skill.md`](https://vanmenh-tuvi.vercel.app/skill.md) · [`/llms.txt`](https://vanmenh-tuvi.vercel.app/llms.txt)

### 2. Local MCP Server (`npx -y sovana-mcp@0.7.0`)
Requires **Node.js `>= 22`**:

```json
{
  "mcpServers": {
    "sovana": {
      "command": "npx",
      "args": ["-y", "sovana-mcp@0.7.0"]
    }
  }
}
```

### 3. Cross-Harness Agent Plugin &amp; Skills

```bash
# Claude Code
/plugin marketplace add sovana-lab/sovana
/plugin install sovana

# Universal skills.sh
npx skills add sovana-lab/sovana

# Gemini CLI
gemini extensions install https://github.com/sovana-lab/sovana
```

---

## Governance, Licensing &amp; Community

- **License (`AGPL-3.0-only`):** Open-source code is licensed under the GNU Affero General Public License v3.0. Hosted network services or modified deployments must provide Complete Corresponding Source under AGPL-3.0 Section 13.
- **Commercial Dual-Licensing:** See `NOTICE` in [`sovana-lab/sovana`](https://github.com/sovana-lab/sovana/blob/main/NOTICE) for commercial / closed-source licensing inquiries.
- **Trademarks:** **SOVANA™**, **VẬN MỆNH™**, **Sovana Lab™**, and all assets in `brand/` are protected under [`TRADEMARK.md`](https://github.com/sovana-lab/sovana/blob/main/TRADEMARK.md).
- **Community Health:** [Contributing](./CONTRIBUTING.md) · [Code of Conduct](./CODE_OF_CONDUCT.md) · [Security Policy](./SECURITY.md) · [Support](./SUPPORT.md)
