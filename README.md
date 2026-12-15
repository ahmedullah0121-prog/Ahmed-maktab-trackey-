# Ahmed-maktab-trackey-
<!DOCTYPE html>
<html lang="en-GB"><head><meta charset="utf-8"><title>Maktab progress tracker</title>
<meta name="claude:search" content="A class progress tracker for a maktab teacher. Student names run down the left with Nazirah, Hifdh, Islamic Studies and Duas across the top. Tap a name to record what was read, tick off duas, log a whole-class lesson, and download everything as an Excel workbook. Crimson, black and white As-Suffa Education branding. Also: Quran class register, hifz log, madrasah record book.">
<meta name="viewport" content="width=device-width,initial-scale=1">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Barlow:wght@400;500;600&family=Montserrat:wght@600;700&display=swap">
<style>
:root{color-scheme:light dark;--bg:light-dark(#fff,#1d1d1b);--ink:light-dark(#1d1d1b,#f6f3f2);--mute:light-dark(#62605e,#b9b3b0);--line:light-dark(#e2dddb,#41403d);--soft:light-dark(#f5f2f1,#2a2a27);--red:#9c182f;--redt:light-dark(#9c182f,#ff9aa9);--tint:light-dark(#f8e9ec,#46202a)}
:root[data-theme=light]{color-scheme:light}:root[data-theme=dark]{color-scheme:dark}
*{box-sizing:border-box;min-width:0}
body{margin:0;background:var(--bg);color:var(--ink);font:500 16px/1.45 Barlow,system-ui,sans-serif;overflow-x:clip}
h1,h2,h3{font-family:Montserrat,system-ui,sans-serif;line-height:1.1;margin:0}
button,input,select,textarea{font:inherit;color:inherit}
button{cursor:pointer;min-height:44px;border:1.5px solid var(--line);background:var(--bg);border-radius:6px;padding:8px 14px;font-weight:600}
button.pri{background:var(--red);border-color:var(--red);color:#fff}
button:disabled{opacity:.55;cursor:default}
:focus-visible{outline:3px solid var(--redt);outline-offset:2px}
input,select,textarea{width:100%;min-height:46px;font-size:16px;border:1.5px solid var(--line);border-radius:6px;background:var(--bg);padding:8px 10px}
[hidden]{display:none!important}
@media (prefers-reduced-motion:reduce){*,*::before,*::after{animation:none!important;transition:none!important}}
</style></head><body>

<style>
header{background:#fff;color:#1d1d1b}
.in{max-width:1120px;margin:auto;padding-inline:16px}
header .in{display:flex;align-items:center;justify-content:space-between;gap:16px;padding-block:16px}
header img{width:clamp(120px,30vw,180px);height:auto;display:block}
header div div{display:flex;gap:8px}
header button{background:#fff;border-color:#cfc9c6;color:#1d1d1b}
.top{display:flex;flex-wrap:wrap;gap:12px;align-items:end;justify-content:space-between;padding-block:20px 14px}
.top h1{font-size:clamp(24px,5vw,34px)}
.top p{margin:4px 0 0;color:var(--mute)}
.top>div:last-child{display:flex;gap:8px;flex-wrap:wrap}
#msg{background:var(--tint);padding:12px 14px;border-radius:6px;margin-bottom:12px}
</style>
<header><div class="in"><img src="logo.png" alt="As-Suffa Education" width="1000" height="384"><div><button id="classBtn">Students</button><button id="xl" class="pri" style="background:#9c182f;color:#fff;border-color:#9c182f">Excel</button></div></div></header>
<main class="in">
<div class="top"><div><h1>Maktab progress</h1><p id="day"></p></div><div><button id="filt" aria-pressed="false">Not done today</button><button id="whole">Whole class</button></div></div>
<div id="msg" role="status">Loading your class…</div>

<style>
#board{width:100%;border-collapse:separate;border-spacing:0 4px;table-layout:fixed;margin-bottom:8px}
#board col:first-child{width:27%}
#board thead th{padding:0 2px 4px 0;vertical-align:bottom;font-weight:600;text-align:center}
#board thead th:first-child{text-align:left;color:var(--mute);padding-bottom:10px}
.seg{background:var(--red);color:#fff;min-height:58px;display:flex;flex-direction:column;justify-content:center;line-height:1.1;font-size:clamp(13px,2.6vw,17px);padding:6px 10px;clip-path:polygon(0 0,calc(100% - 8px) 0,100% 50%,calc(100% - 8px) 100%,0 100%,8px 50%)}
.seg small{font-size:13px;font-weight:500;margin-top:3px}
#board tbody th,#board tbody td{padding:0;border-bottom:1px solid var(--line);height:60px}
#board tbody td{padding-left:4px}
#board button{width:100%;height:100%;min-height:56px;border:0;border-radius:6px;padding:4px 2px;background:none;line-height:1.2;overflow:hidden}
#board tbody th button{text-align:left;padding:4px 6px 4px 0;font-size:clamp(14px,3.8vw,17px)}
#board td button{font-size:clamp(13px,3.2vw,16px)}
#board td button span{display:block;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
#board td button small{display:block;font-size:13px;font-weight:500;color:var(--mute);overflow:hidden;display:-webkit-box;-webkit-line-clamp:2;-webkit-box-orient:vertical;line-height:1.1}
#board td button.now{background:var(--red);color:#fff}#board td button.now small{color:#fff}
#board td button.none{color:var(--mute);font-weight:500}
@media(hover:hover){#board tbody button:not(.now):hover{background:var(--tint)}}
.key{color:var(--mute);margin:8px 0 40px;font-size:15px}.key i{display:inline-block;width:14px;height:14px;background:var(--red);border-radius:3px;vertical-align:-2px;margin-right:6px}
</style>
<table id="board" hidden><colgroup><col><col><col><col><col></colgroup><thead><tr id="heads"></tr></thead><tbody id="rows"></tbody></table>
<p class="key" id="key" hidden><i></i>Filled red means recorded today. Tap a name or box to add what they read.</p>
</main>

<style>
dialog{border:0;padding:0;background:var(--bg);color:var(--ink);width:min(620px,100%);max-width:100%;max-height:100dvh;height:min(860px,100dvh);margin:auto;border-radius:10px;overflow:hidden}
dialog[open]{display:flex;flex-direction:column}
dialog::backdrop{background:#1d1d1bb0}
@media(max-width:640px){dialog{height:100dvh;border-radius:0;width:100%}}
.dh{display:flex;align-items:center;gap:8px;padding:12px 16px}
.dh h2{flex:1;font-size:21px}
.dh button{padding:8px 12px;flex:none}
.tabs{display:flex;padding:0 16px;gap:0;flex:none}
.tabs button{flex:1 1 0;border:0;border-radius:0;background:var(--soft);padding:8px 10px;font-size:14px;line-height:1.1;min-height:50px;margin-right:-4px;clip-path:polygon(0 0,calc(100% - 8px) 0,100% 50%,calc(100% - 8px) 100%,0 100%,8px 50%)}
.tabs button[aria-selected=true]{background:var(--red);color:#fff}
.db{flex:1;overflow-y:auto;padding:16px}
.df{display:flex;gap:8px;padding:12px 16px;border-top:1px solid var(--line);flex:none}.df button{flex:1}
fieldset{border:0;padding:0;margin:0 0 16px}legend,label>b{font-weight:600;padding:0;margin-bottom:5px;display:block}
.two{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:12px}
label{display:block;margin-bottom:16px}
.pick{display:flex;flex-wrap:wrap;gap:8px}
.pick label{margin:0;position:relative;flex:1 1 auto}
.pick input{position:absolute;opacity:0;inset:0;min-height:0;width:100%;height:100%;cursor:pointer}
.pick span{display:grid;place-items:center;min-height:44px;padding:8px 12px;border:1.5px solid var(--line);border-radius:6px;font-weight:600;text-align:center}
.pick input:checked+span{background:var(--red);border-color:var(--red);color:#fff}
.pick input:focus-visible+span{outline:3px solid var(--redt);outline-offset:2px}
.hint{color:var(--mute);margin:-8px 0 16px;font-size:15px}
.err{color:var(--redt);font-weight:600;margin:0 0 12px}
.hist{border-top:1px solid var(--line);padding:12px 0;display:flex;gap:8px;align-items:center}
.hist div{flex:1;overflow-wrap:anywhere}.hist small{display:block;color:var(--mute);font-size:14px}
.hist button,.stu button{font-size:14px;padding:6px 10px;flex:none}
.dua{display:flex;width:100%;justify-content:space-between;align-items:center;gap:12px;text-align:left;margin-bottom:6px;min-height:48px}
.dua em{font-style:normal;font-size:14px;color:var(--mute);flex:none}
.dua.s1{background:var(--tint);border-color:var(--red)}.dua.s1 em{color:var(--redt)}
.dua.s2{background:var(--red);border-color:var(--red);color:#fff}.dua.s2 em{color:#fff}
.stu{display:flex;gap:8px;margin-bottom:8px}
#toast{position:fixed;left:50%;bottom:92px;transform:translateX(-50%);background:#1d1d1b;color:#fff;border:1px solid #fff5;border-radius:8px;padding:8px 8px 8px 16px;display:flex;gap:12px;align-items:center;width:max-content;max-width:calc(100% - 32px);z-index:9;margin:0;inset-block-start:auto}
#toast button{background:#fff;color:#1d1d1b;border:0}#toast span{padding:8px 8px 8px 0}
</style>
<dialog id="kid" aria-labelledby="kidName"><div class="dh"><button id="prev" aria-label="Previous student">‹</button><h2 id="kidName"></h2><button id="next" aria-label="Next student">›</button><button id="kidX">Close</button></div><div class="tabs" role="tablist" id="tabs"></div><div class="db" id="kidB"><form id="form" novalidate></form><div id="hist"></div></div><div class="df" id="kidF"><button id="save">Save</button><button id="saveN" class="pri">Save, next child</button></div></dialog>
<dialog id="cls" aria-labelledby="clsT"><div class="dh"><h2 id="clsT">Whole class</h2><button id="clsX">Close</button></div><div class="db"><form id="cform" novalidate></form></div><div class="df"><button id="csave" class="pri">Save for everyone ticked</button></div></dialog>
<dialog id="man" aria-labelledby="manT"><div class="dh"><h2 id="manT">Students</h2><button id="manX">Close</button></div><div class="db"><form id="addF" class="stu"><input id="addN" aria-label="New student name" placeholder="New student name" maxlength="80"><button class="pri">Add</button></form><div id="manL"></div></div></dialog>
<div id="toast" role="status" hidden></div>

<script>
{
const $=i=>document.getElementById(i);
const h=s=>String(s??'').replace(/[&<>"']/g,c=>'&#'+c.charCodeAt(0)+';');
const S='Al-Fatihah 7|Al-Baqarah 286|Ali Imran 200|An-Nisa 176|Al-Ma\'idah 120|Al-An\'am 165|Al-A\'raf 206|Al-Anfal 75|At-Tawbah 129|Yunus 109|Hud 123|Yusuf 111|Ar-Ra\'d 43|Ibrahim 52|Al-Hijr 99|An-Nahl 128|Al-Isra 111|Al-Kahf 110|Maryam 98|Ta-Ha 135|Al-Anbiya 112|Al-Hajj 78|Al-Mu\'minun 118|An-Nur 64|Al-Furqan 77|Ash-Shu\'ara 227|An-Naml 93|Al-Qasas 88|Al-Ankabut 69|Ar-Rum 60|Luqman 34|As-Sajdah 30|Al-Ahzab 73|Saba 54|Fatir 45|Ya-Sin 83|As-Saffat 182|Sad 88|Az-Zumar 75|Ghafir 85|Fussilat 54|Ash-Shura 53|Az-Zukhruf 89|Ad-Dukhan 59|Al-Jathiyah 37|Al-Ahqaf 35|Muhammad 38|Al-Fath 29|Al-Hujurat 18|Qaf 45|Adh-Dhariyat 60|At-Tur 49|An-Najm 62|Al-Qamar 55|Ar-Rahman 78|Al-Waqi\'ah 96|Al-Hadid 29|Al-Mujadilah 22|Al-Hashr 24|Al-Mumtahanah 13|As-Saff 14|Al-Jumu\'ah 11|Al-Munafiqun 11|At-Taghabun 18|At-Talaq 12|At-Tahrim 12|Al-Mulk 30|Al-Qalam 52|Al-Haqqah 52|Al-Ma\'arij 44|Nuh 28|Al-Jinn 28|Al-Muzzammil 20|Al-Muddaththir 56|Al-Qiyamah 40|Al-Insan 31|Al-Mursalat 50|An-Naba 40|An-Nazi\'at 46|Abasa 42|At-Takwir 29|Al-Infitar 19|Al-Mutaffifin 36|Al-Inshiqaq 25|Al-Buruj 22|At-Tariq 17|Al-A\'la 19|Al-Ghashiyah 26|Al-Fajr 30|Al-Balad 20|Ash-Shams 15|Al-Layl 21|Ad-Duha 11|Ash-Sharh 8|At-Tin 8|Al-Alaq 19|Al-Qadr 5|Al-Bayyinah 8|Az-Zalzalah 8|Al-Adiyat 11|Al-Qari\'ah 11|At-Takathur 8|Al-Asr 3|Al-Humazah 9|Al-Fil 5|Quraysh 4|Al-Ma\'un 7|Al-Kawthar 3|Al-Kafirun 6|An-Nasr 3|Al-Masad 5|Al-Ikhlas 4|Al-Falaq 5|An-Nas 6'.split('|').map(x=>{const i=x.lastIndexOf(' ');return[x.slice(0,i),+x.slice(i+1)]});
const J=[[1,1],[2,142],[2,253],[3,93],[4,24],[4,148],[5,82],[6,111],[7,88],[8,41],[9,93],[11,6],[12,53],[15,1],[17,1],[18,75],[21,1],[23,1],[25,21],[27,56],[29,46],[33,31],[36,28],[39,32],[41,47],[46,1],[51,31],[58,1],[67,1],[78,1]];
const juz=(s,a)=>J.filter(([x,y])=>x<s||x==s&&y<=a).length;
window.__ref={S,J,juz};
const A=[['nazirah','Nazirah'],['hifdh','Hifdh'],['islamic','Islamic Studies'],['duas','Duas']];
const KIND=['Sabaq','Sabqi','Manzil'],KH={Sabaq:'New lesson',Sabqi:'Recent revision',Manzil:'Older revision'};
const SUB=['Aqidah','Fiqh','Seerah','Hadith','Akhlaq','Tarikh'],RATE=['Excellent','Good','Fair','Repeat'],AMT=['Quarter','Half','Three quarters','Whole juz'];
const DUAS=[['eat1','Before eating'],['eat2','After eating'],['sleep','Before sleeping'],['wake','Upon waking'],['wc1','Entering the toilet'],['wc2','Leaving the toilet'],['wudu1','Before wudu'],['wudu2','After wudu'],['masjid1','Entering the masjid'],['masjid2','Leaving the masjid'],['home1','Entering the home'],['home2','Leaving the home'],['dress','Getting dressed'],['mirror','Looking in the mirror'],['sneeze','When sneezing and replying'],['travel','Travelling'],['adhan','After the adhan'],['parents','For parents'],['ilm','For increase in knowledge'],['qunut','Dua Qunut']];
const iso=(d=new Date())=>d.getFullYear()+'-'+String(d.getMonth()+1).padStart(2,'0')+'-'+String(d.getDate()).padStart(2,'0');
const nice=d=>{const[y,m,x]=d.split('-');return new Date(y,m-1,x).toLocaleDateString('en-GB',{day:'numeric',month:'short',year:'numeric'})};
const nid=()=>Date.now().toString(36)+Math.random().toString(36).slice(2,7);
const msg=t=>{$('msg').hidden=!t;$('msg').textContent=t||''};
let db,all=[],extra=[],live=false,only=false,cur=null,tab='nazirah',hist=[],histP=null,histOk=false,edit=null,busy=false,today=iso(),form={};
const kids=()=>all.filter(k=>!k.off);
const duaList=()=>[...DUAS,...extra];

/* wording */
const key=e=>e.a=='hifdh'?'hifdh_'+e.k:e.a=='islamic'?'islamic_'+e.k:e.a;
const newer=(a,b)=>a.d>b.d||a.d==b.d&&a.t>b.t;
const pick=es=>es.reduce((m,e)=>!m||newer(e,m)?e:m,null);
const range=e=>e.s+':'+e.f+(e.to!=e.f?'–'+e.to:'');
function words(e){
  if(e.a=='nazirah'&&e.k=='Qaidah')return['Qa’idah',[e.l&&'Lesson '+e.l,e.p&&'p. '+e.p].filter(Boolean).join(', ')];
  if(e.a=='islamic')return[e.k,e.n1||''];
  if(e.a=='hifdh'&&e.k=='Manzil')return['Juz '+e.j,e.m];
  return[S[e.s-1][0],range(e)];
}
const long=e=>{const w=words(e);return(e.a=='hifdh'?e.k+': ':'')+w[0]+(w[1]?(e.a=='islamic'?': ':', ')+w[1]:'')+(e.s?' (Juz '+e.j+')':'')+(e.s&&e.p?', p. '+e.p:'')};
const ents=(k,a)=>Object.values(k.latest||{}).filter(e=>e&&e.a==a);
const nDua=k=>duaList().filter(([i])=>k.duas?.[i]?.s==2).length;
function cell(k,a){
  if(a=='duas'){const n=nDua(k),any=duaList().some(([i])=>k.duas?.[i]?.s);return{now:duaList().some(([i])=>k.duas?.[i]?.s&&k.duas[i].d==today),w:any?[n+'/'+duaList().length,'learnt']:null}}
  const es=ents(k,a);if(!es.length)return{w:null};
  const e=a=='hifdh'&&k.latest.hifdh_Sabaq||pick(es),w=words(e);
  return{now:es.some(x=>x.d==today),w:[w[0],e.r=='Repeat'?'Repeat':w[1]]};
}
const done=k=>A.some(([a])=>cell(k,a).now);
const shown=()=>only?kids().filter(k=>!done(k)):kids();

/* board */
function draw(){
  $('day').textContent=new Date().toLocaleDateString('en-GB',{weekday:'long',day:'numeric',month:'long',year:'numeric'});
  const ks=kids();$('board').hidden=$('key').hidden=!ks.length;
  if(live)msg(ks.length?(only&&!shown().length?'Everyone has something recorded today.':''):'No students yet. Tap Students to add your class.');
  $('heads').innerHTML='<th scope="col">Student</th>'+A.map(([a,n])=>`<th scope="col"><div class="seg">${n}<small>${ks.filter(k=>cell(k,a).now).length}/${ks.length}</small></div></th>`).join('');
  $('rows').innerHTML=shown().map(k=>`<tr><th scope="row"><button data-k="${h(k.id)}">${h(k.name)}</button></th>`+A.map(([a,n])=>{const c=cell(k,a);return`<td><button data-k="${h(k.id)}" data-a="${a}" class="${c.now?'now':c.w?'':'none'}" aria-label="${h(k.name+', '+n+', '+(c.w?c.w.join(' '):'nothing yet'))}">${c.w?`<span>${h(c.w[0])}</span><small>${h(c.w[1])}</small>`:'Add'}</button></td>`}).join('')+'</tr>').join('');
}
$('rows').onclick=e=>{const b=e.target.closest('button');if(b)open_(b.dataset.k,b.dataset.a||tab)};
$('filt').onclick=()=>{only=!only;$('filt').setAttribute('aria-pressed',only);$('filt').textContent=only?'Show everyone':'Not done today';draw()};

/* toast */
let tt;function toast(t,undo){clearTimeout(tt);const o=$('toast');o.innerHTML='<span></span>';o.firstChild.textContent=t;
  if(undo){const b=document.createElement('button');b.textContent='Undo';b.onclick=()=>{o.hidden=true;undo()};o.append(b)}
  (document.querySelector('dialog[open]')||document.body).append(o);o.hidden=false;tt=setTimeout(()=>o.hidden=true,undo?7000:4000)}
const why=e=>e?.code=='quota_exceeded'?'Storage is full. Download the Excel first, then ask for old records to be cleared.':e?.code=='invalid_argument'?'Not saved. You may not have permission to edit.':'Not saved. Check your connection and try again.';
async function run(f){if(busy)return false;if(!live){toast('Still connecting. Try again in a moment.');return false}
  busy=true;for(const i of['save','saveN','csave'])$(i).disabled=true;
  try{await f();return true}catch(e){console.error(e);toast(why(e));return false}finally{busy=false;for(const i of['save','saveN','csave'])$(i).disabled=false}}

/* storage: one student doc each, one log doc per student per month */
const kid=i=>all.find(k=>k.id==i);
const logRef=(sid,d)=>db.doc('logs/'+sid+'_'+d.slice(0,7));
async function putLog(sid,d,id,e){const r=logRef(sid,d),s=await r.get();if(s.exists)await r.update({e:{[id]:e}});else if(e)await r.set({sid,month:d.slice(0,7),e:{[id]:e}})}
const unpack=docs=>docs.flatMap(d=>{const v=d.data();return Object.entries(v.e||{}).filter(([,e])=>e).map(([id,e])=>({...e,id,sid:v.sid}))});
async function load(sid){const q=await db.collection('logs').where('sid','==',sid).limit(1000).get();return unpack(q.docs)}
async function setLatest(sid,list,keys){const l={};for(const k of keys)l[k]=pick(list.filter(e=>key(e)==k));await db.doc('students/'+sid).update({latest:l});const k=kid(sid);if(k)k.latest={...k.latest,...l}}
async function store(sid,e,old,list){
  const{id,sid:_,...body}=e;
  await putLog(sid,e.d,id,body);
  if(old&&old.d.slice(0,7)!=e.d.slice(0,7))await putLog(sid,old.d,id,null);
  const nl=list.filter(x=>x.id!=id).concat({...e,sid});
  await setLatest(sid,nl,new Set([key(e),...(old?[key(old)]:[])]));return nl}
async function drop(sid,e,list){await putLog(sid,e.d,e.id,null);const nl=list.filter(x=>x.id!=e.id);await setLatest(sid,nl,[key(e)]);return nl}

/* student sheet */
function open_(id,a){cur=id;tab=a;edit=null;form={};$('kidName').textContent=kid(id).name;if(!$('kid').open)$('kid').showModal();
  hist=[];histOk=false;histP=live?load(id).then(l=>{if(cur==id){hist=l;histOk=true;drawHist()}return l}):Promise.resolve([]);histP.catch(()=>{if(cur==id)$('hist').innerHTML='<p class="hint">Past entries could not be loaded.</p>'});
  paint()}
function paint(){
  $('tabs').innerHTML=A.map(([a,n])=>`<button role="tab" id="tab-${a}" aria-selected="${a==tab}" data-a="${a}">${n}</button>`).join('');
  $('kidF').hidden=tab=='duas';$('saveN').hidden=!!edit;$('save').textContent=edit?'Save changes':'Save';
  $('kidB').scrollTop=0;tab=='duas'?drawDuas():drawForm();drawHist()}
$('tabs').onclick=e=>{const b=e.target.closest('button');if(b){tab=b.dataset.a;edit=null;form={};paint();$('tab-'+tab).focus()}};
const step=n=>{const l=kids(),i=l.findIndex(k=>k.id==cur);return l[(i+n+l.length)%l.length].id};
$('prev').onclick=()=>open_(step(-1),tab);$('next').onclick=()=>open_(step(1),tab);$('kidX').onclick=()=>$('kid').close();

const radios=(n,opts,v,lab)=>`<div class="pick">${opts.map((o,i)=>`<label><input type="radio" id="${n}${i}" name="${n}" value="${h(o)}" ${o==v?'checked':''}><span>${h(lab?lab[i]:o)}</span></label>`).join('')}</div>`;
const num=(n,l,v,ph='')=>`<label><b>${l}</b><input id="f-${n}" name="${n}" type="number" inputmode="numeric" min="1" value="${h(v??'')}" placeholder="${h(ph)}"></label>`;
function ahead(e,a){ // carry on from the last lesson
  if(!e)return a=='hifdh'?{s:114}:{s:1};
  if(e.r=='Repeat')return{s:e.s,f:e.f,to:e.to};
  if(e.to<S[e.s-1][1])return{s:e.s,f:e.to+1};
  if(a=='hifdh'&&e.s>=78)return{s:e.s>78?e.s-1:67,f:1};
  return{s:e.s<114?e.s+1:1,f:1}}
function drawForm(){
  const L=kid(cur).latest||{},e=edit;let o='';
  if(tab=='nazirah'){
    const k=form.k||e?.k||L.nazirah?.k||'Quran',p=e&&e.k==k?e:L.nazirah?.k==k?L.nazirah:null;
    o=`<fieldset><legend>Reading</legend>${radios('k',['Qaidah','Quran'],k,['Qa’idah','Qur’an'])}</fieldset>`;
    o+=k=='Qaidah'?`<div class="two">${num('l','Lesson',p?.l)}${num('p','Page',p?.p)}</div>`:ayat(e&&p?p:ahead(p),p?.p);
  }else if(tab=='hifdh'){
    const k=form.k||e?.k||'Sabaq',l=e&&e.k==k?e:L['hifdh_'+k];
    o=`<fieldset><legend>Type</legend>${radios('k',KIND,k)}</fieldset><p class="hint">${KH[k]}</p>`;
    o+=k=='Manzil'?`<label><b>Juz</b><select id="f-j" name="j">${J.map((_,i)=>`<option ${i+1==(l?.j||30)?'selected':''}>${i+1}</option>`).join('')}</select></label><fieldset><legend>Amount</legend>${radios('m',AMT,e?.m)}</fieldset>`:ayat(e&&l?l:ahead(l,'hifdh'),e?.p);
  }else{
    const k=form.k||e?.k||pick(ents(kid(cur),'islamic'))?.k||SUB[0];
    o=`<fieldset><legend>Subject</legend>${radios('k',SUB,k)}</fieldset><label><b>Lesson covered</b><input id="f-n1" name="n1" maxlength="200" value="${h(e?.n1)}" placeholder="${h(L['islamic_'+k]?.n1?'Last time: '+L['islamic_'+k].n1:'For example, conditions of wudu')}"></label>`}
  o+=`<fieldset><legend>How did it go?</legend>${radios('r',RATE,e?.r)}</fieldset><label><b>Note (optional)</b><input id="f-n" name="n" maxlength="300" value="${h(e?.n)}"></label><label><b>Date</b><input id="f-d" name="d" type="date" value="${e?e.d:iso()}"></label><p class="err" id="err" role="alert" hidden></p>`;
  if(e)o+='<button type="button" id="noEdit">Cancel editing</button>';
  $('form').innerHTML=o;info()}
const ayat=(p,pg)=>`<label><b>Surah</b><select id="f-s" name="s">${S.map(([n],i)=>`<option value="${i+1}" ${i+1==p.s?'selected':''}>${i+1}. ${h(n)}</option>`).join('')}</select></label><div class="two">${num('f','From ayah',p.f??1)}${num('to','To ayah',p.to)}</div><p class="hint" id="info"></p>${num('p','Page (optional)',edit?pg:null)}`;
function info(){const i=$('info');if(!i)return;const s=+$('f-s').value,m=S[s-1][1],a=+$('f-to').value||+$('f-f').value||1;i.textContent=`Juz ${juz(s,Math.min(a,m))}. This surah has ${m} ayahs.`;$('f-to').placeholder='Up to '+m}
$('form').onsubmit=e=>{e.preventDefault();save(false)};
$('form').oninput=e=>{if(e.target.name=='d')form.dated=true;if($('err'))$('err').hidden=true;info()};
$('form').onchange=e=>{if(e.target.name=='k'){form.k=e.target.value;const f=new FormData($('form')),v={r:f.get('r'),n:f.get('n'),n1:f.get('n1'),d:f.get('d')};drawForm();
    $('f-n').value=v.n;$('f-d').value=v.d;if($('f-n1'))$('f-n1').value=v.n1||'';if(v.r)document.querySelector(`#form [name=r][value=${v.r}]`).checked=true;document.querySelector('#form [name=k]:checked').focus()}
  else if(e.target.name=='s'){$('f-f').value=1;$('f-to').value='';info()}};
$('form').onclick=e=>{if(e.target.id=='noEdit'){edit=null;form={};paint()}};
function read(){
  const f=Object.fromEntries(new FormData($('form'))),i=n=>f[n]?Math.floor(+f[n]):null;
  const e={a:tab,d:edit||form.dated?f.d:iso(),t:edit?.t||Date.now(),k:f.k,s:null,f:null,to:null,j:null,p:i('p'),l:null,m:null,n1:null,r:f.r||null,n:(f.n||'').trim()||null,id:edit?.id||nid()};
  if(!e.d)return'Choose a date.';if(e.d>iso())return'The date is in the future.';
  if(tab=='islamic'){e.n1=f.n1.trim();return e.n1?e:'Write the lesson covered.'}
  if(e.k=='Qaidah'){e.l=i('l');return e.l||e.p?e:'Add the lesson or page number.'}
  if(e.k=='Manzil'){e.j=+f.j;e.m=f.m;return e.m?e:'Choose how much of the juz was read.'}
  e.s=+f.s;e.f=i('f');e.to=i('to');const m=S[e.s-1][1];
  if(!e.f||!e.to)return'Add the from and to ayah.';if(e.f<1||e.to<e.f)return'“To ayah” must be the same as or after “From ayah”.';if(e.to>m)return`${S[e.s-1][0]} has ${m} ayahs.`;
  e.j=juz(e.s,e.to);return e}
async function save(go){
  const e=read(),er=$('err');if(typeof e=='string'){er.textContent=e;er.hidden=false;er.scrollIntoView({block:'center'});return}er.hidden=true;
  const sid=cur,old=edit,nm=kid(sid).name;let nl;
  if(!await run(async()=>{const l=histOk?hist:await load(sid);nl=await store(sid,e,old,l)}))return;
  if(cur==sid){hist=nl;histOk=true}
  const undo=old?null:()=>run(async()=>{const r=await drop(sid,e,await load(sid));if(cur==sid){hist=r;drawHist()}toast('Entry removed')});
  if(go)open_(step(1),tab);else{edit=null;form={};
    // use the saved entry at once for the next prefill
    paint()}
  toast(`Saved for ${nm}`,undo)}
$('save').onclick=()=>save(false);$('saveN').onclick=()=>save(true);
function drawHist(){
  if(tab=='duas'){$('hist').innerHTML='';return}
  const l=hist.filter(e=>e.a==tab).sort((a,b)=>newer(a,b)?-1:1);
  $('hist').innerHTML=`<h3 style="font-size:17px;margin:20px 0 10px">Past entries</h3>`+(l.length?l.slice(0,60).map(e=>`<div class="hist"><div>${h(long(e))}<small>${nice(e.d)}${e.r?' · '+h(e.r):''}${e.n?' · '+h(e.n):''}</small></div><button data-e="${h(e.id)}">Edit</button><button data-x="${h(e.id)}">Delete</button></div>`).join(''):`<p class="hint" style="margin:0">${histOk||!live?'Nothing recorded yet.':'Loading…'}</p>`)}
$('hist').onclick=async e=>{const b=e.target.closest('button');if(!b)return;const x=hist.find(y=>y.id==(b.dataset.e||b.dataset.x));if(!x)return;
  if(b.dataset.e){edit=x;form={};paint();return}
  if(!b.dataset.sure){b.dataset.sure=1;b.textContent='Sure?';setTimeout(()=>{delete b.dataset.sure;b.textContent='Delete'},3000);return}
  const sid=cur;let nl;if(await run(async()=>{nl=await drop(sid,x,hist)})){if(cur==sid){hist=nl;if(edit?.id==x.id)edit=null;drawHist()}toast('Entry deleted')}};

/* duas */
const DS=['Not started','Learning','Memorised'];
function drawDuas(){const d=kid(cur).duas||{};
  $('form').innerHTML=`<p class="hint" style="margin-top:0">${nDua(kid(cur))} of ${duaList().length} memorised. Tap a dua to change it: learning, memorised, then back to not started.</p>`+duaList().map(([i,n])=>{const s=d[i]?.s||0;return`<button type="button" class="dua s${s}" data-d="${h(i)}" id="dua-${h(i)}"><span>${h(n)}</span><em>${DS[s]}</em></button>`}).join('')+`<div class="stu" style="margin-top:16px"><input id="newDua" maxlength="80" aria-label="Add another dua" placeholder="Add another dua"><button type="button" id="addDua">Add</button></div>`}
$('form').addEventListener('click',e=>{
  const b=e.target.closest('.dua');if(b){const i=b.dataset.d,sid=cur,s=((kid(sid).duas?.[i]?.s||0)+1)%3;run(()=>db.doc('students/'+sid).update({duas:{[i]:{s,d:iso()}}}));return}
  if(e.target.id=='addDua')addDua()});
$('form').addEventListener('keydown',e=>{if(e.key=='Enter'&&e.target.id=='newDua'){e.preventDefault();addDua()}});
async function addDua(){const n=$('newDua').value.trim();if(n&&await run(()=>db.doc('duas/'+nid()).set({name:n,t:Date.now()}))){$('newDua').value='';toast('Dua added for the whole class')}}

/* whole class */
let ck='Islamic Studies';
function drawC(){const ks=kids();$('cform').innerHTML=`<fieldset><legend>Record</legend>${radios('what',['Islamic Studies','Dua'],ck)}</fieldset>`+(ck=='Dua'?`<label><b>Dua</b><select id="c-dua" name="dua">${duaList().map(([i,n])=>`<option value="${h(i)}">${h(n)}</option>`).join('')}</select></label><fieldset><legend>Mark as</legend>${radios('ds',['Learning','Memorised'],'Learning')}</fieldset>`:`<fieldset><legend>Subject</legend>${radios('csub',SUB,SUB[0])}</fieldset><label><b>Lesson covered</b><input id="c-n1" name="n1" maxlength="200"></label>`)+`<p class="err" id="cerr" role="alert" hidden></p><fieldset><legend>Students (tap to untick anyone absent)</legend><div class="pick">${ks.map(k=>`<label><input type="checkbox" id="c-${h(k.id)}" name="who" value="${h(k.id)}" checked><span>${h(k.name)}</span></label>`).join('')}</div></fieldset>`}
$('whole').onclick=()=>{drawC();$('cls').showModal()};$('clsX').onclick=()=>$('cls').close();
$('cform').onchange=e=>{if(e.target.name=='what'){ck=e.target.value;drawC()}};$('cform').onsubmit=e=>{e.preventDefault();$('csave').click()};
$('csave').onclick=async()=>{const f=new FormData($('cform')),who=f.getAll('who'),bad=t=>{$('cerr').textContent=t;$('cerr').hidden=false;$('cerr').scrollIntoView({block:'center'})};
  if(!who.length)return bad('Tick at least one student.');const n1=(f.get('n1')||'').trim();if(ck!='Dua'&&!n1)return bad('Write the lesson covered.');$('cerr').hidden=true;
  let n=0;const ok=await run(async()=>{for(const sid of who){
    const id=nid(),go=()=>ck=='Dua'?db.doc('students/'+sid).update({duas:{[f.get('dua')]:{s:f.get('ds')=='Memorised'?2:1,d:iso()}}})
      :store(sid,{a:'islamic',d:iso(),t:Date.now(),k:f.get('csub'),s:null,f:null,to:null,j:null,p:null,l:null,m:null,n1,r:null,n:null,id},null,Object.values(kid(sid).latest||{}).filter(Boolean));
    try{await go()}catch(e){if(!['resource_exhausted','unavailable'].includes(e?.code))throw e;await new Promise(y=>setTimeout(y,3000));await go()}
    const box=$('c-'+sid);if(box)box.checked=false;$('csave').textContent=`Saving ${++n} of ${who.length}…`}});
  $('csave').textContent='Save for everyone ticked';
  if(ok){$('cls').close();toast(`Saved for ${who.length} students`)}else if(n)bad(`Saved for ${n}. The students still ticked were not saved, so tap Save again.`)};

/* students */
const ord=(a,b)=>a.name.localeCompare(b.name);
function drawM(){const off=all.filter(k=>k.off);$('manL').innerHTML=kids().map(k=>`<div class="stu"><input id="nm-${h(k.id)}" data-n="${h(k.id)}" value="${h(k.name)}" aria-label="Name" maxlength="80"><button data-r="${h(k.id)}">Remove</button></div>`).join('')+(off.length?'<h3 style="font-size:17px;margin:24px 0 10px">Removed (records kept)</h3>'+off.map(k=>`<div class="stu" style="align-items:center"><span style="flex:1">${h(k.name)}</span><button data-b="${h(k.id)}">Put back</button></div>`).join(''):'')}
$('classBtn').onclick=()=>{drawM();$('man').showModal()};$('manX').onclick=()=>$('man').close();
$('addF').onsubmit=async e=>{e.preventDefault();const n=$('addN').value.trim();if(!n)return;if(all.some(k=>k.name.toLowerCase()==n.toLowerCase())){toast('That name is already on your list');return}
  if(await run(()=>db.doc('students/'+nid()).set({name:n,off:false,latest:{},duas:{}}))){$('addN').value='';toast(n+' added')}};
$('manL').onclick=async e=>{const{r,b}=e.target.dataset;if(r||b){if(await run(()=>db.doc('students/'+(r||b)).update({off:!!r})))toast(r?'Removed. Their records are kept.':'Put back')}};
$('manL').onchange=e=>{const i=e.target.dataset.n,v=e.target.value.trim();if(!i)return;if(!v){e.target.value=kid(i).name;return}run(()=>db.doc('students/'+i).update({name:v})).then(ok=>ok&&toast('Name changed'))};

/* Excel */
let xp;const tag=u=>new Promise((y,n)=>{const s=document.createElement('script');s.src=u;s.onload=()=>y(window.ExcelJS);s.onerror=()=>n(Error('lib'));document.head.append(s)});
const lib=()=>xp??=tag('https://cdnjs.cloudflare.com/ajax/libs/exceljs/4.4.0/exceljs.min.js').catch(()=>tag('https://cdn.jsdelivr.net/npm/exceljs@4.4.0/dist/exceljs.min.js')).catch(e=>{xp=null;throw e});
async function book(X,logs,logo){
  const R='FF9C182F',W='FFFFFFFF',K='FF1D1D1B',wb=new X.Workbook(),ks=kids();wb.creator='Maktab progress tracker';
  const line={style:'thin',color:{argb:'FFE2DDDB'}},date=d=>{const[y,m,x]=d.split('-');return new Date(Date.UTC(y,m-1,x))};
  const sheet=(n,cols,rows,top=1,x=0)=>{const w=wb.addWorksheet(n,{views:[{state:'frozen',ySplit:top,xSplit:x,showGridLines:false}],pageSetup:{orientation:'landscape',paperSize:9,fitToPage:true,fitToWidth:1,fitToHeight:0,printTitlesRow:top+':'+top}});
    cols.forEach(([t,wd],i)=>{w.getColumn(i+1).width=wd;const c=w.getCell(top,i+1);c.value=t;c.font={name:'Calibri',size:12,bold:true,color:{argb:W}};c.fill={type:'pattern',pattern:'solid',fgColor:{argb:i||!x?R:K}};c.alignment={vertical:'middle',horizontal:'left',wrapText:true}});w.getRow(top).height=32;
    rows.forEach((r,i)=>r.forEach((v,j)=>{const c=w.getCell(top+1+i,j+1);c.value=v??null;c.font={name:'Calibri',size:11,bold:!!x&&!j,color:{argb:K}};c.alignment={vertical:'middle',horizontal:'left',wrapText:true};c.border={bottom:line};if(v instanceof Date)c.numFmt='dd/mm/yyyy'}));
    w.autoFilter={from:{row:top,column:1},to:{row:top+Math.max(rows.length,1),column:cols.length}};return w};
  const lat=(k,a)=>{const es=ents(k,a),e=a=='hifdh'&&k.latest.hifdh_Sabaq||pick(es);return e?[long(e),e.r,date(e.d)]:[null,null,null]};
  const p=sheet('Progress',[['Student',26],['Nazirah',34],['Nazirah result',12],['Nazirah date',13],['Hifdh',34],['Hifdh result',12],['Hifdh date',13],['Islamic Studies',34],['Islamic Studies result',14],['Islamic Studies date',14],['Duas memorised',13],['Duas being learnt',13]],
    ks.map(k=>[k.name,...lat(k,'nazirah'),...lat(k,'hifdh'),...lat(k,'islamic'),nDua(k),duaList().filter(([i])=>k.duas?.[i]?.s==1).length]),3,1);
  p.getRow(1).height=62;p.getCell('C1').value='Maktab progress';p.getCell('C1').font={name:'Calibri',size:20,bold:true,color:{argb:K}};p.getCell('C1').alignment={vertical:'middle'};
  p.getCell('A2').value='Updated '+nice(iso());p.getCell('A2').font={name:'Calibri',size:11,color:{argb:'FF62605E'}};
  if(logo)p.addImage(wb.addImage({buffer:logo,extension:'png'}),{tl:{col:.1,row:.1},ext:{width:180,height:69}});
  const nm=i=>kid(i)?.name||'',by=a=>logs.filter(e=>e.a==a&&kid(e.sid)).sort((x,y)=>newer(x,y)?-1:1);
  const dd=k=>duaList().map(([i,n])=>({n,...(k.duas?.[i]||{})})).filter(x=>x.s==2&&x.d);
  const known=logs.filter(e=>kid(e.sid)),months=[...new Set([iso(),...known.map(e=>e.d),...ks.flatMap(k=>dd(k).map(x=>x.d))].map(d=>d.slice(0,7)))].sort().reverse();
  for(const m of months){const[y,n]=m.split('-'),t=new Date(y,n-1,1).toLocaleDateString('en-GB',{month:'long',year:'numeric'});
    sheet(t,[['Student',26],['Days recorded',11],['Nazirah: start of month',32],['Nazirah: latest in month',32],['Nazirah lessons',11],['Sabaq: start of month',32],['Sabaq: latest in month',32],['Sabaq lessons',11],['Hifdh revision',11],['Islamic Studies covered',44],['Duas memorised',36]],
      all.filter(k=>!k.off||known.some(e=>e.sid==k.id&&e.d.startsWith(m))).map(k=>{const es=known.filter(e=>e.sid==k.id&&e.d.startsWith(m)).sort((a,b)=>newer(a,b)?1:-1),z=es.filter(e=>e.a=='nazirah'),q=es.filter(e=>e.a=='hifdh'&&e.k=='Sabaq'),v=x=>x?long(x).replace(/^Sabaq: /,''):null;
        return[k.name,new Set(es.map(e=>e.d)).size,v(z[0]),v(z.at(-1)),z.length,v(q[0]),v(q.at(-1)),q.length,es.filter(e=>e.a=='hifdh'&&e.k!='Sabaq').length,[...new Set(es.filter(e=>e.a=='islamic').map(long))].join('; ')||null,dd(k).filter(x=>x.d.startsWith(m)).map(x=>x.n).join(', ')||null]}),1,1)}
  const su=e=>e.s?S[e.s-1][0]:null;
  sheet('Nazirah',[['Date',13],['Student',26],['Reading',12],['Surah',20],['From ayah',11],['To ayah',11],['Juz',8],['Lesson',10],['Page',9],['Result',12],['Note',36]],by('nazirah').map(e=>[date(e.d),nm(e.sid),e.k=='Qaidah'?'Qa’idah':'Qur’an',su(e),e.f,e.to,e.j,e.l,e.p,e.r,e.n]));
  sheet('Hifdh',[['Date',13],['Student',26],['Type',12],['Surah',20],['From ayah',11],['To ayah',11],['Juz',8],['Amount',16],['Page',9],['Result',12],['Note',36]],by('hifdh').map(e=>[date(e.d),nm(e.sid),e.k,su(e),e.f,e.to,e.j,e.m,e.p,e.r,e.n]));
  sheet('Islamic Studies',[['Date',13],['Student',26],['Subject',14],['Lesson covered',46],['Result',12],['Note',36]],by('islamic').map(e=>[date(e.d),nm(e.sid),e.k,e.n1,e.r,e.n]));
  const d=sheet('Duas',[['Student',26],...duaList().map(([,n])=>[n,14])],ks.map(k=>[k.name,...duaList().map(([i])=>DS[k.duas?.[i]?.s||0])]),1,1);d.getRow(1).height=48;
  ks.forEach((k,r)=>duaList().forEach(([i],c)=>{const s=k.duas?.[i]?.s||0,x=d.getCell(r+2,c+2);x.font={name:'Calibri',size:11,bold:s==2,color:{argb:s==2?W:s?R:'FF8A8684'}};if(s)x.fill={type:'pattern',pattern:'solid',fgColor:{argb:s==2?R:'FFF8E9EC'}}}));
  return wb.xlsx.writeBuffer()}
$('xl').onclick=async()=>{if(!live)return toast('Still connecting. Try again in a moment.');const b=$('xl');if(b.disabled)return;b.disabled=true;b.textContent='Making…';
  try{const dl=await window.claude.use('downloads');if(!dl){toast('Downloads are not available in this view. Open the tracker in your browser.');return}
    const[X,q,logo]=await Promise.all([lib(),db.collection('logs').limit(1000).get(),fetch('logo.png').then(r=>r.ok?r.arrayBuffer():null).catch(()=>null)]);
    await dl.save({filename:'Maktab progress '+iso()+'.xlsx',data:new Blob([await book(X,unpack(q.docs),logo)])});toast('Excel saved')}
  catch(e){console.error(e);if(e?.code!='declined')toast(e?.code=='host_unavailable'?'This app cannot save files. Open the tracker in your browser.':'The Excel could not be made. Try again.')}
  finally{b.disabled=false;b.textContent='Excel'}};

/* start */
draw();
setInterval(()=>{if(iso()!=today){today=iso();draw()}},30000);
const slow=setTimeout(()=>msg('Your class can’t be reached yet. Check your connection; it will keep trying.'),10000);
(async()=>{db=await window.claude?.use?.('db');
  if(!db){clearTimeout(slow);msg('Sign in to Claude and open this page again to see your class.');return}
  const dead=e=>{console.error(e);clearTimeout(slow);live=false;msg('The connection was lost. Close and reopen the tracker.')};
  db.collection('students').limit(1000).onSnapshot(s=>{all=s.docs.map(d=>({...d.data(),id:d.id})).sort(ord);if(!s.metadata.fromCache){live=true;clearTimeout(slow)}draw();
    if($('kid').open&&tab=='duas'&&kid(cur)&&document.activeElement?.id!='newDua'){const f=document.activeElement?.id;drawDuas();if(f)$(f)?.focus({preventScroll:true})}
    if($('man').open&&document.activeElement?.tagName!='INPUT')drawM();else if($('man').open&&document.activeElement.id=='addN')drawM();},dead);
  db.collection('duas').limit(500).onSnapshot(s=>{extra=s.docs.map(d=>({...d.data(),id:d.id})).sort((a,b)=>a.t-b.t).map(d=>[d.id,d.name]);draw();if($('kid').open&&tab=='duas')drawDuas()},dead);
  lib().catch(()=>{});
})();
}
</script>
</body></html>
