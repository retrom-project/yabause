# Yabause Web Core Build for Retrom

This directory builds the single-threaded EmulatorJS WebAssembly bundle (`yabause-wasm.data`) for `retrom-runtime` with on-demand HTTP Range Content I/O support.

## What this fork adds

- Enables `-s ASYNCIFY_STACK_SIZE=65536 -s ASYNCIFY_IMPORTS=wasi_snapshot_preview1.fd_read` with `-s ASYNCIFY_REMOVE=...` excluding hot non-I/O Saturn CPU/VDP/SCSP/68k/SCU/SMPC/memory-bus loops (keeping `Cs2Exec`/`cd_drive_exec`/`cd-libretro`/`libchdr`/RetroArch VFS Asyncify-safe) plus `FASTMATH=1` when building with pinned `EmulatorJS/RetroArch` (`6dd4353937ef48b6ec0bfbdbb15d1c5992d86927`), single-thread `EMULATORJS_THREADS=0`, and `HAVE_CHD=0` (core-owned `libchdr`).
- Patches `yabause_libretro.js` via `expose-content-io-asyncify.py` to expose `Module.retromContentIOAsyncify` and `Module.retromWhenAsyncifyDone`, suppress premature `MainLoop.resume()` while `Module.retromContentIOStartupPending` is set, and keep multi-iovec `doReadv` rewind-safe across Asyncify unwinds.

## Local commands

```bash
python3 .github/rpg-runtime/test-expose-content-io-asyncify.py
mkdir -p /tmp/yabause-candidate
.github/rpg-runtime/build-candidate.sh /tmp/yabause-candidate
```
