# Research: sources/lttng-ust/m4/ax_jni_include_dir.m4

Source group: `group-007369-e6d70537fddf`
Grouped report: `Docs/researches/groups/group-007369-e6d70537fddf_research.md`

## `sources/lttng-ust/m4/ax_jni_include_dir.m4`
Purpose: discover JNI header include directories. It derives a JDK root from `JAVA_HOME`, `JAVAC`, or `javac`, follows symlinks, handles macOS framework layouts specially, and populates `JNI_INCLUDE_DIRS` with generic plus OS-specific include subdirs. Integration role is native/JNI build setup. Risks: path heuristics are platform-specific and shell-command driven (`sw_vers`, `xcrun`, symlink parsing), so newer JDK layouts may need updates.
