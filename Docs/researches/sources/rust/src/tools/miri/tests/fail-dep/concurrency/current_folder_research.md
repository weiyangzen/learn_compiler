# Folder Research: sources/rust/src/tools/miri/tests/fail-dep/concurrency

Derived from accepted per-file research for learn_compiler subset B.

- direct_file_count: 49
- recursive_file_count: 49
- direct_child_folder_count: 0

## Direct Files
- sources/rust/src/tools/miri/tests/fail-dep/concurrency/apple_os_unfair_lock_assert_not_owner.rs
- sources/rust/src/tools/miri/tests/fail-dep/concurrency/apple_os_unfair_lock_assert_owner.rs
- sources/rust/src/tools/miri/tests/fail-dep/concurrency/apple_os_unfair_lock_move_deadlock.rs
- sources/rust/src/tools/miri/tests/fail-dep/concurrency/apple_os_unfair_lock_move_with_queue.rs
- sources/rust/src/tools/miri/tests/fail-dep/concurrency/apple_os_unfair_lock_reentrant.rs
- sources/rust/src/tools/miri/tests/fail-dep/concurrency/apple_os_unfair_lock_unowned.rs
- sources/rust/src/tools/miri/tests/fail-dep/concurrency/libc_pthread_cond_double_destroy.rs
- sources/rust/src/tools/miri/tests/fail-dep/concurrency/libc_pthread_cond_move.rs
- sources/rust/src/tools/miri/tests/fail-dep/concurrency/libc_pthread_condattr_double_destroy.rs
- sources/rust/src/tools/miri/tests/fail-dep/concurrency/libc_pthread_create_main_terminate.rs
- sources/rust/src/tools/miri/tests/fail-dep/concurrency/libc_pthread_create_too_few_args.rs
- sources/rust/src/tools/miri/tests/fail-dep/concurrency/libc_pthread_create_too_many_args.rs
- sources/rust/src/tools/miri/tests/fail-dep/concurrency/libc_pthread_join_detached.rs
- sources/rust/src/tools/miri/tests/fail-dep/concurrency/libc_pthread_join_joined.rs
- sources/rust/src/tools/miri/tests/fail-dep/concurrency/libc_pthread_join_main.rs
- sources/rust/src/tools/miri/tests/fail-dep/concurrency/libc_pthread_join_multiple.rs
- sources/rust/src/tools/miri/tests/fail-dep/concurrency/libc_pthread_join_self.rs
- sources/rust/src/tools/miri/tests/fail-dep/concurrency/libc_pthread_mutex_NULL_reentrant.rs
- sources/rust/src/tools/miri/tests/fail-dep/concurrency/libc_pthread_mutex_deadlock.rs
- sources/rust/src/tools/miri/tests/fail-dep/concurrency/libc_pthread_mutex_default_reentrant.rs
- sources/rust/src/tools/miri/tests/fail-dep/concurrency/libc_pthread_mutex_destroy_locked.rs
- sources/rust/src/tools/miri/tests/fail-dep/concurrency/libc_pthread_mutex_double_destroy.rs
- sources/rust/src/tools/miri/tests/fail-dep/concurrency/libc_pthread_mutex_free_while_queued.rs
- sources/rust/src/tools/miri/tests/fail-dep/concurrency/libc_pthread_mutex_move.rs
- sources/rust/src/tools/miri/tests/fail-dep/concurrency/libc_pthread_mutex_normal_reentrant.rs
- sources/rust/src/tools/miri/tests/fail-dep/concurrency/libc_pthread_mutex_normal_unlock_unlocked.rs
- sources/rust/src/tools/miri/tests/fail-dep/concurrency/libc_pthread_mutex_overwrite.rs
- sources/rust/src/tools/miri/tests/fail-dep/concurrency/libc_pthread_mutex_read_while_queued.rs
- sources/rust/src/tools/miri/tests/fail-dep/concurrency/libc_pthread_mutex_staticinit_reentrant.rs
- sources/rust/src/tools/miri/tests/fail-dep/concurrency/libc_pthread_mutex_write_while_queued.rs
- sources/rust/src/tools/miri/tests/fail-dep/concurrency/libc_pthread_mutex_wrong_owner.rs
- sources/rust/src/tools/miri/tests/fail-dep/concurrency/libc_pthread_mutexattr_double_destroy.rs
- sources/rust/src/tools/miri/tests/fail-dep/concurrency/libc_pthread_rwlock_destroy_read_locked.rs
- sources/rust/src/tools/miri/tests/fail-dep/concurrency/libc_pthread_rwlock_destroy_write_locked.rs
- sources/rust/src/tools/miri/tests/fail-dep/concurrency/libc_pthread_rwlock_double_destroy.rs
- sources/rust/src/tools/miri/tests/fail-dep/concurrency/libc_pthread_rwlock_read_write_deadlock_single_thread.rs
- sources/rust/src/tools/miri/tests/fail-dep/concurrency/libc_pthread_rwlock_read_wrong_owner.rs
- sources/rust/src/tools/miri/tests/fail-dep/concurrency/libc_pthread_rwlock_unlock_unlocked.rs
- sources/rust/src/tools/miri/tests/fail-dep/concurrency/libc_pthread_rwlock_write_read_deadlock.rs
- sources/rust/src/tools/miri/tests/fail-dep/concurrency/libc_pthread_rwlock_write_read_deadlock_single_thread.rs
- sources/rust/src/tools/miri/tests/fail-dep/concurrency/libc_pthread_rwlock_write_write_deadlock.rs
- sources/rust/src/tools/miri/tests/fail-dep/concurrency/libc_pthread_rwlock_write_write_deadlock_single_thread.rs
- sources/rust/src/tools/miri/tests/fail-dep/concurrency/libc_pthread_rwlock_write_wrong_owner.rs
- sources/rust/src/tools/miri/tests/fail-dep/concurrency/libx_pthread_rwlock_moved.rs
- sources/rust/src/tools/miri/tests/fail-dep/concurrency/tls_pthread_dtor_wrong_abi.rs
- sources/rust/src/tools/miri/tests/fail-dep/concurrency/windows_join_detached.rs
- sources/rust/src/tools/miri/tests/fail-dep/concurrency/windows_join_main.rs
- sources/rust/src/tools/miri/tests/fail-dep/concurrency/windows_join_self.rs
- sources/rust/src/tools/miri/tests/fail-dep/concurrency/windows_thread_invalid.rs

## Child Folders
