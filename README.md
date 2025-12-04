# White_mask
الفلسفة و المنهجيات 
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>White Mask Link</title>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;800&display=swap" rel="stylesheet">
  <style>
    html, body {
      height: 100%;
      margin: 0;
      font-family: 'Inter', sans-serif;
      background: radial-gradient(circle at top, #1e293b, #0f172a);
      display: flex;
      align-items: center;
      justify-content: center;
      overflow: hidden;
    }
    .card {
      width: 100%;
      max-width: 500px;
      padding: 40px;
      border-radius: 30px;
      background: rgba(255,255,255,0.08);
      box-shadow: 0 20px 50px rgba(0,0,0,0.7);
      backdrop-filter: blur(12px);
      border: 2px solid gold;
      text-align: center;
      position: relative;
      transition: 0.3s;
    }
    .mask-link {
      display: flex;
      flex-direction: column;
      align-items: center;
      text-decoration: none;
      gap: 18px;
      padding: 25px;
      border-radius: 25px;
      background: rgba(255,255,255,0.05);
      transition: 0.3s;
      border: 2px solid #8ec5ff;
    }
    .emoji-wrap {
      width: 150px;
      height: 150px;
      border-radius: 50%;
      display: flex;
      align-items: center;
      justify-content: center;
      background: #fff;
      border: 6px solid rgba(255,255,255,0.2);
      box-shadow: 0 10px 30px rgba(0,0,0,0.5);
      animation: float 3s ease-in-out infinite;
    }
    .emoji { font-size: 75px; }
    @keyframes float {
      0% { transform: translateY(0); }
      50% { transform: translateY(-10px); }
      100% { transform: translateY(0); }
    }
    .cta {
      margin-top: 20px;
      padding: 14px 28px;
      border-radius: 999px;
      background: linear-gradient(90deg,#7ce7c7,#8ec5ff);
      color: #042033;
      font-weight: 900;
      font-size: 18px;
      text-decoration: none;
      box-shadow: 0 8px 25px rgba(0,0,0,0.5), 0 0 15px gold;
      transition: 0.2s;
      cursor: pointer;
    }
    .golden-msg {
      animation: shine 2s infinite alternate, pulse 3s infinite alternate;
      text-shadow: 0 0 20px gold, 0 0 40px #ffcc00, 0 0 60px orange;
    }
    @keyframes shine {
      0% { text-shadow:0 0 5px #FFD700; }
      100% { text-shadow:0 0 60px #FFD700, 0 0 30px #FF8C00; }
    }
    @keyframes pulse {
      0% { transform: scale(1); opacity: 0.9; }
      50% { transform: scale(1.08); opacity: 1; }
      100% { transform: scale(1); opacity: 0.95; }
    }
  </style>
</head>
<body>

<audio id="bgMusic" src="https://www.soundhelix.com/examples/mp3/SoundHelix-Song-1.mp3" loop></audio>

<div class="card">
  <div class="mask-link">
    <div class="emoji-wrap"><div class="emoji">😷</div></div>
    <div class="message">i wish you a healthy and wealthy life, teacher</div>
  </div>
  <button class="cta">Click for more</button>
</div>

<script>
const btn = document.querySelector('.cta');
const music = document.getElementById('bgMusic');

btn.addEventListener('click', (e)=>{
  e.preventDefault(); 
  music.play();

  for (let i = 0; i < 80; i++) {
    const m = document.createElement('div');
    m.textContent = '😷';
    m.style.position = 'fixed';
    m.style.left = Math.random() * 100 + 'vw';
    m.style.top = '100vh';
    m.style.fontSize = 25 + Math.random() * 35 + 'px';
    m.style.transition = '3.5s';
    m.style.zIndex = '999';
    document.body.appendChild(m);
    setTimeout(() => {
      m.style.transform = `translateY(-140vh) rotate(${Math.random()*800}deg)`;
      m.style.opacity = '0';
    }, 60);
    setTimeout(() => m.remove(), 3800);
  }

  document.querySelector('.card').style.opacity = '0';

  setTimeout(() => {
    const bigMsg = document.createElement('div');
    bigMsg.textContent = 'نتمنى لك الشفاء يا أستاذ مهدي';
    bigMsg.classList.add('golden-msg');
    bigMsg.style.cssText = `
      position:fixed; inset:0; display:flex;
      align-items:center; justify-content:center;
      background:rgba(0,0,0,0.55);
      font-size:70px; font-weight:900;
      color:gold; opacity:0; transition:2s; z-index:1000;
    `;
    document.body.appendChild(bigMsg);
    setTimeout(() => bigMsg.style.opacity = 1, 100);
  }, 900);

  setTimeout(()=> window.location.href='nextpage.html',7000);
});
</script>
</body>
</html> 