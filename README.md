# PowerLogic P3U Digital Twin + SOP (All-in-One)

Aplikasi HTML interaktif untuk **pembelajaran konfigurasi relay PowerLogic P3** dan **simulasi digital twin PowerLogic P3U30**. Antarmuka utama berbahasa Indonesia dan menggabungkan panduan langkah demi langkah (SOP) dengan simulator dalam satu file.

> **Penting:** Simulator hanya untuk edukasi dan demonstrasi. Ini **bukan firmware resmi Schneider Electric**, bukan pengganti relay fisik, dan tidak boleh digunakan sebagai dasar tunggal untuk setting proteksi atau commissioning di lapangan. Selalu verifikasi dengan manual produk resmi dan prosedur keselamatan yang berlaku.

## File utama

`PowerLogic_P3U_Digital_Twin_with_SOP_AllInOne.html`

File HTML ini sudah memuat konten SOP, gambar panduan, serta simulator yang disematkan (embedded). Tidak memerlukan instalasi aplikasi atau server untuk penggunaan normal.

## Cara menjalankan

1. Unduh atau salin file HTML utama ke komputer.
2. Buka file dengan browser modern seperti **Microsoft Edge** atau **Google Chrome** (klik dua kali, atau gunakan **Open with**).
3. Pada halaman awal, pilih salah satu:
   - **User Manual (SOP) PowerLogic P3** untuk panduan konfigurasi.
   - **Digital Twin Simulator PowerLogic P3U30** untuk latihan interaktif.
4. Gunakan tombol **Menu awal** untuk kembali ke pilihan utama dan tombol **Simulator / User Manual** untuk berpindah mode.

**Offline:** File All-in-One ini dirancang untuk dibuka secara lokal tanpa koneksi internet. Jika file dimodifikasi dan simulator embedded hilang, aplikasi dapat meminta `PowerLogic_P3U_Digital_Twin.html` secara terpisah. Pilih file tersebut melalui kontrol yang tersedia; setelah dimuat, gunakan **Simpan jadi 1 file (All-in-One)** untuk mengemasnya kembali.

## Fitur SOP / User Manual

- Navigasi daftar isi, pencarian, dan pelacakan progres langkah.
- Panduan bergambar interaktif, termasuk pembesaran gambar.
- Langkah konfigurasi melalui **layar relay**:
  - Akses sebagai configurator.
  - Rasio CT/VT, setting proteksi, dan binary output.
  - Reset relay / releasing latches.
- Langkah konfigurasi melalui **software**:
  - Koneksi relay ke laptop.
  - Rasio CT/VT, setting proteksi, dan binary output.
  - Status circuit breaker (CB) dan mimic display.
  - Release latches, virtual injection, serta sinkronisasi tanggal dan waktu.
  - Pengunduhan disturbance record dan event record.
  - Konfigurasi komunikasi SCADA, termasuk Ethernet, Modbus/DNP3, dan IEC 61850.

Progres SOP disimpan menggunakan **localStorage** browser pada perangkat/profil yang digunakan. Progres dapat hilang jika data situs/browser dibersihkan atau file dibuka pada konteks browser yang berbeda.

## Fitur Digital Twin Simulator

- Tampilan relay P3U30 dengan **LCD dan keypad interaktif**.
- Navigasi menu dan pengaturan simulasi.
- Simulasi injeksi arus dan tegangan per fasa serta kondisi gangguan (fault).
- Eksplorasi respons fungsi proteksi, indikasi, dan harmonik.
- Dukungan interaksi melalui kontrol pada layar dan sebagian input keyboard.

Perilaku simulasi merupakan model edukatif dan tidak menjamin kesesuaian dengan seluruh varian hardware, versi firmware, konfigurasi, atau akurasi relay sebenarnya.

## Skenario latihan yang disarankan

1. **Mengenal antarmuka:** Buka SOP, pelajari tampilan relay dan navigasi menu.
2. **Setting dasar:** Ikuti panduan rasio CT/VT, lalu telusuri setting proteksi dan output.
3. **Simulasi gangguan:** Buka Digital Twin, atur injeksi per fasa, dan amati indikasi serta respons proteksi.
4. **Analisis:** Bandingkan hasil simulasi dengan ekspektasi setting, lalu kembali ke SOP untuk mempelajari event/disturbance record.
5. **Integrasi SCADA:** Gunakan bab komunikasi SOP untuk memahami parameter yang perlu disesuaikan dengan sistem SCADA.

## Persyaratan

- Browser desktop modern dengan JavaScript diaktifkan.
- Ruang penyimpanan untuk file HTML (sekitar 3 MB).
- Tidak diperlukan koneksi ke relay fisik, lisensi software engineering, atau backend untuk menjalankan simulasi ini.

## Troubleshooting

| Masalah | Solusi |
|---|---|
| Halaman kosong atau tombol tidak merespons | Pastikan JavaScript aktif; coba buka ulang file di Edge/Chrome terbaru. |
| Simulator tidak tampil | Pastikan memakai file **All-in-One** asli. Jika diminta, pilih file simulator HTML terpisah dan gunakan opsi ekspor All-in-One. |
| Progres SOP tidak tersimpan | Periksa pengaturan privasi/penyimpanan browser; jangan gunakan mode yang menghapus data saat ditutup. |
| Gambar tidak muncul | Buka ulang file asli; gambar SOP disematkan dalam HTML. |
| Tampilan kurang nyaman di layar kecil | Gunakan browser desktop atau perbesar area tampilan sesuai kebutuhan. |

## Distribusi

Bagikan **file HTML All-in-One** secara utuh kepada peserta training. Penerima cukup membuka file tersebut di browser. Hindari mengubah atau menghapus blok data embedded di dalam HTML karena dapat merusak gambar atau simulator.

## Catatan keselamatan dan referensi

- **Tidak terhubung ke peralatan nyata:** operasi breaker, injeksi, pengukuran, dan respons proteksi di sini adalah simulasi.
- Jangan mengandalkan simulator untuk verifikasi setting, koordinasi proteksi, FAT/SAT, atau pengujian commissioning.
- Untuk pekerjaan lapangan, gunakan dokumentasi resmi **Schneider Electric PowerLogic P3**, software engineering yang sesuai, serta prosedur pengujian dan keselamatan yang disetujui.
- Untuk informasi produk, halaman aplikasi mencantumkan **Schneider Indonesia Customer Care: 021-150055**.

---

*README ini disusun berdasarkan isi dan fitur yang teridentifikasi pada file HTML terlampir.*
