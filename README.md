# game-quiz-matematika
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Game Quiz Matematika: Peluang Kejadian Bebas</title>
    <style>
        body { font-family: Arial, sans-serif; background-color: #f0f8ff; color: #333; text-align: center; padding: 20px; }
        h1 { color: #007bff; }
        .container { max-width: 600px; margin: auto; background: white; padding: 20px; border-radius: 10px; box-shadow: 0 0 10px rgba(0,0,0,0.1); }
        .question { margin: 20px 0; }
        .options { display: flex; flex-direction: column; gap: 10px; }
        button { padding: 10px; background: #007bff; color: white; border: none; border-radius: 5px; cursor: pointer; }
        button:hover { background: #0056b3; }
        input { padding: 10px; margin: 10px; width: 80%; }
        .result { margin-top: 20px; font-size: 18px; }
        .score-list { margin-top: 20px; text-align: left; }
    </style>
</head>
<body>
    <div class="container">
        <h1>Game Quiz Matematika: Peluang Kejadian Bebas</h1>
        <p>Ada 20 soal. Pilih jawaban A, B, C, atau D. Skor Anda akan disimpan di HP ini!</p>.                   <!-- Halaman Masukkan Nama -->
        <div id="name-page">
            <input type="text" id="player-name" placeholder="Masukkan nama Anda" required>
            <button onclick="startQuiz()">Mulai Quiz</button>
        </div>
        <!-- Halaman Quiz -->
        <div id="quiz-page" style="display: none;">
            <div id="question-container"></div>
            <button id="next-btn" onclick="nextQuestion()" style="display: none;">Soal Berikutnya</button>
        </div>
        <!-- Halaman Hasil -->
        <div id="result-page" style="display: none;">
            <div class="result" id="final-score"></div>
            <button onclick="sendScore()">Kirim Skor ke HP Pembuat (Email)</button>
            <button onclick="viewScores()">Lihat Skor Saya</button>
            <button onclick="restartQuiz()">Main Lagi</button>
            <div class="score-list" id="score-list"></div>
        </div>
    </div>
    <script>
        // Data soal (sama seperti kode asli, tapi diperbaiki ejaan sedikit)
        const soal = [
            {"pertanyaan": "1. Lemparan coin dua kali berturut-turut merupakan kejadian bebas karena?", "pilihan": {"A": "Kedua hasilnya selalu berbeda", "B": "Setiap lemparan memiliki kemungkinan yang sama", "C": "Setiap lemparan berdiri sendiri", "D": "Percobaan dilakukan dengan alat yang sama"}, "jawaban": "C"},
            {"pertanyaan": "2. Manakah pasangan kejadian berikut yang paling tepat disebut kejadian bebas?", "pilihan": {"A": "Mengambil dua bola tanpa pengembalian", "B": "Mengambil dua kartu dari satu set kartu", "C": "Lempar dadu dan mengambil kartu dengan pengembalian", "D": "Mengambil dua kelereng sekaligus dari kantong"}, "jawaban": "C"},
            {"pertanyaan": "3. Pengambilan bola dengan pengembalian menyebabkan kejadian menjadi bebas karena?", "pilihan": {"A": "Bola yang diambil selalu sama", "B": "Jumlah bola tetap seperti semula", "C": "Warna bola tidak diperhatikan", "D": "Urutan pengambilan tidak penting"}, "jawaban": "B"},
            {"pertanyaan": "4. Alasan utama pengambilan bola tanpa pengembalian bukan kejadian bebas adalah?", "pilihan": {"A": "Bola sulit dibedakan", "B": "Peluang setiap kejadian berubah", "C": "Percobaan dilakukan berurutan", "D": "Jumlah kejadian terbatas"}, "jawaban": "B"},
            {"pertanyaan": "5. Perbedaan mendasar antara kejadian bebas dan kejadian saling lepas adalah?", "pilihan": {"A": "Kejadian bebas tidak mungkin terjadi bersama", "B": "Kejadian saling lepas tidak saling mempengaruhi", "C": "Kejadian bebas berkaitan dengan pengaruh kejadian lain", "D": "Kejadian saling lepas berkaitan dengan kemungkinan terjadi bersama"}, "jawaban": "C"},
            {"pertanyaan": "6. Mengapa kejadian bebas tidak memerlukan informasi dari kejadian sebelumnya?", "pilihan": {"A": "Karena peluangnya selalu sama", "B": "Karena tidak ada hubungan sebab akibat", "C": "Karena ruang sampelnya kecil", "D": "Karena hasilnya selalu berbeda"}, "jawaban": "B"},
            {"pertanyaan": "7. Dalam peluang, kata penghubung yang biasanya digunakan untuk menunjukkan kejadian bebas adalah?", "pilihan": {"A": "Atau", "B": "Jika", "C": "Karena", "D": "Dan"}, "jawaban": "D"},
            {"pertanyaan": "8. Manakah peristiwa berikut yang merupakan contoh kejadian bebas?", "pilihan": {"A": "Mengambil dua kartu tanpa pengembalian", "B": "Mengambil dua bola tanpa pengembalian", "C": "Melempar coin lalu melempar dadu", "D": "Mengambil dua bola sekaligus dari kotak"}, "jawaban": "C"},
            {"pertanyaan": "9. Pengambilan bola dengan pengembalian disebut kejadian bebas karena?", "pilihan": {"A": "Warna bola selalu berubah", "B": "Urutan pengambilan tidak penting", "C": "Keadaan awal selalu sama pada setiap pengambilan", "D": "Jumlah bola semakin sedikit"}, "jawaban": "C"},
            {"pertanyaan": "10. Dalam suatu kantong terdapat 5 bola putih dan 4 bola hitam, diambil 3 bola secara acak, peluang terambil 2 bola putih dan 1 bola hitam adalah?", "pilihan": {"A": "10/21", "B": "13/21", "C": "14/21", "D": "2/21"}, "jawaban": "A"},
            {"pertanyaan": "11. Peluang Budi lulus 4,6. Berapa peluang kejadian bebasnya adalah?", "pilihan": {"A": "34,68", "B": "38.64", "C": "64,83", "D": "36,86"}, "jawaban": "B"},
            {"pertanyaan": "12. Dalam kantong 1 terdapat 5 kelereng merah dan 3 kelereng putih, dalam kantong 2 terdapat 4 kelereng merah dan 6 kelereng hitam, dan setiap kantong diambil satu kelereng secara acak, peluang terambilnya kelereng putih dari kantong 1 dan kelereng hitam dari kantong 2 adalah?", "pilihan": {"A": "39/40", "B": "9/13", "C": "1/2", "D": "9/40"}, "jawaban": "D"},
            {"pertanyaan": "13. Dari 32 orang anak ternyata 19 orang suka bermain voli, 21 suka bermain basket, dan 12 orang suka keduanya. Jika dipilih seorang anak secara acak, peluang terpilih seorang anak yang suka basket adalah?", "pilihan": {"A": "9/32", "B": "12/32", "C": "21/32", "D": "32/13"}, "jawaban": "A"},
            {"pertanyaan": "14. Jika 3 uang logam dilempar bersama-sama satu kali, maka peluang diperoleh 2 sisi gambar dan 1 sisi angka adalah?", "pilihan": {"A": "0,33", "B": "0,5", "C": "0,125", "D": "0,375"}, "jawaban": "D"},
            {"pertanyaan": "15. Seorang penjaga gawang profesional mampu menahan tendangan penalty 3/5. Dalam sebuah pertandingan terjadi 5 kali tendangan penalty. Peluang penjaga gawang tersebut mampu menahan 3 kali tendangan adalah?", "pilihan": {"A": "180/625", "B": "216/625", "C": "111/116", "D": "127/277"}, "jawaban": "B"},
            {"pertanyaan": "16. Dalam kotak terdapat 3 kelereng merah dan 4 kelereng putih kemudian diambil 3 kelereng sekaligus secara acak. Peluang terambil paling sedikit 2 kelereng putih adalah?", "pilihan": {"A": "3/35", "B": "4/35", "C": "2/35", "D": "12/35"}, "jawaban": "C"},
            {"pertanyaan": "17. Budi punya 12 permen, ia memakan 5 permen saat mengerjakan PR. Sisa permen Budi adalah?", "pilihan": {"A": "12", "B": "6", "C": "7", "D": "5"}, "jawaban": "C"},
            {"pertanyaan": "18. Seekor kucing tidur 8 jam, makan 2 jam, dan bermain 5 jam dalam sehari. Sisa waktu untuk bengong adalah?", "pilihan": {"A": "24 jam", "B": "8 jam", "C": "9 jam", "D": "10 jam"}, "jawaban": "C"},
            {"pertanyaan": "19. Ada 15 siswa dibagi rata ke dalam 5 kelompok. Setiap kelompok berisi?", "pilihan": {"A": "2 siswa", "B": "3 siswa", "C": "4 siswa", "D": "5 siswa"}, "jawaban": "B"},
            {"pertanyaan": "20. Riko membawa 20 kue ke sekolah, ia membagi 8 kue ke teman-temannya. Sisa kue Riko adalah?", "pilihan": {"A": "10", "B": "12", "C": "14", "D": "18"}, "jawaban": "D"}
        ];
        let currentQuestion = 0;
        let score = 0;
        let playerName = '';
        let shuffledSoal = [...soal].sort(() => Math.random() - 0.5); // Acak soal
        function startQuiz() {
            playerName = document.getElementById('player-name').value.trim();
            if (!playerName) {
                alert('Masukkan nama dulu!');
                return;
            }
            document.getElementById('name-page').style.display = 'none';
            document.getElementById('quiz-page').style.display = 'block';
            showQuestion();
        }
        function showQuestion() {
            if (currentQuestion >= shuffledSoal.length) {
                showResult();
                return;
            }
            const q = shuffledSoal[currentQuestion];
            document.getElementById('question-container').innerHTML = `
                <div class="question">
                    <p><strong>Soal ${currentQuestion + 1}:</strong> ${q.pertanyaan}</p>
                    <div class="options">
                        ${Object.entries(q.pilihan).map(([key, value]) => `<button onclick="checkAnswer('${key}')">${key}. ${value}</button>`).join('')}
                    </div>
                </div>
            `;
        }
        function checkAnswer(selected) {
            const correct = shuffledSoal[currentQuestion].jawaban;
            if (selected === correct) {
                score++;
                alert('Benar!');
            } else {
                alert(`Salah! Jawaban benar: ${correct}`);
