<!doctype html>
<html lang="hi">
<head>
<meta charset="utf-8"><meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#155eef">
<title>UP BOARD 10th MASTER</title>
<style>
:root{--blue:#155eef;--navy:#123b80;--bg:#f3f6fc;--ink:#172b4d;--muted:#64748b;--line:#e5eaf2;--white:#fff;--green:#159957}
*{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--ink);font-family:system-ui,-apple-system,"Noto Sans Devanagari",sans-serif}
button{font:inherit;cursor:pointer}.app{max-width:520px;min-height:100vh;margin:auto;background:var(--bg);padding-bottom:78px}
header{background:linear-gradient(135deg,#0d47b8,#2674ff);color:white;padding:18px 18px 22px;border-radius:0 0 24px 24px}
.top{display:flex;align-items:center;justify-content:space-between}.brand{font-weight:800;letter-spacing:.2px}.year{background:#ffdf4d;color:#17315d;border-radius:8px;padding:5px 9px;font-size:12px;font-weight:800}
h1{font-size:25px;margin:22px 0 4px}header p{margin:0;color:#dce8ff;font-size:13px}.search{margin-top:18px;background:white;color:#78859a;border-radius:12px;padding:12px 14px;font-size:14px}
main{padding:16px}.section-title{font-size:16px;font-weight:800;margin:18px 2px 10px}.grid{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.card{background:white;border:1px solid var(--line);border-radius:15px;padding:14px;box-shadow:0 3px 10px #183c7310}
.feature{min-height:104px}.ico{width:39px;height:39px;border-radius:12px;background:#eaf1ff;color:var(--blue);display:grid;place-items:center;font-size:21px;margin-bottom:9px}
.card b{display:block;font-size:14px}.muted{font-size:12px;color:var(--muted);margin-top:3px}
.subject{display:flex;align-items:center;gap:12px;padding:13px;margin-bottom:9px}.subject .ico{margin:0;flex:none}
.row{display:flex;align-items:center;justify-content:space-between;gap:10px}.pill{font-size:11px;color:#155eef;background:#eaf1ff;padding:5px 8px;border-radius:20px;font-weight:700}
.btn{border:0;background:var(--blue);color:white;padding:12px 15px;border-radius:11px;font-weight:750;width:100%;margin-top:10px}.btn.secondary{background:#eaf1ff;color:var(--blue)}.btn.light{background:white;color:var(--blue);border:1px solid #cbdcff}
.listitem{background:white;border:1px solid var(--line);border-radius:13px;padding:14px;margin-bottom:9px}
.tabs{display:flex;gap:7px;background:#eaf0fa;padding:5px;border-radius:12px;margin:12px 0}
.tab{border:0;background:transparent;padding:9px 7px;border-radius:9px;flex:1;font-size:12px;font-weight:700;color:#53647e}
.tab.active{background:white;color:var(--blue);box-shadow:0 1px 5px #123b8018}
.option{display:block;width:100%;text-align:left;background:white;border:1px solid var(--line);padding:13px;border-radius:11px;margin:8px 0;color:var(--ink)}
.option.selected{border:2px solid var(--blue);background:#f0f5ff}.option.correct{border:2px solid var(--green);background:#edfff5}
.progress{height:7px;background:#e7edf7;border-radius:20px;overflow:hidden}.progress span{display:block;height:100%;background:var(--blue);width:0}
.stat{font-size:23px;font-weight:850;color:var(--blue)}.hidden{display:none!important}
nav{position:fixed;bottom:0;left:50%;transform:translateX(-50%);width:min(520px,100%);display:flex;justify-content:space-around;background:white;border-top:1px solid var(--line);padding:9px 5px calc(9px + env(safe-area-inset-bottom));z-index:5}
nav button{border:0;background:white;color:#64748b;font-size:11px;display:grid;gap:3px;justify-items:center;min-width:62px}nav button strong{font-size:19px}nav button.active{color:var(--blue);font-weight:800}
.back{border:0;background:transparent;color:var(--blue);font-weight:750;padding:4px 0 12px}
.note{background:#fff8e5;border:1px solid #f4e2a8;color:#745b12;border-radius:12px;padding:11px;font-size:12px;line-height:1.5}
</style>
</head>
<body>
<div class="app">
<header>
 <div class="top"><div class="brand">🎓 UP BOARD 10th MASTER</div><div class="year">2027</div></div>
 <h1 id="heroTitle">अपनी पढ़ाई शुरू करें</h1><p id="heroSub">कक्षा 10वीं • बोर्ड परीक्षा की तैयारी</p>
 <div class="search">⌕ &nbsp; विषय, अध्याय या प्रश्न खोजें</div>
</header>
<main id="screen"></main>
<nav>
 <button data-nav="home" class="active"><strong>⌂</strong>होम</button>
 <button data-nav="study"><strong>▤</strong>पढ़ाई</button>
 <button data-nav="test"><strong>☑</strong>टेस्ट</button>
 <button data-nav="profile"><strong>◉</strong>प्रोफाइल</button>
</nav>
</div>
<script>
const subjects=[
 {name:"विज्ञान",icon:"⚗️",desc:"भौतिक, रसायन और जीव विज्ञान",chapters:["रासायनिक अभिक्रियाएँ एवं समीकरण","अम्ल, क्षारक एवं लवण","धातु एवं अधातु","कार्बन एवं उसके यौगिक","जीवन प्रक्रियाएँ","नियंत्रण एवं समन्वय","जीव जनन कैसे करते हैं?","आनुवंशिकता","प्रकाश: परावर्तन एवं अपवर्तन"]},
 {name:"गणित",icon:"📐",desc:"सूत्र, उदाहरण और अभ्यास",chapters:["वास्तविक संख्याएँ","बहुपद","दो चर वाले रैखिक समीकरण युग्म","द्विघात समीकरण","समांतर श्रेढ़ियाँ","त्रिभुज","निर्देशांक ज्यामिति","त्रिकोणमिति","वृत्त","रचनाएँ","वृत्तों से संबंधित क्षेत्रफल","पृष्ठीय क्षेत्रफल और आयतन","सांख्यिकी","प्रायिकता"]},
 {name:"हिंदी",icon:"📖",desc:"गद्य, पद्य और व्याकरण",chapters:["गद्य खंड","पद्य खंड","संस्कृत खंड","व्याकरण","लेखन कौशल"]},
 {name:"अंग्रेज़ी",icon:"🔤",desc:"Grammar और Literature",chapters:["A Letter to God","Nelson Mandela","Two Stories About Flying","From the Diary of Anne Frank","Grammar","Writing Skills"]},
 {name:"सामाजिक विज्ञान",icon:"🌍",desc:"इतिहास, भूगोल और नागरिक शास्त्र",chapters:["यूरोप में राष्ट्रवाद","भारत में राष्ट्रवाद","भूमि संसाधन एवं कृषि","जल संसाधन","सत्ता की साझेदारी","संघवाद","विकास","भारतीय अर्थव्यवस्था के क्षेत्रक"]}
];
const questions={
 "विज्ञान":[
  ["विद्युत धारा की SI इकाई क्या है?",["वोल्ट","एम्पियर","ओम","वाट"],1,"विद्युत धारा की SI इकाई एम्पियर है।"],
  ["प्रकाश संश्लेषण में पौधे मुख्यतः कौन-सी गैस लेते हैं?",["ऑक्सीजन","नाइट्रोजन","कार्बन डाइऑक्साइड","हाइड्रोजन"],2,"प्रकाश संश्लेषण में पौधे कार्बन डाइऑक्साइड का उपयोग करते हैं।"],
  ["मानव हृदय में कितने कक्ष होते हैं?",["दो","तीन","चार","पाँच"],2,"मानव हृदय में चार कक्ष होते हैं।"]],
 "गणित":[
  ["(a+b)² का सही विस्तार क्या है?",["a²+b²","a²+2ab+b²","a²−b²","2a+2b"],1,"(a+b)² = a²+2ab+b²।"],
  ["sin 30° का मान क्या है?",["1","0","1/2","√3/2"],2,"sin 30° का मान 1/2 है।"]],
 "हिंदी":[["'आकाश' का पर्यायवाची शब्द कौन-सा है?",["पवन","गगन","अनल","नीर"],1,"गगन, आकाश का पर्यायवाची है।"]],
 "अंग्रेज़ी":[["What is the past tense of 'go'?",["Goed","Gone","Went","Going"],2,"The simple past tense of go is went."]],
 "सामाजिक विज्ञान":[["भारत का संविधान कब लागू हुआ?",["15 अगस्त 1947","26 जनवरी 1950","2 अक्टूबर 1950","26 नवंबर 1949"],1,"भारतीय संविधान 26 जनवरी 1950 को लागू हुआ।"]]
};
let page="home",subject="विज्ञान",chapterIndex=0,tab="notes",qIndex=0,score=0,answered=false,seconds=900,timer=null,history=[];
const screen=document.getElementById("screen");
function setPage(p){page=p;render();document.querySelectorAll("nav button").forEach(b=>b.classList.toggle("active",b.dataset.nav===p));}
function subjectCards(){return subjects.map(s=>`<div class="card subject" onclick="openSubject('${s.name}')"><div class="ico">${s.icon}</div><div style="flex:1"><b>${s.name}</b><div class="muted">${s.desc}</div></div><span>›</span></div>`).join("")}
function home(){return `<div class="section-title">पढ़ाई के लिए</div><div class="grid">
 <div class="card feature" onclick="setPage('study')"><div class="ico">▤</div><b>स्टडी मटेरियल</b><div class="muted">नोट्स और अध्याय</div></div>
 <div class="card feature" onclick="startTest()"><div class="ico">☑</div><b>MCQ अभ्यास</b><div class="muted">वस्तुनिष्ठ प्रश्न</div></div>
 <div class="card feature" onclick="setPage('papers')"><div class="ico">▧</div><b>मॉडल पेपर</b><div class="muted">परीक्षा अभ्यास</div></div>
 <div class="card feature" onclick="startTest(true)"><div class="ico">◷</div><b>टाइमर टेस्ट</b><div class="muted">समयबद्ध अभ्यास</div></div>
 </div><div class="section-title">सभी विषय</div>${subjectCards()}<div class="note">यह स्वतंत्र अभ्यास ऐप का डेमो है। प्रश्नों और मॉडल पेपर को आधिकारिक UPMSP सामग्री से मिलाकर अपडेट करें।</div>`}
function study(){return `<div class="section-title">विषयवार पढ़ाई</div>${subjectCards()}`}
function openSubject(n){subject=n;page="subject";tab="notes";render()}
function subjectPage(){let s=subjects.find(x=>x.name===subject);return `<button class="back" onclick="setPage('study')">← विषयों पर वापस</button><div class="card"><div class="row"><span class="pill">कक्षा 10 • ${subject}</span><span>${s.icon}</span></div><h2>${subject} की पढ़ाई</h2><p class="muted">${s.chapters.length} अध्याय • नोट्स • MCQ • टेस्ट</p></div><div class="section-title">अध्याय चुनें</div>${s.chapters.map((c,i)=>`<div class="listitem" onclick="openChapter(${i})"><div class="row"><span class="pill">अध्याय ${i+1}</span><span>›</span></div><b style="display:block;margin-top:8px">${c}</b><div class="muted">नोट्स पढ़ें · MCQ हल करें · टेस्ट दें</div></div>`).join("")}`}
function openChapter(i){chapterIndex=i;page="chapter";tab="notes";render()}
function chapterPage(){let s=subjects.find(x=>x.name===subject);let c=s.chapters[chapterIndex];return `<button class="back" onclick="openSubject('${subject}')">← ${subject}</button><div class="card"><span class="pill">अध्याय ${chapterIndex+1}</span><h2>${c}</h2><p class="muted">UP Board कक्षा 10 • अध्ययन सामग्री</p></div><div class="tabs"><button class="tab ${tab==='notes'?'active':''}" onclick="tab='notes';render()">नोट्स</button><button class="tab ${tab==='mcq'?'active':''}" onclick="tab='mcq';render()">MCQ</button><button class="tab ${tab==='answers'?'active':''}" onclick="tab='answers';render()">प्रश्न-उत्तर</button></div>${tab==='notes'?`<div class="card"><b>इस अध्याय में पढ़ें</b><p class="muted">यहाँ अध्याय के मुख्य सिद्धांत, परिभाषाएँ, सूत्र और उदाहरण सरल हिंदी में जोड़े जाएँगे।</p><div class="note">नोट्स सेक्शन अभी डेमो है। सही पाठ्यपुस्तक सामग्री जोड़कर इसे पूरा करें।</div><button class="btn" onclick="tab='mcq';render()">अध्याय के MCQ करें</button></div>`:tab==='mcq'?`<div class="card"><b>अध्याय अभ्यास</b><p class="muted">इस विषय के उपलब्ध नमूना MCQ से अभ्यास करें।</p><button class="btn" onclick="startTest()">MCQ टेस्ट शुरू करें</button></div>`:`<div class="card"><b>लघु एवं दीर्घ उत्तरीय प्रश्न</b><p class="muted">महत्वपूर्ण प्रश्न और उत्तर यहाँ जोड़े जा सकते हैं।</p></div>`}`}
function startTest(timed=false){page="quiz";qIndex=0;score=0;answered=false;history=[];seconds=timed?900:0;clearInterval(timer);if(timed)timer=setInterval(()=>{seconds--;if(seconds<=0){clearInterval(timer);page="result";render()}else if(page==="quiz")renderTimer()},1000);render()}
function renderTimer(){let el=document.getElementById("timer");if(el)el.textContent=`${String(Math.floor(seconds/60)).padStart(2,'0')}:${String(seconds%60).padStart(2,'0')}`}
function quiz(){let qs=questions[subject]||questions["विज्ञान"];if(qIndex>=qs.length){clearInterval(timer);page="result";return result()}let q=qs[qIndex];return `<div class="row"><button class="back" onclick="setPage('home')">← वापस</button><span class="pill">प्रश्न ${qIndex+1}/${qs.length}</span></div><div class="card"><div class="row"><b>${subject} MCQ टेस्ट</b><b id="timer">${seconds?`${String(Math.floor(seconds/60)).padStart(2,'0')}:${String(seconds%60).padStart(2,'0')}`:"अभ्यास"}</b></div><div class="progress" style="margin:12px 0"><span style="width:${(qIndex/qs.length)*100}%"></span></div><h3>${q[0]}</h3>${q[1].map((o,i)=>`<button class="option" id="opt${i}" onclick="choose(${i})">${"ABCD"[i]}. &nbsp;${o}</button>`).join("")}<div id="feedback"></div><button class="btn" id="next" style="display:none" onclick="nextQ()">अगला प्रश्न →</button></div>`}
function choose(i){if(answered)return;answered=true;let q=questions[subject][qIndex];if(i===q[2])score++;document.getElementById("opt"+i).classList.add(i===q[2]?"correct":"selected");document.getElementById("feedback").innerHTML=`<div class="note" style="margin-top:12px">${i===q[2]?"सही उत्तर!":"सही उत्तर: "+q[1][q[2]]}<br>${q[3]}</div>`;document.getElementById("next").style.display="block"}
function nextQ(){qIndex++;answered=false;render()}
function result(){let total=(questions[subject]||questions["विज्ञान"]).length;return `<div class="card" style="text-align:center;padding:28px 18px"><div style="font-size:48px">🏆</div><h2>टेस्ट पूरा हुआ!</h2><div class="stat">${score}/${total}</div><b>आपका स्कोर</b><p class="muted">${Math.round(score/total*100)}% सही उत्तर</p><button class="btn" onclick="startTest()">दोबारा टेस्ट दें</button><button class="btn secondary" onclick="setPage('home')">होम पर जाएँ</button></div>`}
function papers(){return `<div class="section-title">मॉडल पेपर</div><div class="note">नीचे डेमो पेपर सेक्शन है। आधिकारिक मॉडल पेपर उपलब्ध होने पर उनके वास्तविक PDF यहाँ जोड़े जाएँगे।</div>${subjects.map(s=>`<div class="listitem"><b>${s.name} मॉडल पेपर</b><div class="muted">कक्षा 10 • अभ्यास सेट</div><button class="btn secondary" onclick="subject='${s.name}';startTest(true)">डेमो पेपर शुरू करें</button></div>`).join("")}`}
function profile(){let total=history.length;return `<div class="section-title">मेरी पढ़ाई</div><div class="card"><div class="row"><div><div class="muted">कक्षा</div><b>10वीं • UP Board</b></div><div class="ico">🎓</div></div><div class="grid" style="margin-top:15px"><div><div class="muted">कुल टेस्ट</div><div class="stat">${total}</div></div><div><div class="muted">अंतिम स्कोर</div><div class="stat">${history.length?history[history.length-1]+"%":"—"}</div></div></div></div><div class="section-title">मेरी सुविधाएँ</div><div class="listitem">🔖 &nbsp; बुकमार्क किए गए प्रश्न</div><div class="listitem">📊 &nbsp; विषयवार प्रगति</div><div class="listitem">⚙️ &nbsp; सेटिंग्स</div>`}
function render(){let content=page==="home"?home():page==="study"?study():page==="subject"?subjectPage():page==="chapter"?chapterPage():page==="quiz"?quiz():page==="result"?result():page==="papers"?papers():profile();screen.innerHTML=content;document.getElementById("heroTitle").textContent=page==="home"?"अपनी पढ़ाई शुरू करें":page==="quiz"?"अभ्यास टेस्ट":page==="result"?"आपका परिणाम":"UP Board 10th";document.getElementById("heroSub").textContent=page==="home"?"कक्षा 10वीं • बोर्ड परीक्षा की तैयारी":"अध्ययन सामग्री और अभ्यास";if(page==="quiz"&&seconds)renderTimer()}
document.querySelectorAll("nav button").forEach(b=>b.addEventListener("click",()=>setPage(b.dataset.nav)));
render();
</script>
</body></html>
