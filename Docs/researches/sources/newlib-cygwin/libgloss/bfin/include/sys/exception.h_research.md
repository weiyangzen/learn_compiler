# Research: sources/newlib-cygwin/libgloss/bfin/include/sys/exception.h

## Purpose

`sys/exception.h` exposes user-friendly Blackfin interrupt and exception definitions. It provides exception classification macros, fault-register addresses and bit masks, interrupt-kind enumeration, interrupt-info records, handler declaration helpers, and prototypes for registering or raising handlers.

## Important APIs/Data Structures

- Fault MMR address macros identify data/code fault status and address registers plus the event vector table base.
- EXCAUSE classification macros include `EX_BITS`, `EX_TYPE`, `EX_DEBUG`, `EX_SYS`, `EX_IS_DEBUG_EXCEPTION(E)`, `EX_IS_SYSTEM_EXCEPTION(E)`, `EX_IS_USER_EXCEPTION(E)`, `EX_IS_SERVICE_EXCEPTION(E)`, and `EX_IS_ERROR_EXCEPTION(E)`.
- Exception constants cover debug single-step/trace overflow and system exceptions such as undefined instruction, illegal instruction combination, CPLB protection/miss/multiple hit, alignment, unrecoverable event, watchpoint, code access, and illegal supervisor-resource use.
- Hardware-error macros decode `HWERRCAUSE`, with a non-LP versus LP split for selected causes.
- `interrupt_kind` enumerates event-vector slots from emulation/reset/NMI/exception/global interrupt enable/hardware error/timer through IVG7-IVG15.
- `interrupt_info` captures interrupt kind, value, program counter, fault address, and fault status.
- `ex_handler_fn` names handler function pointers, while `EX_HANDLER`, `EX_INTERRUPT_HANDLER`, `EX_EXCEPTION_HANDLER`, `EX_NMI_HANDLER`, and `EX_REENTRANT_HANDLER` encode compiler pragmas for handler declarations.
- `get_interrupt_info`, `_ex_report_event`, `register_handler`, `register_handler_ex`, and `raise_interrupt` are the declared runtime entry points.

## Control Flow

The header itself has compile-time control flow for include guards, system-header pragmas, MISRA diagnostics, C++ `extern "C"`, and LP/non-LP hardware-error definitions. Runtime control flow is provided by external implementations: handlers are declared with the macros, registered into event vectors, interrupts/exceptions occur, `get_interrupt_info` fills a caller-provided record, and optional diagnostics or explicit `raise_interrupt` calls dispatch through the runtime.

## Dependencies

The file depends on compiler support for `_Pragma` handler attributes such as `interrupt`, `exception`, `nmi`, and `interrupt_reentrant`. It depends on `__ADSPLPBLACKFIN__` for hardware-error decoding and on external definitions of the declared functions.

## Integration Points

This is the high-level interface over the event-vector and SEQSTAT/fault-register constants also represented in the low-level `def*.h` headers. It integrates with startup code that initializes the EVT, runtime exception handlers, application-installed interrupt handlers, diagnostics, and any code that wants to raise a software interrupt from C.

## Risks

Handler declarations are compiler-specific; using the wrong macro can generate the wrong prologue/epilogue for an interrupt context. `EX_INT_DEFAULT`, `EX_INT_IGNORE`, and the enable constants are sentinel values, so accidental casts or ordinary function pointers matching those values would be dangerous. Fault decoding differs between LP and non-LP targets, and incorrect target macros can misclassify hardware errors.

## Test/Build Signals

Build tests should compile as C and C++ to verify `extern "C"` compatibility and handler macro expansion. Runtime tests need a Blackfin simulator or target: register a handler, verify the previous handler return, exercise `register_handler_ex` enable/disable/keep behavior, raise a software interrupt, and confirm `interrupt_info` fields match exception kind, PC, fault address, and status.
