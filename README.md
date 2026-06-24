# Readme-
# Logo dari Aplikasi Mahasiswa Hemat
<img width="284" height="215" alt="WhatsApp Image 2026-06-24 at 10 29 02" src="https://github.com/user-attachments/assets/a15901cd-79d1-4f5f-8a4f-aa00bc2889fd" />
<img width="1080" height="2340" alt="WhatsApp Image 2026-06-24 at 10 29 51" src="https://github.com/user-attachments/assets/6fbb3159-0d01-4429-bc96-aff161c45185" />
1. Gambar Pertama :
Halaman Utama / Dashboard (Home Screen)
Halaman ini merupakan landing page atau antarmuka pertama yang dilihat oleh pengguna saat membuka aplikasi. Desainnya fokus pada kejelasan informasi utama (clean & minimalist design).

Top Bar (Navigasi Atas) :
Ikon Gerigi (Kiri): Berfungsi sebagai tombol navigasi pintas menuju halaman Pengaturan aplikasi.
Ikon Informasi/Detail (Kanan): Berfungsi untuk menampilkan informasi mengenai aplikasi atau bantuan penggunaan.

Sapaan Personal (Personalized Greeting) :
Teks "Halo, egi! 👋" menunjukkan adanya personalisasi dinamis yang mengambil data nama profil pengguna yang sedang aktif, memberikan kesan interaktif.

Fitur Privasi Saldo (Privacy & Security Mode) :
Teks nominal saldo ditampilkan dalam format "Rp ********" dengan warna hijau tebal. Ini adalah fitur Hide Balance (Sembunyikan Saldo) yang berfungsi menjaga privasi finansial pengguna agar tidak mudah terlihat oleh orang lain di tempat umum.

Informasi Pengeluaran Harian :
Teks "Pengeluaran Hari Ini" bertindak sebagai indikator cepat. Di bawahnya terdapat area kosong dengan ilustrasi dompet (Empty State), menandakan bahwa pada hari tersebut pengguna belum menginputkan transaksi apa pun.

Floating Action Button (FAB) :
Tombol lingkaran hijau dengan ikon plus (+) di pojok kanan bawah diletakkan secara strategis berdasarkan Thumb Zone Rule (mudah dijangkau oleh jempol). Tombol ini adalah aksi utama (Primary Action) untuk mengarahkan pengguna langsung ke halaman Tambah Pengeluaran.

<img width="738" height="1600" alt="WhatsApp Image 2026-06-24 at 10 30 03" src="https://github.com/user-attachments/assets/204accca-38bd-48a9-b70d-affa199734e8" />               
2. Gambar Kedua: Halaman Riwayat Transaksi (Transaction History Screen)
Halaman ini berfungsi sebagai pusat pelacakan finansial (financial tracking). Semua pengeluaran yang pernah diinput oleh pengguna akan ditampilkan di sini secara terstruktur.

Header Halaman:
Judul "Riwayat Transaksi" yang tegas di bagian atas dengan tombol Back Arrow (panah kembali) di sebelah kiri untuk memudahkan navigasi mundur ke halaman sebelumnya.

Pengelompokan Berdasarkan Tanggal (Date Grouping/Sticky Header):
Transaksi dikelompokkan secara kronologis terbalik (dari yang paling baru ke yang paling lama) berdasarkan tanggal, seperti "24 April 2026", "23 April 2026", dst. Fitur ini mempermudah pengguna melakukan audit pengeluaran berkala.

Komponen Card Transaksi (Transaction Card List):
Setiap transaksi dibungkus dalam bentuk Card berwarna putih dengan sudut melengkung (rounded corners) untuk estetika modern.
Sisi Kiri (Detail Item): Memiliki ikon lingkaran visual uang kertas, diikuti oleh nama pengeluaran (misal: nasi goreng, kopi abc+surya), kategori pengeluaran di bawahnya (misal: makanan, minuman), serta keterangan waktu atau jam transaksi (format 24-hour style, contoh: 17:31).
Sisi Kanan (Finansial & Sumber Dana): Menampilkan nominal pengeluaran berwarna merah dengan tanda minus (contoh: -Rp 15.000), yang menegaskan adanya arus kas keluar (expense). Di bawah nominal, terdapat keterangan "Saldo Utama", yang menunjukkan akun/sumber dana yang terpotong.

<img width="1080" height="2340" alt="WhatsApp Image 2026-06-24 at 10 30 28" src="https://github.com/user-attachments/assets/38c95baf-84b0-4350-93fb-1b253561ae7e" />
3. Gambar Ketiga: Halaman Tambah Pengeluaran (Form Input Screen)
Halaman ini adalah formulir entri data (data entry form) tempat pengguna memasukkan data transaksi pengeluaran baru ke dalam sistem aplikasi.
Header Halaman:
Judul "Tambah Pengeluaran" yang informatif, memastikan pengguna tahu persis proses apa yang sedang mereka lakukan.
Form Kontainer & Input Fields:
Semua kolom input ditempatkan di dalam satu kontainer Card putih besar agar fokus pengguna tidak terpecah.
Menggunakan desain Underlined Input Fields yang bersih dengan teks petunjuk (Hint/Placeholder) abu-abu untuk memandu pengguna:
Nama Jajanan: Kolom teks untuk mengetikkan nama item (Contoh: Cth: Nasi Goreng).
Kategori: Kolom untuk mengklasifikasikan jenis pengeluaran (Contoh: Cth: Makanan).
Nominal (Rp): Kolom khusus angka untuk memasukkan jumlah pengeluaran (Contoh: Cth: 15000).
Tanggal: Kolom interaktif "Pilih Tanggal" yang ketika diklik akan memicu DatePicker Dialog (kalender) agar pemilihan tanggal lebih akurat dan terhindar dari salah ketik.

Tombol Aksi Utama (Submit Button):
Tombol "SIMPAN PENGELUARAN" berwarna hijau penuh dengan teks kapital putih tebal di bagian bawah form. Ukurannya yang besar dirancang untuk meminimalkan miss-click (salah tekan) dan memberikan penegasan akhir sebelum data disimpan ke database.

<img width="1080" height="2340" alt="WhatsApp Image 2026-06-24 at 10 30 52" src="https://github.com/user-attachments/assets/e3913dd5-aa00-4a71-9470-5527058e3d62" />
4. Gambar Keempat: Halaman Pengaturan (Settings Screen)
Halaman ini memberikan kontrol penuh kepada pengguna untuk memodifikasi preferensi dan visualisasi antarmuka aplikasi sesuai kenyamanan mereka.

Header Halaman:
Judul "Pengaturan" yang simpel dan fungsional dengan akses navigasi kembali ke halaman utama.

Fitur Mode Gelap (Dark Mode Toggle):
Terdapat opsi pilihan "Mode Gelap" di sisi kiri halaman.
Di sisi kanan, terdapat komponen kontrol berupa Switch / Toggle Button berwarna hijau yang menandakan fitur tersebut sedang aktif. Fitur ini sangat berguna untuk menghemat daya baterai perangkat (khusus layar AMOLED/OLED) serta mengurangi ketegangan mata pengguna (eye strain) saat menggunakan aplikasi di malam hari atau kondisi minim cahaya.

Watermark Visual / Branding Continuity:
Di bagian tengah latar belakang halaman terdapat ilustrasi dompet transparan tipis. Ini berfungsi untuk menjaga konsistensi identitas visual (branding) aplikasi agar halaman pengaturan tidak terlihat terlalu kosong (blank space).
