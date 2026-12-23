# cr10-link: remaining phases

Printer background: `~/.claude/knowledge/projects/cr10.md`.

## 1. Printer link, TCP console, OTA: hardware bring-up

Written and building; nothing verified on hardware. Commands are in the README.

- [1 sm, rated 2026-12-23] Fill in `main/credentials.h` (gitignored; placeholders from the template): WiFi SSID
  and password, a fixed IP outside the DHCP pool.
- [1 sm, rated 2026-12-23] Build and first flash over USB with the S3 on its own, not on the printer.
- [1 sm, rated 2026-12-23] Wire ISP header pin 2 → S3 5V, pin 6 → S3 GND; C-to-mini-B cable into the Melzi.
- [1 sm, rated 2026-12-23] Melzi J5 on the regulator position; the S3 runs from the Melzi 5 V rail.
- [1 sm, rated 2026-12-23] FT232R enumerates: UART0 log shows `ftdi_link: printer connected`.
- [1 sm, rated 2026-12-23] Console round trip: `M115` answered.
- [1 sm, rated 2026-12-23] `POST /reset` resets the printer: Marlin's `start` banner on the console, boot screen
  on the LCD.
- [2 sm, rated 2026-12-23] Connecting does not reset the printer: USB cable unplug and replug with a console
  client attached reconnects with no `start` banner.
- [2 sm, rated 2026-12-23] S3 reboot (OTA, EN button) with the printer running: no boot screen on the LCD.
- [1 sm, rated 2026-12-23] Printer power cycle: S3 and link come back.
- [1 sm, rated 2026-12-23] OTA: an update boots and logs `image marked valid`; an image that never gets WiFi rolls
  back after a power cycle.
- [1 sm, rated 2026-12-23] Capture printer output for phase 2's tests: `M115`, `M105`, `M155 S2`, `M27`, `M20`,
  and a line with a bad checksum (Error/Resend).

## 2. Marlin line protocol

`components/marlin` exists with host tests on lines built from Marlin's source formats.

- [2 med, rated 2026-12-23] Route the console through it. USB receive runs in the driver task and must not block,
  so bytes are handed to the task that owns the protocol; call `Reset()` on reconnect,
  printer reset and write failure.
- [1 sm, rated 2026-12-23, blocked: needs bring-up capture] Replace the test inputs with the output captured during bring-up.

## 3. OctoPrint status API

- [2 med, rated 2026-12-23] `GET /api/settings`, `GET /api/printer`, `GET /api/job`.
- [1 sm, rated 2026-12-23] Temperatures from `M155 S2` auto-report; SD progress from polled `M27`.
- [1 sm, rated 2026-12-23] 409 while the printer is disconnected.
- [1 sm, rated 2026-12-23] Unknown routes return 404, not 405.

## 4. Streaming upload to SD

- [2 med, rated 2026-12-23] Multipart parser: quoted boundary; `select` and `print` fields that arrive after the file.
- [1 sm, rated 2026-12-23] 8.3 filename derived from the job name; `M28` overwrites an existing file.
- [2 med, rated 2026-12-23] Stream with line numbers and checksums, handling resends.
- [1 sm, rated 2026-12-23] `M29`, then 201 with a `Location` containing `api/`.
- [1 sm, rated 2026-12-23] Upload runs in its own task, not the httpd task.
- [1 sm, rated 2026-12-23] During an upload, status is served from cached state and commands are held.
- [1 sm, rated 2026-12-23] Measure throughput.

## 5. Print controls

- [2 med, rated 2026-12-23] `POST /api/job`: pause, resume, cancel.
- [1 sm, rated 2026-12-23] `POST /api/printer/command`.
- [1 sm, rated 2026-12-23] `POST /api/files/local/<name>`: select, print.
- [1 sm, rated 2026-12-23] Determine how to cancel an SD print on Marlin 2.1.2.8, from source. Lead: the emergency
  parser handles `M524` (`feature/e_parser.h`, `EP_M524`).

## 6. Marlin reflash over the link

  - DTR pulse into optiboot, then STK500 to write the firmware.
