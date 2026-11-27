<!doctype html>
<html lang="bn">
<head>
<meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<meta name="theme-color" content="#123c32">
<title>সুপার ইলেভেন সমবায় সমিতি</title>
<style>
:root{--green:#123c32;--green2:#1d6653;--bg:#f3f6f4;--line:#dce5df;--ink:#17231e;--muted:#66756d}
*{box-sizing:border-box}body{margin:0;background:var(--bg);font-family:system-ui,"Noto Sans Bengali",sans-serif;color:var(--ink)}
header{background:var(--green);color:white;padding:18px 16px 16px}header h1{font-size:21px;margin:0 0 4px}header p{margin:0;color:#d2e5dc;font-size:12px}
main{max-width:900px;margin:auto;padding:14px 14px 90px}.notice{background:#fff7df;border:1px solid #ead79d;color:#654f14;border-radius:12px;padding:11px 12px;font-size:12px;line-height:1.6;margin-bottom:14px}
.stats{display:grid;grid-template-columns:repeat(2,1fr);gap:10px}.stat,.panel{background:white;border:1px solid var(--line);border-radius:14px;padding:14px}.stat small{color:var(--muted)}.stat strong{display:block;font-size:23px;margin-top:5px;color:var(--green)}
h2{font-size:17px;margin:20px 0 10px}.grid{display:grid;grid-template-columns:repeat(2,1fr);gap:9px}.tile{border:1px solid var(--line);background:white;border-radius:13px;padding:14px;text-align:left;font:inherit;color:var(--ink);cursor:pointer}.tile b{display:block;margin-bottom:4px}.tile span{font-size:12px;color:var(--muted)}
nav{position:fixed;bottom:0;left:0;right:0;background:white;border-top:1px solid var(--line);display:flex;justify-content:space-around;padding:8px 2px calc(8px + env(safe-area-inset-bottom));z-index:4}
nav button{border:0;background:none;color:var(--muted);font-size:11px;padding:5px 8px}nav button.active{color:var(--green);font-weight:700}
.view{display:none}.view.active{display:block}.row{display:flex;gap:8px;flex-wrap:wrap}.row>*{flex:1;min-width:120px}
label{display:block;font-size:13px;margin:10px 0 5px;color:#35453d}input,select{width:100%;padding:11px;border:1px solid #cbd8d0;border-radius:9px;font:inherit;background:white}
.btn{background:var(--green2);color:white;border:0;border-radius:9px;padding:11px 15px;font:inherit;font-weight:600;margin-top:12px;cursor:pointer}.btn.secondary{background:#e8f0eb;color:var(--green)}.btn.danger{background:#a33434}
table{width:100%;border-collapse:collapse;font-size:12px;margin-top:10px}td,th{padding:9px 6px;border-bottom:1px solid var(--line);text-align:left}th{color:var(--muted);font-weight:600}
.pill{display:inline-block;padding:3px 8px;border-radius:20px;background:#e8f2ec;color:var(--green);font-size:11px}
.empty{color:var(--muted);font-size:13px;padding:16px 0}
#login{max-width:420px;margin:45px auto;padding:20px;background:white;border:1px solid var(--line);border-radius:16px}
footer{font-size:11px;color:var(--muted);text-align:center;margin-top:20px}
@media(min-width:650px){.stats{grid-template-columns:repeat(4,1fr)}.grid{grid-template-columns:repeat(4,1fr)}}
</style>
</head>
<body>
<header><h1>সুপার ইলেভেন সমবায় সমিতি</h1><p>মাইক্রোক্রেডিট ব্যবস্থাপনা · প্রাথমিক ডেমো</p></header>
<div id="login">
<h2 style="margin-top:0">অ্যাডমিন লগইন (ডেমো)</h2>
<label>ব্যবহারকারীর নাম</label><input id="uname" value="admin">
<label>পাসওয়ার্ড</label><input id="upass" type="password" placeholder="ডেমো পাসওয়ার্ড">
<button class="btn" onclick="login()">লগইন</button>
<p style="font-size:12px;color:#66756d">ডেমো প্রবেশ: admin / 123456</p>
</div>
<main id="app" hidden>
<div class="notice"><b>পরীক্ষামূলক সংস্করণ:</b> এটি অফলাইন UI প্রোটোটাইপ। এখানে বাস্তব NID, সদস্যের ব্যক্তিগত তথ্য বা প্রকৃত আর্থিক লেনদেন দেবেন না। নিরাপদ বহু-ব্যবহারকারী লগইন, এনক্রিপশন, সার্ভার সিঙ্ক ও APK প্রকাশের আগে ব্যাকএন্ড তৈরি ও নিরাপত্তা পরীক্ষা প্রয়োজন।</div>
<section id="dashboard" class="view active">
<div class="stats">
<div class="stat"><small>সক্রিয় সদস্য</small><strong id="countMembers">০</strong></div>
<div class="stat"><small>মোট ঋণ বিতরণ</small><strong id="sumLoans">৳০</strong></div>
<div class="stat"><small>আজকের আদায়</small><strong id="sumToday">৳০</strong></div>
<div class="stat"><small>হাতে নগদ (ডেমো)</small><strong id="cash">৳০</strong></div>
</div>
<h2>দ্রুত কাজ</h2>
<div class="grid">
<button class="tile" onclick="show('members')"><b>＋ সদস্য ভর্তি</b><span>সদস্য তালিকা ও কেন্দ্র</span></button>
<button class="tile" onclick="show('loans')"><b>৳ ঋণ বিতরণ</b><span>১০ মাসের ঋণ হিসাব</span></button>
<button class="tile" onclick="show('collection')"><b>⇩ কিস্তি আদায়</b><span>অগ্রিম কিস্তিসহ</span></button>
<button class="tile" onclick="show('savings')"><b>▣ সঞ্চয়</b><span>জমা ও উত্তোলন</span></button>
</div>
<h2>নীতিমালা</h2><div class="panel" style="font-size:13px;line-height:1.9">প্রতি কেন্দ্রে সর্বোচ্চ ১২ জন · ভর্তি ফি ৳২০ · পাশবই ৳৫০ · প্রতি ৳১০০ ঋণে মোট পরিশোধ ৳১২০ · মেয়াদ ১০ মাস · বীমা ৳১/প্রতি ৳১০০।</div>
</section>
<section id="members" class="view">
<h2>সদস্য ব্যবস্থাপনা</h2><div class="panel">
<div class="row"><div><label>সদস্যের নাম</label><input id="mname" placeholder="নাম"></div><div><label>কেন্দ্র</label><input id="mcenter" placeholder="কেন্দ্রের নাম"></div></div>
<label>পরীক্ষামূলক সদস্য কোড (বাস্তব NID নয়)</label><input id="mnid" placeholder="যেমন DEMO-001">
<button class="btn" onclick="addMember()">সদস্য যোগ করুন</button><div id="memberMsg"></div>
</div><div class="panel" style="margin-top:12px"><b>সদস্য তালিকা</b><div id="memberList" class="empty">এখনো কোনো ডেমো সদস্য নেই।</div></div>
</section>
<section id="loans" class="view">
<h2>ঋণ বিতরণ</h2><div class="panel">
<label>সদস্য</label><select id="loanMember"></select>
<label>ঋণের পরিমাণ (টাকা)</label><input id="loanAmount" type="number" min="100" step="100" placeholder="যেমন ১০০০০">
<p style="font-size:12px;color:#66756d">স্বয়ংক্রিয় হিসাব: ১০ মাসে মোট আদায় = মূলধন × ১.২০; মাসিক টার্গেট = মোট আদায় ÷ ১০; বীমা = মূলধন ÷ ১০০।</p>
<div id="loanPreview" class="pill">ঋণের পরিমাণ লিখুন</div><br><button class="btn" onclick="addLoan()">ডেমো ঋণ যোগ করুন</button><div id="loanList"></div>
</div></section>
<section id="collection" class="view">
<h2>কিস্তি আদায়</h2><div class="panel"><label>ঋণ নির্বাচন</label><select id="collectLoan"></select><label>আদায়ের পরিমাণ</label><input id="collectAmount" type="number" min="1" placeholder="টাকা"><button class="btn" onclick="collect()">আদায় সংরক্ষণ</button><div id="collectionList"></div></div>
</section>
<section id="savings" class="view">
<h2>সঞ্চয় ব্যবস্থাপনা</h2><div class="panel"><label>সদস্য</label><select id="savingMember"></select><div class="row"><div><label>লেনদেন</label><select id="savingType"><option value="in">সঞ্চয় জমা</option><option value="out">সঞ্চয় উত্তোলন</option></select></div><div><label>পরিমাণ</label><input id="savingAmount" type="number" min="1"></div></div><button class="btn" onclick="saveSaving()">সংরক্ষণ</button><div id="savingList"></div></div>
</section>
<section id="reports" class="view">
<h2>রিপোর্ট ও ক্লোজিং</h2><div class="grid"><div class="panel"><b>MIS</b><p style="font-size:12px;color:#66756d">সদস্য, ঋণ ও আদায়ের সারসংক্ষেপ (ডেমো)</p></div><div class="panel"><b>AIS</b><p style="font-size:12px;color:#66756d">আয়-ব্যয়ের হিসাবের কাঠামো (ডেমো)</p></div></div>
<div class="panel" style="margin-top:10px"><b>কেন্দ্রভিত্তিক কালেকশন সিট</b><div id="centerReport" class="empty">তথ্য নেই।</div><button class="btn secondary" onclick="window.print()">রিপোর্ট প্রিন্ট</button></div>
<div class="panel" style="margin-top:10px"><b>দৈনিক ক্লোজিং</b><p style="font-size:12px;color:#66756d">ডেমোতে আজকের কার্যক্রম বন্ধ হিসেবে চিহ্নিত হবে। চূড়ান্ত অ্যাপে অনুমোদন ও পুনরায় খোলার অডিট-লগ থাকবে।</p><button class="btn" onclick="closeDay()">আজকের কাজ ক্লোজ করুন</button><div id="closeMsg"></div></div>
</section>
<section id="settings" class="view"><h2>সেটিংস</h2><div class="panel"><b>সমিতির নিয়ম</b><p style="font-size:13px;line-height:1.9">প্রতি কেন্দ্রে সদস্যসীমা: ১২<br>ভর্তি ফি: ৳২০<br>পাশবই ফি: ৳৫০<br>ঋণ পরিশোধ: ১০ মাসে ১২০%<br>বীমা: ১% (প্রতি ৳১০০-এ ৳১)</p><p style="font-size:12px;color:#66756d">এই ডেমোতে নীতিমালা সম্পাদনা বন্ধ রাখা হয়েছে। চূড়ান্ত সংস্করণে অনুমোদিত অ্যাডমিন সেটিংস থাকবে।</p><button class="btn secondary" onclick="logout()">লগআউট</button></div></section>
</main>
<nav id="nav" hidden>
<button class="active" onclick="show('dashboard',this)">হোম</button><button onclick="show('members',this)">সদস্য</button><button onclick="show('loans',this)">ঋণ</button><button onclick="show('collection',this)">আদায়</button><button onclick="show('reports',this)">রিপোর্ট</button><button onclick="show('settings',this)">সেটিং</button>
</nav>
<script>
const key='s11_demo_v1';let db={members:[],loans:[],collections:[],savings:[],closed:[]};
function load(){try{db=JSON.parse(localStorage.getItem(key))||db}catch(e){}}
function persist(){localStorage.setItem(key,JSON.stringify(db));render()}
function bn(n){return Number(n||0).toLocaleString('bn-BD')}
function money(n){return '৳'+bn(n)}
function login(){if(document.getElementById('uname').value==='admin'&&document.getElementById('upass').value==='123456'){document.getElementById('login').hidden=true;document.getElementById('app').hidden=false;document.getElementById('nav').hidden=false;load();render()}else alert('ডেমো লগইন তথ্য সঠিক নয়')}
function logout(){document.getElementById('app').hidden=true;document.getElementById('nav').hidden=true;document.getElementById('login').hidden=false;document.getElementById('upass').value=''}
function show(id,el){document.querySelectorAll('.view').forEach(v=>v.classList.remove('active'));document.getElementById(id).classList.add('active');document.querySelectorAll('nav button').forEach(b=>b.classList.remove('active'));if(el)el.classList.add('active');render()}
function addMember(){let name=mname.value.trim(),center=mcenter.value.trim(),nid=mnid.value.trim();if(!name||!center||!nid)return alert('সব ঘর পূরণ করুন');if(db.members.some(m=>m.nid===nid))return alert('এই সদস্য কোড আগে ব্যবহৃত হয়েছে');if(db.members.filter(m=>m.center.toLowerCase()===center.toLowerCase()&&m.active).length>=12)return alert('এই কেন্দ্রে ১২ জন সদস্য পূর্ণ');db.members.push({id:Date.now(),name,center,nid,active:true,savings:0,fees:70});persist();mname.value=mcenter.value=mnid.value='';memberMsg.innerHTML='<p class="pill">ডেমো সদস্য যোগ হয়েছে (ভর্তি+পাশবই ফি ৳৭০)</p>'}
function addLoan(){let m=db.members.find(x=>x.id==loanMember.value),a=Number(loanAmount.value);if(!m||!m.active||!a||a<=0||a%100)return alert('সদস্য ও ১০০-এর গুণিতক ঋণের পরিমাণ দিন');if(db.loans.some(l=>l.member===m.id&&l.balance>0))return alert('এই সদস্যের একটি চলমান ঋণ আছে');let total=a*1.2;db.loans.push({id:Date.now(),member:m.id,principal:a,total,paid:0,balance:total,insurance:a/100,date:new Date().toISOString().slice(0,10)});persist();loanAmount.value=''}
function collect(){let l=db.loans.find(x=>x.id==collectLoan.value),a=Number(collectAmount.value);if(!l||!a||a<=0)return alert('ঋণ ও সঠিক আদায়ের পরিমাণ দিন');if(a>l.balance)return alert('আদায়ের পরিমাণ বকেয়ার বেশি');l.paid+=a;l.balance-=a;db.collections.push({id:Date.now(),loan:l.id,member:l.member,amount:a,date:new Date().toISOString().slice(0,10)});persist();collectAmount.value=''}
function saveSaving(){let m=db.members.find(x=>x.id==savingMember.value),a=Number(savingAmount.value);if(!m||!a||a<=0)return alert('সদস্য ও সঠিক পরিমাণ দিন');if(savingType.value==='out'&&a>m.savings)return alert('পর্যাপ্ত সঞ্চয় নেই');m.savings+=savingType.value==='in'?a:-a;db.savings.push({id:Date.now(),member:m.id,amount:a,type:savingType.value,date:new Date().toISOString().slice(0,10)});persist();savingAmount.value=''}
function closeDay(){let d=new Date().toISOString().slice(0,10);if(db.closed.includes(d))return alert('আজকের কাজ আগে ক্লোজ করা হয়েছে');db.closed.push(d);persist();closeMsg.innerHTML='<span class="pill">আজকের ডেমো ক্লোজিং সম্পন্ন</span>'}
function render(){countMembers.textContent=bn(db.members.filter(m=>m.active).length);sumLoans.textContent=money(db.loans.reduce((s,l)=>s+l.principal,0));let today=new Date().toISOString().slice(0,10);sumToday.textContent=money(db.collections.filter(c=>c.date===today).reduce((s,c)=>s+c.amount,0));let income=db.members.reduce((s,m)=>s+m.fees,0)+db.loans.reduce((s,l)=>s+l.insurance,0);let received=db.collections.reduce((s,c)=>s+c.amount,0);let saved=db.savings.reduce((s,x)=>s+(x.type==='in'?x.amount:-x.amount),0);cash.textContent=money(income+received+saved);
memberList.innerHTML=db.members.length?'<table><tr><th>নাম</th><th>কেন্দ্র</th><th>কোড</th><th>সঞ্চয়</th></tr>'+db.members.map(m=>`<tr><td>${esc(m.name)}</td><td>${esc(m.center)}</td><td>${esc(m.nid)}</td><td>${money(m.savings)}</td></tr>`).join('')+'</table>':'<div class="empty">এখনো কোনো ডেমো সদস্য নেই।';
let opts=db.members.filter(m=>m.active).map(m=>`<option value="${m.id}">${esc(m.name)} — ${esc(m.center)}</option>`).join('');loanMember.innerHTML=opts; savingMember.innerHTML=opts;collectLoan.innerHTML=db.loans.filter(l=>l.balance>0).map(l=>`<option value="${l.id}">${esc(db.members.find(m=>m.id===l.member)?.name||'')} · বকেয়া ${money(l.balance)}</option>`).join('');
loanPreview.textContent=Number(loanAmount.value)>0?`মোট ${money(Number(loanAmount.value)*1.2)} · মাসিক ${money(Number(loanAmount.value)*.12)} · বীমা ${money(Number(loanAmount.value)/100)}`:'ঋণের পরিমাণ লিখুন';
loanList.innerHTML=db.loans.map(l=>`<p style="font-size:12px">${esc(db.members.find(m=>m.id===l.member)?.name||'')} · ঋণ ${money(l.principal)} · বকেয়া ${money(l.balance)}</p>`).join('')||'<p class="empty">ঋণের তথ্য নেই</p>';
collectionList.innerHTML=db.collections.map(c=>`<p style="font-size:12px">${esc(db.members.find(m=>m.id===c.member)?.name||'')} · ${money(c.amount)} · ${c.date}</p>`).join('')||'<p class="empty">আদায়ের তথ্য নেই</p>';
savingList.innerHTML=db.savings.map(s=>`<p style="font-size:12px">${esc(db.members.find(m=>m.id===s.member)?.name||'')} · ${s.type==='in'?'জমা':'উত্তোলন'} ${money(s.amount)}</p>`).join('')||'<p class="empty">সঞ্চয়ের তথ্য নেই</p>';
let centers=[...new Set(db.members.map(m=>m.center))];centerReport.innerHTML=centers.length?centers.map(c=>{let ms=db.members.filter(m=>m.center===c).map(m=>m.id);let total=db.collections.filter(x=>ms.includes(x.member)).reduce((s,x)=>s+x.amount,0);return `<p>${esc(c)} — সদস্য ${bn(ms.length)} · আদায় ${money(total)}</p>`}).join(''):'তথ্য নেই।'}
function esc(s){return String(s).replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]))}
loanAmount?.addEventListener('input',()=>{let a=Number(loanAmount.value);loanPreview.textContent=a>0?`মোট ${money(a*1.2)} · মাসিক ${money(a*.12)} · বীমা ${money(a/100)}`:'ঋণের পরিমাণ লিখুন'});
</script>
</body></html>
