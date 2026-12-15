# tSIP-plugin-PhoneGiantTelecom

**EXPERIMENTAL, untested with real hardware.** tSIP phone plugin for Giant Telecom USB DECT "Skype" phones:

| Device | USB VID:PID |
|---|---|
| GE 28300 / GE 1878 "SKYLINK 2-in-1 Phone", Thomson RU21878GE5-A, CE21878 ("2-in-1 Phone", Thomson Inc.) | 0FD1:0004 |

See tSIP issue [#58](https://github.com/tomek-o/tSIP/issues/58).

The handset audio uses the device's USB audio interface, so select it as the audio device in tSIP. This plugin handles
signaling only: dialing from the handset, answer, hangup, DTMF, incoming-call ringing with caller name, the clock and the
"PC/Skype available" status.

## Source of the protocol

The protocol was reconstructed by static analysis (disassembly) of the vendor application
`SKYLINK 2-in-1 Phone Utility.exe` v2.0.0.11 ("Copyright Giant Telecom Ltd. 2006"). It comes from GE's installer
`SKYLINKSetup.exe`, archived by the Wayback Machine at
`http://web.archive.org/web/20100612043840id_/http://home-electronics.net/ge/pc/skype_exe/SKYLINKSetup.exe`.
The installer's `config.cfg` contains `2-in-1 Phone / 0fd1 / 0004`.

### Why "Giant Telecom" and not RTX

- **Protocol differs from the RTX DualPhone (high confidence).** The vendor application builds `0xF8xx` opcode + length
  messages in about 70 places, and it decodes incoming messages with a switch on opcodes `0xF8C3`-`0xF8ED`. There is no
  RTX-style packet type nibble, no `x2 LEN 00 SUBTYPE` header and none of the 0x50-0x79 call messages documented by
  [rtxdriver](https://github.com/EdMcBane/rtxdriver). rtxdriver's notes also show the RTX phone reporting vendor ID
  0x0D9A (RTX), while this phone uses 0x0FD1.
- **Software author is Giant Telecom (fairly high confidence).** The installer's `setup.ini` names
  "Giant Telecom Ltd" (giant.com.hk) as the company, and the application contains "Copyright Giant Telecom Ltd. 2006"
  and what looks like a developer account name, `crane.he.giant`.
- **Hardware manufacturer: unknown.** The application also contains the registry key `Software\Dual Phone`, and the
  installer has leftover "DUALphone Suite" file names. That suggests reused code, a shared heritage with RTX's DualPhone,
  or Giant making software for several brands. RTX might have made the DECT part while Giant did the USB firmware and
  PC software. This does not affect the protocol, because the vendor application has to speak whatever the phone's
  firmware speaks.
- The plugin name refers to the software and protocol origin. The product is sold as GE / Thomson.
- Opcode *names* in the tables below are inferred from context, such as the nearby Skype call status strings. The
  *byte layouts* were read directly from the code.

## Transport

- HID, 16-byte input and output reports, plus report ID 0.
- A message is a byte stream cut into `ceil(len/16)` consecutive reports, padded with zeros.

```
[0..1] opcode, little endian, 0xF8xx (on the wire: xx F8)
[2..3] total message length including this 4-byte header, little endian, max 200
[4..]  payload
```

- Call-related messages carry a call ID in `payload[0]`. The PC allocates IDs 1..0x40 (wrapping) for incoming calls,
  and the handset allocates them for calls it dials. `0xF0` in a hangup means "all calls".

## Messages: device -> PC

| Opcode | Payload | Meaning (vendor app action) |
|---|---|---|
| F8C3 | `id, kind, n, digits[n]` | Number dialed on handset → Skype `CALL <digits>`. `kind` 0x17 = voicemail, `n` = 0 = redial |
| F8C4 | `id` | Incoming call answered on handset → `SET CALL x STATUS INPROGRESS` |
| F8C5 | `id` | Used during voicemail playback (PC answers with F8EC) |
| F8C6 | `id` / `F0` | Hangup / reject on handset → `SET CALL x STATUS FINISHED` |
| F8C7 | | Stored only |
| F8C8 | `id, n, digits[n]` | DTMF during call → `SET CALL x DTMF d` |
| F8E3 | | Contact list related |
| F8E4 | `id, ...` | Hold / resume (`STATUS ONHOLD` / `INPROGRESS`) |
| F8E5 | | Reply to PC query F8E5 |
| F8E6 | | Phonebook related |
| F8E8 | | Stored only |
| F8EB | 1 byte | Notifies UI |
| F8ED | | "open confirm" |

## Messages: PC -> device

| Opcode | Payload | Meaning |
|---|---|---|
| F8D1 | `id, 0x16 / 0x10, n, name[n]` | Caller / callee name, max 17 characters. 0x16 = incoming call (ring), 0x10 = outgoing |
| F8D2 | `id` | Sent after F8E1 for a call dialed on the handset |
| F8D3 | `id` | Call connected (Skype INPROGRESS) |
| F8D4 | `id` | Call ended by PC / remote side (FINISHED, MISSED, REFUSED, BUSY, CANCELLED, FAILED). Followed by F8D5 |
| F8D5 | `id` | Release call ID. Sent alone as the reply to F8C6 |
| F8D6 | | User status related |
| F8D7 | `status<<4 \| 0x02 (Skype API available) \| 0x01 (logged in)` | PC / Skype status. Status: 0 offline, 1 online, 2 SkypeMe, 3 away, 4 N/A, 5 DND, 6 invisible |
| F8D9 | | Contact (buddy) status / name |
| F8E1 | `id` | Call dialed on handset accepted / routed |
| F8E5 | `sub, ...` | Queries, e.g. ringer / audio settings (sub 0x22, 0x23, 0x30-0x34, 0x3A) |
| F8E7 | | User status / voicemail list |
| F8E8 | none | Sent with Skype version |
| F8EA | `year-1900, month(1-12), day, hour, min, sec` | Set handset clock |
| F8EC | `id` | Reply to F8C5 during voicemail |

## Implemented call flows

- **Startup:** F8D7 (status, by default 0x13 = online, API available, logged in) and F8EA (time). F8D7 is repeated
  every `statusInterval` ms, and the time every 5 minutes.
- **Outgoing call from handset:** F8C3 → digit keys and `KEY_CALL_MAKE_ANSWER` to tSIP; PC replies F8E1, F8D2 and F8D1
  (0x10, number). When tSIP has a call: F8D3. If tSIP doesn't start the call within 5 s: F8D4 and F8D5.
- **Incoming call:** tSIP `Ring(1)` → F8D1 (new id, 0x16, caller). Handset answer F8C4 → `KEY_CALL_MAKE_ANSWER`
  and F8D3. Ringing stopped in tSIP → F8D4 and F8D5.
- **Hangup on handset:** F8C6 → `KEY_CALL_HANGUP` and F8D5. **Hangup in tSIP:** F8D4 and F8D5.
- **DTMF:** F8C8 → digit keys.
- Not implemented: voicemail, hold, contact list and phonebook.

## Configuration

The plugin reads `PhoneGiantTelecom.cfg`, which is JSON and sits next to the DLL. The `customConf` section has these fields:

```json
"customConf": {
    "vid": 4049,
    "pid": 4,
    "userStatus": 1,
    "logPackets": true,
    "statusInterval": 5000
}
```

`vid` 4049 is 0x0FD1. With `logPackets` on, every message is logged; please attach that log when reporting problems.

## Building

`make` (Linux, mingw-w64 i686 cross-compiler) or `mingw32-make CROSS=` from MSYS2 mingw32. The tSIP source tree is
expected in `../tSIP`.
