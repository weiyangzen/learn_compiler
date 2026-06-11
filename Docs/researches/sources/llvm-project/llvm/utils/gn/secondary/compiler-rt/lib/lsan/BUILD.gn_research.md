# Research: sources/llvm-project/llvm/utils/gn/secondary/compiler-rt/lib/lsan/BUILD.gn

Source group: `group-007287-6f405422c993`
Grouped report: `Docs/researches/groups/group-007287-6f405422c993_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/compiler-rt/lib/lsan/BUILD.gn`
Builds LeakSanitizer common sources and main sources as two source sets. The split isolates shared common logic from the full runtime implementation, both depending on interception and sanitizer-common code. Integration role is both standalone LSan and ASan/HWASan shared leak-checking support.
