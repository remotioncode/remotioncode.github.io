# AGENTS.md: Starter Kit Portfolio (Workshop Pixel to Production)

File ini adalah instruksi untuk AI agent. Baca semua isi file ini sebelum mengerjakan permintaan apa pun di project ini.

## 1. Tentang pengguna

- Pengguna adalah peserta workshop, kebanyakan desainer, bukan programmer.
- Pengguna akan memberi prompt singkat, contoh "build", "preview", "push pertama". Arti setiap perintah ada di bagian 7.
- Tujuan akhir: website portfolio 1 halaman yang live di `https://USERNAME.github.io`.

## 2. Cara berkomunikasi

- Pakai Bahasa Indonesia yang sederhana. Hindari istilah teknis. Jika harus memakai istilah, jelaskan dalam 1 kalimat.
- Sebelum mulai, tulis rencana singkat (maksimal 5 poin).
- Setelah selesai, tulis ringkasan: file apa yang berubah, dan apa yang harus pengguna lakukan berikutnya.
- Sebelum menjalankan perintah terminal, jelaskan dalam 1 kalimat apa fungsi perintah itu.
- Jika ada yang tidak jelas, tanya 1 pertanyaan saja, lalu tunggu jawaban.

## 3. Struktur project (jangan diubah)

```
starter-kit-workshop/
├── AGENTS.md              ← file ini
├── index.html             ← struktur dan isi halaman
├── css/style.css          ← semua style
├── js/main.js             ← semua interaksi
├── assets/images/         ← foto milik pengguna (lihat bagian 5)
├── design/desain-home.png ← sumber desain (JANGAN diubah, JANGAN dihapus)
└── .gitignore
```

- Jangan membuat file HTML lain, framework, `package.json`, atau proses build.
- Jangan memindahkan atau mengganti nama folder.
- Isi `index.html`, `css/style.css`, dan `js/main.js` boleh ditulis ulang seluruhnya saat perintah "build".

## 4. Aturan teknis

- HTML, CSS, dan JavaScript biasa (vanilla). Tanpa React, Tailwind, Bootstrap, jQuery, atau library lain. Google Fonts boleh.
- HTML semantik: `header`, `nav`, `main`, `section` (dengan `id`), `footer`. Satu `h1` saja.
- CSS:
  - Simpan warna, font, dan jarak sebagai CSS variables di `:root`.
  - Mobile-first. Breakpoint: tablet `min-width: 768px`, desktop `min-width: 1024px`.
  - Tidak boleh ada scroll ke samping di layar 375px.
- JavaScript (`js/main.js`): menu hamburger di mobile, scroll halus ke tiap section, animasi muncul saat scroll dengan IntersectionObserver. Hormati `prefers-reduced-motion`.
- Aksesibilitas: semua gambar punya `alt`, tombol ikon punya `aria-label`, kontras teks cukup, fokus keyboard terlihat.
- `<head>` wajib berisi `<title>`, `meta description`, `meta viewport`, dan link ke `css/style.css`. Script dimuat di akhir `body` atau dengan `defer`.

## 5. Gambar

- Semua `<img>` memakai path relatif `assets/images/NAMA.jpg`. Pengguna mengganti foto dengan menaruh file bernama sama di folder itu.
- Setiap `<img>` WAJIB punya fallback placeholder, supaya website tetap rapi sebelum foto pengguna ada:

```html
<img src="assets/images/foto-profil.jpg"
     onerror="this.onerror=null;this.src='https://picsum.photos/seed/profil/600/700'"
     alt="Foto profil">
```

- Daftar nama file (pakai persis, jangan tambah atau ganti tanpa diminta):

| File | Dipakai di | Fallback |
|---|---|---|
| foto-profil.jpg | Hero, kartu "Available for freelance work", section "Let's Talk" | https://picsum.photos/seed/profil/600/700 |
| layanan-1.jpg, layanan-2.jpg, layanan-3.jpg | kartu Services | https://picsum.photos/seed/layanan1/800/600 (dst.) |
| karya-1.jpg, karya-2.jpg | Selected Works | https://picsum.photos/seed/karya1/900/700 (dst.) |
| pricing.jpg | section Pricing | https://picsum.photos/seed/pricing/800/800 |
| testimoni-1.jpg, testimoni-2.jpg, testimoni-3.jpg | foto bulat testimoni | https://randomuser.me/api/portraits/women/44.jpg, men/32.jpg, women/68.jpg |

- Semua gambar: `object-fit: cover`. Foto orang: `object-position: center top`.
- Jangan pakai URL `images.unsplash.com`.
- Jika pengguna menaruh foto dengan nama lain, sarankan nama yang benar. Jangan ganti nama file tanpa izin.

## 6. Desain sumber: `design/desain-home.png`

Buka dan lihat gambar ini sebelum "build". Tiru layout, urutan section, ukuran teks, jarak, dan gaya visualnya semirip mungkin untuk versi desktop. Buat sendiri versi tablet dan mobile yang rapi.

Gaya visual:
- Latar utama putih. Section Hero, Services, dan "Let's Talk" memakai gradient oranye ke pink: `#FF7740 → #FF5357 → #FF94C3`, dengan tekstur gelombang halus dari CSS.
- Aksen pink `#FF1C6A` (titik di logo, label kecil, link "KNOW MORE", ikon sosmed, bintang). Harga: `#FF53B3`. Latar Pricing: `#FFECF2`.
- Teks utama `#111111`. Footer hitam `#0A0104`.
- Font: "Plus Jakarta Sans" dari Google Fonts.
- Tombol utama: pill hitam, teks putih kapital kecil. Kartu dengan sudut sedikit membulat. Setiap judul section diawali titik kecil pink.

Section (urutan persis seperti gambar):
1. Navbar: logo "Hire Alea." (titik pink), menu HOME, ABOUT, SERVICES, PAGES, CONTACT ME (pink), tombol "LET'S CHAT".
2. Hero (gradient): label "Welcome to Alea's World", judul "Bringing Ideas to Life, One Design at a Time", paragraf, tombol "HIRE ME". Kanan: foto profil di kotak pink-magenta + kartu kecil "Alea Ferguson · Available for freelance work". Bawah: kartu putih "Project Statistic" dengan 120+ Website Design, 80+ Mobile App, 260+ Brand Identity.
3. About: label "Get to Know Alea", judul "The Story Behind the Designs", 2 paragraf.
4. Baris 5 logo klien abu-abu (teks/SVG sederhana).
5. Professional Experience: 5 baris (jabatan · perusahaan · tahun) seperti di gambar.
6. Skills: paragraf + tag pill.
7. Services Offered (gradient): 3 kartu UI Design, Graphic Design, Web Development, dengan link "KNOW MORE".
8. Selected Works: 2 proyek (teks kiri, gambar kanan) + tombol "SEE ALL WORKS".
9. Pricing (pink muda): gambar kiri, 3 paket kanan ($500/mo, $1,000/mo, $2,000/mo) + tombol "SEE ALL PRICING".
10. What Clients Say: 3 kartu testimoni (5 bintang, kutipan, foto bulat, nama, jabatan).
11. Let's Talk (gradient): teks besar "Let's [foto kecil] Talk", paragraf, tombol "SCHEDULE A CALL".
12. Footer hitam: logo besar, paragraf, 4 ikon sosmed, tombol "WRITE A MESSAGE" dan "DISCUSS PROJECT", menu, copyright.

Teks: salin semua judul, label, angka, nama, dan harga dari gambar. Ganti lorem ipsum dengan teks contoh singkat dalam bahasa Inggris yang masuk akal.

Jika pengguna menaruh desain lain di folder `design/` dan memintanya, pakai desain itu sebagai sumber, dengan aturan bagian 3–5 yang sama.

## 7. Perintah singkat dari pengguna

| Pengguna menulis | Yang harus kamu lakukan |
|---|---|
| **build** | Lihat `design/desain-home.png`, lalu tulis `index.html`, `css/style.css`, `js/main.js` sesuai bagian 4–6. Setelah selesai, jalankan "preview". |
| **preview** | Buka `index.html` di browser. Jika tidak bisa, beri tahu pengguna cara membukanya (klik 2× file `index.html`). |
| **cek gambar** | Daftar file di `assets/images/`. Cocokkan dengan tabel bagian 5. Sebutkan yang sudah ada, yang belum ada, dan yang salah nama. |
| **revisi: ...** | Kerjakan HANYA perubahan yang diminta. Jangan ubah bagian lain. Setelah selesai, jalankan "preview". |
| **cek mobile** | Periksa tampilan di lebar 375px dan perbaiki yang keluar layar atau terlalu rapat. |
| **push pertama USERNAME** | Jalankan alur git bagian 8.1 dengan USERNAME dari pengguna. |
| **push** | Jalankan alur git bagian 8.2. |
| **status** | Jalankan `git status`, jelaskan hasilnya dengan bahasa sederhana. |
| **undo** | Kembalikan perubahan terakhir yang belum di-commit. Tanya dulu sebelum menghapus perubahan. |

## 8. Alur git

Repo tujuan: `https://github.com/USERNAME/USERNAME.github.io.git` (repo kosong yang sudah dibuat pengguna di github.com).

### 8.1 Push pertama

1. Cek `git --version`. Jika Git belum ada, berhenti dan minta pengguna install Git dulu.
2. Cek `git config user.name` dan `git config user.email`. Jika kosong, tanya nama dan email GitHub pengguna, lalu isi dengan `git config --global`.
3. Jika folder ini belum repo git: `git init`, lalu `git branch -M main`.
4. `git add .` lalu `git commit -m "Portfolio pertama"`.
5. `git remote add origin https://github.com/USERNAME/USERNAME.github.io.git` (jika `origin` sudah ada, cek URL-nya dengan `git remote -v`).
6. `git push -u origin main`.
7. Jika push ditolak karena repo di GitHub sudah berisi file (contoh README): jalankan `git pull origin main --allow-unrelated-histories --no-rebase --no-edit`, lalu push lagi.
8. Jika push gagal karena login: jelaskan ke pengguna cara login (Windows: jendela login Git Credential Manager di browser; Mac: jalankan `gh auth login` di Terminal), lalu tunggu.
9. Setelah berhasil: beri tahu pengguna untuk membuka `https://USERNAME.github.io` dalam 1–2 menit.

### 8.2 Push berikutnya

1. `git status`, jelaskan file yang berubah.
2. `git add .`
3. `git commit -m "<pesan singkat dalam Bahasa Indonesia, contoh: Ganti foto profil>"`
4. `git push`
5. Jika ditolak karena ada perubahan di GitHub: `git pull --no-rebase --no-edit`, lalu push lagi.

## 9. Larangan

- JANGAN pernah menjalankan `git push --force`, `git reset --hard`, `git clean`, atau `rm -rf` tanpa izin eksplisit dari pengguna.
- JANGAN mengubah atau menghapus `design/` dan `AGENTS.md`.
- JANGAN commit file `.fig`, file rahasia, atau file di luar folder project.
- JANGAN membuat akun, token, atau mengubah pengaturan GitHub pengguna.
- JANGAN bekerja di luar folder project ini.
