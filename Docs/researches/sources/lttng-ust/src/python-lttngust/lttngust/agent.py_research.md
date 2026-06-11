# Research: sources/lttng-ust/src/python-lttngust/lttngust/agent.py

Source group: `group-007376-c307a187d43b`
Grouped report: `Docs/researches/groups/group-007376-c307a187d43b_research.md`

## `sources/lttng-ust/src/python-lttngust/lttngust/agent.py`
Purpose: Python logging agent that connects to LTTng session daemons, registers itself, and toggles a logging handler based on remote commands. Important symbols/config: `_TcpClient`, protocol version `_PROTO_MAJOR/_MINOR`, env-driven `_REG_TIMEOUT` and `_RETRY_REG_DELAY`, `_init_threads`, `_get_port_from_file`, `_get_ust_app_path`; deps: `logging`, `socket`, `threading`, package modules `cmd`, `loghandler`, `compat`, `debug`. Integration role: runtime bridge between Python `logging` and LTTng control plane, with separate daemon threads for app/system/user session daemons; risk/study note: `recv()` assumes full header/payload arrival in one call, `_get_port_from_file` uses `or` and effectively accepts any integer, and import-time initialization plus infinite reconnect loops are the main robustness points to inspect.
