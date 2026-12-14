<!DOCTYPE html>
<html lang="mn">
<head>
<meta charset="utf-8">
<title>Физикийн томъёо</title>
<meta name="claude:search" content="Physics formula flashcards in Mongolian. The page names a formula, the person types the answer using an on-screen keyboard of Greek letters and indexed variables, and the page checks it. Covers mechanics and molecular physics with thermodynamics; wrong answers are asked again.">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<style>
:root{--bg:#f6f5f1;--card:#fff;--tx:#1c1c1a;--mu:#6b6a64;--bd:#d9d7cf;--ac:#2f6fed;--ok:#1b8a4b;--no:#c33;--key:#eceae3;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#1a1a18;--card:#262624;--tx:#eeede8;--mu:#9a988f;--bd:#3d3c38;--ac:#6b9bff;--ok:#4cc27c;--no:#ff7070;--key:#34332f;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#1a1a18;--card:#262624;--tx:#eeede8;--mu:#9a988f;--bd:#3d3c38;--ac:#6b9bff;--ok:#4cc27c;--no:#ff7070;--key:#34332f;color-scheme:dark}
*{box-sizing:border-box}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
body{margin:0;background:var(--bg);color:var(--tx);font:16px/1.5 system-ui,-apple-system,"Segoe UI",Roboto,sans-serif}
main{max-width:640px;margin:0 auto;padding:16px}
h1{font-size:20px;margin:0 0 12px}
.row{display:flex;gap:8px;flex-wrap:wrap;align-items:center}
button{font:inherit;color:var(--tx);background:var(--key);border:1px solid var(--bd);border-radius:8px;padding:8px 10px;cursor:pointer;min-width:40px}
button.on{background:var(--ac);color:#fff;border-color:var(--ac)}
button.pri{background:var(--ac);color:#fff;border-color:var(--ac)}
.stat{color:var(--mu);font-size:14px;margin:10px 0}
.card{background:var(--card);border:1px solid var(--bd);border-radius:12px;padding:16px}
.q{font-size:19px;font-weight:600;margin-bottom:12px}
.q small{display:block;color:var(--mu);font-weight:400;font-size:13px}
input[type=text]{width:100%;font:inherit;font-size:20px;padding:10px;border-radius:8px;border:1px solid var(--bd);background:var(--bg);color:var(--tx)}
.fb{margin-top:12px;min-height:24px;font-size:18px}
.ok{color:var(--ok)}.no{color:var(--no)}
.ans{font-size:22px;font-weight:600}
.kb{margin-top:12px}
.keys{display:flex;flex-wrap:wrap;gap:6px;margin-top:8px}
.keys button{font-size:17px;padding:9px 11px}
.tabs{display:flex;gap:6px}
label{font-size:14px;color:var(--mu)}
main{display:flex;flex-direction:column;min-height:100dvh;padding:12px 14px 0}
h1{font-size:18px;margin:0 0 10px}
#cats{flex-wrap:nowrap;overflow-x:auto;padding-bottom:6px;-webkit-overflow-scrolling:touch}
#cats button{white-space:nowrap;border-radius:999px;padding:8px 14px;font-size:14px}
.stat{margin:8px 0;font-size:13px}
.card{border-radius:16px;padding:16px;box-shadow:0 1px 3px rgba(0,0,0,.08)}
.q{font-size:18px;line-height:1.35}
.ans{font-size:24px;word-break:break-word}
input[type=text]{font-size:20px;padding:12px;border-radius:12px}
#ck,#sk{flex:1;padding:12px}
.fb .row button{flex:1 1 100%;padding:12px}
.kb{position:sticky;bottom:0;margin:12px -14px 0;margin-top:auto;padding:8px 14px calc(8px + env(safe-area-inset-bottom,0px));background:var(--bg);border-top:1px solid var(--bd)}
.tabs button{flex:1;padding:8px 4px;font-size:14px}
.keys{display:grid;grid-template-columns:repeat(auto-fill,minmax(44px,1fr));gap:6px;max-height:28vh;overflow-y:auto;padding:2px 0}
.keys button{min-width:0;padding:10px 0;font-size:18px;border-radius:10px}
.keys button:last-child,.keys button:nth-last-child(2){grid-column:span 2}
label{font-size:12px}
</style>
</head>
<body>
<main>
<h1>Физикийн томъёо</h1>
<div class="row" id="cats"></div>
<div class="row" style="justify-content:space-between"><div class="stat" id="stat"></div><button id="rst">🔀 Дахин эхлүүлэх</button></div>
<div class="card" id="card"></div>
<div class="kb">
<div class="tabs" id="tabs"></div>
<div class="keys" id="keys"></div>
<div class="row" style="margin-top:10px"><label><input type="checkbox" id="nokb" checked> Утасны гарыг нуух (дэлгэцийн товчлуур ашиглах)</label></div>
</div>
</main>
<script>
var F=[
["m","Налуу шидсэн биеийн тусгалын зай","l = v₀²·sin2α / g",["l=v0^2sin2α/g","l=v0^2sin(2α)/g","l=v0v0sin2α/g","l=2v0tcosα"]],
["m","Тойргийн эргэлтийн өнцгийн хэмжээ","φ = ω₀t + εt²/2",["φ=ω0t+εt^2/2","φ=ω0t+εtt/2","φ=ω0t+(εt^2)/2"]],
["m","Нормаль хурдатгал","aₙ = v²/r",["an=v^2/r","an=vv/r","a=v^2/r","a=vv/r"]],
["m","Тангенциал хурдатгал","aτ = ε·r",["aτ=εr","a=εr","aτ=rε"]],
["m","Ньютоны 2-р хууль","F = ma",["f=ma","ma=f"]],
["m","Үрэлтийн хүч","Fүр = μN",["fүр=μn","fүр=nμ"]],
["m","Механик чадал","P = A/t",["p=a/t"]],
["m","Хөдөлгөөний тоо хэмжээ хадгалагдах хууль","m₁v₁ + m₂v₂ = m₁v₁′ + m₂v₂′",["m1v1+m2v2=m1v1'+m2v2'"]],
["m","Энерги хадгалагдах хууль","mv₁²/2 + mgh₁ = mv₂²/2 + mgh₂",["mv1^2/2+mgh1=mv2^2/2+mgh2","ek1+ep1=ek2+ep2","eₖ1+ep1=ek2+ep2"]],
["m","Механик ажил","A = F·s·cosα",["a=fscosα","a=fs"]],
["t","Изобар процесс","V₁/T₁ = V₂/T₂",["v1/t1=v2/t2"]],
["t","Идеал хийн төлөвийн тэгшитгэл (Менделеев-Клапейрон)","pV = νRT",["pv=νrt","pv=ν rt"]],
["t","Дотоод энергийн өөрчлөлт (нэг атомт идеал хий)","ΔU = (3/2)·νRΔT",["δu=3/2νrδt","δu=(3/2)νrδt","δu=1.5νrδt"]],
["t","Ашигт үйлийн коэффициент","η = (Q₁ − Q₂)/Q₁ · 100%",["η=(q1-q2)/q1100%","η=(q1-q2)/q1100","η=(q1-q2)/q1"]],
["t","Термодинамикийн 1-р хууль","Q = ΔU + A",["q=δu+a","q=u+a"]],
["t","Бодисын хэмжээ (моль)","ν = N/N_A",["ν=n/na","ν=n/n0"]],
["t","Молекулын дундаж кинетик энерги","Eₖ = (3/2)·kT",["ek=3/2kt","ek=(3/2)kt","e=3/2kt","ek=1.5kt"]],
["t","Хийн даралт (молекул-кинетик)","p = nkT",["p=nkt"]]
];
function norm(s){return s.toLowerCase().replace(/[₀-₉]/g,function(c){return String(c.charCodeAt(0)-8320)}).replace(/ₙ/g,"n").replace(/ₖ/g,"k").replace(/ₚ/g,"p").replace(/ₐ/g,"a").replace(/²/g,"^2").replace(/³/g,"^3").replace(/\^(?![0-9])/g,"'").replace(/[′’`´]/g,"'").replace(/[·*×\s_]/g,"").replace(/[−–]/g,"-").replace(/:/g,"/").replace(/,/g,".")}
var K={
"Хувьсагч":["v₀","v","v₁","v₂","t","t₁","t₂","s","l","r","h","g","a","aₙ","aτ","m","m₁","m₂","F","Fүр","N","N_A","A","P","E","Eₖ","Eₚ","U","Q","Q₁","Q₂","p","V","T","T₁","T₂","n","n₀","R","k","x","y"],
"Үйлдэл":["0","1","2","3","4","5","6","7","8","9",".","+","−","·",":","/","=","(",")","√","²","³","′","%"],
"Грек":["α","β","Δ","ε","η","θ","λ","μ","ν","π","ρ","τ","φ","ω","ω₀","Ω","₀","₁","₂"]
};
var cat="all",queue=[],cur=null,good=0,bad=0,total=0,tab="Хувьсагч",state="ask";
var $=function(i){return document.getElementById(i)};
function start(){queue=[];F.forEach(function(f,i){if(cat=="all"||f[0]==cat)queue.push(i)});for(var i=queue.length-1;i>0;i--){var j=Math.floor(Math.random()*(i+1));var t=queue[i];queue[i]=queue[j];queue[j]=t}good=0;bad=0;total=queue.length;drawCats();next()}
function drawCats(){var c=$("cats");c.innerHTML="";[["all","Бүгд"],["m","Механик"],["t","Молекул физик ба термодинамик"]].forEach(function(x){var b=document.createElement("button");b.textContent=x[1];if(cat==x[0])b.className="on";b.onclick=function(){cat=x[0];start()};c.appendChild(b)})}
function stat(){$("stat").textContent="Үлдсэн: "+queue.length+" · Зөв: "+good+" · Алдсан: "+bad}
function next(){stat();state="ask";var c=$("card");if(!queue.length){c.innerHTML='<div class="q">Дууслаа! 🎉</div><p>Нийт '+total+' томъёо. Алдсан удаа: '+bad+'.</p><button class="pri" id="rs">Дахин эхлэх</button>';$("rs").onclick=start;cur=null;return}
cur=queue[0];var f=F[cur];c.innerHTML='<div class="q">'+f[1]+'<small>Томъёог бичнэ үү</small></div><input type="text" id="in" autocomplete="off" autocapitalize="off" spellcheck="false"><div class="row" style="margin-top:10px"><button class="pri" id="ck">Шалгах</button><button id="sk">Хариуг харах</button></div><div class="fb" id="fb"></div>';
var inp=$("in");setMode();inp.onkeydown=function(e){if(e.key=="Enter")check()};$("ck").onclick=check;$("sk").onclick=function(){fail("")};inp.focus()}
function setMode(){var i=$("in");if(i)i.setAttribute("inputmode",$("nokb").checked?"none":"text")}
function check(){if(state!="ask")return;var v=norm($("in").value);if(!v)return;var ok=F[cur][3].some(function(a){return norm(a)==v});if(ok){state="done";good++;queue.shift();$("fb").innerHTML='<span class="ok">✓ Зөв!</span> <span class="ans">'+F[cur][2]+'</span>';stat();setTimeout(next,900)}else fail("Буруу. ")}
function fail(p){if(state!="ask")return;state="wrong";var fb=$("fb");fb.innerHTML='<span class="no">'+p+'Зөв хариулт:</span><div class="ans">'+F[cur][2]+'</div><div class="row" style="margin-top:10px"><button id="mine">Миний хариулт зөв</button><button class="pri" id="again">Үргэлжлүүлэх (дараа дахин асууна)</button></div>';
$("mine").onclick=function(){good++;queue.shift();next()};$("again").onclick=function(){bad++;queue.push(queue.shift());next()}}
function drawKeys(){var t=$("tabs");t.innerHTML="";Object.keys(K).forEach(function(n){var b=document.createElement("button");b.textContent=n;if(n==tab)b.className="on";b.onclick=function(){tab=n;drawKeys()};t.appendChild(b)});
var k=$("keys");k.innerHTML="";K[tab].forEach(function(s){var b=document.createElement("button");b.textContent=s;b.onmousedown=function(e){e.preventDefault()};b.onclick=function(){ins(s)};k.appendChild(b)});
var d=document.createElement("button");d.textContent="⌫";d.onclick=function(){var i=$("in");if(!i||state!="ask")return;var a=i.selectionStart,e=i.selectionEnd,v=i.value;if(a==e&&a>0){i.value=v.slice(0,a-1)+v.slice(e);i.setSelectionRange(a-1,a-1)}else{i.value=v.slice(0,a)+v.slice(e);i.setSelectionRange(a,a)}i.focus()};k.appendChild(d);
var c=document.createElement("button");c.textContent="Цэвэрлэх";c.onclick=function(){var i=$("in");if(i&&state=="ask"){i.value="";i.focus()}};k.appendChild(c)}
function ins(s){var i=$("in");if(!i||state!="ask")return;var a=i.selectionStart,e=i.selectionEnd;i.value=i.value.slice(0,a)+s+i.value.slice(e);var p=a+s.length;i.focus();i.setSelectionRange(p,p)}
$("nokb").onchange=setMode;
$("rst").onclick=function(){start()};drawKeys();start();
</script>
</body>
</html>