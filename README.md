<!doctype html>
<html lang="fa" dir="rtl">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<meta name="theme-color" content="#050b18">
<meta name="description" content="MKN314 WORLD LIVE TV — Global television directory">
<title>MKN314 | WORLD LIVE TV</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Vazirmatn:wght@400;500;600;700;800;900&display=swap" rel="stylesheet">
<script defer src="https://cdn.jsdelivr.net/npm/hls.js@1.5.18/dist/hls.min.js"></script>
<style>
:root{color-scheme:dark;--bg:#050b18;--panel:#0b1729;--panel2:#10233b;--line:#203b5b;--blue:#159de0;--cyan:#48d9f5;--gold:#f4c85a;--text:#f4f8ff;--muted:#9eb1c9;--green:#37d6a0;--red:#ff7184;--r:18px;--shadow:0 18px 55px #0008}
*{box-sizing:border-box}html{scroll-behavior:smooth}body{margin:0;background:radial-gradient(ellipse at 15% 0%,#0b4b8338,transparent 35%),radial-gradient(ellipse at 90% 40%,#087ca51c,transparent 32%),var(--bg);color:var(--text);font-family:Vazirmatn,Tahoma,sans-serif;min-height:100vh}button,input,select{font:inherit}button{cursor:pointer}a{color:inherit;text-decoration:none}.wrap{width:min(1580px,calc(100% - 28px));margin:auto}
.topbar{position:sticky;top:0;z-index:20;background:#050c17ed;backdrop-filter:blur(16px);border-bottom:1px solid var(--line)}.topinner{min-height:76px;display:flex;align-items:center;justify-content:space-between;gap:16px}.brand{display:flex;align-items:center;gap:12px}.brand img{width:92px;height:52px;object-fit:contain}.brand strong{font-size:20px;letter-spacing:1px}.brand small{display:block;color:var(--muted);font-size:10px;letter-spacing:2px}.actions{display:flex;gap:8px;flex-wrap:wrap}.btn,.select,.search{border:1px solid var(--line);background:#0b1b30;color:var(--text);border-radius:12px;padding:10px 13px}.btn:hover{border-color:var(--cyan);background:#102b48}.btn.primary{background:linear-gradient(135deg,#087de8,#0752a4);border-color:#238ee9}.btn:disabled{opacity:.5;cursor:wait}
.hero{padding:24px 0 18px}.heroBox{position:relative;overflow:hidden;border:1px solid #1d5b89;border-radius:24px;padding:24px;background:linear-gradient(115deg,#09264aee,#071324f2 65%);box-shadow:var(--shadow);display:flex;justify-content:space-between;align-items:center;gap:20px}.eyebrow{color:var(--cyan);font-size:11px;font-weight:900;letter-spacing:2px}.hero h1{font-size:clamp(25px,4vw,42px);line-height:1.2;margin:8px 0}.hero p{margin:0;color:#b7c9df;line-height:1.9;font-size:13px;max-width:780px}.heroMark{font-size:clamp(48px,9vw,100px);font-weight:900;color:#168cff35;letter-spacing:-7px}.stats{display:flex;gap:8px;flex-wrap:wrap;margin-top:15px}.stat{background:#071324a8;border:1px solid #27517a;border-radius:12px;padding:7px 12px;color:#cfe7ff;font-size:11px}.stat b{color:var(--gold);margin-left:5px}
.playerShell{margin:0 0 18px;border:1px solid #24517a;border-radius:22px;overflow:hidden;background:linear-gradient(145deg,#0c1d32,#050a12);box-shadow:var(--shadow)}.playerTop{display:flex;justify-content:space-between;align-items:center;gap:10px;padding:13px 16px;border-bottom:1px solid var(--line)}.playerTop h2{font-size:15px;margin:0}.status{font-size:11px;color:var(--muted);border:1px solid var(--line);border-radius:30px;padding:5px 10px}.status.live{color:var(--green);border-color:#237b62}.screen{position:relative;background:#000;aspect-ratio:16/9;max-height:72vh;display:grid;place-items:center}video{width:100%;height:100%;display:block;background:#000;object-fit:contain}.screenEmpty{position:absolute;inset:0;display:grid;place-content:center;text-align:center;padding:20px;color:#9db2cb;pointer-events:none;background:radial-gradient(ellipse at center,#07182b88,transparent 65%)}.screenEmpty strong{font-size:clamp(17px,3vw,25px);color:#eaf5ff}.screenEmpty span{font-size:12px;margin-top:8px}.playerInfo{display:flex;align-items:center;gap:12px;padding:12px 16px}.nowLogo{width:48px;height:48px;object-fit:contain;background:#142b45;border-radius:12px;padding:5px}.nowTitle{font-size:14px;font-weight:800}.nowMeta{font-size:11px;color:var(--muted);margin-top:3px}.playerControls{display:flex;gap:8px;flex-wrap:wrap;padding:0 16px 14px}.playerControls .btn{font-size:12px}.message{padding:0 16px 13px;color:var(--muted);font-size:11px;line-height:1.8;min-height:28px}
.toolbar{display:grid;grid-template-columns:minmax(220px,1.5fr) repeat(4,minmax(140px,1fr));gap:9px;padding:13px;background:#091526;border:1px solid var(--line);border-radius:17px;margin-bottom:14px}.field{display:grid;gap:5px;min-width:0}.field label{font-size:10px;color:#b7c8dc}.search,.select{width:100%;min-width:0;outline:none}.search:focus,.select:focus{border-color:var(--cyan);box-shadow:0 0 0 3px #24bfff20}.quick{display:flex;gap:7px;flex-wrap:wrap;margin:0 0 15px}.chip{border:1px solid #2a4a69;background:#0a1a2d;color:#cfe2f7;border-radius:30px;padding:7px 11px;font-size:11px}.chip:hover,.chip.active{border-color:var(--cyan);color:#fff;background:#0d3556}
.directory{border:1px solid var(--line);border-radius:19px;background:linear-gradient(145deg,#0d1d32,#081321);overflow:hidden;margin-bottom:25px}.dirHead{display:flex;justify-content:space-between;align-items:center;gap:12px;padding:14px 16px;border-bottom:1px solid var(--line)}.dirHead h2{font-size:15px;margin:0}.dirMeta{color:var(--gold);font-size:11px}.channelGrid{display:grid;grid-template-columns:repeat(auto-fill,minmax(145px,1fr));gap:11px;padding:13px}.channel{min-width:0;position:relative;text-align:center;border:1px solid #263e59;background:linear-gradient(180deg,#fff 0 62%,#e9edf2 62% 100%);color:#17202c;border-radius:12px;overflow:hidden;transition:.18s;display:flex;flex-direction:column;min-height:176px}.channel:hover,.channel.selected{transform:translateY(-2px);border-color:#25b9ee;box-shadow:0 0 0 2px #25b9ee35,0 10px 22px #0005}.logoBox{height:112px;display:grid;place-items:center;padding:12px;background:#fff}.channelLogo{max-width:100%;max-height:88px;object-fit:contain}.logoFallback{font-size:22px;font-weight:900;color:#244b70;overflow-wrap:anywhere}.channelText{padding:7px 8px 9px;display:grid;gap:3px;flex:1}.channelName{font-size:12px;font-weight:800;line-height:1.5;display:-webkit-box;-webkit-line-clamp:2;-webkit-box-orient:vertical;overflow:hidden}.channelSub{font-size:10px;color:#536273;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}.cardActions{display:flex;gap:5px;justify-content:center;padding:0 7px 8px}.mini{border:1px solid #c4ced8;background:#f6f8fa;color:#23364a;border-radius:7px;padding:4px 8px;font-size:10px}.mini.play{background:#087ec7;color:white;border-color:#087ec7}.mini.star{font-size:14px;padding:1px 8px;color:#9b6a00}.mini.star.on{color:#d18a00}.loadMore{display:block;margin:8px auto 15px}.empty{padding:32px;text-align:center;color:var(--muted);line-height:2}.notice{border:1px dashed #345575;border-radius:13px;padding:12px;color:#a9bdd3;font-size:11px;line-height:1.9;margin:14px 0 24px}.footer{border-top:1px solid var(--line);padding:20px 0 28px;color:#8da3bd;font-size:11px;text-align:center}
@media(max-width:900px){.toolbar{grid-template-columns:repeat(2,minmax(0,1fr))}.field:first-child{grid-column:1/-1}.channelGrid{grid-template-columns:repeat(auto-fill,minmax(130px,1fr))}}
@media(max-width:560px){.wrap{width:calc(100% - 16px)}.topinner{min-height:62px}.brand img{width:64px;height:40px}.brand strong{font-size:16px}.brand small{font-size:8px}.actions .btn{font-size:10px;padding:8px}.hero{padding-top:13px}.heroBox{padding:16px}.heroMark{display:none}.toolbar{gap:7px;padding:9px}.channelGrid{grid-template-columns:repeat(2,minmax(0,1fr));gap:8px;padding:9px}.channel{min-height:160px}.logoBox{height:100px}.channelLogo{max-height:78px}.playerTop h2{font-size:13px}.screen{aspect-ratio:16/9}.playerControls{padding-inline:10px}.playerInfo{padding-inline:10px}.message{padding-inline:10px}}
</style>
</head>
<body>
<header class="topbar"><div class="wrap topinner">
<a class="brand" href="#top" aria-label="MKN314 WORLD LIVE TV"><img src="assets/mkn314-logo.png" alt="MKN314" onerror="this.style.display='none'"><span><strong>MKN314</strong><small>WORLD LIVE TELEVISION</small></span></a>
<div class="actions"><a class="btn" href="https://mkn314.com" target="_blank" rel="noopener">وب‌سایت MKN314</a><button class="btn primary" id="reload" type="button">به‌روزرسانی فهرست</button></div>
</div></header>
<main id="top" class="wrap">
<section class="hero"><div class="heroBox"><div><div class="eyebrow">MKN314 GLOBAL MEDIA PLATFORM</div><h1>WORLD LIVE TV | تلویزیون زنده جهان</h1><p>دسترسی به فهرست جهانی شبکه‌های تلویزیونی بر اساس کشور، زبان، منطقه و موضوع. اطلاعات شبکه‌ها و لینک‌های پخش از داده‌های عمومی IPTV-org دریافت می‌شوند.</p><div class="stats"><span class="stat"><b id="total">—</b>شبکه در پایگاه</span><span class="stat"><b id="playable">—</b>دارای لینک پخش ثبت‌شده</span><span class="stat"><b id="source">در انتظار</b>وضعیت دریافت</span></div></div><div class="heroMark">MKN</div></div></section>

<section class="playerShell" aria-label="پخش‌کننده تلویزیون">
<div class="playerTop"><h2>قاب اختصاصی پخش زنده شبکه‌های جهان</h2><span class="status" id="status">آماده پخش</span></div>
<div class="screen"><video id="video" controls playsinline preload="none"></video><div class="screenEmpty" id="emptyScreen"><strong>WORLD LIVE TV</strong><span>برای تماشای شبکه، یکی از کارت‌های فهرست را انتخاب کنید.</span></div></div>
<div class="playerInfo"><img class="nowLogo" id="nowLogo" alt="" hidden><div><div class="nowTitle" id="nowTitle">MKN314 WORLD LIVE TV</div><div class="nowMeta" id="nowMeta">هیچ شبکه‌ای انتخاب نشده است</div></div></div>
<div class="playerControls"><button class="btn" id="retry" type="button">تلاش دوباره</button><button class="btn" id="stop" type="button">توقف پخش</button><button class="btn" id="openStream" type="button" disabled>بازکردن لینک اصلی</button><label class="btn" for="subtitle">افزودن زیرنویس VTT</label><input id="subtitle" type="file" accept=".vtt,text/vtt" hidden></div>
<div class="message" id="message" aria-live="polite">وضعیت واقعی هر جریان فقط هنگام تلاش برای پخش مشخص می‌شود. وجود لینک در فهرست، تضمین‌کننده پخش در همه کشورها یا دستگاه‌ها نیست.</div>
</section>

<section class="toolbar" aria-label="جست‌وجو و فیلتر">
<div class="field"><label for="query">جست‌وجوی نام شبکه</label><input class="search" id="query" type="search" placeholder="نام شبکه، شناسه یا عبارت…"></div>
<div class="field"><label for="country">کشور</label><select class="select" id="country"><option value="">همه کشورها</option></select></div>
<div class="field"><label for="language">زبان پخش</label><select class="select" id="language"><option value="">همه زبان‌ها</option></select></div>
<div class="field"><label for="category">موضوع شبکه</label><select class="select" id="category"><option value="">همه دسته‌بندی‌ها</option></select></div>
<div class="field"><label for="region">منطقه جغرافیایی</label><select class="select" id="region"><option value="">همه مناطق</option></select></div>
</section>
<div class="quick">
<button class="chip" data-lang="kur">کوردی</button><button class="chip" data-lang="ckb">کوردی سورانی</button><button class="chip" data-lang="kmr">کوردی کرمانجی</button><button class="chip" data-lang="fas">فارسی</button><button class="chip" data-lang="eng">انگلیسی</button><button class="chip" data-lang="ara">عربی</button><button class="chip" data-cat="news">اخبار</button><button class="chip" data-cat="sports">ورزش</button><button class="chip" data-cat="documentary">مستند</button><button class="chip" data-favs="1">علاقه‌مندی‌ها ☆</button><button class="chip" id="clear">پاک‌کردن فیلترها</button>
</div>

<section class="directory"><div class="dirHead"><h2>فهرست جهانی شبکه‌های تلویزیونی</h2><span class="dirMeta" id="count">در حال دریافت اطلاعات…</span></div><div class="channelGrid" id="grid"><div class="empty">در حال دریافت بانک اطلاعاتی و لینک‌های پخش از IPTV-org…</div></div><button class="btn loadMore" id="more" hidden>نمایش شبکه‌های بیشتر</button></section>

<div class="notice"><b>شفافیت پخش:</b> «دارای لینک» فقط به معنی ثبت یک نشانی پخش در منبع است، نه تأیید زنده‌بودن آن. وضعیت موفق یا ناموفق فقط پس از تلاش مرورگر برای پخش گزارش می‌شود. برخی جریان‌ها ممکن است به‌دلیل محدودیت جغرافیایی، CORS، گواهی HTTPS یا هدرهای اختصاصی پخش نشوند. مرورگر اجازه تنظیم آزادانه Referer و User-Agent را نمی‌دهد؛ در این موارد ممکن است پخش از طریق VLC یا برنامه رسمی شبکه لازم باشد.</div>
</main>
<footer class="footer"><div class="wrap">MKN314 — Mesopotamia Kurdistan News | WORLD LIVE TV</div></footer>

<script>
/* نشانی‌های رسمی داده | OFFICIAL DATA ENDPOINTS */
const API={
 channels:"https://iptv-org.github.io/api/channels.json",
 streams:"https://iptv-org.github.io/api/streams.json",
 feeds:"https://iptv-org.github.io/api/feeds.json",
 logos:"https://iptv-org.github.io/api/logos.json",
 countries:"https://iptv-org.github.io/api/countries.json",
 languages:"https://iptv-org.github.io/api/languages.json",
 categories:"https://iptv-org.github.io/api/categories.json",
 regions:"https://iptv-org.github.io/api/regions.json"
};
/* نام فارسی زبان‌ها و دسته‌بندی‌های پرکاربرد | PERSIAN LABELS */
const LANG_FA={kur:"کوردی",ckb:"کوردی سورانی",kmr:"کوردی کرمانجی",fas:"فارسی",per:"فارسی",eng:"انگلیسی",ara:"عربی",tur:"ترکی",deu:"آلمانی",fra:"فرانسوی",rus:"روسی",spa:"اسپانیایی",ita:"ایتالیایی",por:"پرتغالی",zho:"چینی",jpn:"ژاپنی",kor:"کره‌ای",hin:"هندی",urd:"اردو",pus:"پشتو",heb:"عبری",swe:"سوئدی",nor:"نروژی",fin:"فنلاندی",nld:"هلندی",ell:"یونانی"};
const CAT_FA={news:"اخبار",sports:"ورزش",documentary:"مستند",movies:"فیلم",series:"سریال",music:"موسیقی",culture:"فرهنگ",education:"آموزشی",science:"علمی",kids:"کودک",animation:"کارتون و انیمیشن",entertainment:"سرگرمی",general:"عمومی",religious:"مذهبی",travel:"گردشگری",weather:"آب‌وهوا",business:"اقتصاد",cooking:"آشپزی",family:"خانوادگی",lifestyle:"سبک زندگی",auto:"خودرو",classic:"کلاسیک",comedy:"کمدی",outdoor:"طبیعت",public:"عمومی",legislative:"پارلمانی",shop:"فروشگاهی"};
const REGION_FA={AFRICA:"آفریقا",ASIA:"آسیا",EUROPE:"اروپا",NORTHAMERICA:"آمریکای شمالی",SOUTHAMERICA:"آمریکای جنوبی",OCEANIA:"اقیانوسیه",MIDDLEEAST:"خاورمیانه",CARIBBEAN:"کارائیب",CENTRALAMERICA:"آمریکای مرکزی",WORLD:"جهانی"};
const $=id=>document.getElementById(id);
const state={channels:[],filtered:[],visible:120,current:null,hls:null,favs:new Set(),favOnly:false,lastUrl:"",subtitleUrl:null,countries:new Map(),languages:new Map(),categories:new Map(),regions:[]};
const safeUrl=u=>{try{const x=new URL(u);return ["http:","https:"].includes(x.protocol)?x.href:""}catch{return ""}};
const fa=n=>Number(n||0).toLocaleString("fa-IR");
const unique=a=>[...new Set(a.filter(Boolean))];
function labelLang(code){return LANG_FA[code]||state.languages.get(code)||code||"نامشخص"}
function labelCat(code){return CAT_FA[code]||state.categories.get(code)||code||"نامشخص"}
function labelCountry(code){return state.countries.get(code)||code||"کشور نامشخص"}
function labelRegion(code){return REGION_FA[code]||code}
async function json(url){const r=await fetch(url,{cache:"no-store"});if(!r.ok)throw Error("HTTP "+r.status+" — "+url);return r.json()}
function setStatus(text,live=false){$("status").textContent=text;$("status").classList.toggle("live",live)}
function setMessage(text){$("message").textContent=text}
function stopPlayer(){
 if(state.hls){state.hls.destroy();state.hls=null}
 $("video").pause();$("video").removeAttribute("src");$("video").load();
 $("video").querySelectorAll("track").forEach(t=>t.remove());
 $("emptyScreen").hidden=false;setStatus("متوقف");state.lastUrl="";
}
function streamType(url){return /\.m3u8($|\?)/i.test(url)?"hls":/\.(mp4|webm|ogg)($|\?)/i.test(url)?"file":"unknown"}
async function playSelected(){
 const c=state.current;if(!c||!c.streams.length){setMessage("برای این شبکه لینک پخش در داده‌های دریافت‌شده ثبت نشده است.");return}
 stopPlayer();const v=$("video"),url=safeUrl(c.streams[0].url);if(!url){setMessage("نشانی پخش معتبر نیست.");return}
 state.lastUrl=url;$("emptyScreen").hidden=true;$("openStream").disabled=false;
 setStatus("در حال اتصال");setMessage("در حال تلاش برای دریافت جریان پخش…");
 let started=false;
 const onPlaying=()=>{started=true;setStatus("در حال پخش",true);setMessage("جریان ویدئویی به پخش رسیده است.")};
 const onError=()=>{if(!started){setStatus("پخش ناموفق");setMessage("مرورگر نتوانست این جریان را پخش کند. ممکن است لینک قطع، محدود جغرافیایی یا نیازمند هدر اختصاصی باشد. لینک جایگزین یا پخش‌کننده خارجی را امتحان کنید.")}};
 v.addEventListener("playing",onPlaying,{once:true});v.addEventListener("error",onError,{once:true});
 const type=streamType(url);
 if(type==="hls"&&window.Hls&&Hls.isSupported()){
   state.hls=new Hls({enableWorker:true,lowLatencyMode:false,backBufferLength:30});
   state.hls.loadSource(url);state.hls.attachMedia(v);
   state.hls.on(Hls.Events.ERROR,(_,data)=>{if(data.fatal){setStatus("خطای پخش");setMessage("خطای HLS: "+(data.details||data.type||"نامشخص")+". لینک جایگزین را امتحان کنید.");state.hls.destroy();state.hls=null}});
 }else if(type==="hls"&&v.canPlayType("application/vnd.apple.mpegurl")){v.src=url}
 else{v.src=url}
 try{await v.play()}catch(e){setStatus("نیازمند شروع دستی");setMessage("پخش خودکار توسط مرورگر مسدود شد یا جریان قابل دسترسی نیست. دکمه پخش داخل ویدئو را فشار دهید؛ اگر خطا باقی ماند لینک جایگزین را امتحان کنید.")}
}
function selectChannel(c){
 state.current=c;$("nowTitle").textContent=c.name;
 $("nowMeta").textContent=[labelCountry(c.country),c.languages.map(labelLang).join("، "),c.categories.map(labelCat).join("، "),c.streams.length?c.streams.length+" لینک ثبت‌شده":"بدون لینک ثبت‌شده"].filter(Boolean).join(" • ");
 const logo=$("nowLogo");if(c.logo){logo.src=c.logo;logo.hidden=false}else{logo.hidden=true}
 render();if(c.streams.length)playSelected();else{stopPlayer();setStatus("بدون لینک");setMessage("اطلاعات این شبکه در بانک وجود دارد، اما لینک پخش برای آن ثبت نشده است.")}
}
function render(){
 const grid=$("grid");grid.replaceChildren();const shown=state.filtered.slice(0,state.visible);
 $("count").textContent=fa(state.filtered.length)+" شبکه | "+fa(shown.length)+" نمایش";
 if(!state.filtered.length){grid.innerHTML='<div class="empty">شبکه‌ای با این مشخصات پیدا نشد. فیلترها را تغییر دهید.</div>'; $("more").hidden=true;return}
 const frag=document.createDocumentFragment();
 for(const c of shown){
  const card=document.createElement("article");card.className="channel"+(state.current?.id===c.id?" selected":"");
  const logoBox=document.createElement("div");logoBox.className="logoBox";
  if(c.logo){const img=document.createElement("img");img.className="channelLogo";img.loading="lazy";img.alt="لوگوی "+c.name;img.src=c.logo;img.onerror=()=>{img.remove();const f=document.createElement("div");f.className="logoFallback";f.textContent=c.name.slice(0,24);logoBox.append(f)};logoBox.append(img)}
  else{const f=document.createElement("div");f.className="logoFallback";f.textContent=c.name.slice(0,24);logoBox.append(f)}
  const txt=document.createElement("div");txt.className="channelText";
  const nm=document.createElement("div");nm.className="channelName";nm.textContent=c.name;
  const sub=document.createElement("div");sub.className="channelSub";sub.textContent=[labelCountry(c.country),c.languages.slice(0,2).map(labelLang).join(" / ")].filter(Boolean).join(" • ");
  txt.append(nm,sub);
  const actions=document.createElement("div");actions.className="cardActions";
  const play=document.createElement("button");play.className="mini play";play.textContent=c.streams.length?"پخش شبکه":"بدون لینک";play.type="button";play.disabled=!c.streams.length;play.addEventListener("click",()=>selectChannel(c));
  const fav=document.createElement("button");fav.className="mini star"+(state.favs.has(c.id)?" on":"");fav.textContent=state.favs.has(c.id)?"★":"☆";fav.type="button";fav.title="افزودن یا حذف علاقه‌مندی";fav.addEventListener("click",()=>{state.favs.has(c.id)?state.favs.delete(c.id):state.favs.add(c.id);try{localStorage.setItem("mkn314-world-tv-favs",JSON.stringify([...state.favs]))}catch{}applyFilters()});
  actions.append(play,fav);card.append(logoBox,txt,actions);frag.append(card)
 }
 grid.append(frag);$("more").hidden=state.visible>=state.filtered.length;$("more").textContent="نمایش "+fa(Math.min(120,state.filtered.length-state.visible))+" شبکه دیگر";
}
function applyFilters(){
 const q=$("query").value.trim().toLocaleLowerCase();
 const co=$("country").value,la=$("language").value,ca=$("category").value,re=$("region").value;
 state.filtered=state.channels.filter(c=>{
  const text=[c.name,c.id,c.alt_names.join(" "),c.network||""].join(" ").toLocaleLowerCase();
  return (!q||text.includes(q))&&(!co||c.country===co)&&(!la||c.languages.includes(la))&&(!ca||c.categories.includes(ca))&&(!re||c.regions.includes(re))&&(!state.favOnly||state.favs.has(c.id));
 });
 state.visible=120;render();
}
function fillSelect(id,items,first,formatter=x=>x){
 const el=$(id),old=el.value;el.replaceChildren();const opt=document.createElement("option");opt.value="";opt.textContent=first;el.append(opt);
 [...items].sort((a,b)=>formatter(a).localeCompare(formatter(b),"fa")).forEach(v=>{const o=document.createElement("option");o.value=v;o.textContent=formatter(v);el.append(o)});
 if([...el.options].some(o=>o.value===old))el.value=old;
}
function buildFilters(){
 fillSelect("country",unique(state.channels.map(c=>c.country)),"همه کشورها",labelCountry);
 fillSelect("language",unique(state.channels.flatMap(c=>c.languages)),"همه زبان‌ها",labelLang);
 fillSelect("category",unique(state.channels.flatMap(c=>c.categories)),"همه دسته‌بندی‌ها",labelCat);
 fillSelect("region",unique(state.channels.flatMap(c=>c.regions)),"همه مناطق",labelRegion);
}
function continentFor(country){
 const map={AFRICA:["DZ","AO","BJ","BW","BF","BI","CV","CM","CF","TD","KM","CG","CD","CI","DJ","EG","GQ","ER","SZ","ET","GA","GM","GH","GN","GW","KE","LS","LR","LY","MG","MW","ML","MR","MU","MA","MZ","NA","NE","NG","RW","ST","SN","SC","SL","SO","ZA","SS","SD","TZ","TG","TN","UG","ZM","ZW"],ASIA:["AF","AM","AZ","BH","BD","BT","BN","KH","CN","CY","GE","IN","ID","IR","IQ","IL","JP","JO","KZ","KW","KG","LA","LB","MY","MV","MN","MM","NP","KP","OM","PK","PS","PH","QA","SA","SG","KR","LK","SY","TW","TJ","TH","TL","TM","AE","UZ","VN","YE"],EUROPE:["AL","AD","AT","BY","BE","BA","BG","HR","CZ","DK","EE","FI","FR","DE","GR","HU","IS","IE","IT","XK","LV","LI","LT","LU","MT","MD","MC","ME","NL","MK","NO","PL","PT","RO","RU","SM","RS","SK","SI","ES","SE","CH","TR","UA","GB","VA"],NORTHAMERICA:["AG","BS","BB","BZ","CA","CR","CU","DM","DO","SV","GD","GT","HT","HN","JM","MX","NI","PA","KN","LC","VC","TT","US"],SOUTHAMERICA:["AR","BO","BR","CL","CO","EC","GY","PY","PE","SR","UY","VE"],OCEANIA:["AU","FJ","KI","MH","FM","NR","NZ","PW","PG","WS","SB","TO","TV","VU"]};
 return Object.keys(map).find(k=>map[k].includes(country))||"";
}
async function loadAll(){
 const btn=$("reload");btn.disabled=true;btn.textContent="در حال دریافت…";$("source").textContent="در حال دریافت";
 setMessage("در حال دریافت اطلاعات کانال‌ها، زبان‌ها، کشورها و لینک‌های پخش…");
 try{
  const [channels,streams,feeds,logos,countries,languages,categories,regions]=await Promise.all([
   json(API.channels),json(API.streams),json(API.feeds),json(API.logos),json(API.countries),json(API.languages),json(API.categories),json(API.regions)
  ]);
  state.countries=new Map(countries.map(x=>[x.code,x.name]));
  state.languages=new Map(languages.map(x=>[x.code,x.name]));
  state.categories=new Map(categories.map(x=>[x.id,x.name]));
  const feedMap=new Map();for(const f of feeds){const key=f.channel+"|"+(f.id||"");feedMap.set(key,f)}
  const streamMap=new Map();for(const s of streams){if(!s.channel||!safeUrl(s.url))continue;const a=streamMap.get(s.channel)||[];a.push(s);streamMap.set(s.channel,a)}
  const logoMap=new Map();for(const l of logos){if(l.in_use&&safeUrl(l.url)&&!logoMap.has(l.channel))logoMap.set(l.channel,l.url)}
  state.channels=channels.filter(c=>c.name&&!c.closed&&!c.is_nsfw).map(c=>{
   const fs=feeds.filter(f=>f.channel===c.id);
   const langs=unique(fs.flatMap(f=>f.languages||[]));
   const ss=(streamMap.get(c.id)||[]).map(s=>({url:s.url,title:s.title||"",quality:s.quality||"",labels:s.labels||[],feed:s.feed||"",referrer:s.referrer||""}));
   const logo=logoMap.get(c.id)||"";
   return {id:c.id,name:c.name,alt_names:c.alt_names||[],network:c.network||"",country:c.country||"",categories:c.categories||[],languages:langs,regions:unique([continentFor(c.country),...(regions||[]).filter(r=>(r.countries||[]).includes(c.country)).map(r=>r.code)]),streams:ss,logo};
  });
  state.channels.sort((a,b)=>Number(!!b.streams.length)-Number(!!a.streams.length)||a.name.localeCompare(b.name));
  buildFilters();$("total").textContent=fa(state.channels.length);$("playable").textContent=fa(state.channels.filter(c=>c.streams.length).length);$("source").textContent="دریافت شد";
  applyFilters();setMessage("بانک اطلاعاتی به‌روزرسانی شد. لینک‌های موجود از منبع خوانده شده‌اند؛ سلامت همه جریان‌ها از پیش تضمین نشده است.");
 }catch(err){
  console.error(err);$("source").textContent="خطا";$("grid").innerHTML='<div class="empty">دریافت اطلاعات ناموفق بود. اتصال اینترنت یا دسترسی به API را بررسی و دوباره تلاش کنید.</div>';setMessage("خطا در دریافت داده‌ها: "+err.message);
 }finally{btn.disabled=false;btn.textContent="به‌روزرسانی فهرست"}
}
$("reload").addEventListener("click",loadAll);
$("query").addEventListener("input",applyFilters);
["country","language","category","region"].forEach(id=>$(id).addEventListener("change",applyFilters));
$("more").addEventListener("click",()=>{state.visible+=120;render()});
$("stop").addEventListener("click",()=>{stopPlayer();setMessage("پخش متوقف شد.")});
$("retry").addEventListener("click",()=>{if(state.current)playSelected();else setMessage("ابتدا یک شبکه انتخاب کنید.")});
$("openStream").addEventListener("click",()=>{if(state.lastUrl)window.open(state.lastUrl,"_blank","noopener")});
$("clear").addEventListener("click",()=>{$("query").value="";["country","language","category","region"].forEach(id=>$(id).value="");state.favOnly=false;document.querySelectorAll(".chip").forEach(x=>x.classList.remove("active"));applyFilters()});
document.querySelectorAll("[data-lang]").forEach(b=>b.addEventListener("click",()=>{$("language").value=b.dataset.lang;state.favOnly=false;document.querySelectorAll(".chip").forEach(x=>x.classList.remove("active"));b.classList.add("active");applyFilters()}));
document.querySelectorAll("[data-cat]").forEach(b=>b.addEventListener("click",()=>{$("category").value=b.dataset.cat;state.favOnly=false;document.querySelectorAll(".chip").forEach(x=>x.classList.remove("active"));b.classList.add("active");applyFilters()}));
document.querySelector("[data-favs]").addEventListener("click",e=>{state.favOnly=!state.favOnly;e.currentTarget.classList.toggle("active",state.favOnly);applyFilters()});
$("subtitle").addEventListener("change",e=>{
 const file=e.target.files?.[0];if(!file)return;
 if(state.subtitleUrl)URL.revokeObjectURL(state.subtitleUrl);
 state.subtitleUrl=URL.createObjectURL(file);
 const track=document.createElement("track");track.kind="subtitles";track.label="زیرنویس افزوده‌شده";track.srclang="fa";track.src=state.subtitleUrl;track.default=true;$("video").append(track);
 setMessage("فایل زیرنویس به پخش‌کننده افزوده شد. نمایش آن به پشتیبانی مرورگر و نوع جریان بستگی دارد.");
});
try{state.favs=new Set(JSON.parse(localStorage.getItem("mkn314-world-tv-favs")||"[]"))}catch{}
loadAll();
</script>
</body>
</html>
