# Research: sources/newlib-cygwin/winsup/cygwin/loadavg.cc

## Purpose

`loadavg.cc` emulates BSD `getloadavg()` on Windows for Cygwin using Performance Data Helper counters and shared Cygwin state.

## Important APIs/Data Structures

- Public API: `getloadavg(double loadavg[], int nelem)`.
- Shared-state methods: `loadavginfo::initialize()`, `calc_load()`, `update_loadavg()`, and `fetch()`.
- Uses PDH query/counters for processor time and processor queue length.
- Uses a named Windows mutex `cyg.loadavg.mutex`.

## Control Flow

`load_init()` lazily opens a PDH query, registers the processor-time counter with an alternate fallback name, tries to register processor queue length, creates the mutex, performs an initial collection, and sleeps briefly so the next sample has interval data. `get_load()` collects current counter data and estimates active tasks as CPU utilization scaled by CPU count plus queue length.

`loadavginfo::fetch()` initializes PDH support, locks the mutex, updates shared load averages if at least five seconds have elapsed, copies up to three samples, and releases the mutex. `update_loadavg()` initializes samples from the first measurement or applies exponential decay for 1, 5, and 15 minute windows.

## Dependencies

The file depends on Cygwin `shared_info.h`, `loadavg.h`, `wincap.cpu_count()`, Windows PDH APIs, Windows mutex APIs, `math.h`, `time.h`, and Cygwin tracing/debug support.

## Integration Points

`getloadavg()` exposes the BSD API to Cygwin programs. The actual samples live in `cygwin_shared->loadavg`, so multiple processes observe a common approximation guarded by the named mutex.

## Risks

The metric is approximate and does not count uninterruptible sleep the way Linux load average does. PDH counters may be missing or named differently across Windows versions. `WaitForSingleObject()` is called with an infinite timeout and no failure handling. If `nelem` is negative, the public function does not clamp it before passing to `fetch()`.

## Test/Build Signals

Build requires PDH headers/libraries and the shared `loadavginfo` declaration. Runtime tests should cover `getloadavg()` with 0, 1, 2, 3, and greater-than-3 elements, PDH initialization failure, missing queue-length counter fallback, repeated calls less and more than five seconds apart, and shared values across Cygwin processes.
