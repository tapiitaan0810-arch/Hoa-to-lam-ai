# Hoa-to-lam-ai
HOA TO LAM AI Web App

<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>HOA TO LAM AI</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#f5f0e5;color:#26382f;font-family:Arial,sans-serif}
header{background:#174b3b;color:white;text-align:center;padding:35px 15px}
header h1{letter-spacing:2px}
header p{color:#e8d8b5}
main{max-width:650px;margin:auto;padding:20px}
select{padding:10px;border-radius:8px}
.card{background:white;border:1px solid #e2d7c3;border-radius:14px;padding:20px;margin:15px 0}
.card h2{color:#174b3b;margin-top:0}
footer{text-align:center;padding:25px;color:#68766d}
</style>
</head>
<body>
<header>
<h1>HOA TO LAM AI</h1>
<p>PEACE · WISDOM · FAITH</p>
</header>
<main>
<label for="lang">Language / 言語 / 语言</label>
<select id="lang" onchange="changeLang()">
<option value="ja">日本語</option>
<option value="en">English</option>
<option value="zh">中文</option>
</select>
<h2 id="welcome">ホアトラム教へようこそ</h2>
<div class="card">
<h2>HOA DONG</h2>

<p id="book">聖典を読む</p>

<label for="scriptureLanguage">聖典の言語</label>

<select id="scriptureLanguage" onchange="changeScriptureLanguage()">
  <option value="ja">日本語</option>
  <option value="en">English</option>
  <option value="zh-CN">简体中文</option>
  <option value="zh-TW">繁體中文</option>
</select>

<iframe
  id="scriptureFrame"
  src="HOA_DONG_.pdf"
  width="100%"
  height="600"
  style="border:none; border-radius:12px;">
</iframe>

<p>
  <a id="scriptureLink"
     href="HOA_DONG_.pdf"
     target="_blank">
    聖典PDFを別画面で開く
  </a>
</p>


<select id="scriptureLanguage" onchange="changeScriptureLanguage()">
  <option value="ja">日本語</option>
  <option value="en">English</option>
  <option value="zh-CN">简体中文</option>
  <option value="zh-TW">繁體中文</option>
</select>

<iframe
  id="scriptureFrame"
  src="HOA_DONG_.pdf"
  width="100%"
  height="600"
  style="border:none; border-radius:12px;">
</iframe>

<p>
  <a id="scriptureLink" href="HOA_DONG_.pdf" target="_blank">
    聖典PDFを別画面で開く
  </a>
</p>
</div>
<div class="card">
<h2>🤖 AI CHAT</h2>
<p id="ai">HOA DONGだけを根拠に回答する機能です。聖典データの登録後に利用できます。</p>
</div>
<div class="card">
<h2>🤲 ZUA</h2>
<p id="prayer">お祈りのセクション</p>
</div>
<div class="card">
<h2>📚 KAMANYA DICTIONARY</h2>
<p id="dict">カマニャー語の辞書</p>
</div>
<div class="card">
<h2>⚙ SETTINGS</h2>
<p id="setting">アプリの設定</p>
</div>
</main>
<footer>HOA TO LAM AI · 2026</footer>
<script>
const translations={
ja:["ホアトラム教へようこそ","聖典を読む","HOA DONGだけを根拠に回答する機能です。聖典データの登録後に利用できます。","お祈りのセクション","カマニャー語の辞書","アプリの設定"],
en:["Welcome to HOA TO LAM","Read the scripture","Answers will be based only on HOA DONG. Add scripture text to enable this feature.","Prayer section","Kamanya dictionary","App settings"],
zh:["欢迎来到 HOA TO LAM","阅读圣典","回答只依据 HOA DONG。添加圣典内容后即可使用此功能。","祈祷区","卡马尼亚语词典","应用设置"]
};
function changeLang(){
const t=translations[document.getElementById("lang").value];
["welcome","book","ai","prayer","dict","setting"].forEach((id,i)=>{
document.getElementById(id).textContent=t[i];
});
}
</script>

<style>
.compass-card {
  background: #174b3b;
  color: #f5e8c5;
  border-radius: 18px;
  padding: 22px;
  margin: 18px 0;
  text-align: center;
}
.compass-face {
  width: 190px;
  height: 190px;
  margin: 20px auto;
  border: 3px solid #c9a85c;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  background: radial-gradient(circle,#28634d,#10392e);
  position: relative;
}
.compass-needle {
  font-size: 95px;
  color: #e4c16b;
  transform: rotate(0deg);
  transition: transform .2s;
}
.compass-button {
  background: #c9a85c;
  color: #173c30;
  margin: 5px;
  font-weight: bold;
}
.compass-status {
  font-size: 14px;
  line-height: 1.7;
}
</style>

<section class="compass-card">
  <h2 style="color:#f5e8c5">🧭 Sacred Place Compass</h2>
  <p>HOA TO LAM · 聖地コンパス</p>

  <div class="compass-face">
    <div id="holyNeedle" class="compass-needle">▲</div>
  </div>

  <p id="holyDirection">方角：未測定</p>
  <p id="holyDistance">距離：未測定</p>
  <p id="holyStatus" class="compass-status">
    位置情報と方位センサーを許可してください。
  </p>

  <button class="compass-button" onclick="startHolyCompass()">
    コンパスを開始
  </button>
</section>

<script>
const holyLat = 35.3631153;
const holyLon = 139.4574304;

let holyBearing = null;
let holyHeading = null;

function compassDirection(deg) {
  const names = ["北","北東","東","南東","南","南西","西","北西"];
  return names[Math.round(deg / 45) % 8];
}

function updateHolyCompass() {
  if (holyBearing === null || holyHeading === null) return;

  const rotation = (holyBearing - holyHeading + 360) % 360;

  document.getElementById("holyNeedle").style.transform =
    "rotate(" + rotation + "deg)";

  document.getElementById("holyDirection").textContent =
    "聖地の方角：" + compassDirection(holyBearing) +
    "（" + Math.round(holyBearing) + "°）";
}

function calculateHolyBearing(lat, lon) {
  const toRad = x => x * Math.PI / 180;
  const toDeg = x => x * 180 / Math.PI;

  const p1 = toRad(lat);
  const p2 = toRad(holyLat);
  const dl = toRad(holyLon - lon);

  const y = Math.sin(dl) * Math.cos(p2);
  const x = Math.cos(p1) * Math.sin(p2) -
    Math.sin(p1) * Math.cos(p2) * Math.cos(dl);

  holyBearing = (toDeg(Math.atan2(y, x)) + 360) % 360;
}

function startHolyCompass() {
  if (!navigator.geolocation) {
    document.getElementById("holyStatus").textContent =
      "このブラウザは位置情報に対応していません。";
    return;
  }

  document.getElementById("holyStatus").textContent =
    "現在地を取得しています...";

  navigator.geolocation.getCurrentPosition(position => {
    const lat = position.coords.latitude;
    const lon = position.coords.longitude;

    calculateHolyBearing(lat, lon);

    const R = 6371;
    const toRad = x => x * Math.PI / 180;
    const dLat = toRad(holyLat - lat);
    const dLon = toRad(holyLon - lon);

    const a = Math.sin(dLat/2)**2 +
      Math.cos(toRad(lat))*Math.cos(toRad(holyLat))*
      Math.sin(dLon/2)**2;

    const distance = 2 * R * Math.atan2(
      Math.sqrt(a), Math.sqrt(1-a)
    );

    document.getElementById("holyDistance").textContent =
      "聖地まで：約" + Math.round(distance * 10) / 10 + " km";

    document.getElementById("holyStatus").textContent =
      "現在地を取得しました。スマホの方位センサーを確認します。";

    updateHolyCompass();
  }, error => {
    document.getElementById("holyStatus").textContent =
      "位置情報を取得できません。ブラウザの位置情報許可を確認してください。";
  }, {enableHighAccuracy:true, timeout:15000});

  if (typeof DeviceOrientationEvent !== "undefined" &&
      typeof DeviceOrientationEvent.requestPermission === "function") {
    DeviceOrientationEvent.requestPermission().then(permission => {
      if (permission === "granted") {
        window.addEventListener("deviceorientation", handleHolyOrientation);
      } else {
        document.getElementById("holyStatus").textContent =
          "方位センサーの使用が許可されていません。";
      }
    }).catch(() => {});
  } else {
    window.addEventListener("deviceorientationabsolute",
      handleHolyOrientation, true);
    window.addEventListener("deviceorientation",
      handleHolyOrientation, true);
  }
}

function handleHolyOrientation(event) {
  let heading = null;

  if (typeof event.webkitCompassHeading === "number") {
    heading = event.webkitCompassHeading;
  } else if (event.absolute && typeof event.alpha === "number") {
    heading = (360 - event.alpha) % 360;
  }

  if (heading !== null) {
    holyHeading = heading;
    updateHolyCompass();
  }
}
<Script>
function changeScriptureLanguage() {
  const language = document.getElementById("scriptureLanguage").value;

  const pdfFiles = {
    "ja": "HOA_DONG_.pdf",
    "en": "HOA_DONG_EN.pdf",
    "zh-CN": "HOA_DONG_ZH_CN.pdf",
    "zh-TW": "HOA_DONG_ZH_TW.pdf"
  };

  const pdf = pdfFiles[language];

  document.getElementById("scriptureFrame").src = pdf;
  document.getElementById("scriptureLink").href = pdf;
}
</script>

<script>
function changeScriptureLanguage() {
  const language =
    document.getElementById("scriptureLanguage").value;

  const pdfFiles = {
    "ja": "HOA_DONG_.pdf",
    "en": "HOA_DONG_EN.pdf",
    "zh-CN": "HOA_DONG_ZH_CN.pdf",
    "zh-TW": "HOA_DONG_ZH_TW.pdf"
  };

  const pdf = pdfFiles[language];

  document.getElementById("scriptureFrame").src = pdf;
  document.getElementById("scriptureLink").href = pdf;
}
</script>

<script>
function changeScriptureLanguage() {
  const language =
    document.getElementById("scriptureLanguage").value;

  const pdfFiles = {
    "ja": "HOA_DONG_.pdf",
    "en": "HOA_DONG_EN.pdf",
    "zh-CN": "HOA_DONG_ZH_CN.pdf",
    "zh-TW": "HOA_DONG_ZH_TW.pdf"
  };

  const pdf = pdfFiles[language];

  document.getElementById("scriptureFrame").src = pdf;
  document.getElementById("scriptureLink").href = pdf;
}
</script> 
</script>

<script>
function changeScriptureLanguage() {
  const language =
    document.getElementById("scriptureLanguage").value;

  const pdfFiles = {
    "ja": "HOA_DONG_.pdf",
    "en": "HOA_DONG_EN.pdf",
    "zh-CN": "HOA_DONG_ZH_CN.pdf",
    "zh-TW": "HOA_DONG_ZH_TW.pdf"
  };

  const pdf = pdfFiles[language];

  document.getElementById("scriptureFrame").src = pdf;
  document.getElementById("scriptureLink").href = pdf;
}
</script>

</body>
</html>
</body>
</html>
