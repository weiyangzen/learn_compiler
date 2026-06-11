# Research: sources/lttng-ust/include/lttng/ust-compiler.h

Source group: `group-007368-f3ffcbd44aa6`
Grouped report: `Docs/researches/groups/group-007368-f3ffcbd44aa6_research.md`

## `sources/lttng-ust/include/lttng/ust-compiler.h`
Purpose: compiler-portability and codegen-support helpers used across the public API. Key pieces are `LTTNG_UST_CONSTRUCTOR_PRIO`, `lttng_ust_notrace`, ASan opt-out for globals, compound-literal fallback for older g++, `lttng_ust_static_assert`, token-concatenation helpers, and `LTTNG_UST_DECLARE_CONSTRUCTOR_DESTRUCTOR`. Integration role is making the macro-generated tracepoint/probe code portable between C/C++ and compilers; risk is that C++ fallback paths change initialization semantics and may reduce trace coverage in constructors/destructors.
