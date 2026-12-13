# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.2.0](https://github.com/lasantosr/matter-gate/compare/matter-spec-v0.1.0...matter-spec-v0.2.0) - 2026-12-13

### Added

- *(spec)* enrich SpecRegistry with UI metadata and deduplicate descriptors ([#12](https://github.com/lasantosr/matter-gate/pull/12))
- *(spec)* [**breaking**] expose IM metadata in SpecRegistry and honor XML defaults ([#11](https://github.com/lasantosr/matter-gate/pull/11))
- *(matter-spec)* [**breaking**] replace cluster-* Cargo features with build.rs rustc-cfgs ([#3](https://github.com/lasantosr/matter-gate/pull/3))

### Other

- *(spec)* [**breaking**] split modules, migrate chrono to jiff, and add IntegerMode ([#10](https://github.com/lasantosr/matter-gate/pull/10))
- [**breaking**] flatten Endpoint, type Command/Event payloads, and unify from_model ([#9](https://github.com/lasantosr/matter-gate/pull/9))

## [0.1.0]

- Initial release.
