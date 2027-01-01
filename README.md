
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<meta name="theme-color" content="#020817">
<meta name="description" content="MKN314 - Mesopotamia Kurdistan News | Global Media Network">
<title>MKN314 | Global Media Network</title>

<style>
:root{
  --bg:#020817;
  --panel:#071c36;
  --blue:#079fff;
  --cyan:#00dcff;
  --gold:#ffc928;
  --white:#f4f9ff;
  --muted:#a9c2dc;
  --line:#168ee8;
}
*{box-sizing:border-box}
html{scroll-behavior:smooth}
body{
  margin:0;
  color:var(--white);
  font-family:Tahoma,Arial,sans-serif;
  background:
  radial-gradient(ellipse at 75% 12%,#104778 0%,transparent 40%),
  linear-gradient(145deg,#01040c,#06172c 55%,#020817);
  min-height:100vh;
}
a{text-decoration:none;color:inherit}
button,input,select{font-family:inherit}
.page-shell{
  width:min(1550px,100%);
  margin:auto;
  padding:12px clamp(10px,2vw,25px) 30px;
}

/* =====================================
   قاب ۰۱ ـ سربرگ و منوی اصلی
===================================== */
.header-frame{
  position:sticky;
  top:7px;
  z-index:50;
  display:flex;
  align-items:center;
  gap:13px;
  padding:10px 15px;
  border:1px solid var(--line);
  border-radius:20px;
  background:linear-gradient(110deg,#020a18f5,#092747f5,#020a18f5);
  box-shadow:0 8px 30px #0009,0 0 22px #008cff55;
  backdrop-filter:blur(18px);
}
.brand{
  display:flex;
  align-items:center;
  flex-shrink:0;
}
.brand-text{
  font-size:35px;
  font-weight:900;
  color:var(--blue);
  white-space:nowrap;
  text-shadow:0 0 18px var(--blue);
}
.brand-text span{color:var(--gold)}
.header-divider{
  width:2px;
  height:42px;
  background:var(--gold);
}
.main-nav{
  display:flex;
  justify-content:center;
  align-items:center;
  flex:1;
  flex-wrap:wrap;
  gap:7px;
}
.nav-link{
  padding:11px 13px;
  border:1px solid #147dcc;
  border-radius:12px;
  background:linear-gradient(145deg,#12385e,#020b18);
  font-size:12px;
  white-space:nowrap;
  transition:.25s;
}
.nav-link:hover,.nav-link.active{
  background:linear-gradient(#ffe77b,#e9a900);
  color:#111;
  border-color:#fff0a0;
}
.search-box{
  display:flex;
  align-items:center;
  gap:7px;
  border:1px solid var(--line);
  border-radius:13px;
  padding:0 10px;
  background:#020b18;
  min-width:125px;
}
.search-box input{
  width:100%;
  min-width:0;
  padding:12px 2px;
  background:transparent;
  color:white;
  border:0;
  outline:0;
  font-size:12px;
}
.lang-select{
  background:#061a32;
  color:white;
  border:1px solid var(--line);
  border-radius:10px;
  padding:11px 7px;
}

/* =====================================
   قاب ۰۲ ـ بنر جهانی MKN314
===================================== */
.hero{
  min-height:440px;
  margin:23px 0 25px;
  padding:45px clamp(20px,5vw,75px);
  display:flex;
  align-items:center;
  position:relative;
  isolation:isolate;
  overflow:hidden;
  border:1px solid #168de9;
  border-radius:25px;
  background:
  radial-gradient(ellipse at 78% 50%,#0862a655,transparent 43%),
  linear-gradient(110deg,#020b1c,#082748 60%,#020817);
  box-shadow:0 0 22px #008cff55;
}
.hero-copy{
  position:relative;
  z-index:3;
  max-width:720px;
}
.eyebrow{
  color:#d9f2ff;
  font-weight:bold;
  letter-spacing:3px;
  font-size:14px;
  direction:ltr;
}
.hero h1{
  font-size:clamp(65px,9vw,125px);
  font-weight:900;
  font-style:italic;
  line-height:1;
  letter-spacing:-4px;
  margin:18px 0 8px;
  color:#d9f3ff;
  text-shadow:0 5px 0 #07528d,0 0 30px #0b9cff;
  direction:ltr;
}
.hero h1 span{color:var(--gold)}
.hero h2{
  font-size:clamp(25px,4vw,48px);
  font-style:italic;
  margin:5px 0 20px;
  direction:ltr;
}
.hero-slogan{
  display:inline-block;
  padding:11px 23px;
  color:#111;
  font-size:clamp(11px,1.4vw,16px);
  font-weight:900;
  border-radius:30px;
  background:linear-gradient(90deg,#e9a500,#ffe88c,#e9a500);
  box-shadow:0 0 20px #ffc92888;
  direction:ltr;
}
.hero-persian{
  color:#fff;
  font-weight:bold;
  font-size:17px;
  margin-top:22px;
}
.globe{
  position:absolute;
  width:360px;
  height:360px;
  right:9%;
  top:50%;
  transform:translateY(-50%);
  border-radius:50%;
  background:
  radial-gradient(circle at 35% 30%,#b8f4ff,#178ddc 13%,#06447e 43%,#020817 76%);
  border:2px solid #48caff;
  box-shadow:
  inset -35px -25px 65px #000,
  inset 15px 10px 30px #75eaff66,
  0 0 35px #008cffaa;
  opacity:.95;
}
.globe:after{
  content:"";
  position:absolute;
  inset:-35px -75px;
  border:3px solid var(--gold);
  border-radius:50%;
  transform:rotate(-22deg) scaleY(.35);
  box-shadow:0 0 18px var(--gold);
}

/* =====================================
   چهار قاب اصلی
===================================== */
.section-title{
  text-align:center;
  margin:35px 10px 23px;
}
.section-title h2{
  font-size:25px;
  color:var(--gold);
  margin-bottom:10px;
}
.section-title p{
  color:var(--muted);
  font-size:13px;
  line-height:2;
}
.portal-grid{
  display:grid;
  grid-template-columns:repeat(4,minmax(0,1fr));
  gap:17px;
  margin:20px 0 40px;
}
.portal-card{
  position:relative;
  overflow:hidden;
  display:flex;
  flex-direction:column;
  min-width:0;
  min-height:345px;
  padding:13px;
  text-align:center;
  border:1px solid #168ee8;
  border-radius:23px;
  background:linear-gradient(155deg,#104373,#06172d 55%,#020817);
  box-shadow:0 0 22px #008cff55,0 8px 25px #0008;
  transition:.3s;
}
.portal-card:hover{
  transform:translateY(-8px);
  border-color:var(--gold);
  box-shadow:0 0 30px #008cff99;
}
.card-number{
  position:absolute;
  top:12px;
  right:12px;
  width:36px;
  height:36px;
  display:grid;
  place-items:center;
  border-radius:50%;
  color:#111;
  font-weight:900;
  background:linear-gradient(#ffe88b,#d99000);
  box-shadow:0 0 14px #ffc928;
  z-index:2;
  direction:ltr;
}
.portal-art{
  height:170px;
  margin-top:32px;
  display:grid;
  place-items:center;
  position:relative;
  overflow:hidden;
  border:1px solid #168ee8;
  border-radius:16px;
  background:radial-gradient(circle,#13518b,#020817 75%);
  box-shadow:inset 0 0 25px #008cff44;
}
.symbol{
  font-size:85px;
  filter:drop-shadow(0 0 18px #0caaff);
}
.art-name{
  position:absolute;
  bottom:10px;
  font-size:11px;
  color:#d5eaff;
  direction:ltr;
  letter-spacing:1px;
}
.portal-card h3{
  font-size:17px;
  line-height:1.8;
  margin:16px 5px 5px;
}
.english{
  color:var(--gold);
  font-size:12px;
  direction:ltr;
  margin:5px 0 12px;
  font-weight:bold;
}
.portal-card p{
  font-size:12px;
  color:#b9cde3;
  line-height:2;
  margin:0 4px 17px;
  flex:1;
}
.gold-button{
  display:flex;
  align-items:center;
  justify-content:center;
  width:100%;
  padding:13px 8px;
  border:1px solid #fff0a0;
  border-radius:30px;
  color:#15110a;
  font-size:13px;
  font-weight:bold;
  background:linear-gradient(#ffe88b,#ffbd16 55%,#d88900);
  box-shadow:0 0 15px #ffc92866;
  transition:.25s;
}
.gold-button:hover{
  transform:scale(1.03);
  filter:brightness(1.15);
}

/* =====================================
   کانال‌های رسمی MKN314
===================================== */
.official-panel{
  margin:35px 0;
  padding:25px;
  border:1px solid #168ee8;
  border-radius:23px;
  background:linear-gradient(145deg,#092747,#020817 75%);
  box-shadow:0 0 25px #008cff55;
}
.official-heading{
  text-align:center;
  margin-bottom:25px;
}
.official-mark{
  display:inline-block;
  font-size:23px;
  font-weight:900;
  color:#ffc928;
  text-shadow:0 0 15px #ffc928;
}
.official-heading h2{
  font-size:30px;
  color:#fff;
  margin:8px 0;
}
.official-heading h3{
  color:#23baff;
  font-size:15px;
  direction:ltr;
}
.official-heading p{
  color:#b8cde4;
  font-size:13px;
  line-height:2.2;
  max-width:750px;
  margin:15px auto;
}
.official-grid{
  display:grid;
  grid-template-columns:repeat(3,minmax(0,1fr));
  gap:12px;
}
.official-item{
  min-width:0;
  display:flex;
  align-items:center;
  gap:11px;
  padding:14px;
  border:1px solid #176da8;
  border-radius:14px;
  background:linear-gradient(130deg,#10365a,#041326);
  transition:.25s;
}
.official-item:hover{
  transform:translateY(-3px);
  border-color:#ffc928;
  box-shadow:0 0 17px #008cff77;
}
.official-icon{
  flex:0 0 39px;
  width:39px;
  height:39px;
  display:grid;
  place-items:center;
  border-radius:11px;
  background:linear-gradient(145deg,#0878bb,#041326);
  border:1px solid #30baff;
  color:#fff;
  font-size:22px;
  font-weight:900;
  direction:ltr;
}
.official-info{
  display:flex;
  flex-direction:column;
  min-width:0;
  gap:7px;
  flex:1;
}
.official-info strong{
  color:#fff;
  font-size:12px;
}
.official-info small{
  color:#ffc928;
  font-size:10px;
  direction:ltr;
  text-align:right;
  overflow-wrap:anywhere;
}
.address-arrow{
  color:#28baff;
  font-size:20px;
  direction:ltr;
}
.official-warning{
  display:flex;
  align-items:center;
  gap:12px;
  margin-top:22px;
  padding:13px;
  border:1px solid #a77c19;
  border-radius:12px;
  background:#33250866;
}
.official-warning span{
  color:#ffc928;
  font-size:25px;
}
.official-warning p{
  color:#e7d8ad;
  font-size:12px;
  line-height:2;
  margin:0;
}
.official-hashtags{
  text-align:center;
  color:#ffc928;
  margin-top:22px;
  font-size:13px;
  direction:ltr;
}

/* =====================================
   پاورقی و معرفی بنیان‌گذار
===================================== */
.footer{
  display:flex;
  align-items:center;
  justify-content:space-between;
  gap:15px;
  margin-top:28px;
  padding:20px;
  border:1px solid var(--line);
  border-radius:17px;
  background:linear-gradient(100deg,#020914,#092747,#020914);
  box-shadow:0 0 22px #008cff55;
}
.footer-map{font-size:35px}
.footer-motto{
  text-align:center;
  font-size:14px;
  font-weight:bold;
  font-style:italic;
  line-height:2;
  direction:ltr;
}
.footer-site{
  color:var(--gold);
  font-size:22px;
  font-weight:900;
  direction:ltr;
}
.credit{
  text-align:center;
  color:#7896b5;
  font-size:11px;
  line-height:2.2;
  margin-top:20px;
}
.credit strong{color:#ffc928}

/* =====================================
   واکنش‌گرایی موبایل و تبلت
===================================== */
@media(max-width:1050px){
  .header-frame{flex-wrap:wrap}
  .main-nav{order:3;flex-basis:100%}
  .portal-grid{grid-template-columns:repeat(2,minmax(0,1fr))}
  .globe{right:-5%;opacity:.45}
}
@media(max-width:650px){
  .page-shell{padding:7px}
  .header-frame{top:4px;padding:7px}
  .brand-text{font-size:25px}
  .header-divider{height:30px}
  .main-nav{
    overflow-x:auto;
    flex-wrap:nowrap;
    justify-content:flex-start;
    padding-bottom:4px;
  }
  .nav-link{font-size:11px;padding:9px}
  .search-box{flex:1}
  .hero{min-height:350px;padding:25px 17px}
  .hero h1{letter-spacing:-2px}
  .globe{
    width:230px;
    height:230px;
    right:-100px;
    opacity:.25;
  }
  .portal-grid{gap:10px}
  .portal-card{min-height:300px;padding:9px}
  .portal-art{height:125px}
  .symbol{font-size:60px}
  .portal-card h3{font-size:14px}
  .portal-card p{font-size:11px}
  .gold-button{font-size:11px}
  .official-panel{padding:14px}
  .official-grid{grid-template-columns:1fr}
  .official-item{padding:12px}
  .footer{flex-wrap:wrap;justify-content:center}
  .footer-motto{flex-basis:100%;order:3}
  .footer-site{font-size:18px}
}
@media(max-width:370px){
  .portal-grid{grid-template-columns:1fr}
}
</style>
</head>

<body>

<div class="page-shell">

<!-- سربرگ اصلی سایت -->
<header class="header-frame" id="top">

<a class="brand" href="https://mkn314.com/" aria-label="صفحه اصلی MKN314">
<div class="brand-text">MKN<span>314</span></div>
</a>

<span class="header-divider"></span>

<nav class="main-nav" aria-label="منوی اصلی">
<a class="nav-link active" href="#top">⌂ خانه</a>
<a class="nav-link" href="#world">▣ شبکه‌ها</a>
<a class="nav-link" href="https://mkn314.com/">▤ اخبار</a>
<a class="nav-link" href="https://mkn314.github.io/mkn314-tv/#studio" target="_blank" rel="noopener">▶ MKN314 TV</a>
<a class="nav-link" href="https://mkn314.blogspot.com/" target="_blank" rel="noopener">▤ آرشیو</a>
<a class="nav-link" href="#official">♟ ارتباطات</a>
</nav>

<label class="search-box">
<span>⌕</span>
<input id="siteSearch" type="search" placeholder="جست‌وجو..." aria-label="جست‌وجو">
</label>

<select class="lang-select" id="language" aria-label="انتخاب زبان">
<option value="fa">FA</option>
<option value="en">EN</option>
<option value="ku">KU</option>
</select>

</header>

<main>

<!-- بنر جهانی -->
<section class="hero">

<div class="globe" aria-hidden="true"></div>

<div class="hero-copy">
<div class="eyebrow">MESOPOTAMIA KURDISTAN NEWS</div>
<h1>MKN<span>314</span></h1>
<h2>GLOBAL MEDIA NETWORK</h2>

<div class="hero-slogan">
ONE WORLD • MANY CHANNELS • INFINITE ACCESS
</div>

<p class="hero-persian">
یک جهان، هزاران شبکه • دسترسی بدون مرز
</p>
</div>

</section>

<!-- چهار قاب اصلی سایت -->
<section id="world">

<div class="section-title">
<h2>درگاه‌های اصلی شبکه جهانی MKN314</h2>
<p>چهار مرکز اصلی دسترسی به خدمات و محتوای رسانه‌ای MKN314</p>
</div>

<div class="portal-grid">

<!-- قاب شماره ۰۱ -->
<article class="portal-card" id="card-world">

<span class="card-number">01</span>

<div class="portal-art">
<span class="symbol">📺</span>
<span class="art-name">WORLD TV NETWORKS</span>
</div>

<h3>شبکه‌های تلویزیونی جهان</h3>
<div class="english">WORLD TELEVISION CHANNELS</div>

<p>
دسترسی به شبکه‌های تلویزیونی بین‌المللی،
خبری، مستند و عمومی از سراسر جهان.
</p>

<a class="gold-button" href="#world">
مشاهده شبکه‌های جهان ◀
</a>

</article>

<!-- قاب شماره ۰۲ -->
<article class="portal-card" id="card-tv">

<span class="card-number">02</span>

<div class="portal-art">
<span class="symbol">▶</span>
<span class="art-name">MKN314 LIVE BROADCAST</span>
</div>

<h3>تلویزیون اختصاصی MKN314</h3>
<div class="english">MKN314 WORLD LIVE TV</div>

<p>
پخش زنده، اخبار تصویری، مستندهای حقوق بشری
و برنامه‌های اختصاصی شبکه MKN314.
</p>

<a class="gold-button"
href="https://mkn314.github.io/mkn314-tv/#studio"
target="_blank" rel="noopener">
ورود به تلویزیون MKN ◀
</a>

</article>

<!-- قاب شماره ۰۳ -->
<article class="portal-card" id="card-website">

<span class="card-number">03</span>

<div class="portal-art">
<span class="symbol">🌐</span>
<span class="art-name">OFFICIAL WEBSITE</span>
</div>

<h3>وب‌سایت اصلی MKN314</h3>
<div class="english">OFFICIAL MKN314 WEBSITE</div>

<p>
پایگاه اصلی اخبار، گزارش‌ها، مستندها،
اطلاعیه‌ها و فعالیت‌های رسانه‌ای MKN314.
</p>

<a class="gold-button"
href="https://mkn314.com/"
target="_blank" rel="noopener">
ورود به وب‌سایت اصلی ◀
</a>

</article>

<!-- قاب شماره ۰۴ -->
<article class="portal-card" id="card-archive">

<span class="card-number">04</span>

<div class="portal-art">
<span class="symbol">🗂️</span>
<span class="art-name">MKN314 DIGITAL ARCHIVE</span>
</div>

<h3>آرشیو رسانه‌ای MKN314</h3>
<div class="english">NEWS & MEDIA ARCHIVE</div>

<p>
دسترسی به مجموعه اخبار، اسناد، تصاویر،
گزارش‌ها و محتوای منتشرشده.
</p>

<a class="gold-button"
href="https://mkn314.blogspot.com/"
target="_blank" rel="noopener">
مشاهده آرشیو ◀
</a>

</article>

</div>
</section>

<!-- کانال‌های رسمی و آدرس‌های اینترنتی -->
<section class="official-panel" id="official">

<div class="official-heading">

<div class="official-mark">ℳ𝒦𝒩³¹⁴</div>

<h2>MKN314</h2>

<h3>Official MKN314 Network Communication Channels</h3>

<p>
برای دریافت اطلاعات معتبر، فقط از کانال‌های رسمی شبکه MKN314
استفاده کنید. حساب‌ها و منابعی که در این فهرست معرفی نشده‌اند،
از سوی این شبکه به‌عنوان منابع رسمی تأیید نشده‌اند.
</p>

</div>

<div class="official-grid">

<a class="official-item" href="https://mkn314.com/" target="_blank" rel="noopener">
<span class="official-icon">🌐</span>
<span class="official-info">
<strong>وب‌سایت اصلی</strong>
<small>mkn314.com</small>
</span>
<span class="address-arrow">↗</span>
</a>

<a class="official-item" href="https://mkn314.blogspot.com/" target="_blank" rel="noopener">
<span class="official-icon">📰</span>
<span class="official-info">
<strong>وب‌سایت آرشیو</strong>
<small>mkn314.blogspot.com</small>
</span>
<span class="address-arrow">↗</span>
</a>

<a class="official-item" href="https://t.me/mkn314token" target="_blank" rel="noopener">
<span class="official-icon">✈</span>
<span class="official-info">
<strong>تلگرام ـ MKN314 Token</strong>
<small>t.me/mkn314token</small>
</span>
<span class="address-arrow">↗</span>
</a>

<a class="official-item" href="https://t.me/mkn314" target="_blank" rel="noopener">
<span class="official-icon">✈</span>
<span class="official-info">
<strong>تلگرام ـ MKN314</strong>
<small>t.me/mkn314</small>
</span>
<span class="address-arrow">↗</span>
</a>

<a class="official-item" href="https://twitter.com/mkn3141" target="_blank" rel="noopener">
<span class="official-icon">𝕏</span>
<span class="official-info">
<strong>توییتر / X</strong>
<small>twitter.com/mkn3141</small>
</span>
<span class="address-arrow">↗</span>
</a>

<a class="official-item" href="https://facebook.com/mkn314" target="_blank" rel="noopener">
<span class="official-icon">f</span>
<span class="official-info">
<strong>فیسبوک</strong>
<small>facebook.com/mkn314</small>
</span>
<span class="address-arrow">↗</span>
</a>

<a class="official-item" href="https://instagram.com/mkn314_" target="_blank" rel="noopener">
<span class="official-icon">◎</span>
<span class="official-info">
<strong>اینستاگرام</strong>
<small>instagram.com/mkn314_</small>
</span>
<span class="address-arrow">↗</span>
</a>

<a class="official-item" href="https://youtube.com/@mkn314" target="_blank" rel="noopener">
<span class="official-icon">▶</span>
<span class="official-info">
<strong>یوتیوب</strong>
<small>youtube.com/@mkn314</small>
</span>
<span class="address-arrow">↗</span>
</a>

<a class="official-item" href="https://www.linkedin.com/in/mkn-88b965239" target="_blank" rel="noopener">
<span class="official-icon">in</span>
<span class="official-info">
<strong>لینکدین</strong>
<small>linkedin.com/in/mkn-88b965239</small>
</span>
<span class="address-arrow">↗</span>
</a>

<a class="official-item" href="https://reddit.com/u/mkn314_/" target="_blank" rel="noopener">
<span class="official-icon">◉</span>
<span class="official-info">
<strong>ردیت</strong>
<small>reddit.com/u/mkn314_</small>
</span>
<span class="address-arrow">↗</span>
</a>

<a class="official-item" href="https://github.com/MKN314" target="_blank" rel="noopener">
<span class="official-icon">⌘</span>
<span class="official-info">
<strong>گیت‌هاب</strong>
<small>github.com/MKN314</small>
</span>
<span class="address-arrow">↗</span>
</a>

<a class="official-item" href="https://www.tumblr.com/mkn314" target="_blank" rel="noopener">
<span class="official-icon">t</span>
<span class="official-info">
<strong>تامبلر</strong>
<small>tumblr.com/mkn314</small>
</span>
<span class="address-arrow">↗</span>
</a>

<a class="official-item" href="https://linktr.ee/MKN314" target="_blank" rel="noopener">
<span class="official-icon">🔗</span>
<span class="official-info">
<strong>مرکز پیوندهای رسمی</strong>
<small>linktr.ee/MKN314</small>
</span>
<span class="address-arrow">↗</span>
</a>

</div>

<div class="official-warning">
<span>⚠</span>
<p>
<strong>اطلاعیه امنیتی:</strong>
این فهرست مرجع معرفی کانال‌های رسمی MKN314 است.
به حساب‌های جعلی، صفحات مشابه و درخواست‌های مشکوک اعتماد نکنید.
</p>
</div>

<div class="official-hashtags">
#MKN314 &nbsp; #ℳ𝒦𝒩 &nbsp; #MKN
</div>

</section>

</main>

<!-- پاورقی سایت -->
<footer class="footer">

<div class="footer-map">🌍</div>

<div class="footer-motto">
Defending Human Rights, Reflecting Truth,
Voice of the Voiceless
</div>

<a class="footer-site" href="https://mkn314.com/">
MKN314.com
</a>

</footer>

<!-- مشخصات سازمان و بنیان‌گذار -->
<div class="credit">
<strong>MKN314 – Mesopotamia Kurdistan News</strong>
<br>
Founder & Executive Director: Kiyomars Rashidi (KR)
<br>
© 2027 MKN314. All Rights Reserved.
</div>

</div>

<script>

/* جست‌وجو در چهار قاب و کانال‌های رسمی */
const searchInput=document.getElementById("siteSearch");

searchInput.addEventListener("keydown",function(event){

  if(event.key!=="Enter")return;

  const term=this.value.trim().toLowerCase();

  if(!term)return;

  const targets=[
    ...document.querySelectorAll(".portal-card"),
    ...document.querySelectorAll(".official-item")
  ];

  const match=targets.find(item=>
    item.innerText.toLowerCase().includes(term)
  );

  if(match){
    match.scrollIntoView({
      behavior:"smooth",
      block:"center"
    });

    match.style.borderColor="#ffc928";

    setTimeout(()=>{
      match.style.borderColor="";
    },2500);

  }else{
    alert("موردی با این عبارت پیدا نشد.");
  }

});

/* انتخاب زبان */
document.getElementById("language").addEventListener("change",function(){

  if(this.value!=="fa"){
    alert("نسخه زبان انتخابی هنوز فعال نشده است.");
    this.value="fa";
  }

});

</script>

</body>
</html>

