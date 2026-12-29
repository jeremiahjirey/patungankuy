# Spesifikasi PatunganKuy

Status: v1.1 (2026-12-29) — sumber kebenaran tunggal untuk scope aplikasi. Setiap perubahan scope HARUS diajukan sebagai perubahan ke file ini dulu, bukan langsung ke kode.

Perubahan v1.1: hasil review dokumen 2026-12-29 (keputusan produk 1–7). Ringkasannya: navigasi Expo Router, nominal tetap per anggota dibayar pas sekali, notifikasi in-app saja untuk MVP, admin adalah penghuni yang ikut iuran, daftar tagihan per periode dikunci saat periode dibuka, periode dibuka manual oleh admin, dan kategori iuran custom dengan wifi/air/kost sebagai bawaan.

## 1. Latar Belakang

Anak kost memiliki iuran wifi (siklus bulanan) dan air (siklus mingguan) yang dikelola manual (grup chat/catatan), tanpa bukti yang konsisten. Akibatnya: ketimpangan iuran — anak kost yang jujur menanggung over payment untuk menutupi kekurangan dari anak kost lain yang telat/tidak transparan.

## 2. Tujuan

Menjadi pusat platform mobile untuk memonitor iuran kost (wifi, air, kost, dan kategori lain yang dibuat admin) secara transparan: setiap anggota melihat status lunas/belum semua anggota yang ditagih pada suatu periode, setiap setoran tercatat dengan bukti, dan pembayaran hanya dianggap lunas setelah diverifikasi admin.

## 3. Lingkup (MVP)

Termasuk:
- Grup kost, keanggotaan, dan role (admin / anggota). Admin adalah penghuni kost yang juga ikut iuran.
- Kategori iuran custom dengan nominal per anggota dan siklus mingguan/bulanan. Kategori bawaan saat grup dibuat: Wifi (bulanan), Air (mingguan), Kost (bulanan).
- Periode tagihan per kategori (mis. "Wifi - Des 2026", "Air - Minggu 52") yang dibuka manual oleh admin.
- Daftar anggota yang ditagih pada suatu periode, dikunci saat periode dibuka.
- Nominal tetap per anggota, dibayar pas sekali submit (tidak ada bayar sebagian).
- Submit pembayaran: transfer ke rekening/e-wallet yang disetujui admin, atau cash dengan bukti foto wajib.
- Verifikasi pembayaran oleh admin (setujui/tolak), termasuk pembayaran admin sendiri yang tercatat transparan.
- Dashboard status iuran per anggota per periode, termasuk riwayat periode tertutup.
- Notifikasi dalam aplikasi (in-app): pengingat jatuh tempo dan hasil verifikasi.

Tidak termasuk (di luar MVP, jangan dikerjakan tanpa persetujuan eksplisit):
- Pembayaran otomatis via payment gateway (midtrans/xendit, dsb).
- Multi-kost dalam satu akun (1 akun = anggota dari 1 grup kost aktif).
- Bayar sebagian / cicilan iuran.
- Push notification ke perangkat.
- Periode tagihan otomatis berulang (periode dibuka manual oleh admin).
- Keluar grup, admin mengeluarkan anggota, dan transfer peran admin.
- Laporan keuangan lanjutan / ekspor akuntansi.
- Chat/komunikasi dalam aplikasi.

## 4. Aktor

| Aktor | Deskripsi |
| --- | --- |
| Admin kost | Penghuni kost yang membuat grup, mengatur kategori/periode iuran, mengatur rekening tujuan, memverifikasi pembayaran, dan ikut membayar iuran seperti anggota lain |
| Anggota kost | Melihat tagihan, submit pembayaran, melihat status iuran seluruh anggota yang ditagih dalam grupnya |

## 5. Kebutuhan Fungsional

| ID | Kebutuhan |
| --- | --- |
| F-01 | Pengguna dapat mendaftar/login menggunakan Supabase Auth (email + password, minimal) |
| F-02 | Admin dapat membuat grup kost dan membagikan kode/link undangan; pembuat grup otomatis menjadi admin dan grup langsung memiliki kategori bawaan Wifi (bulanan), Air (mingguan), Kost (bulanan) |
| F-03 | Anggota dapat bergabung ke grup kost melalui kode/link undangan; anggota baru tidak otomatis ditagih pada periode yang sudah berjalan |
| F-04 | Admin dapat menambah/mengubah kategori iuran (nama bebas, nominal per anggota, siklus mingguan/bulanan) dan menonaktifkan kategori; kategori yang sudah memiliki periode tidak dapat dihapus |
| F-05 | Admin dapat membuka periode tagihan baru secara manual untuk suatu kategori iuran, dengan label, tanggal jatuh tempo, dan nominal per anggota (terisi dari kategori, dapat diubah untuk periode itu saja); daftar anggota yang ditagih dikunci pada saat periode dibuka |
| F-06 | Admin dapat menambah/mengubah/menonaktifkan rekening/e-wallet tujuan transfer yang disetujui; rekening yang sudah dipakai pembayaran tidak dapat dihapus |
| F-07 | Anggota dapat melihat daftar tagihan yang sedang berjalan beserta status (belum bayar/pending/lunas/ditolak/terlambat) |
| F-08 | Anggota dapat submit pembayaran dengan memilih metode transfer atau cash; nominal terkunci sama dengan tagihan periode, anggota tidak mengisi nominal sendiri |
| F-09 | Jika metode cash, aplikasi WAJIB meminta unggah bukti foto sebelum submit dapat dikirim; pembayaran oleh admin wajib bukti foto untuk semua metode, termasuk transfer |
| F-10 | Jika metode transfer, aplikasi menampilkan daftar rekening tujuan yang disetujui dan mengizinkan unggah bukti (opsional untuk anggota, wajib untuk admin) |
| F-11 | Admin dapat melihat daftar pembayaran berstatus `pending` dan menyetujui atau menolak dengan catatan, termasuk pembayaran admin sendiri |
| F-12 | Status pembayaran hanya berubah menjadi `verified` melalui aksi admin, tidak ada status lunas otomatis dari klaim anggota; verifikasi pembayaran admin oleh dirinya sendiri tercatat apa adanya (`verified_by` = admin tersebut) |
| F-13 | Anggota dapat melihat dashboard status lunas/belum seluruh anggota yang ditagih untuk setiap periode berjalan, berdasarkan daftar tagihan periode tersebut |
| F-14 | Sistem membuat notifikasi dalam aplikasi sebagai pengingat H-3 sebelum jatuh tempo periode, hanya untuk anggota yang ditagih dan belum membayar (anggota berstatus `pending` tidak diingatkan membayar lagi) |
| F-15 | Sistem membuat notifikasi dalam aplikasi ke anggota saat pembayarannya diverifikasi atau ditolak |
| F-16 | Anggota dapat melihat riwayat periode yang sudah ditutup beserta status akhir setiap anggota yang ditagih dan riwayat pembayarannya |
| F-17 | Admin dapat menambahkan anggota yang baru bergabung ke daftar tagihan periode yang sedang berjalan, secara manual |
| F-18 | Admin dapat menutup periode tagihan secara manual; periode tidak dapat ditutup selama masih ada pembayaran `pending` |

## 6. Kebutuhan Non-Fungsional

- Data antar grup kost terisolasi penuh (tidak boleh ada kebocoran data lintas grup) melalui Row Level Security di Supabase.
- Bukti foto pembayaran hanya dapat dilihat oleh pemilik pembayaran dan admin grup.
- Aplikasi harus tetap bisa menampilkan data terakhir saat koneksi lambat (basic caching/loading state), tidak wajib offline-first penuh di MVP.
- Waktu build APK debug melalui EAS Build harus dapat direproduksi oleh anggota tim lain tanpa konfigurasi manual tambahan.

## 7. Aturan Bisnis Kunci

1. Satu akun aktif hanya tergabung dalam satu grup kost pada satu waktu.
2. Nominal iuran adalah nominal tetap per anggota. Pembayaran dibayar pas sekali submit; tidak ada bayar sebagian, cicilan, atau kelebihan bayar.
3. Nominal pembayaran yang disubmit anggota tidak otomatis mengubah status tagihan; hanya verifikasi admin yang final.
4. Bukti foto wajib untuk pembayaran cash dan untuk semua pembayaran admin (validasi di level form dan database, bukan hanya UI hint).
5. Rekening/e-wallet tujuan transfer hanya yang berstatus `is_active = true` dan dibuat oleh admin grup yang boleh ditampilkan sebagai pilihan.
6. Penolakan pembayaran (`rejected`) wajib disertai catatan singkat dari admin agar anggota tahu alasan dan dapat mengirim ulang.
7. Satu anggota hanya boleh memiliki satu pembayaran aktif (`pending` atau `verified`) per periode. Setelah ditolak, anggota dapat submit ulang.
8. Daftar anggota yang ditagih dikunci saat periode dibuka. Anggota yang bergabung di tengah periode hanya ditagih jika admin menambahkannya secara manual (F-17); anggota yang keluar tetap tercatat pada periode lama.
9. Lewat tanggal jatuh tempo bukan berarti periode tertutup: status menjadi terlambat dan pembayaran telat tetap dapat disubmit selama periode `open`. Setelah periode `closed`, tidak ada submit baru dan anggota yang belum lunas tetap tercatat belum lunas di riwayat.
10. Kategori iuran dan rekening tujuan yang sudah dipakai tidak dihapus, hanya dinonaktifkan. Riwayat periode dan pembayaran tidak pernah dihapus.
11. Admin adalah penghuni yang ikut iuran dan muncul di dashboard seperti anggota lain.

## 8. Skema Database (ringkas)

Lihat `DESIGN.md` bagian "Skema Database" untuk DDL dan detail kolom per tabel. Daftar tabel: `profiles`, `kost_groups`, `payment_destinations`, `iuran_categories`, `iuran_periods`, `iuran_period_members`, `payments`, `notifications`.

## 9. Perubahan Spesifikasi

Setiap penambahan/pengurangan fitur dari daftar F-01..F-18 atau aturan bisnis di atas harus:
1. Diusulkan dulu ke pengguna (bukan langsung diimplementasikan).
2. Setelah disetujui, file ini diperbarui (ID baru ditambahkan atau ditandai `DEPRECATED`), versi dokumen dinaikkan, dan tanggal perubahan dicatat, baru kode dikerjakan.
