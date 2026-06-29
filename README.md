# EasyTime fallback service

Static Swedish error and maintenance pages for EasyTime, served by Nginx and designed for Traefik's Errors middleware.

The proxy configuration has been integration-tested with Traefik 3.6.17.

## Pages

| Path | Purpose |
| --- | --- |
| `/index.html` | Branded 404 page and Nginx's default body for unknown paths |
| `/500.html` | Generic page for server errors other than 503 |
| `/maintenance.html` | Maintenance page for HTTP 503 |
| `/health` | Container health check |

The HTML pages deliberately load `https://fallback.easytime.se/styles.css` as an absolute URL. Traefik keeps the visitor's original host when it substitutes an error body, so a relative stylesheet would otherwise be requested from the unavailable application.

## Deploy the fallback service in Coolify

1. Create a Coolify application from `git@github.com:HopeElectrics/EasyTime-Fallback.git`.
2. Select the repository Dockerfile as the build pack and expose container port `80`.
3. Assign `fallback.easytime.se` to the application and deploy it.
4. Confirm `https://fallback.easytime.se/health` returns `ok` before enabling the proxy middlewares.

## Configure the Coolify proxy

Copy [`proxy/dynamic/easytime-errors.yml`](proxy/dynamic/easytime-errors.yml) to:

```text
/data/coolify/proxy/dynamic/easytime-errors.yml
```

The file contains a single `http:` root with the wildcard router, both error middlewares, and the fallback service. Do not paste its sections as multiple `http:` roots in the same YAML file.

Add both middlewares to the HTTPS entrypoint in the proxy command:

```yaml
- --entrypoints.https.http.middlewares=global-maintenance@file,global-errors@file
```

[`proxy/docker-compose.yml`](proxy/docker-compose.yml) is a complete sanitized version of the supplied proxy Compose file. Keep `HETZNER_API_TOKEN` in Coolify's secret environment settings; never commit its value. The token previously shared in plain text must be revoked and replaced.

After changing the dynamic file, Traefik reloads it automatically because the file provider is configured with `watch=true`. Restart the proxy only when changing its Compose command.

## EasyTime maintenance trigger

`SITE_ALLOWED_IPS` is enforced by EasyTime itself. Its rejected response must use HTTP 503:

```js
res.status(503).set("Retry-After", "300").send("Service Unavailable.");
```

Traefik replaces that body with `/maintenance.html` while preserving the original hostname and 503 status. The middleware for other server errors intentionally excludes 503. Normal application-level 403 JSON responses are therefore left untouched.

## Local checks

```sh
docker build -t easytime-fallback .
docker run --rm -p 8088:80 easytime-fallback
curl -i http://127.0.0.1:8088/health
curl -i http://127.0.0.1:8088/missing-page
curl -i http://127.0.0.1:8088/500.html
curl -i http://127.0.0.1:8088/maintenance.html
```

An unknown path must return HTTP 404 with the contents of `index.html`. Direct requests for the three HTML documents return HTTP 200; Traefik enforces the original application error status when it uses them as replacement bodies.
