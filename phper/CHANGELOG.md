# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.19.2](https://github.com/phper-framework/phper/compare/phper-v0.19.1...phper-v0.19.2) - 2027-01-01

### Other

- Fix ZArr accessors borrowing from the array ([#281](https://github.com/phper-framework/phper/pull/281))

## [0.19.1](https://github.com/phper-framework/phper/compare/phper-v0.19.0...phper-v0.19.1) - 2026-12-10

### Other

- updated the following local packages: phper-sys, phper-build, phper-alloc

## [0.19.0](https://github.com/phper-framework/phper/compare/phper-v0.18.0...phper-v0.19.0) - 2026-11-23

### Added

- [**breaking**] adopt triple licensing with MulanPSL-2.0, Apache-2.0, and MIT ([#277](https://github.com/phper-framework/phper/pull/277))
- support PHP 8.6 ([#266](https://github.com/phper-framework/phper/pull/266))

### Other

- [**breaking**] drop PHP 7.0 support ([#276](https://github.com/phper-framework/phper/pull/276))
- migrate tutorials to a versioned mdBook website ([#273](https://github.com/phper-framework/phper/pull/273))

## [0.18.0](https://github.com/phper-framework/phper/compare/phper-v0.17.5...phper-v0.18.0) - 2026-11-17

### Added

- add typed static properties ([#251](https://github.com/phper-framework/phper/pull/251))
- [**breaking**] add union types to arguments and returns ([#250](https://github.com/phper-framework/phper/pull/250))
- add typed and readonly class properties ([#249](https://github.com/phper-framework/phper/pull/249))
- [**breaking**] support defaults on class and untyped args ([#248](https://github.com/phper-framework/phper/pull/248))
- add ClassEntity::set_final to declare a class final ([#246](https://github.com/phper-framework/phper/pull/246))

### Fixed

- pass log messages as an argument, not a format ([#265](https://github.com/phper-framework/phper/pull/265))
- declare iterable arguments untyped on PHP 7.0 ([#263](https://github.com/phper-framework/phper/pull/263))
- prevent abort when a required argument follows an optional one ([#244](https://github.com/phper-framework/phper/pull/244))

### Other

- *(deps)* update all dependencies ([#257](https://github.com/phper-framework/phper/pull/257))
- split version-independent checks into a lint job ([#245](https://github.com/phper-framework/phper/pull/245))
- Revert materialize_missing feature, refactor CI workflow ([#243](https://github.com/phper-framework/phper/pull/243))

## [0.17.5](https://github.com/phper-framework/phper/compare/phper-v0.17.4...phper-v0.17.5) - 2026-06-26

### Other

- simplify materialize_missing to accept full defaults list ([#241](https://github.com/phper-framework/phper/pull/241))

## [0.17.4](https://github.com/phper-framework/phper/compare/phper-v0.17.3...phper-v0.17.4) - 2026-06-25

### Added

- add materialize_missing for optional parameters ([#239](https://github.com/phper-framework/phper/pull/239))

## [0.17.3](https://github.com/phper-framework/phper/compare/phper-v0.17.2...phper-v0.17.3) - 2026-06-23

### Added

- Enhance CI configuration with debug options for PHP versions ([#236](https://github.com/phper-framework/phper/pull/236))
- Add documentation attributes for global macros ([#233](https://github.com/phper-framework/phper/pull/233))
- Add ZValRef and ZValMut enums ([#232](https://github.com/phper-framework/phper/pull/232))
- Implement conversion traits for ZVal ([#231](https://github.com/phper-framework/phper/pull/231))
- Update configuration for PHP 8.1+ enum support and adjust linting ([#227](https://github.com/phper-framework/phper/pull/227))

### Other

- Refactor type hints, improve CI workflows, and enhance safety comments ([#237](https://github.com/phper-framework/phper/pull/237))
- Implements more elements for FromZVal/FromZValMut ([#234](https://github.com/phper-framework/phper/pull/234))
- Update README ([#230](https://github.com/phper-framework/phper/pull/230))
- Add ZTS Support ([#229](https://github.com/phper-framework/phper/pull/229))

## [0.17.2](https://github.com/phper-framework/phper/compare/phper-v0.17.1...phper-v0.17.2) - 2025-12-08

### Other

- Adds 8.5 ([#225](https://github.com/phper-framework/phper/pull/225))

## [0.17.1](https://github.com/phper-framework/phper/compare/phper-v0.17.0...phper-v0.17.1) - 2025-10-09

### Fixed

- Update feature attribute for documentation configuration ([#224](https://github.com/phper-framework/phper/pull/224))
- fix invocation of functions with type hint ([#220](https://github.com/phper-framework/phper/pull/220))

### Other

- adding functions for interacting with execution context ([#221](https://github.com/phper-framework/phper/pull/221))
- adding function start and end line number ([#219](https://github.com/phper-framework/phper/pull/219))
- provide access to return_value, function's type, filename, line number ([#217](https://github.com/phper-framework/phper/pull/217))

## [0.17.0](https://github.com/phper-framework/phper/compare/phper-v0.16.1...phper-v0.17.0) - 2025-07-03

### Added

- Add raw pointer casting methods for EBox ([#213](https://github.com/phper-framework/phper/pull/213))
- Add HTML logo URL to documentation for improved branding ([#210](https://github.com/phper-framework/phper/pull/210))

### Fixed

- Fix ZArr drop ([#212](https://github.com/phper-framework/phper/pull/212))
- Update README structure for better alignment and presentation ([#209](https://github.com/phper-framework/phper/pull/209))

### Other

- Migration of ZString, ZArray, ZObject to EBox ([#208](https://github.com/phper-framework/phper/pull/208))

## [0.16.1](https://github.com/phper-framework/phper/compare/phper-v0.16.0...phper-v0.16.1) - 2025-05-01

### Added

- Introduce new_persistent method for ZString ([#204](https://github.com/phper-framework/phper/pull/204))
- Enhance enum functionality with access methods ([#203](https://github.com/phper-framework/phper/pull/203))
- Add preliminary support for enums ([#201](https://github.com/phper-framework/phper/pull/201))

## [0.16.0](https://github.com/phper-framework/phper/compare/phper-v0.15.1...phper-v0.16.0) - 2025-04-04

### Added

- [**breaking**] rename `bind_*` to `bound_*` ([#192](https://github.com/phper-framework/phper/pull/192))

### Other

- allow static interface methods ([#198](https://github.com/phper-framework/phper/pull/198))
- update readme and remove dep once_cell ([#196](https://github.com/phper-framework/phper/pull/196))
- optimizing `extends` and `implements` ([#193](https://github.com/phper-framework/phper/pull/193))
- improve Interface::extends and ClassEntry::extends ([#190](https://github.com/phper-framework/phper/pull/190))
- refactor ClassEntity.implements ([#189](https://github.com/phper-framework/phper/pull/189))
- [breaking] add argument and return value type-hints ([#187](https://github.com/phper-framework/phper/pull/187))
