# Daftar Prompt — Katalog Lengkap

Terakhir diperbarui: 1 Des 2026. File prompt disimpan di `prompt/`; file ini cuma katalog.

## Prompt yang ada

| Prompt | Tujuan | Lokasi file | Status |
|---|---|---|---|
| Vault Kredensial Sosmed Aman — DSH Go | Tambah vault situs+username+password di Settings DSH Go yang tidak bisa dibaca agen/provider | `prompt/vault-kredensial-sosmed-aman.md` | Baru dibuat 1 Des 2026, belum dipakai |
| DSH Go Aman Pihak Ketiga + Full Bahasa Indonesia | DSH Go aman dari pihak ketiga (vault kredensial, tanpa SDK tracking) + seluruh lingkungan Bahasa Indonesia | `prompt/dsh-go-aman-pihak-ketiga-full-indonesia.md` | Baru dibuat 1 Des 2026, belum dipakai |
| DSH Go Workspace Airdrop — web_fetch / Open Webpage | DSH Go bisa jalankan tugas Airdrop seperti Aroh: vault + WebView automation via openwebpage, skill social-automation, tracker + jadwal | `prompt/dsh-go-workspace-airdrop-web-fetch.md` | Baru dibuat 1 Des 2026, belum dipakai |
| DSH Go Commit + Revisi + Kerjakan Semua Tugas | Agen DSH Go merevisi proyek, commit sendiri di branch, dan kerjakan semua tugas sampai selesai seperti Aroh | `prompt/dsh-go-commit-revisi-kerjakan-semua-tugas.md` | Baru dibuat 1 Des 2026, belum dipakai |
| DSH Go Full Prompt — Aman, Lengkap, Bahasa Indonesia | FULL PROMPT gabungan setelah audit kredensial 1 Des 2026: perbaiki audit DSH Go + vault sosmed + aman pihak ketiga + full Indonesia + workspace Airdrop + revisi & tambah fitur sampai lengkap + commit sendiri | `prompt/dsh-go-full-prompt-audit.md` | Baru dibuat 1 Des 2026, direvisi 08:37 WIB, belum dipakai — ganti 4 prompt sebelumnya kalau mau satu prompt aja |
| DSH Go Full Prompt v2 — Lingkungan Lengkap, Kredensial Aman, Workspace Terisolasi | FULL PROMPT v2 setelah cek isolasi workspace 1 Des 2026 09:00 WIB + cek runtime error 09:07 WIB: semua isi v1 + BANGUN isolasi antar workspace (satu home per workspace / jail tool, AGENTS.md per workspace, kredensial + memory + skill + session per workspace, tes isolasi wajib lulus) + perbaikan runtime sering error & penyesuaian API provider otomatis (healthcheck, failover provider/model, backoff) | `prompt/dsh-go-full-prompt-v2-isolasi.md` | Baru dibuat 1 Des 2026, ditambah bagian runtime error 09:08 WIB, belum dipakai — pakai ini, bukan v1, kalau mau workspace terisolasi |
| DSH Go Full Prompt v2 — Ringkas (muat di aplikasi) | Versi ringkas v2 (isi prompt ~10.051 byte, dari 27.675 byte) — isi SAMA: isolasi, runtime error, failover provider, vault, full Indonesia, Airdrop, commit | `prompt/dsh-go-full-prompt-v2-ringkas.md` | Baru dibuat 1 Des 2026 09:14 WIB, belum dipakai — pakai ini kalau v2 penuh kepanjangan buat kolom prompt di aplikasi |
| DSH Go Full Prompt — Pendek (muat di aplikasi) | Versi PENDEK v2 (isi prompt ~8.250 karakter) — isi SAMA, dipadatkan lagi setelah v2 penuh terpotong di aplikasi di tengah kalimat ("Register `id = Locale('i") | `prompt/dsh-go-full-prompt-pendek.md` | Baru dibuat 1 Des 2026 09:16 WIB, belum dipakai — INI yang dipakai, paling pendek |

## Arsip (bukan buat diedit)
- **System prompt Muse (salinan):** `~/workspace/system/system_prompt.md` — salinan system prompt chat utama, disimpan runtime saat startup. Kalau Aditya minta system prompt, kirim file ini sebagai lampiran. Jangan diubah.

## Cara nambah prompt
1. Bikin file baru di `prompt/<nama-prompt>.md` pakai `template-prompt.md`.
2. Tambah satu baris di tabel di atas: nama, tujuan, lokasi file, status.
3. Kalau prompt-nya sudah dipakai di suatu tempat, catat di kolom Status (mis. "dipakai di DSH Go", "dipakai di X", dll).
