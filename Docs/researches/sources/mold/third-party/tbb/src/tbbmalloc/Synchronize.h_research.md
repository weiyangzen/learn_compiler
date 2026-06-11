# Research: sources/mold/third-party/tbb/src/tbbmalloc/Synchronize.h

Source group: `group-007409-6937cf29b848`
Grouped report: `Docs/researches/groups/group-007409-6937cf29b848_research.md`

## `sources/mold/third-party/tbb/src/tbbmalloc/Synchronize.h`
Small synchronization primitives for `tbbmalloc`.

- Important symbols/configuration: `MallocMutex` is a zero-initializable spin mutex built on `std::atomic_flag`; `scoped_lock` is the required RAII guard; `SpinWaitWhileEq`, optional `SpinWaitUntilEq`, and `AtomicBackoff` wrap TBB utility spin/backoff helpers.
- Dependencies: `oneapi/tbb/detail/_utils.h`, `<atomic>`, and `__TBB_SOURCE_DIRECTLY_INCLUDED`/`USE_PTHREAD` for one conditional helper.
- Integration role: provides allocator-safe locking primitives without constructors or heavier runtime dependencies, suitable for low-level/global allocator state.
- Risks: pure spinning can be expensive under contention; `try_lock` and `lock` use default memory orders except explicit release on unlock, so reasoning depends on atomic_flag defaults; zero-init requirement is a real invariant.
- Study notes: this is intentionally minimal. Its design constraints are allocator bootstrap safety and low-level embeddability, not fairness.
