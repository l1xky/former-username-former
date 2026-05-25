# Former Username Remover

A small Python CLI that refreshes your Instagram **former usernames** list by uploading new profile pictures in sequence. Each change can surface older usernames tied to past profile photos.

Built for personal account recovery — not affiliated with Instagram / Meta.

**Author:** [Developyer](https://github.com/l1xky) · Telegram [@Developyer](https://t.me/Developyer)

---

## What it does

Instagram keeps a history of former usernames linked to previous profile images. This tool:

1. Signs you in (password or browser `sessionid` cookie)
2. Uploads **100** random images as your profile picture (with delays)
3. Lets you check **Settings → Account → Former usernames** when finished

```
Login → loop: download image → upload as PFP → wait 2–4s → repeat
```

---

## Requirements

- Python **3.10+**
- Internet connection
- Your own Instagram account (you must own the session you use)

### Dependencies

Install everything (desktop):

```bash
pip install -r requirements.txt
```

**Termux / Android** — lighter set, no `curl_cffi` build required:

```bash
pip install tls-client requests
```

The script picks the best available HTTP stack automatically:

| Priority | Library | Why |
|----------|---------|-----|
| 1 | [curl_cffi](https://github.com/lexiforest/curl_cffi) | Chrome / Android TLS fingerprint |
| 2 | [tls_client](https://github.com/FlorianREGAZ/Python-Tls-Client) | OkHttp-style TLS (good on mobile) |
| 3 | requests | Fallback only |

---

## Quick start

```bash
git clone https://github.com/l1xky/former-username-remover.git
cd former-username-remover
python main.py
```

### Login options

| Option | When to use |
|--------|-------------|
| **1** Username + password | Desktop, familiar login |
| **2** Session ID | **Recommended on phone**, after checkpoint, or when password login fails |

**Getting `sessionid`:** log into [instagram.com](https://www.instagram.com) in Chrome → F12 → Application → Cookies → `instagram.com` → copy `sessionid`.

You can paste the value only, or a full cookie string (`sessionid=...; ds_user_id=...`).

---

## Termux notes

```bash
pkg install python openssl
pip install tls-client requests
python main.py
```

- Prefer **option 2** (sessionid) on mobile networks.
- If `tls_client` fails with a missing `.so`, copy `tls-client-arm64.so` from the [tls_client dependencies folder](https://github.com/FlorianREGAZ/Python-Tls-Client/tree/master/tls_client/dependencies) into your package’s `tls_client/dependencies/` directory.

Force a backend:

```bash
export DEV_HTTP=tls      # tls_client (OkHttp on Android)
export DEV_HTTP=curl     # curl_cffi
export DEV_HTTP=requests # not recommended
```

---

## Troubleshooting

| Issue | What to try |
|-------|-------------|
| `checkpoint_required` | Approve “This was me” in the Instagram app, then use **option 2** |
| `session expired` | Copy a fresh `sessionid` from the browser |
| Upload failures / PFP not changing | Tool now checks Instagram `status: ok` (not just HTTP 200). Use fresh `sessionid`, run `DEV_DEBUG=1 python main.py` to see API errors |
| Upload failures | Slow down; wait 15–30 min if rate-limited |
| `unknown` username | Session still works; check former usernames in the app |

---

## Security

- **Never share** your `sessionid` — it is full account access.
- Password input is hidden in the terminal (`getpass`).
- Use only on accounts you own.
- This is **not** strong DRM; do not treat it as unbreakable protection.

---

## Project structure

Single-file distribution — everything lives in `main.py`:

```
former-username-remover/
├── main.py              # CLI + HTTP + Instagram logic
├── requirements.txt     # Desktop
├── requirements-mobile.txt
└── README.md
```

---

## License

MIT © [Developyer](https://t.me/Developyer)

---

## Disclaimer

Use at your own risk. Automating Instagram may violate their Terms of Service. The author is not responsible for account restrictions or data loss.
