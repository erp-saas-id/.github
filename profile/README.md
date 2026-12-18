# ERP SaaS ID

Platform ERP multi-tenant berbasis Software-as-a-Service (SaaS) yang mencakup manajemen pengguna dan hak akses granular, inventaris multi-gudang, serta pencatatan penjualan dengan buku besar double-entry.

## Arsitektur Inti

- Isolasi multi-tenant memakai strategi shared database dan shared table dengan kolom `tenant_id`, dijaga oleh kebijakan `FORCE ROW LEVEL SECURITY` pada PostgreSQL 16 serta resolusi tenant berbasis subdomain (`{tenant-slug}.domain.com`).
- Layanan backend dibangun dengan Rust (`axum`, `tower`, `sqlx`), menggunakan `Argon2id`, Access JWT via HTTP-Only Cookie atau header `Authorization: Bearer`, opaque refresh token terotasi di Redis 8, dan 38 izin atomik granular.
- Layanan frontend dibangun dengan Next.js App Router (React 19, TypeScript), Bun, Tailwind CSS, Shadcn/ui, TanStack Query, dan Zustand melalui lapisan perantara satu origin menuju backend.

## Cakupan Modul

- Manajemen tenant, autentikasi, peran, dan 38 izin atomik dengan cache otorisasi di Redis.
- Manajemen produk (SKU), multi-gudang, pemantauan stok minimum, dan mutasi stok atomik dengan penguncian baris deterministik.
- Chart of Accounts, pembuatan invoice penjualan dengan jurnal double-entry synchronous, pembatalan invoice, laporan neraca saldo, serta audit log per tenant.

## Daftar Repositori

| Repositori | Deskripsi |
| :--- | :--- |
| [`workspace`](https://github.com/erp-saas-id/workspace) | Orkestrator multi-repo, konfigurasi Docker Compose lokal, dan panduan port |
| [`backend`](https://github.com/erp-saas-id/backend) | Layanan REST API Rust (`axum`, `sqlx`, PostgreSQL RLS, Redis) |
| [`frontend`](https://github.com/erp-saas-id/frontend) | Aplikasi client Next.js (App Router, TypeScript) |
| [`.github`](https://github.com/erp-saas-id/.github) | Profil publik organisasi |

> [!NOTE]
> Dokumentasi kebutuhan produk dan arsitektur tersedia di repositori `backend` serta `frontend`, sedangkan kontrak endpoint `/api/v1` dan diagram relasi basis data berada pada repositori `backend`.
