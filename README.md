<div align="center">

# Linear Scheduler — Time-Distance (LoB) Infrastructure Planner

**Cloud-based Line of Balance / Linear Scheduling Method (LSM) tool plotting Time vs. Chainage for highways, railways, pipelines, and ropeways.**

<p>
  <img src="https://img.shields.io/badge/Domain-Civil_Infrastructure_Planning-0f172a?style=for-the-badge" alt="Domain" />
  <img src="https://img.shields.io/badge/Status-Phase_15_%C2%B7_MVP_Complete-16a34a?style=for-the-badge" alt="Status" />
  <img src="https://img.shields.io/badge/Source-Private_Core-111827?style=for-the-badge" alt="Private Core" />
  <img src="https://img.shields.io/badge/Docs_%26_Releases-Public-2563eb?style=for-the-badge" alt="Public Docs" />
</p>

<sub>
  <a href="#overview">Overview</a> ·
  <a href="#metrics">Metrics &amp; Validation</a> ·
  <a href="#architecture">System Architecture</a> ·
  <a href="#runtime-flow">Runtime Flow</a> ·
  <a href="#lifecycle">Lifecycle</a> ·
  <a href="#subsystems">Subsystems</a> ·
  <a href="#roadmap">Roadmap &amp; Releases</a> ·
  <a href="#faq">FAQ</a> ·
  <a href="#contact">Contact</a>
</sub>

</div>

---

> **Dual-Repository Security Notice:** This public repository is the official **product showcase, architecture documentation, changelog, roadmap, and issue-tracking hub** for `linear-scheduler-app`. To protect proprietary source code, credentials, and production security, the underlying implementation is maintained privately in `linear-scheduler-app-core`.

<a name="overview"></a>
## 1. Overview & Motivation

### The Problem
Traditional Gantt charts hide spatial location—making it easy to schedule paving, tunneling, or tower-erection crews at the same highway or railway chainage simultaneously, causing costly trade-stacking collisions.

### The Solution
**Linear Scheduler** plots **Time against Physical Distance (Chainage)** as sloped production-rate lines on a cloud Next.js + PostgreSQL canvas—giving heavy civil planners bi-directional editing, automated resource leveling, per-activity cost overrides, DXF/raster alignment backgrounds, and print-ready vector sheets.

### Key Capabilities
- **Time vs. Chainage Visualization**: Activities plotted as sloped production lines so planners spot crew collisions and trade-stacking conflicts immediately.
- **Resource Leveling & Cost Loading**: Automated over-allocation highlighting, resource leveling engine, and per-activity cost loading.
- **Engineering Output**: Print composer and DXF/raster alignment backgrounds tailored for heavy civil projects.

---

<a name="metrics"></a>
## 2. Verified Metrics & Validation

| Metric / Dimension | Observed Result | Scope & Notes |
|---|---|---|
| **Development Phase** | `Phase 15 Complete` | All 8 core MVP phases + resource leveling (15A/B) + cost loading (15C) |
| **Scheduling Method** | `LoB / LSM Time-Distance` | Sloped production-rate vectors with cursor-anchored zoom and pan |
| **Engineering Backgrounds** | `DXF + Raster Underlays` | Plots chainage directly over civil alignment drawings |

---

<a name="architecture"></a>
## 3. System Architecture

```mermaid
flowchart LR
  Data["Activities, Production Rates & Chainage"] --> Engine["LoB / Resource Leveling & Cost Engine"]
  Engine --> Chart["Interactive Time-Distance Canvas (DXF Backgrounds)"]
  Engine --> Print["Print Composer & Schedule Exports"]
```

---

<a name="runtime-flow"></a>
## 4. End-to-End Runtime Flow

```mermaid
sequenceDiagram
  autonumber
  participant Planner as Civil Planner (Next.js UI)
  participant Engine as LoB + Resource Leveling Engine
  participant DB as PostgreSQL (Prisma)
  Planner->>Engine: Define chainage spans, rates & crew limits
  Engine->>Engine: Detect trade-stacking & over-allocations
  Planner->>Engine: Trigger automated resource leveling & cost load
  Engine->>DB: Persist schedule & render print-ready sheet
```

---

<a name="lifecycle"></a>
## 5. Operational State Lifecycle

```mermaid
stateDiagram-v2
  [*] --> Authored: Activities + Chainage + Production Rates
  Authored --> ConflictDetected: Spatial Overlap or Crew Over-Allocation
  ConflictDetected --> Leveled: Run Phase 15 Resource Leveling
  Leveled --> CostLoaded: Apply Per-Activity Cost Overrides
  CostLoaded --> Published: Export Print Sheet / DXF View
```

---

<a name="subsystems"></a>
## 6. Subsystems & Technology Stack

### Core Subsystems

| Subsystem | Role | Technical Summary |
|---|---|---|
| **Time-Distance Canvas** | Interactive Vector Engine | Sloped activity lines, crew-collision detection, and bi-directional table/canvas sync. |
| **Resource & Cost Engine** | Phase 15A/B/C | Over-allocation highlighting, automated resource leveling, and per-activity cost loading. |
| **Print & Export Composer** | DXF / PDF Sheets | Generates crisp construction-ready Time-Distance schedules. |

### Technology Stack
`Next.js` `TypeScript` `PostgreSQL` `Prisma` `Canvas / Vector Charting`

---

<a name="roadmap"></a>
## 7. Roadmap & Recent Releases

### Milestone Matrix

| Milestone | Status | Summary |
|---|---|---|
| **Phases 1–8 Core Time-Distance MVP** | `Completed` | Full LSM canvas, bi-directional table, and DXF/raster backgrounds. |
| **Phase 15 Resource Leveling & Cost Loading** | `Completed` | Over-allocation alerts, leveling action, and cost overrides. |

### Recent Release Notes

### Public Showcase (2026-12-09)
- Published public documentation and release notes; private source repository continues at `linear-scheduler-app-core`.

### Phase 15 Resource & Cost Loading (2026-06-13)
- Shipped resource-leveling engine, over-allocation highlighting, and per-activity cost overrides.

Full milestone history: [CHANGELOG.md](./CHANGELOG.md) · Tagged releases: [GitHub Releases](../../releases)

---

## 8. Governance, Security & Feedback

| Resource | Purpose | Link |
|---|---|---|
| **Changelog** | Chronological milestone & release log | [CHANGELOG.md](./CHANGELOG.md) |
| **Security Policy** | Private vulnerability disclosure (`harshpandhehome@gmail.com`) | [SECURITY.md](./SECURITY.md) |
| **Contributing** | Bug reports, feature requests, and docs PR workflow | [CONTRIBUTING.md](./CONTRIBUTING.md) |
| **License Notice** | Proprietary source protection & public docs terms | [LICENSE](./LICENSE) |
| **Issue Tracker** | Report bugs or request features cleanly | [Open an Issue](../../issues/new/choose) |

---

<a name="faq"></a>
## 9. Frequently Asked Questions

<details>
<summary><strong>What industries use Linear Scheduler?</strong></summary>

Highways, railways, metro corridors, pipelines, transmission lines, and aerial ropeways.

</details>

<details>
<summary><strong>Where is the private codebase?</strong></summary>

Maintained privately in `linear-scheduler-app-core`.

</details>

---

<a name="contact"></a>
## Contact & Links

<p align="center">
  <a href="https://harshpandhe.com"><img src="https://img.shields.io/badge/Portfolio-harshpandhe.com-0891b2?style=for-the-badge" alt="Portfolio" /></a>
  <a href="https://cal.com/harshpandhe"><img src="https://img.shields.io/badge/Book_a_15--min_chat-Cal.com-7c3aed?style=for-the-badge" alt="Book a call" /></a>
  <a href="https://www.linkedin.com/in/harshpandhe/"><img src="https://img.shields.io/badge/LinkedIn-Harsh_Pandhe-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://x.com/HarshPandhe"><img src="https://img.shields.io/badge/X-@HarshPandhe-000000?style=for-the-badge&logo=x&logoColor=white" alt="X" /></a>
  <a href="https://dev.to/harshpandhe"><img src="https://img.shields.io/badge/Dev.to-harshpandhe-0A0A0A?style=for-the-badge&logo=devdotto&logoColor=white" alt="Dev.to" /></a>
  <a href="mailto:harshpandhehome@gmail.com"><img src="https://img.shields.io/badge/Email-harshpandhehome@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

- **Maintainer:** [Harsh Pandhe](https://github.com/harsh-pandhe) · Navi Mumbai, India
- **Email:** [harshpandhehome@gmail.com](mailto:harshpandhehome@gmail.com)
- **Portfolio:** [harshpandhe.com](https://harshpandhe.com)

