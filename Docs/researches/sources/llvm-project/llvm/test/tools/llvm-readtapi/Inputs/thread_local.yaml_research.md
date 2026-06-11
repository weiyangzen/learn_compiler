# Research: sources/llvm-project/llvm/test/tools/llvm-readtapi/Inputs/thread_local.yaml

Source group: `group-007189-970d38f22013`
Grouped report: `Docs/researches/groups/group-007189-970d38f22013_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-readtapi/Inputs/thread_local.yaml`
Purpose: Mach-O dylib fixture for thread-local variable export handling.

Important symbols/configuration: Defines `__thread_vars` and `__thread_bss`; export trie marks `_MySymbol` with flags `0x1`, indicating a thread-local export. Binding resolves `__tlv_bootstrap` into the TLS descriptor.

Dependencies: `libSystem.B.dylib` for TLS bootstrap/runtime support.

Integration role: Ensures `llvm-readtapi` can recognize TLV exports from Mach-O metadata rather than normal data/function symbols.

Risks: TLS semantics are encoded indirectly through section flags and export flags; breaking either can make the fixture look like a normal global.

Study notes: The key ABI signal is the combination of `__thread_vars`/`__thread_bss`, `_MySymbol$tlv$init` in the string table, and the `__tlv_bootstrap` bind.
