# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/unittests/ADT/BUILD.gn

Source group: `group-007290-0aec4a077889`
Grouped report: `Docs/researches/groups/group-007290-0aec4a077889_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/unittests/ADT/BUILD.gn`
Defines `ADTTests` against `Support`, `TargetParser`, `Testing/Support`, and `IR` tablegen headers because ADT is headers-only. The long source list makes this the umbrella test binary for core containers/utilities. Risk/study: lack of a dedicated `lib/ADT` target is intentional and worth remembering when tracing includes.
