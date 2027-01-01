<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<meta name="theme-color" content="#020817">
<meta name="description" content="MKN314 Global Media Network — World Television, News and Digital Archive">
<title>MKN314 | Global Media Network</title>

<style>
:root{
  --bg:#020817;
  --deep:#030d20;
  --panel:#071b35;
  --blue:#078cff;
  --cyan:#00e5ff;
  --gold:#ffd36a;
  --white:#f4f9ff;
  --muted:#9eb5d0;
  --line:rgba(44,174,255,.42);
  --shadow:0 0 35px rgba(0,140,255,.18);
}
*{box-sizing:border-box}
html{scroll-behavior:smooth}
body{
  margin:0;
  color:var(--white);
  font-family:Tahoma,Arial,sans-serif;
  background:
    radial-gradient(ellipse at 50% -10%,#174b7c 0%,transparent 45%),
    radial-gradient(ellipse at 90% 50%,#082c4d 0%,transparent 40%),
    linear-gradient(145deg,#01040b,#06172d 55%,#020817);
  min-height:100vh;
  overflow-x:hidden;
}
a{color:inherit;text-decoration:none}
button,input{font-family:inherit}
.page-shell{
  width:min(1600px,100%);
  margin:auto;
  padding:12px clamp(10px,2vw,26px) 35px;
}

/* =========================================
   01 — سربرگ هوشمند و منوی اصلی 33333333333333333333333333
========================================= */
.header{
  position:sticky;
  top:8px;
  z-index:100;
  display:flex;
  align-items:center;
  gap:15px;
  min-height:76px;
  padding:10px 17px;
  border:1px solid rgba(0,190,255,.48);
  border-radius:20px;
  background:rgba(2,12,29,.84);
  backdrop-filter:blur(22px);
  box-shadow:0 8px 35px #0009,0 0 20px #008cff33;
}
.brand{
  display:flex;
  align-items:center;
  gap:10px;
  flex-shrink:0;
}
.brand-logo{
  width:49px;
  height:49px;
  display:grid;
  place-items:center;
  border-radius:14px;
  border:1px solid var(--gold);
  background:linear-gradient(145deg,#123c65,#020817);
  color:var(--gold);
  font-size:20px;
  font-weight:900;
  box-shadow:0 0 18px #ffc92844;
}
.brand-name{
  direction:ltr;
  font-size:27px;
  font-weight:900;
  letter-spacing:1px;
}
.brand-name span{color:var(--gold)}
.brand-caption{
  color:#8db8db;
  font-size:9px;
  direction:ltr;
  letter-spacing:1.5px;
}
.nav{
  flex:1;
  display:flex;
  justify-content:center;
  align-items:center;
  gap:6px;
}
.nav a{
  padding:10px 12px;
  border:1px solid transparent;
  border-radius:10px;
  font-size:11px;
  white-space:nowrap;
  color:#c7d9ed;
  transition:.25s;
}
.nav a:hover{
  color:var(--gold);
  border-color:#168ee8;
  background:#0b2b4b;
}
.header-tools{
  display:flex;
  align-items:center;
  gap:8px;
}
.search{
  width:145px;
  padding:10px;
  color:white;
  background:#031226;
  border:1px solid #176da8;
  border-radius:10px;
  outline:none;
}
.search:focus{border-color:var(--cyan)}
.menu-toggle{
  display:none;
  color:white;
  background:#0b2948;
  border:1px solid var(--line);
  border-radius:9px;
  padding:9px 12px;
}

/* =========================================
   02 — بنر سینمایی جهانی
========================================= */
.hero{
  position:relative;
  isolation:isolate;
  min-height:610px;
  margin:23px 0 35px;
  padding:55px 35px;
  overflow:hidden;
  display:grid;
  grid-template-columns:1fr 1fr;
  align-items:center;
  border:1px solid #087ec4;
  border-radius:30px;
  background:
    radial-gradient(ellipse at 75% 50%,#075b9a66,transparent 42%),
    linear-gradient(120deg,#020817,#082747 55%,#020817);
  box-shadow:0 0 45px #008cff22,inset 0 0 60px #0074c522;
}
.hero:before{
  content:"";
  position:absolute;
  inset:0;
  z-index:-1;
  opacity:.15;
  background-image:
    linear-gradient(rgba(75,170,255,.2) 1px,transparent 1px),
    linear-gradient(90deg,rgba(75,170,255,.2) 1px,transparent 1px);
  background-size:45px 45px;
  mask-image:linear-gradient(to bottom,black,transparent);
}
.hero-copy{
  position:relative;
  z-index:5;
  text-align:center;
}
.eyebrow{
  color:#9deaff;
  font-size:12px;
  letter-spacing:4px;
  direction:ltr;
}
.hero h1{
  direction:ltr;
  font-size:clamp(65px,9vw,125px);
  line-height:1;
  margin:18px 0 5px;
  font-weight:1000;
  letter-spacing:-5px;
  color:#e4f7ff;
  text-shadow:0 4px 0 #07528d,0 0 35px #008cff;
}
.hero h1 span{color:var(--gold)}
.hero h2{
  direction:ltr;
  font-size:clamp(20px,3vw,39px);
  margin:8px 0 22px;
  color:#d2eaff;
  letter-spacing:2px;
}
.hero-description{
  color:#b5cce4;
  font-size:13px;
  line-height:2.5;
  max-width:550px;
  margin:15px auto;
}
.hero-status{
  display:inline-flex;
  align-items:center;
  gap:9px;
  padding:9px 16px;
  border:1px solid #168ee8;
  border-radius:30px;
  background:#03172c;
  color:#a8eaff;
  font-size:10px;
  direction:ltr;
}
.status-dot{
  width:8px;
  height:8px;
  border-radius:50%;
  background:#00f5a0;
  box-shadow:0 0 12px #00f5a0;
}

/* قلب سه‌بعدی */
.heart-stage{
  position:relative;
  width:100%;
  height:135px;
  display:flex;
  justify-content:center;
  align-items:center;
  perspective:500px;
  margin:10px auto 0;
}
.heart{
  position:relative;
  width:76px;
  height:76px;
  background:linear-gradient(145deg,#ff638b,#d80046 55%,#650020);
  transform:rotate(-45deg);
  border-radius:10px;
  animation:heartBeat 1.5s ease-in-out infinite;
  box-shadow:
    0 0 20px #ff1c68,
    0 0 50px #f00068,
    inset 8px 8px 14px #ffffff44,
    inset -8px -8px 18px #4c001d;
}
.heart:before,.heart:after{
  content:"";
  position:absolute;
  width:76px;
  height:76px;
  border-radius:50%;
  background:inherit;
}
.heart:before{top:-38px;left:0}
.heart:after{left:38px;top:0}
.heart-halo{
  position:absolute;
  width:155px;
  height:155px;
  border:1px solid #ff4b8d88;
  border-radius:50%;
  box-shadow:0 0 25px #ff006655,inset 0 0 25px #ff006633;
  animation:halo 4s linear infinite;
}
.heart-ring{
  position:absolute;
  width:205px;
  height:85px;
  border:2px solid var(--gold);
  border-radius:50%;
  transform:rotate(-20deg);
  opacity:.7;
  box-shadow:0 0 18px #ffc928;
}
@keyframes heartBeat{
  0%,100%{transform:rotate(-45deg) scale(.9)}
  50%{transform:rotate(-45deg) scale(1.08)}
}
@keyframes halo{
  to{transform:rotate(360deg)}
}
.hero-slogan{
  display:inline-block;
  padding:12px 22px;
  border:1px solid #ffe8a0;
  border-radius:30px;
  color:#17100a;
  background:linear-gradient(90deg,#d99600,#ffeaa0,#d99600);
  box-shadow:0 0 25px #ffc92866;
  font-size:clamp(12px,1.5vw,16px);
  font-weight:900;
  direction:ltr;
}
.hero-persian{
  margin-top:17px;
  color:white;
  font-size:18px;
  font-weight:bold;
}
.hero-persian span{color:var(--gold)}
.hero-visual{
  position:relative;
  min-height:450px;
  display:grid;
  place-items:center;
}

/* کره زمین سه‌بعدی */
.globe{
  position:relative;
  width:min(370px,75vw);
  aspect-ratio:1;
  border-radius:50%;
  background:
    radial-gradient(circle at 30% 25%,#a9f5ff 0%,#2589ca 12%,#07518d 43%,#01162d 78%);
  border:2px solid #4dcaff;
  box-shadow:
    inset -40px -25px 65px #000,
    inset 15px 10px 30px #9cefff66,
    0 0 45px #008cffaa,
    0 0 100px #0077ff33;
  overflow:hidden;
  animation:globeFloat 6s ease-in-out infinite;
}
.globe:before{
  content:"";
  position:absolute;
  inset:-15%;
  border-radius:50%;
  background:
    repeating-linear-gradient(90deg,transparent 0 28px,#66dfff44 29px 30px,transparent 31px 60px),
    repeating-linear-gradient(0deg,transparent 0 28px,#66dfff33 29px 30px,transparent 31px 60px);
  transform:rotate(-18deg);
  opacity:.5;
}
.globe:after{
  content:"";
  position:absolute;
  inset:7%;
  border-radius:50%;
  border:1px solid #8deaff55;
  box-shadow:inset 0 0 40px #008cff55;
}
.globe-orbit{
  position:absolute;
  width:135%;
  height:35%;
  border:2px solid var(--gold);
  border-radius:50%;
  transform:rotate(-25deg);
  box-shadow:0 0 18px var(--gold);
}
.globe-orbit.second{
  width:150%;
  height:48%;
  border-color:#00dfff;
  transform:rotate(30deg);
  opacity:.7;
}
.globe-light{
  position:absolute;
  width:12px;
  height:12px;
  border-radius:50%;
  background:#fff;
  box-shadow:0 0 20px 8px #00cfff;
  top:22%;
  left:25%;
}
@keyframes globeFloat{
  0%,100%{transform:translateY(0) rotate(0)}
  50%{transform:translateY(-12px) rotate(3deg)}
}

/* =========================================
   03 — معرفی چهار درگاه اصلی
========================================= */
.section-heading{
  text-align:center;
  margin:55px 10px 25px;
}
.section-heading .mini{
  color:var(--cyan);
  font-size:10px;
  letter-spacing:3px;
  direction:ltr;
}
.section-heading h2{
  font-size:clamp(22px,3vw,32px);
  color:var(--gold);
  margin:10px 0;
}
.section-heading p{
  color:var(--muted);
  font-size:12px;
  line-height:2;
}
.portal-grid{
  display:grid;
  grid-template-columns:repeat(4,minmax(0,1fr));
  gap:17px;
  margin:25px 0 60px;
}
.portal-card{
  position:relative;
  min-width:0;
  min-height:390px;
  padding:13px;
  overflow:hidden;
  display:flex;
  flex-direction:column;
  text-align:center;
  border:1px solid #087ec4;
  border-radius:23px;
  background:
    radial-gradient(ellipse at 50% 0%,#155487 0%,transparent 55%),
    linear-gradient(160deg,#0a294a,#041329 65%,#020817);
  box-shadow:0 12px 30px #0007,0 0 20px #008cff22;
  transition:transform .4s,border-color .4s,box-shadow .4s;
}
.portal-card:before{
  content:"";
  position:absolute;
  top:0;
  left:-100%;
  width:60%;
  height:100%;
  background:linear-gradient(90deg,transparent,#ffffff0c,transparent);
  transform:skewX(-20deg);
  transition:.7s;
}
.portal-card:hover:before{left:150%}
.portal-card:hover{
  transform:translateY(-9px);
  border-color:var(--gold);
  box-shadow:0 15px 40px #0008,0 0 30px #008cff55;
}
.card-number{
  position:absolute;
  top:13px;
  right:13px;
  width:39px;
  height:39px;
  display:grid;
  place-items:center;
  border-radius:50%;
  color:#17100a;
  font-weight:900;
  background:linear-gradient(#fff0a9,#e4a300);
  box-shadow:0 0 17px #ffc92877;
  direction:ltr;
  z-index:2;
}
.portal-art{
  height:190px;
  margin-top:25px;
  display:grid;
  place-items:center;
  position:relative;
  overflow:hidden;
  border:1px solid #157fc1;
  border-radius:17px;
  background:
    radial-gradient(circle,#14558a,#06172e 70%);
}
.portal-art:after{
  content:"";
  position:absolute;
  width:160px;
  height:160px;
  border:1px solid #00cfff55;
  border-radius:50%;
  box-shadow:0 0 25px #008cff33;
}
.portal-symbol{
  position:relative;
  z-index:2;
  font-size:82px;
  filter:drop-shadow(0 0 18px #00baff);
  transition:.4s;
}
.portal-card:hover .portal-symbol{
  transform:scale(1.12) rotate(-5deg);
}
.art-label{
  position:absolute;
  bottom:10px;
  z-index:3;
  font-size:10px;
  color:#b8e9ff;
  letter-spacing:2px;
  direction:ltr;
}
.portal-card h3{
  font-size:16px;
  margin:16px 3px 4px;
}
.portal-en{
  color:var(--gold);
  font-size:10px;
  font-weight:bold;
  direction:ltr;
  margin:5px 0 12px;
}
.portal-card p{
  color:#a9c1da;
  font-size:11px;
  line-height:2.2;
  margin:0 4px 18px;
  flex:1;
}
.portal-button{
  display:flex;
  justify-content:center;
  align-items:center;
  gap:8px;
  padding:12px 8px;
  border:1px solid #ffe8a0;
  border-radius:30px;
  background:linear-gradient(100deg,#d18b00,#ffe88d,#d18b00);
  color:#17100a;
  font-size:11px;
  font-weight:bold;
  transition:.25s;
}
.portal-button:hover{
  filter:brightness(1.15);
  box-shadow:0 0 20px #ffc92866;
}

/* =========================================
   04 — شبکه‌های رسمی و ارتباطات
========================================= */
.network-section{
  margin:50px 0 35px;
  padding:30px;
  border:1px solid #087ec4;
  border-radius:25px;
  background:
    radial-gradient(ellipse at 50% 0%,#123f69,transparent 60%),
    linear-gradient(145deg,#071c36,#020817);
  box-shadow:var(--shadow);
}
.network-heading{text-align:center;margin-bottom:27px}
.network-logo{
  color:var(--gold);
  font-size:28px;
  font-weight:900;
  text-shadow:0 0 18px #ffc92866;
}
.network-heading h2{font-size:25px;margin:8px 0}
.network-heading p{
  color:var(--muted);
  font-size:12px;
  line-height:2.2;
}
.network-grid{
  display:grid;
  grid-template-columns:repeat(3,minmax(0,1fr));
  gap:12px;
}
.network-item{
  display:flex;
  align-items:center;
  gap:12px;
  min-width:0;
  padding:13px;
  border:1px solid #176da8;
  border-radius:14px;
  background:linear-gradient(130deg,#10365a,#041326);
  transition:.25s;
}
.network-item:hover{
  transform:translateY(-3px);
  border-color:var(--gold);
  box-shadow:0 0 18px #008cff44;
}
.network-icon{
  flex:0 0 42px;
  height:42px;
  display:grid;
  place-items:center;
  border:1px solid #36baff;
  border-radius:12px;
  background:#082c50;
  color:white;
  font-size:19px;
  font-weight:bold;
  direction:ltr;
}
.network-info{min-width:0;flex:1}
.network-info strong{
  display:block;
  font-size:12px;
  margin-bottom:5px;
}
.network-info small{
  display:block;
  direction:ltr;
  text-align:right;
  color:var(--gold);
  font-size:10px;
  overflow-wrap:anywhere;
}
.network-arrow{color:var(--cyan);font-size:19px}

/* =========================================
   05 — فوتر سازمانی
========================================= */
.footer{
  margin-top:30px;
  padding:30px 20px;
  text-align:center;
  border:1px solid #087ec4;
  border-radius:20px;
  background:linear-gradient(100deg,#020817,#092747,#020817);
  box-shadow:0 0 25px #008cff22;
}
.footer-brand{
  color:var(--gold);
  font-size:30px;
  font-weight:900;
  direction:ltr;
}
.footer-title{
  color:#b6d4ef;
  font-size:12px;
  direction:ltr;
}
.footer-motto{
  margin:15px auto;
  color:#e5f4ff;
  font-size:13px;
  direction:ltr;
}
.footer-founder{
  color:#a7bad0;
  font-size:11px;
}
.footer-founder strong{color:var(--gold)}
.copyright{
  margin-top:20px;
  padding-top:15px;
  border-top:1px solid #ffffff18;
  color:#829ab5;
  font-size:10px;
  direction:ltr;
}

/* =========================================
   06 — واکنش‌گرایی
========================================= */
@media(max-width:1150px){
  .header{flex-wrap:wrap}
  .nav{order:3;flex-basis:100%;overflow-x:auto;justify-content:flex-start}
  .portal-grid{grid-template-columns:repeat(2,minmax(0,1fr))}
}
@media(max-width:760px){
  .page-shell{padding:7px}
  .header{top:4px;padding:8px}
  .brand-name{font-size:22px}
  .brand-logo{width:41px;height:41px}
  .nav{gap:2px}
  .nav a{padding:8px;font-size:10px}
  .search{width:110px}
  .hero{
    grid-template-columns:1fr;
    min-height:auto;
    padding:35px 15px;
  }
  .hero-visual{min-height:280px;grid-row:1}
  .globe{width:240px}
  .hero-copy{grid-row:2}
  .hero h1{font-size:76px}
  .hero h2{font-size:22px}
  .heart-stage{height:110px}
  .portal-grid{gap:10px}
  .portal-card{min-height:340px;padding:9px}
  .portal-art{height:145px}
  .portal-symbol{font-size:65px}
  .portal-card h3{font-size:13px}
  .portal-card p{font-size:10px}
  .network-section{padding:15px}
  .network-grid{grid-template-columns:repeat(2,minmax(0,1fr))}
}
@media(max-width:430px){
  .header-tools{flex:1}
  .search{flex:1;width:70px}
  .portal-grid{grid-template-columns:1fr}
  .portal-card{min-height:365px}
  .portal-art{height:180px}
  .network-grid{grid-template-columns:1fr}
  .hero-persian{font-size:15px}
}
@media(prefers-reduced-motion:reduce){
  *,*:before,*:after{
    animation:none!important;
    scroll-behavior:auto!important;
    transition:none!important;
  }
}
</style>
</head>

<body>
<div class="page-shell">

<!-- سربرگ -->
<header class="header" id="top">
  <a class="brand" href="https://mkn314.com/" aria-label="MKN314">
    <div class="brand-logo">M</div>
    <div>
      <div class="brand-name">MKN<span>314</span></div>
      <div class="brand-caption">GLOBAL MEDIA NETWORK</div>
    </div>
  </a>

  <nav class="nav">
    <a href="#top">صفحه اصلی</a>
    <a href="#portals">درگاه‌های رسانه‌ای</a>
    <a href="#card-world">شبکه‌های جهان</a>
    <a href="#card-tv">تلویزیون MKN314</a>
    <a href="#network">ارتباطات رسمی</a>
  </nav>

  <div class="header-tools">
    <input class="search" id="searchInput" type="search" placeholder="جست‌وجو..." aria-label="جست‌وجو">
    <button class="menu-toggle" id="menuToggle" aria-label="نمایش منو">☰</button>
  </div>
</header>

<main>

<!-- بنر اصلی جهانی -->
<section class="hero">

  <div class="hero-copy">
    <div class="eyebrow">MESOPOTAMIA KURDISTAN NEWS</div>

    <h1>MKN<span>314</span></h1>

    <h2>GLOBAL MEDIA NETWORK</h2>

    <div class="hero-description">
      پلتفرم مستقل رسانه‌ای برای ارتباط با جهان،
      دسترسی به شبکه‌های تلویزیونی و انتشار اخبار و مستندات
      <!-- قاب ۰۴ ـ تلویزیون جهانی MKN314 | نسخه مستقل و قابل توسعه -->
<section id="mkn-world-tv" class="mkn-tv" dir="rtl" lang="fa">
<style>
#mkn-world-tv{--bg:#061326;--panel:#0b1d36;--line:#1b4c78;--blue:#16a8ee;--gold:#f5bd36;--txt:#edf6ff;--muted:#a9bfd4;color:var(--txt);font-family:Tahoma,Arial,sans-serif;background:radial-gradient(ellipse at 50% -20%,#164c78 0,#081a31 48%,#040b16 100%);border:1px solid #1c5b8b;border-radius:22px;padding:clamp(12px,2vw,24px);box-shadow:0 0 28px #008cff24;overflow:hidden}
#mkn-world-tv *{box-sizing:border-box}#mkn-world-tv button,#mkn-world-tv select,#mkn-world-tv input{font:inherit}#mkn-world-tv .tv-head{display:flex;align-items:center;justify-content:space-between;gap:14px;flex-wrap:wrap;border-bottom:1px solid #24577d;padding-bottom:15px;margin-bottom:16px}.mkn-tv .brand{display:flex;align-items:center;gap:12px}.mkn-tv .brand-mark{width:48px;height:48px;border-radius:50%;display:grid;place-items:center;background:linear-gradient(145deg,#19b8ff,#07518e);font-weight:900;font-size:19px;box-shadow:0 0 18px #16a8ee88}.mkn-tv h2{font-size:clamp(20px,3vw,30px);margin:0}.mkn-tv .sub{font-size:12px;color:var(--muted);margin-top:5px}.mkn-tv .live-pill{border:1px solid #2678a9;border-radius:30px;padding:8px 13px;color:#bceaff;font-size:12px}.mkn-tv .layout{display:grid;grid-template-columns:minmax(0,1.8fr) minmax(250px,.8fr);gap:16px}.mkn-tv .screen-card,.mkn-tv .side-card,.mkn-tv .toolbar,.mkn-tv .channel-card{background:linear-gradient(145deg,#102b49dd,#07182bdd);border:1px solid #24577d;border-radius:16px}.mkn-tv .screen-card{padding:12px;min-width:0}.mkn-tv .screen-wrap{position:relative;background:#000;border-radius:12px;overflow:hidden;aspect-ratio:16/9;display:grid;place-items:center}.mkn-tv video{display:block;width:100%;height:100%;background:#000;object-fit:contain}.mkn-tv .screen-empty{position:absolute;inset:0;display:flex;flex-direction:column;align-items:center;justify-content:center;text-align:center;padding:20px;color:#a9c8e2;pointer-events:none}.mkn-tv .screen-empty b{font-size:clamp(18px,3vw,28px);color:#eaf7ff;margin:10px 0}.mkn-tv .screen-empty span{font-size:12px}.mkn-tv .now-playing{display:flex;justify-content:space-between;align-items:center;gap:10px;flex-wrap:wrap;padding:12px 3px 2px}.mkn-tv .now-playing strong{font-size:15px}.mkn-tv #mknStatus{font-size:12px;color:#9fc3df}.mkn-tv .controls{display:flex;gap:8px;flex-wrap:wrap;margin-top:12px}.mkn-tv button,.mkn-tv select,.mkn-tv input{border:1px solid #28628e;background:#0b2039;color:var(--txt);border-radius:10px;padding:10px 12px;min-height:40px}.mkn-tv button{cursor:pointer;transition:.18s}.mkn-tv button:hover{border-color:var(--blue);box-shadow:0 0 12px #0ca9ef38;transform:translateY(-1px)}.mkn-tv button:disabled{opacity:.45;cursor:not-allowed;transform:none}.mkn-tv .primary{background:linear-gradient(120deg,#f8ce55,#d88b0c);border-color:#ffdb73;color:#101725;font-weight:800}.mkn-tv .side-card{padding:14px}.mkn-tv .side-card h3{font-size:15px;margin:0 0 12px}.mkn-tv .stat-grid{display:grid;grid-template-columns:1fr 1fr;gap:9px}.mkn-tv .stat{background:#07172a;border:1px solid #1d4568;border-radius:12px;padding:12px}.mkn-tv .stat b{display:block;color:var(--gold);font-size:22px}.mkn-tv .stat span{font-size:11px;color:var(--muted)}.mkn-tv .special-langs{display:grid;grid-template-columns:1fr 1fr;gap:8px;margin-top:12px}.mkn-tv .special-langs button{text-align:right}.mkn-tv .special-langs small{display:block;color:#a9c8e2;font-size:10px;margin-top:4px}.mkn-tv .notice{font-size:11px;line-height:1.9;color:#9bb5cb;margin:12px 2px 0}.mkn-tv .filters{display:grid;grid-template-columns:2fr repeat(3,minmax(130px,1fr));gap:8px}.mkn-tv .toolbar{padding:12px;margin-top:16px}.mkn-tv input{width:100%;min-width:0}.mkn-tv select{width:100%;min-width:0}.mkn-tv .toolbar-actions{display:flex;gap:8px;flex-wrap:wrap;margin-top:10px}.mkn-tv .toolbar-actions button.active{background:#0d4c77;border-color:#39baff}.mkn-tv .section-row{display:flex;align-items:center;justify-content:space-between;gap:10px;flex-wrap:wrap;margin:18px 2px 10px}.mkn-tv .section-row h3{margin:0;font-size:17px}.mkn-tv .count{font-size:12px;color:var(--muted)}.mkn-tv .channel-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(175px,1fr));gap:10px}.mkn-tv .channel-card{padding:12px;min-width:0;display:flex;flex-direction:column;gap:9px;transition:.18s}.mkn-tv .channel-card:hover{border-color:#29aef3;box-shadow:0 0 15px #079de933}.mkn-tv .channel-top{display:flex;align-items:center;gap:9px;min-width:0}.mkn-tv .logo,.mkn-tv .logo-fallback{width:48px;height:48px;flex:0 0 48px;border-radius:9px}.mkn-tv .logo{object-fit:contain;background:#fff;padding:4px}.mkn-tv .logo-fallback{display:grid;place-items:center;background:#123d61;color:#bdeaff;font-weight:bold}.mkn-tv .channel-name{font-size:13px;font-weight:700;overflow-wrap:anywhere}.mkn-tv .meta{font-size:10px;color:var(--muted);line-height:1.7}.mkn-tv .card-actions{display:flex;gap:6px;margin-top:auto}.mkn-tv .card-actions button{flex:1;padding:8px 6px;font-size:11px;min-height:34px}.mkn-tv .pager{display:flex;justify-content:center;align-items:center;gap:8px;margin:16px 0 4px;flex-wrap:wrap}.mkn-tv .pager span{font-size:12px;color:var(--muted)}.mkn-tv .empty{padding:25px;text-align:center;color:var(--muted);border:1px dashed #315c7c;border-radius:12px;grid-column:1/-1}.mkn-tv .translation-box{margin-top:12px;padding:12px;border:1px solid #24577d;border-radius:12px;background:#07182b}.mkn-tv .translation-box p{font-size:11px;line-height:1.8;color:var(--muted);margin:7px 0 0}.mkn-tv .translation-box select{max-width:260px}
@media(max-width:850px){.mkn-tv .layout{grid-template-columns:1fr}.mkn-tv .filters{grid-template-columns:1fr 1fr}}@media(max-width:520px){#mkn-world-tv{border-radius:13px;padding:10px}.mkn-tv .filters{grid-template-columns:1fr}.mkn-tv .channel-grid{grid-template-columns:repeat(2,minmax(0,1fr))}.mkn-tv .channel-card{padding:9px}.mkn-tv .logo,.mkn-tv .logo-fallback{width:38px;height:38px;flex-basis:38px}}
</style>
<!-- قاب ۰۴-۱: سربرگ و هویت تلویزیون -->
<header class="tv-head"><div class="brand"><div class="brand-mark" aria-hidden="true">MKN</div><div><h2>تلویزیون جهانی MKN314</h2><div class="sub">MKN314 WORLD LIVE TV · GLOBAL CHANNEL DIRECTORY</div></div></div><div class="live-pill">● سامانه فهرست شبکه‌ها</div></header>
<div class="layout">
<!-- قاب ۰۴-۲: پخش‌کننده اصلی -->
<div class="screen-card"><div class="screen-wrap"><video id="mknVideo" controls playsinline preload="metadata"></video><div class="screen-empty" id="mknScreenEmpty"><div style="font-size:38px">▶</div><b>MKN314 WORLD LIVE TV</b><span>برای شروع، یک شبکه را از فهرست انتخاب کنید.</span></div></div><div class="now-playing"><strong id="mknNowTitle">هیچ شبکه‌ای انتخاب نشده است</strong><span id="mknStatus" role="status" aria-live="polite">در انتظار دریافت فهرست شبکه‌ها…</span></div><div class="controls"><button type="button" id="mknStop">توقف پخش</button><button type="button" id="mknFullscreen">تمام‌صفحه</button><button type="button" id="mknPrev">شبکه قبلی</button><button type="button" id="mknNext">شبکه بعدی</button><select id="mknQuality" aria-label="کیفیت پخش"><option value="-1">کیفیت خودکار</option></select></div>
<!-- قاب ۰۴-۳: انتخاب زیرنویس و ترک صوتی موجود در استریم -->
<div class="translation-box"><strong>زیرنویس و زبان صوتی شبکه</strong><div class="controls"><select id="mknTextTrack" aria-label="انتخاب زیرنویس"><option value="-1">زیرنویس: خاموش</option></select><select id="mknAudioTrack" aria-label="انتخاب صدای شبکه"><option value="-1">صدای اصلی / خودکار</option></select></div><p>فقط زیرنویس و ترک‌های صوتی‌ای قابل انتخاب‌اند که خود شبکه ارائه کرده باشد. ترجمه یا دوبله زنده در این نسخه فعال نیست و به سرویس جداگانه پردازش گفتار و ترجمه نیاز دارد.</p></div></div>
<!-- قاب ۰۴-۴: آمار و بخش زبان‌های ویژه -->
<aside class="side-card"><h3>مرکز شبکه‌های جهانی</h3><div class="stat-grid"><div class="stat"><b id="mknTotal">۰</b><span>شبکه دارای استریم</span></div><div class="stat"><b id="mknVisible">۰</b><span>نتیجه فیلترشده</span></div><div class="stat"><b id="mknFavorites">۰</b><span>علاقه‌مندی‌ها</span></div><div class="stat"><b id="mknCountries">۰</b><span>کشورهای موجود</span></div></div><div class="special-langs"><button type="button" data-special-lang="fas">شبکه‌های فارسی‌زبان<small>فارسی و دری</small></button><button type="button" data-special-lang="kur">شبکه‌های کوردی‌زبان<small>گونه‌های ثبت‌شده کوردی</small></button></div><p class="notice">اطلاعات از فهرست عمومی IPTV-org دریافت می‌شود. وجود نشانی در فهرست، تضمین‌کننده پخش در همه کشورها و دستگاه‌ها نیست.</p></aside></div>
<!-- قاب ۰۴-۵: جست‌وجو و فیلتر -->
<div class="toolbar"><div class="filters"><input id="mknSearch" type="search" placeholder="جست‌وجوی نام شبکه…" aria-label="جست‌وجوی شبکه"><select id="mknLanguage"><option value="">همه زبان‌ها</option><option value="fas">فارسی / دری</option><option value="kur">کوردی</option><option value="ara">عربی</option><option value="eng">انگلیسی</option><option value="tur">ترکی</option></select><select id="mknCountry"><option value="">همه کشورها</option></select><select id="mknCategory"><option value="">همه موضوع‌ها</option></select></div><div class="toolbar-actions"><button type="button" data-quick-lang="fas">فارسی</button><button type="button" data-quick-lang="kur">کوردی</button><button type="button" data-quick-lang="ara">عربی</button><button type="button" data-quick-lang="eng">English</button><button type="button" data-quick-lang="">همه زبان‌ها</button><button type="button" id="mknFavOnly">★ علاقه‌مندی‌ها</button><button type="button" id="mknReload">به‌روزرسانی فهرست</button></div></div>
<!-- قاب ۰۴-۶: کارت‌های شبکه -->
<div class="section-row"><h3 id="mknListTitle">فهرست شبکه‌های جهان</h3><span class="count" id="mknCount">در حال بارگذاری…</span></div><div class="channel-grid" id="mknChannels"><div class="empty">در حال دریافت اطلاعات شبکه‌ها…</div></div><nav class="pager" aria-label="صفحه‌بندی شبکه‌ها"><button type="button" id="mknPagePrev">صفحه قبل</button><span id="mknPageInfo">صفحه ۱</span><button type="button" id="mknPageNext">صفحه بعد</button></nav><p class="notice" id="mknLoadError" role="status" aria-live="polite"></p>
</section>
<script src="https://cdn.jsdelivr.net/npm/hls.js@latest"></script>
<script>
(() => {
 "use strict";
 // قاب ۰۴-۷: تنظیم منابع داده و متغیرهای اصلی
 const ROOT=document.getElementById('mkn-world-tv'); if(!ROOT||ROOT.dataset.ready==='1')return; ROOT.dataset.ready='1';
 const API={channels:'https://iptv-org.github.io/api/channels.json',streams:'https://iptv-org.github.io/api/streams.json',feeds:'https://iptv-org.github.io/api/feeds.json',countries:'https://iptv-org.github.io/api/countries.json',categories:'https://iptv-org.github.io/api/categories.json'};
 const PAGE_SIZE=24,$=id=>ROOT.querySelector('#'+id),video=$('mknVideo');
 const state={all:[],filtered:[],page:1,currentId:null,favorites:new Set(),favoritesOnly:false,specialLanguage:'',hls:null};
 try{state.favorites=new Set(JSON.parse(localStorage.getItem('mkn314-tv-favorites')||'[]'));}catch(e){}
 const digits=n=>Number(n||0).toLocaleString('fa-IR'),norm=s=>String(s||'').toLocaleLowerCase().normalize('NFD').replace(/[\u0300-\u036f]/g,'').trim(),uniq=a=>[...new Set(a.filter(Boolean))];
 const status=s=>$('mknStatus').textContent=s,err=s=>$('mknLoadError').textContent=s,escapeHTML=s=>String(s??'').replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
 async function json(url){const r=await fetch(url,{cache:'no-store'});if(!r.ok)throw Error('HTTP '+r.status);return r.json();}
 // قاب ۰۴-۸: اتصال اطلاعات شبکه، استریم و زبان فید
 function merge(channels,streams,feeds){const cm=new Map(channels.map(c=>[c.id,c])),fm=new Map(feeds.map(f=>[f.id,f])),group=new Map();for(const s of streams){if(!s.channel||!s.url||!/^https?:\/\//i.test(s.url))continue;const c=cm.get(s.channel);if(!c||c.is_nsfw)continue;const f=s.feed?fm.get(s.feed):null;let langs=uniq([...(f?.languages||[]),...(c.languages||[])]);const n=norm([c.name,...(c.alt_names||[])].join(' '));if(!langs.length){if(/persian|farsi|فارسی|دری/.test(n))langs.push('fas');if(/kurd|کورد|کرد|sorani|kurmanji/.test(n))langs.push('kur');}const x={id:c.id,name:c.name,alts:c.alt_names||[],country:c.country||'',categories:c.categories||[],languages:langs,logo:c.logo||'',url:s.url,quality:s.quality||'',labels:s.labels||[],title:s.title||''};if(!group.has(c.id))group.set(c.id,[]);group.get(c.id).push(x);}return [...group.values()].map(a=>a[0]);}
 const langName=c=>({fas:'فارسی / دری',kur:'کوردی',ara:'عربی',eng:'انگلیسی',tur:'ترکی',fra:'فرانسوی',deu:'آلمانی',spa:'اسپانیایی'}[c]||c);
 function filters(countries,categories){const cm=new Map(countries.map(c=>[c.code,c.name]));$('mknCountry').innerHTML='<option value="">همه کشورها</option>'+uniq(state.all.map(x=>x.country)).sort().map(c=>`<option value="${escapeHTML(c)}">${escapeHTML(cm.get(c)||c)}</option>`).join('');$('mknCategory').innerHTML='<option value="">همه موضوع‌ها</option>'+categories.map(c=>`<option value="${escapeHTML(c.id)}">${escapeHTML(c.name)}</option>`).join('');$('mknCountries').textContent=digits(uniq(state.all.map(x=>x.country)).length);}
 // قاب ۰۴-۹: فیلتر جست‌وجو، زبان، کشور، دسته و علاقه‌مندی
 function filter(){const q=norm($('mknSearch').value),l=$('mknLanguage').value,c=$('mknCountry').value,k=$('mknCategory').value;state.filtered=state.all.filter(x=>(!q||norm([x.name,...x.alts,x.id].join(' ')).includes(q))&&(!l||x.languages.includes(l))&&(!c||x.country===c)&&(!k||x.categories.includes(k))&&(!state.specialLanguage||x.languages.includes(state.specialLanguage))&&(!state.favoritesOnly||state.favorites.has(x.id)));state.page=1;render();}
 // قاب ۰۴-۱۰: نمایش صفحه‌ای کارت‌ها برای کاهش فشار مرورگر
 function render(){const start=(state.page-1)*PAGE_SIZE,items=state.filtered.slice(start,start+PAGE_SIZE),pages=Math.max(1,Math.ceil(state.filtered.length/PAGE_SIZE));$('mknTotal').textContent=digits(state.all.length);$('mknVisible').textContent=digits(state.filtered.length);$('mknFavorites').textContent=digits(state.favorites.size);$('mknCount').textContent=digits(state.filtered.length)+' شبکه';$('mknPageInfo').textContent=`صفحه ${digits(state.page)} از ${digits(pages)}`;$('mknPagePrev').disabled=state.page<=1;$('mknPageNext').disabled=state.page>=pages;$('mknChannels').replaceChildren();if(!items.length){$('mknChannels').innerHTML='<div class="empty">شبکه‌ای پیدا نشد؛ فیلترها را تغییر دهید.</div>';return;}const countries=new Map([...$('mknCountry').options].map(o=>[o.value,o.textContent]));for(const ch of items){const card=document.createElement('article');card.className='channel-card';const top=document.createElement('div');top.className='channel-top';if(ch.logo){const img=document.createElement('img');img.className='logo';img.loading='lazy';img.alt='';img.src=ch.logo;img.onerror=()=>{const f=document.createElement('div');f.className='logo-fallback';f.textContent='TV';img.replaceWith(f);};top.append(img);}else{const f=document.createElement('div');f.className='logo-fallback';f.textContent='TV';top.append(f);}const name=document.createElement('div');name.className='channel-name';name.textContent=ch.name;top.append(name);const meta=document.createElement('div');meta.className='meta';meta.textContent=(countries.get(ch.country)||ch.country||'کشور نامشخص')+' · '+(ch.languages.map(langName).join('، ')||'زبان ثبت‌نشده')+(ch.quality?' · '+ch.quality:'');const actions=document.createElement('div');actions.className='card-actions';const play=document.createElement('button');play.className='primary';play.type='button';play.textContent='▶ پخش';play.onclick=()=>playChannel(ch.id);const fav=document.createElement('button');fav.type='button';fav.textContent=state.favorites.has(ch.id)?'★':'☆';fav.title='علاقه‌مندی';fav.onclick=()=>favorite(ch.id);actions.append(play,fav);card.append(top,meta,actions);$('mknChannels').append(card);}}
 function destroy(){if(state.hls){state.hls.destroy();state.hls=null;}video.pause();video.removeAttribute('src');video.load();$('mknQuality').innerHTML='<option value="-1">کیفیت خودکار</option>';$('mknTextTrack').innerHTML='<option value="-1">زیرنویس: خاموش</option>';$('mknAudioTrack').innerHTML='<option value="-1">صدای اصلی / خودکار</option>';}
 // قاب ۰۴-۱۱: پخش HLS؛ بعضی لینک‌ها به علت محدودیت منبع قابل پخش نیستند
 async function playChannel(id){const ch=state.all.find(x=>x.id===id);if(!ch)return;state.currentId=id;destroy();$('mknNowTitle').textContent=ch.name;$('mknScreenEmpty').style.display='none';status('در حال اتصال به استریم…');try{if(window.Hls&&Hls.isSupported()){state.hls=new Hls({enableWorker:true,lowLatencyMode:true,backBufferLength:30});state.hls.loadSource(ch.url);state.hls.attachMedia(video);state.hls.on(Hls.Events.MANIFEST_PARSED,()=>{const levels=state.hls.levels||[];$('mknQuality').innerHTML='<option value="-1">کیفیت خودکار</option>'+levels.map((x,i)=>`<option value="${i}">${x.height?x.height+'p':Math.round((x.bitrate||0)/1000)+' kbps'}</option>`).join('');video.play().then(()=>status('در حال پخش')).catch(()=>status('برای شروع، دکمه پخش را بزنید.'));tracks();});state.hls.on(Hls.Events.AUDIO_TRACKS_UPDATED,tracks);state.hls.on(Hls.Events.ERROR,(_,d)=>{if(d.fatal)status('خطای پخش یا محدودیت دسترسی؛ شبکه دیگری را امتحان کنید.');});}else if(video.canPlayType('application/vnd.apple.mpegurl')){video.src=ch.url;video.addEventListener('loadedmetadata',()=>{video.play().then(()=>status('در حال پخش')).catch(()=>status('برای شروع، دکمه پخش را بزنید.'));tracks();},{once:true});}else throw Error('مرورگر از پخش HLS پشتیبانی نمی‌کند.');}catch(e){$('mknScreenEmpty').style.display='flex';status(e.message||'پخش این شبکه ممکن نیست.');}}
 function tracks(){const tt=[...video.textTracks];$('mknTextTrack').innerHTML='<option value="-1">زیرنویس: خاموش</option>'+tt.map((t,i)=>`<option value="${i}">${escapeHTML(t.label||t.language||'زیرنویس '+(i+1))}</option>`).join('');const at=state.hls?.audioTracks||[];$('mknAudioTrack').innerHTML='<option value="-1">صدای اصلی / خودکار</option>'+at.map((t,i)=>`<option value="${i}">${escapeHTML(t.name||t.lang||'صدای '+(i+1))}</option>`).join('');}
 function favorite(id){state.favorites.has(id)?state.favorites.delete(id):state.favorites.add(id);try{localStorage.setItem('mkn314-tv-favorites',JSON.stringify([...state.favorites]));}catch(e){}filter();}
 // قاب ۰۴-۱۲: کنترل‌های پخش، صفحه‌بندی و فیلتر سریع
 ['mknSearch','mknLanguage','mknCountry','mknCategory'].forEach(id=>$(id).addEventListener(id==='mknSearch'?'input':'change',filter));$('mknFavOnly').onclick=()=>{state.favoritesOnly=!state.favoritesOnly;$('mknFavOnly').classList.toggle('active',state.favoritesOnly);filter();};$('mknReload').onclick=load;$('mknStop').onclick=()=>{destroy();$('mknScreenEmpty').style.display='flex';$('mknNowTitle').textContent='هیچ شبکه‌ای انتخاب نشده است';status('پخش متوقف شد.');};$('mknFullscreen').onclick=()=>{const el=$('mknVideo').parentElement;document.fullscreenElement?document.exitFullscreen?.():el.requestFullscreen?.();};function step(d){if(!state.filtered.length)return;let i=state.filtered.findIndex(x=>x.id===state.currentId);i=(i+d+state.filtered.length)%state.filtered.length;playChannel(state.filtered[i].id);}$('mknPrev').onclick=()=>step(-1);$('mknNext').onclick=()=>step(1);$('mknPagePrev').onclick=()=>{if(state.page>1){state.page--;render();}};$('mknPageNext').onclick=()=>{if(state.page<Math.ceil(state.filtered.length/PAGE_SIZE)){state.page++;render();}};$('mknQuality').onchange=()=>{if(state.hls)state.hls.currentLevel=Number($('mknQuality').value);};$('mknTextTrack').onchange=()=>[...video.textTracks].forEach((t,i)=>t.mode=Number($('mknTextTrack').value)===i?'showing':'disabled');$('mknAudioTrack').onchange=()=>{if(state.hls&&Number($('mknAudioTrack').value)>=0)state.hls.audioTrack=Number($('mknAudioTrack').value);};
 ROOT.querySelectorAll('[data-quick-lang]').forEach(b=>b.onclick=()=>{$('mknLanguage').value=b.dataset.quickLang;state.specialLanguage='';filter();});ROOT.querySelectorAll('[data-special-lang]').forEach(b=>b.onclick=()=>{state.specialLanguage=b.dataset.specialLang;$('mknLanguage').value='';$('mknListTitle').textContent=state.specialLanguage==='fas'?'شبکه‌های فارسی‌زبان':'شبکه‌های کوردی‌زبان';filter();});$('mknLanguage').addEventListener('change',()=>{state.specialLanguage='';$('mknListTitle').textContent='فهرست شبکه‌های جهان';});
 // قاب ۰۴-۱۳: بارگذاری داده‌ها؛ تعداد واقعی وابسته به API است، نه عدد ساختگی
 async function load(){err('');status('در حال دریافت فهرست شبکه‌ها…');$('mknChannels').innerHTML='<div class="empty">در حال بارگذاری اطلاعات جهانی…</div>';try{const [c,s,f,co,ca]=await Promise.all([json(API.channels),json(API.streams),json(API.feeds),json(API.countries).catch(()=>[]),json(API.categories).catch(()=>[])]);state.all=merge(c,s,f);filters(co,ca);filter();status('فهرست به‌روزرسانی شد؛ یک شبکه را انتخاب کنید.');}catch(e){status('دریافت فهرست ناموفق بود.');err('ارتباط با API برقرار نشد. اینترنت یا دسترسی سرویس را بررسی کنید و دوباره تلاش کنید. '+e.message);$('mknChannels').innerHTML='<div class="empty">فهرست شبکه‌ها در دسترس نیست.</div>';}}
 load();
})();
</script>
      
      
      999999999.
    </div>

    <!-- قلب سه‌بعدی بالای شعار -->
    <div class="heart-stage" aria-label="قلب سه‌بعدی نماد ارتباط جهانی">
      <div class="heart-halo"></div>
      <div class="heart-ring"></div>
      <div class="heart"></div>
    </div>

    <div class="hero-slogan">
      ONE WORLD • THOUSANDS OF CHANNELS • BORDERLESS ACCESS
    </div>

    <div class="hero-persian">
      یک جهان، هزاران شبکه، <span>دسترسی بدون مرز</span>
    </div>

    <div class="hero-status">
      <span class="status-dot"></span>
      GLOBAL MEDIA PLATFORM
    </div>
  </div>

  <!-- کره زمین -->
  <div class="hero-visual">
    <div class="globe">
      <div class="globe-light"></div>
    </div>
    <div class="globe-orbit"></div>
    <div class="globe-orbit second"></div>
  </div>

</section>

<!-- چهار قاب اصلی -->
<section id="portals">

  <div class="section-heading">
    <div class="mini">EXPLORE OUR PLATFORM</div>
    <h2>درگاه‌های اصلی شبکه جهانی MKN314</h2>
    <p>چهار مرکز اصلی دسترسی به خدمات و محتوای رسانه‌ای</p>
  </div>

  <div class="portal-grid">

    <!-- قاب 01 -->
    <article class="portal-card" id="card-world">
      <span class="card-number">01</span>
      <div class="portal-art">
        <span class="portal-symbol">📺</span>
        <span class="art-label">WORLD TV NETWORKS</span>
      </div>
      <h3>شبکه‌های تلویزیونی جهان</h3>
      <div class="portal-en">WORLD TELEVISION CHANNELS</div>
      <p>
        دسترسی به شبکه‌های تلویزیونی بین‌المللی،
        خبری، مستند و عمومی از سراسر جهان.
      </p>
      <a class="portal-button" href="#card-world">
        ورود به شبکه‌های جهان ←
      </a>
    </article>

    <!-- قاب 02 -->
    <article class="portal-card" id="card-tv">
      <span class="card-number">02</span>
      <div class="portal-art">
        <span class="portal-symbol">▶</span>
        <span class="art-label">MKN314 LIVE BROADCAST</span>
      </div>
      <h3>تلویزیون اختصاصی MKN314</h3>
      <div class="portal-en">MKN314 WORLD LIVE TV</div>
      <p>
        تلویزیون اختصاصی برای خبرها، گزارش‌های تصویری،
        مستندهای حقوق بشری و محیط زیستی.
      </p>
      <a class="portal-button"
         href="https://mkn314.github.io/mkn314-tv/#studio"
         target="_blank" rel="noopener">
        ورود به تلویزیون ←
      </a>
    </article>

    <!-- قاب 03 -->
    <article class="portal-card" id="card-website">
      <span class="card-number">03</span>
      <div class="portal-art">
        <span class="portal-symbol">🌐</span>
        <span class="art-label">OFFICIAL WEBSITE</span>
      </div>
      <h3>وب‌سایت اصلی MKN314</h3>
      <div class="portal-en">OFFICIAL MKN314 WEBSITE</div>
      <p>
        پایگاه اصلی اخبار، گزارش‌ها، مستندها،
        اطلاعیه‌ها و فعالیت‌های رسانه‌ای.
      </p>
      <a class="portal-button"
         href="https://mkn314.com/"
         target="_blank" rel="noopener">
        ورود به وب‌سایت ←
      </a>
    </article>

    <!-- قاب 04 -->
    <article class="portal-card" id="card-archive">
      <span class="card-number">04</span>
      <div class="portal-art">
        <span class="portal-symbol">🗂️</span>
        <span class="art-label">DIGITAL MEDIA ARCHIVE</span>
      </div>
      <h3>آرشیو رسانه‌ای MKN314</h3>
      <div class="portal-en">NEWS & MEDIA ARCHIVE</div>
      <p>
        دسترسی به مجموعه اخبار، اسناد، تصاویر،
        گزارش‌ها و محتوای منتشرشده
 
      </p>
      <a class="portal-button"
         href="https://mkn314.wordpress.com/archive/"
         target="_blank" rel="noopener">
        ورود به آرشیو ←
      </a>
    </article>

  </div>
</section>

<!-- شبکه‌های ارتباطی -->
<section class="network-section" id="network">

  <div class="network-heading">
    <div class="network-logo">ℳ𝒦𝒩³¹⁴</div>
    <h2>شبکه‌های ارتباطی رسمی</h2>
    <p>
      درگاه‌های رسمی رسانه برای دسترسی به اخبار،
      گزارش‌ها و فعالیت‌های شبکه MKN314.
    </p>
  </div>

  <div class="network-grid">

    <a class="network-item" href="https://mkn314.com/" target="_blank" rel="noopener">
      <span class="network-icon">🌐</span>
      <span class="network-info"><strong>وب‌سایت اصلی</strong><small>mkn314.com</small></span>
      <span class="network-arrow">↗</span>
    </a>

    <a class="network-item" href="https://mkn314.blogspot.com/" target="_blank" rel="noopener">
      <span class="network-icon">▤</span>
      <span class="network-info"><strong>آرشیو رسانه‌ای</strong><small>mkn314.blogspot.com</small></span>
      <span class="network-arrow">↗</span>
    </a>

    <a class="network-item" href="https://t.me/mkn314" target="_blank" rel="noopener">
      <span class="network-icon">✈</span>
      <span class="network-info"><strong>تلگرام</strong><small>t.me/mkn314</small></span>
      <span class="network-arrow">↗</span>
    </a>

    <a class="network-item" href="https://t.me/mkn314token" target="_blank" rel="noopener">
      <span class="network-icon">✈</span>
      <span class="network-info"><strong>تلگرام توکن</strong><small>t.me/mkn314token</small></span>
      <span class="network-arrow">↗</span>
    </a>

    <a class="network-item" href="https://twitter.com/mkn3141" target="_blank" rel="noopener">
      <span class="network-icon">𝕏</span>
      <span class="network-info"><strong>توییتر / ایکس</strong><small>twitter.com/mkn3141</small></span>
      <span class="network-arrow">↗</span>
    </a>

    <a class="network-item" href="https://facebook.com/mkn314" target="_blank" rel="noopener">
      <span class="network-icon">f</span>
      <span class="network-info"><strong>فیسبوک</strong><small>facebook.com/mkn314</small></span>
      <span class="network-arrow">↗</span>
    </a>

    <a class="network-item" href="https://instagram.com/mkn314_" target="_blank" rel="noopener">
      <span class="network-icon">◎</span>
      <span class="network-info"><strong>اینستاگرام</strong><small>instagram.com/mkn314_</small></span>
      <span class="network-arrow">↗</span>
    </a>

    <a class="network-item" href="https://youtube.com/@mkn314" target="_blank" rel="noopener">
      <span class="network-icon">▶</span>
      <span class="network-info"><strong>یوتیوب</strong><small>youtube.com/@mkn314</small></span>
      <span class="network-arrow">↗</span>
    </a>

    <a class="network-item" href="https://www.linkedin.com/in/mkn-88b965239" target="_blank" rel="noopener">
      <span class="network-icon">in</span>
      <span class="network-info"><strong>لینکدین</strong><small>linkedin.com/in/mkn-88b965239</small></span>
      <span class="network-arrow">↗</span>
    </a>

    <a class="network-item" href="https://reddit.com/u/mkn314_/" target="_blank" rel="noopener">
      <span class="network-icon">◉</span>
      <span class="network-info"><strong>ردیت</strong><small>reddit.com/u/mkn314_/</small></span>
      <span class="network-arrow">↗</span>
    </a>

    <a class="network-item" href="https://github.com/MKN314" target="_blank" rel="noopener">
      <span class="network-icon">⌘</span>
      <span class="network-info"><strong>گیت‌هاب</strong><small>github.com/MKN314</small></span>
      <span class="network-arrow">↗</span>
    </a>

    <a class="network-item" href="https://www.tumblr.com/mkn314" target="_blank" rel="noopener">
      <span class="network-icon">t</span>
      <span class="network-info"><strong>تامبلر</strong><small>tumblr.com/mkn314</small></span>
      <span class="network-arrow">↗</span>
    </a>

    <a class="network-item" href="https://linktr.ee/MKN314" target="_blank" rel="noopener">
      <span class="network-icon">↗</span>
      <span class="network-info"><strong>مرکز پیوندهای رسمی</strong><small>linktr.ee/MKN314</small></span>
      <span class="network-arrow">↗</span>
    </a>

  </div>
</section>

</main>

<!-- فوتر -->
<footer class="footer">
  <div class="footer-brand">MKN314</div>
  <div class="footer-title">MESOPOTAMIA KURDISTAN NEWS</div>
  <div class="footer-motto">
    Defending Human Rights • Reflecting Truth • Voice of the Voiceless
  </div>
  <div class="footer-founder">
    Founder & Executive Director:
    <strong> (KR)</strong>
  </div>
  <div class="copyright">
    © 2027 MKN314. All Rights Reserved.
  </div>
</footer>

</div>

<script>
/* منوی موبایل */
const menuButton=document.getElementById("menuToggle");
const navigation=document.querySelector(".nav");

menuButton.addEventListener("click",()=>{
  const isOpen=navigation.classList.toggle("mobile-open");
  navigation.style.display=isOpen?"flex":"none";
});

/* جست‌وجوی محتوای صفحه */
const searchInput=document.getElementById("searchInput");

searchInput.addEventListener("keydown",event=>{
  if(event.key!=="Enter")return;

  const term=searchInput.value.trim().toLowerCase();
  if(!term)return;

  const elements=[
    ...document.querySelectorAll(".portal-card"),
    ...document.querySelectorAll(".network-item")
  ];

  const result=elements.find(element=>
    element.innerText.toLowerCase().includes(term)
  );

  if(result){
    result.scrollIntoView({behavior:"smooth",block:"center"});
    result.style.borderColor="#ffd36a";
    setTimeout(()=>result.style.borderColor="",2200);
  }else{
    alert("نتیجه‌ای برای این عبارت پیدا نشد.");
  }
});

/* بستن منوی موبایل پس از انتخاب لینک */
document.querySelectorAll(".nav a").forEach(link=>{
  link.addEventListener("click",()=>{
    if(window.innerWidth<=1150){
      navigation.style.display="none";
      navigation.classList.remove("mobile-open");
    }
  });
});

/* تنظیم نمایش منو هنگام تغییر اندازه صفحه */
window.addEventListener("resize",()=>{
  if(window.innerWidth>1150){
    navigation.style.display="flex";
    navigation.classList.remove("mobile-open");
  }else if(!navigation.classList.contains("mobile-open")){
    navigation.style.display="none";
  }
});
</script>

</body>
</html>
