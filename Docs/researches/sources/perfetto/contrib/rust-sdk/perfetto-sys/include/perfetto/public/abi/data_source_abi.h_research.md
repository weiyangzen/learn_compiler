# Research: sources/perfetto/contrib/rust-sdk/perfetto-sys/include/perfetto/public/abi/data_source_abi.h

Source group: `group-007458-22605e44c83b`
Grouped report: `Docs/researches/groups/group-007458-22605e44c83b_research.md`

## `sources/perfetto/contrib/rust-sdk/perfetto-sys/include/perfetto/public/abi/data_source_abi.h`
Main C ABI surface for custom Perfetto data sources. It declares opaque state structs, lifecycle callbacks (`OnSetup`, `OnStart`, `OnStop`, `OnDestroy`, `OnFlush`), custom TLS/incremental state hooks, registration/configuration functions, iterator-based tracing, packet begin/end, and explicit async stop/flush postponement handles. This is central integration machinery for the safe Rust `data_source` layer; risks are ownership and concurrency mistakes, since callbacks may run on arbitrary threads and many functions rely on strict lock/iterator discipline.
