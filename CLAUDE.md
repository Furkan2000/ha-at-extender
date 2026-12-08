# AT-Extender Home Assistant add-on — project notes

Handoff from a previous Claude session (2026-10-18/19). The user (Furkan) writes German; answer in German.

## Goal
Run the ALDI TALK "AT-Extender" bot (auto top-up of 1 GB data when < 1 GB is left) as a
**local Home Assistant add-on**, with HA entities via MQTT.

Origin: https://github.com/G-Chalupa/AT-Extender (v1.2.2, Python + Playwright). Its upstream
https://github.com/Dinobeiser/AT-Extender currently has an EMPTY `at-extender.py` (v1.2.3), so the
original auto-update would overwrite the script with nothing → auto-update was removed entirely.

Note: ALDI TALK's terms (Leistungsbeschreibung 10.3 g) forbid automation; the user knows this.

## Environment
- Mini-PC with Proxmox → Home Assistant OS VM, local IP **192.168.50.116** (domain 270700.xyz)
- Add-ons in use: Advanced SSH & Web Terminal, Samba share, Mosquitto broker (+ MQTT integration)
- Windows PC maps Samba shares: H: config, I: addons, J: share, K: backup
- Repo layout: `repository.yaml` + `at_extender/` (the add-on).
- Since 2026-10-19 the add-on is installed **from this GitHub repo** (added as add-on repository in HA),
  slug **`72298cf0_at_extender`**. The old local copy (`local_at_extender`, /addons/at_extender) is uninstalled.
- Working clone for Claude Code: **/share/at_extender_src** (the Claude Code add-on cannot see /addons).
  Push auth: repo-local credential helper reads a fine-grained token from /homeassistant/.claudecode/github_token
  (persists across Claude Code add-on restarts; `gh auth login` does not).

## Files
- `config.yaml` — add-on manifest (version **1.0.2**, arch amd64/aarch64, `services: mqtt:want`, `map: share:rw`).
  Options: rufnummer, passwort, schwelle_gb (1.0), automatisch_nachbuchen, intervall_modus
  (smart|fest|zufall), intervall_fest/min/max, telegram_aktiv/bot_token/chat_id, log_level.
- `Dockerfile` — `python:3.12-slim-bookworm` (NOT Alpine; Playwright needs glibc),
  playwright==1.64.0 + chromium, paho-mqtt==2.1.0, requests.
- `run.py` — everything: options from /data/options.json, state in /data/state.json,
  cookies in /data/cookies.json, MQTT discovery, Playwright logic, main loop.
- `translations/de.yaml`, `en.yaml`, `DOCS.md` (user docs incl. example notify automation).

## How run.py works
1. Open dashboard https://www.alditalk-kundenportal.de/portal/auth/uebersicht/ with saved cookies.
2. If redirected to login (https://login.alditalk-kundenbetreuung.de/signin/XUI/#login/):
   fill `#input-5` (number) / `#input-6` (password), `click_login_button()` tries role/text/
   one-button/old class/submit, finally Enter in password field. Login now WORKS.
3. `get_datenvolumen()` iterates all `one-usage-meter`, parses `one-heading` ("16,5 GB" / "812 MB"),
   picks the meter that contains the +1 GB button (`one-button[slot="action"]:has(one-icon[name="plus"])`),
   else label `Inland`/`Inland & EU`, else first. Returns (gb, meter_locator).
   Portal DOM (Oct 2026): `one-usage-meter > one-stack > [one-text "Noch", one-heading "16,5 GB",
   one-text "von 25 GB"]`, `one-button[slot=footer]` = label ("Inland", "Roaming EU", "Inland & EU"),
   `one-button[slot=action][circle]` = +1 GB. The +1 GB button is ALWAYS visible (greyed when ≥1 GB),
   so only the threshold check prevents clicking.
4. If gb < schwelle and auto top-up on: click plus in that meter, click a confirmation button if one
   appears ("Jetzt nachbuchen"/"Nachbuchen"/"Bestätigen"/"Ja" — unverified, never seen yet),
   reload and re-read volume → status `nachgebucht` or `nachgebucht_unbestaetigt`.
5. On failure: `save_debug()` writes screenshot + HTML to **/share/at_extender/** (keeps last 10 pairs).
6. 3 attempts per run; interval by mode (smart: ≥10 GB 60–90 min … just above threshold 1–1.5 min).
   MQTT button can wake the loop early.

## MQTT / HA entities (device "ALDI TALK …<last 4 digits>")
Topics under `at_extender/<last4>/`: `state` (JSON: gb, status, meldung, last_check, last_topup,
next_check, auto_topup), `availability`, `check/set`, `auto/set`.
Entities: sensor.aldi_talk_datenvolumen, _status (attr meldung), _letzte_pruefung,
_letzte_nachbuchung, _naechste_pruefung, button.aldi_talk_jetzt_pruefen,
switch.aldi_talk_automatisch_nachbuchen. Broker credentials come from Supervisor
(`http://supervisor/services/mqtt` with SUPERVISOR_TOKEN).

## History / status
- 1.0.0: initial add-on. Error "Login-Button nicht gefunden" (upstream used get_by_text("Anmelden").first,
  which hit a hidden element).
- 1.0.1: robust login + debug dumps → login OK; then "Datenvolumen nicht gefunden"
  (portal replaced `one-group` with `one-stack`).
- 1.0.2: new meter parsing, tested locally against the user's real portal HTML (reads 16.5 GB,
  simulated 812 MB → clicks plus). **Confirmed working on HA** (2026-10-19: login OK, reads 11.90 GB).
- 1.1.0: Telegram message after every check (option `telegram_jede_pruefung`), Telegram menu (any text →
  inline buttons Start/Stopp/Jetzt prüfen, only from `telegram_chat_id`, long-polling thread `TelegramBot`,
  offset in state.json `tg_offset`), pause state `STATE["paused"]` (persists), HA switch
  `switch.aldi_talk_ueberwachung` (topic `monitor/set`), status `gestoppt`. Add-on bot is a different bot than
  HA's own telegram_bot integration (polling) — don't share tokens or getUpdates will 409.
- 1.2.0: inline menu replaced by a persistent reply keyboard (`keyboard()`, `is_persistent`), attached to
  every bot message; buttons arrive as plain text (BTN_START/BTN_STOP/BTN_CHECK/BTN_STATUS). No callback_query anymore.
- 1.3.0: early top-up. Between schwelle_gb and `nachbuchen_versuch_gb` (default 2.0) `plus_state()` reads the
  +1 GB button; greyed = style rgb(212,212,212) / `inverse` attr / child color="muted" / disabled (seen Oct 2026 at
  14.9 GB). Active → save_debug("frueh-nachbuchen") + click; no effect → status ok, 15 min cooldown
  (`STATE["frueh_klick_ts"]`), last_topup restored. Below schwelle: clicks regardless (old behavior).
  **Unverified:** what the ENABLED button looks like — check the first frueh-nachbuchen dump / log line
  "+1-GB-Knopf ..." when volume drops under 2 GB and adjust plus_state() if it is misdetected.

- 1.4.0: maintenance detection. `wartung_text()` checks HTTP 503 (status from `goto()`, stored as
  `page._at_status`) and keywords (`WARTUNG_RE`: Wartung/Wartungsarbeiten/vorübergehend nicht/derzeit nicht
  verfügbar/maintenance …) on dashboard, login page and when reading the volume fails → raises `Wartung`,
  status `wartung` (no 3x retry). `STATE["wartung_seit"]` set once; Telegram only on start (🛠 with the portal's
  text) and end (✅), or on a manual check; interval 15–20 min while in maintenance; one debug dump "wartung".
  Real page seen 2026-11-03 (after login submit, dumped as *-nach-login.*): title "Wartungsarbeiten",
  assets from maintenance.o9.de, h1 "Wir führen gerade Wartungsarbeiten durch.", HTTP 200.
- 1.4.1: `wartung_text()` only decides on HTTP 503, maintenance.o9.de in URL/HTML, or WARTUNG_RE in
  title/h1-h3 — not the whole body, so a maintenance notice on the normal dashboard can't block top-ups.
- 1.5.0 (2026-12-08): incident 08.12. — from 04:45 every minute "Login-Formular nicht gefunden" (smart interval
  ~1 GB → login every minute), 04:59 "BrowserContext.new_page: Target crashed", then the main loop hung forever
  (no check at 05:00, Telegram "Jetzt prüfen" only answered "Prüfung läuft").
  Fixes: `run_check()` runs `check_once()` in a **spawn** child process (`_check_worker`, own process group via
  `os.setsid()`), timeout `CHECK_TIMEOUT` = 240 s → `killpg(SIGKILL)` kills child + all Chromium processes, loop
  continues (status fehler, art "timeout"). Child gets a STATE snapshot and returns only changes to `WORKER_KEYS`
  (last_gb, last_check, last_topup, frueh_klick_ts, knopf_dump); the child never writes state.json (`IST_KIND`).
  `init: true` in config.yaml (tini as PID 1 reaps killed Chromium zombies). Playwright default timeouts 30/45 s.
  Login: `LoginFehler`/`Sperre` exceptions; login errors are not retried 3x per run; `STATE["login_fehler"]`
  counts runs in a row, from 3 (`LOGIN_BACKOFF_AB`) the interval is 15–30 min (`LOGIN_BACKOFF`), reset after a
  successful check; manual check still works immediately. `finde_login_felder()`: #input-5/#input-6, else
  visible input[type=password] + tel/username/name-match field or the visible text field before it.
  When the form is missing: `pruefe_wartung(page, ganze_seite=True)` (maintenance text anywhere in body) and
  `sperre_text()` (captcha/recaptcha/turnstile/"zu viele Versuche"/Access denied/HTTP 403/429) → `Sperre`
  → backoff immediately. Tested locally: timeout/crash/login results, process cleanup, field finder on dummy pages.
  **Cause confirmed:** all 10 dumps 04:49–04:58 (`*-login-formular.html`, 121 bytes) were nginx
  "502 Bad Gateway" from the ALDI login server — a server outage, not captcha/layout change. 1.4.1 only
  checked HTTP 503. Now `wartung_text()` treats HTTP 500/502/503/504 (`STOERUNG_STATUS`) or an error-page title
  (`STOERUNG_RE`: 502/Bad Gateway/Gateway Time-out/Service Unavailable/Internal Server Error) as `Wartung`
  ("Server-Störung beim ALDI-Portal (…)") → 15–20 min interval, Telegram only at start/end.
  Reading dumps remotely: File editor is restricted to /homeassistant; copy via the SSH web terminal to a temp
  folder under /homeassistant, read with the configurator API (`api/file?filename=`), then delete it.
- 1.5.1 (2026-12-08): user often hit 0 GB. Log 12:26→12:32: 2.00 → 0.21 GB in 5.3 min (~45 Mbit/s, full
  speed of tariff S) while the smart interval at 2 GB was 311 s; 12:33 0.00 GB. Fix: consumption-rate based
  interval. check_once() stores `messung` [ts, gb] (before a click) and `messung_nach` (after top-up) →
  `update_rate()` in the main loop computes GB/s vs. `rate_basis`; rate = max(new, 0.6*old), halves on checks
  without consumption. `interval_nach_rate()`: min(smart interval, max(45 s, 0.5 * time until RESERVE_GB 0.25)).
  `nachgebucht_unbestaetigt` → re-check after 45 s. Smart table tightened: 2–3 GB 180–300 s, 1.2–2 GB 90–120 s.
  Simulation with the 08.12. rate: after the first measurement top-ups happen at 0.64–0.97 GB, never 0.
  Note: values like 0.977 come from "1000 MB"/1024 — kept on purpose (it makes 1000 MB count as < 1 GB).

## Open points / next steps
- First real top-up **confirmed 2026-10-20**: 0.00 GB → click → 1.00 GB, status `nachgebucht`,
  no confirmation dialog appeared. Before that it sat at 1.01 GB for a long time without booking
  (user says ALDI allows top-up slightly above 1 GB) → reason for 1.3.0 early top-up.
- Unrelated noise in HA core log: flightradar24 HTTP 429, Bresser template missing `battery_ok`.

## Workflow tips
- Release loop: edit in /share/at_extender_src → bump `version` in config.yaml (required, otherwise
  HA sees no update) → commit + `git push` → `ha store reload` → `ha apps update 72298cf0_at_extender`.
  Logs: `ha apps logs 72298cf0_at_extender`. Debug dumps: /share/at_extender/. Set option log_level=debug for per-meter details.
- Never print the user's phone number/password in logs; only the last 4 digits are used.
