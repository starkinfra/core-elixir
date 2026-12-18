# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/)
and this project adheres to the following versioning pattern:

Given a version number MAJOR.MINOR.PATCH, increment:

- MAJOR version when the **API** version is incremented. This may include backwards incompatible changes;
- MINOR version when **breaking changes** are introduced OR **new functionalities** are added in a backwards compatible manner;
- PATCH version when backwards compatible bug **fixes** are implemented.


## [Unreleased]

## [0.3.0] - 2026-12-18
### Changed
- starkbank-ecdsa to v2.0.0

## [0.2.0] - 2026-12-01
### Added
- patch_multi and patch_multi! functions, the PATCH counterpart of post, to update several resources in one request
### Fixed
- plural of resource names ending in "ch", "sh" or "x", which now take "es" (speech becomes speeches)

## [0.1.6] - 2024-09-11
### Added
- Add stark-core basic resources and unit tests
### Changed
- starkcore to v0.1.6