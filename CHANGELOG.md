# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.2.6] - 2026-12-10

### Changed

- time is pinned to v0.0.21.

## [0.2.5] - 2026-12-01

### Changed

- time is pinned to v0.0.20.

## [0.2.4] - 2026-11-26

### Changed

- time is pinned to v0.0.19.

## [0.2.3] - 2026-11-17

### Changed

- time is pinned to v0.0.18.

## [0.2.2] - 2026-11-17

### Changed

- time is pinned to v0.0.17, which keeps `jolt build --tree-shake` working for apps that require `jolt.time.fmt`. time now needs jolt v0.8.24 or newer.

## [0.2.1] - 2026-11-09

### Changed

- time is pinned to v0.0.15, which adds Locale display names and OffsetTime field access. There is no API change here.

## [0.2.0] - 2026-11-09

### Changed

- Integers past 64 bits are written as `~n` and read back as native integers. Before, they were written as `~i` and read back as nil.
- Ratios are written with the ratio extension, and BigDecimals as `~f`, the way transit-clj does. They were written as doubles before.
- time is pinned to v0.0.13.
- The README shows real write output, the test command and the number types.

### Fixed

- `~b` decodes as base64 bytes, not a Bigint.

## [0.1.1] - 2026-10-15

### Added

- The jolt-lang/time dependency, which `clojure.data.json` needs to load. `jolt.transit` requires `jolt.time` ahead of data.json.

### Changed

- time is pinned to v0.0.11.

## [0.1.0] - 2026-06-24

### Added

- A reader and writer for the Transit 0.8 JSON wire format on jolt, through two functions: `jolt.transit/write` encodes a value to a transit-JSON string and `jolt.transit/read` decodes one.
- It passes the transit-format compliance suite: 52 golden assertions, 189 cross-implementation round-trips against transit-clj, and a corpus self-check.
- JSON comes from `org.clojure/data.json` v2.5.2 as a `deps.edn` dependency.
