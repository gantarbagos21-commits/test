# Split WS mode

- Split OFF: uses the original single WS list and original Socket Apply / Delay Socket behavior.
- Split ON: partitions the active ordered WS list into group A (first 5 slots) and group B (remaining active slots, normally WS6-WS10).
- Both groups' dispatch schedulers start concurrently for each target; group B does not wait for group A to finish.
- Socket Apply and Delay Socket are applied independently inside each group.
- Target Apply and Delay Target remain global to target scheduling.
- The Split setting is included in backend auto-kick configuration and Save/Load Kick Set.
