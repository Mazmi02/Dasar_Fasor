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


  { "en": "Apa Definisi Fasor?", "id": "Representasi Bilangan Kompleks Dari Sinusoida." },
  { "en": "Fasor Merepresentasikan Besaran Apa Saja?", "id": "Amplitudo Dan Fasa Gelombang Sinusoidal." },
  { "en": "Apa Domain Analisis Fasor?", "id": "Domain Frekuensi (Frequency Domain)." },
  { "en": "Apa Lawan Dari Domain Frekuensi?", "id": "Domain Waktu (Time Domain)." },
  { "en": "Mengapa Kita Menggunakan Fasor?", "id": "Menyederhanakan Perhitungan Rangkaian AC." },
  { "en": "Fasor Digunakan Untuk Rangkaian AC (Alternating Current)?", "id": "Ya, Khusus Untuk Rangkaian AC Linear." },
  { "en": "Apakah Fasor Sebuah Vektor?", "id": "Bukan, Fasor Adalah Bilangan Kompleks." },
  { "en": "Apa Syarat Menggunakan Analisis Fasor?", "id": "Sumber Harus Sinusoidal Frekuensi Tunggal." },
  { "en": "Bagaimana Fasor Menangani Frekuensi?", "id": "Frekuensi Dianggap Konstan Dan Implisit." },
  { "en": "Siapa Yang Memperkenalkan Konsep Fasor?", "id": "Charles Proteus Steinmetz." },
  { "en": "Apa Bentuk Rectangular (Persegi) Fasor?", "id": "Bentuk X + jY." },
  { "en": "Apa Bentuk Polar Fasor?", "id": "Bentuk R Sudut θ." },
  { "en": "Apa Bentuk Eksponensial Fasor?", "id": "Bentuk R x e Pangkat jθ." },
  { "en": "Dalam Bentuk Polar, R Melambangkan Apa?", "id": "Amplitudo Atau Magnitudo Sinusoida." },
  { "en": "Dalam Bentuk Polar, θ (Theta) Melambangkan Apa?", "id": "Sudut Fasa Sinusoida." },
  { "en": "Dalam Bentuk Rectangular, X Melambangkan Apa?", "id": "Bagian Riil (Real Part)." },
  { "en": "Dalam Bentuk Rectangular, Y Melambangkan Apa?", "id": "Bagian Imajiner (Imaginary Part)." },
  { "en": "Apa Hubungan Antara R Dan X, Y?", "id": "R = Akar (X Kuadrat + Y Kuadrat)." },
  { "en": "Apa Hubungan Antara θ (Theta) Dan X, Y?", "id": "θ = Arc Tangen (Y / X)." },
  { "en": "Apa Hubungan Antara X Dan R, θ (Theta)?", "id": "X = R x Cos (θ)." },
  { "en": "Apa Hubungan Antara Y Dan R, θ (Theta)?", "id": "Y = R x Sin (θ)." },
  { "en": "Apa Itu Operator j Dalam Fasor?", "id": "Unit Imajiner, Akar Dari -1." },
  { "en": "Mengapa Teknik Elektro Menggunakan j Bukan i?", "id": "Menghindari Kebingungan Dengan Arus (I)." },
  { "en": "Berapa Nilai Dari j Kuadrat (j²)?", "id": "Nilainya Adalah -1." },
  { "en": "Berapa Nilai Dari 1 / j?", "id": "Nilainya Adalah -j." },
  { "en": "Apa Arti j Secara Geometris?", "id": "Rotasi 90 Derajat." },
  { "en": "Apa Itu Bidang Kompleks (Complex Plane)?", "id": "Grafik Dengan Sumbu Riil Dan Imajiner." },
  { "en": "Sumbu Horizontal Pada Bidang Kompleks Adalah?", "id": "Sumbu Riil (Real Axis)." },
  { "en": "Sumbu Vertikal Pada Bidang Kompleks Adalah?", "id": "Sumbu Imajiner (Imaginary Axis)." },
  { "en": "Bagaimana Mengubah Sinusoida Ke Fasor?", "id": "Ambil Amplitudo Dan Fasa Awal." },
  { "en": "Bentuk V(t) = Vm Cos (ωt + φ)?", "id": "Fasornya Adalah Vm Sudut φ." },
  { "en": "Bagaimana Jika Sumbernya Adalah Sin (ωt)?", "id": "Ubah Dulu Ke Cos (ωt - 90 Derajat)." },
  { "en": "Apa Fasor Dari 10 Cos (ωt + 30 Derajat)?", "id": "Fasornya 10 Sudut 30 Derajat." },
  { "en": "Apa Fasor Dari 5 Sin (ωt + 10 Derajat)?", "id": "Fasornya 5 Sudut -80 Derajat." },
  { "en": "Bagaimana Mengubah Fasor Ke Domain Waktu?", "id": "Gunakan R Cos (ωt + θ)." },
  { "en": "Apa Domain Waktu Dari Fasor 12 Sudut 45 Derajat?", "id": "12 Cos (ωt + 45 Derajat)." },
  { "en": "Apa Itu ω (Omega) Dalam Fasor?", "id": "Frekuensi Sudut (Radian Per Detik)." },
  { "en": "Apa Hubungan ω (Omega) Dan f (Frekuensi)?", "id": "ω = 2 x π x f." },
  { "en": "Apakah Fasor Bergantung Pada ω (Omega)?", "id": "Tidak, Fasor Tidak Menampilkan Omega." },
  { "en": "Operasi Apa Yang Mudah Dalam Bentuk Rectangular?", "id": "Penjumlahan Dan Pengurangan Fasor." },
  { "en": "Bagaimana Menjumlahkan Dua Fasor Rectangular?", "id": "Jumlahkan Bagian Riil Dan Imajiner Terpisah." },
  { "en": "Bagaimana Mengurangi Dua Fasor Rectangular?", "id": "Kurangi Bagian Riil Dan Imajiner Terpisah." },
  { "en": "Operasi Apa Yang Mudah Dalam Bentuk Polar?", "id": "Perkalian Dan Pembagian Fasor." },
  { "en": "Bagaimana Mengalikan Dua Fasor Polar?", "id": "Kalikan Magnitudo, Jumlahkan Sudut Fasa." },
  { "en": "Bagaimana Membagi Dua Fasor Polar?", "id": "Bagi Magnitudo, Kurangi Sudut Fasa." },
  { "en": "Apa Itu Konjugat Kompleks (Complex Conjugate)?", "id": "Ubah Tanda Bagian Imajiner (jY)." },
  { "en": "Apa Konjugat Dari Fasor X + jY?", "id": "Konjugatnya Adalah X - jY." },
  { "en": "Apa Konjugat Dari Fasor R Sudut θ?", "id": "Konjugatnya Adalah R Sudut -θ." },
  { "en": "Apa Itu Impedansi (Impedance)?", "id": "Representasi Fasor Dari Hambatan Total." },
  { "en": "Apa Simbol Dan Satuan Impedansi?", "id": "Simbol Z, Satuan Ohm." },
  { "en": "Impedansi Terdiri Dari Apa Saja?", "id": "Resistansi (R) Dan Reaktansi (X)." },
  { "en": "Apa Rumus Impedansi Dalam Bentuk Rectangular?", "id": "Rumusnya Z = R + jX." },
  { "en": "Apa Itu Resistansi (Resistance)?", "id": "Bagian Riil Dari Impedansi (R)." },
  { "en": "Apa Itu Reaktansi (Reactance)?", "id": "Bagian Imajjiner Dari Impedansi (X)." },
  { "en": "Apa Fasor Impedansi Untuk Resistor?", "id": "Impedansinya ZR = R (Riil)." },
  { "en": "Apa Fasor Impedansi Untuk Induktor?", "id": "Impedansinya ZL = jωL." },
  { "en": "Apa Fasor Impedansi Untuk Kapasitor?", "id": "Impedansinya ZC = 1 / (jωC)." },
  { "en": "Apa Bentuk Lain Impedansi Kapasitor?", "id": "Bentuk Lain -j / (ωC)." },
  { "en": "Bagaimana Fasa Tegangan Resistor Terhadap Arus?", "id": "Tegangan Dan Arus Resistor Sefasa." },
  { "en": "Apa Sudut Fasa Impedansi Resistor?", "id": "Sudut Fasanya Adalah 0 Derajat." },
  { "en": "Bagaimana Fasa Tegangan Induktor Terhadap Arus?", "id": "Tegangan Mendahului Arus 90 Derajat." },
  { "en": "Apa Sudut Fasa Impedansi Induktor?", "id": "Sudut Fasanya +90 Derajat." },
  { "en": "Bagaimana Fasa Tegangan Kapasitor Terhadap Arus?", "id": "Tegangan Tertinggal Dari Arus 90 Derajat." },
  { "en": "Apa Sudut Fasa Impedansi Kapasitor?", "id": "Sudut Fasanya -90 Derajat." },
  { "en": "Reaktansi Induktor Bersifat Apa?", "id": "Bersifat Induktif (Positif j)." },
  { "en": "Reaktansi Kapasitor Bersifat Apa?", "id": "Bersifat Kapasitif (Negatif j)." },
  { "en": "Apa Itu Hukum Ohm Versi Fasor?", "id": "Hukum Ohm V = I x Z." },
  { "en": "Bagaimana Mencari Fasor Tegangan (V)?", "id": "Fasor I x Z." },
  { "en": "Bagaimana Mencari Fasor Arus (I)?", "id": "Fasor V / Z." },
  { "en": "Apa Itu Admitansi (Admittance)?", "id": "Kebalikan Dari Impedansi (1 / Z)." },
  { "en": "Apa Simbol Dan Satuan Admitansi?", "id": "Simbol Y, Satuan Siemens (S)." },
  { "en": "Apa Rumus Admitansi Dalam Bentuk Rectangular?", "id": "Rumusnya Y = G + jB." },
  { "en": "Apa Itu G Dalam Admitansi?", "id": "Konduktansi (Conductance), Bagian Riil." },
  { "en": "Apa Itu B Dalam Admitansi?", "id": "Suseptansi (Susceptance), Bagian Imajiner." },
  { "en": "Admitansi Resistor Adalah?", "id": "Admitansi YR = 1 / R (Atau G)." },
  { "en": "Admitansi Induktor Adalah?", "id": "Admitansi YL = 1 / (jωL)." },
  { "en": "Admitansi Kapasitor Adalah?", "id": "Admitansi YC = jωC." },
  { "en": "Hukum Ohm Menggunakan Admitansi Adalah?", "id": "Hukum Ohm I = V x Y." },
  { "en": "Kapan Admitansi Lebih Mudah Digunakan?", "id": "Saat Menganalisis Rangkaian Paralel." },
  { "en": "Bagaimana Menjumlahkan Admitansi Seri?", "id": "Gunakan Rumus Kebalikan (1 / (1/Y1 + 1/Y2))." },
  { "en": "Apa Itu Rangkaian RLC Seri?", "id": "Resistor, Induktor, Kapasitor Terhubung Seri." },
  { "en": "Apa Impedansi Total RLC Seri?", "id": "Z = R + j (ωL - (1 / ωC))." },
  { "en": "Apa Impedansi Total RLC Seri (Teks)?", "id": "Z = R + j (XL - XC)." },
  { "en": "Apa Itu Rangkaian RLC Paralel?", "id": "Resistor, Induktor, Kapasitor Terhubung Paralel." },
  { "en": "Apa Admitansi Total RLC Paralel?", "id": "Y = G + j (ωC - (1 / ωL))." },
  { "en": "Apa Admitansi Total RLC Paralel (Teks)?", "id": "Y = G + j (BC - BL)." },
  { "en": "Apakah Fasor Dapat Digunakan Untuk Sinyal Non-Sinusoidal?", "id": "Tidak, Hanya Untuk Sinusoidal Murni." },
  { "en": "Bagaimana Jika Sinyal Non-Sinusoidal?", "id": "Gunakan Transformasi Fourier Terlebih Dahulu." },
  { "en": "Apa Itu 'Phasor' Dalam Bahasa Indonesia?", "id": "Diterjemahkan Menjadi Fasor." },
  { "en": "Fasor Hanya Bekerja Pada Rangkaian Linear?", "id": "Ya, Hanya Pada Komponen Linear." },
  { "en": "Apa Yang Dimaksud Rangkaian Linear?", "id": "Nilai R, L, C Tidak Berubah Oleh Tegangan/Arus." },
  { "en": "Contoh: V(t) = 10 Cos (100t + 30 Derajat). Apa Fasor V?", "id": "Fasor V Adalah 10 Sudut 30 Derajat." },
  { "en": "Apa Frekuensi (Hz) Dari V(t) = 10 Cos (100t + 30 Derajat)?", "id": "ω = 100, Maka f = 100 / (2π)." },
  { "en": "Apa Amplitudo Dari Fasor 5 - j12?", "id": "Magnitudo = Akar (5 Kuadrat + 12 Kuadrat) = 13." },
  { "en": "Apa Sudut Fasa Dari Fasor 3 + j4?", "id": "Sudut = Arc Tangen (4 / 3) = 53.1 Derajat." },
  { "en": "Apa Bentuk Polar Dari Fasor 1 + j1?", "id": "Akar Dua (1.414) Sudut 45 Derajat." },
  { "en": "Apa Bentuk Rectangular Dari 10 Sudut 60 Derajat?", "id": "Bentuknya 5 + j8.66." },
  { "en": "Apa Hasil 5 Sudut 30 Derajat Ditambah 3 Sudut 60 Derajat?", "id": "Ubah Ke Rectangular, Jumlahkan, Ubah Ke Polar." },
  { "en": "Apa Hasil (10 Sudut 30) x (5 Sudut 15)?", "id": "Hasilnya 50 Sudut 45 Derajat." },
  { "en": "Apa Hasil (10 Sudut 30) / (5 Sudut 15)?", "id": "Hasilnya 2 Sudut 15 Derajat." },
  { "en": "Apa Itu Fasor Tegangan?", "id": "Representasi Fasor Dari Tegangan Sinusoidal." },
  { "en": "Apa Itu Fasor Arus?", "id": "Representasi Fasor Dari Arus Sinusoidal." },
  { "en": "Bagaimana Menjumlahkan Impedansi Seri?", "id": "Cukup Jumlahkan Semua Impedansi: Ztotal = Z1 + Z2." },
  { "en": "Bagaimana Menjumlahkan Admitansi Paralel?", "id": "Cukup Jumlahkan Semua Admitansi: Ytotal = Y1 + Y2." },
  { "en": "Bagaimana Menghitung Impedansi Paralel?", "id": "Gunakan Rumus 1 / (1/Z1 + 1/Z2)." },
  { "en": "Apa Rumus Cepat Dua Impedansi Paralel?", "id": "Rumus Cepat (Z1 x Z2) / (Z1 + Z2)." },
  { "en": "Apakah KCL (Kirchhoff's Current Law) Berlaku Untuk Fasor?", "id": "Ya, Jumlah Fasor Arus Masuk = Keluar." },
  { "en": "Apakah KVL (Kirchhoff's Voltage Law) Berlaku Untuk Fasor?", "id": "Ya, Jumlah Fasor Tegangan Loop Tertutup = 0." },
  { "en": "Apa Manfaat Utama Identitas Euler?", "id": "Menghubungkan Eksponensial Kompleks Dengan Sinusoida." },
  { "en": "Apa Bunyi Identitas Euler?", "id": "e Pangkat jθ = Cos(θ) + j Sin(θ)." },
  { "en": "Bagaimana Cos(θ) Dinyatakan Dalam Identitas Euler?", "id": "Bagian Riil Dari e Pangkat jθ." },
  { "en": "Bagaimana Sin(θ) Dinyatakan Dalam Identitas Euler?", "id": "Bagian Imajiner Dari e Pangkat jθ." },
  { "en": "Apa Itu Diagram Fasor?", "id": "Visualisasi Grafis Dari Fasor-Fasor Terkait." },
  { "en": "Apa Sumbu Referensi Umum Diagram Fasor?", "id": "Sumbu Riil Positif (0 Derajat)." },
  { "en": "Bagaimana Fasor Ditampilkan Di Diagram Fasor?", "id": "Sebagai Panah (Vektor) Dari Titik Asal." },
  { "en": "Panjang Panah Di Diagram Fasor Menunjukkan Apa?", "id": "Menunjukkan Magnitudo Atau Amplitudo Fasor." },
  { "en": "Sudut Panah Di Diagram Fasor Menunjukkan Apa?", "id": "Menunjukkan Sudut Fasa Fasor." },
  { "en": "Apa Arti Fasor Yang 'Leading' (Mendahului)?", "id": "Memiliki Sudut Fasa Yang Lebih Positif." },
  { "en": "Apa Arti Fasor Yang 'Lagging' (Tertinggal)?", "id": "Memiliki Sudut Fasa Yang Lebih Negatif." },
  { "en": "Bagaimana Arah Rotasi Pada Diagram Fasor?", "id": "Berlawanan Arah Jarum Jam (Positif)." },
  { "en": "Jika Fasor B 'Leading' A, Bagaimana Di Diagram?", "id": "Fasor B Berada Di Depan A (Rotasi CCW)." },
  { "en": "Jika Fasor B 'Lagging' A, Bagaimana Di Diagram?", "id": "Fasor B Berada Di Belakang A (Rotasi CCW)." },
  { "en": "Apa Itu Beda Fasa (Phase Difference)?", "id": "Perbedaan Sudut Fasa Antara Dua Fasor." },
  { "en": "Bagaimana Menghitung Beda Fasa θv Dan θi?", "id": "Beda Fasa Adalah θv - θi." },
  { "en": "Apa Artinya Jika Beda Fasa Positif?", "id": "Tegangan (V) Mendahului Arus (I)." },
  { "en": "Apa Artinya Jika Beda Fasa Negatif?", "id": "Tegangan (V) Tertinggal Dari Arus (I)." },
  { "en": "Apa Artinya Jika Beda Fasa Nol?", "id": "Tegangan (V) Dan Arus (I) Sefasa." },
  { "en": "Komponen Apa Yang Menyebabkan Fasa Lagging?", "id": "Induktor Murni (Arus Lagging Tegangan)." },
  { "en": "Komponen Apa Yang Menyebabkan Fasa Leading?", "id": "Kapasitor Murni (Arus Leading Tegangan)." },
  { "en": "Komponen Apa Yang Membuat Fasa Sama (Sefasa)?", "id": "Resistor Murni (Arus Sefasa Tegangan)." },
  { "en": "Apa Itu Reaktansi Induktif (XL)?", "id": "Bagian Imajiner Positif Impedansi Induktor." },
  { "en": "Apa Rumus Reaktansi Induktif (XL)?", "id": "Rumus XL = ωL = 2 x π x f x L." },
  { "en": "Apa Itu Reaktansi Kapasitif (XC)?", "id": "Magnitudo Bagian Imajiner Impedansi Kapasitor." },
  { "en": "Apa Rumus Reaktansi Kapasitif (XC)?", "id": "Rumus XC = 1 / (ωC)." },
  { "en": "Impedansi Kapasitor Ditulis Sebagai -jXC?", "id": "Benar, ZC = -jXC." },
  { "en": "Impedansi Induktor Ditulis Sebagai +jXL?", "id": "Benar, ZL = +jXL." },
  { "en": "Bagaimana Reaktansi Induktif Berubah Dengan Frekuensi?", "id": "Meningkat Secara Linear Dengan Frekuensi." },
  { "en": "Bagaimana Reaktansi Kapasitif Berubah Dengan Frekuensi?", "id": "Menurun Secara Non-Linear Dengan Frekuensi." },
  { "en": "Apa Reaktansi Induktor Pada DC (Frekuensi Nol)?", "id": "Nol Ohm (Short Circuit / Hubung Singkat)." },
  { "en": "Apa Reaktansi Kapasitor Pada DC (Frekuensi Nol)?", "id": "Tak Hingga (Open Circuit / Rangkaian Terbuka)." },
  { "en": "Apa Reaktansi Induktor Pada Frekuensi Tinggi?", "id": "Sangat Tinggi (Mendekati Open Circuit)." },
  { "en": "Apa Reaktansi Kapasitor Pada Frekuensi Tinggi?", "id": "Sangat Rendah (Mendekati Short Circuit)." },
  { "en": "Apa Itu Segitiga Impedansi (Impedance Triangle)?", "id": "Representasi Grafis Dari Z = R + jX." },
  { "en": "Apa Sisi Miring Segitiga Impedansi?", "id": "Magnitudo Impedansi Total (|Z|)." },
  { "en": "Apa Sisi Horizontal Segitiga Impedansi?", "id": "Resistansi (R)." },
  { "en": "Apa Sisi Vertikal Segitiga Impedansi?", "id": "Reaktansi Total (X)." },
  { "en": "Apa Sudut Pada Segitiga Impedansi?", "id": "Sudut Fasa Impedansi (θ)." },
  { "en": "Kapan Reaktansi Total (X) Positif?", "id": "Ketika Rangkaian Bersifat Induktif (XL > XC)." },
  { "en": "Kapan Reaktansi Total (X) Negatif?", "id": "Ketika Rangkaian Bersifat Kapasitif (XC > XL)." },
  { "en": "Apa Itu Resonansi (Resonance) Rangkaian?", "id": "Saat Reaktansi Total (X) = 0." },
  { "en": "Apa Syarat Terjadinya Resonansi Seri?", "id": "Syarat XL = XC." },
  { "en": "Apa Impedansi Total Saat Resonansi Seri?", "id": "Impedansi Minimum, Sama Dengan Resistansi (R)." },
  { "en": "Apa Arus Saat Resonansi Seri?", "id": "Arus Mencapai Nilai Maksimum." },
  { "en": "Apa Sudut Fasa Saat Resonansi?", "id": "Nol Derajat, Tegangan Dan Arus Sefasa." },
  { "en": "Apa Itu Frekuensi Resonansi (ωo)?", "id": "Frekuensi Saat XL = XC." },
  { "en": "Apa Rumus Frekuensi Resonansi (ωo) RLC Seri?", "id": "Rumus ωo = 1 / Akar(LC)." },
  { "en": "Apa Itu Faktor Daya (Power Factor / PF)?", "id": "Kosinus Dari Beda Fasa Tegangan Dan Arus." },
  { "en": "Apa Rumus Faktor Daya (PF) Dari Impedansi?", "id": "Rumus PF = Cos(θ) = R / |Z|." },
  { "en": "Berapa Nilai Faktor Daya (PF) Ideal?", "id": "Satu (1), Menandakan Resonansi Murni." },
  { "en": "Berapa Nilai Faktor Daya (PF) Resistor Murni?", "id": "Satu (1)." },
  { "en": "Berapa Nilai Faktor Daya (PF) Induktor Murni?", "id": "Nol (0) Lagging." },
  { "en": "Berapa Nilai Faktor Daya (PF) Kapasitor Murni?", "id": "Nol (0) Leading." },
  { "en": "Apa Arti Faktor Daya 'Lagging'?", "id": "Arus Tertinggal Dari Tegangan (Induktif)." },
  { "en": "Apa Arti Faktor Daya 'Leading'?", "id": "Arus Mendahului Tegangan (Kapasitif)." },
  { "en": "Apa Itu Suseptansi Induktif (BL)?", "id": "Bagian Imajiner Negatif Admitansi Induktor." },
  { "en": "Apa Itu Suseptansi Kapasitif (BC)?", "id": "Bagian Imajiner Positif Admitansi Kapasitor." },
  { "en": "Rumus Admitansi Y = G + jB?", "id": "B Positif Kapasitif, B Negatif Induktif." },
  { "en": "Apakah Konsep Pembagi Tegangan (Voltage Divider) Berlaku?", "id": "Ya, Menggunakan Impedansi (Z) Bukan Resistansi." },
  { "en": "Apa Rumus Pembagi Tegangan Fasor?", "id": "Vx = Vtotal x (Zx / Ztotal)." },
  { "en": "Apakah Konsep Pembagi Arus (Current Divider) Berlaku?", "id": "Ya, Menggunakan Impedansi (Z) Atau Admitansi (Y)." },
  { "en": "Apa Rumus Pembagi Arus Fasor (Pakai Z)?", "id": "I1 = Itotal x (Z2 / (Z1 + Z2))." },
  { "en": "Apa Rumus Pembagi Arus Fasor (Pakai Y)?", "id": "I1 = Itotal x (Y1 / (Y1 + Y2))." },
  { "en": "Apa Itu Transformasi Sumber (Source Transformation) Fasor?", "id": "Mengubah Sumber Tegangan-Impedansi Seri Ke Arus-Admitansi Paralel." },
  { "en": "Apa Hubungan Vs, Is, Dan Z Transformasi Sumber?", "id": "Vs = Is x Z Atau Is = Vs / Z." },
  { "en": "Apakah Analisis Node (Nodal Analysis) Berlaku?", "id": "Ya, Menggunakan KCL (Kirchhoff's Current Law) Fasor." },
  { "en": "Apakah Analisis Mesh (Mesh Analysis) Berlaku?", "id": "Ya, Menggunakan KVL (Kirchhoff's Voltage Law) Fasor." },
  { "en": "Apakah Teorema Superposisi (Superposition) Berlaku?", "id": "Ya, Tapi Hanya Untuk Sumber Frekuensi Sama." },
  { "en": "Bagaimana Jika Frekuensi Sumber Berbeda?", "id": "Analisis Terpisah, Hasil Akhir Domain Waktu Dijumlahkan." },
  { "en": "Apakah Teorema Thevenin Berlaku?", "id": "Ya, Menghasilkan Vth (Fasor) Dan Zth (Impedansi)." },
  { "en": "Apakah Teorema Norton Berlaku?", "id": "Ya, Menghasilkan In (Fasor) Dan Zn (Impedansi)." },
  { "en": "Apa Hubungan Zth (Thevenin) Dan Zn (Norton)?", "id": "Keduanya Sama, Zth = Zn." },
  { "en": "Apa Hubungan Vth (Thevenin) Dan In (Norton)?", "id": "Vth = In x Zth." },
  { "en": "Apa Itu Daya Rata-Rata (Average Power / P)?", "id": "Daya Nyata Yang Diserap Rangkaian." },
  { "en": "Apa Satuan Daya Rata-Rata (P)?", "id": "Watt (W)." },
  { "en": "Komponen Apa Yang Menyerap Daya Rata-Rata?", "id": "Hanya Resistor (R)." },
  { "en": "Berapa Daya Rata-Rata Induktor Ideal?", "id": "Nol Watt (0 W)." },
  { "en": "Berapa Daya Rata-Rata Kapasitor Ideal?", "id": "Nol Watt (0 W)." },
  { "en": "Apa Rumus Daya Rata-Rata (P)?", "id": "P = Vrms x Irms x Cos(θ)." },
  { "en": "Rumus Daya Rata-Rata (P) Pakai Amplitudo (Vm, Im)?", "id": "P = (1/2) x Vm x Im x Cos(θ)." },
  { "en": "Rumus Daya Rata-Rata (P) Pada Resistor?", "id": "P = (Irms Kuadrat) x R." },
  { "en": "Apa Itu RMS (Root Mean Square)?", "id": "Nilai Efektif Dari Gelombang AC." },
  { "en": "Apa Hubungan Amplitudo (Vm) Dan RMS (Vrms)?", "id": "Vrms = Vm / Akar(2)." },
  { "en": "Apakah Fasor Menggunakan Nilai RMS Atau Amplitudo?", "id": "Bisa Keduanya, Asal Konsisten (Standar Amplitudo)." },
  { "en": "Jika Fasor Pakai RMS, Rumus Daya (P) Jadi?", "id": "P = Vrms x Irms x PF." },
  { "en": "Apa Itu Daya Reaktif (Reactive Power / Q)?", "id": "Daya Yang Disimpan Dan Dilepas Komponen Reaktif." },
  { "en": "Apa Satuan Daya Reaktif (Q)?", "id": "Volt-Ampere Reactive (VAR)." },
  { "en": "Apa Rumus Daya Reaktif (Q)?", "id": "Q = Vrms x Irms x Sin(θ)." },
  { "en": "Kapan Daya Reaktif (Q) Positif?", "id": "Pada Beban Induktif (Menyerap VAR)." },
  { "en": "Kapan Daya Reaktif (Q) Negatif?", "id": "Pada Beban Kapasitif (Menyuplai VAR)." },
  { "en": "Apa Itu Daya Kompleks (Complex Power / S)?", "id": "Kombinasi Daya Rata-Rata (P) Dan Reaktif (Q)." },
  { "en": "Apa Rumus Daya Kompleks (S)?", "id": "S = P + jQ." },
  { "en": "Apa Rumus Daya Kompleks (S) Menggunakan Fasor?", "id": "S = Vrms x (Irms Konjugat)." },
  { "en": "Apa Rumus Alternatif Daya Kompleks (S)?", "id": "S = (Vrms Kuadrat) / (Z Konjugat)." },
  { "en": "Apa Rumus Lain Daya Kompleks (S)?", "id": "S = (Irms Kuadrat) x Z." },
  { "en": "Apa Itu Daya Semu (Apparent Power)?", "id": "Magnitudo Dari Daya Kompleks (|S|)." },
  { "en": "Apa Satuan Daya Semu (|S|)?", "id": "Volt-Ampere (VA)." },
  { "en": "Apa Rumus Daya Semu (|S|)?", "id": "|S| = Vrms x Irms." },
  { "en": "Apa Hubungan P, Q, Dan |S|?", "id": "|S| Kuadrat = P Kuadrat + Q Kuadrat." },
  { "en": "Apa Itu Segitiga Daya (Power Triangle)?", "id": "Visualisasi Grafis Hubungan P, Q, Dan S." },
  { "en": "Apa Sisi Horizontal Segitiga Daya?", "id": "Daya Rata-Rata (P) Dalam Watt." },
  { "en": "Apa Sisi Vertikal Segitiga Daya?", "id": "Daya Reaktif (Q) Dalam VAR." },
  { "en": "Apa Sisi Miring Segitiga Daya?", "id": "Daya Semu (|S|) Dalam VA." },
  { "en": "Apa Sudut Pada Segitiga Daya?", "id": "Sudut Faktor Daya (θ)." },
  { "en": "Bagaimana Faktor Daya (PF) Terlihat Di Segitiga Daya?", "id": "PF = Cos(θ) = P / |S|." },
  { "en": "Bagaimana Daya Reaktif (Q) Terlihat Di Segitiga Daya?", "id": "Q = |S| x Sin(θ)." },
  { "en": "Kapan Segitiga Daya Mengarah Ke Atas?", "id": "Beban Induktif (Q Positif, Lagging PF)." },
  { "en": "Kapan Segitiga Daya Mengarah Ke Bawah?", "id": "Beban Kapasitif (Q Negatif, Leading PF)." },
  { "en": "Apa Itu Koreksi Faktor Daya (Power Factor Correction)?", "id": "Membuat Faktor Daya Mendekati Satu (1)." },
  { "en": "Mengapa Perlu Koreksi Faktor Daya?", "id": "Mengurangi Arus Total Dan Kerugian Daya." },
  { "en": "Bagaimana Mengoreksi Faktor Daya Lagging (Induktif)?", "id": "Menambahkan Kapasitor Secara Paralel." },
  { "en": "Bagaimana Mengoreksi Faktor Daya Leading (Kapasitif)?", "id": "Menambahkan Induktor Secara Paralel." },
  { "en": "Apa Tujuan Kapasitor Paralel Pada Koreksi PF?", "id": "Menyuplai Daya Reaktif (Q) Negatif." },
  { "en": "Daya Reaktif (Q) Kapasitor Mengurangi Apa?", "id": "Mengurangi Daya Reaktif (Q) Total Dari Sumber." },
  { "en": "Apakah Koreksi PF Mengubah Daya Rata-Rata (P) Beban?", "id": "Tidak, Daya Rata-Rata (P) Beban Tetap." },
  { "en": "Apa Yang Berubah Setelah Koreksi PF?", "id": "Daya Semu (|S|) Dan Arus (I) Sumber Berkurang." },
  { "en": "Apa Itu Analisis AC Steady State?", "id": "Analisis Rangkaian AC Setelah Kondisi Transien Hilang." },
  { "en": "Kapan Analisis Fasor Digunakan?", "id": "Hanya Untuk Analisis AC Steady State." },
  { "en": "Apakah Fasor Bisa Untuk Respon Transien?", "id": "Tidak, Harus Menggunakan Persamaan Diferensial." },
  { "en": "Apa Nilai Impedansi (Z) Rangkaian RLC Seri?", "id": "Z = R + j(XL - XC)." },
  { "en": "Apa Nilai Admitansi (Y) Rangkaian RLC Paralel?", "id": "Y = G + j(BC - BL)." },
  { "en": "Apa Rumus Suseptansi Kapasitif (BC)?", "id": "BC = ωC." },
  { "en": "Apa Rumus Suseptansi Induktif (BL)?", "id": "BL = 1 / (ωL)." },
  { "en": "Apa Itu Frekuensi Resonansi (fo) Dalam Hertz (Hz)?", "id": "fo = ωo / (2π)." },
  { "en": "Apa Rumus Frekuensi Resonansi (fo) RLC Seri?", "id": "fo = 1 / (2π x Akar(LC))." },
  { "en": "Apa Itu Resonansi Paralel?", "id": "Saat Bagian Imajiner Admitansi Total Nol." },
  { "en": "Apa Syarat Resonansi RLC Paralel Ideal?", "id": "Syarat BC = BL." },
  { "en": "Apa Admitansi Total Saat Resonansi Paralel?", "id": "Admitansi Minimum, Sama Dengan Konduktansi (G)." },
  { "en": "Apa Impedansi Total Saat Resonansi Paralel Ideal?", "id": "Impedansi Maksimum (Z = R)." },
  { "en": "Apa Arus Total Saat Resonansi Paralel Ideal?", "id": "Arus Total Minimum." },
  { "en": "Apa Rumus Frekuensi Resonansi RLC Paralel Ideal?", "id": "ωo = 1 / Akar(LC)." },
  { "en": "Apa Arti 'Mendahului' (Leading) 30 Derajat?", "id": "Fasor Berada Di Sudut +30 Derajat Relatif." },
  { "en": "Apa Arti 'Tertinggal' (Lagging) 45 Derajat?", "id": "Fasor Berada Di Sudut -45 Derajat Relatif." },
  { "en": "Bagaimana Menjumlahkan V1 = 10 Cos(ωt) Dan V2 = 10 Sin(ωt)?", "id": "Ubah V2 Ke Fasor 10 Sudut -90 Derajat." },
  { "en": "Apa Fasor V(t) = 10 Cos(ωt)?", "id": "Fasor V = 10 Sudut 0 Derajat." },
  { "en": "Apa Fasor V(t) = 10 Sin(ωt)?", "id": "Fasor V = 10 Sudut -90 Derajat." },
  { "en": "Apa Fasor V(t) = -10 Cos(ωt)?", "id": "Fasor V = 10 Sudut 180 Derajat." },
  { "en": "Apa Fasor V(t) = -10 Sin(ωt)?", "id": "Fasor V = 10 Sudut +90 Derajat." },
  { "en": "Bagaimana Menulis Arus i(t) = 5A DC Dalam Fasor?", "id": "Tidak Bisa, Fasor Hanya Untuk AC Sinusoidal." },
  { "en": "Apa Satuan Magnitudo Fasor Tegangan?", "id": "Volt (V)." },
  { "en": "Apa Satuan Magnitudo Fasor Arus?", "id": "Ampere (A)." },
  { "en": "Apa Satuan Sudut Fasa Fasor?", "id": "Derajat (Degrees) Atau Radian (Radians)." },
  { "en": "Apakah $j$ Sama Dengan 1 Sudut 90 Derajat?", "id": "Ya, Benar." },
  { "en": "Apakah $-j$ Sama Dengan 1 Sudut -90 Derajat?", "id": "Ya, Benar." },
  { "en": "Apakah $1$ Sama Dengan 1 Sudut 0 Derajat?", "id": "Ya, Benar." },
  { "en": "Apakah $-1$ Sama Dengan 1 Sudut 180 Derajat?", "id": "Ya, Benar." },
  { "en": "Bagaimana Mengalikan Fasor Dengan $j$?", "id": "Rotasi Fasor +90 Derajat." },
  { "en": "Bagaimana Membagi Fasor Dengan $j$?", "id": "Rotasi Fasor -90 Derajat." },
  { "en": "Apa Impedansi Rangkaian Jika V = 10 Sudut 30 Dan I = 2 Sudut 0?", "id": "Z = V / I = 5 Sudut 30 Ohm." },
  { "en": "Apa Arus Rangkaian Jika V = 120 Sudut 0 Dan Z = 3 + j4?", "id": "Ubah Z Ke Polar (5 Sudut 53.1), I = V / Z." },
  { "en": "Apa Tegangan Jika I = 2 Sudut 10 Dan Z = 10 Sudut -45?", "id": "V = I x Z = 20 Sudut -35 Volt." },
  { "en": "Apa Impedansi Total Z1 = 10 Ohm Seri Z2 = j20 Ohm?", "id": "Ztotal = 10 + j20 Ohm." },
  { "en": "Apa Impedansi Total R = 5 Ohm Seri L = 2H Pada 10 Rad/s?", "id": "XL = jωL = j(10)(2) = j20. Z = 5 + j20 Ohm." },
  { "en": "Apa Impedansi Total R = 10 Ohm Seri C = 0.1F Pada 10 Rad/s?", "id": "XC = 1 / (jωC) = 1 / (j1) = -j1. Z = 10 - j1 Ohm." },
  { "en": "Apa Admitansi Total G = 2 S Paralel B = j3 S?", "id": "Ytotal = 2 + j3 Siemens." },
  { "en": "Apa Itu Filter Pasif (Passive Filter)?", "id": "Rangkaian RLC Untuk Meloloskan Frekuensi Tertentu." },
  { "en": "Apa Itu Filter Lolos Bawah (Low Pass Filter / LPF)?", "id": "Meloloskan Frekuensi Rendah, Meredam Frekuensi Tinggi." },
  { "en": "Contoh Filter LPF Pasif Sederhana?", "id": "Resistor (R) Seri Dengan Kapasitor (C)." },
  { "en": "Dimana Output LPF (RC) Diambil?", "id": "Output Diambil Pada Kapasitor (C)." },
  { "en": "Mengapa RC Bekerja Sebagai LPF?", "id": "XC Tinggi Pada Frekuensi Rendah (Lolos)." },
  { "en": "Apa Itu Filter Lolos Atas (High Pass Filter / HPF)?", "id": "Meloloskan Frekuensi Tinggi, Meredam Frekuensi Rendah." },
  { "en": "Contoh Filter HPF Pasif Sederhana?", "id": "Kapasitor (C) Seri Dengan Resistor (R)." },
  { "en": "Dimana Output HPF (CR) Diambil?", "id": "Output Diambil Pada Resistor (R)." },
  { "en": "Mengapa CR Bekerja Sebagai HPF?", "id": "XC Rendah Pada Frekuensi Tinggi (Lolos)." },
  { "en": "Contoh LPF Menggunakan RL?", "id": "Resistor (R) Seri Dengan Induktor (L)." },
  { "en": "Dimana Output LPF (RL) Diambil?", "id": "Output Diambil Pada Resistor (R)." },
  { "en": "Contoh HPF Menggunakan RL?", "id": "Induktor (L) Seri Dengan Resistor (R)." },
  { "en": "Dimana Output HPF (LR) Diambil?", "id": "Output Diambil Pada Induktor (L)." },
  { "en": "Apa Itu Frekuensi Cutoff (Cutoff Frequency)?", "id": "Frekuensi Dimana Daya Output Setengah (Turun 3dB)." },
  { "en": "Apa Rumus Frekuensi Cutoff (ωc) LPF/HPF RC?", "id": "ωc = 1 / (RC)." },
  { "en": "Apa Rumus Frekuensi Cutoff (ωc) LPF/HPF RL?", "id": "ωc = R / L." },
  { "en": "Apa Itu Faktor Kualitas (Quality Factor / Q)?", "id": "Ukuran Selektivitas Rangkaian Resonansi." },
  { "en": "Apa Rumus Q Faktor RLC Seri?", "id": "Q = (ωo x L) / R." },
  { "en": "Apa Rumus Lain Q Faktor RLC Seri?", "id": "Q = 1 / (ωo x C x R)." },
  { "en": "Apa Rumus Q Faktor RLC Paralel?", "id": "Q = R / (ωo x L)." },
  { "en": "Apa Itu Bandwidth (Lebar Pita)?", "id": "Rentang Frekuensi Antara Titik Setengah Daya." },
  { "en": "Apa Hubungan Bandwidth (BW), Q, Dan ωo (Seri)?", "id": "BW = ωo / Q = R / L." },
  { "en": "Apa Hubungan Bandwidth (BW), Q, Dan ωo (Paralel)?", "id": "BW = ωo / Q = 1 / (RC)." },
  { "en": "Apa Arti Q Faktor Tinggi?", "id": "Resonansi Tajam, Bandwidth Sempit, Selektivitas Tinggi." },
  { "en": "Apa Arti Q Faktor Rendah?", "id": "Resonansi Landai, Bandwidth Lebar, Selektivitas Rendah." },
  { "en": "Bagaimana Analisis Mesh (Arus Loop) Menggunakan Fasor?", "id": "Tulis Persamaan KVL (Kirchhoff's Voltage Law) Dalam Bentuk Fasor." },
  { "en": "Bagaimana Analisis Node (Tegangan Simpul) Menggunakan Fasor?", "id": "Tulis Persamaan KCL (Kirchhoff's Current Law) Dalam Bentuk Fasor." },
  { "en": "Apa Impedansi Input (Zin) Itu?", "id": "Impedansi Total Yang Dilihat Oleh Sumber." },
  { "en": "Bagaimana Mencari Impedansi Thevenin (Zth)?", "id": "Matikan Sumber Independen, Cari Impedansi Ekuivalen." },
  { "en": "Bagaimana Mematikan Sumber Tegangan Independen?", "id": "Ganti Dengan Hubung Singkat (Short Circuit)." },
  { "en": "Bagaimana Mematikan Sumber Arus Independen?", "id": "Ganti Dengan Rangkaian Terbuka (Open Circuit)." },
  { "en": "Bagaimana Mencari Tegangan Thevenin (Vth)?", "id": "Cari Tegangan Rangkaian Terbuka (Voc) Pada Terminal." },
  { "en": "Bagaimana Mencari Arus Norton (In)?", "id": "Cari Arus Hubung Singkat (Isc) Pada Terminal." },
  { "en": "Apa Syarat Transfer Daya Maksimum?", "id": "Impedansi Beban (ZL) = Konjugat Impedansi Thevenin (Zth*)." },
  { "en": "Apa Rumus ZL = Zth Konjugat?", "id": "RL = Rth Dan XL = -Xth." },
  { "en": "Apa Itu Sistem Tiga Fasa (Three-Phase System)?", "id": "Tiga Sumber AC Dengan Beda Fasa 120 Derajat." },
  { "en": "Mengapa Menggunakan Sistem Tiga Fasa?", "id": "Lebih Efisien Menyalurkan Daya Besar." },
  { "en": "Apa Dua Konfigurasi Utama Tiga Fasa?", "id": "Hubungan Wye (Y) Dan Delta (Δ)." },
  { "en": "Apa Sebutan Lain Hubungan Wye (Y)?", "id": "Hubungan Bintang (Star)." },
  { "en": "Apa Sebutan Lain Hubungan Delta (Δ)?", "id": "Hubungan Segitiga (Mesh)." },
  { "en": "Apa Itu Tegangan Fasa (Phase Voltage) Di Hubungan Y?", "id": "Tegangan Antara Fasa Dan Netral (Vpn)." },
  { "en": "Apa Itu Tegangan Saluran (Line Voltage) Di Hubungan Y?", "id": "Tegangan Antara Dua Fasa (VLL)." },
  { "en": "Apa Hubungan Tegangan Saluran Dan Fasa Di Hubungan Y?", "id": "VLL = Vpn x Akar(3) Sudut 30 Derajat." },
  { "en": "Apa Itu Arus Fasa (Phase Current) Di Hubungan Y?", "id": "Arus Yang Mengalir Pada Impedansi Fasa." },
  { "en": "Apa Itu Arus Saluran (Line Current) Di Hubungan Y?", "id": "Arus Yang Mengalir Di Saluran Transmisi." },
  { "en": "Apa Hubungan Arus Saluran Dan Fasa Di Hubungan Y?", "id": "Arus Saluran (IL) = Arus Fasa (Ip)." },
  { "en": "Apa Itu Titik Netral (Neutral Point) Di Hubungan Y?", "id": "Titik Pertemuan Tiga Fasa." },
  { "en": "Apa Itu Tegangan Fasa (Phase Voltage) Di Hubungan Delta?", "id": "Tegangan Pada Impedansi Fasa (Vp)." },
  { "en": "Apa Itu Tegangan Saluran (Line Voltage) Di Hubungan Delta?", "id": "Tegangan Antara Dua Saluran (VLL)." },
  { "en": "Apa Hubungan Tegangan Saluran Dan Fasa Di Hubungan Delta?", "id": "Tegangan Saluran (VLL) = Tegangan Fasa (Vp)." },
  { "en": "Apa Itu Arus Fasa (Phase Current) Di Hubungan Delta?", "id": "Arus Yang Mengalir Pada Impedansi Fasa." },
  { "en": "Apa Itu Arus Saluran (Line Current) Di Hubungan Delta?", "id": "Arus Yang Mengalir Di Saluran Transmisi." },
  { "en": "Apa Hubungan Arus Saluran Dan Fasa Di Hubungan Delta?", "id": "IL = Ip x Akar(3) Sudut -30 Derajat." },
  { "en": "Apakah Hubungan Delta Memiliki Titik Netral?", "id": "Tidak, Hubungan Delta Tidak Memiliki Netral." },
  { "en": "Apa Itu Urutan Fasa (Phase Sequence)?", "id": "Urutan Puncak Tegangan Fasa Mencapai Maksimum." },
  { "en": "Apa Urutan Fasa Positif (ABC)?", "id": "Fasa A, Lalu B, Lalu C (Beda 120 Derajat)." },
  { "en": "Apa Urutan Fasa Negatif (ACB)?", "id": "Fasa A, Lalu C, Lalu B (Beda 120 Derajat)." },
  { "en": "Bagaimana Fasor Urutan Fasa Positif (ABC)?", "id": "Va=V Sudut 0, Vb=V Sudut -120, Vc=V Sudut +120." },
  { "en": "Bagaimana Fasor Urutan Fasa Negatif (ACB)?", "id": "Va=V Sudut 0, Vc=V Sudut -120, Vb=V Sudut +120." },
  { "en": "Apa Itu Beban Seimbang (Balanced Load) Tiga Fasa?", "id": "Ketiga Impedansi Fasa Identik (Sama Besar)." },
  { "en": "Apa Keuntungan Beban Seimbang?", "id": "Arus Di Saluran Netral Nol (Pada Hubungan Y)." },
  { "en": "Berapa Arus Netral (In) Pada Beban Y Seimbang?", "id": "In = 0 Ampere." },
  { "en": "Apa Itu Beban Tidak Seimbang (Unbalanced Load)?", "id": "Impedansi Fasa Tidak Identik." },
  { "en": "Bagaimana Menganalisis Beban Y-Y Seimbang?", "id": "Dapat Dianalisis Per Fasa (Single-Phase Analysis)." },
  { "en": "Mengapa Analisis Per Fasa Bisa Dilakukan?", "id": "Karena Netral Ke Netral Terhubung (Impedansi Nol)." },
  { "en": "Bagaimana Menganalisis Beban Delta-Delta Seimbang?", "id": "Gunakan Analisis Per Fasa (Tegangan VLL = Vp)." },
  { "en": "Bagaimana Menganalisis Beban Y-Delta Seimbang?", "id": "Ubah Beban Delta Ke Y Ekuivalen." },
  { "en": "Bagaimana Menganalisis Beban Delta-Y Seimbang?", "id": "Gunakan Analisis Per Fasa (Arus IL = Ip)." },
  { "en": "Apa Rumus Konversi Impedansi Delta Ke Y?", "id": "ZY = ZDelta / 3 (Untuk Beban Seimbang)." },
  { "en": "Apa Rumus Konversi Impedansi Y Ke Delta?", "id": "ZDelta = ZY x 3 (Untuk Beban Seimbang)." },
  { "en": "Apa Rumus Daya Rata-Rata (P) Total Tiga Fasa?", "id": "PTotal = 3 x Pp (Daya Per Fasa)." },
  { "en": "Apa Rumus Daya Reaktif (Q) Total Tiga Fasa?", "id": "QTotal = 3 x Qp (Daya Reaktif Per Fasa)." },
  { "en": "Apa Rumus Daya Kompleks (S) Total Tiga Fasa?", "id": "STotal = 3 x Sp (Daya Kompleks Per Fasa)." },
  { "en": "Rumus Daya Rata-Rata (P) Total (Pakai Saluran, Y)?", "id": "PTotal = Akar(3) x VLL x IL x PF." },
  { "en": "Rumus Daya Rata-Rata (P) Total (Pakai Saluran, Delta)?", "id": "PTotal = Akar(3) x VLL x IL x PF." },
  { "en": "Rumus Daya Semu (|S|) Total (Pakai Saluran)?", "id": "|STotal| = Akar(3) x VLL x IL." },
  { "en": "Apa Itu Induktansi Timbal Balik (Mutual Inductance)?", "id": "Fluks Magnetik Satu Kumparan Menginduksi Kumparan Lain." },
  { "en": "Apa Simbol Dan Satuan Induktansi Timbal Balik?", "id": "Simbol M, Satuan Henry (H)." },
  { "en": "Bagaimana Fasor Menganalisis Induktansi Timbal Balik?", "id": "Menambahkan Term Tegangan Induksi (jωM x I)." },
  { "en": "Apa Itu Konvensi Titik (Dot Convention)?", "id": "Menentukan Polaritas Tegangan Induksi Timbal Balik." },
  { "en": "Apa Arti Arus Masuk Titik (Dot)?", "id": "Menghasilkan Tegangan Positif Di Titik Kumparan Lain." },
  { "en": "Apa Tegangan Induksi Jika Arus I1 Masuk Titik?", "id": "Tegangan V2 = +jωM x I1 (Pada Kumparan 2)." },
  { "en": "Apa Tegangan Induksi Jika Arus I1 Keluar Titik?", "id": "Tegangan V2 = -jωM x I1 (Pada Kumparan 2)." },
  { "en": "Apa Itu Transformator (Transformer) Ideal?", "id": "Dua Kumparan Terkopel Sempurna (K = 1)." },
  { "en": "Apa Itu Rasio Lilitan (Turns Ratio / n)?", "id": "Rasio Jumlah Lilitan Sekunder (N2) Ke Primer (N1)." },
  { "en": "Apa Rumus Rasio Lilitan (n)?", "id": "n = N2 / N1." },
  { "en": "Apa Hubungan Tegangan Fasor Di Trafo Ideal?", "id": "V2 / V1 = N2 / N1 = n." },
  { "en": "Apa Hubungan Arus Fasor Di Trafo Ideal?", "id": "I2 / I1 = N1 / N2 = 1 / n." },
  { "en": "Apa Itu Trafo Step-Up?", "id": "Tegangan Sekunder Lebih Tinggi (n > 1)." },
  { "en": "Apa Itu Trafo Step-Down?", "id": "Tegangan Sekunder Lebih Rendah (n < 1)." },
  { "en": "Apa Itu Impedansi Refleksi (Reflected Impedance)?", "id": "Impedansi Beban (ZL) Dilihat Dari Sisi Primer." },
  { "en": "Apa Rumus Impedansi Refleksi (Zin) Trafo Ideal?", "id": "Zin = ZL / (n Kuadrat)." },
  { "en": "Apa Rumus Lain Impedansi Refleksi (Zin)?", "id": "Zin = (N1 / N2) Kuadrat x ZL." },
  { "en": "Apakah Trafo Bekerja Pada Arus DC?", "id": "Tidak, Trafo Membutuhkan Fluks Magnetik Berubah (AC)." },
  { "en": "Apa Itu Respon Frekuensi (Frequency Response)?", "id": "Perilaku Rangkaian Terhadap Perubahan Frekuensi Sumber." },
  { "en": "Apa Itu Fungsi Transfer (Transfer Function / H(ω))?", "id": "Rasio Fasor Output Terhadap Fasor Input." },
  { "en": "Bagaimana Fungsi Transfer (H(ω)) Dinyatakan?", "id": "Sebagai Bilangan Kompleks (Magnitudo Dan Fasa)." },
  { "en": "Apa Rumus Fungsi Transfer H(ω)?", "id": "H(ω) = Vout(ω) / Vin(ω)." },
  { "en": "Apa Itu Magnitudo Respon (Magnitude Response)?", "id": "Plot Magnitudo |H(ω)| Terhadap Frekuensi (ω)." },
  { "en": "Apa Itu Fasa Respon (Phase Response)?", "id": "Plot Sudut Fasa H(ω) Terhadap Frekuensi (ω)." },
  { "en": "Apa Itu Plot Bode (Bode Plot)?", "id": "Plot Respon Frekuensi Menggunakan Skala Logaritmik." },
  { "en": "Apa Sumbu Vertikal Plot Bode Magnitudo?", "id": "Gain Dalam Decibel (dB)." },
  { "en": "Apa Rumus Gain Dalam Decibel (dB)?", "id": "Gain (dB) = 20 x log10 (|H(ω)|)." },
  { "en": "Apa Sumbu Horizontal Plot Bode?", "id": "Frekuensi (ω Atau f) Dalam Skala Log." },
  { "en": "Apa Sumbu Vertikal Plot Bode Fasa?", "id": "Sudut Fasa Dalam Derajat." },
  { "en": "Apa Itu Decibel (dB) Pada Daya?", "id": "Gain (dB) = 10 x log10 (Pout / Pin)." },
  { "en": "Apa Arti Gain 0 dB?", "id": "Magnitudo |H(ω)| = 1 (Output = Input)." },
  { "en": "Apa Arti Gain 3 dB?", "id": "Magnitudo |H(ω)| Sekitar 1.414 (Daya Ganda)." },
  { "en": "Apa Arti Gain -3 dB?", "id": "Magnitudo |H(ω)| Sekitar 0.707 (Daya Setengah)." },
  { "en": "Apa Frekuensi Cutoff (Dalam dB)?", "id": "Frekuensi Saat Gain Turun -3 dB Dari Maksimum." },
  { "en": "Apa Itu Zero Dalam Fungsi Transfer?", "id": "Frekuensi Yang Membuat H(ω) = 0 (Output Nol)." },
  { "en": "Apa Itu Pole Dalam Fungsi Transfer?", "id": "Frekuensi Yang Membuat H(ω) Tak Hingga (Resonansi)." },
  { "en": "Apa Kemiringan (Slope) LPF Ideal Di Plot Bode?", "id": "Kemiringan -20 dB Per Dekade Setelah Cutoff." },
  { "en": "Apa Kemiringan (Slope) HPF Ideal Di Plot Bode?", "id": "Kemiringan +20 dB Per Dekade Sebelum Cutoff." },
  { "en": "Apa Itu Satu Dekade (Decade) Di Plot Bode?", "id": "Perubahan Frekuensi Sepuluh Kali Lipat (Contoh: 10 Ke 100)." },
  { "en": "Apa Itu Satu Oktaf (Octave) Di Plot Bode?", "id": "Perubahan Frekuensi Dua Kali Lipat (Contoh: 10 Ke 20)." },
  { "en": "Berapa -20 dB Per Dekade Dalam Oktaf?", "id": "Sekitar -6 dB Per Oktaf." },
  { "en": "Apa Itu Filter Band-Pass (Band-Pass Filter / BPF)?", "id": "Meloloskan Rentang Frekuensi Tertentu (Bandwidth)." },
  { "en": "Contoh BPF Pasif Sederhana?", "id": "Rangkaian RLC Seri (Output Di R)." },
  { "en": "Apa Itu Filter Band-Stop (Band-Stop Filter / BSF)?", "id": "Meredam Rentang Frekuensi Tertentu (Bandwidth)." },
  { "en": "Sebutan Lain Filter Band-Stop?", "id": "Filter Notch Atau Band-Reject." },
  { "en": "Contoh BSF Pasif Sederhana?", "id": "Rangkaian RLC Seri (Output Di L Dan C)." },
  { "en": "Apa Itu Rangkaian Resonansi Seri?", "id": "R, L, Dan C Terhubung Seri." },
  { "en": "Apa Itu Rangkaian Resonansi Paralel?", "id": "R, L, Dan C Terhubung Paralel." },
  { "en": "Impedansi Resonansi Seri Adalah?", "id": "Minimum (Z = R)." },
  { "en": "Impedansi Resonansi Paralel Ideal Adalah?", "id": "Maksimum (Z = R)." },
  { "en": "Fungsi Transfer Dinyatakan H(s) Dimana s =?", "id": "s = jω (Variabel Laplace Domain Frekuensi)." },
  { "en": "Apa Fungsi Transfer LPF RC (Vout Di C)?", "id": "H(ω) = 1 / (1 + jωRC)." },
  { "en": "Apa Fungsi Transfer HPF RC (Vout Di R)?", "id": "H(ω) = jωRC / (1 + jωRC)." },
  { "en": "Bagaimana Fasor Menangani Operasi Diferensial (Turunan)?", "id": "Turunan d/dt Menjadi Perkalian jω." },
  { "en": "Bagaimana Fasor Menangani Operasi Integral?", "id": "Integral Menjadi Pembagian jω." },
  { "en": "Apa Bentuk Fasor Persamaan Diferensial V = L (dI/dt)?", "id": "V = L (jωI) = jωLI." },
  { "en": "Apa Bentuk Fasor Persamaan Diferensial I = C (dV/dt)?", "id": "I = C (jωV) = jωCV." },
  { "en": "Apa Hubungan Fasor, Fourier, Dan Laplace?", "id": "Fasor Adalah Kasus Khusus Transformasi Fourier/Laplace." },
  { "en": "Kapan Fasor Kasus Khusus Transformasi Laplace?", "id": "Saat s = jω (Hanya AC Steady State)." },
  { "en": "Apa Satuan Konduktansi (G)?", "id": "Siemens (S)." },
  { "en": "Apa Satuan Suseptansi (B)?", "id": "Siemens (S)." },
  { "en": "Konduktansi (G) Adalah Bagian Apa?", "id": "Bagian Riil Dari Admitansi (Y)." },
  { "en": "Suseptansi (B) Adalah Bagian Apa?", "id": "Bagian Imajiner Dari Admitansi (Y)." },
  { "en": "Bagaimana Hubungan Y Dan Z?", "id": "Y = 1 / Z." },
  { "en": "Bagaimana Hubungan Z Dan Y?", "id": "Z = 1 / Y." },
  { "en": "Apa Rumus G Dari R Dan X?", "id": "G = R / (R Kuadrat + X Kuadrat)." },
  { "en": "Apa Rumus B Dari R Dan X?", "id": "B = -X / (R Kuadrat + X Kuadrat)." },
  { "en": "Apa Rumus R Dari G Dan B?", "id": "R = G / (G Kuadrat + B Kuadrat)." },
  { "en": "Apa Rumus X Dari G Dan B?", "id": "X = -B / (G Kuadrat + B Kuadrat)." },
  { "en": "Jika Z = 3 + j4 Ohm, Berapa Y?", "id": "Y = 0.12 - j0.16 Siemens." },
  { "en": "Jika Y = 0.6 + j0.8 S, Berapa Z?", "id": "Z = 0.6 - j0.8 Ohm." },
  { "en": "Fasor Sering Menggunakan Nilai RMS (Root Mean Square)?", "id": "Ya, Terutama Untuk Analisis Daya." },
  { "en": "Apa Rumus P Jika V Dan I Adalah Fasor RMS?", "id": "P = |V| x |I| x PF." },
  { "en": "Apa Rumus P Jika V Dan I Adalah Fasor Amplitudo?", "id": "P = (1/2) x |V| x |I| x PF." },
  { "en": "Standar Umum Fasor Rangkaian Menggunakan Apa?", "id": "Umumnya Menggunakan Amplitudo (Puncak)." },
  { "en": "Apa Keuntungan Menggunakan Fasor RMS?", "id": "Rumus Daya (P, Q, S) Lebih Sederhana." },
  { "en": "Jika V = 120 Sudut 0 (RMS), Berapa Amplitudo (Vm)?", "id": "Vm = 120 x Akar(2)." },
  { "en": "Jika V(t) = 100 Cos(ωt), Berapa Fasor V (RMS)?", "id": "V = (100 / Akar(2)) Sudut 0." },
  { "en": "Apa Satuan Daya Rata-Rata (P)?", "id": "Watt (W)." },
  { "en": "Apa Satuan Daya Reaktif (Q)?", "id": "Volt-Ampere Reactive (VAR)." },
  { "en": "Apa Satuan Daya Semu (|S|)?", "id": "Volt-Ampere (VA)." },
  { "en": "Apa Satuan Daya Kompleks (S)?", "id": "Volt-Ampere (VA)." },
  { "en": "Apakah P (Daya Rata-Rata) Selalu Bernilai Positif?", "id": "Ya, Daya Rata-Rata Diserap (Positif)." },
  { "en": "Apakah Q (Daya Reaktif) Bisa Bernilai Negatif?", "id": "Ya, Jika Beban Kapasitif (Leading)." },
  { "en": "Apakah Q (Daya Reaktif) Bisa Bernilai Positif?", "id": "Ya, Jika Beban Induktif (Lagging)." },
  { "en": "Apa Rumus S (Kompleks) Jika V Dan I Adalah RMS?", "id": "S = V x I* (I Konjugat)." },
  { "en": "Apa Rumus S (Kompleks) Jika V Dan I Adalah Amplitudo?", "id": "S = (1/2) x V x I* (I Konjugat)." },
  { "en": "Bagaimana Menghitung Total Daya Kompleks (S) Seri?", "id": "STotal = S1 + S2 + ... + Sn." },
  { "en": "Bagaimana Menghitung Total Daya Kompleks (S) Paralel?", "id": "STotal = S1 + S2 + ... + Sn." },
  { "en": "Apakah Daya Rata-Rata (P) Total Adalah Jumlah P Individu?", "id": "Ya, PTotal = P1 + P2." },
  { "en": "Apakah Daya Reaktif (Q) Total Adalah Jumlah Q Individu?", "id": "Ya, QTotal = Q1 + Q2." },
  { "en": "Apakah Daya Semu (|S|) Total Adalah Jumlah |S| Individu?", "id": "Tidak, |STotal| Bukan |S1| + |S2|." },
  { "en": "Beban Induktif Menyerap Atau Menyuplai Q?", "id": "Menyerap Daya Reaktif (Q Positif)." },
  { "en": "Beban Kapasitif Menyerap Atau Menyuplai Q?", "id": "Menyuplai Daya Reaktif (Q Negatif)." },
  { "en": "Apa Tujuan Menambah Kapasitor Paralel?", "id": "Memperbaiki Faktor Daya (PF) Lagging." },
  { "en": "Kapasitor Paralel Menyuplai Apa?", "id": "Menyuplai Daya Reaktif (Q) Ke Beban." },
  { "en": "Apa Yang Terjadi Pada P Beban Setelah Koreksi PF?", "id": "Daya P Beban Tetap Tidak Berubah." },
  { "en": "Apa Yang Terjadi Pada Arus Sumber Setelah Koreksi PF?", "id": "Arus (I) Dari Sumber Berkurang." },
  { "en": "Apa Yang Terjadi Pada |S| Sumber Setelah Koreksi PF?", "id": "Daya Semu (|S|) Sumber Berkurang." },
  { "en": "Apa Faktor Daya (PF) Ideal Setelah Koreksi?", "id": "PF = 1 (Unity)." },
  { "en": "Apa Rumus Q Kapasitor (Qc) Untuk Koreksi PF?", "id": "Qc = P x (Tan(θ_Lama) - Tan(θ_Baru))." },
  { "en": "Bagaimana Menghitung C Untuk Koreksi PF (Tegangan Vrms)?", "id": "C = Qc / (ω x (Vrms Kuadrat))." },
  { "en": "Apa Itu Wattmeter?", "id": "Alat Ukur Daya Rata-Rata (P)." },
  { "en": "Bagaimana Wattmeter Mengukur Daya Tiga Fasa Seimbang?", "id": "Gunakan Satu Wattmeter, Hasilnya Kali Tiga." },
  { "en": "Apa Itu Metode Dua Wattmeter?", "id": "Mengukur Daya Total Tiga Fasa (Seimbang/Tidak)." },
  { "en": "Apa Rumus Daya Total (PTotal) Metode Dua Wattmeter?", "id": "PTotal = W1 + W2." },
  { "en": "Apakah Metode Dua Wattmeter Berlaku Untuk Beban Tidak Seimbang?", "id": "Ya, Berlaku Untuk Y Atau Delta." },
  { "en": "Bagaimana Menghitung Q Total Dari Metode Dua Wattmeter?", "id": "QTotal = Akar(3) x (W2 - W1)." },
  { "en": "Kapan W1 = W2 Di Metode Dua Wattmeter?", "id": "Saat Beban Resistif Murni (PF = 1)." },
  { "en": "Kapan W1 Atau W2 Bernilai Negatif?", "id": "Saat Faktor Daya (PF) Kurang Dari 0.5." },
  { "en": "Apa Itu Rangkaian Magnetik (Magnetic Circuit)?", "id": "Jalur Tertutup Untuk Fluks Magnetik." },
  { "en": "Apa Analogi Tegangan (V) Di Rangkaian Magnetik?", "id": "Gaya Gerak Magnet (MMF / GGM)." },
  { "en": "Apa Analogi Arus (I) Di Rangkaian Magnetik?", "id": "Fluks Magnetik (Φ / Phi)." },
  { "en": "Apa Analogi Resistansi (R) Di Rangkaian Magnetik?", "id": "Reluktansi (R / Reluctance)." },
  { "en": "Apa Rumus Hukum Ohm Rangkaian Magnetik?", "id": "MMF = Φ x R." },
  { "en": "Apa Satuan Fluks Magnetik (Φ)?", "id": "Weber (Wb)." },
  { "en": "Apa Satuan Gaya Gerak Magnet (MMF)?", "id": "Ampere-Lilitan (A-t)." },
  { "en": "Apa Satuan Reluktansi (R)?", "id": "Ampere-Lilitan Per Weber (A-t/Wb)." },
  { "en": "Apa Rumus Gaya Gerak Magnet (MMF) Dari Kumparan?", "id": "MMF = N x I (Lilitan x Arus)." },
  { "en": "Apa Rumus Reluktansi (R) Material?", "id": "R = l / (μ x A)." },
  { "en": "Apa Itu l Di Rumus Reluktansi?", "id": "Panjang Rata-Rata Jalur Magnetik." },
  { "en": "Apa Itu A Di Rumus Reluktansi?", "id": "Luas Penampang Inti." },
  { "en": "Apa Itu μ (Mu) Di Rumus Reluktansi?", "id": "Permeabilitas Magnetik Material." },
  { "en": "Apa Rumus Permeabilitas (μ)?", "id": "μ = μo x μr." },
  { "en": "Apa Itu μo (Mu Nol)?", "id": "Permeabilitas Ruang Hampa." },
  { "en": "Apa Itu μr (Mu Relatif)?", "id": "Permeabilitas Relatif Material." },
  { "en": "Apa Itu Medan Magnet (H)?", "id": "Intensitas Medan Magnet." },
  { "en": "Apa Rumus Medan Magnet (H)?", "id": "H = MMF / l = (N x I) / l." },
  { "en": "Apa Satuan Medan Magnet (H)?", "id": "Ampere-Lilitan Per Meter (A-t/m)." },
  { "en": "Apa Itu Kerapatan Fluks (B)?", "id": "Fluks Magnetik Per Satuan Luas." },
  { "en": "Apa Rumus Kerapatan Fluks (B)?", "id": "B = Φ / A." },
  { "en": "Apa Satuan Kerapatan Fluks (B)?", "id": "Tesla (T) Atau Wb/m Kuadrat." },
  { "en": "Apa Hubungan B Dan H?", "id": "B = μ x H." },
  { "en": "Apakah Fasor Digunakan Di Rangkaian Magnetik AC?", "id": "Ya, Jika Arus (I) Adalah Sinusoidal (AC)." },
  { "en": "Bagaimana Bentuk Fasor MMF = N x I?", "id": "Fasor MMF = N x Fasor I." },
  { "en": "Bagaimana Bentuk Fasor Φ = MMF / R?", "id": "Fasor Φ = Fasor MMF / Reluktansi." },
  { "en": "Apa Itu Tegangan Induksi (Hukum Faraday)?", "id": "e(t) = -N x (dΦ / dt)." },
  { "en": "Apa Bentuk Fasor Tegangan Induksi (E)?", "id": "Fasor E = -N x (jω x Fasor Φ)." },
  { "en": "Apa Itu Induktansi Diri (L)?", "id": "L = (N Kuadrat) / R." },
  { "en": "Apa Bentuk Fasor Impedansi Trafo (Refleksi)?", "id": "ZPrimer = (N1/N2) Kuadrat x ZSekunder." },
  { "en": "Apa Itu Filter Orde Pertama (First-Order Filter)?", "id": "Filter Dengan Satu Komponen Reaktif (C Atau L)." },
  { "en": "Apa Kemiringan (Slope) Filter Orde Pertama?", "id": "-20 dB Per Dekade." },
  { "en": "Apa Itu Filter Orde Kedua (Second-Order Filter)?", "id": "Filter Dengan Dua Komponen Reaktif (LC Atau RLC)." },
  { "en": "Apa Kemiringan (Slope) Filter Orde Kedua?", "id": "-40 dB Per Dekade." },
  { "en": "Apa Itu Plot Nyquist?", "id": "Plot Respon Frekuensi Di Bidang Kompleks." },
  { "en": "Apa Sumbu Plot Nyquist?", "id": "Sumbu Riil Dan Sumbu Imajiner H(jω)." },
  { "en": "Apa Itu Sinyal DC (Direct Current)?", "id": "Sinyal Dengan Frekuensi Nol (ω = 0)." },
  { "en": "Apa Impedansi Kapasitor (ZC) Pada DC?", "id": "Tak Hingga (Open Circuit)." },
  { "en": "Apa Impedansi Induktor (ZL) Pada DC?", "id": "Nol (Short Circuit)." },
  { "en": "Apa Itu Sinyal AC (Alternating Current)?", "id": "Sinyal Dengan Frekuensi Bukan Nol (ω > 0)." },
  { "en": "Apa Impedansi Kapasitor (ZC) Pada Frekuensi Tinggi?", "id": "Mendekati Nol (Short Circuit)." },
  { "en": "Apa Impedansi Induktor (ZL) Pada Frekuensi Tinggi?", "id": "Mendekati Tak Hingga (Open Circuit)." },
  { "en": "Apakah Fasor Bekerja Untuk Sinyal Kotak (Square Wave)?", "id": "Tidak, Hanya Untuk Sinusoidal Murni." },
  { "en": "Bagaimana Menganalisis Sinyal Kotak?", "id": "Gunakan Deret Fourier (Fourier Series)." },
  { "en": "Apa Itu Deret Fourier?", "id": "Penjumlahan Sinusoida Dengan Frekuensi Berbeda." },
  { "en": "Bagaimana Fasor Menganalisis Deret Fourier?", "id": "Gunakan Superposisi Untuk Setiap Frekuensi (Harmonisa)." },
  { "en": "Apa Itu Harmonisa (Harmonics)?", "id": "Sinusoida Kelipatan Frekuensi Fundamental." },
  { "en": "Apakah Impedansi (Z) Berbeda Untuk Setiap Harmonisa?", "id": "Ya, Impedansi Bergantung Pada Frekuensi (nω)." },
  { "en": "Apa Itu Daya Sesaat (Instantaneous Power / p(t))?", "id": "Daya Pada Setiap Waktu t." },
  { "en": "Apa Rumus Daya Sesaat p(t)?", "id": "Rumus p(t) = v(t) x i(t)." },
  { "en": "Daya Sesaat Terdiri Dari Komponen Apa?", "id": "Konstan (P) Dan Oszilasi (Frekuensi 2ω)." },
  { "en": "Apa Frekuensi Oszilasi Daya Sesaat p(t)?", "id": "Dua Kali Frekuensi Sumber (2ω)." },
  { "en": "Apa Hubungan P (Rata-Rata) Dan p(t)?", "id": "P Adalah Komponen DC Dari p(t)." },
  { "en": "Apa Daya Sesaat Resistor pR(t)?", "id": "Selalu Positif (Menyerap Daya)." },
  { "en": "Apa Daya Sesaat Induktor pL(t)?", "id": "Ber-oszilasi (Menyimpan Dan Melepas)." },
  { "en": "Apa Daya Sesaat Kapasitor pC(t)?", "id": "Ber-oszilasi (Menyimpan Dan Melepas)." },
  { "en": "Apa Daya Rata-Rata pL(t) Atau pC(t)?", "id": "Nol Watt (0 W)." },
  { "en": "Apa Itu Konservasi Daya Kompleks (Complex Power Conservation)?", "id": "Total Daya Kompleks (S) Disuplai = Diserap." },
  { "en": "Apakah Daya Rata-Rata (P) Total Terkonservasi?", "id": "Ya, Total P Disuplai = Total P Diserap." },
  { "en": "Apakah Daya Reaktif (Q) Total Terkonservasi?", "id": "Ya, Total Q Disuplai = Total Q Diserap." },
  { "en": "Sumber Menyerap Atau Menyuplai Daya (P)?", "id": "Umumnya Menyuplai Daya (P Negatif)." },
  { "en": "Beban Resistif Menyerap Atau Menyuplai Daya (P)?", "id": "Menyerap Daya (P Positif)." },
  { "en": "Beban Induktif Menyerap Atau Menyuplai Daya (Q)?", "id": "Menyerap Daya (Q Positif)." },
  { "en": "Beban Kapasitif Menyerap Atau Menyuplai Daya (Q)?", "id": "Menyuplai Daya (Q Negatif)." },
  { "en": "Apa Rumus Tangen Sudut PF (Metode Dua Wattmeter)?", "id": "Tan(θ) = Akar(3) x (W2 - W1) / (W1 + W2)." },
  { "en": "Kapan W1 = 0 Di Metode Dua Wattmeter?", "id": "Saat Faktor Daya (PF) = 0.5 Lagging." },
  { "en": "Kapan W2 = 0 Di Metode Dua Wattmeter?", "id": "Saat Faktor Daya (PF) = 0.5 Leading." },
  { "en": "Kapan W1 = -W2 (Nilai Absolut, Tanda Beda)?", "id": "Saat Beban Reaktif Murni (PF = 0)." },
  { "en": "Hubungan Wattmeter W1 (Metode Dua Wattmeter)?", "id": "Kumparan Arus Fasa A, Tegangan Fasa AB." },
  { "en": "Hubungan Wattmeter W2 (Metode Dua Wattmeter)?", "id": "Kumparan Arus Fasa C, Tegangan Fasa CB." },
  { "en": "Fasa Referensi Tegangan (Metode Dua Wattmeter)?", "id": "Fasa B (Common Voltage Coil)." },
  { "en": "Apa Itu Sistem Tiga Fasa Tidak Seimbang (Unbalanced)?", "id": "Impedansi Beban Fasa Tidak Sama." },
  { "en": "Konsekuensi Beban Y Tidak Seimbang (Tanpa Netral)?", "id": "Tegangan Fasa Beban Tidak Seimbang." },
  { "en": "Konsekuensi Beban Y Tidak Seimbang (Dengan Netral)?", "id": "Arus Mengalir Di Saluran Netral." },
  { "en": "Bagaimana Menganalisis Rangkaian Tidak Seimbang?", "id": "Gunakan Analisis Mesh Atau Node." },
  { "en": "Apakah Analisis Per Fasa Berlaku Untuk Beban Tidak Seimbang?", "id": "Tidak, Tidak Berlaku Lagi." },
  { "en": "Apa Itu Komponen Simetris (Symmetrical Components)?", "id": "Metode Analisis Rangkaian Tidak Seimbang." },
  { "en": "Tiga Komponen Simetris Adalah?", "id": "Urutan Positif, Negatif, Dan Nol." },
  { "en": "Apa Itu Komponen Urutan Positif (Positive Sequence)?", "id": "Set Tiga Fasa Seimbang Urutan ABC." },
  { "en": "Apa Itu Komponen Urutan Negatif (Negative Sequence)?", "id": "Set Tiga Fasa Seimbang Urutan ACB." },
  { "en": "Apa Itu Komponen Urutan Nol (Zero Sequence)?", "id": "Tiga Fasor Sefasa Dan Sama Besar." },
  { "en": "Apa Itu Jaringan Dua Gerbang (Two-Port Network)?", "id": "Kotak Hitam Rangkaian Dengan Empat Terminal." },
  { "en": "Apa Parameter Jaringan Dua Gerbang?", "id": "Parameter Z, Y, H, T (ABCD)." },
  { "en": "Apa Itu Parameter Z (Impedansi)?", "id": "Merepresentasikan V Sebagai Fungsi I." },
  { "en": "Apa Persamaan Parameter Z (V1)?", "id": "V1 = Z11 x I1 + Z12 x I2." },
  { "en": "Apa Persamaan Parameter Z (V2)?", "id": "V2 = Z21 x I1 + Z22 x I2." },
  { "en": "Bagaimana Mengukur Z11?", "id": "Z11 = V1 / I1 Saat I2 = 0 (Gerbang 2 Terbuka)." },
  { "en": "Bagaimana Mengukur Z21?", "id": "Z21 = V2 / I1 Saat I2 = 0 (Gerbang 2 Terbuka)." },
  { "en": "Bagaimana Mengukur Z12?", "id": "Z12 = V1 / I2 Saat I1 = 0 (Gerbang 1 Terbuka)." },
  { "en": "Bagaimana Mengukur Z22?", "id": "Z22 = V2 / I2 Saat I1 = 0 (Gerbang 1 Terbuka)." },
  { "en": "Apa Itu Parameter Y (Admitansi)?", "id": "Merepresentasikan I Sebagai Fungsi V." },
  { "en": "Apa Persamaan Parameter Y (I1)?", "id": "I1 = Y11 x V1 + Y12 x V2." },
  { "en": "Apa Persamaan Parameter Y (I2)?", "id": "I2 = Y21 x V1 + Y22 x V2." },
  { "en": "Bagaimana Mengukur Y11?", "id": "Y11 = I1 / V1 Saat V2 = 0 (Gerbang 2 Dihubung Singkat)." },
  { "en": "Bagaimana Mengukur Y21?", "id": "Y21 = I2 / V1 Saat V2 = 0 (Gerbang 2 Dihubung Singkat)." },
  { "en": "Bagaimana Mengukur Y12?", "id": "Y12 = I1 / V2 Saat V1 = 0 (Gerbang 1 Dihubung Singkat)." },
  { "en": "Bagaimana Mengukur Y22?", "id": "Y22 = I2 / V2 Saat V1 = 0 (Gerbang 1 Dihubung Singkat)." },
  { "en": "Kapan Jaringan Resiprokal (Reciprocal)?", "id": "Saat Z12 = Z21 Atau Y12 = Y21." },
  { "en": "Kapan Jaringan Simetris (Symmetrical)?", "id": "Saat Z11 = Z22 Atau Y11 = Y22." },
  { "en": "Apa Itu Parameter H (Hybrid)?", "id": "Campuran Z Dan Y (V1, I2 Fungsi I1, V2)." },
  { "en": "Apa Persamaan Parameter H (V1)?", "id": "V1 = H11 x I1 + H12 x V2." },
  { "en": "Apa Persamaan Parameter H (I2)?", "id": "I2 = H21 x I1 + H22 x V2." },
  { "en": "Apa Itu Parameter T (Transmisi / ABCD)?", "id": "Input (V1, I1) Fungsi Output (V2, -I2)." },
  { "en": "Apa Persamaan Parameter T (V1)?", "id": "V1 = A x V2 - B x I2." },
  { "en": "Apa Persamaan Parameter T (I1)?", "id": "I1 = C x V2 - D x I2." },
  { "en": "Apa Itu Koefisien Kopling Magnetik (k)?", "id": "Ukuran Seberapa Erat Dua Kumparan Terkopel." },
  { "en": "Berapa Nilai Koefisien Kopling (k)?", "id": "Antara 0 Dan 1 (0 <= k <= 1)." },
  { "en": "Apa Arti k = 1?", "id": "Kopling Sempurna (Trafo Ideal)." },
  { "en": "Apa Arti k = 0?", "id": "Tidak Ada Kopling Sama Sekali." },
  { "en": "Apa Rumus Koefisien Kopling (k)?", "id": "k = M / Akar(L1 x L2)." },
  { "en": "Apa Rumus Induktansi Timbal Balik (M) Dari k?", "id": "M = k x Akar(L1 x L2)." },
  { "en": "Apa Energi Yang Tersimpan Di Induktor Terkopel?", "id": "W = (1/2)L1 x I1² + (1/2)L2 x I2² +/- M x I1 x I2." },
  { "en": "Kapan Tanda Positif (+) Energi Terkopel?", "id": "Saat Kedua Arus Masuk Atau Keluar Titik." },
  { "en": "Kapan Tanda Negatif (-) Energi Terkopel?", "id": "Saat Satu Arus Masuk Dan Satu Keluar Titik." },
  { "en": "Apa Itu Trafo Linear (Linear Transformer)?", "id": "Trafo Dimana k Kurang Dari 1." },
  { "en": "Apa Itu Trafo Inti Udara (Air-Core Transformer)?", "id": "Trafo Tanpa Inti Feromagnetik (k Rendah)." },
  { "en": "Apa Itu Rangkaian Ekuivalen T Trafo Linear?", "id": "Mengganti Kopling Magnetik Dengan Induktor." },
  { "en": "Apa Itu Damping (Damping) Rangkaian RLC Seri?", "id": "Perilaku Respon Transien Rangkaian." },
  { "en": "Apa Itu Faktor Damping (α / Alpha)?", "id": "Faktor Damping α = R / (2L)." },
  { "en": "Apa Itu Frekuensi Resonansi Alami Tak Teredam?", "id": "ωo = 1 / Akar(LC)." },
  { "en": "Kapan Respon Overdamped (Teredam Lebih)?", "id": "Saat α > ωo." },
  { "en": "Kapan Respon Critically Damped (Teredam Kritis)?", "id": "Saat α = ωo." },
  { "en": "Kapan Respon Underdamped (Teredam Kurang)?", "id": "Saat α < ωo." },
  { "en": "Apa Respon Underdamped (Teredam Kurang)?", "id": "Respon Ber-oszilasi Dengan Amplitudo Menurun." },
  { "en": "Apa Respon Overdamped (Teredam Lebih)?", "id": "Respon Meluruh Perlahan Tanpa Osilasi." },
  { "en": "Apa Respon Critically Damped (Teredam Kritis)?", "id": "Respon Meluruh Tercepat Tanpa Osilasi." },
  { "en": "Apa Hubungan Q Faktor Dan Damping?", "id": "Q = ωo / (2α)." },
  { "en": "Apa Q Faktor Untuk Respon Underdamped?", "id": "Q > 0.5." },
  { "en": "Apa Q Faktor Untuk Respon Critically Damped?", "id": "Q = 0.5." },
  { "en": "Apa Q Faktor Untuk Respon Overdamped?", "id": "Q < 0.5." },
  { "en": "Apakah Analisis Fasor Menganalisis Damping?", "id": "Tidak, Fasor Untuk Steady State (ACSS)." },
  { "en": "Analisis Damping (Transien) Menggunakan Domain Apa?", "id": "Domain Waktu (t) Atau Domain Laplace (s)." },
  { "en": "Apa Itu Skala Magnitudo (Magnitude Scaling)?", "id": "Mengubah Impedansi Rangkaian Sebesar Faktor Km." },
  { "en": "Bagaimana Skala Magnitudo (Km) Mengubah R?", "id": "R_baru = Km x R_lama." },
  { "en": "Bagaimana Skala Magnitudo (Km) Mengubah L?", "id": "L_baru = Km x L_lama." },
  { "en": "Bagaimana Skala Magnitudo (Km) Mengubah C?", "id": "C_baru = C_lama / Km." },
  { "en": "Apa Itu Skala Frekuensi (Frequency Scaling)?", "id": "Menggeser Respon Frekuensi Sebesar Faktor Kf." },
  { "en": "Bagaimana Skala Frekuensi (Kf) Mengubah R?", "id": "R_baru = R_lama (Tetap)." },
  { "en": "Bagaimana Skala Frekuensi (Kf) Mengubah L?", "id": "L_baru = L_lama / Kf." },
  { "en": "Bagaimana Skala Frekuensi (Kf) Mengubah C?", "id": "C_baru = C_lama / Kf." },
  { "en": "Apa Rumus ωo_baru Setelah Skala Frekuensi (Kf)?", "id": "ωo_baru = Kf x ωo_lama." },
  { "en": "Apa Rumus Skala Magnitudo (Km) Dan Frekuensi (Kf) Untuk L?", "id": "L_baru = (Km / Kf) x L_lama." },
  { "en": "Apa Rumus Skala Magnitudo (Km) Dan Frekuensi (Kf) Untuk C?", "id": "C_baru = C_lama / (Km x Kf)." },
  { "en": "Apa Itu Impedansi Karakteristik (Zo) Saluran Transmisi?", "id": "Rasio Fasor Tegangan Dan Arus Gelombang Berjalan." },
  { "en": "Apa Impedansi Input Saluran Transmisi Tak Hingga?", "id": "Zin = Zo (Impedansi Karakteristik)." },
  { "en": "Apa Energi Sesaat Induktor wL(t)?", "id": "wL(t) = 0.5 x L x i(t) Kuadrat." },
  { "en": "Apa Energi Sesaat Kapasitor wC(t)?", "id": "wC(t) = 0.5 x C x v(t) Kuadrat." },
  { "en": "Apa Energi Rata-Rata Disimpan Induktor (RMS)?", "id": "W_L_avg = (1/2) x L x I_rms Kuadrat." },
  { "en": "Apa Energi Rata-Rata Disimpan Kapasitor (RMS)?", "id": "W_C_avg = (1/2) x C x V_rms Kuadrat." },
  { "en": "Apa Itu Respon Natural (Natural Response)?", "id": "Respon Rangkaian Tanpa Sumber." },
  { "en": "Apa Itu Respon Paksa (Forced Response)?", "id": "Respon Rangkaian Karena Sumber." },
  { "en": "Respon Total Rangkaian Adalah?", "id": "Respon Natural Ditambah Respon Paksa." },
  { "en": "Fasor Menganalisis Respon Apa?", "id": "Respon Paksa (Forced Response) ACSS." },
  { "en": "Respon Natural Menghasilkan Apa?", "id": "Kondisi Transien (Transient State)." },
  { "en": "Respon Paksa (ACSS) Menghasilkan Apa?", "id": "Kondisi Stabil (Steady State)." },
  { "en": "Apa Itu Domain s (Laplace)?", "id": "s = Sigma + j Omega." },
  { "en": "Apa Hubungan Fasor Dan Laplace?", "id": "Fasor Adalah Laplace Saat s = j Omega (Sigma=0)." },
  { "en": "Kapan Kita Menggunakan Transformasi Laplace?", "id": "Untuk Analisis Transien Dan Steady State." },
  { "en": "Apa Impedansi (Z) Resistor Di Domain s?", "id": "ZR = R." },
  { "en": "Apa Impedansi (Z) Induktor Di Domain s?", "id": "ZL = sL." },
  { "en": "Apa Impedansi (Z) Kapasitor Di Domain s?", "id": "ZC = 1 / (sC)." },
  { "en": "Apa Perbedaan sL Dan j Omega L?", "id": "sL Untuk Transien, j Omega L Untuk ACSS." },
  { "en": "Apa Itu Kondisi Awal (Initial Condition)?", "id": "Energi Tersimpan Awal (t=0)." },
  { "en": "Apakah Fasor Mempertimbangkan Kondisi Awal?", "id": "Tidak, Fasor Mengasumsikan ACSS (t Tak Hingga)." },
  { "en": "Bagaimana Laplace Menangani Kondisi Awal Induktor (Arus I0)?", "id": "Sumber Tegangan Seri (L x I0)." },
  { "en": "Bagaimana Laplace Menangani Kondisi Awal Kapasitor (Tegangan V0)?", "id": "Sumber Tegangan Seri (V0 / s)." },
  { "en": "Apa Itu Asimtot (Asymptote) Plot Bode?", "id": "Garis Lurus Perkiraan Plot." },
  { "en": "Apa Itu Frekuensi Sudut (Corner Frequency)?", "id": "Sama Dengan Frekuensi Cutoff (-3dB)." },
  { "en": "Apa Kemiringan Asimtot LPF (Orde 1) Jauh Di Atas Cutoff?", "id": "Kemiringan -20 dB/Dekade." },
  { "en": "Apa Kemiringan Asimtot HPF (Orde 1) Jauh Di Bawah Cutoff?", "id": "Kemiringan +20 dB/Dekade." },
  { "en": "Apa Kemiringan Asimtot BPF (Orde 2) Di Frekuensi Rendah?", "id": "Kemiringan +20 dB/Dekade." },
  { "en": "Apa Kemiringan Asimtot BPF (Orde 2) Di Frekuensi Tinggi?", "id": "Kemiringan -20 dB/Dekade." },
  { "en": "Apa Kemiringan Asimtot BSF (Orde 2) Di Frekuensi Rendah?", "id": "Kemiringan 0 dB (Lolos)." },
  { "en": "Apa Kemiringan Asimtot BSF (Orde 2) Di Frekuensi Tinggi?", "id": "Kemiringan 0 dB (Lolos)." },
  { "en": "Apa Fasa LPF (RC) Pada Frekuensi Sangat Rendah?", "id": "Fasa 0 Derajat." },
  { "en": "Apa Fasa LPF (RC) Pada Frekuensi Cutoff?", "id": "Fasa -45 Derajat." },
  { "en": "Apa Fasa LPF (RC) Pada Frekuensi Sangat Tinggi?", "id": "Fasa -90 Derajat." },
  { "en": "Apa Fasa HPF (RC) Pada Frekuensi Sangat Rendah?", "id": "Fasa +90 Derajat." },
  { "en": "Apa Fasa HPF (RC) Pada Frekuensi Cutoff?", "id": "Fasa +45 Derajat." },
  { "en": "Apa Fasa HPF (RC) Pada Frekuensi Sangat Tinggi?", "id": "Fasa 0 Derajat." },
  { "en": "Apa Itu Resonansi Paralel RLC Realistis (Non-Ideal)?", "id": "Induktor Memiliki Resistansi Seri (RL)." },
  { "en": "Kapan Terjadi Resonansi Paralel Realistis?", "id": "Saat Suseptansi (B) Total = 0." },
  { "en": "Apakah Frekuensi Resonansi Paralel Realistis Berubah?", "id": "Ya, Sedikit Berbeda Dari Ideal." },
  { "en": "Apa Frekuensi Resonansi Paralel Realistis?", "id": "Lebih Rendah Dari Frekuensi Resonansi Ideal." },
  { "en": "Apa Impedansi Maksimum Resonansi Paralel Realistis?", "id": "Z_max = L / (R_L x C)." },
  { "en": "Apa Sebutan L / (RC)?", "id": "Impedansi Dinamis Rangkaian Paralel Ideal." },
  { "en": "Apa Itu Trafo Autotransformer (Autotransformer)?", "id": "Trafo Dengan Satu Kumparan (Common Winding)." },
  { "en": "Apa Keuntungan Autotransformer?", "id": "Ukuran Lebih Kecil, Efisiensi Tinggi." },
  { "en": "Apa Kerugian Autotransformer?", "id": "Tidak Ada Isolasi Galvani (Listrik)." },
  { "en": "Apa Itu Sistem Fasa Ganda (Two-Phase System)?", "id": "Dua Sumber AC Beda Fasa 90 Derajat." },
  { "en": "Dimana Sistem Fasa Ganda Digunakan?", "id": "Motor Servo AC Kecil." },
  { "en": "Apa Itu Medan Magnet Berputar (Rotating Magnetic Field)?", "id": "Dihasilkan Oleh Arus Tiga Fasa Di Stator." },
  { "en": "Apa Aplikasi Medan Magnet Berputar?", "id": "Prinsip Dasar Motor Induksi AC." },
  { "en": "Bagaimana Fasor Merepresentasikan Medan Magnet Berputar?", "id": "Penjumlahan Tiga Fasor Spasial (Beda 120 Derajat)." },
  { "en": "Apa Daya Rata-Rata Total Tiga Fasa (Seimbang)?", "id": "P_T = 3 x V_p x I_p x Cos(Theta)." },
  { "en": "Apa Daya Rata-Rata Total Tiga Fasa (Saluran)?", "id": "P_T = Akar(3) x V_L x I_L x PF." },
  { "en": "Apa Daya Reaktif Total Tiga Fasa (Saluran)?", "id": "Q_T = Akar(3) x V_L x I_L x Sin(Theta)." },
  { "en": "Apa Daya Semu Total Tiga Fasa (Saluran)?", "id": "|S_T| = Akar(3) x V_L x I_L." },
  { "en": "Apa Itu Gelombang Berjalan (Traveling Wave) Di Saluran Transmisi?", "id": "Gelombang Tegangan Dan Arus Yang Merambat." },
  { "en": "Apa Itu Gelombang Diam (Standing Wave)?", "id": "Hasil Interferensi Gelombang Pantul Dan Datang." },
  { "en": "Kapan Terjadi Gelombang Diam?", "id": "Saat Saluran Tidak Cocok (Z_L != Z_0)." },
  { "en": "Apa Itu Koefisien Pantul (Reflection Coefficient / Gamma)?", "id": "Rasio Fasor Tegangan Pantul Dan Datang." },
  { "en": "Apa Rumus Koefisien Pantul (Gamma)?", "id": "Gamma = (Z_L - Z_0) / (Z_L + Z_0)." },
  { "en": "Apa Itu VSWR (Voltage Standing Wave Ratio)?", "id": "Rasio Tegangan Maksimum Dan Minimum Gelombang Diam." },
  { "en": "Apa Rumus VSWR?", "id": "VSWR = (1 + |Gamma|) / (1 - |Gamma|)." },
  { "en": "Apa Nilai VSWR Ideal (Matching Sempurna)?", "id": "VSWR = 1 (Saat Gamma = 0)." },
  { "en": "Apa Itu Beta (Beta) Di Saluran Transmisi?", "id": "Konstanta Fasa (Phase Constant)." },
  { "en": "Apa Rumus Beta (Beta)?", "id": "Beta = Omega x Akar(LC)." },
  { "en": "Apa Itu Panjang Gelombang (Lambda)?", "id": "Lambda = (2 Pi) / Beta." },
  { "en": "Apa Itu Saluran Seperempat Gelombang (Quarter-Wave Transformer)?", "id": "Saluran Panjang Lambda/4 Untuk Matching Impedansi." },
  { "en": "Apa Impedansi Input Saluran Lambda/4 (Beban Z_L)?", "id": "Z_in = (Z_0 Kuadrat) / Z_L." },
  { "en": "Apa Itu Smith Chart?", "id": "Diagram Grafis Untuk Analisis Saluran Transmisi." },
  { "en": "Apa Yang Di-Plot Di Smith Chart?", "id": "Impedansi Kompleks Ternormalisasi." },
  { "en": "Apa Itu Filter Aktif (Active Filter)?", "id": "Filter Menggunakan Op-Amp (Membutuhkan Daya)." },
  { "en": "Apa Keuntungan Filter Aktif?", "id": "Bisa Memberi Penguatan (Gain), Q Tinggi." },
  { "en": "Apa Kerugian Filter Aktif?", "id": "Membutuhkan Catu Daya, Bandwidth Terbatas." },
  { "en": "Apakah Fasor Berlaku Untuk Filter Aktif?", "id": "Ya, Untuk Analisis AC Steady State." },
  { "en": "Apa Itu Op-Amp Ideal (Operational Amplifier)?", "id": "Gain Tak Hingga, Impedansi Input Tak Hingga." },
  { "en": "Apa Frekuensi Cutoff LPF Aktif Inverting Sederhana?", "id": "Omega_c = 1 / (R_f C_f)." },
  { "en": "Apa Frekuensi Cutoff HPF Aktif Inverting Sederhana?", "id": "Omega_c = 1 / (R_1 C_1)." },
  { "en": "Apa Itu Rangkaian Resonator (Resonator)?", "id": "Rangkaian Yang Beresonansi Kuat Di Satu Frekuensi." },
  { "en": "Apa Itu Kristal (Crystal) Resonator?", "id": "Komponen Piezoelektrik Dengan Q Sangat Tinggi." },
  { "en": "Bagaimana Model Rangkaian Kristal?", "id": "RLC Seri Paralel Dengan Kapasitor C_p." },
  { "en": "Apa Itu Frekuensi Resonansi Seri (fs) Kristal?", "id": "Resonansi Cabang RLC Seri Internal." },
  { "en": "Apa Itu Frekuensi Resonansi Paralel (fp) Kristal?", "id": "Resonansi Cabang Seri Dengan C_p." },
  { "en": "Apa Hubungan fs Dan fp Kristal?", "id": "fp Selalu Sedikit Lebih Tinggi Dari fs." },
  { "en": "Mengapa Q Faktor Kristal Sangat Tinggi?", "id": "Karena R Seri Sangat Kecil." },
  { "en": "Apa Itu Gelombang Tidak Sinusoidal?", "id": "Gelombang Periodik Bukan Sinus (Kotak, Segitiga)." },
  { "en": "Apa Itu Nilai RMS Gelombang Kotak (Amplitudo Vm)?", "id": "RMS = Vm (Nilai Puncak)." },
  { "en": "Apa Itu Nilai RMS Gelombang Segitiga (Amplitudo Vm)?", "id": "RMS = Vm / Akar(3)." },
  { "en": "Apa Itu Faktor Bentuk (Form Factor)?", "id": "Rasio Nilai RMS Dibagi Nilai Rata-Rata." },
  { "en": "Apa Itu Faktor Puncak (Crest Factor)?", "id": "Rasio Nilai Puncak Dibagi Nilai RMS." },
  { "en": "Bagaimana Menghitung Daya Rata-Rata Gelombang Tidak Sinusoidal?", "id": "Jumlahkan Daya Rata-Rata Setiap Harmonisa." },
  { "en": "Apa Rumus Daya Rata-Rata Total (Non-Sinusoidal)?", "id": "P_Total = P_DC + P_1 + P_2 + ..." },
  { "en": "Apa Itu Distorsi Harmonisa Total (Total Harmonic Distortion / THD)?", "id": "Ukuran Seberapa Besar Distorsi Gelombang." },
  { "en": "Apa Itu Harmonisa (Harmonics)?", "id": "Gelombang Sinusoidal Kelipatan Frekuensi Fundamental." },
  { "en": "Apa Itu Frekuensi Fundamental (f1)?", "id": "Frekuensi Terendah Dari Sinyal Periodik." },
  { "en": "Apa Itu Harmonisa Ketiga (f3)?", "id": "Frekuensi Tiga Kali Fundamental (3 x f1)." },
  { "en": "Gelombang Kotak Simetris Terdiri Dari Harmonisa Apa?", "id": "Hanya Harmonisa Ganjil (1, 3, 5, ...)." },
  { "en": "Gelombang Segitiga Simetris Terdiri Dari Harmonisa Apa?", "id": "Hanya Harmonisa Ganjil (1, 3, 5, ...)." },
  { "en": "Apa Itu Distorsi Harmonisa Total (Total Harmonic Distortion / THD)?", "id": "Ukuran Distorsi Sinyal Dari Sinus Murni." },
  { "en": "Apa Rumus THD (Total Harmonic Distortion)?", "id": "Akar(V2 Kuadrat + V3 Kuadrat + ...) / V1." },
  { "en": "Apa Rumus Daya Rata-Rata (P) Total Sinyal Non-Sinusoidal?", "id": "Jumlah Daya Rata-Rata Setiap Harmonisa." },
  { "en": "Apa Rumus P Total (Non-Sinusoidal)?", "id": "P_Total = P_DC + P_1 + P_2 + P_3 + ..." },
  { "en": "Apa Rumus Nilai RMS Total (Non-Sinusoidal)?", "id": "Akar(I_DC Kuadrat + I_1rms Kuadrat + I_2rms Kuadrat...)." },
  { "en": "Apakah Fasor Bisa Digunakan Untuk Analisis Harmonisa?", "id": "Ya, Per Harmonisa (Superposisi)." },
  { "en": "Apakah Impedansi ZL (Induktor) Berubah Tiap Harmonisa?", "id": "Ya, ZL = j (n Omega) L (n = Orde Harmonisa)." },
  { "en": "Apakah Impedansi ZC (Kapasitor) Berubah Tiap Harmonisa?", "id": "Ya, ZC = 1 / (j (n Omega) C)." },
  { "en": "Apakah Impedansi R (Resistor) Berubah Tiap Harmonisa?", "id": "Tidak, Impedansi R Selalu Tetap." },
  { "en": "Apa Itu Faktor Daya (PF) Total Sinyal Non-Sinusoidal?", "id": "P Total / (|V_rms Total| x |I_rms Total|)." },
  { "en": "Apa Itu Filter Butterworth?", "id": "Filter Dengan Respon Datar (Maximally Flat)." },
  { "en": "Apa Kerugian Filter Butterworth?", "id": "Roll-off (Kemiringan) Tidak Terlalu Tajam." },
  { "en": "Apa Itu Filter Chebyshev?", "id": "Filter Dengan Roll-off Tajam." },
  { "en": "Apa Kerugian Filter Chebyshev?", "id": "Ada Ripple (Riak) Di Passband." },
  { "en": "Apa Itu Filter Bessel?", "id": "Filter Dengan Respon Fasa Linear." },
  { "en": "Apa Kerugian Filter Bessel?", "id": "Roll-off Paling Landai (Tidak Tajam)." },
  { "en": "Kapan Filter Bessel Digunakan?", "id": "Saat Menjaga Bentuk Gelombang (Minim Distorsi)." },
  { "en": "Apa Itu Orde Filter (Filter Order / n)?", "id": "Menentukan Kemiringan (Roll-off) Filter." },
  { "en": "Apa Kemiringan (Roll-off) Filter Orde-n?", "id": "Kemiringan n x (-20 dB/Dekade)." },
  { "en": "Berapa Kemiringan Filter Orde Ketiga (n=3)?", "id": "-60 dB Per Dekade." },
  { "en": "Apa Itu Topologi Filter Sallen-Key?", "id": "Desain Filter Aktif Populer (Non-Inverting)." },
  { "en": "Apa Itu Topologi MFB (Multiple Feedback)?", "id": "Desain Filter Aktif Populer (Inverting)." },
  { "en": "Apa Syarat Transfer Daya Maksimum (AC)?", "id": "Impedansi Beban (ZL) = Konjugat Z Thevenin (Zth*)." },
  { "en": "Apa Rumus ZL = Zth Konjugat?", "id": "RL = Rth Dan XL = -Xth." },
  { "en": "Apa Yang Harus Dilakukan Jika Reaktansi Beban (XL) Tetap?", "id": "Atur RL = Akar(Rth Kuadrat + (Xth + XL) Kuadrat)." },
  { "en": "Apa Yang Harus Dilakukan Jika Magnitudo Beban (|ZL|) Tetap?", "id": "Atur ZL Agar Sudutnya = -Sudut Zth." },
  { "en": "Apa Rumus Daya Maksimum (Pmax) Ditransfer (Vth RMS)?", "id": "Pmax = |Vth_rms| Kuadrat / (4 x Rth)." },
  { "en": "Apa Rumus Daya Maksimum (Pmax) Ditransfer (Vth Puncak)?", "id": "Pmax = |Vth_puncak| Kuadrat / (8 x Rth)." },
  { "en": "Berapa Efisiensi Saat Transfer Daya Maksimum (Resistif)?", "id": "Efisiensi 50 Persen (50%)." },
  { "en": "Mengapa Efisiensi Hanya 50 Persen?", "id": "Daya Sama Besar Hilang Di Rth." },
  { "en": "Apa Itu Sinyal Periodik?", "id": "Sinyal Yang Berulang Dalam Interval Waktu Tetap." },
  { "en": "Apa Itu Perioda (T)?", "id": "Waktu Minimum Untuk Satu Siklus Sinyal." },
  { "en": "Apa Satuan Perioda (T)?", "id": "Detik (s)." },
  { "en": "Apa Hubungan Frekuensi (f) Dan Perioda (T)?", "id": "f = 1 / T." },
  { "en": "Apa Hubungan Frekuensi Sudut (Omega) Dan Perioda (T)?", "id": "Omega = (2 x Pi) / T." },
  { "en": "Apa Hubungan Frekuensi Sudut (Omega) Dan Frekuensi (f)?", "id": "Omega = 2 x Pi x f." },
  { "en": "Apa Itu Nilai Sesaat (Instantaneous Value)?", "id": "Nilai Sinyal Pada Waktu (t) Tertentu." },
  { "en": "Apa Itu Nilai Puncak (Peak Value / Amplitudo)?", "id": "Nilai Maksimum Sinyal Dari Titik Nol." },
  { "en": "Apa Itu Nilai Puncak-Ke-Puncak (Peak-to-Peak Value)?", "id": "Selisih Antara Nilai Maksimum Dan Minimum." },
  { "en": "Jika V(t) = 5 Sin(Omega t), Berapa Nilai Puncak?", "id": "Nilai Puncak Adalah 5 Volt." },
  { "en": "Jika V(t) = 5 Sin(Omega t), Berapa Nilai Puncak-Ke-Puncak?", "id": "Nilai Puncak-Ke-Puncak Adalah 10 Volt." },
  { "en": "Apa Itu Nilai Rata-Rata (Average Value)?", "id": "Nilai Rata-Rata Sinyal Selama Satu Perioda." },
  { "en": "Berapa Nilai Rata-Rata Gelombang Sinus Murni?", "id": "Nol (0)." },
  { "en": "Berapa Nilai Rata-Rata Setengah Gelombang Sinus (Half-Wave)?", "id": "V_avg = V_puncak / Pi." },
  { "en": "Berapa Nilai Rata-Rata Gelombang Penuh Sinus (Full-Wave)?", "id": "V_avg = (2 x V_puncak) / Pi." },
  { "en": "Apa Nama Lain Nilai RMS (Root Mean Square)?", "id": "Nilai Efektif (Effective Value)." },
  { "en": "Apa Definisi Nilai RMS?", "id": "Nilai DC Yang Memberi Daya Sama." },
  { "en": "Berapa Nilai RMS Sinusoida Murni (V_puncak)?", "id": "V_rms = V_puncak / Akar(2)." },
  { "en": "Berapa Nilai RMS Gelombang Kotak (V_puncak)?", "id": "V_rms = V_puncak." },
  { "en": "Berapa Nilai RMS Gelombang Segitiga (V_puncak)?", "id": "V_rms = V_puncak / Akar(3)." },
  { "en": "Apa Itu Faktor Bentuk (Form Factor / FF)?", "id": "Rasio Nilai RMS Dibagi Nilai Rata-Rata." },
  { "en": "Apa Itu Faktor Puncak (Crest Factor / CF)?", "id": "Rasio Nilai Puncak Dibagi Nilai RMS." },
  { "en": "Berapa Faktor Puncak (CF) Sinusoida Murni?", "id": "Akar(2) (Sekitar 1.414)." },
  { "en": "Berapa Faktor Puncak (CF) Gelombang Kotak?", "id": "Satu (1)." },
  { "en": "Berapa Faktor Bentuk (FF) Sinusoida Murni?", "id": "Sekitar 1.11." },
  { "en": "Apa Itu Resistansi Efektif (Effective Resistance)?", "id": "Resistansi Total Komponen Pada Frekuensi AC." },
  { "en": "Mengapa Resistansi AC Berbeda Dari DC?", "id": "Karena Efek Skin (Skin Effect)." },
  { "en": "Apa Itu Efek Skin (Skin Effect)?", "id": "Arus AC Cenderung Mengalir Di Permukaan." },
  { "en": "Kapan Efek Skin Menjadi Signifikan?", "id": "Pada Frekuensi Sangat Tinggi (HF)." },
  { "en": "Efek Skin Menyebabkan Resistansi AC?", "id": "Lebih Tinggi Dari Resistansi DC." },
  { "en": "Apa Itu Operator a (Alpha) Dalam Tiga Fasa?", "id": "Operator Rotasi 120 Derajat." },
  { "en": "Berapa Nilai Operator a?", "id": "a = 1 Sudut 120 Derajat." },
  { "en": "Berapa Nilai a Kuadrat?", "id": "a Kuadrat = 1 Sudut 240 Derajat." },
  { "en": "Berapa Nilai 1 + a + a Kuadrat?", "id": "Nilainya Sama Dengan Nol (0)." },
  { "en": "Apa Hubungan Vb Dan Va (Urutan Positif)?", "id": "Vb = a Kuadrat x Va." },
  { "en": "Apa Hubungan Vc Dan Va (Urutan Positif)?", "id": "Vc = a x Va." },
  { "en": "Apa Rumus Komponen Urutan Positif (Va1)?", "id": "Va1 = (1/3) x (Va + aVb + a Kuadrat Vc)." },
  { "en": "Apa Rumus Komponen Urutan Negatif (Va2)?", "id": "Va2 = (1/3) x (Va + a Kuadrat Vb + aVc)." },
  { "en": "Apa Rumus Komponen Urutan Nol (Va0)?", "id": "Va0 = (1/3) x (Va + Vb + Vc)." },
  { "en": "Kapan Komponen Urutan Nol Ada (Arus)?", "id": "Jika Ada Jalur Netral (Sistem 4 Kawat)." },
  { "en": "Kapan Komponen Urutan Nol (Arus) Pasti Nol?", "id": "Sistem Tiga Kawat (Delta Atau Y Tanpa Netral)." },
  { "en": "Apa Itu Impedansi Urutan Positif (Z1)?", "id": "Impedansi Rangkaian Terhadap Arus Urutan Positif." },
  { "en": "Apa Itu Impedansi Urutan Negatif (Z2)?", "id": "Impedansi Rangkaian Terhadap Arus Urutan Negatif." },
  { "en": "Apa Itu Impedansi Urutan Nol (Z0)?", "id": "Impedansi Rangkaian Terhadap Arus Urutan Nol." },
  { "en": "Apakah Z1, Z2, Z0 Selalu Sama?", "id": "Tidak, Tergantung Komponen (Mesin Berputar Beda)." },
  { "en": "Impedansi Urutan Apa Yang Relevan Untuk Beban Statis?", "id": "Z1 = Z2 (Impedansi Normal)." },
  { "en": "Apa Itu Gangguan (Fault) Simetris?", "id": "Gangguan Tiga Fasa Seimbang (Contoh: LLL)." },
  { "en": "Apa Itu Gangguan (Fault) Tidak Simetris?", "id": "Gangguan Tidak Seimbang (LG, LL, LLG)." },
  { "en": "Analisis Gangguan Simetris Menggunakan?", "id": "Analisis Per Fasa (Urutan Positif)." },
  { "en": "Analisis Gangguan Tidak Simetris Menggunakan?", "id": "Komponen Simetris (Z0, Z1, Z2)." },
  { "en": "Apa Itu Transformasi Bintang-Delta (Y-Delta)?", "id": "Mengubah Jaringan Tiga Terminal Y Ke Delta." },
  { "en": "Apa Itu Transformasi Delta-Bintang (Delta-Y)?", "id": "Mengubah Jaringan Tiga Terminal Delta Ke Y." },
  { "en": "Kapan Transformasi Y-Delta Digunakan?", "id": "Menyederhanakan Jaringan Jembatan (Bridge)." },
  { "en": "Rumus Transformasi Delta-Y (Impedansi Seimbang)? (Revisit)", "id": "ZY = ZDelta / 3." },
  { "en": "Rumus Transformasi Y-Delta (Impedansi Seimbang)? (Revisit)", "id": "ZDelta = 3 x ZY." },
  { "en": "Rumus Z1 (Delta Ke Y, Umum)?", "id": "Z1 = (Zb x Zc) / (Za + Zb + Zc)." },
  { "en": "Rumus Za (Y Ke Delta, Umum)?", "id": "Za = (Z1Z2 + Z2Z3 + Z3Z1) / Z1." },
  { "en": "Apakah Konversi Y-Delta Mengubah Tegangan/Arus Eksternal?", "id": "Tidak, Perilaku Eksternal Tetap Sama." },
  { "en": "Apa Nama Lain Transformasi Y-Delta?", "id": "Transformasi T-Pi (Tee-Pi)." },
  { "en": "Apa Itu Jaringan T (Tee)?", "id": "Ekuivalen Dengan Jaringan Y (Star)." },
  { "en": "Apa Itu Jaringan Pi (Pi)?", "id": "Ekuivalen Dengan Jaringan Delta." },
  { "en": "Apa Itu Dualitas (Duality) Rangkaian?", "id": "Hubungan Antara Pasangan Konsep Rangkaian." },
  { "en": "Apa Dual Dari Tegangan (V)?", "id": "Arus (I)." },
  { "en": "Apa Dual Dari Arus (I)?", "id": "Tegangan (V)." },
  { "en": "Apa Dual Dari Impedansi (Z)?", "id": "Admitansi (Y)." },
  { "en": "Apa Dual Dari Admitansi (Y)?", "id": "Impedansi (Z)." },
  { "en": "Apa Dual Dari Resistansi (R)?", "id": "Konduktansi (G)." },
  { "en": "Apa Dual Dari Konduktansi (G)?", "id": "Resistansi (R)." },
  { "en": "Apa Dual Dari Reaktansi (X)?", "id": "Suseptansi (B)." },
  { "en": "Apa Dual Dari Suseptansi (B)?", "id": "Reaktansi (X)." },
  { "en": "Apa Dual Dari Induktansi (L)?", "id": "Kapasitansi (C)." },
  { "en": "Apa Dual Dari Kapasitansi (C)?", "id": "Induktansi (L)." },
  { "en": "Apa Dual Dari Rangkaian Seri?", "id": "Rangkaian Paralel." },
  { "en": "Apa Dual Dari Rangkaian Paralel?", "id": "Rangkaian Seri." },
  { "en": "Apa Dual Dari Hubung Singkat (Short Circuit)?", "id": "Rangkaian Terbuka (Open Circuit)." },
  { "en": "Apa Dual Dari Rangkaian Terbuka (Open Circuit)?", "id": "Hubung Singkat (Short Circuit)." },
  { "en": "Apa Dual Dari KVL (Kirchhoff's Voltage Law)?", "id": "KCL (Kirchhoff's Current Law)." },
  { "en": "Apa Dual Dari KCL (Kirchhoff's Current Law)?", "id": "KVL (Kirchhoff's Voltage Law)." },
  { "en": "Apa Dual Dari Analisis Mesh (Loop)?", "id": "Analisis Node (Simpul)." },
  { "en": "Apa Dual Dari Analisis Node (Simpul)?", "id": "Analisis Mesh (Loop)." },
  { "en": "Apa Dual Dari Teorema Thevenin?", "id": "Teorema Norton." },
  { "en": "Apa Dual Dari Teorema Norton?", "id": "Teorema Thevenin." },
  { "en": "Bagaimana Mencari Rangkaian Dual?", "id": "Ganti Setiap Elemen Dengan Dualnya." },
  { "en": "Apa Itu Respon Stabil (Stable Response)?", "id": "Respon Transien Menuju Nol Seiring Waktu." },
  { "en": "Apa Itu Respon Tidak Stabil (Unstable Response)?", "id": "Respon Transien Tumbuh Tanpa Batas." },
  { "en": "Kapan Rangkaian Pasif Stabil?", "id": "Selalu Stabil (Jika R Positif)." },
  { "en": "Kapan Rangkaian Aktif Bisa Tidak Stabil?", "id": "Jika Ada Penguatan (Gain) Dan Umpan Balik Positif." },
  { "en": "Apa Itu Pole (Kutub) Di Sisi Kiri Bidang-s?", "id": "Menandakan Rangkaian Stabil." },
  { "en": "Apa Itu Pole (Kutub) Di Sisi Kanan Bidang-s?", "id": "Menandakan Rangkaian Tidak Stabil." },
  { "en": "Apa Itu Pole (Kutub) Di Sumbu j Omega?", "id": "Stabil Marginal (Oszilasi Terus Menerus)." },
  { "en": "Apakah Fasor Menganalisis Kestabilan?", "id": "Tidak, Fasor Hanya Menganalisis Steady State." },
  { "en": "Apa Itu Rangkaian Pasif?", "id": "Rangkaian Tanpa Sumber Energi (Hanya R, L, C)." },
  { "en": "Apa Itu Rangkaian Aktif?", "id": "Rangkaian Dengan Sumber Energi (Op-Amp, Transistor)." },
  { "en": "Apa Itu Superposisi Dalam Konteks Fasor?", "id": "Total Respon = Jumlah Respon Tiap Sumber." },
  { "en": "Apa Syarat Superposisi Fasor?", "id": "Semua Sumber Harus Memiliki Frekuensi Sama." },
  { "en": "Bagaimana Jika Frekuensi Sumber Berbeda (f1 Dan f2)?", "id": "Analisis Terpisah, Jumlahkan Hasil Di Domain Waktu." },
  { "en": "Apa Respon Rangkaian RC Terhadap Sinyal DC?", "id": "Kapasitor Mengisi (Transien), Lalu Open Circuit." },
  { "en": "Apa Respon Rangkaian RL Terhadap Sinyal DC?", "id": "Induktor Menghambat (Transien), Lalu Short Circuit." },
  { "en": "Apa Itu Konstanta Waktu (Time Constant / Tau)?", "id": "Waktu Respon Transien Mencapai 63.2 Persen." },
  { "en": "Apa Konstanta Waktu (Tau) Rangkaian RC?", "id": "Tau = R x C." },
  { "en": "Apa Konstanta Waktu (Tau) Rangkaian RL?", "id": "Tau = L / R." },
  { "en": "Setelah Berapa Lama Transien Dianggap Selesai?", "id": "Sekitar Lima Kali Konstanta Waktu (5 x Tau)." },
  { "en": "Apa Itu Sinyal Termodulasi (Modulated Signal)?", "id": "Sinyal Pembawa (Carrier) Diubah Oleh Sinyal Informasi." },
  { "en": "Apa Itu Modulasi Amplitudo (Amplitude Modulation / AM)?", "id": "Amplitudo Carrier Berubah Sesuai Sinyal Informasi." },
  { "en": "Apakah Fasor Bisa Untuk Sinyal AM?", "id": "Tidak, Frekuensi Tidak Tunggal (Ada Sidebands)." },
  { "en": "Apa Itu Modulasi Frekuensi (Frequency Modulation / FM)?", "id": "Frekuensi Carrier Berubah Sesuai Sinyal Informasi." },
  { "en": "Apakah Fasor Bisa Untuk Sinyal FM?", "id": "Tidak, Frekuensi Tidak Konstan." },
  { "en": "Apa Itu Konverter AC Ke DC?", "id": "Penyearah (Rectifier)." },
  { "en": "Apa Itu Konverter DC Ke AC?", "id": "Inverter." },
  { "en": "Apa Itu Konverter DC Ke DC?", "id": "Chopper (Buck, Boost)." },
  { "en": "Apa Itu Konverter AC Ke AC?", "id": "Cycloconverter Atau Kontrol Fasa AC." },
  { "en": "Apakah Fasor Digunakan Di Elektronika Daya?", "id": "Jarang, Karena Banyak Sinyal Non-Sinusoidal." },
  { "en": "Apa Analisis Utama Di Elektronika Daya?", "id": "Analisis Domain Waktu Dan Deret Fourier." },
  { "en": "Apa Itu Arus RMS Harmonisa?", "id": "Nilai RMS Dari Komponen Harmonisa Tertentu." },
  { "en": "Apa Itu Daya Harmonisa?", "id": "Daya Rata-Rata Yang Disumbang Harmonisa." },
  { "en": "Hanya Harmonisa Keberapa Yang Menyumbang Daya Rata-Rata?", "id": "Hanya Jika Tegangan Dan Arus Punya Harmonisa Sama." },
  { "en": "Apa Itu Daya Distorsi (Distortion Power / D)?", "id": "Daya Akibat Interaksi Harmonisa Berbeda." },
  { "en": "Apa Hubungan S, P, Q, Dan D (Non-Sinusoidal)?", "id": "|S| Kuadrat = P Kuadrat + Q Kuadrat + D Kuadrat." },
  { "en": "Apa Itu Faktor Daya Sejati (True Power Factor)?", "id": "PF = P / |S| (Mempertimbangkan Harmonisa)." },
  { "en": "Apa Itu Faktor Daya Perpindahan (Displacement Power Factor)?", "id": "PF Perpindahan = Cos(Theta_1) (Hanya Fundamental)." },
  { "en": "Kapan PF Sejati = PF Perpindahan?", "id": "Hanya Jika Sinyal Sinusoidal Murni." },
  { "en": "Apa Itu Arus Searah (Direct Current / DC)?", "id": "Arus Mengalir Satu Arah (Frekuensi 0 Hz)." },
  { "en": "Apa Itu Arus Bolak-Balik (Alternating Current / AC)?", "id": "Arus Berubah Arah Secara Periodik." },
  { "en": "Siapa Pendukung Sistem DC (Perang Arus)?", "id": "Thomas Edison." },
  { "en": "Siapa Pendukung Sistem AC (Perang Arus)?", "id": "Nikola Tesla Dan George Westinghouse." },
  { "en": "Mengapa Sistem AC Menang?", "id": "Mudah Ditransformasi (Naik/Turun Tegangan)." },
  { "en": "Apa Itu Transmisi HVDC (High Voltage Direct Current)?", "id": "Transmisi Daya Jarak Jauh Menggunakan DC." },
  { "en": "Keuntungan Transmisi HVDC?", "id": "Kerugian Lebih Rendah, Tidak Ada Reaktansi." },
  { "en": "Apa Itu Sistem Per Unit (Per Unit System)?", "id": "Normalisasi Besaran Listrik Dengan Nilai Dasar." },
  { "en": "Apa Tujuan Sistem Per Unit?", "id": "Menyederhanakan Analisis Sistem Tenaga (Trafo)." },
  { "en": "Apa Besaran Dasar (Base Values) Yang Dipilih?", "id": "Daya Dasar (S_base) Dan Tegangan Dasar (V_base)." },
  { "en": "Bagaimana Arus Dasar (I_base) Dihitung?", "id": "I_base = S_base / V_base." },
  { "en": "Bagaimana Impedansi Dasar (Z_base) Dihitung?", "id": "Z_base = (V_base Kuadrat) / S_base." },
  { "en": "Apa Rumus Nilai Per Unit (Z_pu)?", "id": "Z_pu = Z_aktual / Z_base." },
  { "en": "Apa Keuntungan Impedansi Trafo Dalam Per Unit?", "id": "Impedansi Per Unit Sama Dilihat Dari Primer/Sekunder." },
  { "en": "Apa Itu Diagram Satu Garis (One-Line Diagram)?", "id": "Representasi Sederhana Sistem Tenaga Tiga Fasa." },
  { "en": "Apakah Diagram Satu Garis Menggunakan Fasor?", "id": "Secara Implisit, Untuk Perhitungan Arus/Tegangan ACSS." },
  { "en": "Apa Itu Bus (Busbar) Dalam Sistem Tenaga?", "id": "Titik Simpul (Node) Dimana Komponen Terhubung." },
  { "en": "Apa Itu Studi Aliran Daya (Power Flow Study)?", "id": "Menghitung Tegangan Fasor Dan Aliran Daya." },
  { "en": "Apa Itu Bus Slack (Swing Bus)?", "id": "Bus Referensi (Tegangan 1 pu, Sudut 0)." },
  { "en": "Apa Itu Bus Beban (Load Bus / PQ Bus)?", "id": "Bus Dimana P Dan Q Diketahui." },
  { "en": "Apa Itu Bus Generator (Voltage-Controlled / PV Bus)?", "id": "Bus Dimana P Dan |V| Diketahui." },
  { "en": "Apa Itu Matriks Admitansi Bus (Y-Bus)?", "id": "Representasi Jaringan Untuk Studi Aliran Daya." },
  { "en": "Apa Metode Solusi Aliran Daya Umum?", "id": "Metode Gauss-Seidel Dan Newton-Raphson." },
  { "en": "Apa Itu Kestabilan Transien (Transient Stability)?", "id": "Kemampuan Sistem Kembali Sinkron Setelah Gangguan." },
  { "en": "Apa Itu Persamaan Ayunan (Swing Equation)?", "id": "Model Dinamis Generator Sinkron." },
  { "en": "Apakah Fasor Menganalisis Kestabilan Transien?", "id": "Tidak, Ini Analisis Domain Waktu (Dinamis)." },
  { "en": "Apa Itu Motor Sinkron (Synchronous Motor)?", "id": "Motor AC Yang Berputar Pada Kecepatan Sinkron." },
  { "en": "Apa Itu Motor Induksi (Induction Motor)?", "id": "Motor AC Yang Berputar Di Bawah Kecepatan Sinkron." },
  { "en": "Apa Itu Slip (Slip) Motor Induksi?", "id": "Perbedaan Persentase Kecepatan Rotor Dan Sinkron." },
  { "en": "Apa Rangkaian Ekuivalen Per Fasa Motor Induksi?", "id": "Mirip Trafo Dengan Resistansi Rotor Variabel (R2/s)." },
  { "en": "Apakah Analisis Motor AC Menggunakan Fasor?", "id": "Ya, Untuk Analisis Kondisi Steady State." },
  { "en": "Bagaimana Motor Sinkron Mengoreksi Faktor Daya?", "id": "Beroperasi Pada Eksitasi Berlebih (Over-Excited)." },
  { "en": "Apa Sebutan Motor Sinkron Untuk Koreksi PF?", "id": "Kondensor Sinkron (Synchronous Condenser)." },
  { "en": "Apa Itu Kurva V (V-Curve) Motor Sinkron?", "id": "Plot Arus Armatur (Ia) vs Arus Medan (If)." },
  { "en": "Apa Itu Sumber Tegangan Ideal?", "id": "Menyuplai Tegangan Konstan, Berapapun Arusnya." },
  { "en": "Apa Itu Sumber Arus Ideal?", "id": "Menyuplai Arus Konstan, Berapapun Tegangnya." },
  { "en": "Apa Itu Sumber Tegangan Praktis?", "id": "Sumber Ideal Seri Dengan Impedansi Internal (Zs)." },
  { "en": "Apa Itu Sumber Arus Praktis?", "id": "Sumber Ideal Paralel Dengan Impedansi Internal (Zs)." },
  { "en": "Bagaimana Transformasi Sumber Tegangan Ke Arus?", "id": "Is = Vs / Zs, Ys = 1 / Zs (Paralel)." },
  { "en": "Bagaimana Transformasi Sumber Arus Ke Tegangan?", "id": "Vs = Is x Zs, Zs = 1 / Ys (Seri)." },
  { "en": "Apa Itu Terminal (Terminal) Rangkaian?", "id": "Titik Koneksi Antar Komponen." },
  { "en": "Apa Itu Cabang (Branch) Rangkaian?", "id": "Satu Elemen (Misal Resistor) Dan Terminalnya." },
  { "en": "Apa Itu Simpul (Node) Rangkaian?", "id": "Titik Pertemuan Tiga Cabang Atau Lebih." },
  { "en": "Apa Itu Loop (Loop) Rangkaian?", "id": "Jalur Tertutup Dalam Rangkaian." },
  { "en": "Apa Itu Mesh (Mesh) Rangkaian?", "id": "Loop Yang Tidak Mengandung Loop Lain." },
  { "en": "Apa Bunyi KCL (Kirchhoff's Current Law)?", "id": "Jumlah Fasor Arus Masuk Node = Nol." },
  { "en": "Apa Bunyi KVL (Kirchhoff's Voltage Law)?", "id": "Jumlah Fasor Tegangan Dalam Loop = Nol." },
  { "en": "Analisis Node Menggunakan Hukum Apa?", "id": "Menggunakan Hukum KCL (Kirchhoff's Current Law)." },
  { "en": "Analisis Mesh Menggunakan Hukum Apa?", "id": "Menggunakan Hukum KVL (Kirchhoff's Voltage Law)." },
  { "en": "Apa Variabel Yang Dicari Di Analisis Node?", "id": "Fasor Tegangan Simpul (Node Voltage)." },
  { "en": "Apa Variabel Yang Dicari Di Analisis Mesh?", "id": "Fasor Arus Mesh (Mesh Current)." },
  { "en": "Kapan Analisis Node Lebih Mudah?", "id": "Jumlah Node Lebih Sedikit Dari Mesh." },
  { "en": "Kapan Analisis Mesh Lebih Mudah?", "id": "Jumlah Mesh Lebih Sedikit Dari Node." },
  { "en": "Apa Itu Supernode (Supernode)?", "id": "Gabungan Dua Node Yang Dihubungkan Sumber Tegangan." },
  { "en": "Apa Itu Supermesh (Supermesh)?", "id": "Loop Yang Dibentuk Mengitari Sumber Arus." },
  { "en": "Bagaimana Superposisi Menangani Sumber DC Dan AC?", "id": "Analisis Terpisah (DC Dihitung, AC Dihitung)." },
  { "en": "Hasil Akhir Superposisi DC Dan AC?", "id": "Dijumlahkan Dalam Domain Waktu (t)." },
  { "en": "Apa Impedansi Kapasitor (ZC) Untuk Analisis DC?", "id": "Tak Hingga (Open Circuit)." },
  { "en": "Apa Impedansi Induktor (ZL) Untuk Analisis DC?", "id": "Nol (Short Circuit)." },
  { "en": "Apa Itu Rangkaian Ekuivalen Thevenin?", "id": "Sumber Tegangan (Vth) Seri Impedansi (Zth)." },
  { "en": "Apa Itu Rangkaian Ekuivalen Norton?", "id": "Sumber Arus (In) Paralel Impedansi (Zn)." },
  { "en": "Bagaimana Mencari Vth (Tegangan Thevenin)?", "id": "Tegangan Terminal Saat Rangkaian Terbuka (Voc)." },
  { "en": "Bagaimana Mencari In (Arus Norton)?", "id": "Arus Terminal Saat Hubung Singkat (Isc)." },
  { "en": "Bagaimana Mencari Zth (Impedansi Thevenin)?", "id": "Impedansi Dilihat Dari Terminal (Sumber Mati)." },
  { "en": "Apa Hubungan Zth Dan Zn?", "id": "Impedansi Keduanya Sama (Zth = Zn)." },
  { "en": "Apa Hubungan Vth, In, Dan Zth?", "id": "Vth = In x Zth." },
  { "en": "Apa Itu Sumber Dependen (Dependent Source)?", "id": "Sumber Yang Nilainya Dikontrol Rangkaian Lain." },
  { "en": "Apa Itu VCVS (Voltage-Controlled Voltage Source)?", "id": "Sumber Tegangan Dikontrol Tegangan." },
  { "en": "Apa Itu VCCS (Voltage-Controlled Current Source)?", "id": "Sumber Arus Dikontrol Tegangan." },
  { "en": "Apa Itu CCVS (Current-Controlled Voltage Source)?", "id": "Sumber Tegangan Dikontrol Arus." },
  { "en": "Apa Itu CCCS (Current-Controlled Current Source)?", "id": "Sumber Arus Dikontrol Arus." },
  { "en": "Apakah Superposisi Berlaku Untuk Sumber Dependen?", "id": "Ya, Tapi Sumber Dependen Tidak Dimatikan." },
  { "en": "Bagaimana Mencari Zth Jika Ada Sumber Dependen?", "id": "Pasang Sumber Uji (V_test / I_test)." },
  { "en": "Apa Rumus Zth Dengan Sumber Uji?", "id": "Zth = V_test / I_test (Sumber Independen Mati)." },
  { "en": "Apa Itu Model Op-Amp Ideal Dalam Fasor?", "id": "Impedansi Input Tak Hingga, Output Nol." },
  { "en": "Apa Aturan Emas Op-Amp Ideal (Umpan Balik Negatif)?", "id": "Tegangan Input V+ = V-." },
  { "en": "Apa Aturan Emas Lain Op-Amp Ideal?", "id": "Arus Input (I+ Dan I-) = 0." },
  { "en": "Apa Itu Rangkaian Inverting Amplifier?", "id": "Output Berbeda Fasa 180 Derajat Dari Input." },
  { "en": "Apa Gain Fasor Inverting Amplifier?", "id": "Av = Vout / Vin = - (Zf / Zi)." },
  { "en": "Apa Itu Rangkaian Non-Inverting Amplifier?", "id": "Output Sefasa Dengan Input." },
  { "en": "Apa Gain Fasor Non-Inverting Amplifier?", "id": "Av = Vout / Vin = 1 + (Zf / Zi)." },
  { "en": "Apa Itu Rangkaian Penjumlah (Summing Amplifier)?", "id": "Output Adalah Jumlah Tertimbang Input." },
  { "en": "Apa Itu Rangkaian Diferensiator (Differentiator) Op-Amp?", "id": "Output Adalah Turunan Input (Input C, Umpan Balik R)." },
  { "en": "Apa Fungsi Transfer Diferensiator Ideal?", "id": "H(Omega) = - j Omega RC." },
  { "en": "Apa Itu Rangkaian Integrator (Integrator) Op-Amp?", "id": "Output Adalah Integral Input (Input R, Umpan Balik C)." },
  { "en": "Apa Fungsi Transfer Integrator Ideal?", "id": "H(Omega) = - 1 / (j Omega RC)." },
  { "en": "Apa Masalah Integrator/Diferensiator Ideal?", "id": "Tidak Stabil Pada Frekuensi Tertentu." },
  { "en": "Bagaimana Membuat Diferensiator Praktis?", "id": "Tambah Resistor Seri Input (Rin) Dan Kapasitor Paralel Umpan Balik (Cf)." },
  { "en": "Bagaimana Membuat Integrator Praktis?", "id": "Tambah Resistor Paralel Umpan Balik (Rf)." },
  { "en": "Apa Itu LPF (Low Pass Filter) Aktif Orde 1?", "id": "Integrator Praktis (Inverting Amplifier Dengan RC)." },
  { "en": "Apa Itu HPF (High Pass Filter) Aktif Orde 1?", "id": "Diferensiator Praktis (Inverting Amplifier Dengan CR)." },
  { "en": "Apa Itu BPF (Band Pass Filter) Aktif?", "id": "Menggabungkan LPF Dan HPF." },
  { "en": "Apa Itu Rangkaian Resonansi?", "id": "Rangkaian RLC Yang Sensitif Terhadap Frekuensi." },
  { "en": "Apa Itu Faktor Kualitas (Q) Rangkaian?", "id": "Rasio Energi Tersimpan Dibagi Energi Hilang Per Siklus." },
  { "en": "Apa Rumus Q Faktor RLC Seri?", "id": "Q = (Omega_0 x L) / R." },
  { "en": "Apa Rumus Q Faktor RLC Seri (Lain)?", "id": "Q = 1 / (Omega_0 x R x C)." },
  { "en": "Apa Rumus Q Faktor RLC Paralel (Ideal)?", "id": "Q = R / (Omega_0 x L)." },
  { "en": "Apa Rumus Q Faktor RLC Paralel (Ideal, Lain)?", "id": "Q = Omega_0 x R x C." },
  { "en": "Apa Arti Q Tinggi (High Q)?", "id": "Resonansi Tajam, Bandwidth Sempit." },
  { "en": "Apa Arti Q Rendah (Low Q)?", "id": "Resonansi Landai, Bandwidth Lebar." },
  { "en": "Apa Itu Bandwidth (BW / Lebar Pita)?", "id": "Rentang Frekuensi Antara Titik Daya Setengah." },
  { "en": "Apa Itu Titik Daya Setengah (Half-Power Points)?", "id": "Frekuensi Saat Gain Turun -3dB." },
  { "en": "Apa Hubungan BW, Q, Dan Frekuensi Resonansi (Omega_0)?", "id": "BW = Omega_0 / Q." },
  { "en": "Apa Rumus Bandwidth (BW) RLC Seri?", "id": "BW = R / L." },
  { "en": "Apa Rumus Bandwidth (BW) RLC Paralel (Ideal)?", "id": "BW = 1 / (R x C)." },
  { "en": "Apa Itu Frekuensi Cutoff Bawah (Omega_1)?", "id": "Titik Daya Setengah Di Bawah Resonansi." },
  { "en": "Apa Itu Frekuensi Cutoff Atas (Omega_2)?", "id": "Titik Daya Setengah Di Atas Resonansi." },
  { "en": "Apa Rumus Bandwidth (BW) Dari Frekuensi Cutoff?", "id": "BW = Omega_2 - Omega_1." },
  { "en": "Apa Hubungan Omega_0, Omega_1, Dan Omega_2 (Q Tinggi)?", "id": "Omega_0 Sekitar Rata-Rata Omega_1 Dan Omega_2." },
  { "en": "Apa Hubungan Geometris Omega_0, Omega_1, Dan Omega_2?", "id": "Omega_0 = Akar(Omega_1 x Omega_2)." },
  { "en": "Bagaimana Q Faktor Mempengaruhi Tegangan Kapasitor (Seri)?", "id": "Tegangan Vc Bisa Q Kali Vs Saat Resonansi." },
  { "en": "Bagaimana Q Faktor Mempengaruhi Tegangan Induktor (Seri)?", "id": "Tegangan Vl Bisa Q Kali Vs Saat Resonansi." },
  { "en": "Apa Itu Pembesaran Tegangan (Voltage Magnification)?", "id": "Tegangan L Atau C Melebihi Sumber Saat Resonansi." },
  { "en": "Bagaimana Q Faktor Mempengaruhi Arus Induktor (Paralel)?", "id": "Arus Il Bisa Q Kali Is Saat Resonansi." },
  { "en": "Bagaimana Q Faktor Mempengaruhi Arus Kapasitor (Paralel)?", "id": "Arus Ic Bisa Q Kali Is Saat Resonansi." },
  { "en": "Apa Itu Pembesaran Arus (Current Magnification)?", "id": "Arus L Atau C Melebihi Sumber Saat Resonansi." },
  { "en": "Apa Itu Rangkaian Tangki (Tank Circuit)?", "id": "Rangkaian LC Paralel (Menyimpan Energi)." },
  { "en": "Apa Impedansi Rangkaian Tangki Ideal Saat Resonansi?", "id": "Tak Hingga (Open Circuit)." },
  { "en": "Apa Impedansi Rangkaian RLC Seri Saat Resonansi?", "id": "Minimum (Z = R)." },
  { "en": "Apa Admitansi Rangkaian RLC Paralel Saat Resonansi?", "id": "Minimum (Y = G)." },
  { "en": "Impedansi RLC Paralel Saat Resonansi?", "id": "Maksimum (Z = R)." },
  { "en": "Arus RLC Seri Saat Resonansi?", "id": "Maksimum (I = V / R)." },
  { "en": "Arus RLC Paralel Saat Resonansi?", "id": "Minimum (I = V / R)." },
  { "en": "Apa Itu Beban Resistif (Resistive Load)?", "id": "Faktor Daya (PF) = 1." },
  { "en": "Apa Itu Beban Induktif (Inductive Load)?", "id": "Faktor Daya (PF) Lagging (Tertinggal)." },
  { "en": "Apa Itu Beban Kapasitif (Capacitive Load)?", "id": "Faktor Daya (PF) Leading (Mendahului)." },
  { "en": "Apa Notasi Fasor v(t) = Vm Cos(Omega t + Theta)?", "id": "V = Vm Sudut Theta." },
  { "en": "Apa Notasi Fasor v(t) = Vm Sin(Omega t + Theta)?", "id": "V = Vm Sudut (Theta - 90 Derajat)." },
  { "en": "Apa Itu Simetri Setengah Gelombang (Half-Wave Symmetry)?", "id": "Bentuk Gelombang Paruh Kedua = Negatif Paruh Pertama." },
  { "en": "Harmonisa Apa Yang Hilang (Simetri Setengah Gelombang)?", "id": "Semua Harmonisa Genap (2, 4, 6, ...) Hilang." },
  { "en": "Apa Itu Simetri Gelombang Ganjil (Odd Symmetry)?", "id": "f(-t) = -f(t)." },
  { "en": "Harmonisa Apa Yang Ada (Simetri Ganjil)?", "id": "Hanya Komponen Sinus (Koefisien bn Saja)." },
  { "en": "Apa Itu Simetri Gelombang Genap (Even Symmetry)?", "id": "f(-t) = f(t)." },
  { "en": "Harmonisa Apa Yang Ada (Simetri Genap)?", "id": "Hanya Komponen Kosinus (Koefisien an Saja)." },
  { "en": "Apa Itu Koefisien Fourier (a0)?", "id": "Nilai Rata-Rata Atau Komponen DC Sinyal." },
  { "en": "Apa Itu Koefisien Fourier (an)?", "id": "Amplitudo Komponen Kosinus Harmonisa Ke-n." },
  { "en": "Apa Itu Koefisien Fourier (bn)?", "id": "Amplitudo Komponen Sinus Harmonisa Ke-n." },
  { "en": "Apa Itu Fenomena Gibbs (Gibbs Phenomenon)?", "id": "Overshoot Dekat Diskontinuitas Pada Deret Fourier." },
  { "en": "Apa Nilai Overshoot Fenomena Gibbs?", "id": "Sekitar 9 Persen Dari Amplitudo Lompatan." },
  { "en": "Apa Itu Transformasi Fourier Cepat (Fast Fourier Transform / FFT)?", "id": "Algoritma Efisien Menghitung Deret Fourier Diskrit." },
  { "en": "Apa Kegunaan FFT (Fast Fourier Transform)?", "id": "Analisis Spektrum Sinyal (Melihat Harmonisa)." },
  { "en": "Apa Itu Spektrum Amplitudo (Amplitude Spectrum)?", "id": "Plot Amplitudo Harmonisa Terhadap Frekuensi." },
  { "en": "Apa Itu Spektrum Fasa (Phase Spectrum)?", "id": "Plot Fasa Harmonisa Terhadap Frekuensi." },
  { "en": "Apa Itu Rangkaian Resonansi Seri?", "id": "R, L, C Terhubung Seri." },
  { "en": "Apa Itu Rangkaian Resonansi Paralel?", "id": "R, L, C Terhubung Paralel." },
  { "en": "Impedansi Resonansi Seri (Z)?", "id": "Minimum (Z = R)." },
  { "en": "Arus Resonansi Seri (I)?", "id": "Maksimum (I = V / R)." },
  { "en": "Impedansi Resonansi Paralel (Z)?", "id": "Maksimum (Z = R)." },
  { "en": "Arus Resonansi Paralel (I)?", "id": "Minimum (I = V / R)." },
  { "en": "Faktor Kualitas (Q) Rangkaian Resonansi Menunjukkan Apa?", "id": "Ketajaman Puncak Resonansi." },
  { "en": "Apa Itu Selektivitas (Selectivity)?", "id": "Kemampuan Filter Memilih Frekuensi Tertentu." },
  { "en": "Rangkaian Q Tinggi Memiliki Selektivitas?", "id": "Tinggi (Sangat Selektif)." },
  { "en": "Rangkaian Q Rendah Memiliki Selektivitas?", "id": "Rendah (Kurang Selektif)." },
  { "en": "Bagaimana Energi Disimpan Di Induktor?", "id": "Dalam Bentuk Medan Magnet." },
  { "en": "Bagaimana Energi Disimpan Di Kapasitor?", "id": "Dalam Bentuk Medan Listrik." },
  { "en": "Komponen Apa Yang Menghilangkan (Disipasi) Energi?", "id": "Hanya Resistor (Menjadi Panas)." },
  { "en": "Apa Itu Daya Rata-Rata (P) Resistor?", "id": "P = V_rms x I_rms = (I_rms Kuadrat) x R." },
  { "en": "Apa Daya Rata-Rata (P) Induktor Ideal?", "id": "Nol Watt." },
  { "en": "Apa Daya Rata-Rata (P) Kapasitor Ideal?", "id": "Nol Watt." },
  { "en": "Apa Daya Reaktif (Q) Resistor Ideal?", "id": "Nol VAR." },
  { "en": "Apa Daya Reaktif (Q) Induktor Ideal?", "id": "Positif (Menyerap VAR)." },
  { "en": "Apa Daya Reaktif (Q) Kapasitor Ideal?", "id": "Negatif (Menyuplai VAR)." },
  { "en": "Apa Itu Daya Kompleks (S)?", "id": "S = P + jQ." },
  { "en": "Apa Itu Daya Semu (|S|)?", "id": "|S| = Akar(P Kuadrat + Q Kuadrat)." },
  { "en": "Faktor Daya (PF) Adalah Rasio Apa?", "id": "Rasio P / |S| = Cos(Theta)." },
  { "en": "Apa Itu Sudut Faktor Daya (Theta)?", "id": "Sudut Impedansi (Theta_Z = Theta_V - Theta_I)." },
  { "en": "Apa Satuan P (Daya Rata-Rata)?", "id": "Watt (W)." },
  { "en": "Apa Satuan Q (Daya Reaktif)?", "id": "Volt-Ampere Reactive (VAR)." },
  { "en": "Apa Satuan S (Daya Kompleks / Semu)?", "id": "Volt-Ampere (VA)." },
  { "en": "Bagaimana Cara Mengoreksi Faktor Daya Lagging?", "id": "Tambah Kapasitor Paralel." },
  { "en": "Apa Tujuan Koreksi Faktor Daya?", "id": "Mengurangi Arus Total, Mengurangi Kerugian Transmisi." },
  { "en": "Apa Rumus S (Kompleks) Dari Fasor RMS?", "id": "S = V_rms x I_rms Konjugat." },
  { "en": "Apa Rumus S (Kompleks) Dari Fasor Amplitudo?", "id": "S = (1/2) x V_puncak x I_puncak Konjugat." },
  { "en": "Apa Hubungan V_rms Dan V_puncak (Sinusoidal)?", "id": "V_rms = V_puncak / Akar(2)." },
  { "en": "Tegangan PLN 220 Volt Itu Puncak Atau RMS?", "id": "Nilai RMS (Root Mean Square)." },
  { "en": "Berapa Tegangan Puncak (Vm) Jika RMS 220V?", "id": "Vm = 220 x Akar(2) (Sekitar 311V)." },
  { "en": "Apa Itu Resistansi Internal Sumber Tegangan?", "id": "Resistansi Di Dalam Sumber (Zs)." },
  { "en": "Apa Itu Tegangan Terminal (V_L)?", "id": "Tegangan Yang Diukur Di Beban (Load)." },
  { "en": "Apa Hubungan V_s, V_L, Dan Zs?", "id": "V_L = V_s - (I x Zs)." },
  { "en": "Apa Itu Regulasi Tegangan (Voltage Regulation)?", "id": "Perubahan Tegangan Dari Tanpa Beban Ke Beban Penuh." },
  { "en": "Apa Itu Efisiensi (Efficiency)?", "id": "Rasio Daya Output (P_out) Dibagi Daya Input (P_in)." },
  { "en": "Apa Rumus Efisiensi?", "id": "Efisiensi = (P_out / P_in) x 100%." },
  { "en": "Apa Itu Kerugian (Losses) Daya?", "id": "P_in - P_out (Hilang Di Resistansi Internal)." },
  { "en": "Bagaimana Hubungan Y-Y Tiga Fasa?", "id": "Netral Sumber Terhubung Ke Netral Beban." },
  { "en": "Apa Hubungan V_Saluran Dan V_Fasa Di Y?", "id": "V_L = V_Fasa x Akar(3)." },
  { "en": "Apa Hubungan I_Saluran Dan I_Fasa Di Y?", "id": "I_L = I_Fasa." },
  { "en": "Apa Hubungan Delta-Delta Tiga Fasa?", "id": "Fasa Sumber Terhubung Langsung Ke Fasa Beban." },
  { "en": "Apa Hubungan V_Saluran Dan V_Fasa Di Delta?", "id": "V_L = V_Fasa." },
  { "en": "Apa Hubungan I_Saluran Dan I_Fasa Di Delta?", "id": "I_L = I_Fasa x Akar(3)." },
  { "en": "Apa Keuntungan Hubungan Delta?", "id": "Toleran Terhadap Kehilangan Satu Fasa (Open Delta)." },
  { "en": "Apa Keuntungan Hubungan Y?", "id": "Menyediakan Titik Netral (Untuk Dua Tegangan)." },
  { "en": "Apa Daya Total Tiga Fasa (P_Total) Beban Seimbang?", "id": "P_Total = 3 x P_Fasa." },
  { "en": "Apa Rumus P_Total Tiga Fasa (RMS Saluran)?", "id": "P_Total = Akar(3) x V_L x I_L x PF." },
  { "en": "Apa Rumus S_Total Tiga Fasa (RMS Saluran)?", "id": "|S_Total| = Akar(3) x V_L x I_L." },
  { "en": "Apa Itu Sistem Empat Kawat (Four-Wire System)?", "id": "Sistem Y Dengan Saluran Netral." },
  { "en": "Apa Fungsi Saluran Netral?", "id": "Membawa Arus Jika Beban Tidak Seimbang." },
  { "en": "Arus Netral (I_N) Beban Seimbang?", "id": "I_N = 0." },
  { "en": "Arus Netral (I_N) Beban Tidak Seimbang?", "id": "I_N = I_a + I_b + I_c (Jumlah Fasor)." },
  { "en": "Apa Itu Urutan Fasa (Phase Sequence)?", "id": "Urutan Fasa Mencapai Puncak (ABC Atau ACB)." },
  { "en": "Apa Urutan Fasa Standar?", "id": "Urutan Positif (ABC)." },
  { "en": "Bagaimana Urutan Fasa Mempengaruhi Motor?", "id": "Membalik Urutan Fasa Membalik Arah Putaran." },
  { "en": "Apa Konversi Delta Ke Y (Seimbang)?", "id": "Z_Y = Z_Delta / 3." },
  { "en": "Apa Konversi Y Ke Delta (Seimbang)?", "id": "Z_Delta = 3 x Z_Y." },
  { "en": "Apa Itu Gangguan Fasa Ke Tanah (Line-to-Ground Fault)?", "id": "Salah Satu Fasa Terhubung Ke Tanah." },
  { "en": "Apa Itu Gangguan Fasa Ke Fasa (Line-to-Line Fault)?", "id": "Dua Fasa Saling Terhubung Singkat." },
  { "en": "Apa Gangguan Paling Umum Terjadi?", "id": "Fasa Ke Tanah (Line-to-Ground / LG)." },
  { "en": "Apa Gangguan Paling Parah (Arus Terbesar)?", "id": "Tiga Fasa Seimbang (LLL) Dekat Generator." },
  { "en": "Apa Itu Grounding (Pentanahan)?", "id": "Menghubungkan Rangkaian Atau Peralatan Ke Bumi." },
  { "en": "Apa Tujuan Grounding Keselamatan?", "id": "Melindungi Manusia Dari Sengatan Listrik." },
  { "en": "Apa Tujuan Grounding Sistem?", "id": "Menyediakan Jalur Balik Arus Gangguan." },
  { "en": "Apa Itu Potensial Tanah (Ground Potential)?", "id": "Dianggap Nol Volt (0V) Sebagai Referensi." },
  { "en": "Apa Itu Rangkaian RC Seri?", "id": "Resistor Seri Dengan Kapasitor." },
  { "en": "Rangkaian RC Seri Berfungsi Sebagai Filter Apa?", "id": "Low-Pass (Output Di C) Atau High-Pass (Output Di R)." },
  { "en": "Apa Itu Rangkaian RL Seri?", "id": "Resistor Seri Dengan Induktor." },
  { "en": "Rangkaian RL Seri Berfungsi Sebagai Filter Apa?", "id": "Low-Pass (Output Di R) Atau High-Pass (Output Di L)." },
  { "en": "Apa Itu Fungsi Transfer H(s) = Vout / Vin?", "id": "Rasio Tegangan Output Dan Input Di Domain Laplace." },
  { "en": "Apa Itu Pole (Kutub) Fungsi Transfer?", "id": "Nilai 's' Yang Membuat H(s) Tak Hingga (Penyebut = 0)." },
  { "en": "Apa Itu Zero (Nol) Fungsi Transfer?", "id": "Nilai 's' Yang Membuat H(s) = 0 (Pembilang = 0)." },
  { "en": "Apa Representasi Fasor Untuk Resistor R?", "id": "Impedansi Z = R." },
  { "en": "Apa Representasi Fasor Untuk Induktor L?", "id": "Impedansi Z = j Omega L." },
  { "en": "Apa Representasi Fasor Untuk Kapasitor C?", "id": "Impedansi Z = 1 / (j Omega C) = -j / (Omega C)." },
  { "en": "Apa Arti $j$?", "id": "Operator Rotasi +90 Derajat (Akar -1)." },
  { "en": "Apa Arti $-j$?", "id": "Operator Rotasi -90 Derajat." },
  { "en": "Apa Arti $1/j$?", "id": "Sama Dengan $-j$." },
  { "en": "Apa Arti $j$ Kuadrat?", "id": "Sama Dengan $-1$ (Rotasi 180 Derajat)." }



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
