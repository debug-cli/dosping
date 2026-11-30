# DOSping — engineering handbook

For maintainers, contributors and AI agents who change this repository. This is
an engineering report on the tree as of 2026-11-30, on the working branch this
file was written on, not a promise of completeness. If you want "what is
DOSping and how do I run it", read [`README.md`](README.md).

Nothing here is aspirational. Every number was checked against the files with
`wc -lc`, `grep`, a scratch run of the engine, or `git log`, and every check is
reproducible with the commands in [Verifying this document](#verifying-this-document).
If a number here disagrees with the tree, the tree is right.

---

## Hard rules that no section overrides

1. **No invented data, version numbers or counts.** Every number in this file
   (bytes, lines, commands, timeouts, defaults) comes from the tree or `git log`
   at the commit that changed it. Recount; never copy a number forward.
2. **The maintenance rule.** After any change, update `AGENTS.md`, `CHANGELOG.md`
   and the changelog section of `docs/index.html` in the same change. Keeping them
   in sync is part of the change, not a separate chore. (`README.md` has no
   changelog section on this tree; it carries the user-facing guide and must be
   updated when the guide's text goes stale, as it now is for presets and the
   palette count.)
3. **Never claim a feature, test, deployment or workflow that does not exist.**
   No CI, no release automation and no tag workflow exist in this repo (§9).
   A check that "passed" names the command and its output.
4. **The legal disclaimer stays intact.** `README.md` and `config.py:DISCLAIMER`
   both carry: *"FOR PENETRATION TESTING AND EDUCATIONAL PURPOSES ONLY."*
   Unauthorized use against systems you do not own or have permission to test is
   illegal. Never weaken, soften or reword it, and never add instructions for
   unauthorized use.
5. **Never commit a real `config.json` or anything under `logs/`.** Both are
   gitignored; keep it that way (§10).
6. **Never change the app version as a side effect.** A version bump is its own
   reviewed change (§11, *Cut a release*); the version surfaces are listed there.

---

## §0 How to use this document

| If you are… | Read |
|---|---|
| Opening the repo for the first time | §1 mental model, §2 repository map |
| Editing the flood engine | §3, §9, then §11 *Change one flood default* |
| Editing the scanner | §4, §9 |
| Changing config or presets | §5, then §11 *Add one setting* |
| Changing the theme or colours | §6, §10 |
| Changing the settings editor | §5, §6 |
| Touching the event log | §7, §9 |
| Touching the installers | §8 |
| Reviewing a PR | §12 review checklist, §9 |

Anti-slop rules (they govern every section below):

- No invented data, dates or version numbers. A number you did not verify is a
  bug in the document.
- A fix is not "done" until a test or a preview check confirms it. A claim that a
  check passed names the check and the result.
- No filler, placeholder or boilerplate prose. No duplicate sections. No generic
  AI phrasing. Short sentences, active voice.
- No silently dropped features. If a change removes a control or a behaviour, the
  doc says what was removed, why, and what replaces it.
- If a number here disagrees with the tree, the tree is right: fix the document
  in the same change that changed the code.

---

## §1 Mental model

One process. A Textual app owns the terminal and the asyncio loop; engines run as
asyncio tasks inside it; monitors shell out to the system `ping` and probe TCP
ports; a queue-backed writer thread owns the log file.

```text
                         terminal (TTY)
                               |
                               v
+---------------------------------------------------------------+
|  dosping.py -- DOSPingApp (Textual App)                       |
|    SplashScreen -> HomeScreen -> SessionScreen                |
|    SessionScreen holds TabbedContent: tab-N (TestPanel),      |
|    scan-N (ScanSessionPanel), max advanced.max_tabs           |
|                                                               |
|    engines (asyncio tasks)            monitors                 |
|      flooder.Flooder  --------+         _icmp_loop -> ping(1)  |
|      scanner.PortScannerEngine |        _tcp_loop  -> TCP      |
|      scanner.NetworkScanEngine |        probes every 2 s      |
|      (one per tab) ------------+---------+  (3 s in scan tabs)  |
|                                                               |
|    live stats: 1 s timer -> StatsPanel / ScanStatsPanel        |
+---------------------------------------------------------------+
        |                       |                       |
        v                       v                       v
  config.py <-> config.json   eventlog.py -> logs/   theme.py -> THEME
        ^                       ^                    (mutated in place;
        |                       |                     live restyle)
  settings.py (in-app screen or standalone `python settings.py`)
```

Config flow: `config.py` loads `config.json` next to `dosping.py`, repairs and
clamps it, and exposes dotted-key `get`/`set` through a locked singleton
(`get_config()`). `settings.py` edits it, `dosping.py` reads it at startup and at
every action that needs a fresh value, and `Config.save()` writes it atomically
(`.tmp` + `os.replace`). The event-log settings are read once per process by
`eventlog.init()`; `eventlog.reconfigure()` re-reads them after a settings save.

Consequences of this model:

- **Everything is one process.** A blocked UI loop stalls the engines. Long work
  goes through `asyncio.to_thread` (the HTTP health check, GeoIP) or a
  subprocess (`ping`).
- **Engines do not know about the UI.** `flooder.py` and `scanner.py` take
  callbacks and return results; `dosping.py` renders. Keep it that way: any UI
  import inside an engine is a regression.
- **The log is optional and must never break the app.** `eventlog.log_event()`
  is a no-op before `init()` or when `advanced.logging.enabled` is off. Engines
  import it inside `try/except` and continue without it.
- **Theme is a mutated dict, not a CSS constant.** `THEME` is updated in place
  and pushed into CSS variables and pre-rendered markup. Rebinding the name
  breaks every reader (§6, §10).
- **Two hosts share one editor.** The same `SettingsScreen` runs inside
  `dosping.py` and inside the standalone `settings.py` app; changes must work in
  both (§5).
- **Three version-reading surfaces.** `config.APP_VERSION` is the single value
  the disk log header and the app title read; `pyproject.toml` carries the
  packaging version separately, and `docs/index.html` carries a third copy in the
  static HTML. A bump has to touch all of them (§11).

---

## §2 Repository map

22 tracked files before this change, which adds two files and edits one (24
tracked after it). The table below has one row per tracked file, 24 in all.
Sizes and line counts were measured with `wc -lc` on the tree this document ships
with; rerun the block at the end of this document to refresh them.

| Path | Bytes | Lines | Role |
|---|---:|---:|---|
| `dosping.py` | 165,352 | 4,602 | The TUI: app, screens, modals, panels, command palette, entry point |
| `flooder.py` | 13,165 | 332 | Async TCP flood engine (`Flooder`) |
| `scanner.py` | 13,719 | 353 | Port scanner + CIDR network engine (`PortScannerEngine`, `NetworkScanEngine`, `ScanResult`) |
| `config.py` | 23,143 | 575 | `config.json` load/save/repair, defaults, presets API, version constants, `DISCLAIMER` |
| `theme.py` | 8,000 | 221 | Semantic `THEME` dict, two palettes, CSS variables, live restyle |
| `settings.py` | 55,191 | 1,224 | Settings editor: `SettingsScreen` (in-app and standalone) + `SettingsApp` host |
| `eventlog.py` | 21,335 | 586 | Queue-backed structured event log: gate, rotation, retention, folder opener |
| `pyproject.toml` | 506 | 23 | Package metadata, `dosping` console script, `dev` extra (`pytest>=8.0`) |
| `requirements.txt` | 46 | 3 | `textual>=0.40.0`, `rich>=13.0.0`, `requests>=2.28.0` |
| `setup.sh` | 8,004 | 212 | Linux/macOS installer (also safe under `curl \| bash`) |
| `setup.bat` | 7,770 | 221 | Windows installer (CMD/PowerShell) |
| `README.md` | 11,282 | 210 | User guide: install, config, presets, shortcuts; now links this file from the intro |
| `CHANGELOG.md` | 1,445 | 32 | One entry per version; created with this change |
| `AGENTS.md` | this file | this file | Engineering handbook |
| `.gitignore` | 389 | 31 | Ignores `config.json`, `logs/`, venvs, build output, session artifacts |
| `docs/index.html` | 129,232 | 2,881 | Full documentation site, single file; published from Vercel (§10) |
| `tests/__init__.py` | 0 | 0 | Makes `tests` a package so `from tests.conftest import FakeConfig` works |
| `tests/conftest.py` | 2,453 | 63 | `FakeConfig` dummy and the `log_env` fixture (fresh eventlog in `tmp_path`) |
| `tests/test_engines.py` | 2,887 | 90 | 4 tests: error classes, flood aggregate events, stop event, scanner lifecycle |
| `tests/test_format.py` | 2,945 | 81 | 5 tests: line template, header, sanitisation, bool/number rendering, formatters |
| `tests/test_gates.py` | 3,499 | 99 | 6 tests: master toggle, verbosity gates, `log_error` bypass |
| `tests/test_retention.py` | 4,690 | 133 | 5 tests: age and size cleanup, locked files, Clear All, today's file |
| `tests/test_rotation.py` | 2,544 | 64 | 2 tests: size suffix rotation, daily rotation on date change |
| `tests/test_settings_persistence.py` | 3,442 | 104 | 6 tests: logging schema, migration/clamping, version, save-changed-keys, reset |

Tests total 634 lines / 22,460 bytes and 28 test functions. `config.json` and
`logs/` are runtime artifacts, not tracked; `config.json` never exists in a clean
clone until the first save.

---

## §3 Flood engine (`flooder.py`)

`Flooder(target, ports, bots=200, concurrency=50, packet_size=1024, connect_timeout=3.0, conn_delay=0.0, reuse_payload=True, log_interval=25, ..., session_id=None, stats_interval=10.0)`

- **Concurrency model.** One `asyncio.Semaphore(concurrency)` gates every socket.
  `run()` creates one task per bot (`bots` tasks, port picked round-robin from
  `ports`), then `asyncio.gather(..., return_exceptions=True)`. Each bot opens a
  TCP connection with `asyncio.wait_for(asyncio.open_connection(...), connect_timeout)`,
  writes a payload, drains, closes, waits for close.
- **What the UI actually passes.** `TestPanel` builds the flooder from config:
  `concurrency = clamp(attacker.threads, 1, 2048)`, `packet_size = attacker.packet_size`,
  `connect_timeout = advanced.connect_timeout` (not `attacker.connect_timeout`),
  `conn_delay = advanced.conn_delay`, `reuse_payload = advanced.reuse_payload`,
  `log_interval = advanced.log_interval`. See §5 for the two keys that are stored
  but not read.
- **Packet size.** Contract and guardrail is 8–8192 bytes
  (`config.PACKET_MIN/MAX`, clamped on load and validated by the editor). The
  engine clamps its own floor with `max(1, int(packet_size))`.
- **Payload reuse.** With `reuse_payload=True` and `packet_size > 64`, one
  `random.randbytes()` payload is built per run and reused. With reuse off, or a
  packet of 64 bytes or less, a fresh payload is generated per packet. The
  source's "random 1 KiB payload" header comment describes the default only.
- **Per-bot delay.** `conn_delay` sleeps between task launches; the launch loop
  runs before `gather`, so delay lengthens startup, not concurrency.
- **Error classes.** `_error_class()` and the `except` chain both classify:
  `refused` (`ConnectionRefusedError`), `timeout` (`asyncio.TimeoutError`),
  `cancel` (`asyncio.CancelledError`), `dns` (`socket.gaierror`), `other`. The
  first three `flood.error_sample` lines per class are logged at `warn`
  (`eventlog.ERROR_SAMPLE_LIMIT = 3`).
- **Aggregate stats.** `_stats_reporter()` wakes every `stats_interval` (default
  and UI value 10.0 s; the constructor floors it at 1.0 s) and logs `flood.stats`
  only if at least one attempt has finished since `run()` started. `run()`
  cancels the reporter as soon as the last bot returns, so a flood shorter than
  one interval never writes the line. The interval is rendered as
  `interval=10.0s`; `cps` is `connections_per_sec(window=interval)`.
- **Progress.** `on_progress(total, bots)` fires per attempt; a progress-bar markup
  line is emitted every `log_interval` attempts and on the last one.
- **Rate.** `connections_per_sec(window=5.0)` counts completed attempts (hits and
  misses) in the last 5 s and divides by the window.
- **Hardcoded vs config-driven.** Hardcoded: the gather/return-exceptions shape,
  payload rule, progress-bar width (20), 5 s rate window, and the constructor
  default `packet_size=1024` (the docstring calls this "default 1 KiB"; the UI
  passes 512 from config, so the 1 KiB path only exists for direct callers).
  Config-driven: everything listed above.
- **Stop and reset.** `stop()` sets `_stopped`, logs `flood.stopped`, and running
  bots exit at their next check. `run()` does not cancel in-flight sockets, so a
  bot inside a slow connect finishes first. The UI's reset calls `stop_flood()`
  on the old flooder, clears the panels, and constructs a new `Flooder`. Quitting
  or closing a tab calls `TestPanel.cleanup()`: stop flood, kill `ping`, stop the
  stats timer.

Measured on this tree (2026-11-30, scratch script, loopback and TEST-NET):

- `Flooder("127.0.0.1", [1], bots=6, concurrency=3, stats_interval=1.0)` ends in
  about 1 ms with 6 refused errors and no `flood.stats` line, because the run is
  shorter than one interval.
- `Flooder("10.255.255.1", [80], bots=4, concurrency=2, connect_timeout=1.0, stats_interval=1.0)`
  takes 2.00 s, gives 4 timeouts, and writes
  `flood.stats interval=1.0s attempts=2 ok=0 fail=2 cps=0.0 bytes=0B errors=timeout:2`.

---

## §4 Scanner (`scanner.py`)

`PortScannerEngine(host, ports, timeout=0.75, banner_timeout=0.45, concurrency=128, banner_grab=True, session_id=None)`
scans one host. `NetworkScanEngine(subnet, ports, timeout=0.75, banner_timeout=0.45, concurrency=64, host_concurrency=20, banner_grab=True)`
scans a CIDR: one `PortScannerEngine` per host, at most `host_concurrency` hosts
in parallel, offline results dropped.

- **Port specs.** `parse_port_spec("80,443,8000-8010")` returns a sorted unique
  list and rejects ranges outside 1–65535 (`ValueError`). The setup modal also
  accepts CIDR in network mode and IP or hostname in host mode (`config.valid_cidr`,
  `valid_ip`, `valid_hostname`), and warns above 10,000 ports.
- **Timeouts.** Per-port connect timeout is `timeout`; the banner read is bounded
  by `banner_timeout`. On config load both are clamped to 0.05–10 s
  (`config.TIMEOUT_MIN/MAX`); the editor validates against the same range. The
  setup modal only rejects values ≤ 0, so it can launch a scan with 0.01 s and
  write that to `config.json`, where the next load clamps it to 0.05. Its hint
  text says 0.1–5.0 s for connect and 0.1–2.0 s for banner: narrower than the
  code accepts. Reproduced 2026-11-30.
- **Banner grabbing.** If `banner_grab` is off, results are `protocol="unknown"`,
  never `accessible`. If on, `_probe_for_port()` sends a probe for known ports
  (HTTP `GET /`, SMTP `EHLO`, RTSP `OPTIONS`, telnet negotiation; nothing for
  21/22/110/143; a bare CRLF otherwise), reads up to 512 bytes, and cleans the
  text: NULs dropped, first 4 non-empty lines joined with ` | `, cut to 180 chars.
- **Fingerprints.** `_fingerprint_protocol()` maps port and banner to
  `http/https/ssh/ftp/smtp/pop3/imap/rtsp/telnet/unknown`.
  `_fingerprint_device()` maps to `Router/Camera/TV/Phone/Gaming Console/Web Server/Server/Unknown`.
- **States.** `offline` (connect failed), `unknown` protocol (open, no fingerprint),
  `online`, `accessible` (a protocol was fingerprinted). `ScanStatsPanel` counts
  `online`, `accessible` and `offline` separately, so `Total` in the sidebar is
  not the sum of the three.
- **Progress.** `scan.progress` is logged at 10/25/50/75/100 % of checked ports.
  Network mode logs one `scan.started` per host engine (with `session="-"`, because
  only the outer engine is given `session_id`), plus the outer `scan.started` and
  `scan.finished`.
- **Results in the UI.** `PortDisplayer` renders per-port rows with a device icon
  and, in IT mode, the banner. Network scans group by host. The sidebar sums the
  counters. Results also reach the event log as `scan.open_port`, `scan.banner`
  (verbose-only; see the gate list in §7), and `scan.finished`.
- **Connectivity monitor in scan tabs.** `ScanSessionPanel._start_ping()` skips the
  monitor in network mode and probes only the first 8 ports every 3 s in host
  mode. `_update_stats()` passes `refresh_health(0, 0, ...)` for scan tabs, so the
  target-health card always reads HEALTHY there.

Measured on this tree (2026-11-30): scanning `127.0.0.0/30` for port 1 logged the
outer `scan.started`/`scan.finished` and two inner host engines' events; the outer
`scan.finished` line read `hosts_scanned=2 checked=0 open=0`.

---

## §5 Config and presets (`config.py`)

`Config` wraps `config.json` next to `dosping.py` (`CONFIG_PATH`). `get_config()`
returns one shared instance (`threading.Lock`, `RLock` inside). `Config` fields:

| Section | Keys and defaults | Controls |
|---|---|---|
| `theme` | `name` `monochrome-red` \| `monochrome`; `accent` `#ff3333`; `transparent_background` `true` | palette, accent, transparency (§6) |
| `attacker` | `target_ip` `192.0.0.1`; `attack_method` `tcp-flood` \| `slowloris`; `threads` 200 (1–4096); `packet_size` 512 (8–8192); `connect_timeout` 3.0 (0.05–10) | flood defaults; `threads` becomes concurrency |
| `scanner` | `scan_mode` `host` \| `network`; `target` `""`; `ports` `21,22,80,443,554`; `connect_timeout` 0.75; `banner_timeout` 0.45; `concurrency` 128 (1–2048) | scan defaults |
| `presets` | `active` `Medium`; `custom` `{}` | strength presets |
| `ui` | `animation_speed` `slow`\|`normal`\|`fast`; `ascii_effects` `true`; `default_view_mode` `skid`\|`advanced`\|`it` | animation, effects, view mode |
| `advanced.connect_timeout` | 3.0 (0.5–30) | flood connect timeout actually used |
| `advanced.conn_delay` | 0.0 (0–2) | per-bot launch pause |
| `advanced.reuse_payload` | `true` | one payload per run |
| `advanced.log_interval` | 25 (1–500) | flood progress line cadence |
| `advanced.banner_grab` | `true` | scanner banner grab |
| `advanced.confirm_quit` / `confirm_danger` / `toasts` | `true` / `true` / `true` | confirmations and toasts |
| `advanced.flood_log_lines` | 2000 (100–100000) | export buffer cap; the RichLog widget itself is not capped |
| `advanced.timestamped_logs` | `true` | stored, clamped and editable in the editor; nothing outside `config.py` and `settings.py` reads it |
| `advanced.logging` | `enabled` `true`; `level` `normal`; `retention_days` 30; `max_total_mb` 50; `max_file_mb` 5 (1–50, no editor field) | disk event log (§7) |
| `advanced.max_tabs` | 4 (1–8) | concurrent session tabs |
| `advanced.auto_start_session` | `true` | open the setup modal when a session screen mounts |
| `advanced.geoip_lookup` / `geoip_timeout` | `true` / 3.0 | IT-mode GeoIP panel |
| `advanced.block_private_targets` | `false` | refuse private/loopback targets |

**Repair on load (`_migrate`).** Unknown keys are dropped at every level; missing
keys come from defaults. Enumerations fall back to a valid value (bad theme name →
`monochrome-red`, bad verbosity → `normal`, retention not in `(0,1,7,14,30,90)` →
30, storage not in `(0,10,25,50,100,250)` → 50). Numbers are clamped with
`clamp`/`clamp_int`. An unreadable JSON file, an OSError, or a non-dict root
rebuilds from defaults. `ui.default_view_mode` is **not** validated, so a bad value
survives load and save; the app falls back to `advanced` at startup and rewrites
the key at the next view-mode change. `advanced.logging` is a hand-rolled merge:
a partial block keeps its present keys (`{"level": "debug"}` loads enabled, debug,
30 days, 50 MB, 5 MB per file) and a missing block is noted as
`advanced.logging added from defaults` in `migration_notes` and in the
`config.load` log event. The `isinstance` guard at `config.py:320` does not save a
wrong-typed block: `merge()` has already overwritten the default dict in `base`,
the guard re-reads that same overwritten slot, and line 325 raises `TypeError`.

**A crash to know about.** If a section itself is the wrong type, `_migrate`
crashes before its guards run. `{"theme": "x"}`, `{"advanced": 5}`, `{"scanner": []}`,
`{"presets": "x"}` and `{"advanced": {"logging": "garbage"}}` each raise
`TypeError` from `config.py` and the app cannot start. This was reproduced on
this tree on 2026-11-30 (§13). The repair promise holds for bad values, not for
bad types.

**Who writes it.**

- `dosping.py` writes defaults at launch points: the attacker setup modal saves
  `attacker.target_ip` and `attacker.threads` (`bots`, clamped 1–2048); the scanner
  setup modal saves `scanner.target`, `scan_mode`, `connect_timeout`,
  `banner_timeout`, `concurrency`; the view-mode setter saves `ui.default_view_mode`
  on every change; the settings modal saves ASCII effects, animation speed, theme
  and view mode. Quitting does not save.
- `settings.py` validates every visible field, refuses to save on the first error
  (`notify`, screen stays open), then writes each dotted key and calls
  `cfg.save()`, `eventlog.reconfigure(cfg)`, `rebuild_from_config()` and
  `apply_live()`. Untouched cycle buttons echo the value already in config, so
  opening the editor and pressing ESC cannot overwrite saved settings. Ctrl+D
  discards: `reload()`, rebuild theme, close.
- `Config.save()` diffs the last saved snapshot against memory, logs
  `config.save changed_keys=N keys=...`, and writes through `config.json.tmp`.

**Presets.** `BUILTIN_PRESETS` holds six values per level. `set_preset()` builds a
custom preset from six values and clamps each; `delete_preset()` refuses built-ins
and resets `presets.active` to `Medium` if the deleted preset was active;
`apply_preset()` copies five of the six into `attacker`/`scanner`.

| Preset | scanner_threads | scanner_timeout | attacker_threads | attacker_packet_size | banner_timeout | concurrency |
|---|---:|---:|---:|---:|---:|---:|
| Low | 64 | 1.5 s | 50 | 64 B | 1.0 s | 32 |
| Medium | 256 | 0.75 s | 200 | 512 B | 0.45 s | 128 |
| High | 1024 | 0.3 s | 1000 | 1024 B | 0.3 s | 512 |

Things to know before editing presets:

- `scanner_threads` is stored, clamped and never read. `apply_preset()` applies
  `scanner_timeout`, `banner_timeout`, `concurrency`, `attacker_threads` and
  `attacker_packet_size`. The README preset table lists `scanner_threads` as a
  scanner thread count; no scanner consumes it.
- The flood setup modal never applies a preset: `SetupModal` has no strength row
  and takes bots as typed. The scanner modal has one, the *Strength Preset* row
  wired to `ScannerSetupModal._set_strength_preset()`, which fills connect
  timeout, banner timeout and slots from `BUILTIN_PRESETS` only — custom presets
  do not appear there. Its hint reads "applies threads/timeouts below" and marks
  `presets.active`, but no thread field is filled and the active marker does not
  change when you click. (The *Quick Presets* row above it is unrelated: it only
  loads a port list from `PORT_PRESETS`.) The path that applies all five preset
  values is the settings editor's *Apply Preset*.
- `attacker.connect_timeout` (3.0) is edited and saved but the flooder uses
  `advanced.connect_timeout`. Change both or change neither.

**What never reaches the log.** The full `config.json` is never written to the log:
not on load, not on save. Saves log only the count and the dotted names of changed
keys; edits log `settings.changed key=… old=… new=…` per changed field.

---

## §6 Theme and UI

`theme.py` is the only colour authority.

- `build_theme(accent, transparent_background)` returns a 27-key dict:
  `bg, surface, panel, bar_bg, text, text_bright, dim, muted, faint, placeholder,
  disabled, accent, accent_dim, accent_dark, accent_bright, border, border_dim,
  border_faint, title, highlight, ok, on, off, warn, error, art, art_glow`.
  `accent_dim`, `accent_dark` and `accent_bright` are computed from the accent
  (`_shade` 0.35 / 0.65, `_tint` 0.25), so the monochrome palette is pure grey.
  `warn`, `error`, `border`, `title` and `highlight` are accent-derived too.
- **Two palettes.** `theme_palettes()`: `monochrome-red` = `#ff3333` / `#ff5544` /
  `#a02020`; `monochrome` = `#c8c8c8` / `#ffffff` / `#8a8a8a`. Picking a theme in
  the editor resets the accent to that palette's signature colour.
- **Transparency.** `bg`, `surface` and `panel` become the string `transparent`
  when `theme.transparent_background` is on (the default), else `#0a0a0a`,
  `#111111`, `#0e0e0e`. One opaque surface: `bar_bg` = `#1a1a1a`, used by the
  session status bar, home hint bar, panel headers, settings hint bar, modal
  chrome, scrollbars, and the base `Screen` background. Modals and the command
  palette layer on `$bar-bg` at 80–85 %.
- **Constraint.** Textual's registered theme variables must stay solid
  (`background="#0a0a0a"`, `surface`, `panel`, `boost` are hardcoded in
  `theme.textual_theme` and `dosping._make_textual_theme`). A transparent
  variable makes built-in widget colours degenerate. Screen transparency comes
  from `$bg`, not from theme variables.
- **Live restyling.** `rebuild_from_config(cfg)` mutates `THEME` in place;
  `apply_live(app)` registers and activates the `dosping-live` theme and calls
  `refresh_css()`. `dosping.apply_theme_everywhere(app)` adds the extra passes:
  re-snapshot `CLR_*` markup constants (`refresh_palette`), rebuild `LOGO`, repaint
  `KITTScanner` bars and home-tile title colours. Both apps merge `css_vars()`
  into `get_css_variables()`, so stylesheets read `$accent`, `$bg`, `$bar-bg`, …
- **View modes.** `ViewMode.SKID` / `ADVANCED` / `IT`, cycled by `Ctrl+M` and
  selectable in the settings modal and the palette. SKID hides the latency graph
  and the health card, prints a three-line stats block instead of the full one, and
  strips the protocol and latency columns from the port displayer. ADVANCED is the
  default. IT adds GeoIP, the background common-port
  scanner (`PortScannerPanel`, 13 ports, 0.5 s each, once) and banners. Changing
  mode writes `ui.default_view_mode` and saves. The key lives under `ui`, not
  `advanced`; it sets only the initial value, and a saved value outside
  `skid/advanced/it` falls back to ADVANCED at startup.
- **Glitch effects.** `GLITCH_CHARS` feeds the splash reveal (0.40/0.18/random
  probability bands), the "KITT" scanner bar on splash and in test tabs, and the
  home-tile art. `ANIM_SPEED = {"slow": 0.5, "normal": 1.0, "fast": 2.0}` scales
  intervals through `get_anim_interval()`. `ui.ascii_effects` gates them; the
  small home header `DO|||>g  3.7.1` is static (glitch removed in 3.7.0).
- **Key-hint bar.** A persistent bottom bar per screen, rendered from config-aware
  markup at mount and on resume: `home-hints` on Home, `setup-hints` /
  `scan-setup-hints` in the setup modals, `status-bar` in sessions, `hint-bar` in
  the settings editor. `ESC` closes modals and goes back everywhere.
- **Command palette.** `Ctrl+P` opens `CommandPalette`, backed by
  `DOSPingCommandProvider`. The empty query goes to `discover()`, so every command
  is listed on open. **There are 18 DOSping commands** (README.md and
  `docs/index.html` say 17; the tree is right): Switch to Skid Mode, Switch to
  Advanced Mode, Switch to IT Mode, Cycle View Mode, Cheat Sheet, New Test,
  New Scan, Stop Flood, Reset Current Test, Export Log, Clear Flood Log,
  Clear Ping Log, Toggle ICMP Monitor, Toggle TCP Monitor, Close Tab, Open
  Documentation, Open Logs Folder, Open Terminal.

`settings.py` renders the editor: Basic shows Theme (name, accent, transparency),
Attacker (IP, method, threads, packet size), Scanner (mode, target, ports,
timeouts, slots), Presets and UI; `Ctrl+A` reveals the advanced groups (Attack
Engine, Scanner Engine, Logging, Interface, Sessions, Network, Safety, Danger
Zone). The About panel opens from its own button, not a binding. `↑`/`↓`/`Tab`
move focus, `Enter` edits, `ESC` validates, saves and exits, `Ctrl+D` discards.

---

## §7 Event log (`eventlog.py`)

- **Writer.** `log_event()` does a two-compare gate, renders one line, and puts a
  pre-rendered `logging.LogRecord` on a `queue.SimpleQueue`. A `QueueListener`
  daemon thread owns a `_DailyFileHandler`; every record is written and flushed
  immediately. Nothing on the calling thread touches the file. There is no queue
  size cap and no drop-on-full path.
- **Location.** `logs/dosping-YYYY-MM-DD.log` next to `config.json`. Size rotation
  past `advanced.logging.max_file_mb` (default 5) opens the next free suffix:
  `dosping-2026-09-14.1.log`, `.2`, …. Daily rotation reopens on date change.
  A first-line header is written to every new file:
  `# DOSping 3.7.1 "Code Red" log opened <YYYY-MM-DD HH:MM:SS> pid=<pid> level=<level>`
  (captured from a scratch run on 2026-11-30 with `pid=3510`, `level=normal`).
- **Line format.** `_render_line()`: `[YYYY-MM-DD HH:MM:SS.mmm] [LEVEL] [category] [session] event key=value …`,
  level padded to 5 (`DEBUG`, `INFO `, `WARN `, `ERROR`), `session` is `-` when
  unset, booleans render `true`/`false`, values with a space (or empty) are
  quoted, newlines and tabs become `\n`/`\t`, strings truncate at 240 chars plus
  `…`. Real line from this tree:

  ```text
  [2026-11-30 22:48:08.841] [INFO ] [config] [-] config.load path=config.json changed_keys=0 migration_notes="advanced.logging added from defaults"
  ```

- **Categories.** `app`, `config`, `session`, `flood`, `scanner`, `settings`, `ui`,
  `error`.
- **Verbosity.** `minimal` (categories `app`, `error`), `normal` (all categories),
  `verbose` and `debug` (all categories). On top of that, event-name lists gate
  further: always logged are `app.start`, `app.shutdown`, `app.crash` (no code
  emits it today), `error.exception`, the four
  `session.attack_started/finished/stopped`/`session.scan_started` events,
  `scan.started`, `scan.finished` and `config.reset_all`; verbose-only adds
  `session.setup_validated`, `session.monitor_toggled`, `flood.health_check`,
  `scan.banner`, `settings.theme_changed`, `ui.export_log`; debug-only adds
  `ui.geoip_result`, `flood.latency_sample`, `ui.queue_diagnostics` (the last two
  are never emitted by the code). `log_error()` bypasses the gate and honours only
  the master toggle.
- **Coverage.** Startup/shutdown (version, Python, OS, terminal size), config
  load/save/reset, tab open/close, setup opened/validated/rejected/cancelled,
  attack started/stopped/finished, flood worker spawn, aggregate stats and sampled
  errors, scan start/progress/open-port/banner/finish, settings changed
  (old → new), preset applied/created/deleted, factory reset, log-folder open and
  export, exceptions from panels, workers, asyncio and threads.
- **Retention.** `run_retention()` runs once per process in a daemon thread at
  `init()`. Age pass deletes files whose name date is older than
  `retention_days` (0 = never); size pass deletes oldest files until the folder is
  at or under `max_total_mb` (0 = unlimited). Today's file is never deleted, and a
  locked file (Windows) is skipped and retried next launch. *Clear All Logs* calls
  `run_retention(force_all=True)`: everything except today's file, behind the
  *Confirm Dangerous* dialog.
- **Privacy.** Targets, ports and banners are logged (truncated, sanitized). The
  full `config.json` and payload bytes never are. `advanced.logging.enabled = off`
  disables all disk writes; no file is opened.
- **Contract of a first run.** `main()` in `dosping.py` and `settings.py` calls
  `eventlog.init(get_config(), ...)` before the app starts. `run_test()` or any
  other host that skips `main()` produces no log at all.

---

## §8 Installers

Both scripts are five steps: check Python ≥ 3.12, create `.venv`, `pip install -e .`,
register the `dosping` command, launch. Both auto-clone the repo (`git clone --depth 1`)
when `requirements.txt` is not in the working directory, which is what makes
`curl | bash` and `irm … | .\setup.bat` work.

| | `setup.sh` (Linux/macOS) | `setup.bat` (Windows) |
|---|---|---|
| Python probe | first of `python3`, `python`, `python3.13`, `python3.12`, `python3.11`, `python3.10`, then version check | `py`, then `python`; parses the version and requires 3.12+ |
| Venv | `.venv`, recreated if the interpreter is broken; `--reinstall` removes it first | `.venv`, same sanity/repair; `--reinstall` removes it first |
| Install | upgrades pip (a failure only warns), `pip install -e .`, then `python -c "import dosping"` | same, imports check after install |
| Command | symlink `.venv/bin/dosping` into `~/.local/bin`, else `/usr/local/bin` if writable; warns when the directory is not on `PATH` | copies `dosping.exe` to `%LOCALAPPDATA%\dosping\bin`, appends it to the user `PATH` with `setx`, warns to open a new terminal |
| Options | `--no-run`, `--reinstall`, `-h`/`--help` | `--no-run`, `--reinstall`, `-h`/`--help` (one option per run) |
| Launch | `script -qec .venv/bin/dosping` when stdin is not a TTY, else `.venv/bin/dosping` | `.venv\Scripts\dosping.exe`, falls back to `python dosping.py` |

README paths: `curl -fsSL …/main/setup.sh | bash` (plus Ubuntu/Debian, Arch and
Termux one-liners that install git and Python first), PowerShell
`irm …/setup.bat -OutFile setup.bat; .\setup.bat`, CMD `git clone … && cd dosping && setup.bat`,
and the manual install (`git clone`, `python3 -m venv .venv`,
`.venv/bin/pip install -e .`, `.venv/bin/dosping`). The installers do not install
Python and do not touch `config.json`.

---

## §9 Testing and verification

Run on every change:

```bash
python3 -m py_compile dosping.py flooder.py scanner.py config.py theme.py settings.py eventlog.py tests/*.py
python3 -m pytest tests -q          # needs the dev extra: pip install -e '.[dev]'
git diff --check
```

`pytest` is the only runner; there is no CI, no `Makefile`, no `tox` and no
GitHub workflow in this repo. `pyproject.toml` declares the `dev` extra
(`pytest>=8.0`). Results on this tree (2026-11-30), 28 collected tests:

| Command | Result |
|---|---|
| `python3 -m py_compile` on the 7 modules and 7 `.py` files under `tests/` | exit 0 |
| `python3 -m pytest tests -q` | 26 passed, 2 failed |
| `git diff --check` | clean |

The two failures are real and predate this change:

- `test_engines.py::test_flooder_emits_aggregates_not_per_packet` failed 12 of
  12 standalone runs on 2026-11-30. The test gives six loopback attempts that
  finish in about 1 ms against a 1.0 s stats interval; `_stats_reporter()` sleeps
  the full interval, and `run()` cancels it on completion, so no `flood.stats`
  line can exist. The engine's behaviour is correct; the test asks for an
  aggregate that cannot be produced in the time it allows.
- `test_retention.py::test_age_pass_deletes_old_keeps_recent` failed 9 of 12
  standalone runs on the same day. `eventlog.init()` starts the startup retention
  pass in a daemon thread; when that thread runs after the test has set
  `retention_days = 7` and created the 30-day-old file, it deletes the file and
  the test's own `run_retention()` call returns `(0, 0)`.

Across 15 full-suite runs on 2026-11-30, 12 showed both failures (`2 failed,
26 passed`) and 3 showed the flooder failure alone (`1 failed, 27 passed`). The
retention test is the only variable; the flooder test never passed. Neither
failure is caused by a documentation change; both reproduce on the base commit.

Do not mark either test passing without a fix. If you fix one, say which and show
the run.

Manual smoke check (needed for anything the unit tests cannot see). Run it in a
scratch copy so the working tree stays clean, and pass the config through
`eventlog.init()` as `main()` does:

```bash
python3 -m pytest tests -q                      # baseline above
cp -r . /tmp/dosping-smoke && cd /tmp/dosping-smoke
python3 -c "import config, eventlog; eventlog.init(config.get_config(), version=config.APP_VERSION, codename=config.APP_CODENAME)"   # then drive the app
```

Drive the app with Textual's `run_test()` pilot (works headless) or a real
terminal. On 2026-11-30 the pilot reached: SplashScreen, HomeScreen, the settings
modal, the cheat sheet, the command palette, a SessionScreen, and an attack tab
against a loopback listener; the attack logged `flood.workers_spawned`,
`session.attack_finished … ok=30 fail=0 success_rate=100.0%` and closed with
`session.tab_closed`. A scan tab against loopback logged `scan.started`,
`scan.progress`, `scan.finished`. A real launch also needs a TTY and a terminal
with transparency for the full effect.

Report each result in the change note, e.g. "py_compile exit 0; pytest 26 passed,
2 known failures; pilot smoke reached 6 screens".

---

## §10 Traps

- **Editing `config.json` by hand while the app runs.** The shared `Config` holds
  memory; the next save overwrites your edit. Close the app, edit, relaunch.
- **A wrong-typed section crashes startup.** `{"theme": "x"}` or
  `{"advanced": {"logging": "x"}}` raises `TypeError` from `_migrate` (reproduced
  2026-11-30). Repair handles bad values; delete the file to recover from a bad
  type.
- **Committing `config.json` or `logs/`.** Both are gitignored. Do not add them, do
  not paste log lines with real targets into docs.
- **Hardcoding a background colour.** Every surface must come from `THEME` /
  `css_vars()`. A literal `#0a0a0a` on a screen breaks transparency; a transparent
  theme *variable* breaks built-in widgets. The base `Screen` must stay solid
  `$bar-bg` (Textual recursion otherwise).
- **Rebinding `THEME`.** `CLR_*`, the logo and every widget read the module dict.
  Mutate it (`rebuild_from_config`) and re-apply (`apply_live`,
  `apply_theme_everywhere`).
- **Changing flood defaults without the README preset table.** The README table
  and `BUILTIN_PRESETS` must agree; the table also lists `scanner_threads`, which
  nothing consumes.
- **Assuming the docs site rebuilds itself.** `docs/index.html` is static. The
  Vercel project `dosping-docs` (root directory `docs`, production branch `main`)
  redeploys on push to `main`; verified through the Vercel API on 2026-11-30, not
  by a local build. Editing the file in a branch changes nothing live until it
  merges.
- **Assuming `python3` is ≥ 3.12.** `py_compile` can pass on 3.11 (it did here:
  3.11.2) while `requires-python = ">=3.12"` and `random.randbytes` need 3.12+.
  Check `python3 --version` before trusting a green compile.
- **Trusting one green test run.** Two tests are flaky or failing on this tree
  (§9). Run the suite at least twice before calling it green.
- **Adding a feature that needs a log line.** `eventlog` gates by event name as
  well as category; a new event under a normal category still needs to be in
  `_ALWAYS_EVENTS`/`_VERBOSE_ONLY_EVENTS`/`_DEBUG_ONLY_EVENTS` or it will be
  filtered by name.

---

## §11 Playbooks

**Change one flood default**

1. Edit the value in `config.py` (`_default_config()`, and the clamp in
   `_migrate()` if the range changes).
2. If it belongs to a strength preset, edit `BUILTIN_PRESETS` and the README
   preset table.
3. If the setup modal shows it, edit the modal default.
4. Run §9; run the pilot smoke and confirm the new value in the flood log header
   (`Concurrency`, `Packet size` lines) and in `flood.workers_spawned`.
5. Update `AGENTS.md` (§3, §5), `README.md`, `CHANGELOG.md`.

**Add one setting**

1. `config.py`: add the key and default to `_default_config()`, repair/clamp it in
   `_migrate()`.
2. `settings.py`: add a `FieldLabel` + `Input` (or `_choice_btn`) row in the right
   section, add it to `_validate_and_collect()` and, if it is in the advanced
   block, `_reload_all_inputs()`.
3. `dosping.py`: read it where it matters with `get_config().get("dotted.key", default)`.
4. Test it: reload a config without the key (default appears) and with a bad value
   (clamped). Add a test only if behaviour is testable without a TUI.
5. Update `AGENTS.md` §5, `README.md`, `CHANGELOG.md`.

**Add one command to the palette**

1. `dosping.py`, `DOSPingCommandProvider._iter_commands()`: yield
   `(name, help_text, callback)`; add an `async def _callback()` next to the
   others.
2. Keep it safe when no session is open (`_get_panel()` returns `None`).
3. Verify with `Ctrl+P` in the pilot and recount the list (§6).
4. Update `AGENTS.md` §6, `README.md`, `CHANGELOG.md`.

**Change the theme**

1. `theme.py`: palette, `build_theme()` keys, or `css_vars()`. Colours only from
   the palette; no literals in `dosping.py`/`settings.py`.
2. Re-run the app and switch themes live from the settings modal and the editor;
   confirm borders, warnings, errors and the bar follow, and that a transparent
   background still shows the terminal.
3. Update `AGENTS.md` §6, `README.md`, `CHANGELOG.md`.

**Cut a release** (release dates and codenames come from the maintainer; never
guess)

1. Find every version location. `grep -rc '3\.7\.1' --include='*.py'
   --include='*.toml' --include='*.sh' --include='*.bat' --include='*.html' .`
   gives 42 hits in 16 files:

   | File | Hits | Where |
   |---|---:|---|
   | `docs/index.html` | 12 | `<title>`, `logo-ver`, ASCII banner, two version-table rows, sample log line, four prose mentions, two changelog lines |
   | `dosping.py` | 5 | header comment, home header title, app docstring, `SUB_TITLE`, asyncio routing comment |
   | `config.py` | 4 | header comment, `APP_VERSION`, and two "v3.7.1" section comments |
   | `setup.bat` | 4 | `title`, header comment, banner, closing banner |
   | `tests/test_settings_persistence.py` | 3 | one `APP_VERSION` assertion, two `eventlog.init(version=…)` calls |
   | `tests/test_rotation.py` | 2 | two `eventlog.init(version=…)` calls |
   | `setup.sh` | 2 | header comment, banner |
   | `settings.py` | 2 | header comment, logging section comment |
   | `pyproject.toml`, `eventlog.py`, `flooder.py`, `scanner.py`, `theme.py`, `tests/conftest.py`, `tests/test_format.py`, `tests/test_gates.py` | 1 each | header comment or version constant |

   `AGENTS.md` holds 7 mentions of `3.7.1` in prose; they describe the current
   release and need no edit until the next bump. Update every hit that is a
   version string and no other. README.md has 1 hit (line 125, "DOSping 3.7.1
   keeps a structured event log"), which the `.md` extension keeps out of the
   grep above.
2. `CHANGELOG.md`: one new entry at the top with the date.
3. `README.md`: any changelog-style prose it carries (it has no changelog
   section) plus changed counts, presets and options.
4. `AGENTS.md`: §2 counts, §5 defaults, anything the release changed.
5. `docs/index.html`: `<title>`, `logo-ver`, version table rows and a changelog
   row.
6. Run §9 fully, including the pilot smoke against a loopback target.
7. Commit all of it together. No tag and no release workflow exist; the Vercel
   docs deploy follows a push to `main`.

---

## §12 Review checklist

- [ ] `python3 -m py_compile` on every `.py` file exits 0 (on Python 3.12+).
- [ ] `python3 -m pytest tests -q` run twice; any failure named, explained, and
      either fixed or recorded as pre-existing.
- [ ] Manual smoke done for UI changes, in a scratch copy; result in the change
      note.
- [ ] `git diff --check` clean.
- [ ] `AGENTS.md`, `CHANGELOG.md` and the `docs/index.html` changelog updated in
      this same change; `README.md` updated if the guide's text or counts moved.
- [ ] No invented numbers; every changed count re-checked with `wc -lc`/`grep`.
- [ ] No real `config.json` and no `logs/` file committed.
- [ ] Disclaimer intact in `README.md` and `config.py`; nothing added that
      explains how to attack systems without permission.
- [ ] Removed controls or behaviours described with what replaced them.

---

## §13 Open questions

Each item below was checked against the tree on 2026-11-30 and could not be
resolved from it. None is answered by guessing.

1. **Do two failing tests block a merge?** The suite fails 1–2 tests on every run
   (§9). No CI exists to enforce any threshold and no branch protection is visible
   from here. What is the required bar?
2. **Is `flood.stats` reachable in normal use?** It only appears when a flood
   outlives one 10 s interval. README.md and `docs/index.html` present it as the
   normal aggregate line. Short floods, which the README's own loopback example
   produces, write none.
3. **Commit history.** The base of this document is a clone with one commit
   (`git rev-list --all --count` = 1 on `main`, tag list empty): `b6b845c`, "Revise README
   for DOSping 3.7.1 release", 2026-09-15. The docs site's changelog dates 3.7.1
   "Code Red" 2026-09-14 and 3.7.0 2026-09-13. Where are the earlier commits?
   Nothing in the tree answers this. The tag refs named in an earlier check
   (`v3.5-flame-starter`, `v3.7.0-code-red`, `v3.7.1`) appear in the remote's ref
   advertisement, yet `git tag -l` lists none locally; treat tag-based release
   notes as unverified.
4. **`attacker.attack_method`.** `slowloris` is offered by the editor
   (`METHOD_CHOICES`) and survives a config round-trip (set, save, reload — checked
   2026-11-30), but no flooder mode reads it; `flooder.py` implements only
   connect-flood. Was a Slowloris engine planned, removed, or is the setting inert?
5. **`advanced.max_file_mb`.** Accepted 1–50 and honoured by the engine; a value
   of 12 set programmatically survives a save and reload. The settings editor has
   no field for it, so through the UI it is fixed at the default 5. Is that
   intended?
6. **`advanced.timestamped_logs`.** Stored, clamped and editable; nothing outside
   `config.py` and `settings.py` reads it, and the in-app log has no timestamp
   prefix. Was the prefix removed, or never wired?
7. **`scanner_threads` in presets.** Stored and clamped, read by nothing, yet the
   README preset table presents it as the scanner thread count. Which value should
   the table show?
8. **Clicking a strength preset in the scanner modal changes no state.** The
   click only fills three input fields. The `*` marker and the "Active: …"
   hint are rendered from `presets.active` at compose time, and the modal writes
   only `scanner.*` keys on launch (§5), so after clicking *High* the header can
   still read "Active: Medium — applies threads/timeouts below". The next launch
   also starts in the old active preset, not the one clicked. Is the click meant
   to set `presets.active`?
9. **Settings placement conflict.** README.md says the Logging section is in
   *Advanced* and lists *Delete Logs After* as "1–90 days"; the editor offers
   *never, 1, 7, 14, 30, 90 days*. The code is the authority; the README text is
   stale.
10. **`docs/index.html` freshness.** 12 occurrences of `3.7.1`, but no build step
   and no source other than the file itself. Whether the live site matches this
   file was not checked page by page; the Vercel production deployment built from
   `b6b845c` was confirmed through the API.
11. **`setup.sh` vs Python `requires-python`.** `pyproject.toml` requires 3.12+,
    `setup.sh` accepts 3.12+, but this environment's 3.11.2 runs `py_compile` and
    most of the pytest suite. Which interpreter does the maintainer actually
    support for tests?

---

## Verifying this document

```bash
git rev-parse HEAD                # this file's commit; b6b845c is the base it was written on
git rev-list --all --count        # 2 on this branch (b6b845c + this file's commit); 1 on main
wc -lc dosping.py flooder.py scanner.py config.py theme.py settings.py eventlog.py
#   4602 165352 dosping.py
#    332  13165 flooder.py
#    353  13719 scanner.py
#    575  23143 config.py
#    221   8000 theme.py
#   1224  55191 settings.py
#    586  21335 eventlog.py
wc -lc README.md CHANGELOG.md pyproject.toml requirements.txt setup.sh setup.bat docs/index.html .gitignore
#    210 11282 README.md
#     32  1445 CHANGELOG.md
#     23   506 pyproject.toml
#      3    46 requirements.txt
#    212  8004 setup.sh
#    221  7770 setup.bat
#   2881 129232 docs/index.html
#     31   389 .gitignore
wc -lc tests/*.py                 # 634 22460 total
grep -h "def test_" tests/*.py | wc -l            # 28
grep -ro '3\.7\.1' --include='*.py' --include='*.toml' --include='*.sh' --include='*.bat' --include='*.html' . | wc -l   # 42
grep -n "Switch to Skid Mode" dosping.py         # one hit; count the palette by reading _iter_commands
python3 -m py_compile dosping.py flooder.py scanner.py config.py theme.py settings.py eventlog.py tests/*.py
python3 -m pytest tests -q         # 28 collected: 26 pass, 2 fail (§9)
git diff --check                   # clean
```

If a number here disagrees with the tree, the tree is right.
