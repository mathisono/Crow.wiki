# NOTE: The legacy serial/UDP instructions below are retained for older deployments

You should only enable the MeshCore bridge if you have an appropriate MeshCore device connected to the LAN interface on your Crow node.

# MeshCore Bridge

## MeshCore Companion TCP API

For current Crow builds, the recommended direct MeshCore integration is the
MeshCore Companion binary TCP API. The MeshCore device or Companion endpoint
must be reachable from the AREDN node on TCP port `4403`.

This is a binary framed protocol, not a line-oriented TCP console. Crow sends
the Companion startup frame, receives the device self-info, drains queued
messages after the `0x83` message-waiting notification, and sends text through
the same persistent connection.

Crow's current MeshCore backend is TCP-only. It does not open local
`/dev/ttyUSB*` or `/dev/ttyACM*` devices. A Companion radio connected by USB
needs a separate serial-to-TCP bridge; Crow connects to that bridge as if it
were the radio endpoint. KISS is not the Companion protocol: Crow's `kiss_tcp`
mode is APRS/AX.25 support, and the old MeshCore TNC/KISS backend is not part
of the current code.

### Configure Crow

Add or edit the top-level configuration in `/etc/crow.conf` (use the override
file if that is how your installation manages local settings):

```json
{
  "meshcore": {
    "enabled": false
  },
  "meshcore_tcp_api": {
    "enabled": true,
    "host": "192.168.4.1",
    "port": 4403,
    "max_pending_rx": 4,
    "channel_discovery": true,
    "channel_refresh_seconds": 600
  }
}
```

Use the MeshCore device/Companion IP for `host`, not the Crow node IP. Keep
`meshcore.enabled` false so Crow does not select the UDP backend at the same
time. Restart Crow after changing configuration:

```sh
/etc/init.d/crow restart
nc -zv 192.168.4.1 4403
logread | grep -E 'meshcore_backend|meshcore_tcp_api'
```

Expected startup output includes `selected tcp backend`, `connected tcp
companion`, and `handshake sent`.

### Public channel and custom channels

The built-in MeshCore public channel is:

```text
MeshCore izOH6cXN6mrJ5e26oRXNcg==
```

It uses MeshCore channel slot `0` and is created automatically by Crow. To
use a custom MeshCore channel, configure the same name/key in Crow. Enable
`channel_discovery` to inspect slots `0` through `7`; discovery is runtime-only
and does not persist channel secrets or create arbitrary Crow channels.

If a custom slot cannot be resolved from discovery, provide an optional map:

```json
{
  "meshcore_tcp_api": {
    "enabled": true,
    "host": "192.168.4.1",
    "channel_slots": {
      "MeshTalk AQ==": 2
    }
  }
}
```

### Verify receive and send

Send a unique message from another MeshCore node on the public channel. The
message should appear in Crow. Backend status should show increasing
`message_waiting`, `sync_requests`, and `frames_decoded`, followed by
`no_more_messages`; `pending_rx` should remain bounded.

Send a message from Crow on the public channel and verify a second MeshCore
node receives it. Crow uses Companion command `0x03` for channel text and `0x02`
for direct text when the recipient public-key prefix is known. The status
counters `sends_ok`, `channel_sends_ok`, and `direct_sends_ok` help distinguish
Crow writing a frame from confirmed radio delivery; radio-side delivery still
requires a second node or device log.

For developer-level protocol tests, see the repository
`docs/MESHCORE_COMPANION_TCP_BACKEND.md` and run:

```sh
node tests/run_meshcore_tcp_api_tests.js
```

The legacy MeshCore2Net/UDP and direct-serial instructions below remain
available for older deployments. They are not implemented by Crow's current
TCP Companion backend; use an external bridge when the radio is USB-only.

## Firmware

Building an AREDN to MeshCore hardware bridge is, unfortunately, more involved than the Meshtastic bridge. By default, MeshCore does not provide any form of ethernet access. However, the official firmware (see https://github.com/meshcore-dev/MeshCore) does provide an option to receive and send packets via the serial port on a MeshCore node. This is what we will use to bridge to AREDN. (We are aware of [pyMC_core](https://github.com/rightup/pyMC_core) as another alternative, but we want to use the official MeshCore firmware.)

## Hardware

These instructions use the WisBlock system; specifically the WisBlock Base (RAK19007) and the WisBlock Core (RAK4631) contains a pre-soldered RAK4630 (we specifically purchased this https://store.rokland.com/products/rak-wireless-wisblock-meshtastic-starter-kit which is sold for Meshtastic, but works fine for our purposes). This devices has a serial port available and is power and programmed over USB. We also use a Raspberry Pi to support bother remote programming and configuration support (via USB) of the MeshCore devices, as well as connecting to the serial port to send and receive MeshCore packets.

![MeshCoreBridge](https://github.com/user-attachments/assets/2c7bf923-471e-4d0b-9572-c0f63094652d)

The picture above shows the Raspberry Pi (hidden under a PoE HAT) connected to the WisBlock boards via a USB cable and 3-wire ribbon serial cable. The PoE HAT allows powering and communicating with the board over a single ethernet cable.

### Install MeshCore firmware

... TODO ...

### MeshCore Configuration

The MeshCore node must be configure. We use the Python tools to do this; see https://github.com/meshcore-dev/meshcore-cli. We will not go into detail on how to configure a MeshCore node; there are plenty of better places to learn about that.

After configuration we need to retrieve the node's public key which we will need later. You can do this with the following command:
```
meshcli -s /dev/ttyACM0 -r get public.key
```

## Bridging Software

To copy MeshCore packets between the MeshCore node and the local network, the Raspberry Pi must run a Bridge application. The current version is available here https://github.com/kn6plv/MeshCore2Net and is written in JavaScript to run on NodeJS.

## Installation

### Install NodeJS

The are various ways you might install NodeJS on the Raspberry Pi, but we want to use the official instruction here - https://github.com/nvm-sh/nvm#installing-and-updating

Please run these as root so NodeJS is installed in the correct location for the bridge service to find it.

### Install MeshCore2Net

Before installing and running the bridge make sure you have successfully install NodeJS following the instructions above. You will also need to have installed `git`.

Now, to install and run the bridge, follow these steps:

```
cd /root
git clone https://github.com/kn6plv/MeshCore2Net.git
cd MeshCore2Net
./install.sh
```

Assuming everything goes well, the bridge will now be running, and will run as a service even after a reboot.

## Crow Configuration

To enable the MeshCore bridge, add the configuration shown in [Configuration — MeshCore Bridge](Configuration#meshcore-bridge).

As a quick reference, you'll add the `"meshcore": {}` key to enable the bridge.

Crow will then receive MeshCore traffic from the MeshCore device connected to the node's LAN network and forward traffic to the same MeshCore device when necessary.

---

## MeshCore Companion API Backends

Crow includes a `meshcore_tcp_api` backend that connects directly to a MeshCore
device's binary Companion API. It supports complete direct and channel TX/RX,
bounded message-queue draining, reconnects, and optional channel discovery.
The same implementation is used by the USB serial backend.

### Transport choices

For a network-connected Companion API, select TCP:

```json
{
  "meshcore": { "backend": "tcp" },
  "meshcore_tcp_api": {
    "enabled": true,
    "host": "10.245.94.47",
    "port": 4403,
    "channel_discovery": true
  }
}
```

For a MeshCore node physically attached to the Crow host's USB port, select
serial:

```json
{
  "meshcore": { "backend": "serial" },
  "meshcore_serial_api": {
    "enabled": true,
    "device": "/dev/ttyACM0",
    "baud": 115200,
    "app_start_profile": "crow_zeros",
    "channel_discovery": true
  }
}
```

`/dev/ttyUSB0` is also supported, and `meshcore_usb_api` is an accepted alias
for `meshcore_serial_api`. USB is binary Companion framing, not a line-oriented
CLI; Crow does not shell out to `meshcore-cli`.

The transport selector accepts `tcp`, `api`, `tcp-api`, and `companion-api` for
TCP; `serial`, `serial-api`, `usb`, and `usb-api` for USB; and `udp` for the
legacy UDP backend. A channel entry alone does not enable a backend. If TCP
and serial are both configured without an explicit selector, TCP wins.

Restart Crow after changing the configuration:

```sh
/etc/init.d/crow restart
logread -f | grep -Ei 'crow|meshcore_backend|meshcore_tcp_api|meshcore'
```

### Features (Complete)

**Phase 1: Group Message Reception** ✅
- ✅ TCP connection and Companion Protocol (MeshMonitor-compatible)
- ✅ Frame detection (0x07 direct, 0x08 group, 0x82 skip)
- ✅ Message routing to Crow's router (strict Gatekeeper filtering)
- ✅ Slot-based channel identification (8 max channels)

**Phase 2: Auto-Channel Discovery** ✅ (NEW — 2026-06-20)
- ✅ Automatic detection of channels programmed on the radio
- ✅ Queries radio's 8 memory slots (0-7) using CMD_GET_CHANNEL (0x1F)
- ✅ Parses PACKET_CHANNEL_INFO (0x12) responses (50 bytes each)
- ✅ Auto-creates Crow channels from discovered groups
- ✅ Periodic sync every 5 minutes (configurable)
- ✅ Change detection:
  - Detects **new channels** programmed into the radio
  - Detects **deleted channels** (slots cleared)
  - Detects **renamed channels**
  - Detects **key rotations** (AES secret changes)

**Phase 3: AREDN Bridging** ✅
- ✅ Group message tagging for FCC Part 97 compliance
- ✅ Format: `[CALLSIGN@MCGW-GroupName via GW]`
- ✅ Audit logging of all group→AREDN bridges

**Phase 4: Discovery UI & Access Control** ✅
- ✅ `/cmd discover` — List auto-discovered MeshCore groups
- ✅ `/cmd info <namekey>` — Show channel details
- ✅ `/join #name key=passphrase` — One-shot channel join (SHA-256)
- ✅ Per-channel callsign ACLs (allow/deny lists, wildcards)
- ✅ Weak-identity enforcement for group messages

### How It Works

#### Initial Discovery (Startup)

When Crow boots with MeshCore TCP enabled:
1. Connects to MeshCore device (Companion API, port 4403)
2. Sends CMD_GET_CHANNEL (0x1F) query for each slot 0-7
3. Receives PACKET_CHANNEL_INFO (0x12) responses
4. Parses channel name, secret key, and configuration status
5. Auto-creates Crow channels for each active group
6. Logs discovery results

**Example:** Radio has "TacNet" and "Emergency" in slots 0-1
```
→ /cmd discover
✓ MeshCore Groups (auto-discovered):
  • TacNet (slot 0, 16-byte key)
  • Emergency (slot 1, 16-byte key)
```

#### Periodic Sync (Every 5 Minutes)

Crow re-queries the radio to detect changes:
1. Compares current discovery against previous state
2. **NEW:** Alerts if user added a channel to the radio
3. **DELETED:** Marks channel as deprecated if removed from radio
4. **RENAMED:** Updates channel name in Crow
5. **KEY ROTATION:** Alerts user if channel's secret key changed

**Example:** User programs "TacNet2" in slot 2 on the radio
```
Crow detects:
  ✓ NEW group: TacNet2 (slot 2)
  ✓ Auto-creates channel in Crow
  ✓ Logs: "NEW group detected: slot 2, name=TacNet2"
```

### Configuration

Enable discovery in the transport configuration:

```javascript
"meshcore_tcp_api": {
  "enabled": true,
  "host": "127.0.0.1",
  "port": 4403,
  "channel_discovery": true,
  "channel_refresh_seconds": 300
}
```

For full configuration details, see [Configuration — MeshCore Bridge](Configuration#meshcore-bridge).

### Joining Auto-Discovered Channels

Once a channel is auto-discovered, join it with:

```
/join #TacNet key=your-passphrase
```

Crow will:
1. Derive the channel's symmetric key from your passphrase (SHA-256)
2. Join the channel
3. Display a channel namekey for reference

See [Commands.md](Commands) for details.

### Security & Compliance

- **FCC Part 97:** Group messages tagged with weak-identity format
- **Callsign Enforcement:** Two-layer gatekeeper (global + per-channel)
- **Key Derivation:** SHA-256 from passphrase (one-shot, not stored)
- **Wildcard ACLs:** Support patterns like `K*`, `*DZB`, exact matches

### Implementation Status

| Component | Status | Details |
|-----------|--------|----------|
| Frame detection | ✅ | Companion framed protocol with bounded parsing |
| TCP handshake | ✅ | CMD_APP_START and self-info response |
| USB handshake | ✅ | Shared Companion framing with serial app-start profile |
| Direct RX/TX | ✅ | Direct message decode and `0x02` send framing |
| Channel RX/TX | ✅ | Public/group message decode and `0x03` send framing |
| Message queue drain | ✅ | `0x83` message-waiting and bounded `0x0A` pulls |
| Slot querying | ✅ | CMD_GET_CHANNEL (0x1F) |
| Response parsing | ✅ | PACKET_CHANNEL_INFO parser |
| Empty slot detection | ✅ | is_configured logic |
| Periodic sync | ✅ | Configurable channel refresh interval |
| Change detection | ✅ | New/deleted/renamed/key rotation |
| Auto-channel creation | ✅ | Integration with channel.uc |
| /cmd discover | ✅ | Lists groups |
| /cmd info | ✅ | Channel details |
| /join key= | ✅ | One-shot join |
| Per-channel ACL | ✅ | Wildcard patterns |
| AREDN tagging | ✅ | [CALL@MCGW-Group via GW] |

**All 4 phases complete and tested.** Ready for device validation.

### Next Steps

**Week 1 (Testing):**
- Device testing of frame detection and routing
- Verify auto-discovery on real MeshCore radio
- Validate periodic sync and change detection

**Week 2 (Deployment):**
- Full integration testing
- AREDN bridging validation
- Production deployment

### References

- [Commands.md](Commands) — `/cmd discover`, `/cmd info`, `/join`
- [Configuration.md](Configuration) — MeshCore TCP and USB configuration
- [Strict-Gatekeeper.md](Strict-Gatekeeper) — Per-channel ACL patterns
- [Configuring-Channels.md](Configuring-Channels) — Channel management
