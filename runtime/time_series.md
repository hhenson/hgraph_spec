Time-series types
=================

Status: draft. See [Evidence](https://github.com/hhenson/hgraph_spec_audit/blob/main/runtime/evidence.md) for implementation status.

A time-series is a value that changes over time. It is what flows along every
edge of a graph, what every node reads and writes, and the thing that makes
the runtime incremental: a time-series knows not only what it is, but what
about it changed in this cycle.


Concept
-------

### What every time-series has

The timestamp definitions below describe owned outputs. Inputs reflect them
or add child-change, sampling and binding observations (TS-7, TS-14–TS-15).

| Property | Meaning |
|---|---|
| **value** | Its current state. Persists from cycle to cycle until changed |
| **delta value** | What changed in this cycle, and only that |
| **last modified time** | The evaluation time of its latest tick; *never* if it has not ticked, or has been invalidated |
| **valid** | It has a value: its last modified time is not *never* |
| **modified** | It ticked in this cycle: its last modified time equals the evaluation time. Nothing else makes it modified |
| **invalidated** | An owned scalar was cleared in this cycle and ends invalid. A directly bound scalar input observes the same transition (TS-7) |
| **all valid** | For a collection: it is valid and so is each of its immediate children. One level; never recursive |

A **tick** is a modification. Reading the value of a time-series that is not
valid gives **nil**; so does reading the delta of one that is not modified.

Valid does not mean non-empty. A set that has ticked and holds nothing is
valid; a set that has never ticked is not.

### Outputs and inputs

An **output** owns a time-series: the value, the delta, the last modified
time. It belongs to the node that writes it, and only that node, in its own
evaluation, changes it. The output may hold its value in whatever form is
efficient and change it in place from one cycle to the next. Everything else
sees the value **read-only**, and sees it **stable**: once the owner's
evaluation is over, what the output shows does not change for the rest of
the cycle. A reader that wants to keep what it saw beyond the cycle takes a
**copy** (see Scalar types). A forwarding endpoint owns no time-series: it
shows an owned output, and which one can change when what it follows moves
(see Binding).

An **input** belongs to a node that reads. An input **bound** to an output is
a view of that output — it is **peered** with it — and owns no output value: asking
the input for its value asks the output.

Not every input is peered. A collection input whose children are bound
separately to different outputs is **non-peered**: it exists only on the
input side, with local state driven by its children. It removes a collection-
assembly node: its observations should match that node's result. This usually
saves work for one consumer; several consumers may favour a shared node and
output. That is a cost choice, not a different collection contract.
An input may also be **local**, holding a time-series of its own with no
output behind it.

An input is **active** or **passive**, or, for a collection with
membership, **structural**. A notification on an active input schedules its
node. A passive input is just as readable, and keeps track of what it has
seen, but wakes nothing. A structural input wakes its node when members come
and go and not when their values tick (see Node, NOD-28).

Selecting `shared[key]` while wiring a mapped graph observes the selected
element, not every value in `shared`. Passing the dictionary whole at the
map boundary does not change that subscription. For an existing element of
a stable dictionary, notification and mapped-child selection should visit
the affected consumers, including whole-value consumers, without visiting
unrelated mapped keys. Membership changes notify the affected key lookups.
Initialization and source replacement can require wider work. See
**REF-MAPPED-SHARED** in
[Reference cases](cases_references.md).

A lookup of one dictionary key observes that key's membership, including while
absent. Inserting or removing another key does not notify the lookup. Changing
the selected key or replacing the dictionary source may change its reference;
value ticks reach consumers through the selected child. See
**REF-KEYED-LOOKUP** in [Reference cases](cases_references.md).

### Notification

A time-series **notifies** whoever is watching it when its state changes.
Every tick notifies. So do two things that are not ticks: **becoming
invalid**, and some **changes of binding**. Notification is what wakes nodes
(see Graph); *modified* is what a woken node reads to find out what changed.
The two usually coincide. A wholly invalid fixed input reads unmodified.
Within a still-valid assembled structure, child invalidation is a local change
observation (TS-7). A node may also be scheduled with no modified input and
discover the change through *valid*.

HGL handler activation subscriptions include these invalidation notifications.
A top-level `modified(input)` selector subscribes to them even when the input's
ordinary `modified` observation is false. Unsubscribed or passive inputs do not
independently activate processing on invalidation. See
[handler validity handling](../language/docs/user-guide/functions.md#invalidation-and-notification-subscriptions)
for declared validity constraints and manual checks.

### The kinds

| Kind | In HGL | What it is |
|---|---|---|
| **TS** | `f64`, `atomic<T>` | One scalar value that changes over time |
| **TSB** | a `struct`, a tuple | A bundle of named time-series, each ticking on its own. A tuple is a bundle with positions for names |
| **TSL** | `list<T, n>`, `list<T>` | A list of time-series: a positive fixed number of positions, or a list that grows and shrinks at its end |
| **TSS** | `set<T>` | A set of scalar values, with what was added and removed |
| **TSD** | `dict<K, V>` | A dictionary from scalar keys to time-series, whose keys come and go while the graph runs |
| **TSW** | `rolling<T, size>` | A window over the most recent values of one scalar: the last *n* ticks (a **tick window**), or the last span of time (a **duration window**) |
| **REF** | — | A reference to another time-series: a value that says *which* time-series, not what it holds |
| **SIGNAL** | `signal` | A tick with no payload |

TSB, TSL and TSD are **collections**: they contain child time-series. A child
is a complete time-series in its own right, with its own value, delta and
last modified time. TSS and TSW hold scalar values and have no children.


Relationships
-------------

```mermaid
classDiagram
    direction TB
    class TimeSeries
    class TimeSeriesOutput
    class TimeSeriesInput
    class TimeSeriesType
    class ScalarType
    class Reference
    class Node

    TimeSeries <|-- TimeSeriesOutput
    TimeSeries <|-- TimeSeriesInput
    TimeSeries "0..*" --> "1" TimeSeriesType
    TimeSeriesType "0..*" --> "0..*" ScalarType : carries
    TimeSeriesOutput "1" *-- "0..*" TimeSeriesOutput : children
    TimeSeriesInput "1" *-- "0..*" TimeSeriesInput : children
    TimeSeriesInput "0..*" --> "0..1" TimeSeriesOutput : bound to
    TimeSeriesOutput "1" --> "0..*" TimeSeriesInput : notifies
    Node "1" *-- "0..1" TimeSeriesOutput : ordinary output
    Node "1" *-- "0..1" TimeSeriesInput : input bundle
    Reference ..> TimeSeriesOutput : designates
```

- A time-series **has** a type, and its type says which scalar types it
  carries (see Scalar types). From the type alone one can say what its value
  looks like and what its delta looks like (the table under State).
- A collection **owns** its children. A child's tick is a tick of its parent,
  and so of every ancestor up to the output or input at the top.
- An input is **bound to** at most one output. An output **notifies** any
  number of inputs. Binding can change while the graph runs.
- A binding can be made at any level: a whole bundle input to a whole bundle
  output, or one field of a bundle input to anything of the right type.
  Everything beneath a peered input is part of that one binding.
- A **reference** designates an output without being bound to it. It is a
  scalar value, and travels through the graph as one.


State
-----

### Common state

| Item | Held by | Notes |
|---|---|---|
| value, delta | An output; a local input | A peered input has none of its own |
| last modified time | Outputs and local input observation state | A plain peered input reports its output's; sampling and assembled child changes add local observations |
| watchers | An output | The inputs bound to it |
| bound to | An input | An output, or nothing |
| role | An input | Peered, non-peered or local. A reference may change a fixed collection between whole-output and child bindings |
| active | An input | Active, passive or structural. Set from the node type when the node starts; the node may change it |

A **non-peered** fixed input is valid when any child is valid, and all valid
when itself and every child are valid. While it remains valid, child ticks
and invalidations update its change time; modified means that time is now.
A directly bound scalar child reports its own clear. Its value and delta are
nil, its last modified time is *never*, and it reads unmodified. An idle
read of the assembled parent retains the parent's change time.

When the whole structure becomes invalid, its time and descendant observation
state reset to *never*, unmodified. Binding to an invalid target also clears
old sample state (TS-14). Implementations may cache these observations from
child events; reads need not scan children (TS-27).

```mermaid
stateDiagram-v2
    [*] --> Unbound
    Unbound --> Bound : bind
    Bound --> Unbound : unbind
    Bound --> Bound : rebind
    note right of Unbound : not valid, whatever it last saw
    note right of Bound : shows its output
```

### Value and delta, by kind

| Kind | Value | Delta | All valid |
|---|---|---|---|
| TS | The scalar | The same scalar | Same as valid |
| TSB | Every declared field, with nil for an invalid child | The valid modified fields, by name, each with its own delta | Every field valid |
| TSL, fixed | The elements, by position | Modified children by index and indices that lost their value (TS-32) | Every element valid |
| TSL, growing | The elements, by position | As for a fixed list, plus the new length on a size change; removed indices include the dropped tail (TS-32) | Every element valid |
| TSS | The set | The elements **added** and the elements **removed** | Same as valid |
| TSD | The live keys, each with its child's value — nil where the child is not yet valid | The keys **removed**, and the modified keys each with its child's delta. Which keys were **added** in this cycle is asked of the dictionary; it is not a separate part of the delta | Every live key's child valid. Removed keys do not count |
| TSW | The values in the window, oldest first, each with the time it arrived | An incremental delta with clear, addition and timestamped removals, or a timestamped whole-window replacement (TS-30) | The window holds its minimum: enough ticks, or enough span |
| REF | The reference | The reference | Same as valid |
| SIGNAL | True | True | Same as valid |

A valid TSB value has its full declared structure, recursively. A named bundle
is a struct, not a sparse map. An invalid nested bundle occupies its field as
nil; a wholly invalid bundle reads nil. Deltas remain sparse (TS-24).

A TSW is valid from its first value. Only *all valid* waits for the minimum.


Behaviour
---------

### A tick

```mermaid
sequenceDiagram
    participant A as Node A, in eval
    participant O as Output
    participant P as Its parent, if any
    participant I as An input bound to it
    participant G as Graph schedule

    A->>O: write
    O->>O: last modified time becomes the evaluation time
    O->>P: a child changed
    P->>P: last modified time becomes the evaluation time
    O-->>I: notify on becoming modified
    Note over O,I: Invalidation also notifies (TS-7)
    I->>I: record the notification, and pass it up any non-peered parents
    opt the input is active
        I->>G: schedule node B for now
    end
```

- An admitted publication of the value a time-series already holds is still
  a tick. Equal scalar values may carry a signal. For REF, an explicit
  publication can wake a REF reader while an unchanged designation leaves
  the ordinary follower bound to the same target (TS-16).
  An operator may suppress an equal scalar result before publication; a
  conformance adapter must identify that boundary.
- Further writes while already modified do not notify again; the final
  delta describes the net change. Invalidation notifies separately (TS-7).
- The delta is read through *modified*: in any later cycle it reads nil,
  whatever was there. Nothing sweeps deltas away at the end of a cycle, and
  nothing needs to.

### Becoming invalid

An output can lose its value. Its last modified time goes back to
*never*, so it reads not valid and not modified, and its value reads nil. Its
children, if it has any, become invalid with it. Its watchers are notified,
and its owned parent is told a child changed, so that parent reads modified
in that cycle. A still-valid assembled input records the change on its child
view and parent, as an assembly node would. The producer stays invalid and
unmodified. If the assembled structure becomes invalid, all its observation
times reset to *never* instead (TS-26).

### Collections within a cycle

- **Sets.** Adding and then removing the same element in one cycle cancels
  out: it appears in neither *added* nor *removed*. The set has still ticked.
  *Added* and *removed* never share an element.
- **Dictionaries.** *Added* and *removed* are about **membership**. A key is
  added when it joins the dictionary, whether or not its child has a value
  yet, and removed when it leaves. A child becoming valid or invalid does not
  add or remove its key. A removed key and its child stay readable for the
  rest of the cycle: a node can see what was removed, and what it last held.
  Putting the key back in the same cycle gives back the *same* child, and the
  key is then neither added nor removed. After the cycle a removed key's
  child is gone, and inputs that were bound to it are unbound.
- **Growing lists** shrink only from the end. Removed elements are kept for
  the rest of the cycle in the same way, and growing again in that cycle
  brings the same elements back, with their values and times. Growth and
  truncation in one cycle net out: a list that goes from five to three to
  four elements reports positions from four removed and position three
  modified, and applying that delta in order — set the reported length, then apply the modified positions — reproduces the
  result. The list's own tick is the net change; a cycle in which it grew and
  shrank back to the same size with no element written is not a tick.

### Windows

A window holds the most recent values of one scalar, each with the time it
arrived. A **tick window** holds the last *n* values; a **duration window**
holds the values that arrived within the last span of time. Each has a
**minimum**: a number of values, or a span, below which the window is not
yet *all valid*.

An incremental **window delta** describes one modification of a window with
element type V. The held window is read separately, oldest first.

| Field | Meaning |
|---|---|
| `cleared` | True when the window was explicitly cleared, including when it was already empty. |
| `added` | Zero or one V. Applying the addition stamps it with the receiving evaluation time. Equal additions remain distinct arrivals. |
| `removed` | An ordered sequence of samples `{value: V, time: arrival time}`. It contains every eviction and every sample discarded by a clear, oldest first. Equal values and equal timestamps retain their multiplicity. |

A full tick window evicts its oldest sample on a push. A duration window
prunes samples strictly older than its maximum span when admitting a value.
A sample exactly that old stays. In a live graph, an owned duration window
at a fixed output path schedules the first evaluation instant at which
the oldest sample exceeds the span. At that time it publishes all due
removals, even while its producer is silent. A standalone window prunes
when explicitly mutated.

A clear followed by one push in the same evaluation publishes one delta.
If an eviction already removed a prefix in that evaluation, the delta
includes that prefix followed by the samples the clear discarded. The
new value remains in the window. Clearing an empty window still publishes.
An idle read has no current delta. Capturing a delta retains its samples
independently of later window mutations.

For an incremental mutation the Python `delta_value` compatibility observation
gives the arriving value,
or `None` when there is no arrival. The singular `removed_value` gives the
last value evicted by overflow or expiry in this cycle when
`has_removed_value` is true. A clear alone sets no singular removal. The
ordered `removed` samples in the incremental delta include the clear.

Whole-window assignment publishes a **replacement** containing the complete
ordered sequence of timestamped samples. Applying it discards the preceding
state and preserves every supplied value and time, including duplicates.
An empty replacement installs an empty state. A Python sequence assigned as
the whole window gives each supplied value the evaluation time of the
assignment. Its existing scalar observation can show the most recent sample.
The zero-or-one addition rule applies to incremental mutations.

A legacy scalar recording represents an arrival at its recorded time.
Replay preserves its recorded events. For example, a gap in that recording
does not acquire an intermediate removal tick. A structured capture
preserves clear-only and removal-only events and the times of removed samples.

A nonempty window is **all valid** when its current count or the span
from its oldest to newest arrival meets its minimum. An explicit zero
duration minimum is satisfied by the first sample. An omitted minimum
equals the maximum. A clear leaves a valid, empty window that is not
all valid.

- A dictionary's **key set** is itself a time-series, a TSS, that can be
  bound to on its own. It ticks when keys come and go and not when their
  values change.

### Binding

| Event | What the input reads afterwards | Notification |
|---|---|---|
| **bind** | The output's state, as it is, including the output's own last modified time. If the output ticked two cycles ago the input reads valid and not modified | None |
| **bind, sampled** | A valid target reads modified with its sampled delta, unless the input ends the cycle on the output it showed before it, which is not a move and is not sampled (TS-17); an invalid target reads unmodified, time *never*, and nil delta, except that a set or dictionary input moved off a valid target reports its removals (TS-15, TS-17) | Notifies when the output shown differs and the input showed a value before the cycle or shows one after it; an active input then schedules its node. Otherwise none |
| **unbind** | Not valid | A TSS or TSD reports its published removals (TS-15). Every other follower, whether a scalar, a window, a fixed or growing list or a bundle, that loses a valid value through its REF or through a forwarding endpoint that stops forwarding wakes its node and reads unmodified with no delta, whatever its children are (TS-17). Other unbinds are silent |
| **rebind** | An unbind and a bind in one step. A TSS or TSD input that ends the cycle showing a different output from the one it showed before the cycle ticks once with the difference: keys shown before and not after removed, keys shown after and not before added, and the valid children of the output it shows after read as modified. An output it did not show before the cycle contributes no removals. Ending the cycle on the output it showed before it is not a move, and a cycle from no value to no value reports nothing (TS-15) | As sampled bind |

A sampled valid input reports the sampling time; its producer keeps its own
time. A sampled scalar's delta is its value; a collection reports its valid
children's sampled deltas. Sampling descends through valid children. When a list input moves between
two distinct whole-list targets, a reader that works position by position (a
map) treats every valid position as modified in the cycle the input is
sampled, whether or not the new list also ticked in that cycle
(LIST-MAP-RETARGET). A fixed list that keeps some position bindings (TS-25)
samples only the positions whose targets changed. An invalid
target reads unmodified with time *never* and contributes no sampled delta, recursively.
It inherits neither the previous binding's time nor the sampling time.
The one exception is a set or dictionary input moved off a valid target:
it reports the members it was showing as removed (TS-15, TS-17). When a
fixed list or bundle input is moved off a valid target, a set or dictionary
child goes invalid with it and reports nothing.
A passive input has the same observations as an active one.

Fixed collection rebinding compares each child's target. Unchanged bindings
keep their observation state; changed valid targets are sampled. Parent deltas
contain those children's deltas. Changing whole A to A.left + B.right samples
only right, even though the parent's peering changes (TS-25).

A keyed withdrawal occurs when a set or dictionary input that was showing
a valid target is unbound, or is moved to a target that is invalid or has
never published. It is an input-side event: the input is invalid and modified,
has no current members, and reports the former members as removed for this
cycle. Its last modified time is `never`; the withdrawal event, not an owned
output timestamp, makes it modified. The removal delta is readable while
invalid. An input that was showing a valid, empty set or dictionary makes
the same withdrawal: an active input wakes once and reads invalid and
modified, with no removed members. Physical teardown detaches silently and
does not synthesize this
running-graph withdrawal. See [reference cases](cases_references.md).

Only a set or dictionary input that is itself the follower makes a keyed
withdrawal. A fixed list or bundle follower that loses its value reads
invalid and unmodified with no delta, and so does every child beneath it,
including a set or dictionary child: no removals pass through a fixed list
or a bundle (TS-17).

An input is bound to an output, never to another input. The output may be a
**forwarding endpoint**: an output that holds no value of its own and shows
another output. That other output may be one a REF designates, one the
endpoint forwards directly, or one another forwarding endpoint shows, at any
depth. For example, a switch's output forwarding its active branch, a
reduce's output forwarding a combiner's, and a nested graph's output
forwarding its final node's or what one of the graph's inputs follows are
forwarding endpoints. A
chain of them need not have a REF anywhere in it.

The forwarding endpoint that dereferences a REF for an input not declared
REF is that REF's **alternative output**.

Following the chain from an input to its end gives at most one owned
output, the output the input **shows**. An input bound to an owned output
shows that output. The chain may end without reaching one. An input **shows
no value** when:

- it is unbound;
- the chain ends at a forwarding endpoint that currently forwards nothing,
  such as a switch with no active branch;
- the chain ends at a REF that is empty, invalidated, never published or
  expired (TS-23); or
- the output it shows is invalid or has never published.

Every rule about binding is a rule about the output shown. A
designation change, a forwarding endpoint changing what it forwards and a
rebind of the input itself are the same event to the follower when they
change the output it shows. One intermediate forwarding endpoint rebinding,
with nothing else changing, gives a set or dictionary follower its keyed
difference and gives any other follower that loses its value the withdrawal
wake of TS-17.

A follower's observation is taken across the whole cycle, not per move. It
compares the output it showed before the cycle, at the end of the previous
cycle, with the output it shows after it. How many designation changes,
withdrawals and rebinds the cycle holds, and at what depth of a forwarding
chain, does not matter.

- **Same output.** Ending the cycle on the output it showed before it is not
  a move. The follower is not sampled and reports no binding delta. If that
  output ticks in the cycle the follower observes the tick as usual (TS-16).
- **No value to no value.** A follower that showed no value before the cycle
  and shows none after it reports nothing, whatever it showed within the
  cycle (TS-14, TS-17).
- **In every other case** the follower reports once. For a set or dictionary
  follower, *removed* is the keys it showed before the cycle and does not
  show after it, and *added* is the keys it did not show before the cycle
  and shows after it. The valid children of an output shown after read as
  modified. An output it showed only within the cycle, or never showed,
  contributes nothing. A follower that showed no value before the cycle
  reports no removals, even when its new target removes a key in that cycle
  (TS-15).

A move from no value to no value does not itself notify. An earlier move in
the cycle, to or from an output with a value, may already have scheduled the
follower's node.
In the first two cases that node may still be evaluated, and it reads the
input unmodified unless, in the first case, that output itself ticked.

A forwarding endpoint read as an output follows the same cycle-boundary
rule. This is what an input bound to it without following, a SIGNAL, reads
(TS-18). The endpoint shows the owned output at the end of its own chain,
or no value, as defined above.

- It is valid exactly when it shows a value.
- It is modified when the output it shows is modified, or when it ends a
  cycle on a valid output it did not show before the cycle, which it samples
  (TS-14). Ending the cycle on the output it showed before it is not a move
  and is not a sample.
- When it showed a value before the cycle and shows none after it, it is
  invalidated: it reads invalid and unmodified and notifies once, and that
  is not a tick (TS-7).
- From no value to no value it reads invalid and unmodified, and the move
  does not itself notify. In this case and the same-output case, an earlier
  move in the cycle, to or from an output with a value, may already have
  scheduled a watcher, which reads the endpoint unmodified unless the output
  it ended on ticked.

Keyed removals belong to a set or dictionary input (TS-15), not to the
endpoint: a forwarding endpoint of a set or dictionary that is invalidated
reads unmodified. This contract holds for every forwarding endpoint, a
switch's, a reduce's or a nested graph's output among them, when it moves,
makes a round trip or stops forwarding. A REF's alternative output is the
dereferencing case.

Sampling is how an input brought into a running graph — a new branch of a
switch, a new key of a map — sees values that were set before it existed.

When an output is disposed of, its bindings must be detached before its
storage is destroyed. Teardown itself must not schedule work against that
storage; this is distinct from an explicit keyed withdrawal while running.

### References

A **reference** is a scalar value that designates a time-series output. It is
one of: **empty**; a reference to **one output**; or, for a bundle or a fixed
list, a reference **per child**. A reference to a reference is just the inner
reference.

- A REF ticks when first published, including empty, and when its designation
  changes. A tick on the target alone leaves the REF idle. An explicit REF
  publication can wake a REF reader even when the designation is equal.
  An ordinary input following that designation keeps its binding and receives
  the selected target's ticks. Equal payloads from two distinct outputs still
  belong to distinct targets.
- Node code may store a reference, pass it on, compare it and write it to a
  REF output. It may not look through it. The only way to read what a
  reference designates is to bind an input to it.
- **A reference and the thing it refers to are interchangeable at a binding.**
  A `REF<X>` input may be bound to an `X` output: the input's value is a
  reference to that output, and it ticks when the binding is made and not
  when the output ticks. An `X` input may be bound to a `REF<X>` output: the
  input follows the reference — each time the reference changes, the input is
  re-bound, sampled, to the newly designated output, and from then on shows
  that output's ticks as though bound to it directly. An empty reference
  leaves the input unbound.
- **A reference does not escape rank order.** Its target is an output of a
  lower-ranked node in the same graph, a route that entered from the parent,
  or a designation explicitly exported through an owning child-output
  boundary (GRF-27). For an exported route, the effective producer in the
  consuming graph is the owning node. When that owner evaluates in a cycle,
  its child evaluations complete before a later-ranked consumer evaluates in
  that cycle. An idle live target retains its state; following it does not
  force its producer to evaluate (GRF-11). Repeated exports compose through
  owner boundaries, preserving the actual endpoint and its lifetime.
  References choose upstream data; they cannot bypass rank or directly reach
  unexported child endpoints or parallel graphs. Parent routes may be captured
  through the existing live input bindings (GRF-10).

### SIGNAL

A SIGNAL input may be bound to an output of any kind. It shows only that the
output changed: it reads modified exactly when the output it is bound to is
modified, or when a sampled bind samples it (TS-14), and has no value worth
reading. It is how a node says "wake me when that changes; I do not care what
it is".

A SIGNAL never binds to a reference and never sees one. Offered a REF
output, a SIGNAL is bound for its lifetime to the alternative output that
dereferences the reference (see Binding); it never moves. That output is
modified when the output it shows is modified, or when it ends a cycle on a
valid output it did not show before the cycle. A SIGNAL is modified when
that output is modified, or when a sampled bind samples it (TS-14, TS-18).
When the designation is withdrawn
the alternative output is invalidated: the SIGNAL reads invalid and
unmodified, and an active SIGNAL wakes once (TS-7). A SIGNAL bound to any
other forwarding endpoint observes that endpoint in the same way. A SIGNAL
has no other special case: it does not follow (TS-17); it observes the
output it is bound to.

A generic time-series input offered a REF output is dereferenced too, and
then follows the ordinary rules for the type it resolves to, sampling and
keyed withdrawal included (TS-14, TS-15, TS-17). Only an input declared REF
observes designations (TS-16).

### What may bind to what

An input of one type may be bound to an output of another only when the rule
below admits it (TS-29). Wiring checks it before the edge exists; a runtime
loading a stored description checks it again (GRF-7); a re-binding while the
graph runs is held to it too.

| Input | May be bound to an output of |
|---|---|
| any type X | X |
| SIGNAL | any type |
| `TS<Optional<T>>` | `TS<T>` or `REF<TS<T>>`; exact payload type, read-only widening |
| `REF<TS<Optional<T>>>` | `TS<T>`; designates its read-only nullable view |
| REF of X | X, or REF of X |
| X | REF of X: the input follows the reference |
| a bundle | a bundle with the same fields, each field admitting the other's; names pair fields, order does not matter; when both bundles are named the names must be equal, and an unnamed bundle matches a named one by its fields |
| a fixed list | a fixed list of the same size whose element admits the other's |
| a growing list | a growing list whose element admits the other's |
| a dictionary | a dictionary with the same key type whose child admits the other's |
| a set, a window | the same type |

The rule applies at every depth: a bundle field that is a reference stays a
reference, and a field that is a bundle is matched by the bundle row.
Nullable widening is an exception to recursive admission: it applies only
to an individual TS endpoint, including a reference designating that view.
An existing `REF<TS<T>>` cannot be retyped as `REF<TS<Optional<T>>>`. The reverse, `TS<Optional<T>>` to `TS<T>`, is
rejected. Exact overload matches take precedence over nullable widening.

Nothing else is admitted; in particular no scalar conversion happens at a
binding, and a fixed list never binds to a growing one.

### Feedback

A **feedback** carries a value from one cycle into a later cycle, one
smallest step later at the earliest. The delivered value is a copy,
published as a new tick. A common realization uses a sink to take the value
and a pull source to publish it later. How the sink finds that source is an
implementation choice, not a required input binding or a pruning exception.

Binding an input to feedback creates a sink. That sink, like any other,
keeps the producers connected to it (GRF-26). Merely declaring feedback
without binding its input creates no sink; an unused source is pruned.
An unbound source whose initial value is consumed by a path to a sink is
still used and is retained. Unused-variable diagnostics belong to the
authoring language, not to a different runtime pruning rule.

A feedback carries values only, never time-series references (TS-28,
owner 2026-09-30): a reference follows an upstream producer that must precede
the consumer whenever both evaluate in the same cycle (TS-20). A feedback
source ranked before the designated output cannot promise that order. A
feedback of a reference type is refused when the graph is described. The
feedback operator itself is a library operator ([../library/](../library/README.md)).


Rules
-----

- **TS-1** An owned output is modified exactly when its last modified time
  equals the evaluation time, and valid exactly when that time is not
  *never*. A plain peered input reflects the output. A non-peered input
  maintains child-change observations while valid (TS-7, TS-27); sampling
  adds the input-side observation in TS-14. An unbound input is not valid, and
  neither is one bound to an invalid target; in either case a keyed
  withdrawal retains the removal observation in TS-15 (see Points to settle).
- **TS-2** The value of a time-series that is not valid is nil. The delta of
  one that is not modified is nil.
- **TS-3** An owned output's last modified time never decreases, except
  that invalidation returns it to *never*. A still-valid assembled input
  records child invalidation at the current time and retains it while idle;
  it does not fall back to an older sibling time. Invalid structures reset
  to *never*, including locally cached observations.
- **TS-4** A child modified in a cycle means every ancestor is modified in
  that cycle. A sparse patch on an existing dictionary key or bundle field
  that causes no child change or membership change leaves the parent as
  it was. Named and positional bundle patches apply the same child delta.
  See the [sparse child cases](cases_collections.md#sparse-child-publication).
- **TS-5** Applying an output's deltas and child-validity changes in order,
  from its last invalid state, reproduces its value. Invalidation replaces a
  fixed child's value with nil. TSD also needs membership changes:
  published-value deltas alone omit keys with invalid children.
- **TS-6** Marking a time-series modified notifies its watchers. Further
  writes while it is already modified do not notify, even an input that
  began watching between writes. Invalidation notifies separately (TS-7).
  Several notifications still cause only one node evaluation (GRF-16).
- **TS-7** Output invalidation notifies, resets its time to *never*, and is
  not a tick. An owned parent that stays valid reads modified. A still-valid
  assembled input records the current change time and reads modified.
  The cleared child's value and delta are nil.
  If the whole input becomes invalid, TS-26 clears those observations.
  On an owned scalar or its directly bound input, `invalidated` is true
  when an effective clear in the current cycle leaves it invalid. Both
  `modified` and `valid` are false on that observation. Clearing an
  already-invalid value does not refresh the observation. A passive input
  sees a coincident clear if its node wakes independently. See the
  [scalar invalidation trace](cases_atomic.md#atomic-invalidation).
  Whole-output invalidation of an owned TSD, TSS or growing TSL clears its
  keys, members or extent respectively. A subsequent sparse write starts
  from empty. If the producer rewrites in the same evaluation, the final
  collection delta includes withdrawals needed to bring a follower from
  its previous state to the new value. If a dictionary key or growing-list
  position was removed earlier in the same step, its retained value stays
  readable until reinsertion. Reinsertion after whole-owner invalidation
  starts the child empty. Clearing one dictionary child preserves that key
  (TS-11).
  See the [invalidation and rewrite traces](cases_collections.md#collection-invalidate-and-rewrite).
  When a producer invalidates its entire owned set, dictionary, bundle or
  window, a directly bound input of the corresponding type or SIGNAL reads
  invalid and unmodified. An active input still schedules its node.
  Publishing a bundle field or a window delta, including removal of samples,
  still modifies its owner. An unbind, a REF withdrawal and a forwarding
  endpoint that stops forwarding (TS-17) all retain the keyed removal
  observation in TS-15. See the
  [direct collection clear trace](cases_collections.md#direct-collection-clear).
- **TS-8** A passive input never schedules its node. Making an input active
  or passive does not change what it reads, and never itself schedules the
  node — not even when its source has already ticked in the cycle.
- **TS-9** A fixed or growing list of positive length is valid exactly when
  at least one immediate position is valid. A fixed temporal list requires
  a positive declared size. Only a growing temporal list can have length
  zero. It starts invalid; publishing it empty makes it valid and all
  valid. All valid implies valid. TSB,
  TSL and TSD additionally require every immediate live child to be valid,
  without asking its all_valid.
  Removed children do not count. TS, TSS, REF and SIGNAL use valid; TSW additionally
  requires its minimum. An empty collection passes only if itself valid.
- **TS-10** In a set's delta, *added* and *removed* share no element. An
  element added and removed in one cycle is in neither.
  Writing the complete set initializes an invalid set and otherwise ticks
  only when membership changes. Applying an empty membership delta also
  initializes an invalid set and is silent on a valid one. See the [whole-set trace](cases_collections.md#set-whole-and-sparse).
- **TS-11** A key removed from a dictionary, and its child, are readable for
  the rest of that cycle. The key restored in that cycle is the same child,
  with its previous value and timestamp unless explicitly written or the
  whole dictionary was invalidated in between (TS-7). From the
  next engine cycle, a key that remained removed and its child are absent
  from both live and removed observations. This applies to reference-valued
  children too; removing one does not destroy its independently owned target.
  Writing a complete empty dictionary initializes an invalid dictionary or
  removes its existing keys. Repeating it on a valid empty dictionary stays
  quiet. Explicit writes to populated scalar children can tick again with
  the same value. A retained compound view includes descendant values and timestamps.
  Peering describes its active binding, not the retained removal record.
- **TS-12** A growing list shrinks only from its end. Clearing an in-range
  position preserves its index and the length of the list. Clearing the last
  valid position leaves a positive-length list invalid. Growing an empty
  list to positive length without writing any position also leaves it
  invalid. A subsequent position publication revalidates it. A runtime
  selection of a position outside the current extent of a growing list has
  no target. It follows that position again when it comes back into range.
- **TS-13** A window is valid from its first arrival or explicit clear.
  Its current retained values determine all-valid (TS-31).
- **TS-14** A plain bind causes no notification. A sampled valid target reads
  modified in its cycle, unless the input ends the cycle on the output it
  showed before it, which is not a move (TS-17). In a sample a scalar's delta is its value; a collection reports
  valid children's sampled deltas. An invalid target and its invalid
  descendants read unmodified, time *never*, and no delta. A set or
  dictionary input moved off a valid target still reports the members it
  was showing as removed (TS-15, TS-17).
  Sampling changes input observations, never producer timestamps.
- **TS-15** Explicitly unbinding a scalar or fixed-shape input is silent. A set or
  dictionary input reports what it was showing as removed. TS-17 governs
  withdrawal by a REF producer or by a forwarding endpoint that stops
  forwarding.
  What a set or dictionary input was showing is what it showed before the
  cycle. Its removals are the keys it showed before the cycle and does not
  show after it. Its additions are the keys it did not show before the cycle
  and shows after it. An output it showed only within the cycle, or never
  showed, contributes neither. An input that showed no value before the cycle
  reports no removals. An input that ends the cycle on the output it showed
  before it has not moved and reports no removals or additions from binding.
  This holds for an explicit sampled bind, unbind or rebind, for a
  change of its REF (TS-17), for a change anywhere along a chain of
  forwarding endpoints, and for any combination of them in one cycle. A
  plain bind, which is not sampled, is outside this rule (TS-14).
- **TS-16** A REF ticks on its first publication and on a changed designation.
  A target tick alone leaves the REF idle. Equality compares endpoint
  identities and, for child references, their designation tree. Repeating a
  designation does not rebind or resample an ordinary follower. If a producer
  writes several designations during its evaluation, downstream nodes evaluate
  at most once and follow its final designation. A node copying a REF input's
  current value selects the endpoint named by that value. A later write to the
  input's REF producer alone leaves the copy unchanged.
- **TS-17** An input follows changes of its REF. Changed valid targets are
  sampled; unchanged fixed child bindings are preserved (TS-25).
  A new dictionary target is sampled even if it has the same keys as the
  previous target. Consumers bound to its current children see the samples
  in the selection cycle. See the [dictionary retarget trace](cases_references.md#ref-dictionary-retarget--ts-14-and-ts-17).
  An empty or invalidated REF unbinds it. A designation of a live output
  that is invalid or has never published binds it to that output. In both
  cases a follower that was showing a valid value loses it, and an active
  follower schedules its node once. Every non-keyed follower, whether a
  scalar, a window, a fixed or growing list or a bundle, then reads invalid
  and unmodified, with no delta and last modified time *never*, whatever
  its children are. A SIGNAL does not follow; see TS-18. A set or dictionary held as a child of a fixed list or
  bundle follower goes invalid with it and reports no removals.
  A set or dictionary that is itself the follower reports its removals
  instead (TS-15): it reads invalid and modified, with last modified time
  *never*. One that was showing a valid, empty target reads the same, with
  no removed members.
  Losing the valid value detaches the old target. No further withdrawal is
  reported while the follower is already invalid. See the
  [reference withdrawal trace](cases_references.md#ref-withdrawal--ts-8-ts-16-ts-17-and-ts-18).
  An input may be bound to a forwarding endpoint: an output that shows
  another output, whether one a REF designates, one it forwards directly, or
  one another forwarding endpoint shows, at any depth. Every statement of
  this rule applies to the output the input shows at the end of that chain,
  wherever along the chain the change is made and whether or not the chain
  holds a REF. A forwarding endpoint changing what it forwards moves its
  followers as a changed designation does, and one that stops forwarding
  withdraws them as an empty REF does. A stopped nested graph is a removal
  under GRF-25, not this event.
  A follower compares the output it showed before the cycle with the output
  it shows after it. If they are the same output it has not moved: it
  is not sampled and reports nothing from binding, and still observes that
  output's own tick (TS-16). This includes an explicit sampled bind or
  rebind that leaves it on that output. If it showed no value before the
  cycle and shows none after it, it reports nothing, even when it ends on a
  different invalid or unpublished output, and a move from no value to no
  value does not notify it. In every
  other case it reports once, however many changes the cycle holds (TS-15).
  An earlier move in the cycle, to or from an output with a value, may already have
  scheduled the follower's node. In the first two cases that node may be
  evaluated and reads the input
  unmodified unless, in the first case, that output itself ticked. See the
  [chained follower trace](cases_references.md#ref-chained--ts-15-ts-16-and-ts-17)
  and the [round trip trace](cases_references.md#ref-round-trip--ts-14-ts-15-ts-16-and-ts-17).
- **TS-18** A SIGNAL input is modified exactly when the output it is bound to
  is modified, or when a sampled bind samples it (TS-14), and valid exactly
  when that output is. Offered a REF output, it is
  bound once, for its lifetime, to the REF's alternative output, never to
  the reference. It never moves, so it does not follow and TS-17 does not
  apply to it. Bound to an alternative output or any other forwarding
  endpoint, it observes that endpoint read as an output (see Binding): it
  is modified when the output the endpoint shows is modified, and when the
  endpoint ends a cycle on a valid output it did not show before the cycle
  and samples it. When the endpoint stops showing a value it
  becomes invalid, as under TS-7: the SIGNAL reads invalid and unmodified,
  with no delta, whatever kind of output it showed, and an active
  SIGNAL schedules its node once.
- **TS-19** A dictionary key is *added* when it joins the dictionary, whether
  or not its child is valid, and *removed* when it leaves. A child becoming
  valid or invalid neither adds nor removes its key.
- **TS-20** A reference designates an output of a node of lower rank in the
  same graph, a route that entered from the parent graph, or a designation
  exported through owning output boundaries (GRF-27). For an exported route,
  the owning node is the effective producer at each enclosing graph level.
  When that producer evaluates in a cycle, its child evaluations complete
  before a later-ranked consumer evaluates in that cycle (GRF-15/21). A
  reference-bound input reads the live target's latest state, including
  retained state when its effective producer is idle. The reference does not
  force an idle producer to evaluate (GRF-11). No direct route into a parallel
  graph is admitted.
- **TS-21** Only an owned output's own node changes it, and only during that
  node's evaluation. From the end of that evaluation to the end of the cycle,
  what the output shows does not change.
- **TS-22** What an input gives is read-only. Anything kept from it beyond
  the cycle is a copy.
- **TS-23** A saved reference does not extend an endpoint's lifetime. From
  the first engine cycle after its dictionary key remained removed at cycle
  end, or its owning nested graph stopped, it designates nothing and binding
  through it leaves the input unbound. The removal-cycle observation remains
  readable under GRF-25. Reusing the key or storage, or creating a fresh
  instance of the stopped branch, cannot retarget the old reference.
  Reclamation may be lazy; expiry must be observable at that cycle boundary.
  Nested graph references still use the existing boundary bindings (GRF-10)
  and routing restrictions (TS-20); this adds no route into a parallel graph.
- **TS-24** A valid TSB value contains every declared field, including nil
  for invalid children. Apply this at each valid nested bundle. Its schema
  does not shrink with validity; its delta contains only changed valid fields.
- **TS-25** Fixed child bindings survive changes between peered and assembled
  parents. Rebinding samples only changed valid targets; unchanged targets
  retain their times and delta state. Each parent includes its valid modified
  children's deltas. Binding an invalid target clears previous sample state. A fixed
  list of reference inputs can bind to a reference to the whole list. A
  reference to a position obtained through this binding continues to follow
  that position when the whole list is repointed. Selecting a position through
  an ordinary graph parameter preserves the designation changes visible when
  selecting it directly. See the [fixed list traces](cases_references.md#ref-list-position--ts-16-ts-17-and-ts-25).
- **TS-26** Whole TSL/TSB invalidation resets the collection and every child
  to invalid, unmodified, time *never*, value nil and delta nil. This also
  clears local observations when an assembled input loses its last valid
  child. It notifies; clearing is not a publication of an all-invalid value.
  Resetting input observations never changes independently owned producers.
- **TS-27** Non-peered fixed collections fold an assembly node into its
  consumer. Time and modification may be maintained locally from child events;
  reads need not recompute them. Caches obey invalidation and rebind resets.
  Several consumers may instead share one assembly node and output.
- **TS-28** A feedback carries a value, never a reference. A reference is
  bound through only by a consumer downstream of its producer under TS-20,
  including the effective owning producer for an exported route. No construct
  bypasses that order (owner, 2026-09-30).
- **TS-29** An input is bound to an output only when the table under "What
  may bind to what" admits the pair, at every depth. There is no conversion
  at a binding.
- **TS-30** An incremental window delta reports its clear flag, zero or one
  addition, and every removed sample with its original arrival time, in
  order. A whole-window replacement supplies the complete ordered sequence
  of timestamped samples. A clear and push in one evaluation are one modification. Clearing
  an empty window also ticks. A tick window evicts on overflow. On an
  arrival, a duration window evicts samples strictly older than its span.
  See the [window cases](cases_windows.md).
- **TS-31** A window is valid after its first arrival or explicit clear.
  All-valid requires a nonempty window whose current count or oldest-to-newest
  arrival span reaches the minimum. It can become false after eviction or
  clear. An explicit zero duration minimum is ready on the first sample.
  An omitted minimum equals the maximum.
- **TS-32** Fixed and growing lists report the net change each cycle.
  TS-7 governs restoring a position after whole-list invalidation.
  `modified` maps indices to child deltas. `removed` names indices that
  lost their value, including every position in a truncated tail.
  `size_modified` holds the new length only when it differs from the
  previous cycle. A fixed list has no size change.
  Applying a smaller size alone truncates the list. Clearing an in-range
  position invalidates its child and preserves the other positions.
  A list that finishes invalid has no public delta (TS-2, TS-7), even
  when its extent changed or a position was cleared.
  The positions that lost their value in the cycle remain readable as the
  list's removed positions until the end of that cycle, whether or not the
  list finishes valid. Every input that shows the list reads the same
  positions, whether bound directly, through a REF or through a forwarding
  endpoint.
  A truncated child remains readable through the end of the cycle and
  returns with its value and time if restored during that cycle (GRF-25).
  Writing a complete empty growing list or explicitly requesting length zero
  initializes an unpublished list, truncates a nonempty list, and stays
  quiet on a valid empty list. Writing the same populated scalar position
  again ticks that position. The tick and the presence of a size change
  are separate observations. See the
  [growing list cases](cases_growing_lists.md#list-empty-publication--ts-9-ts-32).
  A positional map over growing lists initializes its result to an empty list
  when the longest mapped input has length zero and at least one mapped input
  holds a valid empty list. An unpublished input contributes no empty publication.
  When no mapped positions remain and all mapped inputs are invalid, a
  previously published result is invalidated and consumers are notified.
  See the [positional map trace](cases_growing_lists.md#list-map-empty--ts-9-ts-32).

- **TS-33** A `TS<Optional<T>>` publication is either a payload or explicit
  null. Both make it valid and modified and notify consumers. Silence retains
  its state without modification; invalidation makes it invalid and unmodified.
  Repeated null publications on distinct cycles each tick.
- **TS-34** A `TS<T>` bound to `TS<Optional<T>>` preserves the producer's
  validity, modification time and notifications. Every valid value is present;
  invalidity never becomes a null publication. Captured recordings own their
  values and survive later writes, invalidation and producer destruction.
  See [nullable cases](cases_nullable.md).
- **TS-35** A single-key dictionary lookup subscribes to the selected key's
  membership. Other keys neither notify it nor require visiting its subscription.
  The subscription includes absent keys and survives source replacement. Each
  changed key can notify its own watchers once in a cycle, even after another
  key already notified the dictionary. Selected child value ticks, pending
  reference binding and source lifetime observations remain observable.

- **TS-36** Each live, owned duration window shares its root graph’s expiry
  service, including a window beneath a dictionary key or growing list position. A sample arriving at t in a window of span d
  leaves at the first representable instant after t + d. At a shared deadline
  each window publishes its own due samples. A producer arrival or reset on
  that cycle coalesces into one publication per window. Empty windows and
  stopped owners contribute no deadline. Forwarding follows the owner.
  A window replayed from a recording follows the recorded times. An operator
  that delays or selects window events controls when its output publishes.
  See the
  [scheduled window traces](cases_windows.md#window-duration--ts-30-ts-31-ts-36).

- **TS-37** A durable window recording replays each publication at its
  recorded evaluation time. Incremental records preserve the clear flag,
  arrival, and ordered removals with original timestamps. Whole-window
  replacements preserve the ordered sample times, including duplicate
  samples and empty replacements. A legacy scalar row is an arrival at
  the row time and prunes on arrival. Gaps remain silent. When replay
  starts partway through a recording, earlier rows can establish the
  window state silently. The first visible event retains its recorded delta.
  See [durable replay](cases_windows.md#window-durable-replay--ts-30-ts-37).

- **TS-38** A checkpoint of a live, owned duration window preserves
  validity and ordered samples with their original times. Restoring it
  is silent. Future departures follow the same deadlines as uninterrupted
  execution. At the first resumed evaluation, the owner publishes all samples
  already due together, oldest first, before its consumers evaluate. A valid
  empty or never-valid restored window has no pending departure.
  See [checkpoint resume](cases_windows.md#window-checkpoint-resume--ts-31-ts-36-ts-38).

- **TS-39** A component recovering a window input from its recording
  preserves the times of the retained samples. If the live input is quiet
  at restart, the component receives one whole-window replacement through
  the restart time, including an empty history if the recorded window was
  valid and empty. If the live input publishes at restart, the component
  receives that edit once against the history strictly before restart. The
  live edit takes precedence over a recorded edit at the same instant.
  See [recovery from recorded input](cases_windows.md#window-recorded-input-recovery--ts-30-ts-39).

- **TS-40** A duration window under a live dictionary key or growing list
  position follows TS-36, including through nested collections and bundles.
  Removing that key or position cancels its pending departures. A removed
  child is still readable for the collection's normal removal interval.
  If the collection restores the same child within the cycle, its retained
  samples resume their original deadlines. A fresh child at that coordinate
  starts with its own history. Stopping the owning graph cancels all of its
  descendants' departures. A recorded or forwarded output follows its
  producer's timing. See [dynamic window lifetimes](cases_windows.md#window-slot-lifetime--ts-36-ts-40).

- **TS-41** A graph-owned window's removals belong to the root evaluation
  time that published them. An observer may read the values and original
  sample times after that step returns, including after another step at the
  same time. The inspection interval ends when the root accepts a later
  evaluation time or the caller explicitly releases the completed step.
  These boundaries also apply to fixed-count overflow, clear and replay.
  Reclamation publishes no tick. An owned copy of the delta remains readable
  after release or graph destruction.
  See [completed-step inspection](cases_windows.md#window-completed-step--ts-41).

Deferred
--------

- **How reference binding is carried out.** Only what an input observes is
  specified here; the binding mechanism is an implementation choice.
- **Choices of representation** for an output's value.


Points to settle
----------------

1. **When is an owned bundle valid?** A bundle *output* is valid once it has
   ticked, and stays valid even if its only valid field is later
   invalidated. A non-peered bundle *input* is valid only while some child
   is. The same bundle can therefore read differently from its two ends.
2. **Keyed withdrawal** is specified under Binding and exercised by
   REF-DICTIONARY. It is the explicit input-side exception to the owned-output
   timestamp rule. Implementation variations are recorded separately.
3. **Expired stored references** follow TS-23, confirmed 2026-09-21.
   REF-EXPIRES fixes the cycle boundary and distinguishes using a saved
   reference from inserting a new dictionary member.
4. **A reference carried backward.** Settled 2026-09-30 (owner): a feedback
   may not operate on a reference; its consumer follows its producer under
   TS-20/28. Wiring refuses a feedback of a reference type.
5. **When are two types compatible at a binding?** Settled 2026-09-30: the
   table under "What may bind to what" and TS-29, with the bundle rule the
   owner gave on 2026-09-26 (WIR-15).
6. **Structural inputs.** Settled 2026-09-30: a third input activity,
   defined in Node (NOD-28).
7. **The delta of a whole value.** HGL's canonical
   [delta_value(x)](../language/docs/design/delta-value-metadata.md) has a
   specified scalar result in the admitted valid-and-modified runtime domain;
   [collection publication deltas](../language/docs/design/contextual-collection-deltas.md)
   extend the bounded structural profile, with [ordinary delta types](../language/docs/design/ordinary-delta-types.md)
   supplying storage. Excluded publication/state transitions remain separate.
   The table under State gives the observations these contracts preserve.
8. **Before the first tick.** HGL leaves `valid` and `last_modified` before a
   first tick open. TS-1 and TS-2 answer it: not valid, *never*, nil.


Sources
-------

Source provenance is recorded in [extraction](extraction.md) and the
[audit notes](https://github.com/hhenson/hgraph_spec_audit/tree/main/docs/implementation-notes).
