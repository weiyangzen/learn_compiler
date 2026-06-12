# Research: sources/newlib-cygwin/winsup/cygwin/clock.cc

## Purpose

`clock.cc` implements Cygwin clock backends that map POSIX clock IDs to Windows time sources. It provides realtime, TAI, process CPU, thread CPU, monotonic, coarse monotonic, boottime, and alarm clock implementations behind a `clk_t` polymorphic table.

## Important APIs/Data Structures

- Clock classes: `clk_t`, `clk_realtime_t`, `clk_realtime_coarse_t`, `clk_tai_t`, `clk_process_t`, `clk_thread_t`, `clk_monotonic_t`, `clk_monotonic_coarse_t`, and `clk_boottime_t`.
- Public table: `clk_t *cyg_clock[MAX_CLOCKS]`.
- Lookup API: `get_clock(clockid_t clk_id)`.
- `clk_tai_t` static state: `leap_secs` and `leap_lock`.
- `struct reg_leap_secs_t` mirrors Windows leap-second registry binary entries.

## Control Flow

Base initialization stores the coarse system timer period from `NtQueryTimerResolution`. Realtime and monotonic classes cache `QueryPerformanceFrequency` through interlocked compare-exchange.

Realtime clocks read `GetSystemTimeAsFileTime` or `GetSystemTimePreciseAsFileTime`, subtract the Windows-to-Unix epoch factor, and convert 100 ns units into `timespec`.

`clk_tai_t::init` lazily computes leap seconds. It defaults to 37, then reads either the Windows leap-second registry value or `/etc/leapsecs` on older systems. Each past entry adjusts the offset by positive or negative leap seconds. `clk_tai_t::now` returns realtime plus that offset.

Process and thread CPU clocks decode the target ID from the clock ID. They open the target process/thread, query kernel and user times with `NtQueryInformationProcess` or `NtQueryInformationThread`, sum them, and convert to `timespec`.

Monotonic clocks use precise unbiased interrupt time when available. Otherwise, `clk_monotonic_t` combines `QueryPerformanceCounter` with `SharedUserData.InterruptTimeBias` and subtracts suspend time. `clk_boottime_t` includes suspend time through interrupt time or raw performance counter fallback.

`get_clock` validates ordinary and encoded process/thread clock IDs and returns the matching table entry.

## Dependencies

- Windows APIs: `QueryPerformanceFrequency`, `QueryPerformanceCounter`, `GetSystemTime*`, `QueryInterruptTime*`, `QueryUnbiasedInterruptTime*`, `OpenProcess`, `OpenThread`, and `CloseHandle`.
- NT APIs: `NtQueryTimerResolution`, `NtQueryInformationProcess`, and `NtQueryInformationThread`.
- Cygwin process/thread state: `myself`, `pinfo`, and `pthread::self`.
- Registry and file I/O for TAI leap-second data.
- `wincap` feature detection for precise interrupt time.

## Integration Points

- `cyg_clock` supplies clock backends to higher-level POSIX time functions.
- AIO timeout accounting uses `get_clock(CLOCK_MONOTONIC)`.
- TAI support integrates Windows leap-second registry data with Cygwin fallback file policy.
- Encoded process and thread CPU clock IDs integrate with Cygwin PID and pthread sequence handling.

## Risks

- Leap-second data is cached after first initialization; runtime registry/file changes are not reflected.
- Process CPU path does not check `OpenProcess` or `NtQueryInformationProcess` failure as defensively as the thread path.
- Fallback monotonic math depends on stable `SharedUserData.InterruptTimeBias` across a sampled loop.
- `get_clock` trusts `CLOCKID(clk_id)` to index `cyg_clock`; encoded IDs must remain compatible with table ordering.

## Test/Build Signals

- Build requires `clock.h` class declarations and constants such as `MAX_CLOCKS`, `NS100PERSEC`, `NSPERSEC`, and `FACTOR`.
- Tests should verify each POSIX clock ID returns valid `timespec` values and reported resolution.
- Compatibility tests should cover systems with and without precise interrupt-time APIs.
- TAI tests can use registry or `/etc/leapsecs` fixtures to verify leap-second offset behavior.
