# module_udp

Опциональный модуль UDP-обнаружения и телеметрии для [EspModular-Core](https://github.com/Arcanum753/EspModular-Core): broadcast/unicast-посылки, ответ на запросы по ключевому слову и контроль доступности сервера.
/ Optional UDP broadcast discovery and telemetry module for EspModular-Core: broadcast/unicast sends, keyword-based replies and server availability tracking.

## Features

- UDP broadcast discovery and telemetry; configurable TX/RX ports and keyword.
- Automatic reply to broadcast requests matching the keyword; server availability tracking with broadcast fallback after missed packets.
- Default ports: `udpPortTx = 40000`, `udpPortRx = 40001`; default timeout `5` min.
- Global `busy` aware: periodic broadcast and automatic replies are skipped while busy; manual send/test/apply operations reject `Busy: <owner>`.
- Socket lifecycle is tied to Wi-Fi: `startSocket()` on connect, `stop()` on disconnect; `applyConfig()` reopens sockets without reboot.
- Platforms: ESP8266 and ESP32.
- Environment examples: `esp32-udp`, `esp8266-udp`.

## Resources (`core_state`)

Does not publish `core_state` resources.

## Configuration

`/config_udp.json`:

| Field | Description |
|---|---|
| `udpPortTx` | Broadcast/unicast send port (default `40000`) |
| `udpPortRx` | Receive port (default `40001`, must differ from TX) |
| `udpTimeOut` | Server timeout, minutes (`0` = disabled) |
| `udpkeyword` | Device identification keyword (1..63 printable chars) |
| `udpPowerOn` | Send power-on announcement |
| `udpResponse` | Automatically answer broadcast requests |
| `udpMissLimit` | Missed responses before broadcast fallback (1..10) |

## Web & Terminal

Web page: `udp.html` (`web/_menu.html`).

HTTP endpoints:

- `POST /udp.html` — save form and apply config;
- `GET /udp/info` — CVT: configuration/status (used by the page);
- `GET /udp/status` — server link status;
- `GET /udp/test` — send JSON telemetry test packet;
- `GET /udp/ver` — module version.

Terminal command `udp` (`udp help`):

| Subcommand | Network | Purpose |
|---|---|---|
| `udp show` | no | Show config, socket state, server mode/status |
| `udp status` | no | Server online/IP/last contact/missed count |
| `udp test` | yes | Broadcast JSON telemetry on `udpPortTx` |
| `udp send <text>` | yes | Broadcast arbitrary text (1..1023 bytes) |
| `udp set <field> <value>` | no | RAM-only change: `porttx`, `portrx`, `timeout`, `keyword`, `poweron`, `response`, `misslimit` |
| `udp apply` | yes | Reopen socket with current config |
| `udp save` | no | Save `/config_udp.json` |
| `udp stop` | no | Close socket until next connect/reboot |
| `udp help` | — | Help |

## Installation

1. Clone this repository into `src/module_udp` (or run `python python/fetch_modules.py --env esp32-udp`).
2. Add `+<module_udp/>` to the target env `src_filter`.
3. Add `src/module_udp/module_udp.ini` to `extra_configs` in `platformio.ini`.
4. Build the env; the module is registered via `[registry]`.

```bash
pio run -e esp32-udp
pio run -e esp8266-udp
```

See [`AGENTS.md`](AGENTS.md) for details and terminal rules.

## License / Лицензия

[MIT License](LICENSE) — распространяется в виде **«как есть» (as-is)** без гарантий и ответственности автора. При использовании в производных проектах приветствуется ссылка на репозиторий и автора: **Фарсиев Ш. А. (псевдоним — Самуил Германович Арканум, [Arcanum753](https://github.com/Arcanum753))**.
