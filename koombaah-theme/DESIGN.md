# DESIGN.md - Koombaah

Panduan visual untuk tema WordPress Koombaah. Semua nilai di sini sudah ada di `theme.json` dan `style.css`. Kalau mengubah nilai, ubah di kedua tempat itu juga, lalu perbarui dokumen ini.

## 1. Karakter Visual

Koombaah adalah **mitra operasional usaha laundry kiloan**: pemasok chemical cleaning sekaligus penyedia sistem pencatatan (order, transaksi, keuangan, karyawan).

Tampilan harus terasa:
- **Bersih dan segar**, seperti hasil cucian: latar putih, banyak ruang kosong, aksen biru air.
- **Bisa dipercaya**: rapi, konsisten, tanpa efek berlebihan.
- **Mudah dipahami pemilik usaha**, bukan orang teknis. Bahasa sederhana, angka jelas.

Pengguna utama adalah pemilik laundry yang sering membuka situs dari **HP**. Rancang untuk layar kecil dulu.

## 2. Palet Warna

| Peran | Slug / variabel | Warna | Pemakaian |
|---|---|---|---|
| Latar | `base` | `#FFFFFF` | Latar halaman, kartu |
| Permukaan | `surface` | `#F2F9FE` | Latar hero, bagian yang perlu dibedakan, hover baris tabel |
| Tinta | `contrast` | `#1A1A1A` | Teks utama, judul, teks di atas tombol biru |
| Biru Koombaah | `primary` | `#02A3FE` | Latar tombol utama, aksen |
| Biru Tua | `primary-dark` | `#0077B8` | Link, garis tombol outline, outline fokus |
| Teks Sekunder | `muted` | `#5B6670` | Label, tanggal, keterangan, garis kolom isian |
| Garis | `--wp--custom--color--line` | `#DCE6ED` | Border kartu, pemisah header/footer, garis tabel |
| Hover tombol | `--wp--custom--color--hover` | `#0094E8` | Latar tombol utama saat hover |
| Tint | `--wp--custom--color--tint` | `#E6F5FF` | Sorotan ringan |

**Warna status** (selalu berpasangan: teks + latar):

| Status | Teks | Latar |
|---|---|---|
| Sukses | `#067647` | `#ECFDF3` |
| Peringatan | `#93370D` | `#FFFAEB` |
| Bahaya | `#B42318` | `#FEF3F2` |

**Kontras (WCAG AA, minimal 4.5:1 untuk teks biasa):**
- Tinta di atas Biru Koombaah: 6.36:1 ✅
- **Putih di atas Biru Koombaah: 2.74:1 ❌**. Teks di tombol biru harus Tinta, bukan putih.
- Biru Tua di atas putih: 4.85:1 ✅. Karena itu link memakai Biru Tua, bukan Biru Koombaah.
- Teks Sekunder di atas putih: 5.87:1 ✅
- Ketiga pasangan warna status: di atas 5:1 ✅

## 3. Tipografi

Satu keluarga font: **Inter** (variable, 100–900), disimpan lokal di `assets/fonts/`. Tidak memuat font dari Google Fonts.

| Peran | Slug ukuran | Ukuran | Ketebalan |
|---|---|---|---|
| Hero, H1, angka KPI | `xx-large` | 32px | 600 (KPI 700) |
| Judul halaman, H2 | `x-large` | 24–28px (fluid) | 600 |
| Lead, H3 | `large` | 20px | 600 untuk judul |
| Isi | `medium` | 16px | 400 |
| Label, tanggal, lencana | `small` | 14px | 400–600 |

- Tinggi baris: isi 1.6, judul 1.25.
- Angka (harga, jumlah, KPI) memakai `font-variant-numeric: tabular-nums` supaya digitnya sejajar. Gunakan class `.koombaah-kpi`.
- Format angka Indonesia: `Rp 125.000`, `1.250 kg`, `12,5%`.

## 4. Komponen

**Tombol**
- Utama: latar `primary`, teks `contrast`, radius 12px, padding 12px × 24px, tinggi minimal 48px, tebal 600. Saat hover, latar berubah ke `#0094E8`.
- Sekunder: style *Outline*, garis 2px `primary-dark`, teks `primary-dark`. Saat hover, latar berubah ke `surface`.
- Maksimal satu tombol utama per bagian.

**Kartu** (`.koombaah-card`): latar `base`, border 1px `line`, radius 16px, padding 20px. Tanpa bayangan.

**Hero** (`.koombaah-hero`): latar `surface`, border 1px `line`, radius 16px. Padding 48px × 32px di HP, 72px × 48px mulai 782px.

**Kolom isian**: tinggi minimal 48px, border 1px `muted`, radius 8px. Selalu ada `<label>` yang terlihat; placeholder bukan pengganti label.

**Tabel**: tanpa garis vertikal, hanya garis bawah 1px `line` per baris. Judul kolom memakai `muted`, 14px, tebal 600. Saat hover, baris berubah ke `surface`.

**Lencana status** (`.koombaah-badge--success|warning|danger`): bentuk pil, 14px, tebal 600.

**Peringatan** (`.koombaah-alert`): latar `danger-bg`, teks `danger`, garis kiri 4px `danger`, radius 8px.

**Header**: judul situs di kiri, navigasi di kanan, garis bawah 1px `line`. **Footer**: teks kecil di tengah, garis atas 1px `line`.

## 5. Tata Letak dan Jarak

- Lebar konten: **720px** untuk teks bacaan, **1140px** untuk bagian lebar (`alignwide`), seperti hero dan baris kartu.
- Padding kiri-kanan halaman: 24px.
- Jarak memakai kelipatan **8px**: 8, 16, 24, 32, 48, 72.
- Jarak antar-bagian halaman: 48px (`.koombaah-section`).
- Kartu fitur: 3 kolom di desktop, bertumpuk satu kolom di HP (perilaku bawaan blok Columns).
- Titik pecah utama: **782px** (sama dengan WordPress).
- Radius: kartu 16px, tombol 12px, kolom isian 8px. Jangan menambah nilai radius lain.

## 6. Aksesibilitas

- Fokus keyboard selalu terlihat: outline 3px `primary-dark`, jarak 2px. Jangan menghapus `:focus-visible`.
- Target sentuh minimal 48px untuk tombol dan kolom isian.
- Status tidak boleh hanya dibedakan dengan warna. Sertakan teks ("Lunas", "Tertunda") atau ikon.
- Satu `<h1>` per halaman, dan tingkat judul tidak boleh dilompati.

## 7. Gaya Bahasa

- Bahasa Indonesia baku tapi ramah. Sapa pengguna dengan "Anda".
- Sebut manfaat untuk usaha, bukan fitur teknis: "Untung terlihat" lebih baik daripada "Modul laporan keuangan".
- Tombol berupa kata kerja yang jelas: "Daftar Jadi Mitra", "Lihat Produk". Hindari "Klik di sini" atau "Submit".

## 8. Lakukan dan Hindari

- ✅ **Lakukan:** pakai warna dari palet (slug), bukan kode hex langsung di blok.
- ✅ **Lakukan:** pakai pattern `koombaah/hero` dan `koombaah/tiga-nilai` sebagai titik awal bagian baru.
- ✅ **Lakukan:** foto atau ilustrasi yang menampilkan laundry nyata: mesin cuci, tumpukan pakaian bersih, pemilik usaha.
- ❌ **Hindari:** teks putih di atas Biru Koombaah (kontras tidak cukup).
- ❌ **Hindari:** dark mode, gradien mencolok, bayangan tebal, atau warna di luar palet.
- ❌ **Hindari:** font tambahan selain Inter.
- ❌ **Hindari:** ikon generik bisnis/teknologi. Lebih baik ikon yang dekat dengan laundry: tetes air, botol chemical, keranjang, struk/nota.
