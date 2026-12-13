# Changelog

All notable changes to Nexus are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- **Custom OpenAI-Compatible Providers**: Added support for configuring, testing, and using custom OpenAI-compatible API providers in Settings, including custom base URLs, API keys, model lists, and provider icons.

### Fixed
- **Provider Notices as Git Text**: A provider notice (e.g. "Individual quota reached", rate limit, sign-in) is no longer used as a generated commit message, merge message, branch name or pull request title; the Git page now explains why the Git AI could not write the pull request title and asks the user to write it.

## [1.1.2] - 2026-12-13

### Added
- **In-App Changelog Modal**: Added a bundled changelog viewer in the About page so release notes can be read directly inside Nexus.
- **Pinned Provider Usage Chips**: Added support for pinning provider usage/quota chips to the chat bar for quick visibility.
- **Compact Sidebar Context Menu & Add-Task Confirm**: Added a right-click context menu for tasks in the compact sidebar and a confirm button to the compact add-task popover.
- **Per-Task AI Team & Plan Mode**: Persisted AI Team and Plan Mode state per task across sessions.
- **Auto Mode Permission Prompts**: Prompted the user for permission requests in auto mode when interactive approval is needed.
- **macOS Native Full Screen**: Added support for native macOS Full Screen via the green traffic light button.

### Changed
- **Streaming Inline Status**: Added a left-to-right fade-in animation for streaming inline status indicators.
- **Assistant Message Cards**: Removed the redundant thinking block from assistant message cards.

## [1.1.1] - 2026-12-10

### Added
- **Project AI Git Hooks**: Added support for configuring and running project-level AI git hooks (such as `pre-push`), including storage, bridge APIs, UI controls, and browser/integration tests.
- **Changelog Release Notes**: Added `packaging/extract_changelog.py` and updated `.github/workflows/release.yml` to extract and publish release notes directly from `CHANGELOG.md`.
- **UI & Settings**: Added new appearance/sidebar layout settings and updated localization catalogs (`de`, `es`, `fr`, `it`).
