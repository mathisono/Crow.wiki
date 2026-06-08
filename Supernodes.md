By default, Crow only shared traffic within the local AREDN network, and not to other AREDN networks. If you want to share traffic with other AREDN meshes you must install Crow on your local supernode.

# Installing on a Supernode

Crow should be installed on a Supernode just as you would normally install it (see the [here](Installation) for details). It will automatically recognizes it has been installed on a Supernode and reconfigure itself appropriately; there are no extra configuration steps.

## Restrictions

1. When installed on a supernode, any Meshtastic or MeshCore configuration will be ignored. A supernode instance cannot act as a bridge.
2. A supernode cannot act as a text store (see [Text Stores](Text-Stores).
3. You can send messages just like a normal Crow instance; but probably best not to do that.

# In Use

Crow on a supernode will relay messages from your local AREDN mesh to other Crow instances on other meshes. However, this is only active if those Meshes also have a Crow Supernode instance.