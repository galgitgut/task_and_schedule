# Jadwal Malika Kean🐾

Aplikasi jadwal harian + poin + hadiah untuk anak SD. Tema hewan lucu.
- **Untuk:** 1 keluarga (2 ortu + beberapa anak), HP masing-masing
- **Backend:** Firebase Firestore + Anonymous Auth
- **Offline:** Ya (cache otomatis), sync saat online
- **Hosting:** GitHub Pages (gratis)

## File yang dibutuhkan
- `index.html` — aplikasi lengkap
- `firestore.rules` — aturan keamanan Firestore
- `README.md` — dokumen ini

## Setup Firebase (sekali saja)

1. **Buat project:** https://console.firebase.google.com → Add project → disable Analytics → Create.
2. **Daftarkan Web App:** klik ikon `</>` di overview → nickname bebas → **jangan** aktifkan Hosting → Register app → **salin `firebaseConfig`**.
3. **Aktifkan Anonymous Auth:** Build → Authentication → Get started → Sign-in method → Anonymous → Enable → Save.
4. **Aktifkan Firestore:** Build → Firestore Database → Create database → **Location: asia-southeast2 (Jakarta)** → **Production mode** → Create. (Lokasi permanen, tidak bisa diubah.)
5. **Pasang Rules:** Firestore → tab Rules → hapus semua → paste isi `firestore.rules` → **Publish**.

## Isi `firebaseConfig` ke `index.html`

Cari di bagian atas `<script type="module">`:

```js
const firebaseConfig = {
  apiKey: "GANTI",
  authDomain: "GANTI.firebaseapp.com",
  projectId: "GANTI",
  storageBucket: "GANTI.appspot.com",
  messagingSenderId: "GANTI",
  appId: "GANTI"
};
## Pembaruan v2.1 (Nov 2026)
- **Poin manual:** tab Anak → tombol **±** → Bonus atau Kurangi poin, dengan alasan yang terlihat oleh anak. Poin tidak bisa dikurangi sampai di bawah 0.
- **Tugas berulang:** saat menambah atau mengedit tugas, isi "Boleh dikerjakan berapa kali sehari" (1–10). Tugas lama tetap 1 kali.
- **Mode gelap:** tombol 🌙/☀️ di pojok atas, atau tab Lain → Tampilan (Terang / Gelap / Ikuti HP). Disimpan per HP.
- **Rekap mingguan:** tab 📊 Rekap untuk orang tua (bisa mundur ke minggu sebelumnya). Anak bisa melihat ringkasan minggu ini di tab Poin.
- Firestore Rules tidak perlu diubah.

## Pembaruan v2.2 (Nov 2026)
- **Refresh tidak lagi kembali ke halaman awal:** app melanjutkan ke halaman dan tab terakhir (orang tua atau anak).
- **Kembali ke halaman awal otomatis** bila app tidak disentuh selama 5 menit (baik saat terbuka maupun ditinggal). Lamanya bisa diubah di `IDLE_MS` dalam `index.html`.
- **Tombol kembali (back) HP:** menutup jendela yang sedang terbuka, atau kembali ke layar sebelumnya. Di layar utama muncul "Yakin mau keluar?"; tekan kembali sekali lagi untuk benar-benar keluar.

## Pembaruan v2.3
- Harga hadiah bisa sampai 6 digit (maks 999.999 poin), dan angka besar ditampilkan dengan titik ribuan (250.000).

## Pembaruan v2.4 (Nov 2026)
- **Hari Ini lebih hidup:** jadwal tampil sebagai kartu. Kegiatan yang sedang berlangsung disorot ("Sekarang"), yang sudah lewat dibuat redup, dan ada hitung mundur ke kegiatan berikutnya ("25 menit lagi: Mengaji"). Tampilan diperbarui otomatis tiap 30 detik.
- **Tugas di jadwal:** saat menambah atau mengedit tugas, isi "Jam muncul di Hari Ini" (opsional). Tugas tampil di jadwal Hari Ini pada jam tersebut dengan tombol **Selesai**. Tugas tanpa jam tampil di bagian "Tugas Hari Ini".
- **Setujui Semua:** di tab Setujui, satu tombol menyetujui semua tugas yang menunggu (muncul jika ada 2 atau lebih).
- **Streak 🔥 dan 14 lencana hewan 🏅:** streak bertambah setiap hari yang punya minimal 1 tugas disetujui. Lencana terbuka berdasarkan jumlah tugas, streak terpanjang, total poin, tukar hadiah pertama, dan misi keluarga. Ada di tab Poin, dan anak mendapat notifikasi saat membuka lencana baru.
- **Target tabungan 🎯:** anak memilih hadiah impian di tab Hadiah ("Jadikan target"), lalu muncul progress bar beserta perkiraan hari. Orang tua juga bisa memasangnya lewat tab Anak → ✎.
- **Misi keluarga 🤝:** tab Hadiah (orang tua) → Buat Misi. Isinya target poin bersama untuk semua anak. Semua poin tugas dan bonus sejak misi dimulai ikut dihitung, **tanpa mengurangi saldo**. Setelah tercapai, orang tua menekan "Tandai Selesai".
- Data baru disimpan sebagai field di dokumen yang sudah ada: `tasks.time`, `children.goalRewardId`, `families.mission`, dan `families.missionHistory`. Tidak ada koleksi baru.
- **Catatan Rules:** jika Firestore Rules melarang HP anak mengubah dokumen `children`, anak tidak bisa memilih target sendiri. App akan menampilkan pesan agar orang tua yang memasangnya.

## Pembaruan v2.5 (Nov 2026)
- **Tugas berjam menempel di jadwal:** di Hari Ini, tugas yang punya jam tampil sebagai label kecil di dalam kartu kegiatan yang berlangsung pada jam itu (misalnya "Rapikan tempat tidur" 06:10 menempel di "Mandi & sarapan" 06:00–06:45). Ketuk label untuk menandai selesai. Garis putus-putus = belum, kuning ⏳ = menunggu persetujuan, hijau ✓ = disetujui.
- Tugas yang jamnya tidak jatuh di kegiatan mana pun tampil sebagai baris tipis di antara kegiatan.
- Kartu kegiatan yang sudah lewat tetap redup, tetapi label tugasnya tetap jelas.
- **Tab Jadwal (mingguan)** menampilkan tugas berjam sebagai baris tipis di tabel (ikon + "tugas • +poin"). Nomor kegiatan tidak bergeser.

## Pembaruan v2.6 (Nov 2026)
- **Jadwal orang tua menampilkan tugas berjam** sebagai baris berwarna (hanya tampilan, tanpa tombol edit/hapus), baik mode Permanen maupun Sekali saja. Jam dan poin tugas tetap diatur di tab Tugas.
- **Tampilan PC/tablet:** di layar lebar (≥ 640px) app tampil sebagai kolom selebar 560px di tengah layar, lengkap dengan menu bawahnya. Tampilan di HP tidak berubah.

## Pembaruan v2.7 (Nov 2026)
- Kolom PIN tidak lagi bertipe "password" (tetap tampil ●●●●), dan semua formulir diberi `autocomplete="off"`. Pengelola sandi Google tidak lagi menawarkan atau menyimpan "username/password" di app ini, termasuk sandi dari app lain di domain `galgitgut.github.io`.

## Pembaruan v2.8 (Nov 2026)
- **Aturan Bonus & Hukuman per tugas** (untuk tugas ≥2 poin): di formulir tugas, tambahkan "🎉 Jika … maka +N" dan "⚠️ Jika … maka −N".
- **Verifikasi tugas ≥2 poin:** tombol ✓ membuka jendela verifikasi. Centang aturan yang berlaku, dan/atau kurangi poin (maks. poin−1) dengan alasan. Total terlihat langsung. "Setujui Semua" tetap memakai poin dasar.
- **Kabar poin untuk anak:** setiap anak membuka app, muncul ringkasan sejak terakhir dibuka: tugas disetujui/ditolak (dengan rincian bonus/hukuman & alasannya), bonus/potongan manual, dan hadiah. Disimpan per HP.
- Riwayat Poin anak menampilkan rincian poin dasar + bonus/hukuman.
- Data baru: `tasks.rules`, serta `completions.base/adj` dan `ledger.base/adj`. Firestore Rules tidak perlu diubah.

## Pembaruan v2.9 (Nov 2026)
- **Jadwal anak:** tab Jadwal menampilkan hari ini sebagai default, dengan dropdown "📅 Lihat hari" untuk memilih hari lain (+ tombol kembali ke hari ini).
- **Streak tugas (aturan baru):** dihitung per tugas, yaitu hari berturut-turut tugas disetujui **tanpa** pengurangan nilai. Putus bila ada hari terlewat atau kena hukuman/potongan. Mulai hari ke-5 berturut-turut, tugas itu mendapat **+1 poin bonus streak per hari**.
- **Bonus streak disetujui orang tua:** muncul tercentang di jendela verifikasi (juga untuk tugas 1 poin). Bila orang tua memberi hukuman/potongan, bonus otomatis batal dan muncul peringatan bahwa streak akan putus. "Setujui Semua" ikut memberi bonus streak.
- **Pop-up saat anak membuka app** (berurutan): 🎆 perayaan STREAK! dengan kembang api bila ada bonus streak baru → 📬 kabar poin → 🔥 status streak harian (sekali sehari: daftar tugas ber-streak, tugas menuju streak, kata semangat, dan peringatan hal yang menghilangkan streak).
- **Tab 📬 Kabar (anak):** kumpulan kabar poin 14 hari terakhir + status streak, dan tombol "🎆 Rayakan lagi".

## Pembaruan v2.10 (Nov 2026)
- **Pengingat pop-up di dalam app** (hanya saat app sedang terbuka; bukan push notification):
  - Tugas berjam yang sampai waktunya dan belum dikerjakan: "Malika, waktunya …!" dengan tombol ✓ Sudah selesai / Nanti saja.
  - Kegiatan jadwal yang dimulai: "Sekarang waktunya Sekolah (06:45–12:30)" + keterangan.
  - Jadwal hari ini diubah orang tua: daftar kegiatan dengan tanda BARU / DIUBAH / DIHAPUS.
- Waktu yang sudah lewat saat app dibuka (atau saat kembali dari latar belakang) tidak dimunculkan. Pengingat tetap berjalan untuk anak terakhir di HP itu walau app kembali ke halaman awal karena diam; tidak muncul di mode orang tua. Pengecekan setiap 20 detik.

## Pembaruan v2.11 (Nov 2026)
- **Hari aktif per tugas:** di formulir tugas pilih hari (Sen–Min) atau pintasan Setiap hari / Senin–Jumat / Sabtu–Minggu. Disimpan di `tasks.days` (kosong = setiap hari).
- Tugas hanya muncul di Hari Ini, tab Tugas, jadwal (anak & orang tua, sesuai hari yang dilihat), dan pengingat pada hari aktifnya. Daftar tugas orang tua menampilkan label 📅 hari.
- **Streak melompati hari libur tugas:** tugas Senin–Jumat tidak putus streaknya karena Sabtu–Minggu. Pop-up streak harian menampilkan "😴 libur hari ini, streak aman".

## Pembaruan v2.12 (Nov 2026)
- **Nilai poin: 1 poin = Rp500.** Kotak penjelasan di halaman Hadiah (anak & orang tua), nilai rupiah setiap hadiah, dan saldo poin anak dalam rupiah. Ubah di konstanta `POINT_RP` bila nilainya berganti.
- **Riwayat Lengkap (tab Poin anak → 📜 Riwayat Lengkap):** semua pengajuan tugas, tukar hadiah, dan bonus/potongan manual, dikelompokkan per hari (dengan ringkasan poin harian), filter Semua / Disetujui / Ditolak / Menunggu / Streak / Hadiah / Bonus-Potong, rincian bonus/hukuman, jam kirim & jam diperiksa. Menampilkan 14 hari, tombol untuk memuat 14 hari sebelumnya.

## Pembaruan v2.15 (Des 2026)
- **Kembang api saat "Selesai":** ledakan kecil warna-warni dari tombol yang ditekan, kata penyemangat acak ("Hebat! 🎉"), dan getar singkat (Android). Bila semua tugas hari itu selesai: kembang api besar + "🏆 Semua tugas hari ini beres!" (sekali sehari).
- **Kelinci 🐰 jalan-jalan** di atas menu bawah halaman anak: melompat, duduk, berkedip, telinga bergoyang. Ketuk → melompat tinggi + balon kata (sisa tugas, streak, target, atau penyemangat). Bersembunyi saat ada pop-up.
- **Animasi saldo:** saat poin bertambah, bintang terbang ke saldo dan angkanya menghitung naik (menunggu pop-up ditutup dulu).
- **💌 Surat dari Ayah/Ibu:** orang tua → tab Anak → "💌 Kirim Surat" (untuk satu/semua anak, dari Ayah/Ibu/Ayah & Ibu, stiker, maks. 200 huruf). Anak melihat amplop bergoyang saat membuka app → ketuk untuk membaca. Semua surat ada di tab 📬 Kabar → Kotak Surat. Disimpan di `families.letters` (30 terakhir); tanda "sudah dibaca" disimpan per HP.
- **🎂 Mode ulang tahun:** isi tanggal & bulan lahir di Edit Anak (`children.bday` = "MM-DD"). Di hari itu: pita ucapan, balon, topi pesta, pop-up ucapan dengan kembang api, label "🎂 ×2" di tugas. **Poin ×2** untuk tugas yang dikerjakan pada tanggal itu (walau disetujui besoknya): poin dasar + bonus aturan + bonus streak digandakan; hukuman/potongan tidak. Tercatat di riwayat sebagai "🎂 Ulang tahun ×2". Lahir 29 Feb dirayakan 28 Feb di tahun bukan kabisat.
- **Pengaturan ✨ Animasi** (tab Lain): Hidup/Mati per HP. Animasi juga otomatis mati bila HP diset "kurangi gerakan".
- **Perbaikan bug v2.14:** pop-up "Kabar poin" anak tidak muncul karena bentrok penyimpanan dengan catatan "terakhir buka". Sudah diperbaiki.

## Pembaruan v2.16 (Des 2026)
- **🐾 Peliharaan virtual:** anak memilih 1 dari 6 hewan (Kucing, Anjing, Panda, Dino, Penguin, Rubah) dan memberinya nama. Peliharaan tampil di **header yang selalu terlihat** (menempel di atas saat digulir), menggantikan avatar, lengkap dengan bar level dan suasana hati (😊 sudah ada tugas hari ini, 😴 belum, 🥺 tidak ada tugas ≥2 hari).
- **Tahap tumbuh** (dihitung dari jumlah tugas disetujui): 🥚 Telur (0) → Bayi (3, animasi menetas) → Kecil (20) → Remaja (60, 🎀) → Dewasa (150, 👑). Pop-up + kembang api setiap naik tahap. Anak yang sudah punya banyak tugas langsung menetas ke tahapnya. Peliharaan tidak bisa sakit/mati.
- Ketuk peliharaan → kartu: nama, tahap, progres ke tahap berikutnya, tombol 🤗 Elus dan ✏️ Ganti nama/hewan (level tetap). Bila belum memilih, ajakan memilih muncul sekali sehari saat membuka app.
- **🎨 Tema halaman anak** (tab Poin → Tema Halamanku): Mint (bawaan), 🌳 Hutan (2 lencana), 🌊 Laut (4), 🍭 Permen (6), 🚀 Luar Angkasa (9). Mengubah warna utama dan latar bermotif, juga di mode gelap. Notifikasi saat tema baru terbuka. Halaman orang tua tidak berubah.
- Pilihan peliharaan & tema disimpan di dokumen HP (`devices/{uid}.kid.{childId}`) + salinan lokal; bila anak memakai beberapa HP, pilihan terbaru dipakai. Firestore Rules tidak perlu diubah.

## Ikon aplikasi
- Ikon kucing tersenyum dengan bintang poin. `favicon.svg` juga dipakai di layar pembuka, halaman awal, dan jendela keluar. `favicon-32.png` (tab browser), `apple-touch-icon.png` (ikon saat "Tambahkan ke Layar Utama"), `icon-192.png` & `icon-512.png` (cadangan untuk PWA). Semua file ikon harus ada di folder yang sama dengan `index.html`.

## Install sebagai aplikasi (PWA)
- `manifest.webmanifest` + `sw.js` + `icon-maskable-512.png` membuat app bisa di-**Install** dari Chrome Android (tidak hanya "Buat pintasan"). Terbuka layar penuh tanpa bilah alamat.
- `sw.js` memakai strategi jaringan-dulu: saat online selalu memuat versi terbaru dari GitHub, saat offline memakai salinan terakhir.
- Mode orang tua → tab Lain → tombol "📲 Install aplikasi" muncul bila HP mendukung dan app belum ter-install.
