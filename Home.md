# Creating a Packet Listener

We can make packet listeners neat and quite handy along the program.

The functions `packetReceiving` and `packetSending` also return the `PacketAdapter` and automatically register themselves with ProtcolLib.

```kt
// The event function invokes a PacketEvent that we can treat as "this"
packetReceiving(this, type = arrayOf(PacketType.Play.Client.CHAT)) {
  val message = packet.strings.read(0)
  if (isMuted(player)) {
    println("[MUTED] ${player.name}: $message")
    isCancelled = true
  }
}
```

# Creating a Packet

We can call `packet(type)` and use a builder in the block, defining the packet contents.

```kt
// Will send a kick packet to all connected players
packet(PacketType.Play.Server.KICK_DISCONNECT) {
  chatComponents.write(0, WrappedChatComponent.fromText("Kicked because naughty!"))
}.broadcast()
```