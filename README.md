
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>PRATUU'S DREAM WORLD ❤️</title>

<style>
@import url('https://fonts.googleapis.com/css2?family=Great+Vibes&family=Poppins:wght@300;400;500;600;700&display=swap');

*{margin:0;padding:0;box-sizing:border-box}
html{scroll-behavior:smooth}
body{
 font-family:'Poppins',sans-serif;
 background:#fff4f8;color:#66364d;
 overflow-x:hidden;
}
:root{--pink:#f7a9c4;--dark:#9c416d;--gold:#d5a64b}
section{padding:75px 18px;text-align:center}
h2{
 font-family:'Great Vibes',cursive;
 font-size:clamp(42px,8vw,65px);
 color:#b34f7d;margin-bottom:20px;
}
p{line-height:1.9}
button{
 border:0;border-radius:30px;padding:13px 25px;
 background:linear-gradient(135deg,#e88caf,#c66b91);
 color:white;font-size:15px;cursor:pointer;
 box-shadow:0 5px 18px #d88baa55;
}
#intro{
 position:fixed;inset:0;z-index:1000;
 background:linear-gradient(145deg,#f9c6d8,#fff0f5,#eac0d2);
 display:flex;flex-direction:column;justify-content:center;
 align-items:center;padding:25px;text-align:center;
}
#intro h1{font:clamp(42px,10vw,75px) 'Great Vibes';color:#a63d70}
#intro p{margin:20px 0}
#intro button{margin-top:15px}
header{
 min-height:100vh;display:flex;align-items:center;
 justify-content:center;text-align:center;padding:30px 15px;
 background:radial-gradient(circle at top,#fff,#f9c8da 65%,#e9a8c3);
 position:relative;overflow:hidden;
}
.hero-content{position:relative;z-index:2}
.hero-content .small{letter-spacing:4px;color:#a24d72}
.hero-content h1{
 font:clamp(48px,11vw,90px) 'Great Vibes';
 color:#a83e70;margin:20px 0;
 text-shadow:2px 4px 12px #fff;
}
.hero-content p{font-size:16px}
.heart{position:fixed;pointer-events:none;z-index:1;
 animation:float 7s linear infinite;opacity:.55}
@keyframes float{
 0%{transform:translateY(100vh) rotate(0);opacity:0}
 20%{opacity:.7}
 100%{transform:translateY(-15vh) rotate(360deg);opacity:0}
}
#countdown{
 display:flex;justify-content:center;gap:12px;
 flex-wrap:wrap;margin:28px auto;
}
.timebox{
 background:#fff;border:1px solid #f3c4d5;
 border-radius:18px;padding:18px 13px;
 min-width:70px;box-shadow:0 5px 20px #d48aa522;
}
.timebox strong{display:block;font-size:27px;color:#b34f7d}
.timebox span{font-size:11px}
.pink-bg{background:#fff0f5}
.white-bg{background:#fff}
.timeline{max-width:650px;margin:auto;text-align:left}
.event{
 background:white;padding:20px;margin:20px 0;
 border-left:4px solid #d78aaa;border-radius:12px;
 box-shadow:0 5px 18px #bd7a9420;
}
.event b{color:#b34f7d}
.gallery{
 display:grid;grid-template-columns:repeat(2,1fr);
 gap:12px;max-width:750px;margin:30px auto;
}
.gallery img{
 width:100%;height:220px;object-fit:cover;
 border-radius:18px;border:3px solid white;
 box-shadow:0 5px 20px #c77b9a44;
 cursor:pointer;transition:.3s;
}
.gallery img:hover{transform:scale(1.03)}
.letter{
 max-width:750px;margin:auto;background:white;
 padding:28px;border-radius:22px;
 box-shadow:0 8px 30px #d18ba522;
 text-align:left;
}
.letter p{margin:12px 0}
.envelope{
 max-width:330px;margin:30px auto;padding:35px 15px;
 background:linear-gradient(135deg,#f6c0d3,#fff0f5);
 border:2px solid #e5a1bd;border-radius:18px;
 cursor:pointer;box-shadow:0 10px 25px #c47b962c;
}
.envelope span{font-size:55px}
#secret{display:none;margin:20px auto;max-width:650px}
.reason-grid{
 display:grid;grid-template-columns:repeat(2,1fr);
 gap:12px;max-width:850px;margin:25px auto;
}
.reason{
 background:white;padding:17px;border-radius:15px;
 box-shadow:0 4px 15px #c77b9a20;
}
.gift{
 font-size:75px;cursor:pointer;
 animation:bounce 1.5s infinite;
}
@keyframes bounce{50%{transform:translateY(-12px)}}
.cake{font-size:90px}
footer{padding:40px 15px;background:#f5c5d7;text-align:center}
#topBtn{
 position:fixed;bottom:18px;right:15px;z-index:20;
 display:none;padding:12px 16px;
}
#progress{
 position:fixed;top:0;left:0;height:4px;
 width:0;background:#b34f7d;z-index:2000;
}
@media(max-width:500px){
 .gallery img{height:165px}
 .reason-grid{grid-template-columns:1fr}
 section{padding:60px 15px}
}
</style>
</head>

<body>
<div id="progress"></div>

<div id="intro">
 <h1>For My Beautiful Pratuu ❤️</h1>
 <p>A little world made with lots of love...</p>
 <button onclick="openSurprise()">Open Your Surprise 💝</button>
</div>

<header>
 <div class="hero-content">
  <div class="small">A WORLD MADE ONLY FOR YOU</div>
  <h1>PRATUU'S<br>DREAM WORLD</h1>
  <p>My favourite person, my sweetest happiness ❤️</p>
  <br>
  <button onclick="document.getElementById('count-section').scrollIntoView()">Explore Our World ✨</button>
 </div>
</header>

<section id="count-section" class="pink-bg">
 <h2>Countdown to Your Day</h2>
 <p>Every second brings us closer to your special day ❤️</p>
 <div id="countdown">
  <div class="timebox"><strong id="days">00</strong><span>Days</span></div>
  <div class="timebox"><strong id="hours">00</strong><span>Hours</span></div>
  <div class="timebox"><strong id="minutes">00</strong><span>Minutes</span></div>
  <div class="timebox"><strong id="seconds">00</strong><span>Seconds</span></div>
 </div>
 <h3>23 December 2026 🎂</h3>
</section>

<section class="white-bg">
 <h2>Our Little Love Story</h2>
 <p>Some dates become memories that stay forever...</p>
 <div class="timeline">
  <div class="event">
   <b>24 December 2025 💌</b>
   <p>The day we started talking. A beautiful beginning of our story.</p>
  </div>
  <div class="event">
   <b>10 April 2026 🥹</b>
   <p>The day we met for the first time. A memory close to my heart.</p>
  </div>
  <div class="event">
   <b>23 December 2026 🎂</b>
   <p>Your special day. A day to celebrate the beautiful person you are.</p>
  </div>
 </div>
</section>

<section class="pink-bg">
 <h2>Our Beautiful Memories</h2>
 <p>Every picture holds a little piece of happiness ❤️</p>
 <div class="gallery">
  <img src="Snapchat-1576273468.jpg" alt="Memory 1">
  <img src="Snapchat-543809548.jpg" alt="Memory 2">
  <img src="Snapchat-1632423022.jpg" alt="Memory 3">
  <img src="Snapchat-2018473043.jpg" alt="Memory 4">
 </div>
</section>

<section class="white-bg">
 <h2>A Letter From My Heart</h2>
 <div class="letter">
  <p>My Dear Pratuu, ❤️</p>
  <p>कधी कधी आयुष्यात एखादी व्यक्ती येते आणि नकळत आपलं संपूर्ण जग सुंदर करून जाते. माझ्यासाठी ती व्यक्ती तू आहेस.</p>
  <p>तुझ्याशी बोलताना मिळणारा आनंद, तुझं हसणं, तुझा राग आणि तुझ्या छोट्या छोट्या गोष्टी... माझ्यासाठी सगळंच खूप खास आहे.</p>
  <p>मला प्रत्येक क्षणी तुला हसताना पाहायचं आहे. तुझी स्वप्नं पूर्ण होताना पाहायची आहेत. आणि तुझ्या प्रत्येक आनंदात तुझ्यासोबत राहायचं आहे.</p>
  <p>तू माझ्यासाठी खूप खास आहेस. शब्दांपेक्षा जास्त... ❤️</p>
  <p>Forever yours,<br>Suraj ❤️</p>
 </div>
</section>

<section class="pink-bg">
 <h2>A Secret For You</h2>
 <p>There is something hidden here, just for you...</p>
 <div class="envelope" onclick="revealSecret()">
  <span>💌</span>
  <p>Tap to open your secret letter</p>
 </div>
 <div id="secret" class="letter">
  <h3>My One Special Promise ❤️</h3>
  <p>कितीही दिवस गेले, कितीही अंतर आलं, तरी तुझ्या चेहऱ्यावरचं हसू जपण्याचा माझा प्रयत्न कायम असेल.</p>
  <p>You are one of my most beautiful reasons to smile. 🥹</p>
 </div>
</section>


<section class="white-bg">
 <h2>23 Reasons Why I Love You</h2>
 <p>23 reasons for my favourite girl, on her 23rd birthday year ❤️</p>
 <div class="reason-grid">
  <div class="reason">01 ❤️ Your beautiful smile</div>
  <div class="reason">02 🥹 Your cute nature</div>
  <div class="reason">03 💗 The way you care</div>
  <div class="reason">04 ✨ Your lovely eyes</div>
  <div class="reason">05 🌸 Your innocence</div>
  <div class="reason">06 😘 Your little tantrums</div>
  <div class="reason">07 💕 Your sweet voice</div>
  <div class="reason">08 🫶 Your kindness</div>
  <div class="reason">09 🌷 Your beautiful heart</div>
  <div class="reason">10 💝 Your honesty</div>
  <div class="reason">11 🦋 Your unique style</div>
  <div class="reason">12 😊 Your laughter</div>
  <div class="reason">13 💫 Your dreams</div>
  <div class="reason">14 🥰 Your lovely messages</div>
  <div class="reason">15 ❤️ Your presence</div>
  <div class="reason">16 🌹 Your patience</div>
  <div class="reason">17 💖 Your confidence</div>
  <div class="reason">18 🌙 Your beautiful soul</div>
  <div class="reason">19 😍 Your attitude</div>
  <div class="reason">20 🫂 Our memories</div>
  <div class="reason">21 💌 Our conversations</div>
  <div class="reason">22 🕊️ Just being YOU</div>
  <div class="reason">23 ♾️ Because you are my Pratuu</div>
 </div>
</section>

<section class="pink-bg">
 <h2>Make A Wish ✨</h2>
 <p>Close your eyes and write one beautiful wish...</p>
 <br>
 <textarea id="wish" placeholder="Write your wish here..." rows="4"
 style="width:90%;max-width:500px;padding:15px;border-radius:15px;border:1px solid #e5a1bd;font:15px Poppins;resize:vertical"></textarea>
 <br><br>
 <button onclick="saveWish()">Send Your Wish 💗</button>
 <p id="wishMessage" style="margin-top:15px"></p>
</section>

<section class="white-bg">
 <h2>A Little Gift For You</h2>
 <p>Something special is waiting for you...</p>
 <div class="gift" onclick="openGift()">🎁</div>
 <p id="giftMessage" style="margin-top:20px"></p>
</section>

<section class="pink-bg" id="birthday">
 <h2>Happy Birthday Pratuu!</h2>
 <div class="cake">🎂</div>
 <p>May your life always be filled with happiness, love and beautiful dreams.</p>
 <br>
 <button onclick="celebrate()">Let's Celebrate! 🎉</button>
 <p id="celebration" style="margin-top:20px;font-size:20px"></p>
</section>

<section class="white-bg">
 <h2>My Final Message ❤️</h2>
 <div class="letter">
  <p>Dear Pratuu,</p>
  <p>ही छोटीशी website तुझ्यासाठी बनवली आहे. यात माझे खूप सारे प्रेम, आठवणी आणि मनापासूनच्या भावना आहेत.</p>
  <p>तुझ्या आयुष्यातला प्रत्येक दिवस तुझ्या वाढदिवसासारखा सुंदर असो. तुझ्या चेहऱ्यावरचं हसू कधीच कमी होऊ नये.</p>
  <p>Happy Birthday, my favourite person! ❤️</p>
  <h2 style="text-align:center;margin-top:20px">I Love You! 💗</h2>
  <p style="text-align:center">Always yours, Suraj 🥹</p>
 </div>
</section>

<footer>
 <h2>Made With Love ❤️</h2>
 <p>Especially for Pratuu</p>
 <p>From Suraj, with endless love ♾️</p>
</footer>

<button id="topBtn" onclick="window.scrollTo({top:0,behavior:'smooth'})">↑</button>

<button id="musicBtn" onclick="toggleMusic()"
 style="position:fixed;bottom:18px;left:15px;z-index:20">
 ♫ Music
</button>

<script>
function openSurprise(){
 document.getElementById('intro').style.display='none';
}

function revealSecret(){
 const box=document.getElementById('secret');
 box.style.display=box.style.display==='block'?'none':'block';
}

const birthday=new Date('2026-12-23T00:00:00+05:30').getTime();

function updateCountdown(){
 const now=Date.now();
 let distance=birthday-now;

 if(distance<=0){
  ['days','hours','minutes','seconds'].forEach(id=>{
   document.getElementById(id).textContent='00';
  });
  return;
 }

 document.getElementById('days').textContent=
  Math.floor(distance/86400000);
 document.getElementById('hours').textContent=
  Math.floor(distance%86400000/3600000);
 document.getElementById('minutes').textContent=
  Math.floor(distance%3600000/60000);
 document.getElementById('seconds').textContent=
  Math.floor(distance%60000/1000);
}
updateCountdown();
setInterval(updateCountdown,1000);

function saveWish(){
 const wish=document.getElementById('wish').value.trim();
 const msg=document.getElementById('wishMessage');
 if(!wish){
  msg.textContent='First write your beautiful wish 💗';
  return;
 }
 msg.textContent='Your wish is special! May it come true, Pratuu! ✨';
 document.getElementById('wish').value='';
}

function openGift(){
 document.getElementById('giftMessage').innerHTML=
 'Surprise! 🎁 You are the most precious gift in my world. ❤️';
}

function celebrate(){
 document.getElementById('celebration').textContent=
 'Happy Birthdayyyyy Pratuu! 🎉🎂💖🌹';
 for(let i=0;i<65;i++){
  const el=document.createElement('div');
  el.textContent=['❤️','💖','✨','🌸','🎉','🌹'][Math.floor(Math.random()*6)];
  el.style.position='fixed';
  el.style.left=Math.random()*100+'vw';
  el.style.top='-30px';
  el.style.fontSize=(18+Math.random()*20)+'px';
  el.style.zIndex='999';
  el.style.pointerEvents='none';
  document.body.appendChild(el);

  const duration=2000+Math.random()*2500;
  el.animate([
   {transform:'translateY(0) rotate(0)',opacity:1},
   {transform:'translateY(110vh) rotate(600deg)',opacity:0}
  ],{duration:duration,easing:'ease-in'});

  setTimeout(()=>el.remove(),duration);
 }
}

window.addEventListener('scroll',()=>{
 const total=document.documentElement.scrollHeight-innerHeight;
 document.getElementById('progress').style.width=
  (total>0?scrollY/total*100:0)+'%';
 document.getElementById('topBtn').style.display=
  scrollY>400?'block':'none';
});

setInterval(()=>{
 const heart=document.createElement('div');
 heart.className='heart';
 heart.textContent=['❤️','💕','🌸','✨','🌹'][Math.floor(Math.random()*5)];
 heart.style.left=Math.random()*100+'vw';
 heart.style.fontSize=(15+Math.random()*22)+'px';
 document.body.appendChild(heart);
 setTimeout(()=>heart.remove(),7000);
},650);

let audioContext=null;
let musicOn=false;
let musicTimer=null;

function playChime(){
 if(!audioContext)return;
 const osc=audioContext.createOscillator();
 const gain=audioContext.createGain();
 osc.type='sine';
 osc.frequency.value=[523,659,784,659][Math.floor(Math.random()*4)];
 gain.gain.setValueAtTime(0.0001,audioContext.currentTime);
 gain.gain.exponentialRampToValueAtTime(0.06,audioContext.currentTime+0.08);
 gain.gain.exponentialRampToValueAtTime(0.0001,audioContext.currentTime+1.2);
 osc.connect(gain);
 gain.connect(audioContext.destination);
 osc.start();
 osc.stop(audioContext.currentTime+1.2);
}

function toggleMusic(){
 const btn=document.getElementById('musicBtn');
 if(!musicOn){
  const AudioCtx=window.AudioContext||window.webkitAudioContext;
  if(!AudioCtx){
   btn.textContent='Music unavailable';
   return;
  }
  audioContext=audioContext||new AudioCtx();
  audioContext.resume();
  musicOn=true;
  btn.textContent='♫ Music ON';
  playChime();
  musicTimer=setInterval(playChime,1800);
 }else{
  musicOn=false;
  clearInterval(musicTimer);
  btn.textContent='♫ Music';
 }
}
</script>

</body>
</html>

</body>
</html>
