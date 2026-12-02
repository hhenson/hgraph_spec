# Collection cases

Status: QUOTE-HISTORY, MEMBERSHIP-INDEPENDENT and SAME-CYCLE-RESTORE are
established cases. SET-WHOLE-AND-SPARSE, COLLECTION-INVALIDATE-AND-REWRITE
and SPARSE-CHILD-PUBLICATION describe the expected observations for explicit
producer writes. The remaining cases are proposed unless separately identified.

## VALIDITY-IMMEDIATE — TS-9

The root is valid; each inner list has two elements.

| Root | Immediate children | Descendants | Root all_valid |
|---|---|---|---|
| TSL of two lists | first valid; second invalid | first only partly populated | false |
| TSL of two lists | both valid | both only partly populated | true |
| TSD of lists | live X valid | X only partly populated | true |
| TSD of lists | live X invalid | no valid value in X | false |
| TSD after removing X | no live children | removed X does not count | true |

Check the root's validity and immediate children's **valid**, never their
`all_valid`. A never-published empty collection fails. The invalid-child row
also rules out the older shortcut `TSD.all_valid = valid`.

## SET-DELTA — TS-5 and TS-10

Start with an invalid `TSS<str>`. At 10 add A and B: value and added are
`{A,B}`, removed is empty, valid and modified are true. At 20 add C and remove
A: value `{B,C}`, added `{C}`, removed `{A}`. Idle at 30: retain the value,
unmodified, no delta. Repeated reads agree. In a separate cycle, adding then
removing a new D leaves it in neither delta set; the set still ticks.

## SET-WHOLE-AND-SPARSE

Start with an invalid owned set. At each step a producer explicitly writes
the indicated value or delta. A separate clock drives an observer after the
producer so it can distinguish a tick with an empty delta from silence.

| Step | Producer operation | Held members | Modified | Membership delta |
|---|---|---|---|---|
| 1 | Publish the whole set containing A | A | true | added A |
| 2 | Publish the same whole set | A | false | no tick |
| 3 | Apply an empty membership delta | A | false | no tick |
| 4 | Publish the whole empty set | empty | true | removed A |
| 5 | Publish the whole empty set again | empty | false | no tick |

The last modified time is step 1 at steps 2 and 3, and step 4 at step 5.
An empty first write initializes the set. In Python a `frozenset` supplies
the whole value and `set_delta()` supplies a sparse update.

Repeat the trace with the set in a bundle field, dictionary entry or list
position. In-memory recording and replay preserve the child's publications
at steps 1 and 4. A sibling publication at step 2 leaves the set quiet.

A separate recording can contain a genuine publication with an empty
membership delta, as when a producer adds and removes a new member in the
same evaluation (SET-DELTA). In-memory replay reproduces that tick at its
recorded time. The [ordinary replay operator](../library/ordinary_replay_record.md)
applies timed delta values. An empty membership delta applied to a valid set
stays quiet under [EMPTY-2 and EMPTY-3](../language/docs/design/empty-delta-validity.md).

## COLLECTION-INVALIDATE-AND-REWRITE

On successive steps, establish each owned output, invalidate the whole
output, then apply the sparse write below. Observe after each step.

| Output | First value | Sparse write after invalidation | Recovered value |
|---|---|---|---|
| TSD | keys A = 1 and B = 2 | write C = 3 | only C = 3 |
| TSS | members A and B | add C | only C |
| Growing TSL | positions 0 = 10 and 1 = 20 | write 0 = 30 | length 1, position 0 = 30 |

On the middle step the parent is invalid and unmodified, its last modified
time is *never*, and its value and delta are nil (TS-1, TS-2, TS-7).
The rewrite makes it valid and modified. Compare clearing only the child
at key B of a dictionary: B remains a member with an invalid child.

Also exercise invalidation and a rewrite **in the same producer step**.
A dictionary starts with A = 1 and B = 2. A mapped child adds 10 to each
value. The producer invalidates the dictionary and writes C = 3 before
returning. A downstream observer sees only C = 13 in the mapped result,
with removals for A and B. On the next step, invalidate the dictionary
without rewriting it. The source is invalid and the mapped result reports
C removed. Writing A = 4 in a later step yields only A = 14.

## REMOVED-CHILD-AFTER-WHOLE-INVALIDATION

Start with a dictionary of quotes. B has a valid bid of 20 and A also holds
a quote. Perform the following operations in order in **one** producer
evaluation. Keep the removal view when B is first removed.

| Operation | Observation |
|---|---|
| Remove B | The retained quote still reads bid 20. |
| Invalidate the whole dictionary | The dictionary is invalid. The previously removed quote still reads bid 20. |
| Reinsert B with an empty quote patch | Only B is live. Its bundle is valid and its bid is invalid. |
| Write bid 30 to B, remove B and reinsert B with an empty patch | B recovers bid 30 under ordinary same-step restoration. |

Repeat with a growing list of two quotes, with bid 20 at position 1.
Truncate to length 1, then invalidate the whole list. The retained position
still reads bid 20. Grow back to length 2 and apply an empty quote patch at
position 1. Position 0 is invalid; position 1 has a valid quote with an
invalid bid. In a control run, omit whole-list invalidation between the
truncation and the regrowth. Position 1 recovers bid 20 and its original
bid timestamp.

For a count or duration window as the child, start with sample 20. Remove
the child, invalidate its owner, reinsert the child and push sample 30.
The window now contains only 30, with its new arrival time. Its old sample
can cause no later expiry. Observe the history while the child is removed
and again after reinsertion to distinguish these two lifetimes.

## SPARSE-CHILD-PUBLICATION

Use an owned dictionary of quote bundles with fields `bid` and `ask`.
An empty patch to a new key A makes A a member, initializes its bundle and
ticks the dictionary. Apply the same patch again: its child and the dictionary
are quiet. Write bid = 7 at A, then repeat the empty patch. The bid remains
7 and both last modified times stay at the bid write. This is an instance
of [EMPTY-NESTED](cases_empty_delta_validity.md#empty-nested--empty-2).

A sparse bundle patch may identify a field by name or by its declared
position. Each supplied field applies its own delta in both forms. Exercise
both spellings on fresh outputs; sample the child and parent separately.

| Bundle field and initial value | Named patch | Positional patch (field 1) | Observation |
|---|---|---|---|
| `book`, dictionary with A and B | `{"book": {"A": REMOVE_IF_EXISTS}}` | `(None, {"A": REMOVE_IF_EXISTS})` | Only B remains. Child and parent tick, and the child reports A removed. |
| `members`, valid set containing A | `{"members": set_delta()}` | `(None, set_delta())` | A remains. Neither the child nor the parent ticks. |

In these Python spellings field 0 is an ordinary scalar and is omitted by the
patch. Its value and last modified time are preserved.

## QUOTE-HISTORY — TS-1 through TS-5, TS-9, TS-11 and TS-19

`TSD<str, TSB{bid: TS<i64>, ask: TS<i64>}>`, initially invalid and empty.
Only X; at most one field publication or removal per cycle. Publication creates
X if absent. Empty insertion, field invalidation, multiple keys, same-cycle
remove/reinsert, references, failures and borrows are excluded.

Begin retains membership, values and last times; modified is false and changes
are empty. Read after each action below; 40 is idle.

| Time/action | X present | bid, ask | Field delta | Membership added / removed | Root / row / bid / ask last times |
|---|---|---|---|---|---|
| initial | false | —, — | — | empty / empty | never / — / — / — |
| 10: publish bid 7 | true | 7, — | bid 7 | X / empty | 10 / 10 / 10 / never |
| 20: publish ask 9 | true | 7, 9 | ask 9 | empty / empty | 20 / 20 / 10 / 20 |
| 30: publish bid 7 | true | 7, 9 | bid 7 | empty / empty | 30 / 30 / 30 / 20 |
| 40: idle | true | 7, 9 | — | empty / empty | 30 / 30 / 30 / 20 |
| 50: remove X | false | —, — | — | empty / X | 50 / — / — / — |
| 50: observe again | false | —, — | — | empty / X | 50 / — / — / — |
| 60: publish bid 7 | true | 7, — | bid 7 | X / empty | 60 / 60 / 60 / never |

After removal, `—` means no current child. Both reads at 50 see the removed
child `{bid: 7, ask: 9}`, with row/bid/ask times `30 / 30 / 20` (TS-11).
That removed view expires at the cycle boundary; reinsertion at 60 is fresh.

Initially all flags are false. Thereafter the root is valid and all_valid,
including when empty; modified is true except at 40. A present row is valid;
its all_valid is false at 10 and 60, true at 20–40, and absent at 50.

Both [representations](representations.md) must retain the equal tick at 30,
the ask's own time, repeated removal reads, and a fresh ask at 60.

## MEMBERSHIP-INDEPENDENT — TS-19

Insert a key with an invalid child: the key is added. Publishing or invalidating
that child later neither adds nor removes the key. Removing the key does.
Replay needs both membership changes and published-value deltas (TS-5).
This case extends beyond QUOTE-HISTORY.

An independent clock reads an owned dictionary of scalar integers, then
reads its in-memory replay at the same times. Both readers see these rows.

| Step | Producer action | X present | Child value | Membership change |
|---|---|---|---|---|
| 0 | Create X without supplying a value | yes | invalid | add X |
| 1 | Publish 1 at X | yes | 1 | none |
| 2 | Invalidate X's child | yes | invalid | none |
| 3 | Idle | yes | invalid | none |
| 4 | Publish 4 at X | yes | 4 | none |
| 5 | Remove X | no | absent | remove X |
| 6 | Idle | no | absent | none |

Removing a key whose child has never held a value also reports its removal.
For a nullable scalar child, publishing a null value leaves the child valid.
Earlier recordings with only value and key-removal observations retain the
meaning of those observations. An empty edit in such a recording supplies
no information about a child's validity.

The same membership rule applies to an owned bundle, dictionary, set, fixed
list or growing list child. Publish X and a neighboring key, clear X as a
whole, leave it idle, then publish fresh contents at X. Live and replay retain
X across the clear and idle step, with an invalid child. The later publication
contains only its fresh contents. The neighbor retains its value throughout.
Erasing X removes the key. A positional edit on a growing list retains its
recorded extent, including when every position is vacant.

For a retained dictionary key X containing a bundle or another dictionary,
publish price=7 and keep=13. Withdraw price alone, leave it idle, then
publish price=11. Independent live and replay readers see price as 7,
invalid, invalid, 11. X stays present and valid, keep remains 13, and a
dictionary-valued X retains its price key. A valid null, deleting a key and
publishing no edit to a field retain their separate meanings. Reading and
writing back the recorded change preserves the same observations.

Repeat the price/keep case by recording to a partitioned table in a file,
closing the writer, and replaying in a fresh run. Both field shapes retain
the withdrawal. A row from an earlier recording that carries no explicit
withdrawal keeps its earlier meaning. For example, two null cells alone
cannot distinguish a withdrawn price from a withdrawn keep.

For three dictionary levels, publish X.price.amount=7 and X.keep.amount=13,
withdraw the dictionary X.price itself, then publish X.price.amount=11.
With intermediate dictionary validity tracking enabled, a fresh reader of
the recording still finds the price key during withdrawal.
Its dictionary becomes invalid, the sibling stays 13, and the next price
dictionary contains amount 11. Repeat with a valid empty price dictionary
at the first step. It is observable as valid and empty before withdrawal.
Neither change introduces a descendant key.

When the recording preserves validity, independent reads of price at t0..t3
give 7, invalid, invalid, 11. Its events are (t0, 7), (t1, invalid), (t3, 11).
An idle cycle, another clear of the invalid price, or a change only to keep
adds no price event. After recovery a fresh withdrawal contributes one new
invalid event at its own graph time.

Intermediate dictionary validity tracking defaults off. Omission and explicit
off preserve the previous table schema and the independent removal policy.
In Tick mode, omitting removals holds the previous 7 until 11. Tracking
removals records the removed amount, leaving the retained price valid and
empty until 11. A new reader accepts historical files and previous readers
accept new files written with validity tracking off. With tracking enabled,
a per-level validity column identifies an owner operation without a descendant
key. Its false value withdraws that owner while retaining the key. A
recorded key removal still erases the key. A reader of this profile must support it.
Existing file-backed recording of leaf-field withdrawals is unchanged.

## SAME-CYCLE-RESTORE — TS-11

Publish X=7 at 0. At 1 remove X, inspect the removed child twice, then restore
X without publishing a value. Both removed reads give 7 with child time 0;
restoration returns that value and time. The final added and removed sets are
empty. The dictionary has still ticked. Remove at 2 and insert X=9 at 3:
this is a new child.

A restoration may itself write a value. The key is then live when the
evaluation ends carrying that write, so the completed evaluation reports it
modified exactly as a single final write does: the removal withdrew the
child's modification record for this evaluation, and the restoring write
re-establishes it even though the child's time already covers the window.
Removed keys are empty. A key that was not live when the evaluation began and
is restored after an erase is also reported added.

In one producer evaluation:

| Case | Producer operations, in order | Final live child | Added keys | Removed keys | Final delta |
|---|---|---|---|---|---|
| New key | write N=1, remove N, write N=2 | N=2 | {N} | {} | `{removed: {}, modified: {N: 2}}` |
| Held key | remove H, write H=11, remove H, write H=12 | H=12 | {} | {} | `{removed: {}, modified: {H: 12}}` |

The held key starts the evaluation live from an earlier cycle. Both rows tick
the dictionary; the retained child is the same child throughout, and the last
write supplies its value and time.


## Direct collection clear

This agreed trace applies to a TSS, TSD, TSB or TSW input wired directly to its owning output,
and to a SIGNAL reading that output (TS-7, TS-8, TS-18). A passive input
can observe every row when an independent clock schedules its node.

| Cycle | Producer action | Source and direct input valid | Source and direct input modified | Active input receives a notification |
|---|---|---|---|---|
| 1 | Publish a member, field or window sample | true | true | yes |
| 2 | Invalidate the whole collection | false | false | yes |
| 3 | Clear it again | false | false | no |
| 4 | Publish another member, field or window sample | true | true | yes |
| 5 | Idle | true | false | no |

At cycle 2, a window that uses this input as its reset signal retains its
history. A subsequent publication at cycle 4 resets it. Removing samples
through a published window delta also provides a reset.
A separate REF that explicitly withdraws the keyed binding exposes its
retained removals under TS-15.
