# Changelog

## [0.1.8](https://github.com/jannschu/maintenance-response/compare/v0.1.7...v0.1.8) (2026-11-30)


### Bug Fixes

* **deps:** update dependencies ([5e3124a](https://github.com/jannschu/maintenance-response/commit/5e3124a956c23d686a0ff1c963e45f28bd0d3c0c))

## [0.1.7](https://github.com/jannschu/maintenance-response/compare/v0.1.6...v0.1.7) (2026-04-08)


### Bug Fixes

* allocate buffer for file content instead of reading in chunks ([6cbc084](https://github.com/jannschu/maintenance-response/commit/6cbc08481cad4059e25d3f5e7ee5719c09676b2b))
* use fixed version of http-wasm dependency ([8f1e490](https://github.com/jannschu/maintenance-response/commit/8f1e4900f6f2a55d408c4885e1377e49868889db))

## [0.1.6](https://github.com/jannschu/maintenance-response/compare/v0.1.5...v0.1.6) (2026-03-16)


### Features

* automate releases with release-please ([06842cf](https://github.com/jannschu/maintenance-response/commit/06842cfc7417bea2c960cf3964d7cf9a1632d5f6))


### Bug Fixes

* attach zip to releases that is required by traefik plugins ([ff05d0e](https://github.com/jannschu/maintenance-response/commit/ff05d0e1e05ff4e00e0e75e06bb9493596877900))
* correct release-please config for README version and release title ([65010cc](https://github.com/jannschu/maintenance-response/commit/65010ccb6df4b3146b96013e7a4c9916124a55fd))
* release-please versioning ([07a0103](https://github.com/jannschu/maintenance-response/commit/07a01031b70ee9f04dd85358c45d94c19fb54b68))
* Version not updated by last release ([52c44bb](https://github.com/jannschu/maintenance-response/commit/52c44bb1bf8c532fd9742157fc864212ac285898))
* version update in README ([36a4592](https://github.com/jannschu/maintenance-response/commit/36a459264199b465e5303204805aa400ba41844b))

## [0.1.5](https://github.com/jannschu/maintenance-response/compare/v0.1.4...v0.1.5) (2026-02-10)

### Bug Fixes

- attach zip to releases that is required by traefik plugins ([ff05d0e](https://github.com/jannschu/maintenance-response/commit/ff05d0e1e05ff4e00e0e75e06bb9493596877900))

## [0.1.4](https://github.com/jannschu/maintenance-response/compare/v0.1.3...v0.1.4) (2026-02-09)

### Bug Fixes

- version update in README ([36a4592](https://github.com/jannschu/maintenance-response/commit/36a459264199b465e5303204805aa400ba41844b))

## [0.1.3](https://github.com/jannschu/maintenance-response/compare/v0.1.2...v0.1.3) (2026-02-09)

### Features

- automate releases with release-please ([06842cf](https://github.com/jannschu/maintenance-response/commit/06842cfc7417bea2c960cf3964d7cf9a1632d5f6))

### Bug Fixes

- correct release-please config for README version and release title ([65010cc](https://github.com/jannschu/maintenance-response/commit/65010ccb6df4b3146b96013e7a4c9916124a55fd))
- release-please versioning ([07a0103](https://github.com/jannschu/maintenance-response/commit/07a01031b70ee9f04dd85358c45d94c19fb54b68))

## [0.1.2](https://github.com/jannschu/maintenance-response/compare/v0.1.1...v0.1.2) (2025-08-17)

### Bug Fixes

- Use static reference to WASM file

### Build

- Add wasm-opt call to release build workflow
- Bump http-wasm-guest dependency

## [0.1.1](https://github.com/jannschu/maintenance-response/compare/v0.1.0...v0.1.1) (2025-07-14)

### Bug Fixes

- Fix example in README to include version

### Dependencies

- Update dependency

## [0.1.0](https://github.com/jannschu/maintenance-response/releases/tag/v0.1.0) (2025-07-11)

### Features

- Initial implementation as a Traefik WASM plugin
- Custom response content based on `Accept` header (content negotiation)
- Request filtering using Cloudflare Wirefilter syntax
- Rewrite in Rust

### Tests

- Add end-to-end tests for enabling and content negotiation
- Add tests for filter language

### Build

- Add CI workflow for running tests
- Add separate build and release workflow
