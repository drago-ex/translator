# Agent Guide

Use this file as package-specific guidance when working in this repository. Keep changes aligned with the existing public API, project conventions, and supported PHP range.

## Package Overview
- **Package**: `drago-ex/translator`
- **Type**: library
- **Purpose**: Lightweight translator for Nette Framework using NEON files with automatic Composer package discovery.
- **PHP**: >=8.3 <9
- **Runtime dependencies**: composer-runtime-api (^2.1), nette/di (~3.1.0 || ^3.2.1), nette/utils (^4.0), nette/application (^3.2), nette/caching (^3.4), tracy/tracy (^2.10), nette/neon (^3.4), nette/schema (^1.2)
- **License**: MIT

## Repository Layout
- `src/`: package source code.
- `tests/`: automated tests.
- The package is PHP only: the language switch of the administration is the widget `Accessory/Widget/@nav-lang.latte` of drago-ex/drago-ui.
- `.github/`: CI workflows; keep their PHP versions and commands consistent with Composer and the package scripts.
- `composer.json`: package metadata, dependency constraints, autoloading, and available Composer scripts.

## Key Parts
- `DI\TranslatorExtension` finds translation directories in Composer metadata (`extra.drago-translator.translation`) while the container is compiled; the order is packages, the root project, manual `translateDirs`, and later sources win. The config schema is `Expect::from(new Options)`; a manual directory that does not exist throws in `Translator::addTranslateDir()`.
- `TranslatorFinder` caches found files in production (without file dependencies); `Translator` loads `<lang>.neon`, then `<lang>-*.neon`.
- `TranslatorAdapter` uses the persistent `$lang`; without it messages stay untranslated. `TranslatorPanel` is added to Tracy in debug mode.

## Dependencies

Composer constraints describe the package contract. Before changing integration behavior, inspect the source and the actual call sites in this package; do not infer runtime usage solely from dependency declarations.
Development dependencies include nette/tester (^2.5), nette/bootstrap (^3.1), phpstan/phpstan-nette (^2.0).

## Essential Commands

```bash
composer tester                 # tester tests -s
composer phpstan                # phpstan analyse
```

## Conventions & Rules

- Preserve backward compatibility unless the task explicitly permits a breaking change. Check callers and public signatures before changing behavior.
- Follow the existing PHP style: strict types, explicit parameter and return types, tabs for indentation, and single-quoted strings where practical. Match nearby code when a convention is unclear.
- Keep package-specific configuration, resources, and migrations in their established directories. Do not edit generated or consuming-project files without confirming they are part of this repository’s intended output.
- Add or update focused tests for behavioral changes when this package has a runnable test setup. Do not invent test commands; use only the scripts and configuration present here.
- Update README examples and Composer metadata when a public API or supported requirement changes.
