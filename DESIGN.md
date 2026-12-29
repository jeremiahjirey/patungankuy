# Desain Teknis PatunganKuy

Status: v1.1 (2026-12-29) — sumber kebenaran tunggal untuk arsitektur, skema database, dan konvensi kode. Selaras dengan `specification.md` v1.1. Jangan menyimpang dari dokumen ini tanpa mencatat perubahannya di sini juga.

Perubahan v1.1: hasil review dokumen 2026-12-29 (keputusan produk 1–7, lihat Log Keputusan). Ringkasannya: navigasi Expo Router, nominal tetap per anggota dalam rupiah utuh (`bigint`), tabel daftar tagihan `iuran_period_members`, kategori custom, notifikasi in-app terjadwal, operasi sensitif lewat RPC, constraint database untuk aturan bisnis, dan matriks RLS eksplisit.

## 1. Arsitektur Sistem

```
[ Aplikasi Mobile (React Native + Expo) ]
                |
                |  supabase-js (REST + Realtime)
                v
[ Supabase (Backend-as-a-Service) ]
  - Auth        -> login anggota, role admin/member
  - Database    -> Postgres + Row Level Security + RPC
  - Storage     -> bukti foto pembayaran (bucket privat)
  - Realtime    -> update status iuran langsung ke semua anggota
  - pg_cron     -> membuat notifikasi pengingat H-3 (in-app)
```

Satu aplikasi melayani dua role (admin, anggota) yang dibedakan lewat kolom `profiles.role`, bukan aplikasi terpisah. Admin adalah penghuni yang ikut iuran dan muncul di dashboard seperti anggota lain; pembayaran admin diverifikasi oleh dirinya sendiri dan tercatat apa adanya di `payments.verified_by`.

## 2. Tech Stack

| Lapisan | Teknologi | Catatan |
| --- | --- | --- |
| Mobile client | React Native + Expo (managed workflow) | Wajib managed workflow agar ringan di-develop dan tidak butuh Android Studio/Xcode penuh di awal. Versi Expo SDK dikunci saat scaffold dan dicatat di sini |
| Navigasi | Expo Router (file-based, di atas React Navigation) | Routing berbasis file di `/app`, typed routes aktif |
| State management | Zustand (global, ringan) + React Query/TanStack Query (server state & cache Supabase) | Jangan tambah Redux tanpa persetujuan |
| Backend | Supabase (Postgres, Auth, Storage, Realtime, pg_cron) | Project terpisah untuk `dev` dan `prod` |
| Form & validasi | React Hook Form + Zod | Validasi F-09 (bukti wajib untuk cash dan pembayaran admin) ditegakkan di schema Zod dan constraint database, bukan hanya UI |
| Media | expo-image-picker + Supabase Storage | Bucket privat `payment-proofs`, akses via signed URL, hanya pemilik pembayaran dan admin grup |
| Notifikasi | In-app (tabel `notifications` + badge belum dibaca) | Push notification di luar MVP; tabel didesain siap push (tipe + relasi) |
| Build | EAS Build (Expo Application Services) | Profil `development`, `preview`, `production` di `eas.json` |

## 3. Struktur Folder (target)

```
/app                  # Expo Router: routing berbasis file
  /(auth)             # login, register, join-group
  /(member)           # dashboard, tagihan, riwayat, notifikasi
  /(admin)            # kelola grup, kategori, periode, verifikasi
/src
  /components         # komponen UI reusable
  /features
    /auth
    /kost-group
    /iuran
    /payments
    /notifications
  /lib
    supabase.ts       # client Supabase singleton
    queries/          # React Query hooks per entity
  /types              # tipe TypeScript yang mencerminkan skema database
/supabase
  /migrations         # SQL migration, satu file per perubahan skema
  /policies           # definisi RLS per tabel
.env.example          # nama variabel lingkungan tanpa nilai rahasia
TASKS.md              # daftar task dan keputusan yang menunggu persetujuan
DESIGN.md
AGENT.md
specification.md
```

## 4. Skema Database (Supabase Postgres)

Konvensi umum:
- Semua nominal uang memakai `bigint` rupiah utuh (tanpa sen) dan harus `> 0`.
- Semua tabel memakai Row Level Security (matriks di Bagian 5). Operasi sensitif hanya lewat RPC (Bagian 6), bukan update tabel langsung dari client.
- Baris riwayat (periode, daftar tagihan, pembayaran, notifikasi) tidak pernah dihapus oleh client.

### `profiles`
| Kolom | Tipe | Keterangan |
| --- | --- | --- |
| id | uuid, PK, FK -> auth.users.id | |
| kost_group_id | uuid, FK -> kost_groups.id, nullable | null sebelum bergabung grup; hanya diubah lewat RPC |
| name | text | |
| phone | text | |
| room_number | text | |
| role | text check in ('admin','member') | default 'member'; hanya diubah lewat RPC |
| joined_at | timestamptz, nullable | waktu bergabung ke grup saat ini |
| created_at | timestamptz | default now() |

### `kost_groups`
| Kolom | Tipe | Keterangan |
| --- | --- | --- |
| id | uuid, PK | |
| name | text | |
| address | text | |
| invite_code | text, unique | dipakai F-02/F-03; dapat dibuat ulang oleh admin |
| created_by | uuid, FK -> profiles.id | |
| created_at | timestamptz | |

### `payment_destinations`
| Kolom | Tipe | Keterangan |
| --- | --- | --- |
| id | uuid, PK | |
| kost_group_id | uuid, FK | |
| label | text | mis. "BCA - Budi" |
| type | text check in ('bank','ewallet') | |
| account_name | text | |
| account_number | text | |
| is_active | boolean | default true; yang sudah dipakai pembayaran hanya dinonaktifkan, tidak dihapus |

### `iuran_categories`
| Kolom | Tipe | Keterangan |
| --- | --- | --- |
| id | uuid, PK | |
| kost_group_id | uuid, FK | |
| name | text | nama bebas (custom); bawaan: Wifi, Air, Kost. Unik per grup (case-insensitive) |
| amount_per_member | bigint | nominal tetap per anggota, `> 0` |
| cycle | text check in ('monthly','weekly') | bawaan: Wifi monthly, Air weekly, Kost monthly |
| is_active | boolean | default true; yang sudah punya periode hanya dinonaktifkan, tidak dihapus |

### `iuran_periods`
| Kolom | Tipe | Keterangan |
| --- | --- | --- |
| id | uuid, PK | |
| category_id | uuid, FK -> iuran_categories.id | |
| period_label | text | mis. "Wifi - Des 2026"; unik per kategori |
| due_date | date | |
| amount_per_member | bigint | snapshot nominal per anggota untuk periode ini, `> 0` |
| status | text check in ('open','closed') | default 'open' |
| opened_by | uuid, FK -> profiles.id | admin yang membuka periode |
| opened_at | timestamptz | default now() |
| closed_at | timestamptz, nullable | terisi saat periode ditutup |

### `iuran_period_members`
Daftar anggota yang ditagih pada suatu periode, dikunci saat periode dibuka (F-05). Dashboard membaca tabel ini, bukan daftar anggota grup saat ini.

| Kolom | Tipe | Keterangan |
| --- | --- | --- |
| period_id | uuid, FK -> iuran_periods.id | PK gabungan dengan `user_id` |
| user_id | uuid, FK -> profiles.id | PK gabungan dengan `period_id` |
| amount_per_member | bigint | snapshot nominal tagihan anggota ini, `> 0` |
| added_by | uuid, FK -> profiles.id | admin yang memasukkan ke daftar (saat pembukaan atau F-17) |
| created_at | timestamptz | default now() |

### `payments`
| Kolom | Tipe | Keterangan |
| --- | --- | --- |
| id | uuid, PK | |
| period_id | uuid, FK -> iuran_periods.id | |
| user_id | uuid, FK -> profiles.id | harus ada di `iuran_period_members` periode tersebut |
| amount | bigint | terkunci sama dengan tagihan periode, `> 0`; anggota tidak mengisi nominal sendiri |
| method | text check in ('transfer','cash') | |
| destination_id | uuid, FK -> payment_destinations.id, nullable | wajib diisi jika method = 'transfer' |
| proof_path | text, nullable | path di bucket `payment-proofs`; wajib diisi jika method = 'cash' (F-09) atau pembayar adalah admin |
| status | text check in ('pending','verified','rejected') | default 'pending' |
| rejection_note | text, nullable | wajib diisi jika status = 'rejected' (aturan bisnis #6) |
| paid_at | timestamptz | |
| verified_by | uuid, FK -> profiles.id, nullable | terisi saat diverifikasi/ditolak; untuk pembayaran admin, nilainya admin itu sendiri |
| verified_at | timestamptz, nullable | |
| created_at | timestamptz | default now() |

Constraint database (ditegakkan di Postgres, bukan hanya Zod):
- `method = 'transfer'` mewajibkan `destination_id`; `method = 'cash'` mewajibkan `proof_path`.
- Pembayaran oleh admin mewajibkan `proof_path` untuk semua metode.
- `status = 'rejected'` mewajibkan `rejection_note` tidak kosong.
- `status = 'verified'` mewajibkan `verified_by` dan `verified_at` terisi.
- Unique partial index: satu pembayaran aktif (`pending`/`verified`) per (`period_id`, `user_id`).
- `amount` harus sama dengan `amount_per_member` pada `iuran_period_members` terkait (ditegakkan lewat RPC submit dan/atau trigger).

### `notifications`
| Kolom | Tipe | Keterangan |
| --- | --- | --- |
| id | uuid, PK | |
| user_id | uuid, FK -> profiles.id | penerima |
| type | text check in ('due_reminder','payment_verified','payment_rejected') | |
| period_id | uuid, FK -> iuran_periods.id, nullable | relasi untuk deep link dan anti-duplikat |
| payment_id | uuid, FK -> payments.id, nullable | relasi untuk notifikasi hasil verifikasi |
| title | text | |
| body | text | |
| is_read | boolean | default false |
| created_at | timestamptz | default now() |

Anti-duplikat pengingat: unique partial index pada (`user_id`, `period_id`, `type`) untuk `type = 'due_reminder'`, supaya job H-3 yang berjalan berulang tidak membuat notifikasi ganda.

Relasi inti: `kost_groups` 1—N `profiles`; `kost_groups` 1—N `iuran_categories` 1—N `iuran_periods` 1—N `iuran_period_members`; `iuran_periods` 1—N `payments`; `payments.user_id` -> `profiles.id`; `payments.destination_id` -> `payment_destinations.id`.

## 5. Row Level Security (matriks)

Prinsip: anggota hanya boleh membaca data grupnya sendiri; konfigurasi hanya diubah admin grup terkait; kolom sensitif (`profiles.role`, `profiles.kost_group_id`, `payments.status`, dst.) tidak dapat diubah lewat update tabel langsung — hanya lewat RPC Bagian 6.

| Tabel | Select | Insert | Update | Delete |
| --- | --- | --- | --- | --- |
| `profiles` | diri sendiri + anggota grup yang sama | diri sendiri saat registrasi | diri sendiri, hanya `name`/`phone`/`room_number` | tidak ada |
| `kost_groups` | anggota grup tersebut | lewat RPC `create_kost_group` | admin grup (nama/alamat/kode undangan) | tidak ada |
| `payment_destinations` | anggota grup yang sama | admin grup | admin grup (termasuk nonaktifkan) | tidak ada |
| `iuran_categories` | anggota grup yang sama | admin grup | admin grup (termasuk nonaktifkan) | tidak ada |
| `iuran_periods` | anggota grup kategori terkait | lewat RPC `open_iuran_period` | lewat RPC `close_iuran_period` | tidak ada |
| `iuran_period_members` | anggota grup periode terkait | lewat RPC pembukaan periode / `add_period_member` | tidak ada | tidak ada |
| `payments` | anggota grup periode terkait (status transparan); bukti foto hanya pemilik + admin lewat Storage policy | anggota yang ditagih pada periode `open`, untuk dirinya sendiri | lewat RPC `verify_payment` / `reject_payment` (admin grup) | tidak ada |
| `notifications` | penerima saja | sistem (RPC/job), bukan client | penerima, hanya `is_read` | tidak ada |

Catatan: tabel tanpa `kost_group_id` (`iuran_periods`, `iuran_period_members`, `payments`, `notifications`) memakai policy lewat join ke kategori/periode terkait. Policy ditulis eksplisit per tabel di `/supabase/policies` dan diuji dengan akun anggota grup lain (tidak boleh ada kebocoran lintas grup).

Storage bucket `payment-proofs` (privat): path berbentuk `<kost_group_id>/<user_id>/<payment_id>.<ext>`; hanya gambar, maks 5 MB; baca hanya pemilik dan admin grup lewat signed URL berumur pendek; tulis hanya pemilik untuk pembayaran miliknya.

## 6. RPC (operasi sensitif)

Semua RPC adalah fungsi Postgres `security definer` dengan pemeriksaan role/grup di dalamnya, dijalankan sebagai satu transaksi:

| RPC | Tugas |
| --- | --- |
| `create_kost_group(name, address)` | Membuat grup + kode undangan, menjadikan pembuat admin, menanam kategori bawaan Wifi/Air/Kost |
| `join_kost_group(invite_code)` | Mencocokkan kode undangan dan memasukkan pengguna sebagai anggota (tanpa membuka data grup ke bukan anggota); menolak jika pengguna sudah tergabung di grup lain |
| `open_iuran_period(category_id, period_label, due_date, amount_per_member)` | Membuka periode dan mengunci daftar tagihan dari anggota grup saat itu |
| `add_period_member(period_id, user_id)` | Admin menambahkan anggota ke daftar tagihan periode berjalan (F-17) |
| `verify_payment(payment_id)` | Admin menyetujui pembayaran `pending` menjadi `verified`, mengisi `verified_by`/`verified_at`, membuat notifikasi F-15 |
| `reject_payment(payment_id, rejection_note)` | Admin menolak pembayaran `pending` dengan catatan wajib, membuat notifikasi F-15 |
| `close_iuran_period(period_id)` | Admin menutup periode; ditolak selama masih ada pembayaran `pending` (F-18) |

Submit pembayaran dilakukan anggota untuk dirinya sendiri dengan constraint Bagian 4; nominal diambil dari `iuran_period_members`, bukan dari input client.

## 7. Alur Pembayaran (ringkas)

1. Admin membuka periode (F-05); daftar anggota yang ditagih terkunci di `iuran_period_members`.
2. Anggota yang ditagih submit pembayaran, pilih metode (transfer/cash), nominal terkunci sama dengan tagihan -> status awal `pending`.
3. Jika cash, atau pembayar adalah admin, form dan database menolak submit tanpa `proof_path` terisi.
4. Admin meninjau antrean `pending`, memeriksa bukti vs nominal. Pembayaran admin sendiri masuk antrean yang sama.
5. Admin menyetujui -> `status = verified`, `verified_by`, `verified_at` terisi -> dashboard menandai lunas -> notifikasi in-app ke anggota.
6. Admin menolak -> `status = rejected` + `rejection_note` wajib -> notifikasi in-app -> anggota submit ulang (kembali ke langkah 2).
7. Lewat jatuh tempo, anggota yang belum lunas berstatus terlambat tetapi tetap dapat submit selama periode `open`. Admin menutup periode secara manual (F-18); setelah `closed` tidak ada submit baru dan yang belum lunas tetap tercatat di riwayat.

## 8. Notifikasi In-App

- F-15 (hasil verifikasi) dibuat di dalam RPC `verify_payment`/`reject_payment`, satu transaksi dengan perubahan status.
- F-14 (pengingat H-3) dibuat job harian `pg_cron` (zona Asia/Jakarta): untuk periode `open` dengan `due_date` = hari ini + 3, buat notifikasi hanya untuk anggota di `iuran_period_members` yang belum memiliki pembayaran `pending`/`verified`. Unique partial index mencegah duplikat.
- Client menampilkan daftar notifikasi + badge belum dibaca; membuka notifikasi menandai `is_read`.

## 9. Konvensi Kode

- Bahasa: TypeScript strict mode di seluruh `/app` dan `/src`.
- Penamaan tabel/kolom: snake_case di database, dipetakan ke camelCase di layer `/src/types` lewat satu mapper, jangan campur gaya penamaan di kode aplikasi.
- Satu hook React Query per entity di `/src/lib/queries` (`useIuranPeriods`, `usePayments`, dst.) — jangan panggil `supabase.from(...)` langsung di komponen.
- Semua perubahan skema database masuk sebagai file baru di `/supabase/migrations`, tidak pernah mengedit migration lama yang sudah pernah dijalankan.
- Uang ditampilkan sebagai rupiah utuh (mis. `Rp50.000`), tanpa desimal.
- Commit message: `<area>(<ID F-xx>): <ringkasan>` (mis. `payments(F-09): tambah validasi bukti wajib untuk cash`). Untuk perubahan dokumen tanpa ID fitur: `docs: <ringkasan>`.

## 10. Perubahan Desain dan Log Keputusan

Keputusan arsitektur/stack baru (library tambahan, perubahan struktur folder, perubahan skema) dicatat di sini dengan tanggal dan versi dokumen dinaikkan, bukan hanya disebut di percakapan, supaya konsisten lintas sesi/model/akun agent.

- 2026-12-29 (v1.1) — Review dokumen, keputusan produk 1–7:
  1. Navigasi Expo Router (file-based, di atas React Navigation).
  2. Nominal tetap per anggota, dibayar pas sekali; tidak ada bayar sebagian/cicilan dan tidak ada pembagian total grup.
  3. Notifikasi in-app saja untuk MVP; push notification di luar MVP.
  4. Admin adalah penghuni yang ikut iuran, memverifikasi pembayarannya sendiri secara tercatat, dan wajib bukti foto untuk semua metode.
  5. Daftar tagihan per periode (`iuran_period_members`) dikunci saat periode dibuka; admin dapat menambah anggota secara manual.
  6. Periode dibuka dan ditutup manual oleh admin; bayar telat tetap bisa selama `open`; penutupan terhalang pembayaran `pending`.
  7. Kategori iuran custom (mingguan/bulanan) dengan Wifi/Air/Kost sebagai bawaan; kategori yang sudah dipakai hanya dinonaktifkan.
