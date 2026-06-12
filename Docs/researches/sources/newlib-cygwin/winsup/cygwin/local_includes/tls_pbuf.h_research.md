# Research: sources/newlib-cygwin/winsup/cygwin/local_includes/tls_pbuf.h

Purpose: Declares a scoped temporary path-buffer allocator backed by per-thread Cygwin TLS. It provides short-lived narrow, wide, and Unicode path buffers without heap allocation.

Important APIs/data structures: `tmp_pathbuf` saves `_my_tls.locals.pathbufs.c_cnt` and `w_cnt` on construction and restores them on destruction. `check_usage` tests requested narrow/wide buffer counts against `TP_NUM_C_BUFS` and `TP_NUM_W_BUFS`. `c_get`, `w_get`, `t_get`, and `u_get` allocate narrow, wide, typeless, and initialized `UNICODE_STRING` buffers.

Control flow: Callers create `tmp_pathbuf` on the stack, request buffers, and rely on the destructor to roll TLS counters back to the saved values. `u_get` initializes length fields and points the Unicode string to a wide temporary buffer.

Dependencies: Uses `_my_tls`, `TP_NUM_C_BUFS`, `TP_NUM_W_BUFS`, `NT_MAX_PATH`, `PWCHAR`, and `PUNICODE_STRING` from Cygwin TLS and NT path infrastructure.

Integration points: Path conversion, NT object-name construction, and filesystem code use this helper to avoid repeated heap allocation for transient path buffers.

Risks: Buffers are only valid inside the `tmp_pathbuf` scope. Nested scopes rely on counter save/restore order. `check_usage` must be used before requesting multiple buffers to avoid exhausting TLS slots.

Test/build signals: Tests should cover nested temporary buffers, counter restoration on early return, Unicode string initialization, narrow/wide capacity limits, and failure behavior when usage exceeds TLS buffer counts.
