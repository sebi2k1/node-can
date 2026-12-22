# Changelog

## [4.3.4] - 2026-12-22

### Fixed
- Reject invalid signal offsets before integer conversion and use overflow-safe
  bounds checks when encoding and decoding CAN/CAN-FD signals.
- Correct signal extraction and encoding beyond byte 7 of CAN-FD frames,
  preserve the high word when reconstructing decoded values, and honor signal
  minimum and maximum bounds of zero.
- Stop the channel reader thread before closing its socket, release initialized
  synchronization resources, and prevent duplicate stop cleanup. Reset the stop
  guard on each start so restarted channels can stop and release their handles.

## [4.3.3] - 2026-12-19

### Changed
- Update `node-gyp` to 13.2.0 (the only runtime dependency change).
- Update dev tooling: `@typescript-eslint/parser` 8.76.0,
  `@typescript-eslint/eslint-plugin` 8.75.0, eslint 10.17.0, prettier 3.10.3,
  eslint-config-prettier 10.2.0, globals 17.15.0, and `@types/node` 26.6.12.
  TypeScript stays on 6.x until typescript-eslint supports TypeScript 7.

### Fixed
- Install `linux-modules-extra` in CI only when the `vcan` module is not
  already available, since newer runner kernels ship it in `linux-modules`.

## [4.3.2] - 2026-10-03

### Security
- Update locked transitive dependencies to patched versions: `undici` 8.11.2,
  `js-yaml` 3.15.2 / 5.4.2, and `brace-expansion` 5.0.12.

### Fixed
- Refresh Ubuntu package indexes before installing CI prerequisites to avoid
  stale package URLs, and install kernel modules noninteractively.

## [4.3.1] - 2026-09-05

### Fixed
- `RawChannel` no longer stops permanently when a raw CAN socket reports the
  recoverable `ENETDOWN` or `ENOBUFS` conditions through `POLLERR`. Pending
  socket errors are inspected and cleared with `SO_ERROR`, allowing reception
  to resume without consuming a queued CAN frame. Permanent interface removal
  (`ENODEV`), hangups, invalid descriptors, and other polling failures still
  stop the channel.

## [4.1.0] - 2026-05-17

### Fixed
- **Regression vs 4.0.7**: `onMessage` callbacks are now invoked via
  `napi_make_callback` instead of plain `napi_call_function`. This restores
  the behaviour of the old NaN implementation, which called
  `node::MakeCallback` (and therefore ran a microtask checkpoint and fired
  async hooks after each callback). Without this, adapters that queue work
  via Promises or `setImmediate` inside `onMessage` could not keep up with
  incoming frames, producing "evaluation overloaded" warnings and "bad frame"
  errors (reported against ioBroker.e3oncan).
- Exceptions thrown by `onMessage` or `onStopped` callbacks are now forwarded
  to Node.js via `napi_fatal_exception` (matching the old `Nan::FatalException`
  behaviour) instead of being silently dropped with the JS exception left
  pending, which could corrupt subsequent frame objects.

### Changed
- Migrated native addon from `nan` to `node-addon-api` (N-API). The binary
  is now ABI-stable across Node.js major versions: a module compiled for
  Node.js 20 loads unchanged on Node.js 22 and 24 without recompilation.
  This resolves a common issue where upgrading Node.js silently broke
  downstream packages (e.g. ioBroker adapters) until a manual rebuild was
  performed. The JavaScript API is unchanged.

### Added
- `Dockerfile.build-test` for verifying compilation on Linux without a
  physical CAN interface.

## [4.0.7] - 2024-03-13

### Changed
- Bump brace-expansion from 1.1.11 to 1.1.12.
- Upgrade NAN.

## [4.0.6] - 2022-11-14

### Added
- `err` boolean type to `can.d.ts` Message.
