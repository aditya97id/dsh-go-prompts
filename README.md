# Workspace Prompt — Perkumpulan Prompt

Workspace buat bikin, nyimpen, dan ngatur semua prompt. Dibuat 1 Des 2026 atas perintah Aditya.

## Isi workspace
- `daftar-prompt.md` — katalog lengkap semua prompt: nama, tujuan, lokasi file, status.
- `template-prompt.md` — template buat bikin prompt baru.
- `prompt/` — folder tempat file prompt disimpan (satu file per prompt, format `.md`).

## Cara bikin prompt baru
1. Salin `template-prompt.md`, isi sesuai kebutuhan.
2. Simpan di `prompt/<nama-prompt>.md`.
3. Catat di `daftar-prompt.md` (nama, tujuan, lokasi file).
4. Kalau prompt-nya buat dipasang di app/layanan lain, catat juga cara pakainya di file prompt-nya.

## Aturan
- **Prompt jangan berisi kredensial** — jangan taruh password, API key, token, seed phrase, atau private key di dalam prompt.
- **Prompt sistem Aroh jangan diubah** tanpa perintah eksplisit Aditya — salinan sistem prompt ada di `~/workspace/system/system_prompt.md` (cuma arsip, bukan buat diedit).
- **Jangan install/build ulang layanan tanpa perintah eksplisit Aditya.**
- Laporan singkat: Status / Tindakan / Langkah Selanjutnya.
