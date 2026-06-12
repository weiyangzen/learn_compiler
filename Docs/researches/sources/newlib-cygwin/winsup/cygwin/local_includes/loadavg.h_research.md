# Research: sources/newlib-cygwin/winsup/cygwin/local_includes/loadavg.h

## Purpose

`loadavg.h` declares Cygwin's internal load-average accumulator. It provides a small class that stores the one-, five-, and fifteen-minute load averages and exposes methods for initialization, update, and retrieval.

The interface supports Cygwin's Unix-like `getloadavg` behavior on Windows, where load average must be synthesized from runtime or system activity.

## Important APIs/Data Structures

The only class is:

```c++
class loadavginfo
{
  double loadavg[3];
  time_t last_time;

 public:
  void initialize ();
  int fetch (double _loadavg[], int nelem);
  void update_loadavg ();
  void calc_load (int index, int delta_time, int decay_time, double n);
};
```

`loadavg[3]` holds the standard 1, 5, and 15 minute values. `last_time` records the timestamp of the last update.

`fetch()` copies up to `nelem` values into a caller-provided array. `calc_load()` updates one index using elapsed time, a decay window, and a current runnable/load count `n`.

## Control Flow

Expected use is:

1. `initialize()` sets the load averages and initial timestamp.
2. `update_loadavg()` computes elapsed time since `last_time` and gathers the current load sample.
3. `calc_load()` applies decay math to each average bucket.
4. `fetch()` returns the requested number of values to external callers.

The header declares the algorithmic hooks but leaves all sampling and exponential-decay details to the implementation.

## Dependencies

The class depends on `time_t` being declared before inclusion. It also depends on the implementation providing a source for the current load sample and current time.

There are no Windows includes in this header, keeping the interface narrow.

## Integration Points

This class integrates with Cygwin's `getloadavg` or equivalent system information path. It likely lives as a process-wide or shared runtime object that caches load averages to avoid recomputing them on every query.

The `fetch()` signature mirrors the public `getloadavg(double[], int)` style, while `update_loadavg()` and `calc_load()` are internal maintenance operations.

## Risks

Thread safety is not visible from the header. If multiple callers can update or fetch concurrently, the implementation must serialize access to `loadavg` and `last_time` or tolerate benign races.

Time deltas are represented as `int`, so very large elapsed intervals or clock changes need defensive handling in the implementation.

Windows does not expose Unix runnable-process load directly. The quality of the result depends on the sampling strategy used by `update_loadavg()`.

## Test/Build Signals

Build validation should ensure `time_t` is available in all translation units that include this header.

Unit tests for the implementation should cover initialization, `fetch()` with `nelem` values from 0 through greater than 3, repeated updates with controlled time deltas, long idle gaps, and `calc_load()` behavior for increasing and decreasing sample values.
