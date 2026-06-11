# Research: sources/mold/third-party/zlib/configure

Source group: `group-007427-8251537eaf7b`
Grouped report: `Docs/researches/groups/group-007427-8251537eaf7b_research.md`

## `sources/mold/third-party/zlib/configure`
- Standalone shell configure script for non-CMake builds. It detects compiler/toolchain/platform capabilities, decides shared/static build settings, patches `zconf.h`, and emits `Makefile` plus `zlib.pc`.
- Important symbols/config: command-line switches like `--static`, `--64`, `--zprefix`, `--solo`, `--cover`, `--debug`, `--sanitize`; feature probes for `size_t`, `off64_t`, `fseeko`, `strerror`, `unistd.h`, `stdarg.h`, `vsnprintf`/`snprintf`, and GCC visibility; final substitution into `Makefile.in`.
- Dependencies/integration: consumes `zlib.h`, `zconf.h.in`, `Makefile.in`, `zlib.pc.in`; output drives the classic make-based build and encodes ABI/platform knobs through `CFLAGS`/`SFLAGS` and edited `zconf.h`.
- Risks/study notes: it rewrites `zconf.h` in place using `sed`, heavily depends on shell/compiler behavior, and contains many platform branches; good source for understanding supported legacy targets and symbol-visibility/security fallbacks.
