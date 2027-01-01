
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
    کیو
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
  <!-- قاب ۰۱ ـ سربرگ اصلی سایت | برای تغییر منو، همین بخش را ویرایش کنید -->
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

    
    class="slot-note">محل افزودن کد نمایش خبرها، گزارش‌ها و مطالب تازه.</div></div>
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
      <div class="code-slot" id="network-slot"><div class="slot-title"><span class="slot-number">۰۱</span> قاب شماره ۰۱ ـ شبکه‌های تلویزیونی</div><div class="slot-note"><!-- قاب ۰۴ ـ تلویزیون جهانی MKN314 | نسخه مستقل و قابل توسعه -->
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




کیو666666666666666666666666666

  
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
