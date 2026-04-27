# shadow-runner
from flask import Flask

app = Flask(__name__)

@app.route("/")
def home():
    return """
    <!DOCTYPE html>
    <html lang="en">
    <head>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <title>DevSpace Pro: Extreme Arcade</title>
        <style>
            :root {
                --bg: #05070a; --card: #111827; --accent: #38bdf8;
                --snake: #22c55e; --danger: #f43f5e; --text: #f1f5f9;
                --laser: #ff0055; --shield: #00f2ff;
            }
            body { 
                font-family: 'Inter', 'Segoe UI', sans-serif; background: var(--bg); color: var(--text);
                margin: 0; display: flex; flex-direction: column; align-items: center; min-height: 100vh;
            }
            .header { text-align: center; padding: 20px 0; width: 100%; border-bottom: 1px solid #1e293b; background: #000; }
            .container { max-width: 1000px; width: 95%; display: grid; grid-template-columns: repeat(auto-fit, minmax(400px, 1fr)); gap: 25px; padding: 30px 0; }
            .card { background: var(--card); border-radius: 20px; padding: 25px; border: 1px solid #1e293b; box-shadow: 0 20px 50px rgba(0,0,0,0.7); position: relative; }
            
            /* --- CALCULATOR --- */
            #display { width: 100%; height: 70px; background: #000; border: 2px solid #1e293b; color: var(--accent); font-size: 32px; text-align: right; padding: 15px; border-radius: 12px; box-sizing: border-box; margin-bottom: 15px; }
            .btn-grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 10px; }
            .btn { padding: 15px; border: none; border-radius: 10px; font-size: 18px; background: #1e293b; color: white; cursor: pointer; transition: 0.15s; }
            .btn:hover { background: #334155; }
            .op { background: #0c4a6e; color: var(--accent); }
            .eq { background: var(--accent); color: #000; grid-column: span 2; font-weight: bold; }

            /* --- GAME VIEWPORT --- */
            #game-viewport { width: 100%; height: 300px; background: #000; border-radius: 15px; position: relative; overflow: hidden; border: 2px solid #1e293b; }
            #player { width: 32px; height: 32px; background: var(--accent); position: absolute; bottom: 0; left: 60px; border-radius: 6px; box-shadow: 0 0 15px var(--accent); z-index: 20; transition: transform 0.2s; }
            #shield-bubble { position: absolute; width: 54px; height: 54px; border: 3px solid var(--shield); border-radius: 50%; top: -14px; left: -14px; display: none; box-shadow: inset 0 0 15px var(--shield), 0 0 20px var(--shield); animation: pulse 0.5s infinite alternate; }
            @keyframes pulse { from { opacity: 0.5; transform: scale(0.95); } to { opacity: 1; transform: scale(1.05); } }

            .obstacle, .bird, .snake { position: absolute; border-radius: 4px; }
            .obstacle { bottom: 0; background: #64748b; width: 26px; height: 44px; }
            .bird { width: 32px; height: 18px; background: #fbbf24; border-radius: 10px; }
            .snake { width: 22px; height: 50px; background: var(--snake); bottom: -55px; transition: bottom 0.2s cubic-bezier(0.18, 0.89, 0.32, 1.28); }

            #laser-beam { position: absolute; left: 92px; height: 12px; background: white; box-shadow: 0 0 20px 5px var(--laser); width: 0; bottom: 10px; display: none; z-index: 15; border-radius: 10px; }

            /* --- UI BARS --- */
            #ui-panel { position: absolute; top: 15px; left: 15px; z-index: 30; font-family: monospace; font-size: 12px; }
            .bar-wrap { width: 120px; height: 8px; background: #1e293b; border-radius: 4px; margin: 4px 0 8px 0; overflow: hidden; }
            .bar { width: 0%; height: 100%; transition: width 0.2s; }
            #charge-bar { background: var(--accent); }
            #shield-bar { background: var(--shield); }
            .ready { box-shadow: 0 0 10px currentColor; filter: brightness(1.5); }

            /* --- OVERLAYS --- */
            .overlay { position: absolute; inset: 0; background: rgba(0,0,0,0.95); display: flex; flex-direction: column; align-items: center; justify-content: center; z-index: 100; }
            .shake-text { animation: shake 0.4s infinite; font-size: 32px; font-weight: 900; color: var(--danger); text-transform: uppercase; text-align: center; padding: 0 20px; }
            @keyframes shake { 0% { transform: translate(1px, 1px); } 25% { transform: translate(-2px, -1px); } 50% { transform: translate(-1px, 2px); } 100% { transform: translate(1px, -2px); } }
            
            .controls-hint { margin-top: 15px; font-size: 11px; color: #64748b; display: grid; grid-template-columns: repeat(2, 1fr); gap: 8px; }
            kbd { background: #334155; padding: 1px 4px; border-radius: 3px; color: white; }
        </style>
    </head>
    <body>
        <div class="header"><h1>DEVSPACE ULTIMATE</h1></div>
        <div class="container">
            <div class="card">
                <input id="display" readonly placeholder="0">
                <div class="btn-grid">
                    <button class="btn" onclick="clr()">C</button>
                    <button class="btn op" onclick="ins('(')">(</button>
                    <button class="btn op" onclick="ins(')')">)</button>
                    <button class="btn op" onclick="ins('/')">/</button>
                    <button class="btn" onclick="ins('7')">7</button><button class="btn" onclick="ins('8')">8</button><button class="btn" onclick="ins('9')">9</button>
                    <button class="btn op" onclick="ins('*')">×</button>
                    <button class="btn" onclick="ins('4')">4</button><button class="btn" onclick="ins('5')">5</button><button class="btn" onclick="ins('6')">6</button>
                    <button class="btn op" onclick="ins('-')">-</button>
                    <button class="btn" onclick="ins('1')">1</button><button class="btn" onclick="ins('2')">2</button><button class="btn" onclick="ins('3')">3</button>
                    <button class="btn op" onclick="ins('+')">+</button>
                    <button class="btn" onclick="ins('0')">0</button><button class="btn" onclick="ins('.')">.</button>
                    <button class="btn eq" onclick="calc()">EXE</button>
                </div>
            </div>

            <div class="card">
                <div id="game-viewport">
                    <div id="ui-panel">
                        SCORE: <span id="score-val">0</span>
                        <div>LASER (S) <div class="bar-wrap"><div id="charge-bar" class="bar"></div></div></div>
                        <div>SHIELD (A) <div class="bar-wrap"><div id="shield-bar" class="bar"></div></div></div>
                    </div>
                    <div id="menu" class="overlay">
                        <div id="menu-title">NEURAL LINK READY</div>
                        <button onclick="startGame()" style="margin-top:20px; padding:12px 35px; cursor:pointer; background:var(--accent); border:none; border-radius:8px; font-weight:bold;">INITIALIZE</button>
                    </div>
                    <div id="player"><div id="shield-bubble"></div></div>
                    <div id="laser-beam"></div>
                </div>
                <div class="controls-hint">
                    <span><kbd>SPACE</kbd> Jump | <kbd>X</kbd> Double Jump</span>
                    <span><kbd>S</kbd> Laser (60pts) | <kbd>A</kbd> Shield (30s)</span>
                </div>
            </div>
        </div>

        <script>
            // --- AUDIO SYSTEM ---
            const audioCtx = new (window.AudioContext || window.webkitAudioContext)();
            function playSound(type) {
                const osc = audioCtx.createOscillator();
                const gain = audioCtx.createGain();
                const filter = audioCtx.createBiquadFilter();
                osc.connect(filter); filter.connect(gain); gain.connect(audioCtx.destination);

                if (type === 'jump') {
                    osc.type = 'triangle'; osc.frequency.setValueAtTime(150, audioCtx.currentTime);
                    osc.frequency.exponentialRampToValueAtTime(400, audioCtx.currentTime + 0.1);
                    gain.gain.setValueAtTime(0.1, audioCtx.currentTime);
                    osc.start(); osc.stop(audioCtx.currentTime + 0.1);
                }
                if (type === 'djump') {
                    osc.type = 'square'; osc.frequency.setValueAtTime(400, audioCtx.currentTime);
                    osc.frequency.exponentialRampToValueAtTime(600, audioCtx.currentTime + 0.1);
                    gain.gain.setValueAtTime(0.05, audioCtx.currentTime);
                    osc.start(); osc.stop(audioCtx.currentTime + 0.1);
                }
                if (type === 'laser') {
                    osc.type = 'sawtooth'; osc.frequency.setValueAtTime(800, audioCtx.currentTime);
                    osc.frequency.exponentialRampToValueAtTime(100, audioCtx.currentTime + 0.3);
                    gain.gain.setValueAtTime(0.1, audioCtx.currentTime);
                    osc.start(); osc.stop(audioCtx.currentTime + 0.3);
                }
                if (type === 'shield') {
                    osc.type = 'sine'; osc.frequency.setValueAtTime(200, audioCtx.currentTime);
                    gain.gain.setValueAtTime(0, audioCtx.currentTime);
                    gain.gain.linearRampToValueAtTime(0.2, audioCtx.currentTime + 0.1);
                    osc.start(); return {osc, gain};
                }
                if (type === 'hit') {
                    osc.type = 'square'; filter.type = 'lowpass';
                    osc.frequency.setValueAtTime(250, audioCtx.currentTime);
                    osc.frequency.exponentialRampToValueAtTime(60, audioCtx.currentTime + 1.2);
                    filter.frequency.setValueAtTime(2000, audioCtx.currentTime);
                    filter.frequency.exponentialRampToValueAtTime(400, audioCtx.currentTime + 1.2);
                    gain.gain.setValueAtTime(0.3, audioCtx.currentTime);
                    gain.gain.linearRampToValueAtTime(0, audioCtx.currentTime + 1.5);
                    osc.start(); osc.stop(audioCtx.currentTime + 1.5);
                }
            }

            // --- CALC LOGIC ---
            const d = document.getElementById('display');
            const ins = (v) => d.value += v;
            const clr = () => d.value = '';
            const calc = () => { try { d.value = eval(d.value) || '0'; } catch { d.value = 'ERR'; } };

            // --- GAME LOGIC ---
            const player = document.getElementById('player');
            const viewport = document.getElementById('game-viewport');
            const laser = document.getElementById('laser-beam');
            const shieldBubble = document.getElementById('shield-bubble');
            
            let gameActive = false, score = 0, lastLaserScore = 0;
            let obstacles = [], gameSpeed = 6.5, nextSpawn = 0;
            let posY = 0, velocityY = 0, gravity = 0.6, jumpCount = 0;
            let shieldReady = true, shieldActive = false, shieldTimer = 30, activeShieldSound = null;

            function startGame() {
                if(audioCtx.state === 'suspended') audioCtx.resume();
                gameActive = true; score = 0; lastLaserScore = 0; gameSpeed = 6.5;
                posY = 0; velocityY = 0; jumpCount = 0; shieldReady = true; shieldActive = false; shieldTimer = 30;
                obstacles.forEach(o => o.remove()); obstacles = [];
                document.getElementById('menu').style.display = 'none';
                requestAnimationFrame(loop);
            }

            window.addEventListener('keydown', (e) => {
                if (!gameActive) return;
                const key = e.key.toLowerCase();
                if (e.code === 'Space') { e.preventDefault(); if(jumpCount===0){ velocityY=12; jumpCount=1; playSound('jump'); }}
                else if (key === 'x') { if(jumpCount===1){ velocityY=10; jumpCount=2; player.style.transform='rotate(360deg)'; playSound('djump'); }}
                else if (key === 's') fireLaser();
                else if (key === 'a') activateShield();
            });

            function fireLaser() {
                if (score - lastLaserScore >= 60) {
                    lastLaserScore = score; playSound('laser');
                    laser.style.display = 'block'; laser.style.width = '1000px'; laser.style.bottom = (posY + 10) + 'px';
                    setTimeout(() => {
                        obstacles.forEach(o => {
                            const oR = o.getBoundingClientRect(); const lR = laser.getBoundingClientRect();
                            if (oR.left > 60 && !(oR.top > lR.bottom || oR.bottom < lR.top)) {
                                o.dataset.destroyed = "true"; o.style.transform = 'scale(0.1)';
                                setTimeout(() => o.remove(), 100);
                            }
                        });
                    }, 50);
                    setTimeout(() => { laser.style.display = 'none'; }, 350);
                }
            }

            function activateShield() {
                if (shieldReady) {
                    shieldReady = false; shieldActive = true; shieldTimer = 0;
                    shieldBubble.style.display = 'block'; activeShieldSound = playSound('shield');
                    setTimeout(() => {
                        shieldActive = false; shieldBubble.style.display = 'none';
                        if(activeShieldSound) { activeShieldSound.gain.gain.linearRampToValueAtTime(0, audioCtx.currentTime + 0.1); activeShieldSound.osc.stop(audioCtx.currentTime + 0.2); }
                    }, 4000);
                }
            }

            function loop() {
                if (!gameActive) return;
                score += 0.1; gameSpeed += 0.0006;
                document.getElementById('score-val').innerText = Math.floor(score);
                
                let lProg = ((score - lastLaserScore) / 60) * 100;
                document.getElementById('charge-bar').style.width = Math.min(lProg, 100) + "%";
                if (!shieldReady && !shieldActive) { shieldTimer += 0.016; if (shieldTimer >= 30) { shieldReady = true; shieldTimer = 30; } }
                document.getElementById('shield-bar').style.width = (shieldTimer / 30) * 100 + "%";
                shieldReady ? document.getElementById('shield-bar').classList.add('ready') : document.getElementById('shield-bar').classList.remove('ready');

                posY += velocityY; velocityY -= gravity;
                if (posY <= 0) { posY = 0; velocityY = 0; jumpCount = 0; player.style.transform = 'rotate(0deg)'; }
                player.style.bottom = posY + 'px';

                if (Date.now() > nextSpawn) {
                    const o = document.createElement('div'); const r = Math.random();
                    if (r < 0.2) o.className = 'snake';
                    else if (r < 0.45) { o.className = 'bird'; o.style.bottom = '105px'; }
                    else o.className = 'obstacle';
                    o.style.right = '-60px'; viewport.appendChild(o); obstacles.push(o);
                    nextSpawn = Date.now() + (Math.random() * 900 + 700);
                }

                for (let i = obstacles.length - 1; i >= 0; i--) {
                    let o = obstacles[i]; let r = parseFloat(o.style.right) || -60;
                    r += gameSpeed; o.style.right = r + 'px';
                    if (o.className === 'snake' && (viewport.offsetWidth - r - 60) < 190) o.style.bottom = '0px';

                    const oR = o.getBoundingClientRect(); const pR = player.getBoundingClientRect();
                    if (o.dataset.destroyed !== "true" && !shieldActive) {
                        if (!(pR.right-12 < oR.left+6 || pR.left+12 > oR.right-6 || pR.bottom-6 < oR.top+6 || pR.top+6 > oR.bottom-6)) { gameOver(); return; }
                    } else if (shieldActive) {
                        if (!(pR.right-15 < oR.left || pR.left+15 > oR.right || pR.bottom-15 < oR.top || pR.top+15 > oR.bottom)) {
                            o.style.opacity = '0'; o.dataset.destroyed = "true";
                        }
                    }
                    if (r > viewport.offsetWidth + 100) { o.remove(); obstacles.splice(i, 1); }
                }
                requestAnimationFrame(loop);
            }

            function gameOver() {
                gameActive = false; playSound('hit');
                if(activeShieldSound) activeShieldSound.osc.stop();
                const insults = ["FUckk you", "Your A sore Loser"];
                document.getElementById('menu').style.display = 'flex';
                document.getElementById('menu-title').innerText = insults[Math.floor(Math.random() * insults.length)];
                document.getElementById('menu-title').className = 'shake-text';
            }
        </script>
    </body>
    </html>
    """

if __name__ == "__main__":
    app.run(debug=True)
