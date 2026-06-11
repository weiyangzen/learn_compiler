# Research: sources/llvm-project/llvm/test/tools/llvm-readtapi/Inputs/objc.yaml

Source group: `group-007189-970d38f22013`
Grouped report: `Docs/researches/groups/group-007189-970d38f22013_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-readtapi/Inputs/objc.yaml`
Purpose: Minimal arm64 Mach-O dylib fixture representing a pure Objective-C library for `llvm-readtapi` tests.

Important symbols/configuration: Exports `_OBJC_CLASS_$_Suggestion`, `_OBJC_METACLASS_$_Suggestion`, and ivars `_OBJC_IVAR_$_Suggestion._topChoice` / `._other`. ObjC sections include `__objc_classlist`, `__objc_const`, `__objc_data`, `__objc_ivar`, plus one instance method name `.cxx_destruct`.

Dependencies: Foundation, `libobjc`, and `libSystem`; lazy bind to `_objc_destroyWeak`, consistent with weak ivar cleanup in `.cxx_destruct`.

Integration role: Baseline fixture for ObjC-only API extraction, especially class/metaclass/ivar export handling and dyld bind/rebase parsing.

Risks: The file is intentionally sparse; tests may rely on exact section ordering, export trie shape, and bind opcodes. The enormous `__unwind_info` blob is opaque noise unless the parser validates size/placement.

Study notes: This is easier to reason about from `ExportTrie`, `BindOpcodes`, and `StringTable` than from raw section contents.
