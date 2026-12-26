<div align="center">

![Instagram Non-Followers Finder](docs/assets/banner.svg)

# Instagram Non-Followers Finder

**Find who doesn't follow you back, right inside Instagram. No password, no third-party server.**

[![Version](https://img.shields.io/badge/version-2.2.0-5b21b6?style=flat-square)](ig-finder.user.js)
[![Userscript](https://img.shields.io/badge/userscript-Tampermonkey-00485B?style=flat-square)](https://www.tampermonkey.net/)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](LICENSE)
[![Greasy Fork](https://img.shields.io/badge/Greasy%20Fork-install-670000?style=flat-square)](https://greasyfork.org/en/scripts/595781-instagram-non-followers-finder)

![Visitor Counter](https://anime-counter.lulushu.workers.dev/@fishmenfish?theme=flat&color=58A6FF&bg=0D1117&animation=pulse)

[Install](#install) · [Quick start](#quick-start) · [How it works](#how-it-works) · [Safety & privacy](#safety--privacy) · [Troubleshooting](#troubleshooting) · [FAQ](#faq)

</div>

```text
$ ig-finder scan --check-all-following
  following 842 · followers 731 · compared locally by account ID
  non-followers 164 · fans 53 · mutuals 678
  new since last scan: 3
  nothing left your browser.
```

A lightweight Tampermonkey userscript that adds a **Non-followers** panel to Instagram on the web. It reads your following and followers lists through your own logged-in session, compares them locally in your browser, and shows you exactly who isn't following you back, with search, filters, a whitelist, saved results, CSV export, and careful, confirmed unfollow actions.

![Panel example](docs/assets/terminal.svg)

> [!NOTE]
> Your data never leaves your browser. There is no backend, no analytics, and the script never asks for your password. It only talks to `www.instagram.com`, using the session you already have open.

## Features

| | |
| --- | --- |
| `compare` | Following vs. followers, matched by numeric account ID, so username changes don't fool it |
| `tabs` | Non-followers, Fans, and Mutuals from one scan, each with its own count and CSV export |
| `diff` | New non-followers get a New badge; username changes show the old name |
| `search` | Filter and sort by username or name, verified, private, A-Z / Z-A, 50 per page |
| `whitelist` | Protect accounts from results and unfollow, typed in or one click on any row |
| `saved` | Scans stored locally, separately for each Instagram account |
| `export` | CSV with username, name, verified status, profile link, scan time |
| `control` | Pause, resume, stop; closing the panel doesn't kill a running scan |
| `unfollow` | One by one or selected in bulk, always behind a confirmation, never auto-retried |
| `diagnostics` | Stage, transport, HTTP status, content type, and final path when Instagram misbehaves |

## Install

```text
1. install Tampermonkey
2. install this script from Greasy Fork (recommended)
3. open instagram.com, log in, look bottom-right: [ Non-followers ]
```

1. Install [Tampermonkey](https://www.tampermonkey.net/) for your browser.
2. Install the script, either from:
   - **[Greasy Fork](https://greasyfork.org/en/scripts/595781-instagram-non-followers-finder)**, the recommended home for installs and updates, synced automatically from this repository, or
   - **[GitHub raw file](https://raw.githubusercontent.com/fishmenfish/ig-finder/main/ig-finder.user.js)**, always the latest version in this repo.

> [!IMPORTANT]
> **Coming from OpenUserJS? Please move to [Greasy Fork](https://greasyfork.org/en/scripts/595781-instagram-non-followers-finder).** Future updates land there first, and the OpenUserJS listing may lag behind or stop receiving new versions. Reinstalling from Greasy Fork keeps your Tampermonkey update checks pointed at the maintained listing. Your saved scans and settings stay in your browser either way.

3. Open [instagram.com](https://www.instagram.com/) and log in.
4. Look for the **Non-followers** button in the bottom-right corner. The panel header should read **FINDER v2.2.0**.

> [!TIP]
> First run? Set the scan limit to **10** and confirm everything works before scanning your whole following list.

## Quick start

```text
open panel -> set accounts to check -> start scan -> review -> whitelist / export / unfollow
```

1. Open the **Non-followers** panel.
2. Set **Accounts to check**. This is how many of your following accounts get checked, not how many non-followers you expect to find.
3. Click **Start scan** and watch it load your following list, then your followers list.
4. Review the results. Search, filter, or whitelist anyone you want to keep.
5. Optionally select accounts and hit **Unfollow selected**, or export the list to CSV.

## How it works

![How it works](docs/assets/workflow.svg)

```text
following list ──┐
                 ├─> compare locally by account ID ─> non-followers / fans / mutuals
followers list ──┘
```

The script pages through `/api/v1/friendships/{account}/following/` and `/api/v1/friendships/{account}/followers/` (50 accounts per page, following `next_max_id` cursors), then does the comparison in your browser. That's a handful of list requests instead of one check per account: faster, and much gentler on Instagram's rate limits.

- **Requests look like Instagram's own web app.** Reads go through your page session first (`fetch` with credentials, `X-IG-App-ID` and `X-Requested-With` headers), with `GM_xmlhttpRequest` as a fallback if fetch is blocked or returns non-JSON. Both are restricted to `www.instagram.com`.
- **Dead endpoints stay dead.** The old per-account `friendships/show/{id}/` check now answers with an HTML redirect instead of JSON, and `show_many` doesn't include `followed_by`, which is exactly why the scan compares lists locally instead.
- **Empty means verified.** If a list comes back empty, the script checks your profile counts before believing it. Incomplete data, empty continuation pages, repeated cursors, or mismatched identity fail the scan safely instead of inventing results.
- **Unfollow uses the JSON route.** `POST /api/v1/friendships/destroy/{id}/` on your page session, one account at a time, with your chosen delay, and never automatically retried. A lost response might still have gone through.

## Settings

| Setting | Default | What it does |
| --- | --- | --- |
| Accounts to check | `100` | How many following accounts the scan checks |
| Check all following | off | Load the full following list; needed for an accurate Fans list |
| Request delay | `3s` | Pause between list page requests |
| Unfollow delay | `5s` | Pause between unfollow actions |
| Whitelist | empty | Usernames (comma, space, or newline separated) hidden from results and excluded from unfollow |

Settings and saved results are stored locally per Instagram account, so switching accounts doesn't mix anything up.

## Safety & privacy

```text
local only · no credentials · you confirm every unfollow · backs off when told
```

- **Local only.** Scans, settings, and results live in your browser's userscript storage. Nothing is sent anywhere except Instagram itself.
- **No credentials.** The script uses your existing Instagram session. It never sees or stores your password, and diagnostics never log cookies, tokens, or response bodies.
- **You confirm every unfollow.** Nothing is unfollowed automatically, whitelisted accounts are always excluded, and the queue stops the moment Instagram rejects a request.
- **It backs off when told.** Rate limits (HTTP 429), login or challenge responses, and account changes stop the scan immediately. A 25-second timeout releases stuck requests.
- **Delays help, they don't guarantee.** Instagram's internal endpoints are not a public API and can change or restrict automated access at any time. Keep limits and delays sensible, especially on accounts you care about.

## Troubleshooting

Open **Scan details** in the panel first. It shows exactly where things stopped. Then match it up:

| What you see | What it means | What to do |
| --- | --- | --- |
| Panel or button doesn't appear | Script not running on the page | Check Tampermonkey is enabled for instagram.com, then reload |
| "Log in to Instagram, then reload" | No active session detected | Log in, reload the page, scan again |
| HTML page instead of JSON | Instagram served a login, challenge, or app-shell page | Open Instagram, clear any verification prompt, reload, retry |
| HTTP 429 | Rate limit reached | Stop and try again later; raise the request delay |
| HTTP 401 / 403 | Session or access denied | Re-login and check for verification prompts |
| Empty list but profile shows counts | Instagram returned incomplete data | Wait a bit and rescan; the script refuses to guess |
| Scan is slow | Large followers list, paged 50 at a time with delays | Lower the request delay a little, or just let it run; you can close the panel |

Still stuck? [Open an issue](https://github.com/fishmenfish/ig-finder/issues) and paste the **Scan details** text. It contains no cookies or tokens, just the stage, status, and transport.

## FAQ

**Does it work on private accounts?**
Yes. It's your own account and your own lists, read through your own session.

**Why does it load my full followers list even for a small scan limit?**
Because absence from the followers list is the proof someone doesn't follow you back. A partial followers list would produce false positives, and false positives get people unfollowed by mistake.

**Are results live?**
They're a snapshot of when the scan ran. Saved results keep their timestamp and are labeled partial if a scan didn't finish.

**Can I scan someone else's account?**
No. The script only works on the account you're logged in as.

**Why Tampermonkey and not an extension or app?**
One file, readable source, no install permissions beyond the userscript manager you already trust. You can audit every line in [`ig-finder.user.js`](ig-finder.user.js).

## Changelog

```text
v2.2.0  fans + mutuals tabs, scan diff badges, profile pictures, greasy fork updates
v2.1.3  scan reworked: lists compared locally, far fewer requests
v2.1.2  page-session fetch first, richer diagnostics, json unfollow route
v2.1.1  search, filters, whitelist, saved scans, csv export, controlled unfollow
```

- **v2.2.0** — Fans and Mutuals tabs from the same scan, New badges and username-change notes from scan-to-scan comparison, real profile pictures, one-click whitelist per row, select-all-filtered, private/public filters, and update metadata moved to Greasy Fork. Rendering is faster too: debounced search, cached whitelist parsing, and fragment-based list updates.
- **v2.1.3** — Scan reworked: following and followers lists are compared locally after Instagram retired the per-account `friendships/show` JSON response. Far fewer requests, same safeguards.
- **v2.1.2** — Page-session fetch first with Tampermonkey XHR fallback, `X-Requested-With` header, richer non-JSON diagnostics, unfollow moved to the JSON `friendships/destroy` route.
- **v2.1.1** — Search, filters, whitelist, saved scans, CSV export, and controlled unfollow in a redesigned panel.

## Authorship and project continuity

I am the original author of this script on [Greasy Fork](https://greasyfork.org/en/scripts/537246-instagram-non-followers-finder). This repository moved to a new GitHub account because I lost authentication access to the old account and can no longer sign in. The new repository keeps development and updates active. Installs and updates are moving to [Greasy Fork](https://greasyfork.org/en/scripts/595781-instagram-non-followers-finder); the older [OpenUserJS](https://openuserjs.org/scripts/fishmanfish/Instagram_Non-Followers_Finder) listing (published with the `membership` antifeature, because the script requires an Instagram account) may lag behind, so OpenUserJS users should reinstall from Greasy Fork.

## Repository files

| File | Purpose |
| --- | --- |
| [`ig-finder.user.js`](ig-finder.user.js) | The installable userscript, the whole product |
| [`docs/assets/`](docs/assets/) | Banner, panel, and workflow images for this README |
| [`README.md`](README.md) | This guide |
| [`LICENSE`](LICENSE) | MIT License |
| `.gitignore` | Ignores local files |

## References

- [instagrapi user/friendships](https://github.com/subzeroid/instagrapi/blob/master/instagrapi/mixins/user.py) — REST following/followers pagination and profile info patterns
- [Instagram Follower Checker](https://github.com/HenryLok0/Instagram_Follower_Checker) — Instagram web REST endpoint usage
- [Tampermonkey documentation](https://www.tampermonkey.net/documentation.php?locale=en&q=GM_xmlhttpRequest) — `GM_xmlhttpRequest` and sandbox behavior

## Support

If this saved you some manual scrolling, you can [support the creator](https://www.paypal.com/paypalme/muhammadfaiz0817). Bug reports and ideas are welcome in [Issues](https://github.com/fishmenfish/ig-finder/issues), diagnostics text included, please.

## License

[MIT](LICENSE) © fishmenfish
