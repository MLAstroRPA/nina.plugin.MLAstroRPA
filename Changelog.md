# Changelog

## 3.3.2.0 — 2026-12-30

- Fixed — the older toasts are closed on the UI thread right before the controller asks TPPA to complete the session, so the "AUTO PA COMPLETED!" toast TPPA shows next is the one the operator reads; TPPA no longer closes them itself, because doing so from its sequencer thread threw while a toast was open and failed the completed run (isbeorn/nina.plugin.polaralignment#32)
- Fixed — a polar alignment on an RPA that is not homed ends at once with "MLAstro RPA is not homed" and where to set the home, instead of a different error on every run: over WiFi the refused moves were taken as completed and the solve noise was read as a wrong direction (which could also flip the stored software reverse direction), over the cable the run waited 90 s for a completion that never came
- Fixed — an align the firmware refuses (not homed, soft limit, system locked, busy) ends the move at once with that reason instead of measuring as if the axes had moved; a move that really runs in the wrong direction is still detected

## 3.3.1.0 — 2026-11-03

- Changed — the installer ships `NINA.Plugins.PolarAlignment.dll` 2.2.8.1: the imaging-tab tool now follows the plugin defaults (alignment tolerance, move rate, target distance, search radius, east direction) as soon as they are edited in the options instead of only after a restart, and the default plate-solve search radius is 30 degrees, the minimum the setting accepts
- Changed — the MSI build stages both plugin DLLs itself right before the WiX build, so the package can no longer carry a stale or Debug copy; the `RefreshInstallerPluginDll` target is gone from `MLAstroRPA.csproj`

## 3.3.0.0 — 2026-10-14

- Fixed — the serial terminal of the CONNECTION tab attaches its subscriptions as soon as NINA hands the options page its view-model: a page that is loaded before that no longer leaves the terminal empty for the whole session while the link is connected and the handshake is OK
- Changed — the confirmation that asks to stop a running travel names this plugin in its title ("Warning: MLAstroRPA system is not ready") and says "MLAstroRPA hardware is busy" instead of the sentence about the axes that are still turning
- Fixed — a firmware link that comes up inside the broker's connection ladder is remembered even though the ladder suppresses the link-loss notification: without it the plugin believed the link had never existed after the first loss, so a cable pulled while TPPA was still measuring the three reference frames was ignored and the run went on
- Fixed — a firmware link that is lost after the axes were handed over ends the session with a fault instead of answering measurements from a dead link: the broker checks the link once a second, so a pulled cable or a closed connection cancels the run instead of leaving it waiting until the operator stops it by hand
- Fixed — a message that TPPA addresses to another controller is dropped with a debug line, so two MLAstro builds (this plugin and a _Test build, each with its own GUID) can listen on the same topic while only the selected one drives its own hardware

- Added — SOFTWARE SETTING has an "Auto pause TPPA after solved three point" switch (on by default): the controller then holds the run by publishing TPPA's own pause message, with a toast that says the solve is finished and that RESUME starts the correction. The hold waits until the correction is about to move the axes, so a result that is already inside the tolerance is finished by TPPA without a pause
- Removed — broker members that nothing referenced: the diagnostic snapshot of the last measurement, the emergency-stop call of the hardware aligner and the constant that named this controller as a recipient, plus the supported-kind helper of the capabilities payload
- Changed — the confirmation that asks the operator to stop a travel that is still running is a dialog of the plugin now, drawn with the brushes of NINA's theme (thick border in the colour of its title) with an icon and a prominent "controller system is not ready" title: it follows the controller live (status, link and both axis angles in degrees), keeps NINA locked while it is open, and reminds the operator with the system sound, a shake and by coming back to the front when a click lands outside its frame (an invisible shield that appears together with the dialog catches those clicks, which a locked window cannot, and a click inside the frame is ignored); it closes itself as soon as the axes finish their travel because nothing is left to stop then, and otherwise once the readiness window of the run is over
- Fixed — readiness reports the real state of the axes again: a travel that ended on its own while the operator was still deciding in front of the confirmation dialog is handed over as ready at once, so the operator's thinking time can no longer eat TPPA's readiness window and fail a run on a controller that is standing still
- Changed — refusing the STOP of a running travel now leaves the axes exactly as they are instead of ending the session: the controller keeps reporting that it is not ready, so TPPA reports the failure with its own readiness timeout
- Fixed — taking the axes over at the start of a run only asks the operator for a STOP when the firmware really reports a moving axis (a device that was just connected only has to hold its idle state for the ready debounce), and readiness stays "not ready" until the take-over is finished, so TPPA can no longer start the reference frames on a controller that is still bringing its axes up

- Added — the hardware link is opened when the alignment session starts instead of after the reference sweep, and a travel that is still running is stopped only after the operator confirmed it in a dialog; a refused confirmation ends the session with NoControllerReady instead of leaving TPPA waiting for hardware that is not ready
- Fixed — a pause waits for the axes to really stand still after the STOP (the firmware reports READY while the mechanics still coast), and the interrupted step forgets which axis it had commanded, so the next move is planned from the new measurement alone and the aborted travel is not travelled twice
- Changed — readiness is reported only after the firmware has been reporting the axes idle for 500 ms, and the settle of the SOFTWARE SETTING travels with the answer of a pause so TPPA can apply it to the first capture after the resume
- Changed — the resume no longer asks for a measurement of its own: TPPA publishes the next one as soon as it is out of the pause, so the request only drew "no measurement is pending" on every resume; the answer a pause owes is sent while the pause happens
- Fixed — a pause answers the measurement it interrupted (a fresh measurement is requested with the pause as the reason) after the axes were stopped, so TPPA is not left waiting for a move that will never happen
- Fixed — the session id is adopted from every message TPPA sends, so a controller that missed the "session opened" state can no longer keep answering under the id of its previous session (which TPPA ignores, which made TPPA report the controller as not ready although it was ready)
- Added — the connection ladder looks for the alignment hardware the way the operator selected it: wireless → the selected COM port → every COM port, or the selected COM port → every COM port → wireless when serial is selected. It is only run when TPPA asks for the axes (the "reference sweep finished" state, which it heartbeats while waiting, and every measurement), so nothing is scanned while TPPA is still measuring the reference points; a cable plugged in late or a restored wireless link is picked up on the next request
- Fixed — a measurement that arrives while no session is running re-arms the session instead of being ignored, and a correction that TPPA asks for while the controller has no link to the hardware ends the run with a clear error instead of leaving TPPA waiting for an answer
- Fixed — the readiness TPPA waits for before handing the correction over is reported again on every "reference sweep finished" state: the controller went silent once the hardware link had been looked for in a session, which left TPPA without an answer at the hand-over of every run after the first
- Added — switching the broker off tells TPPA that the controller is leaving (`Cancel` with the reason `BrokerDisabled`) even when no alignment session is running: without it TPPA could only notice by the controller falling silent, so it kept the controller in its alignment system list until its presence window expired

## 3.2.0.0 — 2026-10-05

- Added — NETWORK CONFIG gets an "mDNS Name" group box (the `.local` tail follows the typed name): the name is sent to the device on SAVE ALL & REBOOT over Serial (`MDns:`) and over the wireless link (`mdns_name`) and read back from the telemetry, so the plugin can rename the controller like the Web UI does
- Added — "Hide polling telemetry on terminal" replaces the "Pause polling '?'" option: the terminal drops the "?" poll and the telemetry line it answers with and keeps the real commands and their replies
- Fixed — the terminal logs the assembled lines instead of the raw COM read chunks, so one telemetry frame split across reads is shown complete and the polling filter matches it exactly
- Changed — the handshake timeout is fixed at 300 ms (the input box is gone) and a failed handshake is reported as `Handshake: TIME OUT`
- Changed — the connection and handshake status lines are coloured by what they say: green for connected / handshake OK, orange for disconnected, red for a connect failure or a handshake time out
- Changed — HARDWARE SETTING uses one title size for every section and sub-section, the sub-sections (AZ/ALT Limits, AZ/ALT Motor, mDNS Name, Access Point, Station Mode) are group boxes and the Configuration Management buttons sit on one row at their natural width

## 3.1.3.0 — 2026-10-01

- Changed — the AP and STA icons in the header bar are vector drawings in the web UI style instead of emoji or glyph text, and the STA bars are graded by the live RSSI over Wireless or by the `WRs` telemetry token over Serial
- Added — the dock locks the four arrow buttons while a relative move started there is still travelling: the lock is released when the firmware reports the motion ended, with a grace for a step that never reports motion and a 10 minute safety net
- Added — the CONNECTION tab locks the Connect button while the wireless address is being resolved (mDNS/DNS) and releases it as soon as the resolve succeeds or fails
- Fixed — the System log panel no longer stays frozen at the lines of the first load: switching tabs dropped the collection handler without clearing the already-bound marker, so new lines and Clear had no visible effect
- Added — the Polar Alignment section gets the same **SAVE ALIGNED POSITION** / **FALLBACK SAVED POSITION** buttons as the Web UI, on one row with ALIGN ALL and the same size; over Serial they send `SvPA` / `FbPA`, over the wireless link they are translated into `saveAlignedPosition` / `fallbackAlignedPosition`
- Fixed — the wireless RSSI is forwarded to the dock as the `WRs` token and a missing reading is told apart from 0 dBm, so the signal bars grade the same over Wireless and Serial

## 3.1.2.0 — 2026-10-01

- Changed — the automated adjustment settle time is now waited on the TPPA side (sent along with the measurement request), so the wait shows up in the TPPA status bar as "Settling" exactly like the adjustment systems TPPA drives on its own, and this plugin no longer blocks its own status line with a settle text the firmware telemetry overwrote
- Changed — an axis whose direction is already confirmed is no longer cancelled as a wrong direction: an error that keeps growing on the reference side only warns while the correction goes on, and the session is stopped after three growing measurements in a row with a note that states what was measured; the wrong-direction verdict (auto change or cancel with the manual hint) is left to an axis that is still probing its direction
- Fixed — an axis that was not commanded by the previous step (held inside the tolerance, or a verify-only measurement) is not judged on growth any more, so an error that moves with the sky, the mount or the tripod can no longer be reported as a wrong correction direction
- Changed — the MSI bundle now ships the TPPA DLL rebuilt from the current TPPA sources (waits the settle time the controller asks for before capturing), so the settle behaviour is kept when the installer replaces both plugins

## 3.1.1.0 — 2026-09-27

- Added — the controller announces its hardware readiness (firmware STATUS token) on `ControllerReady`, when the TPPA session opens and again whenever the axes go busy or ready, so TPPA can check the controller before the hand-over
- Added — a firmware driver error or warning during a TPPA session publishes `Cancel` (after a ~1 s collection delay, so every code of the same incident travels in one human-readable note), instead of letting TPPA keep measuring on hardware that reported a problem
- Added — SOFTWARE SETTING: "Automated adjustment settle time (s)" — after every correction move the bridge waits that long before it asks TPPA for the next measurement (the firmware reports the move as completed, but the axis still has to settle); 0 measures straight away
- Added — the readiness report also carries `HardwareConnected`, so TPPA can tell "no link to the hardware" apart from "connected but the axes are busy"
- Added — when TPPA reports that the three reference points are finished while the hardware link is down, the controller tries the selected transport first (serial scan or wireless connect) and the other transport once as a fallback, then reports readiness or a fault
- Fixed — the hardware link is looked for once per session: a failed connect no longer restarts the COM-port scan every time TPPA heartbeats the "reference sweep finished" state
- Fixed — a TPPA session is no longer cancelled as "firmware link lost" when the link was never up: the abort now needs a real connected-to-lost transition, so a failed connect at session start reports its own fault instead of a bogus link loss
- Fixed — a soft-limit cancellation now carries the manual recovery steps in the note TPPA shows: press RETURN TO HOME, turn the tripod base by hand while PA keeps measuring, then assign MLAstro again
- Fixed — STOP / FORCE STOP on the dock no longer cancels the TPPA session while TPPA is still measuring the three reference points (nothing is handed over yet, so the run is not ended; the broker log says the STOP was ignored) - from the hand-over until the session ends, cancelling works as before
- Changed — a correction no longer touches an axis that is already inside the tolerance: that axis is commanded with a zero magnitude (its stored error stays untouched) while the axis still outside the tolerance keeps correcting, until TPPA finishes the run - a passing axis is not nudged away from the tolerance it has already reached
- Changed — the correction is always sent as ONE dual-axis ALIGN command, with the held axis travelling as a zero magnitude instead of being left out of the command
- Changed — the wrong-direction verdict compares every measurement against the SAME reference (the error the axis had when the three reference points were solved) instead of the measurement before it, so a single noisy sample can no longer flip or cancel a direction that is already improving
- Changed — the wrong-direction verdict reads the SIGN of the error, not its magnitude: a move that crosses the target (the overshoot leg does it on purpose) comes back with the opposite sign and confirms the direction, while a move that runs the wrong way keeps the sign of the sweep error and grows on that side; the magnitude only says whether the axis improved

## 3.1.0.0 — 2026-09-27

- Added — CONNECTION tab: "Auto scan COM port" toggle - with it enabled the COM-port list is replaced by a Start button that probes every COM port for the controller (same `[MLAstroRPA-TC]` handshake as TPPA), selects the port that answered and connects to it (the button turns into Disconnect once the session is up); the Reset ESP32 button is shown only while connected

## 3.0.0.0 — 2026-09-26

- Added — TPPA bridge: MLAstroRPA runs the polar alignment loop of the Three Point Polar Alignment plugin, taking the measurements, moving the axes, holding the capture windows and honouring pause, stop and cancel
- Changed — bridge code renamed from TppaBroker/ExternalCorrection to the Bridge vocabulary (BridgeClient, BridgeContract, BridgePayloads, BridgeRunner, BridgeEngine); every wire string is unchanged
- Changed — plugin identity fully separated from MLAstroRPA+TPPA (own PluginId, MSI UpgradeCode, namespaces and resource keys) so both plugins can stay installed side by side
- Changed — options tabs renamed and reordered: CONTROL, HARDWARE SETTING, SOFTWARE SETTING, CONNECTION
- Changed — SOFTWARE SETTING tab: TPPA/broker status moved above the expander, overshoot and reverse-direction toggles moved up next to the assign toggle
- Changed — broker log shows direction (RPA → TPPA / TPPA → RPA) with a colour legend
- Changed — English tooltips on the options page; overshoot values sit under their own direction and follow the master toggle
- Removed — the confirmation count and the session time limit settings: TPPA owns the finish policy and its own session time limit
- Removed — the Stop external session button on the options page (STOP / FORCE STOP on the dock and the broker switch already cancel a running session)
- Fixed — a stop now stops the axes before the session is cancelled and only once, and the aborted move is no longer reported as a hardware fault
- Fixed — a pause no longer lets a planned move start
- Fixed — losing the firmware link (serial or wireless) cancels the TPPA session instead of leaving it waiting
- Fixed — polled telemetry no longer overwrites the azimuth/altitude inputs while editing
- Fixed — commands dropped because the link is not connected are now logged

## 2.2.1.0 — 2026-09-20

- Fixed — AP/STA connection status indicators
- Fixed — WebSocket link watchdog disconnect handling

## 2.2.0.0

### MLAstroRPA — HeaderBar: AP/STA link status
- Dock header shows a `AP: connected <IP>` / `AP: ready <IP>` / `AP: error` row (replacing the old `Connection:` label, plain lowercase text like the `STA:` row) and a `STA: 📶/📶!/📶x <IP>` row; both rows and the firmware version are hidden while the device is not connected, and the data comes from firmware ≥ 1.7.0 (`link`, `ap_ready`, `ap_ip`, `sta_qual`, `sta_ip` / tokens `APrd`, `WQu`)

### MLAstroRPA — Save All & Reboot (Serial): wait for the device's `All Setting Saved` marker before resetting the ESP32

## 2.1.1.0

### MLAstroRPA — Wireless connect
- Report a failed wireless connect (mDNS/DNS, wrong address, refused handshake) in the toast/status + log, then scan the serial (COM) connection
- On a successful Serial fallback, switch the Connection type back to **Serial** automatically and keep MLAstro as the COM owner
- Bound the wireless retry: a few attempts inside a 5 s window (per-attempt resolve/connect timeout), then fail with the reason
- Cap Wireless auto-reconnect (after Reset ESP32) at 30 s and include the reason in the connection error dialog
- Warning toast when the CONNECTION tab *Connect* fails over Wireless

### MLAstroRPA — Connection UI
- Name the transport in the connect toast/status: *Successfully connected to MLAstroRPA over Serial (COM5)* / *… over Wireless (WebSocket @ MLastroRPA.local)*
- Orange ⚠️ warning next to the *Connection type* selector: switching Serial ↔ Wireless disconnects the current session
- TPPA **Test Connect**: test the wireless transport first when Wireless is selected

### MLAstroRPA — Wireless parity with Serial (TPPA session)
- TPPA connecting over Wireless now locks MLAstro CONTROL / CONFIGURATION (external-control)
- STOP / FORCE STOP pressed on MLAstro during a wireless TPPA session now reaches TPPA (toast + the whole PA routine stops)
- Notify *"Disconnected by MLAstro plugin - TPPA session closed."* when MLAstro closes the wireless session
- Toast wording uses `FORCE-STOP` instead of `E-STOP` (protocol `ESTOP:1` / `forceStop` unchanged)

## 2.1.0.0

### MLAstroRPA — Wireless connection (WebSocket over mDNS)
- New connection type selector in the CONNECTION tab: Serial or **Wireless** (address `MLAstroRPA.local`, or the device IP as fallback)
- The WebSocket transport performs the PC handshake and then behaves like the COM port (same UI, dock and telemetry pipeline)
- TPPA automated adjustment works over Wireless; switching transport disconnects the other one first

### MLAstroRPA — Complete text <-> JSON translator
- Commands: Serial text -> WebSocket JSON (jog/stopMove, relative, align, home, speed, settings, reboot, `saveConfig`/`applyConfig`)
- Telemetry: JSON -> the firmware's serial telemetry text, with every token (limits, motor, backlash, WiFi, align errors, `Mpos` header)
- Two-way setting sync via `saveConfig` + `config_pushed`, so web UI, dock and device never disagree
- WiFi/AP settings and passwords can be saved over Wireless

### MLAstroRPA — System log & dock parity with the Web UI
- Web-style log table (keyword colours, newest on top, 50 lines) instead of the raw serial terminal
- Same buttons as the web: RESET ERROR, Export CSV, Clear; `alert` messages shown as NINA toasts
- Telemetry keys are no longer parsed as alarms (only `ERROR:` lines are)

### MLAstroRPA — Jog, Relative and soft-limit safety
- Jog release decelerates via `stopMove`; STOP / E-STOP stay hard stops
- Jog buttons lock when the soft limit refuses, and re-enable after 2 s or when the axis moves away
- Relative mode stays on (synthesized telemetry carries `JoRe/ReDe/ReAM/ReAS`)

### MLAstroRPA — Alarm panel
- `CmdRf` decoded into readable warnings (`RfRelAz/Al`, `RfAlnAz/Al/Ov`, `RfJogAz/Al`); newest alarm on top
- CLEAR only clears the displayed history; one notification per event

### MLAstroRPA — CONNECTION tab cleanup
- Serial panel: removed Data Bits / Parity / Stop Bits and Refresh Ports (always 115200 8N1)
- **Reset ESP32** (renamed from *Reboot device*) moved next to **Connect**

### MLAstroRPA — Reboot / Reset ESP32 over Wireless
- Fixed: the reset button did nothing over Wireless (missing `reboot` mapping + `releaseControl` sent too early)
- Now sends `{"cmd":"reboot"}` like the Web UI button and reconnects automatically

### MLAstroRPA — WiFi passwords + settings
- Passwords are no longer broadcast: the 👁 button fetches them on demand from the device
- Empty credential fields are never sent — a blank box means "keep the current value"
- Telemetry-mirrored settings no longer keep stale values or fabricated defaults

### MLAstroRPA — Relative distance by keyboard
- Type D/M/S directly in the dock and web UI: degrees 0–5, minutes/seconds 0–59 (clamped, Enter sends)

### MLAstroRPA — Dock / options UI restyle
- Movement pad: the four direction buttons are rounded triangles with the Alt/Az label centred on the triangle's centroid; STOP is a centred square button
- Speed Level buttons are circles (40×40); the header FORCE STOP is a red circle inside a square frame (same look as the web UI)
- Relative steppers: removed the surrounding frame and the Degrees/Minutes/Seconds labels (values are still typed, clamped and sent on Enter)

### MLAstroRPA — Align error values shared instantly (dock <-> Web UI)
- Pressing **Enter** in an Az/Alt error field sends that axis' D/M/S + direction to the device right away (no need to press an Align button first)
- The device now broadcasts the align D/M/S + direction to every WebSocket client, so the Web UI mirrors the values changed from the dock/Serial without a page refresh

## 2.0.2.0

### MLAstroRPA — dockable layout cleanup
- Removed SET HOME HERE / RESET HOME from the dock (still available in CONFIGURATION / WebUI); RETURN TO HOME and ALIGN ALL restyled

### Installer / build tooling
- The MSI build compares its version with the top changelog entry and asks for confirmation when they differ

## 2.0.0.10 

### TPPA / automated correction

- Correction now waits for **Start** (connects, then pauses) instead of nudging right after the first error solve
- New **Automated adjustment timeout** (default 10 min, `0` disables): stops the routine if the tolerance is not reached
- **Correction axis mode**: `Auto` (larger error only) or **Both axes together** (default, single ALIGN command on the device)
- **Auto-reverse** hidden and off by default; axis direction via the Reverse Azimuth / Reverse Altitude toggles
- Fixed a false *"Unable to connect"* toast (raised from a background thread)

## 2.0.0.9 — Merged MLAstroRPA into TPPA (nina.plugin.MLAstroRPA_TPPA)

Single options page with tabs **TPPA OPTION / CONTROL / CONNECTION / CONFIGURATION** and a single
`IPluginManifest` (`PolarAlignmentPlugin`).

### MLAstroRPA — main features
- **CONTROL** — manual jog/move and home, live position & polar-alignment error, alarm history, FORCE STOP / RESET ERROR
- **CONNECTION** — COM port, connect/disconnect, ESP32 reset, live serial terminal (Hex send + HandShake)
- **CONFIGURATION** — soft limits, TMC2209 drivers (AZ/ALT), backlash & P.A. overshoot, WiFi (AP + Station), save-all & reboot

### Added to TPPA
- New **MLAstroRPA** polar-alignment system (beside None / UPAS / OAPA): handshake on connect, DMS corrections, structured align command + `ok`, completes on `READY` / `ALIGN_COMPLETED`
- **Alt-axis overshoot**: master enable + per-direction toggles + 0–240 arcminute amount
- **Correction Safety Factor** (default 75%, range 1–100%) for Azimuth and for Altitude when overshoot is inactive
- **Axis reversal** toggles (default ON, persisted) and **auto-reverse** (default OFF)
- Removed the **"Log polling data"** option; shared base classes/hooks removed code duplication between alignment systems

---

## Older versions (TPPA upstream)

All versions **2.2.5.0 and older** are the upstream **Three Point Polar Alignment (TPPA)** plugin by
[Isbeorn](https://github.com/isbeorn/nina.plugin.polaralignment) — they are NOT maintained in this
repository and are listed here only as the reference for the behaviour this plugin inherits.

- **Forked from:** upstream branch `master`, commit
  [`16b785ee2a3a36d2bf509968db3c307312e82017`](https://github.com/isbeorn/nina.plugin.polaralignment/commit/16b785ee2a3a36d2bf509968db3c307312e82017)
  (*"Merge pull request #10 from michelebergo/rename-aapa-to-oapa"*, 2026-04-11) — upstream plugin
  version **2.2.5.0**. The matching upstream tag `2.2.5.0` points at
  `ff981e8e14fbceefff7dcb0bf0861deff49a2a92` (2026-03-21).
- **Imported here by:** commit `859f659` — *"Create project: Copy TPPA in to this project make base
  code. Implement MLAstroRPA plugin into base code"* (2026-09-03).
- Upstream work released after that fork point (upstream `2.2.6.0` and later) is **not** included in
  this plugin; check the upstream repository for that history.