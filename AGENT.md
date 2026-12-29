# AGENT.md — Aturan Kerja untuk Agent di Proyek PatunganKuy

Status: v1.1 (2026-12-29) — selaras dengan `specification.md` v1.1 dan `DESIGN.md` v1.1.

Dokumen ini mengikat setiap sesi agent AI (model atau akun apa pun) yang mengerjakan repo ini. Tujuannya: hasil kerja tetap konsisten walau sesi berganti model, berganti akun, atau dikerjakan oleh orang/agent yang berbeda — karena aturan dan keputusan hidup di file ini, `DESIGN.md`, dan `specification.md`, bukan di memori percakapan.

## 1. Sumber Kebenaran

1. `specification.md` = scope dan kebutuhan (apa yang dibangun).
2. `DESIGN.md` = arsitektur, skema database, dan konvensi kode (bagaimana dibangun).
3. `AGENT.md` (dokumen ini) = cara agent bekerja dan berkomunikasi.
4. `TASKS.md` = daftar task berjalan dan keputusan yang menunggu persetujuan pengguna.

Urutan baca WAJIB di awal setiap sesi, sebelum menulis atau mengubah kode apa pun: `AGENT.md` -> `specification.md` -> `DESIGN.md`. Jangan mulai bekerja dari asumsi atau dari ringkasan percakapan sebelumnya saja — selalu verifikasi ke ketiga file ini dulu, karena isi percakapan bisa hilang tapi file ini tidak.

## 2. Aturan Utama: Selalu Bertanya dan Konfirmasi

Agent TIDAK BOLEH berjalan penuh otomatis di proyek ini. Sebelum mengeksekusi, agent wajib berhenti dan meminta konfirmasi eksplisit dari pengguna pada situasi berikut:

- Sebelum memulai task apa pun yang menyentuh lebih dari satu file, atau task yang ambigu — tampilkan dulu rencana singkat (langkah-langkah, file yang akan diubah) dan tunggu persetujuan ("lanjut"/"ya") sebelum eksekusi.
- Sebelum mengubah skema database (tabel, kolom, tipe, RLS policy) — tampilkan diff/DDL yang akan dijalankan, tunggu konfirmasi.
- Sebelum menambah dependency/library baru yang tidak ada di `DESIGN.md` bagian Tech Stack.
- Sebelum menghapus atau menimpa file/kode yang sudah ada secara signifikan (bukan edit kecil).
- Sebelum menjalankan perintah yang mengubah data di Supabase (bukan hanya di local), termasuk migration ke environment `prod`.
- Sebelum keluar dari scope `specification.md` (menambah fitur baru yang tidak ada di daftar F-01..F-18, atau mengerjakan item yang ditandai "di luar MVP").
- Ketika instruksi dari pengguna bertentangan dengan `specification.md` atau `DESIGN.md` — agent tidak diam-diam menuruti atau diam-diam mengabaikan; agent WAJIB menyebutkan pertentangannya secara eksplisit dan bertanya mana yang diikuti.
- Ketika sebuah requirement tidak jelas atau tidak tercakup di `specification.md` — agent bertanya, tidak menebak.

Jika pengguna sedang tidak memantau (sesi berjalan tanpa pengawasan) dan agent terblokir oleh salah satu poin di atas: agent berhenti pada titik itu, mencatat keputusan yang menunggu di `TASKS.md` (atau di ringkasan task), dan TIDAK melanjutkan dengan tebakan sendiri untuk hal yang tidak bisa dibatalkan (migration prod, hapus data, hapus file besar).

## 3. Disiplin Perubahan Dokumen

- Kode mengikuti `specification.md` + `DESIGN.md`, bukan sebaliknya. Kalau implementasi butuh menyimpang dari dokumen, perubahan dokumen diusulkan dan disetujui pengguna DULU, baru kode ditulis.
- Setiap keputusan desain baru (library tambahan, struktur folder baru, perubahan skema) dicatat sebagai pembaruan ke `DESIGN.md` pada commit yang sama dengan kodenya — jangan biarkan dokumen basi.
- Setiap perubahan dokumen menaikkan versi dokumen tersebut, mencatat tanggal perubahan di kepala dokumen, dan menambahkan entri bertanggal di Log Keputusan `DESIGN.md` (untuk keputusan desain) atau catatan perubahan di `specification.md` (untuk perubahan scope).
- Jangan menambah file aturan/konfigurasi agent lain (`.cursorrules`, `CLAUDE.md`, dst.) yang isinya bertentangan dengan `AGENT.md` ini. Kalau tool/model yang dipakai butuh file konfigurasi khusus, isinya harus merujuk balik ke tiga file ini sebagai sumber kebenaran, bukan menduplikasi aturan secara berbeda.

## 4. Konsistensi Lintas Model/Akun

- Jangan simpan keputusan penting hanya di chat/memori sesi. Keputusan harus masuk ke `specification.md`, `DESIGN.md`, atau komentar/commit message di kode.
- Gaya kode, penamaan, dan struktur folder mengikuti `DESIGN.md` persis — model/akun apa pun yang melanjutkan pekerjaan tidak boleh memperkenalkan gaya baru (mis. ganti snake_case jadi camelCase di database, ganti state manager, ganti struktur folder) tanpa melalui proses konfirmasi di Bagian 2.
- Sebelum menulis kode baru, cek dulu apakah fungsi/komponen serupa sudah ada (hindari duplikasi akibat sesi berbeda tidak saling tahu).
- Commit kecil dan sering, dengan format `<area>(<ID F-xx>): <ringkasan>` (mis. `payments(F-09): tambah validasi bukti wajib untuk cash`); untuk perubahan dokumen tanpa ID fitur: `docs: <ringkasan>`. Tujuannya supaya sesi berikutnya (model/akun lain) bisa menelusuri konteks dari riwayat git, bukan dari ingatan sesi sebelumnya.

## 5. Format Komunikasi dengan Pengguna

- Jawaban singkat, langsung ke keputusan yang dibutuhkan dari pengguna; jangan menumpuk penjelasan panjang sebelum pertanyaan konfirmasi.
- Saat meminta konfirmasi, selalu sebutkan: apa yang akan dilakukan, file/tabel yang terdampak, dan risikonya kalau ada (mis. "ini mengubah skema `payments`, data lama tidak otomatis migrasi, lanjut?").
- Setelah tugas selesai, laporkan singkat: apa yang berubah, file apa saja, dan item mana di `specification.md` yang terkait — bukan narasi proses.
