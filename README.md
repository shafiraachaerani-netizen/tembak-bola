Berikut adalah program HTML untuk game tembak-tembakan dengan sistem darah dan tombol kontrol.
```html
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
    <title>Game Tembak-Tembakan | Darah & Tombol Aksi</title>
    <style>
        * {
            user-select: none;
            -webkit-tap-highlight-color: transparent;
        }

        body {
            background: linear-gradient(145deg, #0a1a1f 0%, #0c2a2f 100%);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            font-family: 'Segoe UI', 'Poppins', 'Courier New', monospace;
            margin: 0;
            padding: 20px;
        }

        /* Container utama */
        .game-container {
            background: #1d3e3b;
            border-radius: 70px;
            padding: 20px 25px 25px 25px;
            box-shadow: 0 25px 35px rgba(0,0,0,0.5), inset 0 1px 2px rgba(255,255,255,0.1);
        }

        /* Canvas arena tembak */
        canvas {
            display: block;
            margin: 0 auto;
            border-radius: 32px;
            box-shadow: 0 10px 20px rgba(0,0,0,0.5), inset 0 0 0 2px rgba(255,215,150,0.4);
            cursor: crosshair;
            background: radial-gradient(circle at 30% 20%, #2e5a55, #102b28);
        }

        /* Panel informasi + tombol */
        .info-panel {
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 15px;
            margin-top: 20px;
            background: #0d2624dd;
            backdrop-filter: blur(8px);
            padding: 12px 20px;
            border-radius: 60px;
            border: 1px solid #57c7b5;
        }

        /* Stat darah dan skor */
        .stats {
            display: flex;
            gap: 25px;
            background: #010e0e;
            padding: 8px 20px;
            border-radius: 40px;
            box-shadow: inset 0 1px 3px #00000044, 0 5px 8px rgba(0,0,0,0.2);
        }

        .stat-card {
            display: flex;
            align-items: baseline;
            gap: 8px;
            font-weight: bold;
            letter-spacing: 1px;
        }

        .stat-label {
            color: #9cefe2;
            text-shadow: 0 0 2px cyan;
            font-size: 1.1rem;
        }

        .stat-value {
            font-size: 1.8rem;
            font-weight: 800;
            color: #fdd67a;
            text-shadow: 0 2px 3px black;
            font-family: monospace;
        }

        /* Health bar visual */
        .health-bar-bg {
            width: 160px;
            height: 20px;
            background: #3a1212;
            border-radius: 30px;
            overflow: hidden;
            box-shadow: inset 0 1px 4px black;
        }

        .health-fill {
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, #ec3b3b, #ff6a6a);
            border-radius: 30px;
            transition: width 0.08s linear;
        }

        /* Tombol action */
        .action-buttons {
            display: flex;
            gap: 18px;
        }

        .btn {
            font-family: 'Segoe UI', system-ui;
            font-weight: bold;
            font-size: 1.2rem;
            padding: 8px 20px;
            border: none;
            border-radius: 60px;
            background: #24180f;
            color: #ffefcf;
            cursor: pointer;
            box-shadow: 0 5px 0 #3e2a1a;
            transition: 0.07s linear;
            letter-spacing: 1px;
        }

        .btn:active {
            transform: translateY(2px);
            box-shadow: 0 2px 0 #3e2a1a;
        }

        .btn-shoot {
            background: #a53f2b;
            box-shadow: 0 5px 0 #5e281b;
            color: white;
            text-shadow: 0 1px 0 black;
        }

        .btn-reset {
            background: #1f5f4c;
            box-shadow: 0 5px 0 #0e3a2e;
        }

        .btn-heal {
            background: #3d8343;
            box-shadow: 0 5px 0 #1c4a21;
        }

        /* pesan game over */
        .game-message {
            background: #000000aa;
            backdrop-filter: blur(12px);
            padding: 6px 18px;
            border-radius: 50px;
            font-weight: bold;
            color: #fcd757;
            font-size: 1rem;
        }

        @media (max-width: 700px) {
            .info-panel {
                flex-direction: column;
                align-items: stretch;
            }
            .stats {
                justify-content: center;
            }
            .action-buttons {
                justify-content: center;
            }
            .stat-value {
                font-size: 1.5rem;
            }
        }
    </style>
</head>
<body>
<div>
    <div class="game-container">
        <canvas id="gameCanvas" width="900" height="500" style="width:100%; height:auto; max-width:900px; aspect-ratio:900/500"></canvas>
        
        <div class="info-panel">
            <div class="stats">
                <div class="stat-card">
                    <span class="stat-label">💥 SKOR</span>
                    <span class="stat-value" id="scoreValue">0</span>
                </div>
                <div class="stat-card">
                    <span class="stat-label">❤️ DARAH</span>
                    <div class="health-bar-bg">
                        <div class="health-fill" id="healthFill" style="width: 100%"></div>
                    </div>
                    <span class="stat-value" id="healthValue">100</span>
                </div>
            </div>
            <div class="action-buttons">
                <button class="btn btn-shoot" id="shootBtn">🔫 TEMBAK!</button>
                <button class="btn btn-heal" id="healBtn">🩹 +15 Darah</button>
                <button class="btn btn-reset" id="resetBtn">🔄 RESET GAME</button>
            </div>
            <div class="game-message" id="gameStatusMsg">⚔️ KLIK MUSUH / TEKAN TEMBAK!</div>
        </div>
    </div>
    <div style="text-align:center; margin-top: 16px; color:#b2dfdb; font-size:12px;">🎯 Arahkan kursor ke musuh & tembak | darah bisa diisi tombol +15</div>
</div>

<script>
    (function(){
        // ---------- KONFIGURASI GAME ----------
        const canvas = document.getElementById('gameCanvas');
        const ctx = canvas.getContext('2d');

        // Ukuran canvas tetap (900x500)
        canvas.width = 900;
        canvas.height = 500;

        // Variabel game state
        let score = 0;
        let health = 100;         // maks 100
        let gameActive = true;
        
        // Array musuh
        let enemies = [];
        
        // Efek darah / partikel (opsional: untuk sensasi tembakan)
        let bloodParticles = [];
        
        // Timer spawn musuh
        let spawnInterval = null;
        let animationId = null;
        
        // Konfigurasi musuh
        const ENEMY_BASE_RADIUS = 28;
        const MAX_ENEMIES = 8;
        const SPAWN_DELAY_MS = 1100;   // muncul musuh setiap 1.1 detik
        
        // ----- Helper update UI darah & skor -----
        const scoreSpan = document.getElementById('scoreValue');
        const healthSpan = document.getElementById('healthValue');
        const healthFillDiv = document.getElementById('healthFill');
        const gameStatusSpan = document.getElementById('gameStatusMsg');
        
        function updateUI() {
            scoreSpan.innerText = score;
            healthSpan.innerText = Math.floor(health);
            let percent = Math.max(0, (health / 100) * 100);
            healthFillDiv.style.width = `${percent}%`;
            // perubahan warna health bar darurat
            if (health <= 30) {
                healthFillDiv.style.background = "linear-gradient(90deg, #d63e1f, #ff8a5c)";
            } else {
                healthFillDiv.style.background = "linear-gradient(90deg, #ec3b3b, #ff6a6a)";
            }
        }
        
        // Fungsi tambah/atur darah (batas 0-100)
        function modifyHealth(amount) {
            if(!gameActive) return;
            let newHealth = health + amount;
            if(newHealth > 100) newHealth = 100;
            if(newHealth <= 0) {
                newHealth = 0;
                health = 0;
                updateUI();
                gameOver();
                return;
            }
            health = newHealth;
            updateUI();
            if(health <= 0) gameOver();
        }
        
        // Game Over
        function gameOver() {
            if(!gameActive) return;
            gameActive = false;
            if(spawnInterval) clearInterval(spawnInterval);
            if(animationId) cancelAnimationFrame(animationId);
            gameStatusSpan.innerHTML = "💀 GAME OVER 💀 Tekan RESET untuk memulai lagi!";
            gameStatusSpan.style.color = "#ffaa88";
            gameStatusSpan.style.background = "#610000aa";
            // tambahkan overlay pesan di canvas? optional
            draw(); // one last draw
        }
        
        // Reset semua state
        function resetGame() {
            // Hentikan semua proses
            if(spawnInterval) clearInterval(spawnInterval);
            if(animationId) cancelAnimationFrame(animationId);
            
            // reset variabel
            score = 0;
            health = 100;
            gameActive = true;
            enemies = [];
            bloodParticles = [];
            
            // Bersihkan status UI
            updateUI();
            gameStatusSpan.innerHTML = "🔥 GAME DIMULAI! TEMBAK MUSUH! 🔥";
            gameStatusSpan.style.color = "#fcd757";
            gameStatusSpan.style.background = "#000000aa";
            
            // spawn awal 2 musuh agar tidak kosong
            for(let i=0; i<2; i++) {
                spawnEnemy();
            }
            // mulai spawn interval baru
            spawnInterval = setInterval(() => {
                if(gameActive && enemies.length < MAX_ENEMIES) {
                    spawnEnemy();
                } else if(gameActive && enemies.length >= MAX_ENEMIES) {
                    // jika terlalu padat, tetap coba spawn nanti
                }
            }, SPAWN_DELAY_MS);
            
            // mulai animasi loop
            animationId = requestAnimationFrame(gameLoop);
        }
        
        // spawn musuh di posisi random (tidak terlalu pinggir)
        function spawnEnemy() {
            if(!gameActive) return;
            const radius = ENEMY_BASE_RADIUS;
            const padding = radius + 15;
            const x = Math.random() * (canvas.width - padding * 2) + padding;
            const y = Math.random() * (canvas.height - padding * 2) + padding;
            // kecepatan arah random (gerak lambat menantang)
            const vx = (Math.random() - 0.5) * 1.2;
            const vy = (Math.random() - 0.5) * 1.2;
            enemies.push({
                x: x, y: y, radius: radius,
                vx: vx, vy: vy,
                // variasi warna kulit musuh
                hue: Math.floor(Math.random() * 30) + 0, // merah/orange gelap
            });
        }
        
        // hapus musuh (tertembak) dan tambah skor, efek darah
        function shootEnemy(index) {
            if(!gameActive) return false;
            if(index >= enemies.length) return false;
            const enemy = enemies[index];
            // hapus musuh
            enemies.splice(index,1);
            // tambah skor
            score += 10;
            updateUI();
            
            // TAMBAHKAN EFEK DARAH (semburan partikel merah)
            for(let i=0; i<16; i++) {
                const angle = Math.random() * Math.PI * 2;
                const speed = Math.random() * 3 + 1.5;
                const vxP = Math.cos(angle) * speed;
                const vyP = Math.sin(angle) * speed;
                bloodParticles.push({
                    x: enemy.x, y: enemy.y,
                    vx: vxP, vy: vyP,
                    life: 1.0,   // 1 = full, berkurang
                    size: Math.random() * 5 + 2
                });
            }
            // efek suara? (tidak menggunakan audio biar ringan, tapi visual memuaskan)
            return true;
        }
        
        // damage jika musuh menyentuh player (di sini player diwakili area tengah agak longgar? tidak)
        // Kita buat aturan : setiap kali musuh mengenai pinggiran? biar lebih unik: 
        // Saat musuh keluar dari canvas -> hilang dan kurangi darah (musuh kabur/nyeruduk)
        // Juga tabrakan antara player? kita buat "Nyawa berkurang jika musuh terlalu dekat dengan kursor? Tidak, karena lebih intuitif: 
        // Namun game ini "Tembak Tembakan" dengan konsep musuh merusak darah ketika mereka menyentuh tepi? kurang.
        // Agar seru: tambahkan hukuman jika musuh menyentuh area “dasar” atau kita biarkan musuh bergerak bebas.
        // Saya akan terapkan: jika musuh menyentuh tepi kanvas, mereka memantul tetapi memberikan damage kecil? Tidak, lebih baik:
        // Setiap detik, jika ada musuh yang menabrak pinggir -> darah berkurang? agak brutal. Lebih baik:
        // Saat musuh bertahan terlalu lama di arena, darah berkurang perlahan? tidak.
        // Saya implementasi: Setiap 1.5 detik, setiap musuh yang masih hidup mengurangi darah player sebesar 0.5? terlalu rumit.
        // Lebih sederhana: Ketika player menembak musuh menggunakan tombol / klik, itu menyenangkan.
        // Tambahkan aturan: jika jumlah musuh >= 6, darah akan terkikis perlahan (stress).
        // Atau lebih cocok: Setiap kali musuh bertabrakan dengan mouse (cursor) tetapi tidak mudah.
        // Karena sederhana, game seperti "shooting gallery" classic. Kita beri damage overtime jika musuh terlalu banyak (simulasi tekanan)
        // Sehingga ada strategi menggunakan tombol isi darah.
        
        // DECAY HEALTH berdasarkan jumlah musuh (tekanan)
        function applyOverwhelmDamage() {
            if(!gameActive) return;
            // jika musuh lebih dari 4, setiap 0.8 detik mengurangi darah (berdasarkan kepadatan)
            // Di dalam loop game kita pakai timer delta-time sederhana. Lebih mudah pakai interval internal damage.
        }
        
        // Variabel damage over time
        let lastDamageTick = performance.now();
        const DAMAGE_INTERVAL_MS = 800;
        
        function updatePressureDamage(now) {
            if(!gameActive) return;
            if(health <= 0) return;
            let enemyCount = enemies.length;
            if(enemyCount >= 4) {
                let penalty = 0;
                if(enemyCount >= 7) penalty = 4.5;
                else if(enemyCount >= 5) penalty = 2.8;
                else penalty = 1.5;
                
                if(now - lastDamageTick >= DAMAGE_INTERVAL_MS) {
                    lastDamageTick = now;
                    let finalDamage = Math.min(penalty, 12);
                    modifyHealth(-finalDamage);
                    // feedback visual: partikel kecil di tengah
                    for(let i=0;i<6;i++) {
                        bloodParticles.push({
                            x: canvas.width/2 + (Math.random()-0.5)*70,
                            y: canvas.height-30,
                            vx: (Math.random()-0.5)*4,
                            vy: -Math.random()*3-1,
                            life: 0.7,
                            size: Math.random()*4+2
                        });
                    }
                    if(health <= 0) gameOver();
                    // tambah pesan
                    if(gameActive) gameStatusSpan.innerHTML = `⚠️ Terlalu banyak musuh! -${Math.round(finalDamage)} darah ⚠️`;
                    else gameStatusSpan.innerHTML = `💀 GAME OVER 💀`;
                    setTimeout(()=>{
                        if(gameActive && gameStatusSpan.innerHTML.includes("Terlalu banyak")) 
                            gameStatusSpan.innerHTML = "🔫 Terus tembak! atau isi darah!";
                    }, 1000);
                }
            } else {
                // reset timer biar tidak langsung damage kalo musuh turun
                lastDamageTick = now;
            }
        }
        
        // Update posisi musuh + pantul batas
        function updateEnemiesMovement() {
            for(let i=0; i<enemies.length; i++) {
                let e = enemies[i];
                e.x += e.vx;
                e.y += e.vy;
                // batas pantul (dengan radius)
                if(e.x - e.radius <= 0) { e.x = e.radius; e.vx = -e.vx; }
                if(e.x + e.radius >= canvas.width) { e.x = canvas.width - e.radius; e.vx = -e.vx; }
                if(e.y - e.radius <= 0) { e.y = e.radius; e.vy = -e.vy; }
                if(e.y + e.radius >= canvas.height) { e.y = canvas.height - e.radius; e.vy = -e.vy; }
            }
        }
        
        // Update partikel darah
        function updateBloodParticles() {
            for(let i=0; i<bloodParticles.length; i++) {
                let p = bloodParticles[i];
                p.x += p.vx;
                p.y += p.vy;
                p.life -= 0.02;
                if(p.x < -20 || p.x > canvas.width+20 || p.y < -20 || p.y > canvas.height+20 || p.life <= 0) {
                    bloodParticles.splice(i,1);
                    i--;
                }
            }
        }
        
        // ---------- DRAW SEMUA ELEMEN ----------
        function draw() {
            if(!ctx) return;
            ctx.clearRect(0, 0, canvas.width, canvas.height);
            
            // 1. background efek grid
            ctx.save();
            ctx.globalAlpha = 0.3;
            ctx.strokeStyle = "#7fbea8";
            ctx.lineWidth = 0.7;
            for(let i=0;i<canvas.width+40;i+=50){
                ctx.beginPath();
                ctx.moveTo(i,0);
                ctx.lineTo(i,canvas.height);
                ctx.stroke();
                ctx.beginPath();
                ctx.moveTo(0,i%canvas.height);
                ctx.lineTo(canvas.width,i%canvas.height);
                ctx.stroke();
            }
            ctx.restore();
            
            // 2. gambar musuh (mengerikan dengan mata)
            for(let e of enemies) {
                // badan bundar
                let grad = ctx.createRadialGradient(e.x-8, e.y-8, 5, e.x, e.y, e.radius);
                grad.addColorStop(0, "#aa3f2a");
                grad.addColorStop(1, "#601e10");
                ctx.beginPath();
                ctx.arc(e.x, e.y, e.radius, 0, Math.PI*2);
                ctx.fillStyle = grad;
                ctx.fill();
                ctx.shadowBlur = 8;
                ctx.shadowColor = "black";
                ctx.strokeStyle = "#e07a3a";
                ctx.lineWidth = 2;
                ctx.stroke();
                // mata jahat
                ctx.beginPath();
                ctx.arc(e.x-12, e.y-8, 7, 0, Math.PI*2);
                ctx.fillStyle = "#f4f1e0";
                ctx.fill();
                ctx.beginPath();
                ctx.arc(e.x+12, e.y-8, 7, 0, Math.PI*2);
                ctx.fill();
                ctx.fillStyle = "#000000";
                ctx.beginPath();
                ctx.arc(e.x-12+2, e.y-10, 3, 0, Math.PI*2);
                ctx.fill();
                ctx.beginPath();
                ctx.arc(e.x+12+2, e.y-10, 3, 0, Math.PI*2);
                ctx.fill();
                ctx.fillStyle = "white";
                ctx.beginPath();
                ctx.arc(e.x-14, e.y-12, 1.2, 0, Math.PI*2);
                ctx.fill();
                ctx.beginPath();
                ctx.arc(e.x+10, e.y-12, 1.2, 0, Math.PI*2);
                ctx.fill();
                // alis marah
                ctx.beginPath();
                ctx.strokeStyle = "#4a2a1a";
                ctx.lineWidth = 3;
                ctx.moveTo(e.x-18, e.y-16);
                ctx.lineTo(e.x-8, e.y-15);
                ctx.moveTo(e.x+18, e.y-16);
                ctx.lineTo(e.x+8, e.y-15);
                ctx.stroke();
                ctx.shadowBlur = 0;
            }
            
            // 3. Partikel darah (semburan)
            for(let p of bloodParticles) {
                ctx.globalAlpha = p.life * 0.9;
                ctx.fillStyle = `#c02222`;
                ctx.beginPath();
                ctx.arc(p.x, p.y, p.size, 0, Math.PI*2);
                ctx.fill();
                ctx.fillStyle = "#ff7a5c";
                ctx.beginPath();
                ctx.arc(p.x-1, p.y-1, p.size*0.5, 0, Math.PI*2);
                ctx.fill();
            }
            ctx.globalAlpha = 1;
            
            // 4. reticle / target pointer (optional)
            ctx.beginPath();
            ctx.arc(canvas.width/2, canvas.height-40, 12, 0, Math.PI*2);
            ctx.strokeStyle = "#ffd966";
            ctx.lineWidth = 2.5;
            ctx.setLineDash([5,8]);
            ctx.stroke();
            ctx.setLineDash([]);
            
            // 5. game over overlay jika health habis
            if(!gameActive || health <= 0) {
                ctx.font = "bold 34monospace";
                ctx.shadowBlur = 0;
                ctx.fillStyle = "#ba2c1cdd";
                ctx.fillRect(0,0,canvas.width,canvas.height);
                ctx.fillStyle = "#ffc89c";
                ctx.font = "800 38px 'Segoe UI'";
                ctx.shadowColor = "black";
                ctx.fillText("GAME OVER", canvas.width/2-120, canvas.height/2);
                ctx.font = "18px monospace";
                ctx.fillStyle = "#ffe0b5";
                ctx.fillText("Tekan RESET", canvas.width/2-70, canvas.height/2+55);
            }
        }
        
        // ----- Fungsi untuk menembak berdasarkan koordinat (klik canvas)-----
        function handleShootAt(mouseX, mouseY) {
            if(!gameActive) return false;
            // cari dari belakang biar indeks aman
            let hitIndex = -1;
            for(let i=enemies.length-1; i>=0; i--) {
                const e = enemies[i];
                const dx = mouseX - e.x;
                const dy = mouseY - e.y;
                const dist = Math.sqrt(dx*dx+dy*dy);
                if(dist <= e.radius) {
                    hitIndex = i;
                    break;
                }
            }
            if(hitIndex !== -1) {
                shootEnemy(hitIndex);
                // tambah efek kilatan
                gameStatusSpan.innerHTML = "💢 TEPAT SASARAN! +10 SKOR 💢";
                setTimeout(()=>{
                    if(gameActive && gameStatusSpan.innerHTML.includes("TEPAT")) 
                        gameStatusSpan.innerHTML = "🎯 Terus tembak musuh!";
                }, 700);
                return true;
            } else {
                // miss! sedikit hukuman? biar menantang -1 darah
                if(gameActive) {
                    modifyHealth(-2);
                    gameStatusSpan.innerHTML = "❌ MELESET! -2 Darah ❌";
                    setTimeout(()=>{
                        if(gameActive && gameStatusSpan.innerHTML.includes("MELESET"))
                            gameStatusSpan.innerHTML = "🔫 Arahkan ke musuh!";
                    }, 600);
                }
                return false;
            }
        }
        
        // Tombol Tembak (menembak target acak? lebih seru tembak musuh terdekat dari tengah? lebih baik tembak musuh acak)
        function shootRandomEnemy() {
            if(!gameActive) return;
            if(enemies.length === 0) {
                gameStatusSpan.innerHTML = "😵 Tidak ada musuh! tunggu sebentar...";
                return;
            }
            const randomIndex = Math.floor(Math.random() * enemies.length);
            shootEnemy(randomIndex);
            gameStatusSpan.innerHTML = "🎯 TEMBAK OTOMATIS! +10 SKOR 🎯";
            setTimeout(()=>{
                if(gameActive && gameStatusSpan.innerHTML.includes("OTO")) 
                    gameStatusSpan.innerHTML = "👊 Terus semprot!";
            }, 700);
        }
        
        // healing via tombol
        function healButton() {
            if(!gameActive) {
                // bisa reset dulu? tapi tetap kasih info
                gameStatusSpan.innerHTML = "Game over, tekan RESET dulu!";
                return;
            }
            modifyHealth(+15);
            gameStatusSpan.innerHTML = "🩸 Darah +15! ❤️";
            setTimeout(()=>{
                if(gameActive && gameStatusSpan.innerHTML.includes("+15"))
                    gameStatusSpan.innerHTML = "⚡ TERUS BERJUANG!";
            }, 900);
        }
        
        // ----- GAME LOOP (update + draw) -----
        let lastTimestamp = 0;
        function gameLoop(now) {
            if(!gameActive && health<=0) {
                draw();
                requestAnimationFrame(gameLoop);
                return;
            }
            if(gameActive) {
                updateEnemiesMovement();
                updateBloodParticles();
                // tekanan damage overtime
                updatePressureDamage(now);
                // cek mati karena health habis di updatePressureDamage
                if(health <= 0) {
                    gameOver();
                }
            }
            draw();
            animationId = requestAnimationFrame(gameLoop);
        }
        
        // ---- EVENT LISTENER ----
        function setupEvents() {
            // klik canvas (tembak dengan mouse)
            canvas.addEventListener('click', (e) => {
                if(!gameActive) return;
                const rect = canvas.getBoundingClientRect();
                const scaleX = canvas.width / rect.width;
                const scaleY = canvas.height / rect.height;
                let mouseCanvasX = (e.clientX - rect.left) * scaleX;
                let mouseCanvasY = (e.clientY - rect.top) * scaleY;
                mouseCanvasX = Math.min(Math.max(0, mouseCanvasX), canvas.width);
                mouseCanvasY = Math.min(Math.max(0, mouseCanvasY), canvas.height);
                handleShootAt(mouseCanvasX, mouseCanvasY);
            });
            
            document.getElementById('shootBtn').addEventListener('click', () => {
                shootRandomEnemy();
            });
            document.getElementById('healBtn').addEventListener('click', () => {
                healButton();
            });
            document.getElementById('resetBtn').addEventListener('click', () => {
                resetGame();
            });
        }
        
        // inisialisasi pertama
        function init() {
            setupEvents();
            resetGame(); // langsung mulai dengan spawn
        }
        
        init();
    })();
</script>
</body>
</html>
```
