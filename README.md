<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
    <title>Game Tembak Target HP</title>
    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: #1a1a2e;
            color: white;
            height: 100vh;
            display: flex;
            flex-direction: column;
            overflow: hidden;
            touch-action: manipulation; 
        }

        .header {
            background-color: #161625;
            padding: 15px;
            text-align: center;
            font-size: 1.2rem;
            font-weight: bold;
            border-bottom: 2px solid #0f3460;
        }

        #score {
            color: #e94560;
            font-size: 1.5rem;
        }

        #game-stage {
            flex: 1;
            background-color: #1f4068;
            position: relative;
            overflow: hidden;
        }

        /* Target Lingkaran */
        .target {
            width: 65px;
            height: 65px;
            border-radius: 50%;
            position: absolute;
            background: radial-gradient(circle, #e94560 20%, white 21%, white 40%, #e94560 41%, #e94560 70%, white 71%, white 85%, #e94560 86%);
            box-shadow: 0 4px 10px rgba(0,0,0,0.5);
            display: none;
        }

        .target:active {
            transform: scale(0.9);
            opacity: 0.8;
        }

        /* Menu Overlay */
        .overlay {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(26, 26, 46, 0.9);
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            padding: 20px;
            text-align: center;
            z-index: 10;
        }

        /* --- BINGKAI FOTO KAMU --- */
        .photo-container {
            width: 140px; /* Ukuran disesuaikan agar foto terlihat lebih jelas */
            height: 140px;
            border-radius: 50%;
            border: 3.5px solid #e94560;
            overflow: hidden;
            margin-bottom: 20px;
            background-color: #161625;
            display: flex;
            justify-content: center;
            align-items: center;
            box-shadow: 0 0 20px rgba(233, 69, 96, 0.6);
        }

        .photo-container img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            object-position: center 25%; /* Memfokuskan potongan gambar pada area wajah */
        }

        h2 { margin-bottom: 8px; color: #e94560; font-size: 1.6rem; }
        p { margin-bottom: 25px; color: #8c92ac; font-size: 0.95rem; }

        button {
            background-color: #e94560;
            color: white;
            border: none;
            padding: 15px 40px;
            font-size: 1.2rem;
            font-weight: bold;
            border-radius: 30px;
            cursor: pointer;
            box-shadow: 0 5px 15px rgba(233, 69, 96, 0.4);
            width: 80%;
            max-width: 250px;
        }

        button:active { background-color: #c3374e; }
        
        #btn-buka-halaman {
            background-color: #00b894;
            box-shadow: 0 5px 15px rgba(0, 184, 148, 0.4);
        }
        #btn-buka-halaman:active { background-color: #009475; }

        .win-title { color: #4ecca3; font-size: 2rem; margin-bottom: 15px; }

        /* --- ANIMASI KONFETI WARNA-WARNI --- */
        .confetti-container {
            position: absolute;
            width: 100%;
            height: 100%;
            top: 0;
            left: 0;
            pointer-events: none;
            display: none;
            z-index: 99;
        }

        .particle {
            position: absolute;
            width: 12px !important;  
            height: 12px !important; 
            display: block !important;
            border-radius: 3px;
        }

        @keyframes meledakKiri {
            0% { transform: translate(0, 0) rotate(0deg); opacity: 1; }
            100% { transform: translate(250px, -450px) rotate(540deg); opacity: 0; }
        }

        @keyframes meledakKanan {
            0% { transform: translate(0, 0) rotate(0deg); opacity: 1; }
            100% { transform: translate(-250px, -450px) rotate(540deg); opacity: 0; }
        }
    </style>
</head>
<body>

    <div class="header">
        Skor: <span id="score">0</span> / 100
    </div>

    <div id="game-stage">
        <div id="confetti-box" class="confetti-container"></div>

        <div id="start-overlay" class="overlay">
            
            <div class="photo-container">
                <img src="93350.jpg" alt="Foto Profil">
            </div>

            <h2>🎯 Target Hunt 🎯</h2>
            <p>Ketuk lingkaran merah secepat mungkin!<br><br>🎯 Kena = +10 Poin<br>❌ Meleset = -5 Poin</p>
            <button id="btn-mulai">MULAI GAME</button>
        </div>

        <div id="win-overlay" class="overlay" style="display: none;">
            <div class="win-title">🎉 KAMU MENANG! 🎉</div>
            <p>Hebat! Target 100 poin berhasil tercapai.<br>Silakan masuk ke istana barumu!</p>
            <button id="btn-buka-halaman">LANJUTKAN ➔</button>
        </div>

        <div id="target" class="target"></div>
    </div>

<script>
    let skor = 0;
    const targetMaksimal = 100;
    let gameInterval;
    let audioCtx = null;
    
    const stage = document.getElementById('game-stage');
    const targetElement = document.getElementById('target');
    const scoreDisplay = document.getElementById('score');
    const startOverlay = document.getElementById('start-overlay');
    const winOverlay = document.getElementById('win-overlay');
    const confettiBox = document.getElementById('confetti-box');

    document.getElementById('btn-mulai').addEventListener('click', mulaiGame);
    document.getElementById('btn-buka-halaman').addEventListener('click', bukaHalamanBaru);

    targetElement.addEventListener('touchstart', function(e) {
        e.preventDefault(); 
        tembakTarget(e);
    });

    function inisialisasiAudio() {
        if (!audioCtx) {
            audioCtx = new (window.AudioContext || window.webkitAudioContext)();
        }
    }

    function putarSuaraTembakan() {
        if (!audioCtx) return;
        let osc = audioCtx.createOscillator();
        let gain = audioCtx.createGain();
        osc.connect(gain);
        gain.connect(audioCtx.destination);
        osc.type = 'sawtooth'; 
        osc.frequency.setValueAtTime(600, audioCtx.currentTime);
        osc.frequency.exponentialRampToValueAtTime(40, audioCtx.currentTime + 0.12);
        gain.gain.setValueAtTime(0.2, audioCtx.currentTime);
        gain.gain.exponentialRampToValueAtTime(0.01, audioCtx.currentTime + 0.12);
        osc.start(audioCtx.currentTime);
        osc.stop(audioCtx.currentTime + 0.12);
    }

    function putarSuaraPestaUlangTahun() {
        if (!audioCtx) return;
        let sekarang = audioCtx.currentTime;

        let oscTerompet = audioCtx.createOscillator();
        let gainTerompet = audioCtx.createGain();
        oscTerompet.connect(gainTerompet);
        gainTerompet.connect(audioCtx.destination);
        oscTerompet.type = 'triangle'; 
        oscTerompet.frequency.setValueAtTime(350, sekarang);
        oscTerompet.frequency.linearRampToValueAtTime(450, sekarang + 0.1);
        gainTerompet.gain.setValueAtTime(0.3, sekarang);
        gainTerompet.gain.exponentialRampToValueAtTime(0.01, sekarang + 0.6);
        oscTerompet.start(sekarang);
        oscTerompet.stop(sekarang + 0.6);

        const melodiCeria = [523.25, 659.25, 783.99, 1046.50];
        melodiCeria.forEach((freq, index) => {
            let oscNada = audioCtx.createOscillator();
            let gainNada = audioCtx.createGain();
            oscNada.connect(gainNada);
            gainNada.connect(audioCtx.destination);
            oscNada.type = 'sine';
            let waktuMulai = sekarang + 0.2 + (index * 0.12);
            oscNada.frequency.setValueAtTime(freq, waktuMulai);
            gainNada.gain.setValueAtTime(0.15, waktuMulai);
            gainNada.gain.exponentialRampToValueAtTime(0.01, waktuMulai + 0.3);
            oscNada.start(waktuMulai);
            oscNada.stop(waktuMulai + 0.3);
        });
    }

    function buatKonfetiSamping() {
        confettiBox.innerHTML = '';
        confettiBox.style.display = 'block';
        const warna = ['#ff4757', '#2ed573', '#1e90ff', '#ffa502', '#eccc68', '#ff7f50', '#ff00ff', '#00ffff'];

        for (let i = 0; i < 40; i++) {
            let pKiri = document.createElement('div');
            pKiri.className = 'particle';
            pKiri.style.backgroundColor = warna[Math.floor(Math.random() * warna.length)];
            pKiri.style.left = '10px';
            pKiri.style.bottom = (Math.random() * 80 + 20) + 'px';
            pKiri.style.animation = `meledakKiri ${Math.random() * 1.2 + 0.8}s ease-out forwards`;
            confettiBox.appendChild(pKiri);

            let pKanan = document.createElement('div');
            pKanan.className = 'particle';
            pKanan.style.backgroundColor = warna[Math.floor(Math.random() * warna.length)];
            pKanan.style.right = '10px';
            pKanan.style.bottom = (Math.random() * 80 + 20) + 'px';
            pKanan.style.animation = `meledakKanan ${Math.random() * 1.2 + 0.8}s ease-out forwards`;
            confettiBox.appendChild(pKanan);
        }
    }

    function mulaiGame() {
        inisialisasiAudio(); 
        startOverlay.style.display = 'none';
        targetElement.style.display = 'block';
        confettiBox.style.display = 'none';
        skor = 0;
        scoreDisplay.innerText = skor;
        
        pindahkanTarget();
        gameInterval = setInterval(pindahkanTarget, 1100);
        stage.addEventListener('touchstart', cekMeleset);
    }

    function pindahkanTarget() {
        const stageWidth = stage.clientWidth;
        const stageHeight = stage.clientHeight;
        const targetSize = 65; 

        const randomX = Math.floor(Math.random() * (stageWidth - targetSize));
        const randomY = Math.floor(Math.random() * (stageHeight - targetSize));
        
        targetElement.style.left = randomX + 'px';
        targetElement.style.top = randomY + 'px';
    }

    function tembakTarget(event) {
        event.stopPropagation(); 
        putarSuaraTembakan(); 
        
        skor += 10;
        scoreDisplay.innerText = skor;

        if (skor >= targetMaksimal) {
            menangGame();
        } else {
            clearInterval(gameInterval);
            pindahkanTarget();
            gameInterval = setInterval(pindahkanTarget, 1100);
        }
    }

    function cekMeleset(event) {
        if (startOverlay.style.display !== 'none' || winOverlay.style.display !== 'none') return;
        if (skor > 0) {
            skor -= 5;
            scoreDisplay.innerText = skor;
        }
    }

    function menangGame() {
        clearInterval(gameInterval);
        stage.removeEventListener('touchstart', cekMeleset);
        targetElement.style.display = 'none';
        winOverlay.style.display = 'flex';
        
        putarSuaraPestaUlangTahun(); 
        buatKonfetiSamping(); 
    }

    function bukaHalamanBaru() {
        window.location.href = "lautan.html"; 
    }
</script>

</body>
</html>
