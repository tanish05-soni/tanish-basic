# tanish-basic<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Neon Highway Racer</title>
<style>
*{box-sizing:border-box}
html,body{margin:0;height:100%;overflow:hidden;font-family:Arial,sans-serif;background:#090b12;color:#fff}
body{display:flex;align-items:center;justify-content:center}
#game{position:relative;width:min(100vw,900px);height:100vh;max-height:760px;overflow:hidden;background:linear-gradient(#172033 0 30%,#193a24 30%);box-shadow:0 0 45px #000}
.sky{position:absolute;inset:0 0 70%;background:linear-gradient(#081225,#254b72 72%,#d38a59)}
.sun{position:absolute;width:110px;height:110px;border-radius:50%;background:#ffd36b;left:50%;top:18%;transform:translateX(-50%);box-shadow:0 0 50px #ffb347}
.city{position:absolute;bottom:70%;left:0;width:100%;height:130px;background:repeating-linear-gradient(90deg,#101725 0 55px,#1b2434 55px 100px,#0e1521 100px 145px);clip-path:polygon(0 35%,8% 35%,8% 15%,15% 15%,15% 42%,22% 42%,22% 5%,30% 5%,30% 30%,39% 30%,39% 12%,47% 12%,47% 40%,55% 40%,55% 0,64% 0,64% 25%,73% 25%,73% 8%,81% 8%,81% 38%,90% 38%,90% 18%,100% 18%,100% 100%,0 100%)}
.road{position:absolute;left:50%;top:28%;width:72%;height:82%;transform:translateX(-50%);background:#30343b;clip-path:polygon(32% 0,68% 0,100% 100%,0 100%);border-left:8px solid #d8d8d8;border-right:8px solid #d8d8d8}
.road:before,.road:after{content:"";position:absolute;top:-10%;height:125%;width:10px;background:repeating-linear-gradient(to bottom,#fff 0 70px,transparent 70px 140px);animation:dash .55s linear infinite}
.road:before{left:33%}.road:after{right:33%}
@keyframes dash{to{transform:translateY(140px)}}
.grass{position:absolute;left:0;right:0;bottom:0;height:72%;background:repeating-linear-gradient(135deg,#20562d 0 9px,#1b4b27 9px 18px);z-index:-1}
.car{position:absolute;width:62px;height:105px;border-radius:16px 16px 10px 10px;background:linear-gradient(90deg,#b9001d,#ff3147,#9c0018);border:3px solid #ff8a96;box-shadow:0 8px 18px #000;z-index:5}
.car:before{content:"";position:absolute;left:10px;right:10px;top:13px;height:30px;border-radius:9px;background:linear-gradient(135deg,#bcecff,#29485e);border:2px solid #111}
.car:after{content:"";position:absolute;left:5px;right:5px;bottom:10px;height:8px;background:linear-gradient(90deg,#111 0 20%,transparent 20% 80%,#111 80%);border-radius:3px}
.player{bottom:32px;left:50%;transform:translateX(-50%)}
.enemy{background:linear-gradient(90deg,#0875db,#37b7ff,#0750a4);border-color:#a8e5ff}
.enemy:before{background:linear-gradient(135deg,#d8f7ff,#33566c)}
.hud{position:absolute;z-index:10;top:15px;left:15px;right:15px;display:flex;justify-content:space-between;gap:10px;pointer-events:none}
.panel{background:#07101dcc;border:1px solid #6ddcff88;border-radius:12px;padding:9px 13px;backdrop-filter:blur(6px);font-weight:bold}
#message{position:absolute;z-index:20;inset:0;display:flex;align-items:center;justify-content:center;text-align:center;background:#02050acc}
.card{padding:28px;border:1px solid #70ddff88;border-radius:20px;background:#0b1324ee;box-shadow:0 0 40px #00c8ff22;max-width:430px}
h1{margin:0 0 8px;font-size:40px;color:#65e5ff;text-shadow:0 0 16px #00bfff}
button{border:0;border-radius:12px;padding:12px 24px;background:#23c8ff;color:#04111a;font-weight:800;cursor:pointer;font-size:16px}
.controls{position:absolute;bottom:12px;left:12px;right:12px;z-index:15;display:flex;justify-content:space-between;pointer-events:none}
.controls button{pointer-events:auto;opacity:.75;width:80px;height:55px;background:#081524cc;color:#fff;border:1px solid #8deaff}
@media(min-width:700px){.controls{display:none}}
</style>
</head>
<body>
<div id="game">
  <div class="sky"></div><div class="sun"></div><div class="city"></div><div class="grass"></div><div class="road"></div>
  <div class="hud">
    <div class="panel">🏁 Score: <span id="score">0</span></div>
    <div class="panel">🚗 Speed: <span id="speed">1</span></div>
    <div class="panel">❤️ <span id="lives">3</span></div>
  </div>
  <div id="player" class="car player"></div>
  <div id="enemy" class="car enemy"></div>
  <div class="controls"><button id="left">◀</button><button id="right">▶</button></div>
  <div id="message">
    <div class="card">
      <h1>NEON RACER</h1>
      <p>Use <b>← →</b> or <b>A / D</b> to dodge traffic.</p>
      <p>Survive as long as possible and beat your high score!</p>
      <button id="start">START RACE</button>
    </div>
  </div>
</div>
<script>
const game=document.getElementById('game'), player=document.getElementById('player'), enemy=document.getElementById('enemy');
const scoreEl=document.getElementById('score'), speedEl=document.getElementById('speed'), livesEl=document.getElementById('lives'), msg=document.getElementById('message');
let running=false, score=0, lives=3, px=50, ey=-120, ex=50, last=0, spawn=0, speed=220;
const lanes=[32,50,68];
function resetEnemy(){ ex=lanes[Math.floor(Math.random()*lanes.length)]; ey=-120; enemy.style.left=ex+'%'; }
function start(){running=true;score=0;lives=3;speed=220;px=50;ey=-120;msg.style.display='none';player.style.left=px+'%';resetEnemy();last=performance.now();requestAnimationFrame(loop)}
function end(){running=false;msg.style.display='flex';msg.querySelector('h1').textContent='RACE OVER';msg.querySelector('p').innerHTML='Final score: <b>'+score+'</b><br>Press START to race again.';document.getElementById('start').textContent='RESTART'}
function move(dir){if(!running)return;px=Math.max(27,Math.min(73,px+dir*5));player.style.left=px+'%'}
document.addEventListener('keydown',e=>{if(e.key==='ArrowLeft'||e.key.toLowerCase()==='a')move(-1);if(e.key==='ArrowRight'||e.key.toLowerCase()==='d')move(1);if(e.key===' '&&!running)start()});
document.getElementById('left').onpointerdown=()=>move(-1);document.getElementById('right').onpointerdown=()=>move(1);document.getElementById('start').onclick=start;
function hit(){const p=player.getBoundingClientRect(), e=enemy.getBoundingClientRect();return p.left<e.right-8&&p.right>e.left+8&&p.top<e.bottom-8&&p.bottom>e.top+8}
function loop(t){
 if(!running)return;
 const dt=Math.min(.03,(t-last)/1000);last=t;ey+=speed*dt;enemy.style.top=ey+'px';
 if(hit()){lives--;livesEl.textContent=lives;resetEnemy();if(lives<=0){end();return}}
 if(ey>game.clientHeight){score+=10;scoreEl.textContent=score;speed=Math.min(520,220+score*2);speedEl.textContent=Math.round(speed/220*100)/100;resetEnemy()}
 requestAnimationFrame(loop)
}
resetEnemy();
</script>
</body>
</html>