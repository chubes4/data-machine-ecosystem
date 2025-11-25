# CLAUDE.md

Concise guidance for code contributors and AI assistants working across the Data Machine Ecosystem repository.

## Ecosystem Versions

| Component | Version |
|-----------|---------|
| Core Plugin (datamachine) | v0.2.7 |
| Events Extension | v0.3.2 |
| Recipes Extension | v1.0.0 |

## Purpose

- Provide a present-tense summary of architecture, coding patterns, and agent expectations.
- Point readers to component-level documentation for implementation details.

## Scope

- Applies to the repository root and points to the core plugin at `datamachine/` and component docs in `datamachine/docs/`.

## High-level summary

- Data Machine is an AI-first WordPress automation platform centered on `datamachine` core plugin.
- Database objects and code use the `datamachine_` prefix.
- The engine executes flows via an execution cycle exposed by actions and REST endpoints.
- The system exposes a REST API under `/wp-json/datamachine/v1/` for flows, pipelines, files, settings, tools, chat, and monitoring endpoints.
- Archived components are located in `archived/` directory and are not part of the active ecosystem.

## Core patterns

- Filter-based discovery: services (handlers, tools, providers) register via WordPress filters for auto-discovery and configuration.
- Base class architecture: shared base classes and traits provide consistent behavior across steps, handlers, settings, and authentication providers.
- Authentication provider inheritance: BaseAuthProvider, BaseOAuth1Provider, and BaseOAuth2Provider centralize option storage and validation (@since v0.2.6).
- Prefix migration: All components fully migrated to `datamachine_` prefixes (completed as of v0.2.7).
- Tool-first AI: AI agents call registered tools; a centralized manager handles discovery and validation.
- FilesRepository: flow-isolated file storage with components for storage, cleanup, download, retrieval, and image validation.

## Key locations

- Core plugin code: `datamachine/inc/`
- REST API endpoints: `datamachine/inc/Api/`
- Admin React app: `datamachine/src/`
- User docs: `datamachine/docs/`

## Security & coding standards

- Use capability checks (for example `current_user_can('manage_options')`) for admin operations.
- Sanitize inputs (`wp_unslash()` then appropriate `sanitize_*` functions).
- Follow PSR-4 autoloading and PSR-12 coding style for PHP where applicable.
- Prefer REST API over admin-ajax.php and vanilla JS over jQuery in admin UI.

## Agent guidance (for automated editors)

- Code-first verification: always validate claims against the code before editing docs. Read the relevant implementation files under `datamachine/inc/`, `datamachine/src/`, and `datamachine/docs/`.
- Make minimal, targeted documentation edits; preserve accurate content and explain assumptions in changelogs.
- Use present-tense language and remove references to deleted functionality or historical counts.
- Do not modify source code when aligning documentation unless explicitly authorized.
- When updating documentation files, remove internal `.md` links between documentation files (for example replace `[Overview](overview.md)` with `Overview`). Preserve anchor links (e.g., `#section`) and external URLs.
- Do not create new top-level documentation directories. Creating or updating `.md` files is allowed only within existing directories.

## Where to find more

- Component documentation: datamachine/docs directory and component README files.
- Technical details and code examples: datamachine/CLAUDE.md file
