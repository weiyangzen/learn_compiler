# Research: sources/mold/third-party/zstd/tests/regression/method.h

Source group: `group-007454-8c1589769135`
Grouped report: `Docs/researches/groups/group-007454-8c1589769135_research.md`

## `sources/mold/third-party/zstd/tests/regression/method.h`
Purpose: declares the method abstraction used by the regression runner.

- `method_state_t` is the required base member for method-specific state objects; `method.c` uses a `container_of` pattern to recover derived storage.
- `method_t` bundles `name`, `create`, `compress`, and `destroy` callbacks, plus the NULL-terminated `methods` registry.
- Integration role: lets `test.c` treat CLI, one-shot, advanced, and streaming compression paths uniformly.
- Risks: the base/derived-state contract is informal and enforced only by comments; misuse would be undefined behavior.
- Study notes: this is effectively a tiny virtual table in C.
