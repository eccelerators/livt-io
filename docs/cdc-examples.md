# Synchronization examples

Choose an adapter by what must cross the boundary, not merely by the signal's
width. Contexts identify the origin and destination; the protocol determines
whether intermediate changes may be missed, acknowledged or buffered.

| Application need | Component | Example and contract |
| --- | --- | --- |
| Observe a persistent status level | `LevelSynchronizer<STAGES>` | [Level wiring](cdc-contracts.md#continuous-level-synchronizer); not a debounce filter or event counter |
| Condition an external reset | `ResetSynchronizer<STAGES, POLARITY, ASSERTION_MODE>` | [Reset wiring](cdc-contracts.md#external-reset-conditioning); synchronized release in each destination domain |
| Receive spaced, toggle-encoded events | `ToggleSynchronizer<MIN_SPACING>` | [Toggle wiring](cdc-contracts.md#toggle-receiver); the producer must satisfy the spacing guarantee |
| Deliver an occasional coherent command or configuration value | `HandshakeSynchronizer<T>` | [Handshake contract](cdc-contracts.md#handshake-adapter); hold the payload through the four-phase acknowledgement |
| Transfer ordered samples or bytes with backpressure | `StreamSynchronizer<T, CAPACITY, STORAGE>` | [Stream wiring](cdc-contracts.md#cycle-level-wiring); keep valid and data stable while stalled |
| Supply a custom Livt or opaque implementation | An application-defined implementation of the relevant interface | [Custom crossing components](custom-cdc.md); explicit construction and author-managed `cross` boundaries |

## Start with the smallest example

For levels, resets and events, follow the linked wiring fragment. Each explains
the source declaration, constructor binding, destination context and startup
requirements. Read the adapter's output normally in its destination domain; do
not add a second `sync` there. Production clocks come from the FPGA environment;
context annotations describe them rather than synthesize new clocks.

## Run the transfer example

The package includes [CdcTransferTest](../tests/cdc/CdcTransferTest.lvt), an
executable example of handshake and stream ports:

```sh
livt test -r CdcTransferTest:DeliversEachPayloadExactlyOnce
```

Run this from the Livt.IO source checkout with a compatible compiler and its
dependencies synchronized. The producer waits for the handshake to return to
idle before offering another payload, and the stream producer advances only
when its beat is accepted. Assertions check eight acknowledged payloads and
32 stream values for ordering and exactly-once delivery.

This example deliberately uses one context to make the cycle-level APIs easy
to follow. It is not an independent-clock CDC qualification test. A two-clock
application must place the producer and consumer in their respective contexts,
preserve those origins on constructor signals, and coordinate reset/startup as
specified in the adapter contract.

## Extending the examples

For application-specific examples, keep a small component and its Livt test
together. Add different declarative test-clock rates, temporary consumer stalls,
ordered payload assertions and coordinated reset. For toggle events, demonstrate
the minimum spacing explicitly; for a level, demonstrate that observing every
transition is not promised. Keep custom receivers in a separate example so that
`cross` is clearly an implementation responsibility, not a safer spelling of
`sync`.

Simulation checks digital behaviour, not metastability immunity or routed timing.
Review the physical integration requirements in the linked contracts before
using an example on a board. Resetting only one side during traffic is not
supported by the standard handshake and stream adapters.
