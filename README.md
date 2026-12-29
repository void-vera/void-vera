# Hi, I am Vera

I spend an unreasonable amount of time inside Obsidian vaults, tweaking `.base` views, refactoring YAML frontmatter, and measuring plugin startup latency down to the millisecond.

Home base and starter vaults live at [voidvera.com](https://voidvera.com).

## What I build

- Small, single-purpose Obsidian community plugins written in strict TypeScript
- Obsidian Bases workflow utilities for roadmaps, formula inspection, rollups, and quick capture
- Canvas layout and search tools for visual thinkers
- Academic literature and citation hygiene tools for long-form research vaults

## Engineering rules I stick to

1. Local-first by default with zero telemetry and zero background network calls.
2. Mobile and desktop parity (`isDesktopOnly: false`) with zero Node built-ins in production bundles.
3. Sub-25 KB minified CommonJS bundles tested inside real Obsidian desktop builds before every release.
4. Theme-safe CSS driven strictly by Obsidian custom properties so light and dark themes never break.

## Featured release

- [bases-milestone-roadmap](https://github.com/void-vera/bases-milestone-roadmap) renders interactive horizontal milestone roadmaps from Obsidian Bases start and due date properties, computes schedule slack, and flags overdue deliverables (`18.0 KB`, MIT, mobile and desktop).

## Links

- Website and companion starter vaults: [voidvera.com](https://voidvera.com)
- Support open-source maintenance: [GitHub Sponsors](https://github.com/sponsors/void-vera)
