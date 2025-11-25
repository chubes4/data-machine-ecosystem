# Data Machine Ecosystem

A collection of WordPress plugins and extensions centered on the Data Machine core plugin — an AI-first WordPress automation platform with a visual pipeline builder, conversational chat interface, and multi-provider AI integration.

## Purpose

- Provide a concise entry point for repository visitors and developers.
- Point to component-level documentation located in component directories and the `datamachine/docs/` folder.

## Where to find component docs

- Core plugin user and developer docs: datamachine/docs directory
- Core plugin technical reference: datamachine/CLAUDE.md file
- Extensions: datamachine-events, datamachine-recipes (check each extension for README and CLAUDE.md files)

## Notes

- This README provides a high-level project overview and pointers to component documentation. Detailed technical specifications and implementation details live in component-level README and CLAUDE.md files, and the datamachine/docs directory.
- All components use the `datamachine_` prefix for database objects, functions, and hooks (migration from `dm_` completed across all components).
- Repository build and test workflows are defined in component-level scripts and composer.json files; refer to those files for exact commands.
- Archived components are located in the `archived/` directory and are not relevant to the current active ecosystem.
