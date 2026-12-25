# Change Log

All notable changes to this project will be documented in this file.
This project adheres to [Semantic Versioning](http://semver.org/).

## [ Unreleased ] - ReleaseDate

### Added

- `ReportZones` now implements `FusedIterator`.
  ([#3](https://github.com/asomers/freebsd-zonecmd/pull/3))

### Fixed

- `ZonedDevice::report_zones` will now report some write pointers as `None`
  that were previously incorrectly reported due to vendor-specific behavior.
  ([#3](https://github.com/asomers/freebsd-zonecmd/pull/3))
