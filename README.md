# Didi-ji-birthday<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Ap nu Janmdin Di Lakh Lakh Badhaiyan!</title>
  <style>
    body {
      margin: 0;
      padding: 0;
      background: linear-gradient(to top right, #fdf6e3, #ffe6f0);
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      text-align: center;
      color: #5e2a4d;
      overflow-x: hidden;
    }
    h1 {
      font-size: 2.5rem;
      margin-top: 50px;
      animation: glow 2s infinite alternate;
    }
    @keyframes glow {
      from { text-shadow: 0 0 10px #ffb3d1; }
      to { text-shadow: 0 0 20px #ff66a3; }
    }
    .cake {
      position: relative;
      width: 150px;
      height: 200px;
      margin: 50px auto;
    }
    .cake .candles {
      position: absolute;
      top: 10px;
      left: 50%;
      transform: translateX(-50%);
      display: flex;
      gap: 10px;
    }
    .cake .candles div {
      width: 10px;
      height: 30px;
      background: #ffcccb;
      border-radius: 2px;
      position: relative;
    }
    .cake .candles div::before {
      content: '';
      position: absolute;
      top: -10px;
      left: 50%;
      transform: translateX(-50%);
      width: 10px;
      height: 15px;
      background: orange;
      border-radius: 50%;
      animation: flicker 0.3s infinite alternate;
    }
    @keyframes flicker {
      from { opacity: 1; }
      to { opacity: 0.3; }
    }
    .cake-body {
      width: 150px;
      height: 100px;
      background: #ff99cc;
      border-radius: 10px;
      position: absolute;
      bottom: 0;
      left: 0;
    }
    button {
      padding: 10px 20px;
      margin-top: 30px;
      background-color: #ff66a3;
      border: none;
      border-radius: 5px;
      color: white;
      font-size: 1rem;
      cursor: pointer;
      box-shadow: 0 0 10px #ffb3d1;
    }
    .message {
      max-width: 600px;
      margin: 30px auto;
      font-size: 1.2rem;
      line-height: 1.8;
      padding: 0 20px;
    }
    .stars {
      position: fixed;
      width: 100%;
      height: 100%;
      top: 0;
      left: 0;
      pointer-events: none;
      z-index: -1;
    }
    .star {
      position: absolute;
      width: 2px;
      height: 2px;
      background: white;
      animation: twinkle 2s infinite;
    }
    @keyframes twinkle {
      0%, 100% { opacity: 0.2; }
      50% { opacity: 1; }
    }
  </style>
</head>
<body>
  <h1>Ap nu Janmdin Di Lakh Lakh Badhaiyan! 🎉</h1>

  <div class="cake">
    <div class="candles" id="candles">
      <div></div>
      <div></div>
      <div></div>
    </div>
    <div class="cake-body"></div>
  </div>

  <button onclick="blowCandles()">Blow the Candles 🎂</button>

  <div class="message">
    <p><strong>Ap nu janmdin di lakh lakh badhaiyan, Didi Ji!</strong></p>
    <p>Wishing you a day filled with joy, laughter, and unforgettable moments.<br>
    May all your dreams come true and the year ahead bring you success, peace, and happiness.</p>
    <p>Have a wonderful birthday! 🎂✨</p>
  </div>

  <div class="stars" id="stars"></div>

  <script>
    function blowCandles() {
      document.getElementById("candles").style.display = "none";
      alert("✨ Make a wish, Didi Ji! ✨");
    }

    const starsContainer = document.getElementById("stars");
    for (let i = 0; i < 100; i++) {
      const star = document.createElement("div");
      star.className = "star";
      star.style.top = Math.random() * 100 + "%";
      star.style.left = Math.random() * 100 + "%";
      starsContainer.appendChild(star);
    }
  </script>
</body>
</html>
