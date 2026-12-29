# void-vera

```yaml
---
handle: void-vera
website: https://voidvera.com
sponsors: https://github.com/sponsors/void-vera
license: MIT
catalog_verified: 39
avg_bundle_kb: 12.8
telemetry_bytes: 0
is_desktop_only: false
test_runtime: obsidian-v1.16.2-linux-cdp
---
```

I write small, local-first TypeScript plugins for Obsidian and test every release inside a real Obsidian desktop build on Ubuntu Linux before tagging. Most of my time goes into Obsidian Bases views, JSON Canvas geometry, BibTeX literature pipelines, and shaving milliseconds off `onload()`.

Full directory, stack footprint calculator, and companion starter vaults live at [voidvera.com](https://voidvera.com).

![Bases Milestone Roadmap preview](https://voidvera.com/assets/previews/bases-milestone-roadmap.png)

## How every plugin is engineered

| Area | Standard enforced | Why Obsidian developers care |
| --- | --- | --- |
| Vault writes | `vault.process` and `fileManager.processFrontMatter` | Prevents concurrent edit races and preserves frontmatter formatting |
| Lifecycle cleanup | `registerEvent`, `registerDomEvent`, `registerInterval` | Clean `onunload()` with zero leaked listeners or orphan timers |
| Mobile parity | `isDesktopOnly: false` and zero Node built-ins | Identical `main.js` runs on iOS, Android, macOS, Linux, and Windows |
| Theme CSS | Scoped plugin prefixes with Obsidian CSS variables only | Works cleanly across default, Minimal, Things, and dark or light themes |
| Review lint | `eslint-plugin-obsidianmd --max-warnings 0` | Zero `innerHTML`, zero `eval`, zero global `app`, sentence-case UI copy |
| Runtime E2E | Real Obsidian `v1.16.2` over CDP | Every registered command executes against fixture notes with zero console errors |

## Vault structure I build for

```text
vault/
├── 00-Bases/       roadmaps, formula audits, rollups, quick-capture modals
├── 01-Canvas/      grid alignment, Mermaid bridges, cross-board search
├── 02-Literature/  internal citekey graphs, DOI normalization, reading queues
└── 03-Hygiene/     nested tag taxonomy, schema lint, link-rot checks
```

## Live flagship and 72-hour release cadence

To keep community review queues respectful and give each plugin a dedicated changelog and verification cycle, new releases ship one at a time every 72 hours. Every `CHANGELOG.md` records exact minified bundle KB, cold startup timing, and behavioral test counts.

| Plugin | Focus | Bundle | Reach | Release |
| --- | --- | --- | --- | --- |
| [bases-milestone-roadmap](https://github.com/void-vera/bases-milestone-roadmap) | Horizontal milestone roadmaps and slack from `.base` dates | `18.0 KB` | Mobile and Desktop | [v1.0.0](https://github.com/void-vera/bases-milestone-roadmap/releases/tag/1.0.0) |
| `bases-formula-inspector` | Audit `.base` filter expressions and circular formula refs | `17.9 KB` | Mobile and Desktop | Next in 72h |
| `academic-citation-graph` | Map Pandoc `@citekey` hubs and uncited literature drafts | `18.4 KB` | Mobile and Desktop | Queued |
| `bases-rollup-aggregator` | Sum, average, and completion rollups across linked notes | `17.9 KB` | Mobile and Desktop | Queued |
| `canvas-mermaid-bridge` | Lossless `.canvas` JSON to Mermaid flowchart conversion | `17.3 KB` | Mobile and Desktop | Queued |

## Quick beta testing with BRAT

If you use [BRAT](https://github.com/TfTHacker/obsidian42-brat), add the repository below to test the latest tagged release before community directory listing:

```text
https://github.com/void-vera/bases-milestone-roadmap
```

## Links

- Directory, stack calculator, and companion starter vaults at [voidvera.com](https://voidvera.com)
- Support local-first MIT plugin maintenance via [GitHub Sponsors](https://github.com/sponsors/void-vera)
