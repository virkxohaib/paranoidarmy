<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <title>Rainbow Animation</title>
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <style>
    html, body {
      margin: 0;
      background: #000;
      color: #fff;
      font-family: system-ui, sans-serif;
    }
    header {
      background: #111;
      padding: 1rem;
      display: flex;
      justify-content: center;
      gap: 2rem;
      font-weight: bold;
      text-transform: uppercase;
      position: sticky;
      top: 0;
    }
    header a {
      color: #fff;
      text-decoration: none;
      transition: color 0.3s;
    }
    header a:hover {
      color: cyan;
    }
    main {
      min-height: 100vh;
      display: grid;
      place-items: center;
    }
    h1, h2 {
      text-transform: uppercase;
      font-weight: bold;
      background: linear-gradient(
        270deg,
        red, orange, yellow, green, cyan, blue, violet, magenta
      );
      background-size: 1600% 1600%;
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      animation: rainbowShift 10s linear infinite, glowPulse 2s ease-in-out infinite;
    }
    h1 { font-size: clamp(2rem, 10vw, 8rem); }
    h2 { font-size: clamp(1.5rem, 6vw, 4rem); }
    section {
      min-height: 100vh;
      display: grid;
      place-items: center;
    }
    @keyframes rainbowShift {
      0% { background-position: 0% 50%; }
      50% { background-position: 100% 50%; }
      100% { background-position: 0% 50%; }
    }
    @keyframes glowPulse {
      0%, 100% { text-shadow: 0 0 10px #fff, 0 0 20px #ff00ff; }
      50% { text-shadow: 0 0 20px #00ffff, 0 0 40px #ffff00; }
    }
  </style>
</head>
<body>
  <header>
    <a href="#raahim">For Raahim</a>
    <a href="#raafay">For Raafay</a>
    <a href="#bhatti">For Bhatti Brothers</a>
  </header>

  <main>
    <h1>Main Message</h1>
  </main>

  <section id="raahim">
    <h2>[Teray Muu ch LUL]</h2>
  </section>

  <section id="raafay">
    <h2>[Abbay na phir bund mari ha na teri aj]</h2>
  </section>

  <section id="bhatti">
    <h2>[Tusi lul wekhan aye  aithay front tay v tyaday wastay c]</h2>
  </section>
</body>
</html>
