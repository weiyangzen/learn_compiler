# Folder Research: sources/rust/src/tools/miri/tests/fail-dep/libc

Derived from accepted per-file research for learn_compiler subset B.

- direct_file_count: 31
- recursive_file_count: 35
- direct_child_folder_count: 1

## Direct Files
- sources/rust/src/tools/miri/tests/fail-dep/libc/affinity.rs
- sources/rust/src/tools/miri/tests/fail-dep/libc/aligned_alloc_size_zero_leak.rs
- sources/rust/src/tools/miri/tests/fail-dep/libc/env-set_var-data-race.rs
- sources/rust/src/tools/miri/tests/fail-dep/libc/eventfd_block_read_twice.rs
- sources/rust/src/tools/miri/tests/fail-dep/libc/eventfd_block_write_twice.rs
- sources/rust/src/tools/miri/tests/fail-dep/libc/fcntl_fsetfl_while_blocking.rs
- sources/rust/src/tools/miri/tests/fail-dep/libc/libc-epoll-data-race.rs
- sources/rust/src/tools/miri/tests/fail-dep/libc/libc-read-and-uninit-premature-eof.rs
- sources/rust/src/tools/miri/tests/fail-dep/libc/libc_epoll_block_two_thread.rs
- sources/rust/src/tools/miri/tests/fail-dep/libc/libc_epoll_unsupported_fd.rs
- sources/rust/src/tools/miri/tests/fail-dep/libc/malloc_zero_double_free.rs
- sources/rust/src/tools/miri/tests/fail-dep/libc/malloc_zero_memory_leak.rs
- sources/rust/src/tools/miri/tests/fail-dep/libc/memchr_null.rs
- sources/rust/src/tools/miri/tests/fail-dep/libc/memcmp_null.rs
- sources/rust/src/tools/miri/tests/fail-dep/libc/memcmp_zero.rs
- sources/rust/src/tools/miri/tests/fail-dep/libc/memcpy_zero.rs
- sources/rust/src/tools/miri/tests/fail-dep/libc/memrchr_null.rs
- sources/rust/src/tools/miri/tests/fail-dep/libc/memset_null.rs
- sources/rust/src/tools/miri/tests/fail-dep/libc/mmap_invalid_dealloc.rs
- sources/rust/src/tools/miri/tests/fail-dep/libc/mmap_use_after_munmap.rs
- sources/rust/src/tools/miri/tests/fail-dep/libc/munmap_partial.rs
- sources/rust/src/tools/miri/tests/fail-dep/libc/posix_memalign_size_zero_double_free.rs
- sources/rust/src/tools/miri/tests/fail-dep/libc/posix_memalign_size_zero_leak.rs
- sources/rust/src/tools/miri/tests/fail-dep/libc/prctl-get-name-buffer-too-small.rs
- sources/rust/src/tools/miri/tests/fail-dep/libc/realloc-zero.rs
- sources/rust/src/tools/miri/tests/fail-dep/libc/socket-connect-after-failed-connection.rs
- sources/rust/src/tools/miri/tests/fail-dep/libc/socketpair-close-while-blocked.rs
- sources/rust/src/tools/miri/tests/fail-dep/libc/socketpair-data-race.rs
- sources/rust/src/tools/miri/tests/fail-dep/libc/socketpair_block_read_twice.rs
- sources/rust/src/tools/miri/tests/fail-dep/libc/socketpair_block_write_twice.rs
- sources/rust/src/tools/miri/tests/fail-dep/libc/unsupported_incomplete_function.rs

## Child Folders
- fs
