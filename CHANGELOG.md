# Changelog

## [In Development] - Unreleased

<!--
> [!NOTE]
>

> [!TIP]
>

> [!IMPORTANT]
>

> [!WARNING]
>

> [!CAUTION]
>

Section Order:

### Added
### Fixed
### Changed
### Removed
-->

<!-- Your changes go here -->

### Fixed

- Development dependencies: `minimatch` 11.0.10 → 11.0.31 in the root lockfile (Dependabot alert GHSA-p9q2-3w37-w9wr, CPU DoS); the app itself is not affected

## [2.1.1] - 2026-12-27

### Fixed

- Weblate project slug in `.make/config.ini` is `allianceauth` (was `alliance-auth`), so `Report-Msgid-Bugs-To` in the translation files points to the right Weblate page
- Log entries show the calling module (e.g. `madashboard.tasks`) instead of `madashboard.providers` for every message: `AppLogger` names each entry after the module it comes from

### Changed

- Ruff replaces flake8, isort, black, pyupgrade, yesqa, black-disable-checker, pygrep-hooks and the pre-commit hooks `check-ast`, `debug-statements` and `check-builtin-literals`; `.flake8` and `.isort.cfg` move to `.ruff.toml`; pylint runs on all CPU cores (`--jobs=0`)

## [2.1.0] - 2026-12-09

### Added

- ESI package info `__esi_compatibility_date__` and `__operations__` (`GetStatus`) in `madashboard/__init__.py`
- Optional extra `tests-allianceauth-development` (test packages plus the Alliance Auth 6 pre-release) for the tox environment `allianceauth-development` and `make tox-tests-development`; a non-blocking CI job "AA Development" runs it on Python 3.13 and 3.14

### Fixed

- Security (dev only): cross-spawn 7.1.2 (GHSA-ghv9-86vm-4v8m, #118) and minimatch 11.0.10 (GHSA-3924-r96c-gp9w)
- Dashboard status icons no longer call `format_html()` without arguments (deprecated in Django 5.0, `TypeError` since Django 6.0); the tooltip text is passed as a placeholder and escaped
- `make coverage` now exits with the status of the test run instead of 0 when tests failed

### Changed

- Requires Alliance Auth 5.5 or newer
- Requires Python 3.12 or newer
- README: new layout with feature table, step-by-step installation and an update guide
- Bumped dev dependencies stylelint to 18 and stylelint-config-standard to 41; the pre-commit stylelint hook sets `--config-basedir` to its own environment because stylelint 18 no longer loads configs from global node_modules
- Bumped dev dependency eslint to 10.15 (minimatch 11, fixes GHSA-g3hv-75wg-m249)
- CI and pre-commit now use Node 26 (LTS); npm dev dependencies updated within their current major versions
- CI: checks run only on pull requests and pushes to `master`; the separate PyPI build test workflow and the obsolete `libbz2-dev` install step are removed, `release.yml` builds the package on release
- CI: Python tests run on 3.12 to 3.14 (3.10 and 3.11 dropped) and also against MySQL 9.7
- pre-commit targets Python 3.12 (pyupgrade, black, blacken-docs, pylint), `tox.ini` no longer lists Python 3.11
- Dependabot collects npm major updates in their own group
- Tests use the uniform test case class of the repo template: `madashboard/tests/__init__.py` provides `SocketAccessError`, `NoSocketsTestCase` and `AuthTestCase`, and the new `UserMainFactory` in `madashboard/tests/testdata/app.py` creates users with Member Audit access
- Test factories and helpers for Alliance Auth models now come from `aa-evesde-factory` (added to both test extras) instead of `app_utils` and `memberaudit.tests.utils`
- The app logger is now created once in `madashboard/providers.py` as `AppLogger` (prefix `MemberAudit Dashboard`), like in the repo template; modules import it with `from madashboard.providers import logger`. The unused logger in `madashboard/views.py` was removed

### Removed

- Unused empty stub modules `admin.py`, `app_settings.py`, `decorators.py`, `errors.py`, `forms.py`, `models.py`, `tasks.py` and `urls.py` in `madashboard/`

## [2.0.1] - 2026-09-10

### Added

- CODEOWNERS file to define code ownership.

### Changed

- pin `allianceauth` dependency to `>=5.2`
- pin `allianceauth-app-utils` dependency to `>=1.33`
- pin `python` dependency to `>=3.10,<3.15`
- Optimized Tests
- Enhance Makefile and configuration management
- Added pre-commit hooks management in pre-commit.mk with commands for installation, uninstallation, updates, and checks.
- Improved Redis command management in redis.mk with better echo messages.
- Updated tests.mk to enhance test running and coverage reporting.
- Modified .pre-commit-config.yaml to use regex for JSON file exclusion.
- Updated CHANGELOG.md to include a section for new changes.
- Enhanced CODE_OF_CONDUCT.md with a structured table of contents.
- Improved CONTRIBUTING.md with a structured table of contents.
- Refactored Makefile to include dynamic configuration loading from .ini files. @thanks to (@ppfeufer)
- Added database management tasks in database.mk for backup, restore, list, and delete operations.
- Introduced npm.mk for managing npm dependencies and scripts.

### Removed

- unnecessary Test files

## [2.0.0] - 2026-05-31

> [!IMPORTANT]
>
> This Release needs at least Alliance Auth v5
> Please make sure to update your Alliance Auth before you install this APP

### Added

- Compatibility to Alliance Auth v5

## [1.1.3] - 2025-10-21

### Changed

- Updated Translations
- Updated Makefile System
- Updated Contributing

## [1.1.2] - 2025-10-16

### Fixed

- Translation Issue with "Character is not registered in `app_name`."

## [1.1.1] - 2025-10-15

### Added

- Automatic Release Workflow

### Changed

- Updated Dependencies
- Updated Makefile System
- Updated Translations

### Fixed

- Guideline url

## [1.1.0] - 2025-07-11

### Added

- dependabot
- View Test

## [1.0.9] - 2024-10-21 ([@ppfeufer](https://github.com/ppfeufer))

### Changed

- Use AA's native API to generate character portraits
- Pre Commit Update

## [1.0.8] - 2024-09-23 ([@ppfeufer](https://github.com/ppfeufer))

### Changed

- Widget order priority to 5, so the widget always is below the character widgets that come native with Alliance Auth and can be re-arranged with other priority 5 widgets by changing their app position in the `INSTALLED_APPS` list

## [1.0.7] - 2024-09-22 ([@ppfeufer](https://github.com/ppfeufer))

### Added

- Permission check. Only show the widget if the user has permissions to view the Member Audit app

## [1.0.6] - 2024-09-22 ([@ppfeufer](https://github.com/ppfeufer))

### Added

- Missing closing `div`
- Required `alt` attribute to `image` tags

### Fixed

- Widget Bootstrap classes
- Use common widget title template
- Use the actual name for Member Audit

### Changed

- Use app-specific tooltip trigger to prevent unwanted interaction with the Bootstrap default trigger and potentially crash the JS framework
- Let Bootstrap decide where to position the tooltips to prevent unwanted scrollbars and possibly cut-off tooltips
- JS modernized
- All strings are now translatable
- Replaced an unnecessary `br` with a Bootstrao class
- Better widget title

### Removed

- Unnecessary `div` construct around the table
- Unnecessary Django template tags
- Unnecessary JS variable
- Unnecessary Bootstrap classes
- Unnecessary font color as it was not readable in a lot of the Bootstrap themes

## [1.0.5] - 2024-09-04

### Added

- German Translation
- Icon Handler

### Changed

- Description Text

## [1.0.1-1.0.4] - 2024-07-29

### Added

- MemberAudit Checker also shows if all Chars registred.

### Removed

- Python Support 3.8, 3.9

## [1.0.1] - 2024-07-05

### Added

- Initial public release

<!-- Links -->

[1.0.1-1.0.4]: https://github.com/Geuthur/aa-memberaudit-dashboard/compare/v1.0.1...v1.0.4 "1.0.1-1.0.4"
[1.0.5]: https://github.com/Geuthur/aa-memberaudit-dashboard/compare/v1.0.4...v1.0.5 "1.0.5"
[1.0.6]: https://github.com/Geuthur/aa-memberaudit-dashboard/compare/v1.0.5...v1.0.6 "1.0.6"
[1.0.7]: https://github.com/Geuthur/aa-memberaudit-dashboard/compare/v1.0.6...v1.0.7 "1.0.7"
[1.0.8]: https://github.com/Geuthur/aa-memberaudit-dashboard/compare/v1.0.7...v1.0.8 "1.0.8"
[1.0.9]: https://github.com/Geuthur/aa-memberaudit-dashboard/compare/v1.0.8...v1.0.9 "1.0.9"
[1.1.0]: https://github.com/Geuthur/aa-memberaudit-dashboard/compare/v1.0.9...v1.1.0 "1.1.0"
[1.1.1]: https://github.com/Geuthur/aa-memberaudit-dashboard/compare/v1.1.0...v1.1.1 "1.1.1"
[1.1.2]: https://github.com/Geuthur/aa-memberaudit-dashboard/compare/v1.1.1...v1.1.2 "1.1.2"
[1.1.3]: https://github.com/Geuthur/aa-memberaudit-dashboard/compare/v1.1.2...v1.1.3 "1.1.3"
[2.0.0]: https://github.com/Geuthur/aa-memberaudit-dashboard/compare/v1.1.3...v2.0.0 "2.0.0"
[2.0.1]: https://github.com/Geuthur/aa-memberaudit-dashboard/compare/v2.0.0...v2.0.1 "v2.0.1"
[2.1.0]: https://github.com/Geuthur/aa-memberaudit-dashboard/compare/v2.0.1...v2.1.0 "v2.1.0"
[2.1.1]: https://github.com/Geuthur/aa-memberaudit-dashboard/compare/v2.1.0...v2.1.1 "v2.1.1"
[in development]: https://github.com/Geuthur/aa-memberaudit-dashboard/compare/v2.1.1...HEAD "In Development"
