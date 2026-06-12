# Research: sources/valgrind/drd/drd_suppression.h

## Purpose
`drd_suppression.h` declares suppression and address-tracing APIs shared between DRD core code and client-request handlers.

## Important APIs/Data Structures
The header exposes `DRD_(g_any_address_traced)`, lifecycle and trace-control functions, suppression range functions, hb-variable marking, tracing range functions, and `DRD_(suppression_stop_using_mem)`. It also provides inline `DRD_(any_address_is_traced)`.

## Control Flow
Callers initialize once, then mark or clear ranges as client requests or memory lifetime events occur. Fast paths can use `any_address_is_traced` before doing more expensive traced-range checks.

## Dependencies
The header includes `drd_basics.h` and `pub_tool_basics.h` for DRD naming and Valgrind address/boolean types.

## Integration Points
Memory allocation wrappers, stack cleanup, race filtering, and tracing-related client requests all integrate through this interface.

## Risks
Because the header exposes a global flag, code that updates `s_traced` must keep `DRD_(g_any_address_traced)` synchronized. Callers must use half-open address ranges consistently.

## Test/Build Signals
Compilation verifies the public interface. Runtime tests should ensure traced-address fast-path behavior changes when the last traced load range is cleared.
