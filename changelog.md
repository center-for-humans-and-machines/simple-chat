<!-- markdownlint-disable MD024 -->

# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

### Changed

- The dashboard uses Material UI 9, up from Material UI 6 (SIM-92)
- The frontend runs on React 19, up from React 18, and no longer installs
  the unused `react-query` package (SIM-84)
- The backend uses Beanie 2 and PyMongo's async client, up from Beanie 1.30
  with Motor (SIM-83)
- The backend runs on Pydantic 2 and FastAPI 0.162, up from Pydantic 1.10
  and FastAPI 0.95; settings now come from `pydantic-settings` (SIM-79)

### Deprecated

### Fixed

- `POST /llm/json_call` returns the model's JSON reply and stores the call;
  before, every request to a valid project failed with a 500 error (SIM-81)
- The chat backend accepts `participant_id` and `experiment_id` sent as
  numbers again and treats them as strings, also when it looks up a
  blacklisted participant or the previous round; since the Pydantic 2 upgrade
  a number failed validation and no conversation was created (SIM-82)

### Security

### Removed

- Kubernetes manifests, Helm chart and the `script/` wrappers for Docker Compose

## [1.0.0] - 2025-11-03

### Added

[unreleased]: https://github.com/center-for-humans-and-machines/simple-chat/compare/v1.0.0...HEAD
[1.0.0]: https://github.com/center-for-humans-and-machines/simple-chat/releases/tag/v1.0.0
