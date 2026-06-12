# Research: sources/newlib-cygwin/winsup/cygwin/fhandler/console.cc

## Purpose

This file implements the Cygwin console fhandler. It maps POSIX terminal behavior, termios state, signal semantics, ANSI/VT escape handling, and Cygwin descriptor lifecycle operations onto Windows console handles. It supports both legacy Win32 console behavior and newer xterm-compatible virtual-terminal modes, plus pseudo-console handover, debugger/non-Cygwin child process handling, and hidden console allocation.

## Important APIs and Data Structures

- `fhandler_console` is the main terminal file handler. It inherits termios behavior, owns input/output handles, mutexes, unit selection, read readiness, write conversion buffers, and lifecycle hooks.
- `dev_console` is the shared console state object accessed through `shared_console_info[unit]->con`. It stores screen buffer information, colors, cursor state, scroll regions, mouse/focus modes, escape parser state, saved screen state, virtual-terminal flags, and input mode metadata.
- `console_state`, `console_unit`, `handle_set_t`, `tty_min`, and `tty` connect console devices to Cygwin's shared tty table and controlling-terminal state.
- Static process-wide state includes `shared_info_mutex`, `shared_info_state`, `con_ra` read-ahead storage, `inside_pcon`, `parent_pty`, `parent_pty_input_mutex`, `master_thread_started`, and `invisible_console`.
- `write_pending_buffer` buffers raw escape bytes for xterm-compatible mode and flushes them with `WriteConsoleW` after multibyte-to-wide conversion.
- Windows APIs include `AttachConsole`, `FreeConsole`, `CreateFileW("CONIN$"/"CONOUT$")`, `GetConsoleMode`, `SetConsoleMode`, `ReadConsoleInputW`, `WriteConsoleInputW`, `PeekConsoleInputW`, `WriteConsoleW`, `GetConsoleScreenBufferInfo`, `ScrollConsoleScreenBufferW`, `SetConsoleCursorPosition`, `SetConsoleTextAttribute`, `FlushConsoleInputBuffer`, `SetConsoleTitleW`, `AllocConsole`, `AllocConsoleWithOptions`, and process/debug API hooks.

## Control Flow

- Unit setup starts in the constructor through `setup()`, which calls `set_unit()` to find or create a shared console mapping keyed by the console window. Newly created units initialize terminal defaults, colors, cursor positions, scroll state, mouse state, meta-key policy, and tty metadata.
- `open()` initializes termios, input/output mutexes, attaches to the console owner, opens `CONIN$` and `CONOUT$`, records previous console modes, probes virtual-terminal support, configures cygwin input/output modes for console stdio, and starts the console master thread for the owner process.
- The master thread duplicates the active handle set, then `cons_master_thread()` continuously reads input records under the input mutex. It consumes signal-generating and flow-control key events, detects window-size changes, emits `SIGWINCH`, and writes unprocessed records back so normal reads still see them.
- `read()` enforces background terminal checks, waits according to blocking and termios `VMIN`/`VTIME` rules, calls `process_input_message()` under the input mutex, drains console-generated read-ahead responses, and returns line-edited bytes.
- `process_input_message()` peeks Windows input records and translates them into terminal input. It handles key events, Alt/meta behavior, surrogate pairs, function and arrow keys, raw Win32 keyboard mode, mouse reports, focus reports, window-size events, and line editing. Processed input records are discarded from the Windows console queue.
- `write()` checks background output and flow-control state, locks the output mutex, and runs a state machine over bytes. `write_normal()` converts ordinary multibyte input to wide characters, handles control characters, truncated multibyte sequences, replacement characters, insert mode, tabs, line feeds, carriage returns, and ISO-2022 line-drawing modes. Escape states parse CSI, OSC, title, palette, G0/G1, and command sequences.
- `char_command()` executes parsed terminal commands. In virtual-terminal-capable consoles it often forwards sequences while applying workarounds for broken Windows behaviors. In legacy mode it implements SGR colors, cursor movement, scrolling, clearing, alternate screen save/restore, mouse/focus toggles, device attributes, cursor-position reports, scroll regions, and related terminal commands using Win32 console APIs.
- Lifecycle methods restore console modes on close when appropriate, stop the master thread for the owner, free handles and shared mappings, detach ConEmu hooks, and optionally free the console. Fork/exec fixups recreate unit/mutex state, initialize pseudo-console handover, and install API hooks used by GDB/non-Cygwin child handling.
- Invisible-console helpers allocate or attach to hidden consoles when a Cygwin process needs console APIs without showing a visible console window.

## Dependencies

- Cygwin terminal and process infrastructure: `fhandler_termios`, `tty`, `tty_min`, `ttys`, `myself`, `cygheap`, `cygwin_shared`, `pinfo`, `sigproc`, `cygtls`, `cygwait`, `line_edit`, `process_sigs`, `process_stop_start`, and controlling-terminal helpers.
- Shared-memory and synchronization helpers: `open_shared`, `shared_name`, `CreateMutex`, attach/input/output mutex wrappers, and handle duplication.
- Charset and locale helpers: `sys_wcstombs`, `_sys_mbstowcs`, `__MBTOWC`, `__utf8_mbtowc`, code page conversion, and replacement glyph selection through GDI font APIs.
- Windows capability probes through `wincap`, including virtual terminal support, 24-bit color, tab bugs, insert/delete line bugs, CSI 3 J behavior, allocation APIs, and REP support.
- Optional integration with ConEmu hooks and GDB/debugger-related `CreateProcess` and `ContinueDebugEvent` hooks.

## Integration Points

- Provides the implementation for Cygwin console devices such as `/dev/console`, `conin`, `conout`, and `consN` through the fhandler/device tables.
- Updates Cygwin's controlling terminal state with `myself->set_ctty()`, `tcinit()`, `tty_min_state`, `get_ttyp()`, and `get_cttyp()`.
- Bridges Windows input events to POSIX termios, line editing, signal generation, flow control, mouse escape protocols, and application cursor/mouse modes.
- Bridges POSIX writes and terminal escape streams to Windows console output, either by translating to Win32 calls or forwarding to Windows virtual-terminal processing.
- Coordinates with pseudo-console/pty code through pseudo-console handover and `fhandler_pty_slave::close_pseudoconsole()`.
- Integrates with non-Cygwin child processes by switching console modes to native behavior before handing off and restoring Cygwin mode afterward.

## Risks

- Concurrency is delicate. Input/output mutexes, attach mutexes, shared mappings, and the master thread must remain ordered to avoid deadlocks, especially under GDB, ConEmu, pseudo-console, fork, and exec paths.
- The file contains many Windows-version workarounds. Capability probes must stay accurate because the wrong path can break tabs, insert/delete line behavior, alternate screen state, or virtual-terminal input.
- Input record writeback is inherently racy if another process or connector reads console input without taking Cygwin's input mutex.
- Escape parsing is stateful across writes. Truncated multibyte sequences, partial OSC/CSI sequences, and buffered pending output can regress if state reset rules change.
- Shared console ownership and close behavior depend on process liveness and controlling-terminal state. Mistakes can restore the wrong console mode, detach a console still in use, or leave hidden consoles behind.
- Mouse, focus, AltGr/meta, surrogate-pair, and raw keyboard handling all combine Windows-specific event data with POSIX terminal expectations.

## Test and Build Signals

- Build signals include successful compilation against Windows console, GDI, process status, and Cygwin internal tty/fhandler declarations. The large number of class methods means declaration drift in `fhandler.h` or tty structs should fail at compile time.
- Runtime tests should exercise canonical and noncanonical reads, `VMIN`/`VTIME`, signal keys, flow control, `SIGWINCH`, function keys, Alt/meta and AltGr input, mouse modes 1000/1002/1003/1005/1006/1015, focus mode, raw keyboard mode, and read-ahead terminal responses.
- Output tests should cover SGR colors, 256/24-bit color fallback, cursor positioning, clears, scroll regions, insert/delete line and char, alternate screen save/restore, title setting, OSC palette handling, invalid/truncated multibyte writes, line-drawing charset, and virtual-terminal passthrough.
- Lifecycle tests should cover open/close, dup, fork, exec, non-Cygwin child execution, GDB debug launch, pseudo-console handover, ConEmu connector behavior, invisible console allocation, and mode restoration when the owner dies.
