# Research: sources/newlib-cygwin/libgloss/bfin/include/defBF609.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_329bc32128ff_0001: lines 1-2635
- chunk_7ce45caf049f_0002: lines 2636-5346
- chunk_c0c1fd932435_0003: lines 5347-8171
- chunk_094d0f52a861_0004: lines 8172-10833
- chunk_a745055627c7_0005: lines 10834-13732
- chunk_9816f8da4a04_0006: lines 13733-16642
- chunk_3babe255c56b_0007: lines 16643-19426

## Synthesized Findings

### chunk_329bc32128ff_0001 lines 1-2635

# Chunk Research: chunk_329bc32128ff_0001

Source path: `sources/newlib-cygwin/libgloss/bfin/include/defBF609.h`
Line range: 1-2635

## Scope

This chunk is the opening portion of the auto-generated Analog Devices ADSP-BF609 register definition header. It establishes the include guard, the generated-header marker, the `_ADI_MSK(mask, type)` helper macro, module-presence feature macros, and the first hardware register/bitfield groups:

- Core register-file fields: `ASTAT`, `LT`, `SEQSTAT`, and `SYSCFG`.
- Counter block `CNT0` register addresses and generic `CNT_*` field definitions.
- RSI/SDMMC block `RSI0` register addresses and generic `RSI_*` field definitions.
- Controller Area Network block `CAN0` register addresses, including 32 mailbox address sets, acceptance masks, CAN control/status/error fields, and mailbox data/ID field masks.
- Link Port blocks `LP0` through `LP3` register addresses and generic `LP_*` field definitions.
- Start of General Purpose Timer block `TIMER0`, including register addresses and the first generic `TIMER_*` bitfields through the `TIMER_RUN_CLR` section header.

## APIs And Exposed Macros

The public API is entirely preprocessor macros. There are no C functions, types, structs, or inline routines in this chunk.

Macro families exposed here:

- Header guards and metadata: `_DEF_BF609_H`, `__ADI_GENERATED_DEF_HEADERS__`.
- MISRA handling: conditional `#pragma diag(push/pop)` and suppressions for `_MISRA_RULES`.
- Assembly-aware typed bitmask helper: `_ADI_MSK(mask, type)`. In assembly mode it returns raw `(mask)`; otherwise it casts to the provided integer type.
- Device feature flags: `__ADI_HAS_SYS__`, `__ADI_HAS_SIMENV__`, `__ADI_HAS_CNT__`, `__ADI_HAS_RSI__`, `__ADI_HAS_CAN__`, `__ADI_HAS_LP__`, `__ADI_HAS_TIMER__`, and many later-module flags through `__ADI_HAS_PF__`. These let other headers or drivers conditionally compile BF609-specific peripheral support.
- Register address constants: `REG_CNT0_*`, `REG_RSI0_*`, `REG_CAN0_*`, `REG_LP[0-3]_*`, and `REG_TIMER0_*`.
- Bit position macros: `BITP_<REGISTER>_<FIELD>`, giving the shift position for a field.
- Bit mask macros: `BITM_<REGISTER>_<FIELD>`, using `_ADI_MSK(..., uint16_t)` or `_ADI_MSK(..., uint32_t)`.
- Enumerated field values: `ENUM_<REGISTER>_<VALUE>` for selected fields, especially mode/configuration fields in `CNT_CFG`, interrupt mask choices in `CNT_IMSK`, exception values in `SEQSTAT`, link-port status/configuration states, and similar.

Register address coverage in this chunk:

- `CNT0`: configuration, interrupt mask/status, command, debounce, counter, max, and min registers at `0xFFC00400` through `0xFFC0041C`.
- `RSI0`: SD/MMC/CE-ATA control, command, response, data, FIFO, boot timing, exception/status, config, read-wait, and peripheral ID registers at `0xFFC00604` through `0xFFC006DC`.
- `CAN0`: mailbox control/status groups, global CAN registers, acceptance mask low/high registers for mailboxes 0-31, and per-mailbox data/length/timestamp/ID registers from `0xFFC00A00` through `0xFFC00FFC`.
- `LP0`-`LP3`: four link-port instances, each with control/status/divider/tx/rx/shadow-buffer registers from `0xFFC01000` through `0xFFC0131C`.
- `TIMER0`: block-level timer registers and per-timer `TMR0`-`TMR7` config/count/period/width/delay register addresses from `0xFFC01400` through `0xFFC01550`.

## Control Flow

There is no runtime control flow. The only control flow is preprocessor selection:

- `_MISRA_RULES` wraps compiler diagnostics that suppress MISRA warnings for function-like macros and token operators in generated ADI headers.
- `_LANGUAGE_ASM` or `__ASSEMBLER__` changes `_ADI_MSK` expansion so assembly source receives uncast numeric literals.
- `__ADI_GENERATED_DEF_HEADERS__` is set only if not already defined, making this header cooperate with a larger generated-header include stack.

All register behavior described by the macros is deferred to code that includes this header and performs memory-mapped I/O.

## State And Hardware Semantics

This chunk names hardware state rather than storing software state.

- Core state fields cover arithmetic flags (`ASTAT`), loop-top address bits (`LT`), exception/hardware error status (`SEQSTAT`), and supervisor/system configuration (`SYSCFG`).
- `CNT` state includes operating mode, boundary behavior, debounce, enable, interrupt masks/status, and write-one command actions that load/copy/clear counter, min, max, and zero-marker behavior.
- `RSI` state includes card type, bus width, clocking, command/response status, data transfer direction/mode/DMA enable, FIFO readiness, CRC/timeout errors, CE-ATA boot and sleep/wakeup status, card-detect/SDIO interrupts, and SD/MMC configuration.
- `CAN` state is extensive: mailbox enable/direction/transmit request/abort/transmit acknowledge/receive pending/lost/interrupt/remote-frame/overwrite-protection fields for mailbox groups 1 and 2; timing, debug, error-counter, global interrupt status/mask/flag, control, interrupt outputs, temporary mailbox disable, warning thresholds, error status, universal counter configuration, acceptance masks, and mailbox data/identifier fields.
- `LP` state covers transmit/receive mode, enable, interrupt masks, bus busy/idle, FIFO status, overflow, receive/transmit request, and divider.
- `TIMER0` state begins with revision, run/run-set/run-clear, stop configuration, data/status interrupt masks and latches, trigger controls, error type, broadcast period/width/delay, and per-timer configuration/count/period/width/delay addresses. The chunk ends before the `TIMER_RUN_CLR` bit definitions themselves.

## Dependencies And Integration

Direct compile-time dependencies visible in this chunk:

- `uint16_t` and `uint32_t` are used in `_ADI_MSK` casts but are not defined here. Including code must provide fixed-width integer typedefs, commonly via another ADI generated wrapper or `<stdint.h>`, before these macros are expanded in C mode.
- The `#pragma diag(...)` syntax appears ADI/compiler-specific and is gated by `_MISRA_RULES`; non-ADI toolchains should not see it unless they define that macro.
- Assembly consumers rely on `_LANGUAGE_ASM` or `__ASSEMBLER__` to avoid C casts in macro literals.

Integration expectations:

- Drivers and startup code include this header to form typed bitmasks and physical MMR addresses for BF609 peripherals.
- Code likely combines `REG_*` address constants with memory-mapped access macros from another header. This chunk does not define volatile dereference helpers.
- Peripheral-specific drivers may rely on `__ADI_HAS_*` flags to select BF609 module availability.

## Risks And Sharp Edges

- The header is explicitly auto-generated; local edits would be fragile and may be overwritten by regenerated ADI definitions.
- The register constants are untyped integer literals. Incorrect casts or dereference widths in consumer code can cause invalid MMR accesses even though masks use `uint16_t`/`uint32_t`.
- `_ADI_MSK` depends on `uint16_t`/`uint32_t` visibility in C compilation. A standalone include without fixed-width integer definitions can fail.
- Some field groups are repetitive mailbox/timer aliases. Copy/paste use in downstream code can easily mix mailbox group 1 versus group 2, or mailbox number/address offsets.
- Several masks intentionally omit reserved bits and some bit positions are non-contiguous. Consumers must mask and shift fields rather than assuming dense low-bit values.
- Write-one command/status-clear style registers are represented only as names and masks. This header does not encode side effects, ordering requirements, required polling, or interrupt-clear semantics.
- The chunk ends at a section boundary for `TIMER_RUN_CLR` but before its macro definitions, so any chunk-local analysis of Timer run-clear behavior is incomplete.

## Unresolved Cross-Chunk References

- The rest of the `TIMER` generic bitfield definitions begin after line 2635, starting with `TIMER_RUN_CLR`; later chunks must cover the corresponding clear aliases, stop configuration, interrupt masks/latches, trigger controls, error type fields, broadcast fields, and per-timer `TMRn_*` configuration semantics.
- The include guard closes later in the file, outside this chunk.
- Additional module register blocks advertised by `__ADI_HAS_*` flags, such as CRC, TWI, UART, PORT, DMA, SEC, TRU, CGU, USB, L1, debug, and others, are not defined in this chunk and must be researched in later chunks.
- Any memory-mapped register access helper macros, volatile pointer definitions, or higher-level BF609 startup/driver code are outside this chunk.
- Reset values, access permissions, read/write side effects, and ordering requirements are not present in this header fragment; they require other generated headers or the BF609 hardware reference manual.


### chunk_7ce45caf049f_0002 lines 2636-5346

# Chunk Research: chunk_7ce45caf049f_0002

Source path: `sources/newlib-cygwin/libgloss/bfin/include/defBF609.h`
Line range: 2636-5346

## Scope

This chunk is a generated-style Blackfin BF609 hardware register definition slice. It contains C preprocessor constants only: no functions, structs, inline helpers, executable statements, or include-guard boundaries are visible in this range.

The chunk starts inside timer register bit definitions at `TIMER_RUN_CLR` and continues through timers, CRC, TWI, UART, GPIO ports, pads control, and pin-interrupt registers. It ends in the middle of the `PINT_PINSTATE` mask block, after `BITM_PINT_PINSTATE_PIQ15`.

## APIs And Data Defined

The exported API is a set of macro names consumed by low-level board support, startup code, and device drivers:

- Timer control/status macros: `BITP_TIMER_*`, `BITM_TIMER_*`, and `ENUM_TIMER_*` entries for stop configuration, interrupt masks/latches, trigger masks/enables, error types for timers 0-7, and `TIMER_TMR_CFG` mode/configuration fields.
- CRC register addresses and fields: `REG_CRC0_*` and `REG_CRC1_*` base addresses plus common `CRC_CTL`, `CRC_INEN`, `CRC_INEN_SET`, `CRC_INEN_CLR`, `CRC_STAT`, and `CRC_REVID` bit metadata.
- TWI register addresses and fields: `REG_TWI0_*` and `REG_TWI1_*` addresses for clock, control, slave/master, interrupt, FIFO, and data registers, plus shared `TWI_*` masks/enumerations for enable, prescale, SCCB mode, ACK/NAK behavior, bus status, interrupt status/mask, FIFO flush/threshold, and 8-bit data values.
- UART register addresses and fields: `REG_UART0_*` and `REG_UART1_*` addresses plus shared `UART_*` masks/enumerations for revision, control, status, scratch, clock divisor, interrupt mask/set/clear, receive/transmit buffers, address/insert pulse, shift registers, and TX/RX counters.
- GPIO port register addresses and fields: `REG_PORTA_*` through `REG_PORTG_*` define seven repeated port register blocks. Shared `PORT_*` masks cover function enable, data read/write/set/clear/toggle, direction set/clear, input enable set/clear, mux selection, polarity, lock, and revision ID.
- Pads control macros: `REG_PADS0_EMAC_PTP_CLKSEL`, `REG_PADS0_TWI_VSEL`, `REG_PADS0_PORTS_HYST`, and associated masks for EMAC/PTP clock selection, TWI voltage selection, and per-port hysteresis.
- Pin interrupt register addresses and fields: `REG_PINT0_*` through `REG_PINT5_*` define six repeated PINT blocks. Shared `PINT_*` masks cover interrupt unmask/mask, request, 4-bit assignment lanes, edge set/clear, invert set/clear, and the visible high half of pin-state masks.

The macro families follow the file-wide convention: `REG_*` gives a memory-mapped register address, `BITP_*` gives a bit position, `BITM_*` gives a typed mask through `_ADI_MSK`, and `ENUM_*` gives named field values.

## Control Flow

There is no runtime control flow in this chunk. Its constants influence control flow indirectly in consumers that poll status bits, branch on interrupt/error/status flags, or assemble MMIO writes.

Typical consuming flow:

1. C or assembly-facing board support includes `defBF609.h` for numeric register addresses and bitfields.
2. Code optionally includes `cdefBF609.h`, which maps many `REG_*` constants from this file to `volatile uint32_t *` pointer macros such as `pREG_CRC0_CTL`, `pREG_UART0_CTL`, and `pREG_PORTA_FER`.
3. Firmware or libgloss code writes control registers with `BITM_*`/`ENUM_*` combinations and reads status registers using matching masks.

The visible hardware workflows described by these macros include timer start/stop/error handling, CRC block operation and interrupts, TWI master/slave transactions, UART serial configuration and interrupt handling, GPIO mux/data/direction setup, pad electrical configuration, and pin-interrupt routing.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. It describes external processor state in BF609 memory-mapped peripherals:

- Timer state includes run/stop modes, data and status interrupt masks/latches, trigger routing, per-timer error classification, watchdog/PWM/capture modes, clock selection, broadcast update controls, and emulation behavior.
- CRC state includes control flags for mirroring/swapping, FIFO source, auto-clear behavior, block enable, interrupt enables, status bits, result registers, polynomial configuration, data counts, and revision IDs.
- TWI state includes clock divider timing, module enable/prescale, slave address and response behavior, master address/count/direction/stop/restart controls, interrupt status/masks, FIFO thresholds/flushes, and byte data registers.
- UART state includes serial mode, parity, stop bits, word length, IrDA/MDB options, loopback, flow control, TX/RX status and sticky flags, baud divisor, interrupt masks, buffers, shift registers, and counters.
- GPIO/pads/PINT state includes pin function muxing, output data, direction, input enable, polarity, locks, hysteresis, voltage selection, pin interrupt assignment, edge and invert configuration, request bits, and pin-state observation.

The set/clear/toggle alias registers are important state APIs: writing a mask to aliases such as `*_SET`, `*_CLR`, or `*_TGL` changes selected bits without requiring a read-modify-write of the base register.

## Dependencies

- `_ADI_MSK` is defined earlier in `defBF609.h` and is required by every `BITM_*` and `ENUM_*` macro in this chunk. It may cast masks to fixed-width integer types depending on assembler/C preprocessing context.
- Fixed-width integer types such as `uint16_t` and `uint32_t` are assumed by the mask macros; those definitions are outside this chunk.
- `sources/newlib-cygwin/libgloss/bfin/include/cdefBF609.h` directly includes `defBF609.h` and wraps many `REG_*` addresses from this chunk as volatile pointer macros for C code.
- Neighboring BF60x headers (`defBF606.h`, `defBF607.h`, and corresponding `cdef*.h` files) contain parallel register maps; they are useful for consistency checks but are separate processor contracts.
- Runtime meaning depends on the BF609 hardware manual and silicon behavior. This header only defines numeric addresses and bit encodings, not ordering, delays, write-one-to-clear semantics, or interrupt service policies.

## Risks And Invariants

- Numeric fidelity is the main invariant. A wrong address, bit position, mask width, or enum value can silently program an unrelated hardware register field.
- Macro spelling is part of the ABI for low-level source. Renaming `REG_*`, `BITP_*`, `BITM_*`, or `ENUM_*` symbols can break code that uses token naming conventions or direct macro references.
- Register width matters. Many TWI and timer masks are typed as `uint16_t`, while CRC, UART, GPIO, pads, and PINT masks are mostly `uint32_t`; consumers should not blindly widen/narrow MMIO accesses.
- Repeated instance blocks must stay aligned. CRC0/CRC1, TWI0/TWI1, UART0/UART1, PORTA-PORTG, and PINT0-PINT5 share layouts with different base addresses; copy/paste drift would compile but target the wrong peripheral or field.
- The chunk includes many alias registers. Treating set/clear aliases as ordinary readable base state, or using base-register read-modify-write logic on alias addresses, can produce incorrect hardware effects.
- Some enum names are intentionally reused within the same register family. For example `ENUM_TWI_MSTRCTL_NORM` appears for more than one zero-valued field state; macro redefinition behavior must be checked before changing or regenerating this header.
- Manual edits are high risk because this file appears generated from an authoritative register database.

## Unresolved Cross-Chunk References

- The chunk starts after the `TIMER_RUN_CLR` heading and earlier `TIMER_RUN_CLR` context. Lines before 2636 contain the beginning of the timer register map, register addresses, and likely the matching `TIMER_RUN`, `TIMER_RUN_SET`, and other timer sections.
- `_ADI_MSK`, include guards, type/header setup, and earlier BF609 core/peripheral register families are outside this line range.
- The end of `PINT_PINSTATE` is outside this chunk. Lines after 5346 should define masks for `PIQ14` through `PIQ0`, then continue with later PINT registers such as latch/assignment/status if present.
- `cdefBF609.h` exposes volatile pointer macros for register addresses defined here, but its full pointer coverage and any access-width assumptions are outside this chunk.
- Actual BF609 startup code, interrupt handlers, serial/TWI drivers, GPIO configuration users, and timer/CRC users are not visible in this slice, so usage frequency and ordering constraints must be resolved from consumer chunks.


### chunk_c0c1fd932435_0003 lines 5347-8171

# Chunk Research: chunk_c0c1fd932435_0003

Source path: `sources/newlib-cygwin/libgloss/bfin/include/defBF609.h`
Line range: 5347-8171

## Scope

This chunk is a generated-style hardware register definition region for the ADSP-BF609 Blackfin support header. It exports preprocessor constants only: memory-mapped register addresses, bit positions, bit masks, and enumerated field values. There are no functions, structs, runtime branches, or storage objects in this line range.

The chunk begins in the tail of the pin-interrupt definitions, then covers complete or near-complete register families for:

- `PINT_LATCH` pin interrupt latch bits.
- `SMC0` and common `SMC_*` static memory controller registers and fields.
- `WDOG0`, `WDOG1`, and common `WDOG_*` control/status fields.
- `EPPI0`, `EPPI1`, `EPPI2`, and common `EPPI_*` enhanced parallel peripheral interface registers and fields.
- `PIXC0` and common `PIXC_*` pixel compositor registers and fields.
- `PVP0` and common `PVP_*` pixel/video processor block, pipe, converter, threshold, histogram, and interrupt fields.
- `PWM0`, `PWM1`, and common `PWM_*` pulse-width modulator registers and fields through `PWM_DLYD`.

## APIs And Exports

The public API is macro-based. Consumers include this header and use the symbols directly in low-level C or assembly-facing code to access MMRs and compose register values.

Address macros use the `REG_<INSTANCE>_<REGISTER>` pattern. Examples in this chunk include `REG_SMC0_B0CTL`, `REG_EPPI0_CTL`, `REG_PIXC0_CTL`, `REG_PVP0_CTL`, `REG_PWM0_CTL`, and `REG_PWM1_CTL`. These constants are raw physical MMR addresses in the `0xFFC16000` through `0xFFC1B4B4` region for the peripherals covered here.

Bit position macros use the `BITP_<BLOCK>_<REGISTER>_<FIELD>` pattern and expand to integer shift positions. Bit mask macros use the `BITM_<BLOCK>_<REGISTER>_<FIELD>` pattern and wrap a literal with `_ADI_MSK(..., uint32_t)` or, for a few narrower registers such as some PIXC fields, `_ADI_MSK(..., uint16_t)`.

Enumerated field-value macros use the `ENUM_<BLOCK>_<REGISTER>_<VALUE>` pattern and expand to already-shifted bit patterns, also generally through `_ADI_MSK`. These are most prominent in EPPI, PVP, and PWM control/status fields, where they document valid configuration choices such as enable/disable, pipe selection, data size, polarity, transfer type, interrupt mask state, and status state.

## Register Families

`PINT_LATCH` defines positions and masks for pin interrupt latch lines `PIQ31` through `PIQ0`. This completes or continues the pin interrupt section from the preceding chunk; the first visible lines also include tail `PINT_PINSTATE` masks for lower pin interrupt state bits.

`SMC0` exposes banked static-memory controller address constants for grant control/status and banks 0 through 3. The common `SMC_*` fields define bus grant disable/status bits, per-bank control fields for flash burst type, burst clock divisor, page size, ARDY behavior, select control, access mode, and enable, plus timing fields for read/write setup, hold, access, page wait, idle, transition, pre-access, and pre-setup timing. The bank field layouts are repeated for banks 0, 1, 2, and 3.

`WDOG0` and `WDOG1` expose control, count, and status register addresses. Common watchdog fields in this chunk are minimal: rollover and enable in `WDOG_CTL`, plus the corresponding mask constants.

`EPPI0`, `EPPI1`, and `EPPI2` expose identical address maps offset by instance. The common `EPPI_*` fields cover status, horizontal/vertical count and delay, frame and line dimensions, clock divisor, frame sync widths/periods, clipping thresholds, interrupt masks, and `EPPI_CTL`/`EPPI_CTL2` configuration. `EPPI_CTL` is densely enumerated, covering clock gating, muxing, DMA finish, one/two-channel DMA, RGB formatting, word/sample split behavior, swapping, packing, skipping, mirroring, data length, frame sync polarity, clock polarity, sign extension, internal/external sync and clock generation, blanking generation, ITU interlace/progressive mode, frame sync configuration, ITU/non-ITU transfer type, direction, and enable.

`PIXC0` exposes pixel compositor addresses for frame dimensions, overlay A/B windows and transparency, interrupt status, color-conversion matrix components, bias, transparency color, and revision ID. Common `PIXC_*` fields cover compositor enable, overlay enables, image/overlay/output formats, up/down sampling, transparent color, RGB formats, transparency ratios, interrupt status/enables, conversion matrix coefficients, bias vector, transparency color components, and revision fields.

`PVP0` is the largest portion of this chunk. It begins with block ID enumerations such as `ENUM_PVP_GCFG`, `ENUM_PVP_OPF0`, `ENUM_PVP_PEC`, `ENUM_PVP_IIM0`, `ENUM_PVP_ACU`, `ENUM_PVP_UDS`, `ENUM_PVP_IPF0`, `ENUM_PVP_CNV0`, `ENUM_PVP_THC0`, and `ENUM_PVP_PMA`, which are used by configuration fields that route data between PVP blocks. The address map covers global revision/control/interrupt/status registers, OPF output pipe blocks, PEC edge/crossing thresholds, IIM integral-image blocks, ACU arithmetic/accumulation constants, UDS up/down scaling, IPF input pipe controls and status, CNV converters and their coefficient matrices, THC threshold/histogram/RLE blocks, and PMA configuration.

The common `PVP_*` fields model PVP configuration and interrupt state. `PVP_CTL` controls data checking, finish-on-complete, draining, start/end modes, and module enable. `PVP_IMSK`, `PVP_STAT`, `PVP_ILAT`, and `PVP_IREQ` share a large interrupt/status vocabulary covering ACU saturation/divide errors, IIM signed/unsigned overflow, THC ready, memory/camera pipe ready and drain done, camera pipe pixel overrun, first-pixel events, DDE stall/overflow events, MMR write errors, and data-complete events. Later PVP blocks define pipe graph inputs through `IBLOCK*`, `IPORT*`, `MPIPE`, and `START`, plus specialized control fields for OPF data sizing, PEC derivative/zero-crossing behavior, IIM scaling/mode/overflow positions, ACU arithmetic selection, UDS sizing, IPF tag/pipe controls, CNV format/coefficient/scale fields, THC output and histogram modes, and PMA routing.

`PWM0` and `PWM1` expose mirrored pulse-width modulator instance address maps. Each instance has global control, channel configuration, trip configuration, status, interrupt mask/latch, chopping, dead-time, sync width, five timer period registers, four channel delay registers, and per-channel control/duty registers for channels A through D. Common `PWM_*` fields in this chunk cover global enable, emulation-run behavior, software trip, per-channel delay-counter enables, internal/external sync selection, channel polarity/chopping/low-side mode/timer-reference configuration, trip source enables and modes, timer phase and period status, fault/self-restart/raw trip status, interrupt mask/latch bits, chopping divisor, dead time, sync pulse width, timer periods, and channel delay values.

## Control Flow And State

There is no executable control flow in this chunk. The implied control flow belongs to consuming firmware: code writes values composed from these macros to memory-mapped registers, then reads status/latch/request registers to observe peripheral state.

The exposed hardware state is broad:

- Latched interrupt bits for pin interrupts, PVP, and PWM.
- SMC bus grant and per-bank memory timing/configuration state.
- Watchdog enable/rollover state.
- EPPI video/data transfer configuration, counters, clipping thresholds, frame sync timing, and FIFO/error interrupt masking.
- PIXC overlay/composition windows, color conversion coefficients, transparency, and interrupt state.
- PVP pipeline routing, processing mode, arithmetic/conversion parameters, status/error/overflow events, and block-ready/drain events.
- PWM timer period/phase, channel output behavior, trip/fault state, dead time, sync, and interrupt state.

Some fields have read-like names (`STAT`, `ILAT`, `IREQ`, `*_STAT`, `REVID`) while others are configuration/control fields (`CTL`, `CFG`, `IMSK`, `TM*`, `DLY*`). The header does not encode access direction; consumers must rely on the hardware manual or adjacent driver code for read-only, write-one-to-clear, latch-clear, and sequencing semantics.

## Dependencies

This chunk depends on macro/type definitions outside the visible line range:

- `_ADI_MSK(value, type)` must be defined earlier in the header or an included header. All `BITM_*` and most `ENUM_*` values depend on its behavior.
- `uint32_t` and `uint16_t` must be visible at preprocessing/compile time.
- The surrounding include guard and any C/C++ compatibility wrappers are outside this chunk.

The symbols are designed to be consumed by BF609 low-level runtime, BSP, driver, startup, diagnostic, or bare-metal code. The definitions have no direct dependency on newlib libc behavior beyond being packaged in `libgloss/bfin`.

## Risks And Edge Cases

Because this is a dense macro address map, the primary risks are silent hardware misconfiguration from a wrong literal, wrong mask width, wrong field shift, or misleading enumerated value. The compiler generally cannot validate whether a chosen `ENUM_*` value matches the target register field.

The chunk mixes `uint32_t` and `uint16_t` masks. Consumers that assume all masks are 32-bit may still compile but could produce surprising types in expressions, especially with promotion-sensitive code or strict warning settings.

Several comments appear mechanically generated and include typos or truncation, such as `Veritcal`, `king Generation`, and `Transfer Type ( Operating Mode)`. These do not affect macro values but can mislead human readers and generated documentation.

Some common-field macros are shared across multiple register instances, while address macros are instance-specific. A caller must pair the correct `REG_EPPI<n>_*`, `REG_PWM<n>_*`, or `REG_PVP0_*` address with the matching common `BITM_*`/`ENUM_*` family.

PVP pipeline configuration depends on block ID enum values and `IBLOCK`/`IPORT` fields. Incorrect graph routing can still be syntactically valid because the header only defines numeric pieces.

Interrupt latch/status/request definitions for PVP intentionally share enumerations by comment reference: `PVP_ILAT` and `PVP_IREQ` say their fields and enumerations are also in the common PVP set near `PVP_STAT`. This creates a cross-reference that is easy to miss when generating per-register documentation.

This chunk ends immediately after `BITP_PWM_DLYD_VALUE`; the corresponding `BITM_PWM_DLYD_VALUE` and subsequent PWM channel-control/duty field definitions are likely in the next chunk. Any whole-file report must join the PWM section across the chunk boundary.

## Unresolved Cross-Chunk References

The beginning is midstream from the preceding pin interrupt section: visible lines start with lower `PINT_PINSTATE` masks before the `PINT_LATCH` section. The matching `PINT_PINSTATE` positions and upper masks are in an earlier chunk.

The generic macro `_ADI_MSK`, type includes, include guards, and file-level context are outside this chunk and must be resolved from earlier parts of `defBF609.h` or surrounding headers.

The PWM register field coverage is incomplete at the end of the requested line range. The next chunk should continue with `PWM_DLYD` mask(s) and likely per-channel PWM control/duty register fields (`ACTL`, `BCTL`, `CCTL`, `DCTL`, `AH*`, `AL*`, `BH*`, `BL*`, `CH*`, `CL*`, `DH*`, `DL*`).

The complete semantics of hardware read/write side effects, reserved bits, reset defaults, and required programming order are not encoded in these macros and must come from other chunks, hardware manuals, or drivers that use this header.


### chunk_094d0f52a861_0004 lines 8172-10833

# Chunk Research: chunk_094d0f52a861_0004

Source path: `sources/newlib-cygwin/libgloss/bfin/include/defBF609.h`
Line range: 8172-10833

## Scope

This chunk is a generated-style Blackfin BF609 hardware register-definition header segment. It contains C preprocessor constants only: no functions, structs, storage, conditionals, loops, or executable statements are defined in this range.

The range defines 2,095 macros: 629 `REG_*` memory-mapped register addresses, 620 `BITP_*` bit-position constants, 607 `BITM_*` bit masks, and 239 `ENUM_*` field values. These macros form a compile-time API for low-level code that programs BF609 peripheral registers through MMIO addresses and bitfields.

The slice begins at the `PWM_ACTL` field definitions after earlier PWM timer/delay definitions, then covers video routing, system watchpoint/debug units, Ethernet MAC, SPORT serial ports, and the start of SPI field definitions. It ends inside the `SPI_SLVSEL` register field enumeration.

## APIs And Register Families

The public API is the macro namespace exported by this header:

- `PWM_*` definitions at lines 8173-8351 cover PWM channel A/B/C/D control and duty-cycle registers. `PWM_ACTL` defines the common `ENUM_PWM_*` pulse-mode, crossover, and high/low-side output values; `PWM_BCTL`, `PWM_CCTL`, and `PWM_DCTL` reuse those common enumerations. Per-channel `AH/AL/BH/BL/CH/CL/DH/DL` registers expose 16-bit asserted/de-asserted duty counts.
- `REG_VID0_CONN` and `VID_CONN` field macros at lines 8353-8383 expose the video subsystem connection register. Fields select PPI broadcast modes and connectivity for `PPI0/1/2_TX`, `PVP0IN`, and `PIXC0IN`.
- `REG_SWU0_*` through `REG_SWU6_*` at lines 8385-8653 define seven System Watchpoint Unit instances. Each instance has global control/status plus four groups of control, lower/upper address, ID, count, bandwidth target, history, and current registers.
- Shared `SWU_*` bitfields at lines 8655-8776 define global enable/reset, match/interrupt/bandwidth status, watchpoint control actions and comparison enables, ID mask/value fields, count fields, target min/max bandwidth, history windows, and current bandwidth/count.
- `REG_SDU0_*` and shared `SDU_*` bitfields at lines 8778-8871 define the System Debug Unit ID/control/status, memory access controls, DMA read/write data registers, boot/debug message flags, and group halt master/slave selectors.
- `REG_EMAC0_*` and `REG_EMAC1_*` at lines 8873-9182 define two Ethernet MAC instances. Each instance exposes MAC configuration/filtering, SMI PHY management, flow control, VLAN, debug and interrupt registers, MAC address registers, MMC counters and masks, IP checksum offload counters, PTP timestamp/PPS registers, and DMA descriptor/status/control registers.
- Shared `EMAC_*` bitfields at lines 9183-10067 define MAC configuration, frame filter, SMI address/data, flow control, VLAN, debug state, top-level interrupt status/mask, MMC control and RX/TX interrupt/mask bits, IPC RX interrupt/mask bits, timestamp/PTP controls, PPS controls, DMA bus mode/status/opmode/interrupt enable/missed-frame/watchdog/SCB bus fields.
- `REG_SPORT0_*` through `REG_SPORT2_*` at lines 10069-10167 define three SPORT instances, each split into half SPORT `A` and `B`. Each half has control, divisor, multichannel control, channel-select, error/status, control 2, primary TX/RX buffer, and secondary TX/RX buffer registers.
- Shared `SPORT_*` bitfields at lines 10169-10552 define control/status for transfer direction, primary/secondary enable and FIFO status, frame sync and clock modes, I2S/serial multichannel operation, packing, word length, bit order, companding/right-justification, divisors, multichannel windows, error masks/status, current channel, and clock/frame-sync muxing. Half `B` fields reuse the common enumerations from half `A`.
- `REG_SPI0_*` and `REG_SPI1_*` at lines 10554-10600 define two SPI instances with control, RX/TX control, clock, delay, slave select, word counts/reloads, interrupt masks/set/clear, status/latched interrupt, and RFIFO/TFIFO registers.
- Shared `SPI_*` bitfields at lines 10602-10833 define `SPI_CTL`, `SPI_RXCTL`, `SPI_TXCTL`, `SPI_CLK`, `SPI_DLY`, and the beginning of `SPI_SLVSEL`. Visible SPI options include multiple-I/O mode, fast mode, flow-control configuration, bit order, word size, MISO enable, slave-select behavior, clock polarity/phase, open drain, protected slave select, master/slave mode, module enable, RX/TX FIFO watermarks, word counters, transfer initiation, baud, delay, and the first slave-select input value.

## Control Flow

There is no executable control flow in this chunk. The effective flow is compile-time substitution:

1. Code includes `defBF609.h`.
2. Peripheral code selects a `REG_*` address for a hardware register.
3. It composes register values with `BITM_*` masks, `BITP_*` shift positions, and `ENUM_*` field constants.
4. Separate MMIO access code performs the actual reads and writes.

The ordering mirrors the generated peripheral map: PWM tail, video, SWU, SDU, EMAC, SPORT, then SPI. Runtime sequencing rules such as enabling clocks, resetting DMA, clearing interrupts, polling busy bits, and ordering descriptor setup are not encoded here.

## State And Data Effects

The header slice owns no mutable software state and has no direct side effects. It names hardware state in BF609 peripherals:

- PWM output mode and duty-cycle state for four complementary channels.
- Video subsystem routing state among PPI, PVP, and PIXC endpoints.
- Watchpoint and bandwidth-monitoring state across seven SWU instances.
- Debug/emulation, halt, memory access, DMA, reset, and boot-message state in SDU0.
- Ethernet MAC state for two controllers, including frame filtering, PHY management, counters, interrupt masks/status, PTP timestamping, PPS output, DMA descriptors, DMA process states, and bus-master status.
- SPORT state for three serial-port instances and six half-ports, including clocking, frame sync, multichannel selection, buffers, and error reporting.
- SPI state for two controllers, including transfer format, FIFO thresholds, flow control, word counters, interrupt-visible FIFO request behavior, baud rate, delay, and slave-select state.

If these macros are used incorrectly, the state changes occur in hardware through consumers outside this chunk.

## Dependencies

- All `BITM_*` and `ENUM_*` values use `_ADI_MSK(..., uint32_t)`, so this chunk depends on earlier header definitions that provide `_ADI_MSK` and `uint32_t`.
- The register names depend on the BF609 memory map. Downstream low-level code must use the exact `REG_*` constants as MMIO addresses for the target chip.
- Adjacent chunks provide surrounding register families: earlier PWM registers before line 8172 and the rest of the SPI definitions after line 10833.
- Hardware-access helpers, volatile pointer casts, or assembly/C runtime code elsewhere are responsible for actual MMIO reads/writes. This header only supplies constants.
- Field names and enumerations are shared across repeated instances. For example, PWM B/C/D control registers reuse `ENUM_PWM_*`, SPORT half B fields reuse `ENUM_SPORT_*`, and EMAC0/EMAC1 and SPI0/SPI1 share common `EMAC_*` and `SPI_*` bitfield macros.

## Risks And Invariants

- This is generated hardware metadata. Manual edits are high risk because spelling and numeric values are the API; a typo can compile cleanly while directing code to the wrong MMIO address or bit.
- The chunk starts and ends inside larger logical register families. `PWM_ACTL` depends on preceding PWM context, and `SPI_SLVSEL` is incomplete at the chunk boundary.
- Repeated hardware instances are structurally similar but not interchangeable. `SWU0` uses a different base range than `SWU1`-`SWU5` and `SWU6`; `EMAC0` and `EMAC1` have distinct address windows; `SPORT0`-`SPORT2` and `SPI0`-`SPI1` have regular but instance-specific addresses.
- Mask and enumeration names sometimes encode active-low or inverse semantics. Examples include PWM `DISLO`/`DISHI`, EMAC frame-filter controls, interrupt masks, and SPI slave-select polarity. Consumers must not infer enable/disable semantics from macro value alone.
- Status and control fields are mixed in the same namespace. Some bits represent writable controls, some read-only status, some interrupt/status clear conditions, and some counters. This chunk does not document access type or write-one-to-clear behavior.
- Several comments contain spelling or wording quirks from generated metadata, such as `FLow`, `Auxilary`, `Deffered`, and `KeDiscard`; those should not be treated as authoritative prose cleanup targets without regenerating the header.

## Unresolved Cross-Chunk References

- Lines before 8172 contain earlier PWM register definitions, including timer and delay registers that lead into the channel-control and duty macros visible here.
- Lines after 10833 contain the rest of `SPI_SLVSEL` enumerations plus later SPI register fields such as word counts, interrupt masks/status, FIFO fields, or subsequent peripherals if present.
- The file-level include guard, generation provenance, base typedefs, and `_ADI_MSK` definition are outside this chunk.
- Actual BF609 peripheral programming sequences are outside this header. EMAC DMA descriptor layout, SPORT DMA usage, SPI interrupt handling, SWU watchpoint setup, and SDU debug access all require consumer code or hardware manuals not present in this chunk.
- Any merged per-file report should reconcile this chunk with neighboring chunks so shared macro families are not described as separate APIs when they are one generated register namespace.


### chunk_a745055627c7_0005 lines 10834-13732

# Chunk Research: chunk_a745055627c7_0005

Source path: `sources/newlib-cygwin/libgloss/bfin/include/defBF609.h`
Line range: 10834-13732

## Scope

This chunk is a generated BF609 register-definition header segment. It contains only preprocessor macros: raw memory-mapped register addresses, bit positions, bit masks, and symbolic field values. There are no functions, structs, declarations with storage, or executable statements.

The range starts in the middle of the `SPI_SLVSEL` field definitions, then covers the tail of common SPI field macros, the DMA channel register map and common DMA fields, ACM0, DMC0, SCB0-SCB11, L2CTL0, SEC0 register addresses, and the beginning of the common `SEC_CCTL` bitfield section. The chunk ends before `SEC_CCTL` is complete.

## APIs and Data Model

The API surface is the macro namespace exported by `defBF609.h`.

- `REG_*` macros expose absolute hardware addresses, for example `REG_DMA0_CFG`, `REG_DMC0_CTL`, `REG_SCB0_ARBR0`, `REG_L2CTL0_CTL`, and `REG_SEC0_GCTL`.
- `BITP_*` macros expose field bit positions for shifting values into place.
- `BITM_*` macros expose typed masks using `_ADI_MSK(..., uint32_t)` in this chunk.
- `ENUM_*` macros expose pre-shifted symbolic values for fields that have named encodings.

Visible register-address families:

- `REG_DMA0_*` through `REG_DMA46_*`: each channel exposes descriptor pointers, start/current addresses, config, 1D/2D counts and modifiers, status, current counts, and bandwidth limit/monitor registers.
- `REG_ACM0_*`: ACM control, timing, status, event status/mask, missed-event status/mask, 16 event-control slots, 16 event-time slots, 16 event-order slots, and two timers.
- `REG_DMC0_*`: DRAM controller control/status, efficiency control, priority/mask, configuration, timing registers, mode/shadow registers, DLL control, pad control, and PHY controls.
- `REG_SCB0_*` through `REG_SCB11_*`: system crossbar arbitration read/write registers plus slave/master count registers. Wider SCBs expose multiple `ARBRn`/`ARBWn` slots; smaller SCBs expose only slot 0.
- `REG_L2CTL0_*`: L2 memory controller control, per-core/system access control, status, priority counters, refresh address, ECC error addresses, and error type/address registers.
- `REG_SEC0_*`: system event controller core interfaces, fault interface, global registers, and 140 source-control/source-status register pairs.

Visible common bitfield families:

- SPI tail: slave-select state/enable masks, received/transmitted word counts and reloads, interrupt masks/clear/set, status, interrupt latch, and latch clear fields.
- DMA: `DMA_CFG`, `DMA_DSCPTR_PRV`, `DMA_STAT`, `DMA_BWLCNT`, and `DMA_BWLCNT_CUR`.
- ACM: `ACM_CTL`, `ACM_TC0`, `ACM_TC1`, `ACM_STAT`, `ACM_EVSTAT`, `ACM_EVMSK`, `ACM_MEVSTAT`, `ACM_MEVMSK`, `ACM_EVCTL`, and `ACM_EVORD`.
- DMC: `DMC_CTL`, `DMC_STAT`, `DMC_EFFCTL`, `DMC_PRIO`, `DMC_PRIOMSK`, `DMC_CFG`, `DMC_TR0`, `DMC_TR1`, `DMC_TR2`, `DMC_MSK`, `DMC_MR`, `DMC_EMR1`, `DMC_EMR2`, `DMC_DLLCTL`, `DMC_PHY_CTL1`, `DMC_PHY_CTL3`, and `DMC_PADCTL`.
- SCB: arbitration slot/slave fields and master/slave interface count fields.
- L2CTL: ECC enable/map controls, per-bank write-disable access controls, ECC/error status, priority counters, refresh address, and error type fields.
- SEC: this chunk starts `SEC_CCTL` fields for lock, NMI enable, wait-for-idle, reset, and enable, but only reaches the first part of the mask/enum definitions.

## Control Flow

There is no C runtime control flow. The only ordering is the generated grouping of register blocks and their common field definitions.

The macros model hardware control flow that drivers will trigger through register writes:

- SPI interrupt handling uses `SPI_IMSK`, `SPI_IMSK_SET`, `SPI_IMSK_CLR`, `SPI_STAT`, `SPI_ILAT`, and `SPI_ILAT_CLR` to enable, observe, latch, and clear events such as transmit/receive finish, start, mode fault, collision, underrun, overrun, and watermark conditions.
- DMA control flow is encoded in `DMA_CFG` fields: enable/disable, read/write direction, descriptor flow mode, trigger wait, outgoing trigger generation, interrupt generation, descriptor fetch size, 1D/2D addressing, and synchronization. `DMA_STAT` reports run-state, FIFO fill, trigger wait, peripheral IRQ, completion IRQ, and error causes.
- ACM control flow schedules ADC-control events through timers, event-enable bits, event order registers, event-complete status, missed-event status, and interrupt masks.
- DMC fields represent DRAM initialization, refresh, power-down, self-refresh, deep-power-down, DLL calibration, timing, mode-register programming, and pad/PHY configuration.
- SCB macros configure/read crossbar arbitration slots and expose how many master/slave interfaces each crossbar instance has.
- L2CTL macros control ECC mapping/disable, bank write protection, refresh accounting, error status, and error address/type capture.
- SEC address macros represent interrupt/event routing through global control, fault management, core pending/active/mask/level/source registers, and per-source control/status pairs.

## State and Invariants

This chunk defines no software-owned state. The mutable state is BF609 hardware state behind the memory-mapped addresses and bitfields.

Important invariants:

- `BITM_*` masks must match their `BITP_*` positions; consumers combine masks and enum values directly when programming registers.
- The visible masks are typed through `_ADI_MSK(..., uint32_t)`, so the file-level definition of `_ADI_MSK` is part of the ABI contract.
- DMA channel address blocks expose a repeated per-channel layout. Each channel has the same logical register set even though the address ranges are not one single contiguous channel-numbered run.
- The DMA common field macros apply to all `REG_DMA<n>_CFG`, `REG_DMA<n>_STAT`, and bandwidth-count registers in this block.
- `DMA_DSCPTR_PRV_DESCPPREV` masks off low alignment bits, while `DMA_DSCPTR_PRV_PDPO` uses bit 0 for previous-descriptor pointer overrun.
- ACM event status and missed-event status comments identify write-one-to-clear fields; writing these masks changes sticky event state.
- DMC configuration/timing/mode fields are hardware bring-up state. The macros expose encodings but do not enforce valid DRAM timing combinations.
- SCB arbitration macros are generic; the valid number of arbitration slots varies by SCB instance and must be inferred from the available `REG_SCB<n>_ARBRm`/`ARBWm` macros or `SLAVES`/`MASTERS` registers.
- L2CTL bank fields consistently enumerate banks 0 through 7 for ECC mapping, ECC disable, write disable, and ECC error reporting.
- SEC source registers are emitted as `SCTL0` through `SCTL139` and `SSTAT0` through `SSTAT139`, with `SCTLn` at the even offset and `SSTATn` at the following offset in each 8-byte source slot.
- The chunk begins and ends inside larger logical sections, so it is not a self-contained definition of either SPI or SEC.

## Dependencies

This chunk depends on file-level definitions outside the requested range:

- `_ADI_MSK` must be defined earlier in `defBF609.h`.
- `uint32_t` must be available before these masks are expanded.
- Register consumers normally use these address macros with pointer casts from companion C-definition headers or with explicit volatile casts in low-level code.
- The hardware meaning of each register depends on BF609 silicon documentation; this header supplies names, addresses, positions, masks, and some named encodings, not access ordering rules or reset values.

Adjacent chunk dependencies are also visible:

- The `SPI_SLVSEL` bit positions and the first `SSEL7` mask/value definitions precede line 10834.
- Other SPI control, FIFO, clock, delay, and transfer-control fields precede this chunk.
- `SEC_CCTL` continues after line 13732, and the rest of SEC common bitfield definitions are outside this chunk.

## Risks

- This is generated hardware-interface material; hand edits can silently break board support code, boot code, drivers, or interrupt setup.
- Because macros are unscoped, name collisions and accidental use of a mask with the wrong register remain possible at compile time.
- SPI mask/set/clear/latch sections reuse some common `ENUM_SPI_*` names and comments refer readers back to `SPI_IMSK`; code must choose masks for the target register rather than assuming enum names are register-local.
- Write-one-to-clear status fields can lose diagnostic information if code writes a broad mask to ACM event or missed-event status registers.
- DMA configuration fields can start transfers, fetch descriptors, generate triggers, and enable interrupts; bad descriptor or size settings can corrupt memory or lock a channel in an error state.
- DMC and L2CTL fields affect external memory and L2 memory behavior. Incorrect timing, ECC, access-control, or initialization values can cause data corruption or boot failure.
- SEC register addresses cover global interrupt/event routing and fault handling. Incorrect writes can mask events, raise events, alter core routing, or disturb fault responses.
- The SEC source register count is large and easy to mishandle with off-by-one generation; this chunk visibly defines 140 source slots, not 128.
- The chunk boundary truncates `SEC_CCTL`; a merged report must not treat the visible `SEC_CCTL` definition as complete.

## Unresolved Cross-Chunk References

- The beginning of `SPI_SLVSEL` and the earlier SPI register field families are in the previous chunk.
- The rest of `SEC_CCTL` and subsequent SEC common register field definitions are in the next chunk.
- File-level prologue material, include guards, feature macros, integer includes, and `_ADI_MSK` are outside this chunk.
- Companion typed pointer macros, if needed by C code, are outside this file segment and likely live in `cdefBF609.h`.
- Reset values, volatile access widths, reserved-bit write rules, required sequencing, and interrupt/source-ID mappings are not fully derivable from this chunk alone.


### chunk_9816f8da4a04_0006 lines 13733-16642

# Chunk Research: chunk_9816f8da4a04_0006

Source: `sources/newlib-cygwin/libgloss/bfin/include/defBF609.h`
Line range: 13733-16642

## Scope

This chunk is a generated-style Blackfin BF609 hardware register header fragment. It contains C preprocessor definitions only: memory-mapped register addresses (`REG_*`), bit positions (`BITP_*`), bit masks (`BITM_*`), and enumerated field values (`ENUM_*`). There are no functions, structs, runtime branches, or storage definitions in this range.

The chunk begins in the middle of the System Event Controller `SEC_CCTL` field definitions, continues through SEC field definitions, then defines address and field macro surfaces for TRU, RCU, SPU, CGU, DPM, EFS, and USB0. It ends after the `USB_EP0_TYPE` field definitions, immediately before `USB_EP_TXTYPE`.

## APIs And Macro Surface

The exposed API is the macro namespace consumed by BF609 low-level firmware, board support, libgloss startup code, and any C code that performs memory-mapped register access against this header.

SEC macros cover the tail of `SEC_CCTL` and then complete control/status field definitions for:

- Core interrupt status and selection: `SEC_CSTAT`, `SEC_CPND`, `SEC_CACT`, `SEC_CPMSK`, `SEC_CGMSK`, `SEC_CPLVL`, and `SEC_CSID`.
- Fault handling: `SEC_FCTL`, `SEC_FSTAT`, `SEC_FSID`, and `SEC_FEND`.
- Global and source handling: `SEC_GCTL`, `SEC_GSTAT`, `SEC_RAISE`, `SEC_END`, `SEC_SCTL`, and `SEC_SSTAT`.

The TRU0 block defines `REG_TRU0_SSR0` through `REG_TRU0_SSR86`, plus `REG_TRU0_MTR`, `REG_TRU0_ERRADDR`, `REG_TRU0_STAT`, `REG_TRU0_REVID`, and `REG_TRU0_GCTL`. Generic TRU fields describe slave select locking and values, master trigger bytes, error address, address/lock-write status, revision fields, and global enable/reset/lock controls.

The RCU0 block defines reset-control addresses for control/status, core reset control/status, system-interface disable/status, software vector lock, boot code, and software vectors. Generic RCU fields cover system reset and reset-out control, reset-source status, core reset bits for core 0/1, system-interface disable/status, software vector lock, and boot code fields.

The SPU0 block defines `REG_SPU0_CTL`, `REG_SPU0_STAT`, and `REG_SPU0_WP0` through `REG_SPU0_WP85`. Generic SPU fields cover write-protect register lock, global lock disable/status, lock-write/address error status, and per-master write-protect enable bits for system masters and core masters.

The CGU0 block defines clock generator control, status, divisor, and clock-output-select addresses. Generic CGU fields expose PLL and clock configuration state: lock/wait-for-idle, multiplier/divide-frequency control, PLL lock/bypass/enable status, divisor write/configuration errors, buffer status bits, clock alignment, divisors for OUTCLK/DCLK/SCLK/SYSCLK/CCLK, and CLKOUT source selection.

The DPM0 block defines dynamic power-management addresses for control/status, core/system clock-buffer enable/disable/status, wake enable/polarity/status, hibernate disable, power-good counter, and save/restore register slots. Generic DPM fields cover hibernate/deep-sleep/PLL state transitions, current/previous mode status, clock-buffer gating, wake source configuration, hibernate disable bits, and power-good count.

The EFS0 block defines eFUSE control and data register addresses (`REG_EFS0_CTL`, `REG_EFS0_DAT0` through `REG_EFS0_DAT7`) and the generic `EFS_CTL_READ` bit.

The USB0 address block is large and includes:

- Core USB registers for function address, power, TX/RX interrupts and enables, common IRQ/IEN, frame, index, test mode, device control, FIFO sizing/addressing, endpoint/RAM/link info, soft reset, VBUS, battery charging, PHY, PLL/oscillator, LPM, chirp/timeouts, DMA, and request-packet counts.
- Indexed endpoint aliases near `0xFFCC1010` using `EPI_*` and `EP0I_*` names.
- FIFO aliases for byte, half-word, and word access across endpoints 0-11.
- Multipoint TX/RX function/hub/port registers for endpoints 0-11.
- Direct endpoint register families for TX/RX maximum packet size, host/peripheral TX/RX CSR, byte counts, types, intervals, and EP0 aliases.

Generic USB field macros in this chunk cover `USB_FADDR`, `USB_POWER`, TX/RX interrupt status and enables, common USB IRQ/IEN, frame/index/test mode, indexed endpoint max-packet/CSR/count/type/config-data registers, device control, FIFO size/address registers, endpoint/RAM/link info, soft reset, multipoint address/hub/port fields, direct endpoint TX/RX max-packet registers, EP0 and endpoint TX/RX CSRs in host and peripheral modes, RX byte counts, and EP0 speed type. The next register family, `USB_EP_TXTYPE`, starts after the chunk.

## Control Flow

There is no executable control flow in this chunk. The implied runtime control flow lives in external users that combine these macros with volatile loads/stores or register accessor helpers.

The field names show likely hardware sequences:

- SEC users enable or reset controller paths, set priority/group/core-target routing, raise or end IRQs by source ID, poll pending/active/source-valid status, and inspect fault/error causes.
- TRU users program slave-select routes, lock SSR/MTR/global control fields, trigger masters through packed `MTR0`-`MTR3` bytes, and inspect lock-write/address errors.
- RCU users assert/deassert system or reset-out signals, reset individual cores, inspect reset sources, disable system interfaces, lock software vectors, and read/write boot-code/vector state.
- SPU users configure write protection for many protected resources and check global lock, lock-write error, and address error state.
- CGU/DPM users sequence PLL/divisor changes, wait for idle/alignment/lock, gate clock buffers, enter low-power modes, configure wake sources and polarity, and restore saved state.
- USB users configure device/host mode, high-speed negotiation, soft connect, suspend/resume/reset, interrupt masks, endpoint FIFOs, host versus peripheral endpoint CSR behavior, DMA channels, multipoint hub/function routing, LPM, VBUS, battery charging, and PHY/PLL controls.

Ordering constraints, clear-on-write behavior, required delays, volatile access width, interrupt acknowledgement, and polling loops are not encoded in these macros and must come from BF609 hardware documentation or the code that includes this header.

## State

This chunk models hardware state as constants rather than variables. Important state classes include:

- Interrupt and event-controller state: highest pending/active IRQ source and priority, priority/group masks, priority levels, source ID, fault active/pending/end state, global/source errors, core target, edge/level selection, source/fault/interrupt enablement, and source channel ID.
- Trigger routing state: per-slave route selection, route locks, master trigger values, global enable/reset/lock state, revision, and error address/status.
- Reset/protection state: reset source/status bits, reset-out control, core reset state, system interface disable/status, software-vector locks, boot code, SPU global/write-protect locks, and protected master masks.
- Clock and power state: PLL and divider settings/status, clock buffer enable/disable/status/sticky bits, low-power mode commands and current/previous modes, wake source enables/polarity/status, hibernate exclusions, and power-good timing.
- Persistent/one-time data state: EFS data register address surface and the eFUSE read trigger bit.
- USB controller state: function address, power and bus mode, endpoint interrupt pending/enabled bits, common USB interrupt pending/enabled bits, frame/index/test mode, endpoint max-packet sizes, host/peripheral endpoint CSR status/control bits, FIFO sizing/addressing, device control/session/VBUS host-device role, endpoint memory capabilities, soft reset bits, multipoint hub/function/port addressing, DMA channel registers, LPM and PHY/battery/PLL controls.

The macros use typed `_ADI_MSK(..., uint8_t|uint16_t|uint32_t)` expressions, so consumers must preserve the intended register width when reading and writing hardware.

## Dependencies

This fragment depends on definitions outside the chunk:

- The surrounding include guard, standard integer typedefs, and `_ADI_MSK` macro definition elsewhere in `defBF609.h` or included support headers.
- The missing beginning of `SEC_CCTL`, which defines its register header and earlier `LOCK`/`NMIEN`/`WFI` position and mask macros.
- C preprocessor consumers that know the naming convention: `REG_` for absolute addresses, `BITP_` for shift positions, `BITM_` for masks, and `ENUM_` for named field values.
- Architecture-specific memory-mapped I/O helpers or direct volatile pointer casts that turn absolute addresses such as `0xFFCA5000` and `0xFFCC1000` into accesses of the correct width.
- BF609 hardware semantics for access type, reset values, write-one-to-clear behavior, lock behavior, reserved bits, and legal programming order.

## Risks

- These constants compile even if a register address, width, mask, or enum value is wrong; failures would appear as incorrect hardware programming rather than compiler errors.
- The chunk mixes 8-bit, 16-bit, and 32-bit USB registers. Using the wrong access width can read or modify adjacent registers because many USB addresses are byte- or half-word-spaced.
- Several USB register names are aliases for the same address, especially EP0, indexed endpoint, host/peripheral CSR, and FIFO byte/half-word/word variants. Naive duplicate-address handling could incorrectly treat these as conflicts instead of intentional access-mode aliases.
- Many control fields are lock-protected (`LOCK`, `WPLCK`, `GLCK`, SSR/MTR/global locks). Code that writes after locking may set lock-write error status or silently fail depending on hardware semantics.
- Status and command fields are adjacent in several units. For example reset, interrupt, fault, FIFO flush, data toggle, stall, and endpoint packet-ready bits may have side effects on write that are not visible from the macro definitions alone.
- Numbered register runs are easy to misuse: TRU SSR has 0-86 entries, SPU WP has 0-85 entries, USB endpoint families generally use endpoints 0-11, and DPM wake/hibernate fields use 0-7. Off-by-one code generation would still compile.
- Clock, reset, DPM, and USB PHY/PLL fields are sequencing-sensitive. Incorrect ordering can hang the bus, lose interrupt routing, or enter low-power/reset states unexpectedly.
- The chunk starts and ends at register-family boundaries that are not semantically complete, so a merged report must stitch adjacent chunks before making whole-file claims.

## Unresolved Cross-Chunk References

- Lines before 13733 contain the start of `SEC_CCTL`, including the section header and earlier position/mask/enum definitions for lock, NMI enable, and WFI.
- Earlier lines also contain the SEC0 register address block, including `REG_SEC0_*` addresses that pair with the generic SEC field macros in this chunk.
- Lines after 16642 contain `USB_EP_TXTYPE`, `USB_EP0_NAKLIMIT`, `USB_EP_RXTYPE`, and likely the remaining USB field definitions for interval, config, DMA, LPM, VBUS, battery charging, PHY, and PLL/oscillator registers whose addresses are introduced in this chunk.
- Runtime users of these macros are outside this source range. Access width, volatile semantics, interrupt acknowledgement rules, and hardware sequencing must be resolved from surrounding libgloss code, BF609 support code, and the BF609 hardware reference.


### chunk_3babe255c56b_0007 lines 16643-19426

# Chunk Research: chunk_3babe255c56b_0007

Source path: `sources/newlib-cygwin/libgloss/bfin/include/defBF609.h`
Line range: 16643-19426

## Scope

This chunk is the final slice of the generated ADSP-BF609 register definition header. It contains C preprocessor constants only: register addresses, bit positions, typed bit masks, enumerated field values, alias macros, numeric channel/interrupt/trigger IDs, hardware parameter constants, memory-map constants, and the closing include-guard `#endif`.

No functions, structs, executable statements, or runtime storage are defined here. The macro API is consumed by low-level Blackfin startup, board, driver, interrupt, DMA, and MMU/cache code that needs symbolic names for memory-mapped registers and packed hardware fields.

## APIs And Data Defined

The chunk starts in the USB register field area:

- `USB_EP_TXTYPE`, `USB_EP_RXTYPE`, and `USB_EP0_NAKLIMIT` define endpoint target, transfer speed, protocol, and endpoint-0 timeout fields.
- `USB_EP0_CFGDATA` exposes feature capability bits for aggregate/split packets, endian mode, high-bandwidth modes, dynamic FIFO sizing, soft connect, and UTMI width.
- `USB_DMA_IRQ` and `USB_DMA_CTL` define eight USB DMA pending bits plus DMA burst mode, error, endpoint assignment, interrupt enable, mode, direction, and enable fields.
- `USB_CT_*`, `USB_LPM_*`, `USB_VBUS_CTL`, `USB_BAT_CHG`, `USB_PHY_CTL`, and `USB_PLL_OSC` cover USB chirp/timeout constants, Link Power Management state/control/interrupts, VBUS drive, battery-charger detection, PHY power/hibernate, and PLL oscillator fields.

The core memory-management and debug MMR sections define both addresses and field layouts:

- Data Memory Unit macros for `SRAM_BASE_ADDRESS`, `DMEM_CONTROL`, `DCPLB_STATUS`, `DCPLB_FAULT_ADDR`, `DCPLB_ADDR0..15`, `DCPLB_DATA0..15`, `DTEST_COMMAND`, `DTEST_DATA0..1`, and L1 data-bank parity-location registers. Associated fields describe SRAM base matching, L1 data cache configuration, DCPLB enable/status/fault data, CPLB page size/cacheability/access/lock/valid flags, test-command selection, and parity error location.
- Instruction Memory Unit macros for `IMEM_CONTROL`, `ICPLB_STATUS`, `ICPLB_FAULT_ADDR`, `ICPLB_ADDR0..15`, `ICPLB_DATA0..15`, `ITEST_COMMAND`, `ITEST_DATA0..1`, and L1 instruction-bank parity-location registers. Associated fields mirror the instruction-side CPLB, cache, test, and parity controls.
- Core Event Controller macros for `EVT0..15`, `IMASK`, `IPEND`, `ILAT`, `IPRIO`, and `CEC_SID`, with bitfields for event vectors, interrupt masks/pending/latches, priority, and system interrupt ID.
- Core timer macros for `TCNTL`, `TPERIOD`, `TSCALE`, and `TCOUNT`, with timer enable, auto-reload, wakeup, and interrupt related fields.
- Core debug and observation macros for `DSPID`, `TBUFCTL`, `TBUFSTAT`, `TBUF`, watchpoint instruction/data address registers and counters, `WPSTAT`, `PFCTL`, and `PFCNTR0..1`.

The DMA alias section maps peripheral-facing names to generic DMA register banks. Each alias family exposes the standard descriptor, address, config, X/Y count/modifier, current/prior descriptor, status, and bandwidth limit/monitor registers:

- SPORT channels map to `REG_DMA0..5`.
- SPI TX/RX channels map to `REG_DMA6..9`.
- RSI and SDU map to `REG_DMA10..11`.
- LP0..3 map to `REG_DMA13..16`, with DMA channel 12 reserved.
- UART TX/RX channels map to `REG_DMA17..20`.
- MDMA source/destination streams map to `REG_DMA21..28`.
- EPPI channels map to `REG_DMA29..34`.
- PIXC channels map to `REG_DMA35..37`.
- PVP camera/memory pipe channels map to `REG_DMA38..46`.

The final numeric ID tables define:

- DMA error channel IDs `CHID_*` for channel numbers 0-46, preserving reserved slot 12.
- System interrupt IDs `INTR_*` for 0-139, including core faults, timers, PINT, CNT, PWM, TWI, software interrupts, ACM, CAN, SPORT, SPI, RSI, SDU, EMAC, LP, UART, MDMA/CRC, EPPI, PIXC, PVP, USB, TRU, DMAC, CGU, DPM, and SWU sources.
- `PARAM_*` hardware facts for module instance sizes and capabilities: system/core counts, RSI, link ports, timers, GPIO widths, SMC, EPPI data widths, PWM features, video subsystem presence, SDU identity, EMAC queue counts, SPI capabilities, ACM, DDR, SCB, SEC, TRU, RCU, SPU, CGU defaults, DPM, USB, and L1DM base metadata.
- Trigger Routing Unit master IDs `TRGM_*` and slave IDs `TRGS_*`, including timers, PINT blocks, CNT/PWM/ACM, DMA-capable peripherals, MDMA, EPPI/PIXC/PVP, USB data, SEC fault, software triggers, SWU events, TRU IRQs, NMI/wakeup inputs, and reserved numeric holes.
- Memory map macros for internal/external address ranges, DDR, async memory banks, L2 ROM/SRAM, per-core L1 data/instruction/scratchpad ranges, system MMR range, and core MMR ranges.

## Control Flow

There is no direct control flow in this chunk. All behavior is indirect through macro expansion in consumers.

Typical consuming flows are:

1. Code includes `defBF609.h`.
2. Register-address macros are used as MMIO addresses or as assembler constants.
3. `BITP_*`, `BITM_*`, and `ENUM_*` macros are used to pack, test, clear, or decode hardware register fields.
4. `CHID_*`, `INTR_*`, `TRGM_*`, and `TRGS_*` numeric IDs are passed to DMA error handling, SEC interrupt configuration, and TRU routing code.
5. `MEM_*` and `PARAM_*` constants guide memory setup, cache/CPLB tables, linker/startup assumptions, and device-capability conditionals.

The USB and CPLB/cache macros are especially control-sensitive: a consumer can enable DMA, enable or disable caches/CPLBs, route interrupts/triggers, or transition USB PHY/LPM state by writing values composed from these constants.

## State And Data Effects

The header itself has no mutable state. The constants describe mutable hardware state:

- USB endpoint, DMA, PHY, LPM, VBUS, charger-detect, and PLL registers.
- Core data and instruction memory controls, CPLB descriptors, fault-status registers, cache/test arrays, and parity reporting.
- Core interrupt/event controller state, core timer state, trace buffer state, watchpoint configuration/status, and performance monitor counters.
- Peripheral DMA channels and their descriptors/current transfer state through alias macros.
- Interrupt controller, DMA controller, and TRU routing numeric identities.
- Physical memory regions and per-core local memory layout.

Because these macros name privileged hardware resources, an incorrect use in consumers can alter processor execution, memory protection, cacheability, interrupt routing, DMA ownership, or device power/link state.

## Dependencies

- All bit-mask macros depend on `_ADI_MSK(mask, type)`, defined near the start of this same file. In C mode it casts masks to `uint8_t`, `uint16_t`, or `uint32_t`; in assembler mode it leaves literal masks uncast.
- The typed masks depend on fixed-width integer typedefs being visible to C consumers before or through the toolchain context that includes this generated header.
- The address macros assume ADSP-BF609 MMR and memory layout. Core MMR addresses in this chunk use the `0xFFE...` range, while the final memory map describes system MMRs at `0xFFC00000..0xFFDFFFFF` and core MMRs at `0xFFE00000..0xFFFFFFFF`.
- DMA aliases depend on generic `REG_DMA0_*` through `REG_DMA46_*` macros defined earlier in `defBF609.h`. This chunk does not define those target `REG_DMA*` addresses.
- Interrupt, trigger, and parameter IDs depend on matching hardware-controller register definitions and drivers elsewhere in the file/tree. The numeric values are part of the hardware ABI and must align with SEC/TRU/DMAC programming models.
- The file-level include guard `_DEF_BF609_H` is opened before this range and closed by the final line in this chunk.

## Risks And Invariants

- Numeric fidelity is the central invariant. A wrong bit position, mask, address, channel ID, interrupt ID, trigger ID, or memory boundary can silently program the wrong hardware resource.
- Macro names are an API. Existing C and assembly code may include these generated names directly, so renaming a macro can break builds even if the value is unchanged.
- Many macros are repeated by numbered instance: `DCPLB_ADDR0..15`, `ICPLB_DATA0..15`, `EVT0..15`, `WPIA0..5`, DMA aliases, `CHID_*`, `INTR_*`, and `TRG*_*`. Instance ordering must stay aligned with the hardware channel/vector table.
- Reserved slots are meaningful. DMA channel 12, interrupt IDs 65-67/69/71/130/132, and trigger IDs such as 0/32/70/79 preserve numeric alignment; consumers must not compact these tables.
- Some aliases intentionally preserve older names, such as `DCPLB_FAULT_STATUS` for `DCPLB_STATUS` and `CODE_FAULT_STATUS`/`CODE_FAULT_ADDR` for instruction CPLB fault registers. Removing them risks breaking legacy code.
- Core 0 and core 1 MMR ranges both appear as `0xFFE00000..0xFFFFFFFF` in the memory-map macros, reflecting per-core local address views rather than globally distinct physical ranges. Consumers must interpret those constants in core-local context.
- The chunk is generated vendor data. Manual edits risk divergence from Analog Devices hardware definitions and from other generated BF609 headers.

## Unresolved Cross-Chunk References

- The line range starts at the `USB_EP_TXTYPE` comment/body, but the preceding comment opener and earlier USB register definitions are outside this chunk.
- Earlier chunks define `_ADI_MSK`, module presence macros such as `__ADI_HAS_USB__`, the many `REG_*` MMR address macros referenced by the DMA aliases, and most peripheral-specific bitfield definitions.
- The DMA alias table refers to `REG_DMA0_*` through `REG_DMA46_*`, all defined before this range.
- The USB bitfields in this chunk refer to USB register address macros and earlier USB endpoint/control fields defined before line 16643.
- The final `#endif` closes an include guard opened near the top of the file; this chunk alone cannot show the full guard structure.
- Runtime users of the constants are outside this header. This chunk identifies the exposed hardware contract but not which board/startup/driver paths actually write each register.

