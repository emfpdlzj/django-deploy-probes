# API Reference

## Endpoints

`GET /healthz`

Returns process liveness only. It must not touch databases, caches, Redis, Celery, or external services.

```json
{
  "status": "ok"
}
```

`GET /readyz`

Returns deployment readiness. Configure checks with `DEPLOY_PROBES["READY_CHECKS"]`.

```json
{
  "status": "ready",
  "checks": {
    "database.default": "ok",
    "redis.default": "ok"
  }
}
```

`GET /startupz`

Returns startup/bootstrap readiness. Configure checks with `DEPLOY_PROBES["STARTUP_CHECKS"]`.
This endpoint is useful for Kubernetes `startupProbe` or deployment bootstrap validation.

```json
{
  "status": "started",
  "checks": {
    "migrations": "ok"
  }
}
```

`GET /version`

Returns deployment metadata. Build details are hidden unless `EXPOSE_BUILD_INFO=True`.

```json
{
  "service": "my-django-app",
  "environment": "prod",
  "version": "1.2.0"
}
```

## Management Command

Run the same probes without going through HTTP:

```bash
python manage.py deploy_probes healthz --json
python manage.py deploy_probes readyz --json
python manage.py deploy_probes startupz --json
python manage.py deploy_probes version --json
```

The CLI uses the same JSON payload contract as the HTTP endpoints. This makes it practical for CI/CD jobs, prestart hooks, and local debugging without changing parsers between environments.

Exit codes:

- `0`: probe passed
- `1`: probe failed
- `2`: invalid arguments or invalid Django/probe settings
- `3`: unexpected execution failure

## Settings

```python
DEPLOY_PROBES = {
    "SERVICE_NAME": "django-app",
    "ENVIRONMENT": "local",
    "VERSION": "unknown",
    "COMMIT": "unknown",
    "BRANCH": "unknown",
    "BUILD_TIME": "unknown",
    "SLOT": "unknown",
    "READY_CHECKS": [],
    "STARTUP_CHECKS": [],
    "DATABASES": ["default"],
    "CACHES": ["default"],
    "STORAGE": {},
    "REDIS": {},
    "CELERY": {
        "BROKER": False,
        "WORKERS": False,
        "RESULT_BACKEND": False,
        "TIMEOUT": 1.0,
    },
    "MIGRATIONS": {
        "DATABASE": "default",
    },
    "CUSTOM_CHECKS": [],
    "READY_CUSTOM_CHECKS": [],
    "STARTUP_CUSTOM_CHECKS": [],
    "DETAIL_LEVEL": "none",
    "INCLUDE_CHECK_DURATIONS": False,
    "REQUIRE_READY_CHECKS": False,
    "REQUIRE_STARTUP_CHECKS": False,
    "EXPOSE_CHECK_MESSAGES": False,
    "EXPOSE_VERSION": True,
    "EXPOSE_BUILD_INFO": False,
    "INTERNAL_IP_ONLY": False,
    "INTERNAL_IP_NETWORKS": [
        "127.0.0.1/32",
        "::1/128",
        "10.0.0.0/8",
        "172.16.0.0/12",
        "192.168.0.0/16",
    ],
    "TRUSTED_PROXY_NETWORKS": [],
    "CLIENT_IP_HEADER": None,
    "HEADER_TOKEN_VALIDATION": False,
    "ENABLE_OPENAPI": False,
    "OPENAPI_TAG": "Deployment Probes",
}
```

## Check Results

By default, check values are compact strings:

```json
{
  "database.default": "ok"
}
```

With `DETAIL_LEVEL="safe"`, failures include stable safe reasons:

```json
{
  "redis.default": {
    "status": "fail",
    "reason": "redis_package_missing"
  }
}
```

With `INCLUDE_CHECK_DURATIONS=True`, every check is measured independently and wrapped with
`status` and `duration_ms`:

```json
{
  "database.default": {
    "status": "ok",
    "duration_ms": 0.42
  }
}
```

## Timeout Contract

`django-deploy-probes` does not provide a global wall-clock timeout. The old top-level
`DEPLOY_PROBES["TIMEOUT"]` setting was never enforced and is rejected by the Django
system check in v0.5.0.

Generic cancellation is not safe for arbitrary synchronous Django and custom checks:
returning from an HTTP request cannot safely stop a database query, storage operation,
or user callable that is still running. Timeout enforcement therefore belongs to the
client or backend that can cancel the underlying I/O.

| Check | Timeout contract |
| --- | --- |
| Redis | `REDIS[alias]["TIMEOUT"]` controls connect and socket timeouts. |
| Celery broker | `CELERY["TIMEOUT"]` controls broker connection attempts. |
| Celery workers | `CELERY["TIMEOUT"]` is passed to `control.ping()`. |
| Celery result backend | Configure the timeout in the Celery result backend transport. |
| Database and migrations | Configure driver connection and statement timeouts in Django `DATABASES`. |
| Cache | Configure connection/read timeouts in Django `CACHES` backend options. |
| Storage | Configure connect/read timeouts on the Django storage backend. |
| Custom checks | Configure the called client and propagate its timeout exception. |

Redis and Celery timeout settings must be finite positive numbers. Redis `TIMEOUT`
takes precedence over `socket_timeout` and `socket_connect_timeout` URL query options. For operations configured
outside this package, built-in `TimeoutError` and common backend exceptions such as
`ReadTimeoutError` and `ConnectTimeoutError` are recognized. With
`DETAIL_LEVEL="safe"`, they produce:

```json
{
  "status": "fail",
  "reason": "timeout"
}
```

With the default `DETAIL_LEVEL="none"`, the same failure remains the secret-safe string
`"fail"`.

Checks currently run sequentially. Size Kubernetes `timeoutSeconds`, load balancer
timeouts, and CLI job timeouts above the worst-case sum of all configured dependency
timeouts. Internal parallel execution and result caching are intentionally not part of
this contract.

## Cache Checks

Enable `cache` in `READY_CHECKS` or `STARTUP_CHECKS` and select Django cache aliases:

```python
DEPLOY_PROBES = {
    "READY_CHECKS": ["cache"],
    "CACHES": ["default", "sessions"],
}
```

`CACHES` defaults to `["default"]` and refers to aliases in Django's `CACHES` setting.
No extra package is needed beyond the dependencies required by your cache backend.
Each `cache.<alias>` result checks a write/read/delete round trip using a unique key.
The key has a 30-second TTL and cleanup is attempted even if writing or reading fails.
Existing application keys are left untouched. No cache operation runs from `/healthz`.

With `DETAIL_LEVEL="safe"`, failures report `value_mismatch`, `delete_failed`,
`cache_check_failed`, or `timeout` without exposing backend exceptions.
Durations and CLI exit codes follow the existing probe contract.

Configure network timeouts in the cache backend; the 30-second TTL only bounds how
long a temporary key can remain. Local memory caches test only the current process,
and dummy caches fail the read-back check. A successful local cache probe does not
establish that a shared cache server is reachable. Every request performs real cache
operations, so choose probe intervals appropriate for your backend.

### Redis with read replicas

With multiple servers in `LOCATION`, [Django's Redis cache backend][redis-cache] sends
writes and deletes to the leader and reads from a replica. Replication lag can make
an immediate read miss the new value or return a value that the probe just deleted.
This can result in `value_mismatch` or `delete_failed` even when Redis is reachable.

Use a dedicated cache alias that points to the current writable leader and configure
the probe to use that alias. The application cache can continue to use its replicas.

```python
import os

redis_leader_url = os.environ["REDIS_CACHE_LEADER_URL"]

CACHES = {
    "default": {
        "BACKEND": "django.core.cache.backends.redis.RedisCache",
        "LOCATION": [redis_leader_url, os.environ["REDIS_CACHE_REPLICA_URL"]],
    },
    "probe": {
        "BACKEND": "django.core.cache.backends.redis.RedisCache",
        "LOCATION": redis_leader_url,
        "KEY_PREFIX": "deploy-probes",
        "OPTIONS": {"socket_connect_timeout": 1, "socket_timeout": 1},
    },
}

DEPLOY_PROBES = {
    "READY_CHECKS": ["cache"],
    "CACHES": ["probe"],
}
```

Use a writer endpoint that follows the leader after failover if your Redis provider
offers one. This probe verifies the leader's cache round trip. Replica health and
replication lag require separate monitoring.

[redis-cache]: https://docs.djangoproject.com/en/6.1/topics/cache/#redis

## Storage Checks

The builtin `storage` check uses Django storage aliases from `STORAGES`. That means the same probe works for local filesystem storage, S3 backends, and custom storage implementations that honor Django's storage API.

Example configuration:

```python
DEPLOY_PROBES = {
    "READY_CHECKS": ["storage"],
    "STORAGE": {
        "default": {
            "CHECK": "exists",
            "PATH": "probes/ready.txt",
        },
        "s3_media": {
            "CHECK": "write",
            "PREFIX": "deploy-probes",
        },
    },
}
```

Available modes:

- `exists`: calls `storage.exists(PATH)` and fails when the object is missing.
- `write`: creates and deletes a temporary probe object under `PREFIX`.

If you only want to confirm that the backend responds without requiring a sentinel object, set `ALLOW_MISSING=True` on an `exists` check.

## Setting Validation

The package registers Django system checks. Run this before deployment:

```bash
python manage.py check
```

`CUSTOM_CHECKS` is still accepted as a legacy alias for readiness checks. Prefer
`READY_CUSTOM_CHECKS` and `STARTUP_CUSTOM_CHECKS` for new projects so readiness and
startup behavior stay independent.

Validation catches common mistakes such as unknown check names, invalid custom check lists, invalid CIDR ranges, missing Redis locations, invalid `DETAIL_LEVEL`, and missing probe tokens.

When probes are accessed through a trusted reverse proxy, set `TRUSTED_PROXY_NETWORKS` and
`CLIENT_IP_HEADER` so `INTERNAL_IP_ONLY` can evaluate the original client IP instead of the
proxy hop. `X-Forwarded-For` is resolved by walking the proxy chain from right to left and
selecting the last untrusted address as the client IP.

Custom check entries are validated during Django system checks. Each entry must be a unique,
importable dotted path that resolves to a callable. Runtime result names must also be unique;
duplicates fail with the safe reason `duplicate_check_name` instead of overwriting an earlier
result.
