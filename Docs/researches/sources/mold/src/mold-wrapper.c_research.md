# Research: sources/mold/src/mold-wrapper.c

Source group: `group-007380-f6ec1af6feeb`
Grouped report: `Docs/researches/groups/group-007380-f6ec1af6feeb_research.md`

## `sources/mold/src/mold-wrapper.c`
- Purpose: LD-preload style wrapper that intercepts exec/spawn calls and substitutes mold when the invoked program is a linker (`ld`, `ld.lld`, `ld.gold`, `ld.bfd`, `ld.mold`).
- Important symbols/configuration: `get_mold_path` reads `MOLD_PATH`; `debug_print` gated by `MOLD_WRAPPER_DEBUG`; wrappers for `execvpe`, `execve`, `execl`, `execlp`, `execle`, `execv`, `execvp`, `posix_spawn`, `posix_spawnp`; helper `is_ld`.
- Dependencies: libc `exec*`, `posix_spawn*`, `dlsym(RTLD_NEXT, ...)`, `putenv`, varargs utilities, `alloca`.
- Integration role: external toolchain integration shim, not part of the linker core. It makes existing build systems route linker invocations to mold without changing command lines broadly.
- Risks: `execvpe` resolves `RTLD_NEXT` symbol `"execvp"` rather than `"execvpe"`, then applies `envp` via `putenv`; that mutates process environment and depends on libc symbol behavior. Wrapper correctness depends on basename heuristics in `is_ld`.
- Study notes: useful for understanding deployment strategy: mold can be injected by interposing process-launch functions instead of replacing binaries on disk.
