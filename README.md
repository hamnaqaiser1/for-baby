<!doctype html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1"/>
  <title>A Gift For You 💐</title>
  <style>
    :root{
      --bg1:#fff5fb;
      --bg2:#f2fbff;
      --text:#222;
      --accent:#ff4d8d;
      --accent2:#6c63ff;
      --card:#ffffffcc;
      --shadow: 0 20px 60px rgba(0,0,0,.12);
    }
    *{box-sizing:border-box}
    body{
      margin:0;
      min-height:100vh;
      display:flex;
      align-items:center;
      justify-content:center;
      font-family: system-ui, -apple-system, Segoe UI, Roboto, Helvetica, Arial, sans-serif;
      color:var(--text);
      background: radial-gradient(1200px 800px at 20% 10%, var(--bg1), transparent 60%),
                  radial-gradient(1200px 800px at 80% 90%, var(--bg2), transparent 60%),
                  linear-gradient(135deg, #fff, #fafafa);
      overflow:hidden;
    }

    .card{
      width:min(920px, 94vw);
      background:var(--card);
      border:1px solid rgba(255,255,255,.6);
      backdrop-filter: blur(10px);
      border-radius:28px;
      box-shadow: var(--shadow);
      padding: clamp(18px, 3vw, 34px);
      display:grid;
      grid-template-columns: 1.1fr .9fr;
      gap: clamp(18px, 3vw, 28px);
      align-items:center;
      position:relative;
      z-index:2;
    }
    @media (max-width: 800px){
      .card{grid-template-columns:1fr}
    }

    h1{
      margin:0 0 8px 0;
      font-size: clamp(26px, 3.4vw, 44px);
      line-height:1.05;
      letter-spacing:-.02em;
    }
    p{
      margin: 0 0 16px 0;
      font-size: clamp(15px, 1.6vw, 18px);
      opacity:.9;
    }
    .hint{
      margin-top:12px;
      font-size:13px;
      opacity:.7;
    }

    .btns{
      display:flex;
      gap:12px;
      flex-wrap:wrap;
      margin-top:18px;
    }
    button{
      border:0;
      padding: 12px 18px;
      border-radius: 14px;
      font-weight:700;
      cursor:pointer;
      transition: transform .15s ease, box-shadow .15s ease, opacity .15s ease;
      box-shadow: 0 10px 25px rgba(0,0,0,.12);
      font-size:16px;
      user-select:none;
    }
    button:active{transform: scale(.98)}
    .yes{
      background: linear-gradient(135deg, var(--accent), #ff8bb7);
      color:white;
    }
    .no{
      background: #111;
      color:white;
      opacity:.92;
      position:relative;
    }
    .yes:hover{transform: translateY(-1px)}
    .no:hover{transform: translateY(-1px)}
    .badge{
      display:inline-flex;
      align-items:center;
      gap:8px;
      padding:8px 12px;
      border-radius:999px;
      background: rgba(0,0,0,.05);
      font-weight:600;
      width:fit-content;
      margin-bottom:12px;
    }

    /* Right side: character + flower */
    .scene{
      position:relative;
      height: 360px;
      border-radius:22px;
      background: linear-gradient(180deg, rgba(255,255,255,.8), rgba(255,255,255,.55));
      border: 1px solid rgba(255,255,255,.6);
      overflow:hidden;
      display:flex;
      align-items:center;
      justify-content:center;
    }
    .floor{
      position:absolute;
      bottom:-40px;
      width:140%;
      height:120px;
      background: radial-gradient(closest-side, rgba(255,77,141,.18), transparent 70%),
                  radial-gradient(closest-side, rgba(108,99,255,.14), transparent 70%);
    }

    /* Simple cute character */
    .char{
      width: 160px;
      height: 200px;
      position:absolute;
      left: 10%;
      bottom: 40px;
      transform-origin: bottom center;
      transition: transform .25s ease;
    }
    .head{
      width:110px; height:110px;
      background:#ffe2d1;
      border-radius: 38% 38% 45% 45%;
      position:absolute;
      left:25px; top:0;
      box-shadow: inset 0 -10px 0 rgba(0,0,0,.03);
    }
    .eye{
      width:12px; height:18px;
      background:#222;
      border-radius:999px;
      position:absolute;
      top:45px;
    }
    .eye.left{left:32px}
    .eye.right{right:32px}
    .mouth{
      width:24px; height:10px;
      border:3px solid #c45;
      border-top:0;
      border-left:0;
      border-right:0;
      border-radius:0 0 999px 999px;
      position:absolute;
      left:43px; top:72px;
      opacity:.9;
      transition: all .25s ease;
    }
    .body{
      width:120px; height:110px;
      background:#8fd3ff;
      border-radius: 24px;
      position:absolute;
      left:20px; top:96px;
      box-shadow: inset 0 -10px 0 rgba(0,0,0,.04);
    }
    .arm{
      width:40px; height:18px;
      background:#ffe2d1;
      border-radius:999px;
      position:absolute;
      top: 120px;
    }
    .arm.left{left:-2px; transform: rotate(18deg)}
    .arm.right{right:-2px; transform: rotate(-18deg)}
    .tear{
      position:absolute;
      width:10px; height:16px;
      background: linear-gradient(#8fd3ff, #5fb8ff);
      border-radius: 999px;
      left: 38px;
      top: 58px;
      opacity:0;
      transform: translateY(-8px);
      transition: opacity .2s ease;
    }
    .cry .tear{opacity:1; animation: drop 1.1s ease-in-out infinite;}
    .cry .mouth{
      width:26px;
      height:16px;
      border:3px solid #c45;
      border-bottom:0;
      border-left:0;
      border-right:0;
      border-radius: 999px 999px 0 0;
      top: 78px;
      left: 41px;
      transform: rotate(180deg);
    }
    @keyframes drop{
      0%{transform: translateY(-8px); opacity:.0}
      15%{opacity:1}
      100%{transform: translateY(22px); opacity:0}
    }

    /* Flower */
    .flowerWrap{
      position:absolute;
      right: 8%;
      bottom: 40px;
      width: 220px;
      height: 260px;
      display:flex;
      align-items:center;
      justify-content:center;
      transform-origin: bottom center;
      transition: transform .3s ease;
    }
    .stem{
      width:10px; height:160px;
      background: linear-gradient(#2fbf71, #1f9a58);
      border-radius:999px;
      position:absolute;
      bottom: 0;
      left: calc(50% - 5px);
    }
    .leaf{
      width:60px; height:30px;
      background: linear-gradient(#35d07a, #22a963);
      border-radius: 999px 999px 999px 0;
      position:absolute;
      bottom: 70px;
      left: 52%;
      transform: rotate(-20deg);
    }
    .leaf.two{
      left: 18%;
      transform: rotate(160deg);
      bottom: 90px;
      width:54px;
      height:26px;
    }
    .center{
      width:34px; height:34px;
      background: radial-gradient(circle at 30% 30%, #ffe16a, #ffb703);
      border-radius:999px;
      position:absolute;
      top: 54px;
      left: calc(50% - 17px);
      box-shadow: 0 10px 18px rgba(0,0,0,.12);
      transform: scale(.6);
      transition: transform .4s cubic-bezier(.2,1,.2,1);
    }
    .petal{
      width:70px; height:70px;
      background: radial-gradient(circle at 30% 30%, #ffd1e2, #ff4d8d);
      border-radius: 18px 80px 18px 80px;
      position:absolute;
      top: 32px;
      left: calc(50% - 35px);
      transform-origin: 50% 70%;
      transform: rotate(var(--r)) translateY(12px) scale(.55);
      filter: drop-shadow(0 10px 12px rgba(0,0,0,.10));
      transition: transform .5s cubic-bezier(.2,1,.2,1);
    }
    .closed .petal{
      transform: rotate(var(--r)) translateY(0px) scale(.15);
      opacity:.75;
    }
    .closed .center{transform: scale(.15); opacity:.8}
    .open .petal{
      transform: rotate(var(--r)) translateY(12px) scale(.75);
      opacity:1;
    }
    .open .center{transform: scale(.85);}

    .accepted .flowerWrap{transform: translateY(-6px) scale(1.02);}
    .accepted .char{transform: rotate(-2deg) translateY(-2px);}

    /* Confetti */
    .confetti{
      position:fixed;
      inset:0;
      pointer-events:none;
      overflow:hidden;
      z-index:3;
    }
    .confetti i{
      position:absolute;
      top:-10vh;
      width:10px;
      height:14px;
      border-radius:2px;
      opacity:.95;
      animation: fall linear forwards;
      transform: rotate(0deg);
    }
    @keyframes fall{
      to { transform: translateY(120vh) rotate(720deg); }
    }

    /* Floating hearts (starts only after Yes) */
    .hearts{
      position:fixed;
      inset:0;
      pointer-events:none;
      overflow:hidden;
      z-index:1;
      opacity:0;
      transition: opacity .25s ease;
    }
    .hearts.on{opacity:1;}
    .hearts span{
      position:absolute;
      bottom:-10vh;
      font-size: 18px;
      opacity:.85;
      animation: floatUp linear forwards;
      filter: drop-shadow(0 10px 14px rgba(0,0,0,.12));
    }
    @keyframes floatUp{
      to{
        transform: translateY(-120vh) translateX(var(--drift));
        opacity:0;
      }
    }

    /* Big romantic overlay text */
    .loveOverlay{
      position:fixed;
      inset:0;
      display:flex;
      align-items:center;
      justify-content:center;
      pointer-events:none;
      z-index:4;
      opacity:0;
      transform: scale(.95);
      transition: opacity .25s ease, transform .25s ease;
    }
    .loveOverlay.show{
      opacity:1;
      transform: scale(1);
    }
    .loveBubble{
      width:min(860px, 92vw);
      text-align:center;
      padding: 18px 18px;
      border-radius: 24px;
      background: rgba(255,255,255,.72);
      border: 1px solid rgba(255,255,255,.75);
      backdrop-filter: blur(12px);
      box-shadow: var(--shadow);
    }
    .loveBubble h2{
      margin:0;
      font-size: clamp(28px, 4.2vw, 56px);
      line-height:1.02;
      letter-spacing:-.02em;
      animation: pop 900ms cubic-bezier(.2,1.2,.2,1) both;
      background: linear-gradient(135deg, #ff4d8d, #6c63ff);
      -webkit-background-clip: text;
      background-clip: text;
      color: transparent;
    }
    .loveBubble p{
      margin:10px 0 0 0;
      font-size: clamp(14px, 1.7vw, 18px);
      opacity:.85;
    }
    @keyframes pop{
      0%{transform: translateY(12px) scale(.92); opacity:0}
      60%{transform: translateY(-2px) scale(1.03); opacity:1}
      100%{transform: translateY(0) scale(1); opacity:1}
    }

    .footerNote{
      margin-top: 10px;
      font-size: 12px;
      opacity: .65;
    }
  </style>
</head>
<body>
  <div class="hearts" id="hearts"></div>
  <div class="confetti" id="confetti"></div>

  <div class="loveOverlay" id="loveOverlay" aria-hidden="true">
    <div class="loveBubble">
      <h2 id="loveBig">I love you my boobiee forever ❤️</h2>
      <p id="loveSmall">You just made my heart do a happy dance 🥹💖</p>
    </div>
  </div>

  <div class="card" role="main">
    <div>
      <div class="badge">💝 Virtual Flowers</div>
      <h1 id="title">Here is a gift for you, my boobiee 💐</h1>
      <p id="subtitle">Will you accept it? ❤️</p>

      <div class="btns">
        <button class="yes" id="yesBtn">Yes ✅</button>
        <button class="no" id="noBtn">No 🙈</button>
      </div>

      <div class="hint" id="hint">Tip: If you say no… someone might cry 🥺</div>
      <div class="footerNote">Made with love 💗</div>
    </div>

    <div class="scene" aria-label="Cute animation scene">
      <div class="floor"></div>

      <div class="char" id="char">
        <div class="head">
          <div class="eye left"></div>
          <div class="eye right"></div>
          <div class="tear"></div>
          <div class="mouth"></div>
        </div>
        <div class="body"></div>
        <div class="arm left"></div>
        <div class="arm right"></div>
      </div>

      <div class="flowerWrap closed" id="flower">
        <div class="stem"></div>
        <div class="leaf"></div>
        <div class="leaf two"></div>
        <div class="petal" style="--r: 0deg;"></div>
        <div class="petal" style="--r: 60deg;"></div>
        <div class="petal" style="--r: 120deg;"></div>
        <div class="petal" style="--r: 180deg;"></div>
        <div class="petal" style="--r: 240deg;"></div>
        <div class="petal" style="--r: 300deg;"></div>
        <div class="center"></div>
      </div>
    </div>
  </div>

<script>
  const title = document.getElementById("title");
  const subtitle = document.getElementById("subtitle");
  const hint = document.getElementById("hint");
  const noBtn = document.getElementById("noBtn");
  const yesBtn = document.getElementById("yesBtn");
  const char = document.getElementById("char");
  const flower = document.getElementById("flower");
  const confetti = document.getElementById("confetti");
  const hearts = document.getElementById("hearts");
  const loveOverlay = document.getElementById("loveOverlay");

  let noCount = 0;
  let accepted = false;
  let heartsInterval = null;

  function makeConfetti(amount = 140){
    confetti.innerHTML = "";
    for(let i=0;i<amount;i++){
      const piece = document.createElement("i");
      const left = Math.random()*100;
      const delay = Math.random()*0.4;
      const dur = 2.6 + Math.random()*1.8;
      const size = 7 + Math.random()*8;

      piece.style.left = left + "vw";
      piece.style.animationDelay = delay + "s";
      piece.style.animationDuration = dur + "s";
      piece.style.width = size + "px";
      piece.style.height = (size*1.3) + "px";
      piece.style.background = `hsl(${Math.floor(Math.random()*360)}, 85%, 60%)`;

      confetti.appendChild(piece);
      piece.style.animationName = "fall";
    }
    setTimeout(()=> confetti.innerHTML = "", 5200);
  }

  function spawnHeart(){
    const h = document.createElement("span");
    // mix of hearts
    const heartsSet = ["❤️","💖","💗","💕","💘","💞"];
    h.textContent = heartsSet[Math.floor(Math.random()*heartsSet.length)];

    const left = Math.random()*100;
    const size = 14 + Math.random()*22; // 14-36px
    const dur = 3.5 + Math.random()*3.5; // 3.5-7s
    const drift = (Math.random()*2 - 1) * 140; // -140px to +140px

    h.style.left = left + "vw";
    h.style.fontSize = size + "px";
    h.style.animationDuration = dur + "s";
    h.style.setProperty("--drift", drift + "px");

    hearts.appendChild(h);
    // cleanup after animation
    setTimeout(()=> h.remove(), (dur * 1000) + 200);
  }

  function startHearts(){
    hearts.classList.add("on");
    // create a nice stream
    if(heartsInterval) return;
    heartsInterval = setInterval(spawnHeart, 220);
    // a small burst at start
    for(let i=0;i<14;i++) setTimeout(spawnHeart, i*60);
  }

  function moveNoButton(){
    const card = document.querySelector(".card");
    const rect = card.getBoundingClientRect();

    const padding = 20;
    const maxX = rect.width - noBtn.offsetWidth - padding;
    const maxY = rect.height - noBtn.offsetHeight - padding;

    const x = padding + Math.random()*Math.max(0, maxX - padding);
    const y = padding + Math.random()*Math.max(0, maxY - padding);

    noBtn.style.position = "absolute";
    noBtn.style.left = x + "px";
    noBtn.style.top = y + "px";
  }

  noBtn.addEventListener("click", () => {
    if(accepted) return;
    noCount++;

    char.classList.add("cry");
    title.textContent = "Oh no… 🥺";
    subtitle.textContent = "Please don’t say no 😭";
    hint.textContent = "The more you say no, the harder it gets 🙈";

    if(noCount >= 1) moveNoButton();
    if(noCount >= 3) noBtn.style.opacity = "0.75";
    if(noCount >= 5) noBtn.style.opacity = "0.6";
  });

  yesBtn.addEventListener("click", () => {
    if(accepted) return;
    accepted = true;

    // Update left text + open flower
    char.classList.remove("cry");
    title.textContent = "I love you my boobiee 💖";
    subtitle.textContent = "Thank you for accepting my flowers 💐";
    hint.textContent = "Confetti + hearts just for you 🎉❤️";

    flower.classList.remove("closed");
    flower.classList.add("open");
    document.body.classList.add("accepted");

    // Confetti + hearts + big overlay
    makeConfetti(180);
    startHearts();

    loveOverlay.classList.add("show");
    // Keep it on screen; if you want it to fade after some time, uncomment below:
    // setTimeout(()=> loveOverlay.classList.remove("show"), 7000);

    // Disable No
    noBtn.disabled = true;
    noBtn.style.opacity = "0.35";
    noBtn.style.cursor = "not-allowed";
  });

  // start with flower closed
  flower.classList.add("closed");
</script>
</body>
</html>
