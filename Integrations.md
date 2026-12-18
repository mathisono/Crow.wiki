By default, Crow provides messaging within the AREDN network. But Crow also supports other messaging protocols. Currently these are:

* Meshtastic
* MeshCore
* APRS

You _**do not have to have your own Meshtastic or MeshCore node**_ to talk to these networks from Crow. It only matters that, somewhere on your local network, someone has installed the necessary bridge device and software. With that in place, your Crow node will appear as a Meshtastic node on the Meshtastic network, and as a MeshCore node on the MeshCore network.


Meshtastic and MeshCore messages are transported as third-party, unencrypted traffic across the AREDN network with messages tagged with the callsign of bridge.

Crow's native **AREDN/MeshIP** transport is distinct from its radio bridges.
It can deliver to remotely discovered IP subscribers through routed mesh links
and Crow supernode forwarders. **AREDN-only does not mean local-region-only.**
A remote Crow screen showing a message is not proof that two distant radio
networks are bridged together: application delivery and onward RF transmission
are different decisions.

Meshtastic/MeshCore ingress scope, preset-channel exclusions, forwarding roles,
application hop budgets and optional Strict Gatekeeper still apply. See
[AREDN Messaging / MeshIP](AREDN-Messaging) for the exact paths, restrictions,
and 35 reproducible offline tests. This describes Crow, not the separate
MeshChat application's synchronization protocol.

# Meshtastic

Meshtastic (https://meshtastic.org) is probably the best well known off-grid messaging platform. It uses LoRa radios to send small text messages between an adhoc arrange of nodes.

# MeshCore

MeshCore (https://meshcore.co.uk) is an increasingly popular messaging platform which also uses LoRa radios. From a high-level its very similar to Meshtastic, but achieves its goals using a very different network philosophy.

# APRS

APRS (Automatic Packet Reporting System) is a long-established amateur radio protocol for sending short text messages, position reports, and telemetry. Crow can send and receive APRS text messages via APRS-IS, Dire Wolf KISS-over-TCP, or Xastir/YAAC-style TCP text streams. APRS traffic is public and unencrypted — all standard amateur radio regulations apply. You must have a valid APRS passcode to pass traffic. See the [APRS](APRS) page for full configuration details.


