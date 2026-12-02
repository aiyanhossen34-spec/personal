# personal


aiyan_doom_archive_final-1(1).html
HTML
aytar html code ber kore dau

Worked for 7s
তুমি কি আগের আপলোড করা aiyan_doom_archive_final (1).html ফাইলটার সম্পূর্ণ HTML source code চাচ্ছ, নাকি আমি যে নতুন ডিজাইনটি তৈরি করেছি সেটার কোড?

একটা বললেই সেই অনুযায়ী দেব।

ay webside er html code ta dau
এই নাও তোমার Aiyan Hossen – Doctor Doom Archive Website-এর সম্পূর্ণ HTML কোড। কোডটি কপি করে aiyan_doom_archive.html নামে সেভ করে Chrome-এ ওপেন করো।


<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>THE DOOM ARCHIVE | Aiyan Hossen</title>
<link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@500;700;900&family=Inter:wght@400;500;600&display=swap" rel="stylesheet">
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">

<style>
:root {
  --bg:#030704;
  --panel:#0b130d;
  --green:#9dbb70;
  --gold:#c5a45a;
  --white:#e8eadf;
}
* { box-sizing:border-box; scroll-behavior:smooth; }
body {
  margin:0; background:var(--bg); color:var(--white);
  font-family:Inter,sans-serif; overflow-x:hidden;
}
body:before {
  content:""; position:fixed; inset:0; z-index:-2;
  background-image:
  linear-gradient(#829b4510 1px,transparent 1px),
  linear-gradient(90deg,#829b4510 1px,transparent 1px);
  background-size:45px 45px;
}
body:after {
  content:""; position:fixed; inset:0; z-index:-1;
  background:radial-gradient(ellipse at center,#304f2c30,transparent 65%);
  pointer-events:none;
}
h1,h2,h3,.hud { font-family:Orbitron,sans-serif; }
p { line-height:1.8; color:#d0d5c9; }
a { color:inherit; text-decoration:none; }

header {
  position:sticky; top:0; z-index:50;
  background:#030704e8; backdrop-filter:blur(14px);
  border-bottom:1px solid #78945455;
}
.nav {
  max-width:1150px; margin:auto; padding:15px 22px;
  display:flex; justify-content:space-between; align-items:center;
  flex-wrap:wrap; gap:15px;
}
.logo { font-family:Orbitron; color:var(--green); font-weight:900; }
nav { display:flex; gap:10px; flex-wrap:wrap; }
nav a {
  font:12px Orbitron; color:#cbd8b8; padding:9px 11px;
  border:1px solid #809b5938; border-radius:6px;
}
nav a:hover { background:#819c4525; color:white; }

.container { max-width:1100px; margin:auto; padding:35px 20px; }
.card {
  position:relative;
  background:linear-gradient(145deg,#101a12,#060a07);
  border:1px solid #829d5b55; border-radius:16px;
  padding:30px; margin-bottom:28px;
  box-shadow:0 15px 45px #0009;
}
.card:before {
  content:""; position:absolute; inset:7px;
  border:1px solid #b99a5a20; border-radius:11px;
  pointer-events:none;
}
.tag {
  color:var(--gold); font:11px Orbitron;
  letter-spacing:2px; margin-bottom:15px; display:block;
}
h1 { font-size:clamp(25px,4vw,43px); line-height:1.35; color:white; }
h2 { font-size:clamp(20px,3vw,29px); color:var(--green); }
.gold { color:var(--gold); }
.green { color:var(--green); }

.hero-grid {
  display:grid; grid-template-columns:1.3fr .7fr;
  gap:35px; align-items:center;
}
.profile-photo {
  width:100%; height:390px; object-fit:cover;
  border:2px solid var(--gold); border-radius:12px;
  box-shadow:0 0 28px #9dbb7030;
}
.info-grid {
  display:grid; grid-template-columns:repeat(2,1fr);
  gap:14px; margin-top:25px;
}
.info {
  padding:16px; background:#111b12;
  border:1px solid #8ca45b44; border-radius:10px;
}
.info b { color:var(--gold); }
.info p { font-size:14px; margin:7px 0; }

.badges { display:flex; gap:9px; flex-wrap:wrap; margin-top:20px; }
.badge {
  border:1px solid #9dbb7060; color:#c6d8a8;
  background:#819c4515; padding:9px 12px;
  border-radius:7px; font-size:11px; font-weight:bold;
}
.section-grid {
  display:grid; grid-template-columns:1fr 1fr;
  gap:25px; align-items:center;
}
.visual {
  min-height:240px; border:1px solid #9dbb7055;
  border-radius:12px;
  background:radial-gradient(circle,#334b2b,#080d09 70%);
  display:grid; place-items:center; overflow:hidden;
}
.visual i {
  font-size:75px; color:var(--gold);
  filter:drop-shadow(0 0 18px #a2bd6c);
}
.btn {
  display:inline-block; margin:8px 7px 0 0;
  padding:11px 15px; border:1px solid #9dbb70;
  border-radius:7px; color:#d8e8c4;
  background:#809b5920; font-size:13px;
}
.btn:hover { background:#819c4545; }

footer {
  text-align:center; padding:35px 15px;
  border-top:1px solid #9dbb7040; color:#9da995;
}

/* Animated Doom-inspired mask */
.doom-background {
  position:fixed; inset:0; display:grid;
  place-items:center; z-index:-1;
  pointer-events:none; overflow:hidden;
}
.doom-emblem {
  width:min(570px,90vw); opacity:.13;
  animation:float 6s ease-in-out infinite;
  filter:drop-shadow(0 0 22px #9dbb70);
}
.rotating-ring {
  transform-origin:250px 250px;
  animation:spin 35s linear infinite;
}
.mask-glow { animation:glow 3s ease-in-out infinite; }

@keyframes spin { to { transform:rotate(360deg); } }
@keyframes float {
  50% { transform:translateY(-17px) rotate(2deg); }
}
@keyframes glow {
  50% { filter:drop-shadow(0 0 25px #b9a05e); opacity:.8; }
}
.scanline {
  position:fixed; top:0; left:0; width:100%; height:2px;
  background:linear-gradient(90deg,transparent,var(--green),var(--gold),transparent);
  animation:scan 8s linear infinite;
  pointer-events:none; z-index:60;
}
@keyframes scan { to { top:100vh; } }

@media(max-width:750px) {
  .hero-grid,.section-grid,.info-grid { grid-template-columns:1fr; }
  .profile-photo { height:360px; }
  .card { padding:22px; }
  .nav { justify-content:center; }
}
@media(prefers-reduced-motion:reduce) {
  *,*:before,*:after {
    animation:none!important;
    scroll-behavior:auto!important;
  }
}
</style>
</head>

<body>
<div class="scanline"></div>

<!-- ANIMATED DOOM MASK -->
<div class="doom-background" aria-hidden="true">
<svg class="doom-emblem" viewBox="0 0 500 500">
  <g class="rotating-ring" fill="none" stroke="#b9a05e">
    <circle cx="250" cy="250" r="225" stroke-width="2" stroke-dasharray="8 12"/>
    <circle cx="250" cy="250" r="205" stroke-width="5" stroke-dasharray="35 15"/>
    <circle cx="250" cy="250" r="185" stroke-width="1"/>
  </g>
  <g class="mask-glow" stroke="#a9c17a" stroke-width="5" stroke-linejoin="round">
    <path d="M250 75 L365 120 L350 285 L310 370 L250 420 L190 370 L150 285 L135 120 Z" fill="#263629"/>
    <path d="M250 95 L340 133 L328 277 L295 345 L250 390 L205 345 L172 277 L160 133 Z" fill="#71805f"/>
    <path d="M170 145 L250 115 L330 145 L310 185 L250 165 L190 185 Z" fill="#354a35"/>
    <path d="M175 215 L230 205 L215 240 L170 248 Z" fill="#d1c28b"/>
    <path d="M325 215 L270 205 L285 240 L330 248 Z" fill="#d1c28b"/>
    <path d="M250 185 L230 270 L250 290 L270 270 Z" fill="#1b281d"/>
    <path d="M210 300 L250 315 L290 300 L280 345 L250 355 L220 345 Z" fill="#263629"/>
    <path d="M225 325 L275 325 M225 337 L275 337" fill="none" stroke="#c5a45a" stroke-width="4"/>
    <path d="M145 150 L110 180 L130 280 L160 300"/>
    <path d="M355 150 L390 180 L370 280 L340 300"/>
  </g>
</svg>
</div>

<header>
  <div class="nav">
    <div class="logo">DOOM ARCHIVE // AH-421</div>
    <nav>
      <a href="#profile">PROFILE</a>
      <a href="#academic">ACADEMIC</a>
      <a href="#sports">SPORTS</a>
      <a href="#band">ZAATRA</a>
      <a href="#travel">TRAVEL</a>
      <a href="#future">FUTURE</a>
    </nav>
  </div>
</header>

<main class="container">

<!-- PERSONAL AND ACADEMIC PROFILE -->
<section class="card" id="profile">
  <span class="tag">CLASSIFIED FILE // PERSONAL IDENTITY</span>

  <div class="hero-grid">
    <div>
      <h1>Assalamualaikum,<br>
      <span class="green">I am Aiyan Hossen.</span></h1>

      <p>
        Welcome to my personal archive. I am Aiyan Hossen, a student,
        creative learner and technology enthusiast from Rajshahi,
        Bangladesh. I enjoy learning new skills, working with creative
        projects, music, sports and exploring new places.
      </p>

      <p>
        Alongside my studies, I work with video editing and photography.
        I am also connected with the music band ZAATRA as a cameraman.
        I believe creativity, discipline and continuous learning can help
        me build a successful future.
      </p>

      <div class="badges">
        <span class="badge">HSC 2028</span>
        <span class="badge">BUSINESS STUDIES</span>
        <span class="badge">VIDEO EDITING</span>
        <span class="badge">ZAATRA CAMERAMAN</span>
      </div>

      <a class="btn" href="https://www.facebook.com/aiyan.hossen.99" target="_blank" rel="noopener noreferrer">
        <i class="fa-brands fa-facebook"></i> Personal Facebook
      </a>
    </div>

    <div>
      <!-- Keep your original photo file unchanged -->
      <img class="profile-photo" src="aiyan-photo.webp" alt="Aiyan Hossen">
      <p class="tag">SUBJECT // AIYAN HOSSEN</p>
    </div>
  </div>

  <div class="info-grid" id="academic">
    <div class="info">
      <span class="tag">PERSONAL INFORMATION</span>
      <p><b>Name:</b> Aiyan Hossen</p>
      <p><b>Location:</b> Rajshahi, Bangladesh</p>
      <p><b>House:</b> Shimul House, Padma</p>
      <p><b>College Roll:</b> 421</p>
      <p><b>Creative Role:</b> Cameraman & Video Editor</p>
    </div>

    <div class="info">
      <span class="tag">ACADEMIC INFORMATION</span>
      <p><b>Current Institution:</b> Rajshahi Cantonment Public School & College</p>
      <p><b>Previous Institution:</b> Rajshahi Education Board Government Model School & College</p>
      <p><b>SSC:</b> 2026</p>
      <p><b>SSC GPA:</b> 4.00</p>
      <p><b>Current Batch:</b> HSC 2028</p>
      <p><b>Group:</b> Business Studies</p>
    </div>
  </div>
</section>

<!-- SPORTS -->
<section class="card" id="sports">
  <span class="tag">MODULE 02 // SPORTS & FANDOM</span>
  <div class="section-grid">
    <div>
      <h2>Football, Badminton & Brazil</h2>
      <p>
        My favourite sports are football and badminton. I enjoy the
        excitement, teamwork and energy of sports. I also enjoy following
        international football.
      </p>
      <p>
        My favourite national football team is
        <b class="gold">Brazil</b>. I like watching football and following
        the passion and spirit of the Brazilian team.
      </p>
      <div class="badges">
        <span class="badge">FOOTBALL</span>
        <span class="badge">BADMINTON</span>
        <span class="badge">BRAZIL 🇧🇷</span>
      </div>
    </div>
    <div class="visual"><i class="fa-solid fa-futbol"></i></div>
  </div>
</section>

<!-- ZAATRA -->
<section class="card" id="band">
  <span class="tag">MODULE 03 // MUSIC & CREATIVE WORK</span>
  <div class="section-grid">
    <div>
      <h2>ZAATRA <span class="gold">Band</span></h2>
      <p>
        Music is an important part of my interests. I am connected with
        ZAATRA, a music band from Rajshahi. I work as a cameraman and
        contribute to creative video projects and visual memories of
        the band's activities.
      </p>
      <p>
        I also enjoy music and instruments, including drums and guitar.
        Being involved in band activities gives me opportunities to
        explore creativity, teamwork and media production.
      </p>
      <a class="btn" href="https://www.facebook.com/Zaatra.Band" target="_blank" rel="noopener noreferrer">
        <i class="fa-brands fa-facebook"></i> ZAATRA Official Facebook
      </a>
    </div>
    <div class="visual"><i class="fa-solid fa-guitar"></i></div>
  </div>
</section>

<!-- TRAVEL -->
<section class="card" id="travel">
  <span class="tag">MODULE 04 // TRAVEL & EXPLORATION</span>
  <div class="section-grid">
    <div>
      <h2>Cox's Bazar – My Favourite Place</h2>
      <p>
        I love exploring the world, discovering new places and
        experiencing different cultures. Travelling gives me the chance
        to see new things and create unforgettable memories.
      </p>
      <p>
        My favourite place is <b class="gold">Cox's Bazar</b>.
        I love its long sea beach, beautiful waves, sea breeze and
        peaceful coastal scenery.
      </p>
    </div>
    <div class="visual"><i class="fa-solid fa-water"></i></div>
  </div>
</section>

<!-- HOBBIES -->
<section class="card" id="hobbies">
  <span class="tag">PERSONAL INTEREST // HOBBIES</span>
  <div class="section-grid">
    <div>
      <h2>Bike Riding & Exploring</h2>
      <p>
        Bike riding is one of my interests. I enjoy the idea of exploring
        new roads, seeing new places and enjoying the journey while
        keeping safety first.
      </p>
      <div class="badges">
        <span class="badge">BIKE RIDING</span>
        <span class="badge">ROAD EXPLORATION</span>
      </div>
    </div>
    <div class="visual"><i class="fa-solid fa-motorcycle"></i></div>
  </div>
</section>

<!-- FUTURE -->
<section class="card" id="future">
  <span class="tag">MODULE 05 // FUTURE VISION</span>
  <div class="section-grid">
    <div>
      <h2>Building My Own Business</h2>
      <p>
        My biggest future goal is to become a successful businessman.
        I want to build my own business, create something meaningful
        and become independent through hard work and smart decisions.
      </p>
      <p>
        I believe learning, creativity, discipline and consistency are
        important parts of building a successful future. I hope to turn
        my ideas into reality one day.
      </p>
      <div class="badges">
        <span class="badge">BUSINESS & IDEAS</span>
        <span class="badge">ENTREPRENEURSHIP</span>
        <span class="badge">FUTURE AMBITION</span>
      </div>
    </div>
    <div class="visual"><i class="fa-solid fa-building"></i></div>
  </div>
</section>

</main>

<footer>
  <div class="logo">AIYAN HOSSEN</div>
  <p>HSC 2028 • Business Studies • Rajshahi Cantonment Public School & College</p>
  <p class="gold">END OF ARCHIVE // DOOM PROTOCOL ACTIVE</p>
</footer>

</body>
</html>

ছবি: তোমার দেওয়া ছবিটি একই ফোল্ডারে aiyan-photo.webp নামে রাখবে। HTML-এর ছবির অংশে এই নামটি দেওয়া আছে। ছবির কোনো পরিবর্তন করা হবে না।

মনে রেখো: এই কোডটি নতুন সংস্করণ; আগের আপলোড করা HTML ফাইলের হুবহু কপি নয়।

User attachment
User attachment
amr personal info te amr chobi tavadd koro ar zaatra r tai zaatra r oy chobi add koro tar sathe footbal ,badmintion cox bazar buisness er bike agla info te valo kichu pic dow korre add kore code bani dau

তোমার দেওয়া দুটি ছবিই পেয়েছি—প্রথমটি Personal Profile-এর জন্য, দ্বিতীয়টি ZAATRA-এর Logo-এর জন্য।

তুমি যেভাবে চেয়েছ, ফুটবল, ব্যাডমিন্টন, কক্সবাজার, বাইক রাইডিং ও Business section-এও ছবি যুক্ত করে ওয়েবসাইট বানানোর পরিকল্পনা প্রস্তুত করেছি।

কিন্তু এই মুহূর্তে Data Analysis সুবিধাটি ব্যবহার করা যাচ্ছে না, তাই ছবিসহ HTML ফাইলটি তৈরি করে ডাউনলোড লিংক দিতে পারছি না। আনুমানিক ২৩ ঘণ্টা ১৫ মিনিট পর আবার পাওয়া যেতে পারে—এটি নিশ্চিত সময় নয়।

তোমার দেওয়া দুটি ছবিই অপরিবর্তিত রাখার বিষয়টি বজায় থাকবে।

acha zaatra amr personal jaigai chobi add korar jaiga rekhe baki chobi gula online theke dow kore  bosia code bania dau
ঠিক আছে! এবার তোমার Personal Profile-এ নিজের ছবি বসানোর জন্য জায়গা খালি থাকবে। ফুটবল, ব্যাডমিন্টন, কক্সবাজার, বাইক রাইডিং ও Business section-এর ছবিগুলো অনলাইন থেকে লোড হবে। ZAATRA-এর Facebook লিংকও Band section-এ থাকবে।

নিচে সম্পূর্ণ HTML কোড দিলাম।


<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>THE DOOM ARCHIVE | Aiyan Hossen</title>
<link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@500;700;900&family=Inter:wght@400;500;600&display=swap" rel="stylesheet">
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">

<style>
:root {
 --bg:#050806; --panel:#101811; --green:#a8c77b;
 --gold:#c6a45c; --white:#edf0e7;
}
*{box-sizing:border-box;scroll-behavior:smooth}
body{
 margin:0;background:var(--bg);color:var(--white);
 font-family:Inter,sans-serif;overflow-x:hidden;
}
body:before{
 content:"";position:fixed;inset:0;z-index:-2;
 background-image:linear-gradient(#9dbb7010 1px,transparent 1px),
 linear-gradient(90deg,#9dbb7010 1px,transparent 1px);
 background-size:42px 42px;
}
body:after{
 content:"";position:fixed;inset:0;z-index:-1;
 background:radial-gradient(ellipse at center,#304d2b35,transparent 70%);
 pointer-events:none;
}
h1,h2,h3,.logo,.tag{font-family:Orbitron,sans-serif}
p{line-height:1.8;color:#c2cbbd}
a{text-decoration:none;color:inherit}
header{
 position:sticky;top:0;z-index:10;
 background:#050806ed;backdrop-filter:blur(12px);
 border-bottom:1px solid #a8c77b55;
}
.nav{
 max-width:1150px;margin:auto;padding:15px 20px;
 display:flex;justify-content:space-between;
 align-items:center;gap:15px;flex-wrap:wrap;
}
.logo{color:var(--green);font-weight:900;letter-spacing:1px}
nav{display:flex;gap:8px;flex-wrap:wrap}
nav a{
 font:10px Orbitron;padding:9px;
 border:1px solid #a8c77b44;border-radius:5px;
 color:#dce7d0;
}
nav a:hover{background:#a8c77b25}
.container{max-width:1100px;margin:auto;padding:35px 18px}
.card{
 background:linear-gradient(145deg,#111b13,#080d09);
 border:1px solid #8da95a66;border-radius:15px;
 padding:30px;margin-bottom:25px;
 box-shadow:0 15px 45px #0009;
}
.tag{
 display:block;color:var(--gold);
 font-size:10px;letter-spacing:2px;margin-bottom:15px;
}
h1{font-size:clamp(28px,5vw,45px);line-height:1.3}
h2{font-size:clamp(20px,3vw,28px);color:var(--green)}
.green{color:var(--green)}
.gold{color:var(--gold)}
.hero,.section{
 display:grid;grid-template-columns:1.1fr .9fr;
 gap:30px;align-items:center;
}
.personal-photo{
 width:100%;height:430px;object-fit:cover;
 border:2px dashed var(--gold);border-radius:12px;
 background:#080b08;display:block;
}
.photo-placeholder{
 height:430px;border:2px dashed var(--gold);
 border-radius:12px;background:#080b08;
 display:flex;flex-direction:column;
 justify-content:center;align-items:center;
 color:var(--gold);gap:12px;text-align:center;
}
.photo-placeholder i{font-size:55px}
.details{
 display:grid;grid-template-columns:1fr 1fr;
 gap:15px;margin-top:28px;
}
.detail{
 background:#111b13;border:1px solid #91a95b55;
 padding:18px;border-radius:10px;
}
.detail p{font-size:13px;margin:8px 0}
.detail b{color:var(--gold)}
.pills{display:flex;gap:8px;flex-wrap:wrap;margin:18px 0}
.pill{
 border:1px solid #9dbb7066;padding:8px 11px;
 border-radius:5px;color:#dce9c9;font-size:11px;
}
.btn{
 display:inline-block;margin:8px 7px 0 0;
 padding:11px 15px;border:1px solid var(--green);
 border-radius:6px;background:#9dbb7015;
 color:#e7f0db;font-size:12px;
}
.btn:hover{background:#9dbb7035}
.section-img{
 width:100%;height:290px;object-fit:cover;
 border-radius:12px;border:1px solid #9dbb7066;
 display:block;
}
.section-img:hover{filter:brightness(1.1)}
.zaatra-logo{
 width:100%;height:270px;object-fit:contain;
 background:#000;border:1px solid var(--gold);
 border-radius:12px;
}
footer{
 text-align:center;padding:35px 15px;
 border-top:1px solid #9dbb7044;color:#9ba895;
}
.doom-bg{
 position:fixed;inset:0;z-index:-1;
 display:grid;place-items:center;pointer-events:none;
 opacity:.12;
}
.doom-bg svg{
 width:min(560px,90vw);
 animation:float 7s ease-in-out infinite;
 filter:drop-shadow(0 0 20px #a8c77b);
}
.ring{transform-origin:250px 250px;animation:spin 40s linear infinite}
@keyframes spin{to{transform:rotate(360deg)}}
@keyframes float{50%{transform:translateY(-15px) rotate(2deg)}}
.scan{
 position:fixed;top:0;left:0;width:100%;height:2px;
 z-index:20;background:linear-gradient(90deg,transparent,var(--green),var(--gold),transparent);
 animation:scan 9s linear infinite;pointer-events:none;
}
@keyframes scan{to{top:100vh}}
@media(max-width:750px){
 .hero,.section,.details{grid-template-columns:1fr}
 .nav{justify-content:center}
 .personal-photo,.photo-placeholder{height:370px}
 .card{padding:21px}
}
@media(prefers-reduced-motion:reduce){
 *,*:before,*:after{animation:none!important;scroll-behavior:auto!important}
}
</style>
</head>

<body>
<div class="scan"></div>

<!-- DOCTOR DOOM INSPIRED MOVING EMBLEM -->
<div class="doom-bg">
<svg viewBox="0 0 500 500">
 <g class="ring" fill="none" stroke="#c6a45c">
  <circle cx="250" cy="250" r="225" stroke-width="3" stroke-dasharray="9 12"/>
  <circle cx="250" cy="250" r="195" stroke-width="4" stroke-dasharray="30 15"/>
 </g>
 <g stroke="#a8c77b" stroke-width="5" stroke-linejoin="round">
  <path d="M250 65L365 115L350 285L310 370L250 430L190 370L150 285L135 115Z" fill="#263629"/>
  <path d="M250 95L337 132L326 275L292 348L250 395L208 348L174 275L163 132Z" fill="#71805f"/>
  <path d="M175 215L231 204L215 242L169 250Z" fill="#d1c28b"/>
  <path d="M325 215L269 204L285 242L331 250Z" fill="#d1c28b"/>
  <path d="M250 180L230 272L250 292L270 272Z" fill="#1b281d"/>
  <path d="M208 300L250 316L292 300L280 350L250 362L220 350Z" fill="#263629"/>
  <path d="M222 326H278M222 340H278" stroke="#c6a45c"/>
 </g>
</svg>
</div>

<header>
 <div class="nav">
  <div class="logo">DOOM ARCHIVE // AH-421</div>
  <nav>
   <a href="#profile">PROFILE</a>
   <a href="#sports">SPORTS</a>
   <a href="#zaatra">ZAATRA</a>
   <a href="#travel">TRAVEL</a>
   <a href="#bike">BIKE</a>
   <a href="#future">FUTURE</a>
  </nav>
 </div>
</header>

<main class="container">

<!-- PERSONAL + ACADEMIC -->
<section class="card" id="profile">
 <span class="tag">CLASSIFIED FILE // PERSONAL & ACADEMIC</span>

 <div class="hero">
  <div>
   <h1>Assalamualaikum,<br>
   <span class="green">I am Aiyan Hossen.</span></h1>

   <p>Welcome to my personal archive. I am Aiyan Hossen, a student from Rajshahi, Bangladesh, currently studying in the Business Studies group. I enjoy creativity, technology, music, sports, travelling and learning new skills.</p>

   <p>Alongside my studies, I am interested in photography, video editing and creative media. I work as a cameraman with ZAATRA, a music band from Rajshahi. My aim is to keep learning, develop my abilities and build a successful future through hard work and creativity.</p>

   <div class="pills">
    <span class="pill">HSC 2028</span>
    <span class="pill">BUSINESS STUDIES</span>
    <span class="pill">VIDEO EDITING</span>
    <span class="pill">ZAATRA CAMERAMAN</span>
   </div>
  </div>

  <!-- নিজের ছবি বসানোর জায়গা -->
  <div class="photo-placeholder">
   <i class="fa-solid fa-user-plus"></i>
   <strong>YOUR PERSONAL PHOTO</strong>
   <small>Replace this box with your own photo</small>
  </div>
 </div>

 <div class="details">
  <div class="detail">
   <span class="tag">PERSONAL INFORMATION</span>
   <p><b>Name:</b> Aiyan Hossen</p>
   <p><b>Location:</b> Rajshahi, Bangladesh</p>
   <p><b>House:</b> Shimul House, Padma</p>
   <p><b>College Roll:</b> 421</p>
   <p><b>Creative Role:</b> Cameraman & Video Editor</p>
  </div>

  <div class="detail">
   <span class="tag">ACADEMIC INFORMATION</span>
   <p><b>Current Institution:</b> Rajshahi Cantonment Public School & College</p>
   <p><b>Previous Institution:</b> Rajshahi Education Board Government Model School & College</p>
   <p><b>SSC:</b> 2026</p>
   <p><b>SSC GPA:</b> 4.00</p>
   <p><b>Current Batch:</b> HSC 2028</p>
   <p><b>Group:</b> Business Studies</p>
  </div>
 </div>
</section>

<!-- SPORTS -->
<section class="card" id="sports">
 <span class="tag">MODULE 02 // SPORTS & FANDOM</span>
 <div class="section">
  <div>
   <h2>Football, Badminton & Brazil</h2>
   <p>Football and badminton are two of my favourite sports. I enjoy the excitement, teamwork and energy of the games. I also love following international football and supporting Brazil's national team.</p>
   <div class="pills">
    <span class="pill">FOOTBALL</span>
    <span class="pill">BADMINTON</span>
    <span class="pill">BRAZIL 🇧🇷</span>
   </div>
  </div>
  <div>
   <img class="section-img"
   src="https://images.unsplash.com/photo-1579952363873-27f3bade9f55?auto=format&fit=crop&w=1100&q=85"
   alt="Football field" loading="lazy">
   <br>
   <img class="section-img"
   src="https://images.unsplash.com/photo-1626224583764-f87db24ac4ea?auto=format&fit=crop&w=1100&q=85"
   alt="Badminton racket and shuttlecock" loading="lazy">
  </div>
 </div>
</section>

<!-- ZAATRA -->
<section class="card" id="zaatra">
 <span class="tag">MODULE 03 // MUSIC & CREATIVE WORK</span>
 <div class="section">
  <div>
   <h2>ZAATRA <span class="gold">Band</span></h2>
   <p>ZAATRA is a music band from Rajshahi. I am connected with the band as a cameraman and take part in capturing its creative activities, performances and memories. Working with a band gives me a chance to explore photography, video editing, teamwork and music culture.</p>

   <a class="btn" href="https://www.facebook.com/Zaatra.Band" target="_blank" rel="noopener noreferrer">
    <i class="fa-brands fa-facebook"></i> ZAATRA Facebook
   </a>
   <a class="btn" href="https://www.youtube.com/@zaatra-band" target="_blank" rel="noopener noreferrer">
    <i class="fa-brands fa-youtube"></i> ZAATRA YouTube
   </a>
  </div>

  <div>
   <img class="zaatra-logo" src="zaatra-logo.png" alt="ZAATRA official band logo">
  </div>
 </div>
</section>

<!-- COX'S BAZAR -->
<section class="card" id="travel">
 <span class="tag">MODULE 04 // TRAVEL & EXPLORATION</span>
 <div class="section">
  <div>
   <h2>Cox's Bazar <span class="gold">— My Favourite Place</span></h2>
   <p>I love exploring new places and experiencing different scenery. Cox's Bazar is my favourite place, known for its long sea beach, waves, sea breeze and beautiful coastal views. Travelling inspires me to discover more and make unforgettable memories.</p>
  </div>
  <img class="section-img"
   src="https://images.unsplash.com/photo-1507525428034-b723cf961d3e?auto=format&fit=crop&w=1100&q=85"
   alt="Beautiful sea beach" loading="lazy">
 </div>
</section>

<!-- BIKE -->
<section class="card" id="bike">
 <span class="tag">MODULE 05 // RIDING & EXPLORATION</span>
 <div class="section">
  <div>
   <h2>Bike Riding</h2>
   <p>Bike riding is one of my interests. I like the idea of exploring new roads, discovering places and enjoying the journey. For me, a good ride is about freedom, focus and responsible riding with proper safety.</p>
  </div>
  <img class="section-img"
   src="https://images.unsplash.com/photo-1558981806-ec527fa84c39?auto=format&fit=crop&w=1100&q=85"
   alt="Motorcycle on a scenic road" loading="lazy">
 </div>
</section>

<!-- BUSINESS -->
<section class="card" id="future">
 <span class="tag">MODULE 06 // FUTURE VISION</span>
 <div class="section">
  <div>
   <h2>Building My Own <span class="gold">Business</span></h2>
   <p>My biggest future goal is to become a successful businessman and build my own business. I want to create something meaningful, become independent and turn my ideas into reality. I believe learning, creativity, discipline and consistency are important steps towards that goal.</p>
   <div class="pills">
    <span class="pill">ENTREPRENEURSHIP</span>
    <span class="pill">BUSINESS IDEAS</span>
    <span class="pill">CREATIVITY</span>
    <span class="pill">FUTURE GOALS</span>
   </div>
  </div>
  <img class="section-img"
   src="https://images.unsplash.com/photo-1497366754035-f200968a6e72?auto=format&fit=crop&w=1100&q=85"
   alt="Modern business workspace" loading="lazy">
 </div>
</section>

</main>

<footer>
 <div class="logo">AIYAN HOSSEN</div>
 <p>HSC 2028 • Business Studies • Rajshahi, Bangladesh</p>
 <p class="gold">END OF ARCHIVE // DOOM PROTOCOL ACTIVE</p>
</footer>

</body>
</html>


