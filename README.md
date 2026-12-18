# buatt-kamuu-sayang

<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="theme-color" content="#fff0f5" />
  <title>Untuk Kamu 💌</title>

  <style>
    :root {
      --pink: #ff5c9a;
      --pink-dark: #e83e7e;
      --pink-light: #fff0f5;
      --text: #54283b;
    }

    * {
      box-sizing: border-box;
    }

    body {
      min-height: 100vh;
      margin: 0;
      display: grid;
      place-items: center;
      padding: 20px;
      overflow: hidden;
      background:
        radial-gradient(circle at 15% 15%, #ffd8e7 0 7%, transparent 7.5%),
        radial-gradient(circle at 85% 80%, #ffe1ed 0 10%, transparent 10.5%),
        linear-gradient(145deg, #fff7fa, var(--pink-light));
      color: var(--text);
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI",
        sans-serif;
    }

    .card {
      width: min(100%, 430px);
      padding: 34px 24px;
      text-align: center;
      background: rgba(255, 255, 255, 0.88);
      border: 1px solid rgba(255, 92, 154, 0.18);
      border-radius: 28px;
      box-shadow: 0 20px 60px rgba(190, 65, 117, 0.15);
      animation: appear 700ms ease both;
    }

    .envelope {
      width: 82px;
      height: 82px;
      margin: 0 auto 18px;
      display: grid;
      place-items: center;
      border-radius: 50%;
      background: #ffe0ec;
      font-size: 40px;
      animation: float 2.4s ease-in-out infinite;
    }

    .eyebrow {
      margin: 0 0 8px;
      color: var(--pink-dark);
      font-size: 0.78rem;
      font-weight: 800;
      letter-spacing: 0.16em;
      text-transform: uppercase;
    }

    h1 {
      margin: 0;
      font-size: clamp(2rem, 9vw, 2.8rem);
      line-height: 1.1;
    }

    .question {
      margin: 18px 0 26px;
      color: #80566a;
      font-size: 1.05rem;
      line-height: 1.6;
    }

    .buttons {
      display: flex;
      flex-direction: column;
      gap: 12px;
    }

    button {
      min-height: 52px;
      padding: 14px 20px;
      border: 0;
      border-radius: 16px;
      font: inherit;
      font-size: 1rem;
      font-weight: 750;
      cursor: pointer;
      transition: transform 160ms ease, box-shadow 160ms ease,
        background 160ms ease;
      -webkit-tap-highlight-color: transparent;
    }

    button:active {
      transform: scale(0.97);
    }

    .yes-button {
      color: white;
      background: linear-gradient(135deg, #ff74a8, var(--pink-dark));
      box-shadow: 0 8px 20px rgba(232, 62, 126, 0.25);
    }

    .yes-button:hover {
      transform: translateY(-2px);
      box-shadow: 0 12px 24px rgba(232, 62, 126, 0.32);
    }

    .no-button {
      color: #8d5b70;
      background: #fff0f5;
    }

    .no-button:hover {
      background: #ffe2ed;
    }

    .result {
      min-height: 58px;
      margin: 20px 0 0;
      color: var(--pink-dark);
      font-weight: 700;
      line-height: 1.5;
    }

    .signature {
      margin: 8px 0 0;
      color: #b28b9b;
      font-size: 0.8rem;
    }

    .confetti {
      position: fixed;
      top: -20px;
      z-index: 10;
      pointer-events: none;
      animation: fall var(--duration) linear forwards;
    }

    @keyframes fall {
      to {
        transform: translate(var(--drift), 110vh) rotate(var(--spin));
        opacity: 0.85;
      }
    }

    @keyframes float {
      50% { transform: translateY(-7px) rotate(4deg); }
    }

    @keyframes appear {
      from { opacity: 0; transform: translateY(14px) scale(0.98); }
      to { opacity: 1; transform: translateY(0) scale(1); }
    }

    @media (min-width: 520px) {
      .card {
        padding: 42px 38px;
      }

      .buttons {
        flex-direction: row;
      }

      .buttons button {
        flex: 1;
      }
    }

    @media (prefers-reduced-motion: reduce) {
      *, *::before, *::after {
        animation-duration: 0.01ms !important;
        animation-iteration-count: 1 !important;
        scroll-behavior: auto !important;
        transition-duration: 0.01ms !important;
      }
    }
  </style>
</head>

<body>
  <main class="card">
    <div class="envelope" aria-hidden="true">💌</div>

    <p class="eyebrow">Ada pertanyaan penting...</p>
    <h1>Hai, kamu! 🌷</h1>

    <p class="question">
      Kalau aku ngajak kamu jalan dan bikin kenangan manis bareng,
      kamu mau nggak?
    </p>

    <div class="buttons">
      <button class="yes-button" id="yesButton">Iya, mau! 💖</button>
      <button class="no-button" id="noButton">Enggak 🙈</button>
    </div>

    <p class="result" id="result" aria-live="polite"></p>
    <p class="signature">Dibuat dengan sedikit deg-degan ✨</p>
  </main>

  <script>
    const result = document.getElementById("result");

    document.getElementById("yesButton").addEventListener("click", () => {
      result.textContent =
        "Yeay! Berarti senyumku hari ini ada alasannya. Kamu manis banget 💕";
      celebrate();
    });

    document.getElementById("noButton").addEventListener("click", () => {
      result.textContent =
        "Nggak apa-apa kok—makasih sudah jawab jujur. Tetap semangat ya 🌷";
    });

    function celebrate() {
      const colors = ["#ff5c9a", "#ffd166", "#a78bfa", "#6ee7b7", "#ff8c69"];
      const shapes = ["●", "♥", "✦", "■"];

      for (let i = 0; i < 90; i++) {
        const piece = document.createElement("span");
        piece.className = "confetti";
        piece.textContent = shapes[Math.floor(Math.random() * shapes.length)];
        piece.style.left = `${Math.random() * 100}vw`;
        piece.style.color = colors[Math.floor(Math.random() * colors.length)];
        piece.style.fontSize = `${12 + Math.random() * 12}px`;
        piece.style.setProperty("--drift", `${(Math.random() - 0.5) * 220}px`);
        piece.style.setProperty("--spin", `${Math.random() * 900}deg`);
        piece.style.setProperty("--duration", `${2 + Math.random() * 2.5}s`);

        document.body.appendChild(piece);
        piece.addEventListener("animationend", () => piece.remove());
      }
    }
  </script>
</body>
</html>