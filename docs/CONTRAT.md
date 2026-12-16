# 📜 Contrat d'interface — v1

> Source de vérité partagée par l'API, le worker, la plateforme et la CI.
> À remplir **ensemble** en séquence 0, puis à valider dans l'issue « Contrat d'interface v1 »
> (template `📜 Contrat d'interface`). Toute modification ultérieure passe par une PR relue
> par les rôles concernés.
>
> Validé par : API ☑ · Worker ☑ · Plateforme ☑ · CI & Ops ☐

## Ressources AWS (Floci)

| Élément | Valeur |
|---|---|
| Endpoint (dans le réseau Docker) | `http://floci:4566` |
| Région | `us-east-1` |
| Bucket S3 | `uploads` |
| Queue SQS | `jobs` (standard, `VisibilityTimeout` par défaut 30 s) |
| Dead-letter queue | `jobs-dlq`, `maxReceiveCount=3` (RedrivePolicy posée sur `jobs`) |
| Table DynamoDB | `results`, clé de partition `job_id` (type `S`), `PAY_PER_REQUEST` |
| Clé S3 d'un fichier | `<job_id>/<filename>` (`filename` passé dans `secure_filename`, `fichier` si vide) |

## Message SQS (JSON, publié par l'API)

Publié **après** l'écriture S3 puis l'item `PENDING`. Corps du message = JSON UTF-8 :

```json
{
  "job_id": "3f2b8c1e-6a4d-4e0b-9a7f-2c1d5e8b9a10",
  "bucket": "uploads",
  "key": "3f2b8c1e-6a4d-4e0b-9a7f-2c1d5e8b9a10/rapport.txt",
  "filename": "rapport.txt",
  "submitted_at": "2026-12-16T16:25:44Z"
}
```

| Champ | Type | Obligatoire | Remarque |
|---|---|---|---|
| `job_id` | string (UUID v4) | oui | identique à la clé DynamoDB |
| `bucket` | string | oui | `uploads` |
| `key` | string | oui | clé S3 exacte de l'objet |
| `filename` | string | non | nom nettoyé ; s'il est absent, le worker prend la fin de `key` |
| `submitted_at` | string (ISO 8601 UTC) | oui | date du dépôt, recopiée par le worker dans l'item final |

Un message qui n'est pas du JSON valide, ou à qui il manque `job_id`, `bucket` ou `key`, est **illisible** (voir « Gestion des erreurs »).

## Item DynamoDB (`results`)

| Attribut | Type | Écrit par | Remarque |
|---|---|---|---|
| `job_id` | S | API | clé de partition (UUID v4) |
| `status` | S | API puis worker | valeurs possibles : `PENDING`, `DONE`, `FAILED` |
| `filename` | S | API (worker le réécrit) | nom nettoyé du fichier |
| `submitted_at` | S | API (worker la recopie) | date ISO 8601 UTC du dépôt |
| `lines` | N | worker (`DONE`) | `len(text.splitlines())` |
| `words` | N | worker (`DONE`) | `len(text.split())` |
| `bytes` | N | worker (`DONE`) | `len(data)` en octets |
| `sha256` | S | worker (`DONE`) | empreinte hexadécimale minuscule (64 caractères) |
| `processed_at` | S | worker (`DONE` / `FAILED`) | date ISO 8601 UTC de fin de traitement |
| `error` | S | worker (`FAILED`) | message court, ex. `objet introuvable dans S3` (doit contenir « introuvable ») |

Le worker écrit l'item **complet** (`put_item`) avec `job_id` et `filename` repris du message ; il recopie aussi `submitted_at` depuis le message (s'il est présent), sinon `put_item` effacerait la date de dépôt. L'API convertit les `Decimal` en entiers (`to_json`) avant de répondre.

## API HTTP (port 8000)

| Route | Requête | Réponses |
|---|---|---|
| `POST /upload` | `multipart/form-data`, champ `file` (≤ 10 Mo) | `202 {"job_id": "<uuid>"}` · `400 {"error": "champ multipart 'file' manquant"}` · `413` si > 10 Mo |
| `GET /status/<job_id>` | aucun corps | `200` item DynamoDB en JSON · `404 {"error": "job inconnu"}` |
| `GET /healthz` | aucun corps | `200 {"status": "ok", "version": "<APP_VERSION>"}` si le bucket est joignable (`head_bucket`) · `503 {"status": "error"}` sinon |
| `GET /metrics` | aucun corps | `200`, format texte Prometheus |

## Gestion des erreurs du worker

| Cas | Décision |
|---|---|
| Succès | item `status=DONE` + stats, `delete_message`, `jobs_processed_total` +1 |
| Fichier S3 absent (`NoSuchKey`) | erreur **définitive** : item `status=FAILED` + `error`, `delete_message` (pas de retry), `jobs_failed_total` +1 |
| Message illisible (JSON invalide, champ manquant) ou erreur passagère (Floci indisponible…) | `change_message_visibility(VisibilityTimeout=0)` pour un retry immédiat, `jobs_failed_total` +1 ; après **3** réceptions, SQS le déplace dans `jobs-dlq` |
| Toute autre exception | même chose que la ligne précédente : le worker **ne plante jamais** |
| `SIGTERM` | finit le message en cours, sort de la boucle en moins de 15 s |

Réception : long polling `receive_message(WaitTimeSeconds=10, MaxNumberOfMessages=5)`.

## Métriques Prometheus

| Service | Port | Métriques |
|---|---|---|
| API | `8000` (`/metrics`) | `uploads_total` (Counter) · `http_requests_total{route, code}` (Counter) · `upload_bytes` (Histogram, buckets 100 o → 10 Mo) |
| Worker | `9100` (`/metrics`) | `jobs_processed_total` (Counter) · `jobs_failed_total` (Counter) · `job_processing_seconds` (Histogram) |

Jobs Prometheus : `api` (`api:8000`) et `worker` (`worker:9100`) en compose ; `tasks.api` / `tasks.worker` en Swarm.

## Configuration commune

| Variable | Défaut |
|---|---|
| `AWS_ENDPOINT_URL` | `http://floci:4566` |
| `AWS_DEFAULT_REGION` | `us-east-1` |
| `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` | `test` / `test` (compose uniquement) |
| `BUCKET_NAME` | `uploads` |
| `QUEUE_NAME` | `jobs` (la DLQ est `${QUEUE_NAME}-dlq`) |
| `TABLE_NAME` | `results` |
| `METRICS_PORT` (worker) | `9100` |
| `SECRETS_DIR` | `/run/secrets` |
| `APP_VERSION` (API) | `dev` (`ARG APP_VERSION` à la construction de l'image) |

**Secrets** : en Swarm, deux Docker secrets `aws_access_key_id` et `aws_secret_access_key`, lus dans `/run/secrets/<nom>` par l'API, le worker et l'init. S'ils sont absents (mode compose), repli sur les variables d'environnement `AWS_ACCESS_KEY_ID` et `AWS_SECRET_ACCESS_KEY`. Aucun secret dans le code, les images ni les logs.
