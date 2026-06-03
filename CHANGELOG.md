# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.5] - 2026-06-03

### Fixed

- Fixed UPM CLI installation path in sign and release workflow to avoid adding it to the package.

## [1.0.4] - 2026-05-18

### Added

- Added methods to generate random points and quaternions.
- Added methods to derive and hash seeds from bytes, ints, floats, and vectors.

## [1.0.3] - 2026-05-18

### Changed

- Updated author field in `package.json`.

## [1.0.2] - 2026-05-18

### Security

- Added sign and release workflow to sign and release a UPM package when a Git tag is pushed.

## [1.0.1] - 2026-05-11

### Added

- Added `RandomNumberGenerator` constructor for seeds of type `int?` that defaults to the default seed.
- Added methods to derive seeds by hasing them with a string key.

## [1.0.0] - 2026-02-14

### Added

- Random number generator class to use for seeded random number generation.
- Choosing and sampling random items from enumerables.
- Choosing weighted items from enumerables
- Shuffling enumerables.