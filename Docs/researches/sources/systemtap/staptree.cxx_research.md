# Research: sources/systemtap/staptree.cxx

Source group: `group-007665-f70dc04735be`
Grouped report: `Docs/researches/groups/group-007665-f70dc04735be_research.md`

## `sources/systemtap/staptree.cxx`
- Purpose: implementation of the SystemTap AST, pretty-printers, semantic helper methods, and the main visitor/update/deep-copy machinery used by parsing, elaboration, optimization, and translation passes.
- Important symbols: constructors for AST nodes (`probe`, `probe_point`, `functiondecl`, `vardecl`, literals); pretty-printers for expressions/statements/probes; `memo_tagged_p()` and embedded tag checks; `print_format::{create,string_to_components,components_to_string}`; visitor families `traversing_visitor`, `expression_visitor`, `functioncall_traversing_visitor`, `varuse_collecting_visitor`, `symuse_collecting_visitor`, `throwing_visitor`, `update_visitor`, `deep_copy_visitor`.
- Dependencies/configuration: parser/session types (`token`, `systemtap_session`), privilege helpers (`pr_contains`, `pr_name`), interned strings, semantic error macros, and AST declarations from `staptree.h`.
- Integration role: this file encodes how AST nodes print, clone, traverse, and participate in semantic analyses. In particular, `varuse_collecting_visitor` drives side-effect and read/write analysis, while `deep_copy_visitor` is used when probes/functions are derived or transformed.
- Notable semantics: probe IDs come from a process-wide atomic counter; pretty-print output is intentionally stability-sensitive because duplicate-elimination depends on it; embedded C/expressions are checked for tags like `/* pure */`, `/* guru */`, `/* unprivileged */`; function-call traversal follows referents recursively while preventing infinite recursion.
- Risks: `memo_tagged_p()` uses a static `map` with no visible synchronization, so concurrent AST analysis would be unsafe; `print_format::string_to_components()` only parses a very narrow subset of format syntax and appears inconsistent with `components_to_string()` output (`llx`, multiple flags), so round-tripping is questionable; `update_visitor` destructor constructs a `runtime_error` when `values` is non-empty but does not throw/log it, so misuse may be silently ignored.
- Study notes: the var-use visitors are where many optimization and privilege rules actually bite. The code distinguishes plain reads, writes, read-modify-writes, embedded side effects, and unresolved target accesses very carefully.
