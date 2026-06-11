# Research: sources/llvm-project/llvm/test/tools/llvm-readtapi/Inputs/macho.yaml

Source group: `group-007188-5a70826af152`
Grouped report: `Docs/researches/groups/group-007188-5a70826af152_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-readtapi/Inputs/macho.yaml`
- Purpose/integration: readtapi Mach-O dylib fixture with no exports and a mostly empty dyld-info section.
- Key/risk/study: the object defines `LC_ID_DYLIB`, zero-sized export/bind regions in `LC_DYLD_INFO_ONLY`, a single undefined symbol `dyld_stub_binder`, and `LC_DYLIB_CODE_SIGN_DRS`; this is useful for testing “valid dylib with no exported API” handling.
