# Pratuus-dream-world-
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#f9e4eb">
<title>Pratuu's Dream World ❤️</title>

<style>
@import url('https://fonts.googleapis.com/css2?family=Great+Vibes&family=Playfair+Display:wght@400;600;700&family=Poppins:wght@300;400;500;600&display=swap');

*{margin:0;padding:0;box-sizing:border-box}
html{scroll-behavior:smooth}
body{font-family:Poppins,sans-serif;background:#fff8f6;color:#593849;overflow-x:hidden}
button{font-family:inherit;cursor:pointer}
section{text-align:center;padding:85px 20px}
.script{font-family:'Great Vibes',cursive}
h1,h2,h3{font-family:'Playfair Display',serif}
.heading{font-size:clamp(30px,7vw,48px);color:#874b66;margin:12px 0}
.small{font-size:10px;letter-spacing:4px;color:#b4778e}
.sub{font-size:13px;line-height:2;color:#987d89;max-width:550px;margin:15px auto 30px}
.btn{border:1px solid #e3bd8c;background:linear-gradient(135deg,#d99aaf,#b96e8a);color:white;padding:14px 28px;border-radius:35px;box-shadow:0 8px 25px #b96e8a35;transition:.3s}
.btn:hover{transform:translateY(-4px)}
.divider{width:65px;height:2px;background:#d5ad78;margin:20px auto}

/* INTRO */
#intro{position:fixed;inset:0;z-index:1000;background:radial-gradient(circle,#fff8f6,#f0cbd9);display:flex;flex-direction:column;justify-content:center;align-items:center;text-align:center;padding:20px;transition:1s}
#intro.hide{opacity:0;visibility:hidden}
.intro-heart{font-size:65px;animation:beat 1.3s infinite}
#intro h1{font-size:clamp(45px,10vw,75px);color:#a65377;margin:15px}
#intro p{font-size:13px;margin:10px 0 25px}
@keyframes beat{50%{transform:scale(1.2)}}

/* HERO */
.hero{min-height:100svh;background:linear-gradient(145deg,#fff5f5,#f0d0dc,#f6e4dc);display:flex;align-items:center;justify-content:center;position:relative;overflow:hidden;padding:40px 20px}
.hero:before,.hero:after{content:"";position:absolute;border:1px solid #c58b9d66;width:280px;height:280px;border-radius:50%;animation:spin 25s linear infinite}
.hero:after{width:360px;height:360px;animation-direction:reverse}
@keyframes spin{to{transform:rotate(360deg)}}
.hero-content{position:relative;z-index:2;max-width:650px}
.hero .script{font-size:clamp(45px,10vw,75px);color:#ae6580}
.hero h1{font-size:clamp(45px,12vw,85px);line-height:1.12;color:#704052}
.hero p{font-size:13px;line-height:2;margin:20px 0;color:#805a6b}
.hero-date{letter-spacing:4px;font-size:11px;color:#9b6b79;margin:22px}

/* EFFECTS */
.float{position:fixed;bottom:-40px;z-index:4;pointer-events:none;animation:floatup linear forwards}
@keyframes floatup{to{transform:translateY(-115vh) rotate(400deg);opacity:0}}
.petal{position:fixed;top:-30px;z-index:3;pointer-events:none;animation:fall linear forwards}
@keyframes fall{to{transform:translateY(110vh) rotate(650deg);opacity:0}}

/* COUNTDOWN */
.countdown{background:#fffaf7}
.timer{display:flex;justify-content:center;gap:12px;flex-wrap:wrap;margin:30px}
.timebox{min-width:75px;padding:20px 12px;border-radius:16px;background:#f8e7ed;border:1px solid #ecd2dd}
.timebox strong{display:block;font-size:30px;color:#a45f7b;font-family:'Playfair Display'}
.timebox span{font-size:9px;letter-spacing:2px}

/* GALLERY */
.memories{background:#f9edf1}
.gallery{max-width:900px;margin:35px auto;display:grid;grid-template-columns:repeat(2,1fr);gap:22px}
.photo{background:white;padding:9px 9px 20px;box-shadow:0 12px 28px #75495a20;transform:rotate(-2deg);transition:.4s}
.photo:nth-child(even){transform:rotate(2deg)}
.photo:hover{transform:rotate(0) scale(1.04)}
.photo img{width:100%;height:230px;object-fit:cover;display:block}
.photo p{font-family:'Great Vibes';font-size:25px;color:#a75e7b;margin-top:12px}
@media(max-width:520px){.photo img{height:155px}.gallery{gap:12px}}

/* LOVE LETTER */
.letter{background:linear-gradient(145deg,#fff7f2,#f5e0e8)}
.envelope{max-width:520px;margin:30px auto;padding:30px 22px;background:#fffaf1;border:1px solid #e6c99e;box-shadow:0 15px 40px #7c4a5420}
.letter-content{display:none;text-align:left;white-space:pre-line;line-height:2.1;font-family:'Playfair Display';font-size:15px;color:#795364;margin-top:25px}
.letter-content.show{display:block;animation:appear 1s}
@keyframes appear{from{opacity:0;transform:translateY(15px)}to{opacity:1;transform:none}}

/* REASONS */
.reasons{background:#fff9f7}
.reason-grid{max-width:900px;margin:30px auto;display:grid;grid-template-columns:repeat(4,1fr);gap:12px}
.reason{background:#fff0f4;border:1px solid #efd6df;border-radius:15px;padding:17px 7px;min-height:95px;display:flex;align-items:center;justify-content:center;flex-direction:column;gap:8px;transition:.3s}
.reason:hover{transform:translateY(-5px);background:#f7e0e8}
.reason b{font-family:'Playfair Display';font-size:20px;color:#b36b86}
.reason span{font-size:11px;color:#805e6e}
@media(max-width:520px){.reason-grid{grid-template-columns:repeat(3,1fr)}}

/* GIFT */
.gift-section{background:linear-gradient(145deg,#f8e5eb,#fff7f4)}
.gift{font-size:100px;display:inline-block;animation:bounce 2s infinite;cursor:pointer}
@keyframes bounce{50%{transform:translateY(-12px) rotate(4deg)}}
.gift-message{display:none;max-width:500px;margin:25px auto;font-family:'Playfair Display';font-size:20px;line-height:2;color:#89566c}
.gift-message.show{display:block;animation:appear 1s}

/* BIRTHDAY */
.celebrate{background:linear-gradient(145deg,#402239,#79445e);color:white;overflow:hidden}
.celebrate .heading{color:#f7dce6}
.celebrate .sub{color:#f2dce5}
.celebrate .script{font-size:clamp(45px,10vw,75px);color:#f3d5a8}
.cake{font-size:90px;animation:bounce 2s infinite}

/* END */
.final{background:linear-gradient(145deg,#fff6f1,#f0d9e3);padding:100px 20px}
.final .script{font-size:clamp(40px,9vw,65px);color:#a65377}
footer{background:#402239;color:#f6dce5;padding:27px;text-align:center;font-size:11px;letter-spacing:2px}
.music{position:fixed;right:15px;bottom:16px;z-index:20;width:48px;height:48px;border-radius:50%;border:1px solid #dfb9c8;background:#fff8f5;color:#a75c79;font-size:20px;box-shadow:0 5px 18px #71425530}
.confetti{position:fixed;top:-20px;z-index:100;pointer-events:none;animation:conf 3.5s linear forwards}
@keyframes conf{to{transform:translateY(110vh) rotate(800deg);opacity:0}}
</style>
</head>

<body>

<!-- WELCOME -->
<div id="intro">
 <div class="intro-heart">💗</div>
 <div class="small">A LITTLE SURPRISE FOR YOU</div>
 <h1 class="script">Hey Beautiful!</h1>
 <p>A magical world created just for you...</p>
 <button class="btn" onclick="enterWorld()">Open Your Surprise ✨</button>
</div>

<button class="music" id="musicBtn" onclick="toggleMusic()">♫</button>

<!-- HERO -->
<header class="hero">
 <div class="hero-content">
  <div class="small">A WORLD MADE WITH LOVE</div>
  <div class="script">Welcome to</div>
  <h1>PRATUU'S<br>DREAM WORLD</h1>
  <div class="hero-date">✧ 23 DECEMBER 2026 ✧</div>
  <div class="divider"></div>
  <p>Some people make the world beautiful just by being in it.<br>And for me, that person is YOU. ❤️</p>
  <button class="btn" onclick="document.getElementById('countdown').scrollIntoView({behavior:'smooth'})">Explore Your World ↓</button>
 </div>
</header>

<!-- COUNTDOWN -->
<section class="countdown" id="countdown">
 <div class="small">THE SPECIAL DAY</div>
 <h2 class="heading">Your Day Is Almost Here!</h2>
 <p class="sub">Counting every little moment until your beautiful day arrives.</p>
 <div class="timer" id="timer">
  <div class="timebox"><strong id="days">00</strong><span>DAYS</span></div>
  <div class="timebox"><strong id="hours">00</strong><span>HOURS</span></div>
  <div class="timebox"><strong id="minutes">00</strong><span>MINUTES</span></div>
  <div class="timebox"><strong id="seconds">00</strong><span>SECONDS</span></div>
 </div>
 <p style="color:#b58b57">✧ 23 December — A day made for you ✧</p>
</section>

<!-- MEMORIES -->
<section class="memories">
 <div class="small">LITTLE MOMENTS, BIG MEMORIES</div>
 <h2 class="heading">Our Beautiful Memories</h2>
 <p class="sub">Every picture holds a little piece of happiness. ❤️</p>
 <div class="gallery">
  <div class="photo"><img src="Snapchat-1576273468.jpg" alt="Memory 1"><p>A beautiful moment</p></div>
  <div class="photo"><img src="Snapchat-543809548.jpg" alt="Memory 2"><p>Forever in my heart</p></div>
  <div class="photo"><img src="Snapchat-1632423022.jpg" alt="Memory 3"><p>My favourite memories</p></div>
  <div class="photo"><img src="Snapchat-2018473043.jpg" alt="Memory 4"><p>Just you and me</p></div>
 </div>
</section>

<!-- LETTER -->
<section class="letter">
 <div class="small">SOMETHING FROM MY HEART</div>
 <h2 class="heading">A Letter For You</h2>
 <p class="sub">A few words that come straight from my heart...</p>
 <div class="envelope">
  <div style="font-size:45px">💌</div>
  <h3 style="color:#a65e7c;margin:10px">Dear My Beautiful Pratuu,</h3>
  <p style="font-size:12px;color:#aa8996;margin:12px">There is something I want to tell you...</p>
  <button class="btn" onclick="openLetter()">Open My Letter ❤️</button>
  <div class="letter-content" id="letterText">अगं माझ्या बाळा... 🥹❤️

तुझ्यासाठी काहीतरी खास बनवायचं होतं. म्हणून हा छोटासा प्रयत्न.

तुझ्या आयुष्यातला प्रत्येक दिवस आनंदाने भरलेला असावा. तुझ्या चेहऱ्यावरचं हसू कधीच कमी होऊ नये. तुझी प्रत्येक इच्छा पूर्ण व्हावी आणि तुला आयुष्यात भरपूर प्रेम, यश आणि सुख मिळावं.

कधी कधी शब्द कमी पडतात, पण तू माझ्यासाठी किती खास आहेस हे सांगायला मन नेहमीच उत्सुक असतं.

अशीच हसत राहा, माझ्या बाळा. तुझं हसू माझ्यासाठी खूप खास आहे. 😘

Happy Birthday in advance, my favourite person!

Forever yours,
तुझा ❤️</div>
 </div>
</section>

<!-- 23 REASONS -->
<section class="reasons">
 <div class="small">23 LITTLE REASONS</div>
 <h2 class="heading">Why You're So Special</h2>
 <p class="sub">Tap any heart to discover a reason. ❤️</p>
 <div class="reason-grid" id="reasonGrid"></div>
</section>

<!-- GIFT -->
<section class="gift-section">
 <div class="small">A SECRET WAITING FOR YOU</div>
 <h2 class="heading">One Last Surprise...</h2>
 <p class="sub">Something special is waiting inside this little gift.</p>
 <div class="gift" onclick="openGift()">🎁</div>
 <p style="font-size:12px;color:#a46b82">Tap the gift to open it ✨</p>
 <div class="gift-message" id="giftMessage">
  ✨ SURPRISE! ✨<br><br>
  You are one of the most beautiful parts of my world.<br>
  Never stop smiling, never stop dreaming and never stop being YOU! ❤️<br><br>
  You deserve all the happiness in this universe. 🌸
 </div>
</section>

<!-- CELEBRATION -->
<section class="celebrate">
 <div class="small" style="color:#e8c89c">A DAY FULL OF MAGIC</div>
 <div class="cake">🎂</div>
 <div class="script">Happy Birthday</div>
 <h2 class="heading">PRATUU! ❤️</h2>
 <p class="sub">May your life sparkle brighter than every star in the sky.</p>
 <button class="btn" onclick="celebrate()">LET'S CELEBRATE ✨</button>
</section>

<!-- END -->
<section class="final">
 <div class="small">ONE LAST THING</div>
 <div class="script">You are my favourite person...</div>
 <div class="divider"></div>
 <h2 style="font-family:'Playfair Display';font-size:25px">And you always will be. ❤️</h2>
 <p class="sub">A little world, a thousand feelings, and one very special girl.</p>
 <div style="font-size:40px">🌹 💗 🌹</div>
 <p class="script" style="font-size:36px;color:#a65d79;margin-top:25px">Made with love, just for you.</p>
</section>

<footer>
 MADE WITH ❤️ FOR PRATUU
 <p style="margin-top:10px">23 • 12 • 2026</p>
</footer>

<script>
// OPEN WEBSITE
function enterWorld(){
 document.getElementById('intro').classList.add('hide');
 window.scrollTo(0,0);
 startMusic();
}

// COUNTDOWN
function updateTimer(){
 const birthday=new Date(2026,11,23,0,0,0);
 const diff=birthday-new Date();
 if(diff<=0){
  document.getElementById('timer').innerHTML=
  '<h2 style="color:#a45f7b">IT IS YOUR SPECIAL DAY! 🎂</h2>';
  return;
 }
 document.getElementById('days').textContent=Math.floor(diff/86400000);
 document.getElementById('hours').textContent=Math.floor(diff%86400000/3600000);
 document.getElementById('minutes').textContent=Math.floor(diff%3600000/60000);
 document.getElementById('seconds').textContent=Math.floor(diff%60000/1000);
}
updateTimer();
setInterval(updateTimer,1000);

// LOVE LETTER
function openLetter(){
 document.getElementById('letterText').classList.toggle('show');
}

// REASONS
const reasons=[
"Your beautiful smile","Your cute nature","Your lovely eyes",
"Your sweet voice","Your little talks","Your caring heart",
"Your beautiful soul","Your funny side","Your attitude",
"Your innocence","Your lovely laugh","Your kindness",
"The way you talk","Your special presence","Your dreams",
"Your confidence","Your cute anger","Your honesty",
"Your beautiful heart","Your little surprises","Your uniqueness",
"Just being YOU","Because you're special ❤️"
];
const grid=document.getElementById('reasonGrid');
reasons.forEach((reason,i)=>{
 const card=document.createElement('div');
 card.className='reason';
 card.innerHTML='<b>♡ '+(i+1)+'</b><span>Tap to reveal</span>';
 card.onclick=()=>{
  card.innerHTML='<b>💗</b><span>'+reason+'</span>';
 };
 grid.appendChild(card);
});

// GIFT
function openGift(){
 document.getElementById('giftMessage').classList.add('show');
 confetti();
}

// CONFETTI
function confetti(){
 const symbols=['💗','✨','🌸','💕','⭐','🌹','🎉'];
 for(let i=0;i<65;i++){
  const el=document.createElement('div');
  el.className='confetti';
  el.textContent=symbols[Math.floor(Math.random()*symbols.length)];
  el.style.left=Math.random()*100+'vw';
  el.style.fontSize=(14+Math.random()*18)+'px';
  el.style.animationDuration=(2+Math.random()*3)+'s';
  document.body.appendChild(el);
  setTimeout(()=>el.remove(),5500);
 }
}
function celebrate(){confetti();}

// FLOATING HEARTS
function floatHeart(){
 const el=document.createElement('div');
 el.className='float';
 el.textContent=['♡','💗','✨','💕'][Math.floor(Math.random()*4)];
 el.style.left=Math.random()*100+'vw';
 el.style.fontSize=(15+Math.random()*20)+'px';
 el.style.animationDuration=(7+Math.random()*6)+'s';
 document.body.appendChild(el);
 setTimeout(()=>el.remove(),14000);
}
setInterval(floatHeart,1300);

// FALLING FLOWERS
function petal(){
 const el=document.createElement('div');
 el.className='petal';
 el.textContent=['🌸','🌹','✿'][Math.floor(Math.random()*3)];
 el.style.left=Math.random()*100+'vw';
 el.style.fontSize=(12+Math.random()*12)+'px';
 el.style.animationDuration=(7+Math.random()*7)+'s';
 document.body.appendChild(el);
 setTimeout(()=>el.remove(),15000);
}
setInterval(petal,1100);

// SOFT ORIGINAL BACKGROUND MUSIC
let audioCtx=null,musicOn=false,musicTimer=null;
function startMusic(){
 if(musicOn)return;
 try{
  audioCtx=audioCtx||new(window.AudioContext||window.webkitAudioContext)();
  audioCtx.resume();
  musicOn=true;
  const notes=[261.63,329.63,392,329.63,293.66,349.23,440,349.23];
  let index=0;
  function playNote(){
   if(!musicOn)return;
   const osc=audioCtx.createOscillator();
   const gain=audioCtx.createGain();
   const now=audioCtx.currentTime;
   osc.type='sine';
   osc.frequency.value=notes[index++%notes.length];
   gain.gain.setValueAtTime(0,now);
   gain.gain.linearRampToValueAtTime(.045,now+.2);
   gain.gain.exponentialRampToValueAtTime(.001,now+1.8);
   osc.connect(gain);
   gain.connect(audioCtx.destination);
   osc.start(now);
   osc.stop(now+1.9);
  }
  playNote();
  musicTimer=setInterval(playNote,1100);
  document.getElementById('musicBtn').textContent='♫';
 }catch(e){musicOn=false}
}
function stopMusic(){
 musicOn=false;
 clearInterval(musicTimer);
 document.getElementById('musicBtn').textContent='♫';
}
function toggleMusic(){
 if(musicOn)stopMusic();
 else startMusic();
}
</script>
</body>
</html>
