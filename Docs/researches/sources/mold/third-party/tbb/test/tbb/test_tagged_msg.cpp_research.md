# Research: sources/mold/third-party/tbb/test/tbb/test_tagged_msg.cpp

Source group: `group-007421-43c059b4f124`
Grouped report: `Docs/researches/groups/group-007421-43c059b4f124_research.md`

## `sources/mold/third-party/tbb/test/tbb/test_tagged_msg.cpp`
- Purpose: tests type-erased tagged message storage in `tbb::flow::tagged_msg`, including wrapper behavior for scalars, arrays, vectors, copy/assignment, runtime type checks, and exception paths.
- Important symbols:
  - `tagged_msg_type`: a large `tagged_msg` instantiation with tag type `size_t` and many payload alternatives, including arrays and non-POD containers.
  - `TestWrapper()`: exercises `tbb::detail::d2::Wrapper<T>` for scalars, pointers, C arrays, vectors, and arrays of non-PODs.
  - `RunTests()`: validates `is_a<T>`, `cast_to<T>`, default construction state, tag mutation, copy/assignment, `CheckType<int>` lifetime tracking, and invalid-cast exceptions.
- Dependencies/configuration:
  - Uses `common/checktype.h` for construction/destruction accounting.
  - Depends on `tbb/flow_graph.h` for `tagged_msg`, `cast_to`, `is_a`.
  - Exception checks are gated by `TBB_USE_EXCEPTIONS`.
- Integration role: focused type-system and storage-layout regression test for flow-graph tagged messages.
- Risks:
  - Exception validation matches exact `runtime_error` text `"Illegal tagged_msg cast"`, which is brittle to message changes.
  - Array handling is subtle; this file is testing ABI/storage edge cases more than typical user patterns.
  - `CheckType<int>::check_type_counter` is global mutable state, so test ordering matters.
- Study notes:
  - The file demonstrates that `cast_to<array_type>` returns a pointer to the stored array element type, not a copied container abstraction.
  - Assignment from a populated tagged message back to a default one is used to confirm destruction of previously active alternatives.
  - `ref_i` intentionally binds to `cast_to<int>(i)` and then observes mutation after assignment, proving reference stability to the current stored value.
