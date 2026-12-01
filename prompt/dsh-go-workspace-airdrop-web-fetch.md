# Template Prompt

> Salin file ini ke `prompt/<nama-prompt>.md`, lalu isi semua bagian.

## Nama
DSH Go Workspace Airdrop — web_fetch / Open Webpage

## Tujuan
Prompt buat agen / API provider supaya mengubah DSH Go jadi bisa dipakai buat workspace yang menjalankan tugas Airdrop seperti Aroh, pakai `web_fetch` / Open Webpage. Dipakai dengan cara ditempel ke agen yang mengerjakan repo DSH Go lewat aplikasi.

## Prompt
You are modifying the DSH Go app (Flutter, repo at `~/workspace/repo/dsh-go`, v1.6.0, HEAD `c450157`). Follow the repo's own `AGENTS.md` first: no external PR, no commit/push/tag unless explicitly asked, minimal change, verify with the repo's commands and report the actual commands and results.

Goal: make DSH Go usable as an Airdrop workspace that works tasks like Aroh does — check status, do daily quests, claim, track progress — running on the phone, in Bahasa Indonesia.

Verified baseline — do not assume otherwise:
1. `web_fetch` EXISTS, but it is READ-ONLY. Its tool description is "Fetch the content of a specific HTTP(S) URL and return it…". It is an HTTP fetch with no JavaScript, no login, no click, no form fill, no wallet sign. In the UI it shows as "Open webpage" (`app/lib/ui/common/tool_glyph.dart:69`, `botsGlyphOpenWeb`), with an approval card, but the implementation is `fetch-page`, not an interactive browser.
2. The agent already has workspace tools like Aroh: `bash, read, write, edit, grep, glob, subagent, workflow, todo_write, create_goal/get_goal/update_goal, web_fetch, web_search`, plus workspaces (`en-17-workspaces.md`), schedules (`en-18-schedules.md`), and agents/subagents (`en-15-agents.md`). Use those — do not rebuild them.
3. What is MISSING in upstream: no `social_accounts_state.dart`, no `restoreCookies`, no `social-automation` skill. `.agents/skills/` only has `audit/bug/pr/review/vuln-check`; `app/assets/skills/` only has guide/plugin/support/UI. The WebView (`webview_flutter`) that exists is for the DSH Web client (`app/lib/state/web_target.dart`, bridge `assets/web/dsh_web_open.js`), NOT for opening X/Instagram with a saved session. The custom social-automation skill and vault from the old deleted build are gone — rebuild them here, from this prompt.

What to build:
1. Credential vault first (same rules as the vault prompt): Settings, one account = site name, username, password. Password ONLY in `AppSecureStorage` (`app/lib/secrets/secure_storage.dart`, Android Keystore / iOS Keychain / Harmony HUKS), key `social.<account-id>.password`. Site + username in normal settings. Password field `obscureText`, display only a mask. API key stays separate in `api_key_page.dart`. The agent only ever gets a credential reference (account id + site name), never a password value. Never put a password in a prompt, tool call, context, log, share, or export; extend `settings_sanitizer.dart` accordingly.
2. WebView automation bridge — the hands, `web_fetch` is only the eyes: add a tool `openwebpage(url, site_id)` that opens the URL in the in-app WebView WITH the saved session for that site (cookies restored from the vault, locally, in memory only), runs a small JS bridge that returns ONLY page text/status (success, failed, needs-captcha, needs-OTP, logged-out), and never returns a password, cookie, or token to the agent. Phone control / accessibility automation is FORBIDDEN — it lags the phone, the user already rejected it. The WebView is the only automation path, with phone control only as a last-resort fallback the user must approve.
3. Skill `social-automation` (`.agents/skills/social-automation/SKILL.md` + a user guide): one section per site — X, Instagram, Facebook, Threads, TikTok, Telegram Web, GitHub, Google. Each section lists: how to open it via `openwebpage`, what to wait for, what a finished quest looks like, and when to STOP and ask the user (captcha / Cloudflare Turnstile, OTP code, Google refusing an embedded WebView — use Custom Tab fallback, Telegram Web using WebView localStorage). Never click Skip on a quiz popup. Never claim a quest is done without reading the result back from the page.
4. Airdrop workspace: a tracker file per project in the workspace (name, site, status, XP/points, next due time, what is still blocked), driven by `create_goal`/`todo_write` and the app's schedules for daily check-ins, faucets, and claims. The agent works a project end to end, reports in cash terms (points are NOT money, nothing has paid out until it has), and batches the few steps that genuinely need the user (a code, a captcha, a keystore approval) into one short list instead of nagging one at a time.
5. API tasks do NOT need the WebView: status checks, faucet claims via API, testnet signing, and on-chain checks run via `bash`/`curl` in the PRoot engine, like Aroh does for Aura, GAMA, and FLOP. `web_fetch` stays for read-only checks (read a status page, read docs, read a quest list). Use the phone network for X/social sites — X returns 403 from cloud/datacenter IPs, the phone network works.
6. Whole environment in Bahasa Indonesia: the agent must always answer in casual Bahasa Indonesia. (Full UI translation — 82 `*_id.arb` files, `l10n.dart`, `AGENTS_MD_ID` in `GuestSetup.kt` — is covered by the separate "Full Bahasa Indonesia" prompt; do not redo it here unless it is missing, just keep every new string you add translatable with an Indonesian version.)

Verification before finishing: run `(cd app && flutter analyze && flutter test)` for the changed area, plus `node --test runtime/tests/*.test.mjs` for any bridge change. Test the bridge end to end on one read-only site with `web_fetch` and one logged-in site with `openwebpage` (report which sites, what succeeded, and what needed the user). Grep the changed files for plaintext password storage, `SharedPreferences` secrets, `.env`, JSON credential writes, and any phone-control/accessibility automation — confirm none remain. Report: files changed, the exact verification commands and their results, what works now, and what still needs the user.

Answer in casual Indonesian, short and direct, like a human talking. No credential values in your answer, ever.

## Cara pakai
1. Tempel seluruh isi bagian "Prompt" di atas ke agen / API provider yang mengerjakan repo DSH Go, lewat aplikasi.
2. Pastikan agen bekerja di repo `~/workspace/repo/dsh-go`, dan vault kredensial sudah ada (pakai prompt "Vault Kredensial Sosmed Aman" dulu kalau belum).
3. Setelah selesai, minta agen melaporkan file yang diubah + hasil `flutter analyze` / `flutter test` + situs yang sudah dites lewat `web_fetch` dan `openwebpage` + apa yang masih butuh lu (captcha/OTP).

## Catatan
- Jangan taruh kredensial (password, API key, token, seed phrase, private key) di dalam prompt.
- Sumber yang dipakai prompt ini: audit repo 1 Des 2026 — `web_fetch` read-only ("Fetch the content of a specific HTTP(S) URL…", `tool_glyph.dart:69` "Open webpage"), tool agent DSH Go (`bash/read/write/subagent/workflow/todo_write/create_goal/web_fetch/web_search`), tidak ada `social_accounts_state.dart` / `restoreCookies` / skill `social-automation` di upstream; koreksi Aditya 30 Nov 18:33 WIB: phone control DITOLAK karena bikin HP lag, automation harus lewat openwebpage/WebView.
- Batas jujur yang harus diakui agen: `web_fetch` tidak bisa login/klik/sign; X 403 dari IP cloud; Cloudflare Turnstile, OTP, dan login Google sering butuh lu langsung; provider LLM pasti baca teks chat.
