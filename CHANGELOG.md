# Change Log

All notable changes to this project will be documented in this file.
This project adheres to [Semantic Versioning](http://semver.org/).

## [ Unreleased ] - ReleaseDate

### Added

- Added `ZoneCondition::Inactive` (`DISK_ZONE_COND_INACTIVE`).
  ([#3](https://github.com/asomers/freebsd-zonecmd/pull/3))

- `ReportZones` now implements `FusedIterator`.
  ([#3](https://github.com/asomers/freebsd-zonecmd/pull/3))

- `ReportZones` now provides a `size_hint` based on remaining zone entries.
  ([#3](https://github.com/asomers/freebsd-zonecmd/pull/3))

### Removed

- `DEFAULT_CHUNKSIZE` is no longer part of the public API.
  ([#3](https://github.com/asomers/freebsd-zonecmd/pull/3))

### Fixed

- `ZonedDevice::report_zones` will now report some write pointers as `None`
  that were previously incorrectly reported due to vendor-specific behavior.
  ([#3](https://github.com/asomers/freebsd-zonecmd/pull/3))

- `report_zones` no longer wraps the next starting LBA if a drive reports a
  bogus zone length.
  ([#3](https://github.com/asomers/freebsd-zonecmd/pull/3))

- `Gzoned`'s `Drop` implementation no longer panics if the thread is already
  panicking.
  ([#3](https://github.com/asomers/freebsd-zonecmd/pull/3))
