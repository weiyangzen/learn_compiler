# Research: sources/newlib-cygwin/include/gdb/remote-sim.h

## Purpose
Defines the public interface between GDB and target simulators. It abstracts simulator creation, program loading, inferior setup, memory/register access, execution control, stop reporting, and simulator commands.

## Important APIs/Data Structures
`SIM_ADDR` is the simulator address type, `SIM_DESC` is an opaque simulator handle, `SIM_OPEN_KIND` selects standalone/debug/core/profile open modes, and `SIM_RC` reports success/failure. Public functions include `sim_open`, `sim_close`, `sim_load`, `sim_create_inferior`, `sim_read`, `sim_write`, `sim_fetch_register`, `sim_store_register`, `sim_info`, `sim_resume`, `sim_stop`, `sim_stop_reason`, `sim_do_command`, and `sim_complete_command`. `enum sim_stop` reports running, polling, exited, stopped, or signalled states.

## Control Flow
GDB opens a simulator, loads a program, creates an inferior with argv/env, reads or writes memory/registers as needed, resumes execution, requests stops, queries stop reasons, and finally closes the simulator.

## Dependencies
Uses `bfd` and `host_callback_struct` forward declarations and may depend on `CORE_ADDR_TYPE` if supplied by the build.

## Integration Points
Implemented by architecture simulators and consumed by GDB remote-sim target code and standalone simulator front ends.

## Risks
Register sizes, address spaces, signal numbers, and load semantics vary by target. Legacy register functions may ignore `length`, so callers must handle zero, -1, and mismatched sizes defensively.

## Test/Build Signals
Signals include simulator/GDB builds, load-and-run smoke tests, memory/register roundtrips, single-step/stop tests, signal delivery tests, and command-completion tests.
