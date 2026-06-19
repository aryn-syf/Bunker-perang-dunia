Bunker Survival Game HTML Code
Buatkan program html. Buatkan game simulasi bertahan hidup di dalam bunker setelah terjadi nya perang dunia yang menyebabkan mutasi pada hewan dan manusia yang terkena radiasi dari nuklir saat perang terjadi dan pemain menjalani kehidupan dengan pesediaan yang terbatas serta harus menganalisis siapa saja yang setiap hari datang ke depam bunker dan memutuskan apakah orang tersebut diperbolehkan masuk ke dalam bunker, hanya menggunakan satu html dengan judul kei tsukishima
Berikut adalah program HTML untuk game simulasi bertahan hidup di bunker pasca-perang nuklir, sesuai dengan permintaanmu. Game ini sepenuhnya berjalan dalam satu file HTML.

html
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes, maximum-scale=1.5">
  <title>Kei Tsukishima · Bunker Survival</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      background: #0b1a1a;
      font-family: 'Courier New', 'Consolas', monospace;
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
      margin: 0;
      padding: 15px;
      background-image: radial-gradient(circle at 20% 10%, #1e3a2f, #0a1219);
    }

    .game-container {
      max-width: 700px;
      width: 100%;
      background: #1f2e2a;
      border: 3px solid #6b8c5c;
      border-radius: 28px;
      box-shadow: 0 20px 40px rgba(0,0,0,0.7), inset 0 0 20px rgba(180, 210, 120, 0.4);
      padding: 20px;
      color: #d4e6c3;
      backdrop-filter: blur(2px);
      display: flex;
      flex-direction: column;
      gap: 18px;
    }

    .title-section {
      text-align: center;
      border-bottom: 2px dashed #7e9f6a;
      padding-bottom: 8px;
    }

    .title-section h1 {
      font-size: 2.3rem;
      letter-spacing: 4px;
      color: #e3f0cc;
      text-shadow: 0 0 10px #5c7a4a, 0 0 20px #2d401f;
      font-weight: 700;
      margin-bottom: 5px;
    }

    .subtitle {
      font-size: 0.9rem;
      color: #adc49a;
      text-transform: uppercase;
      background: #1e3322;
      display: inline-block;
      padding: 4px 18px;
      border-radius: 30px;
      letter-spacing: 2px;
    }

    .stats-panel {
      background: #0f1e17;
      border: 2px solid #4f6b44;
      border-radius: 20px;
      padding: 15px;
      display: flex;
      flex-wrap: wrap;
      justify-content: space-around;
      gap: 12px;
      box-shadow: inset 0 0 12px #0a130c;
    }

    .stat {
      display: flex;
      align-items: center;
      gap: 8px;
      background: #263b2c;
      padding: 8px 16px;
      border-radius: 30px;
      font-weight: bold;
      border: 1px solid #6f9460;
    }

    .stat span:first-child {
      color: #b9d8a2;
      margin-right: 4px;
    }

    .stat span:last-child {
      color: #f7ffe0;
      font-size: 1.3rem;
      min-width: 45px;
      text-align: right;
    }

    .day-info {
      background: #1e3b2c;
      border-radius: 18px;
      padding: 8px 20px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-size: 1.2rem;
      border: 1px solid #8ea978;
    }

    .visitor-card {
      background: #1b2b1e;
      border: 2px solid #6f8a5a;
      border-radius: 24px;
      padding: 18px;
      display: flex;
      flex-direction: column;
      gap: 14px;
      background: linear-gradient(145deg, #1d3022, #162318);
      box-shadow: 0 8px 18px rgba(0,0,0,0.6);
    }

    .visitor-desc {
      display: flex;
      align-items: center;
      justify-content: space-between;
      flex-wrap: wrap;
    }

    .visitor-name {
      font-size: 1.7rem;
      font-weight: bold;
      color: #f3efcd;
      text-shadow: 0 0 8px #7b8f4a;
    }

    .visitor-type {
      background: #3f5533;
      padding: 5px 15px;
      border-radius: 20px;
      font-size: 0.9rem;
      font-weight: bold;
      color: #edffe0;
    }

    .visitor-story {
      background: #0e1e13;
      padding: 14px;
      border-radius: 16px;
      font-style: italic;
      color: #cdddb8;
      border-left: 5px solid #b89b4b;
      margin: 5px 0;
    }

    .traits {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      margin: 6px 0;
    }

    .trait {
      background: #2c4027;
      border-radius: 20px;
      padding: 4px 14px;
      font-size: 0.8rem;
      color: #daf1c0;
      border: 1px solid #88a369;
    }

    .actions {
      display: flex;
      gap: 12px;
      justify-content: center;
      margin-top: 8px;
      flex-wrap: wrap;
    }

    .btn {
      background: #2d3e24;
      border: 2px solid #7e9f65;
      color: #f0ffd6;
      font-weight: bold;
      padding: 10px 24px;
      border-radius: 40px;
      font-size: 1rem;
      letter-spacing: 1px;
      cursor: pointer;
      transition: all 0.2s ease;
      box-shadow: 0 4px 8px rgba(0,0,0,0.5);
      text-transform: uppercase;
      background: linear-gradient(180deg, #3c5630 0%, #1f311b 100%);
    }

    .btn:hover {
      background: #4d6a3a;
      border-color: #c7e69c;
      color: white;
      box-shadow: 0 0 16px #a5c17b;
      transform: scale(1.02);
    }

    .btn.deny {
      background: linear-gradient(180deg, #5a3e3a 0%, #3b2622 100%);
      border-color: #b77b6a;
    }

    .btn.deny:hover {
      background: #7a5247;
      border-color: #e6b39a;
    }

    .log {
      background: #0b130d;
      border-radius: 16px;
      padding: 12px;
      max-height: 110px;
      overflow-y: auto;
      font-size: 0.85rem;
      color: #b9cf9c;
      border: 1px solid #51723e;
      margin-top: 5px;
    }

    .gameover-panel {
      background: #2c1e1e;
      border: 2px solid #b5634b;
      border-radius: 20px;
      padding: 20px;
      text-align: center;
    }

    .restart-btn {
      background: #714e3a;
      border-color: #e3ac7a;
      margin-top: 12px;
    }

    .disabled {
      opacity: 0.5;
      pointer-events: none;
    }

    @media (max-width: 480px) {
      .visitor-name {
        font-size: 1.4rem;
      }
    }
  </style>
</head>
<body>
<div class="game-container" id="gameApp">
  <div class="title-section">
    <h1>KEI TSUKISHIMA</h1>
    <div class="subtitle">BUNKER 03 · POST-NUCLEAR</div>
  </div>

  <!-- Status dinamis akan dirender oleh JavaScript -->
  <div id="dynamicUI"></div>
</div>

<script>
  (function() {
    // --- GAME STATE ---
    const MAX_DAYS = 14;
    
    const gameState = {
      day: 1,
      food: 12,
      water: 14,
      morale: 65,
      capacity: 5,       // max penghuni selain pemain
      survivors: 1,      // pemain sendiri dihitung
      gameOver: false,
      gameOverReason: '',
      lastVisitor: null,
      logMessages: []
    };

    // --- POSSIBLE VISITORS (mutasi, manusia radiasi, hewan mutan) ---
    const visitorsPool = [
      {
        name: "Akira (mantan tentara)",
        type: "manusia",
        traitList: ["disiplin", "bekas luka radiasi", "bekal medis"],
        story: "Matanya sayu, membawa peta militer. Ia berkata bisa menjaga bunker.",
        acceptEffect: { food: -2, water: -1, morale: 5, survivors: 1 },
        denyEffect: { morale: -4 },
        acceptMsg: "Akira masuk. Ia langsung mengatur jadwal jaga.",
        denyMsg: "Kau menolaknya. Akira pergi tanpa kata."
      },
      {
        name: "Luna & anak kucing mutan",
        type: "hewan mutasi",
        traitList: ["kucing berkaki enam", "bulu berpendar", "pemakan tikus"],
        story: "Seekor kucing besar dengan enam kaki dan mata hijau bercahaya. Luna membawanya.",
        acceptEffect: { food: -1, water: -1, morale: 8, survivors: 1 },
        denyEffect: { morale: -2, food: 0 },
        acceptMsg: "Kucing mutan itu mendengkur. Tikus di bunker berkurang.",
        denyMsg: "Kucing itu menatapmu lalu menghilang ke kegelapan."
      },
      {
        name: "Dr. Aris (ilmuwan)",
        type: "manusia radiasi",
        traitList: ["tangan bersisik", "pintar", "membawa serum"],
        story: "Kulitnya sebagian bersisik, tapi ia membawa alat tes radiasi.",
        acceptEffect: { food: -3, water: -2, morale: 6, survivors: 1 },
        denyEffect: { morale: -5, food: 0 },
        acceptMsg: "Dr. Aris langsung memeriksa kadar radiasi bunker.",
        denyMsg: "Ilmuwan itu menghela napas dan pergi."
      },
      {
        name: "Pengembara bisu",
        type: "manusia",
        traitList: ["tidak bisa bicara", "membawa biji tanaman"],
        story: "Ia hanya menunjukkan kantong benih sayuran.",
        acceptEffect: { food: 2, water: -1, morale: 3, survivors: 1 },
        denyEffect: { morale: -3 },
        acceptMsg: "Pengembara menanam benih di sudut bunker.",
        denyMsg: "Ia menunduk dan berlalu."
      },
      {
        name: "Anjing herder radioaktif",
        type: "hewan mutasi",
        traitList: ["bulu rontok", "indra super", "setia"],
        story: "Anjing besar dengan bekas luka, tapi ekornya bergerak pelan.",
        acceptEffect: { food: -2, water: -1, morale: 7, survivors: 1 },
        denyEffect: { morale: -1 },
        acceptMsg: "Anjing itu menjaga pintu bunker.",
        denyMsg: "Anjing itu merengek lalu pergi."
      },
      {
        name: "Rina (wanita hamil)",
        type: "manusia",
        traitList: ["hamil 7 bulan", "pembawa roti kering"],
        story: "Wajahnya pucat. Ia butuh tempat aman.",
        acceptEffect: { food: -2, water: -2, morale: 4, survivors: 2 }, // dua nyawa
        denyEffect: { morale: -8 },
        acceptMsg: "Rina menangis lega. Kamu menyiapkan sudut untuknya.",
        denyMsg: "Kau menutup pintu. Suasana terasa berat."
      },
      {
        name: "Makhluk berlendir",
        type: "mutasi ekstrim",
        traitList: ["berbicara terbata", "membawa jamur bercahaya"],
        story: "Sosok humanoid dengan kulit transparan. Ia menawarkan jamur.",
        acceptEffect: { food: 3, water: -1, morale: -2, survivors: 1 },
        denyEffect: { morale: 2 },
        acceptMsg: "Makhluk itu masuk. Jamurnya bisa dimakan.",
        denyMsg: "Makhluk itu menghilang ke balik puing."
      }
    ];

    // --- HELPER: ambil visitor random, sedikit modifikasi berdasarkan hari ---
    function getRandomVisitor(day) {
      const randomIndex = Math.floor(Math.random() * visitorsPool.length);
      let visitor = { ...visitorsPool[randomIndex], traitList: [...visitorsPool[randomIndex].traitList] };
      
      // Variasi cerita tergantung hari
      if (day > 10) {
        visitor.story += " (Radiasi semakin parah di luar.)";
      }
      return visitor;
    }

    // --- LOGIKA GAME ---
    function addLog(message) {
      gameState.logMessages.unshift(`[Hari ${gameState.day}] ${message}`);
      if (gameState.logMessages.length > 5) {
        gameState.logMessages.pop();
      }
    }

    function applyEffect(effect) {
      if (effect.food !== undefined) gameState.food += effect.food;
      if (effect.water !== undefined) gameState.water += effect.water;
      if (effect.morale !== undefined) gameState.morale += effect.morale;
      if (effect.survivors !== undefined) gameState.survivors += effect.survivors;
      
      // Batasan
      if (gameState.food < 0) gameState.food = 0;
      if (gameState.water < 0) gameState.water = 0;
      if (gameState.morale > 100) gameState.morale = 100;
      if (gameState.morale < 0) gameState.morale = 0;
      if (gameState.survivors < 1) gameState.survivors = 1; // pemain tetap ada
    }

    function checkGameOver() {
      if (gameState.food <= 0 && gameState.water <= 0) {
        gameState.gameOver = true;
        gameState.gameOverReason = "Kehabisan makanan dan air. Bunker menjadi sunyi.";
        return true;
      }
      if (gameState.food <= 0) {
        gameState.gameOver = true;
        gameState.gameOverReason = "Persediaan makanan habis. Kalian kelaparan.";
        return true;
      }
      if (gameState.water <= 0) {
        gameState.gameOver = true;
        gameState.gameOverReason = "Air bersih habis. Dehidrasi mematikan.";
        return true;
      }
      if (gameState.morale <= 0) {
        gameState.gameOver = true;
        gameState.gameOverReason = "Semangat penghuni bunker hancur. Keputusasaan merajalela.";
        return true;
      }
      if (gameState.survivors > gameState.capacity) {
        gameState.gameOver = true;
        gameState.gameOverReason = "Bunker terlalu penuh! Sumber daya menipis drastis dan konflik pecah.";
        return true;
      }
      if (gameState.day > MAX_DAYS) {
        gameState.gameOver = true;
        gameState.gameOverReason = "Kamu bertahan selama 14 hari. Bantuan akhirnya tiba. Kamu selamat!";
        return true;
      }
      return false;
    }

    function nextDay() {
      if (gameState.gameOver) return;
      
      gameState.day++;
      // Konsumsi harian otomatis (setiap survivor makan & minum)
      const foodConsumption = gameState.survivors * 1;  // 1 makanan per orang
      const waterConsumption = gameState.survivors * 1; // 1 air per orang
      
      gameState.food -= foodConsumption;
      gameState.water -= waterConsumption;
      
      addLog(`Malam berlalu. -${foodConsumption} makanan, -${waterConsumption} air.`);
      
      // Cek game over setelah konsumsi
      if (checkGameOver()) {
        renderUI();
        return;
      }
      
      // Dapatkan visitor baru untuk hari ini
      gameState.lastVisitor = getRandomVisitor(gameState.day);
      addLog(`Seseorang muncul di depan bunker...`);
      
      renderUI();
    }

    function handleAccept() {
      if (gameState.gameOver || !gameState.lastVisitor) return;
      
      const visitor = gameState.lastVisitor;
      
      // Cek kapasitas sebelum menerima (jika menambah survivor)
      const futureSurvivors = gameState.survivors + (visitor.acceptEffect.survivors || 0);
      if (futureSurvivors > gameState.capacity) {
        addLog(`Tidak cukup ruang! Kapasitas maks ${gameState.capacity} orang.`);
        renderUI();
        return;
      }
      
      applyEffect(visitor.acceptEffect);
      addLog(visitor.acceptMsg);
      
      gameState.lastVisitor = null;
      
      if (checkGameOver()) {
        renderUI();
        return;
      }
      
      // Setelah menerima, otomatis lanjut hari (simulasi malam)
      nextDay();
    }

    function handleDeny() {
      if (gameState.gameOver || !gameState.lastVisitor) return;
      
      const visitor = gameState.lastVisitor;
      applyEffect(visitor.denyEffect);
      addLog(visitor.denyMsg);
      
      gameState.lastVisitor = null;
      
      if (checkGameOver()) {
        renderUI();
        return;
      }
      
      nextDay();
    }

    function restartGame() {
      gameState.day = 1;
      gameState.food = 12;
      gameState.water = 14;
      gameState.morale = 65;
      gameState.survivors = 1;
      gameState.gameOver = false;
      gameState.gameOverReason = '';
      gameState.lastVisitor = getRandomVisitor(1);
      gameState.logMessages = [];
      addLog("Hari pertama di bunker. Perang nuklir telah berlalu.");
      addLog("Mutasi di mana-mana. Bertahanlah.");
      renderUI();
    }

    // --- RENDER UI ---
    function renderUI() {
      const app = document.getElementById('dynamicUI');
      if (!app) return;
      
      const state = gameState;
      
      // Bangun HTML berdasarkan state
      let html = `
        <div class="stats-panel">
          <div class="stat"><span>📦 Makanan</span> <span>${state.food}</span></div>
          <div class="stat"><span>💧 Air</span> <span>${state.water}</span></div>
          <div class="stat"><span>❤️ Moral</span> <span>${state.morale}%</span></div>
          <div class="stat"><span>👥 Penghuni</span> <span>${state.survivors}/${state.capacity}</span></div>
        </div>
        <div class="day-info">
          <span>☢️ HARI KE-${state.day} / ${MAX_DAYS}</span>
          <span>${state.gameOver ? '💀 TAMAT' : '🌆 Senja'}</span>
        </div>
      `;
      
      if (state.gameOver) {
        html += `
          <div class="gameover-panel">
            <h2 style="color:#e6b3a0;">${state.gameOverReason.includes('selamat') ? '✨ KAMU SELAMAT ✨' : '⛔ BUNKER GAGAL'}</h2>
            <p style="margin:10px 0;">${state.gameOverReason}</p>
            <button class="btn restart-btn" onclick="window.restartGame()">🔄 MULAI ULANG</button>
          </div>
        `;
      } else if (state.lastVisitor) {
        const v = state.lastVisitor;
        html += `
          <div class="visitor-card">
            <div class="visitor-desc">
              <span class="visitor-name">${v.name}</span>
              <span class="visitor-type">${v.type.toUpperCase()}</span>
            </div>
            <div class="visitor-story">“${v.story}”</div>
            <div class="traits">
              ${v.traitList.map(t => `<span class="trait">🔬 ${t}</span>`).join('')}
            </div>
            <div class="actions">
              <button class="btn" id="acceptBtn" ${state.gameOver ? 'disabled' : ''}>✅ IZINKAN MASUK</button>
              <button class="btn deny" id="denyBtn" ${state.gameOver ? 'disabled' : ''}>🚫 TOLAK</button>
            </div>
          </div>
        `;
      } else {
        html += `
          <div style="background:#1d3022; border-radius:20px; padding:20px; text-align:center;">
            <p>Tidak ada yang datang saat ini. Menunggu hari berikutnya...</p>
          </div>
        `;
      }
      
      // Log pesan
      html += `
        <div class="log">
          ${state.logMessages.map(msg => `<div>◈ ${msg}</div>`).join('')}
        </div>
      `;
      
      app.innerHTML = html;
      
      // Tambahkan event listener setelah render
      if (!state.gameOver && state.lastVisitor) {
        const acceptBtn = document.getElementById('acceptBtn');
        const denyBtn = document.getElementById('denyBtn');
        if (acceptBtn) acceptBtn.addEventListener('click', handleAccept);
        if (denyBtn) denyBtn.addEventListener('click', handleDeny);
      }
    }

    // Inisialisasi
    function initialGame() {
      gameState.lastVisitor = getRandomVisitor(1);
      gameState.logMessages = [];
      addLog("Perang nuklir usai. Kamu di bunker Kei Tsukishima.");
      addLog("Setiap hari, seseorang mungkin datang.");
      renderUI();
    }

    // Expose restart global
    window.restartGame = restartGame;
    
    // Mulai game
    initialGame();
  })();
</script>
</body>
</html>
