# <!doctype html>
<html lang="tr">
<head>
<meta charset="utf-8"/>
<meta name="viewport" content="width=device-width,initial-scale=1"/>
<title>Kibrit Challenge</title>

<style>
body{
margin:0;
font-family:system-ui;
background:#0f1115;
color:#fff;
overflow:hidden;
}

#hud{
position:fixed;
top:10px;
left:10px;
right:10px;
display:flex;
justify-content:space-between;
flex-wrap:wrap;
gap:6px;
font-size:13px;
z-index:10;
}

.pill{
background:rgba(255,255,255,0.08);
padding:6px 10px;
border-radius:12px;
}

#game{
position:relative;
width:100vw;
height:100vh;
}

.match{
width:28px;
height:75px;
background:linear-gradient(180deg,#ff4d4d,#a60000);
border-radius:6px;
position:absolute;
touch-action:none;
}

#menu{
position:fixed;
bottom:10px;
left:10px;
right:10px;
display:flex;
gap:10px;
z-index:20;
}

button{
flex:1;
padding:10px;
border-radius:12px;
border:none;
background:#2a2f3a;
color:white;
}
</style>
</head>

<body>

<div id="hud">
<div class="pill" id="score">Skor: 0</div>
<div class="pill" id="time">45</div>
<div class="pill" id="coins">Coin: 0</div>
<div class="pill" id="streak">🔥0</div>
</div>

<div id="game"></div>

<div id="menu">
<button onclick="reward()">💰 Reklam İzle</button>
<button onclick="restart()">🔄 Tekrar</button>
</div>

<script>

// ===== STATE =====
let score = 0;
let coins = parseInt(localStorage.getItem("coins")||0);
let streak = parseInt(localStorage.getItem("streak")||0);
let time = 45;

let daily = JSON.parse(localStorage.getItem("daily")||"null");

// ===== DAILY =====
function today(){
return new Date().toISOString().split("T")[0];
}

function initDaily(){
if(!daily || daily.date !== today()){
daily = {
date: today(),
progress: 0,
target: 15,
reward: 250,
done:false
};
streak++;
}
}
initDaily();

// ===== SAVE =====
function save(){
localStorage.setItem("coins",coins);
localStorage.setItem("streak",streak);
localStorage.setItem("daily",JSON.stringify(daily));
}

// ===== UI =====
function updateUI(){
document.getElementById("score").innerText="Skor: "+score;
document.getElementById("coins").innerText="Coin: "+coins;
document.getElementById("streak").innerText="🔥"+streak;
}

// ===== SPAWN =====
const game = document.getElementById("game");

function spawn(){
const m = document.createElement("div");
m.className="match";

m.style.left = Math.random()*window.innerWidth+"px";
m.style.top = (80 + Math.random()*(window.innerHeight-100))+"px";

m.onpointerdown = () => {

score++;
coins++;
daily.progress++;

if(daily.progress >= daily.target && !daily.done){
daily.done = true;
coins += daily.reward;
alert("🎁 Günlük görev tamamlandı! +" + daily.reward);
}

save();
updateUI();

m.remove();
spawn();
};

game.appendChild(m);
}

// ===== TIMER =====
let timer = setInterval(()=>{
time--;
document.getElementById("time").innerText=time;

if(time <= 0){
clearInterval(timer);
alert("⏱️ Süre bitti! Skor: "+score);
restart();
}
},1000);

// ===== ACTIONS =====
function restart(){
location.reload();
}

function reward(){
coins += 50;
save();
updateUI();
alert("+50 coin kazandın!");
}

// ===== INIT =====
for(let i=0;i<6;i++) spawn();
updateUI();

</script>

</body>
</html>
