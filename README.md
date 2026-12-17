<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
  <title>Арена Бомб — Поздравления</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      user-select: none;
      -webkit-tap-highlight-color: transparent;
    }

    body {
      background: #05070f;
      color: #fff;
      font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
      overflow: hidden;
      width: 100vw;
      height: 100vh;
    }

    canvas {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      z-index: 1;
    }

    /* Оверлей с именем и пожеланием после взрыва */
    #wish-overlay {
      position: fixed;
      inset: 0;
      z-index: 3;
      pointer-events: none;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: flex-start;
      padding: 24px 16px 0;
    }

    .wish-box {
      max-width: 680px;
      width: 100%;
      padding: 18px 22px;
      border-radius: 22px;
      background: rgba(10, 15, 30, 0.72);
      backdrop-filter: blur(12px);
      border: 1px solid rgba(255, 255, 255, 0.18);
      box-shadow: 0 18px 50px rgba(0, 0, 0, 0.65), 0 0 30px rgba(255, 120, 40, 0.25);
      text-align: center;
      opacity: 0;
      transform: translateY(-24px) scale(0.82);
      transition: all 0.45s cubic-bezier(0.16, 1, 0.3, 1);
    }

    .wish-box.show {
      opacity: 1;
      transform: translateY(0) scale(1);
    }

    .counter {
      font-size: 11px;
      font-weight: 800;
      letter-spacing: 2px;
      text-transform: uppercase;
      color: #fbbf24;
      margin-bottom: 4px;
    }

    .hero-name {
      font-size: clamp(28px, 7.5vw, 48px);
      font-weight: 900;
      line-height: 1.08;
      margin-bottom: 8px;
      text-shadow: 0 0 22px currentColor;
    }

    .hero-wish {
      font-size: clamp(14px, 3.8vw, 18px);
      line-height: 1.45;
      color: #f1f5f9;
    }

    /* Панель управления внизу */
    #hud {
      position: fixed;
      bottom: 14px;
      left: 0;
      width: 100%;
      z-index: 4;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 8px;
      padding: 0 12px;
      pointer-events: none;
    }

    .btn-row {
      display: flex;
      gap: 10px;
      flex-wrap: wrap;
      justify-content: center;
      pointer-events: auto;
    }

    button {
      border: none;
      border-radius: 14px;
      padding: 11px 18px;
      font-size: 14px;
      font-weight: 800;
      color: #fff;
      cursor: pointer;
      transition: transform 0.15s ease, box-shadow 0.2s ease;
    }

    button:active {
      transform: scale(0.93);
    }

    .btn-throw {
      background: linear-gradient(135deg, #f97316, #ef4444);
      box-shadow: 0 8px 24px rgba(239, 68, 68, 0.45);
    }

    .btn-next {
      background: linear-gradient(135deg, #2563eb, #06b6d4);
      box-shadow: 0 8px 24px rgba(37, 99, 235, 0.45);
    }

    .btn-auto {
      background: rgba(255, 255, 255, 0.12);
      border: 1px solid rgba(255, 255, 255, 0.22);
      backdrop-filter: blur(8px);
    }

    .tip {
      font-size: 11px;
      color: rgba(255, 255, 255, 0.45);
      text-align: center;
    }
  </style>
</head>
<body>

  <canvas id="arena"></canvas>

  <div id="wish-overlay">
    <div id="wishBox" class="wish-box">
      <div class="counter" id="counterText">ПОЗДРАВЛЕНИЕ 1 / 8</div>
      <div class="hero-name" id="heroName">РАЯН</div>
      <div class="hero-wish" id="heroWish"></div>
    </div>
  </div>

  <div id="hud">
    <div class="btn-row">
      <button class="btn-throw" id="throwBtn">💣 Кинуть бомбу</button>
      <button class="btn-next" id="nextBtn">Следующий →</button>
      <button class="btn-auto" id="autoBtn">⏯ Авто: ВКЛ</button>
    </div>
    <div class="tip">Тапай по арене — бойцы кинут бомбу прямо в точку взрыва! 💥</div>
  </div>

  <script>
    const canvas = document.getElementById('arena');
    const ctx = canvas.getContext('2d');

    const wishBox = document.getElementById('wishBox');
    const counterText = document.getElementById('counterText');
    const heroName = document.getElementById('heroName');
    const heroWish = document.getElementById('heroWish');

    const throwBtn = document.getElementById('throwBtn');
    const nextBtn = document.getElementById('nextBtn');
    const autoBtn = document.getElementById('autoBtn');

    let w = canvas.width = window.innerWidth;
    let h = canvas.height = window.innerHeight;

    window.addEventListener('resize', () => {
      w = canvas.width = window.innerWidth;
      h = canvas.height = window.innerHeight;
    });

    const wishes = [
      {
        name: 'РАЯН',
        color: '#ff5c5c',
        wish: 'Раян, с первым выступлением в Движении Первых! Мощный выход — дальше сможем пройти ещё выше!'
      },
      {
        name: 'ВАНЯ',
        color: '#60a5fa',
        wish: 'Ваня, красава! Отличный старт и крутой настрой — впереди ещё больше побед и сцен!'
      },
      {
        name: 'ШАМИЛЬ',
        color: '#fbbf24',
        wish: 'Шамиль, с дебютом! Уверенно и ярко — дальше сможем пройти на максимум!'
      },
      {
        name: 'МУСЛИМА',
        color: '#f472b6',
        wish: 'Муслима, поздравляю с выступлением! Столько света и харизмы — дальше только новые вершины!'
      },
      {
        name: 'ДИНАРА',
        color: '#22d3ee',
        wish: 'Динара, большая молодец! Первое выступление удалось на ура — дальше сможем пройти ещё круче!'
      },
      {
        name: 'СЕВИНЧИ',
        color: '#fb7185',
        wish: 'Севинчи, с первым выступлением! Ярко, смело и вдохновляюще — так держать!'
      },
      {
        name: 'ДАГИР',
        color: '#38bdf8',
        wish: 'Дагир, отличное выступление! Характер и энергия на высоте — дальше сможем пройти ещё мощнее!'
      },
      {
        name: 'ГРУППЫ ПОДДЕРЖКИ',
        color: '#fde047',
        wish: 'Группы поддержки — вы супер! Без ваших эмоций, веры и голосов сцена бы не зажглась так круто!'
      }
    ];

    let index = 0;
    let turn = 0; // 0 = левый боец, 1 = правый боец
    let autoMode = true;
    let autoTimer = null;
    let shakeTime = 0;
    let flashAlpha = 0;

    let bombs = [];
    let particles = [];
    let shockwaves = [];
    let smoke = [];

    function floorY() {
      return h * 0.78;
    }

    function getFighters() {
      const fy = floorY();
      return [
        { x: Math.max(52, w * 0.14), y: fy, dir: 1, color: '#ef4444', throwAnim: 0 },
        { x: Math.min(w - 52, w * 0.86), y: fy, dir: -1, color: '#3b82f6', throwAnim: 0 }
      ];
    }

    let fighters = getFighters();
    window.addEventListener('resize', () => {
      fighters = getFighters();
    });

    class Bomb {
      constructor(startX, startY, targetX, targetY, data) {
        this.x = startX;
        this.y = startY;
        this.startX = startX;
        this.startY = startY;
        this.targetX = targetX;
        this.targetY = targetY;
        this.data = data;
        this.t = 0;
        this.duration = 44; // кадров полёта
        this.arcHeight = Math.min(180, h * 0.24);
        this.angle = 0;
        this.exploded = false;
      }

      update() {
        this.t++;
        const p = Math.min(1, this.t / this.duration);
        const ease = p;
        this.x = this.startX + (this.targetX - this.startX) * ease;
        const linearY = this.startY + (this.targetY - this.startY) * ease;
        this.y = linearY - Math.sin(p * Math.PI) * this.arcHeight;
        this.angle += 0.28;

        // Дым и искры фитиля
        const fuseX = this.x + Math.cos(this.angle - 1.2) * 14;
        const fuseY = this.y + Math.sin(this.angle - 1.2) * 14;
        smoke.push({
          x: fuseX,
          y: fuseY,
          r: 3 + Math.random() * 4,
          vx: (Math.random() - 0.5) * 0.8,
          vy: -0.6 - Math.random() * 1.2,
          alpha: 0.65
        });

        if (Math.random() > 0.25) {
          particles.push({
            x: fuseX,
            y: fuseY,
            vx: (Math.random() - 0.5) * 3.5,
            vy: -1 - Math.random() * 3,
            size: 2 + Math.random() * 2,
            color: Math.random() > 0.5 ? '#fbbf24' : '#ff5722',
            alpha: 1,
            decay: 0.05,
            gravity: 0.08
          });
        }

        if (p >= 1) {
          this.exploded = true;
          detonate(this.targetX, this.targetY, this.data);
        }
      }

      draw() {
        ctx.save();
        ctx.translate(this.x, this.y);
        ctx.rotate(this.angle);

        // Тело бомбы
        const grad = ctx.createRadialGradient(-4, -4, 2, 0, 0, 15);
        grad.addColorStop(0, '#475569');
        grad.addColorStop(0.6, '#1e293b');
        grad.addColorStop(1, '#090d16');

        ctx.fillStyle = grad;
        ctx.shadowBlur = 14;
        ctx.shadowColor = '#f97316';
        ctx.beginPath();
        ctx.arc(0, 0, 14, 0, Math.PI * 2);
        ctx.fill();

        // Блик
        ctx.fillStyle = 'rgba(255,255,255,0.25)';
        ctx.beginPath();
        ctx.arc(-4, -5, 4, 0, Math.PI * 2);
        ctx.fill();

        // Фитиль и искра
        ctx.strokeStyle = '#cbd5e1';
        ctx.lineWidth = 3;
        ctx.beginPath();
        ctx.moveTo(0, -13);
        ctx.quadraticCurveTo(6, -21, 12, -16);
        ctx.stroke();

        ctx.fillStyle = '#fde047';
        ctx.shadowBlur = 16;
        ctx.shadowColor = '#f59e0b';
        ctx.beginPath();
        ctx.arc(12, -16, 4.5 + Math.sin(this.t * 0.9) * 1.5, 0, Math.PI * 2);
        ctx.fill();

        ctx.restore();
      }
    }

    function detonate(x, y, data) {
      shakeTime = 18;
      flashAlpha = 0.35;

      // Показываем имя и пожелание
      counterText.textContent = `ПОЗДРАВЛЕНИЕ ${index + 1} / ${wishes.length}`;
      heroName.textContent = data.name;
      heroName.style.color = data.color;
      heroWish.textContent = data.wish;
      wishBox.classList.add('show');

      // Ударные волны
      shockwaves.push({ x, y, r: 10, maxR: 150, color: '#fbbf24', alpha: 0.95, lw: 5 });
      shockwaves.push({ x, y, r: 6, maxR: 110, color: data.color, alpha: 0.9, lw: 3 });

      // Огненный шар и искры
      for (let i = 0; i < 95; i++) {
        const ang = (Math.PI * 2 / 95) * i + (Math.random() - 0.5) * 0.25;
        const spd = 2.5 + Math.random() * 8.5;
        const palette = ['#ff3b30', '#f97316', '#fbbf24', '#ffffff', data.color];
        particles.push({
          x,
          y,
          vx: Math.cos(ang) * spd,
          vy: Math.sin(ang) * spd - 1.5,
          size: 2 + Math.random() * 3.5,
          color: palette[Math.floor(Math.random() * palette.length)],
          alpha: 1,
          decay: 0.014 + Math.random() * 0.014,
          gravity: 0.09
        });
      }

      // Клубы дыма от взрыва
      for (let s = 0; s < 16; s++) {
        smoke.push({
          x: x + (Math.random() - 0.5) * 30,
          y: y + (Math.random() - 0.5) * 20,
          r: 14 + Math.random() * 18,
          vx: (Math.random() - 0.5) * 3.2,
          vy: -1 - Math.random() * 2.5,
          alpha: 0.55
        });
      }
    }

    function throwBombAt(targetX = null, targetY = null) {
      fighters = getFighters();
      const f = fighters[turn % 2];
      turn++;
      f.throwAnim = 1;

      const data = wishes[index];
      const tx = targetX !== null ? targetX : w * (0.34 + Math.random() * 0.32);
      const ty = targetY !== null ? targetY : h * (0.44 + Math.random() * 0.14);

      bombs.push(new Bomb(f.x + f.dir * 22, f.y - 42, tx, ty, data));
    }

    function nextPerson() {
      index = (index + 1) % wishes.length;
      wishBox.classList.remove('show');
      setTimeout(() => throwBombAt(), 180);
    }

    function scheduleAuto() {
      clearInterval(autoTimer);
      if (!autoMode) return;
      autoTimer = setInterval(() => {
        nextPerson();
      }, 4800);
    }

    throwBtn.addEventListener('click', (e) => {
      e.stopPropagation();
      throwBombAt();
    });

    nextBtn.addEventListener('click', (e) => {
      e.stopPropagation();
      nextPerson();
      scheduleAuto();
    });

    autoBtn.addEventListener('click', (e) => {
      e.stopPropagation();
      autoMode = !autoMode;
      autoBtn.textContent = autoMode ? '⏯ Авто: ВКЛ' : '⏸ Авто: ВЫКЛ';
      scheduleAuto();
    });

    canvas.addEventListener('pointerdown', (e) => {
      const rect = canvas.getBoundingClientRect();
      const px = e.clientX - rect.left;
      const py = Math.min(floorY() - 15, Math.max(h * 0.25, e.clientY - rect.top));
      throwBombAt(px, py);
    });

    function drawArena() {
      const fy = floorY();

      // Пол арены
      const groundGrad = ctx.createLinearGradient(0, fy - 10, 0, h);
      groundGrad.addColorStop(0, '#1e293b');
      groundGrad.addColorStop(0.25, '#0f172a');
      groundGrad.addColorStop(1, '#020617');
      ctx.fillStyle = groundGrad;
      ctx.fillRect(0, fy, w, h - fy);

      // Неоновая линия ринга / арены
      ctx.save();
      ctx.strokeStyle = '#38bdf8';
      ctx.lineWidth = 3;
      ctx.shadowBlur = 16;
      ctx.shadowColor = '#38bdf8';
      ctx.beginPath();
      ctx.moveTo(w * 0.06, fy);
      ctx.lineTo(w * 0.94, fy);
      ctx.stroke();
      ctx.restore();

      // Два бойца по бокам
      fighters.forEach((f) => {
        if (f.throwAnim > 0) f.throwAnim = Math.max(0, f.throwAnim - 0.07);
        const swing = Math.sin(f.throwAnim * Math.PI) * 0.9;

        ctx.save();
        ctx.translate(f.x, f.y);

        // Тень под ногами
        ctx.fillStyle = 'rgba(0,0,0,0.5)';
        ctx.beginPath();
        ctx.ellipse(0, 4, 24, 7, 0, 0, Math.PI * 2);
        ctx.fill();

        // Ноги
        ctx.strokeStyle = '#cbd5e1';
        ctx.lineWidth = 5;
        ctx.lineCap = 'round';
        ctx.beginPath();
        ctx.moveTo(-6, -22);
        ctx.lineTo(-12, 0);
        ctx.moveTo(6, -22);
        ctx.lineTo(12, 0);
        ctx.stroke();

        // Торс / куртка бойца
        ctx.fillStyle = f.color;
        ctx.shadowBlur = 14;
        ctx.shadowColor = f.color;
        ctx.beginPath();
        ctx.roundRect(-13, -50, 26, 30, 8);
        ctx.fill();

        // Рука с замахом
        ctx.save();
        ctx.translate(f.dir * 8, -42);
        ctx.rotate(-f.dir * (0.5 + swing));
        ctx.strokeStyle = '#f8fafc';
        ctx.lineWidth = 5;
        ctx.beginPath();
        ctx.moveTo(0, 0);
        ctx.lineTo(f.dir * 18, 8);
        ctx.stroke();
        ctx.restore();

        // Голова и повязка
        ctx.fillStyle = '#fde68a';
        ctx.shadowBlur = 0;
        ctx.beginPath();
        ctx.arc(0, -61, 11, 0, Math.PI * 2);
        ctx.fill();

        ctx.fillStyle = f.color;
        ctx.fillRect(-11, -66, 22, 5);

        ctx.restore();
      });
    }

    function loop() {
      ctx.save();
      ctx.fillStyle = 'rgba(5, 7, 15, 0.28)';
      ctx.fillRect(0, 0, w, h);

      if (shakeTime > 0) {
        shakeTime--;
        const mag = shakeTime * 0.7;
        ctx.translate((Math.random() - 0.5) * mag, (Math.random() - 0.5) * mag);
      }

      drawArena();

      // Дым
      for (let i = smoke.length - 1; i >= 0; i--) {
        const s = smoke[i];
        s.x += s.vx;
        s.y += s.vy;
        s.r += 0.25;
        s.alpha -= 0.012;
        if (s.alpha <= 0) {
          smoke.splice(i, 1);
          continue;
        }
        ctx.save();
        ctx.globalAlpha = s.alpha;
        ctx.fillStyle = '#64748b';
        ctx.beginPath();
        ctx.arc(s.x, s.y, s.r, 0, Math.PI * 2);
        ctx.fill();
        ctx.restore();
      }

      // Ударные волны
      for (let i = shockwaves.length - 1; i >= 0; i--) {
        const sw = shockwaves[i];
        sw.r += 6.5;
        sw.alpha -= 0.035;
        if (sw.alpha <= 0) {
          shockwaves.splice(i, 1);
          continue;
        }
        ctx.save();
        ctx.globalAlpha = sw.alpha;
        ctx.strokeStyle = sw.color;
        ctx.lineWidth = sw.lw;
        ctx.shadowBlur = 18;
        ctx.shadowColor = sw.color;
        ctx.beginPath();
        ctx.arc(sw.x, sw.y, sw.r, 0, Math.PI * 2);
        ctx.stroke();
        ctx.restore();
      }

      // Бомбы
      for (let i = bombs.length - 1; i >= 0; i--) {
        bombs[i].update();
        bombs[i].draw();
        if (bombs[i].exploded) bombs.splice(i, 1);
      }

      // Искры
      for (let i = particles.length - 1; i >= 0; i--) {
        const p = particles[i];
        p.vx *= 0.98;
        p.vy = p.vy * 0.98 + p.gravity;
        p.x += p.vx;
        p.y += p.vy;
        p.alpha -= p.decay;
        if (p.alpha <= 0) {
          particles.splice(i, 1);
          continue;
        }
        ctx.save();
        ctx.globalAlpha = p.alpha;
        ctx.fillStyle = p.color;
        ctx.shadowBlur = 12;
        ctx.shadowColor = p.color;
        ctx.beginPath();
        ctx.arc(p.x, p.y, p.size, 0, Math.PI * 2);
        ctx.fill();
        ctx.restore();
      }

      // Лёгкая вспышка взрыва
      if (flashAlpha > 0) {
        ctx.fillStyle = `rgba(255, 220, 150, ${flashAlpha})`;
        ctx.fillRect(0, 0, w, h);
        flashAlpha -= 0.04;
      }

      ctx.restore();
      requestAnimationFrame(loop);
    }

    loop();
    setTimeout(() => throwBombAt(w * 0.5, h * 0.48), 350);
    scheduleAuto();
  </script>
</body>
</html>
