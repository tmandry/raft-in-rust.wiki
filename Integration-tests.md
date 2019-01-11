See [README](https://github.com/tmandry/raft-in-rust) for how to bring up a cluster.

Format: Action; expected outcome

- Spin up new cluster; one leader is selected
- Bring down leader; one new leader is selected
- Apply new change on leader; should be successful
- Apply new change on non-leader; should fail with `Err(NotLeader)`
- Apply changes, bring down leader, apply changes on new leader, then bring up old leader again; Restarted node should quickly be updated with all changes
- Bring down leader after changes are applied; new leader is selected with last confirmed change applied
- In a cluster with no changes applied yet, bring up a node with very short timeout (shorter than current leader heartbeat); it should become the leader, and only one leader should ever be active
  - You can control the timeout with `env RAFT_FORCE_TIMEOUT=200` (value is in milliseconds)
- In a cluster with changes applied, bring up a (stale) node with short timeout; one leader should be selected, and it should have all confirmed changes
- Bring down nodes, but keep a majority up; cluster should behave normally (sans warnings/errors about RPC failures)
- Bring down enough nodes to prevent consensus; new changes should fail

Attempt tests with both even and odd number of nodes
