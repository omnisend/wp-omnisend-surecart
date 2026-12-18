# AGENTS.md

Guidance for coding agents working in this repository.

## Project Overview

WordPress add-on plugin integrating SureCart with Omnisend via the core Omnisend plugin's `Omnisend\SDK\V1` PHP SDK.

## Repository Layout

- `omnisend-for-surecart/`: Distributable WordPress plugin directory
  - `class-omnisend-surecartaddon.php`: Plugin header and bootstrap
  - `includes/Actions/`: WordPress and SureCart hook handlers
  - `includes/Converter/`, `includes/Mappers/`, `includes/Transformers/`: Entity mapping to Omnisend SDK payloads
  - `includes/Cron/`, `includes/Provider/`, `includes/Service/`: Background sync, data providers, and services
  - `assets/`: Frontend and admin CSS, JS, and images
  - `templates/`: Admin settings page templates
  - `languages/`: Translation `.pot` file
  - `readme.txt`: WordPress.org plugin readme and changelog
- `.wordpress-org/`: WordPress.org directory assets
- `.phpcs.xml`: PHPCS ruleset based on WordPress Coding Standards

## Commands

Run from the repository root:

- Install dev dependencies: `composer install`
- Lint PHP: `./vendor/bin/phpcs -s --ignore=node_modules,build/\* omnisend-for-surecart`
- Auto-fix PHP style: `./vendor/bin/phpcbf --ignore=node_modules,build/\* omnisend-for-surecart`
- Validate Composer files: `composer validate --strict`

## Conventions and Gotchas

- Maintain PHP 7.4+ and WordPress 4.7+ compatibility.
- `./lint.sh` runs `composer update`, which can modify `composer.lock`. Prefer running `./vendor/bin/phpcs` directly after `composer install`, or revert unintended `composer.lock` changes.
- Always guard calls to the core Omnisend plugin (`Omnisend\SDK\V1\Omnisend`) and SureCart so the site does not fatal if either dependency is inactive or disconnected.
- Follow WordPress security practices: sanitize inputs, escape outputs, verify nonces and capabilities.
- Keep changes focused and minimal. Never commit secrets or credentials.
