
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#101010">
<title>StudyOS AI</title>
<style>
:root{--bg:#101010;--panel:#1b1b1b;--gold:#d6b56d;--muted:#aaa;--line:#39332a}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:#f5f0e6;font-family:system-ui,Tahoma,Arial;max-width:950px;margin:auto;padding:16px}
header{text-align:center;padding:25px 8px}
h1{color:var(--gold);font-size:32px;letter-spacing:2px}
header p,.muted,small{color:var(--muted)}
nav{display:flex;gap:8px;overflow:auto;margin:10px 0 18px}
button{background:var(--gold);color:#17130c;border:0;border-radius:10px;padding:11px 15px;font-weight:bold;cursor:pointer}
.secondary{background:#302a20;color:#f5e8c9;border:1px solid var(--line)}
.card{background:var(--panel);border:1px solid var(--line);border-radius:15px;padding:17px;margin:12px 0}
h2{font-size:18px;color:var(--gold)}
.row{display:flex;align-items:center;justify-content:space-between;gap:10px;flex-wrap:wrap}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(210px,1fr));gap:10px}
input,select,textarea{background:#111;color:white;border:1px solid var(--line);border-radius:9px;padding:11px;width:100%;margin:6px 0}
textarea{min-height:100px}
.hidden{display:none!important}
.day{padding:12px 0;border-bottom:1px solid var(--line)}
.progress{height:9px;background:#333;border-radius:20px;overflow:hidden}
.bar{height:100%;background:var(--gold);width:0}
#timer{font-size:38px;text-align:center;color:var(--gold);margin:12px}
.subject{padding:15px;border:1px solid var(--line);border-radius:12px;background:#171717;cursor:pointer}
.chat{height:300px;overflow:auto;background:#111;border:1px solid var(--line);border-radius:10px;padding:10px}
.msg{padding:11px;margin:8px 0;border-radius:10px;white-space:pre-wrap;line-height:1.8}
.user{background:#302a20}.bot{background:#202020}
.hint{font-size:13px;color:var(--muted);line-height:1.8}
</style>
</head>
<body>

<header>
<h1>StudyOS AI</h1>
<p>مدرّسك الجامعي ومركز مذاكرتك الشخصي</p>
<b style="color:#d6b56d">07:00 — 08:00 صباحاً</b>
</header>

<nav>
<button onclick="show('home')">الرئيسية</button>
<button class="secondary" onclick="show('subjectsPage')">موادي</button>
<button class="secondary" onclick="show('library')">المحاضرات</button>
<button class="secondary" onclick="show('tutor')">المدرس الذكي</button>
<button class="secondary" onclick="show('quiz')">الاختبارات</button>
</nav>

<main id="home">
<div class="card">
<div class="row"><h2>إنجاز الأسبوع</h2><b id="pct">0%</b></div>
<div class="progress"><div id="bar" class="bar"></div></div>
<p id="doneText" class="muted">0 من 7 جلسات مكتملة</p>
</div>

<div class="card">
<h2>جدول المذاكرة</h2>
<div id="schedule"></div>
<p class="hint">السبت: مهارات الاتصال واللغة العربية بالتناوب أسبوعياً.</p>
</div>

<div class="card">
<h2>مؤقت المذاكرة</h2>
<div id="timer">60:00</div>
<div class="row" style="justify-content:center">
<button onclick="startTimer()">ابدأ</button>
<button class="secondary" onclick="pauseTimer()">إيقاف</button>
<button class="secondary" onclick="resetTimer()">إعادة</button>
</div>
<p class="hint">10 دقائق استرجاع · 25 دقيقة فهم · 20 دقيقة تطبيق · 5 دقائق تلخيص</p>
</div>
</main>

<section id="subjectsPage" class="hidden">
<div class="card">
<h2>المواد الجامعية</h2>
<div id="subjects" class="grid"></div>
</div>
</section>

<section id="library" class="hidden">
<div class="card">
<h2>مكتبة المحاضرات</h2>
<p class="hint">اختر المادة ثم أضف ملف PDF.</p>
<select id="fileSubject"></select>
<input id="pdfFile" type="file" accept="application/pdf">
<button onclick="addPdf()">إضافة المحاضرة</button>
<div id="pdfList"></div>
</div>
</section>

<section id="tutor" class="hidden">
<div class="card">
<h2>المدرس الذكي</h2>
<p class="hint">اكتب سؤالك الدراسي أو الصق نص المحاضرة.</p>
<input id="workerUrl" placeholder="رابط Cloudflare Worker">
<div id="chat" class="chat">
<div class="msg bot">مرحباً! أنا مدرسك الجامعي. ما الموضوع الذي تريد فهمه اليوم؟</div>
</div>
<textarea id="question" placeholder="اكتب سؤالك هنا..."></textarea>
<button onclick="askAI()">إرسال السؤال</button>
<button class="secondary" onclick="saveWorker()">حفظ رابط المدرس</button>
</div>
</section>

<section id="quiz" class="hidden">
<div class="card">
<h2>اختبر فهمك</h2>
<select id="quizSubject"></select>
<p id="qText"></p>
<div id="choices"></div>
<p id="feedback" class="muted"></p>
<button onclick="nextQuestion()">السؤال التالي</button>
</div>
</section>

<script>
const subjectList=[
'الرياضيات المتقطعة',
'الثقافة الإسلامية 1',
'اللغة العربية 1',
'الحسبان',
'اللغة الإنجليزية 1',
'مبادئ الإدارة',
'مهارات اتصال',
'مدخل علوم حاسوب'
];

const days=[
['الأحد','الرياضيات المتقطعة'],
['الاثنين','الحسبان'],
['الثلاثاء','اللغة الإنجليزية 1'],
['الأربعاء','مدخل علوم حاسوب'],
['الخميس','مبادئ الإدارة'],
['الجمعة','الثقافة الإسلامية 1'],
['السبت','مهارات الاتصال / اللغة العربية 1']
];

let completed=JSON.parse(localStorage.completed||'{}');
let pdfs=JSON.parse(localStorage.pdfs||'[]');
let qIndex=0;

const questions=[
{q:'ما وظيفة عنوان IP؟',a:['تحديد عنوان الجهاز منطقياً على الشبكة','تحديد لون الجهاز','تخزين الملفات'],c:0,e:'عنوان IP يحدد الجهاز منطقياً على الشبكة.'},
{q:'ما وظيفة Switch؟',a:['ربط الأجهزة في الشبكة المحلية','تشغيل الشاشة','حفظ البيانات'],c:0,e:'المبدّل يربط أجهزة الشبكة المحلية ويستخدم عناوين MAC.'},
{q:'القضية المنطقية تكون:',a:['صادقة أو كاذبة','صادقة دائماً','سؤالاً فقط'],c:0,e:'القضية المنطقية لها قيمة صدق واحدة.'}
];

function show(id){
['home','subjectsPage','library','tutor','quiz'].forEach(x=>{
document.getElementById(x).classList.toggle('hidden',x!==id);
});
}

function render(){
schedule.innerHTML=days.map(([d,s],i)=>`
<div class="day row">
<span><b>${d}</b><br><small>${s}</small></span>
<label><input type="checkbox" style="width:auto" ${completed[i]?'checked':''} onchange="mark(${i},this.checked)"> اكتملت</label>
</div>`).join('');

let n=Object.values(completed).filter(Boolean).length;
pct.textContent=Math.round(n/7*100)+'%';
bar.style.width=(n/7*100)+'%';
doneText.textContent=n+' من 7 جلسات مكتملة';

subjects.innerHTML=subjectList.map(s=>`
<div class="subject" onclick="chooseSubject('${s}')">
<b>${s}</b><p class="hint">افتح المادة لإدارة محاضراتها.</p>
</div>`).join('');

['fileSubject','quizSubject'].forEach(id=>{
document.getElementById(id).innerHTML=subjectList.map(s=>`<option>${s}</option>`).join('');
});

renderPdfs();
renderQuestion();
}

function mark(i,v){
completed[i]=v;
localStorage.completed=JSON.stringify(completed);
render();
}

function chooseSubject(s){
fileSubject.value=s;
show('library');
}

function addPdf(){
let f=pdfFile.files[0];
if(!f)return alert('اختر ملف PDF أولاً');
pdfs.push({name:f.name,subject:fileSubject.value});
localStorage.pdfs=JSON.stringify(pdfs);
renderPdfs();
window.open(URL.createObjectURL(f),'_blank');
}

function renderPdfs(){
pdfList.innerHTML=pdfs.map((p,i)=>`
<div class="day row">
<span>${p.subject} — ${p.name}</span>
<button class="secondary" onclick="removePdf(${i})">حذف</button>
</div>`).join('');
}

function removePdf(i){
pdfs.splice(i,1);
localStorage.pdfs=JSON.stringify(pdfs);
renderPdfs();
}

function saveWorker(){
localStorage.workerUrl=workerUrl.value.trim();
alert('تم حفظ رابط المدرس.');
}

workerUrl.value=localStorage.workerUrl||'';

function addMsg(t,cls){
let d=document.createElement('div');
d.className='msg '+cls;
d.textContent=t;
chat.appendChild(d);
chat.scrollTop=chat.scrollHeight;
}

async function askAI(){
let q=question.value.trim();
if(!q)return;
addMsg(q,'user');
question.value='';
let url=(workerUrl.value||localStorage.workerUrl||'').trim();

if(!url){
addMsg('المدرس الذكي غير مربوط بعد. نحتاج نشر خادم Cloudflare Worker أولاً.','bot');
return;
}

addMsg('جارٍ التفكير...','bot');
let node=chat.lastElementChild;

try{
let r=await fetch(url,{
method:'POST',
headers:{'Content-Type':'application/json'},
body:JSON.stringify({question:q})
});
let data=await r.json();
node.textContent=data.answer||data.error||'لم يصل رد.';
}catch(e){
node.textContent='تعذر الاتصال بالخادم. تحقق من الرابط والإنترنت.';
}
}

function renderQuestion(){
let q=questions[qIndex%questions.length];
qText.textContent=q.q;
choices.innerHTML=q.a.map((a,i)=>`
<button class="secondary" style="display:block;width:100%;margin:7px 0;text-align:right" onclick="answer(${i})">${a}</button>`).join('');
feedback.textContent='';
}

function answer(i){
let q=questions[qIndex%questions.length];
feedback.textContent=(i===q.c?'إجابة صحيحة. ':'إجابة غير صحيحة. ')+q.e;
}

function nextQuestion(){
qIndex++;
renderQuestion();
}

let seconds=3600,clock=null;

function draw(){
timer.textContent=
String(Math.floor(seconds/60)).padStart(2,'0')+':'+
String(seconds%60).padStart(2,'0');
}

function startTimer(){
if(clock)return;
clock=setInterval(()=>{
if(seconds>0){seconds--;draw();}
else{pauseTimer();alert('انتهت جلسة المذاكرة.');}
},1000);
}

function pauseTimer(){
clearInterval(clock);
clock=null;
}

function resetTimer(){
pauseTimer();
seconds=3600;
draw();
}

render();
draw();
</script>
</body>
</html>
