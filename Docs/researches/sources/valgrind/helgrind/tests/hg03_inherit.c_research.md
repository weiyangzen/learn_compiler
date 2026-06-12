# Research: sources/valgrind/helgrind/tests/hg03_inherit.c

## Purpose
This test checks Helgrind's thread-lifetime dependency handling. It distinguishes data written by a joined child, which the parent may read, from data still owned by an unjoined live child.

## Important APIs/Data Structures
Global `volatile int shared[2]` holds per-child data. Thread `t1()` updates `shared[0]`; thread `t2()` updates `shared[1]` after a delay.

## Control Flow
`main()` initializes both elements, creates `t1` and `t2`, joins only `t1`, reads both shared elements, then joins `t2`. The read of `shared[0]` is ordered by join; the read of `shared[1]` happens before `t2` has joined and is expected to be problematic.

## Dependencies
It depends on pthread creation/join and sleep for repeatable ordering.

## Integration Points
The file validates Helgrind segment inheritance/merge semantics around `pthread_join`.

## Risks
The source itself notes the sleep-based scheduling is confusing. Changing delays can alter which access appears in diagnostics.

## Test/Build Signals
Expected output reports the unjoined-child access while accepting the joined-child access.
