# Research: sources/newlib-cygwin/libgloss/bfin/include/defBF606.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_e0a2f0c8b739_0001: lines 1-2634
- chunk_ac9c5b6dd3c1_0002: lines 2635-5345
- chunk_58f896e42e90_0003: lines 5346-8120
- chunk_b7c60f91d2dc_0004: lines 8121-10946
- chunk_b4941ac26bdc_0005: lines 10947-13775
- chunk_f8eb6a59c377_0006: lines 13776-16795
- chunk_76e9bdcd20a1_0007: lines 16796-17724

## Synthesized Findings

### chunk_e0a2f0c8b739_0001 lines 1-2634

# Chunk Research: chunk_e0a2f0c8b739_0001

Source: `sources/newlib-cygwin/libgloss/bfin/include/defBF606.h`  
Line range: 1-2634

## Scope

This chunk is the opening portion of the generated Analog Devices ADSP-BF606 register definition header. It establishes the include guard, generated-header marker, `_ADI_MSK` typed-mask helper, module-presence feature macros, core register bit masks, and the first peripheral register-map sections: CNT0, RSI0, CAN0, LP0-LP3, and the beginning of TIMER0.

The range is entirely preprocessor declarations. It contributes 486 `REG_*` memory-mapped register address macros, 768 `BITP_*` bit-position macros, 767 `BITM_*` mask macros, and 83 `ENUM_*` symbolic field-value macros visible in lines 1-2634.

## APIs And Entry Points

- Public include API: `defBF606.h`, protected by `_DEF_BF606_H`, with `__ADI_GENERATED_DEF_HEADERS__` defaulting to `1`.
- Mask construction API: `_ADI_MSK(mask, type)` returns the raw literal for assembly builds (`_LANGUAGE_ASM` or `__ASSEMBLER__`) and a typed cast for C/C++ builds.
- Capability macros advertise all BF606 MMR modules with `__ADI_HAS_*` flags, including system/core modules and peripherals such as CNT, RSI, CAN, LP, TIMER, CRC, TWI, UART, PORT, DMA, USB, SEC, TRU, RCU, CGU, and debug/watchpoint/profile facilities.
- Core register field API covers `ASTAT`, `LT`, `SEQSTAT`, and `SYSCFG`, including `SEQSTAT` exception-cause enumerators such as `ENUM_SEQSTAT_EXINST`, `ENUM_SEQSTAT_SSTEP`, `ENUM_SEQSTAT_UNDEFINST`, CPLB miss/multiple-hit causes, watchpoint match, and protection violations.
- CNT0 address macros define the counter's configuration, interrupt mask/status, command, debounce, current count, max, and min registers. Generic `CNT_*` field macros describe operating mode, pin polarity, debounce enable, interrupt masks/status, write-one command bits, and debounce prescale.
- RSI0 address macros define control, argument/command/response, data transfer, FIFO, CE-ATA, boot, exception/status/mask/configuration, read-wait, and peripheral ID registers. Generic `RSI_*` masks cover bus/card type, command/response behavior, data path, transfer status and clear bits, interrupt masks, FIFO count, boot timing, block size, card/boot/SDIO status, exception masks, configuration, read wait, and PID fields.
- CAN0 address macros define mailbox control/status banks, clock/timing/debug/status/error/global interrupt/control registers, acceptance masks, and all 32 mailboxes with data, length/timestamp, and ID words. Generic `CAN_*` masks cover mailbox groups 1 and 2, timing/debug/status/error/global interrupt/control fields, universal counter configuration, acceptance mask fields, and per-mailbox data/length/ID layouts.
- LP0-LP3 address macros define four link ports with control, status, divider, TX/RX, and shadow buffers. Generic `LP_*` masks cover enable, transfer direction, interrupt masks, FIFO/bus/error/request status, and divider value.
- TIMER0 address macros define the timer block revision, run/set/clear, stop config/set/clear, interrupt masks/latches, trigger masks/enables, error type, broadcast timing, and timer 0-7 configuration/count/period/width/delay registers. This chunk only reaches the generic `TIMER_REVID`, `TIMER_RUN`, `TIMER_RUN_SET`, and first `BITP_TIMER_RUN_CLR_TMR00` declaration.

## Control Flow

There is no executable control flow in this chunk. The only conditional behavior is preprocessor-level:

1. The include guard prevents multiple inclusion.
2. MISRA diagnostic pragmas are conditionally pushed/suppressed around `_ADI_MSK`.
3. `_ADI_MSK` changes expansion depending on whether the consumer is assembler or C/C++.
4. `__ADI_GENERATED_DEF_HEADERS__` is defined only if an earlier header has not already done so.

The operational flow represented by these declarations is hardware register sequencing performed by consumers. Typical sequences implied by the groups include enabling/configuring CNT0 before polling or masking `CNT_STAT`, programming RSI0 command/data registers before observing `RSI_XFRSTAT` and clearing via `RSI_XFRSTAT_CLR`, configuring CAN0 mailboxes before setting transmission requests and checking acknowledgements, enabling LP direction/interrupt bits before reading status, and using timer run/set/clear aliases around configured timer channels.

## State And Data Flow

- This header stores no runtime state. It names fixed BF606 hardware state through absolute MMR addresses, field bit positions, masks, and symbolic field values.
- Address data flow is from `REG_*` constants in this file into C pointer wrappers in `cdefBF606.h` or into direct assembly/C code that dereferences the MMR addresses.
- Bitfield data flow is from `BITP_*` shift positions and `BITM_*` masks into register read/modify/write operations performed elsewhere. `ENUM_*` macros provide predefined legal field values for multi-bit fields.
- Register widths are encoded through `_ADI_MSK(..., uint16_t)` and `_ADI_MSK(..., uint32_t)`. In C, these casts steer constant type and compiler diagnostics; in assembly, the literal remains uncast.
- CNT state represented here includes counter mode, boundary behavior, zero-marker handling, debounce, current/min/max count values, interrupt mask/status bits, and write-one load/capture/zero commands.
- RSI state represented here includes command path, response path, data FIFO and transfer progress/error bits, interrupt masks, boot timing, CE-ATA/SDIO/card status, sleep/wakeup status, configuration/reset/clock control, and peripheral IDs.
- CAN state represented here includes 32 mailbox enables/directions/requests/acknowledgements/pending/lost/interrupt masks, acceptance masks, payload and ID layout, bit timing, debug modes, error counters/status, global interrupt status/mask/flag bits, controller mode requests, and universal counter configuration.
- LP state represented here includes per-port enable/direction, interrupt mask bits, request flags, FIFO status, bus busy/idle status, buffer packing status, and clock divider.
- TIMER state represented here includes the TIMER0 block register map and early generic bitfields for revision and per-channel run/set/clear aliases.

## Dependencies

- C/C++ consumers need `<stdint.h>` or equivalent typedefs for `uint16_t` and `uint32_t` before these typed masks are expanded. The companion `cdefBF606.h` includes `<stdint.h>` before including this header.
- `cdefBF606.h` depends directly on these `REG_*` constants to define typed `volatile` pointer macros such as `pREG_CNT0_CFG`, `pREG_RSI0_CTL`, and `pREG_CAN0_MC1`.
- `sys/_adi_platform.h` selects this header for non-assembler builds when `__ADSPBF606__` is defined, and selects `cdefBF606.h` for C register-pointer access.
- Runtime correctness depends on BF606 hardware documentation, register widths, reset values, write-one semantics, and side effects that are not encoded in this file.
- This file is auto-generated from Analog Devices BF60X CCES 1.0.1 register metadata; local manual edits would be overwritten by regeneration.

## Risks And Edge Cases

- The header exposes raw physical MMR addresses. Using these macros on the wrong processor variant, in host tools, or without proper memory mapping can cause invalid memory access or meaningless reads/writes.
- Width mismatches are easy in direct users: many CNT/CAN/RSI/TIMER fields are 16-bit while other registers are 32-bit. The `cdefBF606.h` pointer wrappers preserve intended access width, but direct casts using only `REG_*` can still be wrong.
- Some names encode write-one command or clear semantics (`CNT_CMD_*`, `RSI_XFRSTAT_CLR`, timer set/clear aliases). Treating these as ordinary read/modify/write fields may trigger unintended hardware actions.
- Several mask groups have sparse or reserved bit positions. Consumers must preserve reserved bits when performing read/modify/write sequences.
- `ENUM_*` names are convenience values, not type-safe enums; combining values from the wrong register field is not prevented by the preprocessor.
- The file depends on `_ADI_MSK` casts for C but intentionally omits casts for assembly. Any code that redefines assembler-language macros inconsistently may break assembly inclusion.
- CAN0 mailbox address definitions are large, repetitive, and hand-use prone. Off-by-one mailbox selection can target a valid but wrong mailbox because addresses are densely patterned.
- The chunk is cut mid-register-section: `TIMER_RUN_CLR` is only introduced at line 2632 and contains only `BITP_TIMER_RUN_CLR_TMR00` in this range.

## Unresolved Cross-Chunk References

- The remainder of `TIMER_RUN_CLR` begins immediately after this chunk at line 2635, followed by the rest of the TIMER0 generic bitfield definitions.
- Later chunks of `defBF606.h` contain register definitions for modules advertised by `__ADI_HAS_*` here but not defined in this range, including CRC, TWI, UART, PORT/PADS/PINT, SMC, watchdog, EPPI, PWM, video, SWU/SDU, EMAC, SPORT, SPI, DMA, memory controllers, security/event/control/debug blocks, and later core/debug sections.
- The closing `#endif` for `_DEF_BF606_H` is outside this chunk, so include-guard completion is cross-chunk.
- The typed volatile pointer API in `cdefBF606.h` is a separate source file and must be consulted for actual C lvalue widths and pointer names.


### chunk_ac9c5b6dd3c1_0002 lines 2635-5345

# Chunk Research: chunk_ac9c5b6dd3c1_0002

Source path: `sources/newlib-cygwin/libgloss/bfin/include/defBF606.h`
Line range: 2635-5345

## Scope

This chunk is part of an auto-generated Analog Devices ADSP-BF606 register definition header. It contains C preprocessor constants only: memory-mapped register addresses, bit positions, bit masks, and enumerated field values. It does not define functions, structs, inline routines, or executable control flow.

The chunk starts in the middle of the `TIMER_RUN_CLR` bitfield block and ends in the middle of the `PINT_PINSTATE` bitfield block. The complete header context, include guard, `_ADI_MSK` helper, and module availability macros are outside this line range.

## APIs and Exports

The public API surface in this chunk is a set of `#define` names intended for low-level firmware, board support code, startup code, and device drivers targeting ADSP-BF606 memory-mapped peripherals.

Macro families visible in this chunk:

- `REG_*`: absolute memory-mapped register addresses.
- `BITP_*`: bit position constants for fields within registers.
- `BITM_*`: typed bit masks constructed through `_ADI_MSK(mask, type)`.
- `ENUM_*`: named legal values for multi-value or boolean bitfields.

Peripheral address exports covered here include:

- `REG_CRC0_*` and `REG_CRC1_*` for CRC units at `0xFFC01C00` and `0xFFC01D00`.
- `REG_TWI0_*` and `REG_TWI1_*` for two-wire interfaces at `0xFFC01E00` and `0xFFC01F00`.
- `REG_UART0_*` and `REG_UART1_*` for UARTs at `0xFFC02000` and `0xFFC02400`.
- `REG_PORTA_*` through `REG_PORTG_*` for GPIO/port controllers from `0xFFC03000` through `0xFFC0337C`.
- `REG_PADS0_*` for pads controller registers near `0xFFC03404`.
- `REG_PINT0_*` through `REG_PINT5_*` for pin interrupt controllers from `0xFFC04000` through `0xFFC04524`.

Register field exports covered here include:

- Timer control/status aliases: run clear, stop configuration, interrupt masks/latches, trigger masks/enables, error type, and `TIMER_TMR_CFG` mode/control fields.
- CRC fields: control, interrupt enable/set/clear, status, and revision ID fields.
- TWI fields: clock divider, global control, slave control/status/address, master control/status/address, interrupt status/mask, FIFO control/status, and 8-bit TX/RX data masks.
- UART fields: revision ID, control, status, scratch, clock rate, interrupt masks/set/clear, receive/transmit buffers, transmit address/insert pulse, shift registers, and TX/RX counters.
- GPIO port fields: function enable, data, direction, input enable, mux, toggle, polarity, lock, and revision ID.
- Pads fields: EMAC/PTP clock selection, TWI voltage selection, and port hysteresis.
- Pin interrupt fields: mask set/clear, request, assignment, edge set/clear, invert set/clear, and the beginning of pin state.

## Control Flow

There is no runtime control flow. The only "flow" is compile-time macro substitution:

1. Client code includes `defBF606.h`.
2. The preprocessor exposes register address constants and bitfield helpers.
3. C or assembly code combines `REG_*` addresses with `BITM_*` and `ENUM_*` values to read, write, set, clear, or poll hardware registers.

The generated layout is organized by hardware module. For repeated peripherals, the file first defines concrete instances, such as `CRC0`/`CRC1`, `TWI0`/`TWI1`, `UART0`/`UART1`, `PORTA` through `PORTG`, and `PINT0` through `PINT5`; then it defines shared register bit layouts using module-generic prefixes like `CRC_*`, `TWI_*`, `UART_*`, `PORT_*`, and `PINT_*`.

## State and Side Effects

This chunk does not allocate or mutate software state. Its constants describe hardware state and hardware side effects when used by clients:

- Timer aliases such as `TIMER_RUN_CLR`, `TIMER_STOP_CFG_SET`, and `TIMER_STOP_CFG_CLR` imply write-to-set/write-to-clear register behavior for timer run/stop control bits.
- Interrupt mask, latch, request, status, and clear registers expose hardware state that may change asynchronously due to device activity.
- TWI, UART, CRC, GPIO, pads, and PINT registers represent memory-mapped hardware state. Reads may observe changing peripheral state; writes may start transfers, acknowledge/clear interrupts, toggle GPIOs, change muxing, or alter interrupt detection polarity.
- Some registers expose set/clear aliases rather than ordinary read-modify-write fields. Driver code must use the intended alias register to avoid modifying unrelated bits.

## Dependencies

The visible macros depend on definitions and conventions outside this chunk:

- `_ADI_MSK(mask, type)` is defined earlier in the file. In C it casts masks to `uint16_t` or `uint32_t`; in assembly it leaves masks uncast.
- The `uint16_t` and `uint32_t` type names must be available to C consumers before or through the broader include chain.
- The include guard, MISRA diagnostic pragmas, and generated-header module markers are outside this chunk.
- Correct use depends on the ADSP-BF606 hardware memory map. These constants are not portable across Blackfin variants unless their generated headers define identical names and values.
- Higher-level register-access macros, volatile pointer helpers, or MMIO read/write routines are not defined in this chunk.

## Module Notes

Timer material in this chunk completes part of the timer register field catalog. It includes bit positions and masks for timer run clear and stop-mode aliases, data/status interrupt masking and latching, trigger input/output fields, per-timer error type fields, and `TIMER_TMR_CFG` fields for emulation behavior, broadcast period/width/delay, output disable, input source, clock source, polarity, slave trigger behavior, interrupt mode, and timer mode.

CRC material defines two instance address blocks and shared bit layouts. The control register covers compare/polynomial/result mirroring, FIFO data select, byte/word/bit transformations, stall behavior, auto-clear behavior, operation mode, and block enable. Interrupt and status fields cover data-count expiration and compare errors, with additional status bits for FIFO, lookup completion, intermediate result ready, output buffer ready, and input buffer ready.

TWI material defines two address blocks and shared bit layouts for master and slave operation. The fields cover SCL clock high/low periods, SCCB compatibility, module enable, prescale, slave general-call matching, ACK/NAK generation, slave transmit data validity, master start/stop/restart, fast mode, master data-count semantics, lost arbitration, bus busy, FIFO status, and interrupt masks.

UART material defines two address blocks and shared bit layouts for enable/mode control, parity, stop bits, word length, loopback, IrDA, DMA error mode, TX/RX state, break/framing/parity/overrun errors, FIFO fill status, interrupt masks, and byte-sized data access fields.

PORT material defines repeated bit masks for 16 GPIO pins per port register, plus two-bit mux selectors per pin in `PORT_MUX`. Register groups are repeated for `PORTA` through `PORTG` with the same layout and different base addresses.

PADS material exposes small board-level electrical configuration fields for EMAC/PTP clock source selection, TWI voltage selection, and hysteresis enables for ports A through G.

PINT material defines six pin interrupt controller address blocks and shared fields for 32 pin-interrupt queue bits. It includes mask set/clear, request, assignment group selectors, edge set/clear, invert set/clear, and the first part of pin-state bit masks.

## Risks

- Because this file is generated, manual edits to constants are high risk. A changed numeric value can silently misconfigure hardware.
- Macro names are the ABI for low-level board code. Renaming or removing them can break firmware even if no C symbol table changes.
- `_ADI_MSK` casts masks to fixed-width integer types in C. Combining `uint16_t` and `uint32_t` masks without care can produce truncation or promotion surprises in client expressions.
- Many registers represent asynchronous hardware state. Generated masks do not encode read-only, write-only, write-one-to-clear, or write-one-to-set semantics beyond comments and naming.
- `PORT_MUX` uses two-bit fields per pin while most other port registers use one bit per pin. Treating all port masks as single-bit fields would be incorrect.
- The repeated PINT and PORT bit definitions are mechanically similar. Copy/paste use in drivers can accidentally apply the right bit mask to the wrong peripheral instance address.
- The line range cuts through two bitfield blocks. A merged report must avoid treating this chunk alone as a complete definition of `TIMER_RUN_CLR` or `PINT_PINSTATE`.

## Unresolved Cross-Chunk References

- Lines before 2635 contain the start of the timer module, including the `TIMER_RUN_CLR` block header and `BITP_TIMER_RUN_CLR_TMR00`. This chunk starts at `BITP_TIMER_RUN_CLR_TMR01`.
- Earlier chunks contain the header prologue, `_ADI_MSK` definition, include guard, module presence macros, and register sections before this timer slice.
- Lines after 5345 continue the `PINT_PINSTATE` masks for lower-numbered pin interrupts and likely continue with additional PINT fields such as latch handling and later peripheral modules.
- The final per-file report needs to reconcile this chunk with neighboring chunks to describe the complete `defBF606.h` register map and confirm whether any module sections or closing preprocessor conditionals appear later in the file.


### chunk_58f896e42e90_0003 lines 5346-8120

# Chunk Research: chunk_58f896e42e90_0003

Source path: `sources/newlib-cygwin/libgloss/bfin/include/defBF606.h`
Line range: 5346-8120

## Scope

This chunk is a middle slice of the auto-generated Analog Devices ADSP-BF606 register-definition header. It contains C preprocessor definitions only: no functions, structs, typedefs, executable statements, or include-guard boundaries are present in this range.

The slice starts inside the pin-interrupt state/latch definitions and then covers several complete memory-mapped peripheral register blocks: SMC, watchdog, EPPI, PWM, video routing, SWU, SDU, and the beginning of EMAC field definitions. It exports raw register address constants (`REG_*`), bit-position constants (`BITP_*`), bit-mask constants (`BITM_*`), and symbolic enumerated values (`ENUM_*`) for code that configures BF606 hardware registers.

## APIs And Data Defined

- Pin interrupt tail: the chunk starts with remaining `BITM_PINT_PINSTATE_PIQ13` through `PIQ0` masks, then defines the full `PINT_LATCH` bit positions and masks for interrupt latch bits `PIQ31` through `PIQ0`.
- Static Memory Controller: `REG_SMC0_*` addresses cover grant control/status and bank 0-3 control/timing/extended-timing registers. Shared `SMC_*` field macros define bus grant disable/status bits and repeated bank control fields such as burst type, burst clock divisor, flash page size, ARDY control, select control, access mode, enable, read/write setup/access/hold timing, page wait states, idle time, transition time, and pre-access/pre-setup timing.
- Watchdog: `REG_WDOG0_*` and `REG_WDOG1_*` expose control, count, and status registers. Shared `WDOG_CTL` macros expose rollover/expired state and enable-field masks.
- EPPI: `REG_EPPI0_*`, `REG_EPPI1_*`, and `REG_EPPI2_*` define status, horizontal/vertical counters and delays, frame/line dimensions, clock divider, control, frame-sync width/period/delay, interrupt mask, clipping, and secondary control registers. Shared EPPI field macros define status/error bits, count value fields, rich `EPPI_CTL` mode bits and enums, vertical blanking/active field layouts, interrupt masks, clipping thresholds, and `EPPI_CTL2` finish behavior.
- PWM: `REG_PWM0_*` and `REG_PWM1_*` define control/config/status/interrupt/chop/dead-time/sync/timer/delay/channel-control/duty registers for two PWM modules. Shared field macros cover module enable, sync source, external sync, delay counters, software trip, emulation behavior, per-channel chopping/polarity/reference/mode, trip configuration, status, interrupt masks/latches, timers, delays, dead time, sync width, and A/B/C/D high/low duty/control fields.
- Video subsystem: `REG_VID0_CONN` and `VID_CONN` fields define PPI broadcast and PPI transmit connectivity selectors for routing EPPI/PPI streams.
- System Watchpoint Unit: `REG_SWU0_*` through `REG_SWU6_*` define seven SWU instances, each with global control/status and four group slots of control, lower/upper address, ID, count, target, history, and current registers. Shared `SWU_*` field macros define global enable/reset, address error, bandwidth over/under status, group interrupt/match bits, watchpoint control enables, ID masks, counts, bandwidth targets, history, and current bandwidth/count values.
- System Debug Unit: `REG_SDU0_*` defines ID, control, status, memory access, DMA data, message, message set/clear, and group halt registers. Shared SDU field macros expose revision/product/manufacturer IDs, emulator halt, emulation/DMA/core-scan/system-reset controls, reset/halt/error/security/deep-sleep/readiness status, memory access size/autoincrement/read-write control, boot-message flags, resource-init flags, and group halt selectors.
- Ethernet MAC: `REG_EMAC0_*` and `REG_EMAC1_*` define duplicated MAC, MMC counter, IPC checksum, timestamp, and DMA register address blocks. Shared EMAC field macros start at `EMAC_MACCFG` and run through the first `EMAC_MMC_TXIMSK` positions in this chunk, covering MAC configuration, frame filtering, SMI/MDIO addressing and data, flow control, VLAN tag, debug state, interrupt status/mask, MAC address high field, MMC control, RX/TX MMC interrupt fields, and RX MMC interrupt mask fields.

## Control Flow

There is no runtime control flow. The chunk supplies compile-time constants used by board support code, drivers, startup code, diagnostics, and low-level firmware to build or decode memory-mapped register values.

Typical consuming flow is:

1. Code includes `defBF606.h` directly, or includes `cdefBF606.h`/platform selection headers that pull it in.
2. The consumer writes to a `REG_*` address or a typed register accessor derived from the same address map.
3. The consumer combines `BITM_*` masks, `BITP_*` shifts, and `ENUM_*` values to set, clear, poll, or decode a hardware field.

The semantic control encoded by this range is hardware control, not C branching: for example enabling SMC banks, arming watchdogs, choosing EPPI transfer modes and DMA-channel modes, enabling PWM trips and outputs, connecting video PPIs, programming watchpoints/debug events, and configuring EMAC receive/transmit/filter/counter/interrupt behavior.

## State And Data Effects

The header has no local mutable state and performs no reads or writes by itself. Its constants describe mutable BF606 hardware state:

- SMC registers affect external/static memory access timing and bus grant behavior.
- Watchdog registers affect timer enable, expiration, and reset/rollover handling.
- EPPI registers affect video/parallel-port transfer dimensions, timing, sync generation, data packing, FIFO/error interrupting, clipping, and DMA interaction.
- PWM registers affect generated waveforms, channel duty/delay, trip/fault behavior, dead time, interrupt latches, and output enable/polarity.
- VID routing fields affect how PPI transmit paths are connected or broadcast.
- SWU registers affect hardware watchpoint matching, bandwidth monitoring, debug/trace/interrupt generation, and per-group count/target/history state.
- SDU registers affect system debug, reset/halt signaling, debug memory access, DMA debug paths, and boot/status message communication.
- EMAC registers affect MAC mode, frame filtering, PHY-management transactions, flow control, counters, checksum/statistics interrupts, timestamping, and DMA descriptor operation.

Incorrect constants in this chunk generally fail by misprogramming hardware rather than corrupting ordinary process memory. Because the values are used in low-level register writes, a single wrong mask can enable the wrong device behavior or hide a hardware fault.

## Dependencies

- The macro `_ADI_MSK(mask, type)` is defined earlier in this same header. It casts masks to `uint32_t` for C consumers and leaves them uncast for assembler consumers.
- The `uint32_t` type is required for C expansion of `BITM_*` and `ENUM_*` definitions. `cdefBF606.h` includes `<stdint.h>` before including this file; direct C users of `defBF606.h` must also have `uint32_t` available.
- Platform include selection is outside this chunk. `sys/_adi_platform.h` includes `defBF606.h` or `cdefBF606.h` for BF606 targets.
- The `REG_*` constants are raw physical memory-mapped register addresses. Correct use depends on Blackfin/BF60x MMIO access conventions, volatile accesses, privilege/device availability, and any companion `cdefBF606.h` typed register definitions.
- The chunk is generated from Analog Devices hardware metadata. Its macro names and numeric values are an ABI-like API for existing low-level code.

## Risks And Invariants

- Numeric fidelity is the primary invariant. Register addresses, bit positions, masks, and enumerated values must match the BF606 hardware manual exactly.
- Macro spelling is part of the API. Existing code can depend on exact names such as `REG_EMAC0_DMA_RXDSC_ADDR`, `BITM_EPPI_CTL_DLEN`, or `ENUM_PWM_TRIPCFG_TRIP1A_EN`.
- Several modules use repeated instance layouts. SMC banks 0-3, EPPI instances 0-2, PWM instances 0-1, PWM channels A-D, SWU instances 0-6 with groups 0-3, and EMAC instances 0-1 must stay aligned by suffix and offset.
- Some comments appear mechanically generated and contain typos or truncation, such as `EPPI_CTL_BLANKGEN` saying `king Generation`, `Transfer Type ( Operating Mode)`, `FLow`, `Auxilary`, and `Exess`. Consumers should trust the macro names and values over prose comments where comments look malformed.
- Interrupt status, latch, mask, and clear semantics are not encoded in the macros. Driver code must consult the hardware manual for write-one-to-clear, read-to-clear, mask polarity, and ordering requirements.
- The file says it is auto-generated and warns not to make local changes. Manual edits risk divergence from sibling BF607/BF608/BF609 headers and from vendor source metadata.

## Unresolved Cross-Chunk References

- The chunk starts in the middle of the `PINT_PINSTATE` mask block. `BITP_PINT_PINSTATE_*` positions and masks for `PIQ31` through `PIQ14` are defined before line 5346.
- The header prologue, include guard, generated-file metadata, `_ADI_MSK`, module-presence macros, and earlier register blocks are outside this chunk.
- The chunk ends in the middle of `EMAC_MMC_TXIMSK`; masks for the TX interrupt mask fields and the remaining EMAC field definitions continue after line 8120.
- Typed register accessors and pointer-style C register definitions are not in this `defBF606.h` chunk; they are likely supplied by `cdefBF606.h` and other BF60x support headers.
- Actual driver/startup code that sequences SMC, EPPI, PWM, SWU, SDU, or EMAC programming is outside this chunk, so reset values, required programming order, and synchronization barriers are not visible here.


### chunk_b7c60f91d2dc_0004 lines 8121-10946

# Chunk Research: chunk_b7c60f91d2dc_0004

Source path: `sources/newlib-cygwin/libgloss/bfin/include/defBF606.h`
Line range: 8121-10946

## Scope

This chunk is a generated-style Blackfin BF606 hardware register definition slice. It contains only C preprocessor constants: memory-mapped register addresses (`REG_*`), bit positions (`BITP_*`), bit masks (`BITM_*`), and encoded field values (`ENUM_*`). There are no functions, structs, inline accessors, or runtime statements in this range.

The visible register coverage is:

- Tail of EMAC definitions: remaining `EMAC_MMC_TXIMSK`, `EMAC_IPC_RXIMSK`, `EMAC_IPC_RXINT`, timestamp (`EMAC_TM_*`), EMAC DMA bus/status/opmode/interrupt/missed-frame/watchdog/bus-master fields.
- SPORT register address maps for `SPORT0`, `SPORT1`, and `SPORT2`, plus shared field definitions for half SPORT `A` and `B`.
- SPI register address maps for `SPI0` and `SPI1`, plus shared SPI control, FIFO, slave-select, interrupt, status, and latch fields.
- DMA channel address maps for `DMA0` through `DMA46`, plus shared DMA configuration/status/bandwidth fields.
- Opening ACM0 register address map through `REG_ACM0_EVCTL5`; ACM bitfields are not visible in this chunk.

## APIs And Exports

The exported surface is macro-only and intended for bare-metal or low-level runtime code that reads and writes BF606 memory-mapped peripheral registers.

Address macros:

- `REG_SPORT{0,1,2}_*` define three SPORT instances at `0xFFC40000`, `0xFFC40100`, and `0xFFC40200`-based blocks. Each instance has half-port `A` and `B` control/divisor/multichannel/error/status/control2 registers plus primary/secondary TX/RX buffer registers.
- `REG_SPI{0,1}_*` define two SPI instances at `0xFFC40404` and `0xFFC40504`-based blocks. Each instance exposes control, RX/TX control, clock, delay, slave-select, receive/transmit word counters, interrupt mask/set/clear, status, interrupt latch/clear, and FIFO data registers.
- `REG_DMA0_*` through `REG_DMA46_*` define repeated DMA channel register sets. Each channel includes next descriptor, start address, config, X/Y counts and modifiers, current/previous descriptor pointers, current address, status, current X/Y counts, bandwidth limit/current, and bandwidth monitor/current registers.
- `REG_ACM0_*` begins the ACM register map with control, timing, status, event status/mask, missed-event status/mask, and event control registers `EVCTL0` through `EVCTL5`.

Field macros:

- `BITP_*` macros provide shift positions for register fields.
- `BITM_*` macros provide typed `uint32_t` masks through `_ADI_MSK(...)`.
- `ENUM_*` macros provide already-shifted field values for common modes and status encodings.

Important shared field groups include:

- `EMAC_TM_CTL` controls Ethernet timestamping, including PTP address filtering, snapshot type, master/slave and event message timestamping, IPv4/IPv6/PTP-over-Ethernet enables, IEEE 1588 version 2 packet snooping, coarse/fine update mode, timestamp initialization/update/trigger, and timestamp enable.
- `EMAC_DMA_STAT` exposes Ethernet DMA state, including normal/abnormal summaries, TX/RX process-state enumerations, bus/fatal/error interrupts, buffer unavailable/underflow/overflow conditions, and transmit/receive completion.
- `EMAC_DMA_OPMODE` defines receive/transmit store-and-forward, FIFO flush, TX/RX threshold enumerations, start/stop TX/RX, and forwarding of error/undersized frames.
- `SPORT_CTL_A` and `SPORT_CTL_B` define transfer-buffer status, data-error status, direction, primary/secondary enable, gated clock, frame sync behavior, clock edge, operation mode, internal clock, packing, word length, bit order, data type, and primary enable.
- `SPI_CTL`, `SPI_RXCTL`, `SPI_TXCTL`, `SPI_SLVSEL`, `SPI_IMSK`, `SPI_STAT`, and `SPI_ILAT` define SPI mode, multi-I/O, fast mode, flow control, FIFO watermarks, word size, MISO, slave-select behavior, clock polarity/phase, master/slave, receive/transmit counters and initiation, interrupt masks, status bits, and interrupt latch bits.
- `DMA_CFG` defines DMA channel behavior: 1D/2D mode, descriptor ID copy, trigger overrun enable, outgoing trigger source, interrupt source, descriptor fetch size, trigger wait, flow mode, memory/peripheral transfer widths, current/start address selection, synchronization, direction, and enable.
- `DMA_STAT` defines DMA runtime status: trigger wait, FIFO fill level, memory/peripheral bus width, run state, error cause, peripheral IRQ, error IRQ, and done IRQ.

## Control Flow

There is no executable control flow. The effective control model is declarative:

1. Client code selects a `REG_*` address for a hardware register.
2. It composes values using `BITM_*` masks and `ENUM_*` shifted constants, often with `BITP_*` shifts for non-enumerated fields.
3. It writes to or reads from volatile memory-mapped registers through access helpers defined elsewhere.

The macro layout follows peripheral grouping:

- EMAC fields are completed first, continuing from an earlier chunk.
- SPORT instance address maps precede a shared SPORT field section.
- SPI instance address maps precede a shared SPI field section.
- DMA channel address maps precede common DMA field definitions.
- ACM0 address definitions start at the chunk end and continue into the next chunk.

## State And Data Model

The state represented here is hardware state, not C storage:

- EMAC state covers counter interrupts/masks, timestamp configuration/status, DMA engine bus mode, process state, interrupt status, FIFO/descriptor operation, and missed-frame counters.
- SPORT state covers serial port enablement, transfer direction, primary/secondary buffers, multichannel windows, frame sync errors, current channel, and clock/frame-sync muxing.
- SPI state covers peripheral enablement, master/slave operation, transfer sizing, FIFO fill/empty levels, flow-control readiness, slave-select lines, word counters, masked interrupt state, interrupt latch state, and error conditions such as mode fault, collision, underrun, and overrun.
- DMA state covers channel descriptors, current transfer address/counts, 1D/2D transfer configuration, descriptor-chain flow, trigger/interrupt policy, FIFO fill, run phase, bus width, error cause, and bandwidth counters.
- ACM0 state is only visible as register addresses in this chunk; semantics of its fields are unresolved here.

All masks are 32-bit values created through `_ADI_MSK(value,uint32_t)`, so this chunk depends on the file-level definition of `_ADI_MSK` and `uint32_t` availability.

## Dependencies

Direct dependencies visible in this chunk:

- `_ADI_MSK(...)` must be defined earlier in the header or included support headers. Every `BITM_*` and `ENUM_*` value depends on it.
- `uint32_t` must be available before these macros are expanded.
- The address constants assume BF606 memory-map compatibility. Runtime code using them must perform volatile memory access by other means; this chunk does not provide access functions.

Cross-section dependencies:

- `SPORT_CTL_B`, `SPORT_DIV_B`, `SPORT_MCTL_B`, `SPORT_ERR_B`, `SPORT_MSTAT_B`, and `SPORT_CTL2_B` explicitly reuse the common `ENUM_SPORT_*` definitions introduced with the corresponding `SPORT_*_A` sections.
- `SPI_IMSK_CLR`, `SPI_IMSK_SET`, and `SPI_ILAT_CLR` comments point users to common `ENUM_SPI_*` definitions located with `SPI_IMSK`; clear/set/latch registers share bit layout with the base mask definitions.
- DMA channel address maps rely on the common `DMA_CFG`, `DMA_STAT`, and bandwidth field macros that appear after the repeated channel address blocks.

## Risks And Edge Cases

- The chunk begins in the middle of `EMAC_MMC_TXIMSK`; the field positions for higher bits such as VLAN/pause/excess-deferral are not all visible as `BITP_*` here, though their masks are visible. A complete per-file report should merge this with the previous chunk.
- The chunk ends immediately after ACM0 address definitions; ACM0 bit positions, masks, and enumerations are outside this chunk.
- Some comments contain apparent typographical errors inherited from the source, such as `Exess`, `IDP` where UDP is likely intended, `KeDiscard`, `Auxilary`, and inconsistent `WatchDog` spacing. These are documentation risks, not macro-name issues.
- Several status enumerations use zero-valued encodings for meaningful states. Client code must mask before comparison; comparing a raw register value directly to a zero enum can misread unrelated bits.
- Shared enum names can be broad. For example, `ENUM_SPI_TF_LO`/`HI` are defined with interrupt-mask semantics, while `ENUM_SPI_STAT_TF_LO`/`HI` and `ENUM_SPI_ILAT_TF_LO`/`HI` are separate status/latch semantics. Callers should use register-specific enum prefixes where available.
- DMA `FLOW`, `NDSIZE`, `MSIZE`, `PSIZE`, `TRIG`, and `INT` fields are multi-bit fields. Combining enum values without clearing the corresponding `BITM_DMA_CFG_*` mask can leave stale bits.
- Address maps for DMA channels are not contiguous across all channel numbers: visible bases move through several peripheral regions (`0xFFC41000`, `0xFFC05000`, `0xFFC07000`, `0xFFC09000`, `0xFFC0B000`, `0xFFC0D000`, `0xFFC10000`, `0xFFC12000`, `0xFFC14000`). Code must not derive every channel address from one base/stride assumption.
- Register writes can have side effects in hardware, especially status clear, interrupt mask set/clear, FIFO, timestamp update/trigger, DMA enable, and software reset bits. This header does not encode access width, read/write permissions, or write-one-to-clear behavior.

## Unresolved Cross-Chunk References

- The definition of `_ADI_MSK` and any include guards, type includes, or processor-family conditionals are outside this line range.
- The EMAC register address block and earlier EMAC field definitions are outside this chunk; this chunk only sees the tail of EMAC MMC/IP checksum/timestamp/DMA fields.
- `EMAC_MMC_TXIMSK` begins before line 8121, so its complete field list must be reconstructed with the previous chunk.
- The ACM0 register field macros must be in a later chunk; only `REG_ACM0_*` addresses are visible here.
- Any final `#endif` or file-level compatibility aliases are outside this chunk.


### chunk_b4941ac26bdc_0005 lines 10947-13775

# Chunk Research: chunk_b4941ac26bdc_0005

Source path: `sources/newlib-cygwin/libgloss/bfin/include/defBF606.h`
Line range: 10947-13775

## Scope

This chunk is a generated-style Blackfin BF606 hardware definition slice. It is entirely C preprocessor data: memory-mapped register address macros, bit-position macros, bit-mask macros, and enumerated field-value macros for several on-chip peripherals. It contains no functions, structs, typedefs, executable statements, or include-guard boundaries.

The range starts in the middle of the ACM0 register-address list at `REG_ACM0_EVCTL6` and finishes in the middle of the USB `POWER` bitfield definitions at `ENUM_USB_POWER_NO_SUSPEND`. Major peripheral areas visible in this chunk are:

- ACM/ADC Control Module event, status, mask, order, and timing fields.
- DDR/DMC0 controller addresses and DMC timing, mode, PHY, pad, low-power, and status fields.
- SCB0-SCB11 system crossbar arbitration and interface-count registers.
- L2CTL0 L2 memory controller addresses and L2 ECC/access/error/priority fields.
- SEC0 System Event Controller addresses for SCI, SFI, global, and SSI register banks, plus SEC control/status/source/fault masks.
- TRU0 trigger-routing addresses and TRU slave-select, master-trigger, error, revision, and global-control fields.
- RCU0 reset-control addresses and reset/status/vector/core-reset fields.
- SPU0 secure-protection-unit addresses and SPU secure/peripheral/global fields.
- CGU0 clock-generation addresses and CGU PLL/divisor/status/CLKOUT fields.
- DPM0 dynamic-power-management addresses and DPM mode, wake, buffer, hibernate, and status fields.
- EFS0 eFUSE controller addresses and the single visible `EFS_CTL_READ` field.
- USB0 controller register addresses and the opening USB function-address and power-control bitfields.

## APIs And Data Defined

The public API exposed by this range is the macro namespace consumed by low-level BF606 runtime, startup, board-support, and driver code:

- `REG_<PERIPHERAL>...` constants map symbolic register names to absolute MMIO addresses. This chunk has 1,034 visible register-address macros. Examples include `REG_DMC0_CTL 0xFFC80004`, `REG_SEC0_GCTL 0xFFCA4000`, `REG_TRU0_MTR 0xFFCA57E0`, `REG_CGU0_CTL 0xFFCA8000`, and `REG_USB0_POWER 0xFFCC1001`.
- `BITP_<REGISTER>_<FIELD>` constants define field shift positions. This chunk has 497 visible position macros.
- `BITM_<REGISTER>_<FIELD>` constants define typed masks using `_ADI_MSK(mask,type)`. This chunk has 496 visible mask macros.
- `ENUM_<REGISTER>_<VALUE>` constants define pre-shifted field encodings for discrete options. This chunk has 158 visible enum-style macros.

Important visible register families and shapes:

- ACM0 register addresses continue the event-control/time/order arrays (`EVCTL6`-`EVCTL15`, `EVTIME0`-`EVTIME15`, `EVORD0`-`EVORD15`) plus `TMR0` and `TMR1`. Shared ACM bitfield templates cover `CTL`, timing control, current/event/missed-event status, masks, event control, and event order.
- DMC0 addresses cover core DDR controller control/status/configuration, timing registers `TR0`-`TR2`, mode-register shadows, DLL/PHY controls, and pad control. DMC field macros include initialization, self-refresh/power-down/deep-power-down, refresh/timing parameters, address/SDRAM sizing, CAS latency, burst length, termination, ODT, and pad-drive settings.
- SCB instance macros define arbitration read/write registers and slave/master interface counts for twelve crossbar instances. SCB0, SCB10, and SCB11 have multiple arbitration slots; SCB1-SCB9 expose slot 0 plus count registers.
- L2CTL0 address macros cover control, per-core/system access-control, status, priority counts, refresh address, ECC error-address slots, and error-type/address pairs. L2CTL masks expose lock bits, ECC mapping/disable/status by bank, write-disable by requester, refresh status, priority counters, and error causes.
- SEC0 provides the densest contiguous address block in this chunk. It includes two SCI register sets, SFI fault-management registers, global registers, and 140 source-interface `SCTLn`/`SSTATn` entries with an 8-byte stride. SEC field macros include lock/reset/enable, priority/group/core-target routing, interrupt/fault/source enables, pending/active/error status, source IDs, fault source/end IDs, and global error reporting.
- TRU0 defines 87 slave-select registers with 4-byte stride, then master-trigger, error-address, status, revision, and global-control registers. TRU masks describe slave selection, packed master-trigger bytes, lock-write/address errors, version fields, soft reset, and non-MMR enable.
- RCU0 defines reset-control/status, core-reset control/status, system-interface disable/status, software-vector lock, boot code, and software vectors. RCU masks describe lock, system reset, reset-out controls, boot mode, reset causes, core 0/1 reset wake/wait, system-interface disable/status, vector lock, boot code, and software vector fields.
- SPU0 defines secure/peripheral ID, secure-protection, secure-locked, write-protect, and global lock/control/status addresses. SPU masks expose lock, secure MMR mode, secure/non-secure protection states, privilege writes, global enable, and error/status reporting.
- CGU0 and DPM0 define clock and power control registers. CGU fields cover PLL multiplier, divide frequency, PLL/clock status, divisor update/alignment and output clock selection. DPM fields cover mode requests and statuses, PLL bypass/disable, hibernate/deep-sleep, clock-buffer enable/disable/status, wake-source enable/polarity/status, hibernate disable, and power-good count.
- USB0 address macros cover core USB controller registers, indexed endpoint 0 aliases, FIFO aliases for byte/halfword/word access, multipoint address/hub/port registers for endpoints 0-11, endpoint TX/RX CSR/MAXP/type/interval/count groups, USB DMA channel registers, request-packet counters, LPM/VBUS/battery/PHY/PLL registers. The chunk then starts USB bitfields for `USB_FADDR` and `USB_POWER`.

## Control Flow

There is no runtime control flow in this chunk. The file contributes compile-time symbols that later code uses for MMIO reads, MMIO writes, register initialization tables, interrupt setup, clock/power sequencing, reset handling, and peripheral drivers.

The typical consuming flow is:

1. C or assembly code includes `defBF606.h`.
2. Code selects a register address macro such as `REG_CGU0_DIV`, `REG_SEC0_SCTL42`, or `REG_USB0_EP3_TXCSR_P`.
3. Code builds register values by ORing `BITM_*` masks and `ENUM_*` values, often using `BITP_*` shifts for variable-width fields.
4. The value is written to, or read from, the absolute MMIO address through volatile pointer access or low-level helper macros outside this chunk.
5. Hardware state changes according to the register semantics, not according to any logic in this header.

Several state-machine flows are implied by field names: DMC initialization waits on memory-init/DLL-calibration/idle status, SEC source configuration controls pending/active interrupt routing, CGU divisor updates interact with PLL lock/status, DPM mode requests affect current/previous mode status, and USB power bits drive reset/resume/suspend/high-speed negotiation. Those flows are only visible as register contracts here; implementation code is outside the chunk.

## State And Data Effects

This chunk does not allocate or mutate software state. Its constants describe hardware state that consumers may mutate:

- ACM state: event enables, event/missed-event write-one-to-clear status, event/missed-event interrupt masks, event ordering, timer completion, ADC timing, and busy/current-event status.
- DMC state: DDR controller initialization, low-power/self-refresh/deep-powerdown requests and acknowledgements, timing tables, SDRAM geometry, mode-register shadows, DLL/PHY calibration, ODT, and pad-drive/power settings.
- SCB state: crossbar read/write arbitration slots and the visible counts of master/slave interfaces.
- L2CTL state: L2 memory ECC enable/mapping/status, access write protection by core/system requester, error capture, priority counters, and refresh address.
- SEC state: global enable/reset/lock, source interrupt/fault enables, source pending/active/error status, SCI priority/group masking, SFI fault capture and end handling.
- TRU state: trigger source-to-slave routing, master-trigger byte fields, soft reset, enable, and address/lock error flags.
- RCU state: system/core reset controls, reset cause/status, system-interface disable, boot mode/code, and software-vector locks/values.
- SPU state: peripheral security policy, secure/protected/locked/write-protect bits, and global SPU error reporting.
- CGU/DPM state: PLL and clock divisors, clock output selection, PLL lock/bypass/enable status, core/system clock-buffer gating, wake-source handling, hibernate/deep-sleep controls, and power-good count.
- EFS state: eFUSE read initiation.
- USB state: USB function address, device power/reset/resume/suspend/high-speed flags, endpoint FIFOs/CSRs, endpoint host/peripheral aliases, USB DMA, LPM, VBUS, battery-charge, PHY, and PLL/oscillator controls.

Because many macros target reset, security, clock, memory-controller, and interrupt-controller hardware, a bad address or mask can alter boot viability, interrupt delivery, clocking, power transitions, memory reliability, or access control.

## Dependencies

- All `BITM_*` and `ENUM_*` macros in this chunk depend on `_ADI_MSK(mask,type)`, defined near the top of `defBF606.h` outside this range. `_ADI_MSK` preserves raw constants for assembler mode and casts to the requested integer type for C/C++ mode.
- The type names passed to `_ADI_MSK` (`uint8_t`, `uint16_t`, and `uint32_t`) must already be available through earlier header context or compiler environment.
- Consumers must treat `REG_*` constants as absolute MMIO addresses for BF606. This chunk does not provide accessors, volatile casts, memory barriers, endianness handling, or privilege checks.
- Instance-specific macros depend on naming conventions established across the full header: address macros are prefixed by concrete instances such as `DMC0`, `SEC0`, or `USB0`, while bitfield templates usually omit the instance suffix (`DMC_*`, `SEC_*`, `USB_*`) and apply to the matching register shape.
- Hardware semantics, reset values, access widths, and read/write side effects are not fully represented by the macros. They depend on the BF606 hardware reference and on driver code outside this chunk.
- Neighbor chunks provide earlier and later peripheral definitions that make the header complete. This slice is not standalone.

## Risks And Invariants

- Numeric fidelity is the primary invariant. A single changed `REG_*` address or `BITM_*` mask can silently redirect MMIO to the wrong register or field.
- Access width matters. USB register addresses include byte, halfword, and word-addressed aliases, and masks use `uint8_t` for the visible `USB_FADDR` and `USB_POWER` fields. Treating all addresses as 32-bit registers could be wrong for parts of the USB block.
- Aliased addresses are intentional in several USB groups. Endpoint 0 host/peripheral CSR names, TX/RX CSR aliases, FIFO byte/halfword/word aliases, and type/NAK/interval aliases share addresses by design. Duplicate-address checks must account for register aliasing.
- Large indexed arrays have regular strides that should remain intact: SEC `SCTLn`/`SSTATn` use 8-byte source slots, TRU `SSRn` uses 4-byte slots, USB endpoint registers use 0x10-byte endpoint spacing, USB MP registers use 8-byte endpoint spacing, and USB DMA channel registers use 0x10-byte channel spacing.
- Lock bits are common in SEC, TRU, RCU, SPU, CGU, and DPM. Consumers need correct unlock/write sequencing; the header only supplies the lock bit definitions.
- Write-one-to-clear and sticky status semantics are visible in comments for ACM event/missed-event status and implied in status blocks, but the macros themselves cannot enforce correct clearing behavior.
- DMC, CGU, DPM, RCU, and SEC registers can affect memory controller setup, clocks, power state, reset state, and interrupt routing. Incorrect use during startup can make failure modes hard to debug.
- Security-related SPU and SEC macros can alter fault routing and protected/secure access policy. Incorrect values may either block legitimate access or weaken intended isolation.
- The chunk begins and ends mid-peripheral-definition. Local validation should not assume this line range contains complete ACM or USB definitions.

## Unresolved Cross-Chunk References

- Lines before 10947 contain the start of `defBF606.h`, include guards, `_ADI_MSK`, required integer-type context, many earlier core/peripheral macros, and the earlier ACM0 address list from `REG_ACM0_CTL` through `REG_ACM0_EVCTL5`.
- Lines after 13775 contain the remainder of the USB `POWER` field macros and the rest of the USB register field definitions. This chunk ends before `BITM_USB_POWER_SUSEN` and related `SUSPEND`/`SUSEN` enum values are complete.
- The full set of USB register semantics cannot be reconstructed from this chunk because only `USB_FADDR` and part of `USB_POWER` bitfields are visible; endpoint, DMA, LPM, VBUS, PHY, and PLL field masks continue later.
- Actual MMIO accessor macros/functions, startup code, linker memory layout, interrupt vector mapping, and board-specific initialization are outside this chunk.
- The generated source or vendor register database used to produce these constants is not visible here, so address gaps, aliases, and reserved values cannot be independently validated from this chunk alone.


### chunk_f8eb6a59c377_0006 lines 13776-16795

# Chunk Research: chunk_f8eb6a59c377_0006

Source path: `sources/newlib-cygwin/libgloss/bfin/include/defBF606.h`
Line range: 13776-16795

## Scope

This chunk is a generated-style C header region for ADSP-BF606/Blackfin hardware definitions. It contains no functions, structs, executable branches, or storage definitions. Its API surface is entirely preprocessor constants: register addresses, bit positions (`BITP_*`), typed bit masks (`BITM_*` using `_ADI_MSK`), enumerated field values (`ENUM_*`), older-name aliases, and peripheral-specific aliases onto generic DMA channel register names.

The chunk starts inside the USB `POWER` field definitions, covers most remaining USB register bitfield definitions, then moves through core-local data/instruction memory, interrupt controller, core timer, debug, trace, watchpoint, performance monitor, and DMA alias definitions. It ends in the middle of the `MDMA2_DST_*` alias family.

## APIs And Macro Families

### USB register fields

The first half of the chunk defines USB register fields and symbolic values:

- `USB_POWER` tail: suspend and suspend-output-enable masks/enums are continued from a prior chunk.
- Endpoint interrupt status and enable registers: `USB_INTRTX`, `USB_INTRRX`, `USB_INTRTXE`, and `USB_INTRRXE` expose endpoint bit positions and masks. Tx includes endpoint 0-11, while Rx definitions start at endpoint 1 and go through endpoint 11.
- Global USB interrupt status/enable registers: `USB_IRQ` and `USB_IEN` define VBUS error, session request, disconnect/connect, SOF, reset/babble, resume, and suspend flags with enable/disable or pending/not-pending enum values.
- Framing, endpoint selection, and test mode: `USB_FRAME`, `USB_INDEX`, and `USB_TESTMODE` expose frame number, selected endpoint index, force-host/device, FIFO access, packet, K-state, J-state, SE0_NAK, and TEST_SE0_NAK fields.
- Indexed endpoint fields with `USB_EPI_*` and `USB_EP0I_*` prefixes define endpoint max packet, Tx/Rx control/status, counts, endpoint types, NAK limit, and configuration data for the currently selected indexed endpoint.
- Direct endpoint fields with `USB_EP_*` and `USB_EP0_*` prefixes mirror many indexed endpoint definitions for endpoint register views: host/peripheral variants of endpoint 0 CSR, Tx/Rx CSR, max packet, counts, transfer type, NAK limit, and config data.
- FIFO and endpoint metadata: `USB_TXFIFOSZ`, `USB_RXFIFOSZ`, `USB_TXFIFOADDR`, `USB_RXFIFOADDR`, `USB_EPINFO`, `USB_RAMINFO`, and `USB_LINKINFO` provide FIFO sizing/address and capability masks.
- Device/session control: `USB_DEV_CTL` covers A/B-device, full/high-speed, low-speed, VBUS level, host mode/request, and session status.
- USB reset and multipoint host fields: `USB_SOFT_RST`, `USB_MP_TXFUNCADDR`, `USB_MP_TXHUBADDR`, `USB_MP_TXHUBPORT`, `USB_MP_RXFUNCADDR`, `USB_MP_RXHUBADDR`, and `USB_MP_RXHUBPORT`.
- USB DMA, Link Power Management, battery charging, PHY, and PLL/oscillator fields: `USB_DMA_IRQ`, `USB_DMA_CTL`, `USB_CT_UCH`, `USB_CT_HHSRTN`, `USB_CT_HSBT`, `USB_LPM_ATTR`, `USB_LPM_CTL`, `USB_LPM_IEN`, `USB_LPM_IRQ`, `USB_LPM_FADDR`, `USB_VBUS_CTL`, `USB_BAT_CHG`, `USB_PHY_CTL`, and `USB_PLL_OSC`.

The USB definitions use a consistent convention:

- `BITP_*` gives a shift/bit position.
- `BITM_*` gives the already-shifted mask.
- `ENUM_*` gives legal symbolic field encodings, usually already shifted into position.

Callers are expected to combine these constants with memory-mapped register access code defined elsewhere. This chunk does not define the USB register base addresses or accessors.

### Data memory unit

Lines 15531-15767 introduce `Data Memory Unit Registers`:

- Address macros for L1 data memory/CPLB registers: `SRAM_BASE_ADDRESS`, `DMEM_CONTROL`, `DCPLB_STATUS`, `DCPLB_FAULT_STATUS`, `DCPLB_FAULT_ADDR`, `DCPLB_ADDR0`-`DCPLB_ADDR15`, `DCPLB_DATA0`-`DCPLB_DATA15`, `DTEST_COMMAND`, `DTEST_DATA0`, `DTEST_DATA1`, `L1DBNKA_PELOC`, and `L1DBNKB_PELOC`.
- `DCPLB_FAULT_STATUS` is an older alias of `DCPLB_STATUS`.
- Field macros cover SRAM base address, data memory configuration/cache/CPLB enable controls, DCPLB status fault metadata, CPLB address/data descriptor fields, data-test command fields, and L1 data bank parity error locations.

Important state modeled by these constants includes whether L1 data memory is SRAM/cache, whether DCPLBs are enabled, cacheability/write-through/page-size attributes, supervisor/user read/write permissions, dirty/lock/valid bits, and parity-test controls.

### Instruction memory unit

Lines 15768-15954 introduce `Instruction Memory Unit Registers`:

- Address macros for instruction memory/CPLB registers: `IMEM_CONTROL`, `ICPLB_STATUS`, `CODE_FAULT_STATUS`, `ICPLB_FAULT_ADDR`, `CODE_FAULT_ADDR`, `ICPLB_ADDR0`-`ICPLB_ADDR15`, `ICPLB_DATA0`-`ICPLB_DATA15`, `ITEST_COMMAND`, `ITEST_DATA0`, `ITEST_DATA1`, `L1IBNKA_PELOC`, `L1IBNKB_PELOC`, and `L1IBNKC_PELOC`.
- `CODE_FAULT_STATUS` aliases `ICPLB_STATUS`; `CODE_FAULT_ADDR` aliases `ICPLB_FAULT_ADDR`.
- Field macros define instruction memory cache/CPLB enable, cache bypass, LRU priority reset, way locking, ICPLB fault metadata, ICPLB descriptor page/cache/priority/read/lock/valid bits, instruction-test command fields, and instruction-bank parity error locations.

### Core interrupt and timer/debug support

Lines 15955-16332 define core-local register addresses and fields:

- Interrupt controller (`ICU0`/`ICU`): event vector addresses `EVT0`-`EVT15`, `IMASK`, `IPEND`, `ILAT`, `IPRIO`, and `CEC_SID`; masks cover IVG7-IVG15 plus timer, hardware error, global interrupt enable, exception, NMI, reset, emulator, priority watermark, and system interrupt ID fields.
- Core timer (`TMR0`/`TMR`): `TCNTL`, `TPERIOD`, `TSCALE`, `TCOUNT`; masks cover interrupt sticky status, auto reload, enable, low-power mode, and scale value.
- Debug unit (`DBG0`/`DBG`): `DSPID` fields for company, major architecture, and core ID; includes an enum naming BF533-compatible major architecture.
- Trace unit (`TB0`/`TB`): `TBUFCTL`, `TBUFSTAT`, and `TBUF`; masks cover trace compression, overflow, enable, power, and trace-buffer count.
- Watchpoint unit (`WP0`/`WP`): instruction and data watchpoint control/address/count/status registers (`WPIACTL`, `WPIA0`-`WPIA5`, `WPIACNT0`-`WPIACNT5`, `WPDACTL`, `WPDA0`-`WPDA1`, `WPDACNT0`-`WPDACNT1`, `WPSTAT`) and their field masks.
- Performance monitor (`PF0`/`PF`): `PFCTL`, `PFCNTR0`, and `PFCNTR1`; field masks select monitored events, cycle/edge counting, enable fields, emulator/exception events, and power.

### DMA alias definitions

Starting at line 16334, this chunk maps peripheral-specific DMA names onto generic DMA channel register macros:

- SPORT aliases: `SPORT0_A_DMA_*` to `REG_DMA0_*`, `SPORT0_B_DMA_*` to `REG_DMA1_*`, `SPORT1_A_DMA_*` to `REG_DMA2_*`, `SPORT1_B_DMA_*` to `REG_DMA3_*`, `SPORT2_A_DMA_*` to `REG_DMA4_*`, and `SPORT2_B_DMA_*` to `REG_DMA5_*`.
- SPI aliases: `SPI0_TXDMA_*`/`SPI0_RXDMA_*` map to `REG_DMA6_*`/`REG_DMA7_*`; `SPI1_TXDMA_*`/`SPI1_RXDMA_*` map to `REG_DMA8_*`/`REG_DMA9_*`.
- Other peripheral aliases: `RSI0_DMA_*` maps to `REG_DMA10_*`, `SDU0_DMA_*` maps to `REG_DMA11_*`, `LP0_DMA_*` through `LP3_DMA_*` map to `REG_DMA13_*` through `REG_DMA16_*`.
- UART aliases: `UART0_TXDMA_*`/`UART0_RXDMA_*` map to `REG_DMA17_*`/`REG_DMA18_*`; `UART1_TXDMA_*`/`UART1_RXDMA_*` map to `REG_DMA19_*`/`REG_DMA20_*`.
- Memory DMA aliases: `MDMA0_SRC_*`, `MDMA0_DST_*`, `MDMA1_SRC_*`, `MDMA1_DST_*`, and `MDMA2_SRC_*` map to `REG_DMA21_*` through `REG_DMA25_*`.
- The chunk ends after `MDMA2_DST_DSCPTR_PRV`, so the remainder of `MDMA2_DST_*` aliases must be in the next chunk.

Each complete DMA alias family usually contains descriptor pointer, start/current address, config, X/Y count and modify registers, current descriptor/state registers, and bandwidth limit/monitor count registers. The aliases are pure naming conveniences; the underlying address definitions are the `REG_DMA*_*` macros defined elsewhere.

## Control Flow

There is no runtime control flow. The only ordering dependency is preprocessor availability:

- `_ADI_MSK` must be defined before the `BITM_*` and `ENUM_*` macros are expanded.
- Underlying register-address names such as `REG_DMA0_DSCPTR_NXT` must exist before peripheral DMA aliases are used.
- Consumers choose control flow externally by reading/writing the hardware registers these macros name.

## State Modeled

This chunk models hardware state through symbolic constants:

- USB state: endpoint interrupt latches/enables, global USB interrupt latches/enables, host/peripheral endpoint CSR bits, FIFO layout, endpoint type/protocol, DMA channel control, LPM status/interrupts, VBUS/battery charging, PHY, and oscillator/PLL controls.
- Memory-management state: L1 data/instruction cache/SRAM mode, CPLB enablement, CPLB fault metadata, CPLB descriptor permissions/cacheability/page size, lock/valid/dirty attributes, and parity/test state.
- Core state: interrupt vectors/masks/latches/pending status, timer count/control, debug core ID, trace-buffer state, watchpoint configuration/status, and performance monitor configuration/counters.
- DMA mapping state: logical peripheral DMA channels are bound by aliases to generic DMA channel register sets.

The header does not allocate or mutate state; actual state lives in BF606 memory-mapped hardware registers.

## Dependencies

- `_ADI_MSK(mask, type)` is required for all typed masks/enums. It is defined outside this chunk near the top of the same header.
- Standard integer type names used in `_ADI_MSK` invocations (`uint8_t`, `uint16_t`, `uint32_t`) must be available according to the compilation path that includes this header.
- USB register address/base definitions are outside this chunk; this chunk only provides many USB field constants.
- Generic DMA channel register macros (`REG_DMA0_*` through at least `REG_DMA26_*`) are outside this chunk and are required by the DMA aliases.
- The constants assume the BF606 memory map and bit assignments. They are hardware ABI, not portable software logic.

## Risks

- Because these are preprocessor macros, there is no type safety beyond whatever `_ADI_MSK` provides. Incorrect composition of masks, unshifted values, or enum constants can silently generate invalid register writes.
- The chunk starts and ends mid-family. A partial report or partial include extraction would be incomplete for `USB_POWER` and `MDMA2_DST_*`.
- Several aliases intentionally share addresses (`DCPLB_FAULT_STATUS`/`DCPLB_STATUS`, `CODE_FAULT_STATUS`/`ICPLB_STATUS`, `CODE_FAULT_ADDR`/`ICPLB_FAULT_ADDR`). Tools that require one unique symbolic name per address must treat these as aliases rather than duplicate-register errors.
- USB host/peripheral and indexed/direct endpoint CSR families contain similarly named fields with different prefixes and sometimes different semantics. Mechanical search/replace across `USB_EPI_*`, `USB_EP_*`, `USB_EP0I_*`, and `USB_EP0_*` can target the wrong register view.
- DMA aliases depend on a fixed channel-to-peripheral mapping. If silicon revisions or board support code use different DMA routing, these aliases may be misleading.
- The line range includes hardware-control bits for cache/CPLB, interrupt masks, trace/watchpoints, USB PHY, and DMA. Bad writes by downstream code can affect memory protection, interrupt delivery, debug state, or bus transfers.

## Unresolved Cross-Chunk References

- The beginning of the `USB_POWER` block is in the previous chunk; this chunk only includes the final suspend-related definitions from that register.
- USB register address macros and earlier USB field families are outside this chunk.
- `_ADI_MSK` and any include guards or C/C++ compatibility wrappers are outside this chunk.
- `REG_DMA*_*` generic channel register definitions are earlier in the file and not included in this chunk.
- The `MDMA2_DST_*` alias group is cut off at `MDMA2_DST_DSCPTR_PRV`; the remaining aliases, if present, are in the next chunk.
- Any final header footer, trailing aliases, or additional peripheral mappings after line 16795 are outside this chunk.


### chunk_76e9bdcd20a1_0007 lines 16796-17724

# Chunk Research: chunk_76e9bdcd20a1_0007

Source path: `sources/newlib-cygwin/libgloss/bfin/include/defBF606.h`  
Line range: 16796-17724

## Scope

This chunk is the closing section of the ADSP-BF606 hardware definition header. It contains only C preprocessor constants: peripheral DMA register aliases, DMA error channel numbers, interrupt vector IDs, hardware feature parameters, trigger routing master/slave IDs, memory map ranges, and the final `_DEF_BF606_H` header guard terminator.

## APIs and Exports

The public surface is a set of `#define` macros intended for low-level firmware, runtime, board support, interrupt setup, DMA setup, linker/memory configuration, and device-driver code.

The first visible API group maps peripheral-specific DMA names to generic DMA register symbols. The chunk starts mid-family with `MDMA2_DST_ADDR_CUR` through `MDMA2_DST_BWMCNT_CUR`, all aliasing `REG_DMA26_*` symbols. It then defines full register-alias families for `MDMA3_SRC` on DMA channel 27, `MDMA3_DST` on channel 28, `EPPI0_CH0_DMA` on channel 29, `EPPI0_CH1_DMA` on channel 30, `EPPI2_CH0_DMA` on channel 31, `EPPI2_CH1_DMA` on channel 32, `EPPI1_CH0_DMA` on channel 33, and `EPPI1_CH1_DMA` on channel 34. Each family exposes descriptor, address, configuration, transfer count/modifier, current descriptor/address/status, and bandwidth counter registers via aliases such as `*_DSCPTR_NXT`, `*_ADDRSTART`, `*_CFG`, `*_XCNT`, `*_XMOD`, `*_YCNT`, `*_YMOD`, `*_STAT`, `*_BWLCNT`, and `*_BWMCNT`.

The DMA error channel ID API defines `CHID_*` numeric identifiers 0-34. These IDs cover SPORT0-2 A/B DMA channels, SPI0/1 TX/RX DMA, RSI0, SDU0, LP0-3, UART0/1 TX/RX, MDMA0-3 source/destination streams, and EPPI0/1/2 channel DMA. Slot 12 is explicitly reserved.

The interrupt API defines `INTR_*` vector numbers 0-139, with reserved gaps. It covers system and core events (`SEC0_ERR`, `CGU0_EVT`, watchdogs, L2 ECC, core double faults, hardware errors, NMI/parity errors), timers, pin interrupt blocks, counter/PWM/TWI/software interrupts, ACM/CAN, SPORT/SPI/RSI/SDU/EMAC/LP/UART, MDMA/CRC, EPPI, USB, TRU, DMAC, DPM, and SWU events.

The parameter API defines `PARAM_*` constants describing hardware instance capabilities and defaults. Visible groups include system counts, RSI width and interrupt count, link-port widths, timer count, GPIO port widths, static memory controller dimensions, EPPI widths, PWM feature flags, video-subsystem absence flags, SDU ID fields, Ethernet MAC queue counts, SPI capabilities/revisions, ACM trigger/address counts, DDR geometry, SCB master/slot counts, SEC/TRU/RCU/SPU counts, CGU default dividers, DPM counts, USB endpoint/FIFO/PHY settings, and one L1 data memory base parameter.

The trigger routing API defines `TRGM_*` trigger master IDs and `TRGS_*` trigger slave IDs. Master IDs include CGU, TIMER0, PINT, CNT, PWM, ACM, SPORT/SPI/RSI/SDU DMA, EMAC status, LP DMA, UART DMA, MDMA streams, EPPI DMA, USB data, SEC fault, software triggers, and SWU events. Slave IDs include reset outputs, TIMER0, core NMI inputs, TRU IRQs, the same DMA-capable peripherals, ACM trigger inputs, SDU slave trigger, core wake inputs, and SWU events.

The memory map API defines `MEM_*` ranges and sizes. It identifies two cores, the internal/external address split, shared DDR/LPDDR, shared async memory banks, shared L2 ROM/SRAM, per-core L1 data banks, per-core L1 instruction memory, per-core scratchpad SRAM, shared system MMRs, and per-core core MMRs.

## Control Flow

There is no runtime control flow in this chunk. The only flow is preprocessor substitution:

- Register aliases expand peripheral-specific names into generic `REG_DMA*` macro names defined elsewhere in the same header or included headers.
- Numeric ID macros are consumed by runtime code to select DMA error channels, interrupt vectors, trigger routing endpoints, and hardware parameter limits.
- Memory range macros are compile-time constants for startup code, linker scripts, cache/MMU setup, and address classification helpers.
- The final `#endif` closes the `_DEF_BF606_H` include guard opened earlier in the file.

## State and Data Model

The state represented here is hardware state, not mutable software state. The macros describe fixed BF606 silicon topology:

- DMA register alias state: DMA channel numbers 26-34 are bound to MDMA2 destination, MDMA3 source/destination, and EPPI channel DMA register windows.
- DMA error channel state: `CHID_*` values identify channels reported by the DMA controller error logic.
- Interrupt state: `INTR_*` values encode system event controller input/vector numbers, including reserved holes that must remain unassigned.
- Trigger routing state: `TRGM_*` and `TRGS_*` values encode trigger routing unit master/slave endpoint IDs.
- Hardware capability state: `PARAM_*` values encode counts, widths, feature presence flags, reset defaults, and revision fields.
- Address-space state: `MEM_*` values encode physical address ranges and sizes for shared external memory, internal memory, L2, L1, and MMR regions.

Several numeric domains intentionally overlap by name but not by meaning. For example, MDMA source/destination streams appear in `CHID_*`, `INTR_*`, `TRGM_*`, and `TRGS_*` domains with different numeric ranges. Consumers must use the macro family appropriate to the register field they are programming.

## Dependencies

This chunk depends on earlier definitions of `REG_DMA26_*` through `REG_DMA34_*`. The visible `MDMA*` and `EPPI*_DMA_*` macros are aliases only; they are unusable if the underlying `REG_DMA*` register macros are absent or changed.

It depends on the file-level include guard `_DEF_BF606_H`, opened before this chunk and closed at line 17724.

The numeric constants depend on the ADSP-BF606 hardware reference contract. They are not derived by code in this header, so correctness relies on generated data or manual synchronization with the processor specification.

Downstream dependencies likely include Blackfin libgloss startup/runtime code, interrupt controller setup, DMA driver code, trigger routing configuration, linker scripts, board memory initialization, and any code that tests BF606 feature counts through `PARAM_*` macros.

## Risks and Edge Cases

The chunk begins in the middle of the `MDMA2_DST` alias family. Lines immediately before this chunk define `MDMA2_DST_DSCPTR_NXT` through `MDMA2_DST_DSCPTR_PRV`; a merged report must combine those earlier aliases with the visible tail to avoid treating `MDMA2_DST` as partially defined.

The register aliases are mechanically patterned. A single wrong channel number, such as mapping an EPPI channel to the wrong `REG_DMA*` family, would compile cleanly but direct firmware to the wrong DMA registers.

The numeric ID families contain reserved holes. Code that assumes dense ranges can incorrectly address reserved interrupt or trigger slots, especially around interrupt IDs 65-71, 107-121, 130, and 132, and trigger slots 0, 32, 57-68, 70, and 79.

`PARAM_L1DM0_L1_BASE_ADDRESS` is defined as decimal `1111111110`, unlike the surrounding address constants that use hexadecimal notation. This may be intentional generated metadata, but it is visually suspicious and should be validated against other chunks or upstream BF606 definitions before consumers treat it as a physical address.

The memory map defines both `MEM_C0_BASE_MMR_CORE` and `MEM_C1_BASE_MMR_CORE` as `0xFFE00000` through `0xFFFFFFFF`. This may reflect core-local aliased MMR address spaces rather than a global physical distinction; consumers that model a unified address map need to account for that aliasing.

Core 1 L1 memory ranges precede core 0 L1 memory ranges in this chunk. Code generation or documentation that assumes core 0 appears first may produce misleading summaries.

The chunk ends the header guard. Any later appended definitions would fall outside the include guard and would be structurally suspect.

## Unresolved Cross-Chunk References

The opening of the header, include guard, any base include dependencies, and the `REG_DMA*` register macro definitions are outside this chunk.

The complete MDMA2 source and destination alias families begin before line 16796. The visible chunk only contains the final MDMA2 destination aliases and cannot fully establish that DMA channel 26 is consistently mapped across all MDMA2 destination registers.

Earlier chunks likely define peripheral register base addresses, bit fields, and the broader interrupt/system event controller register layout that give semantic context to the `INTR_*`, `TRGM_*`, `TRGS_*`, and `PARAM_*` constants here.

Other BF60x/BF609/BF607 headers may provide sibling-device comparisons needed to determine whether reserved slots, USB endpoint counts, SCB counts, and the decimal L1 base parameter are intentional BF606-specific values or generated-header anomalies.

