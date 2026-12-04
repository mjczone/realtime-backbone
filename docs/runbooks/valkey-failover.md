# Valkey down or failed over

## What happens

- Centrifugo nodes lose cross-node pub/sub, history and presence while Valkey is unreachable. Publishes fail; the publisher SDKs retry for up to 30 seconds, then report `failed` in the audit log.
- Clients stay connected to their node but receive nothing published through other nodes.
- When Valkey is back (or Sentinel or the provider promotes a replica), Centrifugo reconnects on its own. It looks up the endpoint's name again, so a managed endpoint that moves to the new primary works.
- `replay` subscriptions recover the messages they missed, as long as they are still in history (`history_ttl` is 600 seconds).
- If Valkey restarted without AOF, the history is gone and each channel gets a new epoch. Clients then get `recovered: false` and load state from the app's API. Agent run clients see `RUN_ERROR` with code `rtb.history_lost`.

Two cases need more than a reconnect. Centrifugo handles both, and the guard (below) is a backup.

- **The new primary lost writes.** Replication is asynchronous, so a promoted replica can miss the last publications; a restart from AOF can miss the last second. Without detection the epoch survives and only the offsets go back, so new publications reuse offsets that clients already saw, and clients drop them as duplicates. With `engine.redis.detect_lost_writes` (on in our config), Centrifugo notices the restart or the promotion and starts a new epoch for every channel on that server. Clients get `recovered: false` and reload. The log says `redis lineage: new lineage token`. It can't tell whether writes were really lost, so it costs one reload per `replay` client after every failover or restart.
- **Centrifugo stays connected to the old primary after it became a replica.** The first publish fails with `READONLY You can't write against a read only replica`. Centrifugo then drops its connections and reconnects to the new primary; the log says `READONLY reply, the server was demoted; reconnecting`. The failed publish is error code 100, which the publisher SDKs retry.

Checked on Centrifugo v6.9.7 with Valkey 7.2 and 8.1, and on v6.10.3 and v6.10.4 (with `detect_lost_writes` on) with Valkey 7.2, 8.1 and Redis 7.4, with one Centrifugo node and a plain replica. Not checked yet: Sentinel, managed services, and several Centrifugo nodes.

## The guard

`realtime-doctor guard` runs next to Centrifugo and checks Valkey every 5 seconds over a fresh connection:

- **A new server with old data.** It keeps the primary's `run_id` and `master_replid` in the key `realtime-doctor:server:<prefix>`. A new `run_id` is another process: a restart or a promoted replica. A new `master_replid` with a `master_replid2` on the same process is a promotion the guard did not see, such as a quick failback to the old primary. A new `master_replid` without a `master_replid2` is the primary starting a new replication backlog (its first replica, or no replica for `repl-backlog-ttl`). That loses nothing, so the history stays; the log says `new backlog on the same server`. In the other cases, if the key is still there, it deletes Centrifugo's history keys (`<prefix>.stream.*`). Every channel gets a new epoch, and clients get `recovered: false` on the next publication, or within about a minute on a quiet channel. The log says `new server with old data`. It can't tell whether writes were really lost, so it does this after every failover: one reload per `replay` client. A fresh or emptied Valkey changes nothing.
  With `detect_lost_writes` on, the guard leaves a new process (a restart or a promoted replica) to Centrifugo, so clients don't reload twice; the log says `history kept, Centrifugo starts new epochs`. It still deletes the history after a failback to the same process, which Centrifugo can miss, and after every failover or restart on Redis 6, where Centrifugo only detects channels with subscribers. The guard does not see a new server on Dragonfly, which has no `run_id`. With `detect_lost_writes_with_info` on, it leaves every case to Centrifugo if the server allows `INFO` in scripts.
- **Stuck on a replica.** It publishes a probe to `<history namespace>:global.realtime-guard` through Centrifugo's server API. When that fails 3 times in a row while a fresh connection to Valkey takes a write, Centrifugo is stuck. A Valkey that is down, full or slow is not a reason to restart. Through the image's entrypoint, the guard stops Centrifugo, so the container exits and the platform starts it again. The log says `restarting it`. Centrifugo now reconnects on its own, so this should not happen.

Where it runs:

- **The image's entrypoint (Compose, ECS, Railway, `docker run`):** the guard starts with Centrifugo. `RTB_GUARD=off` turns it off. The platform must restart a container that exits, even with exit code 0 (Centrifugo exits 0 on SIGTERM): `restart: unless-stopped` in Compose, `ALWAYS` on Railway, an ECS service.
- **Helm:** the chart runs the guard as the `realtime-guard` sidecar, and `realtime-doctor live` as Centrifugo's liveness probe, which restarts a stuck Centrifugo.
- **Not covered:** cluster mode, and a config with no history namespace or with the HTTP API off. Then use steps 4 and 5 by hand.

## Steps

1. Confirm: `realtime-doctor` on a backbone pod (`kubectl -n rtb exec deploy/realtime-backbone -- realtime-doctor`), and the provider's console.
2. If a managed service is failing over, wait. Check that the endpoint resolves to the new primary.
3. If a self-managed primary died, check that Sentinel promoted a replica (`SENTINEL get-master-addr-by-name mymaster`).
4. Check that the history was reset: `new lineage token` or `new server with old data` in the backbone log. With `detect_lost_writes` off and without the guard, run `FLUSHALL` on the new primary after any failover.
5. If publishes keep failing with `READONLY` in the backbone log, restart the backbone (`kubectl -n rtb rollout restart deploy/realtime-backbone`, or replace the task). With the guard, this happens within about 20 seconds, or about 40 on Helm.
6. If Valkey is out of memory with `noeviction`, publishes fail with an OOM error. Raise `maxmemory` or the plan, or lower `history_size` and `history_ttl`. Do not switch to an `allkeys-*` policy: it would silently evict replay history.
7. After recovery, run `realtime-doctor` again and watch `BackbonePubSubLagHigh` and `BackboneApiErrors` clear.

Restarting Centrifugo nodes does not help while Valkey is down. With `RTB_DOCTOR=strict`, restarted pods wait for Valkey before starting.
