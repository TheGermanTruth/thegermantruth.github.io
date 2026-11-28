---
permalink: /coden.html
title: "Programmieren 1990 und 2025"
---

<div class="section one-column" markdown="1">

---

### Wenn man "SicSac Software" googelt:
### SicSac Software (Historischer Software-Entwickler für Atari ST)  ***...das finde ich so lustig!***

---

Klaus Runge ist der Programmierer und Kopf hinter dem historischen Retro-Entwickler-Label SicSac Software. ***(Sagt Google)***

Zu seinen bekanntesten Programmen und Spielen unter dem Namen SicSac Software gehören:<br>&nbsp;
• Blob (1994): Ein von ihm programmiertes Puzzle-/Logikspiel im Tetris-Stil, das damals über den Distributor Maxon Computer vertrieben wurde.<br>&nbsp;
• 17+4 (1993): Eine digitale Umsetzung des bekannten Kartenspiels (Blackjack-Variante) für den Atari ST.<br>&nbsp;
• Big Jack (1994): Ein weiteres Spiel aus seiner Feder.<br>&nbsp;
• Black I.I. (1993):<br>&nbsp;

---

### Hier sind einige alte Bilder aus den 1990er Jahren.

---

<div class="gallery-grid">
  
<a href="/images/coden/17und4GFA.png" target="_blank">
    <img src="/images/coden/17und4GFA.png" alt="Blackjack">
</a>
<a href="/images/coden/beamdownGFA.png" target="_blank">
    <img src="/images/coden/beamdownGFA.png" alt="Dropdown erstellen">
</a>
<a href="/images/coden/bigjackGFA.png" target="_blank">
    <img src="/images/coden/bigjackGFA.png" alt="Einarmiger Bandit">
</a>  
<a href="/images/coden/blackGFA.png" target="_blank">
    <img src="/images/coden/blackGFA.png" alt="Logik Puzzle">
</a>  
<a href="/images/coden/blobGFA.png" target="_blank">
    <img src="/images/coden/blobGFA.png" alt="Drei gewinnt">
</a>
<a href="/images/coden/moveGFA.png" target="_blank">
    <img src="/images/coden/moveGFA.png" alt="Verschiebe Puzzle">
</a>  
<a href="/images/coden/siebenGFA.png" target="_blank">
    <img src="/images/coden/siebenGFA.png" alt="Sieben Türme Domino">
</a>    

</div>

---

### Mit dem Spiel Blob (1994) gelang mir Damals ein kleiner Meilenstein: Es wurde vom bekannten Maxon Computer Verlag aufgenommen und vertrieben. Maxon war im deutschsprachigen Raum eine absolute Institution für Atari-Nutzer (unter anderem als Herausgeber des legendären ST-Magazins). Dass ein Spiel dort gelistet wurde, und ein kleiner Artikel geschrieben wurde, kam einem Ritterschlag für einen Hobby-Programmierer wie mir gleich.

---

</div>

<div class="section one-column" markdown="1">

### Nun bin ich vor einigen Jahren wieder angefangen zu coden, diesmal unter Windows 11 und C#. Ich habe einige Spiele von Damals neu in C# geschrieben, aber auch einige neue Anwendungen die ich hier aber nicht zeigen kann. 

### Hier sind einige Arbeiten der letzten Jahre.

---

<div class="gallery-grid">
  
<a href="/images/coden/bigtetris.png" target="_blank">
    <img src="/images/coden/bigtetris.png" alt="Riesentetris">
</a>
<a href="/images/coden/blackjack.png" target="_blank">
    <img src="/images/coden/blackjack.png" alt="Blackjack">
</a>
<a href="/images/coden/boysngirls.png" target="_blank">
    <img src="/images/coden/boysngirls.png" alt="Kontakte">
</a>  
<a href="/images/coden/kniffel.png" target="_blank">
    <img src="/images/coden/kniffel.png" alt="Kniffel">
</a>  
<a href="/images/coden/qetris.png" target="_blank">
    <img src="/images/coden/qetris.png" alt="Tetris Wagerecht">
</a>
<a href="/images/coden/scriptlab.png" target="_blank">
    <img src="/images/coden/scriptlab.png" alt="Autorensoftware">
</a>  
<a href="/images/coden/siebentuerme.png" target="_blank">
    <img src="/images/coden/siebentuerme.png" alt="Sieben Türme Domino">
</a>    
<a href="/images/coden/tripledice.png" target="_blank">
    <img src="/images/coden/tripledice.png" alt="Drei Gewinnt Spiel">
</a>  

</div>

---



---

---
</div>

<div class="section one-column" align="center" markdown="1">

<!DOCTYPE html>
<html lang="de">
<head>
  <meta charset="UTF-8">
  <title>Bouncing Ball Animation (500x500)</title>
  <style>
    body {
      font-family: system-ui, -apple-system, sans-serif;
      background-color: #f4f6f8;
      display: flex;
      flex-direction: column;
      align-items: center;
      padding: 30px;
      margin: 0;
      color: #222;
    }

    /* Quadratisches 500x500 Fenster */
    canvas {
      width: 500px;
      height: 500px;
      background-color: #ffffff;
      border: 2px solid #2c3e50;
      border-radius: 6px;
      box-shadow: 0 6px 18px rgba(0, 0, 0, 0.08);
      display: block;
    }

    .controls {
      width: 500px;
      margin-top: 18px;
      padding: 16px 20px;
      background: #ffffff;
      border-radius: 6px;
      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.06);
      box-sizing: border-box;
      display: flex;
      flex-direction: column;
      gap: 14px;
    }

    .button-group {
      display: flex;
      gap: 10px;
    }

    .control-row {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
    }

    .control-row label {
      min-width: 140px;
      font-weight: 600;
      font-size: 14px;
    }

    .control-row input[type="range"] {
      flex: 1;
      cursor: pointer;
    }

    .value-display {
      min-width: 75px;
      text-align: right;
      font-variant-numeric: tabular-nums;
      font-size: 14px;
      color: #555;
    }

    button {
      padding: 10px 18px;
      font-size: 15px;
      font-weight: 600;
      border: none;
      border-radius: 5px;
      cursor: pointer;
      color: white;
      transition: filter 0.15s, background-color 0.2s;
    }

    #toggleBtn {
      flex: 2;
      background-color: #2ecc71;
    }

    #toggleBtn.running {
      background-color: #e74c3c;
    }

    #resetBtn {
      flex: 1;
      background-color: #64748b;
    }

    button:hover {
      filter: brightness(0.93);
    }
  </style>
</head>
<body>

  <canvas id="scene" width="500" height="500"></canvas>

  <div class="controls">
    <div class="button-group">
      <button id="toggleBtn">Start</button>
      <button id="resetBtn">Zurücksetzen</button>
    </div>

    <div class="control-row">
      <label for="angleSlider">Abprallwinkel:</label>
      <input type="range" id="angleSlider" min="0" max="60" step="1" value="25">
      <span class="value-display" id="angleValue">25°</span>
    </div>

    <div class="control-row">
      <label for="gravitySlider">Gravitation:</label>
      <input type="range" id="gravitySlider" min="1" max="25" step="0.1" value="9.8">
      <span class="value-display" id="gravityValue">9,8 m/s²</span>
    </div>

    <div class="control-row">
      <label for="lossSlider">Energieverlust:</label>
      <input type="range" id="lossSlider" min="0" max="100" step="1" value="25">
      <span class="value-display" id="lossValue">25 %</span>
    </div>
  </div>

  <script>
    const canvas = document.getElementById("scene");
    const ctx = canvas.getContext("2d");

    const toggleBtn = document.getElementById("toggleBtn");
    const resetBtn = document.getElementById("resetBtn");
    const angleSlider = document.getElementById("angleSlider");
    const gravitySlider = document.getElementById("gravitySlider");
    const lossSlider = document.getElementById("lossSlider");

    const angleValue = document.getElementById("angleValue");
    const gravityValue = document.getElementById("gravityValue");
    const lossValue = document.getElementById("lossValue");

    // Maßstab: 100 Pixel entsprechen 1 Meter
    const PIXELS_PER_METER = 100;

    const START_X = 250;
    const START_Y = 60;

    // Ball-Eigenschaften
    const ball = {
      x: START_X,
      y: START_Y,
      radius: 20,
      vx: 0,
      vy: 0
    };

    let isRunning = false;
    let lastTime = null;
    let animationId = null;

    // Schieberegler-Anzeigen aktualisieren
    angleSlider.addEventListener("input", () => {
      angleValue.textContent = `${angleSlider.value}°`;
    });

    gravitySlider.addEventListener("input", () => {
      const formatted = parseFloat(gravitySlider.value).toFixed(1).replace(".", ",");
      gravityValue.textContent = `${formatted} m/s²`;
    });

    lossSlider.addEventListener("input", () => {
      lossValue.textContent = `${lossSlider.value} %`;
    });

    function stopAnimation() {
      isRunning = false;
      toggleBtn.textContent = "Start";
      toggleBtn.classList.remove("running");
      cancelAnimationFrame(animationId);
    }

    // Start / Stopp Button
    toggleBtn.addEventListener("click", () => {
      if (isRunning) {
        stopAnimation();
      } else {
        isRunning = true;
        toggleBtn.textContent = "Stopp";
        toggleBtn.classList.add("running");
        lastTime = performance.now();
        animationId = requestAnimationFrame(loop);
      }
    });

    // Zurücksetzen Button
    resetBtn.addEventListener("click", () => {
      stopAnimation();
      ball.x = START_X;
      ball.y = START_Y;
      ball.vx = 0;
      ball.vy = 0;
      draw();
    });

    function updatePhysics(dt) {
      const gravityPx = parseFloat(gravitySlider.value) * PIXELS_PER_METER;
      const bounceAngleDeg = parseFloat(angleSlider.value);
      const lossPercent = parseFloat(lossSlider.value);

      // Geschwindigkeitsfaktor passend zum prozentualen Energieverlust (E ~ v²)
      const damping = Math.sqrt(1 - lossPercent / 100);
      const floorY = canvas.height - ball.radius;

      // Prüfen, ob der Ball bereits ruhig auf dem Boden liegt/rollt
      const isRestingOnFloor = ball.y >= floorY && ball.vy === 0;

      if (isRestingOnFloor) {
        ball.y = floorY;
        ball.x += ball.vx * dt;

        // Rollreibung auf dem Boden, bis er komplett steht
        ball.vx *= Math.exp(-2.2 * dt);
        if (Math.abs(ball.vx) < 3) {
          ball.vx = 0;
        }
      } else {
        // Normale Fallbewegung mit Gravitation
        ball.x += ball.vx * dt;
        ball.y += ball.vy * dt + 0.5 * gravityPx * dt * dt;
        ball.vy += gravityPx * dt;
      }

      // Linke & rechte Wand (mit Dämpfung)
      if (ball.x - ball.radius <= 0) {
        ball.x = ball.radius;
        if (ball.vx < 0) ball.vx = -ball.vx * damping;
      } else if (ball.x + ball.radius >= canvas.width) {
        ball.x = canvas.width - ball.radius;
        if (ball.vx > 0) ball.vx = -ball.vx * damping;
      }

      // Decke (falls bei stark reduzierter Gravitation der Ball bis oben fliegt)
      if (ball.y - ball.radius <= 0) {
        const overshoot = ball.radius - ball.y;
        ball.y = ball.radius;
        if (ball.vy < 0) {
          const vyAtCeiling = Math.sqrt(Math.max(0, ball.vy * ball.vy + 2 * gravityPx * overshoot));
          ball.vy = vyAtCeiling * damping;
        }
      }

      // Boden-Aufprall
      if (ball.y >= floorY && ball.vy > 0) {
        // Exakte Aufprallgeschwindigkeit am Boden berechnen (verhindert Drift bei 0 % Verlust)
        const overshoot = ball.y - floorY;
        ball.y = floorY;
        const vyAtFloor = Math.sqrt(Math.max(0, ball.vy * ball.vy - 2 * gravityPx * overshoot));

        const speed = Math.hypot(ball.vx, vyAtFloor) * damping;
        const rad = (bounceAngleDeg * Math.PI) / 180;
        const nextVy = speed * Math.cos(rad);

        // Schwellenwert: Ist der nächste Sprung zu schwach, geht der Ball ins Ausrollen über
        const minBounceSpeed = Math.max(35, gravityPx * dt * 2.5);

        if (nextVy >= minBounceSpeed) {
          const dir = ball.vx !== 0 ? Math.sign(ball.vx) : 1;
          ball.vx = dir * speed * Math.sin(rad);
          ball.vy = -nextVy;
        } else {
          ball.vy = 0;
          ball.vx *= damping;
        }
      }
    }

    function draw() {
      ctx.clearRect(0, 0, canvas.width, canvas.height);

      // Farbverlauf für einen plastischen 3D-Ball
      const gradient = ctx.createRadialGradient(
        ball.x - ball.radius * 0.3,
        ball.y - ball.radius * 0.3,
        ball.radius * 0.1,
        ball.x,
        ball.y,
        ball.radius
      );
      gradient.addColorStop(0, "#ff9a76");
      gradient.addColorStop(0.5, "#e74c3c");
      gradient.addColorStop(1, "#96281b");

      ctx.beginPath();
      ctx.arc(ball.x, ball.y, ball.radius, 0, Math.PI * 2);
      ctx.fillStyle = gradient;
      ctx.fill();
      ctx.closePath();
    }

    function loop(currentTime) {
      if (!isRunning) return;

      const dt = Math.min((currentTime - lastTime) / 1000, 0.03);
      lastTime = currentTime;

      updatePhysics(dt);
      draw();

      animationId = requestAnimationFrame(loop);
    }

    // Ball direkt zu Beginn einmal zeichnen
    draw();
  </script>

</body>
</html>
    
</div>


