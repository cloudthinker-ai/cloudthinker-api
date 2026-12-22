# Changelog

All notable changes to `cloudthinker-api` (`openapi.json` and `operations.json`) are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this contract adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.0] - 2026-12-22

### Added

- Initial public OpenAPI 3.1 contract (`openapi.json`, 68 paths) and validated operation table (`operations.json`, 79 operations) for the CloudThinker Public API v1.
- Direct Connection execution operations (`connections.targets.list`, `connections.reads.create`, `connections.executions.get`, `connections.executions.cancel`, `connections.writes.create`, `connections.writes.resume`).
- Workspace, Review, Optimize, Incidents, Approvals, Events, Guardrails, and Token introspection endpoints.
- Deterministic provenance manifest (`manifest.json`) with source commit and per-file SHA-256 digests.
