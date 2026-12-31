![void-vera Obsidian Plugin Studio](assets/void-vera-banner.svg)

<p align="center"><img src="./avatar.png" alt="Void Vera Studio obsidian prism emblem" width="84" height="84" /></p>

```yaml
---
handle: void-vera
website: https://voidvera.com
sponsors: https://github.com/sponsors/void-vera
license: MIT
verified_catalog: 200
e2e_commands_verified: 615
depth_audit_avg: 100.0
avg_bundle_kb: 25.5
telemetry_bytes: 0
is_desktop_only: false
qa_runtime: obsidian-v1.16.2-ubuntu-cdp
---
```

I build fast, local-first TypeScript plugins for Obsidian and test every command inside a real Obsidian `v1.16.2` desktop build on Ubuntu Linux before tagging a release. Most of my nights go into `.base` filter and formula engines, JSON Canvas geometry, BibTeX and academic manuscript tooling, and keeping `onload()` latency low on 10,000-note vaults.

Browse the full 289-page HTTPS directory, 80 practical workflow guides, 4 vertical hubs, and 10 companion starter vaults at [voidvera.com](https://voidvera.com).

## Visual preview of featured builds

| Bases Milestone Roadmap (`v1.0.0` live) | Bases Gantt Timeline (queued) |
| --- | --- |
| [![Bases Milestone Roadmap preview showing quarterly project milestones and slip alerts](https://raw.githubusercontent.com/void-vera/void-vera.github.io/main/assets/previews/bases-milestone-roadmap.png)](https://github.com/void-vera/bases-milestone-roadmap) | [![Bases Gantt Timeline preview showing horizontal timeline bars and Mermaid export](https://raw.githubusercontent.com/void-vera/void-vera.github.io/main/assets/previews/bases-gantt-timeline.png)](https://voidvera.com/plugins/bases-gantt-timeline/) |
| Renders quarterly milestone strips, progress percentages, and overdue slip alerts from `.base` project tables. `18.0 KB` minified, `98` behavioral assertions, mobile and desktop safe. | Builds interactive Gantt bar timelines from frontmatter start and due dates with dependency slip warnings and Mermaid `gantt` export. `29.6 KB` minified, `113` behavioral assertions. |

| Bases OKR Tracker (queued) | Bases Risk Register (queued) |
| --- | --- |
| [![Bases OKR Tracker preview showing weighted Objectives and Key Results pacing](https://raw.githubusercontent.com/void-vera/void-vera.github.io/main/assets/previews/bases-okr-tracker.png)](https://voidvera.com/plugins/bases-okr-tracker/) | [![Bases Risk Register preview showing a 5x5 likelihood and impact risk heatmap](https://raw.githubusercontent.com/void-vera/void-vera.github.io/main/assets/previews/bases-risk-register.png)](https://voidvera.com/plugins/bases-risk-register/) |
| Rolls up weighted Objectives, Key Results, confidence scores, and quarter pacing across `.base` goal notes. `29.4 KB` minified, `108` behavioral assertions. | Scores inherent versus residual project risks on an interactive 5x5 heatmap matrix with overdue mitigation alerts. `29.6 KB` minified, `194` behavioral assertions. |

| Academic Citation Graph (queued) | Academic Manuscript Linter (queued) |
| --- | --- |
| [![Academic Citation Graph preview showing local BibTeX citation network metrics](https://raw.githubusercontent.com/void-vera/void-vera.github.io/main/assets/previews/academic-citation-graph.png)](https://voidvera.com/plugins/academic-citation-graph/) | [![Academic Manuscript Linter preview showing figure numbering and section word budgets](https://raw.githubusercontent.com/void-vera/void-vera.github.io/main/assets/previews/academic-manuscript-linter.png)](https://voidvera.com/plugins/academic-manuscript-linter/) |
| Maps local literature citations, central papers, and isolated references directly from CSL-YAML and `.bib` files without cloud APIs. `18.4 KB` minified, `86` behavioral assertions. | Audits figure and table numbering, uncited quantitative claims, passive voice hotspots, and IMRaD word budgets before submission. `29.8 KB` minified, `91` behavioral assertions. |

| Canvas Architecture Linter (queued) | Canvas Wireframe Export (queued) |
| --- | --- |
| [![Canvas Architecture Linter preview showing service cycle and single point of failure checks](https://raw.githubusercontent.com/void-vera/void-vera.github.io/main/assets/previews/canvas-architecture-linter.png)](https://voidvera.com/plugins/canvas-architecture-linter/) | [![Canvas Wireframe Export preview showing UI component spec and accessibility audit](https://raw.githubusercontent.com/void-vera/void-vera.github.io/main/assets/previews/canvas-wireframe-export.png)](https://voidvera.com/plugins/canvas-wireframe-export/) |
| Checks JSON Canvas system diagrams for cyclic service dependencies, layer boundary breaks, and single points of failure with Mermaid export. `29.9 KB` minified, `123` behavioral assertions. | Turns JSON Canvas UI wireframe boards into Markdown component specs, tap-target accessibility checks, and semantic HTML5 skeletons. `29.5 KB` minified, `120` behavioral assertions. |

## Catalog breakdown across 200 verified plugins

| Vertical | Staged count | Highlighted workflows |
| --- | --- | --- |
| Obsidian Bases | 94 plugins | Roadmaps, Gantt timelines, OKRs, sprint velocity, CRM pipelines, invoice ledgers, risk heatmaps, cashflow forecasts |
| JSON Canvas | 33 plugins | Architecture linting, decision trees, critical-path flow metrics, timeline mapping, slide decks, wireframe specs |
| Academic and Research | 34 plugins | Citation graphs, literature synthesis matrices, manuscript linting, peer review logs, grant budgets, ML experiment tracking |
| Vault and Markdown Hygiene | 39 plugins | Frontmatter schema linting, link rot guards, orphan media radar, table formulas, heading hierarchy, Zettelkasten density |

## How every plugin is engineered

| Area | Standard enforced | Why Obsidian developers care |
| --- | --- | --- |
| Atomic vault writes | `vault.process` and `fileManager.processFrontMatter` | Prevents concurrent edit races and preserves frontmatter cleanly |
| Lifecycle cleanup | `registerEvent`, `registerDomEvent`, `registerInterval` | Clean `onunload()` with zero leaked listeners or orphan timers |
| Mobile parity | `isDesktopOnly: false` and zero Node built-ins | Identical `main.js` runs on iOS, Android, macOS, Linux, and Windows |
| Theme CSS | Scoped plugin prefixes with Obsidian CSS variables only | Works across default, Minimal, Things, and light or dark themes |
| Review lint | `eslint-plugin-obsidianmd --max-warnings 0` | Zero `innerHTML`, zero `eval`, zero global `app`, sentence-case UI copy |
| Runtime E2E | Real Obsidian `v1.16.2` over CDP | All 615 commands run against fixture notes with zero console errors |

## Companion starter vaults and guides

Every plugin stays free and MIT licensed. Ready-to-drop companion starter vaults and practical Markdown guides live on [voidvera.com](https://voidvera.com):

- [Obsidian Bases Command OS](https://voidvera.com/starter-vaults/) with pre-wired `.base` views for projects, OKRs, sprints, CRM deals, and invoices
- [Academic Research Citation Vault](https://voidvera.com/starter-vaults/) with CSL-YAML literature notes, BibTeX references, and manuscript templates
- [Canvas Visual Thinking Studio](https://voidvera.com/starter-vaults/) with JSON Canvas 1.0 architecture, keynote, and mindmap boards
- [Engineering and DevOps Command Vault](https://voidvera.com/starter-vaults/) with `.base` views for incidents, ADRs, runbooks, services, and postmortems
- [Solo Agency Operations Vault](https://voidvera.com/starter-vaults/) with `.base` views for clients, retainers, deliverables, invoices, and time logs

Start free with the open-source [Obsidian Bases Starter Kit](https://github.com/void-vera/obsidian-bases-starter-kit) (`v1.0.0`, MIT) or read all [80 Practical Obsidian Guides](https://voidvera.com/guides/) covering Bases workflows, JSON Canvas systems, academic BibTeX, and 10,000-note vault hygiene.

## Quick beta testing with BRAT

If you use [BRAT](https://github.com/TfTHacker/obsidian42-brat), paste the repository below to test the latest tagged release:

```text
https://github.com/void-vera/bases-milestone-roadmap
```

## Links

- Full 200-plugin catalog, guides, and companion starter vaults at [voidvera.com](https://voidvera.com)
- Support open-source MIT maintenance via [GitHub Sponsors](https://github.com/sponsors/void-vera)

## Free Offline Browser Converters & Starter Vaults

Four browser-only converters run locally with zero uploads and output clean `.base` YAML files and Markdown frontmatter:

- [Dataview to Obsidian Bases Converter](https://voidvera.com/tools/dataview-to-bases/) for migrating Dataview `TABLE` and `LIST` queries.
- [CSV to Obsidian Bases Converter](https://voidvera.com/tools/csv-to-bases/) for spreadsheets and typed property schemas.
- [Notion to Obsidian Bases Converter](https://voidvera.com/tools/notion-to-bases/) for Notion database exports.
- [Zotero BibTeX to Obsidian Bases Converter](https://voidvera.com/tools/zotero-bibtex-to-bases/) for `.bib` academic literature tables.

Start immediately with the [Free Bases Lite Starter Vault ($0 ZIP)](https://voidvera.com/starter-vaults/void-vera-bases-lite-free-v1.0.0.zip), compare Bases vs Dataview and Notion at [voidvera.com/compare/](https://voidvera.com/compare/), explore [Academic Lab Vaults](https://voidvera.com/academic-lab/), or connect coding agents via [llms.txt](https://voidvera.com/llms.txt) and [MCP Server Card](https://voidvera.com/.well-known/mcp/server-card.json).

