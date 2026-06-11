# Research: sources/mold/third-party/tbb/src/tbb/tls.h

Source group: `group-007408-cecba3983e36`
Grouped report: `Docs/researches/groups/group-007408-cecba3983e36_research.md`

## `sources/mold/third-party/tbb/src/tbb/tls.h`
- Purpose: provides a minimal cross-platform TLS wrapper template `basic_tls<T>` over POSIX `pthread_key_*` and Windows `Tls*`/`Fls*` APIs.
- Important symbols/configuration: `__TBB_USE_POSIX` selects `pthread_key_t` with optional destructor via `create(tls_dtor_t)`; Windows path uses `DWORD` keys and either `TlsAlloc/TlsFree/TlsSetValue/TlsGetValue` or `FlsAlloc/FlsFree/FlsSetValue/FlsGetValue` when `__TBB_WIN8UI_SUPPORT` is enabled.
- Dependencies: `oneapi/tbb/detail/_config.h`, then either `<pthread.h>` or `<windows.h>`.
- Integration role: acts as a low-level portability layer for thread-local storage in the TBB runtime; template parameter `T` is stored by casting through `void*`/`LPVOID`.
- Risks and study notes: this assumes `T` is representable as a pointer-sized value; POSIX `set()` ignores return codes, and Windows `destroy()` always reports success after resetting `my_key`; no RAII means callers must manage initialization and teardown explicitly.
