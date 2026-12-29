# Spesifikasi PatunganKuy

Status: v1.0 — sumber kebenaran tunggal untuk scope aplikasi. Setiap perubahan scope HARUS diajukan sebagai perubahan ke file ini dulu, bukan langsung ke kode.

## 1. Latar Belakang

Anak kost memiliki iuran wifi (siklus bulanan) dan air (siklus mingguan) yang dikelola manual (grup chat/catatan), tanpa bukti yang konsisten. Akibatnya: ketimpangan iuran — anak kost yang jujur menanggung over payment untuk menutupi kekurangan dari anak kost lain yang telat/tidak transparan.

## 2. Tujuan

Menjadi pusat platform mobile untuk memonitor iuran kost (wifi, air, kost) secara transparan: setiap anggota melihat status lunas/belum semua anggota, setiap setoran tercatat dengan bukti, dan pembayaran hanya dianggap lunas setelah diverifikasi admin.

## 3. Lingkup (MVP)

Termasuk:
- Grup kost, keanggotaan, dan role (admin / anggota).
- Kategori iuran (wifi, air, kost) dengan nominal dan siklus masing-masing.
- Periode tagihan per kategori (mis. "Wifi - Des 2026", "Air - Minggu 52").
- Submit pembayaran: transfer ke rekening/e-wallet yang disetujui admin, atau cash dengan bukti foto wajib.
- Verifikasi pembayaran oleh admin (setujui/tolak).
- Dashboard status iuran per anggota per periode.
- Notifikasi pengingat jatuh tempo dan hasil verifikasi.

Tidak termasuk (di luar MVP, jangan dikerjakan tanpa persetujuan eksplisit):
- Pembayaran otomatis via payment gateway (midtrans/xendit, dsb).
- Multi-kost dalam satu akun (1 akun = anggota dari 1 grup kost aktif).
- Laporan keuangan lanjutan / ekspor akuntansi.
- Chat/komunikasi dalam aplikasi.

## 4. Aktor

| Aktor | Deskripsi |
| --- | --- |
| Admin kost | Membuat grup, mengatur kategori/periode iuran, mengatur rekening tujuan, memverifikasi pembayaran |
| Anggota kost | Melihat tagihan, submit pembayaran, melihat status iuran seluruh anggota dalam grupnya |

## 5. Kebutuhan Fungsional

| ID | Kebutuhan |
| --- | --- |
| F-01 | Pengguna dapat mendaftar/login menggunakan Supabase Auth (email + password, minimal) |
| F-02 | Admin dapat membuat grup kost dan membagikan kode/link undangan |
| F-03 | Anggota dapat bergabung ke grup kost melalui kode/link undangan |
| F-04 | Admin dapat menambah/mengubah kategori iuran (nama, nominal, siklus) |
| F-05 | Admin dapat membuka periode tagihan baru untuk suatu kategori iuran |
| F-06 | Admin dapat menambah/mengubah rekening/e-wallet tujuan transfer yang disetujui |
| F-07 | Anggota dapat melihat daftar tagihan yang sedang berjalan beserta status (belum bayar/pending/lunas) |
| F-08 | Anggota dapat submit pembayaran dengan memilih metode transfer atau cash |
| F-09 | Jika metode cash, aplikasi WAJIB meminta unggah bukti foto sebelum submit dapat dikirim |
| F-10 | Jika metode transfer, aplikasi menampilkan daftar rekening tujuan yang disetujui dan mengizinkan unggah bukti (opsional) |
| F-11 | Admin dapat melihat daftar pembayaran berstatus `pending` dan menyetujui atau menolak dengan catatan |
| F-12 | Status pembayaran hanya berubah menjadi `verified` melalui aksi admin, tidak ada status lunas otomatis dari klaim anggota |
| F-13 | Anggota dapat melihat dashboard status lunas/belum seluruh anggota untuk setiap periode berjalan |
| F-14 | Sistem mengirim notifikasi pengingat H-3 sebelum jatuh tempo periode |
| F-15 | Sistem mengirim notifikasi ke anggota saat pembayarannya diverifikasi atau ditolak |

## 6. Kebutuhan Non-Fungsional

- Data antar grup kost terisolasi penuh (tidak boleh ada kebocoran data lintas grup) melalui Row Level Security di Supabase.
- Aplikasi harus tetap bisa menampilkan data terakhir saat koneksi lambat (basic caching/loading state), tidak wajib offline-first penuh di MVP.
- Waktu build APK debug melalui EAS Build harus dapat direproduksi oleh anggota tim lain tanpa konfigurasi manual tambahan.

## 7. Aturan Bisnis Kunci

1. Satu akun aktif hanya tergabung dalam satu grup kost pada satu waktu.
2. Nominal pembayaran yang disubmit anggota tidak otomatis mengubah status tagihan; hanya verifikasi admin yang final.
3. Bukti foto untuk pembayaran cash bersifat wajib (validasi di level form, bukan hanya UI hint).
4. Rekening/e-wallet tujuan transfer hanya yang berstatus `is_active = true` dan dibuat oleh admin grup yang boleh ditampilkan sebagai pilihan.
5. Penolakan pembayaran (`rejected`) wajib disertai catatan singkat dari admin agar anggota tahu alasan dan dapat mengirim ulang.

## 8. Skema Database (ringkas)

Lihat `DESIGN.md` bagian "Skema Database" untuk DDL dan detail kolom per tabel. Daftar tabel: `profiles`, `kost_groups`, `payment_destinations`, `iuran_categories`, `iuran_periods`, `payments`, `notifications`.

## 9. Perubahan Spesifikasi

Setiap penambahan/pengurangan fitur dari daftar F-01..F-15 atau aturan bisnis di atas harus:
1. Diusulkan dulu ke pengguna (bukan langsung diimplementasikan).
2. Setelah disetujui, file ini diperbarui (ID baru ditambahkan atau ditandai `DEPRECATED`), baru kode dikerjakan.
