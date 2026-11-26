Welcome to the Messing- wiki!
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>Космос</title>
<style>
  html, body { margin: 0; height: 100%; overflow: hidden;
               background: #0b0c10; color: #fff; font-family: system-ui, sans-serif; }
  #game { display: block; touch-action: none; }
  #hud { position: absolute; top: 15px; left: 15px; font-size: 20px;
         pointer-events: none; user-select: none; }
  #over { position: absolute; inset: 0; display: none; flex-direction: column;
          align-items: center; justify-content: center; gap: 22px;
          background: rgba(11,12,16,.85); text-align: center; font-size: 22px; }
  #over.show { display: flex; }
  #over button { padding: 12px 30px; font-size: 18px; font-weight: 700;
                 border: 0; border-radius: 10px; background: #66fcf1;
                 color: #0b0c10; cursor: pointer; }
</style>
</head>
<body>
<div id="hud">Очки: <span id="score">0</span></div>
<canvas id="game"></canvas>
<div id="over">
  <div>Столкновение!<br>Ваш счёт: <span id="final">0</span></div>
  <button id="restart">Заново</button>
</div>

<script>
(() => {
  'use strict';

  const canvas  = document.getElementById('game');
  const ctx     = canvas.getContext('2d');
  const scoreEl = document.getElementById('score');
  const overEl  = document.getElementById('over');
  const finalEl = document.getElementById('final');

  let W = 0, H = 0;
  const player = { size: 40, x: 0, y: 0, targetX: 0 };
  const stars  = [];
  let rocks = [];
  let score = 0;
  let state = 'playing';
  let spawnTimer = 0;
  let lastTime = 0;
  const keys = { left: false, right: false };

  /* ---------- размеры и DPR ---------- */
  function resize() {
    const dpr = Math.min(window.devicePixelRatio || 1, 2);
    W = window.innerWidth;
    H = window.innerHeight;

    canvas.width  = Math.round(W * dpr);
    canvas.height = Math.round(H * dpr);
    canvas.style.width  = W + 'px';
    canvas.style.height = H + 'px';
    ctx.setTransform(dpr, 0, 0, dpr, 0, 0);

    player.y = H - 100;
    player.x = Math.max(0, Math.min(W - player.size, player.x));
    player.targetX = Math.max(0, Math.min(W - player.size, player.targetX));

    makeStars();
  }

  function makeStars() {
    stars.length = 0;
    const count = Math.round((W * H) / 9000);
    for (let i = 0; i < count; i++) {
      stars.push({
        x: Math.random() * W,
        y: Math.random() * H,
        r: Math.random() * 1.4 + 0.3,
        a: Math.random() * 0.6 + 0.2,
        v: Math.random() * 25 + 8
      });
    }
  }

  /* ---------- управление ---------- */
  function moveTo(clientX) {
    player.targetX = clientX - player.size / 2;
  }
  canvas.addEventListener('pointermove', e => moveTo(e.clientX));
  canvas.addEventListener('pointerdown', e => moveTo(e.clientX));

  window.addEventListener('keydown', e => {
    if (e.key === 'ArrowLeft'  || e.key === 'a' || e.key === 'A') keys.left  = true;
    if (e.key === 'ArrowRight' || e.key === 'd' || e.key === 'D') keys.right = true;
  });
  window.addEventListener('keyup', e => {
    if (e.key === 'ArrowLeft'  || e.key === 'a' || e.key === 'A') keys.left  = false;
    if (e.key === 'ArrowRight' || e.key === 'd' || e.key === 'D') keys.right = false;
  });

  window.addEventListener('resize', resize);
  window.addEventListener('orientationchange', () => setTimeout(resize, 100));

  /* ---------- логика ---------- */
  function reset() {
    score = 0;
    scoreEl.textContent = '0';
    rocks = [];
    spawnTimer = 0;
    state = 'playing';
    overEl.classList.remove('show');
    player.x = player.targetX = W / 2 - player.size / 2;
    player.y = H - 100;
    lastTime = performance.now();
    requestAnimationFrame(loop);
  }

  function gameOver() {
    state = 'over';
    finalEl.textContent = score;
    overEl.classList.add('show');
  }

  function spawnRock() {
    const r = 13 + Math.random() * 12;
    rocks.push({
      x: r + Math.random() * (W - 2 * r),
      y: -r * 2,
      r,
      vy: 150 + score * 5 + Math.random() * 70,
      rot: Math.random() * Math.PI * 2,
      spin: (Math.random() - 0.5) * 1.6,
      seed: Math.random() * 10
    });
  }

  function update(dt) {
    /* звёзды (параллакс) */
    for (const s of stars) {
      s.y += s.v * dt;
      if (s.y > H) { s.y = -2; s.x = Math.random() * W; }
    }

    /* игрок */
    const speed = 520;
    if (keys.left)  player.targetX -= speed * dt;
    if (keys.right) player.targetX += speed * dt;
    player.targetX = Math.max(0, Math.min(W - player.size, player.targetX));

    player.x += (player.targetX - player.x) * Math.min(1, dt * 20);
    player.x = Math.max(0, Math.min(W - player.size, player.x));

    /* спавн */
    const interval = Math.max(0.28, 0.7 - score * 0.012);
    spawnTimer += dt;
    while (spawnTimer >= interval) {
      spawnTimer -= interval;
      spawnRock();
    }

    /* камни */
    const px = player.x + player.size / 2;
    const py = player.y + player.size / 2;
    const pr = player.size * 0.42;

    for (let i = rocks.length - 1; i >= 0; i--) {
      const rock = rocks[i];
      rock.y += rock.vy * dt;
      rock.rot += rock.spin * dt;

      const dx = px - rock.x;
      const dy = py - rock.y;
      const minDist = pr + rock.r * 0.85;
      if (dx * dx + dy * dy < minDist * minDist) { gameOver(); return; }

      if (rock.y - rock.r > H) {
        rocks.splice(i, 1);
        score++;
        scoreEl.textContent = score;
      }
    }
  }

  /* ---------- отрисовка ---------- */
  function draw() {
    ctx.clearRect(0, 0, W, H);

    /* звёзды */
    ctx.fillStyle = '#fff';
    for (const s of stars) {
      ctx.globalAlpha = s.a;
      ctx.beginPath();
      ctx.arc(s.x, s.y, s.r, 0, Math.PI * 2);
      ctx.fill();
    }
    ctx.globalAlpha = 1;

    /* метеориты */
    for (const rock of rocks) {
      ctx.save();
      ctx.translate(rock.x, rock.y);
      ctx.rotate(rock.rot);
      ctx.beginPath();
      const sides = 7;
      for (let i = 0; i < sides; i++) {
        const a = (i / sides) * Math.PI * 2;
        const rr = rock.r * (0.78 + 0.3 * Math.sin(i * 2.7 + rock.seed));
        const x = Math.cos(a) * rr, y = Math.sin(a) * rr;
        i ? ctx.lineTo(x, y) : ctx.moveTo(x, y);
      }
      ctx.closePath();
      ctx.fillStyle = '#ff4c4c';
      ctx.fill();
      ctx.restore();
    }

    /* корабль */
    const px = player.x + player.size / 2;
    const py = player.y + player.size / 2;
    const s  = player.size;

    // выхлоп
    ctx.beginPath();
    ctx.moveTo(px - s * 0.18, py + s * 0.42);
    ctx.lineTo(px, py + s * (0.65 + Math.random() * 0.3));
    ctx.lineTo(px + s * 0.18, py + s * 0.42);
    ctx.closePath();
    ctx.fillStyle = 'rgba(102,252,241,.5)';
    ctx.fill();

    // корпус
    ctx.beginPath();
    ctx.moveTo(px, py - s * 0.55);
    ctx.lineTo(px + s * 0.45, py + s * 0.45);
    ctx.lineTo(px, py + s * 0.2);
    ctx.lineTo(px - s * 0.45, py + s * 0.45);
    ctx.closePath();
    ctx.fillStyle = '#66fcf1';
    ctx.fill();
  }

  /* ---------- игровой цикл ---------- */
  function loop(now) {
    if (state !== 'playing') return;

    let dt = (now - lastTime) / 1000;
    lastTime = now;
    if (dt > 0.05) dt = 0.05; // защита от «прыжка» после сворачивания вкладки

    update(dt);
    draw();

    if (state === 'playing') requestAnimationFrame(loop);
  }

  document.getElementById('restart').addEventListener('click', reset);

  resize();
  reset();
})();
</script>
</body>
</html>