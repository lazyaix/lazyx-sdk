# LazyX Open Plugin SDK & Starter Kits

Official open-source SDK, `SKILL.md` templates, 4-tier plugin manifests, and community extension starters for **[LazyX](https://lazyx.ai/)**.

Dual-licensed under **Apache-2.0 OR MIT**.

## 4-Tier Plugin Execution Ladder

LazyX isolates extensions by explicit capability risk so users can adopt community extensions with confidence:

| Tier | Runtime | Use Cases |
| :--- | :--- | :--- |
| **`data`** | Pure JSON / CSS tokens (zero code) | Optical color themes, locale packs, visual style packs |
| **`declarative`** | Manifest-only commands & `SKILL.md` | Agent playbooks, project templates, slash commands |
| **`sandboxed_ui`** | Declarative component UI or isolated loopback HTML | Custom workbench panels, inspectors, visual cards |
| **`trusted_worker`** | OS-sandboxed process with explicit user consent | Local tool bridges, importers, custom publishers |

## Quick Start Examples

- [`examples/hello-skill/SKILL.md`](examples/hello-skill/SKILL.md) — Minimal open-standard `SKILL.md` workflow guide discoverable by hosted CLI agents.
- [`examples/theme-plugin/plugin.json`](examples/theme-plugin/plugin.json) — Pure `data`-tier optical theme manifest with zero runtime code.

## Documentation & Community

- **Plugin & MCP Guide**: [lazyx.ai/docs/plugins-and-mcp](https://lazyx.ai/docs/plugins-and-mcp/)
- **Community & Releases**: [lazyaix/lazyx-community](https://github.com/lazyaix/lazyx-community)
- **CLI Discovery**: Run `lazyx agent-context --json` locally for full offline command schemas.

## License

Licensed under either of [Apache License, Version 2.0](LICENSE-APACHE) or [MIT License](LICENSE-MIT), at your option.
