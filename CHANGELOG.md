# Changelog

## 1.9.4 - 2026-12-23

### Fixed

- Keep stream startup reliable across unequal clock frequencies by holding
  acknowledgements until both domains have observed cleared FIFO pointers.
- Preserve the source clock context of MII frame commit and discard signals
  through transmitter construction, retaining the existing synchronization
  stages and serialization timing.

### Improved

- Expand stream verification for backpressure, stalled payloads, independent
  clock rates, stopped clocks and coordinated reset/restart.
- Clarify stream startup, capacity and physical timing requirements without
  changing the public adapter API.
- Document direct MII transmitter construction and include the MII integration
  guide in published packages.

### Compatibility

- Direct `MiiTransmitter` construction now requires the source context as the
  second argument: `(domain, source, commit, drop, valid, data)`. The `commit`
  and `drop` signals belong to `source`; FIFO `valid` and `data` belong to
  the transmit `domain`.
- `MiiAdapter` and stream adapter constructor calls are unchanged.
- Dependencies remain Livt.Base 1.3.0 and Livt.Collections 1.4.6.

## 1.9.3 - 2026-12-11

### Fixed

- Include the final Ethernet payload byte when calculating the transmitted frame checksum.
- Complete Ethernet receive reads only after the RAM response is available.
- Use explicit next values for Ethernet frame progress, preserving stored-field state-entry semantics.

## 1.9.2 - 2026-12-09

### Changed

- Update Livt.Collections to 1.4.6; retain Livt.Base 1.3.0.
- Public component APIs and timing contracts are unchanged.

## 1.9.1

### Changed

- SPI transmission uses the combinational `Livt.Base` byte-selection helper,
  preserving Mode 0 timing without signed remainder arithmetic.

### Dependencies

- Require `Livt.Base 1.3.0` for combinational byte-bit selection.
- Retain `Livt.Collections 1.4.5`.

### Compatibility

- Public SPI interfaces and configured transfer timing are unchanged.

## 1.9.0

### Added

- A custom crossing guide covering interchangeable Livt and opaque receivers,
  interface/generic composition, custom protocol contracts and physical
  verification responsibilities.

- A coherent four-phase handshake adapter for occasional acknowledged transfers
  and a buffered stream adapter with backpressure and selectable FIFO storage.
  Both expose explicit source/destination contexts and coordinated-reset contracts.
- A Livt regression example covering cycle-level adapter wiring and ordered,
  exactly-once payload delivery, plus use-case guidance for CDC components.

- Toggle-event synchronization with a continuous two-stage receiver and one-cycle
  destination pulses, explicit source spacing guarantees and coordinated startup.

- A typed external reset conditioner with asynchronous assertion and synchronized
  release by default, configurable polarity/depth, and explicit synchronous
  assertion support. Conditioning is independent of downstream reset policy.

- Continuous level synchronization with configurable destination-stage depth,
  zero startup and destination-context reset behavior.

- Typed level, toggle-event, handshake and stream endpoint contracts, with
  documented transfer, startup and reset requirements.
- Endpoint protocol documentation distinguishing contracts from CDC hardware.

- A use-case guide linking synchronization examples, transfer contracts and an
  executable Livt handshake/stream example. CDC guides ship with the package.

### Changed

- Configure reset input polarity and assertion timing with `ResetPolarity` and
  `ResetAssertionMode` instead of positional booleans. Defaults and hardware
  behavior remain unchanged; explicit boolean arguments must use enum values.
- Standardized source and test layout, simplified single-state processes, and
  clarified ownership and timing contracts for synchronization and Ethernet components.
- Use `Livt.Collections 1.4.5` to preserve asynchronous FIFO endpoint contexts.
- Include clock-domain crossing components in package discovery metadata.

### Compatibility

- Existing UART, memory and bus APIs remain unchanged. CDC components require
  compiler support for asynchronous contexts, context references and endpoint
  protocols; older compilers without these features are not supported.
- Handshake and stream adapters are instantiated explicitly. Applications remain
  responsible for reset coordination, source timing guarantees and physical CDC
  qualification.

## 1.8.3

### Changed

- Bind MII receive, transmit, startup and response-buffer inputs as live signals
  so data and flow control are sampled on the same media-clock edge.
- Use `Livt.Collections 1.4.4` for asynchronous FIFO transfer-edge alignment.
- Keep SPI test-bus observation continuous after its one-time initialization.

### Added

- Cycle-level MII response-buffer coverage for full backpressure, simultaneous
  consumption and refill, payload ordering and inactive-state clearing.

### Compatibility

- Existing MII adapter and SPI controller constructor calls remain unchanged.
  MII clock/reset coordination and physical CDC constraints are still required.

## 1.8.2

### Changed

- Use `Livt.Collections 1.4.3` to align buffered UART FIFO requests, acceptance
  and payload capture at the transfer edge.
- Clarify that transmit admission is independent of launch permission and
  physical frame completion.

### Added

- Single-slot transmit coverage for first-byte acceptance, full-queue rejection,
  clearing queued data and receiving only the subsequently accepted payload.

### Compatibility

- Existing UART constructors, scheduled methods, capacity parameters and frame
  settings remain unchanged.

## 1.8.1

### Added

- Publish package discovery metadata, the README, the changelog, and the MIT
  license with this version.

### Changed

- Update the `Livt.Collections` dependency to 1.4.2. Existing component APIs
  remain unchanged from 1.8.0.

## 1.8.0

### Added

- `MiiCompletionReceiver`: a Livt implementation of the PHY-to-MAC completion
  crossing using the `cross` keyword for its intentional raw context boundaries.
- Bounded native regression coverage for the completion stage count, coherent
  acknowledgement/fault association, 25 MHz and 2.5 MHz PHY clocks, an
  independent non-harmonic clock, clock pauses and coordinated reset.

### Changed

- `MiiAdapter` now consumes the completion receiver's MAC-domain outputs instead
  of directly reading transmitter-domain status. Completion control passes
  through two sampling stages; the held fault payload is published with the
  matching acknowledgement on the following MAC edge.
- Document the custom CDC protocol, compiler behavior, reset assumptions and
  physical integration responsibilities for MII.

### Compatibility and dependencies

- Existing `MiiAdapter`, Ethernet, memory, UART, I2C and SPI consumer APIs remain
  unchanged. Continue to use `Livt.Collections 1.4.0`.
- Building this release requires a Livt compiler with `cross` support. `cross`
  preserves the direct boundary for the user-implemented CDC mechanism; it does
  not add compiler-generated synchronization hardware or timing constraints.
- Integrators remain responsible for synchronizer placement, CDC constraints and
  physical sign-off. Both MII domains must assert reset together, and no new
  frame may be committed until the previous completion has been consumed.

## 1.7.0

### Added

- `IReadOnlyBlockDevice`: transport-independent scheduled access to media geometry,
  one retained block read, completion polling, byte access, cancellation and release.
- `BlockReadState` distinguishes Idle, Active, Complete and Failed. Accepted reads
  reserve the slot until release; only successful completion exposes payload bytes.
- Public documentation for block ownership, backpressure, disconnect/reset behavior
  and provider-selected block sizes, storage and timing.

### Compatibility and dependencies

- Existing APIs remain unchanged. Continue to use `Livt.Collections 1.4.0`.
- The new contract introduces no USB or filesystem dependency and imposes no fixed
  block size, memory implementation or scheduled-call cycle count.

## 1.6.0

### Added

- `SequentialRam<T, CAPACITY = 64, STYLE = MemoryStyle.Block>`: compact scheduled
  storage implementing `IRam<T>`, with one command path and no internal arbitration.
  Each operation must complete before the next begins, including calls from
  different processes. The default backend requests block RAM.
- Regression coverage for read/write ordering, invalid addresses, non-power-of-two
  capacity and 64-bit payloads in a single-cell memory.

### Changed

- Document when to use sequential access, arbitrated `Ram` access or direct
  signal-level memory ports, with configurable storage backends.

### Compatibility and dependencies

- Existing public APIs remain unchanged.
- Cells survive reset and unwritten cells are unspecified. Reset cancels a pending
  operation and clears the read response. Invalid reads return zero; invalid writes
  leave memory unchanged.
- Continue to depend on `Livt.Collections 1.4.0`.

## 1.5.0

### Added

- `ISPITransactions` and `SPITransactions`: scheduled, exclusive Mode 0
  transactions over an owned `SPIMaster`, with context-derived timing.
- `ISPIFlash` and `SPIFlash`: JEDEC identification, buffered reads, page-fragment
  programming, aligned sector erase, write-enable checks and bounded readiness
  polling for single-lane SPI NOR with 24-bit addresses (up to 16 MiB).
- Consumer-selected flash staging storage through `MemoryStyle` and an optional
  `IRam<byte>` provider. Block-style RAM is the default; distributed RAM and
  custom storage implementations are supported.
- `ArrayRam<T, CAPACITY>`: scheduled, resettable logic-array storage implementing
  `IRam<T>`, for consumers that need zeroed payload on reset.
- Regression coverage for transaction timing across clock contexts, flash
  commands and failure paths, staging storage, and array-backed memory.

### Changed

- Split SPI bit advancement into an explicit state to retain transfer phase
  transitions. SPI transfer timing tests cover byte reception and clock edges.
- Document flash ownership, staging initialization, timeout behavior, storage
  selection and board integration requirements.

### Fixed

- Keep MII discard metadata stable until transmit acknowledgement. Late abort or
  link loss now affects only the MAC-domain completion result, avoiding an unsafe
  update across clock domains. Add late-abort/link-loss regression coverage and
  document bounded mailbox payload timing.

### Compatibility and dependencies

- Existing public APIs remain available. Depend on `Livt.Collections 1.4.0`.
- `SPITransactions` defaults to a 100 ns half-period and requires at least five
  context ticks per half-period; choose a longer duration for slower contexts or
  registered physical adapters. Do not assume a fixed byte-transfer cycle count.
- Flash capacity and geometry must match the device. The driver does not clear
  protection bits, perform chip erase, or manage application partitions.
  Program completion means the device is ready; read back to verify contents.
- Inferred RAM payload survives reset; `ArrayRam` resets its payload to zero.
  Flash staging initializes to zero on first use after reset with every backend.

## 1.4.0

### Added

- Full-duplex MII media adapter with independent PHY RX/TX clocks, block-memory
  asynchronous FIFOs, complete-frame TX commit, and 10/100 Mb/s operation.
- DP83848 PHY identification, MII selection, full-duplex negotiation, link/speed
  monitoring, bounded reset polling, and retry after MDIO errors.
- Livt tests for both media clock rates, repeated frames, abort/reuse, malformed
  receive events, overflow, and PHY recovery. Board qualification remains separate.

### Compatibility and dependencies

- Existing MAC, RMII, UART, I2C, SPI, and RAM APIs remain unchanged.
- Use `Livt.Collections 1.4.0` for the asynchronous FIFO implementation.
- MII requires a 50 MHz MAC context, separate PHY RX/TX contexts, coordinated
  asynchronous reset assertion, local reset release, and board CDC/I/O constraints.
- Full duplex only; no half-duplex collision handling or pause-frame flow control.

### Changed

- Keep MII fixtures and helpers as ordinary files under `tests/`, registered in
  the package test catalog; remove development-only verification projects.

## 1.3.0

### Added

- Consumer-selected I2C bus frequency through `I2CMaster<BUS_FREQUENCY,
  STRETCH_TIMEOUT>`, defaulting to `100000Hz` and `1ms`. Phase and timeout
  counts derive from the inherited clock context.
- Bounded clock stretching with `HasTimedOut()`. Timeout completes the command,
  releases both open-drain requests, clears ACK/data, and permits later commands.
- `HalfPeriodTicks()` for inspecting context-derived I2C phase timing.
- Livt tests for measured bus phases at 50 MHz and 100 MHz, configurable bus
  frequency and timeout, line release, and successful reuse after timeout.

### Changed

- Replaced stale links to absent verification reports with maintained tests and
  hardware guidance.

- I2C timing supports standard-mode frequencies from 1 Hz through 100 kHz;
  state transitions, input sampling and stretching can reduce the achieved rate.
- I2C timeout and NACK are distinct outcomes. ACK and NACK queries both return
  false after a timeout; callers must check `HasTimedOut()` before reading data.
- Documented I2C ownership, clock/reset, acceptance and completion conventions.

### Upgrading from 1.2.0

- Existing `new I2CMaster(bus)` calls retain the default 100 kHz target rate.
  Timing now adapts to the consumer clock instead of assuming 100 MHz.
- Clock stretching no longer waits indefinitely: the default limit is 1 ms per
  continuous released-SCL wait. Select a longer positive `STRETCH_TIMEOUT` for
  devices that need it. This is not a whole-transaction deadline.
- After `HasResult()`, check `HasTimedOut()` before ACK/NACK or byte results.
  A newly accepted command or `ClearResult()` clears the timeout status.
- The fixed public `CLOCK_HZ` and `I2C_HZ` constants have been removed. Use the
  consumer context and `BUS_FREQUENCY` configuration instead. Use the instance's
  `HalfPeriodTicks()` rather than assuming a fixed 500-tick phase.
- Timeout releases the controller's lines; it cannot release a target's stuck
  output and does not generate recovery pulses or guarantee a STOP condition.
- Fast-mode timing, multi-controller arbitration and 10-bit addresses remain
  unsupported.

## Earlier releases

This changelog starts with 1.3.0. Earlier release history remains in Git.
