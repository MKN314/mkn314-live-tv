<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
  <meta name="theme-color" content="#050b18">
  <meta name="description" content="MKN314 Global Media Platform — World Live TV, MKN314 TV, official website and digital archive.">
  <title>MKN314 | Global Media Platform</title>

  <!-- فونت فارسی؛ در صورت قطع اینترنت از فونت پیش‌فرض دستگاه استفاده می‌شود -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Vazirmatn:wght@400;500;600;700;800;900&display=swap" rel="stylesheet">

  <style>
    /* =========================================================
       MKN314 GLOBAL PORTAL — قالب مادر
       رنگ‌ها و اندازه‌های اصلی را فقط از این قسمت تغییر دهید.
       ========================================================= */
    :root{
      --bg:#050b18;
      --bg2:#08152a;
      --panel:rgba(10,28,53,.78);
      --panel2:rgba(8,20,39,.94);
      --blue:#168cff;
      --cyan:#32d7ff;
      --gold:#f5c542;
      --white:#f4f8ff;
      --muted:#a9bad0;
      --line:rgba(61,169,255,.34);
      --radius:22px;
      --shadow:0 18px 55px rgba(0,0,0,.38),0 0 28px rgba(0,132,255,.12);
      --max:1440px;
    }
    *{box-sizing:border-box}
    html{scroll-behavior:smooth}
    body{
      margin:0;
      color:var(--white);
      background:
        radial-gradient(ellipse at 50% 0%,rgba(0,116,255,.19),transparent 42%),
        radial-gradient(ellipse at 90% 45%,rgba(0,198,255,.08),transparent 35%),
        linear-gradient(180deg,#030814 0%,#07152a 48%,#030814 100%);
      font-family:"Vazirmatn",Tahoma,Arial,sans-serif;
      min-height:100vh;
    }
    a{color:inherit;text-decoration:none}
    button{font:inherit}
    .container{width:min(var(--max),calc(100% - 36px));margin-inline:auto}
    .site-header{
      position:sticky;top:0;z-index:50;
      background:rgba(3,9,21,.91);
      border-bottom:1px solid var(--line);
      backdrop-filter:blur(18px);
      box-shadow:0 8px 30px rgba(0,0,0,.25);
    }
    .header-inner{
      min-height:86px;display:flex;align-items:center;gap:22px;
      justify-content:space-between;padding-block:10px;
    }
    .brand{display:flex;align-items:center;flex:0 0 auto;min-width:150px}
    .brand img{display:block;width:154px;height:64px;object-fit:contain;object-position:center}
    .brand-fallback{display:none;font-weight:900;letter-spacing:-2px;font-size:30px;color:#24b8f4}
    .nav{display:flex;align-items:center;justify-content:center;gap:7px;flex:1;flex-wrap:wrap}
    .nav a{
      padding:10px 13px;border:1px solid transparent;border-radius:12px;
      color:#dceaff;font-size:13px;font-weight:700;transition:.2s;
    }
    .nav a:hover,.nav a.active{
      color:#fff;border-color:var(--line);
      background:linear-gradient(135deg,rgba(18,126,255,.22),rgba(30,215,255,.08));
      box-shadow:0 0 18px rgba(0,140,255,.12);
    }
    .header-tools{display:flex;gap:8px;align-items:center}
    .tool-btn,.menu-toggle{
      color:#eaf5ff;background:#0b1a31;border:1px solid var(--line);
      border-radius:12px;padding:10px 13px;cursor:pointer
    }
    .menu-toggle{display:none}
    .hero{position:relative;overflow:hidden;padding:76px 0 56px;isolation:isolate}
    .hero:before{
      content:"";position:absolute;z-index:-2;width:650px;height:650px;border-radius:50%;
      left:5%;top:-210px;background:radial-gradient(circle at 35% 35%,#48dfff 0,#1676d8 24%,#09244c 58%,transparent 70%);
      filter:blur(2px);opacity:.36;
    }
    .hero:after{
      content:"";position:absolute;z-index:-1;inset:0;
      background:linear-gradient(90deg,rgba(3,9,21,.1),rgba(3,9,21,.72) 58%,rgba(3,9,21,.2));
      pointer-events:none;
    }
    .hero-grid{display:grid;grid-template-columns:1.05fr .95fr;align-items:center;gap:34px}
    .eyebrow{color:var(--cyan);font-size:12px;font-weight:800;letter-spacing:3px}
    .hero h1{font-size:clamp(34px,5vw,68px);line-height:1.08;margin:14px 0 16px;font-weight:900;letter-spacing:-1.8px}
    .hero h1 span{color:var(--gold)}
    .hero p{max-width:620px;color:#c3d2e7;line-height:2;font-size:16px;margin:0 0 25px}
    .hero-actions{display:flex;gap:12px;flex-wrap:wrap}
    .btn{
      display:inline-flex;align-items:center;justify-content:center;gap:9px;
      min-height:46px;padding:11px 20px;border-radius:13px;font-weight:800;
      border:1px solid var(--line);background:linear-gradient(135deg,#0879ed,#0750a8);
      box-shadow:0 8px 25px rgba(0,107,255,.2);transition:.2s
    }
    .btn:hover{transform:translateY(-2px);filter:brightness(1.12)}
    .btn.secondary{background:rgba(9,24,45,.78);color:#dcecff}
    .hero-visual{min-height:330px;display:grid;place-items:center;position:relative}
    .orbit-globe{
      width:min(390px,78vw);aspect-ratio:1;border-radius:50%;position:relative;
      background:
        radial-gradient(circle at 32% 27%,rgba(255,255,255,.9),transparent 3%),
        radial-gradient(circle at 34% 30%,#3ec8ff 0,#1265ba 27%,#092c60 57%,#020a19 72%);
      box-shadow:inset -30px -28px 55px rgba(0,0,0,.65),0 0 55px rgba(0,151,255,.32);
      border:1px solid rgba(104,207,255,.5);
    }
    .orbit-globe:before,.orbit-globe:after{
      content:"";position:absolute;inset:15% -17%;border:2px solid rgba(68,197,255,.65);
      border-radius:50%;transform:rotate(-24deg);box-shadow:0 0 18px rgba(0,167,255,.55)
    }
    .orbit-globe:after{inset:5% -24%;transform:rotate(25deg);border-color:rgba(245,197,66,.65)}
    .globe-label{position:absolute;inset:0;display:grid;place-items:center;text-align:center}
    .globe-label strong{font-size:clamp(30px,5vw,56px);font-weight:900;text-shadow:0 4px 20px #000}
    .globe-label small{display:block;color:var(--gold);font-size:12px;letter-spacing:3px;margin-top:8px}
    .section-heading{display:flex;align-items:end;justify-content:space-between;gap:18px;margin:30px 0 18px}
    .section-heading h2{margin:0;font-size:clamp(21px,3vw,30px);font-weight:900}
    .section-heading p{margin:6px 0 0;color:var(--muted);font-size:13px}
    .section-kicker{font-size:11px;color:var(--cyan);font-weight:800;letter-spacing:2px}
    .module-grid{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:18px;padding-bottom:48px}
    .module-card{
      position:relative;min-height:255px;overflow:hidden;isolation:isolate;
      border:1px solid rgba(63,171,255,.5);border-radius:var(--radius);
      background:linear-gradient(145deg,rgba(15,48,84,.9),rgba(5,15,31,.96) 68%);
      box-shadow:var(--shadow);padding:24px;display:flex;flex-direction:column;
      transition:transform .25s,border-color .25s,box-shadow .25s;
    }
    .module-card:before{
      content:"";position:absolute;z-index:-1;width:220px;height:220px;left:-75px;top:-90px;
      border-radius:50%;background:radial-gradient(circle,rgba(0,157,255,.26),transparent 68%);
    }
    .module-card:after{
      content:"";position:absolute;z-index:-1;inset:auto 12% 0;height:1px;
      background:linear-gradient(90deg,transparent,var(--cyan),transparent);opacity:.8
    }
    .module-card:hover{transform:translateY(-5px);border-color:var(--cyan);box-shadow:0 22px 60px rgba(0,0,0,.45),0 0 28px rgba(0,156,255,.2)}
    .module-top{display:flex;align-items:center;justify-content:space-between;gap:12px}
    .module-icon{
      width:58px;height:58px;border-radius:17px;display:grid;place-items:center;
      font-size:27px;color:#fff;border:1px solid rgba(90,200,255,.55);
      background:linear-gradient(145deg,rgba(20,140,255,.32),rgba(5,20,43,.9));
      box-shadow:inset 0 0 18px rgba(0,150,255,.18),0 0 22px rgba(0,130,255,.12)
    }
    .module-number{color:rgba(164,211,255,.55);font-size:12px;letter-spacing:2px;font-weight:800}
    .module-card h3{font-size:21px;margin:21px 0 7px;font-weight:900}
    .module-card .en{direction:ltr;text-align:right;color:var(--gold);font-size:11px;font-weight:800;letter-spacing:1.7px}
    .module-card p{color:#b7c9df;font-size:13px;line-height:1.9;margin:9px 0 18px;min-height:48px}
    .module-link{
      margin-top:auto;display:flex;align-items:center;justify-content:space-between;
      border-top:1px solid rgba(84,170,235,.22);padding-top:13px;color:#eaf6ff;font-size:13px;font-weight:800
    }
    .module-link b{color:var(--cyan);font-size:20px}
    .wide-card{grid-column:span 2;min-height:220px}
    .wide-card .wide-content{display:grid;grid-template-columns:1fr auto;gap:18px;align-items:center}
    .wide-card .module-icon{width:78px;height:78px;font-size:34px}
    .status-note{
      border:1px dashed rgba(83,174,240,.38);border-radius:14px;padding:14px 16px;
      color:#9fb5ce;background:rgba(3,12,25,.35);font-size:12px;line-height:1.9;margin:0 0 34px
    }
    .footer{border-top:1px solid var(--line);background:rgba(2,7,17,.8);padding:24px 0 30px}
    .footer-inner{display:flex;justify-content:space-between;align-items:center;gap:18px;flex-wrap:wrap}
    .footer-brand{font-weight:900;color:var(--gold);letter-spacing:1px}
    .footer-motto{color:#c5d5e8;font-size:13px}
    .footer-links{display:flex;gap:15px;flex-wrap:wrap;color:#9eb4ce;font-size:12px}
    .copyright{margin-top:18px;padding-top:14px;border-top:1px solid rgba(70,145,205,.15);color:#7188a5;font-size:11px;text-align:center}
    .placeholder-label{display:inline-flex;border:1px solid rgba(245,197,66,.38);color:#f2d47a;border-radius:30px;padding:5px 10px;font-size:10px;font-weight:700}
    @media(max-width:1050px){
      .header-inner{gap:12px}.nav a{padding:9px;font-size:12px}.brand img{width:125px}
      .hero-grid{grid-template-columns:1fr  .8fr}.module-grid{grid-template-columns:repeat(2,minmax(0,1fr))}
    }
    @media(max-width:760px){
      .container{width:min(100% - 24px,var(--max))}
      .header-inner{min-height:70px}.brand img{width:112px;height:52px}
      .menu-toggle{display:block}.header-tools .tool-btn{display:none}
      .nav{
        display:none;position:absolute;top:100%;right:12px;left:12px;
        padding:12px;background:rgba(3,10,23,.98);border:1px solid var(--line);
        border-radius:16px;box-shadow:var(--shadow);align-items:stretch
      }
      .nav.open{display:flex;flex-direction:column}
      .nav a{font-size:14px}
      .hero{padding:48px 0 32px}.hero-grid{grid-template-columns:1fr;text-align:center;gap:20px}
      .hero p{margin-inline:auto}.hero-actions{justify-content:center}.hero-visual{min-height:245px}
      .orbit-globe{width:230px}
      .module-grid{grid-template-columns:1fr;gap:13px}
      .module-card{min-height:225px;padding:20px}
      .wide-card{grid-column:auto}.wide-card .wide-content{grid-template-columns:1fr}
      .wide-card .module-icon{display:none}
      .section-heading{align-items:start;flex-direction:column}
      .footer-inner{flex-direction:column;text-align:center}
    }
    @media(prefers-reduced-motion:reduce){
      *,*:before,*:after{scroll-behavior:auto!important;transition:none!important;animation:none!important}
    }
  </style>
</head>

<body>
  <!-- =======================================================
       بخش ۱: سربرگ و لوگوی اصلی
       برای تعویض لوگو، فایل assets/mkn314-logo.png را جایگزین کنید.
       ======================================================= -->
  <header class="site-header" id="بخش-سربرگ">
    <div class="container header-inner">
      <a class="brand" href="#خانه" aria-label="صفحه اصلی MKN314">
        <img src="assets/mkn314-logo.png" alt="لوگوی رسمی MKN314"
             onerror="this.style.display='none';this.nextElementSibling.style.display='block'">
        <span class="brand-fallback">MKN314</span>
      </a>

      <button class="menu-toggle" id="menuToggle" aria-label="باز کردن منو" aria-expanded="false">☰</button>

      <nav class="nav" id="mainNav" aria-label="منوی اصلی">
        <a class="active" href="#خانه">خانه</a>
        <a href="#تلویزیون-جهانی">تلویزیون جهانی</a>
        <a href="#تلویزیون-mkn314">MKN314 TV</a>
        <a href="#وبسایت-اصلی">وب‌سایت اصلی</a>
        <a href="#آرشیو-mkn314">آرشیو</a>
        <a href="#اپلیکیشن-mkn314">اپلیکیشن</a>
        <a href="#عضویت">عضویت</a>
      </nav>

      <div class="header-tools">
        <a class="tool-btn" href="#جستجو" title="جست‌وجو">⌕ جست‌وجو</a>
        <button class="tool-btn" type="button" aria-label="زبان">FA ▾</button>
      </div>
    </div>
  </header>

  <main>
    <!-- =======================================================
         بخش ۲: صفحه آغازین / معرفی جهانی
         ======================================================= -->
    <section class="hero" id="خانه">
      <div class="container hero-grid">
        <div class="hero-copy">
          <div class="eyebrow">MESOPOTAMIA KURDISTAN NEWS</div>
          <h1>MKN314<br><span>GLOBAL MEDIA</span></h1>
          <p>
            درگاه رسانه‌ای مستقل برای تلویزیون جهانی، اخبار، گزارش‌های مستند
            و آرشیو دیجیتال؛ یک پلتفرم، چندین مسیر دسترسی به اطلاعات.
          </p>
          <div class="hero-actions">
            <a class="btn" href="#تلویزیون-جهانی">ورود به تلویزیون جهانی <span>←</span></a>
            <a class="btn secondary" href="#وبسایت-اصلی">وب‌سایت رسمی MKN314</a>
          </div>
        </div>
        <div class="hero-visual" aria-label="نمایش گرافیکی کره زمین">
          <div class="orbit-globe">
            <div class="globe-label">
              <div><strong>MKN314</strong><small>THE WORLD. CONNECTED.</small></div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- =======================================================
         بخش ۳: قاب‌های اصلی خدمات
         هر قاب مستقل است. کد هر ماژول بعداً در محل مشخص‌شده افزوده شود.
         ======================================================= -->
    <section class="container" id="خدمات">
      <div class="section-heading">
        <div>
          <div class="section-kicker">MKN314 PLATFORM MODULES</div>
          <h2>درگاه‌های اصلی پلتفرم</h2>
          <p>هر بخش یک قاب مستقل دارد و جداگانه توسعه داده می‌شود.</p>
        </div>
        <span class="placeholder-label">قالب مادر — نسخه پایه</span>
      </div>

      <div class="module-grid">

        <!-- قاب ۱: تلویزیون جهانی | کد پخش شبکه‌ها بعداً اینجا متصل می‌شود -->
        <article class="module-card" id="تلویزیون-جهانی" data-module="world-live-tv">
          <div class="module-top">
            <div class="module-icon">▣</div><span class="module-number">MODULE 01</span>
          </div>
          <h3>تلویزیون جهانی</h3>
          <div class="en">WORLD LIVE TV</div>
          <p>دسترسی به شبکه‌های تلویزیونی جهان همراه با جست‌وجو، فیلتر کشور، زبان و دسته‌بندی.</p>
          <a class="module-link" href="live-tv.html"><span>ورود به بخش تلویزیون</span><b>←</b></a>
        </article>

        <!-- قاب ۲: تلویزیون اختصاصی MKN314 | نشانی پخش رسمی بعداً تنظیم می‌شود -->
        <article class="module-card" id="تلویزیون-mkn314" data-module="mkn314-tv">
          <div class="module-top">
            <div class="module-icon">▶</div><span class="module-number">MODULE 02</span>
          </div>
          <h3>تلویزیون اختصاصی MKN314</h3>
          <div class="en">MKN314 TV</div>
          <p>درگاه مستقل برنامه‌های زنده، گزارش‌های تصویری، مستندها و تولیدات رسانه‌ای MKN314.</p>
          <a class="module-link" href="live-tv.html#mkn314-tv"><span>ورود به MKN314 TV</span><b>←</b></a>
        </article>

        <!-- قاب ۳: اپلیکیشن | لینک دانلود پس از انتشار نسخه رسمی اضافه شود -->
        <article class="module-card" id="اپلیکیشن-mkn314" data-module="official-app">
          <div class="module-top">
            <div class="module-icon">▣</div><span class="module-number">MODULE 03</span>
          </div>
          <h3>اپلیکیشن رسمی</h3>
          <div class="en">OFFICIAL APPLICATION</div>
          <p>دسترسی یکپارچه به اخبار، تلویزیون، آرشیو و اعلان‌های رسانه در نسخه موبایل.</p>
          <a class="module-link" href="#اپلیکیشن-mkn314"><span>معرفی اپلیکیشن</span><b>←</b></a>
        </article>

        <!-- قاب ۴: وب‌سایت اصلی | آدرس رسمی -->
        <article class="module-card" id="وبسایت-اصلی" data-module="main-website">
          <div class="module-top">
            <div class="module-icon">◎</div><span class="module-number">MODULE 04</span>
          </div>
          <h3>وب‌سایت اصلی MKN314</h3>
          <div class="en">OFFICIAL WEBSITE</div>
          <p>درگاه اصلی انتشار اخبار، گزارش‌های حقوق بشری، مستندات و مطالب تحلیلی.</p>
          <a class="module-link" href="https://mkn314.com" target="_blank" rel="noopener noreferrer"><span>ورود به وب‌سایت اصلی</span><b>←</b></a>
        </article>

        <!-- قاب ۵: آرشیو | فعلاً به وب‌سایت رسمی متصل است؛ مسیر دقیق آرشیو بعداً تعیین شود -->
        <article class="module-card" id="آرشیو-mkn314" data-module="digital-archive">
          <div class="module-top">
            <div class="module-icon">▤</div><span class="module-number">MODULE 05</span>
          </div>
          <h3>آرشیو دیجیتال MKN314</h3>
          <div class="en">MKN314 DIGITAL ARCHIVE</div>
          <p>دسترسی سازمان‌یافته به اخبار، گزارش‌ها، تصاویر و ویدئوهای منتشرشده در آرشیو رسانه.</p>
          <a class="module-link" href="https://mkn314.com" target="_blank" rel="noopener noreferrer"><span>ورود به آرشیو سایت</span><b>←</b></a>
        </article>

        <!-- قاب ۶: عضویت | سامانه حساب کاربری باید در مرحله بعد پیاده‌سازی شود -->
        <article class="module-card" id="عضویت" data-module="membership">
          <div class="module-top">
            <div class="module-icon">＋</div><span class="module-number">MODULE 06</span>
          </div>
          <h3>عضویت و ثبت‌نام</h3>
          <div class="en">MEMBERSHIP</div>
          <p>درگاه عضویت کاربران، ساخت حساب، مدیریت نمایه و دریافت اطلاعیه‌های رسمی.</p>
          <a class="module-link" href="#عضویت"><span>سامانه عضویت — در دست توسعه</span><b>←</b></a>
        </article>

        <!-- قاب ۷: اخبار | اتصال به خوراک خبری در مرحله بعد -->
        <article class="module-card wide-card" id="اخبار-mkn314" data-module="news">
          <div class="wide-content">
            <div>
              <div class="module-top">
                <div class="module-icon">▧</div><span class="module-number">MODULE 07</span>
              </div>
              <h3>مرکز اخبار و گزارش‌های MKN314</h3>
              <div class="en">NEWS & DOCUMENTARY REPORTS</div>
              <p>درگاه خبرهای روز، گزارش‌های مستند، اطلاعیه‌ها و محتوای تحلیلی منتشرشده در وب‌سایت رسمی.</p>
              <a class="module-link" href="https://mkn314.com" target="_blank" rel="noopener noreferrer"><span>مشاهده اخبار در سایت اصلی</span><b>←</b></a>
            </div>
            <div class="module-icon" aria-hidden="true">M</div>
          </div>
        </article>

      </div>

      <div class="status-note">
        <strong>یادداشت توسعه:</strong>
        این فایل فقط قالب مادر و قاب‌های رابط کاربری است. پخش تلویزیونی، حساب کاربری،
        دریافت خودکار اخبار و دانلود اپلیکیشن باید در مراحل بعد با سرویس‌ها و نشانی‌های واقعی
        متصل شوند. هیچ شبکه یا قاب نمایشی در این نسخه به‌عنوان سرویس فعال تأیید نشده است.
      </div>
    </section>
  </main>

  <!-- =======================================================
       بخش ۴: پابرگ رسمی
       ======================================================= -->
  <footer class="footer" id="پابرگ">
    <div class="container">
      <div class="footer-inner">
        <div class="footer-brand">KR | MKN314</div>
        <div class="footer-motto">Defending Human Rights, Reflecting Truth, Voice of the Voiceless.</div>
        <div class="footer-links">
          <a href="https://mkn314.com" target="_blank" rel="noopener noreferrer">وب‌سایت اصلی</a>
          <a href="live-tv.html">تلویزیون جهانی</a>
          <a href="#خانه">بازگشت به بالا ↑</a>
        </div>
      </div>
      <div class="copyright">© MKN314 — Mesopotamia Kurdistan News. All rights reserved.</div>
    </div>
  </footer>

  <script>
    /* منوی موبایل — مستقل از ماژول‌های دیگر */
    (function(){
      const toggle = document.getElementById("menuToggle");
      const nav = document.getElementById("mainNav");
      if(!toggle || !nav) return;
      toggle.addEventListener("click", function(){
        const opened = nav.classList.toggle("open");
        toggle.setAttribute("aria-expanded", String(opened));
      });
      nav.querySelectorAll("a").forEach(function(link){
        link.addEventListener("click", function(){
          nav.classList.remove("open");
          toggle.setAttribute("aria-expanded","false");
        });
      });
    })();
  </script>
</body>
</html>
