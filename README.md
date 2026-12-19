<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Just for you</title>
<meta name="claude:search" content="A private, romantic little website behind a secret-word lock screen. After opening it there is a navbar with Home (a letter), Music (songs to play) and Notes (handwritten sticky notes). The owner can edit the letter, upload songs and pin notes. Wine, rose and gold colours with drifting petals.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,400;0,600;1,400;1,600&family=Caveat:wght@500;700&display=swap" rel="stylesheet">
<style>
/* ===== 1. Base + theme ===== */
:root{color-scheme:dark;--wine:#1c0610;--rose:#e9a3b6;--blush:#f8e3e6;--gold:#e6c590;--paper:#fff3ee;--ink:#4a1a2b;--serif:"Cormorant Garamond",Georgia,serif;--hand:"Caveat","Segoe Script",cursive}
*{box-sizing:border-box}
html,body{margin:0;min-height:100%;color:var(--blush);font:20px/1.6 var(--serif)}
body{background:radial-gradient(120% 80% at 50% 0%,#4a1230 0%,#240814 55%,#12040a 100%) fixed}
[hidden]{display:none!important}
button,input,textarea{font:inherit}
:focus-visible{outline:2px solid var(--gold);outline-offset:3px}
/* ===== 2. Falling petals ===== */
.petals{position:fixed;inset:0;overflow:hidden;pointer-events:none;z-index:1}
.petal{position:absolute;top:0;background:linear-gradient(135deg,#ffc6d6,#e86f95);border-radius:150% 0 150% 0;opacity:0;animation:fall linear infinite}
@keyframes fall{0%{transform:translate3d(0,-8vh,0) rotate(0);opacity:0}10%{opacity:.7}100%{transform:translate3d(var(--dx),108vh,0) rotate(var(--rot));opacity:.4}}
@media(prefers-reduced-motion:reduce){.petal{animation:none}}
/* ===== 3. Lock screen ===== */
#lock{position:fixed;inset:0;z-index:10;display:grid;place-items:center;padding:24px;text-align:center;transition:opacity .9s ease;
background:radial-gradient(55% 45% at 50% 40%,rgba(255,140,170,.25),transparent 70%),radial-gradient(120% 90% at 50% 100%,#3d0d24,#12040a 70%)}
#lock.gone{opacity:0;pointer-events:none}
.lock-in{max-width:420px;position:relative;z-index:2}
.lock-in svg{width:64px;height:64px;margin-bottom:10px;filter:drop-shadow(0 0 14px rgba(230,197,144,.55))}
.lock-in h1{margin:0 0 6px;font-size:clamp(38px,9vw,56px);line-height:1.05;font-style:italic;font-weight:400;color:#fff0f2}
.lock-in p{margin:0 0 34px;color:var(--rose);font-size:21px}
#code{width:100%;background:none;border:0;border-bottom:1px solid rgba(230,197,144,.6);color:#fff;text-align:center;font-size:24px;padding:10px 4px;letter-spacing:.12em;border-radius:0}
#code::placeholder{color:rgba(248,227,230,.45);letter-spacing:.02em;font-style:italic}
#code:focus{outline:0;border-bottom-color:var(--rose);box-shadow:0 10px 18px -12px var(--rose)}
.seal{margin-top:30px;width:72px;height:72px;border-radius:50%;border:0;cursor:pointer;color:#ffe9d0;font-style:italic;font-size:20px;background:radial-gradient(circle at 35% 30%,#e0456d,#a01a3d 55%,#650c25);box-shadow:0 0 0 4px rgba(230,197,144,.25),0 10px 30px rgba(224,69,109,.45)}
.seal:active{transform:scale(.96)}
#err{margin:18px 0 0;font-size:18px;color:#ffb3c4}
.shake{animation:shake .4s}
@keyframes shake{25%{transform:translateX(-8px)}75%{transform:translateX(8px)}}
/* ===== 4. Navbar + page layout ===== */
.nav{position:sticky;top:0;z-index:5;display:flex;flex-wrap:wrap;gap:10px 28px;align-items:center;justify-content:space-between;padding:calc(12px + env(safe-area-inset-top,0px)) clamp(16px,5vw,56px) 12px;background:rgba(28,6,16,.74);backdrop-filter:blur(12px);-webkit-backdrop-filter:blur(12px);border-bottom:1px solid rgba(230,197,144,.18)}
.brand{font-size:28px;font-style:italic;color:var(--gold)}
#tabs{display:flex;gap:6px}
#tabs button,.pill{background:none;border:0;color:var(--blush);font-size:19px;padding:6px 16px;border-radius:99px;cursor:pointer}
#tabs button{opacity:.75}
#tabs button[aria-current=page]{opacity:1;background:rgba(233,163,182,.16);box-shadow:inset 0 -2px 0 var(--gold)}
.pill{border:1px solid rgba(230,197,144,.5);color:var(--gold);font-size:17px}
.pill.solid{background:var(--gold);color:#3a0f22;border-color:var(--gold)}
main{position:relative;z-index:2;max-width:880px;margin:0 auto;padding:40px clamp(16px,5vw,32px) 90px}
main>*{animation:in .5s ease both}
@keyframes in{from{opacity:0;transform:translateY(10px)}}
/* ===== 5. Shared: buttons-in-forms, cards, rows ===== */
.row{display:flex;gap:10px;flex-wrap:wrap;align-items:center}
.card{background:rgba(255,230,236,.06);border:1px solid rgba(230,197,144,.2);border-radius:18px;padding:clamp(16px,4vw,32px)}
.card h2,.sec h2{margin:0 0 6px;font-size:36px;font-style:italic;font-weight:400}
.muted{color:var(--rose);opacity:.85;margin:0 0 18px}
.del{background:none;border:0;color:#ffb3c4;cursor:pointer;font-size:24px;padding:4px 10px}
/* ===== 6. Home: the letter ===== */
.letter{background:var(--paper);color:var(--ink);border-radius:6px 6px 16px 16px;padding:clamp(24px,5vw,56px);box-shadow:0 30px 60px rgba(0,0,0,.45)}
.letter h2{margin:0 0 18px;font-size:clamp(34px,6vw,48px);font-style:italic;font-weight:600;line-height:1.1}
.letter p{margin:0;white-space:pre-wrap;overflow-wrap:anywhere;font-size:22px}
.field{width:100%;background:#fff;color:var(--ink);border:1px solid #e6c5cd;border-radius:10px;padding:12px 14px;margin-bottom:14px}
textarea.field{min-height:260px;resize:vertical}
/* ===== 7. Music tab ===== */
.track{display:flex;align-items:center;gap:14px;padding:12px 4px;border-bottom:1px solid rgba(230,197,144,.14)}
.track .nm{flex:1;min-width:0;overflow:hidden;text-overflow:ellipsis;white-space:nowrap;font-size:22px}
.play{flex:none;width:44px;height:44px;border-radius:50%;border:0;cursor:pointer;color:#fff;background:linear-gradient(135deg,#e0456d,#a01a3d);font-size:16px}
.seek{display:flex;align-items:center;gap:12px;margin-top:20px;font-size:16px;color:var(--rose)}
.seek input{flex:1;accent-color:var(--rose)}
/* ===== 8. Notes tab: sticky notes ===== */
.board{display:grid;grid-template-columns:repeat(auto-fill,minmax(210px,1fr));gap:28px;margin-top:22px}
.sticky{position:relative;min-height:190px;padding:28px 20px 20px;font:700 27px/1.15 var(--hand);color:#4a2a2a;background:var(--c);box-shadow:0 14px 22px rgba(0,0,0,.38);transform:rotate(var(--r));border-radius:2px 2px 16px 2px;white-space:pre-wrap;overflow-wrap:anywhere}
.sticky::before{content:"";position:absolute;top:9px;left:50%;width:12px;height:12px;margin-left:-6px;border-radius:50%;background:radial-gradient(circle at 35% 30%,#ff8aa5,#a01a3d)}
.sticky .del{position:absolute;top:2px;right:4px;color:#7a2a3a}
.sw{width:30px;height:30px;border-radius:50%;border:2px solid transparent;cursor:pointer;background:var(--c)}
.sw[aria-pressed=true]{border-color:#fff}
.composer{margin-top:14px;padding:18px;border:1px dashed rgba(230,197,144,.4);border-radius:14px}
.composer textarea{width:100%;min-height:90px;margin-bottom:12px;background:rgba(255,255,255,.08);color:#fff;border:1px solid rgba(230,197,144,.3);border-radius:10px;padding:10px 12px}
/* ===== 9. Toast message ===== */
#toast{position:fixed;left:50%;bottom:calc(22px + env(safe-area-inset-bottom,0px));transform:translateX(-50%);z-index:20;background:#fff3ee;color:var(--ink);padding:10px 20px;border-radius:99px;font-size:18px;box-shadow:0 10px 30px rgba(0,0,0,.4)}
/* ===== 10. Sealed letters: envelopes + full-screen viewer ===== */
.letters{display:grid;grid-template-columns:repeat(auto-fit,minmax(240px,1fr));gap:36px 28px;margin-top:34px}
.lt{text-align:center}
.lt p{margin:18px auto 0;max-width:260px;color:var(--rose);font-size:20px;font-style:italic}
.env{position:relative;display:block;width:min(100%,280px);aspect-ratio:3/2;margin:70px auto 0;border:0;background:none;padding:0;cursor:pointer}
.env>span{position:absolute;display:block}
.env .eback{inset:0;background:#b9617c;border-radius:6px}
.env .paper{left:7%;right:7%;top:8%;bottom:6%;z-index:2;border-radius:3px;background:repeating-linear-gradient(#fff3ee 0 17px,#ecd0d6 17px 18px);box-shadow:0 2px 8px rgba(0,0,0,.3);transition:transform .8s ease .25s}
.env .front{inset:0;z-index:3;border-radius:6px;background:linear-gradient(160deg,#f6c3d0,#e58aa4);clip-path:polygon(0 0,50% 58%,100% 0,100% 100%,0 100%)}
.env .flap{left:0;right:0;top:0;height:58%;z-index:4;background:linear-gradient(#ea9cb2,#d9738f);clip-path:polygon(0 0,100% 0,50% 100%);transform-origin:top;transition:transform .7s ease,z-index 0s .35s}
.env .wseal{left:50%;top:58%;width:42px;height:42px;margin:-21px 0 0 -21px;z-index:5;border-radius:50%;display:grid;place-items:center;color:#ffe9d0;font-size:20px;background:radial-gradient(circle at 35% 30%,#e0456d,#a01a3d 55%,#650c25);box-shadow:0 4px 12px rgba(0,0,0,.45);transition:opacity .3s}
.env.open .flap{transform:rotateX(180deg);z-index:1}
.env.open .paper{transform:translateY(-42%)}
.env.open .wseal{opacity:0}
#stage{position:fixed;inset:0;z-index:30;background:#000;opacity:0;transition:opacity .6s ease}
#stage.on{opacity:1}
#frame{position:absolute;inset:0;width:100%;height:100%;border:0;background:#000}
#close{position:absolute;z-index:2;top:calc(14px + env(safe-area-inset-top,0px));right:16px;background:rgba(28,6,16,.7);color:var(--gold)}
</style>
</head>
<body>
<!-- Falling petals -->
<div class="petals" id="petals" aria-hidden="true"></div>

<!-- Lock screen -->
<section id="lock" aria-label="Lock screen">
  <div class="lock-in">
    <svg viewBox="0 0 64 64" fill="none" stroke="#e6c590" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M20 28v-7a12 12 0 0 1 24 0v7"/><rect x="12" y="28" width="40" height="28" rx="7" fill="rgba(160,26,61,.35)"/><path d="M32 47c-5-3.4-7.5-5.8-7.5-8.4a3.8 3.8 0 0 1 7.5-.9 3.8 3.8 0 0 1 7.5.9c0 2.6-2.500 5-7.500 8.400z" fill="#e6c590" stroke="none"/></svg>
    <h1>For you, and only you.</h1>
    <p>Say the word to come in.</p>
    <form id="lockForm" autocomplete="off">
      <input id="code" type="password" placeholder="The word only you know" aria-label="Secret word" autofocus>
      <button class="seal" type="submit">Open</button>
      <p id="err" hidden>That isn’t it. Try again.</p>
    </form>
  </div>
</section>

<!-- Main site: navbar + page -->
<div id="site" hidden>
  <header class="nav">
    <div class="brand" id="brand"></div>
    <nav id="tabs" aria-label="Sections">
      <button data-t="home">Home</button><button data-t="music">Music</button><button data-t="notes">Notes</button>
    </nav>
    <button class="pill" id="editBtn" hidden>Edit</button>
  </header>
  <main id="view"></main>
</div>
<!-- Full-screen letter viewer + toast -->
<div id="stage" hidden role="dialog" aria-modal="true" aria-label="Letter"><button class="pill" id="close">Close</button><iframe id="frame" sandbox="allow-scripts" title="Opened letter"></iframe></div>
<div id="toast" hidden role="status"></div>

<!-- ===================== APP CODE (start with the table of contents) ===================== -->
<script>
(()=>{
"use strict";
/* =====================================================================
   TABLE OF CONTENTS  (search for the number, e.g. "## 4")
   ## 1  Settings          secret word, site name, colours, default letter
   ## 2  State + helpers   small shared tools
   ## 3  Petals            falling petal background
   ## 4  Lock screen
   ## 5  Storage           shared (Claude db) or this browser only
   ## 6  App shell         loading, tabs, render
   ## 7  Home tab          the letter
   ## 8  Sealed letters    envelopes + full-screen scenes
   ## 9  Music tab
   ## 10 Notes tab
   ## 11 Start            runs LAST, once everything above exists
   ===================================================================== */


/* ## 1  Settings ---------------------------------------------------- */
const CFG={code:"forever",site:"Just for you"};   // <- change the secret word and site name here
const COLORS=["#ffd1dc","#ffe3b3","#e3d0ff","#fff3a8"];   // sticky-note colours
const DEF={title:"Hello, you.",text:"This is where a letter will go, written just for you."};   // letter before it is edited
const TABS=["home","music","notes"];
const UNLOCK_KEY="lily:in";


/* ## 2  State + helpers --------------------------------------------- */
const $=s=>document.querySelector(s);
const el=(t,c,x)=>{const e=document.createElement(t);if(c)e.className=c;if(x!=null)e.textContent=x;return e};
const tm=(p,ms)=>Promise.race([p,new Promise(r=>setTimeout(()=>r(null),ms))]);   // give up on slow things
const S={tab:"home",edit:false,can:false,ready:false,home:null,music:null,notes:null,color:COLORS[0]};
let db=null,assets=null,cur=-1,toastTimer;
const au=new Audio();
const unlocked={
  get:()=>{try{return sessionStorage.getItem(UNLOCK_KEY)}catch(e){return null}},
  set:()=>{try{sessionStorage.setItem(UNLOCK_KEY,"1")}catch(e){}}
};
function toast(m){const t=$("#toast");t.textContent=m;t.hidden=false;clearTimeout(toastTimer);toastTimer=setTimeout(()=>t.hidden=true,2600)}


/* ## 3  Petals ------------------------------------------------------ */
function spawnPetals(){
  const box=$("#petals");
  for(let i=0;i<16;i++){
    const p=el("span","petal"),s=8+Math.random()*12;
    p.style.cssText=`left:${Math.random()*100}%;width:${s}px;height:${s*1.25}px;--dx:${(Math.random()-.5)*160}px;--rot:${Math.random()*720}deg;animation-duration:${10+Math.random()*10}s;animation-delay:${-Math.random()*18}s`;
    box.append(p);
  }
}


/* ## 4  Lock screen ------------------------------------------------- */
function initLock(){
  const form=$("#lockForm"),inp=$("#code");
  form.onsubmit=e=>{
    e.preventDefault();
    if(inp.value.trim().toLowerCase()===CFG.code.toLowerCase()){unlocked.set();hideLock(true);showSite()}
    else{$("#err").hidden=false;form.classList.remove("shake");void form.offsetWidth;form.classList.add("shake");inp.value="";inp.focus()}
  };
}
function hideLock(fade){
  const l=$("#lock");
  if(!fade){l.hidden=true;return}
  l.classList.add("gone");setTimeout(()=>l.hidden=true,900);
}


/* ## 5  Storage -----------------------------------------------------
   On Claude (published page): content lives in a shared database, so what
   the owner saves is what every viewer sees. Songs are uploaded as assets.
   Anywhere else: falls back to this browser only (localStorage/IndexedDB). */
const idb=()=>new Promise((res,rej)=>{const q=indexedDB.open("lily-site",1);q.onupgradeneeded=()=>q.result.createObjectStore("f");q.onsuccess=()=>res(q.result);q.onerror=()=>rej(q.error)});
const idbDo=async(mode,fn)=>{const d=await idb();return new Promise((res,rej)=>{const r=fn(d.transaction("f",mode).objectStore("f"));r.onsuccess=()=>res(r.result);r.onerror=()=>rej(r.error)})};
const ld=async k=>{try{if(db){const s=await db.doc("site/"+k).get();return s.exists?s.data():null}}catch(e){}try{return JSON.parse(localStorage.getItem("lily:"+k))}catch(e){return null}};
const sv=async(k,v)=>{if(db){try{await db.doc("site/"+k).set(v);return true}catch(e){toast("Couldn’t save that. Try again.");return false}}try{localStorage.setItem("lily:"+k,JSON.stringify(v));return true}catch(e){toast("Couldn’t save that.");return false}};

async function connect(){
  if(!window.claude||!claude.use){S.can=true;return}   // plain hosting: edits stay in this browser
  db=await tm(claude.use("db"),4000);
  assets=await tm(claude.use("assets"),4000);
  const u=await tm(claude.use("user"),4000);
  S.can=!!(db&&u&&await u.canEdit());   // only the owner/editors see the Edit button
}


/* ## 6  App shell --------------------------------------------------- */
function showSite(){
  $("#site").hidden=false;
  document.querySelectorAll("#tabs button").forEach(b=>b.onclick=()=>{location.hash=b.dataset.t});
  addEventListener("hashchange",route);
  $("#editBtn").onclick=()=>{S.edit=!S.edit;$("#editBtn").textContent=S.edit?"Done":"Edit";render()};
  route();          // shows "Just a moment…" while content loads
  loadContent();
}
async function loadContent(){
  await connect();
  const r=await tm(Promise.all([ld("home"),ld("music"),ld("notes")]),10000);
  if(r){[S.home,S.music,S.notes]=r}
  else{S.can=false;toast("Couldn’t load everything. Try refreshing.")}   // never allow saving over unread data
  S.ready=true;
  $("#editBtn").hidden=!S.can;
  render();
}
function route(){const h=location.hash.slice(1);S.tab=TABS.includes(h)?h:"home";render()}
function render(){
  document.querySelectorAll("#tabs button").forEach(b=>{
    if(b.dataset.t===S.tab)b.setAttribute("aria-current","page");else b.removeAttribute("aria-current");
  });
  const v=$("#view");v.replaceChildren();
  if(!S.ready){v.append(el("p","muted","Just a moment…"));return}
  ({home:rHome,music:rMusic,notes:rNotes})[S.tab](v);
}



/* ## 7  Home tab ---------------------------------------------------- */
function rHome(v){
const d={...DEF,...(S.home||{})},c=el("article","letter");
if(S.edit){
const ti=el("input","field");ti.value=d.title;ti.placeholder="A title";ti.setAttribute("aria-label","Title");
const ta=el("textarea","field");ta.value=d.text;ta.placeholder="Write your letter here…";ta.setAttribute("aria-label","Letter");
const b=el("button","pill solid","Save letter");b.onclick=async()=>{const n={title:ti.value.trim()||DEF.title,text:ta.value};if(await sv("home",n)){S.home=n;toast("Saved");render()}};
c.append(ti,ta,b);
}else c.append(el("h2","",d.title),el("p","",d.text));
v.append(c,letters());
}

/* ## 8  Sealed letters ---------------------------------------------- */
const LETTERS=[{k:"heart",t:"Said in every language I could find",a:"the heart letter"},{k:"lily",t:"A garden that only blooms at night",a:"the garden letter"}];
const stage=$("#stage"),frame=$("#frame");let lastEnv=null;
function closeStage(){stage.classList.remove("on");setTimeout(()=>{stage.hidden=true;frame.srcdoc=""},600);document.querySelectorAll(".env.open").forEach(e=>e.classList.remove("open"));if(lastEnv)lastEnv.focus()}
function openStage(k,b){lastEnv=b;b.classList.add("open");setTimeout(()=>{frame.srcdoc=SCENES[k];stage.hidden=false;requestAnimationFrame(()=>requestAnimationFrame(()=>stage.classList.add("on")));$("#close").focus()},1100)}
$("#close").onclick=closeStage;
addEventListener("keydown",e=>{if(e.key==="Escape"&&!stage.hidden)closeStage()});
function letters(){
const w=el("section","sec"),g=el("div","letters");
w.append(el("h2","","Two letters, still sealed."),el("p","muted","Open them one at a time."));
LETTERS.forEach(l=>{const f=el("div","lt"),b=el("button","env");b.setAttribute("aria-label","Open "+l.a);
b.innerHTML='<span class="eback"></span><span class="paper"></span><span class="front"></span><span class="flap"></span><span class="wseal">♥</span>';
b.onclick=()=>{if(!b.classList.contains("open"))openStage(l.k,b)};
f.append(b,el("p","",l.t));g.append(f)});
w.append(g);return w}

/* ## 9  Music tab --------------------------------------------------- */
// ---- music ----
const fmt=s=>isFinite(s)?Math.floor(s/60)+":"+String(Math.floor(s%60)).padStart(2,"0"):"0:00";
const tracks=()=>S.music?.tracks||[];
async function srcOf(t){if(!t.local)return t.url;const b=await idbDo("readonly",s=>s.get(t.id)).catch(()=>null);return b?URL.createObjectURL(b):null}
async function play(i){const t=tracks()[i];if(!t)return;
if(cur===i&&!au.paused){au.pause();return}
if(cur!==i){const u=await srcOf(t);if(!u)return toast("That song isn’t on this device.");au.src=u;cur=i}
au.play().catch(()=>{});sync()}
function sync(){
document.querySelectorAll(".play").forEach(b=>{const on=+b.dataset.i===cur&&!au.paused;b.textContent=on?"❚❚":"▶";b.setAttribute("aria-label",(on?"Pause ":"Play ")+b.dataset.n)});
const s=$("#seek"),a=$("#cur"),z=$("#dur");if(s){s.max=au.duration||0;s.value=au.currentTime||0;a.textContent=fmt(au.currentTime);z.textContent=fmt(au.duration)}}
au.ontimeupdate=au.onpause=au.onplay=au.onloadedmetadata=sync;
au.onended=()=>{const n=cur+1;if(n<tracks().length){cur=-1;play(n)}else sync()};
async function addSong(f){if(!f)return;const name=f.name.replace(/\.[^.]+$/,"");toast("Adding “"+name+"”…");let t;
try{if(assets){const r=await assets.upload(f);t={id:r.id,name,url:r.url}}else{const id="l"+Date.now();await idbDo("readwrite",s=>s.put(f,id));t={id,name,local:true}}}
catch(e){return toast("That file couldn’t be added.")}
const n={tracks:[...tracks(),t]};if(await sv("music",n)){S.music=n;toast("Song added");render()}}
async function rmSong(i){const t=tracks()[i];if(i===cur){au.pause();au.removeAttribute("src");cur=-1}
else if(i<cur)cur--;
const n={tracks:tracks().filter((_,k)=>k!==i)};if(!await sv("music",n))return;S.music=n;
try{if(t.local)await idbDo("readwrite",s=>s.delete(t.id));else if(assets)await assets.delete(t.id)}catch(e){}render()}
function rMusic(v){
const c=el("section","card"),L=tracks();
c.append(el("h2","","Songs for you"),el("p","muted",S.edit?"Add songs for your person to listen to.":"Press play. Turn it up a little."));
if(!L.length)c.append(el("p","muted",S.can?"No songs yet. Tap Edit, then add one.":"The songs will appear here soon."));
L.forEach((t,i)=>{const r=el("div","track"),b=el("button","play","▶");b.dataset.i=i;b.dataset.n=t.name;b.onclick=()=>play(i);
r.append(b,el("div","nm",t.name));if(S.edit){const d=el("button","del","×");d.setAttribute("aria-label","Remove "+t.name);d.onclick=()=>rmSong(i);r.append(d)}c.append(r)});
if(L.length){const s=el("div","seek"),a=el("span","","0:00"),z=el("span","","0:00"),r=el("input");a.id="cur";z.id="dur";r.type="range";r.id="seek";r.min=0;r.step="any";r.value=0;r.setAttribute("aria-label","Seek");r.oninput=()=>{au.currentTime=r.value};s.append(a,r,z);c.append(s)}
if(S.edit){const f=el("input");f.type="file";f.accept="audio/*";f.hidden=true;f.onchange=()=>{addSong(f.files[0]);f.value=""};
const b=el("button","pill solid","Add a song");b.style.marginTop="20px";b.onclick=()=>f.click();c.append(b,f)}
v.append(c);sync();
}

/* ## 10  Notes tab --------------------------------------------------- */
// ---- notes ----
function rNotes(v){
const c=el("section","sec"),L=S.notes?.items||[];
c.append(el("h2","","Little notes"),el("p","muted",S.edit?"Pin a note for your person to find.":"Small things, left here for you."));
if(S.edit){const w=el("div","composer"),ta=el("textarea");ta.placeholder="Write a little note…";ta.maxLength=240;ta.setAttribute("aria-label","Note");
const sw=el("div","row");sw.style.marginBottom="12px";
COLORS.forEach(k=>{const b=el("button","sw");b.style.setProperty("--c",k);b.setAttribute("aria-label","Colour "+k);b.setAttribute("aria-pressed",k===S.color);b.onclick=()=>{S.color=k;sw.querySelectorAll(".sw").forEach(x=>x.setAttribute("aria-pressed",x===b))};sw.append(b)});
const add=el("button","pill solid","Pin it");add.onclick=async()=>{const x=ta.value.trim();if(!x)return;const n={items:[...L,{id:Date.now(),text:x,c:S.color}]};if(await sv("notes",n)){S.notes=n;render()}};
w.append(ta,sw,add);c.append(w)}
if(!L.length)c.append(el("p","muted",S.can?"No notes yet.":"Notes will show up here."));
const bd=el("div","board");
L.forEach((n,i)=>{const s=el("div","sticky",n.text);s.style.setProperty("--c",COLORS.includes(n.c)?n.c:COLORS[0]);s.style.setProperty("--r",((i*7)%9-4)+"deg");
if(S.edit){const d=el("button","del","×");d.setAttribute("aria-label","Remove note");d.onclick=async()=>{const m={items:L.filter(x=>x.id!==n.id)};if(await sv("notes",m)){S.notes=m;render()}};s.append(d)}bd.append(s)});
c.append(bd);v.append(c);
}

/* ## 11  Start (keep this last) ----------------------------------- */
function boot(){
  $("#brand").textContent=CFG.site;document.title=CFG.site;
  spawnPetals();initLock();
  if(unlocked.get()){hideLock(false);showSite()}   // already unlocked this visit (e.g. after a refresh)
}
boot();
})();
</script>

<!-- ===================== LETTER SCENES (long; you never need to edit this) =====================
     The two full-screen animated letters opened from the envelopes on the Home tab. -->
<script>
const SCENES={heart:"\u003c!DOCTYPE html>\n\u003chtml lang=\"en\">\n\n\u003chead>\n    \u003cmeta charset=\"UTF-8\" />\n\u003cmeta name=\"viewport\" content=\"width=device-width, initial-scale=1\">\n    \u003ctitle>Neon Love Heart\u003c/title>\n    \u003cstyle>\n        body {\n            margin: 0;\n            background: #000;\n            overflow: hidden;\n        }\n\n        canvas {\n            display: block;\n        }\n    \u003c/style>\n\u003c/head>\n\n\u003cbody>\n    \u003ccanvas id=\"canvas\">\u003c/canvas>\n\n    \u003cscript>\n        const canvas = document.getElementById(\"canvas\");\n        const ctx = canvas.getContext(\"2d\");\n\nconst OUTLINE_INTERVAL = 120; \nconst INNER_INTERVAL = 80;\nconst BRIGHTNESS_SPEED = 0.03;\n        const END_PAUSE = 5000;\n\n        const messages = [\n            \"I love you\", \"\u0411\u0438 \u0447\u0430\u043c\u0434 \u0445\u0430\u0439\u0440\u0442\u0430\u0439\", \"Kocham ci\u0119\", \"Je t'aime\", \"Te amo\", \"Ti amo\", \"Ich liebe dich\", \"Eu te amo\", \"\u042f \u0442\u0435\u0431\u044f \u043b\u044e\u0431\u043b\u044e\", \"\u042f \u0442\u0435\u0431\u0435 \u043a\u043e\u0445\u0430\u044e\", \"\u611b\u3057\u3066\u308b\", \"\uc0ac\ub791\ud574\", \"Aku cinta kamu\", \"Mahal kita\", \"Seni seviyorum\", \"\u03a3' \u03b1\u03b3\u03b1\u03c0\u03ce\", \"Ik hou van jou\", \"Jag \u00e4lskar dig\", \"Jeg elsker deg\", \"Rakastan sinua\", \"T\u00e1 gr\u00e1 agam duit\", \"Te iubesc\", \"Szeretlek\", \"Miluji t\u011b\", \"\u013d\u00fabim \u0165a\", \"Ljubim te\", \"Volim te\", \"\u041e\u0431\u0438\u0447\u0430\u043c \u0442\u0435\", \"\u0422\u0435 \u0441\u0430\u043a\u0430\u043c\", \"T\u00eb dua\", \"A\u0161 tave myliu\", \"Es tevi m\u012blu\", \"Ma armastan sind\", \"M\u0259n s\u0259ni sevir\u0259m\", \"Men seni sevaman\", \"Nakupenda\", \"Ngiyakuthanda\", \"Ndiyakuthanda\", \"Ek is lief vir jou\", \"Waan ku jeclahay\", \"Tiako ianao\", \"Ndinokuda\", \"Kea u rata\", \"Ndagukunda\"\n        ];\n\n        const colors = [\"#ff2a2a\", \"#ff4d4d\", \"#ff1e56\", \"#ff6b5b\", \"#e6192e\"];\n\n        let outline = [];\n        let inside = [];\n        let outlineCount = 0;\n        let insideCount = 0;\n        let stage = \"outline\";\n        let lastTime = 0;\n        let endTime = null;\n\n        function getCenter() {\n            return {\n                x: canvas.width / 2,\n                y: canvas.height / 2 + canvas.height * 0.03\n            };\n        }\n\n        function getScale() {\n            return Math.min(canvas.width, canvas.height) * 0.028;\n        }\n\n        function heartPoint(t) {\n            return {\n                x: 16 * Math.sin(t) ** 3,\n                y: 13 * Math.cos(t) - 5 * Math.cos(2 * t) - 2 * Math.cos(3 * t) - Math.cos(4 * t)\n            };\n        }\n\n        function getTextWidth(item) {\n            ctx.font = `bold ${item.size}px sans-serif`;\n            return ctx.measureText(item.text).width;\n        }\n\n        function overlaps(newItem, list) {\n            const w1 = getTextWidth(newItem) / 2 + 4;\n            const h1 = newItem.size * 0.65;\n\n            return list.some(p => {\n                const w2 = getTextWidth(p) / 2 + 4;\n                const h2 = p.size * 0.65;\n                return Math.abs(newItem.x - p.x) \u003c w1 + w2 && Math.abs(newItem.y - p.y) \u003c h1 + h2;\n            });\n        }\n\n        function generateText() {\n            const { x: cx, y: cy } = getCenter();\n            const scale = getScale();\n\n            outline = [];\n            inside = [];\n            outlineCount = 0;\n            insideCount = 0;\n            stage = \"outline\";\n            endTime = null;\n            lastTime = Date.now();\n\n            for (let i = 0; i \u003c 48; i++) {\n                const t = (i / 48) * Math.PI * 2;\n                const p = heartPoint(t);\n                const candidate = {\n                    text: messages[i % messages.length],\n                    x: cx + p.x * scale,\n                    y: cy - p.y * scale,\n                    size: Math.max(11, Math.min(18, scale * 0.62)),\n                    color: colors[i % colors.length],\n                    brightness: 0\n                };\n                if (!overlaps(candidate, outline)) {\n                    outline.push(candidate);\n                }\n            }\n\n            let attempts = 0;\n            while (inside.length \u003c 130 && attempts \u003c 6000) {\n                attempts++;\n                const t = Math.random() * Math.PI * 2;\n                const r = Math.sqrt(Math.random()) * 0.9;\n                const p = heartPoint(t);\n                const candidate = {\n                    text: messages[Math.floor(Math.random() * messages.length)],\n                    x: cx + p.x * scale * r,\n                    y: cy - p.y * scale * r,\n                    size: Math.max(10, scale * 0.52),\n                    color: colors[Math.floor(Math.random() * colors.length)],\n                    brightness: 0,\n                    distance: (p.x * r) ** 2 + (p.y * r) ** 2\n                };\n\n                if (!overlaps(candidate, [...outline, ...inside])) {\n                    inside.push(candidate);\n                }\n            }\n\n            inside.sort((a, b) => a.distance - b.distance);\n        }\n\n        // Looks good\n        function drawText(item) {\n            item.brightness = Math.min(1, item.brightness + BRIGHTNESS_SPEED);\n            ctx.globalAlpha = item.brightness;\n            ctx.font = `bold ${item.size}px sans-serif`;\n            ctx.shadowColor = item.color;\n            ctx.shadowBlur = 14;\n            ctx.fillStyle = item.color;\n            ctx.fillText(item.text, item.x, item.y);\n        }\n\n        // Looks good\n        function draw() {\n            ctx.fillStyle = \"#000\";\n            ctx.fillRect(0, 0, canvas.width, canvas.height);\n            ctx.textAlign = \"center\";\n            ctx.textBaseline = \"middle\";\n\n            for (let i = 0; i \u003c outlineCount; i++) drawText(outline[i]);\n            for (let i = 0; i \u003c insideCount; i++) drawText(inside[i]);\n            ctx.globalAlpha = 1;\n        }\n\n        // Looks good\n        function animate() {\n            const now = Date.now();\n\n            if (stage === \"outline\") {\n                if (outlineCount \u003c outline.length && now - lastTime >= OUTLINE_INTERVAL) {\n                    outlineCount++;\n                    lastTime = now;\n                }\n                if (outlineCount === outline.length && outline.every(x => x.brightness >= 1)) {\n                    stage = \"inside\";\n                    lastTime = now;\n                }\n            } else if (stage === \"inside\") {\n                if (insideCount \u003c inside.length && now - lastTime >= INNER_INTERVAL) {\n                    insideCount++;\n                    lastTime = now;\n                }\n                if (insideCount === inside.length && inside.every(x => x.brightness >= 1)) {\n                    stage = \"finished\";\n                    endTime = now;\n                }\n            } else if (now - endTime >= END_PAUSE) {\n                generateText();\n            }\n\n            draw();\n            requestAnimationFrame(animate);\n        }\n\n        // Doesn't work properly yet, I'll fix it later\n        function resizeScreen() {\n            canvas.width = window.innerWidth;\n            canvas.height = window.innerHeight;\n            generateText();\n        }\n\n        let rz;window.addEventListener(\"resize\", () => { clearTimeout(rz); rz = setTimeout(resizeScreen, 200); });\n        resizeScreen();\n        animate();\n    \u003c/script>\n\u003c/body>\n\n\u003c/html>",lily:"\u003c!DOCTYPE html>\n\u003chtml lang=\"en\">\n\u003chead>\n\u003cmeta charset=\"UTF-8\">\n\u003cmeta name=\"viewport\" content=\"width=device-width, initial-scale=1, viewport-fit=cover\">\n\u003ctitle>Nocturnal Lily Garden\u003c/title>\n\u003cmeta name=\"claude:search\" content=\"An animated night-time botanical study drawn on a canvas: four pink and violet stargazer-style lilies with recurved petals, speckles, stamens, buds and leaves under a moon, with drifting fireflies. Move the pointer to tilt the flowers. Dark, glowing, painterly.\">\n\u003cstyle>\n:root{color-scheme:dark;--bg:#030207;--ink:rgba(240,215,240,.5)}\n*{box-sizing:border-box}\nhtml,body{margin:0;width:100%;height:100%;overflow:hidden;background:var(--bg)}\ncanvas{display:block;width:100%;height:100%}\n.hint{position:fixed;left:18px;bottom:calc(14px + env(safe-area-inset-bottom,0px));color:var(--ink);font:12px/1.4 Georgia,serif;font-style:italic;letter-spacing:.06em;pointer-events:none}\n\u003c/style>\n\u003c/head>\n\u003cbody>\n\u003ccanvas id=\"garden\">\u003c/canvas>\n\u003cdiv class=\"hint\">Nocturnal lily garden. Move your pointer to tilt the blooms.\u003c/div>\n\u003cscript>\n(()=>{\nconst cv=document.getElementById(\"garden\"),ctx=cv.getContext(\"2d\");\nlet w,h,F,XS;const T0=performance.now();\nconst TAU=Math.PI*2,cl=(x,a,b)=>Math.max(a,Math.min(b,x)),mx=(a,b,f)=>a+(b-a)*f;\nconst sm=(a,b,x)=>{x=cl((x-a)/(b-a),0,1);return x*x*(3-2*x)};\nconst mc=(a,b,f)=>[mx(a[0],b[0],f),mx(a[1],b[1],f),mx(a[2],b[2],f)];\nconst hash=(a,b,c)=>(((a*73856093)^(b*19349663)^(c*83492791))>>>0)%1000/1000;\nconst rnd=(a,b)=>a+Math.random()*(b-a);\nconst ptr={x:0,y:0,tx:0,ty:0};\naddEventListener(\"pointermove\",e=>{ptr.tx=e.clientX/innerWidth*2-1;ptr.ty=e.clientY/innerHeight*2-1});\nfunction resize(){const d=Math.min(devicePixelRatio||1,2);w=innerWidth;h=innerHeight;cv.width=w*d;cv.height=h*d;ctx.setTransform(d,0,0,d,0,0);F=Math.min(w*1.5,h*1.4);XS=Math.min(1,w/h*1.15)}\naddEventListener(\"resize\",resize);resize();\n\nconst PAL=[{d:[190,30,115],m:[240,100,170],p:[255,222,236]},{d:[140,35,150],m:[200,98,210],p:[248,214,250]},{d:[210,45,100],m:[247,122,158],p:[255,228,228]},{d:[165,95,185],m:[222,182,236],p:[255,244,255]}];\nconst LIL=[\n{c:[0,.15,.3],s:1.3,pal:0,r:[-.32,.1,.1],ph:0,b:1},\n{c:[-2.7,-.55,-.7],s:1,pal:1,r:[-.12,.55,-.4],ph:1.7,b:.9},\n{c:[2.6,-.7,-.9],s:1.05,pal:2,r:[-.2,-.5,.5],ph:3.2,b:.95},\n{c:[1.1,1.8,-1.3],s:.68,pal:3,r:[-.4,-.3,.7],ph:4.2,b:.55}];\nconst BUDS=[{st:1,t:.6,dx:-.05,dy:-.15,len:.1},{st:2,t:.55,dx:.06,dy:-.15,len:.085}];\n\nfunction rm(a,b,c){const ca=Math.cos(a),sa=Math.sin(a),cb=Math.cos(b),sb=Math.sin(b),cc=Math.cos(c),sc=Math.sin(c);\nreturn[cb*cc,sa*sb*cc-ca*sc,ca*sb*cc+sa*sc,cb*sc,sa*sb*sc+ca*cc,ca*sb*sc-sa*cc,-sb,sa*cb,ca*cb]}\nconst ap=(m,x,y,z)=>[m[0]*x+m[1]*y+m[2]*z,m[3]*x+m[4]*y+m[5]*z,m[6]*x+m[7]*y+m[8]*z];\nconst proj=p=>{const k=F/(7-p[2]);return[w/2+k*p[0]+ptr.x*p[2]*14,h*.47-k*p[1]+ptr.y*p[2]*8,k]};\nconst bez=(P,t)=>{const u=1-t,a=u*u*u,b=3*u*u*t,c=3*u*t*t,d=t*t*t;return[a*P[0][0]+b*P[1][0]+c*P[2][0]+d*P[3][0],a*P[0][1]+b*P[1][1]+c*P[2][1]+d*P[3][1]]};\n\nconst spr=(r,g,b)=>{const c=document.createElement(\"canvas\");c.width=c.height=64;const x=c.getContext(\"2d\"),g2=x.createRadialGradient(32,32,0,32,32,32);\ng2.addColorStop(0,`rgba(${r},${g},${b},1)`);g2.addColorStop(.25,`rgba(${r},${g},${b},.35)`);g2.addColorStop(1,`rgba(${r},${g},${b},0)`);x.fillStyle=g2;x.fillRect(0,0,64,64);return c};\nconst SP={pink:spr(255,120,190),vio:spr(150,100,255),gold:spr(255,225,130),moon:spr(210,220,255),grn:spr(190,255,150)};\nconst glow=(s,x,y,r,a)=>{ctx.globalAlpha=a;ctx.drawImage(s,x-r,y-r,r*2,r*2)};\nconst stars=Array.from({length:150},()=>({x:Math.random(),y:Math.random()*.8,ph:rnd(0,TAU),sp:rnd(.5,1.6),r:rnd(.4,1.5)}));\nconst bokeh=Array.from({length:16},()=>({x:Math.random(),y:Math.random(),r:rnd(30,110),a:rnd(.03,.08),s:Math.random()\u003c.5?SP.pink:SP.vio,v:rnd(.002,.006)}));\nconst flies=Array.from({length:45},()=>({x:Math.random(),y:Math.random(),ph:rnd(0,TAU),sp:rnd(.5,1.3),r:rnd(5,12),s:Math.random()\u003c.7?SP.gold:SP.grn}));\n\nfunction bg(t){\nconst g=ctx.createRadialGradient(w*.5,h*.45,5,w*.5,h*.5,Math.max(w,h)*.75);\ng.addColorStop(0,\"#25102d\");g.addColorStop(.45,\"#0d0a19\");g.addColorStop(1,\"#020207\");ctx.fillStyle=g;ctx.fillRect(0,0,w,h);\nfor(const s of stars){const p=.3+.7*Math.pow(Math.sin(t*s.sp+s.ph),2);ctx.fillStyle=`rgba(255,225,240,${p*.75})`;ctx.beginPath();ctx.arc(s.x*w,s.y*h,s.r*(.7+p*.4),0,TAU);ctx.fill()}\nctx.globalCompositeOperation=\"lighter\";\nglow(SP.moon,w*.84,h*.16,Math.min(w,h)*.42,.35);\nfor(const b of bokeh)glow(b.s,((b.x+t*b.v)%1.2-.1)*w,b.y*h,b.r,b.a);\nglow(SP.pink,w*.5+Math.sin(t*.15)*w*.15,h*.95,w*.5,.16);\nctx.globalCompositeOperation=\"source-over\";ctx.globalAlpha=1;\nconst m=ctx.createRadialGradient(w*.84,h*.16,0,w*.84,h*.16,30);m.addColorStop(0,\"#fffbea\");m.addColorStop(.8,\"#dfe6ff\");m.addColorStop(1,\"rgba(220,230,255,0)\");\nctx.fillStyle=m;ctx.beginPath();ctx.arc(w*.84,h*.16,30,0,TAU);ctx.fill();\n}\n\nfunction state(L,i,t){\nconst m=rm(L.r[0]+.04*Math.sin(t*.5+L.ph)-ptr.y*.12,L.r[1]+.05*Math.sin(t*.4+L.ph*1.3)+ptr.x*.16,L.r[2]+.03*Math.sin(t*.7+L.ph));\nconst cx=L.c[0]*XS,cy=L.c[1],cz=L.c[2];\nreturn{L,i,m,cx,cy,cz,b:cl(L.b+.06*Math.sin(t*.6+L.ph),.2,1.05),base:proj([cx,cy,cz]),axis:ap(m,0,0,1)};\n}\n\nfunction stemDraw(s,t){\nconst[x0,y0,k]=s.base;let dx=-s.axis[0],dy=s.axis[1]+.5;const n=Math.hypot(dx,dy)||1;dx/=n;dy/=n;\nconst sw=Math.sin(t*.6+s.i)*8,l1=.6*s.L.s*k;\nconst P3=[x0+(x0-w/2)*.2+sw,h+40];\nconst P=[[x0,y0],[x0+dx*l1,y0+dy*l1],[P3[0]+(x0-P3[0])*.1,y0+(h-y0)*.55],P3];s.bz=P;\nctx.lineCap=\"round\";ctx.beginPath();ctx.moveTo(...P[0]);ctx.bezierCurveTo(...P[1],...P[2],...P[3]);\nctx.strokeStyle=\"rgb(24,78,50)\";ctx.lineWidth=4+k*.03;ctx.stroke();\nctx.strokeStyle=\"rgba(120,190,120,.55)\";ctx.lineWidth=1.2+k*.008;ctx.translate(-1.3,0);ctx.stroke();ctx.translate(1.3,0);\nfor(let j=0;j\u003c6;j++){\nconst tt=.28+.12*j,p=bez(P,tt),side=j%2?1:-1,len=h*.19*(1-.06*j)*Math.min(1,s.L.s+.3),dr=side*len*.28,wd=len*.075;\nctx.save();ctx.translate(p[0],p[1]);ctx.rotate((side>0?-.65:Math.PI+.65)+Math.sin(t*.7+j+s.i)*.04);\nconst g=ctx.createLinearGradient(0,0,len,0);g.addColorStop(0,\"rgb(16,64,44)\");g.addColorStop(1,\"rgb(88,170,100)\");\nctx.beginPath();ctx.moveTo(0,0);ctx.bezierCurveTo(len*.3,-wd,len*.7,-wd*.9+dr*.5,len,dr);ctx.bezierCurveTo(len*.7,wd*.5+dr*.5,len*.3,wd*.55,0,0);\nctx.fillStyle=g;ctx.fill();ctx.strokeStyle=\"rgba(170,225,150,.3)\";ctx.lineWidth=.8;ctx.stroke();\nctx.beginPath();ctx.moveTo(0,0);ctx.quadraticCurveTo(len*.5,dr*.1,len,dr);ctx.strokeStyle=\"rgba(190,235,160,.45)\";ctx.stroke();\nctx.restore();}\n}\n\nfunction bud(S,B,t){\nconst st=S[B.st];if(!st.bz)return;const p=bez(st.bz,B.t),x2=p[0]+B.dx*h,y2=p[1]+B.dy*h,len=B.len*h,ang=Math.atan2(B.dy,B.dx);\nctx.beginPath();ctx.moveTo(p[0],p[1]);ctx.quadraticCurveTo(p[0],y2+len*.3,x2,y2);ctx.strokeStyle=\"rgb(40,110,68)\";ctx.lineWidth=2.4;ctx.stroke();\nctx.save();ctx.translate(x2,y2);ctx.rotate(ang+Math.sin(t*.6)*.03);const wd=len*.26;\nconst g=ctx.createLinearGradient(0,0,len,0);g.addColorStop(0,\"rgb(60,120,72)\");g.addColorStop(.45,\"rgb(150,190,120)\");g.addColorStop(.8,\"rgb(240,170,205)\");g.addColorStop(1,\"rgb(255,215,235)\");\nctx.beginPath();ctx.moveTo(0,0);ctx.bezierCurveTo(len*.2,-wd*1.2,len*.7,-wd,len,0);ctx.bezierCurveTo(len*.7,wd,len*.2,wd*1.2,0,0);\nctx.shadowColor=\"rgba(255,140,200,.6)\";ctx.shadowBlur=18;ctx.fillStyle=g;ctx.fill();ctx.shadowBlur=0;\nctx.strokeStyle=\"rgba(255,235,245,.28)\";ctx.lineWidth=.9;\nfor(const q of[-.55,0,.55]){ctx.beginPath();ctx.moveTo(0,0);ctx.quadraticCurveTo(len*.5,q*wd*1.25,len,0);ctx.stroke()}\nctx.restore();\n}\n\nconst LV=[.43,.67,.6],HV=[.24,.37,.89];\nfunction shade(q,pal){\nconst u=q.u,v=q.v,av=Math.abs(v);let c;\nif(q.inn){c=mc(pal.d,pal.m,sm(0,.5,u));c=mc(c,pal.p,cl(sm(.55,1,av)*.75+sm(.65,1,u)*.45,0,1));c=mc(c,pal.d,Math.exp(-v*v*40)*.4*(1-u));c=mc(c,[205,232,120],sm(.3,0,u)*(1-av*.6)*.9)}\nelse{c=mc(pal.m,pal.p,.55+.35*sm(.5,1,u));c=mc(c,[140,190,105],sm(.32,0,u)*.85);c=mc(c,[210,238,175],Math.exp(-v*v*120)*.5)}\nconst n=q.n,d=Math.max(0,n[0]*LV[0]+n[1]*LV[1]+n[2]*LV[2]),f=.4+.72*d+(q.inn?.16*(1-u):0);\nconst rim=Math.pow(1-Math.abs(n[2]),2)*.3,sp=Math.pow(Math.max(0,n[0]*HV[0]+n[1]*HV[1]+n[2]*HV[2]),26)*.3*255;\nc=mc(c.map(x=>x*f),[255,225,245],rim);\nreturn`rgb(${Math.min(255,c[0]+sp)|0},${Math.min(255,c[1]+sp)|0},${Math.min(255,c[2]+sp)|0})`;\n}\n\nfunction lily(s,t){\nconst{L,m,cx,cy,cz,b}=s,pal=PAL[L.pal],R=14,C=8,items=[];\nconst W=(x,y,z)=>{const q=ap(m,x*L.s,y*L.s,z*L.s);return[q[0]+cx,q[1]+cy,q[2]+cz]};\nconst cpt=proj([cx,cy,cz]);\nctx.globalCompositeOperation=\"lighter\";glow(SP.pink,cpt[0],cpt[1],1.7*L.s*cpt[2],.3);ctx.globalCompositeOperation=\"source-over\";\nfor(let tier=0;tier\u003c2;tier++)for(let k=0;k\u003c3;k++){\nconst id=s.i*10+tier*3+k,th=TAU*k/3+tier*Math.PI/3+.05*Math.sin(t*.4+L.ph+k),ct=Math.cos(th),st=Math.sin(th);\nconst Wm=tier?.25:.34,len=tier?1.18:1.1,p0=mx(.22,.5,b)+.04*Math.sin(t*.9+id),p1=mx(1.25,2.55,b);\nlet cr=.04,cz2=0;const g=[];\nfor(let i=0;i\u003c=R;i++){\nconst u=i/R,ph=p0+(p1-p0)*Math.pow(u,1.35);\nif(i){cr+=Math.sin(ph)*len/R;cz2+=Math.cos(ph)*len/R}\nconst sp=Math.sin(ph),cp=Math.cos(ph),hw=Wm*2.7*Math.pow(u,.7)*Math.pow(1-u,.75)+.012;\nconst inn=ap(m,-ct*cp,-st*cp,sp),row=[];\nfor(let j=0;j\u003c=C;j++){\nconst v=-1+2*j/C,av=Math.abs(v);\nconst lift=hw*.4*v*v+.035*sm(.25,.9,u)*av*av*Math.sin(u*11+th*3+t*.6)*(tier?.6:1);\nconst x=ct*cr-st*v*hw-ct*cp*lift,y=st*cr+ct*v*hw-st*cp*lift,z=cz2+sp*lift;\nconst wp=W(x,y,z);row.push({p:wp,s:proj(wp),inn});}\ng.push(row);}\nfor(let i=0;i\u003cR;i++)for(let j=0;j\u003cC;j++){\nconst a=g[i][j],bb=g[i][j+1],c=g[i+1][j+1],d=g[i+1][j];\nconst e1=[c.p[0]-a.p[0],c.p[1]-a.p[1],c.p[2]-a.p[2]],e2=[d.p[0]-bb.p[0],d.p[1]-bb.p[1],d.p[2]-bb.p[2]];\nlet n=[e1[1]*e2[2]-e1[2]*e2[1],e1[2]*e2[0]-e1[0]*e2[2],e1[0]*e2[1]-e1[1]*e2[0]];\nconst nl=Math.hypot(...n)||1;n=n.map(x=>x/nl);if(n[2]\u003c0)n=n.map(x=>-x);\nconst iv=a.inn;items.push({z:(a.p[2]+bb.p[2]+c.p[2]+d.p[2])/4,q:[a.s,bb.s,c.s,d.s],n,u:(i+.5)/R,v:-1+(2*j+1)/C,inn:n[0]*iv[0]+n[1]*iv[1]+n[2]*iv[2]>0,id,i,j});\n}}\nitems.sort((a,b)=>a.z-b.z);\nfor(const it of items){\nconst col=shade(it,pal),q=it.q;\nctx.beginPath();ctx.moveTo(q[0][0],q[0][1]);ctx.lineTo(q[1][0],q[1][1]);ctx.lineTo(q[2][0],q[2][1]);ctx.lineTo(q[3][0],q[3][1]);ctx.closePath();\nctx.fillStyle=col;ctx.fill();ctx.strokeStyle=col;ctx.lineWidth=.8;ctx.stroke();\nif(it.inn&&it.u>.13&&it.u\u003c.68&&Math.abs(it.v)\u003c.85&&hash(it.id,it.i,it.j)\u003c.65){\nconst fx=.2+.6*hash(it.i,it.j,it.id+7),fy=.2+.6*hash(it.j,it.i,it.id+3);\nconst top=[mx(q[0][0],q[1][0],fx),mx(q[0][1],q[1][1],fx)],bot=[mx(q[3][0],q[2][0],fx),mx(q[3][1],q[2][1],fx)];\nconst x=mx(top[0],bot[0],fy),y=mx(top[1],bot[1],fy),r=Math.max(.7,.2*Math.hypot(q[2][0]-q[0][0],q[2][1]-q[0][1]));\nctx.fillStyle=`rgba(${pal.d[0]*.6|0},${pal.d[1]*.35|0},${pal.d[2]*.6|0},.8)`;ctx.beginPath();ctx.ellipse(x,y,r*1.2,r*.8,fx*3,0,TAU);ctx.fill();\nctx.fillStyle=\"rgba(255,210,235,.35)\";ctx.beginPath();ctx.arc(x-r*.35,y-r*.35,r*.3,0,TAU);ctx.fill();}\n}\n// stamens and pistil\nfor(let i=0;i\u003c6;i++){\nconst a=TAU*i/6+.3,pts=[];\nfor(let k=0;k\u003c=14;k++){const tt=k/14,r=.05+.5*Math.pow(tt,.9)*(.6+.4*b),z=.12+.55*tt-.32*tt*tt+.03*Math.sin(t+i);pts.push(proj(W(r*Math.cos(a),r*Math.sin(a),z)))}\nconst kk=pts[14][2];\nctx.beginPath();pts.forEach((p,k)=>k?ctx.lineTo(p[0],p[1]):ctx.moveTo(p[0],p[1]));\nctx.strokeStyle=\"rgba(232,240,205,.95)\";ctx.lineWidth=Math.max(1,kk*.013);ctx.stroke();\nconst e=pts[14],pr=pts[12],ang=Math.atan2(e[1]-pr[1],e[0]-pr[0]),al=kk*.075;\nctx.save();ctx.translate(e[0]-Math.cos(ang)*al*.3,e[1]-Math.sin(ang)*al*.3);ctx.rotate(ang+Math.PI/2*.35);\nctx.shadowColor=\"#ffb24c\";ctx.shadowBlur=9;ctx.fillStyle=\"rgb(128,50,26)\";ctx.beginPath();ctx.ellipse(0,0,al,al*.3,0,0,TAU);ctx.fill();\nctx.shadowBlur=0;ctx.strokeStyle=\"rgba(255,196,96,.85)\";ctx.lineWidth=1;ctx.stroke();ctx.restore();\n}\nconst pp=[];for(let k=0;k\u003c=14;k++){const tt=k/14;pp.push(proj(W(.2*tt*tt,.08*tt*tt,.1+.82*tt)))}\nctx.beginPath();pp.forEach((p,k)=>k?ctx.lineTo(p[0],p[1]):ctx.moveTo(p[0],p[1]));ctx.strokeStyle=\"rgb(215,235,190)\";ctx.lineWidth=Math.max(1.4,pp[14][2]*.016);ctx.stroke();\nconst tp=pp[14];ctx.fillStyle=\"rgb(238,225,180)\";for(let k=0;k\u003c3;k++){ctx.beginPath();ctx.arc(tp[0]+Math.cos(k*2.09)*tp[2]*.012,tp[1]+Math.sin(k*2.09)*tp[2]*.012,Math.max(1.6,tp[2]*.013),0,TAU);ctx.fill()}\n}\n\nfunction frame(now){\nconst t=(now-T0)/1000,fd=sm(0,1.8,t);\nptr.x+=(ptr.tx-ptr.x)*.04;ptr.y+=(ptr.ty-ptr.y)*.04;\nctx.globalAlpha=1;bg(t);ctx.globalAlpha=fd;\nconst S=LIL.map((L,i)=>state(L,i,t));\nS.forEach(s=>stemDraw(s,t));BUDS.forEach(B=>bud(S,B,t));\n[...S].sort((a,b)=>a.cz-b.cz).forEach(s=>lily(s,t));\nctx.globalAlpha=1;ctx.globalCompositeOperation=\"lighter\";\nfor(const f of flies){const p=.35+.65*Math.pow(Math.sin(t*f.sp*1.3+f.ph),2),x=(f.x+Math.sin(t*.2*f.sp+f.ph)*.04)*w,y=(((f.y-t*.01*f.sp)%1)+1)%1*h;glow(f.s,x,y,f.r*(.7+p*.5),p*.9*fd)}\nctx.globalCompositeOperation=\"source-over\";ctx.globalAlpha=1;\nconst v=ctx.createRadialGradient(w/2,h/2,Math.min(w,h)*.4,w/2,h/2,Math.max(w,h)*.75);v.addColorStop(0,\"rgba(2,1,6,0)\");v.addColorStop(1,\"rgba(2,1,6,.7)\");ctx.fillStyle=v;ctx.fillRect(0,0,w,h);\nrequestAnimationFrame(frame);\n}\nrequestAnimationFrame(frame);\n})();\n\u003c/script>\n\u003c/body>\n\u003c/html>\n"};
</script>
</body>
</html>
