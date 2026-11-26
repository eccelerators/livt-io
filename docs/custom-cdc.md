# Custom crossing components

Use a standard receiver unless your protocol, reset policy, device or verified
external implementation needs something different. Custom adapters use ordinary
interfaces and explicit contexts. There is no universal `IAsync<T>.Read()`:
observing a level, consuming an event and acknowledging a payload are different
contracts. Construct the chosen adapter explicitly; it is not automatically
registered as a replacement for `sync`.

## Implementing the same contract in Livt

This digital example implements `ILevel`, just like `LevelSynchronizer`:

```livt
using Livt.IO.Cdc

component CustomLevel : ILevel
{
    origin: IAsyncContext
    @RefContext(origin) public input: in logic
    meta: logic
    sample: logic

    new(source: IAsyncContext, @RefContext(source) input: in logic)
    {
        origin = source
        this.input = input
    }

    process Capture()
    {
        state { meta = cross this.input; sample = meta }
    }

    process Output[]() { value = sample }
}
```

The input retains its declared asynchronous origin. `cross this.input` is an
intentional raw read; it inserts no registers or timing constraints. The clocked
state supplies the registers: `sample` receives the previous `meta`. The output
belongs to the adapter's execution context. A consumer in that context reads it
normally, without another `sync`.

This example is **not a physically qualified synchronizer**. The author must
provide suitable preservation/placement attributes and scoped timing constraints,
check metastability containment, and qualify reset release on the target FPGA.
Use the standard level component when those custom implementation responsibilities
are not needed. Its compiler-owned primitive supplies the standard protection.

## Substituting implementations

```livt
component LevelConsumer
{
    source: ILevel
    public observed: out logic
    new(source: ILevel) { this.source = source }
    process Observe[]() { observed = source.value }
}
```

Pass a standard, custom or opaque-backed `ILevel` receiver to this constructor.
The consumer stays unchanged. A generic consumer can use `T: ILevel` to retain
the concrete provider type. Both forms preserve domain checking: an interface
does not erase the receiver's context or make an unsynchronized connection safe.

## Opaque HDL

Declare an ordinary `@Opaque` component for external RTL and wrap its raw input:

```livt
@Opaque
component LevelPrimitive : ILevel { public input: in logic }

component OpaqueLevel : ILevel
{
    origin: IAsyncContext
    @RefContext(origin) public input: in logic
    primitive: LevelPrimitive
    new(source: IAsyncContext, @RefContext(source) input: in logic)
    {
        origin = source
        this.input = input
        primitive = new LevelPrimitive()
    }
    process Wire[]()
    {
        primitive.input = cross this.input
        value = primitive.value
    }
}
```

Package the matching HDL using the existing opaque-component mechanism. It owns
the actual synchronizer and must implement the declared ports and reset policy.
The wrapper introduces no second synchronizer. Opaque declarations are trusted
contracts, not proofs about the HDL internals. Include the implementation's
constraint files and integration instructions in the package; `cross` does not
derive or install custom constraints automatically.

## Defining another protocol

Define a separate interface when semantics differ. For example, a qualified-level
interface can expose `value` and `settled`: three equal destination samples assert
`settled`, a changed sample clears it, and reset clears its history. Build that
component on an `ILevel` receiver rather than crossing the raw input again.
Document when the value is meaningful and whether transitions may be missed.
For request/response protocols, also specify acceptance, completion, payload
stability, backpressure, interrupted transfers and reset recovery.

A name or interface implementation does not teach `sync` a new protocol. Use
explicit composition for custom protocols. Do not annotate them as a standard
family unless they really preserve that family's contract.

## Validation and verification

`cross this.input` requires a public directional input. Cross-component reads
also remain supported. Operands must be scalar primitive values or one-dimensional
logic vectors, with resolvable source and destination contexts. Calls, writes,
stored own fields, arbitrary expressions and nested `sync`/`cross` are rejected.
A vector read alone provides no coherence guarantee.

Review generated `*.vhd.cdc.json` metadata, simulate reset/startup and protocol
behavior, inspect generated registers and opaque connections, then perform
target-specific CDC and timing qualification. Compiler validation checks the
declared structure and contexts, not the physical safety of a custom circuit.
