<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>AyahDaily – Qur’an App</title>
<link href="https://fonts.googleapis.com/css2?family=Amiri&family=Poppins:wght@300;400;600&display=swap" rel="stylesheet">
<style>
body {
  margin: 0;
  font-family: 'Poppins', sans-serif;
  background: linear-gradient(180deg, #0f3d2e, #081f17);
  color: white;
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100vh;
}
.app {
  width: 360px;
  background: #0b2e23;
  border-radius: 20px;
  padding: 15px;
  box-shadow: 0 10px 30px rgba(0,0,0,0.4);
}
.header {
  text-align: center;
  margin-bottom: 10px;
}
.header h1 { color: #f5d58c; margin: 5px 0; }
.screen { display: none; }
.screen.active { display: block; }
.card {
  background: #134d3a;
  border-radius: 15px;
  padding: 15px;
  margin-bottom: 15px;
}
.arabic { font-family: 'Amiri', serif; font-size: 26px; text-align: right; line-height: 1.8; }
.translation { font-size: 14px; margin-top: 10px; }
.ref { font-size: 12px; color: #a9d6c5; text-align: right; margin-top: 5px; }
.buttons { display: flex; gap: 10px; }
button { flex: 1; padding: 10px; border-radius: 12px; border: none; font-weight: 500; cursor: pointer; }
.save { background: #f5d58c; color: #0b2e23; }
.audio { background: transparent; border: 1px solid #f5d58c; color: #f5d58c; }
.nav { display: flex; justify-content: space-around; margin-top: 10px; }
.nav button { background: none; border: none; color: #cfe8dc; font-size: 12px; }
</style>
</head>
<body>
<div class="app">
  <div class="header">
    <h1>AyahDaily</h1>
    <p style="font-size:12px;color:#cfe8dc;">One Ayah. Every Day.</p>
  </div>

  <!-- HOME -->
  <div id="home" class="screen active">
    <div class="card">
      <div class="arabic" id="arabic"></div>
      <div class="translation" id="translation"></div>
      <div class="ref" id="ref"></div>
    </div>
    <div class="buttons">
      <button class="save" onclick="saveAyah()">❤️ Save</button>
      <button class="audio" onclick="playAudio()">🔊 Listen</button>
    </div>
  </div>

  <!-- SAVED -->
  <div id="saved" class="screen">
    <div class="card">
      <h3>Saved Ayahs</h3>
      <ul id="savedList" style="font-size:13px;"></ul>
    </div>
  </div>

  <!-- SETTINGS -->
  <div id="settings" class="screen">
    <div class="card">
      <h3>Settings</h3>
      <p style="font-size:13px;">Notifications, language & kids mode coming soon.</p>
    </div>
  </div>

  <!-- NAV -->
  <div class="nav">
    <button onclick="showScreen('home')">🏠 Home</button>
    <button onclick="showScreen('saved')">⭐ Saved</button>
    <button onclick="showScreen('settings')">⚙️ Settings</button>
  </div>
</div>

<audio id="audio"></audio>

<script>
const ayahs = [
 {ar:"إِنَّ مَعَ ٱلْعُسْرِ يُسْرًا",en:"Indeed, with hardship comes ease.",ref:"Ash-Sharh 94:6",audio:"https://cdn.islamic.network/quran/audio/128/ar.alafasy/94.mp3"},
 {ar:"فَاذْكُرُونِي أَذْكُرْكُمْ",en:"Remember Me; I will remember you.",ref:"Al-Baqarah 2:152",audio:"https://cdn.islamic.network/quran/audio/128/ar.alafasy/152.mp3"}
];
const index = new Date().getDate() % ayahs.length;
const ayah = ayahs[index];
document.getElementById("arabic").innerText = ayah.ar;
document.getElementById("translation").innerText = ayah.en;
document.getElementById("ref").innerText = ayah.ref;
document.getElementById("audio").src = ayah.audio;

function playAudio() { document.getElementById("audio").play(); }

function saveAyah() {
  let saved = JSON.parse(localStorage.getItem("saved")) || [];
  saved.push(ayah.en);
  localStorage.setItem("saved", JSON.stringify(saved));
  alert("Ayah saved 🤍");
}

function showScreen(id) {
  document.querySelectorAll(".screen").forEach(s=>s.classList.remove("active"));
  document.getElementById(id).classList.add("active");
  if(id==="saved"){
    let list = document.getElementById("savedList");
    list.innerHTML="";
    let saved = JSON.parse(localStorage.getItem("saved")) || [];
    saved.forEach(a=>{ let li=document.createElement("li"); li.innerText=a; list.appendChild(li); });
  }
}
</script>
</body>
</html>
