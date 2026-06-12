# Research: sources/valgrind/none/tests/linux/pthread-stack.c

## Purpose
This test creates a pthread with a file-backed stack and deliberately walks down the stack until it hits a guard page. The comment records an older Valgrind failure where only anonymous client segments were recognized as stack segments during signal delivery.

## Important APIs/data structures
Key state includes `static volatile char *lowest_j` and `static jmp_buf goback`. The test uses `sigaction()`, `setjmp()`/`longjmp()`, `pthread_attr_setstack()`, `pthread_create()`, `pthread_join()`, `open()`, `write()`, `mmap()`, and `unlink()`.

## Control flow
`main()` installs a `SIGSEGV` handler that longjmps back, creates a 1 MB file named `FILE`, maps 256 KB from it as a private writable stack, and starts a child thread using that stack. The child enters `bad_things_till_guard_page()`, repeatedly moves a pointer downward until a segfault, then resumes through `setjmp()` and prints `plugh`.

## Dependencies
The file depends on pthreads, signals, file-backed private mappings, and a writable current directory. It assumes a guard fault will occur before uncontrolled process termination.

## Integration points
The test integrates with Valgrind's stack detection, signal delivery, and thread stack metadata for file-backed mappings. It specifically checks that signal delivery on a non-anonymous thread stack is recognized as stack-related.

## Risks
The deliberate invalid stack walk is undefined outside the intended test context. Signal recovery with `longjmp()` is fragile, and the fixed filename `FILE` can collide with existing files.

## Test/build signals
Build requires pthread support. Runtime success prints the guard-page progress line and `plugh`, joins the thread, and removes the temporary file.
