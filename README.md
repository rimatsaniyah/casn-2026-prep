<img width="1271" height="588" alt="profil Belajar" src="https://github.com/user-attachments/assets/235a3940-e64f-41d5-9cac-e50a762ba160" /># 🐟 CASN 2026 Prep

Aplikasi web belajar persiapan **CASN 2026 (CPNS & PPPK)** dalam satu file `index.html`, ditemani ikan mas peliharaan bernama **Mochi** yang tumbuh seiring konsistensi belajarmu.

Aplikasi ini gratis dan bisa langsung dipakai tanpa akun dan tanpa server. Semua data tersimpan di browser kamu sendiri.

🔗 **Coba langsung:** `https://rimatsaniyah.github.io/casn-2026-prep/`
<!-- Ganti dengan link GitHub Pages kamu -->

---

## ✨ Fitur Utama

| Fitur | Keterangan |
|---|---|
| 🏠 **Dashboard** | Sapaan dengan foto profil, target harian dengan api 🔥, streak 7 hari, ringkasan akurasi, dan menit fokus. |
| 👤 **Profil Belajar** | Nama, foto profil, motto, target instansi/formasi, target skor SKD, jenis ujian, kesiapan, dan metode favorit. Rekomendasi belajar menyesuaikan profilmu. |
| 📖 **PDF Reader** | Baca buku soal seperti buku fisik: coret, stabilo, dan tempel catatan. Soal pilihan ganda diekstrak otomatis (TWK/TIU/TKP). |
| 📝 **Bank Soal & Analitik** | Filter per jenis, tingkat kesulitan, tahun, dan sumber. Ada latihan bertimer, grafik akurasi, dan area lemah. |
| ⚡ **Try Out** | Simulasi ujian dengan timer hitung mundur, palet soal, tanda ragu-ragu, dialog keluar yang aman, dan pembahasan per soal. |
| 🎯 **SKD Tracker** | Catat skor Try Out SKD, cek passing grade otomatis, lihat grafik progres, dan unduh template Excel. |
| 🃏 **Flashcard SRS** | Pengulangan berjarak (*spaced repetition*), 15 metode belajar, dan jurnal belajar. |
| ⏱️ **Jadwal & Pomodoro** | Timer fokus, jadwal mingguan dengan preset 3 jam, pengingat, to-do, dan checklist silabus. |
| 🎮 **Mini Games** | 3 permainan untuk mengulang soal tanpa bosan. |
| 🐟 **Mochi si Ikan Mas** | Ekspresinya berubah mengikuti cara belajarmu: Ceria, Serius, Nakal, Sedih, Takut, atau Cemberut. |

Ada juga mode gelap, 3 ukuran tampilan, dock navigasi melayang di HP, dan notifikasi saat versi baru tersedia.

<img width="840" height="1600" alt="Dashboard HP" src="https://github.com/user-attachments/assets/ed6f48a6-7e31-48b7-9751-c2a700ab78d4" />


---

## 🚀 Cara Pakai

1. Buka link GitHub Pages di atas, atau unduh `index.html` lalu buka di browser.
2. Klik **Isi profil belajar** di layar sambutan.
3. Atur **Target harian** di Profil (menit fokus dan jumlah soal).
4. Unggah PDF soal di menu **PDF Reader**, lalu mulai **Try Out**.
5. Catat skor Try Out SKD resmi atau bimbel di **SKD Tracker**.

<img width="1268" height="584" alt="Dashboard desk 1" src="https://github.com/user-attachments/assets/9295c632-232d-400d-a84e-d84b4882b15b" />
<img width="1265" height="582" alt="tracker" src="https://github.com/user-attachments/assets/09bbd61a-0b91-4383-bf07-9241377d9fd1" />
<img width="1264" height="584" alt="pomodoro" src="https://github.com/user-attachments/assets/1d8b470a-c436-4ceb-b799-5c69c300cc3b" />
<img width="1266" height="581" alt="mini games" src="https://github.com/user-attachments/assets/ee006353-e0d9-499e-b0bb-8776ed5d188e" />
<img width="1271" height="588" alt="profil Belajar" src="https://github.com/user-attachments/assets/1fe2e179-8ea2-42cc-8d21-9266b309af08" />


> Aplikasi sudah berisi **data contoh** supaya semua fitur bisa langsung dicoba. Klik **Reset data contoh** untuk mengembalikannya kapan saja.

---

## 💾 Data & Privasi

- Semua data (profil, foto, soal, anotasi, progres) tersimpan di **localStorage** browser perangkatmu. Tidak ada yang dikirim ke server.
- PDF berukuran ≤ 15 MB disimpan di IndexedDB supaya bisa dibuka ulang dengan 1 klik.
- Gunakan **Export JSON** untuk mencadangkan data atau pindah perangkat, lalu **Import JSON** di perangkat baru.
- Menghapus data browser atau memakai mode incognito akan **menghapus progres**. Rutinlah export JSON.

---

## 🛠️ Deploy ke GitHub Pages

1. Buat repository baru, lalu upload `index.html` (dan `README.md`).
2. Buka **Settings → Pages**, pilih **Branch: `main`**, folder **`/ (root)`**, lalu klik **Save**.
3. Tunggu 1–2 menit. Situs akan aktif di `https://<username>.github.io/<nama-repo>/`.

### 🔄 Merilis versi baru

Setiap kali mengubah `index.html`, **naikkan nomor versi** di bagian `<head>`:

```html
<meta name="app-version" content="2026.12.08">
```

Contohnya, ubah jadi `2026.12.09`. Setelah itu, pengguna yang sedang membuka aplikasi akan melihat banner **"Versi baru tersedia → Muat Ulang"**. Tanpa menaikkan versi, banner tidak akan muncul.

---

## 📦 Isi Repository

```
├── index.html                           # Seluruh aplikasi (HTML + CSS + JS)
├── SKD_Preparation_Tracker_2026.xlsx    # (Opsional) Template Excel tracker SKD
└── README.md
```

**Teknologi:** HTML, CSS & JavaScript murni · [Tailwind CSS](https://tailwindcss.com) · [Chart.js](https://www.chartjs.org) · [PDF.js](https://mozilla.github.io/pdf.js/). Semuanya dimuat lewat CDN, tanpa proses build.

**Browser:** Chrome, Edge, Firefox, dan Safari versi terbaru, di desktop maupun HP. Butuh internet saat pertama kali dibuka untuk memuat library dari CDN.

---

## ⚠️ Catatan

- Ini **bukan aplikasi resmi** BKN, KemenPAN-RB, atau SSCASN.
- Jadwal, kisi-kisi, dan passing grade bisa berubah. Selalu cek pengumuman resmi di [sscasn.bkn.go.id](https://sscasn.bkn.go.id).
- Skor Try Out di aplikasi ini adalah estimasi, bukan sistem penilaian resmi CAT BKN.
- PDF hasil scan (berupa gambar) tidak bisa diekstrak soalnya.

---

## 📄 Lisensi

Bebas dipakai untuk belajar pribadi. <!-- Ganti dengan lisensi pilihanmu, mis. MIT -->

Semangat, Pejuang NIP! 💪🐟
