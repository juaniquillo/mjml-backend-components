# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.4.1] - 2026-12-25

### Changed

- Requires `juaniquillo/base-backend-component: ^0.2.0` (constraint-only; no API changes).

## [0.4.0] - 2026-12-24

### Changed

- **Breaking:** requires PHP `^8.4` (PHP 8.3 is no longer supported).
- Modernized the codebase with Rector's PHP 8.4 rule set.

## [0.3.0] - 2026-11-12

### Changed

- **Breaking:** framework-agnostic release. Dropped `illuminate/*` and `juaniquillo/laravel-backend-component` in favour of `juaniquillo/base-backend-component: ^0.1.0`. Removed `MjmlBackendComponentsServiceProvider`, `config/mjml-backend-components.php`, and the Testbench/workbench scaffolding.
- **Breaking:** `renderHtml()` now requires an explicitly passed driver: `$email->renderHtml(new NodeProcessCompiler)`.
- **Breaking:** `MjmlBackendComponent` implements the package-local `Contracts\Htmlable` contract instead of Laravel's; `toHtml()` still returns raw MJML markup.

### Added

- `MjmlComponentEnum` is now a string-backed enum (values are the MJML tag suffix: `mjml`, `head`, `body`, `section`, `column`, `group`, `text`, `image`, `button`, `divider`, `spacer`, `hero`, `raw`, `attributes`, `all`, `selector`, `class`, `style`, `font`, `title`, `preview`).
- `MjmlComponentEnum::MJML_CLASS` (= `'class'`) — renders `<mj-class>`.
- `MjmlComponentFactory::all()` shorthand — `MjmlComponentFactory::all(['font-family' => 'Inter'])` → `<mj-all font-family="Inter">`.
- Single-quote-preserving attribute escaping: `e()` uses `ENT_COMPAT` so `{{ asset('images/hero.jpg') }}` passes through literal without being escaped to `&#039;`.
- `MjmlComponentEnum` cases now support `->value`, `->name`, `from()`, `tryFrom()`, and `json_encode()`.

### Changed

- **Breaking:** `Builders\MjmlComponentBuilder` is now `Factories\MjmlComponentFactory`. `make()` and all shorthands (`document`, `head`, `preview`, `all`, `font`, `attributes`, `style`, `section`, `text`) are unchanged — update only the class name and imports.
- Requires `juaniquillo/laravel-backend-component: ^0.11.0` (follows its `Builders` → `Factories` rename).
- `MjmlBackendComponent::__construct()` now accepts only `MjmlComponentEnum` (no more string workaround). Uses `$component->value` for the element name.
- Attribute escaping changed from `ENT_QUOTES` to `ENT_COMPAT` — single quotes (`'`) no longer become `&#039;`.
- `renderAttributes()` interpolation bug fixed — `htmlspecialchars()` is now properly called via concatenation instead of inside `{$...}`.

### Deprecated

- Direct use of string component names in `new MjmlBackendComponent('...')` — use the enum cases instead.
