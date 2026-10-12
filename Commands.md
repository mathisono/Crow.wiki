# Slash Commands

Crow supports slash commands typed into the message composer. These commands control channels, groups, storage, APRS backends, and other node functions.

---

## General Commands

### `/help`

Show the built-in help text listing available slash commands.

### `/restart`

Restart the Crow service. The node disconnects briefly, then reconnects to all backends.

**Example:**
```
/restart
```

Use this after editing `/etc/crow.conf.override` to apply configuration changes.

### `/debug`

Show Crow's current state and recent log output.

**Output includes:**
- Crow version and build date
- Configuration status (loaded, OK, or error)
- Selected backends (UDP vs. API) for Meshtastic, MeshCore, etc.
- Active APRS backends and their connection status
- MeshIP (AREDN) routing state
- Last ~50 lines of the Crow service log
- Strict Gatekeeper status and active ACLs

**Example:**
```
/debug
```

Use this to verify backend selection and diagnose connection issues.

---

## Join / Leave Commands

### `/join #name`
### `/join %name`
### `/join #name key=passphrase`

Join or create a channel.

- `#name` creates or joins a shared-key channel (Meshtastic + MeshCore + AREDN).
- `%name` creates or joins an AREDN-only channel using the unencrypted `og==` key.
- `#name key=passphrase` derives a 32-byte AES key from the passphrase via SHA-256 and creates the channel with that key. The passphrase is used once and never stored.

#### Key drop examples

```
/join #TacNet key=OurFieldDayKey2026
/join #Emergency key=ARES-Region5-Key
```

The derived key replaces the default name-based key. Both sides must use the same passphrase to communicate. A warning is shown confirming the key was derived and not stored.

### `/join #name CALL1 CALL2 message`

Create or update an APRS group, create the corresponding AREDN-only channel, and send an initial message to the listed callsigns.

Callsigns must contain at least one digit (e.g. `KN6PLV`, `KJ6DZB-4`). Plain words are treated as message text.

Example:
```
/join #TacNet KN6PLV KJ6DZB-4 radio check
```

### `/join #name backend=NAME CALL1 CALL2 message`

Same as above, but binds the APRS group and channel to a specific named backend.

Example:
```
/join #TacNet backend=direwolf1 KN6PLV KJ6DZB-4 radio check
```

### `/leave #name`

Leave a channel and remove the matching APRS group if one exists.

```
/leave #TacNet
```

---

## Discovery Commands

### `/cmd discover`
### `/cmd discover meshcore`
### `/cmd discover meshtastic`

List channels and groups discovered from connected radios.

- No argument or `all` — show everything.
- `meshcore` — MeshCore groups only (auto-discovered from radio memory slots 0–7).
- `meshtastic` — Meshtastic hash channels only.

Each discovered channel is shown with a clickable `/join` link.

Example output:

```
Discovered Channels

═══ MeshCore Groups ═══
Slot 0: TacNet (16-byte key)
  /join TacNet
Slot 1: Emergency (32-byte key)
  /join Emergency

═══ Summary ═══
MeshCore: 2 discovered groups
```

### `/cmd info <namekey>`

Show details for a specific channel: key size, backend, telemetry status, and MeshCore slot index (if applicable).

## MeshCore Administrative Commands

These commands make explicit changes through the selected MeshCore Companion
backend. Ordinary channel discovery never provisions a private radio channel
or room server.

### `/cmd meshcore room add <name> <public-key-base64> [password]`

Register a MeshCore room server. If the password is omitted, Crow uses the
documented default guest password.

### `/cmd meshcore room login <name-or-id>`

Send a login request to a previously registered room server.

### `/cmd meshcore private <slot 1-7> <name> <16-byte-key-base64>`

Provision a private radio channel. Configure each participating radio with the
same slot, name, and key. Crow maps the channel only after the device
acknowledges the operation.

---

## Group Commands

### `/groups`

List all configured APRS groups and their members.

---

## Channel Commands

### `/channels`
### `/channels local`

List public channels visible on the local AREDN network. Channels you can join are clickable (in the UI).

### `/channels world`

List public channels visible across the wider mesh network (requires a bridge node). Falls back to local channels if no bridge is available.

**Understanding the output:**

```
#PARC                    →  /channels join #PARC RK6mX03SvH7iMHrpmyA+9g==
%test                    →  /channels join %test og==
AREDN                    →  /channels join AREDN og==
```

- **`#Name key==`** — Encrypted channel with a specific base64 key. Copy the entire join command as shown.
- **`%Name`** — AREDN-only open channel (uses `og==` key automatically).
- **`Name` (plain)** — Open channel that uses the default key (`og==`).

Click on a channel name (in the UI) or manually type the join command shown.

### `/channels join <name> [key]`

Join a channel by name. Channels prefixed with `#` use a specific encryption key. Channels prefixed with `%` use the AREDN open key. Other channels default to the open key.

Examples:
```
/channels join #PARC RK6mX03SvH7iMHrpmyA+9g==
/channels join %test
/channels join AREDN
```

### `/channels leave <name>`

Leave a channel by name.

```
/channels leave #PARC
/channels leave %test
/channels leave AREDN
```

---

## Storage Commands

These commands manage where Crow stores messages, images, and Winlink forms. See [USB Storage](USB-Storage) for full setup instructions.

### `/storage status`

Show current storage state: mode (internal/usb/degraded), root directory, image directory, mountpoint, and USB port availability.

### `/storage assimilate`

Discover and activate an existing USB data drive without formatting or
partitioning it. Crow loads USB-storage support when necessary, accepts a
single recognizable existing filesystem, records its UUID/actual label for
hotplug recovery, and refuses blank, ambiguous, or unrecognized media.

### `/storage usb scan`

Detect removable USB storage devices attached to the node. Lists device path, model, size, and mount status.

### `/storage usb enable`

Mount and activate USB storage. Auto-detects the first removable USB drive, mounts it, creates the required directories, and migrates existing data.

### `/storage usb disable`

Return to internal node storage. The USB drive is not unmounted or erased.

### `/storage quota images <mb>`

Set the image storage quota in megabytes (1–65536). Oldest images are pruned when the quota is exceeded.

```
/storage quota images 128
```

---

## APRS Commands

### `/backend` / `/backends`

List all configured APRS backends with their names, types, and connection status. Both forms are aliases. See [APRS](APRS) for full configuration.

---

## Export Commands

### `/export`
### `/export text`
### `/export csv`

Export the current selected channel's message log.

- `/export` and `/export text` download a plain-text log.
- `/export csv` downloads CSV with `timestamp`, `from`, and `message` columns.
- Crow generates a channel-and-time filename such as
  `TacNet-20261011-201730.txt` or `TacNet-20261011-201730.csv`.
- A channel must be selected and contain at least one retained message.
- The file contains Crow's currently retained history for that channel. It
  cannot include messages that aged out or were cleared by a restart.

The browser shows an `Exported <filename>` confirmation after it starts the
download. Channel keys are not included in the filename or text-file header.

---

## APRS Chat Commands

APRS messages are sent on the configured APRS channel (typically `APRS og==`). These are typed as **regular messages** (no leading slash), not slash commands.

| Syntax | Description |
|---|---|
| `@CALL-SSID message` | Send a direct APRS message to a station |
| `#groupname message` | Send to all members of a configured group |
| `#groupname CALL1, CALL2 message` | Send to an inline list of stations |
| `join #groupname CALL1, CALL2 message` | Create/update a group and send |
| `join #groupname backend=NAME CALL1 CALL2 message` | Create/update a group bound to a specific backend and send |

See [APRS](APRS) for full configuration and backend setup.
