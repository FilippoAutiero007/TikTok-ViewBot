# TikTok ViewBot

> **Status: Discontinued / Archived**
>
> **Why this project was abandoned:**
> - **TikTok API WAF blocks:** Account registration and follow endpoints (`passport/app/region/`, `passport/device/register/`, `passport/email/register/v2/`) are blocked by TikTok's WAF and anti-bot checks, preventing automated account creation and actions.
> - **Zefoy limitations:** The Zefoy automation relies on upstream service availability, enforces 60–120s cooldowns, and requires manual captcha solving per session.
> - **Purpose of this archive:** Kept as a historical reference for HTTP session handling, request signing research, and automated `pytest` testing.

---

Two bots in the same repository:

- **Zefoy bot** (`zefoy_bot/bot.py`) — sends views/followers/likes via Zefoy.com (free, no TikTok login required; works after solving 1 captcha).
- **TikTok bot** (`main.py` + `tiktok_bot/`) — creates accounts and sends follows/likes/views via the TikTok app API. **Currently unable to register accounts or follow** (see known issues below).

## Working Commands

```bash
pip install -r requirements.txt

# Zefoy: list available services (offline)
python zefoy_bot/bot.py --list-services

# Zefoy: send followers to a profile (1 captcha in Chrome, then loops automatically)
python zefoy_bot/bot.py --url https://www.tiktok.com/@trasparente0 --service 1 --method 1 --threads 3 --time 30

# TikTok: local account stats
python main.py stats

# TikTok: test registration (currently blocked by WAF, see below)
python main.py register --batch --count 1

# Zefoy test suite (122 passed)
python -m pytest zefoy_bot/tests/test_bot.py -q
```

Zefoy services: `1=Followers`, `2=Hearts`, `3=Comments`, `4=Views`, `5=Shares`, `6=Favorites`, `7=Live Stream`, `8=Repost`.

## TikTok IDs Reference

| ID | Example | Where to find it | Used for |
|---|---|---|---|
| `username` | `@trasparente0` | Profile URL | Link only (can change) |
| `secUid` | `MS4wLjABAAAA...` | Profile source (`__UNIVERSAL_DATA_FOR_REHYDRATION__`) | Web API / profile info |
| `UID` | `7318518854...` (numeric) | Profile source (`"id":"7..."`) / Share link | App API `follow` (`to_user_id`) |
| `aweme_id` | `7412345678901234567` | Video URL `.../video/<ID>` | Video `like` / `view` |

`parse_tiktok_url` extracts `username` + `video_id` offline. Automatic `resolve_sec_uid` fails from datacenter IPs due to login walls.

## Known Issues

1. **API registration blocked by WAF:** `POST passport/app/region/` returns `200` (0 bytes), `passport/device/register/` returns `404 internal server error`, and `passport/email/register/v2/` returns empty `200` (reported explicitly as WAF/rejected signature).
2. **Legacy signing removed:** Replaced invalid dual-timestamp queries and fake `md5` fallback with a single query and `tiktok-signer` (`tiktok_bot/client.py`).
3. **Invalid local placeholder accounts:** `save()` now rejects `active` accounts without real login credentials (`user_id`, `cookies`, `x_tt_token`).
4. **Login wall on `resolve_sec_uid`:** Detects `Log in | TikTok` immediately and aborts without wasted retries.
5. **Zefoy availability & timers:** Services go offline upstream, each submission has a 60–120s cooldown, and 1 captcha per session is required by Zefoy.
6. **Numeric UID required for `follow`:** Passing `secUid` or `None` raises a clear `TikTokAPIError`.
7. **Test paths fixed:** `122 passed, 1 skipped` in `zefoy_bot/tests/test_bot.py`.

## Project Structure

```
TikTok-ViewBot/
├── zefoy_bot/bot.py        # Zefoy bot entry point
├── zefoy_bot/tests/test_bot.py
├── main.py                 # TikTok bot CLI (register/login/run/stats/devices/config)
├── tiktok_bot/             # client, accounts, bot, utils, device, captcha, email
├── config.json             # Zefoy configuration
├── data/proxies.txt        # Proxy list
└── TODO.md                 # Remaining tasks and improvements
```

## License

MIT
