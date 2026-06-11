# Research: sources/llvm-project/llvm/tools/lli/ChildTarget/ChildTarget.cpp

Source group: `group-007197-769ccc9c4249`
Grouped report: `Docs/researches/groups/group-007197-769ccc9c4249_research.md`

## `sources/llvm-project/llvm/tools/lli/ChildTarget/ChildTarget.cpp`
Implements a minimal out-of-process executor for `lli`, only when `LLVM_ENABLE_THREADS` is on. `main` validates two FD arguments, loads program symbols with `DynamicLibrary::LoadLibraryPermanently(nullptr)`, constructs a `SimpleRemoteEPCServer<FDSimpleRemoteEPCTransport>`, installs a thread dispatcher plus `SimpleExecutorMemoryManager` service, then blocks on `waitForDisconnect`. Dependencies are ORC target-process RPC/server facilities; main risks are hard failure without threads, strict CLI shape, and intentionally minimal bootstrap services.
