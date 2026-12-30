<p align="center">
  <img src=".github/art/icon.png" alt="Cloudflare Worker CORS Proxy icon" width="96" height="96" />
</p>

<h1 align="center">Cloudflare Worker CORS Proxy</h1>

<p align="center">
  <strong>Self-hosted CORS proxy in a single 94-line JavaScript file for Cloudflare Workers.</strong><br />
  Proxy cross-origin <code>GET</code>, <code>HEAD</code>, and <code>OPTIONS</code> requests at the edge with built-in Cloudflare caching and optional forced file downloads, with zero npm dependencies.
</p>

<p align="center">
  <a href="https://workers.cloudflare.com/">
    <img src="https://img.shields.io/badge/Cloudflare-Workers-F38020?logo=cloudflareworkers&logoColor=white" alt="Cloudflare Workers" />
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/github/license/AlejandroAkbal/Cloudflare-Worker-Cors-Proxy" alt="MIT License" />
  </a>
  <a href="#usage">
    <img src="https://img.shields.io/badge/methods-GET%20%7C%20HEAD%20%7C%20OPTIONS-0F8A5F" alt="Supported methods: GET, HEAD, OPTIONS" />
  </a>
  <a href="worker.js">
    <img src="https://img.shields.io/badge/dependencies-0-161B26" alt="Zero dependencies" />
  </a>
</p>

## Direct fetch vs. Worker proxy

<p align="center">
  <img
    src=".github/art/architecture-preview.png"
    alt="Comparison showing a direct browser fetch blocked by CORS policy next to a Cloudflare Worker CORS Proxy request returning HTTP 200 with Access-Control-Allow-Origin, Vary, Cloudflare edge caching, and optional Content-Disposition attachment headers"
    width="800"
  />
</p>

Browser requests to third-party endpoints that omit `Access-Control-Allow-Origin` fail with a CORS error. Deploying `worker.js` to your own Cloudflare account gives your frontend a dedicated edge proxy that fetches the upstream resource, adds `Access-Control-Allow-Origin: *` and `Vary: Origin`, and enables Cloudflare edge caching via `cf.cacheEverything`.

## Quick start

### Option 1: Deploy with Wrangler in one command

Clone the repository and publish `worker.js` directly with [Wrangler](https://developers.cloudflare.com/workers/get-started/guide/). No `wrangler.toml` or build step is required.

```bash
git clone https://github.com/AlejandroAkbal/Cloudflare-Worker-Cors-Proxy.git
cd Cloudflare-Worker-Cors-Proxy
npx wrangler deploy worker.js --name cors-proxy --compatibility-date 2026-01-01
```

If you have not signed in to Wrangler on your machine yet, Wrangler opens a browser login prompt on the first deploy (or run `npx wrangler login` first).

### Option 2: Deploy from the Cloudflare Dashboard

1. Open the Cloudflare Dashboard and go to **Workers & Pages > Create > Create Worker**.
2. Name your Worker and click **Deploy**, then click **Edit code**.
3. Paste the full contents of [`worker.js`](worker.js) into the editor and click **Deploy**.

## Usage

Pass the target URL in the `q` query parameter. Always URL-encode target URLs that contain their own query parameters.

### Fetch an asset or JSON endpoint from the browser

```js
const targetUrl = "https://example.com/data.json?page=1";
const proxyUrl = `https://cors-proxy.example.workers.dev/?q=${encodeURIComponent(targetUrl)}`;

const response = await fetch(proxyUrl);
const data = await response.json();
```

### Force a browser file download

Append `download` as a query parameter to add `Content-Disposition: attachment` to the response:

```text
https://cors-proxy.example.workers.dev/?q=https://example.com/image.png&download
```

### Verify with curl

```bash
curl -I "https://cors-proxy.example.workers.dev/?q=https://example.com/image.png"
```

### Request and response reference

Every behavior below comes directly from [`worker.js`](worker.js):

| Behavior | Detail |
| :--- | :--- |
| Supported methods | `GET`, `HEAD`, and `OPTIONS`. All other methods (including `POST`, `PUT`, `PATCH`, and `DELETE`) return `405`. |
| `q` query parameter | Required target URL. Requests without `q` return `422` with status text `You have to append a query: "?q=URL"`. |
| `download` query parameter | Optional flag. When present (`&download` or `&download=1`), the Worker sets `Content-Disposition: attachment`. |
| Edge caching | Upstream fetches pass `cf: { cacheEverything: true }` to cache responses at Cloudflare edge locations. |
| Outgoing headers | Sets `Host` to `urlFromQuery.origin` and `Referer` to `urlFromQuery.toString()`. |
| Response CORS headers | Sets `Access-Control-Allow-Origin: *` and `Vary: Origin` on proxied responses. |
| `OPTIONS` preflight | When `Origin`, `Access-Control-Request-Method`, and `Access-Control-Request-Headers` are present, returns `Access-Control-Allow-Origin: *`, `Access-Control-Allow-Methods: GET, HEAD, OPTIONS`, and `Access-Control-Max-Age: 86400`. Otherwise returns `Allow: GET, HEAD, OPTIONS`. |

## Self-hosted alternative to cors-anywhere, corsproxy.io, and allOrigins

| Tool | Hosting model | Free tier or pricing | Edge caching | Access control | License |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Cloudflare Worker CORS Proxy** | Self-hosted on Cloudflare Workers | 100,000 requests/day on Cloudflare Free plan | Built in (`cacheEverything: true`) | Edit `worker.js` directly | MIT |
| **cors-anywhere** (`Rob--W/cors-anywhere`) | Self-hosted Node.js server (public demo requires manual opt-in) | Self-hosting cost | None by default | Origin whitelist and blacklist | MIT |
| **corsproxy.io** | Managed SaaS | 10,000 requests/month free for dev; paid plans from $5/month | Paid tiers | Domain allowlist on paid plans | Proprietary |
| **allOrigins** (`gnuns/allOrigins`) | Shared public proxy or self-hosted Node.js | Community-funded public instance (shared rate and congestion) | Basic cache | Self-hosted only | MIT |
| **cloudflare-cors-anywhere** (`Zibri/cloudflare-cors-anywhere`) | Self-hosted on Cloudflare Workers | 100,000 requests/day on Cloudflare Free plan | Not enabled by default | Regex whitelist and blacklist | MIT |

## Cloudflare Workers free plan limits

This Worker runs on the [Cloudflare Workers Free plan](https://developers.cloudflare.com/workers/platform/pricing/) with no credit card required to start:

- **100,000 requests per day** across your Cloudflare account.
- **10 ms CPU time per invocation.** Time spent waiting on the upstream `fetch()` network I/O does not count toward CPU time.
- **128 MB memory** per Worker isolate and **50 subrequests** per invocation.

## Security

Out of the box, [`worker.js`](worker.js) sets `Access-Control-Allow-Origin: *` and proxies any URL supplied in `?q=`. Leaving an open CORS proxy on a public `*.workers.dev` subdomain lets third parties burn your daily Cloudflare quota or send requests to arbitrary hosts through your account.

Before using this Worker in production, restrict both the calling browser `Origin` and the allowed upstream hostnames at the top of `handleRequest` and `handleOptions`:

```js
const ALLOWED_ORIGINS = new Set([
    'https://app.example.com',
    'http://localhost:3000',
])

const ALLOWED_HOSTS = new Set([
    'cdn.example.com',
    'api.example.com',
])

function getAllowedOrigin(request) {
    const origin = request.headers.get('Origin')
    return origin && ALLOWED_ORIGINS.has(origin) ? origin : null
}

function parseAllowedTarget(rawUrl) {
    let parsed
    try {
        parsed = new URL(rawUrl)
    } catch {
        return null
    }
    if (parsed.protocol !== 'https:' || !ALLOWED_HOSTS.has(parsed.hostname)) {
        return null
    }
    return parsed
}
```

Then enforce both checks before calling `fetch(request)`:

1. Reject requests whose `Origin` is not in `ALLOWED_ORIGINS` with `403`, and set `Access-Control-Allow-Origin` to the matched origin instead of `*` while keeping `Vary: Origin`.
2. Return `400` or `403` when `parseAllowedTarget(urlStringFromQuery)` returns `null`.

## Comparison with the original Cloudflare template

This repository started from the [Cloudflare Workers CORS header proxy template](https://developers.cloudflare.com/workers/examples/cors-header-proxy/). Both files stay in the repository for side-by-side comparison:

- [`worker.js`](worker.js): Current ES Modules Worker (`export default { fetch }`) with `switch`-based method routing for `GET`, `HEAD`, and `OPTIONS`, `?q=` and `&download` query handling, `cf.cacheEverything: true`, and no inline HTML demo page.
- [`worker.original.js`](worker.original.js): Legacy Service Worker syntax (`addEventListener('fetch', ...)`) kept for historical reference, including the template's `POST` route and inline HTML test page.

## Known limits

- **Read-only methods by default.** `worker.js` handles `GET`, `HEAD`, and `OPTIONS` only. `POST`, `PUT`, `PATCH`, and `DELETE` return `405`.
- **Custom request headers in preflight.** `handleOptions` returns `Access-Control-Allow-Methods` and `Access-Control-Max-Age` but does not set `Access-Control-Allow-Headers`. Add `Access-Control-Allow-Headers` (for example, echoing `request.headers.get('Access-Control-Request-Headers')` after validating it) if your client sends custom headers such as `Authorization` or `Content-Type`.
- **Invalid `?q=` URLs.** Stock `worker.js` calls `new URL(urlStringFromQuery)` without a `try`/`catch`, so malformed URL strings cause an unhandled exception until you add validation like `parseAllowedTarget` above.
- **Open access by default.** Add the origin and host allowlists in the [Security](#security) section before exposing a production Worker URL.

## License

MIT. See [LICENSE](LICENSE).
