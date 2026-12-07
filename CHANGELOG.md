# Changelog

All notable changes are documented here, following [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and Semantic Versioning.

## [Unreleased]

## [1.1.0] - 2026-12-07

### Added
- `unavailable` input: the runner used when the decision source gives no usable answer.

### Changed
- When the decision source is unreachable, times out, answers with a status other than 200 or returns a malformed response, the action selects the hosted runner by default. Set `unavailable: self-hosted` to keep the previous behavior. Invalid inputs still fall back to self-hosted labels.

## [1.0.0] - 2026-11-08

### Added
- Composite runner selection with GitHub and capacity service sources.
- Optional federated private networking, reference service, tests and maintenance workflows.

### Fixed
- Supply the federated identity audience for optional private networking.
- Preserve the service provider wire protocol while exposing generic overflow outputs.
- Fall back on all HTTP statuses other than 200, including redirects.
- Keep major release tags on the highest stable version in their major series.
