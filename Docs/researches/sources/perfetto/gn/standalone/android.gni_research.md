# Research: sources/perfetto/gn/standalone/android.gni

Source group: `group-007460-516e89ee64dd`
Grouped report: `Docs/researches/groups/group-007460-516e89ee64dd_research.md`

## `sources/perfetto/gn/standalone/android.gni`
Defines Android standalone cross-compilation parameters: API level, NDK root, host prebuilts path, sysroot, ABI target triple, and app ABI names based on `current_cpu`. These variables are consumed by standalone compiler/linker configs. Study note: the file is pure configuration, but path assumptions around the checked-in NDK layout are operationally important.
