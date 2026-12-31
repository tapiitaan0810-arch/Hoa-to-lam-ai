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
<h2>📖 HOA DONG</h2>
<p id="book">聖典を読む</p>
</div>
<div class="card">
<h2>🤖 AI CHAT</h2>
<p id="ai">HOA DONGだけを根拠に回答する機能です。聖典データの登録後に利用できます。</p>
</div>
<div class="card">
<h2>🤲 DUA</h2>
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
</body>
</html>
