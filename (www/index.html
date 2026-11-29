
<!doctype html>
<html lang="ar" dir="rtl">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no">
<meta name="theme-color" content="#070d1b">
<title>Amr AI</title>
<style>
:root{--bg:#080f1e;--panel:#111d31;--line:#2a405f;--blue:#48d1ff;--violet:#7778ff;--text:#f4f8ff;--muted:#9aabc4}
*{box-sizing:border-box;margin:0;padding:0;font-family:system-ui,Tahoma,sans-serif}
body{background:#030712;color:var(--text)}
button,input,textarea{font:inherit}
.app{height:100dvh;min-height:560px;max-width:480px;margin:auto;position:relative;overflow:hidden;display:flex;flex-direction:column;background:radial-gradient(ellipse at 50% -10%,#1b3b62,#0b1528 48%,#080f1e);border-inline:1px solid #1c2d48}
.splash{position:absolute;inset:0;z-index:5;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:17px;background:radial-gradient(circle at 50% 40%,#1d4b75,#101c36 45%,#070d1b);transition:.5s}
.splash.hide{opacity:0;visibility:hidden}
.splash-logo,.logo{display:grid;place-items:center;color:white;font-weight:900;background:linear-gradient(140deg,#42d5ff,#6976ff 65%,#a17cff);box-shadow:0 0 35px #43bfff55}
.splash-logo{width:112px;height:112px;border-radius:34px;font-size:40px;box-shadow:0 0 35px #43bfff66,0 18px 50px #0008}
.splash h1{font-size:30px}
.splash p{font-size:13px;color:#a9bdd8}
.header{padding:14px 16px;display:flex;align-items:center;justify-content:space-between;background:#0c1729e8;border-bottom:1px solid var(--line)}
.brand{display:flex;align-items:center;gap:10px}
.logo{width:43px;height:43px;border-radius:14px;font-size:17px}
.brandname{font-weight:800}
.sub{font-size:10px;color:#35d6a2;margin-top:3px}
.status{font-size:10px;color:#c3d2e8;background:#17243b;border:1px solid #344966;border-radius:20px;padding:6px 10px}
main{flex:1;overflow:auto;padding:15px 14px 90px}
.page{display:none;min-height:100%;flex-direction:column;gap:13px}
.page.active{display:flex}
.hero{padding:19px;border-radius:21px;background:linear-gradient(135deg,#142e4d,#19213d 68%,#28234b);border:1px solid #344d70}
.hero small{color:#7bdcff}
.hero h2{font-size:21px;line-height:1.5;margin:7px 0}
.hero p,.card p{font-size:12px;color:#b1c2d9;line-height:1.8}
.section{font-size:14px;font-weight:800}
.chatbox{display:flex;flex-direction:column;gap:10px;flex:1;min-height:130px}
.msg{max-width:88%;padding:11px 14px;border-radius:16px;font-size:13px;line-height:1.8;white-space:pre-wrap;overflow-wrap:anywhere}
.bot{align-self:flex-start;background:#14243a;border:1px solid #2a405f;border-bottom-right-radius:4px}
.user{align-self:flex-end;background:linear-gradient(135deg,#087eae,#4054ce);border:1px solid #4d9bd1;border-bottom-left-radius:4px}
.inputbar{display:flex;gap:8px;padding:8px;border-radius:16px;background:#111e32;border:1px solid #2b405f}
.inputbar input{flex:1;min-width:0;background:transparent;border:0;outline:0;color:white;padding:8px;font-size:13px}
.send{border:0;border-radius:12px;padding:0 16px;background:linear-gradient(135deg,#43d1ff,#6685ff);color:#061426;font-weight:800}
.card{background:linear-gradient(145deg,#121f34,#0f192b);border:1px solid #293d5b;border-radius:18px;padding:15px;display:flex;flex-direction:column;gap:10px}
.card h3{font-size:14px;color:#75d8ff}
.field{width:100%;background:#091426;border:1px solid #2a3d59;border-radius:12px;color:white;padding:12px;font-size:13px;outline:0}
.field:focus{border-color:#4cbfff}
textarea.field{min-height:100px;resize:vertical}
.action{border:1px solid #355174;background:linear-gradient(135deg,#1d3554,#1c2b48);color:#eaf6ff;border-radius:12px;padding:12px;font-size:12px;font-weight:700}
.note{background:#0a1628;border:1px solid #263b58;border-radius:13px;padding:12px;font-size:12px;line-height:1.8;color:#dbe8fa;overflow-wrap:anywhere}
.note strong{display:block;color:#77d9ff}
.nav{position:absolute;bottom:0;left:0;right:0;display:grid;grid-template-columns:repeat(3,1fr);padding:9px 8px calc(9px + env(safe-area-inset-bottom));background:#0b1628f5;border-top:1px solid #2a3d58}
.nav button{border:0;background:transparent;color:#8295b1;display:flex;flex-direction:column;align-items:center;gap:4px;padding:7px;border-radius:12px;font-size:10px;font-weight:700}
.nav button b{font-size:19px}
.nav button.active{color:#69d8ff;background:#17304b}
.hint{text-align:center;color:#8498b4;font-size:10px;line-height:1.7}
</style>
</head>
<body>
<div class="app">

<div class="splash" id="splash">
<div class="splash-logo">AI</div>
<h1>Amr AI</h1>
<p>مساحتك الذكية للمعرفة والأفكار</p>
</div>

<header class="header">
<div class="brand">
<div class="logo">AI</div>
<div>
<div class="brandname">Amr AI</div>
<div class="sub">● مساعدك للمعرفة والتعلّم</div>
</div>
</div>
<div class="status">● النسخة التجريبية</div>
</header>

<main>

<section class="page active" id="page-chat">
<div class="hero">
<small>مرحباً بك في عالمك الذكي</small>
<h2>أهلاً بك 👋<br>كيف أقدر أساعدك اليوم؟</h2>
<p>اكتب سؤالك أو فكرتك هنا. هذه نسخة الواجهة التجريبية، ويمكن ربطها لاحقاً بمحرك ذكاء اصطناعي حقيقي.</p>
</div>
<div class="section">المحادثة</div>
<div class="chatbox" id="chatBox">
<div class="msg bot">مرحباً! أنا واجهة Amr AI التجريبية. اكتب رسالة لتجربة المحادثة.</div>
</div>
<div class="inputbar">
<input id="chatInput" placeholder="اكتب رسالتك هنا...">
<button class="send" onclick="sendMsg()">إرسال</button>
</div>
<div class="hint">الردود حالياً تجريبية وليست متصلة بذكاء اصطناعي حقيقي.</div>
</section>

<section class="page" id="page-knowledge">
<div class="hero">
<small>مكتبتك الخاصة</small>
<h2>المعلومات والكتب 📚</h2>
<p>اجمع ملاحظاتك ونصوصك المهمة في مكان واحد.</p>
</div>
<div class="card">
<h3>＋ إضافة معلومة جديدة</h3>
<p>أدخل عنواناً ومحتوى، ثم احفظهما على هذا الجهاز.</p>
<input class="field" id="noteTitle" placeholder="عنوان المعلومة أو الكتاب">
<textarea class="field" id="noteContent" placeholder="اكتب النص هنا..."></textarea>
<button class="action" onclick="saveNote()">حفظ المعلومة</button>
</div>
<div class="section">المحفوظات</div>
<div id="notesList" style="display:flex;flex-direction:column;gap:9px"></div>
</section>

<section class="page" id="page-settings">
<div class="hero">
<small>تحكّم بتجربتك</small>
<h2>الإعدادات ⚙️</h2>
<p>إعدادات النسخة التجريبية ومعلومات التطبيق.</p>
</div>
<div class="card">
<h3>عن التطبيق</h3>
<p><b style="color:white">Amr AI</b><br>واجهة عربية تجريبية للمحادثة وتنظيم المعلومات. ربط الذكاء الاصطناعي يحتاج خدمة آمنة وخادماً وسيطاً. لا تضع مفتاح API سرياً داخل هذه الصفحة.</p>
</div>
<div class="card">
<h3>إدارة البيانات</h3>
<p>يمكنك حذف الملاحظات المحفوظة على هذا الجهاز.</p>
<button class="action" onclick="clearNotes()">حذف كل الملاحظات</button>
<button class="action" onclick="resetChat()">إعادة ضبط المحادثة</button>
</div>
<div class="hint">Amr AI · الإصدار 1.0</div>
</section>

</main>

<nav class="nav">
<button class="active" onclick="switchPage('chat',this)"><b>◉</b><span>المحادثة</span></button>
<button onclick="switchPage('knowledge',this)"><b>▤</b><span>المعلومات</span></button>
<button onclick="switchPage('settings',this)"><b>⚙</b><span>الإعدادات</span></button>
</nav>
</div>

<script>
const $=id=>document.getElementById(id);

window.addEventListener('load',()=>{
setTimeout(()=>$('splash').classList.add('hide'),1600)
});

function switchPage(n,b){
document.querySelectorAll('.page').forEach(p=>p.classList.remove('active'));
$('page-'+n).classList.add('active');
document.querySelectorAll('.nav button').forEach(x=>x.classList.remove('active'));
b.classList.add('active')
}

function sendMsg(){
let i=$('chatInput'),v=i.value.trim();
if(!v)return;
let u=document.createElement('div');
u.className='msg user';
u.textContent=v;
$('chatBox').appendChild(u);
i.value='';
setTimeout(()=>{
let b=document.createElement('div');
b.className='msg bot';
b.textContent='وصلت رسالتك: «'+v+'»\nهذا رد تجريبي. سيتم تفعيل الرد الذكي عند ربط التطبيق بخدمة ذكاء اصطناعي.';
$('chatBox').appendChild(b);
$('chatBox').scrollTop=$('chatBox').scrollHeight
},350)
}

$('chatInput').addEventListener('keydown',e=>{
if(e.key==='Enter')sendMsg()
});

function readNotes(){
try{return JSON.parse(localStorage.getItem('amr-ai-notes')||'[]')}
catch(e){return []}
}

function addNote(t,c,save){
let d=document.createElement('div');
d.className='note';
let s=document.createElement('strong'),p=document.createElement('span');
s.textContent=t;
p.textContent=c;
d.append(s,p);
$('notesList').prepend(d);
if(save){
let a=readNotes();
a.unshift({t,c});
localStorage.setItem('amr-ai-notes',JSON.stringify(a))
}
}

function saveNote(){
let t=$('noteTitle').value.trim()||'معلومة بدون عنوان';
let c=$('noteContent').value.trim();
if(!c){alert('اكتب محتوى المعلومة أولاً');return}
addNote(t,c,true);
$('noteTitle').value='';
$('noteContent').value=''
}

function clearNotes(){
if(confirm('هل تريد حذف كل الملاحظات؟')){
localStorage.removeItem('amr-ai-notes');
$('notesList').innerHTML=''
}
}

function resetChat(){
if(confirm('إعادة ضبط المحادثة؟')){
$('chatBox').innerHTML='<div class="msg bot">مرحباً! أنا واجهة Amr AI التجريبية. اكتب رسالة لتجربة المحادثة.</div>'
}
}

readNotes().reverse().forEach(n=>addNote(n.t,n.c,false));
</script>
</body>
</html>
