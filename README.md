# `mar-storage-service` — Persistenza on-edge

Stack di storage locale per il cluster M.A.R. (`mar-system`): **PostgreSQL**, **Redis**, **MinIO**.

I manifest applicati dal bundle root sono in `../k8s/` (`postgres.yaml`, `redis.yaml`, `minio.yaml`, `storage-configmap.yaml`). Questa cartella contiene configurazioni e compose di supporto.

Sistema: [`../ARCHITECTURE.md`](../ARCHITECTURE.md) §5.9 §14.  
Note operative accessi: [`../CREDENTIALS.md`](../CREDENTIALS.md).

---

## Componenti

| Motore | Porta | Uso |
| :--- | ---: | :--- |
| PostgreSQL 17 | 5432 | Utenti/settings/audit dashboard (Prisma); DB Authelia se configurato |
| Redis 7 | 6379 | Sessioni Authelia, cache |
| MinIO | 9000 API / 9001 console | Object storage (snapshot, artefatti) |

Hostname CoreDNS tipici: `mar-postgres`, `mar-redis`, `mar-minio` (o alias `mar-s3` a seconda dei Service).

Esposti pubblicamente (se abilitati): console MinIO via auth-proxy / NodePort (es. 30901/30902). Postgres e Redis restano tipicamente ClusterIP only.

---

## Chi li usa

| Consumatore | Dipendenza |
| :--- | :--- |
| `mar-dashboard` | Postgres (Prisma: users, settings, command audit) |
| `mar-auth-proxy` / Authelia | Redis sessioni |
| Operatori / pipeline | MinIO bucket tipico `mar-storage` |

Env cluster (configmap): `POSTGRES_HOST`, `POSTGRES_DB`, `POSTGRES_USER`, `REDIS_URL`, `S3_ENDPOINT`, `S3_BUCKET`.

---

## Credenziali

Utenti e password **non** vanno hardcodati nei README versionati se il repo è pubblico. Fonte operativa:

- Kubernetes Secrets (`mar-storage-secrets` / equivalent)
- [`../CREDENTIALS.md`](../CREDENTIALS.md) (da aggiornare dopo ogni rotazione)

Connection string tipica (placeholder):

```text
postgresql://mar_user:<PASSWORD>@mar-postgres:5432/mar_db?sslmode=disable
redis://mar-redis:6379
```

---

## Persistenza disco

Su RPi i volume hostPath tipici puntano sotto `/var/lib/mar-data/` (postgres / redis / minio). Verificare i path esatti nei YAML del cluster prima di cancellare PVC/hostPath.

### Compose locale (opzionale)

```bash
docker compose -f docker-compose.yml up -d
```

Utile per sviluppare la dashboard senza tutto il cluster K3s.

---

## Struttura

```text
mar-storage-service/
├── postgres/
├── redis/
├── minio/
├── k8s/
├── docker-compose.yml
└── README.md
```
