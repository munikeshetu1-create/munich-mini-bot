# Munich Music Player Website — Starter v1

## Pages
- `/` — public landing page
- `/app` — Telegram Mini App user dashboard
- `/owner` — Owner-only portal shell (identity checked using the existing `/api/me` endpoint)

## Design
Dark premium background, purple/blue neon accents, glass panels, subtle CSS motion. Lightweight: no React/Three.js dependency, so it is friendly to lower-spec PCs.

## Important integration notes
This starter is designed to be served by the existing aiohttp API in the Munich Music Player bot source. It does not replace your bot source file.

1. Copy the `public`, `app`, `owner`, and `assets` folders next to the existing bot Python file.
2. In `build_api_app(bot)`, register the following routes before returning `api`:

```python
from pathlib import Path

WEB_ROOT = Path(__file__).resolve().parent

async def web_home(request):
    return web.FileResponse(WEB_ROOT / "public" / "index.html")

async def web_app_page(request):
    return web.FileResponse(WEB_ROOT / "app" / "index.html")

async def web_owner_page(request):
    return web.FileResponse(WEB_ROOT / "owner" / "index.html")

async def web_asset(request):
    name = request.match_info["name"]
    # Only serve a single file name from the assets folder.
    if "/" in name or "\\" in name or name.startswith("."):
        raise web.HTTPNotFound()
    return web.FileResponse(WEB_ROOT / "assets" / name)

api.add_routes([
    web.get("/", web_home),
    web.get("/app", web_app_page),
    web.get("/owner", web_owner_page),
    web.get("/assets/{name}", web_asset),
])
```

3. Keep your existing `api_middleware`, `validate_init_data`, `BOT_TOKEN`, and `is_owner()` logic. Do not disable authentication or expose BOT_TOKEN in JavaScript.
4. Set `WEBAPP_URL=https://YOUR_DOMAIN/app` and set `MINIAPP_ALLOWED_ORIGINS=https://YOUR_DOMAIN` in `.env`.
5. The Owner page currently verifies the logged-in Telegram identity against `/api/me` and checks `owner: true`. It is a UI starter only. Owner write operations (settings, users, staff roles, broadcasts) must be added as separate backend endpoints, each enforcing `is_owner(uid)` server-side before reading or changing bot data. They are not faked in this starter.

## First three links
- Public site: `https://YOUR_DOMAIN/`
- User app: `https://YOUR_DOMAIN/app`
- Owner portal: `https://YOUR_DOMAIN/owner`

## Languages
The public page is currently English. The app has a small English/Amharic UI toggle; next iteration should move all page copy into a shared translation dictionary and add Amharic landing-page copy.
