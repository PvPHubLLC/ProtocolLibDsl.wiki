# Getting started

Adding repository and dependency.

<details>
<summary>Maven</summary>

### Declare Repository
```html
<repository>
  <id>pvphub-releases</id>
  <name>PvPHub Development</name>
  <url>https://maven.pvphub.me/releases</url>
</repository>
```

### Declare Dependency
```html
<dependency>
    <groupId>co.pvphub</groupId>
    <artifactId>ProtocolLibDsl</artifactId>
    <version>-SNAPSHOT</version>
</dependency>
```

</details>

<details>
<summary>Gradle Groovy</summary>

### Declare Repository
```kotlin
maven {
    url "https://maven.pvphub.me/releases"
}
```

### Declare Dependency
```kotlin
implementation "co.pvphub:ProtocolLibDsl:-SNAPSHOT"
```

</details>

<details>
<summary>Gradle Kotlin</summary>

### Declare Repository
```kotlin
maven {
    url = uri("https://maven.pvphub.me/releases")
}
```

### Declare Dependency
```kotlin
implementation("co.pvphub:ProtocolLibDsl:-SNAPSHOT")
```

</details>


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