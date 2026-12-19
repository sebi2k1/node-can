# AGENTS.md

Guidance for coding agents working in this repository. `CLAUDE.md` imports this file, so every agent reads the same page.

## What this project is

`socketcan` is a Node.js native addon that wraps the Linux SocketCAN kernel interface, published to npm. It lets JavaScript/TypeScript code send and receive CAN bus messages via virtual or physical CAN interfaces (e.g. `vcan0`).

**Linux only.** The native addon uses Linux-specific headers (`linux/can.h`, `sys/socket.h`). Nothing will build or run on macOS/Windows.

## Build commands

```sh
pnpm install          # builds native addon (node-gyp rebuild) + TypeScript (tsc via prepare)
pnpm run build:all    # explicit: native + TypeScript
pnpm run build:ts     # TypeScript only → dist/
pnpm run configure    # node-gyp configure (rarely needed separately)
pnpm run lint         # eslint --fix
pnpm run test         # mocha (requires vcan0/vcan1 to exist)
```

Before running tests, set up virtual CAN interfaces (requires Linux + kernel modules):
```sh
sh prepare_test_env.sh   # creates vcan0 and vcan1
```

Run a single test file:
```sh
pnpm exec mocha test/test-signal_conversion.js
```

### Docker build validation (use this on macOS)

```sh
docker build -f Dockerfile.build-test -t node-can-build-test .
```

`Dockerfile.build-test` runs `pnpm install` inside a `node:22-bookworm-slim` image, which triggers the native build and TypeScript compilation. Use this to validate changes without a Linux machine.

## Architecture

The package has three layers that work together:

### 1. Native addons (`native/`, built to `build/Release/`)

Two separate `.node` binaries compiled via `node-gyp` using **node-addon-api** (N-API):

- **`can.node`** — wraps Linux SocketCAN sockets. Exports `RawChannel`, which opens a socket, spawns a `pthread` for reading, and uses a `uv_async` handle to deliver frames to the JS event loop. The TypeScript declaration is in `src/can.d.ts`.
- **`can_signals.node`** — pure bit-manipulation. Exports `encodeSignal` / `decodeSignal` for packing/unpacking signal values into/from CAN frame byte buffers. Declaration is in `src/can_signals.d.ts`.

### 2. KCD parser (`src/parse_kcd.ts`)

Parses `.kcd` XML files (CAN database format) into a typed in-memory structure: `Network → Bus → Message → Signal`. Signals carry metadata: bit offset/length, endianness, slope/intercept scaling, min/max, labels, mux info.

### 3. High-level JS/TS API (`src/socketcan.ts` → `dist/socketcan.js`)

The public entry point. Wraps the two native addons and the KCD parser:

- `createRawChannel(name)` / `createRawChannelWithOptions(name, opts)` — thin wrappers around `can.RawChannel`
- `Signal` — extends `kcd.Signal` with a live `value`, `onChange`/`onUpdate` listeners, and bounds checking in `update()`
- `Message` — holds a named map of `Signal` objects, notifies `onMessageUpdate` listeners
- `DatabaseService` — binds a `RawChannel` to a parsed bus definition. On incoming frames it calls `can_signals.decodeSignal` for each signal, applies slope/intercept, and calls `signal.update()`. `send(msgName)` does the reverse: encodes all signal values back into a frame buffer and calls `channel.send()`

### Data flow

```
Linux kernel (SocketCAN)
  ↕  (socket read/write)
can.node (pthread + uv_async)
  ↕  (Napi callbacks)
socketcan.ts / DatabaseService
  ↕  (encodeSignal / decodeSignal)
can_signals.node
```

## Key constraints

- Node.js 22.22.2+, 24.15.0+, or 26+ required (`engines` field enforced)
- Tests import from `../dist/socketcan` — run `pnpm run build:ts` before running tests if you changed TypeScript source
- The `prepare` script runs `tsc` automatically on `pnpm install`, so `dist/` is always populated after install

## Working rules

- A test for a bug fix must fail on the old code; show that it does. If a race
  or lifecycle fix can't be tested that way, leave the test out and say so in
  the PR.
- Before adding flags or counters to guard a race, write down the sequence of
  events that triggers it, based on documented libuv and N-API behavior. If
  there isn't one, don't add the guard.
- `src/can.d.ts` and `src/can_signals.d.ts` are handwritten. Update them when
  the exports in `native/*.cc` change; the compiler won't catch a mismatch.
- Say which tests you didn't run. `test-parsing.js` and
  `test-signal_conversion.js` need Linux but no vcan; the rest need vcan.
  `test-raw_pollerr.js` is skipped unless `NODE_CAN_RUN_PRIVILEGED_TESTS=1` (set
  in CI) and needs root or passwordless sudo.

<!-- graft:start -->
## Graft — repo context graph

This repo is indexed in `graft/`: small linked markdown nodes that explain each
system and carry exact file:line spans. The graph is a local, uncommitted cache
and reflects the code as of the last `graft build`.

Use the graph when it would find code or trace callers faster than searching.
If you already know the file, open it directly. Reuse literal identifiers you
already have (symbol, error string, file name) as the query. New to this repo?
Run `graft map` first — a token-budgeted orientation (dir clusters, hubs,
hotspots), no LLM, no key.

- Run `graft ask "<your question>" --source` → ranked nodes with the relevant
  code spans inlined (each hit's ≤8-line crux by default; `--full` for whole
  definitions when the crux isn't enough). Match the tool to the task shape:
  for understanding or editing, start from the top node and its `covers:`
  file:line spans, and read the current source before editing. For
  exhaustive tasks ("every occurrence / every caller of this pattern"), ranked
  results are top-N, not complete — run `graft grep "<literal>"` instead
  (exhaustive over indexed files, grouped by enclosing symbol), falling back
  to raw `grep -rn` only for unindexed files.
- `graft skeleton <file>` → every definition's signature + span, ~10× cheaper
  than reading the file; use it to skim an API surface.
- `graft callers <symbol>` gives precomputed, exact edges — who calls this.
  Add `--direction out` for what it calls, or `--depth N` to walk
  transitively for the full blast radius. For structural questions, skip
  ranking and use this directly.
- Or browse: the cards under `graft/` mirror the source tree; search there for
  a symbol or filename. `graft/INDEX.md` explains the layout.
- Monorepos and folders of multiple repos rank fairly across sub-projects —
  hits carry `[scope/]` labels naming which one they're from. Narrow with
  `graft ask "<task>" --in <scope>/` once you know where you're working.

If a returned span is truncated ("+N more lines"), open the file at that exact
range before finalizing. Read as much of the source as the change needs; when
the graph and the source disagree, trust the source.

After big code changes, refresh the graph with `graft build` (deterministic,
no API key, $0).
<!-- graft:end -->
