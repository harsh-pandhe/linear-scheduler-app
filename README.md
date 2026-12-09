<div align="center">

# Linear Scheduler — Time-Distance (LoB) Infrastructure Planner

**Cloud-based Line of Balance / Linear Scheduling Method (LSM) tool plotting Time vs. Chainage for highways, railways, pipelines, and ropeways.**

<p>
  <img src="https://img.shields.io/badge/Status-Phase_15_%C2%B7_MVP_Complete-16a34a?style=for-the-badge" alt="Status" />
  <img src="https://img.shields.io/badge/Source-Private_Core-111827?style=for-the-badge" alt="Private Core" />
  <img src="https://img.shields.io/badge/Docs_%26_Releases-Public-2563eb?style=for-the-badge" alt="Public Docs" />
</p>

</div>

---

> **Repository Notice:** This public repository is the official **documentation, release-notes, roadmap, and issue-tracking hub** for `linear-scheduler-app`. To protect intellectual property, credentials, and production security, the underlying source code is maintained privately in `linear-scheduler-app-core`.

## Overview

Linear Scheduler: cloud Line-of-Balance (LoB / LSM) scheduling tool for highways, railways, pipelines, and ropeways with resource leveling and DXF backgrounds. Public docs & releases.

## Key Capabilities

- **Time vs. Chainage Visualization**: Activities plotted as sloped production lines so planners spot crew collisions and trade-stacking conflicts immediately.
- **Resource Leveling & Cost Loading**: Automated over-allocation highlighting, resource leveling engine, and per-activity cost loading.
- **Engineering Output**: Print composer and DXF/raster alignment backgrounds tailored for heavy civil projects.

## High-Level Architecture

```mermaid
flowchart LR
  Data["Activities, Production Rates & Chainage"] --> Engine["LoB / Resource Leveling & Cost Engine"]
  Engine --> Chart["Interactive Time-Distance Canvas (DXF Backgrounds)"]
  Engine --> Print["Print Composer & Schedule Exports"]
```

## Technology Stack

| Component / Technology |
|---|
| `Next.js` |
| `TypeScript` |
| `PostgreSQL` |
| `Prisma` |
| `Canvas / Vector Charting` |

## Latest Updates

### Phase 15 Resource & Cost Loading (2026-06-13)
- Shipped resource-leveling engine, over-allocation highlighting, and per-activity cost overrides.

See [CHANGELOG.md](./CHANGELOG.md) for the full milestone history and [Releases](../../releases) for tagged announcements.

## Documentation & Governance

- [Changelog & Release History](./CHANGELOG.md)
- [Security & Vulnerability Disclosure](./SECURITY.md)
- [Contributing & Issue Guidelines](./CONTRIBUTING.md)
- [Open an Issue or Feature Request](../../issues/new/choose)

## Contact

- **Author:** Harsh Pandhe
- **Portfolio:** [harshpandhe.com](https://harshpandhe.com)
- **LinkedIn:** [linkedin.com/in/harshpandhe](https://www.linkedin.com/in/harshpandhe/)
- **Email:** [harshpandhehome@gmail.com](mailto:harshpandhehome@gmail.com)
