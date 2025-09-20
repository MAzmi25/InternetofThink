<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kuis Pengetahuan Umum Dasar</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            background-color: #f0f0f0;
            margin: 0;
            padding: 20px;
            box-sizing: border-box;
        }

        .quiz-container {
            background-color: white;
            padding: 30px;
            border-radius: 10px;
            box-shadow: 0 0 15px rgba(0, 0, 0, 0.2);
            width: 100%;
            max-width: 600px;
            text-align: center;
        }

        h1 {
            color: #333;
            margin-bottom: 10px;
        }

        #completion-message {
            color: #28a745;
            font-size: 1.2em;
            font-weight: bold;
            margin-top: 5px;
            margin-bottom: 20px;
        }

        .question-counter-text {
            font-size: 0.9em;
            color: #666;
            margin-bottom: 20px;
        }

        #question-container {
            margin-bottom: 20px;
        }

        #question {
            font-size: 1.5em;
            font-weight: bold;
            margin-bottom: 25px;
            color: #444;
        }

        .btn-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 10px;
            margin-bottom: 20px;
        }

        .btn {
            background-color: #007bff;
            color: white;
            border: none;
            padding: 12px 15px;
            border-radius: 5px;
            cursor: pointer;
            font-size: 1em;
            transition: background-color 0.2s ease, box-shadow 0.2s ease;
            word-wrap: break-word;
            min-height: 50px;
            display: flex;
            align-items: center;
            justify-content: center;
            outline: none;
            font-weight: bold;
        }

        .btn:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q) { background-color: #007bff; }
        .btn:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):focus {
            background-color: #007bff;
            box-shadow: 0 0 0 3px rgba(0, 123, 255, 0.5);
        }
        .btn:not([disabled]):not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):hover {}
        .btn:not([disabled]):not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):focus:hover {
            background-color: #007bff;
            box-shadow: 0 0 0 3px rgba(0, 123, 255, 0.5);
        }

        .btn.correct { background-color: #28a745 !important; box-shadow: none; }
        .btn.correct:hover { background-color: #218838 !important; }
        .btn.correct:focus {
            background-color: #28a745 !important;
            box-shadow: 0 0 0 3px rgba(40, 167, 69, 0.6) !important;
        }

        .btn.wrong { background-color: #dc3545 !important; box-shadow: none; }
        .btn.wrong:hover { background-color: #c82333 !important; }
        .btn.wrong:focus {
            background-color: #dc3545 !important;
            box-shadow: 0 0 0 3px rgba(220, 53, 69, 0.6) !important;
        }

        .btn:disabled {
            cursor: not-allowed;
            opacity: 0.65;
        }
        /* Adjusted to not conflict with new button's disabled state if it's not a skip-btn or answer btn */
        .btn:disabled:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q) {
            background-color: #6c757d !important;
            color: #ccc !important;
        }


        .controls {
            display: flex;
            justify-content: center;
            gap: 10px;
        }

        #skip-navigation-controls {
            justify-content: space-between; /* Adjusted to space-around or similar if needed for 3 buttons */
            margin-top: 40px;
            margin-bottom: 10px;
        }

        .skip-btn { /* This style is for prev-50 and next-50 */
            background-color: #28a745; /* Green */
            color: white;
            padding: 8px 12px;
            font-size: 0.9em;
            min-width: 80px; /* Ensures same width for all skip-type buttons */
        }
        .skip-btn:hover {
            background-color: #218838; /* Darker Green */
            color: white;
        }
        .skip-btn:disabled { /* Default disabled for green skip buttons */
            background-color: #a3d8b0 !important;
            color: #e9f5ec !important;
            /* cursor: not-allowed; is inherited from .btn:disabled */
            /* opacity: 0.65; is inherited from .btn:disabled */
        }

        /* New button style for "Previous Question" */
        .btn-prev-q {
            background-color: #5F9EA0; /* CadetBlue - "biru terang" */
            color: white; /* Text color */
            padding: 8px 12px; /* Same padding as skip-btn */
            font-size: 0.9em; /* Same font size as skip-btn */
            min-width: 80px; /* Same min-width as skip-btn */
        }
        .btn-prev-q:hover:not([disabled]) {
            background-color: #4682B4; /* SteelBlue - darker for hover */
            color: white;
        }
        .btn-prev-q:disabled {
            background-color: #B0C4DE !important; /* LightSteelBlue - for disabled state */
            color: #666666 !important; /* Darker text for readability on light blue */
            /* opacity will be applied by .btn:disabled */
        }


        .hide { display: none !important; }
    </style>
</head>
<body>
    <div class="quiz-container">
        <h1>Pengetahuan Umum Dasar</h1>
        <p id="completion-message" class="hide">Selamat Kuis Sudah Selesai 🎉</p>
        <div id="initial-controls" class="controls">
            <button id="start-btn" class="btn">Mulai</button>
            <button id="continue-btn" class="btn hide">Lanjutkan</button>
        </div>
        <div id="question-counter" class="question-counter-text hide">0/0</div>
        <div id="question-container" class="hide">
            <div id="question">Kata Bahasa Inggris</div>
            <div id="answer-buttons" class="btn-grid">
            </div>
            <div id="skip-navigation-controls" class="controls hide">
                <button id="prev-50-btn" class="btn skip-btn">&laquo; 50</button>
                <button id="prev-question-btn" class="btn btn-prev-q">&lt;</button> <button id="next-50-btn" class="btn skip-btn">50 &raquo;</button>
            </div>
        </div>
    </div>

    <script>
        const startButton = document.getElementById('start-btn');
        const continueButton = document.getElementById('continue-btn');
        const initialControls = document.getElementById('initial-controls');
        const completionMessageElement = document.getElementById('completion-message');
        const questionContainerElement = document.getElementById('question-container');
        const questionElement = document.getElementById('question');
        const answerButtonsElement = document.getElementById('answer-buttons');
        const questionCounterElement = document.getElementById('question-counter');

        const skipNavigationControls = document.getElementById('skip-navigation-controls');
        const prev50Button = document.getElementById('prev-50-btn');
        const prevQuestionButton = document.getElementById('prev-question-btn'); // Referensi untuk tombol baru
        const next50Button = document.getElementById('next-50-btn');
        const JUMP_AMOUNT = 50;

        let orderedQuestions, currentQuestionIndex;
        let score = 0;
        let questionTimeout;

        // Daftar kata mentah dari PDF (Inggris: Indonesia) - Total 1580 kata
        const rawVocabularyList = [


  { "en": "Apa Itu Internet Of Things?", "id": "Jaringan Perangkat Fisik Yang Terhubung Internet." },
  { "en": "Apa Tujuan Utama IoT?", "id": "Mengumpulkan Dan Berbagi Data Secara Otomatis." },
  { "en": "Sebutkan Komponen Utama IoT?", "id": "Perangkat, Konektivitas, Platform, Dan Aplikasi." },
  { "en": "Apa Fungsi Sensor Pada IoT?", "id": "Mengumpulkan Data Dari Lingkungan Sekitar." },
  { "en": "Apa Itu Aktuator Dalam IoT?", "id": "Mengubah Sinyal Listrik Menjadi Gerakan Fisik." },
  { "en": "Apa Peran Konektivitas Dalam IoT?", "id": "Menghubungkan Perangkat Ke Jaringan Internet." },
  { "en": "Contoh Konektivitas Nirkabel IoT?", "id": "WiFi, Bluetooth, Seluler, LoRaWAN, Zigbee." },
  { "en": "Apa Itu Platform IoT?", "id": "Perangkat Lunak Pengelola Perangkat Dan Data." },
  { "en": "Apa Fungsi Aplikasi IoT?", "id": "Menyajikan Data Kepada Pengguna Akhir." },
  { "en": "Apa Yang Dimaksud Perangkat Tertanam?", "id": "Sistem Komputer Khusus Dalam Perangkat." },
  { "en": "Apa Itu Gateway IoT?", "id": "Jembatan Antara Perangkat Dan Cloud." },
  { "en": "Bagaimana Perangkat IoT Berkomunikasi?", "id": "Melalui Berbagai Protokol Komunikasi Nirkabel." },
  { "en": "Apa Itu Protokol MQTT?", "id": "Protokol Pesan Ringan Untuk Perangkat IoT." },
  { "en": "Apa Itu Protokol CoAP?", "id": "Protokol Aplikasi Terbatas Untuk Perangkat IoT." },
  { "en": "Mengapa IoT Penting?", "id": "Meningkatkan Efisiensi, Produktivitas, Dan Kenyamanan." },
  { "en": "Apa Contoh Aplikasi Smart Home?", "id": "Lampu Pintar, Termostat Pintar, Kunci Pintar." },
  { "en": "Apa Contoh IoT Dalam Industri?", "id": "Manufaktur Cerdas, Pertanian Presisi, Logistik Pintar." },
  { "en": "Apa Yang Dimaksud Edge Computing?", "id": "Memproses Data Dekat Sumbernya Langsung." },
  { "en": "Apa Keuntungan Edge Computing?", "id": "Mengurangi Latensi, Menghemat Bandwidth Jaringan." },
  { "en": "Apa Yang Dimaksud Cloud Computing?", "id": "Menyimpan Dan Memproses Data Di Server." },
  { "en": "Apa Peran Cloud Dalam IoT?", "id": "Penyimpanan, Analisis, Dan Visualisasi Data Besar." },
  { "en": "Apa Tantangan Keamanan IoT?", "id": "Melindungi Perangkat Dari Serangan Siber." },
  { "en": "Apa Itu Enkripsi Data?", "id": "Mengamankan Data Dengan Menggunakan Kode Rahasia." },
  { "en": "Apa Itu Otentikasi Perangkat?", "id": "Memverifikasi Identitas Perangkat Yang Terhubung." },
  { "en": "Apa Isu Privasi Dalam IoT?", "id": "Perlindungan Data Pribadi Yang Dikumpulkan Perangkat." },
  { "en": "Apa Itu Big Data IoT?", "id": "Volume Data Besar Dari Perangkat IoT." },
  { "en": "Bagaimana Analitik Data IoT Digunakan?", "id": "Menemukan Pola Dan Wawasan Dari Data." },
  { "en": "Apa Itu Machine Learning?", "id": "Sistem Belajar Dari Data Tanpa Diprogram." },
  { "en": "Bagaimana Machine Learning Digunakan IoT?", "id": "Untuk Prediksi, Otomatisasi, Dan Analisis Cerdas." },
  { "en": "Apa Itu Interoperabilitas IoT?", "id": "Kemampuan Perangkat Berbeda Untuk Bekerja Sama." },
  { "en": "Mengapa Standar IoT Penting?", "id": "Memastikan Interoperabilitas Antar Perangkat Dan Platform." },
  { "en": "Sebutkan Badan Standarisasi IoT?", "id": "IETF, IEEE, OneM2M, Dan Lainnya." },
  { "en": "Apa Itu Wearable Device?", "id": "Perangkat Elektronik Yang Dikenakan Di Tubuh." },
  { "en": "Contoh Perangkat Wearable IoT?", "id": "Jam Tangan Pintar, Pelacak Kebugaran." },
  { "en": "Apa Itu Smart City?", "id": "Kota Yang Menggunakan Teknologi IoT Cerdas." },
  { "en": "Bagaimana IoT Membantu Smart City?", "id": "Manajemen Lalu Lintas, Limbah, Dan Energi." },
  { "en": "Apa Itu Industrial IoT (IIoT)?", "id": "Aplikasi IoT Dalam Sektor Industri Manufaktur." },
  { "en": "Apa Manfaat IIoT?", "id": "Meningkatkan Efisiensi Operasional Dan Keselamatan Kerja." },
  { "en": "Apa Itu Jaringan Sensor Nirkabel?", "id": "Jaringan Sensor Yang Berkomunikasi Secara Nirkabel." },
  { "en": "Apa Hubungannya Dengan IoT?", "id": "Merupakan Fondasi Untuk Banyak Aplikasi IoT." },
  { "en": "Apa Itu Firmware?", "id": "Perangkat Lunak Yang Tertanam Di Perangkat." },
  { "en": "Mengapa Pembaruan Firmware Penting?", "id": "Untuk Keamanan Dan Penambahan Fitur Baru." },
  { "en": "Apa Itu API?", "id": "Antarmuka Untuk Program Berinteraksi Satu Sama Lain." },
  { "en": "Bagaimana API Digunakan Dalam IoT?", "id": "Menghubungkan Perangkat, Aplikasi, Dan Layanan Berbeda." },
  { "en": "Apa Itu Skalabilitas IoT?", "id": "Kemampuan Sistem Menangani Banyak Perangkat." },
  { "en": "Mengapa Skalabilitas Penting Untuk IoT?", "id": "Karena Jumlah Perangkat Terus Bertambah Pesat." },
  { "en": "Apa Perbedaan IoT Dan M2M?", "id": "IoT Lebih Luas, Terhubung Ke Internet." },
  { "en": "Apa Itu M2M?", "id": "Komunikasi Langsung Antara Dua Mesin." },
  { "en": "Apa Itu Digital Twin?", "id": "Representasi Virtual Dari Objek Fisik." },
  { "en": "Bagaimana Digital Twin Digunakan IoT?", "id": "Untuk Simulasi, Pemantauan, Dan Analisis Kinerja." },
  { "en": "Apa Sumber Daya Utama Perangkat?", "id": "Daya Pemrosesan, Memori, Dan Energi Baterai." },
  { "en": "Mengapa Manajemen Energi Penting?", "id": "Untuk Memperpanjang Masa Pakai Baterai Perangkat." },
  { "en": "Apa Itu RFID?", "id": "Identifikasi Frekuensi Radio Untuk Melacak Objek." },
  { "en": "Apa Itu NFC?", "id": "Komunikasi Jarak Dekat Untuk Pertukaran Data." },
  { "en": "Bagaimana GPS Digunakan Dalam IoT?", "id": "Untuk Melacak Lokasi Aset Dan Perangkat." },
  { "en": "Apa Itu Mikrokontroler?", "id": "Komputer Kecil Dalam Satu Sirkuit Terpadu." },
  { "en": "Contoh Mikrokontroler Populer?", "id": "Arduino, Raspberry Pi, ESP32, Dan Lainnya." },
  { "en": "Apa Itu Sistem Operasi Real-Time?", "id": "Sistem Operasi Untuk Aplikasi Peka Waktu." },
  { "en": "Mengapa RTOS Digunakan Di IoT?", "id": "Menjamin Respon Cepat Dan Terprediksi." },
  { "en": "Apa Itu Data Telemetri?", "id": "Data Yang Dikirim Dari Lokasi Jauh." },
  { "en": "Apa Itu Arsitektur IoT?", "id": "Kerangka Kerja Yang Mendefinisikan Struktur Sistem." },
  { "en": "Sebutkan Lapisan Arsitektur IoT?", "id": "Persepsi, Jaringan, Pemrosesan, Dan Aplikasi." },
  { "en": "Apa Fungsi Lapisan Persepsi?", "id": "Mengumpulkan Data Menggunakan Sensor Dan Perangkat." },
  { "en": "Apa Fungsi Lapisan Jaringan?", "id": "Mentransmisikan Data Ke Sistem Pemrosesan." },
  { "en": "Apa Fungsi Lapisan Pemrosesan?", "id": "Menyimpan, Menganalisis, Dan Memproses Data." },
  { "en": "Apa Fungsi Lapisan Aplikasi?", "id": "Menyediakan Layanan Spesifik Untuk Pengguna." },
  { "en": "Apa Itu IPv6?", "id": "Versi Protokol Internet Terbaru Dengan Alamat." },
  { "en": "Mengapa IPv6 Penting Untuk IoT?", "id": "Menyediakan Ruang Alamat Untuk Miliaran Perangkat." },
  { "en": "Apa Itu 6LoWPAN?", "id": "Protokol Untuk Menjalankan IPv6 Di Jaringan." },
  { "en": "Apa Itu Bluetooth Low Energy?", "id": "Versi Bluetooth Hemat Energi Untuk IoT." },
  { "en": "Apa Itu Zigbee?", "id": "Protokol Jaringan Nirkabel Daya Rendah." },
  { "en": "Apa Itu Z-Wave?", "id": "Protokol Nirkabel Terutama Untuk Otomasi Rumah." },
  { "en": "Apa Itu LoRaWAN?", "id": "Protokol Jaringan Jarak Jauh Daya Rendah." },
  { "en": "Apa Keunggulan LoRaWAN?", "id": "Jangkauan Luas Dan Konsumsi Daya Rendah." },
  { "en": "Apa Itu Jaringan Seluler IoT?", "id": "NB-IoT Dan LTE-M Untuk Perangkat." },
  { "en": "Apa Itu Latensi?", "id": "Waktu Tunda Dalam Transmisi Data." },
  { "en": "Mengapa Latensi Rendah Penting?", "id": "Untuk Aplikasi Real-Time Seperti Mobil Otonom." },
  { "en": "Apa Itu Bandwidth?", "id": "Kapasitas Maksimal Transfer Data Jaringan." },
  { "en": "Bagaimana IoT Mempengaruhi Kebutuhan Bandwidth?", "id": "Meningkatkan Permintaan Karena Banyaknya Data." },
  { "en": "Apa Itu Broker MQTT?", "id": "Server Pusat Yang Menerima Dan Mengirim Pesan." },
  { "en": "Apa Itu Topik MQTT?", "id": "Label Untuk Mengkategorikan Dan Menyaring Pesan." },
  { "en": "Apa Itu Model Publish-Subscribe?", "id": "Pola Komunikasi Antara Penerbit Dan Pelanggan." },
  { "en": "Bagaimana IoT Menggunakan Model Ini?", "id": "Perangkat Mempublikasikan Data, Aplikasi Berlangganan Data." },
  { "en": "Apa Itu Kualitas Layanan MQTT?", "id": "Tingkat Jaminan Pengiriman Pesan Yang Diinginkan." },
  { "en": "Apa Itu Visualisasi Data?", "id": "Menampilkan Data Dalam Bentuk Grafik Visual." },
  { "en": "Mengapa Visualisasi Data IoT Penting?", "id": "Memudahkan Pemahaman Pola Dan Tren Data." },
  { "en": "Apa Itu Dasbor IoT?", "id": "Antarmuka Visual Untuk Memantau Dan Mengontrol." },
  { "en": "Apa Itu Prediksi Pemeliharaan?", "id": "Menggunakan Data Untuk Memprediksi Kegagalan Mesin." },
  { "en": "Bagaimana IoT Memungkinkan Prediksi Pemeliharaan?", "id": "Sensor Memantau Kondisi Mesin Secara Real-Time." },
  { "en": "Apa Itu Pertanian Presisi?", "id": "Menggunakan Teknologi Untuk Mengoptimalkan Pertanian." },
  { "en": "Bagaimana IoT Digunakan Dalam Pertanian?", "id": "Sensor Memantau Tanah, Cuaca, Dan Tanaman." },
  { "en": "Apa Itu Rantai Pasokan Cerdas?", "id": "Menggunakan IoT Untuk Melacak Barang." },
  { "en": "Apa Manfaat Rantai Pasokan Cerdas?", "id": "Meningkatkan Visibilitas, Efisiensi, Dan Keamanan." },
  { "en": "Apa Itu Kesehatan Terhubung?", "id": "Penggunaan IoT Untuk Pemantauan Kesehatan Jarak Jauh." },
  { "en": "Apa Contoh Perangkat Kesehatan IoT?", "id": "Monitor Glukosa, Monitor Jantung, Pil Pintar." },
  { "en": "Apa Itu Kendaraan Terhubung?", "id": "Mobil Yang Terhubung Ke Internet." },
  { "en": "Apa Kemampuan Kendaraan Terhubung?", "id": "Navigasi Real-Time, Diagnostik Jarak Jauh." },
  { "en": "Apa Itu Jaringan Ad Hoc?", "id": "Jaringan Nirkabel Tanpa Infrastruktur Tetap." },
  { "en": "Bagaimana Jaringan Ad Hoc Bekerja?", "id": "Perangkat Berkomunikasi Langsung Satu Sama Lain." },
  { "en": "Apa Itu Komputasi Terdistribusi?", "id": "Sistem Dengan Komponen Di Komputer Berbeda." },
  { "en": "Bagaimana IoT Menggunakan Komputasi Terdistribusi?", "id": "Memproses Data Di Berbagai Lokasi Jaringan." },
  { "en": "Apa Itu Fog Computing?", "id": "Lapisan Komputasi Antara Edge Dan Cloud." },
  { "en": "Apa Tujuan Fog Computing?", "id": "Mengurangi Beban Cloud, Meningkatkan Respon." },
  { "en": "Apa Itu Otomatisasi Proses Robotik?", "id": "Menggunakan Robot Perangkat Lunak Untuk Otomatisasi." },
  { "en": "Apa Peran IoT Dalam RPA?", "id": "Menyediakan Data Real-Time Untuk Proses Otomatis." },
  { "en": "Apa Itu Kecerdasan Buatan (AI)?", "id": "Kecerdasan Yang Ditunjukkan Oleh Mesin." },
  { "en": "Bagaimana AI Dan IoT Bekerja Sama?", "id": "AI Menganalisis Data IoT Untuk Keputusan." },
  { "en": "Apa Itu Jaringan Saraf Tiruan?", "id": "Model Komputasi Yang Terinspirasi Otak Manusia." },
  { "en": "Bagaimana JST Digunakan Dalam IoT?", "id": "Untuk Pengenalan Pola Dan Klasifikasi Data." },
  { "en": "Apa Itu Pembelajaran Mendalam?", "id": "Sub-Bidang Machine Learning Dengan Jaringan Dalam." },
  { "en": "Apa Aplikasi Deep Learning Di IoT?", "id": "Pengenalan Gambar, Suara, Dan Analisis Kompleks." },
  { "en": "Apa Itu Blockchain?", "id": "Buku Besar Digital Terdistribusi Yang Aman." },
  { "en": "Bagaimana Blockchain Dapat Digunakan IoT?", "id": "Meningkatkan Keamanan Dan Transparansi Transaksi Data." },
  { "en": "Apa Itu Kontrak Pintar?", "id": "Kontrak Otomatis Yang Dijalankan Di Blockchain." },
  { "en": "Apa Peran Kontrak Pintar IoT?", "id": "Mengotomatiskan Perjanjian Dan Interaksi Antar Perangkat." },
  { "en": "Apa Itu Kerentanan Zero-Day?", "id": "Celah Keamanan Yang Belum Diketahui Pengembang." },
  { "en": "Bagaimana Melindungi Perangkat Dari Serangan?", "id": "Dengan Pembaruan Keamanan Dan Perangkat Lunak." },
  { "en": "Apa Itu Botnet IoT?", "id": "Jaringan Perangkat IoT Yang Terinfeksi Malware." },
  { "en": "Apa Tujuan Botnet IoT?", "id": "Meluncurkan Serangan Siber Skala Besar (DDoS)." },
  { "en": "Apa Itu Serangan DDoS?", "id": "Membanjiri Server Dengan Lalu Lintas Palsu." },
  { "en": "Bagaimana Mencegah Perangkat Menjadi Botnet?", "id": "Mengubah Kata Sandi Default, Memperbarui Firmware." },
  { "en": "Apa Itu Manajemen Identitas Dan Akses?", "id": "Mengontrol Siapa Yang Dapat Mengakses Perangkat." },
  { "en": "Mengapa IAM Penting Untuk IoT?", "id": "Mencegah Akses Tidak Sah Ke Data Sensitif." },
  { "en": "Apa Itu Infrastruktur Kunci Publik?", "id": "Sistem Untuk Mengelola Kunci Kriptografi Digital." },
  { "en": "Bagaimana PKI Meningkatkan Keamanan IoT?", "id": "Dengan Otentikasi Perangkat Dan Enkripsi Data." },
  { "en": "Apa Itu Sertifikat Digital?", "id": "File Elektronik Untuk Memverifikasi Identitas Online." },
  { "en": "Apa Itu Root of Trust?", "id": "Komponen Perangkat Keras Yang Selalu Dipercaya." },
  { "en": "Mengapa RoT Penting Untuk Keamanan?", "id": "Menyediakan Fondasi Aman Untuk Semua Operasi." },
  { "en": "Apa Itu Pembaruan Over-The-Air?", "id": "Mengirimkan Pembaruan Perangkat Lunak Secara Nirkabel." },
  { "en": "Apa Manfaat Pembaruan OTA?", "id": "Memudahkan Pemeliharaan Dan Peningkatan Perangkat." },
  { "en": "Apa Itu Analisis Prediktif?", "id": "Menggunakan Data Historis Untuk Memprediksi Masa Depan." },
  { "en": "Bagaimana Analisis Prediktif Digunakan IoT?", "id": "Untuk Memprediksi Kegagalan, Permintaan, Dan Tren." },
  { "en": "Apa Itu Analisis Preskriptif?", "id": "Memberikan Rekomendasi Tindakan Berdasarkan Analisis." },
  { "en": "Contoh Analisis Preskriptif Dalam IoT?", "id": "Menyarankan Jadwal Pemeliharaan Optimal Mesin." },
  { "en": "Apa Itu Etika IoT?", "id": "Prinsip Moral Yang Mengatur Penggunaan IoT." },
  { "en": "Apa Saja Isu Etis Utama IoT?", "id": "Privasi, Pengawasan, Bias Algoritma, Dan Otonomi." },
  { "en": "Apa Itu Kesenjangan Digital?", "id": "Kesenjangan Akses Teknologi Antar Kelompok." },
  { "en": "Bagaimana IoT Dapat Mempengaruhi Kesenjangan?", "id": "Dapat Memperburuk Atau Mengurangi Kesenjangan." },
  { "en": "Apa Itu Ekonomi Berbagi?", "id": "Model Ekonomi Berbasis Akses Daripada Kepemilikan." },
  { "en": "Bagaimana IoT Mendukung Ekonomi Berbagi?", "id": "Memungkinkan Berbagi Aset Seperti Mobil, Rumah." },
  { "en": "Apa Itu Data Terstruktur?", "id": "Data Yang Terorganisir Dalam Format Tertentu." },
  { "en": "Apa Itu Data Tidak Terstruktur?", "id": "Data Tanpa Format Tertentu, Seperti Teks." },
  { "en": "Jenis Data Apa Yang Dihasilkan IoT?", "id": "Campuran Data Terstruktur Dan Tidak Terstruktur." },
  { "en": "Apa Itu Gudang Data?", "id": "Sistem Untuk Menyimpan Dan Menganalisis Data." },
  { "en": "Apa Itu Danau Data?", "id": "Penyimpanan Data Mentah Dalam Format Aslinya." },
  { "en": "Apa Perbedaan Keduanya?", "id": "Gudang Data Terstruktur, Danau Data Fleksibel." },
  { "en": "Apa Itu Protokol Komunikasi?", "id": "Aturan Yang Mengatur Pertukaran Data." },
  { "en": "Apa Itu Model OSI?", "id": "Model Konseptual Tujuh Lapisan Untuk Jaringan." },
  { "en": "Bagaimana Model OSI Relevan IoT?", "id": "Memberikan Kerangka Untuk Memahami Komunikasi Jaringan." },
  { "en": "Apa Itu Lapisan Fisik?", "id": "Lapisan Transmisi Bit Mentah Melalui Media." },
  { "en": "Apa Itu Lapisan Tautan Data?", "id": "Mengelola Transfer Data Antar Node Jaringan." },
  { "en": "Apa Itu Lapisan Jaringan?", "id": "Mengatur Pengalamatan Dan Perutean Paket Data." },
  { "en": "Apa Itu Lapisan Transportasi?", "id": "Menyediakan Koneksi Ujung Ke Ujung Andal." },
  { "en": "Apa Itu Lapisan Sesi?", "id": "Mengelola Dialog Antar Komputer Yang Berkomunikasi." },
  { "en": "Apa Itu Lapisan Presentasi?", "id": "Menerjemahkan, Mengenkripsi, Dan Mengkompresi Data." },
  { "en": "Apa Itu Lapisan Aplikasi?", "id": "Menyediakan Layanan Jaringan Untuk Aplikasi Pengguna." },
  { "en": "Apa Itu TCP?", "id": "Protokol Kontrol Transmisi, Koneksi Andal." },
  { "en": "Apa Itu UDP?", "id": "Protokol Datagram Pengguna, Koneksi Tidak Andal." },
  { "en": "Kapan UDP Digunakan Di IoT?", "id": "Untuk Streaming Data Real-Time, Toleran Kehilangan." },
  { "en": "Apa Itu HTTP?", "id": "Protokol Transfer Hiperteks Untuk World Wide Web." },
  { "en": "Apakah HTTP Cocok Untuk IoT?", "id": "Kurang Efisien Untuk Perangkat Terbatas." },
  { "en": "Apa Itu WebSocket?", "id": "Protokol Komunikasi Dua Arah Melalui TCP." },
  { "en": "Apa Keuntungan WebSocket Untuk IoT?", "id": "Komunikasi Real-Time Dengan Overhead Rendah." },
  { "en": "Apa Itu RESTful API?", "id": "Gaya Arsitektur Untuk Merancang Aplikasi Jaringan." },
  { "en": "Apa Prinsip Desain REST?", "id": "Tanpa Status, Dapat Di-Cache, Berlapis, Antarmuka Seragam." },
  { "en": "Apa Itu JSON?", "id": "Format Pertukaran Data Ringan Yang Mudah Dibaca." },
  { "en": "Mengapa JSON Populer Di IoT?", "id": "Mudah Diproses Oleh Mesin Dan Manusia." },
  { "en": "Apa Itu XML?", "id": "Bahasa Markah Yang Dapat Diperluas, Format Data." },
  { "en": "Apa Perbedaan JSON Dan XML?", "id": "JSON Lebih Ringkas Dan Kurang Bertele-tele." },
  { "en": "Apa Itu Platform Sebagai Layanan?", "id": "Menyediakan Platform Untuk Mengembangkan Dan Menjalankan." },
  { "en": "Apa Itu Perangkat Lunak Sebagai Layanan?", "id": "Menyediakan Aplikasi Perangkat Lunak Melalui Internet." },
  { "en": "Apa Itu Infrastruktur Sebagai Layanan?", "id": "Menyediakan Sumber Daya Komputasi Virtual." },
  { "en": "Layanan Cloud Apa Yang Digunakan IoT?", "id": "IaaS, PaaS, Dan SaaS Untuk Berbagai Kebutuhan." },
  { "en": "Contoh Platform IoT Populer?", "id": "AWS IoT, Google Cloud IoT, Microsoft Azure IoT." },
  { "en": "Apa Itu Ekosistem IoT?", "id": "Jaringan Perusahaan, Pengembang, Dan Pengguna." },
  { "en": "Mengapa Ekosistem Terbuka Penting?", "id": "Mendorong Inovasi, Interoperabilitas, Dan Kolaborasi." },
  { "en": "Apa Itu Open Source?", "id": "Perangkat Lunak Dengan Kode Sumber Terbuka." },
  { "en": "Apa Peran Open Source IoT?", "id": "Mempercepat Pengembangan Dan Mengurangi Biaya." },
  { "en": "Apa Itu Standar De Facto?", "id": "Standar Yang Diterima Luas Karena Penggunaan." },
  { "en": "Apa Itu Standar De Jure?", "id": "Standar Yang Ditetapkan Oleh Badan Resmi." },
  { "en": "Apa Itu Hak Kekayaan Intelektual?", "id": "Hak Hukum Atas Ciptaan Pikiran Manusia." },
  { "en": "Bagaimana HKI Berlaku Untuk IoT?", "id": "Melindungi Inovasi Perangkat Keras Dan Lunak." },
  { "en": "Apa Itu Paten?", "id": "Hak Eksklusif Untuk Membuat, Menggunakan, Menjual Invensi." },
  { "en": "Apa Itu Hak Cipta?", "id": "Hak Hukum Untuk Melindungi Karya Tulis." },
  { "en": "Apa Itu Merek Dagang?", "id": "Simbol Yang Mengidentifikasi Dan Membedakan Produk." },
  { "en": "Apa Itu Regulasi Data?", "id": "Aturan Yang Mengatur Pengumpulan, Penggunaan Data." },
  { "en": "Contoh Regulasi Data Penting?", "id": "GDPR Di Eropa, CCPA Di California." },
  { "en": "Apa Itu Kedaulatan Data?", "id": "Data Tunduk Pada Hukum Negara Tempatnya." },
  { "en": "Apa Implikasinya Bagi IoT Global?", "id": "Perusahaan Harus Mematuhi Berbagai Hukum Data." },
  { "en": "Apa Itu Sensor Suhu?", "id": "Mengukur Tingkat Panas Atau Dingin." },
  { "en": "Apa Itu Sensor Kelembaban?", "id": "Mengukur Kadar Uap Air Di Udara." },
  { "en": "Apa Itu Sensor Tekanan?", "id": "Mengukur Gaya Yang Diterapkan Pada Permukaan." },
  { "en": "Apa Itu Sensor Cahaya?", "id": "Mendeteksi Intensitas Cahaya Di Sekitar." },
  { "en": "Apa Itu Sensor Gerak?", "id": "Mendeteksi Adanya Gerakan Fisik Objek." },
  { "en": "Apa Itu Akselerometer?", "id": "Mengukur Percepatan Atau Getaran Suatu Objek." },
  { "en": "Apa Itu Giroskop?", "id": "Mengukur Orientasi Dan Kecepatan Sudut." },
  { "en": "Apa Itu Magnetometer?", "id": "Mengukur Kekuatan Dan Arah Medan Magnet." },
  { "en": "Apa Itu Sensor Proksimitas?", "id": "Mendeteksi Kehadiran Objek Tanpa Kontak Fisik." },
  { "en": "Apa Itu Sensor Gas?", "id": "Mendeteksi Keberadaan Berbagai Jenis Gas." },
  { "en": "Apa Itu Sensor Inframerah?", "id": "Mendeteksi Radiasi Inframerah Yang Dipancarkan." },
  { "en": "Apa Itu Sensor Ultrasonik?", "id": "Menggunakan Gelombang Suara Untuk Mengukur Jarak." },
  { "en": "Apa Itu Sensor Optik?", "id": "Menggunakan Cahaya Untuk Mendeteksi Berbagai Atribut." },
  { "en": "Apa Itu Sensor Akustik?", "id": "Mengubah Gelombang Suara Menjadi Sinyal Listrik." },
  { "en": "Apa Itu Kalibrasi Sensor?", "id": "Menyesuaikan Sensor Agar Memberikan Bacaan Akurat." },
  { "en": "Mengapa Kalibrasi Sensor Penting?", "id": "Untuk Memastikan Keandalan Dan Akurasi Data." },
  { "en": "Apa Itu Fusi Sensor?", "id": "Menggabungkan Data Dari Beberapa Sensor Berbeda." },
  { "en": "Apa Manfaat Fusi Sensor?", "id": "Memberikan Pemahaman Yang Lebih Lengkap." },
  { "en": "Apa Itu Akuator Linier?", "id": "Menciptakan Gerakan Dalam Garis Lurus." },
  { "en": "Apa Itu Motor Servo?", "id": "Aktuator Putar Dengan Kontrol Posisi Tepat." },
  { "en": "Apa Itu Motor Stepper?", "id": "Motor Listrik Yang Bergerak Dalam Langkah-Langkah." },
  { "en": "Apa Itu Solenoid?", "id": "Aktuator Yang Menghasilkan Medan Magnet." },
  { "en": "Apa Itu Relay?", "id": "Saklar Yang Dioperasikan Secara Elektromagnetik." },
  { "en": "Bagaimana Aktuator Mengontrol Lingkungan Fisik?", "id": "Dengan Menghidupkan, Mematikan, Atau Menyesuaikan Perangkat." },
  { "en": "Apa Itu Sistem Kontrol Loop Tertutup?", "id": "Sistem Yang Menggunakan Umpan Balik." },
  { "en": "Bagaimana IoT Menggunakan Loop Tertutup?", "id": "Sensor Memberi Umpan Balik Ke Aktuator." },
  { "en": "Apa Itu Sistem Kontrol Loop Terbuka?", "id": "Sistem Kontrol Tanpa Umpan Balik." },
  { "en": "Apa Kelemahan Loop Terbuka?", "id": "Tidak Dapat Mengoreksi Kesalahan Atau Gangguan." },
  { "en": "Apa Itu Antarmuka Manusia-Mesin?", "id": "Antarmuka Pengguna Untuk Berinteraksi Dengan Mesin." },
  { "en": "Contoh HMI Dalam IoT?", "id": "Aplikasi Ponsel Cerdas, Dasbor Web." },
  { "en": "Apa Itu Pengalaman Pengguna?", "id": "Bagaimana Pengguna Merasa Saat Menggunakan Sistem." },
  { "en": "Mengapa UX Penting Untuk IoT?", "id": "Mendorong Adopsi Dan Kepuasan Pengguna." },
  { "en": "Apa Itu Antarmuka Pengguna Suara?", "id": "Berinteraksi Dengan Sistem Menggunakan Perintah Suara." },
  { "en": "Contoh VUI Dalam IoT?", "id": "Asisten Virtual Seperti Alexa Atau Google Assistant." },
  { "en": "Apa Itu Pemrosesan Bahasa Alami?", "id": "Kemampuan Komputer Memahami Bahasa Manusia." },
  { "en": "Bagaimana NLP Digunakan Di IoT?", "id": "Untuk Memungkinkan Interaksi Berbasis Suara." },
  { "en": "Apa Itu Visi Komputer?", "id": "Kemampuan Komputer Untuk 'Melihat' Dunia." },
  { "en": "Bagaimana Visi Komputer Digunakan IoT?", "id": "Analisis Video Dari Kamera Keamanan Pintar." },
  { "en": "Apa Itu Arsitektur Berbasis Peristiwa?", "id": "Arsitektur Perangkat Lunak Yang Mendorong Peristiwa." },
  { "en": "Bagaimana EDA Relevan Dengan IoT?", "id": "Sistem Bereaksi Terhadap Peristiwa Dari Sensor." },
  { "en": "Apa Itu Message Queue?", "id": "Penyimpanan Sementara Untuk Pesan Antar Aplikasi." },
  { "en": "Mengapa Antrian Pesan Berguna IoT?", "id": "Menangani Komunikasi Asinkron Dan Beban Puncak." },
  { "en": "Apa Itu Provisi Perangkat?", "id": "Proses Menyiapkan Perangkat Di Jaringan." },
  { "en": "Apa Langkah-Langkah Dalam Provisi?", "id": "Konfigurasi, Otentikasi, Dan Registrasi Perangkat." },
  { "en": "Apa Itu Manajemen Siklus Hidup Perangkat?", "id": "Mengelola Perangkat Dari Provisi Hingga Pensiun." },
  { "en": "Tahapan Siklus Hidup Perangkat?", "id": "Penyebaran, Operasi, Pemeliharaan, Dan Penonaktifan." },
  { "en": "Apa Itu Kelelahan Baterai?", "id": "Penurunan Kapasitas Baterai Seiring Waktu." },
  { "en": "Bagaimana Mengoptimalkan Masa Pakai Baterai?", "id": "Menggunakan Mode Tidur, Protokol Hemat Energi." },
  { "en": "Apa Itu Mode Tidur (Sleep Mode)?", "id": "Status Daya Rendah Saat Perangkat Diam." },
  { "en": "Apa Itu Jaringan Mesh?", "id": "Semua Perangkat Terhubung Satu Sama Lain." },
  { "en": "Apa Keuntungan Jaringan Mesh?", "id": "Andal, Jangkauan Luas, Dan Menyembuhkan Diri." },
  { "en": "Apa Itu Topologi Bintang?", "id": "Semua Perangkat Terhubung Ke Hub Pusat." },
  { "en": "Apa Kelemahan Topologi Bintang?", "id": "Kegagalan Hub Pusat Melumpuhkan Seluruh Jaringan." },
  { "en": "Apa Itu Topologi Bus?", "id": "Semua Perangkat Terhubung Ke Satu Kabel." },
  { "en": "Apa Itu Topologi Cincin?", "id": "Setiap Perangkat Terhubung Ke Dua Tetangga." },
  { "en": "Topologi Mana Yang Umum IoT?", "id": "Bintang Dan Mesh Paling Sering Digunakan." },
  { "en": "Apa Itu Interferensi Frekuensi Radio?", "id": "Gangguan Sinyal Nirkabel Dari Sumber Lain." },
  { "en": "Bagaimana Mengurangi Interferensi RF?", "id": "Pemilihan Saluran, Perisai, Dan Desain Antena." },
  { "en": "Apa Itu Spektrum Nirkabel?", "id": "Rentang Frekuensi Radio Yang Tersedia." },
  { "en": "Siapa Yang Mengatur Spektrum Nirkabel?", "id": "Badan Regulasi Pemerintah Di Setiap Negara." },
  { "en": "Apa Itu Pita Frekuensi Berlisensi?", "id": "Frekuensi Yang Memerlukan Lisensi Untuk Digunakan." },
  { "en": "Apa Itu Pita Frekuensi Tanpa Lisensi?", "id": "Frekuensi Terbuka Untuk Penggunaan Publik." },
  { "en": "Contoh Pita Tanpa Lisensi?", "id": "2.4 GHz (WiFi, Bluetooth) Dan 900 MHz." },
  { "en": "Apa Itu Pengujian Penetrasi?", "id": "Simulasi Serangan Siber Untuk Menemukan Kerentanan." },
  { "en": "Mengapa Pentest Penting Untuk IoT?", "id": "Mengidentifikasi Dan Memperbaiki Celah Keamanan." },
  { "en": "Apa Itu Model Ancaman?", "id": "Proses Mengidentifikasi Dan Menganalisis Potensi Ancaman." },
  { "en": "Apa Itu Penilaian Risiko?", "id": "Mengevaluasi Kemungkinan Dan Dampak Dari Ancaman." },
  { "en": "Apa Itu Mitigasi Risiko?", "id": "Tindakan Untuk Mengurangi Kemungkinan Atau Dampak." },
  { "en": "Apa Itu Sistem Deteksi Intrusi?", "id": "Memantau Jaringan Untuk Aktivitas Mencurigakan." },
  { "en": "Apa Itu Sistem Pencegahan Intrusi?", "id": "Mendeteksi Dan Memblokir Upaya Intrusi." },
  { "en": "Apa Itu Honeypot?", "id": "Sistem Umpan Untuk Menarik Penyerang Siber." },
  { "en": "Apa Tujuan Honeypot?", "id": "Mempelajari Taktik Penyerang Dan Mengalihkan Perhatian." },
  { "en": "Apa Itu Forensik Digital?", "id": "Ilmu Mengumpulkan Dan Menganalisis Bukti Digital." },
  { "en": "Bagaimana Forensik Berlaku Untuk IoT?", "id": "Menyelidiki Insiden Keamanan Yang Melibatkan Perangkat." },
  { "en": "Apa Itu Rantai Pasokan Perangkat Keras?", "id": "Proses Dari Desain Hingga Distribusi Perangkat." },
  { "en": "Apa Risiko Keamanan Rantai Pasokan?", "id": "Komponen Palsu Atau Perangkat Lunak Berbahaya." },
  { "en": "Apa Itu Kriptografi?", "id": "Ilmu Dan Seni Komunikasi Yang Aman." },
  { "en": "Apa Itu Enkripsi Simetris?", "id": "Menggunakan Kunci Yang Sama Untuk Enkripsi." },
  { "en": "Apa Itu Enkripsi Asimetris?", "id": "Menggunakan Kunci Publik Dan Kunci Privat." },
  { "en": "Algoritma Enkripsi Simetris Umum?", "id": "AES (Advanced Encryption Standard) Adalah Umum." },
  { "en": "Algoritma Enkripsi Asimetris Umum?", "id": "RSA Dan Kurva Elips (ECC) Populer." },
  { "en": "Apa Itu Fungsi Hash?", "id": "Mengubah Data Menjadi String Berukuran Tetap." },
  { "en": "Apa Sifat Fungsi Hash?", "id": "Deterministik, Cepat, Dan Tahan Terhadap Tabrakan." },
  { "en": "Bagaimana Hash Digunakan Dalam Keamanan?", "id": "Untuk Integritas Data Dan Penyimpanan Kata Sandi." },
  { "en": "Apa Itu Tanda Tangan Digital?", "id": "Memastikan Keaslian Dan Integritas Pesan Digital." },
  { "en": "Bagaimana Tanda Tangan Digital Dibuat?", "id": "Dengan Mengenkripsi Hash Menggunakan Kunci Privat." },
  { "en": "Apa Itu Man-in-the-Middle Attack?", "id": "Penyerang mencegat Komunikasi Antara Dua Pihak." },
  { "en": "Bagaimana Mencegah Serangan MITM?", "id": "Menggunakan Enkripsi Kuat Dan Otentikasi." },
  { "en": "Apa Itu Ketersediaan Tinggi?", "id": "Memastikan Sistem Tetap Beroperasi Sepanjang Waktu." },
  { "en": "Mengapa HA Penting Untuk IoT?", "id": "Banyak Aplikasi IoT Kritis Dan Esensial." },
  { "en": "Apa Itu Pemulihan Bencana?", "id": "Rencana Untuk Memulihkan Operasi Setelah Bencana." },
  { "en": "Apa Itu Redundansi?", "id": "Menduplikasi Komponen Kritis Untuk Mencegah Kegagalan." },
  { "en": "Apa Itu Load Balancing?", "id": "Mendistribusikan Lalu Lintas Jaringan Ke Beberapa Server." },
  { "en": "Mengapa Load Balancing Digunakan IoT?", "id": "Untuk Meningkatkan Kinerja Dan Skalabilitas Platform." },
  { "en": "Apa Itu Jaringan Pengiriman Konten?", "id": "Jaringan Server Terdistribusi Untuk Pengiriman Cepat." },
  { "en": "Apa Itu Realitas Tertambah (AR)?", "id": "Melapisi Informasi Digital Di Atas Dunia." },
  { "en": "Bagaimana AR Dan IoT Bekerja Sama?", "id": "AR Memvisualisasikan Data IoT Di Dunia." },
  { "en": "Apa Itu Realitas Virtual (VR)?", "id": "Menciptakan Lingkungan Imersif Yang Sepenuhnya Digital." },
  { "en": "Apa Itu Komputasi Tanpa Server?", "id": "Cloud Mengeksekusi Kode Tanpa Mengelola Server." },
  { "en": "Apa Manfaat Serverless Untuk IoT?", "id": "Skalabilitas Otomatis, Biaya Berbasis Penggunaan." },
  { "en": "Apa Itu Fungsi Sebagai Layanan?", "id": "Menjalankan Kode Sebagai Respons Terhadap Suatu Peristiwa." },
  { "en": "Apa Itu Platform Aplikasi IoT?", "id": "Alat Untuk Membangun Dan Mengelola Aplikasi." },
  { "en": "Apa Itu AEP?", "id": "Platform Pemberdayaan Aplikasi Untuk Pengembang." },
  { "en": "Apa Itu Manajemen Armada?", "id": "Mengelola Sekelompok Besar Perangkat IoT." },
  { "en": "Mengapa Manajemen Armada Penting?", "id": "Untuk Efisiensi Pemantauan, Pembaruan, Dan Kontrol." },
  { "en": "Apa Itu Jaringan Area Pribadi?", "id": "Jaringan Untuk Komunikasi Antar Perangkat Dekat." },
  { "en": "Apa Itu Jaringan Area Luas?", "id": "Jaringan Yang Mencakup Area Geografis Luas." },
  { "en": "Jenis Jaringan Apa Yang Dipakai LoRaWAN?", "id": "Jaringan Area Luas Berdaya Rendah (LPWAN)." },
  { "en": "Apa Itu Roaming IoT?", "id": "Kemampuan Perangkat Untuk Terhubung Di Jaringan." },
  { "en": "Apa Itu SIM Tertanam (eSIM)?", "id": "SIM Digital Yang Tertanam Di Perangkat." },
  { "en": "Apa Keuntungan eSIM Untuk IoT?", "id": "Manajemen Konektivitas Jarak Jauh Lebih Mudah." },
  { "en": "Apa Itu SIM Terintegrasi (iSIM)?", "id": "Fungsionalitas SIM Terintegrasi Langsung Ke Chip." },
  { "en": "Apa Perbedaan eSIM Dan iSIM?", "id": "iSIM Lebih Kecil Dan Lebih Hemat Daya." },
  { "en": "Apa Itu Kualitas Layanan Jaringan?", "id": "Kemampuan Jaringan Untuk Mengelola Kinerja Lalu Lintas." },
  { "en": "Mengapa QoS Penting Untuk IoT?", "id": "Memastikan Data Kritis Mendapat Prioritas." },
  { "en": "Apa Itu Pemrosesan Aliran?", "id": "Menganalisis Data Secara Terus Menerus Saat Bergerak." },
  { "en": "Bagaimana Pemrosesan Aliran Digunakan IoT?", "id": "Untuk Analisis Real-Time Data Sensor." },
  { "en": "Apa Itu Pemrosesan Batch?", "id": "Memproses Data Dalam Kelompok Atau Batch Besar." },
  { "en": "Kapan Pemrosesan Batch Digunakan?", "id": "Untuk Analisis Data Historis Yang Tidak Kritis." },
  { "en": "Apa Itu Arsitektur Lambda?", "id": "Menggabungkan Pemrosesan Batch Dan Aliran." },
  { "en": "Apa Tujuan Arsitektur Lambda?", "id": "Menangani Berbagai Kebutuhan Pemrosesan Data." },
  { "en": "Apa Itu Arsitektur Kappa?", "id": "Arsitektur Yang Hanya Menggunakan Pemrosesan Aliran." },
  { "en": "Apa Itu Tata Kelola Data?", "id": "Manajemen Ketersediaan, Kegunaan, Integritas, Keamanan Data." },
  { "en": "Mengapa Tata Kelola Data Penting?", "id": "Memastikan Data Akurat, Konsisten, Dan Aman." },
  { "en": "Apa Itu Silsilah Data?", "id": "Melacak Asal, Pergerakan, Dan Transformasi Data." },
  { "en": "Apa Itu Kualitas Data?", "id": "Tingkat Akurasi, Kelengkapan, Dan Konsistensi Data." },
  { "en": "Bagaimana Menjaga Kualitas Data IoT?", "id": "Validasi, Pembersihan, Dan Pemantauan Data." },
  { "en": "Apa Itu Metadata?", "id": "Data Tentang Data, Memberikan Konteks." },
  { "en": "Contoh Metadata Dalam IoT?", "id": "Lokasi Sensor, Waktu Pengambilan Data." },
  { "en": "Apa Itu Pembelajaran Terawasi?", "id": "Model Belajar Dari Data Berlabel." },
  { "en": "Apa Itu Pembelajaran Tanpa Pengawasan?", "id": "Model Menemukan Pola Dalam Data Tidak Berlabel." },
  { "en": "Apa Itu Deteksi Anomali?", "id": "Mengidentifikasi Pola Yang Tidak Biasa." },
  { "en": "Bagaimana Deteksi Anomali Digunakan IoT?", "id": "Mendeteksi Kegagalan Peralatan Atau Masalah Keamanan." },
  { "en": "Apa Itu Analisis Runtun Waktu?", "id": "Menganalisis Titik Data Yang Diindeks Waktu." },
  { "en": "Mengapa Analisis Runtun Waktu Penting?", "id": "Data IoT Seringkali Berupa Runtun Waktu." },
  { "en": "Apa Itu Analisis Spasial?", "id": "Menganalisis Data Dengan Komponen Geografis." },
  { "en": "Bagaimana Analisis Spasial Digunakan IoT?", "id": "Melacak Aset, Mengoptimalkan Rute Logistik." },
  { "en": "Apa Itu Geofencing?", "id": "Membuat Batas Virtual Di Area Geografis." },
  { "en": "Apa Aplikasi Geofencing Dalam IoT?", "id": "Peringatan Saat Aset Masuk Atau Keluar." },
  { "en": "Apa Itu Uji Tuntas Keamanan?", "id": "Investigasi Untuk Mengidentifikasi Risiko Sebelum Implementasi." },
  { "en": "Apa Itu Permukaan Serangan?", "id": "Jumlah Total Titik Rentan Dalam Sistem." },
  { "en": "Bagaimana Mengurangi Permukaan Serangan IoT?", "id": "Mematikan Port, Layanan, Dan Fitur." },
  { "en": "Apa Itu Pertahanan Mendalam?", "id": "Strategi Keamanan Dengan Banyak Lapisan Pertahanan." },
  { "en": "Apa Itu Prinsip Hak Istimewa Terkecil?", "id": "Memberikan Izin Minimal Yang Diperlukan." },
  { "en": "Bagaimana Prinsip Ini Diterapkan IoT?", "id": "Perangkat Hanya Memiliki Akses Ke Sumber Daya." },
  { "en": "Apa Itu Segmentasi Jaringan?", "id": "Membagi Jaringan Menjadi Sub-Jaringan Kecil." },
  { "en": "Apa Manfaat Segmentasi Jaringan?", "id": "Membatasi Penyebaran Serangan Siber." },
  { "en": "Apa Itu Firewall?", "id": "Sistem Keamanan Jaringan Yang Memantau Lalu Lintas." },
  { "en": "Apa Itu Whitelisting?", "id": "Hanya Mengizinkan Aplikasi Atau Alamat Yang Disetujui." },
  { "en": "Apa Itu Blacklisting?", "id": "Memblokir Aplikasi Atau Alamat Yang Diketahui Berbahaya." },
  { "en": "Metode Mana Yang Lebih Aman?", "id": "Whitelisting Umumnya Dianggap Lebih Aman." },
  { "en": "Apa Itu Pemindaian Kerentanan?", "id": "Secara Otomatis Memindai Sistem Untuk Kelemahan." },
  { "en": "Apa Itu Manajemen Patch?", "id": "Proses Menerapkan Pembaruan Untuk Memperbaiki Kerentanan." },
  { "en": "Mengapa Manajemen Patch Penting IoT?", "id": "Menjaga Perangkat Tetap Aman Dari Ancaman." },
  { "en": "Apa Itu Secure Boot?", "id": "Memastikan Perangkat Hanya Menjalankan Perangkat Lunak Terpercaya." },
  { "en": "Apa Itu Elemen Aman?", "id": "Chip Tahan Rusak Untuk Menyimpan Data." },
  { "en": "Apa Yang Disimpan Di Elemen Aman?", "id": "Kunci Kriptografi, Sertifikat, Dan Data Sensitif." },
  { "en": "Apa Itu Modul Keamanan Perangkat Keras?", "id": "Perangkat Kriptoprosesor Fisik Yang Aman." },
  { "en": "Apa Fungsi HSM Dalam IoT?", "id": "Manajemen Kunci Aman Di Sisi Server." },
  { "en": "Apa Itu Isolasi Perangkat Lunak?", "id": "Memisahkan Proses Untuk Mencegah Gangguan." },
  { "en": "Apa Itu Sandbox?", "id": "Lingkungan Terisolasi Untuk Menjalankan Kode." },
  { "en": "Mengapa Sandbox Berguna Untuk Keamanan?", "id": "Membatasi Kerusakan Dari Kode Yang Berpotensi." },
  { "en": "Apa Itu Total Biaya Kepemilikan?", "id": "Total Biaya Membeli, Memiliki, Mengoperasikan Aset." },
  { "en": "Apa Saja Biaya Tersembunyi IoT?", "id": "Pemeliharaan, Konektivitas, Penyimpanan Data, Keamanan." },
  { "en": "Apa Itu Pengembalian Investasi?", "id": "Ukuran Profitabilitas Suatu Investasi." },
  { "en": "Bagaimana Menghitung ROI Proyek IoT?", "id": "Manfaat (Penghematan Biaya) Dibagi Biaya Investasi." },
  { "en": "Apa Itu Bukti Konsep?", "id": "Proyek Skala Kecil Untuk Menguji Kelayakan." },
  { "en": "Mengapa PoC Penting Untuk IoT?", "id": "Memvalidasi Teknologi Dan Kasus Penggunaan." },
  { "en": "Apa Itu Proyek Percontohan?", "id": "Uji Coba Terbatas Sebelum Penerapan Penuh." },
  { "en": "Apa Perbedaan PoC Dan Percontohan?", "id": "PoC Menguji Kelayakan, Percontohan Menguji Implementasi." },
  { "en": "Apa Itu Konsorsium Industri?", "id": "Kelompok Perusahaan Yang Bekerja Sama." },
  { "en": "Contoh Konsorsium Industri IoT?", "id": "Industrial Internet Consortium (IIC), Open Connectivity Foundation." },
  { "en": "Apa Itu Efek Jaringan?", "id": "Nilai Layanan Meningkat Seiring Banyaknya Pengguna." },
  { "en": "Bagaimana Efek Jaringan Berlaku IoT?", "id": "Lebih Banyak Perangkat Menciptakan Ekosistem." },
  { "en": "Apa Itu Model Bisnis IoT?", "id": "Cara Perusahaan Menciptakan Dan Memberikan Nilai." },
  { "en": "Contoh Model Bisnis IoT?", "id": "Produk Sebagai Layanan, Berlangganan, Bayar Per Penggunaan." },
  { "en": "Apa Itu Produk Sebagai Layanan?", "id": "Menjual Hasil Atau Layanan Daripada Produk." },
  { "en": "Apa Itu Monetisasi Data?", "id": "Menghasilkan Pendapatan Dari Data Yang Dikumpulkan." },
  { "en": "Apa Pertimbangan Etis Monetisasi Data?", "id": "Privasi Pengguna, Transparansi, Dan Persetujuan." },
  { "en": "Apa Itu Perangkat Keras Komoditas?", "id": "Perangkat Keras Standar Dengan Sedikit Diferensiasi." },
  { "en": "Apa Dampaknya Pada IoT?", "id": "Menurunkan Biaya Perangkat, Meningkatkan Adopsi." },
  { "en": "Apa Itu Komputasi Sadar Konteks?", "id": "Sistem Beradaptasi Berdasarkan Informasi Kontekstual." },
  { "en": "Bagaimana IoT Menggunakan Konteks?", "id": "Menyesuaikan Perilaku Berdasarkan Lokasi, Waktu, Aktivitas." },
  { "en": "Apa Itu Sistem Siber-Fisik?", "id": "Integrasi Erat Antara Komputasi Dan Proses." },
  { "en": "Apakah IoT Bagian Dari CPS?", "id": "Ya, IoT Adalah Komponen Kunci CPS." },
  { "en": "Apa Itu Industri 4.0?", "id": "Revolusi Industri Keempat, Pabrik Cerdas." },
  { "en": "Apa Peran IoT Di Industri 4.0?", "id": "Sebagai Teknologi Fondasi Untuk Menghubungkan Mesin." },
  { "en": "Apa Itu Kecerdasan Sekitar?", "id": "Lingkungan Elektronik Yang Peka Terhadap Manusia." },
  { "en": "Apa Visi Kecerdasan Sekitar?", "id": "Teknologi Menjadi Tak Terlihat, Terintegrasi Mulus." },
  { "en": "Apa Itu Manufaktur Aditif?", "id": "Proses Pencetakan Tiga Dimensi (3D)." },
  { "en": "Bagaimana IoT Terhubung Dengan Manufaktur Aditif?", "id": "Pemantauan Jarak Jauh Dan Kontrol Printer 3D." },
  { "en": "Apa Itu Sistem Otonom?", "id": "Sistem Yang Dapat Beroperasi Tanpa Intervensi." },
  { "en": "Contoh Sistem Otonom Di IoT?", "id": "Drone Pengiriman, Mobil Self-Driving, Robot Vakum." },
  { "en": "Apa Itu Kecerdasan Kawanan?", "id": "Perilaku Kolektif Terdesentralisasi Dari Sistem." },
  { "en": "Bagaimana Kecerdasan Kawanan Diterapkan IoT?", "id": "Mengkoordinasikan Sekelompok Besar Drone Atau Robot." },
  { "en": "Apa Itu Antena?", "id": "Komponen Untuk Mengirim Dan Menerima Gelombang." },
  { "en": "Mengapa Desain Antena Penting IoT?", "id": "Mempengaruhi Jangkauan, Kinerja, Dan Daya Tahan." },
  { "en": "Apa Itu Penguatan Antena?", "id": "Ukuran Kemampuan Antena Memfokuskan Sinyal." },
  { "en": "Apa Itu Pola Radiasi?", "id": "Representasi Grafis Kekuatan Sinyal Antena." },
  { "en": "Apa Itu SoC?", "id": "Sistem Lengkap Dalam Satu Sirkuit Terpadu." },
  { "en": "Apa Keuntungan SoC Untuk IoT?", "id": "Ukuran Kecil, Biaya Rendah, Efisiensi Energi." },
  { "en": "Apa Itu SiP?", "id": "Beberapa Chip Dalam Satu Modul Tunggal." },
  { "en": "Apa Perbedaan SoC Dan SiP?", "id": "SoC Satu Chip, SiP Beberapa Chip." },
  { "en": "Apa Itu Memori Flash?", "id": "Jenis Penyimpanan Non-Volatil Yang Dapat Dihapus." },
  { "en": "Mengapa Memori Flash Digunakan IoT?", "id": "Untuk Menyimpan Firmware Dan Data Konfigurasi." },
  { "en": "Apa Itu RAM Statis?", "id": "Jenis Memori Volatil Cepat Dan Efisien." },
  { "en": "Apa Itu Konverter Analog-ke-Digital?", "id": "Mengubah Sinyal Analog Menjadi Sinyal Digital." },
  { "en": "Mengapa ADC Diperlukan Dalam IoT?", "id": "Sensor Sering Menghasilkan Sinyal Analog." },
  { "en": "Apa Itu Konverter Digital-ke-Analog?", "id": "Mengubah Sinyal Digital Menjadi Sinyal Analog." },
  { "en": "Kapan DAC Digunakan Dalam IoT?", "id": "Untuk Mengontrol Aktuator Yang Memerlukan Sinyal." },
  { "en": "Apa Itu Modulasi Lebar Pulsa?", "id": "Teknik Untuk Mengontrol Daya Ke Perangkat." },
  { "en": "Bagaimana PWM Digunakan Dalam IoT?", "id": "Mengontrol Kecerahan LED Atau Kecepatan Motor." },
  { "en": "Apa Itu Osilator Kristal?", "id": "Komponen Elektronik Yang Menghasilkan Sinyal Jam." },
  { "en": "Mengapa Sinyal Jam Penting?", "id": "Menyinkronkan Operasi Dalam Sirkuit Digital." },
  { "en": "Apa Itu Watchdog Timer?", "id": "Timer Yang Mereset Sistem Jika Terjadi." },
  { "en": "Apa Fungsi Watchdog Timer IoT?", "id": "Meningkatkan Keandalan Dengan Memulihkan Dari Kegagalan." },
  { "en": "Apa Itu GPIO?", "id": "Pin Tujuan Umum Yang Dapat Diprogram." },
  { "en": "Bagaimana GPIO Digunakan Di Mikrokontroler?", "id": "Untuk Membaca Sensor Atau Mengontrol Aktuator." },
  { "en": "Apa Itu Antarmuka UART?", "id": "Komunikasi Serial Asinkron Antara Dua Perangkat." },
  { "en": "Apa Itu Antarmuka I2C?", "id": "Bus Komunikasi Serial Untuk Jarak Dekat." },
  { "en": "Apa Itu Antarmuka SPI?", "id": "Antarmuka Serial Cepat Untuk Komunikasi Sinkron." },
  { "en": "Apa Itu Power Management IC?", "id": "Sirkuit Terpadu Untuk Mengelola Kebutuhan Daya." },
  { "en": "Mengapa PMIC Penting Untuk Perangkat?", "id": "Mengoptimalkan Efisiensi Energi Dan Umur Baterai." },
  { "en": "Apa Itu Pemanenan Energi?", "id": "Mengumpulkan Energi Dari Sumber Lingkungan Sekitar." },
  { "en": "Contoh Sumber Pemanenan Energi?", "id": "Cahaya Matahari, Getaran, Panas, Gelombang Radio." },
  { "en": "Apa Implikasi Pemanenan Energi?", "id": "Memungkinkan Perangkat IoT Beroperasi Tanpa Baterai." },
  { "en": "Apa Itu Perangkat Keras Yang Dapat Dikonfigurasi Ulang?", "id": "Perangkat Keras Yang Fungsinya Dapat Diubah." },
  { "en": "Contoh Perangkat Keras Dapat Dikonfigurasi?", "id": "FPGA (Field-Programmable Gate Array) Adalah Contoh." },
  { "en": "Apa Itu Desain Berdaya Rendah?", "id": "Teknik Merancang Sirkuit Untuk Konsumsi Energi." },
  { "en": "Apa Itu Komputasi Perseptual?", "id": "Sistem Yang Menafsirkan Data Sensor." },
  { "en": "Apa Itu Komputasi Ubiquitous?", "id": "Komputasi Yang Ada Di Mana Saja." },
  { "en": "Apakah IoT Bagian Dari Visi Ubicomp?", "id": "Ya, IoT Adalah Realisasi Dari Visi." },
  { "en": "Apa Itu API Management?", "id": "Proses Mengontrol, Mengamankan, Dan Menganalisis API." },
  { "en": "Mengapa Manajemen API Penting IoT?", "id": "Untuk Mengelola Akses Ke Data Dan Layanan." },
  { "en": "Apa Itu Kunci API?", "id": "Kode Unik Untuk Mengotentikasi Panggilan API." },
  { "en": "Apa Itu Pembatasan Laju (Rate Limiting)?", "id": "Membatasi Jumlah Panggilan API Dalam Waktu." },
  { "en": "Mengapa Pembatasan Laju Digunakan?", "id": "Mencegah Penyalahgunaan Dan Menjamin Ketersediaan Layanan." },
  { "en": "Apa Itu Protokol Biner?", "id": "Protokol Yang Menggunakan Format Hemat Ruang." },
  { "en": "Contoh Protokol Biner Dalam IoT?", "id": "MQTT, CoAP, Dan Protobuf Adalah Contoh." },
  { "en": "Apa Itu Serialisasi Data?", "id": "Proses Mengubah Struktur Data Menjadi Format." },
  { "en": "Contoh Format Serialisasi Data?", "id": "JSON, XML, Protocol Buffers, Dan Avro." },
  { "en": "Apa Itu Protocol Buffers?", "id": "Mekanisme Serialisasi Data Biner Dari Google." },
  { "en": "Apa Keuntungan Protobuf Dibanding JSON?", "id": "Lebih Kecil, Lebih Cepat, Dan Efisien." },
  { "en": "Apa Itu Keamanan Berbasis Perangkat Keras?", "id": "Membangun Keamanan Langsung Ke Dalam Chip." },
  { "en": "Apa Itu Lingkungan Eksekusi Terpercaya?", "id": "Area Aman Di Dalam Prosesor Utama." },
  { "en": "Apa Fungsi TEE Dalam IoT?", "id": "Melindungi Kode Dan Data Sensitif." },
  { "en": "Apa Itu Serangan Saluran Samping?", "id": "Serangan Berdasarkan Informasi Dari Implementasi Fisik." },
  { "en": "Contoh Serangan Saluran Samping?", "id": "Analisis Daya, Waktu, Dan Emisi Elektromagnetik." },
  { "en": "Apa Itu Physical Unclonable Function?", "id": "Karakteristik Fisik Unik Dari Suatu Chip." },
  { "en": "Bagaimana PUF Digunakan Untuk Keamanan?", "id": "Sebagai Sidik Jari Perangkat Keras Unik." },
  { "en": "Apa Itu Pengambilan Keputusan Terdesentralisasi?", "id": "Keputusan Dibuat Secara Lokal Tanpa Otoritas." },
  { "en": "Bagaimana IoT Mendukung Keputusan Terdesentralisasi?", "id": "Edge Computing Memungkinkan Analisis Lokal." },
  { "en": "Apa Itu Orkestrasi?", "id": "Koordinasi Otomatis Dari Beberapa Sistem." },
  { "en": "Apa Itu Orkestrasi Layanan IoT?", "id": "Mengelola Interaksi Antara Berbagai Layanan IoT." },
  { "en": "Apa Itu Choreography?", "id": "Pola Interaksi Di Mana Peserta Berkoordinasi." },
  { "en": "Apa Perbedaan Orkestrasi Dan Choreography?", "id": "Orkestrasi Terpusat, Choreography Terdesentralisasi." },
  { "en": "Apa Itu Pemodelan Proses Bisnis?", "id": "Representasi Grafis Dari Proses Bisnis." },
  { "en": "Bagaimana BPMN Terhubung Dengan IoT?", "id": "Dapat Memodelkan Proses Bisnis Yang Didukung." },
  { "en": "Apa Itu Studi Kelayakan?", "id": "Penilaian Praktikalitas Dari Proyek Yang Diusulkan." },
  { "en": "Apa Itu Analisis SWOT?", "id": "Analisis Kekuatan, Kelemahan, Peluang, Ancaman." },
  { "en": "Apa Itu Metodologi Agile?", "id": "Pendekatan Iteratif Untuk Pengembangan Perangkat Lunak." },
  { "en": "Apakah Agile Cocok Untuk Proyek IoT?", "id": "Ya, Membantu Mengelola Kompleksitas Dan Perubahan." },
  { "en": "Apa Itu DevOps?", "id": "Kombinasi Pengembangan Perangkat Lunak Dan Operasi." },
  { "en": "Bagaimana DevOps Berlaku Untuk IoT?", "id": "Mempercepat Siklus Pengembangan Dan Penerapan." },
  { "en": "Apa Itu Integrasi Berkelanjutan?", "id": "Mengintegrasikan Perubahan Kode Secara Teratur." },
  { "en": "Apa Itu Pengiriman Berkelanjutan?", "id": "Secara Otomatis Merilis Perubahan Kode." },
  { "en": "Apa Itu Pengujian Otomatis?", "id": "Menggunakan Perangkat Lunak Untuk Menjalankan Tes." },
  { "en": "Mengapa Pengujian Otomatis Penting IoT?", "id": "Memastikan Kualitas Di Seluruh Ekosistem Kompleks." },
  { "en": "Apa Itu Pengujian Unit?", "id": "Menguji Komponen Individual Dari Suatu Perangkat." },
  { "en": "Apa Itu Pengujian Integrasi?", "id": "Menguji Bagaimana Komponen Bekerja Sama." },
  { "en": "Apa Itu Pengujian End-to-End?", "id": "Menguji Seluruh Alur Kerja Aplikasi." },
  { "en": "Apa Itu Emulator Perangkat?", "id": "Perangkat Lunak Yang Meniru Perangkat Keras." },
  { "en": "Apa Itu Simulator Jaringan?", "id": "Alat Untuk Mensimulasikan Kondisi Jaringan." },
  { "en": "Apa Itu Pemantauan Sintetis?", "id": "Mensimulasikan Perilaku Pengguna Untuk Memantau Kinerja." },
  { "en": "Apa Itu Pemantauan Pengguna Nyata?", "id": "Menganalisis Interaksi Pengguna Nyata Dengan Sistem." },
  { "en": "Apa Itu Analisis Penyebab Akar?", "id": "Metode Pemecahan Masalah Untuk Menemukan Penyebab." },
  { "en": "Apa Itu Perjanjian Tingkat Layanan?", "id": "Kontrak Yang Mendefinisikan Tingkat Layanan." },
  { "en": "Metrik Umum Apa Dalam SLA?", "id": "Waktu Aktif, Waktu Respons, Dan Ketersediaan." },
  { "en": "Apa Itu Ketahanan Sistem?", "id": "Kemampuan Sistem Untuk Pulih Dari Kegagalan." },
  { "en": "Apa Itu Kegagalan Bertingkat?", "id": "Kegagalan Dalam Satu Bagian Memicu Kegagalan." },
  { "en": "Bagaimana Mencegah Kegagalan Bertingkat?", "id": "Dengan Isolasi, Redundansi, Dan Pembatas Laju." },
  { "en": "Apa Itu Pemutus Sirkuit?", "id": "Pola Desain Untuk Mencegah Kegagalan Berulang." },
  { "en": "Apa Itu Lokalisasi Dalam Ruangan?", "id": "Menentukan Lokasi Objek Di Dalam Gedung." },
  { "en": "Teknologi Apa Untuk Lokalisasi Dalam Ruangan?", "id": "Bluetooth Beacon, WiFi, Ultra-Wideband (UWB)." },
  { "en": "Apa Itu Bluetooth Beacon?", "id": "Pemancar Kecil Yang Menyiarkan Sinyal Identifikasi." },
  { "en": "Apa Itu Ultra-Wideband?", "id": "Teknologi Radio Untuk Penentuan Posisi Akurat." },
  { "en": "Apa Itu Komputasi Afektif?", "id": "Sistem Yang Mengenali Dan Merespons Emosi." },
  { "en": "Apa Itu Jaringan Sadar Energi?", "id": "Jaringan Yang Mengoptimalkan Penggunaan Energi." },
  { "en": "Apa Itu Komputasi Hijau?", "id": "Praktik Komputasi Yang Ramah Lingkungan." },
  { "en": "Bagaimana IoT Berkontribusi Pada Komputasi Hijau?", "id": "Dengan Mengoptimalkan Penggunaan Energi Di Gedung." },
  { "en": "Apa Itu Komputasi Kognitif?", "id": "Sistem Yang Mensimulasikan Proses Berpikir Manusia." },
  { "en": "Bagaimana IoT Menggunakan Komputasi Kognitif?", "id": "Untuk Pemahaman Konteks Dan Pembelajaran Adaptif." },
  { "en": "Apa Itu Agen Perangkat Lunak?", "id": "Program Komputer Otonom Yang Bertindak." },
  { "en": "Apa Itu Sistem Multi-Agen?", "id": "Sekelompok Agen Otonom Yang Berinteraksi." },
  { "en": "Bagaimana MAS Digunakan Dalam IoT?", "id": "Untuk Negosiasi Dan Koordinasi Perangkat Cerdas." },
  { "en": "Apa Itu Self-Healing?", "id": "Kemampuan Sistem Untuk Memperbaiki Diri Sendiri." },
  { "en": "Apa Itu Self-Configuration?", "id": "Kemampuan Sistem Untuk Mengkonfigurasi Diri Sendiri." },
  { "en": "Apa Itu Self-Optimization?", "id": "Kemampuan Sistem Untuk Meningkatkan Kinerjanya Sendiri." },
  { "en": "Apa Itu Self-Protection?", "id": "Kemampuan Sistem Untuk Melindungi Diri Sendiri." },
  { "en": "Apa Istilah Untuk Sifat-Sifat Ini?", "id": "Sistem Komputasi Otonom Atau Swa-Kelola." },
  { "en": "Apa Itu Web Semantik?", "id": "Visi Web Data Yang Dapat Dibaca." },
  { "en": "Bagaimana Web Semantik Relevan IoT?", "id": "Memberikan Makna Pada Data Perangkat." },
  { "en": "Apa Itu Ontologi?", "id": "Representasi Formal Pengetahuan Dalam Suatu Domain." },
  { "en": "Mengapa Ontologi Berguna Untuk IoT?", "id": "Memfasilitasi Interoperabilitas Dan Penalaran Data." },
  { "en": "Apa Itu RDF?", "id": "Kerangka Deskripsi Sumber Daya Untuk Data." },
  { "en": "Apa Itu SPARQL?", "id": "Bahasa Kueri Untuk Mengambil Data Dari RDF." },
  { "en": "Apa Itu Web of Things?", "id": "Mengintegrasikan Perangkat Dunia Nyata Ke Web." },
  { "en": "Apa Perbedaan IoT Dan WoT?", "id": "WoT Fokus Pada Standar Dan Integrasi." },
  { "en": "Apa Itu Node IoT?", "id": "Perangkat Individual Dalam Jaringan IoT." },
  { "en": "Apa Itu Klaster IoT?", "id": "Sekelompok Node Yang Bekerja Sama." },
  { "en": "Apa Itu Waktu-ke-Pasar?", "id": "Waktu Yang Dibutuhkan Dari Konsep Produk." },
  { "en": "Bagaimana Platform Mempercepat Waktu-ke-Pasar?", "id": "Menyediakan Blok Bangunan Dan Alat." },
  { "en": "Apa Itu Efek Penguncian (Lock-in)?", "id": "Kesulitan Beralih Dari Satu Vendor." },
  { "en": "Bagaimana Menghindari Penguncian Vendor?", "id": "Menggunakan Standar Terbuka Dan Platform Portabel." },
  { "en": "Apa Itu Protokol Klien-Server?", "id": "Klien Meminta, Server Merespons." },
  { "en": "Apa Itu Protokol Peer-to-Peer?", "id": "Semua Peserta Memiliki Kemampuan Yang Sama." },
  { "en": "Apa Itu Perangkat Lunak Antara (Middleware)?", "id": "Perangkat Lunak Yang Menghubungkan Komponen Berbeda." },
  { "en": "Apa Peran Middleware Dalam IoT?", "id": "Menyederhanakan Komunikasi Dan Manajemen Data." },
  { "en": "Apa Itu Abstraksi Perangkat Keras?", "id": "Menyembunyikan Detail Perangkat Keras Dari Aplikasi." },
  { "en": "Apa Itu Lapisan Abstraksi Perangkat Keras?", "id": "Lapisan Perangkat Lunak Antara OS." },
  { "en": "Mengapa HAL Berguna Dalam IoT?", "id": "Memudahkan Portabilitas Perangkat Lunak Antar Perangkat." },
  { "en": "Apa Itu Sertifikasi Kepatuhan?", "id": "Memastikan Produk Memenuhi Standar Tertentu." },
  { "en": "Contoh Badan Sertifikasi?", "id": "FCC, CE, Wi-Fi Alliance, Bluetooth SIG." },
  { "en": "Apa Itu Sertifikasi FCC?", "id": "Untuk Perangkat Elektronik Yang Dipasarkan." },
  { "en": "Apa Itu Penandaan CE?", "id": "Menunjukkan Kepatuhan Dengan Standar Uni Eropa." },
  { "en": "Apa Itu Ketahanan (Ruggedness)?", "id": "Kemampuan Perangkat Untuk Tahan Lingkungan Keras." },
  { "en": "Peringkat IP Itu Apa?", "id": "Standar Perlindungan Terhadap Benda Padat." },
  { "en": "Apa Arti Dari IP67?", "id": "Tahan Debu Total Dan Tahan Air." },
  { "en": "Apa Itu Kelas Industri?", "id": "Komponen Yang Dirancang Untuk Lingkungan Industri." },
  { "en": "Apa Itu Rentang Suhu Operasional?", "id": "Rentang Suhu Aman Untuk Pengoperasian Perangkat." },
  { "en": "Apa Itu Uji Lingkungan?", "id": "Menguji Perangkat Dalam Kondisi Ekstrem." },
  { "en": "Apa Itu Keandalan?", "id": "Probabilitas Sistem Berfungsi Tanpa Kegagalan." },
  { "en": "Apa Itu Waktu Rata-Rata Antar Kegagalan?", "id": "Waktu Rata-Rata Operasi Antara Kegagalan." },
  { "en": "Apa Itu Kemudahan Perawatan?", "id": "Kemudahan Memperbaiki Atau Memelihara Sistem." },
  { "en": "Apa Itu Debouncing?", "id": "Menghilangkan Sinyal Palsu Dari Saklar Mekanis." },
  { "en": "Apa Itu Pemfilteran Sinyal?", "id": "Menghilangkan Noise Yang Tidak Diinginkan Dari Sinyal." },
  { "en": "Apa Itu Filter Low-Pass?", "id": "Melewatkan Sinyal Frekuensi Rendah." },
  { "en": "Apa Itu Filter High-Pass?", "id": "Melewatkan Sinyal Frekuensi Tinggi." },
  { "en": "Apa Itu Transformasi Fourier?", "id": "Memecah Sinyal Menjadi Komponen Frekuensinya." },
  { "en": "Apa Itu Antarmuka Pengguna Grafis?", "id": "Antarmuka Visual Untuk Interaksi Pengguna." },
  { "en": "Apa Itu Antarmuka Baris Perintah?", "id": "Antarmuka Berbasis Teks Untuk Perintah." },
  { "en": "Apa Itu SDK?", "id": "Kumpulan Alat Pengembangan Perangkat Lunak." },
  { "en": "Apa Isi Dari SDK IoT?", "id": "Pustaka, Contoh Kode, Dan Dokumentasi." },
  { "en": "Apa Itu Lingkungan Pengembangan Terpadu?", "id": "Aplikasi Perangkat Lunak Untuk Pengembangan." },
  { "en": "Contoh IDE Populer Untuk IoT?", "id": "Arduino IDE, PlatformIO, VS Code." },
  { "en": "Apa Itu Debugger?", "id": "Alat Untuk Menemukan Dan Memperbaiki Bug." },
  { "en": "Apa Itu JTAG?", "id": "Standar Antarmuka Untuk Debugging Perangkat Keras." },
  { "en": "Apa Itu Kontrol Versi?", "id": "Sistem Untuk Melacak Perubahan Kode Sumber." },
  { "en": "Contoh Sistem Kontrol Versi?", "id": "Git Adalah Contoh Yang Sangat Populer." },
  { "en": "Apa Itu Repositori?", "id": "Penyimpanan Pusat Untuk Kode Dan Riwayatnya." },
  { "en": "Apa Itu Komputasi Spasial?", "id": "Interaksi Manusia-Komputer Dengan Ruang Tiga Dimensi." },
  { "en": "Apa Itu Biomimetik?", "id": "Meniru Model Dan Sistem Dari Alam." },
  { "en": "Bagaimana Biomimetik Diterapkan Dalam IoT?", "id": "Desain Robot Terinspirasi Hewan, Jaringan Sensor." },
  { "en": "Apa Itu Komputasi Neuromorfik?", "id": "Chip Komputer Yang Meniru Otak Manusia." },
  { "en": "Apa Potensi Komputasi Neuromorfik IoT?", "id": "Pemrosesan Sensor Berdaya Sangat Rendah." },
  { "en": "Apa Itu Teknologi Informasi Operasional?", "id": "Penggunaan Data Untuk Mengelola Proses Industri." },
  { "en": "Bagaimana Konvergensi IT Dan OT?", "id": "Integrasi Sistem Bisnis Dengan Kontrol Industri." },
  { "en": "Apa Tantangan Konvergensi IT/OT?", "id": "Perbedaan Budaya, Protokol, Dan Prioritas Keamanan." },
  { "en": "Apa Itu SCADA?", "id": "Sistem Untuk Kontrol Dan Akuisisi Data." },
  { "en": "Apakah SCADA Terkait Dengan IIoT?", "id": "IIoT Dianggap Sebagai Evolusi Dari SCADA." },
  { "en": "Apa Itu Kontroler Logika Terprogram?", "id": "Komputer Digital Kuat Untuk Kontrol Industri." },
  { "en": "Apa Itu Sistem Kontrol Terdistribusi?", "id": "Sistem Kontrol Dengan Kontroler Terdistribusi." },
  { "en": "Apa Itu Jaringan Area Lapangan?", "id": "Jaringan Komunikasi Industri Untuk Perangkat Lapangan." },
  { "en": "Contoh Protokol Fieldbus?", "id": "PROFIBUS, Modbus, CAN Bus, Dan EtherNet/IP." },
  { "en": "Apa Itu OPC UA?", "id": "Standar Komunikasi Mesin-ke-Mesin Yang Aman." },
  { "en": "Mengapa OPC UA Penting Untuk Industri?", "id": "Memungkinkan Interoperabilitas Antar Vendor Yang Aman." },
  { "en": "Apa Itu Time-Sensitive Networking?", "id": "Standar Ethernet Untuk Komunikasi Waktu Nyata." },
  { "en": "Apa Manfaat TSN Untuk IoT?", "id": "Menjamin Pengiriman Data Tepat Waktu." },
  { "en": "Apa Itu Model Kematangan?", "id": "Kerangka Kerja Untuk Mengukur Kemampuan Suatu Organisasi." },
  { "en": "Apa Guna Model Kematangan IoT?", "id": "Membantu Perusahaan Menilai Dan Merencanakan Adopsi." },
  { "en": "Apa Itu Analisis PESTLE?", "id": "Analisis Faktor Politik, Ekonomi, Sosial, Teknologi." },
  { "en": "Apa Itu Lima Kekuatan Porter?", "id": "Kerangka Analisis Persaingan Dalam Suatu Industri." },
  { "en": "Apa Itu Kanvas Model Bisnis?", "id": "Alat Visual Untuk Mengembangkan Model Bisnis." },
  { "en": "Apa Itu Pemikiran Desain?", "id": "Pendekatan Berpusat Pada Manusia Untuk Inovasi." },
  { "en": "Bagaimana Pemikiran Desain Diterapkan IoT?", "id": "Memahami Kebutuhan Pengguna Untuk Solusi IoT." },
  { "en": "Apa Itu Minimum Viable Product?", "id": "Versi Produk Paling Sederhana Untuk Diuji." },
  { "en": "Mengapa MVP Berguna Dalam IoT?", "id": "Untuk Mendapatkan Umpan Balik Awal." },
  { "en": "Apa Itu Efek Osborne?", "id": "Penurunan Penjualan Saat Produk Baru Diumumkan." },
  { "en": "Apa Itu Hukum Moore?", "id": "Pengamatan Bahwa Jumlah Transistor Berlipat Ganda." },
  { "en": "Bagaimana Hukum Moore Mempengaruhi IoT?", "id": "Membuat Perangkat Lebih Kecil, Murah, Kuat." },
  { "en": "Apa Itu Hukum Metcalfe?", "id": "Nilai Jaringan Sebanding Dengan Kuadrat Pengguna." },
  { "en": "Apa Implikasinya Bagi Ekosistem IoT?", "id": "Nilai Meningkat Secara Eksponensial Dengan Perangkat." },
  { "en": "Apa Itu Teknologi Pengganggu?", "id": "Inovasi Yang Mengubah Pasar Atau Industri." },
  { "en": "Apakah IoT Teknologi Pengganggu?", "id": "Ya, Mengubah Banyak Industri Secara Fundamental." },
  { "en": "Apa Itu Komputasi Kontekstual?", "id": "Sistem Yang Memahami Dan Bereaksi Terhadap Konteks." },
  { "en": "Apa Itu Konteks Pengguna?", "id": "Informasi Tentang Siapa, Apa, Kapan, Dimana." },
  { "en": "Apa Itu Konteks Lingkungan?", "id": "Informasi Fisik Seperti Suhu, Cahaya, Suara." },
  { "en": "Apa Itu Konteks Sistem?", "id": "Status Jaringan, Baterai, Dan Sumber Daya." },
  { "en": "Apa Itu Akuisisi Konteks?", "id": "Proses Mengumpulkan Informasi Kontekstual Dari Sensor." },
  { "en": "Apa Itu Pemodelan Konteks?", "id": "Membangun Model Logis Dari Informasi Konteks." },
  { "en": "Apa Itu Penalaran Konteks?", "id": "Menyimpulkan Situasi Baru Dari Konteks Yang Ada." },
  { "en": "Apa Itu Distribusi Konteks?", "id": "Menyebarkan Informasi Konteks Ke Aplikasi Terkait." },
  { "en": "Apa Itu Privasi Kontekstual?", "id": "Privasi Tergantung Pada Konteks Penggunaan Data." },
  { "en": "Apa Itu Otentikasi Multifaktor?", "id": "Memerlukan Beberapa Bukti Untuk Memverifikasi Identitas." },
  { "en": "Contoh Faktor Otentikasi?", "id": "Sesuatu Yang Anda Tahu, Miliki, Atau Ada." },
  { "en": "Apa Itu Biometrik?", "id": "Otentikasi Menggunakan Karakteristik Fisik Atau Perilaku." },
  { "en": "Contoh Biometrik Untuk IoT?", "id": "Pengenalan Suara, Wajah, Atau Sidik Jari." },
  { "en": "Apa Itu Otorisasi?", "id": "Memberikan Izin Untuk Mengakses Sumber Daya." },
  { "en": "Apa Itu OAuth?", "id": "Kerangka Kerja Otorisasi Terbuka Untuk API." },
  { "en": "Apa Peran OAuth Dalam IoT?", "id": "Memberikan Akses Terdelegasi Yang Aman." },
  { "en": "Apa Itu JSON Web Token?", "id": "Cara Aman Untuk Mengirimkan Informasi." },
  { "en": "Bagaimana JWT Digunakan Dalam IoT?", "id": "Untuk Otentikasi Dan Pertukaran Informasi Aman." },
  { "en": "Apa Itu Akuntabilitas?", "id": "Kemampuan Untuk Melacak Tindakan Ke Entitas." },
  { "en": "Apa Itu Pencatatan (Logging)?", "id": "Merekam Peristiwa Yang Terjadi Dalam Sistem." },
  { "en": "Mengapa Pencatatan Penting Untuk Keamanan?", "id": "Untuk Audit, Analisis Forensik, Dan Pemantauan." },
  { "en": "Apa Itu Sistem Manajemen Log?", "id": "Mengumpulkan, Menganalisis, Dan Menyimpan Data Log." },
  { "en": "Apa Itu SIEM?", "id": "Manajemen Informasi Dan Peristiwa Keamanan." },
  { "en": "Apa Fungsi SIEM Dalam IoT?", "id": "Memberikan Analisis Ancaman Real-Time." },
  { "en": "Apa Itu Thread?", "id": "Unit Eksekusi Terkecil Dalam Suatu Proses." },
  { "en": "Apa Itu Multithreading?", "id": "Menjalankan Beberapa Thread Secara Bersamaan." },
  { "en": "Mengapa Multithreading Berguna Di IoT?", "id": "Untuk Menangani Tugas Secara Simultan." },
  { "en": "Apa Itu Sinkronisasi?", "id": "Mengkoordinasikan Akses Ke Sumber Daya Bersama." },
  { "en": "Apa Itu Deadlock?", "id": "Situasi Di Mana Thread Saling Menunggu." },
  { "en": "Apa Itu Pengumpulan Sampah?", "id": "Manajemen Memori Otomatis Untuk Membebaskan Ruang." },
  { "en": "Apa Itu Bahasa Skrip?", "id": "Bahasa Pemrograman Yang Ditafsirkan Saat Runtime." },
  { "en": "Contoh Bahasa Skrip Untuk IoT?", "id": "Python Dan JavaScript Sering Digunakan." },
  { "en": "Apa Itu MicroPython?", "id": "Implementasi Python Untuk Mikrokontroler." },
  { "en": "Apa Itu Mesin Virtual?", "id": "Emulasi Perangkat Lunak Dari Sistem Komputer." },
  { "en": "Apa Itu Kontainer?", "id": "Unit Perangkat Lunak Ringan Dan Portabel." },
  { "en": "Contoh Teknologi Kontainer?", "id": "Docker Adalah Contoh Yang Sangat Populer." },
  { "en": "Apa Manfaat Kontainer Untuk IoT?", "id": "Penerapan Dan Skalabilitas Aplikasi Yang Konsisten." },
  { "en": "Apa Itu Orkestrasi Kontainer?", "id": "Manajemen Otomatis Siklus Hidup Kontainer." },
  { "en": "Contoh Platform Orkestrasi Kontainer?", "id": "Kubernetes Adalah Platform Yang Paling Umum." },
  { "en": "Apa Itu Microservices?", "id": "Arsitektur Membangun Aplikasi Sebagai Layanan Kecil." },
  { "en": "Apa Keuntungan Microservices Untuk IoT?", "id": "Skalabilitas, Ketahanan, Dan Fleksibilitas Yang Lebih Baik." },
  { "en": "Apa Itu Jaringan Overlay?", "id": "Jaringan Virtual Yang Dibangun Di Atas." },
  { "en": "Apa Itu Jaringan Yang Ditentukan Perangkat Lunak?", "id": "Mengelola Jaringan Menggunakan Kontroler Perangkat Lunak." },
  { "en": "Apa Manfaat SDN Untuk IoT?", "id": "Manajemen Jaringan Yang Fleksibel Dan Terpusat." },
  { "en": "Apa Itu Virtualisasi Fungsi Jaringan?", "id": "Menvirtualisasikan Layanan Jaringan Seperti Firewall." },
  { "en": "Apa Itu Ketersediaan Data?", "id": "Memastikan Data Dapat Diakses Saat Dibutuhkan." },
  { "en": "Apa Itu Integritas Data?", "id": "Menjaga Keakuratan Dan Konsistensi Data." },
  { "en": "Apa Itu Kerahasiaan Data?", "id": "Melindungi Data Dari Akses Tidak Sah." },
  { "en": "Apa Itu Trias CIA?", "id": "Kerahasiaan, Integritas, Dan Ketersediaan Data." },
  { "en": "Apa Itu Non-Repudiation?", "id": "Jaminan Bahwa Seseorang Tidak Dapat Menyangkal." },
  { "en": "Bagaimana Tanda Tangan Digital Mencapai Non-Repudiasi?", "id": "Mengikat Identitas Penanda Tangan Ke Dokumen." },
  { "en": "Apa Itu Pemodelan Data?", "id": "Proses Membuat Model Konseptual Data." },
  { "en": "Apa Itu Basis Data NoSQL?", "id": "Basis Data Non-relasional Untuk Data Besar." },
  { "en": "Jenis Basis Data NoSQL?", "id": "Dokumen, Nilai-Kunci, Kolom-Luas, Dan Grafik." },
  { "en": "Mengapa NoSQL Cocok Untuk Data IoT?", "id": "Skalabilitas, Fleksibilitas, Dan Kinerja Tinggi." },
  { "en": "Apa Itu Basis Data Runtun Waktu?", "id": "Dioptimalkan Untuk Menyimpan Data Stempel Waktu." },
  { "en": "Contoh Basis Data Runtun Waktu?", "id": "InfluxDB, Prometheus, Dan TimescaleDB." },
  { "en": "Apa Itu Indeks Basis Data?", "id": "Struktur Data Untuk Mempercepat Pengambilan Data." },
  { "en": "Apa Itu Kueri?", "id": "Permintaan Untuk Mengambil Data Dari Basis Data." },
  { "en": "Apa Itu Caching?", "id": "Menyimpan Data Sementara Untuk Akses Cepat." },
  { "en": "Di Mana Caching Digunakan Dalam IoT?", "id": "Di Gateway, Edge, Dan Platform Cloud." },
  { "en": "Apa Itu Kegagalan Toleran?", "id": "Kemampuan Sistem Untuk Terus Beroperasi." },
  { "en": "Apa Itu Teorema CAP?", "id": "Sistem Terdistribusi Hanya Dapat Menjamin Dua." },
  { "en": "Apa Tiga Properti Teorema CAP?", "id": "Konsistensi, Ketersediaan, Dan Toleransi Partisi." },
  { "en": "Apa Itu Konsistensi Akhirnya?", "id": "Sistem Akan Menjadi Konsisten Seiring Waktu." },
  { "en": "Apa Itu Pola Pikir Agile?", "id": "Kumpulan Sikap Yang Mendukung Lingkungan Kerja." },
  { "en": "Apa Itu Scrum?", "id": "Kerangka Kerja Agile Untuk Mengelola Pengembangan Produk." },
  { "en": "Apa Itu Sprint?", "id": "Periode Waktu Singkat Untuk Menyelesaikan Pekerjaan." },
  { "en": "Apa Itu Backlog Produk?", "id": "Daftar Terprioritaskan Dari Semua Fitur." },
  { "en": "Apa Itu Pemilik Produk?", "id": "Orang Yang Bertanggung Jawab Atas Backlog." },
  { "en": "Apa Itu Scrum Master?", "id": "Fasilitator Untuk Tim Scrum." },
  { "en": "Apa Itu Rapat Harian?", "id": "Rapat Singkat Untuk Sinkronisasi Tim Harian." },
  { "en": "Apa Itu Kanban?", "id": "Metode Visual Untuk Mengelola Alur Kerja." },
  { "en": "Apa Prinsip Utama Kanban?", "id": "Visualisasikan Alur Kerja, Batasi Pekerjaan." },
  { "en": "Apa Itu Pemrograman Ekstrem?", "id": "Metodologi Agile Yang Fokus Pada Praktik Teknis." },
  { "en": "Apa Itu Pengembangan Berbasis Tes?", "id": "Menulis Tes Otomatis Sebelum Menulis Kode." },
  { "en": "Apa Manfaat TDD?", "id": "Desain Lebih Baik Dan Cakupan Tes Tinggi." },
  { "en": "Apa Itu Refactoring?", "id": "Meningkatkan Struktur Kode Tanpa Mengubah Perilaku." },
  { "en": "Apa Itu Utang Teknis?", "id": "Implikasi Jangka Panjang Dari Keputusan Desain." },
  { "en": "Bagaimana Mengelola Utang Teknis?", "id": "Dengan Refactoring Berkelanjutan Dan Praktik Baik." },
  { "en": "Apa Itu Kode Bersih?", "id": "Kode Yang Mudah Dibaca, Dipahami, Dipelihara." },
  { "en": "Apa Itu Prinsip SOLID?", "id": "Lima Prinsip Desain Untuk Kode." },
  { "en": "Apa Itu Prinsip DRY?", "id": "Jangan Ulangi Diri Sendiri Dalam Pengembangan." },
  { "en": "Apa Itu Pemrograman Berpasangan?", "id": "Dua Pengembang Bekerja Bersama Di Satu." },
  { "en": "Apa Manfaat Pemrograman Berpasangan?", "id": "Kualitas Kode Lebih Baik, Transfer Pengetahuan." },
  { "en": "Apa Itu Tinjauan Kode?", "id": "Pemeriksaan Sistematis Kode Sumber Oleh Rekan." },
  { "en": "Mengapa Tinjauan Kode Penting?", "id": "Menemukan Bug, Meningkatkan Kualitas, Berbagi Pengetahuan." },
  { "en": "Apa Itu Analisis Kode Statis?", "id": "Analisis Otomatis Kode Sumber Tanpa Eksekusi." },
  { "en": "Apa Itu Keterbacaan Kode?", "id": "Seberapa Mudah Kode Dapat Dibaca Manusia." },
  { "en": "Apa Itu Kompleksitas Siklomatik?", "id": "Ukuran Kuantitatif Kompleksitas Program." },
  { "en": "Apa Itu Cakupan Kode?", "id": "Ukuran Seberapa Banyak Kode Dijalankan." },
  { "en": "Apa Itu Pengujian Mutasi?", "id": "Mengubah Kode Untuk Memeriksa Kualitas Tes." },
  { "en": "Apa Itu Arsitek Perangkat Lunak?", "id": "Membuat Keputusan Desain Tingkat Tinggi." },
  { "en": "Apa Itu Pola Desain?", "id": "Solusi Umum Untuk Masalah Umum." },
  { "en": "Contoh Pola Desain Dalam IoT?", "id": "Observer, Singleton, Factory, Dan Decorator." },
  { "en": "Apa Itu Anti-Pola?", "id": "Solusi Umum Yang Tidak Efektif." },
  { "en": "Apa Itu Komputasi In-Memory?", "id": "Menyimpan Data Di RAM Untuk Pemrosesan." },
  { "en": "Manfaat Komputasi In-Memory Untuk IoT?", "id": "Analisis Data Dengan Kecepatan Sangat Tinggi." },
  { "en": "Apa Itu Grid Cerdas?", "id": "Jaringan Listrik Modern Dengan Komunikasi Dua Arah." },
  { "en": "Bagaimana IoT Digunakan Dalam Grid Cerdas?", "id": "Meteran Cerdas, Pemantauan Jaringan, Otomatisasi." },
  { "en": "Apa Itu Meteran Cerdas?", "id": "Meteran Yang Merekam Dan Melaporkan Penggunaan." },
  { "en": "Apa Itu Respon Permintaan?", "id": "Mendorong Konsumen Mengubah Penggunaan Energi." },
  { "en": "Apa Itu Manajemen Energi Gedung?", "id": "Sistem Otomatis Untuk Mengontrol HVAC, Pencahayaan." },
  { "en": "Apa Itu Komputasi Otonom?", "id": "Sistem Yang Mengelola Dirinya Sendiri." },
  { "en": "Apa Itu Pemrosesan Sinyal Digital?", "id": "Memanipulasi Sinyal Menggunakan Teknik Matematika." },
  { "en": "Di Mana DSP Digunakan Dalam IoT?", "id": "Audio, Video, Sensor, Dan Pemfilteran Sinyal." },
  { "en": "Apa Itu Analisis Sentimen?", "id": "Menentukan Nada Emosional Dalam Teks." },
  { "en": "Bagaimana Analisis Sentimen Terkait IoT?", "id": "Menganalisis Umpan Balik Media Sosial." },
  { "en": "Apa Itu Interaksi Lintas Perangkat?", "id": "Aplikasi Dan Layanan Yang Bekerja." },
  { "en": "Apa Itu Protokol Penemuan Layanan?", "id": "Mekanisme Untuk Menemukan Layanan Di Jaringan." },
  { "en": "Contoh Protokol Penemuan?", "id": "DNS-SD, SSDP, Dan mDNS Adalah Contoh." },
  { "en": "Apa Itu Zero-Configuration Networking?", "id": "Jaringan Yang Mengkonfigurasi Diri Secara Otomatis." },
  { "en": "Apa Itu Bonjour?", "id": "Implementasi Zeroconf Dari Apple." },
  { "en": "Apa Itu Model Data Umum?", "id": "Struktur Standar Untuk Merepresentasikan Data." },
  { "en": "Mengapa Model Data Umum Penting?", "id": "Memfasilitasi Interoperabilitas Antar Sistem Yang Berbeda." },
  { "en": "Apa Itu Normalisasi Data?", "id": "Mengatur Data Untuk Mengurangi Redundansi." },
  { "en": "Apa Itu Denormalisasi Data?", "id": "Menambah Redundansi Untuk Meningkatkan Kinerja Baca." },
  { "en": "Apa Itu Partisi Data?", "id": "Membagi Basis Data Menjadi Bagian-Bagian Kecil." },
  { "en": "Apa Itu Replikasi Data?", "id": "Menyimpan Salinan Data Di Beberapa Lokasi." },
  { "en": "Apa Manfaat Replikasi Data?", "id": "Meningkatkan Ketersediaan Dan Toleransi Kesalahan." },
  { "en": "Apa Itu Keseimbangan Beban Global?", "id": "Mendistribusikan Lalu Lintas Antar Pusat Data." },
  { "en": "Apa Itu Jaringan Anycast?", "id": "Merutekan Lalu Lintas Ke Node Terdekat." },
  { "en": "Apa Itu Internet Taktil?", "id": "Internet Dengan Latensi Sangat Rendah." },
  { "en": "Apa Aplikasi Internet Taktil?", "id": "Robotika Jarak Jauh, Operasi Medis, VR Imersif." },
  { "en": "Apa Itu 5G?", "id": "Jaringan Seluler Generasi Kelima." },
  { "en": "Fitur Utama Jaringan 5G?", "id": "Kecepatan Tinggi, Latensi Rendah, Konektivitas Masif." },
  { "en": "Apa Itu Network Slicing?", "id": "Membuat Beberapa Jaringan Virtual Di Atas." },
  { "en": "Bagaimana Network Slicing Membantu IoT?", "id": "Menyediakan Jaringan Khusus Untuk Aplikasi Berbeda." },
  { "en": "Apa Itu Komunikasi Mesin-ke-Mesin Masif?", "id": "Mendukung Koneksi Sejumlah Besar Perangkat IoT." },
  { "en": "Apa Itu Komunikasi Ultra-Andal Latensi Rendah?", "id": "Untuk Aplikasi Kritis Yang Membutuhkan Respon." },
  { "en": "Apa Itu Wi-Fi 6?", "id": "Standar Wi-Fi Terbaru Dengan Kinerja Lebih." },
  { "en": "Apa Keuntungan Wi-Fi 6 IoT?", "id": "Efisiensi, Kapasitas, Dan Kinerja Lebih Baik." },
  { "en": "Apa Itu Paspor Data?", "id": "Catatan Digital Yang Melacak Siklus Hidup." },
  { "en": "Apa Itu Ekonomi Sirkular?", "id": "Model Ekonomi Yang Fokus Pada Penggunaan." },
  { "en": "Bagaimana IoT Mendukung Ekonomi Sirkular?", "id": "Melacak Aset, Memprediksi Pemeliharaan, Mengoptimalkan Daur Ulang." },
  { "en": "Apa Itu Keberlanjutan?", "id": "Memenuhi Kebutuhan Saat Ini Tanpa Mengorbankan." },
  { "en": "Bagaimana IoT Mendorong Keberlanjutan?", "id": "Optimasi Energi, Pertanian Cerdas, Mengurangi Limbah." },
  { "en": "Apa Itu Jejak Karbon?", "id": "Total Emisi Gas Rumah Kaca." },
  { "en": "Apa Itu Ethical Hacking?", "id": "Meretas Sistem Untuk Menemukan Kerentanan." },
  { "en": "Apa Itu Program Bug Bounty?", "id": "Memberi Hadiah Kepada Peretas Etis." },
  { "en": "Apa Itu Respons Insiden?", "id": "Prosedur Untuk Menangani Pelanggaran Keamanan." },
  { "en": "Langkah-Langkah Respons Insiden?", "id": "Persiapan, Identifikasi, Penahanan, Pemberantasan, Pemulihan." },
  { "en": "Apa Itu Analisis Malware?", "id": "Mempelajari Perangkat Lunak Berbahaya." },
  { "en": "Apa Itu Rekayasa Balik?", "id": "Menganalisis Perangkat Untuk Memahami Desainnya." },
  { "en": "Apa Itu Pengaburan Kode?", "id": "Membuat Kode Sulit Untuk Dipahami." },
  { "en": "Mengapa Kode Diobfuskasi?", "id": "Untuk Melindungi Kekayaan Intelektual." },
  { "en": "Apa Itu Akselerator Perangkat Keras?", "id": "Komponen Perangkat Keras Khusus." },
  { "en": "Contoh Akselerator Dalam IoT?", "id": "Akselerator Kriptografi, Akselerator Machine Learning." },
  { "en": "Apa Itu Komputasi Terinspirasi Biologis?", "id": "Menggunakan Proses Biologis Sebagai Model." },
  { "en": "Apa Itu Jaringan Sensor Tubuh?", "id": "Jaringan Perangkat Sensor Yang Dikenakan." },
  { "en": "Aplikasi Jaringan Sensor Tubuh?", "id": "Pemantauan Kesehatan, Olahraga, Dan Kebugaran." },
  { "en": "Apa Itu IoT Untuk Hewan?", "id": "Menggunakan Sensor Untuk Melacak Kesehatan Ternak." },
  { "en": "Apa Itu Otomasi Proses Digital?", "id": "Mengotomatiskan Alur Kerja Dan Proses Bisnis." },
  { "en": "Apa Itu Manajemen API Terdistribusi?", "id": "Mengelola API Di Lingkungan Hybrid." },
  { "en": "Apa Itu API Gateway?", "id": "Titik Masuk Tunggal Untuk Semua API." },
  { "en": "Fungsi API Gateway?", "id": "Otentikasi, Pembatasan Laju, Perutean, Dan Pemantauan." },
  { "en": "Apa Itu Kurva Adopsi Teknologi?", "id": "Model Yang Menggambarkan Adopsi Inovasi." },
  { "en": "Tahapan Kurva Adopsi?", "id": "Inovator, Pengadopsi Awal, Mayoritas Awal." },
  { "en": "Apa Itu Lembah Kekecewaan?", "id": "Fase Di Mana Minat Menurun." },
  { "en": "Apa Itu Tenaga Kerja Terhubung?", "id": "Menggunakan Teknologi IoT Untuk Memberdayakan Pekerja." },
  { "en": "Manfaat Tenaga Kerja Terhubung?", "id": "Peningkatan Keselamatan, Efisiensi, Dan Produktivitas." },
  { "en": "Apa Itu Komputasi Tahan Gangguan?", "id": "Sistem Yang Dirancang Untuk Bekerja." },
  { "en": "Apa Itu Kecerdasan Terdistribusi?", "id": "Kemampuan Kolektif Sistem Untuk Menyelesaikan Masalah." },
  { "en": "Apa Itu Data Sintetis?", "id": "Data Yang Dihasilkan Secara Artifisial." },
  { "en": "Mengapa Data Sintetis Digunakan?", "id": "Untuk Melatih Model ML Tanpa Data." },
  { "en": "Apa Itu Pembelajaran Federasi?", "id": "Melatih Model ML Secara Terdesentralisasi." },
  { "en": "Apa Manfaat Pembelajaran Federasi?", "id": "Menjaga Privasi Data Dengan Tetap Lokal." },
  { "en": "Apa Itu AI Yang Dapat Dijelaskan?", "id": "Model AI Yang Keputusannya Dapat Dipahami." },
  { "en": "Mengapa XAI Penting Untuk IoT?", "id": "Untuk Kepercayaan, Debugging, Dan Kepatuhan Regulasi." },
  { "en": "Apa Itu Pengujian A/B?", "id": "Membandingkan Dua Versi Untuk Menentukan." },
  { "en": "Apa Itu Sistem Rekomendasi?", "id": "Sistem Yang Memprediksi Preferensi Pengguna." },
  { "en": "Apa Itu Pemfilteran Kolaboratif?", "id": "Membuat Prediksi Berdasarkan Perilaku Pengguna." },
  { "en": "Apa Itu Crowdsourcing?", "id": "Mendapatkan Kontribusi Dari Banyak Orang." },
  { "en": "Apa Itu Crowdsensing?", "id": "Mengumpulkan Data Sensor Dari Perangkat Seluler." },
  { "en": "Apa Itu Ilmu Warga?", "id": "Partisipasi Publik Dalam Penelitian Ilmiah." },
  { "en": "Bagaimana IoT Mendukung Ilmu Warga?", "id": "Sensor Berbiaya Rendah Untuk Pengumpulan Data." },
  { "en": "Apa Itu Literasi Data?", "id": "Kemampuan Membaca, Memahami, Dan Menganalisis Data." },
  { "en": "Apa Itu Demokratisasi Data?", "id": "Membuat Data Tersedia Untuk Semua Orang." },
  { "en": "Apa Itu Analis Data?", "id": "Orang Yang Menganalisis Data Untuk Wawasan." },
  { "en": "Apa Itu Ilmuwan Data?", "id": "Menggunakan Metode Ilmiah Untuk Mengekstrak Pengetahuan." },
  { "en": "Apa Itu Insinyur Data?", "id": "Membangun Dan Memelihara Infrastruktur Data." },
  { "en": "Apa Itu Pipa Data?", "id": "Serangkaian Langkah Pemrosesan Data." },
  { "en": "Apa Itu ETL?", "id": "Ekstrak, Transformasi, Muat Data." },
  { "en": "Apa Itu ELT?", "id": "Ekstrak, Muat, Transformasi Data." },
  { "en": "Apa Itu Observabilitas?", "id": "Kemampuan Memahami Kondisi Internal Sistem." },
  { "en": "Tiga Pilar Observabilitas?", "id": "Log, Metrik, Dan Jejak (Traces)." },
  { "en": "Apa Itu Metrik?", "id": "Ukuran Kuantitatif Yang Dikumpulkan Seiring Waktu." },
  { "en": "Apa Itu Jejak (Trace)?", "id": "Mewakili Perjalanan Permintaan Melalui Sistem." },
  { "en": "Apa Itu Komputasi Kuantum?", "id": "Komputasi Menggunakan Fenomena Mekanika Kuantum." },
  { "en": "Apa Potensi Dampak Komputasi Kuantum?", "id": "Dapat Memecahkan Kriptografi Saat Ini." },
  { "en": "Apa Itu Kriptografi Pasca-Kuantum?", "id": "Algoritma Kriptografi Yang Tahan Serangan." }



        ];

        let questions = [];

        rawVocabularyList.sort((a, b) => {
            const enA = a.en.toLowerCase();
            const enB = b.en.toLowerCase();
            if (enA < enB) return -1;
            if (enA > enB) return 1;
            return 0;
        });

        function generateQuestions() {
            const allIndonesianTranslations = rawVocabularyList.map(item => item.id);
            questions = [];
            rawVocabularyList.forEach(vocabItem => {
                const correctAnswer = vocabItem.id;
                const distractors = [];
                let attempts = 0;
                while (distractors.length < 3 && attempts < allIndonesianTranslations.length * 2) {
                    const randomIndex = Math.floor(Math.random() * allIndonesianTranslations.length);
                    const potentialDistractor = allIndonesianTranslations[randomIndex];
                    if (potentialDistractor !== correctAnswer && !distractors.includes(potentialDistractor)) {
                        distractors.push(potentialDistractor);
                    }
                    attempts++;
                }
                while (distractors.length < 3) {
                    const fallbackOptions = ["opsi lain A", "opsi lain B", "opsi lain C", "opsi lain D", "opsi lain E", "opsi lain F"];
                    let fallbackIndex = 0;
                    let safetyNet = 0;
                    while(distractors.length < 3 && safetyNet < fallbackOptions.length * 3) {
                        const fbOption = fallbackOptions[fallbackIndex % fallbackOptions.length] + `_${distractors.length}${Math.floor(Math.random()*100)}`;
                        if (fbOption !== correctAnswer && !distractors.includes(fbOption)) {
                             distractors.push(fbOption);
                        }
                        fallbackIndex++;
                        safetyNet++;
                    }
                     if(distractors.length < 3) {
                        for(let i=0; i < (3-distractors.length); i++){
                            distractors.push("pilihan default " + (i+1+distractors.length) + Math.random().toString(36).substring(7));
                        }
                     }
                }
                const answerOptions = [
                    { text: correctAnswer, correct: true },
                    { text: distractors[0], correct: false },
                    { text: distractors[1], correct: false },
                    { text: distractors[2], correct: false }
                ];
                questions.push({
                    question: vocabItem.en,
                    answers: answerOptions
                });
            });
        }

        generateQuestions();

        function saveProgress() {
            if (!questionContainerElement.classList.contains('hide') && orderedQuestions && currentQuestionIndex < orderedQuestions.length) {
                 const progress = {
                    currentQuestionIndex: currentQuestionIndex,
                    score: score,
                    orderedQuestions: orderedQuestions
                };
                localStorage.setItem('quizProgress', JSON.stringify(progress));
            }
        }

        function loadProgress() {
            const savedProgress = localStorage.getItem('quizProgress');
            if (savedProgress) {
                try {
                    const progressData = JSON.parse(savedProgress);
                    if (progressData && typeof progressData.currentQuestionIndex === 'number' &&
                        typeof progressData.score === 'number' && Array.isArray(progressData.orderedQuestions) &&
                        progressData.orderedQuestions.length > 0 &&
                        progressData.currentQuestionIndex < progressData.orderedQuestions.length &&
                        progressData.orderedQuestions.length === questions.length) { // Validasi tambahan: jumlah soal harus sama
                        return progressData;
                    } else {
                        clearProgress();
                        return null;
                    }
                } catch (e) {
                    console.error("Error parsing saved progress:", e);
                    clearProgress();
                    return null;
                }
            }
            return null;
        }

        function clearProgress() {
            localStorage.removeItem('quizProgress');
        }

        prev50Button.addEventListener('click', () => navigateQuestions(-JUMP_AMOUNT));
        prevQuestionButton.addEventListener('click', () => navigateQuestions(-1)); // Event listener untuk tombol baru
        next50Button.addEventListener('click', () => navigateQuestions(JUMP_AMOUNT));

        function navigateQuestions(amount) {
            clearTimeout(questionTimeout);
            if (!orderedQuestions || orderedQuestions.length === 0) return;

            let newIndex = currentQuestionIndex + amount;
            if (newIndex < 0) newIndex = 0;
            else if (newIndex >= orderedQuestions.length) newIndex = orderedQuestions.length - 1;

            if (newIndex !== currentQuestionIndex) {
                currentQuestionIndex = newIndex;
                setNextQuestion();
            } else {
                updateSkipButtonStates();
            }
        }

        function updateSkipButtonStates() {
            if (!orderedQuestions || orderedQuestions.length === 0 || questionContainerElement.classList.contains('hide')) {
                skipNavigationControls.classList.add('hide');
                if(prev50Button) prev50Button.disabled = true;
                if(prevQuestionButton) prevQuestionButton.disabled = true; // Nonaktifkan tombol baru
                if(next50Button) next50Button.disabled = true;
                return;
            }
            skipNavigationControls.classList.remove('hide');
            const isFirstQuestion = currentQuestionIndex === 0;
            const isLastQuestion = currentQuestionIndex === (orderedQuestions.length - 1);

            if(prev50Button) prev50Button.disabled = isFirstQuestion;
            if(prevQuestionButton) prevQuestionButton.disabled = isFirstQuestion; // Atur status disabled tombol baru
            if(next50Button) next50Button.disabled = isLastQuestion;

            if (orderedQuestions.length <= 1) {
                if(prev50Button) prev50Button.disabled = true;
                if(prevQuestionButton) prevQuestionButton.disabled = true; // Atur status disabled tombol baru
                if(next50Button) next50Button.disabled = true;
            }
        }


        window.addEventListener('load', () => {
            const savedData = loadProgress();
            startButton.innerText = 'Mulai';
            completionMessageElement.classList.add('hide');
            if (savedData) {
                continueButton.classList.remove('hide');
            } else {
                continueButton.classList.add('hide');
            }
            if (questionContainerElement.classList.contains('hide')) {
                initialControls.classList.remove('hide');
                skipNavigationControls.classList.add('hide');
            } else {
                 initialControls.classList.add('hide');
                 // Mungkin juga perlu updateSkipButtonStates() di sini jika kuis dilanjutkan
                 // dan langsung menampilkan soal.
            }
        });

        startButton.addEventListener('click', () => startGame(false));
        continueButton.addEventListener('click', () => startGame(true));

        function startGame(isContinuing = false) {
            clearTimeout(questionTimeout);
            completionMessageElement.classList.add('hide');
            if (!isContinuing) {
                startButton.innerText = 'Mulai';
            }
            initialControls.classList.add('hide');
            questionContainerElement.classList.remove('hide');
            questionCounterElement.classList.remove('hide');

            const savedData = loadProgress();
            if (isContinuing && savedData && savedData.orderedQuestions && savedData.orderedQuestions.length === questions.length) {
                orderedQuestions = savedData.orderedQuestions;
                currentQuestionIndex = savedData.currentQuestionIndex;
                score = savedData.score;
            } else {
                clearProgress();
                orderedQuestions = [...questions];
                currentQuestionIndex = 0;
                score = 0;
            }

            if (!orderedQuestions || orderedQuestions.length === 0) {
                showResults();
                completionMessageElement.innerText = "Tidak ada soal untuk ditampilkan.";
                completionMessageElement.style.color = "#dc3545";
                completionMessageElement.classList.remove('hide');
                startButton.innerText = 'Mulai';
                return;
            }
            setNextQuestion();
        }

        function setNextQuestion() {
            resetState();
            if (orderedQuestions && currentQuestionIndex < orderedQuestions.length) {
                questionCounterElement.innerText = `${currentQuestionIndex + 1} / ${orderedQuestions.length}`;
                showQuestion(orderedQuestions[currentQuestionIndex]);
                saveProgress();
                if (document.activeElement && typeof document.activeElement.blur === 'function') {
                    document.activeElement.blur();
                }
            } else {
                showResults();
            }
            updateSkipButtonStates(); // Panggil di sini untuk memastikan state tombol selalu update
        }

        function showQuestion(questionData) {
            questionElement.innerText = questionData.question;
            answerButtonsElement.innerHTML = '';
            const shuffledAnswers = [...questionData.answers].sort(() => Math.random() - 0.5);
            shuffledAnswers.forEach(answer => {
                const button = document.createElement('button');
                button.innerText = answer.text;
                button.classList.add('btn');
                if (answer.correct) {
                    button.dataset.correct = answer.correct;
                }
                button.addEventListener('click', selectAnswer);
                answerButtonsElement.appendChild(button);
            });
        }

        function resetState() {
            clearTimeout(questionTimeout);
            while (answerButtonsElement.firstChild) {
                answerButtonsElement.removeChild(answerButtonsElement.firstChild);
            }
        }

        function selectAnswer(e) {
            const selectedButton = e.target;
            const correct = selectedButton.dataset.correct === 'true';
            if (correct) { score++; }
            Array.from(answerButtonsElement.children).forEach(button => {
                setStatusClass(button, button.dataset.correct === 'true');
                button.disabled = true;
            });
            saveProgress();
            questionTimeout = setTimeout(() => {
                if (orderedQuestions && currentQuestionIndex < orderedQuestions.length -1) {
                    currentQuestionIndex++;
                    setNextQuestion();
                } else if (orderedQuestions && currentQuestionIndex === orderedQuestions.length -1) {
                    showResults();
                }
            }, 7000);
        }

        function setStatusClass(element, correct) {
            clearStatusClass(element);
            if (correct) { element.classList.add('correct'); }
            else { element.classList.add('wrong'); }
        }

        function clearStatusClass(element) {
            element.classList.remove('correct');
            element.classList.remove('wrong');
        }

        function showResults() {
            clearTimeout(questionTimeout);
            questionContainerElement.classList.add('hide');
            questionCounterElement.classList.add('hide');
            skipNavigationControls.classList.add('hide');
            clearProgress();
            completionMessageElement.innerText = "Selamat Kuis Sudah Selesai 🎉";
            completionMessageElement.style.color = "#28a745";
            completionMessageElement.classList.remove('hide');
            startButton.innerText = 'Ulangi Kuis';
            initialControls.classList.remove('hide');
            continueButton.classList.add('hide');
        }
    </script>
</body>
</html>
