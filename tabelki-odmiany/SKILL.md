---
name: tabelki-odmiany
description: Builds an interactive verb conjugation drill (fill-in tables checked cell by cell) for any language and tense, from the user's own notes or a level they choose.
---

# Conjugation tables for any language

Use this when the user asks for conjugation tables to fill in, a verb conjugation drill or checker ("tabelki odmiany", "ćwiczenia z odmiany czasowników", "conjugation practice"). The result is one self-contained HTML page made from the template at the end of this file. You fill in only `__CFG__`, `__VERBS__` and the few placeholders in the head; never rewrite the page logic.

## 1. Find the verbs

1. Look for the user's own base: a file attached to the chat or in the project with words, conjugation tables or lesson notes in the language being learned. Read the newest version.
2. Take the verbs it contains: first the ones with full conjugation tables, then plain verbs from word lists. If it has a section of mistakes, include the verbs linked to them.
3. If there is no base, ask in one message: which language, which level, which tense. Then pick 15–25 common verbs for that level yourself and say that they are your selection.
4. Aim for 15–30 verbs. Mix regular verbs of each pattern with the irregular ones. One page = one tense. If the user does not name a tense, use the present.
5. Write every form yourself from your own knowledge, carefully: the base may only list the infinitive. Check each form twice; a wrong answer key is the worst possible bug here. Where the base has its own table for a verb, it must agree with yours; if it doesn't, trust standard grammar and tell the user.

## 2. Fill in the template

| Placeholder | What goes there |
|---|---|
| `__TITLE__` | Page title, e.g. "Tabelki odmiany – francuski" |
| `__SEARCH__` | 2–3 plain sentences describing the page (no personal data, no double quotes) |
| `__UILANG__` | Code of the user's own language, e.g. `pl` |
| `__C1__`, `__C2__`, `__C3__` | Header, accent and button colours from a flag of the language (French #002395 / #ed2939 / #1b3a8c; Spanish #c60b1e / #ffc400 / #1f4fa3; German #1a1a1a / #ffce00 / #dd0000; Italian #008c45 / #cd212a / #0b6b3a; Portuguese #006600 / #ffcc00 / #0b5d1e; English #012169 / #c8102e / #1f4fa3). Text on C1 and C3 is white, so keep them dark. |
| `__CFG__` | JSON object described below |
| `__VERBS__` | JSON array described below |

### `__VERBS__`

One array per verb: `[infinitive, meaning, group, forms, nativeForms, tip?]`

- `meaning` – translation of the infinitive in the user's language.
- `group` – a key from `CFG.groups` (e.g. `"ar"`, `"ie"`, `"irr"`).
- `forms` – the forms in the order of `CFG.persons`, separated by `|`, WITHOUT the pronoun: `"hablo|hablas|habla|hablamos|habláis|hablan"`. Accepted alternatives inside one cell are separated by `/`, only for real variants (e.g. Spanish `"vos hablás/tú hablas"` style dialect pairs if the user learns both). For compound tenses write the whole verb part: `"he comido|has comido|…"`.
- `nativeForms` – the matching forms in the user's language, `|`-separated, shown after each answer (`"mówię|mówisz|…"`). Use `""` to skip.
- `tip` (optional) – one or two sentences in the user's language about what is special in this verb, with the key forms in `<b>…</b>`. If left out, the group's tip is shown. Give one for every irregular verb.

### `__CFG__`

- `title` – heading with a short greeting in the target language, e.g. "¡Conjuga!", "Allons-y ! Odmiana".
- `subtitle` – e.g. "Francuski A1 · présent".
- `tenseLabel` – the tense in the user's language, with its native name: "Czas teraźniejszy (présent)".
- `speechLang` – BCP 47 code for reading forms aloud (`es-ES`, `fr-FR`, `de-DE`, `it-IT`, `pt-PT`/`pt-BR`, `en-GB`).
- `speakWithPronoun` – default true: the speaker reads "pronoun + form". Set false where joining is not a simple space (French `je`/`j'`).
- `storageKey` (optional) – the key results are kept under in the browser. Leave it out on a new page. When rebuilding a page that already exists, keep its old key so results survive.
- `keys` – special-character buttons: Spanish á é í ó ú ñ; French é è ê à â ç ô û ï î; German ä ö ü ß; Italian à è é ì ò ù; Portuguese á â ã à ç é ê í ó ô õ ú. Empty for English.
- `persons` – one `[label, smallLabel]` per row, in order. Spanish: `[["yo",""],["tú",""],["él / ella","usted"],["nosotros","nosotras"],["vosotros","vosotras"],["ellos / ellas","ustedes"]]`. French: `[["je / j'",""],["tu",""],["il / elle","on"],["nous",""],["vous",""],["ils / elles",""]]`. German: `[["ich",""],["du",""],["er / sie / es",""],["wir",""],["ihr",""],["sie / Sie",""]]`. Every word in these labels is stripped from the start of a typed answer, so "yo tengo" and "tengo" both count.
- `pronouns` – extra words to strip, e.g. unaccented spellings (`["tu","el"]` for Spanish). An entry ending in an apostrophe attaches without a space (`j'`).
- `groups` – `{key:{label, regular, tip}}`. `label` is short ("regularny -ar", "e → ie", "nieregularny"); `regular: true` puts the group under the "Regular" filter (filters hide themselves if all verbs are one kind); `tip` gives the endings or the rule in the user's language, endings in `<b>…</b>`. HTML is allowed only in tips; never put `</script>` anywhere.
- `praise` – 5 short cheers in the target language.
- `ui` – every interface string in the USER'S language. Keep the keys and the `{n}` `{t}` slots:

```json
{"chooseVerb":"Wybierz czasownik","random":"Losuj","fAll":"Wszystkie","fReg":"Regularne","fIrr":"Nieregularne","fRev":"Do powtórki","hint":"Enter sprawdza kratkę i przechodzi do następnej. Akcent pominięty = żółta uwaga, nie błąd.","ok":"Dobrze","accent":"Prawie! Brakuje akcentu:","correct":"Poprawnie:","answer":"Odpowiedź:","showOne":"Pokaż odpowiedź","checkAll":"Sprawdź wszystko","showAll":"Pokaż odpowiedzi","ruleHint":"Podpowiedź z reguły","next":"Następny losowy","again":"Jeszcze raz ten","allPerfect":"Cała tabelka bezbłędnie.","onlyAccents":"Dobrze! Popraw tylko akcenty.","score":"Wynik: {n}/{t}. Czasownik trafia do powtórki.","sumOk":"{n} dobrze","sumWarn":"{n} bez akcentu","sumBad":"{n} błędnie","sumShow":"{n} podejrzane","nothingTitle":"Nic do powtórki","nothingText":"Wszystkie czasowniki z błędami już poprawione. Wybierz inny filtr.","noneInFilter":"Brak czasowników w tym filtrze","done":"Przerobione: {n}/{t}","mastered":"Opanowane: {n}","review":"Do powtórki: {n}","reset":"Wyzeruj wyniki","listen":"Posłuchaj","voice":"Głos:","noVoice":"Brak głosu dla tego języka w systemie – pobierz go w ustawieniach systemu."}
```

For Spanish write `accent` as "Prawie! Brakuje akcentu albo ñ:"; for German "Prawie! Brakuje umlautu:".

## 3. Deliver

- If an artifact or page tool is available, publish the page as a new artifact (or, for a page you made earlier for the same language and tense, replace only the CONFIG block and republish it). Otherwise save it as an .html file and give it to the user.
- Reply in 2–3 sentences in the user's language: the link, how many verbs and which tense, where the verbs came from.
- To add a tense later, make a second page; to add verbs, append to `__VERBS__`.

## 4. What the page does (for answering questions; already built in)

- Verb picker grouped by pattern, with ✓ (last attempt perfect) and • (last attempt had errors), and a "Random" button that favours new verbs and verbs with errors.
- Filters: all, regular, irregular, to review (verbs whose last attempt had an error).
- Each cell is checked on Enter and the cursor moves on; "Check all" checks every cell. Exact match (ignoring case, punctuation and a leading pronoun) = correct; differs only in accents, ñ or umlauts = yellow "almost" note, still counted as done; else red with the correct form. Editing a wrong cell clears its mark so it can be retried.
- Eye button shows one answer; "Show answers" fills the rest. Shown answers count as errors.
- After each cell: the native translation and a speaker button. When the table is full: a summary, the rule tip, "Next random" and "Again".
- Results stay in this browser (localStorage), with a reset link. Speech uses the best installed voice and offers a voice selector.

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
.sets{margin-top:-6px}.sets button{min-height:40px;font-size:14px}
.card{background:var(--card);border-radius:26px;box-shadow:0 14px 40px rgb(0 0 0/.14);overflow:hidden}
.face{text-align:center;padding:26px 22px 22px}
.dir{display:inline-block;font-size:13px;font-weight:700;color:var(--c3);background:light-dark(#e8eefb,#1c2a45);padding:4px 12px;border-radius:999px}
.word{font:800 clamp(34px,8vw,54px)/1.08 Rubik,sans-serif;margin:14px 0 6px;overflow-wrap:anywhere}
.flag{width:56px;height:6px;margin:0 auto;border-radius:3px;background:linear-gradient(90deg,var(--c1) 33%,var(--c2) 33% 66%,var(--c3) 66%)}
.body{padding:4px 22px 24px}
button{font:600 17px Inter,sans-serif;color:var(--ink);cursor:pointer}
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
.fb small{display:block;font-weight:400;margin-top:2px;opacity:.9}
@keyframes pop{from{transform:scale(.96);opacity:0}to{transform:none;opacity:1}}
.end{text-align:center;padding:30px 22px}
.end h2{font:800 28px/1.1 Rubik,sans-serif;margin:6px 0}
.say{display:inline-grid;place-items:center;width:44px;height:44px;border-radius:50%;border:2px solid var(--line);background:var(--card);color:var(--c3);vertical-align:middle;margin-left:8px;padding:0}
.say:hover{border-color:var(--c3)}.say svg{width:22px;height:22px}
.say.sm{width:36px;height:36px;margin:0 0 0 6px}.say.sm svg{width:18px;height:18px}
.wordrow{display:flex;align-items:center;justify-content:center;gap:4px;flex-wrap:wrap}
.hint select{font:14px Inter,sans-serif;min-height:36px;max-width:100%;border-radius:10px;border:1px solid var(--line);background:var(--card);color:var(--ink);padding:4px 8px}
.hint{font-size:13px;color:var(--soft);text-align:center;margin-top:14px}
@media(prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important}}
.pick{display:flex;gap:10px;flex-wrap:wrap;align-items:center;background:var(--card);border-radius:22px;padding:10px;box-shadow:0 6px 20px rgb(0 0 0/.12);margin-bottom:12px}
.pick select{flex:1 1 200px;font:600 16px Inter,sans-serif;min-height:46px;border-radius:14px;border:2px solid var(--line);background:var(--bg);color:var(--ink);padding:6px 12px}
.pick button{flex:0 0 auto;min-height:46px;padding:0 20px;border-radius:999px;border:0;background:var(--c1);color:#fff;font-weight:700;font-size:15px}
.tag{display:inline-block;font-size:13px;font-weight:700;color:var(--c1);background:light-dark(#fde6e8,#3a1a1e);padding:4px 12px;border-radius:999px;margin-left:6px}
.mean{color:var(--soft);font-weight:600;margin:0 0 10px}
.tbl{display:grid;gap:8px}
.r{display:grid;grid-template-columns:minmax(0,9.5em) minmax(0,1fr) 44px;gap:8px;align-items:center}
.r .p{font-weight:700;color:var(--soft);font-size:15px;line-height:1.2}
.r .p small{display:block;font-weight:400;font-size:13px}
.r input{font-size:19px;min-height:52px;text-align:left;padding:8px 14px}
.eye{width:44px;height:44px;border-radius:12px;border:2px solid var(--line);background:var(--card);color:var(--soft);padding:0;display:grid;place-items:center}
.eye:hover{border-color:var(--c3);color:var(--c3)}.eye svg{width:20px;height:20px}
.msg{grid-column:2/4;font-size:14px;font-weight:600;margin-top:-4px;display:flex;align-items:center;gap:6px;flex-wrap:wrap}
.msg.ok{color:light-dark(#11633a,#8fe0b2)}.msg.bad{color:light-dark(#a3182a,#ff9aa6)}.msg.warn{color:light-dark(#8a5d00,#ffd76a)}.msg.show{color:var(--c3)}
.msg .pl{font-weight:400;color:var(--soft)}
input.show{border-color:var(--c3)}
@media(max-width:520px){.r{grid-template-columns:minmax(0,1fr) 44px}.r .p{grid-column:1/3}.msg{grid-column:1/3}}
.tip{margin-top:14px;padding:12px 16px;border-radius:16px;background:light-dark(#e8eefb,#1c2a45);font-size:15px}
.tip b{color:var(--c3)}
.stat{display:flex;gap:8px;flex-wrap:wrap;justify-content:center;margin-top:16px}
.stat span{font-size:13px;padding:4px 10px;border-radius:999px;background:var(--card);border:1px solid var(--line);color:var(--soft)}
.stat span.ok{border-color:var(--ok);color:var(--ok)}.stat span.bad{border-color:var(--bad);color:var(--bad)}
</style></head><body>
<header>
<svg class="tiles" aria-hidden="true"><defs><pattern id="az" width="56" height="56" patternUnits="userSpaceOnUse"><g fill="none" stroke="#fff" stroke-width="2"><rect x="1" y="1" width="54" height="54"/><circle cx="28" cy="28" r="12"/><path d="M28 4v12M28 40v12M4 28h12M40 28h12"/><path d="M28 16l12 12-12 12-12-12z"/><circle cx="1" cy="1" r="8"/><circle cx="55" cy="1" r="8"/><circle cx="1" cy="55" r="8"/><circle cx="55" cy="55" r="8"/></g></pattern></defs><rect width="100%" height="100%" fill="url(#az)"/></svg>
<div class="in">
<svg class="sun" viewBox="0 0 64 64" aria-hidden="true"><g fill="var(--c2)"><circle cx="32" cy="32" r="13"/><g stroke="var(--c2)" stroke-width="4" stroke-linecap="round"><path d="M32 4v8M32 52v8M4 32h8M52 32h8M12 12l6 6M46 46l6 6M12 52l6-6M46 18l6-6"/></g></g></svg>
<div><h1 id="h1"></h1><p id="sub"></p></div></div>
</header>
<div class="stripe"></div>
<main>
<div class="pick"><select id="verb"></select><button id="rnd" type="button"></button></div>
<div class="modes sets"><button id="f-all" aria-pressed="true"></button><button id="f-reg" aria-pressed="false"></button><button id="f-irr" aria-pressed="false"></button><button id="f-rev" aria-pressed="false"></button></div>
<div id="app" class="card"></div>
<div class="stat" id="stat"></div>
<p class="hint" id="hint"></p>
<p class="hint" id="vbox"></p>
</main>
<script>
{
/* ==== CONFIG: the only part to change ==== */
const CFG=__CFG__;
const VERBS=__VERBS__;
/* ==== end CONFIG ==== */
const U=CFG.ui,P=CFG.persons,NP=P.length,G=CFG.groups,KEYS=CFG.keys||[];
const V=VERBS.map(([inf,mean,g,f,pl,tip])=>({inf,mean,g,f:f.split('|').map(x=>x.trim()),pl:(pl||'').split('|').map(x=>x.trim()),tip:tip||(G[g]&&G[g].tip)||''}));
const isReg=v=>!!(G[v.g]&&G[v.g].regular);
const $=i=>document.getElementById(i),app=$('app'),sel=$('verb'),statEl=$('stat');
const esc=s=>String(s).replace(/[&<>"']/g,c=>'&#'+c.charCodeAt(0)+';');
const fmt=(t,o)=>String(t).replace(/\{(\w+)\}/g,(_,k)=>o[k]);
const ap=t=>t.replace(/[’`´]/g,"'");
const low=t=>ap(t).toLowerCase().replace(/[¿?¡!.,;:]/g,'').replace(/\s+/g,' ').trim();
const plain=t=>low(t).normalize('NFD').replace(/[\u0300-\u036f]/g,'').replace(/ß/g,'ss');
const reEsc=x=>x.replace(/[.*+?^${}()|[\]\\]/g,'\\$&');
const pw=[...new Set(P.flatMap(p=>p.join(' ').split(/[\s\/,]+/)).concat(CFG.pronouns||[]).map(x=>low(x)).filter(Boolean))].sort((a,b)=>b.length-a.length);
const PRON=pw.length?new RegExp('^(?:'+pw.map(x=>x.endsWith("'")?reEsc(x):reEsc(x)+' ').join('|')+')'):null;
const EYE='<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M2 12s3.5-7 10-7 10 7 10 7-3.5 7-10 7S2 12 2 12z"/><circle cx="12" cy="12" r="3"/></svg>';
const SPK='<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M11 5 6 9H3v6h3l5 4z"/><path d="M15.5 8.5a5 5 0 0 1 0 7M18.5 5.5a9 9 0 0 1 0 13"/></svg>';
$('h1').textContent=CFG.title;$('sub').textContent=CFG.subtitle;$('rnd').textContent=U.random;sel.setAttribute('aria-label',U.chooseVerb);
$('f-all').textContent=U.fAll;$('f-reg').textContent=U.fReg;$('f-irr').textContent=U.fIrr;$('f-rev').textContent=U.fRev;$('hint').textContent=U.hint;
if(!V.some(isReg)||V.every(isReg)){$('f-reg').hidden=true;$('f-irr').hidden=true}

/* results: {inf:{ok:n,err:n,last:'ok'|'err'}} kept in this browser */
const SK=CFG.storageKey||('odmiana:'+CFG.speechLang+':'+CFG.tenseLabel);let R={};try{R=JSON.parse(localStorage.getItem(SK)||'{}')}catch(e){}
const saveR=()=>{try{localStorage.setItem(SK,JSON.stringify(R))}catch(e){}};

/* speech */
const TTS='speechSynthesis' in window&&CFG.speechLang,VK='quizVoice:'+CFG.speechLang;
function voices(){const L=CFG.speechLang.toLowerCase(),b=L.split('-')[0];return speechSynthesis.getVoices().filter(x=>x.lang.toLowerCase().replace('_','-').startsWith(b)).map(v=>{const n=v.name.toLowerCase(),l=v.lang.toLowerCase().replace('_','-');return{v,sc:(l===L?50:0)+(/premium/.test(n)?40:/enhanced|neural|natural|siri/.test(n)?30:/google/.test(n)?20:0)-(/compact|eloquence|bad news|bells|whisper|zarvox|grandma|grandpa|rocko|shelley|flo|reed|sandy/.test(n)?60:0)+(v.localService?0:5)}}).sort((a,c)=>c.sc-a.sc).map(x=>x.v)}
function voice(){const vs=voices();let w=null;try{w=localStorage.getItem(VK)}catch(e){}return vs.find(v=>v.name===w)||vs[0]}
function say(t){if(!TTS)return;try{speechSynthesis.cancel();const u=new SpeechSynthesisUtterance(t);u.lang=CFG.speechLang;const v=voice();if(v)u.voice=v;u.rate=CFG.speechRate||.85;speechSynthesis.speak(u)}catch(e){}}
const sayBtn=t=>TTS?`<button type="button" class="say sm" data-say="${esc(t)}" aria-label="${esc(U.listen)}" title="${esc(U.listen)}">${SPK}</button>`:'';
const spoken=i=>{const a=S.v.f[i].split('/')[0].trim();return CFG.speakWithPronoun===false?a:(P[i][0].split(/\s*\/\s*/)[0].trim()+' '+a).replace("' ","'")};

let filter='all',S;
const inFilter=v=>filter==='all'||(filter==='reg'?isReg(v):filter==='irr'?!isReg(v):R[v.inf]&&R[v.inf].last==='err');
function fillSel(cur){
  const list=V.filter(inFilter);
  if(!list.length){sel.innerHTML=`<option>${esc(U.noneInFilter)}</option>`;return null}
  const groups=[...new Set(list.map(v=>v.g))];
  sel.innerHTML=groups.map(g=>`<optgroup label="${esc(G[g]?G[g].label:g)}">${list.filter(v=>v.g===g).map(v=>{const r=R[v.inf];return`<option value="${esc(v.inf)}"${v.inf===cur?' selected':''}>${esc(v.inf)} – ${esc(v.mean)}${r?(r.last==='ok'?'  ✓':'  •'):''}</option>`}).join('')}</optgroup>`).join('');
  return list;
}
function pickRandom(){
  const list=V.filter(inFilter);if(!list.length)return null;
  const w=list.map(v=>(S&&v.inf===S.v.inf&&list.length>1)?0:(!R[v.inf]?3:R[v.inf].last==='err'?4:1));
  let x=Math.random()*w.reduce((a,b)=>a+b,0);for(let i=0;i<list.length;i++){x-=w[i];if(x<0)return list[i]}return list[0];
}
const blank=()=>Array(NP).fill('');
function start(v,saved){
  if(!v){S=null;app.innerHTML=`<div class="end"><h2>${esc(U.nothingTitle)}</h2><p class="mean">${esc(U.nothingText)}</p></div>`;stats();return}
  S=saved||{vals:blank(),res:Array(NP).fill(null),done:false};S.v=v;
  fillSel(v.inf);draw();setTimeout(()=>{const f=app.querySelector('input:not([disabled])');if(f)f.focus({preventScroll:true})},0);
}
function judge(i,t){
  let u=low(t);if(PRON)u=u.replace(PRON,'');if(!u)return null;
  const alts=S.v.f[i].split('/').map(low).filter(Boolean);
  if(alts.includes(u))return'ok';
  if(alts.some(a=>plain(a)===plain(u)))return'warn';
  return'bad';
}
function msgFor(i){
  const r=S.res[i],a=S.v.f[i],pl=S.v.pl[i]?`<span class="pl">(${esc(S.v.pl[i])})</span>`:'',sb=sayBtn(spoken(i));
  if(r==='ok')return`<div class="msg ok">${esc(U.ok)} ${pl}${sb}</div>`;
  if(r==='warn')return`<div class="msg warn">${esc(U.accent)} <b>${esc(a)}</b> ${pl}${sb}</div>`;
  if(r==='bad')return`<div class="msg bad">${esc(U.correct)} <b>${esc(a)}</b> ${pl}${sb}</div>`;
  if(r==='show')return`<div class="msg show">${esc(U.answer)} <b>${esc(a)}</b> ${pl}${sb}</div>`;
  return'';
}
function rowHTML(i){
  const r=S.res[i],lock=r==='ok'||r==='show'||S.done;
  return`<div class="r" id="row${i}"><label class="p" for="c${i}">${esc(P[i][0])}${P[i][1]?`<small>${esc(P[i][1])}</small>`:''}</label>
  <input id="c${i}" data-i="${i}" autocomplete="off" autocapitalize="off" autocorrect="off" spellcheck="false" value="${esc(S.vals[i])}" class="${r||''}" ${lock?'disabled':''} placeholder="…">
  <button type="button" class="eye" data-show="${i}" title="${esc(U.showOne)}" aria-label="${esc(U.showOne)}: ${esc(P[i][0])}" ${lock?'disabled style="visibility:hidden"':''}>${EYE}</button>
  ${msgFor(i)}</div>`;
}
function summary(){
  const c=k=>S.res.filter(x=>x===k).length,n=c('ok'),w=c('warn'),b=c('bad'),s=c('show');
  const k=n===NP?'ok':b+s===0?'warn':'bad';
  const head=n===NP?CFG.praise[Math.floor(Math.random()*CFG.praise.length)]+' '+U.allPerfect:b+s===0?U.onlyAccents:fmt(U.score,{n,t:NP});
  const parts=[fmt(U.sumOk,{n})];if(w)parts.push(fmt(U.sumWarn,{n:w}));if(b)parts.push(fmt(U.sumBad,{n:b}));if(s)parts.push(fmt(U.sumShow,{n:s}));
  return`<div class="fb ${k}">${esc(head)}<small>${esc(parts.join(' · '))}</small></div>`;
}
function draw(){
  const v=S.v,g=G[v.g];
  app.innerHTML=`<div class="face"><span class="dir">${esc(CFG.tenseLabel)}</span>${g?`<span class="tag">${esc(g.label)}</span>`:''}
  <div class="wordrow"><div class="word">${esc(v.inf)}</div>${sayBtn(v.inf)}</div><p class="mean">${esc(v.mean)}</p><div class="flag"></div></div>
  <div class="body"><form id="f"><div class="tbl">${P.map((_,i)=>rowHTML(i)).join('')}</div>
  ${S.done||!KEYS.length?'':`<div class="keys">${KEYS.map(k=>`<button type="button" data-k="${esc(k)}">${esc(k)}</button>`).join('')}</div>`}
  ${S.done?summary()+(v.tip?`<div class="tip">${v.tip}</div>`:'')+`<div class="row"><button type="button" class="go red" id="nx">${esc(U.next)}</button><button type="button" class="ghost" id="again">${esc(U.again)}</button></div>`
  :`<div class="row"><button class="go" type="submit">${esc(U.checkAll)}</button><button type="button" class="ghost" id="showall">${esc(U.showAll)}</button></div>${v.tip?`<details class="hint" style="text-align:left"><summary>${esc(U.ruleHint)}</summary><div class="tip">${v.tip}</div></details>`:''}`}
  </form></div>`;
  stats();
}
let last=null;
function checkOne(i,redraw=true){
  const el=$('c'+i);if(!el||el.disabled)return;
  S.vals[i]=el.value;const r=judge(i,el.value);
  S.res[i]=r;if(r===null)return;if(redraw)refreshRow(i);maybeDone();
}
function refreshRow(i){const row=$('row'+i);if(!row)return;const tmp=document.createElement('div');tmp.innerHTML=rowHTML(i);row.replaceWith(tmp.firstElementChild)}
function maybeDone(){
  if(S.res.every(x=>x)&&!S.done){
    S.done=true;const err=S.res.some(x=>x==='bad'||x==='show');
    const r=R[S.v.inf]||{ok:0,err:0};r[err?'err':'ok']++;r.last=err?'err':'ok';R[S.v.inf]=r;saveR();
    draw();fillSel(S.v.inf);setTimeout(()=>{const n=$('nx');if(n)n.focus({preventScroll:true})},0);
  }
}
function focusNextEmpty(from){for(let k=1;k<=NP;k++){const j=(from+k)%NP,el=$('c'+j);if(el&&!el.disabled&&S.res[j]!=='warn'){el.focus();return}}}
function stats(){
  const done=V.filter(v=>R[v.inf]),ok=done.filter(v=>R[v.inf].last==='ok').length;
  statEl.innerHTML=`<span>${esc(fmt(U.done,{n:done.length,t:V.length}))}</span><span class="ok">${esc(fmt(U.mastered,{n:ok}))}</span><span class="bad">${esc(fmt(U.review,{n:done.length-ok}))}</span>`+(done.length?`<span><a href="#" id="reset" style="color:inherit">${esc(U.reset)}</a></span>`:'');
}
app.addEventListener('submit',e=>{e.preventDefault();for(let i=0;i<NP;i++)checkOne(i,false);
  if(!S.done){for(let i=0;i<NP;i++)refreshRow(i);const empty=S.res.findIndex(x=>!x);if(empty>=0)$('c'+empty).focus()}});
app.addEventListener('keydown',e=>{const el=e.target;if(e.key==='Enter'&&el.matches('input[data-i]')){e.preventDefault();const i=+el.dataset.i;
  if(!el.value.trim()){focusNextEmpty(i);return}
  checkOne(i);if(!S.done){const again=$('c'+i);if(S.res[i]==='ok')focusNextEmpty(i);else if(again){again.focus();again.select()}}}});
app.addEventListener('input',e=>{const el=e.target;if(el.matches('input[data-i]')){const i=+el.dataset.i;S.vals[i]=el.value;if(S.res[i]==='bad'||S.res[i]==='warn'){S.res[i]=null;el.className='';const m=el.parentNode.querySelector('.msg');if(m)m.remove()}}});
app.addEventListener('focusin',e=>{if(e.target.matches('input[data-i]'))last=e.target});
app.addEventListener('mousedown',e=>{if(e.target.closest('[data-k]'))e.preventDefault()});
app.addEventListener('click',e=>{
  const k=e.target.closest('[data-k]'),sh=e.target.closest('[data-show]');
  if(k){const el=last&&!last.disabled&&last.isConnected?last:app.querySelector('input:not([disabled])');if(!el)return;const s=el.selectionStart??el.value.length,en=el.selectionEnd??s;
    el.value=el.value.slice(0,s)+k.dataset.k+el.value.slice(en);el.focus();el.setSelectionRange(s+k.dataset.k.length,s+k.dataset.k.length);el.dispatchEvent(new Event('input',{bubbles:true}));return}
  if(sh){const i=+sh.dataset.show;S.res[i]='show';S.vals[i]=S.v.f[i];refreshRow(i);maybeDone();if(!S.done)focusNextEmpty(i);return}
  if(e.target.id==='showall'){for(let i=0;i<NP;i++)if(S.res[i]!=='ok'){S.res[i]='show';S.vals[i]=S.v.f[i]}maybeDone();return}
  if(e.target.id==='nx'){start(pickRandom());return}
  if(e.target.id==='again'){start(S.v);return}
});
statEl.addEventListener('click',e=>{if(e.target.id==='reset'){e.preventDefault();R={};saveR();fillSel(S&&S.v.inf);stats()}});
document.addEventListener('click',e=>{const b=e.target.closest('[data-say]');if(b){e.preventDefault();say(b.dataset.say)}});
sel.addEventListener('change',()=>{const v=V.find(x=>x.inf===sel.value);if(v)start(v)});
$('rnd').addEventListener('click',()=>start(pickRandom()));
for(const f of['all','reg','irr','rev'])$('f-'+f).addEventListener('click',()=>{filter=f;for(const g of['all','reg','irr','rev'])$('f-'+g).setAttribute('aria-pressed',g===f);
  const list=fillSel(S&&S.v.inf);if(!list){start(null);return}if(!S||!inFilter(S.v))start(pickRandom())});
function voiceUI(){const box=$('vbox'),vs=voices();if(!vs.length){box.textContent=U.noVoice;return}const cur=voice();
  box.innerHTML=`<label for="vsel">${esc(U.voice)}</label> <select id="vsel">${vs.map(v=>`<option${cur&&v.name===cur.name?' selected':''}>${esc(v.name)}</option>`).join('')}</select>`;
  $('vsel').addEventListener('change',e=>{try{localStorage.setItem(VK,e.target.value)}catch(_){}say(S?S.v.inf:V[0].inf)})}
if(TTS){speechSynthesis.getVoices();speechSynthesis.addEventListener?.('voiceschanged',voiceUI);setTimeout(voiceUI,300)}
const hot=window.claude?.hot;
const boot=d=>{const v=d&&d.inf&&V.find(x=>x.inf===d.inf);if(v&&Array.isArray(d.vals)&&d.vals.length===NP)start(v,{vals:d.vals,res:d.res,done:d.done});else start(V[0])};
hot?.snapshot?.(()=>S?{inf:S.v.inf,vals:S.vals,res:S.res,done:S.done}:{});
hot?.ready?hot.ready(boot):boot(hot?.data??{});
}
</script>
</body></html>

```
