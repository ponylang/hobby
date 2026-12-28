# Change Log

All notable changes to this project will be documented in this file. This project adheres to [Semantic Versioning](http://semver.org/) and [Keep a CHANGELOG](http://keepachangelog.com/).

## [unreleased] - unreleased

### Fixed


### Added


### Changed

- Update to work with ponyc 0.79.0 ([PR #142](https://github.com/ponylang/hobby/pull/142))

## [0.20.0] - 2026-11-06

### Changed

- Update to work with ponyc 0.78.0 ([PR #135](https://github.com/ponylang/hobby/pull/135))
- Update to work with ponyc 0.78.0 ([PR #136](https://github.com/ponylang/hobby/pull/136))

## [0.19.0] - 2026-10-17

### Changed

- Update to work with pony 0.77.0 ([PR #134](https://github.com/ponylang/hobby/pull/134))

## [0.18.0] - 2026-09-30

### Changed

- Update to work with pony 0.74.0 ([PR #132](https://github.com/ponylang/hobby/pull/132))

## [0.17.0] - 2026-09-27

### Changed

- Update to work with ponyc 0.73.0 ([PR #129](https://github.com/ponylang/hobby/pull/129))

## [0.16.0] - 2026-09-13

### Changed

- Update to work with ponyc 0.72.1 ([PR #128](https://github.com/ponylang/hobby/pull/128))

## [0.15.0] - 2026-09-11

### Changed

- Update to work with ponyc 0.72.0 ([PR #127](https://github.com/ponylang/hobby/pull/127))

## [0.14.0] - 2026-09-07

### Changed

- Update to work with ponyc 0.71.0 ([PR #126](https://github.com/ponylang/hobby/pull/126))

## [0.13.0] - 2026-09-07

### Changed

- SSLContext moved from ssl/net to lori ([PR #125](https://github.com/ponylang/hobby/pull/125))

## [0.12.0] - 2026-09-04

### Changed

- Update to work with ponyc 0.70.0 ([PR #124](https://github.com/ponylang/hobby/pull/124))

## [0.11.0] - 2026-08-21

### Changed

- Require ponyc 0.69.1 or later ([PR #123](https://github.com/ponylang/hobby/pull/123))

## [0.10.0] - 2026-08-07

### Fixed

- Fix streaming responses stalling under several conditions ([PR #114](https://github.com/ponylang/hobby/pull/114))
- Fix a hang when a handler closes the server from a request callback ([PR #114](https://github.com/ponylang/hobby/pull/114))
- Fix a connection wedging under sustained write backpressure ([PR #114](https://github.com/ponylang/hobby/pull/114))
- Fix HTTPS connections receiving more requests after throttling ([PR #114](https://github.com/ponylang/hobby/pull/114))
- Fix a possible write hang under load ([PR #114](https://github.com/ponylang/hobby/pull/114))
- Fix several SSL connection bugs ([PR #114](https://github.com/ponylang/hobby/pull/114))
- Send TLS close_notify on graceful close ([PR #114](https://github.com/ponylang/hobby/pull/114))

### Changed

- SignedCookie.sign() returns a result instead of a plain String ([PR #114](https://github.com/ponylang/hobby/pull/114))
- Require ponyc 0.67.0 or later ([PR #114](https://github.com/ponylang/hobby/pull/114))
- Move to ssl 4.0.0 ([PR #114](https://github.com/ponylang/hobby/pull/114))

## [0.9.0] - 2026-06-30

### Fixed

- Fix idle timeout never closing stalled connections ([PR #107](https://github.com/ponylang/hobby/pull/107))
- Fix connections closed mid-transfer by the idle timeout ([PR #107](https://github.com/ponylang/hobby/pull/107))

### Changed

- Drop support for Windows 10 ([PR #107](https://github.com/ponylang/hobby/pull/107))

## [0.8.3] - 2026-06-22

### Fixed

- Fix server going silent after sending a large response ([PR #106](https://github.com/ponylang/hobby/pull/106))

## [0.8.2] - 2026-06-10

### Fixed

- Fix truncated streaming responses to slow clients ([PR #105](https://github.com/ponylang/hobby/pull/105))

## [0.8.1] - 2026-06-08

### Fixed

- Reject malformed and smuggling-prone HTTP requests ([PR #104](https://github.com/ponylang/hobby/pull/104))
- Accept valid quoted parameters in Transfer-Encoding and Accept headers ([PR #104](https://github.com/ponylang/hobby/pull/104))
- Honor a Connection: close request in all its valid forms ([PR #104](https://github.com/ponylang/hobby/pull/104))
- Combine repeated lines of a comma-separated header when reading it ([PR #104](https://github.com/ponylang/hobby/pull/104))

## [0.8.0] - 2026-05-28

### Fixed

- Recover from idle timer subscription failures ([PR #93](https://github.com/ponylang/hobby/pull/93))

### Changed

- Require ponyc 0.64.0 or later ([PR #101](https://github.com/ponylang/hobby/pull/101))

## [0.7.0] - 2026-04-12

### Fixed

- Fix potential connection hang when timer event subscription fails ([PR #92](https://github.com/ponylang/hobby/pull/92))

### Changed

- Require ponyc 0.63.1 or later ([PR #92](https://github.com/ponylang/hobby/pull/92))

## [0.6.1] - 2026-04-07

### Fixed

- Fix connection stall after large response with backpressure ([PR #85](https://github.com/ponylang/hobby/pull/85))

## [0.6.0] - 2026-04-04

### Fixed

- Reject segments after wildcard in route registration ([PR #77](https://github.com/ponylang/hobby/pull/77))
- Reject empty param and wildcard names in route registration ([PR #78](https://github.com/ponylang/hobby/pull/78))

### Changed

- Separate route compilation from server startup ([PR #80](https://github.com/ponylang/hobby/pull/80))

## [0.5.0] - 2026-04-03

### Fixed

- Fix 405 Allow header to include methods from all matching branches ([PR #68](https://github.com/ponylang/hobby/pull/68))

### Added

- Add request interceptors for synchronous request short-circuiting ([PR #55](https://github.com/ponylang/hobby/pull/55))
- Add response interceptors for synchronous response modification ([PR #57](https://github.com/ponylang/hobby/pull/57))
- Add HTTPS support via serve_ssl() ([PR #75](https://github.com/ponylang/hobby/pull/75))

### Changed

- Remove middleware in favor of interceptors ([PR #57](https://github.com/ponylang/hobby/pull/57))
- Interceptors now run on 404 responses under their path ([PR #59](https://github.com/ponylang/hobby/pull/59))

## [0.4.1] - 2026-03-28

### Fixed

- Fix param and wildcard routes failing when a static route shares a long prefix ([PR #53](https://github.com/ponylang/hobby/pull/53))
- Fix crash when dispose() arrives before connection initialization ([PR #54](https://github.com/ponylang/hobby/pull/54))

### Added

- Add signed cookie support ([PR #47](https://github.com/ponylang/hobby/pull/47))

## [0.4.0] - 2026-03-22

### Fixed

- Fix premature idle timeouts on SSL connections ([PR #43](https://github.com/ponylang/hobby/pull/43))

### Changed

- Redesign handler model to actor-per-request ([PR #42](https://github.com/ponylang/hobby/pull/42))

## [0.3.0] - 2026-03-16

### Added

- Add cookie support ([PR #39](https://github.com/ponylang/hobby/pull/39))
- Add content negotiation ([PR #39](https://github.com/ponylang/hobby/pull/39))

### Changed

- Change `Headers.values()` to yield `Header val` ([PR #39](https://github.com/ponylang/hobby/pull/39))

## [0.2.1] - 2026-03-13

### Added

- Add built-in static file serving handler ([PR #19](https://github.com/ponylang/hobby/pull/19))
- Add caching headers for ServeFiles ([PR #23](https://github.com/ponylang/hobby/pull/23))
- Add automatic index file serving for directories ([PR #24](https://github.com/ponylang/hobby/pull/24))

## [0.2.0] - 2026-02-23

### Fixed

- Buffer pipelined requests during streaming responses ([PR #15](https://github.com/ponylang/hobby/pull/15))

### Added

- Add streaming response support ([PR #14](https://github.com/ponylang/hobby/pull/14))

### Changed

- Return typed result from start_streaming() ([PR #16](https://github.com/ponylang/hobby/pull/16))

## [0.1.0] - 2026-02-22

### Added

- Initial version

