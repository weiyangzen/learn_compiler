# Research: sources/llvm-project/llvm/test/TableGen/intrinsic-overload-conflict.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/intrinsic-overload-conflict.td`
Intrinsic-enum test for prefix conflicts with overloaded intrinsic mangling. The positive half shows safe names like `foo_bar`; the negative `CONFLICT` half enumerates names whose suffixes look like mangled types and therefore collide with overloaded `llvm.foo`. This protects intrinsic-name decoding and overload resolution.
