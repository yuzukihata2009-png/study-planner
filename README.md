<!DOCTYPE html>
<html lang="ja"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>逆算スタディプランナー</title>
<link rel="preconnect" href="https://fonts.googleapis.com"><link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Shippori+Mincho:wght@500;700&display=swap" rel="stylesheet">
<style>
:root{--bg:#e4eae2;--s1:#f4f7f1;--s2:#cddacc;--card:#fbfcf8;--line:#1d2b2a;--ac:#1f4d4a;--acfg:#f4f7f1;--tx:#1d2b2a;--mu:#55655f;--ok:#2f6b3a;--bad:#a63f2a;--hi:#f2b861;color-scheme:light;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--tx);font:15px/1.6 "Hiragino Sans","Noto Sans JP","Yu Gothic",sans-serif}
#wrap{max-width:640px;margin:0 auto;padding:12px 14px 40px}
.mc{font-family:"Shippori Mincho","Hiragino Mincho ProN","Yu Mincho",serif;font-weight:700}
.ttl{border:2px solid var(--line);background:var(--ac);color:var(--acfg);padding:10px 14px}
.ttl .t{font-size:20px;letter-spacing:.08em}
.cd{display:flex;align-items:baseline;gap:6px;flex-wrap:wrap;margin-top:4px}
.cd .n{font-size:38px;line-height:1.1;color:var(--hi)}
.cd select{width:auto;max-width:100%;margin-left:auto;font-size:13px;padding:4px 8px}
.tabs{display:flex;border-bottom:2px solid var(--line);margin-top:12px}
.tabs button{flex:1;padding:10px 0;border:2px solid transparent;border-bottom:0;border-radius:0;background:none;font-size:14px;color:var(--mu)}
.tabs button.on{border-color:var(--line);background:var(--s1);color:var(--tx);font-weight:700;margin-bottom:-2px;padding-bottom:12px}
.pane{background:var(--s1);border:2px solid var(--line);border-top:0;padding:6px 14px 18px;min-height:60vh}
h2{font-size:17px;margin:20px 0 8px;font-family:"Shippori Mincho","Hiragino Mincho ProN","Yu Mincho",serif;border-bottom:1.5px solid var(--line);padding-bottom:2px}
h3{font-size:15px;margin:0 0 6px}
.card{background:var(--card);border:1.5px solid var(--line);border-radius:8px;padding:12px;margin:10px 0}
.card.first{border-width:2px;background:var(--s2)}
button,input,select,textarea{font:inherit;color:var(--tx);background:var(--card);border:1.5px solid var(--line);border-radius:8px;padding:7px 10px}
button{cursor:pointer}button:active{filter:brightness(.92)}
button.pri{background:var(--ac);color:var(--acfg);font-weight:700}
button.sm{padding:2px 10px}
button.del{color:var(--bad)}
textarea{width:100%;min-height:80px}
input[type=text],input[type=number],input[type=date],input[type=time],select{width:100%;min-width:0}
:focus-visible{outline:3px solid var(--line);outline-offset:2px}
.row{display:flex;gap:8px;align-items:center;flex-wrap:wrap}
.grow{flex:1}
.mu{color:var(--mu);font-size:13px}
.badge{display:inline-block;font-size:12px;padding:0 8px;border-radius:99px;border:1px solid var(--mu);color:var(--mu)}
.b-演習系{color:#1f4d4a;border-color:#1f4d4a}.b-暗記系{color:#8a4a0e;border-color:#8a4a0e}.b-作業系{color:#2f6b3a;border-color:#2f6b3a}
.seg{display:flex;border:2px solid var(--line);border-radius:8px;overflow:hidden;margin-top:10px}
.seg button{flex:1;border:0;border-radius:0;background:transparent;padding:10px}
.seg button.on{background:var(--ac);color:var(--acfg);font-weight:700}
.task{display:flex;gap:10px;align-items:flex-start}
.task input[type=checkbox]{width:24px;height:24px;margin-top:3px;accent-color:var(--ac);flex:none}
.task.done .nm{text-decoration:line-through;color:var(--mu)}
.nm{font-weight:700}
.cal{display:grid;grid-template-columns:repeat(7,1fr);gap:3px}
.cal .h{text-align:center;font-size:12px;color:var(--mu)}
.cal button{min-height:52px;padding:2px;text-align:left;font-size:12px;line-height:1.3;border-radius:6px;overflow:hidden;min-width:0}
.cal button.sk{background:repeating-linear-gradient(45deg,#f4f7f1,#f4f7f1 5px,#d3ddd1 5px,#d3ddd1 10px);color:var(--mu)}
.cal button.td{border-width:2px}.cal button.sel{background:var(--ac);color:var(--acfg)}
.cal button.sel .tag{color:var(--acfg)}
.cal button.ex{background:var(--s2)}
.tag{display:block;font-size:10px;color:var(--tx)}
.grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:8px}
.grid .card{margin:0;padding:6px;min-width:0}
.grid img{display:block;width:100%;aspect-ratio:4/3;object-fit:cover;border-radius:6px;border:1px solid var(--line);cursor:zoom-in}
.grid input[type=text],.grid select{padding:4px 8px;font-size:13px;margin-top:4px}
.grid details{margin-top:4px;font-size:13px}.grid summary{cursor:pointer;color:var(--mu)}
#toast{position:fixed;left:50%;top:30%;transform:translateX(-50%);background:var(--ac);color:var(--acfg);padding:12px 22px;border-radius:12px;font-weight:700;z-index:20;pointer-events:none;opacity:0;transition:opacity .25s}
#toast.show{opacity:1}
.pc{position:fixed;top:-20px;z-index:19;pointer-events:none;color:var(--tx);animation:fall 1.6s ease-in forwards}
@keyframes fall{to{transform:translateY(105vh) rotate(540deg);opacity:.2}}
@media(prefers-reduced-motion:reduce){.pc{display:none}}
#viewer{position:fixed;inset:0;background:#000e;z-index:30;display:none;overflow:auto;padding:12px;color:#fff}
#viewer img{max-width:none;width:150%}
</style></head><body>
<div id="wrap"><div class="ttl"><div class="t mc">逆算スタディプランナー</div><div class="cd" id="cd"></div></div><div class="tabs" id="nav"></div><div class="pane" id="app"></div></div>
<div id="toast"></div>
<div id="viewer" onclick="this.style.display='none'"><div class="mu">タップで閉じる</div><img id="vimg" alt=""></div>
<script>
const $=s=>document.querySelector(s);
const esc=s=>String(s??'').replace(/[&<>"]/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;'}[c]));
const ymd=d=>d.getFullYear()+'-'+String(d.getMonth()+1).padStart(2,'0')+'-'+String(d.getDate()).padStart(2,'0');
const pd=s=>{const[a,b,c]=s.split('-').map(Number);return new Date(a,b-1,c)};
const TODAY=ymd(new Date());
const KEY='studyplanner_v1';
let S={mats:[],exams:[],skips:{},done:{},adj:{},memos:{},lows:['机に座って教材を開くだけ','1問だけ解く','暗記カードを5枚見る'],cel:{lvl:1,msg:'よくやった！'},cd:'',goals:[],env:'out',lite:false};
try{const r=localStorage.getItem(KEY);if(r)S=Object.assign(S,JSON.parse(r))}catch(e){}
const save=()=>{try{localStorage.setItem(KEY,JSON.stringify(S))}catch(e){}};
let tab=0,filter='全て',selDate=TODAY,calMonth=new Date(),editM=null,editE=null,schedStart='18:00',imgFilter='全て';
const uid=()=>Math.random().toString(36).slice(2,9);

/* ---- calc ---- */
function targetOf(m){if((m.exam||'').startsWith('g:')){const g=(S.goals||[]).find(x=>'g:'+x.id===m.exam);if(g&&g.date)return g.date}const e=S.exams.find(x=>x.id===m.exam)||S.exams.slice().sort((a,b)=>(b.pri?1:0)-(a.pri?1:0))[0];return e?(e.goal||e.date):null}
function workdays(from,to){let n=0;const end=pd(to);for(let d=pd(from);d<=end;d.setDate(d.getDate()+1)){if(!S.skips[ymd(d)])n++}return n}
function startState(m){const dn=(S.done[TODAY]||{})[m.id];return dn?dn.prev:{r:m.r,p:m.p}}
function plan(m){
  const st=startState(m),T=+m.total||1,R=+m.rounds||1,inf=!!m.inf,fx=inf||+m.daily>0;
  const remain=inf?Infinity:Math.max(0,R*T-((st.r-1)*T+st.p));
  const t=inf?null:targetOf(m);const days=t?workdays(TODAY,t):0;
  let base;
  if(fx)base=Math.max(1,+m.daily||1);
  else if(!t)base=Math.ceil(remain/30);else if(days<1)base=remain;else base=Math.ceil(remain/days);
  if(S.skips[TODAY])base=0;
  const est=(fx&&!inf&&remain>0)?Math.ceil(remain/Math.max(1,+m.daily)):0;
  const late=!!(est&&t&&est>days);
  const adj=((S.adj[TODAY]||{})[m.id])||0;
  let q=Math.max(0,base+adj);q=Math.min(q,remain);
  const from=st.p+1,to=Math.min(T,st.p+q);
  return{remain,days,base,q,adj,st,from,to,inf,fx,est,late,over:st.p+q>T,fin:!inf&&remain===0,noTarget:!t};
}
function infoText(m,pl){const u=esc(m.unit||'');let s=pl.inf?'周回数上限なし':`残り${pl.remain}${u}`;
  if(pl.fx)s+=` ・ 1日${pl.base}${u}固定`+(pl.est?`（約${pl.est}日分${pl.late?'・目標日に間に合いません':''}）`:'');
  else s+=pl.noTarget?' ・ 目標日未登録':` ・ 稼働日${pl.days}日`;return s}
function rangeText(m,pl){if(pl.fin)return'完了済み';if(pl.q===0)return'今日はお休み';return`第${pl.st.r}周 ${pl.from}〜${pl.to}${m.unit||''}（${pl.q}${m.unit||''}）`}

/* ---- celebrate ---- */
function toast(t){const e=$('#toast');e.textContent=t;e.classList.add('show');clearTimeout(toast.t);toast.t=setTimeout(()=>e.classList.remove('show'),1500)}
function celebrate(){const l=+S.cel.lvl;if(l===0)return;toast(S.cel.msg||'完了！');if(l<1)return;const n=l===2?40:14,em=['★','◆','●','▲'];for(let i=0;i<n;i++){const s=document.createElement('span');s.className='pc';s.textContent=em[i%4];s.style.left=Math.random()*100+'vw';s.style.animationDelay=Math.random()*.4+'s';s.style.fontSize=(16+Math.random()*16)+'px';document.body.appendChild(s);setTimeout(()=>s.remove(),2200)}}

/* ---- actions ---- */
function toggle(id,on){
  const m=S.mats.find(x=>x.id===id);S.done[TODAY]=S.done[TODAY]||{};
  if(on){const pl=plan(m);const prev={r:m.r,p:m.p};const T=+m.total||1;let p=m.p+pl.q,r=m.r;while(p>=T&&(m.inf||r<=m.rounds)){p-=T;r++}
    if(!m.inf&&r>m.rounds){r=m.rounds;p=T}
    m.r=r;m.p=p;S.done[TODAY][id]={prev,amt:pl.q};celebrate()}
  else{const d=S.done[TODAY][id];if(d){m.r=d.prev.r;m.p=d.prev.p;delete S.done[TODAY][id]}}
  save();render()}
function adjust(id,d){S.adj[TODAY]=S.adj[TODAY]||{};const m=S.mats.find(x=>x.id===id);const pl=plan(m);const cur=S.adj[TODAY][id]||0;if(pl.q+d<0)return;S.adj[TODAY][id]=cur+d;save();render()}
function setEnv(v){S.env=v;save();render()}
function setFilter(v){filter=v;render()}
function setTab(i){tab=i;render();scrollTo(0,0)}
function memoSave(el){S.memos[el.dataset.d]=el.value;save()}
function toggleSkip(d){if(S.skips[d])delete S.skips[d];else S.skips[d]=1;save();render()}
function startFirst(){S.lite=true;save();window.open('https://www.youtube.com/','_blank');render()}

/* ---- views ---- */
function visibleMats(){return S.mats.filter(m=>m.place==='どっちでもOK'||m.place===(S.env==='out'?'屋外':'家'))}
function taskHTML(m,showAdj=true){
  const pl=plan(m),d=((S.done[TODAY]||{})[m.id]),dn=!!d;
  return`<div class="card task ${dn?'done':''}"><input type="checkbox" aria-label="完了" ${dn?'checked':''} ${pl.fin&&!dn?'disabled':''} onchange="toggle('${m.id}',this.checked)">
  <div class="grow"><div class="nm">${esc(m.name)} <span class="badge b-${m.type}">${m.type}</span></div>
  <div>${dn?`第${pl.st.r}周 ${pl.st.p+1}〜 を${d.amt}${esc(m.unit||'')}完了`:rangeText(m,pl)}</div>
  <div class="mu">約${m.min||'?'}分／回 ・ ${infoText(m,pl)}</div>
  ${showAdj&&!dn&&!pl.fin?`<div class="row" style="margin-top:4px"><span class="mu">ノルマ調整</span><button class="sm" onclick="adjust('${m.id}',-1)" aria-label="減らす">−</button><b>${pl.q}</b><button class="sm" onclick="adjust('${m.id}',1)" aria-label="増やす">＋</button>${pl.adj?`<span class="mu">(基準${pl.base}${pl.adj>0?'+':''}${pl.adj})</span>`:''}</div>`:''}</div></div>`}

function viewToday(){
  const all=visibleMats(),first=S.mats.filter(m=>m.first);
  let h=`<div class="seg" role="group"><button class="${S.env==='out'?'on':''}" onclick="setEnv('out')">屋外</button><button class="${S.env==='home'?'on':''}" onclick="setEnv('home')">家</button></div>`;
  if(S.skips[TODAY])h+=`<div class="card">今日はスキップ日です。ノルマは0で、他の日に再配分されています。</div>`;
  if(S.env==='home'){
    h+=`<h2>帰宅後ファースト・タスク</h2>`;
    if(!first.length)h+=`<div class="card mu">教材一覧で「帰宅後ファースト」にチェックした暗記教材がここに固定されます。</div>`;
    else h+=`<div class="card first">${first.map(m=>taskHTML(m,false)).join('')}
      <div class="row"><button class="pri grow" onclick="startFirst()">YouTubeを流して暗記スタート（まず1セット）</button></div>
      <div class="row" style="margin-top:8px"><label class="row"><input type="checkbox" ${S.lite?'checked':''} onchange="S.lite=this.checked;save();render()" style="width:20px"> 軽量モード（ファーストだけ表示。短時間でOK）</label></div>
      <div class="mu" style="margin-top:6px">スマホを見る前・寝る前に、これだけ先に。</div></div>`;
  }
  if(S.env==='home'&&S.lite){h+=`<div class="mu">軽量モード中：ファースト・タスクが終わるまで他は隠しています。</div>`}
  else{
    const list=all.filter(m=>filter==='全て'||m.type===filter);
    h+=`<h2>今日やること</h2><div class="row">${['全て','演習系','暗記系','作業系'].map(t=>`<button class="sm ${filter===t?'pri':''}" onclick="setFilter('${t}')">${t}</button>`).join('')}</div>`;
    h+=list.length?list.map(m=>taskHTML(m)).join(''):`<div class="card mu">この条件のタスクはありません。教材一覧で登録してください。</div>`;
    const tot=all.reduce((a,m)=>{const pl=plan(m);const dn=(S.done[TODAY]||{})[m.id];return a+((dn||pl.q===0)?0:(+m.min||0))},0);
    h+=`<h2>ざっくり1日のスケジュール</h2><div class="card"><div class="row"><span>開始</span><input type="time" value="${schedStart}" style="width:120px" onchange="schedStart=this.value;render()"><span class="mu">未完了の合計 約${tot}分</span></div><div style="margin-top:8px">${sched(all)}</div></div>`;
  }
  h+=`<h2>今日のメモ</h2><textarea data-d="${TODAY}" oninput="memoSave(this)" placeholder="気づき・振り返り">${esc(S.memos[TODAY]||'')}</textarea>`;
  return h}
function sched(all){let [hh,mm]=schedStart.split(':').map(Number);let t=hh*60+mm,out='';
  const f=n=>String(Math.floor(n/60)%24).padStart(2,'0')+':'+String(n%60).padStart(2,'0');
  S.mats.slice().sort((a,b)=>(b.first?1:0)-(a.first?1:0)).filter(m=>all.includes(m)||(m.first&&S.env==='home')).forEach(m=>{
    const pl=plan(m);if((S.done[TODAY]||{})[m.id]||pl.q===0)return;const d=+m.min||0;out+=`<div>${f(t)}–${f(t+d)}　${esc(m.name)}</div>`;t+=d});
  return out||'<span class="mu">予定なし</span>'}

function marks(k){return[...S.exams.filter(e=>e.date===k||e.goal===k).map(e=>({n:e.name,t:e.date===k?'受験日':'目標日'})),...(S.goals||[]).filter(g=>g.date===k).map(g=>({n:g.name,t:'目標日'}))]}
function viewCal(){
  const y=calMonth.getFullYear(),mo=calMonth.getMonth(),first=new Date(y,mo,1),last=new Date(y,mo+1,0);
  let h=`<div class="row"><button onclick="calMonth=new Date(${y},${mo-1},1);render()">前月</button><b class="grow" style="text-align:center">${y}年${mo+1}月</b><button onclick="calMonth=new Date(${y},${mo+1},1);render()">翌月</button></div><div class="cal" style="margin-top:8px">`;
  '日月火水木金土'.split('').forEach(w=>h+=`<div class="h">${w}</div>`);
  for(let i=0;i<first.getDay();i++)h+='<div></div>';
  for(let d=1;d<=last.getDate();d++){const k=ymd(new Date(y,mo,d));const dn=Object.keys(S.done[k]||{}).length;
    const ex=marks(k);
    h+=`<button class="${S.skips[k]?'sk':''} ${k===TODAY?'td':''} ${k===selDate?'sel':''} ${ex.length?'ex':''}" onclick="selDate='${k}';render()">${d}${S.skips[k]?'<span class="tag">スキップ</span>':''}${ex.map(e=>`<span class="tag">${e.t.slice(0,2)}</span>`).join('')}${dn?`<span class="tag">済${dn}</span>`:''}</button>`}
  h+='</div>';
  const k=selDate,dd=S.done[k]||{},exs=marks(k);
  h+=`<h2>${k}</h2><div class="card"><div class="row"><button class="${S.skips[k]?'pri':''}" onclick="toggleSkip('${k}')">${S.skips[k]?'スキップを解除':'この日をスキップ（試験・用事）'}</button></div>
  <div class="mu" style="margin-top:6px">スキップすると稼働日から除外され、残りの日にノルマが再配分されます。</div>
  ${exs.map(e=>`<div>${esc(e.n)}（${e.t}）</div>`).join('')}<div class="row" style="margin-top:8px"><input type="text" id="g_name" placeholder="目標名（例：英文法を終える）" style="flex:1"><button onclick="addGoal('${k}')">この日を目標日に登録</button></div>
  <h3 style="margin-top:10px">${k===TODAY?'今日の':'この日の'}完了</h3>${Object.keys(dd).length?Object.keys(dd).map(id=>{const m=S.mats.find(x=>x.id===id);return m?`<div>済 ${esc(m.name)} ${dd[id].amt}${esc(m.unit||'')}</div>`:''}).join(''):'<div class="mu">記録なし</div>'}
  ${k>=TODAY?`<h3 style="margin-top:10px">現在のペースの目安</h3>${S.mats.map(m=>{const pl=plan(m);return`<div class="mu">${esc(m.name)}：1日 約${pl.base}${esc(m.unit||'')}</div>`}).join('')||'<div class="mu">教材なし</div>'}`:''}
  <h3 style="margin-top:10px">メモ</h3><textarea data-d="${k}" oninput="memoSave(this)">${esc(S.memos[k]||'')}</textarea></div>`;
  return h}

function viewMats(){
  const m=editM==='new'?{id:uid(),name:'',type:'演習系',place:'どっちでもOK',rounds:3,total:100,unit:'p',min:30,r:1,p:0,first:false,exam:'',_new:1}:S.mats.find(x=>x.id===editM);
  let h='';
  if(m){h+=`<div class="card"><h3>${m._new?'教材を登録':'教材を編集'}</h3>
  <label>名前<input type="text" id="f_name" value="${esc(m.name)}"></label>
  <div class="row"><label class="grow">種別<select id="f_type">${['演習系','暗記系','作業系'].map(t=>`<option ${m.type===t?'selected':''}>${t}</option>`).join('')}</select></label>
  <label class="grow">実施場所<select id="f_place">${['屋外','家','どっちでもOK'].map(t=>`<option ${m.place===t?'selected':''}>${t}</option>`).join('')}</select></label></div>
  <div class="row"><label class="grow">1周の総量<input type="number" id="f_total" min="1" value="${m.total}"></label><label class="grow">単位<input type="text" id="f_unit" value="${esc(m.unit)}"></label></div>
  <div class="row"><label class="grow">周回数<input type="number" id="f_rounds" min="1" value="${m.rounds}"></label><label class="grow">所要(分/回)<input type="number" id="f_min" min="0" value="${m.min}"></label></div>
  <label class="row"><input type="checkbox" id="f_inf" ${m.inf?'checked':''} style="width:20px">周回数の上限なし（何周でも続ける）</label>
  <label>1日の量（固定）<input type="number" id="f_daily" min="0" value="${m.daily||0}"></label>
  <div class="mu">0なら目標日から自動で逆算します。数値を入れると、目標日までの日数に関係なくその量で進めます。上限なしの場合は1日の量が必要です（0なら1）。</div>
  <div class="row"><label class="grow">現在地：第<input type="number" id="f_r" min="1" value="${m.r}">周</label><label class="grow">終了済み<input type="number" id="f_p" min="0" value="${m.p}"></label></div>
  <label>完了の目標日<select id="f_exam"><option value="">優先の受験日</option>${S.exams.map(e=>`<option value="${e.id}" ${m.exam===e.id?'selected':''}>${esc(e.name)} ${e.goal||e.date}</option>`).join('')}${(S.goals||[]).map(g=>`<option value="g:${g.id}" ${m.exam==='g:'+g.id?'selected':''}>${esc(g.name)} ${g.date}</option>`).join('')}</select></label>
  <label class="row"><input type="checkbox" id="f_first" ${m.first?'checked':''} style="width:20px">帰宅後ファースト・タスクにする（暗記系）</label>
  <div class="row" style="margin-top:8px"><button class="pri" onclick="saveMat('${m.id}',${m._new?1:0})">保存</button><button onclick="editM=null;render()">キャンセル</button></div></div>`}
  else h+=`<button class="pri" onclick="editM='new';render()">＋ 教材・タスクを登録</button>`;
  h+=S.mats.map(x=>{const pl=plan(x);return`<div class="card"><div class="nm">${esc(x.name)} <span class="badge b-${x.type}">${x.type}</span> <span class="badge">${x.place}</span>${x.first?' <span class="badge">帰宅後ファースト</span>':''}</div>
  <div>現在地：第${x.r}周 ${x.p}/${x.total}${esc(x.unit)}（${x.inf?'周回数上限なし':'全'+x.rounds+'周'}）</div>
  <div class="mu">${x.inf?'':'目標 '+(targetOf(x)||'未設定')+' ・ 稼働日'+pl.days+'日 ・ '}次から1日 ${pl.base}${esc(x.unit)}${pl.fx?'（固定）':''}（${x.min}分）</div>
  <div class="row" style="margin-top:6px"><button class="sm" onclick="editM='${x.id}';render()">編集</button><button class="sm del" onclick="delMat('${x.id}')">削除</button></div></div>`}).join('');
  return h}
function saveMat(id,isNew){const g=i=>$('#'+i);const o={id,name:g('f_name').value.trim()||'無題',type:g('f_type').value,place:g('f_place').value,total:Math.max(1,+g('f_total').value||1),unit:g('f_unit').value,rounds:Math.max(1,+g('f_rounds').value||1),inf:g('f_inf').checked,daily:Math.max(0,+g('f_daily').value||0),min:+g('f_min').value||0,r:Math.max(1,+g('f_r').value||1),p:Math.max(0,+g('f_p').value||0),exam:g('f_exam').value,first:g('f_first').checked};
  if(isNew)S.mats.push(o);else Object.assign(S.mats.find(x=>x.id===id),o);editM=null;save();render()}
function delMat(id){if(confirm('削除しますか？')){S.mats=S.mats.filter(x=>x.id!==id);save();render()}}

/* ---- images (IndexedDB, online only) ---- */
let imgs=[];
function idb(){return new Promise((res,rej)=>{const q=indexedDB.open('sp_img',1);q.onupgradeneeded=()=>q.result.createObjectStore('i',{keyPath:'id'});q.onsuccess=()=>res(q.result);q.onerror=()=>rej()})}
async function imgAll(){try{const db=await idb();return await new Promise(r=>{const q=db.transaction('i').objectStore('i').getAll();q.onsuccess=()=>r(q.result);q.onerror=()=>r([])})}catch(e){return[]}}
async function imgPut(o){try{const db=await idb();db.transaction('i','readwrite').objectStore('i').put(o)}catch(e){}}
async function imgDel(id){try{const db=await idb();db.transaction('i','readwrite').objectStore('i').delete(id)}catch(e){}}
function shrink(file){return new Promise(res=>{const fr=new FileReader();fr.onload=()=>{const im=new Image();im.onload=()=>{const k=Math.min(1,1400/Math.max(im.width,im.height)),c=document.createElement('canvas');c.width=im.width*k;c.height=im.height*k;c.getContext('2d').drawImage(im,0,0,c.width,c.height);res(c.toDataURL('image/jpeg',.82))};im.src=fr.result};fr.readAsDataURL(file)})}
async function addImgs(el){for(const f of el.files){const data=await shrink(f);await imgPut({id:uid(),title:f.name.replace(/\.[^.]+$/,''),memo:'',tag:'',mat:'',pin:false,data,t:Date.now()})}el.value='';await loadImgs()}
async function loadImgs(){imgs=await imgAll();if(tab===3)render()}
function imgEdit(id,k,v){const o=imgs.find(x=>x.id===id);o[k]=v;imgPut(o);if(k==='pin'||k==='tag')render()}
function imgView(id){$('#vimg').src=imgs.find(x=>x.id===id).data;$('#viewer').style.display='block'}
async function imgRemove(id){if(confirm('この画像を削除しますか？')){await imgDel(id);loadImgs()}}

function viewMore(){
  let h=`<h2>画像保管庫</h2>`;
  if(!navigator.onLine)h+=`<div class="card mu">オンライン接続時に閲覧できます。他の機能には影響しません。</div>`;
  else{const tags=['全て',...new Set(imgs.map(i=>i.tag).filter(Boolean))];
    h+=`<div class="card"><input type="file" accept="image/*" multiple onchange="addImgs(this)">
    <div class="row" style="margin-top:8px">${tags.map(t=>`<button class="sm ${imgFilter===t?'pri':''}" onclick="imgFilter='${esc(t)}';render()">${esc(t)}</button>`).join('')}</div></div>`;
    const list=imgs.filter(i=>imgFilter==='全て'||i.tag===imgFilter).sort((a,b)=>(b.pin-a.pin)||b.t-a.t);
    h+=list.length?`<div class="grid">${list.map(i=>`<div class="card"><img src="${i.data}" alt="${esc(i.title)}" onclick="imgView('${i.id}')">
    <input type="text" value="${esc(i.title)}" placeholder="タイトル" onchange="imgEdit('${i.id}','title',this.value)">
    <details><summary>メモ・タグ・教材</summary>
    <input type="text" value="${esc(i.memo)}" placeholder="一言メモ" onchange="imgEdit('${i.id}','memo',this.value)">
    <input type="text" value="${esc(i.tag)}" placeholder="科目タグ" onchange="imgEdit('${i.id}','tag',this.value)">
    <select onchange="imgEdit('${i.id}','mat',this.value)"><option value="">教材なし</option>${S.mats.map(m=>`<option value="${m.id}" ${i.mat===m.id?'selected':''}>${esc(m.name)}</option>`).join('')}</select></details>
    <div class="row" style="margin-top:4px"><button class="sm ${i.pin?'pri':''}" onclick="imgEdit('${i.id}','pin',${!i.pin})">ピン</button><button class="sm del" onclick="imgRemove('${i.id}')">削除</button></div></div>`).join('')}</div>`:'<div class="mu">まだ画像がありません。</div>'}
  /* exams */
  const e=editE==='new'?{id:uid(),name:'',date:'',goal:'',pri:!S.exams.length,_new:1}:S.exams.find(x=>x.id===editE);
  h+=`<h2>受験日・受験校</h2>`;
  if(e)h+=`<div class="card"><label>受験校<input type="text" id="e_name" value="${esc(e.name)}"></label><div class="row"><label class="grow">受験日<input type="date" id="e_date" value="${e.date}"></label><label class="grow">目標日（任意）<input type="date" id="e_goal" value="${e.goal||''}"></label></div><div class="row" style="margin-top:8px"><button class="pri" onclick="saveExam('${e.id}',${e._new?1:0})">保存</button><button onclick="editE=null;render()">キャンセル</button></div></div>`;
  else h+=`<button onclick="editE='new';render()">＋ 受験校を追加</button>`;
  h+=S.exams.slice().sort((a,b)=>a.date.localeCompare(b.date)).map(x=>`<div class="card"><b>${esc(x.name)}</b> ${x.pri?'<span class="badge" style="color:var(--ac2)">優先</span>':''}<div class="mu">受験日 ${x.date||'未設定'} ／ 目標日 ${x.goal||'なし'}</div><div class="row" style="margin-top:6px"><button class="sm" onclick="setPri('${x.id}')">優先にする</button><button class="sm" onclick="editE='${x.id}';render()">編集</button><button class="sm del" onclick="delExam('${x.id}')">削除</button></div></div>`).join('');
  /* low motivation */
  h+=`<h2>教材の目標日</h2><div class="card"><div class="mu">教材の完了目標にする日付です（受験日以外も登録できます）。カレンダーの日付から登録することもできます。</div>${(S.goals||[]).map(g=>`<div class="row"><span class="grow">${esc(g.name)}　${g.date}</span><button class="sm del" onclick="delGoal('${g.id}')">削除</button></div>`).join('')}<div class="row" style="margin-top:8px"><input type="text" id="g2_name" placeholder="目標名" style="flex:1"><input type="date" id="g2_date" style="width:150px"><button onclick="addGoal2()">追加</button></div></div>`;
  h+=`<h2>やる気が出ない時にやること</h2><div class="card">${S.lows.map((l,i)=>`<div class="row"><span class="grow">・${esc(l)}</span><button class="sm del" onclick="S.lows.splice(${i},1);save();render()">×</button></div>`).join('')}
  <div class="row" style="margin-top:6px"><input type="text" id="low_in" class="grow" placeholder="低ハードルな行動を追加" style="flex:1"><button onclick="addLow()">追加</button></div>
  <button style="margin-top:8px" onclick="pickLow()">どれか1つ選んで</button></div>`;
  h+=`<h2>お祝い演出</h2><div class="card"><div class="row"><select id="c_lvl" onchange="S.cel.lvl=+this.value;save()">${[['0','なし'],['1','ひかえめ'],['2','にぎやか']].map(([v,t])=>`<option value="${v}" ${+S.cel.lvl===+v?'selected':''}>${t}</option>`).join('')}</select><input type="text" value="${esc(S.cel.msg)}" onchange="S.cel.msg=this.value;save()" style="flex:1"><button onclick="celebrate()">試す</button></div></div>`;
  h+=`<h2>メモ一覧</h2>${Object.keys(S.memos).filter(k=>S.memos[k]).sort().reverse().map(k=>`<div class="card"><div class="mu">${k}</div>${esc(S.memos[k]).replace(/\n/g,'<br>')}</div>`).join('')||'<div class="mu">メモはまだありません。</div>'}`;
  return h}
function saveExam(id,isNew){const o={id,name:$('#e_name').value.trim()||'無題',date:$('#e_date').value,goal:$('#e_goal').value};if(isNew){o.pri=!S.exams.length;S.exams.push(o)}else Object.assign(S.exams.find(x=>x.id===id),o);editE=null;save();render()}
function addGoal(k){const n=($('#g_name').value||'').trim()||'目標';S.goals.push({id:uid(),name:n,date:k});save();render()}
function addGoal2(){const d=$('#g2_date').value;if(!d)return toast('日付を入れてください');S.goals.push({id:uid(),name:($('#g2_name').value||'').trim()||'目標',date:d});save();render()}
function delGoal(id){if(confirm('削除しますか？')){S.goals=S.goals.filter(g=>g.id!==id);S.mats.forEach(m=>{if(m.exam==='g:'+id)m.exam=''});save();render()}}
function setPri(id){S.exams.forEach(e=>e.pri=e.id===id);save();render()}
function delExam(id){if(confirm('削除しますか？')){S.exams=S.exams.filter(x=>x.id!==id);save();render()}}
function addLow(){const v=$('#low_in').value.trim();if(v){S.lows.push(v);save();render()}}
function pickLow(){if(S.lows.length)toast(S.lows[Math.floor(Math.random()*S.lows.length)])}

/* ---- render ---- */
function render(){
  const a=document.activeElement;if(a&&/INPUT|TEXTAREA|SELECT/.test(a.tagName)&&a.type!=='checkbox'&&a.type!=='file'&&tab!==0)return renderNow();
  renderNow()}
function cdOpts(){const o=[];S.exams.forEach(e=>{if(e.goal)o.push({k:e.id+'|goal',l:e.name+'の目標日',d:e.goal});if(e.date)o.push({k:e.id+'|date',l:e.name+'の受験日',d:e.date})});(S.goals||[]).forEach(g=>{if(g.date)o.push({k:'g:'+g.id,l:g.name,d:g.date})});return o}
function cdHTML(){const o=cdOpts();
  if(!o.length)return`<span class="mu">その他タブの「受験日・受験校」に目標日を登録すると、ここにカウントダウンが出ます。</span>`;
  let c=o.find(x=>x.k===S.cd);
  if(!c){const up=o.filter(x=>x.d>=TODAY).sort((a,b)=>a.d.localeCompare(b.d));c=up[0]||o[0]}
  const n=Math.round((pd(c.d)-pd(TODAY))/864e5);
  const body=n>0?`${esc(c.l)}まであと<span class="n mc">${n}</span>日`:n===0?`${esc(c.l)}は<span class="n mc">今日</span>です`:`${esc(c.l)}から<span class="n mc">${-n}</span>日経過`;
  return`<span>${body}</span><select aria-label="カウントダウンの目標" onchange="S.cd=this.value;save();render()">${o.map(x=>`<option value="${x.k}" ${x.k===c.k?'selected':''}>${esc(x.l)}（${x.d}）</option>`).join('')}</select>`}
function renderNow(){
  $('#cd').innerHTML=cdHTML();
  $('#app').innerHTML=[viewToday,viewCal,viewMats,viewMore][tab]();
  $('#nav').innerHTML=['今日やること','カレンダー','教材一覧','その他'].map((t,i)=>`<button class="${tab===i?'on':''}" onclick="setTab(${i})">${t}</button>`).join('')}
addEventListener('online',()=>{loadImgs()});addEventListener('offline',()=>render());
render();if(navigator.onLine)loadImgs();
</script></body></html>
