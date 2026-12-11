# Scalar type cases

Status: proposed, following VAL-1 to VAL-19. Reasoned contract cases; this
file is not an executable HGL conformance suite.
These cases observe the value layer through nodes: a node publishes what it
computes from its scalars and inputs.

## SCALAR-IDENTITY — VAL-2, VAL-3, VAL-4, VAL-5

Two types are the same type when a value of one may be used wherever a
value of the other is expected: as a node's scalar, as an element of a
set, as the value carried by a time-series bound to an input declared
with the other. Where the table says "two types", no such substitution is
admitted in either direction.

| Declaration | Result |
|---|---|
| The struct `Quote{bid: f64, ask: f64}` declared twice, in two places | one type: a `Quote` from either declaration is a `Quote` |
| `Quote` and `Level{bid: f64, ask: f64}`, same fields, different names | two types: a `Quote` is not a `Level`, and a `Level` is not a `Quote`, although their fields coincide (VAL-3) |
| A tuple `(f64, f64)` and a tuple `(f64, f64)` | one type: a tuple's identity is its positions' types |
| `Box<i64>` and `Box<f64>` | two types, and neither may stand in for the other (VAL-4) |
| `Quote` re-declared with a third field | an error, not a third type (VAL-5) |

## SCALAR-CAPABILITIES — VAL-9, VAL-10, VAL-11

| Type | equality | hash | order |
|---|---|---|---|
| `i64`, `str`, `date` | yes | yes | yes |
| `tenor` | yes | yes | no |
| an enum | yes | yes | by member integer |
| `(i64, str)` | yes | yes | yes |
| `list<f64>` | yes | yes | yes |
| `set<i64>` | yes | yes | no |
| `dict<str, i64>` | yes | yes | no |
| `dict<str, list<f64>>` | yes | yes | no |
| `any` | claimed | claimed | claimed |

A `set<dict<str, i64>>` is a type: a map has hash. A `TSS` of a type without
hash, and a `TSD` keyed by one, are refused when the type is formed. Asking
an `any` holding a set for its order fails at that point (VAL-11).

## SCALAR-EQUALITY — VAL-7, VAL-8, VAL-12

- `{1, 2}` equals `{2, 1}` and hashes equally; `{"a": 1, "b": 2}` equals
  `{"b": 2, "a": 1}`.
- Two structs of the same type with equal fields are equal; a struct and a
  tuple with the same values are not.
- An optional field left unset equals another unset field, and orders
  before any set value.
- Values of different types are never equal: `1` and `1.0` are not equal.

## SCALAR-TYPED-CONTAINER-READ — VAL-19

The source set has elements `11` and `12`. The source map has entries
`{11: "first", 12: "second"}`. A host container that compares keys by
their tens group treats `11` and `12` as equivalent.

| Read | Expected observation |
|---|---|
| Set into the host set | Conversion error |
| Map into the host map | Conversion error |
| Set into a destination that distinguishes the elements | Both `11` and `12` |
| Map into a destination that distinguishes the keys | `11` maps to `"first"` and `12` maps to `"second"` |

The last two reads use the same sources after the failed reads. With
`21` in place of `12`, the host containers also accept both keys and
the map returns each key with its associated value.

## SCALAR-TENOR — VAL-7

A source publishes one whole tenor per cycle. A relay copies each input to
its output. The recording contains these four ticks in order.

| Cycle | Source and recorded value |
|---|---|
| 1 | Calendar, zero months and zero days |
| 2 | Calendar, zero months and zero days |
| 3 | Business, zero business days |
| 4 | Calendar, −9223372036854775808 months and 9223372036854775807 days |

The first two values are equal and hash equally. The third has a different
form. One calendar month differs from thirty calendar days.

## SCALAR-STRUCT — VAL-12, VAL-14, VAL-18

- Constructing `Quote` with only `bid` fails: `ask` has no default and is
  not optional. Constructing `Tagged{name: str, note: str = null}` with only
  `name` leaves `note` unset.
- An abstract `Shape` with concrete `Circle` and `Square`: a value typed
  `Shape` is exactly one of them and knows which; two `Shape` values of
  different concrete members are not equal and do not order; a `Circle`
  registered after wiring finished is unknown to a running graph.
- A tree `Node{value: i64, left: Node = null, right: Node = null}`: a value
  three levels deep copies, compares and hashes to its leaves; equality of
  two trees compares every level.

## SCALAR-NIL — VAL-1, TS-2

An invalid input read as a value is nil; a struct's unset optional field is
nil; an empty `any` is nil. Nil is one thing: a node that publishes an
`any` holding nil and a node whose output is invalid are distinguishable
only by validity, not by the value read.

## SCALAR-VIEW-AND-COPY — VAL-1, VAL-16, VAL-17

A node reads a list input in eval and keeps the view in state. In the next
cycle the producer publishes a different list. If the node kept the view it
sees the old list, because what it kept was a copy taken when it stored it;
what it reads afresh from the input is the new list. No node can change the
list through the input.

## SCALAR-MUTABLE-OWNER — VAL-1, VAL-3, VAL-16, VAL-17

An owner lends scoped writable access to an ordinary list. An admitted
in-place update is visible through that live access. A separately kept
owning copy retains its original contents, including nested values. The copy
has the same canonical type and may be changed independently through its own
writable binding. No read-only input consumer gains write permission.

An ordinary `let outer: Outer` prevents both replacing its inner field and
changing that child's contents. An owning `var independent = outer` copies
recursively; changing independent's child does not change outer's child.
Constructing another parent retains its ordinary arguments independently.

A typed aggregate get bound by `let` is a read-only lexical borrow. Bound by
`var`, it is exclusive writable entry access: both field mutation and whole
value assignment update the stored entry. A separate get or set of that key
conflicts while this borrow is live. A primitive scalar get bound by `var`
remains an independent local copy; assigning it does not update the entry.

## SCALAR-TIME — VAL-15, ENG-16

- `datetime` plus a `duration` that would pass *forever* is an error, not a
  wrapped value.
- *never* plus one smallest step is *earliest start*; *latest end* plus one
  is *forever*; either plus one more is an error.
- `date` arithmetic across the representable range is an error likewise.

## SCALAR-TEXT — VAL-13, OP-9

An enum's text is its member name; a set's text lists its members in no
specified order, and two equal sets may render differently; a type held as
a value renders as its name.
