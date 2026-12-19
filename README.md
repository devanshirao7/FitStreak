<!DOCTYPE html>
<html lang="en"><head><meta charset="utf-8"><title>FitStreak</title>
<meta name="claude:search" content="FitStreak is a mobile-style fitness tracker for students. Log activities, set a weekly active-minutes goal, see a progress ring, daily chart, streaks, badges, smart alerts and a workout timer. Data stays in the browser. Similar to a habit or workout tracker app.">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<style>
:root{--bg:#f2f6f3;--card:#fff;--tx:#17251d;--mu:#62736a;--ac:#12a066;--ac2:#e3f4ea;--bd:#dde6e0;--warn:#fff3dc;--wt:#85560a;--bad:#c9382a;--hd:linear-gradient(135deg,#12a066,#0b7a8a);box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media(prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#0f1713;--card:#18231d;--tx:#e8f1ec;--mu:#9bada2;--ac:#3ddc97;--ac2:#1d3a2c;--bd:#2a3b31;--warn:#3a2f14;--wt:#ffd27a;--bad:#ff7b6b;--hd:linear-gradient(135deg,#0d6e47,#0a5663);color-scheme:dark}}
:root[data-theme="dark"]{--bg:#0f1713;--card:#18231d;--tx:#e8f1ec;--mu:#9bada2;--ac:#3ddc97;--ac2:#1d3a2c;--bd:#2a3b31;--warn:#3a2f14;--wt:#ffd27a;--bad:#ff7b6b;--hd:linear-gradient(135deg,#0d6e47,#0a5663);color-scheme:dark}
html{scroll-padding-top:env(safe-area-inset-top,0px);height:100%}*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--tx);font:16px/1.4 system-ui,-apple-system,Segoe UI,Roboto,sans-serif;min-height:100%}
header{background:var(--hd);color:#fff;padding:18px 16px 54px;border-radius:0 0 26px 26px}
.hi{max-width:640px;margin:auto;display:flex;justify-content:space-between;align-items:center}
h1{font-size:1.4rem;margin:0}.sub{opacity:.85;font-size:.85rem}
.chip{background:rgba(255,255,255,.2);padding:6px 12px;border-radius:20px;font-weight:700;white-space:nowrap}
main{max-width:640px;margin:-36px auto 0;padding:0 14px 100px}
.card{background:var(--card);border:1px solid var(--bd);border-radius:18px;padding:14px;margin-bottom:12px;box-shadow:0 2px 8px rgba(0,0,0,.05)}
h2{font-size:1rem;margin:0 0 10px}.v{display:none}.v.on{display:block}
.alert{background:var(--warn);color:var(--wt);padding:11px 13px;border-radius:14px;margin-bottom:8px;font-size:.92rem;border:1px solid var(--bd)}.alert.ok{background:var(--ac2);color:var(--tx)}
.ringw{display:flex;align-items:center;gap:16px}.ring{position:relative;width:128px;height:128px;flex:none}.ring svg{transform:rotate(-90deg)}
.ring div{position:absolute;inset:0;display:flex;flex-direction:column;align-items:center;justify-content:center}.ring b{font-size:1.7rem}.ring small{color:var(--mu)}
.st{display:grid;grid-template-columns:1fr 1fr;gap:8px;flex:1}.st div{background:var(--ac2);border-radius:12px;padding:8px 10px}.st b{display:block;font-size:1.25rem;color:var(--ac)}.st span{font-size:.75rem;color:var(--mu)}
.bar{height:12px;background:var(--ac2);border-radius:8px;overflow:hidden;margin-top:12px}.bar i{display:block;height:100%;background:var(--ac);transition:width .4s}
.cols{display:flex;gap:6px;align-items:flex-end;height:120px}.col{flex:1;display:flex;flex-direction:column;align-items:center;justify-content:flex-end;height:100%;font-size:.7rem;color:var(--mu)}
.col i{display:block;width:100%;background:var(--ac);border-radius:6px 6px 2px 2px;min-height:3px;opacity:.85}.col.t span{color:var(--ac);font-weight:700}
.row{display:grid;grid-template-columns:96px 1fr 38px;gap:8px;align-items:center;margin:7px 0;font-size:.88rem}.row .t{background:var(--ac2);border-radius:6px;height:16px}.row .t i{display:block;height:100%;background:var(--ac);border-radius:6px}
label{display:block;font-size:.8rem;color:var(--mu);margin-bottom:3px}
input,select,button{font:inherit;width:100%;padding:10px;border-radius:12px;border:1px solid var(--bd);background:var(--bg);color:var(--tx);min-height:46px}
button{background:var(--ac);color:#fff;border:0;font-weight:700;cursor:pointer}button.sec{background:var(--ac2);color:var(--tx);border:1px solid var(--bd)}button.sm{width:auto;min-height:36px;padding:6px 12px;font-size:.85rem}button.del{background:transparent;color:var(--bad);border:1px solid var(--bd)}
.f{display:grid;grid-template-columns:1fr 1fr;gap:10px}.f .w{grid-column:1/-1}.err{color:var(--bad);font-size:.85rem;min-height:1.2em;margin-top:6px}
.tm{text-align:center}.tm .big{font-size:2.6rem;font-weight:800;font-variant-numeric:tabular-nums;margin:2px 0 10px}.tm .b3{display:grid;grid-template-columns:2fr 1fr 2fr;gap:8px}
.item{display:flex;gap:10px;align-items:center;border-top:1px solid var(--bd);padding:10px 0}.item .em{font-size:1.5rem;background:var(--ac2);border-radius:12px;width:44px;height:44px;display:flex;align-items:center;justify-content:center;flex:none}
.item .in{flex:1;min-width:0}.item small{color:var(--mu)}.acts{display:flex;gap:6px}
.bg{display:grid;grid-template-columns:1fr 1fr;gap:10px}.badge{text-align:center;padding:12px 8px;border-radius:14px;background:var(--ac2);border:1px solid var(--bd)}.badge.lock{filter:grayscale(1);opacity:.5}.badge .ic{font-size:2rem}.badge small{display:block;color:var(--mu);font-size:.75rem}
nav{position:fixed;left:0;right:0;bottom:0;background:var(--card);border-top:1px solid var(--bd);display:flex;padding:6px 6px calc(6px + env(safe-area-inset-bottom,0px));z-index:5}
nav button{background:none;color:var(--mu);flex:1;font-size:.72rem;padding:4px;min-height:48px;border-radius:12px;font-weight:600}nav button span{display:block;font-size:1.3rem}nav button.on{color:var(--ac);background:var(--ac2)}
#toast{position:fixed;left:50%;transform:translateX(-50%);bottom:calc(84px + env(safe-area-inset-bottom,0px));background:var(--tx);color:var(--bg);padding:10px 16px;border-radius:24px;z-index:9;display:none;max-width:90%;text-align:center}
</style></head><body>
<header><div class="hi"><div><h1>🔥 FitStreak</h1><div class="sub" id="hs">Move a little every day</div></div><div class="chip" id="chip">0 🔥</div></div></header>
<main>
<section class="v on" id="v-home">
<div id="alerts"></div>
<div class="card"><h2>This week (last 7 days)</h2><div class="ringw"><div class="ring"><svg width="128" height="128" viewBox="0 0 128 128"><circle cx="64" cy="64" r="54" fill="none" stroke="var(--ac2)" stroke-width="13"/><circle id="rg" cx="64" cy="64" r="54" fill="none" stroke="var(--ac)" stroke-width="13" stroke-linecap="round" stroke-dasharray="339.3" stroke-dashoffset="339.3" style="transition:stroke-dashoffset .5s"/></svg><div><b id="tot">0</b><small id="gl">of 300 min</small></div></div>
<div class="st"><div><b id="days">0/7</b><span>active days</span></div><div><b id="stk">0</b><span>day streak</span></div><div><b id="pct">0%</b><span>of goal</span></div><div><b id="avg">0</b><span>avg min/day</span></div></div></div>
<div class="bar"><i id="pb" style="width:0"></i></div>
<div style="display:flex;gap:8px;align-items:end;margin-top:12px"><div style="flex:1"><label for="goal">Weekly goal (minutes)</label><input id="goal" type="number" min="1" inputmode="numeric"></div><button class="sec sm" id="sg" style="min-height:46px">Set goal</button></div><div class="err" id="ge"></div></div>
<div class="card"><h2>Minutes per day</h2><div class="cols" id="dc"></div></div>
<div class="card"><h2>Minutes by activity</h2><div id="chart"></div></div>
<button class="sec" id="demo">Load sample data</button>
</section>
<section class="v" id="v-log">
<div class="card tm"><h2>⏱ Workout timer</h2><div class="big" id="td">00:00</div><div class="b3"><button id="ts">Start</button><button class="sec" id="tr">Reset</button><button class="sec" id="tl">Log it</button></div></div>
<div class="card"><h2 id="ft">Add an entry</h2><div class="f"><div><label for="d">Date</label><input id="d" type="date"></div><div><label for="a">Activity</label><select id="a"></select></div><div><label for="m">Minutes</label><input id="m" type="number" min="1" inputmode="numeric" placeholder="e.g. 30"></div><div><label for="e">Energy after</label><select id="e"></select></div></div>
<div class="err" id="fe"></div><div class="f"><button id="sv" class="w">Add entry</button><button class="sec w" id="cn" hidden>Cancel</button></div></div>
</section>
<section class="v" id="v-hist"><div class="card"><h2>Filter</h2><div class="f"><div class="w"><label for="fa">Activity</label><select id="fa"></select></div><div><label for="f1">From</label><input id="f1" type="date"></div><div><label for="f2">To</label><input id="f2" type="date"></div><button class="sec w" id="fc">Clear filters</button></div></div>
<div class="card"><h2 id="hc">History</h2><div id="list"></div></div></section>
<section class="v" id="v-badge"><div class="card"><h2>Badges and milestones</h2><div class="bg" id="bgs"></div></div></section>
</main>
<div id="toast"></div>
<nav id="nav"><button data-v="home" class="on"><span>🏠</span>Home</button><button data-v="log"><span>➕</span>Log</button><button data-v="hist"><span>📋</span>History</button><button data-v="badge"><span>🏅</span>Badges</button></nav>
<script>
const ACTS={Walking:"🚶",Running:"🏃",Cycling:"🚴",Sports:"⚽",Gym:"🏋️",Yoga:"🧘",Swimming:"🏊",Dance:"💃",Other:"✨"};
const $=id=>document.getElementById(id);
let entries=[],goal=300,editId=null,pend=null,earned=[],tAcc=0,tRun=0,tInt=null;
const iso=d=>{const z=n=>String(n).padStart(2,"0");return d.getFullYear()+"-"+z(d.getMonth()+1)+"-"+z(d.getDate())};
const today=()=>iso(new Date());
const P=s=>{const [y,m,d]=s.split("-").map(Number);return [y,m,d]};
const addDays=(s,n)=>{const [y,m,d]=P(s);return iso(new Date(y,m-1,d+n))};
const diff=(a,b)=>{const f=s=>Date.UTC(...(([y,m,d])=>[y,m-1,d])(P(s)));return Math.round((f(a)-f(b))/864e5)};
function load(){try{entries=JSON.parse(localStorage.getItem("fs_entries")||"[]");goal=+localStorage.getItem("fs_goal")||300;earned=JSON.parse(localStorage.getItem("fs_badges")||"[]")}catch(e){entries=[]}}
function save(){try{localStorage.setItem("fs_entries",JSON.stringify(entries));localStorage.setItem("fs_goal",goal);localStorage.setItem("fs_badges",JSON.stringify(earned))}catch(e){}}
const esc=s=>String(s).replace(/[&<>"]/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;"}[c]));
function validDate(s){if(!/^\d{4}-\d{2}-\d{2}$/.test(s))return false;const [y,m,d]=P(s),t=new Date(y,m-1,d);return t.getFullYear()===y&&t.getMonth()===m-1&&t.getDate()===d}
function toast(t){const e=$("toast");e.textContent=t;e.style.display="block";clearTimeout(toast.h);toast.h=setTimeout(()=>e.style.display="none",3200)}
function show(v){document.querySelectorAll(".v").forEach(s=>s.classList.toggle("on",s.id==="v-"+v));document.querySelectorAll("#nav button").forEach(b=>b.classList.toggle("on",b.dataset.v===v));window.scrollTo(0,0)}
function stats(){
 const t=today(),st=addDays(t,-6),wk=entries.filter(e=>e.date>=st&&e.date<=t);
 const total=wk.reduce((s,e)=>s+e.minutes,0),dset=new Set(entries.map(e=>e.date));
 let c=dset.has(t)?t:addDays(t,-1),streak=0;while(dset.has(c)){streak++;c=addDays(c,-1)}
 return{t,st,wk,total,act:new Set(wk.map(e=>e.date)).size,streak,all:entries.reduce((s,e)=>s+e.minutes,0),types:new Set(entries.map(e=>e.activity)).size}}
function badges(s){return[
 ["🌱","First step","Log your first activity",entries.length>=1],["🔥","3-day streak","Be active 3 days in a row",s.streak>=3],["⚡","7-day streak","A full week in a row",s.streak>=7],
 ["💯","100 minute week","100+ minutes in 7 days",s.total>=100],["🎯","Goal crusher","Reach your weekly goal",s.total>=goal&&entries.length>0],["🏆","500 minutes","500 minutes logged overall",s.all>=500],
 ["🧭","Explorer","Try 4 different activities",s.types>=4],["📅","5 active days","Active on 5 of the last 7 days",s.act>=5]]}
function render(){
 const s=stats(),{t}=s,rem=goal-s.total;
 $("tot").textContent=s.total;$("gl").textContent="of "+goal+" min";$("days").textContent=s.act+"/7";$("stk").textContent=s.streak;
 $("pct").textContent=Math.round(s.total/goal*100)+"%";$("avg").textContent=Math.round(s.total/7);
 const f=Math.min(1,s.total/goal);$("rg").style.strokeDashoffset=339.3*(1-f);$("pb").style.width=f*100+"%";
 $("chip").textContent=s.streak+" 🔥";$("hs").textContent=s.streak?s.streak+"-day streak. Keep it going!":"Move a little every day";
 // alerts
 let al=[];
 if(!entries.length)al.push(["","No activity logged yet. Tap Log to add your first entry!"]);
 else{const last=entries.reduce((m,e)=>e.date>m?e.date:m,"0000"),gap=diff(t,last);if(gap>=3)al.push(["","No activity logged for "+gap+" days. Time to move!"])}
 if(rem>0)al.push(["","You’re "+rem+" minutes short of this week’s goal."]);else al.push(["ok","🎉 Goal reached! You’re "+(-rem)+" minutes past this week’s goal."]);
 if(s.streak>0&&!entries.some(e=>e.date===t))al.push(["ok","🔥 You have a "+s.streak+"-day streak. Log today to keep it alive!"]);
 $("alerts").innerHTML=al.map(a=>`<div class="alert ${a[0]}">${a[1]}</div>`).join("");
 // daily chart
 const dm=[];for(let i=6;i>=0;i--){const d=addDays(t,-i);dm.push([d,s.wk.filter(e=>e.date===d).reduce((x,e)=>x+e.minutes,0)])}
 const mx=Math.max(1,...dm.map(x=>x[1]));
 $("dc").innerHTML=dm.map(([d,m])=>{const [y,mo,da]=P(d);return`<div class="col ${d===t?"t":""}"><span>${m||""}</span><i style="height:${m/mx*80}%"></i><span>${"SMTWTFS"[new Date(y,mo-1,da).getDay()]}</span></div>`}).join("");
 const by={};s.wk.forEach(e=>by[e.activity]=(by[e.activity]||0)+e.minutes);
 const ks=Object.keys(by).sort((a,b)=>by[b]-by[a]),m2=Math.max(1,...Object.values(by));
 $("chart").innerHTML=ks.length?ks.map(k=>`<div class="row"><span>${ACTS[k]||""} ${esc(k)}</span><div class="t"><i style="width:${by[k]/m2*100}%"></i></div><b>${by[k]}</b></div>`).join(""):'<small style="color:var(--mu)">No activity in the last 7 days.</small>';
 // badges
 const B=badges(s);$("bgs").innerHTML=B.map(b=>`<div class="badge ${b[3]?"":"lock"}"><div class="ic">${b[0]}</div><b>${b[1]}</b><small>${b[2]}</small></div>`).join("");
 const nw=B.filter(b=>b[3]&&!earned.includes(b[1]));if(nw.length){earned.push(...nw.map(b=>b[1]));save();if(renderReady)toast("🏅 Badge unlocked: "+nw.map(b=>b[1]).join(", "))}
 // history
 const fa=$("fa").value,f1=$("f1").value,f2=$("f2").value;
 const L=entries.filter(e=>(!fa||e.activity===fa)&&(!f1||e.date>=f1)&&(!f2||e.date<=f2)).sort((a,b)=>b.date.localeCompare(a.date)||b.id-a.id);
 $("hc").textContent="History ("+L.length+")";
 $("list").innerHTML=L.length?L.map(e=>`<div class="item"><div class="em">${ACTS[e.activity]||"✨"}</div><div class="in"><b>${esc(e.activity)}</b> · ${e.minutes} min<br><small>${e.date} · energy ${e.energy}/5</small></div><div class="acts"><button class="sec sm" data-ed="${e.id}">Edit</button><button class="del sm" data-del="${e.id}">${pend==e.id?"Sure?":"Delete"}</button></div></div>`).join(""):'<p style="color:var(--mu)">No entries to show.</p>';
}
let renderReady=false;
function reset(){editId=null;$("d").value=today();$("m").value="";$("a").selectedIndex=0;$("e").value="3";$("sv").textContent="Add entry";$("ft").textContent="Add an entry";$("cn").hidden=true;$("fe").textContent=""}
$("sv").onclick=()=>{
 const date=$("d").value,mn=$("m").value.trim(),n=Number(mn);let er="";
 if(!date)er="Please choose a date.";else if(!validDate(date))er="That date is not valid.";else if(date>today())er="Date can’t be in the future.";else if(date<"2000-01-01")er="Date is too far in the past.";
 else if(mn==="")er="Please enter the minutes.";else if(!isFinite(n)||n<=0)er="Minutes must be a positive number.";else if(!Number.isInteger(n))er="Minutes must be a whole number.";else if(n>1440)er="Minutes can’t exceed 1440 in a day.";
 if(er){$("fe").textContent=er;return}
 const rec={date,activity:$("a").value,minutes:n,energy:+$("e").value},was=editId;
 if(was){const i=entries.findIndex(e=>e.id===was);entries[i]={...entries[i],...rec}}else entries.push({id:Date.now()+Math.floor(Math.random()*1e3),...rec});
 save();reset();render();toast(was?"Entry updated ✓":"Entry added ✓");show(was?"hist":"home")};
$("cn").onclick=()=>{reset();show("hist")};
$("sg").onclick=()=>{const g=Number($("goal").value);if(!isFinite(g)||g<=0||!Number.isInteger(g)||g>10080){$("ge").textContent="Enter a whole number of minutes (1 to 10080).";return}$("ge").textContent="";goal=g;save();render();toast("Goal set to "+g+" minutes")};
$("list").onclick=ev=>{const b=ev.target.closest("button");if(!b)return;
 if(b.dataset.del){const id=b.dataset.del;if(pend===id){entries=entries.filter(e=>String(e.id)!==id);pend=null;if(String(editId)===id)reset();save();render();toast("Entry deleted")}else{pend=id;render();setTimeout(()=>{if(pend===id){pend=null;render()}},3000)}}
 if(b.dataset.ed){const e=entries.find(x=>String(x.id)===b.dataset.ed);editId=e.id;$("d").value=e.date;$("a").value=e.activity;$("m").value=e.minutes;$("e").value=e.energy;$("sv").textContent="Save changes";$("ft").textContent="Edit entry";$("cn").hidden=false;$("fe").textContent="";show("log")}};
["fa","f1","f2"].forEach(i=>$(i).onchange=render);
$("fc").onclick=()=>{$("fa").value="";$("f1").value="";$("f2").value="";render()};
$("nav").onclick=e=>{const b=e.target.closest("button");if(b)show(b.dataset.v)};
$("demo").onclick=()=>{const t=today();[[0,"Walking",25,4],[1,"Cycling",40,5],[2,"Sports",60,4],[3,"Running",30,3],[4,"Yoga",20,4],[5,"Dance",35,5],[9,"Walking",35,3]].forEach((s,i)=>entries.push({id:Date.now()+i,date:addDays(t,-s[0]),activity:s[1],minutes:s[2],energy:s[3]}));save();render();toast("Sample data loaded")};
// timer
const el=()=>tAcc+(tRun?Date.now()-tRun:0);
function tick(){const s=Math.floor(el()/1e3);$("td").textContent=String(Math.floor(s/60)).padStart(2,"0")+":"+String(s%60).padStart(2,"0")}
$("ts").onclick=()=>{if(tRun){tAcc+=Date.now()-tRun;tRun=0;clearInterval(tInt);$("ts").textContent="Resume"}else{tRun=Date.now();tInt=setInterval(tick,500);$("ts").textContent="Pause"}tick()};
$("tr").onclick=()=>{tAcc=0;tRun=0;clearInterval(tInt);$("ts").textContent="Start";tick()};
$("tl").onclick=()=>{const m=Math.ceil(el()/6e4);if(m<1){toast("Run the timer first");return}$("m").value=m;$("d").value=today();$("fe").textContent="";toast("Timer added "+m+" min. Pick an activity and save.")};
// init
$("a").innerHTML=Object.keys(ACTS).map(a=>`<option>${a}</option>`).join("");$("e").innerHTML=[1,2,3,4,5].map(n=>`<option ${n==3?"selected":""}>${n}</option>`).join("");
$("fa").innerHTML='<option value="">All activities</option>'+Object.keys(ACTS).map(a=>`<option>${a}</option>`).join("");
load();$("goal").value=goal;reset();render();renderReady=true;
</script></body></html>