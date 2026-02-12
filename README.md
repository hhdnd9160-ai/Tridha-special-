<!DOCTYPE html><html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>For Tridha 💛</title>
<style>
*{box-sizing:border-box}
body{
  margin:0; min-height:100vh; overflow:hidden;
  font-family:'Segoe UI',system-ui,sans-serif;
  background: radial-gradient(circle at top, #ffe6ef, #c9f7ff 60%, #ffffff);
  display:flex; align-items:center; justify-content:center;
}
.stage{
  width:92%; max-width:380px; background:#fff; border-radius:26px;
  box-shadow:0 22px 50px rgba(0,0,0,.25);
  padding:24px; text-align:center; position:relative; overflow:hidden;
}
.page{display:none}
.page.active{display:block}
.title{font-size:22px;margin:6px 0}
.name{font-size:20px;font-weight:700;color:#ff7aa2}
.msg{font-size:15px;line-height:1.75;margin-top:14px}
.btn{
  margin-top:18px;padding:12px 26px;border:0;border-radius:28px;
  background:linear-gradient(135deg,#ff8fb3,#ff5c8a);
  color:#fff;font-size:15px;cursor:pointer
}
/* animations */
.heart{position:absolute;bottom:-20px;font-size:14px;animation:float 6s linear infinite;opacity:.9}
@keyframes float{to{transform:translateY(-120vh);opacity:0}}
.spark{position:absolute;width:6px;height:6px;border-radius:50%;animation:boom 1.2s ease-out forwards}
@keyframes boom{from{transform:scale(0);opacity:1}to{transform:scale(6);opacity:0}}
/* teddy */
.teddy{font-size:56px}
.kiss{animation:kiss 1.6s infinite}
@keyframes kiss{0%,100%{transform:scale(1)}50%{transform:scale(1.08)}}
.blush{filter:drop-shadow(0 0 6px #ff9ecb)}
/* password */
input{padding:10px;border-radius:12px;border:1px solid #ddd;width:100%;margin-top:12px}
</style>
</head>
<body>
<div class="stage"><!-- PAGE 1 --><div class="page active" id="p1">
  <h1 class="title">My Dearest Friend 💛</h1>
  <div class="name">Tridha</div>
  <p class="msg">
    I know right now you need someone close, someone who truly understands — and that someone is me 🤍<br>
    You can tap here and see what comes next.
  </p>
  <button class="btn" onclick="go(2)">Tap to continue ✨</button>
</div><!-- PAGE 2 FIREWORK --><div class="page" id="p2">
  <p class="msg">A little sparkle for you ✨</p>
  <button class="btn" onclick="go(3)">Next 💖</button>
</div><!-- PAGE 3 TEDDY + MESSAGE --><div class="page" id="p3">
  <div class="teddy kiss blush">🧸💋🌸</div>
  <p class="msg">
    This is Day 1 of your period, and I know it can be uncomfortable and tiring.
    Still, you smile, you try, and that makes you incredibly special.
    Your presence brings warmth, your heart brings peace, and your existence truly makes things better.
  </p>
  <button class="btn" onclick="go(4)">One more 💛</button>
</div><!-- PAGE 4 LIFETIME PROMISE --><div class="page" id="p4">
  <p class="msg">
    You matter to me more than you realize. Not just during your periods, but through your entire life.
    I promise to stay by your side, to care for you, and to face every problem together.
    No matter what comes our way, we will talk, understand, and resolve things calmly — together.
    Please don’t worry, you are never alone.
  </p>
  <button class="btn" onclick="go(5)">Final surprise 🔐</button>
</div><!-- PAGE 5 PASSWORD --><div class="page" id="p5">
  <p class="msg">🧸💗✨ This page is protected ✨💗🧸</p>
  <input id="pass" placeholder="Enter password" />
  <button class="btn" onclick="checkPass()">Unlock 💞</button>
</div><!-- PAGE 6 FINAL --><div class="page" id="p6">
  <div class="teddy blush">🧸🌈💗</div>
  <p class="msg">
    I want us to create beautiful memories, to grow together, and to live a healthy, positive life side by side.
    Laughing, learning, supporting, and understanding each other better with time.
    Whatever the future holds, I hope it’s filled with peace, care, and moments that make us genuinely happy.
  </p>
</div></div><script>
function go(n){
 document.querySelectorAll('.page').forEach(p=>p.classList.remove('active'));
 document.getElementById('p'+n).classList.add('active');
 fireworks();
}

function fireworks(){
 for(let i=0;i<18;i++){
  const s=document.createElement('div');s.className='spark';
  s.style.left=(40+Math.random()*20)+'%';
  s.style.top=(30+Math.random()*30)+'%';
  s.style.background=['#ff7aa2','#ffd166','#06d6a0','#4cc9f0','#c77dff'][Math.floor(Math.random()*5)];
  document.body.appendChild(s);setTimeout(()=>s.remove(),1200);
 }
}

function checkPass(){
 const v=document.getElementById('pass').value.trim();
 if(v==="I am always there for u") go(6);
 else alert('Hint: a promise that never changes 🤍');
}

setInterval(()=>{
 const h=document.createElement('div');h.className='heart';h.textContent='💗';
 h.style.left=Math.random()*100+'%';h.style.animationDuration=(4+Math.random()*4)+'s';
 document.body.appendChild(h);setTimeout(()=>h.remove(),8000);
},700);
</script></body>
</html>
