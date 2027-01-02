
<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>HOA TO LAM AI</title>

<style>
* { box-sizing: border-box; }

body {
  margin: 0;
  background: #f5f0e5;
  color: #26382f;
  font-family: Arial, sans-serif;
}

header {
  background: #174b3b;
  color: white;
  text-align: center;
  padding: 25px 12px;
}

header h1 { letter-spacing: 2px; }

nav {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 7px;
  padding: 12px;
  background: #e8dcc4;
}

button {
  border: 0;
  border-radius: 9px;
  padding: 11px 14px;
  background: #174b3b;
  color: white;
  cursor: pointer;
  margin: 3px;
}

main {
  max-width: 700px;
  margin: auto;
  padding: 18px;
}

.page { display: none; }
.page.active { display: block; }

.card {
  background: white;
  border: 1px solid #e2d7c3;
  border-radius: 14px;
  padding: 18px;
  margin: 14px 0;
}

h2 { color: #174b3b; }

select, textarea, input {
  width: 100%;
  padding: 11px;
  margin: 8px 0;
  border: 1px solid #c9bda7;
  border-radius: 8px;
  font: inherit;
}

iframe {
  width: 100%;
  height: 700px;
  border: none;
  border-radius: 12px;
}

a { color: #174b3b; }

footer {
  text-align: center;
  padding: 25px;
  color: #68766d;
}

/* HOA TO LAM COMPASS */
.compass-card {
  background: linear-gradient(145deg, #174b3b, #092b22);
  color: #f5df9a;
  border: 2px solid #bd9950;
  border-radius: 18px;
  padding: 22px 14px;
  text-align: center;
  margin: 14px 0;
}

.compass-card h3 { color: #f5df9a; }

.compass {
  width: 230px;
  height: 230px;
  max-width: 75vw;
  max-height: 75vw;
  margin: 18px auto;
  border: 5px double #d7b66d;
  border-radius: 50%;
  position: relative;
  background: radial-gradient(circle, #28604b, #102f25);
  box-shadow: 0 0 0 5px #174b3b, 0 0 0 7px #bd9950;
}

.direction {
  position: absolute;
  color: #f5df9a;
  font-weight: bold;
  font-size: 15px;
}

.north {
  top: 7px;
  left: 50%;
  transform: translateX(-50%);
}

.south {
  bottom: 7px;
  left: 50%;
  transform: translateX(-50%);
}

.east {
  right: 9px;
  top: 50%;
  transform: translateY(-50%);
}

.west {
  left: 9px;
  top: 50%;
  transform: translateY(-50%);
}

.needle {
  position: absolute;
  left: 50%;
  top: 50%;
  width: 100%;
  height: 100%;
  transform: translate(-50%, -50%) rotate(0deg);
  transition: transform 0.15s ease;
}

.needle::before {
  content: "";
  position: absolute;
  left: 50%;
  top: 17%;
  transform: translateX(-50%);
  width: 0;
  height: 0;
  border-left: 10px solid transparent;
  border-right: 10px solid transparent;
  border-bottom: 76px solid #f5df9a;
}

.needle::after {
  content: "";
  position: absolute;
  left: 50%;
  top: 50%;
  transform: translate(-50%, -50%);
  width: 17px;
  height: 17px;
  background: #d7b66d;
  border: 3px solid #fff1c5;
  border-radius: 50%;
}

.compass-status {
  color: #fff1c5;
  font-size: 14px;
  line-height: 1.8;
}

.compass-button {
  background: #bd9950;
  color: #173b2e;
  font-weight: bold;
}
</style>
</head>

<body>

<header>
  <h1>HOA TO LAM AI</h1>
  <p>PEACE · WISDOM · FAITH</p>
</header>

<nav>
  <button onclick="showPage('home')">HOME</button>
  <button onclick="showPage('scripture')">HOA DONG</button>
  <button onclick="showPage('chat')">AI CHAT</button>
  <button onclick="showPage('dua')">DUA</button>
  <button onclick="showPage('dictionary')">DICTIONARY</button>
  <button onclick="showPage('settings')">SETTINGS</button>
</nav>

<main>

<!-- HOME -->
<section id="home" class="page active">
  <h2>ホアトラム教へようこそ</h2>

  <div class="card">
    <h2>📖 HOA DONG</h2>
    <p>ホアトラム教の聖典を読む</p>
    <button onclick="showPage('scripture')">聖典を開く</button>
  </div>

  <div class="compass-card">
    <h3>🧭 HOA TO LAM COMPASS</h3>
    <div class="compass">
      <span class="direction north">N</span>
      <span class="direction south">S</span>
      <span class="direction east">E</span>
      <span class="direction west">W</span>
      <div class="needle" id="needleHome"></div>
    </div>
    <p class="compass-status" id="statusHome">
      コンパスを開始してください。
    </p>
    <button class="compass-button"
      onclick="startCompass()">
      コンパスを開始
    </button>
  </div>

  <div class="card">
    <h2>🤲 DUA</h2>
    <p>お祈りのページ</p>
    <button onclick="showPage('dua')">開く</button>
  </div>
</section>

<!-- HOA DONG -->
<section id="scripture" class="page">
  <h2>📖 HOA DONG</h2>
  <div class="card">

    <p>聖典の言語を選択してください。</p>

    <select id="scriptureLanguage">
      <option value="ja">日本語</option>
      <option value="en">English</option>
      <option value="zh-CN">简体中文</option>
      <option value="zh-TW">繁體中文</option>
    </select>

    <p>聖典の巻を選択してください。</p>

    <select id="chapter">
      <option value="1">第1巻</option>
      <option value="2">第2巻</option>
      <option value="3">第3巻</option>
      <option value="4">第4巻</option>
      <option value="5">第5巻</option>
      <option value="6">第6巻</option>
      <option value="7">第7巻</option>
      <option value="8">第8巻</option>
      <option value="9">第9巻</option>
      <option value="10">第10巻</option>
    </select>

    <button onclick="loadScripture()">表示する</button>

    <div id="scriptureText">
      <h3>HOA DONG — ホアトラムの聖典</h3>
      <p>言語と巻を選んでください。</p>
    </div>

  </div>
</section>

<!-- AI CHAT -->
<section id="chat" class="page">
  <h2>🤖 AI CHAT</h2>
  <div class="card">
    <p>HOA DONGを根拠に回答する機能です。</p>
    <p>現在は回答機能の準備中です。</p>
    <p>HOA DONGに明確な記述がありません。</p>
  </div>
</section>

<!-- DUA -->
<section id="dua" class="page">
  <h2>🤲 DUA</h2>

  <div class="card">
    <p>ホアトラム教のお祈りのページです。</p>
  </div>

  <div class="compass-card">
    <h3>🧭 HOA TO LAM COMPASS</h3>
    <div class="compass">
      <span class="direction north">N</span>
      <span class="direction south">S</span>
      <span class="direction east">E</span>
      <span class="direction west">W</span>
      <div class="needle" id="needleDua"></div>
    </div>
    <p class="compass-status" id="statusDua">
      コンパスを開始してください。
    </p>
    <button class="compass-button"
      onclick="startCompass()">
      コンパスを開始
    </button>
  </div>
</section>

<!-- DICTIONARY -->
<section id="dictionary" class="page">
  <h2>📚 KAMANYA DICTIONARY</h2>
  <div class="card">
    <p>カマニャー語の辞書機能は準備中です。</p>
  </div>
</section>

<!-- SETTINGS -->
<section id="settings" class="page">
  <h2>⚙ SETTINGS</h2>
  <div class="card">
    <label for="language">言語 / Language / 语言</label>
    <select id="language">
      <option>日本語</option>
      <option>English</option>
      <option>中文</option>
    </select>
  </div>
</section>

</main>

<footer>HOA TO LAM AI · 2027</footer>

<script>

// ページ切り替え
function showPage(pageId) {
  document.querySelectorAll('.page').forEach(page => {
    page.classList.remove('active');
  });
  document.getElementById(pageId).classList.add('active');
}

// 聖典PDF
function loadScripture() {
  const language =
    document.getElementById('scriptureLanguage').value;

  const chapter =
    document.getElementById('chapter').value;

  const pdfFiles = {
    "ja": "HOA_DONG_.pdf",
    "en": "HOA_DONG_EN.pdf",
    "zh-CN": "HOA_DONG_ZH_CN.pdf",
    "zh-TW": "HOA_DONG_ZH_TW.pdf"
  };

  const pdf = pdfFiles[language];

  document.getElementById('scriptureText').innerHTML = `
    <h3>HOA DONG — 第${chapter}巻</h3>
    <iframe src="${pdf}" title="HOA DONG PDF"></iframe>
    <p><a href="${pdf}" target="_blank">
      聖典PDFを別画面で開く
    </a></p>
  `;
}

// 聖地の座標
const sacredLatitude = 35.363089;
const sacredLongitude = 139.456934;

let targetBearing = null;
let currentHeading = null;
let sensorStarted = false;

// 角度を0〜360度に整える
function normalizeAngle(angle) {
  return (angle + 360) % 360;
}

// 2地点間の方位角
function calculateBearing(lat1, lon1, lat2, lon2) {
  const rad = Math.PI / 180;
  const p1 = lat1 * rad;
  const p2 = lat2 * rad;
  const deltaLon = (lon2 - lon1) * rad;

  const y = Math.sin(deltaLon) * Math.cos(p2);

  const x =
    Math.cos(p1) * Math.sin(p2) -
    Math.sin(p1) * Math.cos(p2) * Math.cos(deltaLon);

  return normalizeAngle(
    Math.atan2(y, x) / rad
  );
}

// 距離を計算（km）
function calculateDistance(lat1, lon1, lat2, lon2) {
  const rad = Math.PI / 180;
  const dLat = (lat2 - lat1) * rad;
  const dLon = (lon2 - lon1) * rad;

  const a =
    Math.sin(dLat / 2) ** 2 +
    Math.cos(lat1 * rad) *
    Math.cos(lat2 * rad) *
    Math.sin(dLon / 2) ** 2;

  return 6371 * 2 *
    Math.atan2(Math.sqrt(a), Math.sqrt(1 - a));
}

// コンパス表示
function updateCompass() {
  ['Home', 'Dua'].forEach(name => {
    const needle = document.getElementById('needle' + name);
    const status = document.getElementById('status' + name);

    if (!needle || !status) return;

    if (targetBearing === null) return;

    if (currentHeading === null) {
      status.textContent =
        '聖地の方位角：' +
        Math.round(targetBearing) +
        '° ／ 方位センサーを待っています。';
      return;
    }

    const relativeDirection =
      normalizeAngle(targetBearing - currentHeading);

    needle.style.transform =
      'translate(-50%, -50%) rotate(' +
      relativeDirection + 'deg)';

    status.textContent =
      '聖地の方位角：' +
      Math.round(targetBearing) +
      '° ／ 端末の向き：' +
      Math.round(currentHeading) + '°';
  });
}

// 方位センサーの値から端末の向きを計算
function handleOrientation(event) {

  // iOSなどの専用コンパス値
  if (
    event.webkitCompassHeading !== undefined &&
    event.webkitCompassHeading !== null
  ) {
    currentHeading = normalizeAngle(
      event.webkitCompassHeading
    );
    updateCompass();
    return;
  }

  // 真北基準の値だけを使う
  if (
    event.absolute !== true ||
    event.alpha === null ||
    event.beta === null ||
    event.gamma === null
  ) {
    return;
  }

  const rad = Math.PI / 180;

  const alpha = event.alpha * rad;
  const beta = event.beta * rad;
  const gamma = event.gamma * rad;

  let heading;

  // 水平に持っている場合
  if (
    Math.abs(event.beta) < 5 &&
    Math.abs(event.gamma) < 5
  ) {
    heading = 360 - event.alpha;
  } else {
    // 縦に持っている場合も考慮した計算
    const vx =
      -Math.cos(alpha) * Math.sin(gamma)
      -Math.sin(alpha) * Math.sin(beta) *
       Math.cos(gamma);

    const vy =
      -Math.sin(alpha) * Math.sin(gamma)
      +Math.cos(alpha) * Math.sin(beta) *
       Math.cos(gamma);

    heading = Math.atan2(vx, vy) / rad;
  }

  currentHeading = normalizeAngle(heading);
  updateCompass();
}

// コンパス開始
async function startCompass() {

  const statusHome = document.getElementById('statusHome');
  const statusDua = document.getElementById('statusDua');

  statusHome.textContent = '現在地を取得しています...';
  statusDua.textContent = '現在地を取得しています...';

  if (!navigator.geolocation) {
    statusHome.textContent = '位置情報に対応していません。';
    statusDua.textContent = '位置情報に対応していません。';
    return;
  }

  // センサーの許可
  if (!sensorStarted) {
    if (
      typeof DeviceOrientationEvent !== 'undefined' &&
      typeof DeviceOrientationEvent.requestPermission === 'function'
    ) {
      try {
        const permission =
          await DeviceOrientationEvent.requestPermission();

        if (permission !== 'granted') {
          statusHome.textContent =
            '方位センサーの許可が必要です。';
          statusDua.textContent =
            '方位センサーの許可が必要です。';
          return;
        }
      } catch (error) {
        statusHome.textContent =
          '方位センサーを開始できませんでした。';
        statusDua.textContent =
          '方位センサーを開始できませんでした。';
        return;
      }
    }

    window.addEventListener(
      'deviceorientation',
      handleOrientation,
      true
    );

    sensorStarted = true;
  }

  // 現在地の取得
  navigator.geolocation.getCurrentPosition(
    function(position) {
      const lat = position.coords.latitude;
      const lon = position.coords.longitude;

      targetBearing = calculateBearing(
        lat,
        lon,
        sacredLatitude,
        sacredLongitude
      );

      const distance = calculateDistance(
        lat,
        lon,
        sacredLatitude,
        sacredLongitude
      );

      const message =
        '聖地まで約' + distance.toFixed(2) +
        ' km ／ 方位角 ' +
        Math.round(targetBearing) + '°';

      statusHome.textContent = message;
      statusDua.textContent = message;

      updateCompass();
    },

    function(error) {
      let message = '現在地を取得できませんでした。';

      if (error.code === 1) {
        message = '位置情報の使用を許可してください。';
      } else if (error.code === 2) {
        message = '現在地を確認できませんでした。';
      } else if (error.code === 3) {
        message = '位置情報の取得がタイムアウトしました。';
      }

      statusHome.textContent = message;
      statusDua.textContent = message;
    },

    {
      enableHighAccuracy: true,
      timeout: 20000,
      maximumAge: 0
    }
  );
}

</script>

</body>
</html>
