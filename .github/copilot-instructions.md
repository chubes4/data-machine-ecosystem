Data Machine — Copilot Instructions (Concise)

This project is a WordPress plugin monorepo for Data Machine — an AI-first automation platform built around reusable Pipelines, Flow steps, and AI agents.

Key concepts (quick):
- Pipeline + Flow: pipelines are templates, flows are scheduled instances; steps are handler-defined (fetch/publish/update).
- Filter-based discovery: register via filters rather than direct instantiation (`datamachine_handlers`, `chubes_ai_tools`, `datamachine_auth_providers`, `datamachine_handler_settings`).
- AI Engine: centralized loop (`inc/Engine/AI/AIConversationLoop.php`) and tool execution (`inc/Engine/AI/Tools/ToolExecutor.php`).

Where to add features (examples):
- Handler classes: `datamachine/inc/Core/Steps/*` (use `HandlerRegistrationTrait::registerHandler()` to register; see `inc/Core/Steps/HandlerRegistrationTrait.php`).
- OAuth providers: `inc/Core/OAuth/Providers/*` and registered through `registerHandler()`'s auth args.
- AI tools: register with `add_filter('chubes_ai_tools', callback, 10, 3)`. Tools should include `class`, `method`, `label`, `parameters`.
- API routes: add to `inc/Api/` under `datamachine/v1`.

Integration & patterns:
- Preferred pattern: use `apply_filters('datamachine_engine_data', [], $job_id)` to expose engine/sourcing metadata for handlers.
- HTTP requests: use the wrapper hook `apply_filters('datamachine_request', ...)` for consistent logging and retry logic.
- Tool payload shape: ToolExecutor receives payload of `['job_id','flow_step_id','data','flow_step_config','engine_data']` — merge AI parameters with payload before executing a handler.
- Avoid direct class instantiation: use filters & discovery across the monorepo.

Build & tests (most common steps):
- Core plugin: `cd datamachine && composer install && composer run test` (PHPUnit)
- Build production for a plugin: run `./build.sh` inside the targeted plugin folder (makes /dist ZIP)
- Frontend blocks: run `npm install && npm run build` in block folders (some blocks use `@wordpress/scripts` or webpack) or `npm run start` for watch/dev.
- Always run `./build.sh` for production artifacts.

Style & conventions (practical):
- PHP: PSR-12, `declare(strict_types=1)`, typed properties & returns, PascalCase classes, camelCase methods.
- JS: ES modules/TS, `@wordpress/scripts` where used; prefer vanilla JS & small modules per block.
- Naming: handler/tool slugs are kebab-case, filters prefixed `datamachine_`/`datamachine_events`, DB tables `wp_datamachine_*`.

Quick examples
- Registering a handler (see `GoogleSheets` handler):
  - `self::registerHandler('googlesheets_publish','publish', self::class, 'Google Sheets', 'Append data', true, GoogleSheetsAuth::class, GoogleSheetsSettings::class, $ai_tool_cb, 'googlesheets');`
- Registering AI tools: use `chubes_ai_tools` filter and return a structure with `class`, `method`, `handler`, and `parameters`.

Best practices for AI agents
- Read `inc/Engine/AI/` first — `AIConversationLoop` and `ToolExecutor` are the central flow for handling tool calls.
- Keep tool calls idempotent when possible — AI agents may call tools multiple times; validate duplicates via `ConversationManager`.
- When adding a handler tool (a publish/fetch/update handler), prefer the `registerHandler()` trait to register handlers, auth, settings, and the AI tool callback.

Notes & restrictions
- Do not change AI model selection; the project config determines provider/model choices.
- Do not add inline scripts or styles; add assets via the proper `inc` `blocks` or asset pipelines.
- If you create a new REST route, keep it under `datamachine/v1` and follow existing request sanitizing and capability checks.

Key files to reference quickly:
- `inc/Engine/AI/AIConversationLoop.php`
- `inc/Engine/AI/Tools/ToolExecutor.php` and `ToolManager.php`
- `inc/Core/Steps/HandlerRegistrationTrait.php`
- `inc/Api/` (endpoints), `build.sh` at plugin root
- `docs/` and `AGENTS.md` for process & workflow

Check subproject-specific instructions: e.g. `datamachine-events/.github/copilot-instructions.md` and `datamachine-recipes/CLAUDE.md` for domain-specific guidance.

If unclear: open a PR with small changes and include tests; confirm with the repo owner for large design changes.