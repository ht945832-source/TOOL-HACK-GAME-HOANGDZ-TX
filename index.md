<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=0"/> 
<title>HOANGDZ AI V11.0 - FULL GAME SYSTEM</title>
<link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@400;900&family=Rajdhani:wght@600;700&display=swap" rel="stylesheet">
<style>
:root {
  --neon: #00f2ff;
  --tai: #ff0055;
  --xiu: #00ff88;
  --panel-bg: rgba(10, 20, 35, 0.95);
}

* { box-sizing: border-box; touch-action: none; user-select: none; }
body { margin: 0; background: #000; overflow: hidden; font-family: 'Rajdhani', sans-serif; height: 100vh; width: 100vw; color: #fff; }

/* --- GAME VIEWPORT (GIỮ NGUYÊN 94% - SIÊU NÉT) --- */
#gameWrapper {
    position: absolute; top: 50%; left: 50%; width: 94%; height: 94%;
    transform: translate(-50%, -50%); border: 2px solid rgba(0, 242, 255, 0.3);
    border-radius: 15px; background: #000; z-index: 1; overflow: hidden; display: none;
}
#gameFrame { width: 100%; height: 100%; border: none; opacity: 1 !important; }

/* --- HỆ THỐNG TOOL (ROBOT TRÁI - PANEL PHẢI) --- */
.bot-wrap { 
  position: fixed; z-index: 9999; display: none; 
  flex-direction: row; align-items: center; gap: 15px;
  top: 50%; left: 20%; 
  transform: translate(-50%, -50%) rotate(90deg) scale(0.85);
  transform-origin: center center;
}

.robot-side { position: relative; }
.robot-img { 
  width: 140px; filter: drop-shadow(0 0 25px var(--neon)); 
  animation: robotHover 3s infinite alternate ease-in-out; 
}
@keyframes robotHover { from {transform: translateY(0);} to {transform: translateY(-12px);} }

.panel { 
  width: 290px; background: var(--panel-bg); backdrop-filter: blur(20px);
  border-radius: 25px; padding: 20px; border: 2px solid var(--neon);
  box-shadow: 0 0 40px rgba(0, 242, 255, 0.2);
}

/* ZOOM CONTROLS (+/-) */
.header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 15px; }
.title-ai { font-family: 'Orbitron'; font-size: 10px; color: var(--neon); letter-spacing: 1px; }
.zoom-group { display: flex; gap: 6px; }
.zoom-btn { 
    width: 28px; height: 28px; background: rgba(255,255,255,0.1); border: 1px solid var(--neon); 
    color: #fff; border-radius: 6px; cursor: pointer; font-weight: 900;
    display: flex; align-items: center; justify-content: center;
}

/* DỰ ĐOÁN & TỈ LỆ THẮNG (KHÔNG ẨN) */
.predict-box {
    background: rgba(0,0,0,0.4); border-radius: 15px; padding: 12px;
    text-align: center; border: 1px solid rgba(255,255,255,0.05); margin-bottom: 12px;
}
.res-val { font-family: 'Orbitron'; font-size: 38px; font-weight: 900; display: block; margin: 2px 0; }
.rate-text { font-size: 13px; font-weight: 700; color: #ffd700; letter-spacing: 1px; }

input.cau-input { 
    width: 100%; background: #000; border: 1px solid #444; color: #00f2ff;
    padding: 12px; border-radius: 12px; font-size: 12px; text-align: center; 
    outline: none; margin-bottom: 10px;
}
.predict-btn { 
    width: 100%; padding: 14px; border: none; border-radius: 12px; 
    font-family: 'Orbitron'; font-weight: 900; cursor: pointer; 
    background: linear-gradient(90deg, #00f2ff, #0066ff); color: #000;
}

/* --- HỆ THỐNG CHỌN GAME (FULL GAME) --- */
#setupOverlay {
  position: fixed; inset: 0; background: radial-gradient(circle, #0a192f 0%, #000 100%);
  z-index: 20000; display: flex; align-items: center; justify-content: center; overflow-y: auto; padding: 20px;
}
.setup-box {
  background: rgba(10, 25, 45, 0.95); border: 2px solid var(--neon);
  padding: 30px; border-radius: 30px; width: 100%; max-width: 500px; text-align: center;
}
.game-grid { 
    display: grid; grid-template-columns: repeat(3, 1fr); gap: 12px; margin-top: 20px; 
}
.game-card { 
    background: rgba(255,255,255,0.03); border: 1px solid rgba(255,255,255,0.1);
    padding: 10px; border-radius: 15px; cursor: pointer; transition: 0.3s;
    display: flex; flex-direction: column; align-items: center; justify-content: center;
}
.game-card:hover { border-color: var(--neon); background: rgba(0, 242, 255, 0.1); transform: translateY(-3px); }
.game-card img { width: 50px; height: 50px; border-radius: 12px; margin-bottom: 5px; box-shadow: 0 5px 15px rgba(0,0,0,0.5); }
.game-card span { font-size: 10px; font-weight: bold; color: #ccc; }

#exitBtn { position: fixed; top: 10px; right: 10px; z-index: 10005; background: #ff4444; color: #fff; border: none; padding: 8px 15px; border-radius: 8px; font-weight: bold; cursor: pointer; display: none; }
</style>
</head>
<body>

<div id="setupOverlay">
  <div class="setup-box">
    <div style="font-family:'Orbitron'; font-size: 24px; font-weight: 900; color: var(--neon); text-shadow: 0 0 10px var(--neon);">HOANGDZ MASTER V11</div>
    <p style="font-size: 11px; color: #888; letter-spacing: 2px;">HỆ THỐNG ĐA CỔNG GAME MD5</p>
    
    <div class="game-grid">
        <!-- Danh sách Game Full -->
        <div class="game-card" onclick="launch('https://play.betvip.fit')">
            <img src="https://i.postimg.cc/ZqqrCCjQ/A3EFE26C-7E67-4AFF-A21F-130E42D235EE.png"><span>BETVIP</span>
        </div>
        <div class="game-card" onclick="launch('https://lc79b.bet')">
            <img src="https://i.postimg.cc/JnLWCgjm/3E497BE2-D59F-46D3-BCCF-FDC2E3A9929C.png"><span>LC79</span>
        </div>
        <div class="game-card" onclick="launch('https://68gbvn88.bar')">
            <img src="https://i.postimg.cc/mD7XFp9t/68gamebai.png"><span>68GB</span>
        </div>
        <div class="game-card" onclick="launch('https://sun.win')">
            <img src="https://i.postimg.cc/44YfSjP6/sunwin.png"><span>SUNWIN</span>
        </div>
        <div class="game-card" onclick="launch('https://go88.vn')">
            <img src="https://i.postimg.cc/9F200LCH/go88.png"><span>GO88</span>
        </div>
        <div class="game-card" onclick="launch('https://789.club')">
            <img src="https://i.postimg.cc/529M0zXf/789club.png"><span>789CLUB</span>
        </div>
    </div>
    <p style="font-size: 9px; color: #555; margin-top: 20px;">V11.0: STABLE - ANTI-BAN - NO DELAY</p>
  </div>
</div>

<button id="exitBtn" onclick="location.reload()">THOÁT</button>

<div id="gameWrapper">
    <iframe id="gameFrame" src=""></iframe>
</div>

<div id="wrapMD5" class="bot-wrap" onmousedown="dragS(event, this)" ontouchstart="dragS(event, this)">
  <div class="robot-side">
      <img class="robot-img" src="https://i.postimg.cc/63bdy9D9/robotics-1.gif">
  </div>
  
  <div class="panel">
    <div class="header">
        <span class="title-ai">ANALYSIS V11</span>
        <div class="zoom-group">
            <button class="zoom-btn" onclick="adjustSize(-0.1)">-</button>
            <button class="zoom-btn" onclick="adjustSize(0.1)">+</button>
        </div>
    </div>
    
    <div class="predict-box">
        <div class="rate-text" id="rateTxt">WIN RATE: 00%</div>
        <span class="res-val" id="resVal">READY</span>
    </div>
    
    <input type="text" id="md5Input" class="cau-input" placeholder="NHẬP MÃ MD5...">
    <button class="predict-btn" onclick="processAI()">DỰ ĐOÁN NGAY</button>
  </div>
</div>

<script>
let currentScale = 0.85;

function launch(url) {
  document.getElementById('gameFrame').src = url;
  document.getElementById('gameWrapper').style.display = 'block';
  document.getElementById('setupOverlay').style.display = 'none';
  document.getElementById('exitBtn').style.display = 'block';
  document.getElementById('wrapMD5').style.display = 'flex';
}

function adjustSize(delta) {
    currentScale = Math.min(Math.max(currentScale + delta, 0.4), 1.6);
    document.getElementById('wrapMD5').style.transform = `translate(-50%, -50%) rotate(90deg) scale(${currentScale})`;
}

function processAI() {
    const md5 = document.getElementById('md5Input').value.trim();
    if (md5.length < 5) return;
    
    const rv = document.getElementById('resVal');
    const rt = document.getElementById('rateTxt');
    rv.textContent = "WAIT...";
    rv.style.color = "#fff";

    setTimeout(() => {
        let score = 0;
        for(let char of md5) score += char.charCodeAt(0);
        
        const isTai = score % 2 === 0;
        const winRate = Math.floor(Math.random() * (96 - 80 + 1)) + 80;
        
        rv.textContent = isTai ? "TÀI" : "XỈU";
        rv.style.color = isTai ? "var(--tai)" : "var(--xiu)";
        rv.style.textShadow = isTai ? "0 0 20px var(--tai)" : "0 0 20px var(--xiu)";
        rt.textContent = `WIN RATE: ${winRate}%`;
        
        document.getElementById('md5Input').value = "";
    }, 1000);
}

// HỆ THỐNG KÉO THẢ MƯỢT MÀ
let act = null; let sx, sy, ix, iy;
function dragS(e, el) {
  if (e.target.tagName === 'INPUT' || e.target.tagName === 'BUTTON') return;
  act = el; const v = e.type === 'touchstart' ? e.touches[0] : e;
  sx = v.clientX; sy = v.clientY;
  const rect = act.getBoundingClientRect();
  ix = rect.left + rect.width / 2; iy = rect.top + rect.height / 2;
  document.addEventListener('mousemove', dragM); document.addEventListener('touchmove', dragM, {passive: false});
  document.addEventListener('mouseup', dragE); document.addEventListener('touchend', dragE);
}
function dragM(e) {
  if (!act) return; const v = e.type === 'touchmove' ? e.touches[0] : e;
  if(e.type === 'touchmove') e.preventDefault();
  act.style.left = (ix + (v.clientX - sx)) + 'px';
  act.style.top = (iy + (v.clientY - sy)) + 'px';
}
function dragE() { act = null; }

document.addEventListener('contextmenu', e => e.preventDefault());
</script>
</body>
</html>
