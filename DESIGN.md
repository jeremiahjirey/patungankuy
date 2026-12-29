# Desain Teknis PatunganKuy

Status: v1.0 — sumber kebenaran tunggal untuk arsitektur, skema database, dan konvensi kode. Selaras dengan `specification.md`. Jangan menyimpang dari dokumen ini tanpa mencatat perubahannya di sini juga.

## 1. Arsitektur Sistem

```
[ Aplikasi Mobile (React Native + Expo) ]
                |
                |  supabase-js (REST + Realtime)
                v
[ Supabase (Backend-as-a-Service) ]
  - Auth        -> login anggota, role admin/member
  - Database    -> Postgres + Row Level Security
  - Storage     -> bukti foto pembayaran cash
  - Realtime    -> update status iuran langsung ke semua anggota
```

Satu aplikasi melayani dua role (admin, anggota) yang dibedakan lewat kolom `profiles.role`, bukan aplikasi terpisah.

## 2. Tech Stack

| Lapisan | Teknologi | Catatan |
| --- | --- | --- |
| Mobile client | React Native + Expo (managed workflow) | Wajib managed workflow agar ringan di-develop dan tidak butuh Android Studio/Xcode penuh di awal |
| Navigasi | React Navigation (native-stack + bottom-tabs) | |
| State management | Zustand (global, ringan) + React Query/TanStack Query (server state & cache Supabase) | Jangan tambah Redux tanpa persetujuan |
| Backend | Supabase (Postgres, Auth, Storage, Realtime) | Project terpisah untuk `dev` dan `prod` |
| Form & validasi | React Hook Form + Zod | Validasi F-09 (bukti wajib untuk cash) ditegakkan di schema Zod, bukan hanya UI |
| Media | expo-image-picker + Supabase Storage | Bucket privat, akses via signed URL |
| Build | EAS Build (Expo Application Services) | Profil `development`, `preview`, `production` di `eas.json` |

## 3. Struktur Folder (target)

```
/app                  # Expo Router: routing berbasis file
  /(auth)             # login, register, join-group
  /(member)           # dashboard, tagihan, riwayat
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
DESIGN.md
AGENT.md
specification.md
```

## 4. Skema Database (Supabase Postgres)

Semua tabel memakai Row Level Security: anggota hanya boleh `select` baris dengan `kost_group_id` yang sama dengan `profiles.kost_group_id` miliknya; hanya `role = 'admin'` pada grup terkait yang boleh `update`/`insert` ke tabel konfigurasi (`kost_groups`, `payment_destinations`, `iuran_categories`, `iuran_periods`) dan ke `payments.status`.

### `profiles`
| Kolom | Tipe | Keterangan |
| --- | --- | --- |
| id | uuid, PK, FK -> auth.users.id | |
| kost_group_id | uuid, FK -> kost_groups.id, nullable | null sebelum bergabung grup |
| name | text | |
| phone | text | |
| room_number | text | |
| role | text check in ('admin','member') | default 'member' |
| created_at | timestamptz | default now() |

### `kost_groups`
| Kolom | Tipe | Keterangan |
| --- | --- | --- |
| id | uuid, PK | |
| name | text | |
| address | text | |
| invite_code | text, unique | dipakai F-02/F-03 |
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
| is_active | boolean | default true |

### `iuran_categories`
| Kolom | Tipe | Keterangan |
| --- | --- | --- |
| id | uuid, PK | |
| kost_group_id | uuid, FK | |
| name | text check in ('wifi','air','kost') | |
| amount | numeric(12,2) | |
| cycle | text check in ('monthly','weekly') | |
| is_active | boolean | default true |

### `iuran_periods`
| Kolom | Tipe | Keterangan |
| --- | --- | --- |
| id | uuid, PK | |
| category_id | uuid, FK -> iuran_categories.id | |
| period_label | text | mis. "Wifi - Des 2026" |
| due_date | date | |
| total_amount | numeric(12,2) | |
| status | text check in ('open','closed') | default 'open' |

### `payments`
| Kolom | Tipe | Keterangan |
| --- | --- | --- |
| id | uuid, PK | |
| period_id | uuid, FK -> iuran_periods.id | |
| user_id | uuid, FK -> profiles.id | |
| amount | numeric(12,2) | |
| method | text check in ('transfer','cash') | |
| destination_id | uuid, FK -> payment_destinations.id, nullable | wajib diisi jika method = 'transfer' |
| proof_url | text, nullable | wajib diisi jika method = 'cash' (F-09) |
| status | text check in ('pending','verified','rejected') | default 'pending' |
| rejection_note | text, nullable | wajib diisi jika status = 'rejected' (aturan bisnis #5) |
| paid_at | timestamptz | |
| verified_by | uuid, FK -> profiles.id, nullable | |
| verified_at | timestamptz, nullable | |

### `notifications`
| Kolom | Tipe | Keterangan |
| --- | --- | --- |
| id | uuid, PK | |
| user_id | uuid, FK -> profiles.id | |
| title | text | |
| body | text | |
| is_read | boolean | default false |
| created_at | timestamptz | default now() |

Relasi inti: `kost_groups` 1—N `profiles`; `kost_groups` 1—N `iuran_categories` 1—N `iuran_periods` 1—N `payments`; `payments.user_id` -> `profiles.id`; `payments.destination_id` -> `payment_destinations.id`.

## 5. Alur Pembayaran (ringkas)

1. Anggota submit pembayaran, pilih metode (transfer/cash) -> status awal `pending`.
2. Jika cash, form menolak submit tanpa `proof_url` terisi (validasi Zod, bukan hanya UI).
3. Admin meninjau antrean `pending`, memeriksa bukti vs nominal.
4. Admin menyetujui -> `status = verified`, `verified_by`, `verified_at` terisi -> dashboard menandai lunas.
5. Admin menolak -> `status = rejected` + `rejection_note` wajib -> anggota submit ulang (kembali ke langkah 1).

## 6. Konvensi Kode

- Bahasa: TypeScript strict mode di seluruh `/app` dan `/src`.
- Penamaan tabel/kolom: snake_case di database, dipetakan ke camelCase di layer `/src/types` lewat satu mapper, jangan campur gaya penamaan di kode aplikasi.
- Satu hook React Query per entity di `/src/lib/queries` (`useIuranPeriods`, `usePayments`, dst.) — jangan panggil `supabase.from(...)` langsung di komponen.
- Semua perubahan skema database masuk sebagai file baru di `/supabase/migrations`, tidak pernah mengedit migration lama yang sudah pernah dijalankan.
- Commit message: `<area>: <ringkasan>` (mis. `payments: tambah validasi bukti wajib untuk cash`).

## 7. Perubahan Desain

Keputusan arsitektur/stack baru (library tambahan, perubahan struktur folder, perubahan skema) dicatat di sini dengan tanggal, bukan hanya disebut di percakapan, supaya konsisten lintas sesi/model/akun agent.
