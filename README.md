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
      دسترسی به شبکه‌های تلویزیونی و انتشار اخبار و مستندات.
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
        گزارش‌ها و محتوای منتشرشده.
      </p>
      <a class="portal-button"
         href="https://mkn314.blogspot.com/"
         target="_blank" rel="noopener">
        ورود به آرشیو
        
       خبر, [11/10/1405 04:59 ق.ظ]
#بندرعباس

پیام‌های دریافتی:
سلام بندرعباسو فکر میکنم زد حونه وحشتناک و شدید لرزید با یک انفجار بسیار بلند
2:23

یه ده دقیقه پیش بندرعباس و زدن نت قطع بود نتونستم اطلاع بدم

صدای انفجار شدید بندرعباس

صدای انفجار- بندرعباس
ساعت ۲:۲۵

سلام وحید جان
بندرعباس رو زدن نمیدونم دقیق کجا بود


اینترنت حدودا دو ساعته به شدت ضعیفه بزور وصل شدیم 
چند دقه پیشم صدای انفجار

🔘پیام‌هایی که بعد از انتشار این پست دریافت کردم:

بندر صدای انفجار شدید اومد خونه لرزید

سلام،وحید جان،بندرعباس ساعت 2:23 صدای دو انفجار پشت سرهم

سلام الان ساعت۰۲:۲۴ و ی صدا مثه انفجار بود
موج نداشت
و فقط ی صدا بود تکرار نداشت

سلام ما خونمون چند متری دریاست. انفجار انقدر مهیب بود که شیشه‌های خونمون لرزید.
دوستانمم که نقاط دیگه شهر هستنم، این‌صدارو‌شنیدن.

بندرعباس صدای انفجار خونه رو لرزوند

بندرعباس ۲.۲۵ دقیقه صدای انفجار شدید اومد خیلی نزدیک بود

درود وحید  ساعت ۲:۲۴ یا ۲:۲۳
سمت پایگاه هوایی و فرودگاه و زدن صدای انفجار خیلی بلندی اومد دوتا پشت سر هم  هم صدا بود هم‌موج خیلیم زیاد بود

صدای انفجار خیلی بلند از بندرعباس
ساعت۲:۲۰ دقیقه االان

📡 @VahidOnline

خبر, [11/10/1405 05:15 ق.ظ]
// فعال‌سازی جست‌وجوی سال و ماه
async function loadArchive() {
  const params = new URLSearchParams({
    per_page: '12',
    page: '1',
    order: 'desc',
    orderby: 'date',
    _embed: '1'
  });

  if (year.value) {
    params.set('after', year.value + '-01-01T00:00:00');
    params.set(
      'before',
      year.value + '-' + (month.value || '12') +
      '-' + (month.value ? new Date(
        Number(year.value),
        Number(month.value),
        0
      ).getDate() : '31') + 'T23:59:59'
    );
  }

  if (search.value.trim()) {
    params.set('search', search.value.trim());
  }

  status.textContent = 'در حال دریافت اخبار...';

  try {
    const response = await fetch(
      API + 'posts?' + params.toString()
    );

    if (!response.ok) throw new Error('API Error');

    const posts = await response.json();

    results.innerHTML = '';

    if (!posts.length) {
      status.textContent = 'مطلبی برای این تاریخ پیدا نشد.';
      return;
    }

    posts.forEach(post => {
      results.appendChild(makeCard(post));
    });

    status.textContent = posts.length + ' مطلب پیدا شد.';

  } catch (error) {
    status.textContent =
      'خطا در دریافت آرشیو؛ اتصال وردپرس را بررسی کنید.';
  }
}

// اجرای جست‌وجو هنگام تغییر تاریخ
year.addEventListener('change', loadArchive);
month.addEventListener('change', loadArchive);

// جست‌وجوی عنوان و محتوا
search.addEventListener('input', () => {
  clearTimeout(timer);
  timer = setTimeout(loadArchive, 500);
}); ←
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
