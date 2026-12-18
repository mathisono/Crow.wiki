# Crow on AREDN supernodes

A **network supernode** routes IP traffic. A **Crow MeshIP forwarder running on
that node** additionally selects recipients and relays Crow messages at the
application layer. Do not treat those as the same operation.

Crow normally uses the peer/service view supplied by its AREDN node. Installing
Crow on a supernode provides an advertised MeshIP forwarding capability and is
the intended way to enable reciprocal cross-region native messaging. Reach
still depends on discovered subscriptions, forwarding rules, receiver admission
and working IP routes. A remote subscriber already visible to a sender can also
be selected directly; “always local unless every hop runs Crow” is not a correct
rule.

## Installation and automatic setup

Follow [Installation](Installation). Current AREDN platform code reads
`aredn.@supernode[0].enable`; when enabled and MeshIP is configured, it sets
`config.meship.bridge=true` and advertises a MeshIP forwarder. It also promotes
`client_mute` to `client` for this role.

The supernode setup block removes Meshtastic, MeshCore, text-store and
message-store configuration. Do not configure a supernode as a radio gateway
or shared text store. **The current block does not explicitly remove APRS
configuration**, so the old assertion that it forcibly disables every possible
backend was too broad. These documentation/tests do not change runtime code.

## What gets forwarded

- Native AREDN-channel messages can reach discovered remote subscribers via a
  Crow MeshIP forwarder. **AREDN-only means no LoRa forwarding, not local-only IP.**
- The native-broadcast bridge branch excludes Meshtastic preset channels and
  the MeshCore public preset. Known direct-ID destinations use an earlier path;
  preset exclusions are not a blanket description of every packet.
- A Crow MeshIP bridge sets forwarded messages to `hop_limit=0`. The recipient
  can display that message but does not re-forward it. IP routers along the path
  are still free to carry the datagram normally; Crow's hop budget is not IP TTL.
- A JSON broadcast recipient is delivered as separate UDP4404 **unicasts** to
  selected peers. It is not an IP broadcast traversing every tunnel.
- Remote native-message admission on ordinary nodes uses discovered MeshIP
  forwarder availability or the route-table-20 check. This is intended to avoid
  one-way messaging; it does not identify the original RF sender.

## Explanation and tests

Read [AREDN Messaging / MeshIP](AREDN-Messaging) for the source-based diagram,
known limits, passive troubleshooting steps, and **35 passing native-ucode
checks**. The test simulates sender → Crow forwarder → remote receiver using
production functions and inert adapters. It sends no live mesh or RF traffic
and does not claim to test the separate MeshChat application.
