# Research: sources/perfetto/src/trace_processor/demangle.cc

Source group: `group-007501-c085c3be97d0`
Grouped report: `Docs/researches/groups/group-007501-c085c3be97d0_research.md`

## `sources/perfetto/src/trace_processor/demangle.cc`
- Purpose: platform/build-config-dependent symbol demangling wrapper for trace processor consumers.
- Important symbols: `demangle::Demangle(const char*) -> std::unique_ptr<char, base::FreeDeleter>`.
- Dependencies/config: `PERFETTO_LLVM_DEMANGLE` prefers LLVM demangler; otherwise non-Windows uses `abi::__cxa_demangle`; Windows returns `nullptr`. Depends on `perfetto/base/build_config.h`.
- Integration role: centralizes demangling policy behind one API and hides portability differences from callers.
- Risks: failure is signaled by `nullptr`, including “already demangled or unchanged” in the LLVM path, so callers cannot distinguish unsupported input from a no-op result. LLVM path copies through `std::string` and then allocates `malloc` output, adding overhead.
- Study notes: comments note LLVM handles more schemes than Itanium, including Rust `_R` names.
