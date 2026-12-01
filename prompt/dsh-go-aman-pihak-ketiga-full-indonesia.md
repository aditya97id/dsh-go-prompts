# Template Prompt

> Salin file ini ke `prompt/<nama-prompt>.md`, lalu isi semua bagian.

## Nama
DSH Go Aman Pihak Ketiga + Full Bahasa Indonesia

## Tujuan
Prompt buat agen / API provider supaya mengubah DSH Go jadi aman dari pihak ketiga (tidak ada yang bisa membaca isi kredensial/chat) dan seluruh lingkungannya berbahasa Indonesia. Dipakai dengan cara ditempel ke agen yang mengerjakan repo DSH Go lewat aplikasi.

## Prompt
You are modifying the DSH Go app (Flutter, repo at `~/workspace/repo/dsh-go`, v1.6.0, HEAD `c450157`). Follow the repo's own `AGENTS.md` first: no external PR, no commit/push/tag unless explicitly asked, minimal change, verify with the repo's commands and report the actual commands and results. Do NOT invent a new storage system or a new third-party service.

Goal 1 — safe from third parties, nobody can read the contents:
1. Audit first, change second: check `app/pubspec.yaml`, `THIRD_PARTY_NOTICES.md`, and all hardcoded hosts. Verified baseline: NO Firebase, Sentry, analytics, or ads SDK in `pubspec.yaml`, and no telemetry upload found — keep it that way. Do NOT add any analytics, crash-reporting, ads, or tracking SDK, and do NOT add any new network host without explicit approval. The only allowed hosts are the ones the user already chose: the LLM provider endpoint (default `api.deepseek.com`), plus the existing optional providers and GitHub/update hosts.
2. Social credentials vault in Settings, one account = three fields only: site name, username, password. Password field uses `obscureText`, `obscuringCharacter: '•'`, `enableSuggestions: false`, `enableIMEPersonalizedLearning: false`. Display only a mask, never the full password. API key stays SEPARATE, using the existing `api_key_page.dart` flow — never mix API keys into social logins.
3. Storage: site name and username may live in normal settings. The password MUST live ONLY in `AppSecureStorage` (`app/lib/secrets/secure_storage.dart`, `flutter_secure_storage` -> Android Keystore, iOS Keychain `unlocked_this_device`, Harmony HUKS via `SiwcStoreBridge.kt`). Use a namespaced key per account, e.g. `social.<account-id>.password`, like `SecureSecretStore` does with `remote.*` in `app/lib/remote/secret_store.dart`. NEVER store a password in SharedPreferences, plain JSON, `.env`, a file, git, backup, sync, or export.
4. Agent / provider boundary — the core requirement: the agent and the API provider must NEVER receive a password value. The agent only ever gets a credential reference: account id and site name. Never put a password in a prompt, tool call, context, log, diagnostic bundle, share, or export. Extend `app/lib/share_code/settings_sanitizer.dart` so the new vault namespace/fields are denied/dropped like `credential`/`auth`/`login`, keeping only the credential-ref. Use the existing redaction in `app/lib/diagnostics/redact.dart` and `app/lib/ui/chat/secret_mask.dart`.
5. Login flow: only local native/login code may read the password from `AppSecureStorage`, hold it in memory only for the login, fill it into the WebView, then clear it immediately. It must return only success/failure and a session state to the agent — never return the password to Dart/agent code, a tool result, or a chat message. The WebView is only for opening an already-logged-in session (`restoreCookies`), never a place to type a password.
6. Do NOT store social passwords in plain JSON, `.env`, or any server-side file — passwords live only in `AppSecureStorage` on the phone. If a server task needs a login, it gets only a short-lived session/token from the phone, never the password.
7. Be honest about the limits in your final report, do not claim the impossible: the LLM provider ALWAYS sees the chat text and the API key (that is how its API works), and a social site ALWAYS sees its own password when logging in. What this task guarantees is: no other third party (analytics, ads, telemetry, another provider, another agent) gets the passwords or the chat, and the passwords never leave the phone except to their own site during login.

Goal 2 — the whole environment in Bahasa Indonesia:
1. Verified baseline: upstream has NO Indonesian at all — 0 files `*_id.arb`, only 82 `_en.arb` + 82 `_zh.arb`; `app/lib/l10n/l10n.dart` has `supported = [zhCN, en]`, default `zhCN`; `GuestSetup.kt` has only `AGENTS_MD` (Chinese) + `AGENTS_MD_EN`, `nativeLocale` default `"zh-CN"`; guides in `app/assets/skills/dsh-go-guide/` are only `en-*.md` + `zh-*.md`.
2. Create one `*_id.arb` file for every `*_en.arb` file in `app/lib/l10n/parts/` (82 files), translating every key, keeping the same keys and placeholders. Do NOT drop keys and do NOT leave English text in the Indonesian files unless it is a proper name, brand, or code.
3. Register Indonesian in `app/lib/l10n/l10n.dart`: add `id = Locale('id')`, add it to `supported`, make `resolve()` return `id` when the system language is Indonesian, and make `use()` accept it. Run `python3 app/tool/l10n_merge.py --check` and fix it until it passes.
4. Add an Indonesian agent prompt in `GuestSetup.kt`: `AGENTS_MD_ID`, written in Bahasa Indonesia, same rules as the English one, and use it when `nativeLocale` is Indonesian. The agent must always answer in casual Bahasa Indonesia.
5. Translate the user guide in `app/assets/skills/dsh-go-guide/` into `id-*.md` files matching the English ones, and run `python3 app/tool/guide_sync.py --check` until it passes.
6. Do NOT claim 100% Indonesian until you have counted it: report translated strings / total strings (e.g. `X / 9.091`), the number of `_id.arb` files, and any strings still in English, by name.

Verification before finishing: run `(cd app && flutter analyze && flutter test)` for the changed area, `python3 app/tool/l10n_merge.py --check`, `python3 app/tool/guide_sync.py --check`, and grep the changed files for plaintext password storage, `SharedPreferences` secrets, `.env`, JSON credential writes, and any new third-party SDK/host — confirm none remain. Report: files changed, the exact verification commands and their results, the Indonesian coverage count, and explicitly what the agent/provider/third parties can and cannot access now.

Answer in casual Indonesian, short and direct, like a human talking. No credential values in your answer, ever.

## Cara pakai
1. Tempel seluruh isi bagian "Prompt" di atas ke agen / API provider yang mengerjakan repo DSH Go, lewat aplikasi.
2. Pastikan agen bekerja di repo `~/workspace/repo/dsh-go`.
3. Setelah selesai, minta agen melaporkan file yang diubah + hasil `flutter analyze` / `flutter test` / `l10n_merge.py --check` / `guide_sync.py --check` + hitungan string Indonesia + bukti tidak ada password yang tersimpan polos atau bocor ke log/share/pihak ketiga.

## Catatan
- Jangan taruh kredensial (password, API key, token, seed phrase, private key) di dalam prompt.
- Sumber pola yang dipakai prompt ini: audit repo 1 Des 2026 — `AppSecureStorage` DSH Go, `api_key_page.dart` (mask `sk-…a3f9`), `settings_sanitizer.dart`, `remote/secret_store.dart`; bahasa: upstream 0 `_id.arb`, `l10n.dart` cuma `[zhCN, en]`, `GuestSetup.kt` cuma Cina+Inggris. Kerjaan `_id.arb` custom lama (82 file, 60,1%) sudah terhapus permanen 1 Des 2026 dan tidak ada di clone upstream — prompt ini minta dibuat ulang dari nol.
- Batas jujur yang harus diakui agen: provider LLM pasti baca teks chat, situs sosmed pasti baca passwordnya sendiri, dan kalau agen jalan di proses/app yang sama dan kodenya memanggil `read()`, secara teknis dia bisa baca — jadi jaminannya dari arsitektur (jangan kasih jalur `read()` ke agen, cuma kode login native yang pegang nilainya), bukan dari klaim "tidak bisa".
