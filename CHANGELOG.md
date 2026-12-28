# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.4.8](https://github.com/ccostes/rtl-sdr-rs/compare/v0.4.7...v0.4.8) - 2026-12-28

### Fixed

- refresh the R82xx demodulator IF when changing PPM
- apply the frequency correction to the IF and stop it overflowing above 127 ppm

## [0.4.7](https://github.com/ccostes/rtl-sdr-rs/compare/v0.4.6...v0.4.7) - 2026-12-27

### Added

- derive common traits and mark UsbDeviceSignature non-exhaustive
- make the list of known devices public

### Fixed

- restore the IF frequency and spectrum inversion when leaving direct sampling

### Other

- Merge pull request #60 from killzoner/public-known-devices

## [0.4.6](https://github.com/ccostes/rtl-sdr-rs/compare/v0.4.5...v0.4.6) - 2026-12-25

### Fixed

- return an error when the file descriptor is negative

## [0.4.5](https://github.com/ccostes/rtl-sdr-rs/compare/v0.4.4...v0.4.5) - 2026-12-19

### Fixed

- return an error when no supported tuner is found

## [0.4.4](https://github.com/ccostes/rtl-sdr-rs/compare/v0.4.3...v0.4.4) - 2026-12-19

### Fixed

- compile for Android by skipping USB enumeration there

### Other

- align R82xx gain comment with stable rustfmt

## [0.4.3](https://github.com/ccostes/rtl-sdr-rs/compare/v0.4.2...v0.4.3) - 2026-10-27

### Added

- support the RTL-SDR Blog V4L (V4 Lite)

### Fixed

- continue opening a device whose EEPROM read fails

### Other

- Merge pull request #49 from ky0615/feat/rtl-sdr-blog-v4l

## [0.4.2](https://github.com/ccostes/rtl-sdr-rs/compare/v0.4.1...v0.4.2) - 2026-08-23

### Fixed

- mark device closed after teardown

### Other

- call close() on Drop
- make close() idempotent

## [0.4.1](https://github.com/ccostes/rtl-sdr-rs/compare/v0.4.0...v0.4.1) - 2026-08-23

### Other

- Merge pull request #45 from ccostes/codex/async-control-plane

## [0.4.0](https://github.com/ccostes/rtl-sdr-rs/compare/v0.3.3...v0.4.0) - 2026-08-23

### Other

- [**breaking**] migrate USB backend to nusb

### Added

- Continuous, cancellable IQ streaming through `RtlSdr::read_async`
- Owned asynchronous IQ streams through `RtlSdr::into_async_reader`, including
  acknowledged frequency, gain, and sample-rate control while streaming

### Changed

- **Breaking:** replace the public `rusb` error payload with backend-neutral
  `UsbError` and `UsbErrorKind` types; the next release must be 0.4.0
- Use `nusb` instead of `rusb` for USB enumeration, control transfers, and bulk
  transfers

## [0.3.3](https://github.com/ccostes/rtl-sdr-rs/compare/v0.3.2...v0.3.3) - 2026-05-31

### Other

- format codebase with rustfmt

## [0.3.2](https://github.com/ccostes/rtl-sdr-rs/compare/v0.3.1...v0.3.2) - 2026-05-31

### Other

- Fix `rtl_tcp` IPv6 listen address parsing
- Fix R82xx `read_gain` to return cumulative gain in tenths of dB
- Require tuner backends to be `Send + Sync`
- Add README badges

## [0.3.1](https://github.com/ccostes/rtl-sdr-rs/compare/v0.3.0...v0.3.1) - 2026-02-10

### Other

- Fix panic in _xtal_check
- Run cargo clippy --fix
- Propagate up USB errors instead of swallowing
- Reduce cost of opening / enumerating devices

## [0.3.0](https://github.com/ccostes/rtl-sdr-rs/compare/v0.2.1...v0.3.0) - 2026-01-28

### Added

- device enumeration and sensor API

### Other

- Update readme
- Fix issues from PR that maybe wasn't ready to merge - whoops
- eliminate scan-then-reopen
- select by index or by filters

## [0.2.1](https://github.com/ccostes/rtl-sdr-rs/compare/v0.2.0...v0.2.1) - 2025-11-02

### Fixed

- `div_buf_cur` assigned twice when `rtl_sdr_blog` feature is enabled

### Other

- Test all features in github automation
