# `@nanocell/dsh-nanocell`

DeepSeek Harness (DSH / Cordis) plugin providing a consistent cross-platform Linux Bash environment (macOS, Linux, and Windows), policy-guarded sandboxed filesystem, and QuickJS Programmatic Tool Calling (PTC) runtime powered by [Nanocell](https://github.com/nanocell-labs/nanocell).

## Features

- **Cross-platform Linux Bash & sandboxed filesystem** (`ctx.shell`, `ctx.fs`) with 3-layer CoW/RO mount isolation (`@nanocell/harness-runtime`).
- **In-process QuickJS PTC runtime** (`ctx.ptcRuntime`) under `PolicyVfs` with namespaced `PtcToolBus` bindings, read-only `~/nanocell/tools/*.d.ts` stubs, and built-in `fetch`/`axios`.
- **Shared elastic memory pool** (`memoryLimitMb`, default `512 MiB` pool / `256 MiB` per tool) enforced across WASI/Bash, embedded JS/Python, and PTC QuickJS.
- **Interactive host-access grants & Web UI** — browse-only `/host` discovery, per-session access approval panel, and bilingual WASI ToolPacks auto-scan settings UI (`@nanocell/toolbox-office`, `@nanocell/toolbox-typst`, and custom packs).
- **Optional OS Sandbox** — automatically installs `@nanocell/runtime-wasm-os` (`unkernel`) on Node.js 24+.
- **Live plugin & WASI HMR** — hot-reload host code, browser bundle, and rebuilt `.wasm` components inside a running DSH instance.

## Requirements

- Node.js `>= 22.18.0` (Node.js 24+ recommended)
- DeepSeek Harness (`dsh`) `^0.4.0-alpha.1`

## Development

```sh
pnpm install
pnpm build
pnpm typecheck
pnpm test
```

See [DEVELOPMENT.md](./DEVELOPMENT.md) for the local DSH hot-reload loop and profile setup.

## License

[MIT](./LICENSE)
