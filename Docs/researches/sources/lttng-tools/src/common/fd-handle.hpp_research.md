# Research: sources/lttng-tools/src/common/fd-handle.hpp

Source group: `group-007332-8a0c503d1731`
Grouped report: `Docs/researches/groups/group-007332-8a0c503d1731_research.md`

## `sources/lttng-tools/src/common/fd-handle.hpp`
Declares the opaque `fd_handle` API and documents its reference-counted ownership semantics. The exposed operations are create/get/put/get-fd/copy. Dependency surface is intentionally tiny: only `common/macros.hpp`. Integration role: this header allows C code to share fd ownership without exposing the URCU-based implementation details. Study note: the include guard ends with `FS_HANDLE_H` in the comment, but the actual guard symbol is `FD_HANDLE_H`; that is only a comment mismatch.
