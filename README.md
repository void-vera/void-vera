![void-vera Obsidian Plugin Studio](assets/void-vera-banner.svg)

```yaml
---
handle: void-vera
website: https://voidvera.com
sponsors: https://github.com/sponsors/void-vera
license: MIT
verified_catalog: 43
avg_bundle_kb: 13.3
telemetry_bytes: 0
is_desktop_only: false
qa_runtime: obsidian-v1.16.2-ubuntu-cdp
---
```

I build fast, local-first TypeScript plugins for Obsidian and verify every single command inside a real Obsidian `v1.16.2` desktop build on Ubuntu Linux before creating a release tag. Most of my nights go into `.base` filter compilers, JSON Canvas geometry, BibTeX citation graphs, and keeping `onload()` latency low on 10,000-note vaults.

Browse the full 51-page directory, stack footprint calculator, and companion starter vaults at [voidvera.com](https://voidvera.com).

## Visual preview of featured builds

| Bases Milestone Roadmap (`v1.0.0` live) | Bases Formula Inspector (next in 72h) |
| --- | --- |
| [![Bases Milestone Roadmap](https://voidvera.com/assets/previews/bases-milestone-roadmap.png)](https://github.com/void-vera/bases-milestone-roadmap) | [![Bases Formula Inspector](https://voidvera.com/assets/previews/bases-formula-inspector.png)](https://voidvera.com/plugins/bases-formula-inspector/) |
| `18.0 KB` minified · `98` behavioral assertions · Mobile and Desktop | `17.9 KB` minified · `47` behavioral assertions · Mobile and Desktop |

| Canvas Slide Presenter (queued) | Academic Citation Graph (queued) |
| --- | --- |
| [![Canvas Slide Presenter](https://voidvera.com/assets/previews/canvas-slide-presenter.png)](https://voidvera.com/plugins/canvas-slide-presenter/) | [![Academic Citation Graph](https://voidvera.com/assets/previews/academic-citation-graph.png)](https://voidvera.com/plugins/academic-citation-graph/) |
| `21.0 KB` minified · `84` behavioral assertions · Mobile and Desktop | `18.4 KB` minified · `86` behavioral assertions · Mobile and Desktop |

## How every plugin is engineered

| Area | Standard enforced | Why Obsidian developers care |
| --- | --- | --- |
| Atomic vault writes | `vault.process` and `fileManager.processFrontMatter` | Prevents concurrent edit races and preserves frontmatter cleanly |
| Lifecycle cleanup | `registerEvent`, `registerDomEvent`, `registerInterval` | Clean `onunload()` with zero leaked listeners or orphan timers |
| Mobile parity | `isDesktopOnly: false` and zero Node built-ins | Identical `main.js` runs on iOS, Android, macOS, Linux, and Windows |
| Theme CSS | Scoped plugin prefixes with Obsidian CSS variables only | Works across default, Minimal, Things, and light or dark themes |
| Review lint | `eslint-plugin-obsidianmd --max-warnings 0` | Zero `innerHTML`, zero `eval`, zero global `app`, sentence-case UI copy |
| Runtime E2E | Real Obsidian `v1.16.2` over CDP | Every command runs against fixture notes with zero console errors |

## Quick beta testing with BRAT

If you use [BRAT](https://github.com/TfTHacker/obsidian42-brat), paste the repository below to test the latest tagged release:

```text
https://github.com/void-vera/bases-milestone-roadmap
```

## Links

- Full 43-plugin catalog, guides, and companion starter vaults at [voidvera.com](https://voidvera.com)
- Support open-source MIT maintenance via [GitHub Sponsors](https://github.com/sponsors/void-vera)
