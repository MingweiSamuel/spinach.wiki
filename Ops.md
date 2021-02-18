(push/pull, move/ref, RX reactive/DF dataflow)

Regular ops (red/green):
- `NullOp` (push+pull, move+ref, DF+RX) - does nothing/hangs
- `DebugOp` (push+pull, move+ref, DF+RX) - prints each item for debugging
- `MapFilterMoveOp` (push+pull, move, DF+RX) - map and filter combined so I didn't have to make two types - maybe should just apply to DF? RX needs some additional constraints on the map function to ensure monotonicity
- `CloneOp` (push+pull, ref->move, DF+RX) - clones items from a ref into an owned value
- `ReferenceOp` (push, move->ref, DF+RX) - opposite of clone, near-no-op to convert owned values into references. Interestingly doesn't work for pull pipes do to control flow - use Rc as alternative.

Buffer ops (blue) - have corresponding push -> and pull ends:
- `ChannelPushOp` + `ChannelPullOp` (-, move, DF) - tokio channel, cross thread boundaries
- `HandoffPushOp` + `HandoffPullOp` (-, move, DF+RX) - lightweight single-element buffer, single-thread, uses `Rc<RefCell>` 🙂

Computation ops (yellow) - owns a pull and -> push op and owns everything below.
- `StaticComp` (-, move+ref, DF+RX) - just pull items from a pull op and push them into a push op
- `DynComp` (-, move+ref, RX) - pull items from pull op but then push to multiple dynamically-added push ops - TODO figure out how to actually use this

Timing ops:
- BatchOp (push+pull, move+ref, DF)
- RateLimitOp (push+pull, move+ref, RX)