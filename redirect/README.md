# hafiz.muslim-web.com redirect site

The legacy host `hafiz.muslim-web.com` has to keep working: it was the original
URL and users still have it bookmarked. GitHub Pages can only serve one custom
domain per site, and it cannot issue HTTP redirects, so the old host is served
by a tiny separate Netlify site that lives in this directory.

## Files

| File             | Purpose                                                    |
| ---------------- | ---------------------------------------------------------- |
| `_redirects`     | Edge 302/301 rule sending every path to the new host       |
| `index.html`     | Fallback page that unregisters the old service worker      |
| `netlify.toml`   | Publishes this directory as-is, no build step              |

## Netlify setup

1. Netlify → **Add new site** → **Import an existing project** → pick this repo.
2. Set:
   - **Base directory**: `redirect`
   - **Build command**: *(empty)*
   - **Publish directory**: `.`
3. Deploy, then **Domain management** → **Add a domain** →
   `hafiz.muslim-web.com`.
4. In GoDaddy, replace the `hafiz` record:

   | Type  | Name  | Value                    |
   | ----- | ----- | ------------------------ |
   | CNAME | hafiz | `<site-name>.netlify.app` |

   Remove the old `hafiz` CNAME pointing at `rdesoky.github.io`.
5. Wait for Netlify to provision the Let's Encrypt certificate for
   `hafiz.muslim-web.com` (usually a few minutes), then enable **Force HTTPS**.

Verify:

```bash
dig +short hafiz.muslim-web.com
curl -sI http://hafiz.muslim-web.com/surah/2 | head -3
```

## Redirect status

`_redirects` sends a permanent **301** to `https://www.muslim-web.com`, which is
now safe: GitHub Pages issued a valid Let's Encrypt certificate for the host and
**Enforce HTTPS** is enabled, so `http://www.muslim-web.com` also 301s to HTTPS.

Do not downgrade this rule back to `http://` — browsers cache permanent
redirects, and an early 301 to the insecure origin would keep sending visitors
there even after the rule changed.

## Service worker caveat

The old app registered a service worker that answers navigations cache-first
from `/index.html`. Visitors whose browser still holds that cache never make a
network request to `hafiz`, so neither the redirect rule nor `index.html` can
reach them; they keep seeing the cached app until the browser evicts the cache
or they clear site data. `index.html` exists to catch them (and everyone else)
as soon as the cache is gone: it unregisters the worker, deletes the caches, and
forwards to the new host.
