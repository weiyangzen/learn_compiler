# Research: sources/newlib-cygwin/winsup/cygwin/posix_ipc.cc

## Purpose

`posix_ipc.cc` implements Cygwin's POSIX shared memory, POSIX message queue, and POSIX semaphore entry points. It maps POSIX IPC names onto files under `/dev/shm` and `/dev/mqueue`, then delegates operational behavior to Cygwin fhandlers and semaphore internals.

## Important APIs/Data Structures

Public APIs include `shm_open`, `shm_unlink`, `mq_open`, `mq_getattr`, `mq_setattr`, `mq_notify`, `mq_timedsend`, `mq_send`, `mq_timedreceive`, `mq_receive`, `mq_close`, `mq_unlink`, `sem_open`, `sem_close`, `sem_unlink`, `sem_init`, `sem_destroy`, `sem_wait`, `sem_trywait`, `sem_clockwait`, `sem_timedwait`, `sem_post`, and `sem_getvalue`.

Important local structures are `ipc_names`, `ipc_type_t`, `ipc_flock`, and `sem_finfo`. `ipc_names` defines filesystem prefixes and naming rules. `sem_finfo` persists a semaphore value, path hash, and Windows LUID in the backing file.

## Control Flow

All named IPC entry points begin by validating and translating names with `check_path`. It verifies the relevant `/dev` directory exists, requires a leading slash or backslash, rejects empty names and interior slashes, enforces `NAME_MAX`, and constructs the backing path.

Shared memory operations are thin wrappers around `open` and `unlink`, with strict flag validation and `O_CLOEXEC`. Message queues allocate a Cygwin fd slot, build a `fhandler_mqueue`, call fhandler methods for open/attributes/notify/send/receive, and validate that passed descriptors are mqueue fhandlers before delegation.

Named semaphore creation uses a file-backed protocol. The creator opens with `O_EXCL`, writes `sem_finfo`, opens the internal `semaphore`, then clears a temporary user-execute bit to signal initialization completion. Openers wait for that bit to clear, lock the backing file, read `sem_finfo`, and open or reuse the internal semaphore. Close persists the current semaphore metadata under file lock before closing.

Unnamed semaphore APIs simply delegate to static methods on `semaphore`.

## Dependencies

The file depends on Cygwin path conversion, fd allocation, fhandler creation, `fhandler_mqueue`, `semaphore` from the thread subsystem, `cygheap_fdget`, signal support for mq notification, file locking via `fcntl`, and NT LUID generation. It also uses POSIX headers for mmap, mqueue, semaphore, file modes, stat, open, close, read, write, unlink, and lseek.

## Integration Points

The filesystem namespace is the public integration point: `/dev/shm` hosts shared memory and named semaphore files, while `/dev/mqueue` hosts message queues. The message queue implementation is integrated through descriptor fhandlers, so normal fd lifecycle and close semantics apply. Semaphore persistence integrates file metadata with in-process/kernel semaphore objects.

## Risks

Name validation intentionally rejects subdirectories and depends on installer-created `/dev` directories with sticky permissions. Semaphore initialization uses mode bits and polling with `sleep(1)`, so interrupted creation can leave temporary files that later callers time out on. Correct close behavior depends on persisting `sem_finfo` without losing errno during cleanup.

Message queue descriptor validation is essential because `mqd_t` is represented as an fd. Bad user pointers are protected with Cygwin exception blocks, but fhandler methods still own detailed semantic validation.

## Test/Build Signals

Tests should cover valid and invalid IPC names, missing `/dev/shm` or `/dev/mqueue`, `shm_open` flag validation, mqueue create/open/send/receive/timed operations, mq descriptor misuse, named semaphore create/open races, `O_CREAT | O_EXCL`, `sem_unlink` persistence behavior, and unnamed semaphore operations. Build signals include successful compilation with fhandler mqueue and semaphore class definitions.
