# Change Log

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [3.5.1] - 2026-12-12

_No changes in this release._

## [3.5.0] - 2026-12-01

### Fixed

- `queryFromResponse()` parses the complete HTML document even if the seekable response body has already been read.

## [3.4.0] - 2026-11-24

_No changes in this release._

## [3.3.2] - 2026-10-25

_No changes in this release._

## [3.3.1] - 2026-10-16

_No changes in this release._

## [3.3.0] - 2026-09-24

### Fixed

- Preserve quotes and backslashes in XPath literals for attribute selectors and `:contains()` / `:lang()` arguments

### Security

- Encode XPath string literals safely and validate interpolated element/attribute names to prevent XPath injection

## [3.2.1] - 2026-09-11

_No changes in this release._

## [3.2.0] - 2026-07-02

_No changes in this release._

## [3.1.1] - 2026-06-10

_No changes in this release._

## [3.1.0] - 2026-05-18

_No changes in this release._

## [3.0.0] - 2026-02-19

The version 3.0.0 marks the transition of the Berlioz Framework to a **Monorepo** structure.

Why this move?

- **Consistency:** Ensures all Berlioz components are tested and released together, preventing version mismatches.
- **Maintenance:** Simplifies the management of issues and pull requests by centralizing them in one place.
- **Better CI/CD:** Global testing ensures that a change in one package never breaks another.
