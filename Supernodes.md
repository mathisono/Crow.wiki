# Crow on AREDN supernodes

## Publishing a channel: direct answers

**Do I need to build or install an APK for each channel? No.** A channel-config
package is an optional convenience for provisioning several nodes with matching
settings, not a requirement for publishing, discovery or messaging.

**What does “publish” mean?** In current Crow, creating/joining a local channel
through its normal settings/event flow automatically updates the node's AREDN
service publication. Crow also publishes its local channel list at startup.
There is no separate APK-generation or manual “publish across supernodes” step.
Publication advertises channel membership; it does not push channel settings
onto everyone else's nodes.

**Why don't other operators see my room in their channel list?** Crow's normal
channel list contains that node's **locally joined/configured channels**.
Discovered remote channel identifiers are tracked separately; discovery does
not automatically subscribe the operator or create a channel tab. Therefore,
“not in my sidebar” alone does not prove that publication failed.

For a simple AREDN-only room in **current Crow**, each participating Crow instance
can join the same channel, with matching spelling and case:

```text
/join %RoomOne
/join %RoomTwo
```

Those are Crow commands verified in this repository, **not a promise that an
installed Raven version supports the same commands**. On Raven, use that
version's channel settings to configure the matching full channel identifier
(name and key). An existing room may use a different identifier: join that exact
room rather than accidentally creating a new similarly named one. Multiple
browsers using the same Crow instance share its local channel configuration.

**Does my supernode need Crow/Raven installed?** For the intended **Crow/Raven
application-relay path**, yes: the supernode serving as that relay must run a
compatible instance with MeshIP forwarding enabled. A supernode that only routes
IP does not automatically become a chat relay. Not every intermediate router
needs Crow. Cross-region messaging also needs the relevant service discovery,
recipient subscription, IP reachability and return/admission conditions; merely
installing a package on one supernode is not an end-to-end delivery guarantee.
Direct delivery to an already discovered, reachable remote subscriber is a
separate case and need not involve a Crow relay for that packet.

**What about two users on the same local mesh?** They do not need a supernode
relay just to use a matching local channel. First have both instances join the
same identifier. If messages still do not arrive, check compatible publications,
channel membership, UDP4404 reachability and running software versions locally
before diagnosing the supernode path. This documentation does not diagnose a
specific operator's nodes without those observations.

In short: **publication is automatic; joining is explicit; an application relay
requires compatible software; distributing an APK is optional.**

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

## Crow relay on a supernode: step by step

The relay is the normal Crow process running in **MeshIP bridge mode**, not a
separate relay daemon. Its receive-and-forward sequence is:

1. **Advertise and discover.** Crow detects the AREDN supernode flag, enables
   MeshIP bridge mode, and publishes its forwarding capability. It builds its
   recipient table from the compatible AREDN service publications visible on
   that node. A remote node being IP-reachable is not enough: Crow needs a
   matching advertised subscriber or known direct recipient to select it.
2. **Receive a datagram.** A sender selects the discovered forwarder and sends
   a Crow message to its IP on UDP4404. Crow reads the JSON and records the
   packet's source IP. A pure IP router on the path need not run Crow.
3. **Apply queue policy and deduplication.** Channel/ingress policy and any enabled
   Gatekeeper checks run before queuing. An ID already in the recent 128-ID cache
   is not queued again. This is a bounded duplicate cache, not a durable archive.
4. **Check whether forwarding is allowed.** Applications see the queued message
   first. A message addressed only to this Crow instance or marked encrypted is
   not forwarded. For a message from another node, Crow checks its forwarding
   role and decrements `hop_limit`; a negative result stops retransmission.
5. **Choose the relay path.** A known direct recipient uses its advertised IP.
   Otherwise, a native channel broadcast is eligible for the MeshIP bridge path
   unless it is a Meshtastic preset or the MeshCore public preset. For the
   eligible native path, Crow sets **`hop_limit=0`**.
6. **Fan out to recipients.** The relay sends a separate UDP4404 unicast to each
   advertised subscriber for that channel, excluding the original sender's ID.
   A direct message uses its single known recipient. With the hop budget now
   zero, the send does not append more forwarders as relay targets. A supernode
   that also advertises the channel can still be a subscriber, but it receives
   a zero-hop message, not permission to repeat the relay chain.
7. **Deliver at the far end.** An ordinary remote Crow receiver must pass its
   native receive-admission check. It can display the message, but a further
   forwarding attempt decrements zero to −1 and stops. Network routers still
   carry the UDP packet normally: this application budget is **not IP TTL**.

### Worked native AREDN-channel example

Assume Alice's Crow sees a local Crow forwarder, and that forwarder sees Bob's
channel subscription in another region. Bob's node has the required native
receive-admission/reply-path condition.

| Stage | Crow message ID / sender | Application hop budget | Action |
| --- | --- | --- | --- |
| Alice originates the message | New ID / Alice's Crow ID | Default 7 | Sends to channel peers and the selected forwarder. |
| Crow on supernode A receives it | Same ID / same sender | 7 → 6 → **0** | Checks forwarding eligibility, then unicasts to discovered subscribers such as Bob. |
| AREDN routers/tunnels carry it | Same Crow message | **0** | Forward the IP datagram; their network hops affect IP TTL, not Crow's field. |
| Bob's Crow receives it | Same ID / same sender | **0** | Delivers locally; no onward Crow relay. |

The relay's outgoing **IP source** identifies the sending relay, while the
Crow message's `from` and ID remain those of the message in this native relay
path. Do not mistake the packet source for the original human or RF sender.

Bob's reply is a **new message**, with its own ID and hop budget. It uses Bob's
current peer/forwarder view and a working return route; it is not carried back
by reversing an established session. This is UDP messaging, not a persistent
supernode-to-supernode chat connection or a guarantee of delivery to an offline
recipient. The supernode role disables Crow's text-store configuration.

### What the relay tests prove

The native propagation suite executes these production functions with inert
adapters. Checks **17–22** cover automatic supernode setup, forwarding publication,
remote-subscriber selection, original-sender exclusion and zeroing the hop
budget. Checks **23–25** cover local delivery at the destination, no onward relay,
and suppression of a duplicate. The remaining checks cover discovery, admission,
channel restrictions and cache limits. This validates the application decisions;
it does not establish which peers a particular live AREDN firmware/network will
advertise or trace the actual tunnel path.

## Explanation and tests

Read [AREDN Messaging / MeshIP](AREDN-Messaging) for the source-based diagram,
known limits, passive troubleshooting steps, and **35 passing native-ucode
checks**. The test simulates sender → Crow forwarder → remote receiver using
production functions and inert adapters. It sends no live mesh or RF traffic
and does not claim to test the separate MeshChat application.
