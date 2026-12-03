# Changelog

All notable changes to this project will be documented in this file.

## [1.3.3] - 2026-12-03

### Bug Fixes

- **deps:** Update symfony/filesystem for CVE-2026-135803 (#23)

## [1.3.2] - 2026-12-03

### Dependencies

- **deps:** Update laravel-zero-package-scaffold to 1.1.2 (#22)

## [1.3.1] - 2026-12-01

### Build

- **deps-dev:** Bump the composer-deps group with 2 updates
- **deps-dev:** Bump the composer-deps group with 2 updates (#18)
- **deps-dev:** Bump phpstan/phpstan

### CI/CD

- Sync dependabot-auto-merge with the approved template (#20)

### Dependencies

- **deps:** Update laravel-zero-package-scaffold to 1.1.1 (#21)

## [1.3.0] - 2026-11-18

### CI/CD

- Auto-merge dependabot github-actions minor/patch (#16)

### Features

- **create:** Write the approved dependabot-auto-merge workflow (#17)

## [1.2.1] - 2026-11-11

### CI/CD

- Verify PHAR asset and smoke-test build before publishing release
- Exact version/asset checks, resume leftover draft release

## [1.2.0] - 2026-11-04

### Bug Fixes

- Pin PHP floor to 8.3 for Laravel Zero 13

### Build

- **deps:** Bump shivammathur/setup-php (#8)
- **deps:** Bump stefanzweifel/git-auto-commit-action (#11)
- **deps-dev:** Bump the composer-deps group with 3 updates

### Other

- Auto-assign issues and pull requests

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>

## [1.1.4] - 2026-10-09

### Bug Fixes

- **publish:** --wait-for matches versions with or without a v prefix

## [1.1.3] - 2026-10-08

### Features

- **publish:** Enable release immutability on the new repo

## [1.1.2] - 2026-10-08

### Bug Fixes

- **verify:** Commit Pint --fix changes on their own branch

## [1.1.1] - 2026-10-08

### Bug Fixes

- Push each branch separately in publish

## [1.1.0] - 2026-10-07

### Build

- **deps:** Bump orhun/git-cliff-action in the all-actions group
- **deps:** Bump orhun/git-cliff-action in the actions-deps group

### CI/CD

- Pass release version input through env
- Standardize tests workflow
- Remove run-tests.yml (replaced by tests.yml)
- Standardize dependabot config
- Standardize tests workflow
- Auto-merge dependabot github-actions minor/patch

### Documentation

- Point tests badge to tests.yml
- Fix banner layout

### Features

- Add verify and publish commands

## [1.0.9] - 2026-09-08

### Bug Fixes

- **ci:** Publish release as draft until PHAR asset is attached

## [1.0.8] - 2026-09-08

### Bug Fixes

- Move the package-scaffold dependency to require-dev

### Documentation

- Document the shared vendornamespace.json in the namespace section

## [1.0.7] - 2026-09-08

### Refactor

- Move the shared scaffold templates into laravel-zero-package-scaffold

## [1.0.6] - 2026-09-08

### Features

- Default to the nested Vendor\Filament\Name namespace

## [1.0.5] - 2026-09-08

### Documentation

- Document self-update command in README

### Features

- Add --namespace, --keywords and --require to the create command

## [1.0.4] - 2026-09-07

### Bug Fixes

- Keep require-dev autoload in the compiled PHAR

## [1.0.3] - 2026-09-07

### Bug Fixes

- Point composer bin to prebuilt PHAR instead of source stub

## [1.0.2] - 2026-09-07

### Features

- Add self-update command

## [1.0.1] - 2026-09-07

### CI/CD

- Add release workflow to build and publish PHAR

## [1.0.0] - 2026-09-07

### Bug Fixes

- Raise php floor to ^8.3, test PHP 8.4 only in CI

### Documentation

- Add portfolio banner

### Features

- Scaffold filament-plugin-cli
- Decouple branch naming from Filament major


