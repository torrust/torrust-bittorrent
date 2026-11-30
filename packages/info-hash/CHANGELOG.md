# Changelog

All notable changes to `torrust-info-hash` are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this crate
adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.3.0] - 2026-11-30

### Changed

- **Breaking:** `ConversionError` no longer records the source location of the caller. The
  `location` field was removed from the `NotEnoughBytes` and `TooManyBytes` variants, and the
  source path (file, line and column) is no longer part of the error message. The message keeps
  the expected and the actual length, for example
  `not enough bytes for infohash: got 19 bytes, expected 20`.
  Code that matched on `location` must drop it, for example
  `ConversionError::NotEnoughBytes { message, .. }`.

## [0.2.0] - 2026-06-09

### Added

- Re-export `ConversionError`, `INFO_HASH_BYTES_LEN` and `fixture` from the crate root.

## [0.1.0]

### Added

- Initial release: the BitTorrent `InfoHash` v1 type, extracted from `bittorrent-primitives`.
