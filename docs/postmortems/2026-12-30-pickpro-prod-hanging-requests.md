# Post-mortem — pickpro prod: requests hanging for ~15 minutes

Date: 2026-12-30. Namespace: `pickpro`. Cluster: `contabo-prd` (k3s v1.37.0+k3s1, 10 nodes).

All times are UTC.

## Summary

After a short outage of the internal network (Tailscale mesh) between 11:13 and 11:18,
every request served by five of the eight `pickpro-api` pods (the ones on `vmi3322099`
and `vmi3322100`) hung for about 15 minutes 30 before answering, while requests served by
the three pods on `vmi3549081` answered in under 1.5 s. From a user's point of view, the
vivier and chat threads pages looked stuck.

The pods holding the dead connections were recreated and the problem stopped. The
network-level event that invalidated those connections was not identified.

## Timeline

| Time | Event |
|---|---|
| 2026-12-29 18:02 | Node `vmi3794476` (`pg-pickpro`, hosts the prod `pgvector`) reboots. |
| 2026-12-29 18:02–18:05 | `pgvector` is unreachable. 3 `pickpro-api` and 2 `pickpro-indexing-api` pods crash at startup (`ConnectionRefusedError` on `pgvector:5432`, exit code 3) and restart up to 4 times. |
| 2026-12-30 11:13–11:18 | Tailscale path flaps between nodes. Node journals on `vmi3322099` and `vmi3794476` show the kubelet load balancer losing `100.64.0.1:6443` and Tailscale "timeout opening" errors. Five nodes are marked `NodeNotReady` and recover within minutes. The Traefik container restarts (exit code 255). No node reboots: `vmi3322099` boot time is still 2026-10-18. |
| 11:52:20 | First user request after the event. It lands on a pod on `vmi3322099` and hangs. |
| 11:52–11:56 | 25 requests land on the 5 pods on `vmi3322099` / `vmi3322100`. All hang. The 30 requests served by the 3 pods on `vmi3549081` in the same minutes answer in 92–1452 ms. |
| 12:08–12:12 | The 25 requests complete one by one with status 200, each after 925–995 s. |
| ~12:13 | Socket inspection of pod `gjdlf` (`vmi3322099`): one connection to `pgvector:5432` is in endless TCP retransmission. A connection opened from the same pod to `pgvector` and `valkey` by ClusterIP exchanges data in under 1 ms. |
| 12:14–12:25 | Pods holding the old connections are recreated: 8 `pickpro-api`, 6 `pickpro-indexing-api`, `pickpro-notifications`, 2 `cloudflared`. |
| 12:37 | `oauth2-proxy` upgraded from 1 to 2 replicas on two different nodes (Helm revision 6). |
| 12:40:20–12:41:21 | Authenticated traffic is served normally again: 51 requests, all status 200, slowest 2459 ms. |
| 12:41:50 | Node `vmi3322099` reboots (second maintenance wave). All its containers restart. |
| 12:42:21 | The only `logto` pod runs on `vmi3322099`. The `oidc/token` endpoint answers 503, so the refresh of an existing session fails and `oauth2-proxy` deletes that session. The user sees "unauthorized" on every page until a new login. |
| 12:43:44 | Node `vmi3322099` is Ready again. `logto` answers 200 on `/oidc/jwks` at 12:49. |
| 12:43:58 | `openbao-0` (on the same node) restarts and comes back **sealed** (shamir seal, 5 shares). It stays sealed until an operator unseals it. |

## Evidence

Request durations were extracted from the logs of the 8 `pickpro-api` pods over 7 hours
(55 requests other than health checks). Every request over 5 s is on a pod located on
`vmi3322099` or `vmi3322100`:

```
pod     start(UTC) -> end(UTC)     ms       method path
gjdlf   11:52:20 -> 12:08:08    947774  GET /auth/userinfo [200]
rsgxb   11:53:07 -> 12:08:41    933503  GET /settings/profile/picture [200]
sqlhh   11:53:06 -> 12:08:47    940192  GET /chat/messages [200]
x2h2d   11:53:07 -> 12:09:07    959871  GET /calendar-providers/google/status [200]
x2h2d   11:53:56 -> 12:09:38    941501  GET /auth/userinfo [200]
lgpn8   11:53:07 -> 12:09:42    994989  GET /notifications [200]
sqlhh   11:54:30 -> 12:10:13    942883  GET /auth/userinfo [200]
... 17 more, all between 925518 ms and 952619 ms
fast requests (<5s) per pod: {'b8tbf': 10, 'fxlcx': 10, 'qtqbl': 10}   (all on vmi3549081)
```

Other observations:

- The durations match the Linux TCP retransmission timeout (`net.ipv4.tcp_retries2 = 15`,
  about 924.6 s on every node). Each request waited for the kernel to declare its
  connection dead, then succeeded immediately on a fresh connection.
- No health check gap was seen on any pod during the hang, so the Python processes were
  not blocked. Only the already established connections were affected.
- Nodes were not saturated: conntrack usage on `vmi3322099` was 1797 of 196608 entries,
  pod CPU usage was below 40 m cores per API pod, `pgvector` had 66 of 400 connections open.
- The MTU chain is consistent on healthy and affected nodes (tailscale0 1280, flannel.1
  and cni0 1230) and maximum-size packets pass between them.
- `cloudflared` logged 52 "Incoming request ended abruptly: context canceled" errors in
  15 minutes on `api.pickorp.ai`: browsers giving up on requests that never answered.
- The `pickpro-dev` API pod also runs on `vmi3322100` with connections opened on 2026-12-26
  and answered requests in 202–931 ms at 11:52:07, the same minute the prod pods hung.
  So the node itself is not the discriminator: only some established connections of
  some prod pods were dead.
- Contrary to first impressions, the `202 Accepted` responses of `/oauth2/auth` are the
  normal authenticated answer of that endpoint, not a fault.

## What is established

- The hang is caused by established TCP connections that stopped delivering data after
  the 11:13–11:18 network event, on specific prod API pods, while new connections from the
  same pods and the same nodes worked.
- Requests stayed stuck because nothing below the application detects such a connection
  early: the kernel needs about 924 s to give up, and the application has no shorter
  timeout or retry on that path.

## What is not established

- Which network or netfilter event invalidated exactly those connections. The nodes did
  not reboot, `k3s-agent` did not restart, the conntrack table was not full and no kernel
  network error was logged in the window. The exact trigger still needs a reproduction or
  a conntrack capture on the affected nodes.
- Why node `vmi3794476` rebooted on 2026-12-29 at 18:02.

## Actions taken

| Action | Where |
|---|---|
| Recreated the pods that held the old connections (`pickpro-api`, `pickpro-indexing-api`, `pickpro-notifications`, `cloudflared`) | cluster, 2026-12-30 12:14–12:25 UTC |
| `oauth2-proxy` runs on 2 replicas spread on two nodes | `config/prd/oauth2-proxy/pickpro/values.yaml`, Helm revision 6 |
| `pickpro-front` runs on 2 replicas and its probes allow a 3 s timeout | `prd/pickpro/pickpro-front/deployment.yaml` |
| `pickpro-api`, `pickpro-indexing-api` and `pickpro-notifications` wait for the database before starting, instead of crashing and restarting | `prd/pickpro/<workload>/deployment.yaml` |

Checks after the changes: all 8 API pods show fresh connections with none in
retransmission; `https://api.pickorp.ai/pickpro/rest/v1/health` answers 401 (expected
without a session) in 0.13–0.34 s and `https://app.pickorp.ai/config.json` answers 200.

Authenticated user traffic after the pod recreation (12:40:20–12:41:21 UTC): 51 requests
(`/profiles`, `/chat/threads`, `/projects`, `/notifications`, ...), all with status 200,
slowest one 2459 ms, none above 5 s. They were served by pods on `vmi3322098` (20 requests,
up to 2459 ms) and `vmi3549081` (31 requests, up to 382 ms). No request landed on a pod of
`vmi3322099` or `vmi3322100` during that window.

## Runbook: requests hang after a network or node event

1. Compare request durations per pod: `kubectl logs -n pickpro deploy/pickpro-api --all-pods=true --since=2h | grep 'duration='`.
   Durations between 920000 ms and 1000000 ms mean a dead connection.
2. Recreate the pods on the affected nodes, in waves, keeping stateful single pods
   (`pgvector`, `valkey`, `rustfs-pickpro`) untouched:

   ```
   kubectl get pods -n pickpro -o wide | grep -E 'NODE_A|NODE_B' | awk '{print $1}' | xargs kubectl delete pod -n pickpro
   ```

   Do not use `kubectl rollout restart` in this repository: Flux removes the annotation it
   adds within its 2 minute sync interval and the rollout stops halfway.
3. Confirm that the new pods have no connection in retransmission and that new requests
   complete quickly.

## Follow-ups

- **Unseal `openbao-0`** after the reboot of `vmi3322099` (manual, with the key holders).
  While it is sealed, ExternalSecrets cannot refresh and new secrets cannot be read;
  running pods are not affected.
- **`logto` on more than one replica.** It is the single sign-on for pickpro and runs on one
  pod with no data volume. When its node reboots, every session refresh fails with a 503
  and `oauth2-proxy` drops the session, which logs users out.
- **Detect dead connections in the application** (`pickpro-back`, outside this repository).
  This is the fix that would turn a 15 minute hang into a short retry: a short timeout and
  a retry on a fresh connection for database, Valkey, NATS, Logto, RustFS and indexing
  calls, and a keep-alive or idle limit on pooled connections.
- **Traefik on 2 replicas.** Traefik is the only entry point for public traffic and runs on
  one replica on the control plane. It is managed by the k3s Helm controller
  (`helmcharts.helm.cattle.io/traefik`, chart `traefik-41.4.2+up41.4.0`), so a plain
  `helm upgrade` is not the right mechanism. The durable change is a customised
  `traefik.yaml` override in `/var/lib/rancher/k3s/server/manifests/` on the control plane
  with `replicaCount: 2` and a pod anti-affinity.
- Find out whether the other namespaces have pods with the same dead connections after an
  event like this one (`soludev`, `openobserve-collector`, `pickpro-dev` were not checked
  before their connections were used again).
