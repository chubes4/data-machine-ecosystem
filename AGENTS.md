AGENTS.md - Data Machine Agents & Developer Workflow

Purpose: concise guide for human & AI contributors on build, lint, test, and release tactics.

Quick commands:
- cd datamachine && composer install && composer run test # install deps & run PHP tests
- vendor/bin/phpunit tests/Unit/Path/YourTest.php # run a single PHPUnit test
- vendor/bin/phpunit --filter 'ClassName::testMethod' tests/Unit/Path/YourTest.php
- composer run test:unit -- --filter 'ClassName::testMethod' # composer filtered unit test
- npm ci && npm run build; npm run start # frontend build & dev server
- npm run format; npm run lint:js; npm run lint:style; ./build.sh # format, lint, package

Style & conventions:
- PHP: PSR-12 & declare(strict_types=1); typed properties, scalar typehints & return types; PascalCase classes; camelCase methods
- JS: ES modules or TS preferred; Prettier + ESLint (@wordpress/scripts); components PascalCase; prefer vanilla JS
- Imports: PHP explicit `use`; JS named imports; avoid wildcard imports
- Naming: handler slugs kebab-case; filters `datamachine_handlers`/`chubes_ai_tools`; DB tables `wp_datamachine_*`
- Errors & security: use Exceptions + monolog, don't log secrets, wp_unslash() then sanitize_*, capability checks (current_user_can('manage_options')), nonces & REST auth

Agent rules & Copilot hints:
- Read inc/ and datamachine/docs/ before editing; follow PSR-4, filter-based handler discovery, and datamachine/CLAUDE.md
- Follow .github/copilot-instructions.md; obey any .cursor/rules/ or .cursorrules if present
- Don't change AI model selection, add inline scripts/styles, or create top-level docs; ask the user before commits/PRs

If you want this file committed into git, say "commit these changes".
