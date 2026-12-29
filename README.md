# Distributed DB demo

A small distributed database you can break on purpose. Two PostgreSQL masters each own three shards, a Node.js backend decides where rows go, and a web dashboard lets you insert data, stop shards, bring them back and rebalance. Everything runs locally in Docker Compose, with Prometheus, Grafana and Loki alongside so you can watch what happens.

The data is a fake shop inventory (`barang`) with an ID, a name and a stock count. Master 1 holds food and groceries, master 2 holds household and non-food items.

```
backend :3000
 ├── master1 :5432 ── shard1 :5434, shard2 :5435, shard3 :5436
 └── master2 :5433 ── shard4 :5437, shard5 :5438, shard6 :5439
```

A master keeps every row in its half of the data, plus a `target_shard` column saying which shard has the copy. Each shard starts with 100 rows. There are no replicas.

## Running it

You need Docker with Compose.

```bash
git clone https://github.com/Deeeezw/DBMS.git
cd DBMS
docker compose -p distr up -d --build
```

Keep the `-p distr`. Promtail only collects logs from a Compose project with that name, so without it the container logs never reach Loki.

| | |
|---|---|
| Dashboard | http://localhost:3000 |
| Grafana | http://localhost:3001 (opens without a login) |
| Prometheus | http://localhost:9090 |

The seed SQL only runs when the volumes are empty. To go back to the original 600 rows:

```bash
docker compose -p distr down -v
docker compose -p distr up -d
```

`.env.example` isn't wired up yet. The credentials are written directly in `docker-compose.yml`, so change them there.

## How it behaves

**Inserts** go to the master first, then to whichever of its online shards has the fewest rows. IDs 1 to 600 are seed data. New rows start at 601 on master 1 and 901 on master 2. Nothing keeps the two ranges apart, so after 300 new rows on master 1 its IDs start to overlap with master 2's, and lookups and deletes always check master 1 first.

**Killing a shard** really stops its container, through the Docker socket. The other shards carry on. If a master is down you can still read its shards, but you can't write to that half.

**Sync** goes through every row on the masters and re-inserts any that are missing from their shard. It doesn't remove rows that shouldn't be there.

**Rebalance** moves rows from the fullest shard to the emptiest one under the same master, if they differ by more than 10 rows. Recover any stopped shards first. A stopped shard counts as empty, so it gets picked as the destination and nothing moves.

**Deletes** remove the row from the master and then from its three shards, one after another and not in a transaction. If a shard is down at that moment, it still has the row when it comes back.

## API

The dashboard uses these, and you can call them directly.

| | |
|---|---|
| `GET /api/status` | which nodes are up, and row counts |
| `GET /api/data` | rows from every node, up to 5000 each |
| `GET /api/lookup-item/:id` | find an item and the master that owns it |
| `GET /api/events` | last 30 events, syncs and rebalances |
| `POST /api/add-data` | `{ count, master }`, adds 1 to 5000 random items |
| `POST /api/insert-item` | `{ id_barang?, nama_barang?, stok?, master? }` |
| `DELETE /api/delete-item/:id` | delete an item |
| `POST /api/kill-shard/:id`, `/api/recover-shard/:id` | one shard, 1 to 6 |
| `POST /api/kill-all-shards`, `/api/recover-all-shards` | all six |
| `POST /api/sync`, `/api/rebalance` | described above |
| `GET /api/health`, `/metrics` | health check and Prometheus metrics |

Most errors come back as HTTP 200 with `"success": false`, so check the body and not only the status code.

## Logs and metrics

Grafana starts with one dashboard showing container CPU, memory and network, shard uptime and rows per shard. For logs, open Explore, choose Loki and try:

```logql
{app="backend"}
{app="backend"} |= "Manual insert"
{container="shard1"}
```

## Where things are

- `backend/server.js` is the whole API. `backend/public/index.html` is the dashboard.
- `env/01_master1_init.sql` to `env/08_shard6_init.sql` create and seed the databases.
- `dashboard/` has the Prometheus, Grafana, Loki and Promtail config.

`env/01_master_init.sql`, `env/02_shard_init.sql` and `dashboard/dashboard-template.json` are left over from an earlier version with one master and five shards. Nothing loads them. The Postgres exporter still has two queries for tables from that version (`master_data` and `event_queue`), so those metrics don't show up.

This is for running on your own machine. The backend can control Docker, the passwords are defaults and Grafana gives everyone admin rights, so don't put it on a public server.
