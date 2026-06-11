# Research: sources/systemtap/stapbpf/Makefile.am

Source group: `group-007662-631571065ca1`
Grouped report: `Docs/researches/groups/group-007662-631571065ca1_research.md`

## `sources/systemtap/stapbpf/Makefile.am`
- Purpose: Automake source for building/installing `stapbpf` when BPF declarations are available.
- Important symbols/config:
  - Conditional build gate: `if HAVE_BPF_DECLS`.
  - Sources: `stapbpf.cxx`, `bpfinterp.cxx`, `libbpf.c`, `../staputil.cxx`, `../staprun/start_cmd.c`.
  - Hardening/build flags: warnings, optional `-Werror`, PIE compile/link flags, install-time path macros in `AM_CPPFLAGS`.
  - Links against `$(stapbpf_LIBS)`, `-lpthread`, and `$(debuginfod_LIBS)`.
  - `git_version.stamp` forces regeneration of top-level `git_version.h`.
  - `install-exec-hook` sets group `stapusr` and mode `04110` when installed as root.
- Dependencies:
  - Automake/autoconf substitutions, debuginfod flags/libs, pthreads.
- Integration role:
  - Defines how the BPF loader is built and installed in the SystemTap tree.
- Risks:
  - Privileged install hook changes ownership/mode at install time; packaging must account for that.
- Study notes:
  - Source of truth is this file; `Makefile.in` is generated from it.
