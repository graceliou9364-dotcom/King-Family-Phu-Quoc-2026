# King-Family-Phu-Quoc-2026
King-Family-Phu-Quoc-2026-Travel-
<!DOCTYPE html>
<html lang="zh">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>King Family Phu Quoc 2026 官網</title>
<style>
body{margin:0;font-family:Arial,sans-serif;background:#f0f8ff;color:#333;}
header{background:#4a90e2;color:white;text-align:center;padding:30px;}
h1{margin:0;font-size:32px;}
section{padding:20px;max-width:1000px;margin:auto;}
button{padding:12px 25px;background:#4a90e2;color:white;border:none;border-radius:8px;font-size:16px;cursor:pointer;margin:10px;}
button:hover{background:#357ABD;}
.itinerary{display:flex;overflow-x:auto;gap:20px;padding:20px;}
.card{min-width:260px;background:white;border-radius:15px;padding:20px;box-shadow:0 10px 20px rgba(0,0,0,0.1);}
#map{height:400px;margin:20px;border-radius:15px;}
ul{list-style:none;padding:20px;}
li{margin:10px 0;}
#gallery img{width:120px;border-radius:10px;margin:5px;}
.hero{position:relative;height:50vh;overflow:hidden;}
.hero video{position:absolute;width:100%;height:100%;object-fit:cover;}
.overlay{position:absolute;top:50%;left:50%;transform:translate(-50%,-50%);text-align:center;color:white;}
</style>
<link rel="stylesheet" href="https://unpkg.com/leaflet/dist/leaflet.css"/>
</head>
<body>

<header>
<h1>King Family Phu Quoc 2026</h1>
<p>豪華互動旅行官網 🌴</p>
<button id="deployBtn">一鍵生成專屬官網</button>
</header>

<!-- HERO -->
<section class="hero">
<video autoplay muted loop>
<source src="https://cdn.coverr.co/videos/coverr-tropical-beach-1563/1080p.mp4" type="video/mp4">
</video>
<div class="overlay">
<h2>King · Grace · Yuki · Crystal · Apple · Yijun<br>Shirley · Una</h2>
<p>Luxury Family Journey</p>
</div>
</section>

<!-- ITINERARY -->
<h2 style="text-align:center">Travel Itinerary</h2>
<div class="itinerary">
<div class="card"><h3>Day1 Arrival</h3>JX705 TPE → PQC<br>Check-in Regent Phu Quoc<br>Dinner Meo Kitchen<br>Duong Dong Night Market<p style="color:#c9a227;">Approx. 400 TWD per guest</p></div>
<div class="card"><h3>Day2 Resort Day</h3>Resort Yoga & Pool<br>Rice Market Lunch<br>Ocean Club Sunset<p style="color:#c9a227;">Approx. 1000 TWD per guest</p></div>
<div class="card"><h3>Day3 Safari Day</h3>Vinpearl Safari<br>VinWonders Theme Park<br>Grand World Gondola</div>
<div class="card"><h3>Day4 Sunset Town</h3>Sunset Town Photos<br>Hon Thom Cable Car<br>Kiss Bridge Fireworks</div>
<div class="card"><h3>Day5 Relax Day</h3>Beach Morning<br>Ann Seafood Lunch<br>Spa Night</div>
<div class="card"><h3>Day6 Return</h3>Cafe Loca<br>Sea View Lunch<br>JX706 Return Flight</div>
</div>

<!-- MAP -->
<h2 style="text-align:center">Phu Quoc Map</h2>
<div id="map"></div>

<!-- PACKING -->
<h2 style="text-align:center">Packing List</h2>
<ul>
<li><input type="checkbox"> Passport</li>
<li><input type="checkbox"> Flight ticket</li>
<li><input type="checkbox"> Swimwear</li>
<li><input type="checkbox"> Sunscreen</li>
<li><input type="checkbox"> Sunglasses</li>
<li><input type="checkbox"> Hat</li>
</ul>

<!-- GALLERY -->
<h2 style="text-align:center">Travel Album</h2>
<input type="file" id="photoUpload" multiple style="margin:20px">
<div id="gallery"></div>

<audio autoplay loop controls>
<source src="https://cdn.pixabay.com/download/audio/2022/03/15/audio_2a4f42c5e6.mp3">
</audio>

<script src="https://unpkg.com/leaflet/dist/leaflet.js"></script>
<script>
// 一鍵部署按鈕
document.getElementById("deployBtn").onclick = function(){
  alert("✅ 官網生成完成！\n點擊確認打開你的專屬官網");
  window.open("https://你的帳號.github.io/king-family-phuquoc-2026/","_blank");
}

// Map
var map=L.map('map').setView([10.23,103.97],11);
L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png').addTo(map);
L.marker([10.220,103.950]).addTo(map).bindPopup("Regent Phu Quoc");
L.marker([10.233,103.983]).addTo(map).bindPopup("New World Phu Quoc Resort");

// Gallery
document.getElementById("photoUpload").addEventListener("change",function(e){
for(let file of e.target.files){
let reader=new FileReader();
reader.onload=function(event){
let img=document.createElement("img");
img.src=event.target.result;
document.getElementById("gallery").appendChild(img);
}
reader.readAsDataURL(file);
}
});

// Daily outfit & quote + fireworks countdown
const dailyOutfit = {"Day1":"輕便洋裝 + 涼鞋 + 草帽","Day2":"泳衣 + 沙灘鞋 + 太陽眼鏡","Day3":"運動服 + 球鞋 + 帽子","Day4":"洋裝 + 涼鞋 + 太陽眼鏡","Day5":"泳衣 + 涼鞋 + 防曬","Day6":"輕便服 + 球鞋"};
const dailyQuote = {"Day1":"Adventure begins!","Day2":"Collect moments, not things.","Day3":"Explore, discover, enjoy.","Day4":"Sunsets are proof that endings can be beautiful.","Day5":"Relax, refresh, recharge.","Day6":"Every journey leaves a memory."};
const fireworksTime = new Date("2026-03-23T20:30:00");

function getTripDay(){
  const today = new Date();
  const tripStart = new Date("2026-03-20");
  const diffDays = Math.floor((today - tripStart)/(1000*60*60*24)) + 1;
  return "Day" + diffDays;
}

function showDailyTips(){
  const day = getTripDay();
  const outfit = dailyOutfit[day] || "自由穿搭";
  const quote = dailyQuote[day] || "";
  const tipDiv = document.createElement("div");
  tipDiv.style.textAlign="center"; tipDiv.style.margin="20px"; tipDiv.style.fontSize="18px";
  tipDiv.innerHTML=`<p>今日穿搭建議：<b>${outfit}</b></p><p>今日語錄：<i>${quote}</i></p>`;
  document.body.insertBefore(tipDiv, document.body.children[2]);
}

function fireworksCountdown(){
  const now = new Date();
  const diff = fireworksTime - now;
  if(diff > 0 && diff < 3600000){
    const countDownDiv = document.createElement("div");
    countDownDiv.style.position="fixed"; countDownDiv.style.top="10px";
    countDownDiv.style.right="10px"; countDownDiv.style.padding="15px";
    countDownDiv.style.background="rgba(255,69,0,0.9)"; countDownDiv.style.color="white";
    countDownDiv.style.fontWeight="bold"; countDownDiv.style.fontSize="18px";
    countDownDiv.style.borderRadius="10px"; document.body.appendChild(countDownDiv);
    function updateFireworks(){
      const now2 = new Date();
      const diff2 = fireworksTime - now2;
      const minutes = Math.floor(diff2/60000);
      const seconds = Math.floor((diff2%60000)/1000);
      countDownDiv.innerHTML = `🔥 Sunset Town 煙火倒數 ${minutes} 分 ${seconds} 秒`;
      if(diff2 <= 0){ countDownDiv.innerHTML="🎆 煙火時間到!"; clearInterval(fwInterval); }
    }
    updateFireworks();
    const fwInterval = setInterval(updateFireworks,1000);
  }
}

showDailyTips();
fireworksCountdown();
</script>
</body>
</html>
