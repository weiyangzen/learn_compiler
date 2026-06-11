# Research: sources/systemtap/stapdyn/Makefile.am

Source group: `group-007662-631571065ca1`
Grouped report: `Docs/researches/groups/group-007662-631571065ca1_research.md`

## `sources/systemtap/stapdyn/Makefile.am`
- Purpose: Automake source for Dyninst-based tools in the `stapdyn` subdir.
- Important symbols/config:
  - Conditional build gate: `if HAVE_DYNINST`.
  - Builds `stapdyn` as an installed binary and `dynsdt` as `noinst_PROGRAMS`.
  - Sources:
    - `stapdyn`: `stapdyn.cxx mutator.cxx mutatee.cxx dynprobe.cxx dynutil.cxx ../staputil.cxx`
    - `dynsdt`: `dynsdt.cxx dynutil.cxx ../staputil.cxx`
  - Optional SELinux flags injected when `HAVE_SELINUX`.
  - Dyninst/debuginfod flags/libs threaded through `*_CXXFLAGS`, `*_LDFLAGS`, `*_LDADD`.
  - `git_version.stamp` regeneration hook matches other subdirs.
- Dependencies:
  - Dyninst, debuginfod, optional SELinux, `-ldl`, `-lpthread`, and for `dynsdt`, `-lelf`.
- Integration role:
  - Defines the build surface for the Dyninst runtime/tooling subset alongside the BPF path.
- Risks:
  - Build/install availability is entirely feature-gated; packagers need matching `configure` support for Dyninst and optionally SELinux.
- Study notes:
  - Unlike `stapbpf`, this Makefile has no special install hook; the interesting complexity is in dependency selection rather than install behavior.
