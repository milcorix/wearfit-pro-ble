# Device report — HK10 PRO MAX+ (SiFli SoC)

A second, **non-Bluetrum** watch that speaks the same Wearfit Pro protocol described in
[PROTOCOL.md](PROTOCOL.md). Tested from macOS with Python + [`bleak`](https://pypi.org/project/bleak/),
without the vendor app connected.

| | |
|---|---|
| Advertised name | `HK10 PRO MAX+` (manufacturer data company id `0xFFF0`) |
| Companion app | Wearfit Pro (`com.wakeup.howear`), tested with v5.6.22 |
| SoC | **SiFli** — vendor GATT service UUID ends in `6473-5f696c666973`, which is ASCII `ds_ilfis` → `sifli_sd` reversed. Retail listings name the SF32LB525 (not verified on hardware). |
| Firmware | 1.03 (from the 0x92 device-info frame) |

Status legend: ✅ verified on this watch · 📄 taken from the Wearfit Pro app's command
builders, **not** verified on this watch.

## 1. GATT services

| Service | Characteristics | Notes |
|---|---|---|
| `6e400001-b5a3-f393-e0a9-e50e24dcca9e` (NUS) | `6e400002` read/write/write-nr, `6e400003` notify/read/write | main command channel, same as X10 |
| `6e400011-b5a3-f393-e0a9-e50e24dcca9e` | `6e400012` read/write/write-nr, `6e400013` notify/read/write | file channel, same as X10 |
| `00000000-0000-0000-6473-5f696c666973` | `00000000-0000-0100-…` read/write/write-nr, `00000000-0000-0200-…` notify/read/write | **SiFli vendor service** (replaces the Bluetrum `ff12` / `fe59` services) |

All readable characteristics return `00`. No standard Battery / Heart Rate / Device
Information services.

**macOS note:** plain `start_notify()` in bleak delivers `6e400003` notifications fine —
the BlueZ `AcquireNotify` workaround from PROTOCOL.md §7 is not needed on macOS.

## 2. No handshake required for basic commands

Without sending the `0xE0` connect request, the watch still answered: find (no reply),
device info, language change, app list and app uninstall. Only the realtime measurement
did not produce data (see §5).

## 3. Frames pushed by the watch ✅

On connect (after subscribing):

```
ab 00 06 ff 20 80 05 03 31      pairing-state push (X10: 09 03 b5)
ab 00 04 ff 21 80 00            connect ack
```

Periodically, without any request:

| Frame | Interval | Meaning |
|---|---|---|
| `ab 00 05 ff 91 80 00 <pct>` | ~20–30 s | **battery %** — observed `5a`→`59`→`56` (90→89→86 %) over ~1 h. On this watch 0x91 is a battery push, not only a time-sync ack as listed in PROTOCOL.md §4. |
| `ea 00 04 00 2d 01 00` | ~15–20 s | unknown |

Starting a heart-rate measurement on the watch itself did **not** push anything to an
un-handshaked client.

## 4. Device info ✅

```
→ ab 00 04 ff 92 80 01
← ab 00 11 ff 92 c0 01 03 00 99 ba 00 00 00 00 28 0f e2 19 80
← ab 00 11 ff 9b 00 20 01 00 00 00 00 00 00 01 08 00 00 00 00
```

| Byte | Value | Decoded (per PROTOCOL.md / HARDWARE.md) |
|---|---|---|
| 6–7 | `01 03` | OTA version 1.03 |
| 9–10 | `99 ba` | model code 39354 (X10: 5911) |
| 11 | `00` | not licensed, not in OTA mode |
| 15 | `28` | capability bits (X10: `08`) |
| 16 | `0f` | health pack 15 → continuous HR + SpO2 |
| 17 | `e2` | same as X10 |
| info2 8–13 | `00…` | equipment code empty |
| info2 14 | `01` | 1 custom watchface background |
| info2 15 | `08` | **JS engine v8 present** (X10: none) — matches the installable mini-apps below |

## 5. Commands

### Verified ✅

| Function | Frame | Watch reply |
|---|---|---|
| Find watch | `ab 00 03 ff 71 80` | none |
| Set language | `ab 00 04 ff 7b 80 <id>` | echoes the same frame (`ab 00 04 ff 7b 80 <id>`) within ~40 ms; menu switches immediately. Tested `01` (English) and `08` (German). |
| List installed mini-apps | `ea 00 03 00 13 01` | `ea <len> 00 13 01 <ascii>`, e.g. `JA_app_a00057\|2.00,JA_app_g00029\|2.00`; empty list → `ea 00 03 00 13 01` |
| Uninstall mini-app | `ea <len> 00 13 02 <package id ascii>` | `ea 00 04 00 13 02 00` (00 = success); app gone from the next list |
| Realtime HR start | `ab 00 04 ff 31 0a 01` | **no data** without the `0xE0` handshake |

### From the app's command builders 📄

| Function | Frame |
|---|---|
| Set language (v2) | `ea 00 04 ff 7b 01 <id_v2>` |
| 12/24 h | `ab 00 04 ff 7c 80 <0/1>` |
| Raise wrist to wake | `ab 00 04 ff 77 80 <0/1>` |
| Do not disturb | `ab 00 08 ff 76 80 <on> <startH> <startM> <endH> <endM>` |
| Measurement start/stop | `ab 00 04 ff 31 <type> <1/0>` |
| Sleep data sync | `ab 00 07 ff 52 80 00 <yy-2000> <mm> <dd>` |
| Connect request | `ab <len> ff e0 80 <type> <n> <phone model, ≤12 B> <n> <app account uid, ascii>` |

Measurement types (byte 5 of class 0x31, both request and reply):

| Type | Meaning |
|---|---|
| `09` / `0a` | heart rate single / realtime |
| `11` / `12` | SpO2 single / realtime |
| `21` / `22` | blood pressure single / realtime |
| `41` | "immunity" single |
| `81` | body temperature single |

Class 0x51 sub-ops handled by the app: `08` current steps, `0b` stress, `11` HR,
`12` SpO2, `13` temperature, `14` BP, `18` immunity, `20` / `21` hourly measurements.

### Language IDs 📄

v1 = value for `7b 80`, v2 = value for `ea … 7b 01`. v1 `01` and `08` verified ✅.

| Language | v1 | v2 | | Language | v1 | v2 |
|---|---|---|---|---|---|---|
| Chinese (Simpl.) | 0 | 175 | | Turkish | 12 | 168 |
| English | 1 | 83 | | French | 13 | 115 |
| Italian | 2 | 127 | | Polish | 14 | 150 |
| Spanish | 3 | 93 | | Indonesian | 15 | 124 |
| Portuguese | 4 | 153 | | Malay | 16 | 142 |
| Russian | 5 | 155 | | Persian | 17 | 109 |
| Japanese | 6 | 128 | | Greek | 18 | 69 |
| Chinese (Trad.) | 7 | 179 | | Hebrew | 19 | 119 |
| German | 8 | 68 | | Czech | 20 | 63 |
| Korean | 9 | 134 | | Latin | 21 | 58 |
| Thai | 10 | 167 | | Romanian | 22 | 154 |
| Arabic | 11 | 54 | | Dutch | 23 | 148 |
| Vietnamese | 24 | 172 | | Danish | 25 | 65 |
| Swedish | 26 | 162 | | Norwegian | 27 | 145 |
| Finnish | 28 | 110 | | Ukrainian | 29 | 169 |

The language command only selects one of the translations stored in firmware; it does
not upload strings.

## 6. Security note

None of the commands above require pairing, bonding or the account-bound handshake.
Any BLE central in range can change settings and uninstall apps while the phone is not
connected. The app's command set also contains destructive operations (factory reset,
clear data, OTA entry); they were deliberately **not** tested.
