---
name: quiz-slowek
description: Builds a clickable vocabulary quiz (multiple choice, typing and dictation) for any language, from the user's own word list or, if there is none, from a level and topic they choose.
---

# Vocabulary quiz for any language

Use this when the user asks for a vocabulary quiz, flashcards to click through or a word test ("quiz ze słówek", "test de vocabulaire", etc.). The result is one self-contained HTML page made from the template at the end of this file. You only fill in its CONFIG; never rewrite the page logic.

## 1. Find the word list

1. Look for the user's own base: a file attached to the chat or in the project (notes, .md, .txt, .csv, a table) that pairs words in the language being learned with their translations. Read the newest version.
2. If there is none, ask in one message: which language, which level (A1, A2…), and an optional topic. Then pick 50–70 common words for that level yourself and say that they are your selection.
3. Recognise any reasonable format: `word – translation`, `word = translation`, `word - translation`, Markdown tables, CSV, bold markup. Ignore headings, examples and grammar notes.
4. The side in the language being learned always comes first in each pair: `["la clé","klucz"]`.

## 2. Choose the words

- 50–70 pairs (all of them if the base is smaller; at least 12 are needed).
- If the base has sections by date or lesson, take about 30% from the newest ones. If it has a section of mistakes, take about 20% from words linked to them. The rest at random.
- If the user names a topic, take only that topic.
- Nouns keep their article if the language has articles (`la clé`, `der Tisch`, `el agua`). Add it if the base left it out and you are sure of it.
- Translations may hold alternatives after "/" or in brackets: `dłoń / ręka`, `kanapka (bagietka)`. Each is accepted. On the target side, "/" also separates accepted alternatives.

## 3. Fill in the template

Copy the template exactly and replace only these placeholders:

| Placeholder | What goes there |
|---|---|
| `__TITLE__` | Page title, e.g. "Quiz ze słówek – francuski" |
| `__SEARCH__` | 2–3 plain sentences describing the page (no personal data, no double quotes) |
| `__UILANG__` | Code of the user's own language, e.g. `pl` |
| `__C1__`, `__C2__`, `__C3__` | Header, accent and button colours, taken from the flag of a country of the language (e.g. French #002395 / #ed2939 / #1b3a8c; Spanish #c60b1e / #ffc400 / #1f4fa3; German #1a1a1a / #ffce00 / #dd0000; Italian #008c45 / #cd212a / #0b6b3a; English #012169 / #c8102e / #1f4fa3). Text on C1 and C3 is white, so keep them dark enough. |
| `__WORDS__` | JSON array of pairs `[["target","native"],…]` |
| `__CFG__` | JSON object described below |

`__CFG__` fields:

- `title` – heading with a short greeting in the target language, e.g. "Allons-y ! Quiz ze słówek".
- `subtitle` – e.g. "Francuski A1 · 15 pytań z Twojej bazy".
- `perRound` – questions per round, default 15.
- `keys` – buttons for the special characters of the target language that the user's keyboard may lack. French: é è ê à â ç ô û ù ï î ë œ '. Spanish: á é í ó ú ñ ü. German: ä ö ü ß. Italian: à è é ì ò ù. Portuguese: á â ã à ç é ê í ó ô õ ú. Empty array for English.
- `articles` – the articles to check on the typed answer, lowercase; one ending with an apostrophe attaches without a space. French: le la les l' un une. Spanish: el la los las un una. German: der die das ein eine. Italian: il lo la i gli le l' un uno una un'. Portuguese: o a os as um uma. Empty array for languages without articles.
- `speechLang` – BCP 47 code for reading words aloud with the browser's speech synthesis, e.g. `fr-FR`, `es-ES`, `pt-PT` / `pt-BR`, `de-DE`, `it-IT`, `en-GB`. Pick the variant the user learns. The speaker buttons hide themselves if the browser has no speech synthesis.
- `praise` – 5 short cheers in the target language ("Très bien !", "Bravo !").
- `ui` – every interface string, written in the USER'S language (not the target language). Keep the keys and the `{i}`, `{n}`, `{p}` slots:

```json
{"modePick":"Wybór odpowiedzi","modeType":"Wpisywanie","dirToNative":"Co znaczy po polsku?","dirToTarget":"Jak to będzie po francusku?","placeholder":"wpisz po francusku…","check":"Sprawdź","idk":"Nie wiem","next":"Dalej","seeResult":"Zobacz wynik","remember":"Nic nie szkodzi. Zapamiętaj:","wrong":"Niestety, nie tym razem.","empty":"Brak odpowiedzi.","accent":"Dobrze, ale uważaj na akcent.","noArticle":"Prawie: zabrakło rodzajnika.","wrongArticle":"Prawie: zły rodzajnik.","hintPick":"Skróty: klawisze 1–4 wybierają odpowiedź","hintType":"Pamiętaj o rodzajniku przy rzeczownikach · Enter: sprawdź","hintNext":"Enter: dalej","counter":"Pytanie {i}/{n}","points":"{p} pkt","pointsWord":"punktów","end100":"Parfait ! Bez błędu.","end80":"Très bien ! Świetny wynik.","end50":"Nieźle, ale warto powtórzyć.","end0":"Trzeba jeszcze popracować.","repeatWrong":"Powtórz błędne słowa","newRound":"Nowa runda","listen":"Posłuchaj wymowy","voice":"Głos:","modeDict":"Dyktando","dirDict":"Posłuchaj i wpisz po francusku","replay":"Odtwórz","slow":"Wolniej","placeholderDict":"wpisz, co słyszysz…","hintDict":"Shift+Enter: odtwórz ponownie · Enter: sprawdź","noVoice":"Brak głosu dla tego języka w systemie – pobierz go w ustawieniach systemu."}
```

For a language without articles, drop the article hint from `hintType`.

JSON goes into a script, so escape nothing beyond normal JSON; never put `</script>` in any string.

## 4. Deliver

- If an artifact or page tool is available, publish the page as a new artifact (or update the quiz you made earlier for the same language, replacing only the CONFIG block). Otherwise save it as an .html file and give it to the user.
- Reply in 2–3 sentences in the user's language: the link, how many words are in the pool and where they came from, and that both modes and the "don't know" button are there.

## 5. What the page does (for answering questions; already built into the template)

- Three modes: multiple choice (4 options, random direction), typing (always native → target, with special-character buttons; Enter submits) and dictation (the target word is read aloud but not shown; the user types it; "Play" and "Slower" buttons, Shift+Enter replays; the word and its translation are revealed after the answer). The dictation button hides itself when the browser has no speech synthesis.
- "Don't know" button in both modes: shows the answer, no point, word goes to review.
- Typing check: exact (ignoring case and punctuation) = point; differs only in accents = point + warning; missing or wrong article = "almost", no point, goes to review; else wrong.
- Speaker button reads the target-language word aloud: next to the word when it is shown in the target language, in the feedback after every answer (so it never gives away a typed answer), and next to each word in the review list. The page picks the best installed voice for the language (prefers premium/enhanced, avoids novelty voices) and shows a voice selector under the card; the choice is remembered. If speech sounds poor, tell the user to download a better voice for the language in their system settings (macOS: Accessibility → Spoken Content → System voice → Manage voices; Windows: Settings → Time & language → Speech).
- Dots show progress; keys 1–4 answer in choice mode; end screen shows the score ring, the words to review, "repeat wrong words" and "new round". State survives a page reload.

## Template

```html
<!DOCTYPE html>
<html lang="__UILANG__"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>__TITLE__</title>
<meta name="claude:search" content="__SEARCH__">
<link href="https://fonts.googleapis.com/css2?family=Rubik:wght@500;700;800&family=Inter:wght@400;600;700&display=swap" rel="stylesheet">
<style>
:root{color-scheme:light dark;--bg:light-dark(#fbf7f0,#14110f);--ink:light-dark(#1d1a17,#f5efe8);--soft:light-dark(#6b625a,#b9aea3);--card:light-dark(#fff,#221c18);--line:light-dark(#eadfce,#3d332c);--c1:__C1__;--c2:__C2__;--c3:__C3__;--ok:#1d8a4e;--bad:#d1293d;--warn:#c98a00}
:root[data-theme=light]{color-scheme:light}:root[data-theme=dark]{color-scheme:dark}
*{box-sizing:border-box;min-width:0}
body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.55 Inter,system-ui,sans-serif;overflow-x:clip}
header{position:relative;background:var(--c1);color:#fff;padding:26px 16px 70px;overflow:hidden}
header svg.tiles{position:absolute;inset:0;width:100%;height:100%;opacity:.18}
header .in{position:relative;max-width:720px;margin:0 auto;display:flex;align-items:center;gap:16px}
.sun{flex:none;width:64px;height:64px}
h1{font:800 38px/1.05 Rubik,sans-serif;margin:0}
header p{margin:4px 0 0;opacity:.92}
.stripe{height:12px;background:var(--c2)}
main{max-width:720px;margin:-56px auto 0;padding:0 16px 48px;position:relative}
.modes{display:grid;grid-template-columns:repeat(auto-fit,minmax(0,1fr));background:var(--card);border-radius:999px;padding:5px;box-shadow:0 6px 20px rgb(0 0 0/.12);margin-bottom:16px}
.modes button{border:0;border-radius:999px;min-height:46px;font:700 15px Inter,sans-serif;background:none;color:var(--soft);cursor:pointer}
.modes button[aria-pressed=true]{background:var(--c3);color:#fff}
.card{background:var(--card);border-radius:26px;box-shadow:0 14px 40px rgb(0 0 0/.14);overflow:hidden}
.top{display:flex;justify-content:space-between;align-items:center;gap:10px;padding:16px 22px 0;font-size:14px;color:var(--soft);flex-wrap:wrap}
.dots{display:flex;gap:5px;flex-wrap:wrap}
.dots i{width:12px;height:12px;border-radius:50%;background:var(--line)}
.dots i.now{background:var(--c2);transform:scale(1.25)}
.dots i.ok{background:var(--ok)}.dots i.bad{background:var(--bad)}.dots i.warn{background:var(--warn)}
.pts{font-weight:700;color:var(--ink)}
.face{text-align:center;padding:26px 22px 22px}
.dir{display:inline-block;font-size:13px;font-weight:700;color:var(--c3);background:light-dark(#e8eefb,#1c2a45);padding:4px 12px;border-radius:999px}
.word{font:800 clamp(34px,8vw,54px)/1.08 Rubik,sans-serif;margin:14px 0 6px;overflow-wrap:anywhere}
.flag{width:56px;height:6px;margin:0 auto;border-radius:3px;background:linear-gradient(90deg,var(--c1) 33%,var(--c2) 33% 66%,var(--c3) 66%)}
.body{padding:4px 22px 24px}
.opts{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:12px}
@media(max-width:520px){.opts{grid-template-columns:minmax(0,1fr)}}
button{font:600 17px Inter,sans-serif;color:var(--ink);cursor:pointer}
.opt{display:flex;align-items:center;gap:12px;min-height:60px;padding:10px 14px;border-radius:16px;border:2px solid var(--line);background:var(--card);text-align:left;transition:transform .12s,border-color .12s}
.opt b{flex:none;width:30px;height:30px;border-radius:9px;display:grid;place-items:center;background:var(--bg);font:700 14px Rubik,sans-serif;color:var(--soft)}
.opt:hover:not(:disabled){border-color:var(--c3);transform:translateY(-2px)}
.opt.ok{background:var(--ok);border-color:var(--ok);color:#fff}.opt.ok b{background:rgb(255 255 255/.25);color:#fff}
.opt.bad{background:var(--bad);border-color:var(--bad);color:#fff}.opt.bad b{background:rgb(255 255 255/.25);color:#fff}
.opt:disabled{cursor:default}.opt:disabled:not(.ok):not(.bad){opacity:.5}
button:focus-visible,input:focus-visible{outline:3px solid var(--c2);outline-offset:2px}
input{font:700 22px Inter,sans-serif;width:100%;min-height:60px;padding:10px 18px;border-radius:16px;border:2px solid var(--line);background:var(--bg);color:var(--ink);text-align:center}
input.ok{border-color:var(--ok)}input.bad{border-color:var(--bad)}input.warn{border-color:var(--warn)}
.keys{display:flex;justify-content:center;flex-wrap:wrap;gap:6px;margin:12px 0}
.keys button{min-width:44px;min-height:44px;border-radius:12px;border:2px solid var(--line);background:var(--card);font-weight:700}
.keys button:hover{border-color:var(--c3)}
.row{display:flex;gap:10px;flex-wrap:wrap;margin-top:14px}.row>*{flex:1 1 160px}
.go{min-height:54px;border-radius:16px;border:0;background:var(--c3);color:#fff;font-weight:700}
.go.red{background:var(--c1)}
.ghost{min-height:54px;border-radius:16px;border:2px solid var(--line);background:none;color:var(--soft);font-weight:700}
.ghost:hover{border-color:var(--soft)}
.fb{margin-top:16px;padding:14px 16px;border-radius:16px;font-weight:600;animation:pop .25s ease-out}
.fb.ok{background:light-dark(#e3f4ea,#163222);color:light-dark(#11633a,#8fe0b2)}
.fb.bad{background:light-dark(#fde6e8,#3a1a1e);color:light-dark(#a3182a,#ff9aa6)}
.fb.warn{background:light-dark(#fff3d1,#3a2f12);color:light-dark(#8a5d00,#ffd76a)}
.fbl{display:flex;justify-content:space-between;align-items:center;gap:10px}
.fb small{display:block;font-weight:400;margin-top:2px;opacity:.9}
@keyframes pop{from{transform:scale(.96);opacity:0}to{transform:none;opacity:1}}
.end{text-align:center;padding:30px 22px}
.ring{width:170px;height:170px;margin:0 auto 6px;display:block}
.end h2{font:800 28px/1.1 Rubik,sans-serif;margin:6px 0}
.rev{text-align:left;margin:18px 0 0;padding:0;list-style:none;display:grid;gap:8px}
.rev li{display:flex;justify-content:space-between;align-items:center;gap:10px;padding:10px 14px;border-radius:12px;background:var(--bg)}
.rev b{color:var(--c1)}
.say{display:inline-grid;place-items:center;width:44px;height:44px;border-radius:50%;border:2px solid var(--line);background:var(--card);color:var(--c3);vertical-align:middle;margin-left:8px;padding:0}
.say:hover{border-color:var(--c3)}.say svg{width:22px;height:22px}
.say.sm{width:36px;height:36px;margin:0 0 0 6px}.say.sm svg{width:18px;height:18px}
.wordrow{display:flex;align-items:center;justify-content:center;gap:4px;flex-wrap:wrap}
.hint select{font:14px Inter,sans-serif;min-height:36px;max-width:100%;border-radius:10px;border:1px solid var(--line);background:var(--card);color:var(--ink);padding:4px 8px}
.listen{display:flex;justify-content:center;gap:12px;flex-wrap:wrap;margin:16px 0 16px}
.big{display:inline-flex;align-items:center;gap:10px;min-height:64px;padding:0 26px;border-radius:999px;border:0;background:var(--c3);color:#fff;font-weight:700}
.big svg{width:28px;height:28px}
.slow{min-height:64px;padding:0 20px;border-radius:999px;border:2px solid var(--line);background:var(--card);font-weight:700;color:var(--soft)}
.reveal{font:800 clamp(28px,7vw,44px)/1.1 Rubik,sans-serif;margin:10px 0 0}
.hint{font-size:13px;color:var(--soft);text-align:center;margin-top:14px}
@media(prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important}}
</style></head><body>
<header>
<svg class="tiles" aria-hidden="true"><defs><pattern id="az" width="56" height="56" patternUnits="userSpaceOnUse"><g fill="none" stroke="#fff" stroke-width="2"><rect x="1" y="1" width="54" height="54"/><circle cx="28" cy="28" r="12"/><path d="M28 4v12M28 40v12M4 28h12M40 28h12"/><path d="M28 16l12 12-12 12-12-12z"/><circle cx="1" cy="1" r="8"/><circle cx="55" cy="1" r="8"/><circle cx="1" cy="55" r="8"/><circle cx="55" cy="55" r="8"/></g></pattern></defs><rect width="100%" height="100%" fill="url(#az)"/></svg>
<div class="in">
<svg class="sun" viewBox="0 0 64 64" aria-hidden="true"><g fill="var(--c2)"><circle cx="32" cy="32" r="13"/><g stroke="var(--c2)" stroke-width="4" stroke-linecap="round"><path d="M32 4v8M32 52v8M4 32h8M52 32h8M12 12l6 6M46 46l6 6M12 52l6-6M46 18l6-6"/></g></g></svg>
<div><h1 id="h1"></h1><p id="sub"></p></div></div>
</header>
<div class="stripe"></div>
<main>
<div class="modes"><button id="m-pick" aria-pressed="true"></button><button id="m-type" aria-pressed="false"></button><button id="m-dict" aria-pressed="false" hidden></button></div>
<div id="app" class="card"></div>
<p class="hint" id="hint"></p>
<p class="hint" id="vbox"></p>
</main>
<script>
{
/* ==== CONFIG: the only part to change ==== */
const CFG=__CFG__;
const W=__WORDS__;
/* ==== end CONFIG ==== */
const U=CFG.ui,N=CFG.perRound||15,app=document.getElementById('app'),hint=document.getElementById('hint'),esc=s=>String(s).replace(/[&<>"']/g,c=>'&#'+c.charCodeAt(0)+';');
const fmt=(t,o)=>t.replace(/\{(\w+)\}/g,(_,k)=>o[k]);
document.getElementById('h1').textContent=CFG.title;document.getElementById('sub').textContent=CFG.subtitle;
document.getElementById('m-pick').textContent=U.modePick;document.getElementById('m-type').textContent=U.modeType;document.getElementById('m-dict').textContent=U.modeDict||'';
const sh=a=>{a=a.slice();for(let i=a.length-1;i>0;i--){const j=Math.floor(Math.random()*(i+1));[a[i],a[j]]=[a[j],a[i]]}return a};
const ap=t=>t.replace(/[’`´]/g,"'");
const plain=t=>ap(t).toLowerCase().normalize('NFD').replace(/[\u0300-\u036f]/g,'').replace(/ł/g,'l').replace(/ß/g,'ss').replace(/œ/g,'oe').replace(/æ/g,'ae').replace(/[¿?¡!.,]/g,'').replace(/\s+/g,' ').trim();
const low=t=>ap(t).toLowerCase().replace(/[¿?¡!.,]/g,'').replace(/\s+/g,' ').trim();
const reEsc=x=>x.replace(/[.*+?^${}()|[\]\\]/g,'\\$&');
const ART=(CFG.articles||[]).length?new RegExp('^(?:'+CFG.articles.map(x=>x.endsWith("'")?reEsc(x):reEsc(x)+' ').join('|')+')'):null;
const strip=t=>ART?t.replace(ART,''):t;
const TTS='speechSynthesis' in window&&CFG.speechLang;
const SPK='<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M11 5 6 9H3v6h3l5 4z"/><path d="M15.5 8.5a5 5 0 0 1 0 7M18.5 5.5a9 9 0 0 1 0 13"/></svg>';
const sayBtn=(t,sm)=>TTS?`<button type="button" class="say${sm?' sm':''}" data-say="${esc(t)}" aria-label="${esc(U.listen)}" title="${esc(U.listen)}">${SPK}</button>`:'';
function voices(){const L=CFG.speechLang.toLowerCase(),b=L.split('-')[0];return speechSynthesis.getVoices().filter(x=>x.lang.toLowerCase().replace('_','-').startsWith(b)).map(v=>{const n=v.name.toLowerCase(),l=v.lang.toLowerCase().replace('_','-');let sc=(l===L?50:0)+(/premium/.test(n)?40:/enhanced|neural|natural|siri/.test(n)?30:/google/.test(n)?20:0)-(/compact|eloquence|bad news|bells|whisper|zarvox|grandma|grandpa|rocko|shelley|flo|reed|sandy/.test(n)?60:0)+(v.localService?0:5);return{v,sc}}).sort((a,c)=>c.sc-a.sc).map(x=>x.v)}
let VK='quizVoice:'+CFG.speechLang;
function voice(){const vs=voices();let want=null;try{want=localStorage.getItem(VK)}catch(e){}return vs.find(v=>v.name===want)||vs[0]}
function voiceUI(){const box=document.getElementById('vbox');if(!box||!TTS)return;const vs=voices();if(!vs.length){box.innerHTML=esc(U.noVoice);return}
  const cur=voice();box.innerHTML=`<label for="vsel">${esc(U.voice)}</label> <select id="vsel">${vs.map(v=>`<option${cur&&v.name===cur.name?' selected':''}>${esc(v.name)}</option>`).join('')}</select>`;
  document.getElementById('vsel').addEventListener('change',e=>{try{localStorage.setItem(VK,e.target.value)}catch(_){}say(S&&S.qs[S.i]?S.qs[S.i].pair[0]:W[0][0])})}
function say(t,r){if(!TTS)return;try{speechSynthesis.cancel();const u=new SpeechSynthesisUtterance(t);u.lang=CFG.speechLang;const v=voice();if(v)u.voice=v;u.rate=r||CFG.speechRate||.85;speechSynthesis.speak(u)}catch(e){}}
if(TTS){document.getElementById('m-dict').hidden=!U.modeDict;speechSynthesis.getVoices();speechSynthesis.addEventListener?.('voiceschanged',voiceUI);setTimeout(voiceUI,300)}
document.addEventListener('click',e=>{const b=e.target.closest('[data-say]');if(b){e.preventDefault();say(b.dataset.say)}});
let S,mode='pick';
function q1(w){const fwd=mode!=='pick'?false:Math.random()<.5,k=fwd?1:0,o=sh(W.filter(x=>x!==w)).slice(0,3);
  return{q:fwd?w[0]:w[1],toNative:fwd,dir:mode==='dict'?U.dirDict:fwd?U.dirToNative:U.dirToTarget,a:w[k],opts:sh([w,...o]).map(x=>x[k]),pair:w}}
function start(pool){S={mode,qs:sh(pool||W).slice(0,pool?999:N).map(q1),i:0,score:0,wrong:[],hist:[],picked:null,res:null,typed:''};draw()}
function check(q,t){
  if(!t.trim())return{k:'bad',m:U.empty};
  if(q.toNative){const alts=q.a.split(/[(),\/]/).map(x=>plain(x)).filter(Boolean);
    return alts.includes(plain(t))||plain(q.a)===plain(t)?{k:'ok'}:{k:'bad'}}
  const alts=q.a.split('/').map(low).filter(Boolean),u=low(t);
  for(const a of alts){
    if(u===a)return{k:'ok'};
    if(plain(u)===plain(a))return{k:'warn',pt:1,m:U.accent};
    if(ART&&ART.test(a)){
      if(plain(u)===plain(strip(a)))return{k:'warn',pt:0,m:U.noArticle};
      if(ART.test(u)&&plain(strip(u))===plain(strip(a)))return{k:'warn',pt:0,m:U.wrongArticle};
    }
  }
  return{k:'bad'};
}
function record(k,q){S.hist[S.i]=k;if(k!=='ok')S.wrong.push(q.pair)}
function dots(){return S.qs.length>30?'':`<div class="dots">${S.qs.map((_,n)=>`<i class="${S.hist[n]||(n===S.i?'now':'')}"></i>`).join('')}</div>`}
function draw(){
  S.hist=S.hist||[];
  const {qs,i}=S;
  if(i>=qs.length)return end();
  const q=qs[i],p=S.picked,r=S.res,done=S.mode==='pick'?p!==null:r!==null,P=CFG.praise;
  let body,fb='';
  if(S.mode==='pick'){
    body=`<div class="opts">${q.opts.map((o,n)=>`<button class="opt ${!done?'':o===q.a?'ok':n===p?'bad':''}" data-n="${n}" ${done?'disabled':''}><b>${n+1}</b><span>${esc(o)}</span></button>`).join('')}</div>
    ${done?'':`<div class="row"><button class="ghost" id="idk">${U.idk}</button></div>`}`;
    if(done){const right=q.opts[p]===q.a;fb=p===-1?['bad',U.remember]:right?['ok',P[i%P.length]]:['bad',U.wrong];}
    hint.textContent=done?U.hintNext:U.hintPick;
  }else{
    body=`<form id="f"><input id="ans" autocomplete="off" autocapitalize="off" spellcheck="false" placeholder="${esc(S.mode==='dict'?U.placeholderDict||U.placeholder:U.placeholder)}" value="${esc(S.typed)}" class="${r?r.k:''}" ${done?'disabled':''}>
    ${done?'':`${(CFG.keys||[]).length?`<div class="keys">${CFG.keys.map(c=>`<button type="button" data-c="${esc(c)}">${esc(c)}</button>`).join('')}</div>`:''}
    <div class="row"><button class="go" type="submit">${U.check}</button><button type="button" class="ghost" id="idk">${U.idk}</button></div>`}</form>`;
    if(done)fb=r.k==='ok'?['ok',P[i%P.length]]:r.k==='warn'?['warn',r.m]:['bad',r.idk?U.remember:(r.m||U.wrong)];
    hint.textContent=done?U.hintNext:S.mode==='dict'?U.hintDict:U.hintType;
  }
  const fbHtml=done?`<div class="fb ${fb[0]}"><div class="fbl"><span>${esc(fb[1])}${fb[0]==='ok'?'':`<small>${esc(q.pair[0])} – ${esc(q.pair[1])}</small>`}</span>${sayBtn(q.pair[0],1)}</div></div>
    <div class="row"><button class="go red" id="nx">${i+1<qs.length?U.next:U.seeResult}</button></div>`:'';
  app.innerHTML=`<div class="top">${dots()}<span>${fmt(U.counter,{i:i+1,n:qs.length})} · <span class="pts">${fmt(U.points,{p:S.score})}</span></span></div>
  <div class="face"><span class="dir">${esc(q.dir)}</span>${S.mode==='dict'?`<div class="listen"><button type="button" class="big" id="play">${SPK}${esc(U.replay)}</button><button type="button" class="slow" id="slow">${esc(U.slow)}</button></div>${done?`<div class="reveal">${esc(q.pair[0])}</div><div class="dir" style="background:none">${esc(q.pair[1])}</div>`:''}`:`<div class="wordrow"><div class="word">${esc(q.q)}</div>${q.toNative?sayBtn(q.q):''}</div>`}<div class="flag"></div></div>
  <div class="body">${body}${fbHtml}</div>`;
  const pl=document.getElementById('play'),sl=document.getElementById('slow');
  if(pl)pl.addEventListener('click',()=>{say(q.pair[0]);const a=document.getElementById('ans');if(a&&!a.disabled)a.focus()});
  if(sl)sl.addEventListener('click',()=>{say(q.pair[0],.55);const a=document.getElementById('ans');if(a&&!a.disabled)a.focus()});
  if(S.mode==='dict'&&!done)say(q.pair[0]);
  app.querySelectorAll('.opt').forEach(b=>b.addEventListener('click',()=>pick(+b.dataset.n)));
  const inp=document.getElementById('ans'),f=document.getElementById('f');
  if(inp){inp.addEventListener('input',()=>S.typed=inp.value);if(!done)inp.focus();}
  app.querySelectorAll('[data-c]').forEach(b=>b.addEventListener('click',()=>{const a=inp.selectionStart??inp.value.length,z=inp.selectionEnd??a,c=b.dataset.c;inp.value=inp.value.slice(0,a)+c+inp.value.slice(z);S.typed=inp.value;inp.focus();inp.setSelectionRange(a+c.length,a+c.length)}));
  if(f)f.addEventListener('submit',e=>{e.preventDefault();if(done)return;S.res=check(q,inp.value);if(S.res.k==='ok'||(S.res.k==='warn'&&S.res.pt))S.score++;record(S.res.k,q);draw();focusNext()});
  const idk=document.getElementById('idk');
  if(idk)idk.addEventListener('click',()=>{if(S.mode==='pick')S.picked=-1;else S.res={k:'bad',idk:1};record('bad',q);draw();focusNext()});
  const nx=document.getElementById('nx');if(nx)nx.addEventListener('click',next);
}
function focusNext(){const n=document.getElementById('nx');if(n)n.focus()}
function pick(n){const q=S.qs[S.i];if(S.picked!==null)return;S.picked=n;const ok=q.opts[n]===q.a;if(ok)S.score++;record(ok?'ok':'bad',q);draw();focusNext()}
function next(){S.i++;S.picked=null;S.res=null;S.typed='';draw()}
function end(){
  hint.textContent='';
  const t=S.qs.length,s=S.score,pc=t?s/t:0,msg=s===t?U.end100:pc>=.8?U.end80:pc>=.5?U.end50:U.end0;
  const C=2*Math.PI*70,col=pc>=.8?'var(--ok)':pc>=.5?'var(--warn)':'var(--bad)';
  app.innerHTML=`<div class="end">
  <svg class="ring" viewBox="0 0 170 170"><circle cx="85" cy="85" r="70" fill="none" stroke="var(--line)" stroke-width="14"/><circle cx="85" cy="85" r="70" fill="none" stroke="${col}" stroke-width="14" stroke-linecap="round" stroke-dasharray="${C*pc} ${C}" transform="rotate(-90 85 85)"/><text x="85" y="82" text-anchor="middle" font-family="Rubik" font-weight="800" font-size="40" fill="currentColor">${s}/${t}</text><text x="85" y="108" text-anchor="middle" font-size="14" fill="currentColor" opacity=".6">${esc(U.pointsWord)}</text></svg>
  <h2>${esc(msg)}</h2>
  ${S.wrong.length?`<ul class="rev">${S.wrong.map(w=>`<li><span><b>${esc(w[0])}</b>${sayBtn(w[0],1)}</span><span>${esc(w[1])}</span></li>`).join('')}</ul>`:''}
  <div class="row">${S.wrong.length?`<button class="go red" id="rw">${U.repeatWrong}</button>`:''}<button class="go" id="nw">${U.newRound}</button></div></div>`;
  const rw=document.getElementById('rw');if(rw)rw.addEventListener('click',()=>start(S.wrong.slice()));
  document.getElementById('nw').addEventListener('click',()=>start());
}
function setMode(m){mode=m;for(const k of['pick','type','dict'])document.getElementById('m-'+k).setAttribute('aria-pressed',m===k);}
document.getElementById('m-pick').addEventListener('click',()=>{setMode('pick');start()});
document.getElementById('m-type').addEventListener('click',()=>{setMode('type');start()});
document.getElementById('m-dict').addEventListener('click',()=>{setMode('dict');start()});
addEventListener('keydown',e=>{
  if(S&&S.mode==='dict'&&e.key==='Enter'&&e.shiftKey&&S.i<S.qs.length){e.preventDefault();say(S.qs[S.i].pair[0]);return}
  if(!S||e.target.tagName==='INPUT'&&!e.target.disabled)return;
  if(S.mode==='pick'&&S.picked===null&&/^[1-4]$/.test(e.key)&&S.i<S.qs.length){pick(+e.key-1);e.preventDefault()}
});
const h=window.claude?.hot;
h?.snapshot(()=>S);
const boot=d=>{if(d&&d.qs&&d.qs.length&&'toNative' in d.qs[0]){S=d;setMode(d.mode||'pick');draw()}else start()};
h?.ready?h.ready(boot):boot(h?.data);
}
</script></body></html>
```
