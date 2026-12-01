# Template Prompt

> Salin file ini ke `prompt/<nama-prompt>.md`, lalu isi semua bagian.

## Nama
Vault Kredensial Sosmed Aman — DSH Go

## Tujuan
Prompt buat agen / API provider supaya mengubah DSH Go: tambah vault kredensial sosmed di Settings (nama situs, username, password) yang isinya TIDAK BISA dibaca agen atau API provider. Dipakai dengan cara ditempel ke agen yang mengerjakan repo DSH Go.

## Prompt
You are modifying the DSH Go app (Flutter, repo at `~/workspace/repo/dsh-go`, v1.6.0, HEAD `c450157`). Follow the repo's own `AGENTS.md` first: no external PR, no commit/push/tag unless explicitly asked, minimal change, verify with the repo's commands and report the actual commands and results.

Task: add a social-credential vault in Settings, reusing the app's existing secure-storage pattern. Do NOT invent a new storage system.

Requirements:
1. Settings UI, one account = three fields only: site name, username, password. Password field uses `obscureText`, `obscuringCharacter: '•'`, `enableSuggestions: false`, `enableIMEPersonalizedLearning: false`. Display only a mask, never the full password. API key stays SEPARATE, using the existing `api_key_page.dart` flow — never mix API keys into social logins.
2. Storage: site name and username may live in normal settings. The password MUST live ONLY in `AppSecureStorage` (`app/lib/secrets/secure_storage.dart`, `flutter_secure_storage` -> Android Keystore, iOS Keychain `unlocked_this_device`, Harmony HUKS via `SiwcStoreBridge.kt`). Use a namespaced key per account, e.g. `social.<account-id>.password`, like `SecureSecretStore` does with `remote.*` in `app/lib/remote/secret_store.dart`. NEVER store a password in SharedPreferences, plain JSON, `.env`, a file, git, backup, sync, or export.
3. Agent / provider boundary — this is the core requirement: the agent and the API provider must NEVER receive a password value. The agent only ever gets a credential reference: account id and site name. Never put a password in a prompt, tool call, context, log, diagnostic bundle, share, or export. Extend `app/lib/share_code/settings_sanitizer.dart` so the new vault namespace/fields are denied/dropped like `credential`/`auth`/`login`, keeping only the credential-ref. Use the existing redaction in `app/lib/diagnostics/redact.dart` and `app/lib/ui/chat/secret_mask.dart`.
4. Login flow: only local native/login code may read the password from `AppSecureStorage`, hold it in memory only for the login, fill it into the WebView, then clear it immediately. It must return only success/failure and a session state to the agent — never return the password to Dart/agent code, a tool result, or a chat message. The WebView is only for opening an already-logged-in session (`restoreCookies`), never a place to type a password.
5. Do NOT store social passwords in plain JSON, `.env`, or any server-side file — passwords live only in `AppSecureStorage` on the phone. If a server task needs a login, it gets only a short-lived session/token from the phone, never the password.
6. Verification before finishing: run `(cd app && flutter analyze && flutter test)` for the changed area, grep the changed files for plaintext password storage, `SharedPreferences`, `.env`, and JSON credential writes, and confirm none remain. Report: files changed, the exact verification commands and their results, and explicitly what the agent/provider can and cannot access now.

Answer in casual Indonesian, short and direct, like a human talking. No credential values in your answer, ever.

## Cara pakai
1. Tempel seluruh isi bagian "Prompt" di atas ke agen / API provider yang mengerjakan repo DSH Go.
2. Pastikan agen bekerja di repo `~/workspace/repo/dsh-go`.
3. Setelah selesai, minta agen melaporkan file yang diubah + hasil `flutter analyze` / `flutter test` + bukti tidak ada password yang tersimpan polos atau bocor ke log/share.

## Catatan
- Jangan taruh kredensial (password, API key, token, seed phrase, private key) di dalam prompt.
- Sumber pola yang dipakai prompt ini: audit repo 1 Des 2026 — `AppSecureStorage` DSH Go, `api_key_page.dart` (mask `sk-…a3f9`), `settings_sanitizer.dart`, `remote/secret_store.dart`.
- Batas jujur yang harus diakui agen: kalau agen jalan di proses/app yang sama dan kodenya memanggil `read()`, secara teknis dia bisa baca — jadi jaminannya dari arsitektur (jangan kasih jalur `read()` ke agen, cuma kode login native yang pegang nilainya), bukan dari klaim "tidak bisa".
