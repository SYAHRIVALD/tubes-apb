# Planning Website Agen Tour and Travel Umroh Do'a Ibu

## 1. Ringkasan Proyek

Website Do'a Ibu adalah platform agen tour and travel umroh yang membantu calon jamaah melihat paket, memahami fasilitas, membandingkan jadwal keberangkatan, berkonsultasi dengan admin, dan melakukan pendaftaran awal secara mudah. Website harus ringan, ramah pengguna, mudah dikelola admin, dan memiliki tampilan hitam putih yang bersih, tenang, serta profesional.

Fokus utama website adalah membangun kepercayaan. Calon jamaah umroh biasanya mencari informasi yang jelas, tidak berlebihan, mudah dihubungi, dan meyakinkan dari sisi legalitas, jadwal, harga, fasilitas, pembimbing, serta alur keberangkatan.

## 2. Tujuan Produk

Tujuan bisnis:

- Menampilkan profil Do'a Ibu sebagai agen umroh yang terpercaya.
- Menyediakan katalog paket umroh yang mudah dibaca dan dibandingkan.
- Mengarahkan calon jamaah untuk konsultasi melalui WhatsApp atau form.
- Mengurangi pertanyaan berulang dengan halaman FAQ dan panduan.
- Memberi admin alat sederhana untuk mengelola paket, jadwal, testimoni, artikel, dan data calon jamaah.

Tujuan pengguna:

- Menemukan paket umroh yang sesuai budget, jadwal, dan kebutuhan.
- Memahami fasilitas, hotel, maskapai, itinerary, dan syarat pendaftaran.
- Bisa bertanya cepat tanpa harus mencari nomor kontak.
- Bisa mengirim data pendaftaran awal tanpa proses rumit.
- Merasa aman karena informasi travel jelas dan transparan.

## 3. Prinsip Utama

- Ringan: halaman cepat dimuat, gambar dioptimalkan, JavaScript minimal.
- Jelas: informasi paket tidak tersembunyi dan CTA mudah ditemukan.
- Ramah pengguna: navigasi sederhana, teks mudah dibaca, form pendek.
- Profesional: visual hitam putih yang bersih, rapi, dan tidak ramai.
- Mobile-first: mayoritas calon jamaah kemungkinan membuka dari ponsel.
- Mudah dirawat: admin bisa mengubah konten tanpa menyentuh kode.
- Aman: data calon jamaah dan file dokumen tidak boleh terbuka publik.

## 4. Target Pengguna

1. Calon jamaah individu
   - Ingin melihat harga, jadwal, fasilitas, dan keberangkatan.
   - Butuh jalur konsultasi cepat.

2. Keluarga calon jamaah
   - Membantu orang tua atau keluarga memilih paket.
   - Membutuhkan penjelasan yang mudah dipahami.

3. Admin atau customer service Do'a Ibu
   - Mengelola paket, jadwal, leads, dan pertanyaan.
   - Membutuhkan dashboard sederhana dan cepat.

4. Pimpinan atau owner travel
   - Ingin melihat ringkasan pendaftar, leads, dan paket paling diminati.

## 5. Scope MVP

MVP adalah versi awal yang sudah layak dipakai publik.

Fitur publik:

- Homepage.
- Daftar paket umroh.
- Detail paket umroh.
- Jadwal keberangkatan.
- Form konsultasi.
- Tombol WhatsApp cepat.
- Tentang Do'a Ibu.
- FAQ.
- Testimoni.
- Artikel atau panduan singkat.
- Halaman kontak.

Fitur admin:

- Login admin.
- Dashboard ringkas.
- CRUD paket umroh.
- CRUD jadwal keberangkatan.
- CRUD testimoni.
- CRUD FAQ.
- CRUD artikel.
- Melihat dan mengubah status leads.
- Pengaturan kontak utama.

Fitur yang ditunda ke versi berikutnya:

- Pembayaran online otomatis.
- Upload dokumen lengkap jamaah.
- Multi-cabang.
- Role admin bertingkat yang kompleks.
- Integrasi payment gateway.
- Integrasi WhatsApp Business API resmi.
- Sistem invoice otomatis.
- CRM lanjutan.

## 6. Rekomendasi Stack Teknologi

Karena prioritasnya ringan, mudah dikembangkan, dan ramah SEO, rekomendasi stack adalah:

- Frontend: Astro + TypeScript.
- Styling: Tailwind CSS.
- Backend: Fastify + TypeScript.
- Database MVP: SQLite.
- ORM/query builder: Drizzle ORM.
- Auth admin: session cookie httpOnly.
- File storage: lokal VPS untuk MVP, atau S3-compatible storage jika butuh skalabilitas.
- Deployment: VPS kecil dengan Nginx reverse proxy.

Alasan:

- Astro sangat ringan untuk website marketing dan konten.
- Fastify cepat, sederhana, dan tidak berat.
- SQLite cukup untuk MVP dengan traffic kecil sampai menengah.
- Drizzle ringan dan menjaga schema tetap rapi.
- VPS memberi kontrol penuh untuk SQLite dan upload file.

Alternatif bila ingin deploy serverless:

- Frontend: Astro di Vercel/Netlify.
- Backend/database: Supabase Postgres + Supabase Auth.
- Storage: Supabase Storage.

Catatan keputusan:

- Untuk proyek tugas kuliah atau MVP cepat, Astro + Fastify + SQLite sudah cukup.
- Untuk produksi dengan traffic besar dan banyak admin, gunakan PostgreSQL.
- Jika targetnya hanya website informasi tanpa admin, backend bisa dihapus dan data paket disimpan sebagai file markdown/json.

## 7. Struktur Folder yang Disarankan

```text
doa-ibu/
  apps/
    web/
      src/
        components/
        layouts/
        pages/
        styles/
        lib/
      public/
        images/
        icons/
      astro.config.mjs
      package.json
    api/
      src/
        modules/
          auth/
          packages/
          departures/
          inquiries/
          testimonials/
          faqs/
          articles/
          settings/
        middleware/
        db/
        utils/
        server.ts
      drizzle/
      package.json
  packages/
    shared/
      src/
        types/
        validation/
  data/
    doa_ibu.sqlite
  docs/
    content-guide.md
  planning.md
  README.md
```

Jika ingin lebih sederhana untuk MVP, struktur bisa dibuat satu aplikasi:

```text
doa-ibu-web/
  src/
    pages/
    components/
    server/
    db/
  public/
  planning.md
```

## 8. Informasi Brand

Nama brand:

- Do'a Ibu

Tagline sementara:

- Perjalanan umroh yang tenang, jelas, dan penuh bimbingan.

Karakter brand:

- Hangat.
- Bersih.
- Terpercaya.
- Tenang.
- Tidak berlebihan.
- Mengutamakan keluarga dan ibadah.

Tone copywriting:

- Sopan dan mudah dimengerti.
- Hindari klaim berlebihan.
- Hindari bahasa yang terlalu ramai.
- Gunakan kalimat pendek untuk mobile.
- Prioritaskan transparansi harga, fasilitas, dan prosedur.

Contoh microcopy:

- "Konsultasi paket"
- "Lihat jadwal"
- "Tanya admin"
- "Cek fasilitas"
- "Mulai pendaftaran"
- "Belum yakin? Admin kami siap membantu."

## 9. Tema Visual Hitam Putih

Palet warna:

- Hitam utama: `#0A0A0A`
- Hitam lembut: `#171717`
- Abu gelap: `#262626`
- Abu teks: `#525252`
- Abu border: `#D4D4D4`
- Abu latar: `#F5F5F5`
- Putih: `#FFFFFF`

Aturan visual:

- Latar utama putih.
- Teks utama hitam.
- Gunakan abu-abu untuk hierarchy, border, dan secondary text.
- Tombol utama hitam dengan teks putih.
- Tombol sekunder putih dengan border hitam.
- Hindari warna emas, hijau, biru, atau gradien agar tema tetap hitam putih.
- Foto bisa dibuat hitam putih atau diberi overlay putih/hitam tipis.

Typography:

- Font utama: Inter, Plus Jakarta Sans, atau system font.
- Ukuran body mobile: minimal 16px.
- Line-height body: 1.6.
- Heading harus tegas tapi tidak terlalu dekoratif.

Style komponen:

- Border radius maksimal 8px.
- Card tipis dengan border `#E5E5E5`.
- Shadow sangat halus atau tidak digunakan.
- Layout banyak whitespace.
- Ikon line-style hitam putih.

## 10. Arsitektur Informasi

Navigasi utama:

- Beranda
- Paket Umroh
- Jadwal
- Panduan
- Tentang Kami
- FAQ
- Kontak

Navigasi CTA:

- Konsultasi WhatsApp
- Daftar Sekarang

Footer:

- Logo Do'a Ibu.
- Alamat kantor.
- Nomor WhatsApp.
- Email.
- Jam operasional.
- Link paket.
- Link panduan.
- Link legalitas.
- Link kebijakan privasi.

## 11. Halaman Publik

### 11.1 Beranda

Tujuan:

- Memberi kesan pertama yang profesional dan menenangkan.
- Mengarahkan pengguna ke paket, jadwal, atau konsultasi.

Section:

- Header dengan logo dan navigasi.
- Hero dengan nama Do'a Ibu, headline, deskripsi singkat, CTA.
- Ringkasan keunggulan.
- Paket populer.
- Jadwal terdekat.
- Alur pendaftaran.
- Fasilitas perjalanan.
- Testimoni.
- FAQ ringkas.
- CTA akhir.

Hero:

- H1: "Do'a Ibu"
- Subheadline: "Travel umroh dengan layanan jelas, bimbingan dekat, dan perjalanan yang tertata."
- CTA utama: "Konsultasi Sekarang"
- CTA sekunder: "Lihat Paket"

### 11.2 Daftar Paket Umroh

Tujuan:

- Membantu calon jamaah membandingkan pilihan paket.

Fitur:

- Search paket.
- Filter harga.
- Filter bulan keberangkatan.
- Filter durasi.
- Filter tipe paket: reguler, plus, keluarga, private.
- Sortir: harga termurah, jadwal terdekat, durasi.

Isi card paket:

- Nama paket.
- Harga mulai dari.
- Durasi.
- Kota keberangkatan.
- Maskapai.
- Hotel ringkas.
- Jadwal tersedia.
- CTA detail.

### 11.3 Detail Paket

Tujuan:

- Menjawab pertanyaan calon jamaah sebelum konsultasi.

Section:

- Ringkasan paket.
- Harga dan durasi.
- Jadwal keberangkatan.
- Fasilitas termasuk.
- Fasilitas tidak termasuk.
- Itinerary harian.
- Hotel dan maskapai.
- Syarat pendaftaran.
- Dokumen yang perlu disiapkan.
- Kebijakan pembatalan atau refund secara ringkas.
- FAQ terkait paket.
- Sticky CTA konsultasi/daftar.

Catatan:

- Informasi syarat perjalanan, visa, kesehatan, dan dokumen harus diverifikasi ulang ke sumber resmi sebelum website dipublikasikan.

### 11.4 Jadwal Keberangkatan

Tujuan:

- Memudahkan pengguna mencari tanggal yang cocok.

Fitur:

- Kalender atau daftar bulan.
- Filter bulan.
- Filter paket.
- Status kuota: tersedia, hampir penuh, penuh.
- CTA per jadwal.

### 11.5 Form Konsultasi

Tujuan:

- Mengumpulkan leads tanpa membuat calon jamaah merasa prosesnya berat.

Field MVP:

- Nama lengkap.
- Nomor WhatsApp.
- Kota domisili.
- Jumlah calon jamaah.
- Paket yang diminati.
- Bulan keberangkatan yang diinginkan.
- Catatan tambahan.

Validasi:

- Nama wajib.
- WhatsApp wajib dan format angka.
- Jumlah jamaah minimal 1.
- Catatan maksimal 500 karakter.

Setelah submit:

- Tampilkan pesan sukses.
- Beri tombol lanjut chat WhatsApp.
- Admin menerima lead di dashboard.

### 11.6 Tentang Kami

Isi:

- Profil singkat Do'a Ibu.
- Nilai layanan.
- Legalitas dan izin yang relevan.
- Tim atau pembimbing.
- Alamat kantor.
- Komitmen pelayanan.

Catatan:

- Nomor izin, legalitas, dan dokumen perusahaan harus diisi berdasarkan data asli.

### 11.7 Panduan Umroh

Isi:

- Alur pendaftaran.
- Persiapan dokumen.
- Persiapan fisik.
- Perlengkapan yang disarankan.
- Tips memilih paket.
- Pertanyaan yang sering ditanyakan.

Format:

- Artikel pendek.
- Checklist.
- Accordion.
- Bahasa sederhana.

### 11.8 FAQ

Kategori:

- Pendaftaran.
- Pembayaran.
- Dokumen.
- Keberangkatan.
- Fasilitas.
- Pembatalan.

### 11.9 Testimoni

Isi:

- Nama jamaah.
- Kota.
- Paket.
- Foto opsional.
- Isi testimoni.
- Tanggal.

### 11.10 Kontak

Isi:

- Nomor WhatsApp utama.
- Email.
- Alamat.
- Jam operasional.
- Embed peta.
- Form pesan singkat.

## 12. Area Admin

### 12.1 Login

Fitur:

- Email dan password.
- Session cookie httpOnly.
- Logout.
- Rate limit login.

### 12.2 Dashboard

Widget:

- Total leads baru.
- Total paket aktif.
- Jadwal terdekat.
- Paket paling diminati.
- Leads berdasarkan status.

### 12.3 Manajemen Paket

Field:

- Nama paket.
- Slug.
- Tipe paket.
- Deskripsi singkat.
- Harga mulai.
- Durasi hari.
- Kota keberangkatan.
- Maskapai.
- Hotel Makkah.
- Hotel Madinah.
- Fasilitas termasuk.
- Fasilitas tidak termasuk.
- Itinerary.
- Syarat pendaftaran.
- Status: draft, aktif, nonaktif.
- Gambar utama.

### 12.4 Manajemen Jadwal

Field:

- Paket.
- Tanggal berangkat.
- Tanggal pulang.
- Kuota total.
- Kuota tersedia.
- Status.
- Catatan admin.

### 12.5 Manajemen Leads

Status:

- Baru.
- Dihubungi.
- Konsultasi.
- Menunggu pembayaran.
- Terdaftar.
- Tidak lanjut.

Fitur:

- Filter status.
- Search nama/WhatsApp.
- Catatan admin.
- Tombol buka WhatsApp.

### 12.6 Manajemen Konten

Konten yang bisa dikelola:

- FAQ.
- Artikel panduan.
- Testimoni.
- Banner homepage.
- Kontak dan alamat.

## 13. Alur Pengguna

Alur konsultasi cepat:

1. User membuka homepage.
2. User melihat paket populer.
3. User membuka detail paket.
4. User klik "Konsultasi WhatsApp".
5. WhatsApp terbuka dengan pesan otomatis berisi nama paket.

Alur form lead:

1. User membuka paket.
2. User klik "Daftar/Konsultasi".
3. User mengisi form pendek.
4. Sistem menyimpan lead.
5. User melihat pesan sukses.
6. Admin melihat lead baru.
7. Admin menghubungi user.

Alur admin menambah paket:

1. Admin login.
2. Admin masuk menu Paket.
3. Admin klik tambah paket.
4. Admin mengisi data paket.
5. Admin menyimpan sebagai draft atau aktif.
6. Paket aktif muncul di website publik.

## 14. Database Schema

### 14.1 admins

```text
id                text primary key
name              text not null
email             text unique not null
password_hash     text not null
role              text not null default 'admin'
created_at        datetime not null
updated_at        datetime not null
```

### 14.2 packages

```text
id                text primary key
slug              text unique not null
name              text not null
type              text not null
short_description text not null
description       text
price_start       integer not null
duration_days     integer not null
departure_city    text
airline           text
makkah_hotel      text
madinah_hotel     text
included          text
excluded          text
requirements      text
main_image_url    text
status            text not null default 'draft'
created_at        datetime not null
updated_at        datetime not null
```

### 14.3 package_departures

```text
id                text primary key
package_id        text not null references packages(id)
departure_date    date not null
return_date       date
quota_total       integer not null
quota_available   integer not null
status            text not null default 'available'
notes             text
created_at        datetime not null
updated_at        datetime not null
```

### 14.4 package_itineraries

```text
id                text primary key
package_id        text not null references packages(id)
day_number        integer not null
title             text not null
description       text not null
created_at        datetime not null
updated_at        datetime not null
```

### 14.5 inquiries

```text
id                text primary key
name              text not null
whatsapp          text not null
city              text
people_count      integer not null default 1
package_id        text references packages(id)
preferred_month   text
message           text
status            text not null default 'new'
admin_notes       text
source            text
created_at        datetime not null
updated_at        datetime not null
```

### 14.6 testimonials

```text
id                text primary key
name              text not null
city              text
package_name      text
content           text not null
photo_url         text
rating            integer
is_featured       boolean not null default false
status            text not null default 'active'
created_at        datetime not null
updated_at        datetime not null
```

### 14.7 faqs

```text
id                text primary key
category          text not null
question          text not null
answer            text not null
sort_order        integer not null default 0
status            text not null default 'active'
created_at        datetime not null
updated_at        datetime not null
```

### 14.8 articles

```text
id                text primary key
slug              text unique not null
title             text not null
excerpt           text
content           text not null
cover_image_url   text
status            text not null default 'draft'
published_at      datetime
created_at        datetime not null
updated_at        datetime not null
```

### 14.9 settings

```text
key               text primary key
value             text not null
updated_at        datetime not null
```

Contoh settings:

- `site_name`
- `primary_whatsapp`
- `office_address`
- `office_email`
- `business_hours`
- `instagram_url`
- `map_embed_url`

## 15. API Endpoint

Public API:

```text
GET    /api/packages
GET    /api/packages/:slug
GET    /api/departures
GET    /api/faqs
GET    /api/testimonials
GET    /api/articles
GET    /api/articles/:slug
POST   /api/inquiries
GET    /api/settings/public
```

Admin API:

```text
POST   /api/admin/auth/login
POST   /api/admin/auth/logout
GET    /api/admin/me

GET    /api/admin/dashboard

GET    /api/admin/packages
POST   /api/admin/packages
GET    /api/admin/packages/:id
PUT    /api/admin/packages/:id
DELETE /api/admin/packages/:id

GET    /api/admin/departures
POST   /api/admin/departures
PUT    /api/admin/departures/:id
DELETE /api/admin/departures/:id

GET    /api/admin/inquiries
PUT    /api/admin/inquiries/:id/status
PUT    /api/admin/inquiries/:id/notes

GET    /api/admin/faqs
POST   /api/admin/faqs
PUT    /api/admin/faqs/:id
DELETE /api/admin/faqs/:id

GET    /api/admin/testimonials
POST   /api/admin/testimonials
PUT    /api/admin/testimonials/:id
DELETE /api/admin/testimonials/:id

GET    /api/admin/articles
POST   /api/admin/articles
PUT    /api/admin/articles/:id
DELETE /api/admin/articles/:id

GET    /api/admin/settings
PUT    /api/admin/settings
```

## 16. Validasi Data

Gunakan schema validation seperti Zod.

Aturan umum:

- String wajib tidak boleh hanya spasi.
- Slug harus lowercase, angka, dan tanda minus.
- Harga harus integer positif.
- Kuota tersedia tidak boleh lebih besar dari kuota total.
- Nomor WhatsApp dinormalisasi ke format internasional jika memungkinkan.
- Status hanya boleh dari enum yang ditentukan.
- Konten artikel dibatasi agar tidak memasukkan script berbahaya.

## 17. Keamanan

Wajib:

- Password admin di-hash dengan Argon2 atau bcrypt.
- Session cookie httpOnly, secure, sameSite lax/strict.
- Rate limit login dan submit form.
- Validasi input di server.
- Sanitasi output untuk konten rich text.
- Proteksi CSRF untuk form admin.
- Jangan menyimpan password plain text.
- Jangan membuka file upload langsung tanpa validasi.
- Backup database berkala.

Opsional versi lanjut:

- Two-factor authentication admin.
- Audit log admin.
- IP allowlist untuk dashboard.
- Cloud storage private bucket.

## 18. UI/UX Detail

### Header

- Desktop: logo kiri, navigasi tengah/kanan, CTA WhatsApp kanan.
- Mobile: logo kiri, menu icon kanan, CTA tetap terlihat di drawer.
- Header sticky boleh digunakan, tetapi tinggi tetap ringkas.

### Paket Card

Isi:

- Nama paket.
- Badge tipe paket.
- Harga mulai.
- Durasi.
- Jadwal terdekat.
- Kota keberangkatan.
- Tombol detail.

Interaksi:

- Card clickable.
- Tombol tetap jelas.
- Tidak terlalu banyak teks di card.

### Detail Paket

Gunakan layout:

- Kiri: detail utama.
- Kanan desktop: sticky summary dan CTA.
- Mobile: CTA sticky bawah.

### Form

Prinsip:

- Field sedikit.
- Label jelas.
- Error message dekat field.
- Tombol submit lebar penuh di mobile.
- Setelah sukses, beri pilihan chat WhatsApp.

### Admin

Prinsip:

- Layout dashboard sederhana.
- Tabel mudah dibaca.
- Tombol aksi konsisten.
- Gunakan status badge hitam/abu.
- Hindari modal terlalu banyak jika form panjang.

## 19. Komponen yang Dibutuhkan

Publik:

- SiteHeader.
- MobileNav.
- HeroSection.
- SectionHeader.
- PackageCard.
- DepartureList.
- TimelineItinerary.
- FeatureList.
- FaqAccordion.
- TestimonialCard.
- ContactPanel.
- InquiryForm.
- StickyCtaBar.
- Footer.

Admin:

- AdminLayout.
- AdminSidebar.
- DataTable.
- StatusBadge.
- PackageForm.
- DepartureForm.
- InquiryDetailPanel.
- RichTextEditor sederhana.
- ConfirmDialog.
- EmptyState.

## 20. Konten Awal yang Perlu Disiapkan

Data brand:

- Logo Do'a Ibu.
- Alamat kantor.
- Nomor WhatsApp.
- Email.
- Jam operasional.
- Profil singkat.
- Legalitas.

Data paket:

- Minimal 3 paket awal.
- Nama paket.
- Harga.
- Durasi.
- Hotel.
- Maskapai.
- Jadwal.
- Fasilitas.
- Itinerary.
- Syarat.

Media:

- Foto kantor.
- Foto dokumentasi jamaah.
- Foto pembimbing.
- Foto destinasi.
- Foto hotel jika tersedia dan punya izin pakai.

Konten legal:

- Kebijakan privasi.
- Syarat dan ketentuan.
- Kebijakan pembatalan/refund.
- Disclaimer informasi harga dan jadwal.

## 21. SEO

Target SEO:

- "travel umroh Do'a Ibu"
- "paket umroh murah"
- "paket umroh keluarga"
- "jadwal umroh"
- "travel umroh terpercaya"

Teknis SEO:

- Title unik per halaman.
- Meta description jelas.
- Open Graph image.
- Sitemap.xml.
- Robots.txt.
- URL ramah SEO.
- Breadcrumb.
- Schema.org untuk TravelAgency, FAQPage, Article, dan BreadcrumbList.
- Gambar punya alt text.
- Konten paket dapat diindeks.

Contoh URL:

```text
/
/paket
/paket/umroh-reguler-9-hari
/jadwal
/panduan
/panduan/persiapan-dokumen-umroh
/tentang-kami
/faq
/kontak
```

## 22. Performance Budget

Target:

- Lighthouse Performance minimal 90.
- First Contentful Paint di bawah 2 detik pada koneksi normal.
- Total JavaScript publik seminimal mungkin.
- Gambar hero maksimal 250 KB setelah optimasi.
- Lazy load gambar di bawah viewport.

Teknik:

- Gunakan Astro static rendering untuk halaman publik.
- Kompres gambar ke WebP/AVIF.
- Gunakan font self-host atau system font.
- Hindari library UI berat.
- Hindari carousel otomatis berat.
- Cache response API publik.

## 23. Accessibility

Wajib:

- Kontras teks cukup pada tema hitam putih.
- Semua input punya label.
- Tombol bisa diakses keyboard.
- Fokus keyboard terlihat.
- Alt text untuk gambar penting.
- Accordion FAQ bisa dibuka dengan keyboard.
- Jangan hanya mengandalkan warna untuk status.
- Ukuran tap target mobile minimal 44px.

## 24. Responsiveness

Breakpoint:

- Mobile: 360px sampai 767px.
- Tablet: 768px sampai 1023px.
- Desktop: 1024px ke atas.

Prioritas mobile:

- CTA WhatsApp mudah ditemukan.
- Paket card tidak terlalu tinggi.
- Detail paket tetap mudah discan.
- Form tidak terasa panjang.
- Navbar mobile sederhana.

## 25. Integrasi WhatsApp

Gunakan link:

```text
https://wa.me/62xxxxxxxxxxx?text=...
```

Contoh pesan otomatis:

```text
Assalamu'alaikum Do'a Ibu, saya ingin konsultasi tentang Paket Umroh Reguler 9 Hari.
```

Aturan:

- Nomor WhatsApp disimpan di settings.
- Pesan otomatis menyertakan nama paket jika dari detail paket.
- Dari form sukses, pesan otomatis menyertakan nama dan paket yang diminati.

## 26. Strategi Admin dan Operasional

Admin harian:

- Update jadwal keberangkatan.
- Cek leads baru.
- Update status leads.
- Update kuota paket.
- Tambah artikel panduan.
- Moderasi testimoni.

Owner:

- Cek ringkasan leads.
- Cek paket paling diminati.
- Cek tren bulan keberangkatan.

Backup:

- Backup database harian.
- Backup file upload mingguan.
- Simpan backup minimal 14 hari.

## 27. Testing

Unit test:

- Validasi form inquiry.
- Normalisasi nomor WhatsApp.
- Kalkulasi status kuota.
- Slug generator.

Integration test:

- Submit inquiry.
- Login admin.
- CRUD paket.
- CRUD jadwal.
- Update status lead.

E2E test:

- User membuka homepage.
- User membuka detail paket.
- User submit form konsultasi.
- Admin login dan melihat lead.

Manual QA:

- Cek mobile 360px.
- Cek tablet.
- Cek desktop.
- Cek tombol WhatsApp.
- Cek SEO title.
- Cek semua form error.
- Cek loading state.
- Cek empty state.

## 28. Deployment

Rekomendasi VPS:

- Ubuntu LTS.
- Nginx.
- Node.js LTS.
- PM2 atau systemd.
- SSL Let's Encrypt.
- SQLite database di folder non-public.
- Backup otomatis.

Flow deployment:

1. Build web Astro.
2. Build API Fastify.
3. Jalankan migrasi database.
4. Restart service API.
5. Serve static web via Nginx.
6. Proxy `/api` ke Fastify.
7. Cek health endpoint.

Endpoint health:

```text
GET /api/health
```

Response:

```json
{
  "status": "ok"
}
```

## 29. Environment Variable

```text
NODE_ENV=production
APP_URL=https://doaibu.example.com
API_URL=https://doaibu.example.com/api
DATABASE_URL=file:./data/doa_ibu.sqlite
SESSION_SECRET=change-this-secret
ADMIN_SEED_EMAIL=admin@example.com
ADMIN_SEED_PASSWORD=change-this-password
UPLOAD_DIR=./uploads
PUBLIC_WHATSAPP_NUMBER=62xxxxxxxxxxx
```

## 30. Roadmap Pengerjaan

### Minggu 1: Fondasi

- Setup project Astro.
- Setup project Fastify.
- Setup Tailwind.
- Setup database dan migration.
- Buat layout publik.
- Buat design system dasar.

### Minggu 2: Halaman Publik

- Homepage.
- Daftar paket.
- Detail paket.
- Jadwal.
- FAQ.
- Kontak.
- Form inquiry.

### Minggu 3: Admin

- Login admin.
- Dashboard.
- CRUD paket.
- CRUD jadwal.
- Manajemen inquiry.
- Settings kontak.

### Minggu 4: Polish dan Launch

- SEO.
- Optimasi gambar.
- Testing.
- Accessibility check.
- Deployment.
- Backup setup.
- Dokumentasi penggunaan admin.

## 31. Acceptance Criteria MVP

Website publik:

- User bisa melihat homepage.
- User bisa melihat daftar paket.
- User bisa membuka detail paket.
- User bisa melihat jadwal.
- User bisa submit form konsultasi.
- User bisa klik WhatsApp dari semua CTA utama.
- User bisa membaca FAQ dan kontak.

Admin:

- Admin bisa login dan logout.
- Admin bisa membuat, mengubah, dan menonaktifkan paket.
- Admin bisa membuat dan mengubah jadwal.
- Admin bisa melihat inquiry masuk.
- Admin bisa mengubah status inquiry.
- Admin bisa mengubah nomor WhatsApp utama.

Kualitas:

- Tampilan konsisten hitam putih.
- Responsif di mobile.
- Tidak ada teks yang bertabrakan.
- Form memiliki validasi.
- Data sensitif tidak terbuka publik.
- Website tetap bisa digunakan jika gambar gagal dimuat.

## 32. Risiko dan Mitigasi

Risiko: informasi paket cepat berubah.

- Mitigasi: admin panel harus mudah mengubah jadwal, harga, dan kuota.

Risiko: data legalitas belum lengkap.

- Mitigasi: siapkan section legalitas sebagai placeholder, isi hanya dengan data valid.

Risiko: calon jamaah bingung memilih paket.

- Mitigasi: tampilkan paket populer, filter sederhana, dan CTA konsultasi.

Risiko: backend terlalu kompleks.

- Mitigasi: MVP hanya menyimpan paket, jadwal, inquiry, FAQ, testimoni, artikel, dan settings.

Risiko: website berat karena gambar.

- Mitigasi: optimasi gambar ke WebP/AVIF dan lazy load.

Risiko: spam form.

- Mitigasi: rate limit, honeypot field, dan validasi server.

## 33. Checklist Sebelum Implementasi

- Tentukan apakah proyek dibuat di folder baru atau mengganti proyek lama.
- Siapkan logo Do'a Ibu.
- Siapkan nomor WhatsApp utama.
- Siapkan minimal 3 data paket.
- Siapkan alamat kantor.
- Siapkan legalitas yang valid.
- Tentukan domain.
- Tentukan apakah pakai VPS atau serverless.
- Tentukan apakah admin perlu upload gambar.

## 34. Checklist Sebelum Launch

- Semua link navigasi benar.
- Semua tombol WhatsApp benar.
- Form inquiry tersimpan di database.
- Admin bisa login.
- Paket aktif tampil di publik.
- Paket draft tidak tampil di publik.
- Jadwal penuh tidak bisa ditampilkan sebagai tersedia.
- Meta title dan description sudah diisi.
- Sitemap tersedia.
- SSL aktif.
- Backup database aktif.
- Halaman kebijakan privasi tersedia.
- Informasi legalitas sudah diverifikasi.

## 35. Catatan Implementasi Lanjutan

Jika setelah MVP ingin dibuat lebih kuat, prioritas berikutnya:

- Pendaftaran jamaah lengkap.
- Upload dokumen dengan storage private.
- Invoice dan bukti pembayaran.
- Integrasi payment gateway.
- Reminder keberangkatan.
- WhatsApp Business API.
- Export data jamaah ke Excel.
- Multi-role admin.
- Multi-cabang.
- Sistem komisi agen/reseller.

## 36. Kesimpulan

Website Do'a Ibu sebaiknya dibangun sebagai website informasi dan lead generation yang ringan terlebih dahulu. Fokus awal bukan pembayaran online atau fitur kompleks, tetapi kejelasan paket, kemudahan konsultasi, dan admin panel sederhana. Dengan tema hitam putih, desain harus terasa bersih, tenang, dan mudah dipercaya. Stack Astro + Fastify + SQLite cukup untuk memulai dengan cepat, ringan, dan tetap fleksibel untuk dikembangkan ke sistem yang lebih lengkap.
