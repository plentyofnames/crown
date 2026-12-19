# Crown

A browser-based **Web MIDI** routing editor for the **Escapement** MIDI
router — the crown being the part of a watch you use to set the movement.
Sibling of [Pulse Check](https://github.com/plentyofnames/pulse-check) and
[Reflex Hammer](https://github.com/plentyofnames/reflex-hammer).

▶︎ **Live app:** https://plentyofnames.github.io/crown/

Escapement is a DIY ESP32-S3 hardware MIDI router/aggregator — 4× DIN in,
8× DIN out, USB-MIDI device, BLE-MIDI and rtpMIDI — whose entire routing
matrix is programmed over SysEx from this page. Edit the rules, hit **Set**
and the box reroutes live; **Save** persists to flash.

## Features

- **Ordered rule matrix** (up to 64 rules), evaluated top-down with
  **first-match-wins per destination** — overlapping rules are deterministic
  and can never double-deliver a note.
- Per rule: source port → any set of destinations, a **message-class
  filter** (notes, CC, program change, channel pressure, pitch bend, sysex,
  clock, transport, SPP, system common, active sensing, reset), a **16-bit
  channel mask** for the voice classes, a **sysex manufacturer-ID filter**
  (keep the DAW's controller-surface spray away from vintage gear), and an
  optional **force-channel** remap.
- **Set + Verify** — writes the config and reads it back byte-exact.
- **Set is live but volatile**: a config that breaks the studio is cured by
  power cycle or **Revert**; only **Save → NVS** persists. The editor tracks
  the RAM≠NVS state.
- **Built-in protocol test suite** — one click runs the device through the
  HELLO/round-trip/error-path battery and restores the pre-test state.
- **Labels and groups** — name each rule and put it in a collapsible group
  with the small group menu on each rule (or leave it ungrouped). Groups are
  blocks of the ordered list (ungrouped rules first), so what you see top to
  bottom is still the evaluation order. With firmware ≥ 0.6 labels and groups
  are **stored on the device** together with the rules (Set / Save, read back
  by Get); with older firmware they stay in the browser's local storage. They
  always ride along in the JSON export. Unlabelled rules show an
  auto-generated summary.
- **JSON import/export** of rule tables (with labels and group dividers);
  the reference studio table ships in the page.
- No build step, no dependencies — one static page.

## Trunk

With a trunk-linked second unit (firmware capability bit in HELLO),
Crown shows the link state, marks the trunk-claimed jacks as
unassignable (⛔ / struck through), and the **Trunk…** button sets
which jack pair each unit uses (stored to both units over the link;
takes effect after rebooting both and moving the cables).

## Known issue: Chrome 152

Chrome 152's macOS build corrupts *received* Web MIDI sysex (a
MIDI 1.0 → UMP conversion regression, fixed in Chrome 153). Crown
detects the corruption signature and reassembles the device's replies
automatically, logging a warning — but update to Chrome 153 when it
reaches you.

## Requirements

- A **Web MIDI–capable browser**: Chrome/Chromium-based (Chrome, Edge,
  Opera, Brave), or Firefox 108+ (its own MIDI backend, sysex behind a
  site permission). Safari has no Web MIDI. Grant the SysEx permission
  when prompted.
- An Escapement running firmware ≥ 0.3, connected over USB
  (port name **"Escapement USB"**). Config over DIN works too — replies
  return on the paired DIN out.

## Protocol

Everything speaks manufacturer ID `7D` (non-commercial) plus the signature
`"ESC"`:

```
F0 7D 45 53 43 <cmd> <data…> F7
```

| cmd | action |
|-----|--------|
| `01` | HELLO → firmware / blob-format / max-rules info |
| `10` | GET the active (RAM) config |
| `11` | SET — validate, apply live, don't persist |
| `12` | SAVE — commit RAM config to flash |
| `13` | REVERT — reload the persisted config |

Config payloads are a packed little-endian rule blob (16 bytes/rule) with
CRC-16/CCITT-FALSE appended, transmitted as 7-bit-clean nibble pairs. Blob
format 2 (firmware ≥ 0.6) appends a names section — group dividers and rule
labels, UTF-8 — after the rules; format-1 blobs are still accepted. Every
SET/SAVE/REVERT is answered by exactly one ACK or NACK with a specific
error code; the blob format already reserves address space for a planned
second, trunk-linked Escapement unit (8-in/16-out as one device).

The firmware lives in a separate (currently private) repository.

## License

MIT
