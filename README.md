<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<meta name="theme-color" content="#12131f">
<title>ZİRVE</title>
<style>
:root{color-scheme:dark;--bg:#12131f;--c:#1c1e30;--l:#2e3150;--t:#eceefb;--d:#8a90b8;--a:#ff7a59;--ok:#3ddc97;--no:#ff5470;--bs:#a78bfa;--g:#ffc857}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--t);font:16px/1.5 system-ui,sans-serif}
header{display:flex;align-items:center;gap:10px;padding:14px 16px;position:sticky;top:0;background:var(--bg);border-bottom:1px solid var(--l);z-index:2}
header b{font-size:20px;letter-spacing:.14em;color:var(--a);margin-right:auto}
#xp{color:var(--g);font-size:14px}
button{font:inherit;color:inherit;background:var(--c);border:1px solid var(--l);border-radius:12px;padding:10px 14px;cursor:pointer}
button:disabled{opacity:.55}
main{max-width:680px;margin:0 auto;padding:14px 16px 100px}
nav{position:fixed;bottom:0;left:0;right:0;display:flex;justify-content:center;gap:10px;padding:10px 10px calc(10px + env(safe-area-inset-bottom,0px));background:var(--bg);border-top:1px solid var(--l)}
.chips{display:flex;gap:8px;overflow-x:auto;padding-bottom:10px}
.chip{white-space:nowrap;border-radius:99px;padding:6px 14px}
.chip.on{background:var(--a);border-color:var(--a);color:#1a0d08;font-weight:600}
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(190px,1fr));gap:10px}
.card{display:flex;flex-direction:column;align-items:flex-start;gap:4px;text-align:left;padding:14px}
.card span{font-size:13px;color:var(--g)}
.card i{font-style:normal;color:var(--d);letter-spacing:2px;font-size:13px}
.card.boss{border-color:var(--bs);box-shadow:0 0 18px #a78bfa33}
.card.boss span{color:var(--bs);font-weight:700}
.dim{color:var(--d);font-size:14px}
.tag{display:inline-block;font-size:13px;color:var(--g);margin-bottom:8px}
.tag.boss{color:var(--bs);font-weight:700}
.stem{white-space:pre-wrap;background:var(--c);border:1px solid var(--l);border-radius:14px;padding:14px;margin-bottom:12px}
.opt{display:block;width:100%;text-align:left;margin-bottom:8px;white-space:pre-wrap}
.opt b{color:var(--a);margin-right:6px}
.opt.ok{border-color:var(--ok);background:#12332a}
.opt.no{border-color:var(--no);background:#361620}
.hint,.res{background:var(--c);border-left:3px solid var(--g);border-radius:8px;padding:10px 12px;margin:8px 0;white-space:pre-wrap}
.res{border-color:var(--ok)}
.res.bad{border-color:var(--no)}
.row{display:flex;gap:8px;flex-wrap:wrap;margin-top:10px}
.center{text-align:center;padding:60px 10px}
.spin{width:44px;height:44px;border:4px solid var(--l);border-top-color:var(--a);border-radius:50%;margin:0 auto 14px;animation:s 1s linear infinite}
@keyframes s{to{transform:rotate(360deg)}}
@media (prefers-reduced-motion:reduce){.spin{animation:none}}
.err{background:#361620;border:1px solid var(--no);border-radius:12px;padding:14px;word-break:break-word}
dialog{background:var(--c);color:var(--t);border:1px solid var(--l);border-radius:14px;width:92%;max-width:440px;max-height:90vh;overflow:auto}
dialog label{display:block;margin-top:10px;font-size:13px;color:var(--d)}
input[type=text],input[type=password]{width:100%;font:inherit;color:var(--t);background:var(--bg);border:1px solid var(--l);border-radius:8px;padding:8px}
</style>
</head>
<body>
<header><b>ZİRVE</b><span id="xp"></span><button onclick="openSet()">Ayarlar</button></header>
<main id="view"></main>
<nav><button onclick="home()">Harita</button><button onclick="defter()">Yanlış Defteri</button><button onclick="lig()">Lig</button></nav>

<dialog id="set">
<b>Ayarlar</b>
<label>Gemini API anahtarı (aistudio.google.com/apikey)<input id="key" type="password" autocomplete="off"></label>
<label>Gemini modeli<input id="model" type="text"></label>
<label>Yedek Gemini modeli<input id="backup" type="text"></label>
<label>Yedek sağlayıcı adresi (Groq)<input id="altUrl" type="text"></label>
<label>Yedek sağlayıcı anahtarı (console.groq.com/keys)<input id="altKey" type="password" autocomplete="off"></label>
<label>Yedek sağlayıcı modeli<input id="altModel" type="text"></label>
<label><input type="checkbox" id="verify"> Soruyu ikinci kez doğrula (önerilir, 2 kat istek)</label>
<p id="tst" class="dim"></p>
<div class="row"><button onclick="testApi()">Bağlantıyı dene</button><button onclick="saveSet()">Kaydet</button><button onclick="$('set').close()">Kapat</button></div>
</dialog>

<script>
const $=id=>document.getElementById(id),sleep=ms=>new Promise(r=>setTimeout(r,ms));
const esc=s=>String(s).replace(/[&<>"]/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;'}[c]));
const ld=(k,d)=>{try{const v=localStorage.getItem(k);return v?JSON.parse(v):d}catch{return d}};
const sv=(k,v)=>{try{localStorage.setItem(k,JSON.stringify(v))}catch{}};
const DERSLER={
'TYT Matematik':['Sayı Basamakları ve Bölünebilme','Rasyonel, Üslü, Köklü Sayılar','Denklemler ve Eşitsizlikler','Mutlak Değer','Problemler','Oran-Orantı','Kümeler ve Mantık','Fonksiyonlar','Permütasyon, Kombinasyon, Olasılık'],
'TYT Geometri':['Üçgenler','Çokgenler ve Dörtgenler','Çember ve Daire','Analitik Geometri','Katı Cisimler'],
'TYT Fizik':['Kuvvet ve Hareket','İş, Enerji, Güç','Elektrik ve Manyetizma','Basınç ve Kaldırma','Optik','Isı ve Sıcaklık'],
'TYT Kimya':['Atom ve Periyodik Sistem','Kimyasal Türler Arası Etkileşim','Mol Kavramı ve Hesaplamalar','Karışımlar ve Asit-Baz','Kimyasal Tepkimeler'],
'TYT Biyoloji':['Hücre ve Organeller','Hücre Bölünmeleri','Kalıtım','Ekoloji','Sistemler'],
'TYT Türkçe':['Paragraf','Sözcükte Anlam','Cümlede Anlam','Dil Bilgisi','Yazım ve Noktalama']};
const LV=['Zor','Çok Zor','Efsane','BOSS'];
let C=Object.assign({key:'',model:'gemini-3.5-flash-lite',backup:'gemini-3.1-flash-lite',altUrl:'https://api.groq.com/openai/v1',altKey:'',altModel:'llama-3.3-70b-versatile',verify:true},ld('zc',{}));
let S=Object.assign({ders:'TYT Matematik',xp:0,streak:0,last:'',prog:{},wrong:[],name:'',wk:{id:'',xp:0},friends:{}},ld('zs',{}));
let Q=null,K='',RECENT=[],LASTP='',SOLVED=0,TS=0,T=null,TR=[];
const save=()=>sv('zs',S),V=h=>{$('view').innerHTML=h};
const wkId=()=>{const d=new Date(),j=new Date(d.getFullYear(),0,1);return d.getFullYear()+'-'+Math.ceil(((d-j)/864e5+j.getDay()+1)/7)};
const wkXP=()=>S.wk.id===wkId()?S.wk.xp:0;
function addXP(n){S.xp+=n;if(S.wk.id!==wkId())S.wk={id:wkId(),xp:0};S.wk.xp+=n}
const RANKS=[['Bronz',0],['Gümüş',300],['Altın',800],['Platin',1600],['Elmas',3000],['Zirve',5000]];
const rank=()=>RANKS.filter(r=>S.xp>=r[1]).pop()[0];
const hdr=()=>{$('xp').textContent=`${rank()} · XP ${S.xp} · Seri ${S.streak}`};
const pk=k=>S.ders+'|'+k,prog=k=>S.prog[pk(k)]||0,lvOf=p=>Math.min(3,Math.floor(p/2));
const SYS='Sen deneyimli bir YKS (TYT/AYT) soru yazarı ve hocasısın. Türkçe yaz. Matematiksel ifadeleri düz Unicode ile yaz (√, x², ≤, π, kesir için a/b), LaTeX kullanma. Yalnızca geçerli JSON döndür.';

/* ---- Yapay zekâ: Gemini, olmazsa yedek sağlayıcı ---- */
async function llm(prompt){
  const errs=[];
  if(C.key){for(const m of [C.model,C.backup].filter(Boolean)){for(let i=0;i<3;i++){
    try{
      const r=await fetch(`https://generativelanguage.googleapis.com/v1beta/models/${encodeURIComponent(m)}:generateContent`,{method:'POST',headers:{'Content-Type':'application/json','x-goog-api-key':C.key},body:JSON.stringify({systemInstruction:{parts:[{text:SYS}]},contents:[{role:'user',parts:[{text:prompt}]}],generationConfig:{responseMimeType:'application/json'}})});
      const j=await r.json().catch(()=>({}));
      if(r.ok){const t=(j.candidates?.[0]?.content?.parts||[]).map(p=>p.text||'').join('');if(t){LASTP='Gemini ('+m+')';return t}errs.push(m+': boş cevap');break}
      errs.push(m+': '+(j.error?.message||r.status));
      if(![429,500,503].includes(r.status))break;
      await sleep(1500*(i+1));
    }catch(e){errs.push(m+': '+e.message);break}
  }}}
  if(C.altKey){
    for(const rf of [true,false]){
      try{
        const body={model:C.altModel,messages:[{role:'system',content:SYS},{role:'user',content:prompt}]};if(rf)body.response_format={type:'json_object'};
        const r=await fetch(C.altUrl.replace(/\/$/,'')+'/chat/completions',{method:'POST',headers:{'Content-Type':'application/json',Authorization:'Bearer '+C.altKey},body:JSON.stringify(body)});
        const j=await r.json().catch(()=>({}));
        if(r.ok&&j.choices?.[0]?.message?.content){LASTP='Yedek ('+C.altModel+')';return j.choices[0].message.content}
        errs.push('Yedek: '+(j.error?.message||r.status));if(r.status!==400)break;
      }catch(e){errs.push('Yedek: '+e.message);break}
    }
  }
  throw new Error(errs.length?errs.slice(-3).join(' | '):'Ayarlardan bir API anahtarı gir.');
}
const J=t=>{try{return JSON.parse(t)}catch{const m=String(t).match(/\{[\s\S]*\}/);try{return m?JSON.parse(m[0]):null}catch{return null}}};
const valid=(q,t)=>q&&typeof q.soru=='string'&&(t=='soru'?Array.isArray(q.secenekler)&&q.secenekler.length==5&&Number.isInteger(q.dogru)&&q.dogru>=0&&q.dogru<5&&Array.isArray(q.ipuclari):Array.isArray(q.adimlar)&&q.adimlar.length>=3&&Number.isInteger(q.hatali)&&q.hatali>=0&&q.hatali<q.adimlar.length);

function genPrompt(konu,lv,t){
  const z=lv==3?'BOSS: birden fazla alt kavramı birleştiren, çok adımlı, ÖSYM üst düzey, tuzaklı':'düz formül uygulaması değil; kavramsal derinlik ve en az iki adım gerektiren '+LV[lv]+' seviye';
  const head=`Ders: ${S.ders}\nKonu: ${konu}\nZorluk: ${z}\nDaha önce sorulanlardan farklı olsun: ${RECENT.join(' / ')||'yok'}\n`;
  return t=='soru'?head+'Tür: çoktan seçmeli. JSON: {"soru":"...","secenekler":["A şıkkı metni","B","C","D","E"],"dogru":0-4 arası indeks,"ipuclari":["çok hafif yönlendirme","orta ipucu","neredeyse çözüm"],"cozum":"adım adım çözüm"}. Şık metinlerinde harf öneki olmasın. Tek doğru cevap olsun, çeldiriciler tipik öğrenci hatalarından gelsin.'
  :head+'Tür: hata avı. Soru ve bir çözüm ver; çözümde TAM BİR mantık/işlem hatası olsun. JSON: {"soru":"...","adimlar":["1. ...","2. ...","3. ...","4. ..."] (4-6 adım),"hatali":hatalı adımın 0 tabanlı indeksi,"aciklama":"hatanın nedeni ve doğru çözüm"}';
}
function verPrompt(q,t){
  return t=='soru'?`Bu çoktan seçmeli soruyu kendin çöz ve doğru şıkkı bul. JSON: {"dogru":0-4 arası indeks}\n${q.soru}\n`+q.secenekler.map((o,i)=>'ABCDE'[i]+') '+o).join('\n')
  :`Bu çözümde tam bir hata var; hatalı adımı bul. JSON: {"hatali":0 tabanlı indeks}\n${q.soru}\n`+q.adimlar.join('\n');
}
async function getQ(konu,lv,t){
  let last=null;
  for(let a=0;a<3;a++){
    const q=J(await llm(genPrompt(konu,lv,t)));
    if(!valid(q,t))continue;
    last=q;
    if(!C.verify)return q;
    try{const v=J(await llm(verPrompt(q,t)));if((t=='soru'?v?.dogru:v?.hatali)===(t=='soru'?q.dogru:q.hatali))return q}catch{return q}
  }
  if(last){last.unv=true;return last}
  throw new Error('Geçerli bir soru üretilemedi, tekrar dene.');
}

/* ---- Ekranlar ---- */
function home(){
  hdr();
  const ds=Object.keys(DERSLER);
  const chips=ds.map((d,i)=>`<button class="chip${d===S.ders?' on':''}" onclick="setDers(${i})">${d.replace('TYT ','')}</button>`).join('');
  const cards=DERSLER[S.ders].map((k,i)=>{const p=prog(k),lv=lvOf(p);return `<button class="card${lv==3?' boss':''}" onclick="start(${i})"><b>${esc(k)}</b><span>${LV[lv]}</span><i>${'●'.repeat(Math.min(p,6))}${'○'.repeat(Math.max(0,6-p))}</i></button>`}).join('');
  const warn=(!C.key&&!C.altKey)?'<div class="err" style="margin-bottom:12px">Başlamak için sağ üstten Ayarlar\'a gir ve bir API anahtarı ekle.</div>':'';
  V(`${warn}<div class="chips">${chips}</div><div class="grid">${cards}</div><p class="dim">Her konu zor sorularla başlar, 6 doğruda BOSS açılır. Puan: ipucu −%25, her yanlış −%15, çözümü görmek 0 puan. Her 3 soruda bir uyanıklık turu gelir.</p>`);
}
const setDers=i=>{S.ders=Object.keys(DERSLER)[i];save();home()};
const start=i=>next(DERSLER[S.ders][i]);
async function next(konu){
  K=konu;const p=prog(konu),lv=lvOf(p),t=(lv<3&&p%3==2)?'hata':'soru';
  V(`<div class="center"><div class="spin"></div><p>${esc(konu)} · ${LV[lv]} soru hazırlanıyor…</p></div>`);
  try{const q=await getQ(konu,lv,t);RECENT=[q.soru.slice(0,70),...RECENT].slice(0,5);Q={q,type:t,konu,lv,hints:0,wrongs:0,done:false,dis:[],practice:false,id:Date.now()};render()}
  catch(e){V(`<div class="err"><b>Soru üretilemedi</b><p>${esc(e.message)}</p><div class="row"><button onclick="next(K)">Tekrar dene</button><button onclick="home()">Haritaya dön</button></div></div>`)}
}
function render(){
  const {q,type,lv,konu}=Q,boss=lv==3&&!Q.practice&&type=='soru',ans=type=='soru'?q.dogru:q.hatali;
  const cls=i=>Q.done?(i==ans?'ok':Q.dis.includes(i)?'no':''):(Q.dis.includes(i)?'no':'');
  const dis=i=>Q.done||Q.dis.includes(i)?'disabled':'';
  let h=`<div class="tag${boss?' boss':''}">${esc(konu)} · ${boss?'BOSS':LV[lv]}${Q.practice?' · tekrar':''}</div><div class="stem">${esc(q.soru)}</div>`;
  if(type=='soru')h+=q.secenekler.map((o,i)=>`<button class="opt ${cls(i)}" ${dis(i)} onclick="pick(${i})"><b>${'ABCDE'[i]}</b>${esc(o)}</button>`).join('');
  else h+=`<p class="dim">Çözümde tek bir hata var. Hatalı adıma dokun.</p>`+q.adimlar.map((s,i)=>`<button class="opt ${cls(i)}" ${dis(i)} onclick="pick(${i})">${esc(s)}</button>`).join('');
  if(type=='soru')h+=q.ipuclari.slice(0,Q.hints).map(x=>`<div class="hint">İpucu: ${esc(x)}</div>`).join('');
  if(!Q.done){
    if(Q.msg)h+=`<div class="hint">${esc(Q.msg)}</div>`;
    h+=`<div class="row">${type=='soru'&&Q.hints<3?'<button onclick="hint()">İpucu al (−%25 puan)</button>':''}<button onclick="finish(false)">Çözümü göster (0 puan)</button></div>`;
  }else{
    h+=`<div class="res${Q.ok?'':' bad'}"><b>${esc(Q.msg)}</b>\n${esc(q.cozum||q.aciklama||'')}</div>`;
    if(q.unv)h+='<p class="dim">Bu sorunun cevabı ikinci kontrolde doğrulanamadı. Şüphelenirsen atla.</p>';
    h+=`<div class="row"><button onclick="again()">${Q.practice?'Defterime dön':'Sonraki soru'}</button><button onclick="home()">Haritaya dön</button></div>`;
  }
  V(h);
}
function pick(i){
  if(Q.done)return;const ans=Q.type=='soru'?Q.q.dogru:Q.q.hatali;
  if(i==ans)return finish(true);
  Q.dis.push(i);Q.wrongs++;Q.msg='Olmadı, tekrar dene.'+(Q.type=='soru'&&Q.hints<3?' İstersen ipucu al.':'');
  if(Q.wrongs>=(Q.type=='soru'?3:2))finish(false);else render();
}
const hint=()=>{if(Q.hints<3){Q.hints++;render()}};
function streak(){const t=new Date().toISOString().slice(0,10);if(S.last==t)return;const y=new Date(Date.now()-864e5).toISOString().slice(0,10);S.streak=S.last==y?S.streak+1:1;S.last=t}
function finish(ok){
  if(Q.done)return;Q.done=true;Q.ok=ok;if(!Q.practice)SOLVED++;
  if(ok){
    const base=Q.lv==3?60:20+Q.lv*10,f=Math.max(.1,1-.25*Q.hints-.15*Q.wrongs),gain=Q.practice?5:Math.round(base*f);
    addXP(gain);streak();Q.msg=`Doğru! +${gain} XP`+(Q.practice?'':` (taban ${base}${Q.hints?`, ipucu −%${25*Q.hints}`:''}${Q.wrongs?`, yanlış −%${15*Q.wrongs}`:''})`);
    if(Q.practice)S.wrong=S.wrong.filter(w=>w.id!==Q.id);else S.prog[pk(Q.konu)]=prog(Q.konu)+1;
  }else{
    Q.msg='Çözümü birlikte inceleyelim.';
    if(!Q.practice&&!S.wrong.some(w=>w.id===Q.id)){S.wrong.unshift({id:Q.id,konu:Q.konu,lv:Q.lv,type:Q.type,q:Q.q});S.wrong=S.wrong.slice(0,40)}
  }
  save();hdr();render();
}
const again=()=>Q.practice?defter():(SOLVED>0&&SOLVED%3==0&&TS!==SOLVED?(TS=SOLVED,tour()):next(Q.konu));
function defter(){
  hdr();
  if(!S.wrong.length)return V('<div class="center"><p>Defterin boş. Yanlış yaptığın sorular burada tekrar karşına çıkar.</p></div>');
  V('<p class="dim">Dokun ve tekrar çöz. Doğru çözersen defterden silinir.</p><div class="grid">'+S.wrong.map((w,i)=>`<button class="card" onclick="redo(${i})"><b>${esc(w.konu)}</b><span>${LV[w.lv]}${w.type=='hata'?' · hata avı':''}</span><i>${esc(w.q.soru.slice(0,60))}…</i></button>`).join('')+'</div>');
}
function redo(i){const w=S.wrong[i];Q={id:w.id,q:w.q,type:w.type,konu:w.konu,lv:w.lv,hints:0,wrongs:0,done:false,dis:[],practice:true};render()}

/* ---- Uyanıklık turu ---- */
async function tour(){
  V('<div class="center"><div class="spin"></div><p>Uyanıklık turu hazırlanıyor…</p></div>');
  try{
    const j=J(await llm(`Ders: ${S.ders}\nBu ders için 3 adet KISA bilgi sorusu yaz (tanım, formül, kavram; hesap gerektirmeyen, 10 saniyede cevaplanabilir). Şu sorulardan farklı olsun: ${TR.join(' / ')||'yok'}\nJSON: {"sorular":[{"soru":"...","secenekler":["A şıkkı","B","C","D"],"dogru":0-3 arası indeks}]}`));
    const qs=(j?.sorular||[]).filter(x=>x&&typeof x.soru=='string'&&Array.isArray(x.secenekler)&&x.secenekler.length==4&&Number.isInteger(x.dogru)&&x.dogru>=0&&x.dogru<4).slice(0,3);
    if(qs.length<3)throw 0;
    TR=[...qs.map(x=>x.soru.slice(0,50)),...TR].slice(0,9);
    T={qs,i:0,ok:0,t:20,iv:null,ans:false};tq();
  }catch{next(K)}
}
function tq(){
  clearInterval(T.iv);const x=T.qs[T.i];T.t=20;T.ans=false;
  V(`<div class="tag boss">Uyanıklık turu · ${T.i+1}/3</div><div class="stem">${esc(x.soru)}</div>`+x.secenekler.map((o,i)=>`<button class="opt" onclick="tpick(${i})"><b>${'ABCD'[i]}</b>${esc(o)}</button>`).join('')+`<p class="dim" id="tm">Süre: 20 sn</p><div class="row"><button onclick="tskip()">Turu atla (puan yok)</button></div>`);
  T.iv=setInterval(()=>{T.t--;const e=$('tm');if(e)e.textContent='Süre: '+T.t+' sn';if(T.t<=0)tpick(-1)},1000);
}
function tpick(i){
  if(T.ans)return;T.ans=true;clearInterval(T.iv);const x=T.qs[T.i];
  if(i==x.dogru){T.ok++;addXP(10)}
  document.querySelectorAll('.opt').forEach((b,k)=>{b.disabled=true;if(k==x.dogru)b.classList.add('ok');else if(k==i)b.classList.add('no')});
  setTimeout(()=>{T.i++;T.i<3?tq():tend()},900);
}
function tend(){
  const b=T.ok==3?10:0;if(b)addXP(b);save();hdr();
  V(`<div class="center"><h2>${T.ok}/3 doğru</h2><p>+${T.ok*10+b} XP${b?' (tam tur bonusu dahil)':''}</p><div class="row" style="justify-content:center"><button onclick="next(K)">Zora devam</button></div></div>`);
}
function tskip(){clearInterval(T.iv);next(K)}

/* ---- Lig ---- */
function lig(){
  hdr();const wk=wkId();
  const rows=[{n:S.name||'Sen',xp:wkXP(),me:1},...Object.values(S.friends).filter(f=>f.w===wk)].sort((a,b)=>b.xp-a.xp);
  V(`<p class="dim">Haftalık lig, her hafta sıfırlanır. Rütben: <b>${rank()}</b> · Toplam XP ${S.xp}</p>
  <label class="dim">Adın</label><input id="nm" type="text" maxlength="16" value="${esc(S.name)}" onchange="S.name=this.value.trim().slice(0,16);save();lig()">`
  +rows.map((r,i)=>`<div class="stem" style="margin-top:8px;${r.me?'border-color:var(--a)':''}"><b>${i+1}. ${esc(r.n)}</b> · ${r.xp} XP</div>`).join('')
  +`<div class="row"><button onclick="share()">Kodumu paylaş</button></div><input id="sc" type="text" readonly style="margin-top:8px">
  <label class="dim" style="display:block;margin-top:14px">Arkadaşının kodunu yapıştır</label><input id="fc" type="text"><div class="row"><button onclick="addF()">Ekle</button></div><p id="lm" class="dim"></p>
  <p class="dim">Kodlar güven esasına dayanır; arkadaşların yeni kod paylaştıkça puanları güncellenir.</p>`);
}
function share(){
  const code='ZRV1.'+btoa(unescape(encodeURIComponent(JSON.stringify({n:S.name||'Öğrenci',xp:wkXP(),w:wkId()}))));
  $('sc').value=code;
  try{navigator.clipboard.writeText(code);$('lm').textContent='Kod kopyalandı, arkadaşına gönder.'}catch{$('lm').textContent='Kodu elle kopyala.'}
}
function addF(){
  try{
    const o=JSON.parse(decodeURIComponent(escape(atob($('fc').value.trim().replace(/^ZRV1\./,'')))));
    if(!o.n||!Number.isFinite(o.xp)||!o.w)throw 0;
    S.friends[String(o.n).slice(0,16)]={n:String(o.n).slice(0,16),xp:Math.max(0,Math.floor(o.xp)),w:String(o.w)};save();lig();
  }catch{$('lm').textContent='Kod geçersiz.'}
}

/* ---- Ayarlar ---- */
function openSet(){for(const k of ['key','model','backup','altUrl','altKey','altModel'])$(k).value=C[k];$('verify').checked=C.verify;$('tst').textContent='';$('set').showModal()}
function saveSet(){for(const k of ['key','model','backup','altUrl','altKey','altModel'])C[k]=$(k).value.trim();C.verify=$('verify').checked;sv('zc',C);$('set').close();home()}
async function testApi(){
  for(const k of ['key','model','backup','altUrl','altKey','altModel'])C[k]=$(k).value.trim();
  $('tst').textContent='Deniyorum…';
  try{await llm('Sadece {"ok":true} JSON döndür.');$('tst').textContent='Çalışıyor: '+LASTP}catch(e){$('tst').textContent='Hata: '+e.message}
}
home();
</script>
</body>
</html>
