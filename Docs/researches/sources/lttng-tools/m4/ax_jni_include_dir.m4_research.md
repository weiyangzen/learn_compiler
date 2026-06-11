# Research: sources/lttng-tools/m4/ax_jni_include_dir.m4

Source group: `group-007313-2540db406ac8`
Grouped report: `Docs/researches/groups/group-007313-2540db406ac8_research.md`

## `sources/lttng-tools/m4/ax_jni_include_dir.m4`
Purpose: discovers JNI include directories from `JAVA_HOME`, `JAVAC`, or `javac` path. Symbols/config: `AX_JNI_INCLUDE_DIR`, `JNI_INCLUDE_DIRS`, helper `_ACJNI_FOLLOW_SYMLINKS`. Depends on `AC_CANONICAL_HOST`, `AC_PATH_PROG`, platform-specific path heuristics, `sw_vers`, and `xcrun` on macOS. Integration role: provides include paths for native JNI compilation. Risks/study notes: platform heuristics are brittle, especially macOS/Xcode-specific logic and symlink chasing.
