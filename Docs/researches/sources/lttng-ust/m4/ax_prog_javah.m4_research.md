# Research: sources/lttng-ust/m4/ax_prog_javah.m4

Source group: `group-007369-e6d70537fddf`
Grouped report: `Docs/researches/groups/group-007369-e6d70537fddf_research.md`

## `sources/lttng-ust/m4/ax_prog_javah.m4`
Purpose: find `javah` and make `<jni.h>` preprocessable. It probes `JAVAH`, follows symlinks to infer include directories, adds generic and machine-dependent JNI include paths to `CPPFLAGS`, and warns if `jni.h` still cannot be included. Integration role is legacy JNI header-generation support. Risk: `javah` is obsolete in modern JDKs, so this path is inherently compatibility-focused.
