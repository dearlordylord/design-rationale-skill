# Which stop should the map call nearest?

This is a fictional design record. The first release ranks stops by straight-line distance. A later release might rank them by walking distance. The team has not agreed when that extra work would be worthwhile.

## Why revisit a result that is correct on the map?

A stop across the river is 200 metres away as the crow flies. Reaching it via the bridge takes a 1.4 km walk. Another stop on the same bank is 500 metres away on foot and 450 metres away in a straight line. The first release will put the stop across the river first. A walking route would reverse the order.

The team initially spoke of the nearest stop as if everyone meant the same thing. The river example separated the two meanings. A decision to ship straight-line ranking settled the first release only. The team deferred routing until it has a street graph that includes pedestrian crossings.

## Would a faster calculation settle the choice?

A single on-demand calculation took 30 ms for ten stops. The notes give no device, timing method or repetitions. Even a fast calculation for the entire city would leave the river problem open. The next useful observation is which stop people actually choose when the nearest bridge is far away.

## What did we leave out?

The release discussion set aside two implementation proposals. Neither was rejected.

- WARNING · Offline cache — a cached list could keep the map useful without a connection. The proposal has no freshness policy yet. Record which changes would invalidate an entry, or why offline operation is out of scope.
- WARNING · Spatial index — the team suggested an index for citywide searches. The ten-stop timing gives no comparison at that size. Revisit with the same query over the target dataset with and without the index.
