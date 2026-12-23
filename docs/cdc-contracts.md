# Endpoint protocols

For implementation substitution and author responsibilities, see
[Custom crossing components](custom-cdc.md).
For a use-case overview and links to examples, see
[Synchronization examples](cdc-examples.md).

The `Livt.IO.Cdc` interfaces describe transfer semantics, not synchronizer
implementations by themselves. The standard adapters below implement selected
mechanisms. They require compiler support for asynchronous contexts, context
references and endpoint protocols. They do not change existing Livt
function/field `sync` transactions.
Declaring or implementing an interface does not prove a crossing safe.

Context annotations describe **where** signals originate. Protocol annotations
describe **how** information is transferred. Signals from one context can use
different protocols. An adapter supplies its input contract; its consumer-side
output belongs to the consumer context and should not be synchronized again.

## Level observations

`ILevel.value: out logic`, marked `@Level`, exposes the current observed value.
An external scalar `in logic` or `in bool` has sampled-level semantics by default
when the compiler classifies it as an external synchronization input. This is
not a default for ordinary stored-field transactions, buses, clocks or resets.

A level receiver may miss transitions. It does not count edges, debounce a
button or acknowledge a producer. Until the synchronizer has filled after reset,
its output is not a valid observation; the implementation must specify its
startup value and settling interval. No validity signal is implied by `ILevel`.

## Toggle events

`IToggleEvent.event: out logic` is marked `@ToggleEvent(MinSpacing=2)`.
Every change of phase represents one event. `MinSpacing` is an explicit,
compile-time producer guarantee measured in destination clock cycles, not a
request to create a timer or throttle the source. A receiver requiring four
cycles cannot accept a source promising only two; a slower source can satisfy a
faster receiver's requirement. Custom contracts may declare a larger interval.

Two cycles is only the minimum admissible declaration, not a universal lossless
CDC guarantee. The chosen implementation, clock relationship and physical
metastability assumptions determine the required interval. There is no
backpressure. Use an acknowledged transfer when event loss is unacceptable.
Both endpoints must establish phase zero and complete receiver startup before
traffic begins. Independent reset during traffic can lose or invent an event;
stop traffic and reinitialize both endpoints together.

### Toggle receiver

`ToggleSynchronizer<MIN_SPACING=2>` takes an asynchronous origin and a live,
toggle-encoded `input`. Its `pulse: out logic` is asserted for one destination
cycle for each observed phase change. The source must declare `@ToggleEvent`
with spacing at least `MIN_SPACING`; this parameter is a source guarantee, not
a generated delay. The receiver uses the shared two-stage level primitive and
a final-phase observer. Direct `sync` on a toggle endpoint produces the same
pulse and also supports a known clocked origin.

```livt
@AsyncContext("External event source")
origin: IAsyncContext
@RefContext(origin)
@ToggleEvent(MinSpacing=4)
public event: in logic

receiver: ToggleSynchronizer<4>
new()
{
    receiver = new ToggleSynchronizer<4>(origin, event)
    receiver.context = this.context
}
```

Observe `receiver.pulse` every destination cycle. It is not a pending-event flag
or a consuming operation: scheduled code can miss it while busy, and multiple
readers observe the same pulse. A held source phase does not repeat an event.
The pulse appears after the second sampling edge in RTL simulation; real
metastability can delay observation. Register attributes and scoped first-stage
constraints are inherited from the level primitive.

Both sides must establish phase zero and finish receiver startup before sending
events. Reset suppresses the pulse and clears receiver history according to the
destination reset style. Resetting only one side during traffic is not supported.
No event-delivery guarantee applies while the destination clock is stopped;
resume traffic only after the agreed startup procedure. Use acknowledgement or
buffered transfers when events must wait for an unavailable consumer.

## Coherent handshakes

`IHandshake<T>` is producer-oriented: `request: out logic`,
`acknowledge: in logic`, `data: out T`. It is an ordinary interface, without
compiler-recognized annotations or member-name conventions. Its library contract
is a four-phase transfer with one outstanding payload:

1. The producer makes data stable and raises request.
2. The consumer captures the payload once; acknowledge rises only after
   application acceptance.
3. The producer observes acknowledge and lowers request.
4. The consumer observes request low and lowers acknowledge.

The producer holds data through completion and starts another transfer only
after acknowledge returns low. Request and acknowledge start low. Reset aborts
an outstanding transfer; both endpoints must return to idle before traffic
resumes. Progress requires both clocks to run and the consumer to acknowledge.
Synchronizing each payload bit independently is not an implementation of this
contract. The adapter must enforce bundled-data stability and physical timing.

### Handshake adapter

Use `HandshakeSynchronizer<T>` for occasional commands, configuration changes or
coherent status words when the producer can wait for completion. Its constructor is:

```livt
new(writeDomain: IContext, readDomain: IContext,
    writeRequest: in bool, writeData: in T, readReady: in bool)
```

`acknowledge` belongs to the write domain. `readValid` and `readData` belong to the
read domain, including their context metadata when forwarded. Request and data
are write-domain inputs; readiness is a read-domain input. The output remains
valid with stable data until a read edge accepts `readValid && readReady`.
Acknowledgement returns through a protected level receiver only after acceptance.
The producer then lowers request and waits for acknowledgement to fall before
changing data or starting another transfer. Exactly one transfer is outstanding.

The receiver synchronizes request and captures the held payload once. It does
not synchronize each data bit independently. A stopped clock stalls progress;
the producer must retain request and data. Both domains must reset together with
traffic stopped. Reset aborts the transfer; restart both sides in the idle phase
before retrying. There is no independent-reset recovery or exactly-once guarantee
across reset. Keep synchronous resets asserted until both clocks can sample them.

These Boolean control ports correspond to the request/acknowledge contract above.
When connecting the logic-valued `IHandshake<T>` interface, explicitly map logic
high to `true` and drive acknowledgement as a logic level. No producer clock or
acknowledgement is invented for an arbitrary asynchronous bus.

`sync` on a scalar control conditions only that signal. It does not acknowledge
the interface or accept a payload. Construct the adapter explicitly; its
implementation composes scalar synchronization and held-data protocol logic.

## Streams

`IStream<T>` is producer-oriented: `valid: out logic`, `ready: in logic`,
`data: out T`. This ordinary interface describes a local synchronous endpoint:
a transfer occurs on a rising edge with valid and ready asserted. While valid is asserted
and ready is low, the producer keeps valid and data stable. Each accepted beat
is consumed once and in order. Payload is unspecified while valid is low.

At reset, valid is low and acceptance is disabled. Both sides of a crossing
must finish reset/startup before traffic resumes; reset may discard queued
data. An asynchronous bridge has a local endpoint in each clock domain and
must buffer transfers and propagate backpressure. A direct ready/valid wire
across unrelated clocks is not safe. `Livt.Collections.AsyncFifo` already
provides two-clock storage, but its push/pop and registered-read-response API
needs an adapter; it is not renamed or duplicated by this interface.

There is no built-in stream annotation or automatic FIFO inference from `sync`.
Capacity, storage and backpressure are visible choices in the component API.

### Stream adapter

Use `StreamSynchronizer<T, CAPACITY=256, STORAGE=AsyncFifoArray<T, CAPACITY>>` for
ordered samples, bytes or packet tokens where buffering must absorb temporary
rate differences. Its constructor is:

```livt
new(writeDomain: IContext, readDomain: IContext,
    writeValid: in bool, writeData: in T, readReady: in bool)
```

`writeReady` belongs to the write domain. `readValid` and `readData` belong to the
read domain. The source advances only on a write edge with `writeValid && writeReady`;
the consumer accepts on a read edge with `readValid && readReady`. Hold valid and
data stable while stalled. Boolean controls map to the corresponding logic-level
`IStream<T>` fields at the wiring boundary.

The adapter reuses `Livt.Collections.AsyncFifo`, rather than implementing another
queue. `CAPACITY` must be a power of two between 2 and 1,048,576. It counts FIFO
storage; the registered read response and two destination buffer slots can hold
additional in-flight values. Space is reserved before popping, so a pending FIFO
response cannot overwrite a stalled output. For example, request distributed storage:

```livt
bridge: StreamSynchronizer<logic[16], 64,
    Livt.Collections.AsyncFifoDistributedRam<logic[16], 64>>
```

Reset discards queued data. Stop traffic and reset both domains together. Each
startup endpoint holds clear until both endpoints have observed the cleared
pointers; a persistent prepared flag makes this handshake independent of clock
ratio. Transfers remain disabled until the clear acknowledgements have fallen.
No fixed number of startup cycles is promised: both clocks must run. Keep
synchronous resets asserted until both domains have sampled them, including when
restarting a stopped clock. A stopped clock delays startup or eventually causes
backpressure. Independent reset during traffic is unsupported. `STORAGE` retains
the existing FIFO storage contract and synthesis preferences, not a promise of
a particular memory primitive.

The adapter's tests score accepted edges rather than scheduled status reads.
They cover packed payload integrity and ordering, stable stalled outputs,
pending read responses, minimum capacity, default array and distributed storage,
unequal clock ratios and phases, stopped/resumed clocks and reset flush.
Reset starts a new stream; exactly-once delivery across reset is not guaranteed.

These are digital functional checks, not physical CDC sign-off. The underlying
FIFO still requires preserved Gray-pointer sampling stages, suitable pointer
bus-skew/max-delay constraints and reviewed payload-storage timing; see
Livt.Collections' asynchronous-FIFO hardware notes. Vendor attributes on scalar
`sync` receivers do not automatically constrain the custom FIFO pointer paths.

### Cycle-level wiring

Wire adapter outputs in a combinational process and consume those local signals
at clock edges. Scheduled public-field access can add a sampling cycle and is not
appropriate for these ready/valid decisions. For example, in the receiving domain:

```livt
valid: bool
data: logic[16]

process Wiring[]()
{
    valid = bridge.readValid
    data = bridge.readData
}

process Consume()
{
    state {
        if (valid && ready) {
            // Accept data here, on this destination clock edge.
        }
    }
}
```

The process clock must match the corresponding port domain. Apply the same wiring
pattern to source-side `writeReady` or `acknowledge`. See the complete executable
example in [CdcTransferTest](../tests/cdc/CdcTransferTest.lvt).

### Physical integration

Use synthesizable data payloads; clocks, resets and component references are not
payload protocols. Both adapters require real source/destination clocks. Control
receivers share the level primitive's register protection and scoped entry
constraints. The handshake's return acknowledgement is registered before crossing.

The bundled handshake payload still needs a settling-time constraint consistent
with the destination capture interval and the external producer's hold contract.
FIFO Gray pointers need register preservation, maximum-delay and bus-skew
constraints, with inter-stage paths remaining timed. A clock-group false path is
not a substitute for those requirements. Follow the underlying FIFO's hardware
integration guidance and review the actual board's CDC/timing reports. The focused
out-of-context synthesis tests are structural checks, not physical CDC sign-off.

## Validation and implementation boundary

Scalar protocols apply to directional scalar fields and constructor parameters.
Handshake/stream annotations apply to complete interfaces or interface-valued
endpoints with the required fields and directions. Resolved built-in annotations
provide meaning; naming a custom interface `IStream` does not. Constructor
connections and forwarding preserve contracts and reject incompatible relabelling.
Ordinary type checking still checks payload type compatibility.

External scalar level, reset and toggle-event `sync` are supported. Whole handshake
and stream transfers use the explicit adapters above; scalar or whole-interface
`sync` must not be mistaken for these multi-port operations. Unsupported automatic
selections remain errors. An explicitly implemented adapter can use `cross` for its intentional
raw access, but remains responsible for CDC correctness and physical constraints.

## Continuous level synchronizer

`LevelSynchronizer<STAGES=2>` implements `ILevel`. It samples continuously in its
destination context and exposes only the final stage. The compile-time stage
count must be at least two. Its implementation uses ordinary `sync`, so direct
scalar synchronization and the explicit component share the same hardware
primitive, rather than two independently maintained algorithms.

```livt
@AsyncContext("External readiness")
origin: IAsyncContext

@RefContext(origin)
public ready: in logic

receiver: Livt.IO.Cdc.LevelSynchronizer<3>

new()
{
    receiver = new Livt.IO.Cdc.LevelSynchronizer<3>(origin, ready)
    receiver.context = context
}
```

Read `receiver.value` in the receiving context. Alternatively, use `sync ready`
directly; `@Level(Stages=3)` on the input selects three stages instead of two.
Direct `sync` also supports foreign clocked origins declared with `@RefContext`.
The explicit component currently accepts an asynchronous `IAsyncContext` origin.

All stages start at zero and reset to zero using the destination context's reset
style. With reset inactive, a stable input reaches the output after the selected
number of destination edges. A clocked consumer executing on that edge observes
the pre-edge value. The chain runs even when no function is being called. It can
miss short pulses and does not debounce signals or count events. Asynchronous
reset release requires a safely released destination reset.

The compiler preserves a live input path before the chain and shares direct
observations only when source, destination and implementation settings match.
Vivado templates supply scoped first-stage timing exceptions, alongside the
generated register attributes; inter-stage paths remain timed. Other vendor
flows require equivalent constraints and review. RTL simulation does not prove
metastability reliability or replace implementation-level CDC qualification.

## External reset conditioning

`ResetSynchronizer<STAGES=2, POLARITY=ResetPolarity.ActiveHigh, ASSERTION_MODE=ResetAssertionMode.Asynchronous>`
implements `IReset`, whose `value: out reset` is always active-high and belongs
to the receiving clock domain. The explicit component accepts an `IAsyncContext`
origin and an `in reset` signal. It uses `@ResetConditioning` and ordinary `sync`
internally; custom components can use the same explicit contract. Direct reset
`sync` also supports a known clocked source through `@RefContext`.

The default asynchronously asserts reset and synchronously releases it after
`STAGES` destination rising edges with the input inactive. All stages start
asserted, including when the input is already inactive at power-up. Only the
final stage is exposed. With the clock stopped, assertion still works and release
waits for the clock to resume. The input pulse must satisfy the target device's
minimum asynchronous reset/preset pulse width; simulation cannot establish that
electrical guarantee. The clock must be stable before release is permitted.

With `ASSERTION_MODE=ResetAssertionMode.Synchronous`, both transitions traverse the sampled pipeline.
Assertion and release each take `STAGES` sampling edges. The input must stay
asserted long enough to be reliably sampled; a short pulse can be missed and no
transition propagates while the clock is stopped. This option is deliberate,
not inferred from the application's synchronous reset policy. `POLARITY=ResetPolarity.ActiveLow`
normalizes an active-low external input; the output remains active-high.

For example, an active-low external reset with immediate assertion uses:

```livt
conditioner: Livt.IO.Cdc.ResetSynchronizer<
    2,
    Livt.IO.Cdc.ResetPolarity.ActiveLow,
    Livt.IO.Cdc.ResetAssertionMode.Asynchronous
>
```

Both enums belong to `Livt.IO.Cdc`. They describe the input conditioning policy,
not the downstream registers' `ResetStyle`. Calls that omit these arguments,
such as `ResetSynchronizer<2>`, retain the defaults. Replace explicit boolean
arguments with the corresponding enum values when updating existing code.

The conditioner uses only its context's **clock**, not its context's reset.
Consequently its output can supply that same context's reset without a dependency
cycle. Its raw input must never be fed from its conditioned output. Bind the
destination clock explicitly when taking ownership of the context wiring:

```livt
component ResetBoundary
{
    @AsyncContext("External reset")
    origin: IAsyncContext
    @RefContext(origin)
    public rawReset: in reset
    public clk: in clock

    conditioner: Livt.IO.Cdc.ResetSynchronizer<2>

    new()
    {
        conditioner = new Livt.IO.Cdc.ResetSynchronizer<2>(origin, rawReset)
        conditioner.context = this.context
        this.context.clk = clk
        this.context.rst = conditioner.value
    }
}
```

Consumer registers still follow their context's `ResetStyle`. Synchronous-reset
registers act only at clock edges, even though the conditioner can assert its
output asynchronously. Asynchronous-reset registers respond without a clock edge.
No reset conditioner is silently inserted into existing transaction hardware.

One conditioner may fan out to consumers in the same destination domain; use a
separate instance for each independent destination clock. Identical direct
observations within a component share only matching source, destination, polarity,
depth and assertion settings. Custom or opaque implementations may implement
`IReset` and use explicit `cross` internally, but the interface alone does not
certify their electrical behavior or constraints.

Vivado constraints target the raw-reset preset/clear pins in asynchronous mode,
or only the first data pin in synchronous mode. Inter-stage paths and downstream
reset recovery/removal remain timed. Other vendors and whole-board clock/reset
integration require their own physical review.
