# MII Ethernet

`MiiAdapter` connects the existing `EthernetReceiver` and `EthernetTransmitter`
to a full-duplex MII PHY. `Dp83848Phy` manages the DP83848 family through the
existing Clause-22 `MdioController`, advertising 10 and 100 Mb/s full duplex.
Half-duplex and pause are not advertised. PHY identity is checked before writes;
management failures revoke readiness and retry. Board logic supplies reference
clock, hardware reset, and startup permission.

## Package and construction

```toml
[dependencies]
"Livt.IO" = "1.9.4"
```

Construction fragment inside a component whose context runs at 50 MHz:

```livt
this.mdio = new MdioController(mdioPins)
this.phy = new Dp83848Phy(mdio, startupReady, restart)
this.media = new MiiAdapter(this.context, receiveContext, transmitContext, pins, phy)
```

Import `Livt.IO` and `Livt.IO.Phy`. The board supplies `IMiiPins`, `IMdioPins`,
RX/TX clock contexts, startup permission, and a restart toggle. Share the media
and link status with the MAC receiver/transmitter. The executable
[100 Mb/s fixture](../tests/ethernet/Mii100Test.lvt) shows the media wiring.

## Domains and ownership

Construct `MiiAdapter(macContext, receiveContext, transmitContext, pins, link)`.
The MAC context is 50 MHz. RX and TX contexts follow the PHY clocks: 25 MHz at
100 Mb/s and 2.5 MHz at 10 Mb/s. Context timing metadata must not be used as a
runtime speed detector; wire serialization advances once per media clock edge.
The PHY manager supplies resolved speed. The board must assert all resets
together and release each synchronously, including when a media clock stops.

The adapter implements `IEthernetMedia`. It owns two 2048-entry, 11-bit FIFOs
requesting block RAM through `Livt.Collections.AsyncFifo`. Tokens include byte
and boundary/error flags. Payload RAM is not reset. Check target synthesis
reports for actual memory mapping.

The internal MII engines and FIFO endpoints declare their request, payload and
flow-control constructor parameters as `in` signals. These are live bindings,
not additional sampling registers. The consumer samples acceptance at its clock
edge, and the FIFO publishes the accepted read's payload and validity after
that edge. The two-slot read buffer reserves space for the arriving response,
holds its head stable under backpressure and can consume and refill together.
The [buffer edge test](../tests/ethernet/MiiReadBufferTest.lvt) checks this contract.
Explicit pointer and mailbox synchronizers still provide the intended CDC stages;
live wiring is not itself a clock-domain synchronizer.

TX accepts one complete wire frame, including preamble/SFD/FCS, before starting
serialization. Admission is paced at one byte per four MAC cycles to preserve
the existing MAC synchronous-RAM read contract. `txReady` describes buffer admission; `txDone` arrives only after
physical TX completion. The serializer maintains a 96-bit interframe gap at
both speeds. An aborted partial frame is drained without transmission. Link
loss or producer abort after commit sets a MAC-local failure flag. The committed
discard decision remains frozen until acknowledgement, so the serializer can
finish the frame without sampling changing metadata. Completion reports failure
for that transaction; the next frame starts with cleared local failure state. Reset is required to recover if a PHY
clock permanently stops before acknowledging completion.

The PHY-to-MAC completion boundary is encapsulated in `MiiCompletionReceiver`.
It uses `cross` only on the raw transmitter acknowledgement and fault reads;
applications consume the receiver's same-context outputs normally. The
transmitter holds the fault payload while its completion toggle crosses two
MAC-clock sampling stages. The receiver publishes the matching acknowledgement
and fault together on the following MAC edge. The adapter then handles its
normal frame-completion logic; this three-edge receiver contract is not a
three-edge end-to-end `txDone` guarantee. No new frame is committed until the
previous completion is consumed. Both domains must reset together.

The compiler does not add a second handshake for these `cross` reads. The
component implements the protocol, and the integrator still owns its physical
CDC constraints. This implementation requires a compiler supporting `cross`.
The [native completion regression](../validation/mii-completion/README.md)
checks stage count, fault association, clock pauses and reset. The ordinary
MII tests exercise the full adapter at both rates, repeated frames and aborts.

RX cannot backpressure the PHY. Odd nibble counts, RX_ER, or FIFO overflow mark
the frame bad; a terminating error token prevents joining it to the next frame.
The existing MAC validates preamble/FCS, length, and destination filtering.

## Direct transmitter construction

Most applications should use `MiiAdapter`, which owns the transmitter and wires
its clock-domain boundaries. Its constructor is unchanged in 1.9.4.

When composing a custom media adapter, construct `MiiTransmitter` with both the
transmit context and the source context of the frame-control signals:

```livt
transmit = new MiiTransmitter(
    transmitContext,
    macContext,
    commit,
    drop,
    txQueue.readValid,
    txQueue.readData
)
```

In this fragment, `commit` and `drop` originate in `macContext`; the FIFO's read
endpoint runs in `transmitContext`. Version 1.9.4 adds the second constructor
argument, so direct callers must supply that source context when upgrading.
The constructor declares `commit` and `drop` with `@RefContext(source)`; FIFO
`valid` and `data` retain the transmitter's context.

The producer toggles `commit` to announce a complete frame and holds both
`commit` and `drop` stable until acknowledgement. The transmitter synchronizes
the commit toggle before consuming the held discard decision. Declaring the
source context does not add synchronization stages or change transfer timing.
Completion outputs belong to the transmit context; use an explicit completion
receiver when returning them to the MAC context, as `MiiAdapter` does.

## Physical constraints

Constrain RX/TX pins against PHY clocks. Bound both Gray pointer buses and
synchronize mailbox/clear controls; do not blanket-false-path the entire FIFO.
The DP83848 datasheet is available at https://www.ti.com/lit/gpn/dp83848j .
A board must supply its own I/O timing and clock/reset constraints.

Commit/drop and acknowledgement/fault are held-data mailboxes. Bound the discard
path to the transmitter to 20 ns (less than one 40 ns TX period) and the return
fault path to MAC completion to 20 ns. Their controls pass through two-stage
synchronizers before payload consumption. Keep these bounded data paths distinct
from first-stage synchronizer exceptions; do not blanket-false-path payloads.
