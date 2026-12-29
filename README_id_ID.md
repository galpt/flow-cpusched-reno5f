# flow-cpusched-reno5f

| [English](README.md) | **Bahasa Indonesia** | [简体中文](README_zh_CN.md) |
|---|---|---|

**flow-cpusched-reno5f** adalah *patch* untuk kernel satu ponsel, yaitu OPPO Reno5 F (CPH2217). Penjadwal CPU bawaan pada kernel Linux 4.19.191 ponsel ini adalah *Completely Fair Scheduler* (CFS) yang telah diperluas oleh MediaTek dan OPPO, dan *patch* ini membuatnya mengambil keputusan seperti mode bawaan [scx_flow](https://github.com/galpt/scx_flow_new/tree/archive/5.3.19) 5.3.19.

Setiap tugas diberi skor berdasarkan seberapa kritis latensinya. Tugas yang baru bangun akan memakai CPU yang menganggur atau mengambil alih CPU dari tugas yang jelas kurang kritis. Jika keduanya tidak tersedia, tugas itu menunggu menurut tenggat virtual yang diturunkan dari skornya. Pekerjaan yang singkat dan interaktif lebih dahulu ditempatkan di inti cepat ponsel, sedangkan komputasi yang panjang ditempatkan di inti lambat.

Perubahan ini dikompilasi langsung ke dalam kernel, sehingga flow sudah aktif sejak ponsel dinyalakan, tanpa program yang perlu dimuat dan tanpa layanan yang perlu dijalankan. Proyek ini bersaudara dengan [flow-cpusched-mi4ag](https://github.com/galpt/flow-cpusched-mi4ag), yang melakukan hal yang sama untuk sebuah router.

> [!NOTE]
> Kernel ini diuji pada **satu ponsel**, tempat kernel ini berjalan selama 16 jam sejak 27 Desember 2026. Hal-hal yang telah diuji dijelaskan dalam [Verifikasi](#verifikasi). Proses build menghasilkan image kernel saja, bukan berkas yang dapat di-*flash*, dan tidak ada bagian dari dokumen ini yang boleh dianggap sebagai petunjuk untuk melakukan *flash* pada ponsel.

## Daftar isi

- [Perbandingan dengan penjadwal CPU bawaan](#perbandingan-dengan-penjadwal-cpu-bawaan)
- [Perangkat keras](#perangkat-keras)
  - [Verifikasi](#verifikasi)
- [Pemasangan](#pemasangan)
- [Penggunaan](#penggunaan)
  - [Mengaktifkan dan menonaktifkan flow](#mengaktifkan-dan-menonaktifkan-flow)
  - [Statistik](#statistik)
- [Rancangan](#rancangan)
  - [Tertanam di dalam kelas fair](#tertanam-di-dalam-kelas-fair)
  - [Antrean](#antrean)
  - [Inti cepat dan inti lambat](#inti-cepat-dan-inti-lambat)
  - [Frekuensi CPU](#frekuensi-cpu)
  - [Peralihan](#peralihan)
  - [Grup tugas](#grup-tugas)
  - [Perbedaan dari versi asli](#perbedaan-dari-versi-asli)
- [Membangun dari kode sumber](#membangun-dari-kode-sumber)
  - [Sumber](#sumber)
  - [Modul driver](#modul-driver)
  - [Pengisian daya dan panel sentuh](#pengisian-daya-dan-panel-sentuh)
  - [Driver grafis](#driver-grafis)
  - [Rilis](#rilis)
- [Keterbatasan](#keterbatasan)
- [Lihat pula](#lihat-pula)
- [Lisensi](#lisensi)

## Perbandingan dengan penjadwal CPU bawaan

MediaTek Helio P95 pada ponsel ini memiliki dua inti cepat dan enam inti lambat. Seberapa cepat ponsel bereaksi tidak hanya bergantung pada kapan sebuah tugas memperoleh CPU, tetapi juga pada jenis inti yang diperolehnya.

Tabel berikut menunjukkan seberapa besar bagian dari waktu berjalannya yang dihabiskan sebuah tugas singkat pada inti cepat. Tugas tersebut sering tidur dan berjalan sebentar, berdampingan dengan sejumlah tugas yang melakukan komputasi tanpa jeda. Pengukuran dilakukan dalam emulator dengan enam CPU lambat dan dua CPU cepat, menggunakan kernel yang sama dengan flow aktif dan nonaktif.

| Tugas yang melakukan komputasi | Flow | Penjadwal bawaan |
|---|---|---|
| Tidak ada | 100% | 0% |
| Dua | 100% | 0% |
| Enam | 99% | 0% |

Penjadwal bawaan justru memberikan inti cepat kepada komputasi yang panjang. Hal itu menguntungkan satu komputasi berat yang berjalan sendiri, yang berada di inti cepat selama 99% dari waktunya, dibandingkan dengan 56% pada flow.

Lama sebuah tugas singkat menunggu CPU tidak menunjukkan keunggulan flow. Dengan 16 tugas yang membuat kedelapan CPU terus sibuk, mediannya adalah 0,33–0,35 ms dengan flow dan 0,31 ms dengan penjadwal bawaan, sedangkan persentil ke-99 adalah 0,64–0,74 ms dan 0,57 ms. Emulator jauh lebih lambat daripada ponsel, sehingga angka-angka ini hanya dapat dibandingkan satu sama lain.

## Perangkat keras

*Patch* ini hanya mendukung satu ponsel, yaitu OPPO Reno5 F dengan nomor model CPH2217, yang menggunakan *system-on-chip* MediaTek MT6779 dan dipasarkan sebagai Helio P95. Kode sumber kernelnya adalah yang diterbitkan OPPO untuk ColorOS 13 pada MT6779.

OPPO menjual ponsel lain dengan nama yang hampir sama, dan sebagian di antaranya memakai *system-on-chip* yang sama sekali berbeda. Kernel yang dibuat untuk ponsel yang salah dapat membuat ponsel tidak bisa menyala dengan normal.

### Verifikasi

Port ini dibangun ke dalam kernel ponsel, dan dari kode sumber yang sama juga ke dalam kernel untuk emulator QEMU. Hal-hal berikut diperiksa pada komputer.

- Rumus-rumusnya memberikan hasil yang sama dengan kode asli scx_flow untuk 10 juta masukan acak.
- Tidak ada tugas yang macet selama 40 detik beban berat. Selama itu, flow diaktifkan atau dinonaktifkan 489 kali, CPU dinonaktifkan dan diaktifkan kembali 278 kali, dan diisolasi 194 kali.
- Pemeriksa penguncian (*lock*) milik kernel tidak melaporkan apa pun tentang flow.
- Statistik tetap benar ketika 16 utas membacanya lebih dari 100.000 kali sementara flow diaktifkan dan dinonaktifkan.
- Kernel ponsel berhasil dibangun dengan *patch* ini, dan ke-13.147 versi simbol yang diekspornya sama dengan versi tanpa *patch*.
- Ke-12 modul driver dalam firmware OPPO `CPH2217_11_F.72`, termasuk modul untuk Wi-Fi, Bluetooth, GPS, dan radio FM, mengharapkan versi simbol yang sama dengan yang dimiliki kernel. Semuanya diterima oleh kernel di dalam emulator, tetapi modul untuk radio FM kemudian berhenti karena tidak ada cip radio.

Kernel tersebut kemudian dijalankan pada sebuah CPH2217 dengan build `CPH2217_11_F.72`, dan hal-hal berikut diperiksa pada ponsel.

- Android menyala sepenuhnya, dan flow aktif.
- Modul driver yang dimuat sama dengan yang dimuat pada kernel OPPO.
- Data seluler pada kedua kartu SIM, Wi-Fi, GPS, pengisian daya melalui USB, dan panel sentuh berfungsi.
- Kamera, suara, panggilan, Bluetooth, pembaca sidik jari, dan bangunnya ponsel setelah layar mati selama sepuluh menit berfungsi pada versi pertama yang dijalankan. Tidak semuanya diperiksa lagi setelah [driver grafis](#driver-grafis) diperbarui.
- Layar kata sandi pada layar kunci, yang tampil dengan gangguan gambar sebelum pembaruan itu, kini tampil dengan benar.

Daya tahan baterai, suhu dalam waktu yang lebih lama, radio FM, dan kestabilan selama berhari-hari belum diuji.

## Pemasangan

Tidak ada berkas yang dapat dipasang secara langsung. Sebuah rilis berisi `Image.gz`, yaitu kernel terkompresi saja. Ponsel menjalankan *boot image* lengkap, yang juga memuat ramdisk dan *device tree*, dan hanya menerima *boot image* yang telah diubah setelah bootloader-nya dibuka. Pembukaan bootloader menghapus semua data pada ponsel. Ponsel dalam [Verifikasi](#verifikasi) menjalankan *boot image* milik OPPO dari build yang sama, dengan hanya kernelnya yang diganti.

Setelah flow terpasang, pembaruan firmware ponsel, yaitu ColorOS, sebaiknya dihindari. Pembaruan dapat mengganti kernel ini dengan kernel asli OPPO, sehingga ponsel berjalan tanpa flow. Baris pertama `/proc/self/sched_flow` menunjukkan apakah flow masih ada, karena berkas tersebut tidak ada pada kernel OPPO.

## Penggunaan

Flow tidak memerlukan konfigurasi. Statusnya dapat dibaca kapan saja, tanpa akses root:

```sh
head -n 1 /proc/self/sched_flow
```

Baris tersebut diakhiri dengan *on* ketika flow yang mengambil keputusan, dan dengan *off* ketika penjadwal bawaan yang mengambil keputusan.

### Mengaktifkan dan menonaktifkan flow

Sysctl `kernel.sched_flow` langsung berlaku tanpa perlu memulai ulang ponsel. Android hanya mengizinkan shell root untuk menggunakannya:

```sh
echo 0 > /proc/sys/kernel/sched_flow   # penjadwal bawaan
echo 1 > /proc/sys/kernel/sched_flow   # flow, aktif sejak ponsel dinyalakan
```

### Statistik

Berkas `/proc/self/sched_flow` menampilkan tabel berisi keputusan yang telah diambil flow sejak ponsel dinyalakan. Berkas ini dapat dibaca tanpa akses root, baik di aplikasi terminal pada ponsel maupun melalui `adb shell`:

```sh
cat /proc/self/sched_flow
```

Berikut adalah keluarannya pada ponsel, tiga menit setelah ponsel dinyalakan:

```
Flow scheduler (scx_flow 5.3.19): on

+------------------------+------------+
| PLACEMENT              |      COUNT |
+------------------------+------------+
| Sent to a CPU          |     790195 |
| Taken from a queue     |     997529 |
| Idle CPU woken up      |      78332 |
+------------------------+------------+
| SLICES                 |      COUNT |
+------------------------+------------+
| Kept the CPU           |      36303 |
| Stopped while runnable |     540050 |
| Asked to give up a CPU |     503059 |
| sched_yield() gave way |       1595 |
+------------------------+------------+
| STARTED LATE           |      COUNT |
+------------------------+------------+
| Latency critical tasks |       2264 |
| Other tasks            |     146903 |
+------------------------+------------+
| SCORES                 |        NOW |
+------------------------+------------+
| Average                |       1364 |
| Highest                |       1959 |
| Latency critical from  |       1662 |
+------------------------+------------+
```

Penghitung hanya bertambah selama flow aktif. Isi berkas ini diperbarui paling banyak sekali per detik, sehingga aplikasi tidak dapat menggunakannya untuk mengukur waktu kegiatan aplikasi lain. Shell root juga dapat membaca tabel ini di `/proc/sys/kernel/sched_flow_stats`, yang isinya selalu terbaru.

- Blok `PLACEMENT` menghitung tugas yang langsung dikirim ke sebuah CPU saat bangun, tugas yang diambil CPU dari antrean, dan CPU menganggur yang dibangunkan untuk tugas dalam antrean.
- Blok `SLICES` menghitung seberapa sering sebuah tugas tetap memakai CPU dengan jatah waktu (*slice*) baru, dihentikan ketika masih dapat berjalan, diminta menyerahkan CPU-nya kepada tugas lain, atau membiarkan tugas yang menunggu berjalan melalui `sched_yield()`.
- Blok `STARTED LATE` menghitung tugas yang dimulai setelah batas waktu kapan tugas itu seharusnya berjalan, terpisah antara tugas yang kritis terhadap latensi dan tugas lainnya.
- Blok `SCORES` menampilkan keadaan sesaat. Blok ini menunjukkan skor kekritisan latensi rata-rata dan tertinggi dari beberapa periode terakhir, beserta skor minimum agar sebuah tugas dianggap kritis terhadap latensi.

## Rancangan

*Patch* ini bekerja di dalam kelas penjadwalan fair, `kernel/sched/fair.c`. Setiap titik masuk kelas tersebut memeriksa `kernel.sched_flow` terlebih dahulu. Ketika flow aktif, titik masuk itu bercabang ke `kernel/sched/flow.h`, dan ketika flow nonaktif, kode asli di bawah percabangan yang berjalan. Rumus-rumusnya dipisahkan di `kernel/sched/flow_calc.h`, dan statistiknya di `kernel/sched/flow_stats.h`.

### Tertanam di dalam kelas fair

Penjadwal sched_ext ditulis dalam BPF, dan harus dimuat serta terus dijalankan. Linux 4.19 lebih tua daripada sched_ext, sehingga logikanya menjadi bagian dari kelas fair, yang selalu tersedia.

### Antrean

Tugas yang boleh berpindah menunggu dalam satu antrean yang digunakan bersama oleh semua CPU, dan tugas yang terikat pada satu CPU menunggu dalam antrean milik CPU tersebut. Keduanya diurutkan menurut tenggat virtual pada satu jam virtual yang berlaku untuk seluruh sistem. Nilai *nice* menentukan seberapa cepat waktu CPU dibebankan kepada sebuah tugas dan menjadi bagian dari skornya, tetapi tidak mengubah panjang jatah waktunya.

### Inti cepat dan inti lambat

Flow menggunakan kapasitas yang ditetapkan kernel untuk setiap CPU. Waktu CPU dihitung menurut pekerjaan yang diselesaikan di dalamnya, sehingga satu detik pada inti cepat bernilai lebih besar daripada satu detik pada inti lambat. Tugas yang kritis terhadap latensi dan tugas yang sering tidur mencari CPU mulai dari yang tercepat, sedangkan tugas yang melakukan komputasi panjang mencari mulai dari yang paling lambat.

### Frekuensi CPU

Selama flow aktif, pengatur frekuensi `schedutil` memperoleh targetnya dari flow. CPU yang sibuk meminta kecepatan penuh, dan CPU yang menganggur meminta setengah dari kapasitasnya, seperti pada versi asli.

### Peralihan

Penulisan ke `kernel.sched_flow` menghentikan semua CPU sejenak, mengeluarkan setiap tugas dari antrean salah satu pihak, mengatur ulang status penjadwalannya, dan memasukkannya ke antrean pihak yang lain.

### Grup tugas

Grup tugas diperlakukan setara tanpa hierarki selama flow aktif, seperti pada mode bawaan versi asli, sehingga bobot CPU milik cgroup tidak berpengaruh. Bobot tersebut berfungsi seperti biasa selama flow nonaktif.

### Perbedaan dari versi asli

- Pemeriksaan yang dilakukan versi asli pada setiap *tick* dijalankan oleh sebuah pewaktu setiap satu milidetik selama ada tugas yang menunggu, sehingga tidak bergantung pada laju *tick* kernel, yang pada ponsel ini adalah 250 Hz.
- Antrean untuk tugas yang boleh berpindah digunakan bersama oleh seluruh mesin, bukan oleh satu cache tingkat terakhir.
- Bagian yang berjalan di ruang pengguna ditiadakan, begitu pula mode opsional helicoprion.

## Membangun dari kode sumber

Satu skrip mengunduh semua yang dibutuhkannya dan membangun kernel:

```sh
git clone https://github.com/galpt/flow-cpusched-reno5f.git
cd flow-cpusched-reno5f
./build.sh
```

Skrip ini menjalankan empat langkah:

1. Mengunduh kernel dan modul vendor yang diterbitkan OPPO, serta kompilator Clang yang diterbitkan Google untuk Android, masing-masing pada commit yang tetap.
2. Menerapkan *patch*. `patches/0001-sched-fair-flow.patch` adalah penjadwalnya, dan `patches/0002-scripts-build-on-current-distributions.patch` membuat skrip kernel lama ini dapat berjalan pada distribusi Linux masa kini. Tiga *patch* berikutnya membuat kernel dapat memuat modul driver yang sudah ada pada ponsel, seperti dijelaskan dalam [Modul driver](#modul-driver), dan *patch* keenam memperbarui [driver grafis](#driver-grafis). `patches/0007-mm-swap-do-not-map-stale-pages-from-zram.patch` memperbaiki *bug* pada Linux 4.19, dengan perubahan yang dibuat versi-versi berikutnya untuk itu, yang dapat membuat sebuah program menerima angka nol alih-alih datanya ketika satu halaman memori terkompresi dibaca dua kali sekaligus. `patches/0008-sched-lock-the-runqueue-with-interrupts-off.patch` mematikan interupsi selama sebuah kunci penjadwal dipegang pada awal proses *boot*, karena interupsi pewaktu yang memerlukan kunci yang sama dapat membuat kernel berhenti merespons di sana. *Patch* di dalam `patches/vendor` mengubah berkas vendor, seperti dijelaskan dalam [Pengisian daya dan panel sentuh](#pengisian-daya-dan-panel-sentuh).
3. Mengonfigurasi kernel dengan `k79v1_64_defconfig`, tempat *patch* pertama mengaktifkan `CONFIG_SCHED_FLOW` dan *patch* ketiga menonaktifkan `CONFIG_MODULE_SIG_FORCE`.
4. Membangun kernel, yang ditempatkan di `work/out/arch/arm64/boot/Image.gz`.

Kontribusi sangat diterima. Laporan mengenai perangkat keras sebaiknya menyebutkan model persis yang digunakan dalam pengujian.

### Sumber

| Repositori | Digunakan untuk |
|---|---|
| [android_kernel_oppo_mt6779](https://github.com/oppo-source/android_kernel_oppo_mt6779) | Kernel |
| [android_kernel_modules_oppo_mt6779](https://github.com/oppo-source/android_kernel_modules_oppo_mt6779) | Berkas vendor untuk *system-on-chip* ini |
| [android_kernel_modules_oppo_mt6765](https://github.com/oppo-source/android_kernel_modules_oppo_mt6765) | Berkas vendor yang tidak disertakan dalam rilis di atas |

OPPO menerbitkan kode sumber ColorOS 13 dengan nama ponsel lain yang memakai *system-on-chip* yang sama, yaitu OPPO F19. Konfigurasi yang disertakan pada CPH2217 sendiri dalam build `CPH2217_11_F.72` mengaktifkan opsi yang sama dengan `k79v1_64_defconfig`.

### Modul driver

Driver untuk Wi-Fi, Bluetooth, GPS, dan radio FM merupakan modul terpisah pada ponsel, yang dibangun OPPO untuk kernelnya sendiri. Kode sumber yang diterbitkan OPPO berasal dari Maret 2023, sedangkan build `CPH2217_11_F.72` berasal dari April 2026. Kernel yang dibangun hanya dari kode sumber tersebut menolak sembilan dari 12 modul itu, bahkan tanpa flow. Tiga *patch* mengatasi hal ini:

- `patches/0003-arm64-configs-accept-oppo-modules.patch` membuat kernel menerima modul yang ditandatangani dengan kunci yang tidak dikenalnya, karena hanya OPPO yang memiliki kunci untuk modul-modulnya. Akibatnya, kernel tidak dapat lagi mengetahui apakah modul semacam itu telah diubah.
- `patches/0004-net-fix-__dst_negative_advice-race.patch` adalah perbaikan keamanan dari Linux 4.19.316, yang mengubah sebuah struktur yang digunakan modul-modul tersebut.
- `patches/0005-mmc-match-the-host-operations-of-the-phone.patch` menambahkan satu kolom pada operasi host kartu memori, yang ada pada kernel OPPO tetapi tidak ada dalam kode sumber yang diterbitkan.

### Pengisian daya dan panel sentuh

*Device tree* ponsel, yang bukan bagian dari image kernel, berisi dua pengaturan yang dipatuhi kernel OPPO tetapi tidak dikenal oleh kode sumber yang diterbitkan. OPPO belum menerbitkan kodenya, sehingga dua *patch* menambahkannya kembali berdasarkan hasil *disassembly* kernel dalam build `CPH2217_11_F.72`:

- `patches/vendor/0001-charger-lower-the-voltage-limits-as-the-phone-asks.patch` menurunkan batas tegangan pengisian daya sebesar nilai yang diberikan *device tree*, yaitu 40 mV. Dengan demikian, baterai biasanya diisi hingga 4,395 V seperti pada kernel OPPO, bukan 4,435 V.
- `patches/vendor/0002-touchpanel-skip-the-suspend-when-the-bus-fails.patch` membiarkan panel sentuh apa adanya ketika sambungan ke panel gagal saat layar dimatikan.

Keduanya diuji dengan menjalankan fungsi yang diubah pada komputer menggunakan nilai simulasi. Dengan keduanya, ponsel dapat mengisi daya dan panel sentuhnya berfungsi, tetapi tegangan baterai yang penuh dan sambungan yang gagal belum diuji pada ponsel.

### Driver grafis

Kode sumber yang diterbitkan berisi revisi driver prosesor grafis PowerVR yang lebih lama daripada kernel dalam build `CPH2217_11_F.72`. Pustaka grafis pada ponsel menggunakan panggilan yang tidak dimiliki revisi lama tersebut, dan layar kata sandi pada layar kunci tampil dengan gangguan gambar.

`patches/0006-gpu-rgx-match-the-driver-of-the-phone.patch` memperbarui driver tersebut. Kodenya berasal dari kode sumber yang diterbitkan Samsung untuk Galaxy A13, melalui sebuah [salinan di GitHub](https://github.com/physwizz/A137f), yang memiliki versi driver yang sama, yaitu 1.13 build 5776728. Kode itu dibandingkan dengan hasil *disassembly* kernel OPPO, dan perubahan yang tidak dimiliki kernel OPPO ditiadakan. Bagian driver untuk *system-on-chip* ini tetap menggunakan yang diterbitkan OPPO.

### Rilis

Alur kerja `.github/workflows/build.yml` menjalankan skrip yang sama untuk setiap tag yang cocok dengan `v*`. Alur kerja tersebut melampirkan kernel, `SHA256SUMS`-nya, `BUILD_INFO.txt` yang mencatat commit, kompilator, dan *patch*, serta `.config`, versi simbol, dan lisensi ke sebuah rilis draf. Draf itu baru diterbitkan setelah kernel yang dibangun dari *patch* yang sama dijalankan dan dipastikan berfungsi pada ponsel nyata. Catatan rilis menyebutkan apakah berkas yang dilampirkan itu sendiri pernah dijalankan pada ponsel.

Alur kerja tersebut juga melampirkan `flow-cpusched-reno5f-source.tar.xz`, yang dikemas oleh `source-archive.sh`. Arsip ini berisi kode sumber lengkap kernel, yaitu repositori ini dan semua berkas dari ketiga repositori OPPO, sehingga kernel tetap dapat dibangun jika repositori-repositori itu tidak lagi tersedia. Hanya kompilator yang diunduh ketika `build.sh` dijalankan di dalamnya.

## Keterbatasan

- Kernel ini baru dijalankan pada satu ponsel, dan tidak lebih dari 16 jam.
- Kernel yang disertakan OPPO memiliki kode yang lebih baru untuk pengisian daya dan panel sentuh, yang belum diterbitkan OPPO. Kernel ini menggunakan kode dari kode sumber yang diterbitkan, kecuali dua pengaturan yang dijelaskan dalam [Pengisian daya dan panel sentuh](#pengisian-daya-dan-panel-sentuh).
- Petunjuk yang digunakan OPPO dan MediaTek untuk mengutamakan aplikasi dan CPU tertentu tidak berpengaruh selama flow aktif.
- CPU berjalan pada frekuensi yang lebih tinggi ketika menganggur atau hampir menganggur dibandingkan dengan pada penjadwal bawaan, yang dapat mengurangi daya tahan baterai dan menimbulkan panas.
- Satu komputasi panjang yang berjalan sendiri menghabiskan lebih sedikit waktu pada inti cepat dibandingkan dengan pada penjadwal bawaan.
- Bobot CPU milik cgroup tidak berpengaruh selama flow aktif.

## Lihat pula

- [flow-cpusched-mi4ag](https://github.com/galpt/flow-cpusched-mi4ag), penjadwal yang sama untuk Xiaomi Mi Router 4A Gigabit Edition v1
- [Penjadwal CFS](https://docs.kernel.org/scheduler/sched-design-CFS.html) dalam dokumentasi kernel Linux
- [Penjadwalan yang memperhitungkan kapasitas](https://docs.kernel.org/scheduler/sched-capacity.html) dalam dokumentasi kernel Linux

## Lisensi

flow-cpusched-reno5f merupakan *patch* untuk kernel Linux, dan karena itu tersedia di bawah lisensi yang sama, yaitu [GNU General Public License, hanya versi 2](LICENSE).
