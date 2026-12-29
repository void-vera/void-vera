# void-vera

```yaml
---
handle: void-vera
home: https://voidvera.com
sponsors: https://github.com/sponsors/void-vera
focus: [obsidian-bases, json-canvas, academic-bibtex, vault-hygiene]
bundle_ceiling_kb: 25
telemetry_bytes: 0
mobile_parity: true
test_runtime: obsidian-v1.16.2-linux-cdp
---
```

I build small, sharp, local-first Obsidian plugins and companion starter vaults. Most evenings end with me profiling `onload()` latency in milliseconds, untangling `.base` filter expressions, or writing behavioral tests for 10,000-note vaults with broken YAML frontmatter.

Everything lives at [voidvera.com](https://voidvera.com).

## Vault architecture I build for

```text
my-vault/
├── 00-Bases/        -> roadmaps, formula audits, rollups, quick-capture forms
├── 01-Canvas/       -> smart alignment, Mermaid bridges, cross-board search
├── 02-Literature/   -> citation graphs, DOI normalization, reading queues
└── 03-Hygiene/      -> schema lint, tag taxonomy, link-rot guards, snapshots
```

## Non-negotiable engineering budgets

| Constraint | Target | Why it matters |
| --- | --- | --- |
| Minified `main.js` | Under `25 KB` | Keeps Obsidian cold startup snappy on huge vaults |
| Node built-in imports | `0` (`isDesktopOnly: false`) | Same build runs cleanly on iOS, Android, macOS, Linux, and Windows |
| Telemetry and network calls | `0` bytes | Your vault stays 100 percent local on your disk |
| Official review lint | `0` warnings | Enforced with `eslint-plugin-obsidianmd --max-warnings 0` |
| Theme CSS | CSS custom properties only | Zero hardcoded hex backgrounds breaking light or dark themes |
| Live E2E check | Real Obsidian desktop | Every command executes inside Obsidian `v1.16.2` over CDP before tagging |

## Live catalog and release cadence

New plugins ship on a steady, human-paced schedule (one verified release every 72 hours) with measured bundle weight, cold-startup latency, and behavioral test counts recorded in every `CHANGELOG.md`.

| Plugin | Focus | Bundle | Reach | Status |
| --- | --- | --- | --- | --- |
| [bases-milestone-roadmap](https://github.com/void-vera/bases-milestone-roadmap) | Obsidian Bases roadmaps and slack | `18.0 KB` | Mobile and Desktop | Live `v1.0.0` |
| `bases-formula-inspector` | `.base` filter and formula linter | `17.9 KB` | Mobile and Desktop | Next in queue |
| `academic-citation-graph` | Internal `@citekey` citation hubs | `18.4 KB` | Mobile and Desktop | Queued |

## Links

- Starter vaults and full documentation at [voidvera.com](https://voidvera.com)
- Open-source support via [GitHub Sponsors](https://github.com/sponsors/void-vera)
