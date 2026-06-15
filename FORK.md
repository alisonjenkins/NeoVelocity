# Fork: CrossStitch command-wrapping disabled

This is a fork of [Gabwasnt/NeoVelocity](https://github.com/Gabwasnt/NeoVelocity)
with **one change**: the `ClientboundCommandsPacket$ArgumentNodeStubMixin`
(CrossStitch) entry is removed from `src/main/resources/neovelocity.mixins.json`.

## Why

NeoVelocity's CrossStitch mixin wraps non-vanilla Brigadier command argument
types in the `clientbound/minecraft:commands` packet as `crossstitch:mod_argument`
(numeric id `-256`). That wrapper format exists so a **real Velocity proxy
downstream re-serializes** the modded argument types into a form the client can
read.

When the server is fronted by a **transparent proxy that raw-relays the commands
packet** (and does not re-serialize the Brigadier tree, e.g. `mc-limbo-proxy`),
the CrossStitch wrapper reaches the client unprocessed. The client cannot decode
`crossstitch:mod_argument` and disconnects:

```
DecoderException: Failed to decode packet 'clientbound/minecraft:commands'
  -> VarIntArray with size 33554430 is bigger than allowed 580
```

For a transparent proxy fronting a **same-mods client**, CrossStitch is redundant:
native serialization (exactly what a direct/LAN modded connection sends) passes
straight through and the client decodes it. Removing the mixin restores native
command serialization.

The login/forwarding mixins (`ServerHandshakePacketListenerImplMixin`,
`ConnectionAccessorMixin`, `ServerboundCustomQueryAnswerPacketMixin`) are
**unchanged** — Velocity-modern forwarding still works.

## When NOT to use this fork

If you front the server with a **real Velocity proxy** (which re-serializes the
command tree), keep upstream NeoVelocity — CrossStitch is required there.
