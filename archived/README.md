# Git Submodules

This repository uses git submodules for archived components that have their own repositories.

## Archived Components

- [datamachine-migration](https://github.com/chubes4/data-machine-migration) - WordPress plugin for migrating Data Machine from dm_ to datamachine_ prefixes

## Adding Submodule

To add the migration plugin as a submodule:

```bash
git submodule add https://github.com/chubes4/data-machine-migration archived/datamachine-migration
```

## Cloning with Submodules

When cloning this repository, use:

```bash
git clone --recurse-submodules https://github.com/chubes4/data-machine-ecosystem.git
```

Or if already cloned:

```bash
git submodule update --init --recursive
```