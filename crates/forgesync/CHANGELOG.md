# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.2.0](https://github.com/joshka/forgesync/compare/v0.1.2...v0.2.0) - 2027-01-02

### Other

- Update Rust crate rstest to 0.29.0 ([#26](https://github.com/joshka/forgesync/pull/26))
- Simplify the codebase: remove duplication, wrappers, and restating comments ([#16](https://github.com/joshka/forgesync/pull/16))
- Render acquisition progress with indicatif ([#14](https://github.com/joshka/forgesync/pull/14))

## [0.1.2](https://github.com/joshka/forgesync/compare/v0.1.1...v0.1.2) - 2026-10-01

### Fixed

- show acquisition progress by default ([#7](https://github.com/joshka/forgesync/pull/7))
- prevent SQLite pool timeouts during lease renewal ([#13](https://github.com/joshka/forgesync/pull/13))

### Other

- release v0.1.1
- Fix CLI runtime IO and signal drivers

## [0.1.1](https://github.com/joshka/forgesync/compare/v0.1.0...v0.1.1) - 2026-09-30

### Other

- Fix CLI runtime IO and signal drivers
