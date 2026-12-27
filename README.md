# inBlue

Undangan digital untuk berbagai acara: pernikahan, wisuda, sidang, ulang tahun, khitanan, syukuran, reuni, dan gathering kantor.

![Beranda inBlue](docs/inblue.png)

![Pilihan template](docs/inblue-template.png)

## Kegunaan

- Satu tautan undangan berisi jam, tempat, dan peta.
- Daftar tamu tersimpan per akun sehingga acara berikutnya tidak mulai dari nol.
- Format data menyesuaikan jenis acara.
- Pembayaran dan aktivasi undangan.

## Tech stack

| Lapis | Teknologi |
|---|---|
| Framework | Next.js 16 (App Router) |
| Bahasa | TypeScript, React 19 |
| UI | Tailwind CSS v4 |
| Data | PostgreSQL + Prisma 6 |
| Auth | Auth.js (next-auth v5), bcryptjs |
| Validasi | Zod 4 |
| Pembayaran | Midtrans (Snap + webhook) |
| Uji | Vitest, Playwright |

## Alur singkat

1. Pengguna membuat acara dan memilih jenisnya.
2. Detail acara diisi dan divalidasi sesuai jenis.
3. Undangan diterbitkan sebagai satu tautan.
4. Tamu membuka tautan; RSVP dan daftar tamu tersimpan di akun.

## Ringkasan

| | |
|---|---|
| Mulai dikembangkan | September 2026 |
| Status | Aktif dikembangkan |

> Kode sumber tidak dipublikasikan. Repo ini hanya menjelaskan kegunaan, stack, dan alur kerja. Tidak ada data pengguna, data pasien, atau kredensial di sini.
