<!doctype html>
<html lang="fa" dir="rtl">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
  <meta name="theme-color" content="#041326">
  <meta name="description" content="MKN314 – Mesopotamia Kurdistan News | شبکه جهانی رسانه، خبر، گزارش و تلویزیون">
  <title>MKN314 | Mesopotamia Kurdistan News</title>
  <style>
    :root{
      --bg:#020914;--panel:#061a32;--panel2:#092746;--blue:#12a9ff;
      --blue2:#006dce;--gold:#ffc928;--white:#f4f9ff;--muted:#a9c2dc;
      --line:rgba(42,171,255,.62);--shadow:0 0 18px #008cff66, inset 0 0 18px #008cff20;
    }
    *{box-sizing:border-box} html{scroll-behavior:smooth}
    body{margin:0;color:var(--white);font-family:Tahoma,Arial,sans-serif;background:
      radial-gradient(ellipse at 50% 0%,#103d69 0%,#06172b 34%,var(--bg) 72%);min-height:100vh}
    a{color:inherit;text-decoration:none} button{font:inherit}
    .page-shell{width:min(1500px,100%);margin:auto;padding:12px clamp(10px,2vw,28px) 30px}
    /* قاب ۰۱ ـ سربرگ اصلی سایت */
    .header-frame{position:sticky;top:8px;z-index:20;display:flex;align-items:center;gap:14px;
      padding:10px 14px;border:1px solid #188ee9;border-radius:22px;background:linear-gradient(110deg,#020b18ed,#092747f2 55%,#020b18ed);
      box-shadow:0 8px 30px #0009,var(--shadow);backdrop-filter:blur(14px)}
    .brand{display:flex;align-items:center;flex:0 0 auto;min-width:155px}
    .brand img{display:block;width:150px;height:68px;object-fit:contain;object-position:center}
    .header-divider{height:42px;width:2px;background:linear-gradient(transparent,var(--gold),transparent);opacity:.9}
    .main-nav{display:flex;align-items:center;justify-content:center;gap:8px;flex:1;flex-wrap:wrap}
    .nav-link{display:flex;align-items:center;justify-content:center;gap:8px;min-height:44px;padding:9px 13px;
      border:1px solid #168ce0;border-radius:13px;background:linear-gradient(145deg,#102d4e,#020b18 75%);
      box-shadow:inset 0 0 12px #158fe733,0 3px 10px #0008;font-size:13px;white-space:nowrap;transition:.2s}
    .nav-link:hover,.nav-link:focus-visible{transform:translateY(-2px);border-color:var(--gold);box-shadow:0 0 16px #ffc92877}
    .nav-link.active{color:#10131a;background:linear-gradient(#ffe58b,#ffb900);border-color:#fff0a6;font-weight:bold}
    .nav-icon{font-size:19px;line-height:1}
    .search-box{display:flex;align-items:center;gap:7px;border:1px solid #188ee9;border-radius:14px;padding:0 10px;min-width:145px;background:#020b18}
    .search-box input{width:100%;min-width:0;background:transparent;border:0;outline:0;color:white;padding:12px 2px;font:inherit;font-size:12px}
    .lang-select{background:#061a32;color:white;border:1px solid #168ce0;border-radius:12px;padding:12px 8px}
    /* قاب ۰۲ ـ معرفی و تصویر اصلی */
    .hero{position:relative;isolation:isolate;overflow:hidden;min-height:430px;margin:22px 0 18px;padding:35px clamp(20px,5vw,70px);
      display:flex;align-items:center;border:1px solid #126fc0;border-radius:26px;
      background:radial-gradient(ellipse at 76% 45%,#0d4a7d88,transparent 42%),linear-gradient(110deg,#041225,#061d37 55%,#020914);
      box-shadow:var(--shadow)}
    .hero:before{content:"";position:absolute;z-index:-1;width:520px;height:520px;right:7%;top:-45px;border-radius:50%;
      border:2px solid #2baaff66;box-shadow:0 0 35px #078fff88,inset 0 0 35px #078fff66;
      background:radial-gradient(circle at 35% 32%,#4ed4ff55,#064b8a44 42%,#020914 72%)}
    .hero:after{content:"";position:absolute;z-index:-1;right:-10%;top:50%;width:120%;height:3px;transform:rotate(-13deg);
      background:linear-gradient(90deg,transparent,#08aaff, #ffe07a,transparent);box-shadow:0 0 18px #08aaff}
    .hero-copy{max-width:690px;position:relative;z-index:1}
    .eyebrow{font-size:clamp(12px,1.3vw,17px);letter-spacing:2px;color:#e6f4ff;font-weight:bold}
    .hero h1{font-size:clamp(46px,8vw,104px);line-height:.95;margin:16px 0 5px;font-weight:900;font-style:italic;
      letter-spacing:-3px;text-shadow:0 5px 0 #063c70,0 0 24px #21aaff99}
    .hero h1 span{color:var(--gold);text-shadow:0 3px 0 #7d4a00,0 0 22px #ffbf27aa}
    .hero h2{font-size:clamp(25px,4vw,51px);margin:0 0 20px;font-style:italic}
    .hero-slogan{display:inline-block;background:linear-gradient(90deg,#ffb900,#ffe47d,#ffb900);color:#111;padding:9px 20px;border-radius:30px;
      font-size:clamp(12px,1.5vw,17px);font-weight:900;box-shadow:0 0 18px #ffc92877}
    .hero-persian{margin:18px 0 0;color:#e9f5ff;font-size:clamp(14px,1.6vw,19px);font-weight:bold}
    .hero-orbit{position:absolute;right:10%;top:8%;width:390px;height:390px;border:2px solid #12a9ff88;border-radius:50%;transform:rotate(-24deg);box-shadow:0 0 28px #009dff77}
    .hero-orbit:before,.hero-orbit:after{content:"";position:absolute;inset:24px -45px;border:3px solid #ffc928aa;border-radius:50%;transform:rotate(35deg);box-shadow:0 0 16px #ffc92866}
    .hero-orbit:after{inset:65px -75px;border-color:#0aa8ff88;transform:rotate(-18deg)}
    /* قاب ۰۳ ـ شش درگاه اصلی */
    .portal-grid{display:grid;grid-template-columns:repeat(6,minmax(0,1fr));gap:13px;margin:18px 0 25px}
    .portal-card{min-height:245px;display:flex;flex-direction:column;align-items:center;text-align:center;padding:15px 10px 13px;
      border:1px solid #168ee8;border-radius:22px;background:linear-gradient(155deg,#0d3a65,#041326 58%,#020914);
      box-shadow:var(--shadow),0 8px 20px #0008;position:relative;overflow:hidden;transition:.25s}
    .portal-card:before{content:"";position:absolute;top:0;left:10%;width:80%;height:1px;background:#a8e5ff;box-shadow:0 0 12px #20aaff}
    .portal-card:hover{transform:translateY(-6px);border-color:var(--gold);box-shadow:0 0 24px #0b9fff99}
    .portal-art{height:112px;width:100%;display:grid;place-items:center;font-size:64px;text-shadow:0 0 20px #24aaff;filter:drop-shadow(0 4px 8px #000)}
    .portal-art.tv{font-size:58px}.portal-card h3{font-size:16px;margin:7px 0 5px}.portal-card p{font-size:13px;color:var(--gold);margin:0 0 12px;font-weight:bold}
    .gold-button{margin-top:auto;display:inline-flex;justify-content:center;align-items:center;gap:8px;width:100%;padding:10px 8px;
      border-radius:30px;color:#17130a;font-weight:bold;background:linear-gradient(#ffe88b,#ffbd16 55%,#d88900);
      border:1px solid #fff0a5;box-shadow:0 0 13px #ffc92877;cursor:pointer}
    .gold-button:hover{filter:brightness(1.12)}
    /* قاب‌های خالی ـ محل افزودن کد توسط مدیر سایت */
    .section-heading{display:flex;align-items:center;gap:14px;margin:30px 2px 14px}
    .section-heading:after{content:"";height:1px;flex:1;background:linear-gradient(90deg,transparent,#159fff)}
    .section-heading h2{font-size:19px;margin:0;color:#eaf7ff}
    .slot-grid{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:14px}
    .code-slot{min-height:155px;padding:17px;border:1px dashed #258ed0;border-radius:16px;background:linear-gradient(145deg,#08254499,#020b18cc);
      box-shadow:inset 0 0 20px #078fff12;scroll-margin-top:100px}
    .slot-title{display:flex;align-items:center;gap:9px;color:var(--gold);font-size:14px;font-weight:bold;margin-bottom:12px}
    .slot-number{display:grid;place-items:center;width:29px;height:29px;border-radius:9px;background:#0b70b5;color:white;border:1px solid #69caff}
    .slot-note{font-size:12px;color:#8eabc5;line-height:1.9}
    /* قاب ۰۴ ـ معرفی شبکه‌های رسمی */
    .official-panel{padding:20px;border:1px solid #157fc8;border-radius:20px;background:linear-gradient(120deg,#061a30,#020914);
      box-shadow:var(--shadow)}
    .official-panel p{color:var(--muted);font-size:13px;line-height:1.9;margin:5px 0 15px}
    .social-grid{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:9px}
    .social-link{padding:11px 12px;border:1px solid #155c91;border-radius:10px;background:#071c33;font-size:13px;transition:.2s;overflow-wrap:anywhere}
    .social-link:hover{border-color:var(--gold);color:var(--gold)}
    /* قاب ۰۵ ـ پاورقی */
    .footer{display:flex;align-items:center;justify-content:space-between;gap:18px;margin-top:28px;padding:18px 22px;
      border:1px solid #168ee8;border-radius:18px;background:linear-gradient(100deg,#020914,#092747,#020914);box-shadow:var(--shadow)}
    .footer-map{font-size:35px;color:var(--gold)}.footer-motto{text-align:center;font-weight:bold;font-style:italic;line-height:1.8}
    .footer-site{font-size:clamp(16px,2vw,25px);font-weight:900;color:var(--gold);white-space:nowrap}
    .mobile-menu{display:none}
    @media(max-width:1100px){.portal-grid{grid-template-columns:repeat(3,minmax(0,1fr))}.header-frame{flex-wrap:wrap}.brand{min-width:110px}.brand img{width:120px}.main-nav{order:3;flex-basis:100%}.hero-orbit{right:-4%;opacity:.65}}
    @media(max-width:650px){.page-shell{padding:7px}.header-frame{top:4px;border-radius:15px;padding:7px}.brand img{width:94px;height:48px}.header-divider{height:30px}.main-nav{gap:5px;justify-content:flex-start;overflow-x:auto;flex-wrap:nowrap;padding-bottom:3px}.nav-link{font-size:11px;min-height:37px;padding:7px 9px}.search-box{flex:1;min-width:100px}.lang-select{padding:9px 5px}.hero{min-height:350px;padding:28px 20px}.hero-orbit{width:260px;height:260px;right:-90px;top:15%;opacity:.38}.hero-copy{max-width:100%}.hero h1{letter-spacing:-1px}.portal-grid{grid-template-columns:repeat(2,minmax(0,1fr));gap:9px}.portal-card{min-height:218px;padding:12px 8px}.portal-art{height:90px;font-size:50px}.portal-card h3{font-size:14px}.portal-card p{font-size:12px}.gold-button{font-size:12px}.slot-grid{grid-template-columns:1fr}.code-slot{min-height:125px}.social-grid{grid-template-columns:repeat(2,minmax(0,1fr))}.footer{flex-wrap:wrap;justify-content:center;text-align:center}.footer-motto{order:3;flex-basis:100%}}
  </style>
</head>
<body>
<div class="page-shell">
  <!-- قاب ۰۱ ـ سربرگ اصلی سایت | <!-- 04 WORLD LIVE TV: داده‌ها از API عمومی IPTV-org دریافت می‌شوند؛ تعداد، تعداد رکوردهای دارای استریم است -->
<section class="panel" id="world-live-tv">
<h2 class="section-title">🌍 تلویزیون جهانی | WORLD LIVE TV</h2>
<div class="player">
<video id="video" controls playsinline preload="none" crossorigin="anonymous"></video>
<div class="now"><strong id="nowTitle">یک شبکه را انتخاب کنید</strong><div id="status" role="status" aria-live="polite">در انتظار دریافت فهرست شبکه‌ها…</div></div>
</div>
<div class="controls">
<button id="stopBtn" class="secondary" type="button">توقف پخش</button>
<button id="fullBtn" class="secondary" type="button">تمام‌صفحه</button>
<button id="prevBtn" class="secondary" type="button">شبکه قبلی</button>
<button id="nextBtn" class="secondary" type="button">شبکه بعدی</button>
<select id="qualitySelect" aria-label="کیفیت پخش"><option value="-1">کیفیت خودکار</option></select>
</div>
<p class="notice">شبکه‌ها از API عمومی IPTV-org دریافت می‌شوند. حضور در فهرست به معنی تضمین پخش نیست. دسترسی جغرافیایی، CORS، DRM و وضعیت سرور ممکن است مانع پخش شوند.</p>
<div class="filters">
<input id="search" type="search" placeholder="جست‌وجوی نام شبکه…" aria-label="جست‌وجوی شبکه">
<select id="language"><option value="">همه زبان‌ها</option><option value="kur">کوردی</option><option value="fas">فارسی</option><option value="ara">عربی</option><option value="eng">انگلیسی</option><option value="tur">ترکی</option><option value="fra">فرانسوی</option><option value="deu">آلمانی</option><option value="spa">اسپانیایی</option></select>
<select id="country"><option value="">همه کشورها</option></select>
<select id="category"><option value="">همه موضوع‌ها</option><option value="news">خبری</option><option value="sports">ورزشی</option><option value="movies">فیلم</option><option value="series">سریال</option><option value="documentary">مستند</option><option value="culture">فرهنگی</option><option value="education">آموزشی</option><option value="entertainment">سرگرمی</option><option value="general">عمومی</option></select>
</div>
<div class="controls">
<button type="button" class="secondary" data-lang="kur">کوردی</button><button type="button" class="secondary" data-lang="fas">فارسی</button><button type="button" class="secondary" data-lang="ara">عربی</button><button type="button" class="secondary" data-lang="eng">English</button><button type="button" class="secondary" data-lang="">همه</button>
<button type="button" id="favoritesOnly" class="secondary">علاقه‌مندی‌ها</button><button type="button" id="reloadChannels" class="secondary">به‌روزرسانی فهرست</button>
</div>
<p class="notice" id="count">در حال دریافت اطلاعات…</p><div class="grid" id="channels"></div><p class="notice" id="loadError"></p>
</section>
  -->
  <header class="header-frame" id="top">
    <a class="brand" href="#top" aria-label="صفحه اصلی MKN314"><img src="assets/mkn314-logo.png" alt="لوگوی MKN314"></a>
    <span class="header-divider" aria-hidden="true"></span>
    <nav class="main-nav" aria-label="منوی اصلی">
      <a class="nav-link active" href="#top"><span class="nav-icon">⌂</span>خانه</a>
      <a class="nav-link" href="#networks"><span class="nav-icon">▣</span>شبکه‌ها</a>
      <a class="nav-link" href="#news"><span class="nav-icon">▤</span>اخبار</a>
      <a class="nav-link" href="https://mkn314.github.io/mkn314-tv/#studio" target="_blank" rel="noopener"><span class="nav-icon">▶</span>MKN314 TV</a>
      <a class="nav-link" href="#archive"><span class="nav-icon">▤</span>آرشیو</a>
      <a class="nav-link" href="#apps"><span class="nav-icon">⇩</span>اپلیکیشن</a>
      <a class="nav-link" href="#membership"><span class="nav-icon">♟</span>عضویت</a>
    </nav>
    <label class="search-box"><span>⌕</span><input id="siteSearch" type="search" placeholder="جست‌وجو در سایت..." aria-label="جست‌وجو"></label>
    <select class="lang-select" aria-label="انتخاب زبان" id="language"><option value="fa">FA</option><option value="en">EN</option><option value="ku">KU</option></select>
  </header>

  <!-- قاب ۰۲ ـ بنر و معرفی اصلی سایت | متن و شعار را می‌توانید تغییر دهید -->
  <main>
    <section class="hero" aria-label="معرفی MKN314">
      <div class="hero-orbit" aria-hidden="true"></div>
      <div class="hero-copy">
        <div class="eyebrow">MESOPOTAMIA KURDISTAN NEWS</div>
        <h1>MKN<span>314</span></h1>
        <h2>WORLD MEDIA NETWORK</h2>
        <div class="hero-slogan">ONE WORLD&nbsp; • &nbsp;MANY CHANNELS&nbsp; • &nbsp;INFINITE ACCESS</div>
        <p class="hero-persian">یک جهان، هزاران صدا&nbsp; • &nbsp;دسترسی بدون مرز</p>
      </div>
    </section>

    <!-- قاب ۰۳ ـ درگاه‌های اصلی سایت | لینک هر کارت جداگانه قابل تغییر است -->
    <section class="portal-grid" id="networks" aria-label="درگاه‌های اصلی">
      <article class="portal-card"><div class="portal-art">📺</div><h3>تمام شبکه‌های تلویزیونی جهان</h3><p>شبکه‌ها و پخش‌های جهانی</p><a class="gold-button" href="#network-slot">مشاهده شبکه‌ها　▶</a></article>
      <article class="portal-card"><div class="portal-art tv">▶</div><h3>پخش زنده MKN314 TV</h3><p>تلویزیون اختصاصی MKN314</p><a class="gold-button" href="https://mkn314.github.io/mkn314-tv/#studio" target="_blank" rel="noopener">ورود به تلویزیون　▶</a></article>
      <article class="portal-card" id="apps"><div class="portal-art">📱</div><h3>اپلیکیشن رسمی</h3><p>MKN314</p><a class="gold-button" href="#app-slot">دانلود اپلیکیشن　▶</a></article>
      <article class="portal-card"><div class="portal-art">🌐</div><h3>وب‌سایت اصلی</h3><p>MKN314</p><a class="gold-button" href="https://mkn314.com" target="_blank" rel="noopener">ورود به سایت　▶</a></article>
      <article class="portal-card" id="archive"><div class="portal-art">🗂️</div><h3>آرشیو سایت</h3><p>آرشیو رسانه MKN</p><a class="gold-button" href="https://mkn314.blogspot.com/" target="_blank" rel="noopener">مشاهده آرشیو　▶</a></article>
      <article class="portal-card" id="membership"><div class="portal-art">👤</div><h3>عضویت و ثبت‌نام</h3><p>در پلتفرم MKN314</p><a class="gold-button" href="#membership-slot">ثبت‌نام و ورود　▶</a></article>
    </section>

    <!-- قاب ۰۴ ـ محل قرار دادن کدهای اختصاصی شما | عنوان و شناسه هر قاب را حفظ کنید -->
    <div class="section-heading" id="news"><h2>بخش‌های اختصاصی MKN314</h2></div>
    <section class="slot-grid" aria-label="قاب‌های قابل توسعه">
      <div class="code-slot" id="network-slot"><div class="slot-title"><span class="slot-number">۰۱</span> قاب شماره ۰۱ ـ شبکه‌های تلویزیونی</div><div class="slot-note">محل افزودن کد شبکه‌ها و فهرست کانال‌ها. کد اختصاصی خود را در این قسمت قرار دهید.</div></div>
      <div class="code-slot" id="tv-slot"><div class="slot-title"><span class="slot-number">۰۲</span> قاب شماره ۰۲ ـ پخش تلویزیون</div><div class="slot-note">محل افزودن کد پلیر، پخش زنده و سرویس HLS.</div></div>
      <div class="code-slot" id="app-slot"><div class="slot-title"><span class="slot-number">۰۳</span> قاب شماره ۰۳ ـ اپلیکیشن</div><div class="slot-note">محل افزودن کد دانلود اپلیکیشن و نسخه‌های موبایل.</div></div>
      <div class="code-slot" id="news-slot"><div class="slot-title"><span class="slot-number">۰۴</span> قاب شماره ۰۴ ـ اخبار و گزارش‌ها</div><div class="slot-note">محل افزودن کد نمایش خبرها، گزارش‌ها و مطالب تازه.</div></div>
      <div class="code-slot" id="archive-slot"><div class="slot-title"><span class="slot-number">۰۵</span> قاب شماره ۰۵ ـ آرشیو رسانه</div><div class="slot-note">محل افزودن کد آرشیو و دسته‌بندی محتوا.</div></div>
      <div class="code-slot" id="membership-slot"><div class="slot-title"><span class="slot-number">۰۶</span> قاب شماره ۰۶ ـ عضویت و حساب کاربری</div><div class="slot-note">محل افزودن کد سامانه ثبت‌نام و ورود کاربران. برای ثبت‌نام واقعی به سرویس سمت سرور نیاز دارید.</div></div>
      <div class="code-slot" id="studio-slot"><div class="slot-title"><span class="slot-number">۰۷</span> قاب شماره ۰۷ ـ استودیو</div><div class="slot-note">محل افزودن کد استودیو و تولید برنامه.</div></div>
      <div class="code-slot" id="live-slot"><div class="slot-title"><span class="slot-number">۰۸</span> قاب شماره ۰۸ ـ پخش زنده</div><div class="slot-note">محل افزودن کد پخش زنده و وضعیت شبکه.</div></div>
      <div class="code-slot" id="extra-slot"><div class="slot-title"><span class="slot-number">۰۹</span> قاب شماره ۰۹ ـ بخش تکمیلی</div><div class="slot-note">قاب آزاد برای افزودن امکانات آینده MKN314.</div></div>
    </section>

    <!-- قاب ۰۵ ـ کانال‌های رسمی ارتباطی MKN314 -->
    <div class="section-heading"><h2>کانال‌های رسمی ارتباطی MKN314</h2></div>
    <section class="official-panel">
      <p>برای دریافت اطلاعات معتبر، فقط از کانال‌های رسمی معرفی‌شده در این فهرست استفاده کنید. حساب‌ها یا منابعی که در این فهرست نیستند، از سوی این صفحه به‌عنوان کانال رسمی تأیید نشده‌اند. مراقب صفحات جعلی و کلاهبرداری باشید.</p>
      <div class="social-grid">
        <a class="social-link" href="https://mkn314.com" target="_blank" rel="noopener">وب‌سایت: mkn314.com</a>
        <a class="social-link" href="https://mkn314.blogspot.com/" target="_blank" rel="noopener">وب‌سایت آرشیو</a>
        <a class="social-link" href="https://t.me/mkn314" target="_blank" rel="noopener">تلگرام: MKN314</a>
        <a class="social-link" href="https://t.me/mkn314token" target="_blank" rel="noopener">تلگرام: MKN314 Token</a>
        <a class="social-link" href="https://twitter.com/mkn3141" target="_blank" rel="noopener">Twitter / X</a>
        <a class="social-link" href="https://facebook.com/mkn314" target="_blank" rel="noopener">Facebook</a>
        <a class="social-link" href="https://instagram.com/mkn314_" target="_blank" rel="noopener">Instagram</a>
        <a class="social-link" href="https://youtube.com/@mkn314" target="_blank" rel="noopener">YouTube</a>
        <a class="social-link" href="https://www.linkedin.com/in/mkn-88b965239" target="_blank" rel="noopener">LinkedIn</a>
        <a class="social-link" href="https://www.reddit.com/user/mkn314_/" target="_blank" rel="noopener">Reddit</a>
        <a class="social-link" href="https://github.com/MKN314" target="_blank" rel="noopener">GitHub</a>
        <a class="social-link" href="https://www.tumblr.com/mkn314" target="_blank" rel="noopener">Tumblr</a>
        <a class="social-link" href="https://linktr.ee/MKN314" target="_blank" rel="noopener">Linktree: MKN314</a>
      </div>
    </section>
  </main>

  <!-- قاب ۰۶ ـ پاورقی سایت -->
  <footer class="footer">
    <div class="footer-map" aria-hidden="true">🌍</div>
    <div class="footer-motto">Defending Human Rights, Reflecting Truth, Voice of the Voiceless</div>
    <a class="footer-site" href="https://mkn314.com" target="_blank" rel="noopener">MKN314.com</a>
  </footer>
</div>
<script>
  // جست‌وجوی ساده در عنوان قاب‌ها و بخش‌های قابل مشاهده
  const searchInput = document.getElementById('siteSearch');
  searchInput.addEventListener('keydown', function(event){
    if(event.key !== 'Enter') return;
    const term = this.value.trim().toLocaleLowerCase();
    if(!term) return;
    const targets = [...document.querySelectorAll('.portal-card, .code-slot, .official-panel')];
    const match = targets.find(item => item.innerText.toLocaleLowerCase().includes(term));
    if(match) match.scrollIntoView({behavior:'smooth',block:'center'});
    else alert('موردی با این عبارت در بخش‌های فعلی پیدا نشد.');
  });
  // انتخاب زبان فعلاً جایگاه توسعه نسخه‌های چندزبانه است؛ ترجمه خودکار انجام نمی‌دهد.
  document.getElementById('language').addEventListener('change', function(){
    if(this.value !== 'fa') alert('قاب زبان انتخاب شد. برای فعال‌سازی، متن ترجمه‌شده را به نسخه مربوط اضافه کنید.');
  });
</script>
</body>
</html>
