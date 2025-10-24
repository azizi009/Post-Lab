# Post-Lab
Laporan praktikum matakuliah UCCN (Unified Communication &amp; Collaboration Networking), dilengkapi dengan data capture dan visualisasi trafik.

Nama : Aswan Muhammad Azizi

NPM  : 2310017514009

# 1. Pendahuluan
Analisis lalu lintas jaringan adalah proses penting dalam manajemen jaringan dan keamanan siber. Dengan memantau paket data yang mengalir, memungkinkan dapat mendiagnosis masalah, mengidentifikasi ancaman keamanan, dan memahami bagaimana aplikasi berkomunikasi. Wireshark adalah network protocol analyzer (penganalisis protokol jaringan) standar industri yang digunakan untuk menangkap dan memeriksa lalu lintas jaringan secara mendalam.

Tujuan dari praktikum ini adalah untuk menganalisis file capture (.pcapng) yang telah direkam. Analisis ini mencakup identifikasi host yang paling aktif, protokol yang paling banyak digunakan dan analisis lonjakan data.


# 2. Tools yang Digunakan
Analisis ini dilakukan dengan menggunakan perangkat keras dan perangkat lunak berikut:


**Perangkat Keras:** Laptop dengan spesifikasi:

OS: Windows 11 (64-bit, build 26200)

CPU: 12th Gen Intel(R) Core(TM) i3-1215U

**Perangkat Lunak:**

Wireshark: Versi 4.6.0

**Data:**

File Capture: post-lab.pcapng

# 3. Tahapan
Proses analisis data capture post-lab.pcapng dilakukan melalui beberapa tahapan menggunakan fitur-fitur Wireshark:

**1. Menjalankan aplikasi Wireshark di laptop.**

**2. Memulai Capture Data**

    • Memilih interface jaringan wifi
   
    • Klik Start Capturing Packets (logo sirip hiu)

**3. Aktivitas Selama Capture**

    • Mengakses browser di Microsoft Edge 
    
    • Mengakses halaman login web dari HP ke server lokal (laptop) menggunakan protokol HTTP.

**4. Setelah selesai, klik Stop Capturing Packets (Bentuk Persegi Empat Warna Merah) dan menyimpan file dengan nama post-lab.pcapng**

**5. Melihat Properti File: Menggunakan menu **Statistics > Capture File Properties** untuk mengetahui metadata capture, seperti total durasi, jumlah paket, dan waktu perekaman.**

**6. Menganalisis Hierarki Protokol: Menggunakan Statistics > Protocol Hierarchy untuk mendapatkan gambaran umum tentang protokol apa saja yang paling banyak digunakan dalam capture.**

**7. Mengidentifikasi Host Aktif: Menggunakan Statistics > Endpoints dan memilih tab IPv4 untuk mengurutkan daftar IP address berdasarkan jumlah paket atau data (bytes) untuk menemukan host yang paling aktif.**

**8. Menganalisis Grafik I/O: Menggunakan Statistics > I/O Graph untuk memvisualisasikan lalu lintas data (paket per detik) dari waktu ke waktu dan mengidentifikasi kapan puncak trafik terjadi.**

**9. Mencari Kredensial:**

    • Menerapkan display filter http.request.method == "POST" untuk menyaring paket yang mengirimkan data ke server laptop yang saya nyalakan.
    
    • Memeriksa detail paket yang relevan (dalam kasus ini, Paket 77) untuk menemukan data formulir (HTML Form URL Encoded).
    
    • Menganalisis data formulir tersebut untuk menemukan username dan password yang dikirim dalam bentuk clear text (teks biasa).

# 4. Hasil
Berdasarkan analisis file post-lab.pcapng, didapatkan temuan-temuan berikut:

**1. Durasi Capture dan IP Address Paling Aktif**

![Capture File Properties](file.png)

  • Total durasi perekaman adalah 381.591 detik (6 menit 21 detik). Total paket yang ditangkap adalah 2096 paket.

![Endpoints](endpoints.png)

  • IP address yang paling aktif dalam sesi capture ini adalah 192.168.1.15. IP ini mengirim dan menerima total 1.942 paket dengan total data sebesar 1 MB, yang merupakan jumlah tertinggi secara signifikan dibandingkan IP lainnya. Ini menunjukkan 192.168.1.15 adalah host utama yang sedang dimonitor.

**2. Protokol yang Digunakan**

![Protocol Hierarchy](hierarchy.png)

Analisis Protocol Hierarchy menunjukkan sebaran protokol sebagai berikut:

  • Network Layer: Didominasi oleh IPv4 (93.3% dari total paket), dengan sedikit trafik IPv6 (6.0%).

  • Transport Layer: Lalu lintas terbagi antara TCP (54.4% paket) dan UDP (38.7% paket).
  
  • Application Layer: Protokol aplikasi yang digunakan adalah:

    • QUIC (36.4%): Sering digunakan oleh layanan browser untuk trafik terenkripsi melalui UDP.
    • Transport Layer Security (TLS) (21.4%): Protokol enkripsi standar untuk HTTPS, berjalan di atas TCP.
    • Domain Name System (DNS) (3.3% gabungan IPv4 dan IPv6): Digunakan untuk menerjemahkan nama domain ke IP address.
    • Hypertext Transfer Protocol (HTTP) (0.4%): Protokol web standar yang tidak terenkripsi.

**3. Puncak Penggunaan Data**

![I/O Graph](graph.png)

Grafik I/O Graph menunjukkan lonjakan trafik yang sangat tajam, dimulai dari detik ke-290 hingga ke-292. Puncak tertinggi mencapai lebih dari 256 paket pada detik 291. Mengingat tingginya penggunaan protokol QUIC dan TLS lonjakan data ini kemungkinan besar disebabkan oleh aktivitas Memuat halaman web yang sangat kompleks dengan banyak aset media.

**4. Temuan Kredensial (Username dan Password)**

  • Temuan: Berhasil ditangkap sebuah transmisi data login yang dikirim tanpa enkripsidengan menggunakan display filter http.request.method == "POST" untuk menyaring paket yang mengirimkan data ke server laptop yang saya nyalakan.
  
  • Protokol: Data ini dikirim menggunakan protokol HTTP (bukan HTTPS).

  • Tujuan (Target): http://192.168.1.15/auth.php (sebuah server web di jaringan lokal laptop saya)

![Temuan Kredensial](kredensial.png)
  
  • Detail Paket:

    • username = "tester"
    • password = "pwtest"
    
Temuan ini secara jelas mendemonstrasikan bahaya menggunakan situs web yang tidak aman (HTTP). Siapapun yang berada di jaringan yang sama (misalnya, WiFi publik) dapat dengan mudah melakukan eavesdropping (menguping) dan mencuri informasi sensitif seperti nama pengguna dan kata sandi.

# 5. Kesimpulan dan Analisis
**Kesimpulan**

Analisis file post-lab.pcapng menggunakan Wireshark berhasil dilakukan. Berdasarkan data, dapat disimpulkan bahwa:

    1. Host lokal dengan IP 192.168.1.15 adalah perangkat yang paling aktif selama periode capture.
    2. Lalu lintas jaringan didominasi oleh trafik web terenkripsi (QUIC dan TLS) serta protokol DNS.
    3. Grafik I/O Graph menunjukkan lonjakan trafik yang sangat tajam, dimulai dari detik ke-290 hingga ke-292. Puncak tertinggi mencapai lebih dari 256 paket pada detik 291. Mengingat tingginya penggunaan protokol QUIC dan TLS lonjakan data ini kemungkinan besar disebabkan oleh aktivitas Memuat halaman web yang sangat kompleks dengan banyak aset media.
    4. Telah terbukti bahwa kredensial login (username dan password) dapat ditangkap dengan jelas ketika dikirim melalui protokol HTTP yang tidak terenkripsi.


**Analisis Keamanan**

Temuan pada poin 4 (penyadapan password) adalah yang paling menonjol dari perspektif keamanan. Ini menyoroti kerentanan fundamental dari protokol HTTP. Dalam skenario nyata, seorang penyerang di jaringan yang sama dapat menggunakan teknik ini untuk mengambil alih akun korban.

Sebagai mitigasi, ini menegaskan pentingnya implementasi HTTPS (HTTP Secure) secara universal. HTTPS menggunakan enkripsi TLS/SSL untuk membungkus data HTTP, sehingga data yang dikirim (termasuk password) menjadi teracak dan tidak dapat dibaca oleh pihak ketiga yang mencoba menyadap lalu lintas.


  
