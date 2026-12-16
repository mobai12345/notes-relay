# relay-entry (deploy copy, CONFIG_JSON patch)

VLESS-over-WebSocket relay entry: Node + `ws`, TCP only. Root `/` serves a
plain page (health check). WS routes by path; VLESS uuid must match config.

## Config

| Env var | Meaning |
|---|---|
| `PORT` | Listen port (platform-assigned wins, default 3000) |
| `CONFIG_JSON` | Inline line config JSON (takes precedence). Treat as a secret: it contains the upstream proxy host, which carries the auth token as a subdomain. |
| `CONFIG_URL` | Fallback: HTTPS URL of the same JSON, fetched at boot and every 5 min. |
| `CONFIG_TOKEN` | Optional `x-config-token` header sent only to the CONFIG_URL host. |

JSON shape:

```json
{"lines":{"us":{"uuid":"<uuid>","path":"/ws-us-xxxx","ur_host":"<token>.<proxy-host>","ur_port":7119}}}
```

Note: upstream CONNECT carries no Proxy-Authorization; URnetwork edge auth
is the auth token as the first hostname label, so `ur_host` must be the
full token-subdomain host from `https_proxy_url`, not the bare proxy host.
Logs never print `ur_host`, uuid, or token.

## Deploy (Render free web service)

- Runtime: Node (or Docker with the included Dockerfile)
- Build: `npm install` · Start: `node index.js`
- Env: `CONFIG_JSON` = the JSON above (secret)
- Health check path: `/`
