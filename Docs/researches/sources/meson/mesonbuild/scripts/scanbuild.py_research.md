# Research: sources/meson/mesonbuild/scripts/scanbuild.py

## Purpose
Runs Clang `scan-build` over a Meson project by configuring a temporary build directory and compiling it with Ninja under scan-build.

## Important APIs/Data Structures
`scanbuild(exelist, srcdir, blddir, privdir, logdir, subprojdir, args)` performs the actual workflow. `run(args)` collects paths, Meson command args, stored command-line machine files, and scan-build executable.

## Control Flow
`run()` removes old scanbuild logs, reads Meson's command-line file, appends absolute cross/native files, detects scan-build, and calls `scanbuild`. `scanbuild` creates a temp build dir in `meson-private`, runs Meson setup, then runs `scan-build --exclude <subprojdir> -o <logdir> ninja -C <temp> -jN`; it removes the temp dir only on success.

## Dependencies
Uses Meson `tooldetect.detect_scanbuild`, `detect_ninja`, command-line file parser, `windows_proof_rmtree`, and `determine_worker_count`.

## Integration Points
Supports Meson's scan-build developer command and reuses stored setup configuration to keep analyzer builds consistent with the real build.

## Risks
Failure intentionally leaves temp dirs for debugging. If `detect_ninja()` returns `None`, command construction can fail. Stored cross/native file parsing relies on `literal_eval` of command-line properties.

## Test/Build Signals
Successful runs produce scan-build reports under `meson-logs/scanbuild` and remove the temp build. Tests should cover machine-file propagation, missing scan-build, setup failure, compile failure, and temp-dir cleanup behavior.
