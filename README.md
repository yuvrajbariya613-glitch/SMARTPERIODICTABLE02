<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ELEMENT 360 | Offline Chemistry World</title>
<style>
:root{--bg:#080d1b;--panel:#111a30;--blue:#00d9ff;--text:#edf5ff}
*{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth}
body{background:var(--bg);color:var(--text);font-family:Arial,sans-serif;overflow-x:hidden}
header{padding:18px 7%;display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:15px;border-bottom:1px solid #243451;background:#0a1122;position:sticky;top:0;z-index:10}
.logo{color:var(--blue);font-size:23px;font-weight:bold;letter-spacing:2px}
nav{display:flex;gap:16px;flex-wrap:wrap}
nav a{color:white;text-decoration:none;font-size:14px}
nav a:hover{color:var(--blue)}
.hero{min-height:390px;padding:70px 8%;display:flex;align-items:center;justify-content:space-between;gap:25px;flex-wrap:wrap;background:radial-gradient(circle at 75% 50%,#183a68,#080d1b 60%)}
.hero h1{font-size:clamp(38px,6vw,65px);line-height:1.1}
.hero h1 span{color:var(--blue)}
.hero p{color:#aabbd3;margin:20px 0;line-height:1.7;max-width:550px}
.btn{background:linear-gradient(90deg,#00bfe8,#8655ff);border:0;color:white;padding:13px 22px;border-radius:7px;cursor:pointer;font-weight:bold}
.atom{width:190px;height:190px;position:relative;margin:20px auto}
.nucleus{width:28px;height:28px;border-radius:50%;background:var(--blue);box-shadow:0 0 30px var(--blue);position:absolute;top:81px;left:81px}
.orbit{position:absolute;border:2px solid #00d9ff99;border-radius:50%;width:180px;height:65px;top:62px;left:5px;animation:spin 4s linear infinite}
.orbit.two{transform:rotate(60deg);animation-duration:5s}
.orbit.three{transform:rotate(120deg);animation-duration:6s}
@keyframes spin{to{rotate:360deg}}
section{padding:50px 7%}
.section-title{text-align:center;font-size:30px;margin-bottom:12px}
.subtitle{color:#9cacc4;text-align:center;margin-bottom:28px}
.search{display:block;width:100%;max-width:450px;margin:20px auto;padding:14px;border-radius:8px;background:#111a30;border:1px solid var(--blue);color:white;font-size:16px}
.filters{display:flex;justify-content:center;gap:10px;flex-wrap:wrap;margin-bottom:22px}
.filters button{background:#17243c;border:1px solid #344768;color:white;padding:9px 15px;border-radius:20px;cursor:pointer}
.filters button.active,.filters button:hover{background:#12628b}
.table-wrap{overflow-x:auto;padding:5px}
.periodic{display:grid;grid-template-columns:repeat(18,minmax(48px,1fr));gap:5px;min-width:950px}
.element{min-height:75px;background:#152c49;border:1px solid #28618a;border-radius:7px;text-align:center;padding:6px 2px;cursor:pointer;color:white;transition:.2s}
.element:hover{transform:scale(1.06);box-shadow:0 0 15px var(--blue);z-index:2}
.element small{display:block;font-size:10px;color:#b4c6dc}
.element strong{display:block;font-size:19px;color:var(--blue);margin:5px}
.element .ename{font-size:9px;overflow-wrap:anywhere}
.alkali{background:#422438}.alkaline{background:#473624}.transition{background:#243b55}.post{background:#25483e}.metalloid{background:#24504e}.nonmetal{background:#183d61}.halogen{background:#3e2d62}.noble{background:#502b51}.lanthanide{background:#314d38}.actinide{background:#52342b}
.details{display:none;background:linear-gradient(135deg,#172947,#101a30);border:1px solid var(--blue);padding:22px;border-radius:14px;margin-top:28px}
.details h2{color:var(--blue);margin-bottom:18px}
.info-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(145px,1fr));gap:10px}
.info{background:#0c1629;padding:13px;border-radius:8px;border:1px solid #273d5b;overflow-wrap:anywhere}
.info small{color:#8fa8c7}
.info h3{margin-top:7px;color:var(--blue);font-size:15px}
.atom-section{margin-top:25px;padding:18px;text-align:center;background:#080f20;border:1px solid var(--blue);border-radius:15px}
.atom-section h2{color:var(--blue)}
.atom-section p{color:#aabbd3;margin:10px 0}
#atom3d{width:100%;height:320px;background:radial-gradient(circle,#183a68,#080d1b 75%);border-radius:12px;overflow:hidden}
#atom3d canvas{width:100%;height:100%;display:block;touch-action:pan-y}
.cards{display:grid;grid-template-columns:repeat(auto-fit,minmax(210px,1fr));gap:18px}
.card{background:var(--panel);border:1px solid #263d60;border-radius:12px;padding:20px;transition:.2s}
.card:hover{transform:translateY(-5px);border-color:var(--blue)}
.symbol{font-size:34px;color:var(--blue);margin-bottom:10px}
.card p{color:#aabbd3;line-height:1.6;margin-top:9px}
.quiz{max-width:650px;margin:auto;background:var(--panel);border:1px solid #304969;border-radius:12px;padding:23px}
.option{display:block;width:100%;padding:12px;margin-top:10px;background:#1b2a44;color:white;border:1px solid #3b5577;border-radius:7px;text-align:left;cursor:pointer}
.option:hover{background:#17496a}
.option:disabled{cursor:default;opacity:.85}
#result{margin-top:15px;color:var(--blue);min-height:22px}
footer{text-align:center;padding:28px;background:#080b15;color:#8ea3c0;border-top:1px solid #273a54}
@media(max-width:700px){header{justify-content:center}nav{justify-content:center}.hero{text-align:center;justify-content:center}.hero h1{font-size:42px}#atom3d{height:280px}}
</style>
</head>
<body>
<header><div class="logo">⚛ ELEMENT 360</div><nav><a href="#home">Home</a><a href="#periodic">Periodic Table</a><a href="#engineering">Applications</a><a href="#quiz">Quiz</a></nav></header>
<div class="hero" id="home"><div><h1>Explore The<br><span>World Of Elements</span></h1><p>Discover all 118 chemical elements, their atomic properties, scientific importance and real-world applications in Chemical Engineering.</p><button class="btn" onclick="document.getElementById('periodic').scrollIntoView()">Explore Elements →</button></div><div class="atom"><div class="nucleus"></div><div class="orbit"></div><div class="orbit two"></div><div class="orbit three"></div></div></div>
<section id="periodic"><h2 class="section-title">Periodic Table</h2><p class="subtitle">Select any element to explore its properties and interactive atom model.</p>
<input id="search" class="search" placeholder="🔍 Search element or symbol..." oninput="renderTable()">
<div class="filters"><button class="active" data-filter="all" onclick="setFilter('all',this)">All</button><button data-filter="metal" onclick="setFilter('metal',this)">Metals</button><button data-filter="nonmetal" onclick="setFilter('nonmetal',this)">Nonmetals</button><button data-filter="noble" onclick="setFilter('noble',this)">Noble Gases</button><button data-filter="metalloid" onclick="setFilter('metalloid',this)">Metalloids</button></div>
<div class="table-wrap"><div class="periodic" id="table"></div></div>
<div class="details" id="details"><h2 id="detailTitle"></h2><div class="info-grid" id="detailInfo"></div><div class="atom-section"><h2>⚛ Interactive Atom Model</h2><p>Drag left/right to rotate • Model is a simplified educational illustration</p><div id="atom3d"><canvas id="atomCanvas"></canvas></div><p id="atomCaption">Bohr-style shell visualization</p></div><div style="margin-top:22px"><h2>About This Element</h2><p id="detailUse" style="margin-top:10px;color:#b5c7dc;line-height:1.8"></p></div></div>
</section>
<section id="engineering"><h2 class="section-title">Chemical Engineering Hub</h2><p class="subtitle">Elements used in industrial processes</p><div class="cards">
<div class="card"><div class="symbol">Fe</div><h3>Iron</h3><p>Used in steel manufacturing, construction and industrial equipment.</p></div>
<div class="card"><div class="symbol">Ni</div><h3>Nickel</h3><p>Used in alloys, corrosion-resistant materials and industrial catalysts.</p></div>
<div class="card"><div class="symbol">Al</div><h3>Aluminium</h3><p>Used in heat exchangers, process equipment and lightweight structures.</p></div>
<div class="card"><div class="symbol">Cu</div><h3>Copper</h3><p>Used in electrical equipment and heat transfer applications.</p></div>
<div class="card"><div class="symbol">Ti</div><h3>Titanium</h3><p>Used in corrosion-resistant equipment and chemical processing plants.</p></div>
<div class="card"><div class="symbol">Pt</div><h3>Platinum</h3><p>Used as a catalyst in several chemical and industrial reactions.</p></div>
</div></section>
<section id="quiz"><h2 class="section-title">Chemistry Challenge</h2><p class="subtitle">Test your chemistry knowledge!</p><div class="quiz"><h3 id="question">Ready for a question?</h3><div id="options"></div><p id="result"></p><button class="btn" style="margin-top:18px" onclick="nextQuestion()">Next Question →</button></div></section>
<footer><h3>⚛ ELEMENT 360</h3><p style="margin-top:10px">Chemical Engineering | First Year Project</p><p style="margin-top:10px">Created by: KRISHNAKUMAR BARIYA, 
MALKESH BOGHANI,
JAY PATEL</p><p style="margin-top:10px">© 2026 Chemistry World</p></footer>
<script>
"use strict";
const raw = `Hydrogen|H|1|nonmetal
Helium|He|2|noble
Lithium|Li|3|alkali
Beryllium|Be|4|alkaline
Boron|B|5|metalloid
Carbon|C|6|nonmetal
Nitrogen|N|7|nonmetal
Oxygen|O|8|nonmetal
Fluorine|F|9|halogen
Neon|Ne|10|noble
Sodium|Na|11|alkali
Magnesium|Mg|12|alkaline
Aluminium|Al|13|post
Silicon|Si|14|metalloid
Phosphorus|P|15|nonmetal
Sulfur|S|16|nonmetal
Chlorine|Cl|17|halogen
Argon|Ar|18|noble
Potassium|K|19|alkali
Calcium|Ca|20|alkaline
Scandium|Sc|21|transition
Titanium|Ti|22|transition
Vanadium|V|23|transition
Chromium|Cr|24|transition
Manganese|Mn|25|transition
Iron|Fe|26|transition
Cobalt|Co|27|transition
Nickel|Ni|28|transition
Copper|Cu|29|transition
Zinc|Zn|30|transition
Gallium|Ga|31|post
Germanium|Ge|32|metalloid
Arsenic|As|33|metalloid
Selenium|Se|34|nonmetal
Bromine|Br|35|halogen
Krypton|Kr|36|noble
Rubidium|Rb|37|alkali
Strontium|Sr|38|alkaline
Yttrium|Y|39|transition
Zirconium|Zr|40|transition
Niobium|Nb|41|transition
Molybdenum|Mo|42|transition
Technetium|Tc|43|transition
Ruthenium|Ru|44|transition
Rhodium|Rh|45|transition
Palladium|Pd|46|transition
Silver|Ag|47|transition
Cadmium|Cd|48|transition
Indium|In|49|post
Tin|Sn|50|post
Antimony|Sb|51|metalloid
Tellurium|Te|52|metalloid
Iodine|I|53|halogen
Xenon|Xe|54|noble
Caesium|Cs|55|alkali
Barium|Ba|56|alkaline
Lanthanum|La|57|lanthanide
Cerium|Ce|58|lanthanide
Praseodymium|Pr|59|lanthanide
Neodymium|Nd|60|lanthanide
Promethium|Pm|61|lanthanide
Samarium|Sm|62|lanthanide
Europium|Eu|63|lanthanide
Gadolinium|Gd|64|lanthanide
Terbium|Tb|65|lanthanide
Dysprosium|Dy|66|lanthanide
Holmium|Ho|67|lanthanide
Erbium|Er|68|lanthanide
Thulium|Tm|69|lanthanide
Ytterbium|Yb|70|lanthanide
Lutetium|Lu|71|lanthanide
Hafnium|Hf|72|transition
Tantalum|Ta|73|transition
Tungsten|W|74|transition
Rhenium|Re|75|transition
Osmium|Os|76|transition
Iridium|Ir|77|transition
Platinum|Pt|78|transition
Gold|Au|79|transition
Mercury|Hg|80|transition
Thallium|Tl|81|post
Lead|Pb|82|post
Bismuth|Bi|83|post
Polonium|Po|84|post
Astatine|At|85|halogen
Radon|Rn|86|noble
Francium|Fr|87|alkali
Radium|Ra|88|alkaline
Actinium|Ac|89|actinide
Thorium|Th|90|actinide
Protactinium|Pa|91|actinide
Uranium|U|92|actinide
Neptunium|Np|93|actinide
Plutonium|Pu|94|actinide
Americium|Am|95|actinide
Curium|Cm|96|actinide
Berkelium|Bk|97|actinide
Californium|Cf|98|actinide
Einsteinium|Es|99|actinide
Fermium|Fm|100|actinide
Mendelevium|Md|101|actinide
Nobelium|No|102|actinide
Lawrencium|Lr|103|actinide
Rutherfordium|Rf|104|transition
Dubnium|Db|105|transition
Seaborgium|Sg|106|transition
Bohrium|Bh|107|transition
Hassium|Hs|108|transition
Meitnerium|Mt|109|transition
Darmstadtium|Ds|110|transition
Roentgenium|Rg|111|transition
Copernicium|Cn|112|transition
Nihonium|Nh|113|post
Flerovium|Fl|114|post
Moscovium|Mc|115|post
Livermorium|Lv|116|post
Tennessine|Ts|117|halogen
Oganesson|Og|118|noble`;
const elements=raw.split("\n").map(line=>{const [name,symbol,n,type]=line.split("|");return {name,symbol,num:+n,type}});
const positions={1:[1,1],2:[18,1],3:[1,2],4:[2,2],5:[13,2],6:[14,2],7:[15,2],8:[16,2],9:[17,2],10:[18,2],11:[1,3],12:[2,3],13:[13,3],14:[14,3],15:[15,3],16:[16,3],17:[17,3],18:[18,3],19:[1,4],20:[2,4],21:[3,4],22:[4,4],23:[5,4],24:[6,4],25:[7,4],26:[8,4],27:[9,4],28:[10,4],29:[11,4],30:[12,4],31:[13,4],32:[14,4],33:[15,4],34:[16,4],35:[17,4],36:[18,4],37:[1,5],38:[2,5],39:[3,5],40:[4,5],41:[5,5],42:[6,5],43:[7,5],44:[8,5],45:[9,5],46:[10,5],47:[11,5],48:[12,5],49:[13,5],50:[14,5],51:[15,5],52:[16,5],53:[17,5],54:[18,5],55:[1,6],56:[2,6],72:[4,6],73:[5,6],74:[6,6],75:[7,6],76:[8,6],77:[9,6],78:[10,6],79:[11,6],80:[12,6],81:[13,6],82:[14,6],83:[15,6],84:[16,6],85:[17,6],86:[18,6],87:[1,7],88:[2,7],104:[4,7],105:[5,7],106:[6,7],107:[7,7],108:[8,7],109:[9,7],110:[10,7],111:[11,7],112:[12,7],113:[13,7],114:[14,7],115:[15,7],116:[16,7],117:[17,7],118:[18,7]};
for(let n=57;n<=71;n++)positions[n]=[n-54,9];
for(let n=89;n<=103;n++)positions[n]=[n-86,10];
let activeFilter="all",selected=null,rotation=0,dragging=false,lastX=0,animFrame=0;
function renderTable(){const q=document.getElementById("search").value.trim().toLowerCase(),table=document.getElementById("table");table.innerHTML="";elements.forEach(e=>{const match=e.name.toLowerCase().includes(q)||e.symbol.toLowerCase().includes(q)||String(e.num)===q;const group=e.type==="noble"?"noble":e.type==="metalloid"?"metalloid":e.type==="nonmetal"?"nonmetal":e.type==="halogen"?"nonmetal":"metal";const ok=activeFilter==="all"||(activeFilter==="metal"&&group==="metal")||(activeFilter==="nonmetal"&&group==="nonmetal")||(activeFilter==="noble"&&e.type==="noble")||(activeFilter==="metalloid"&&e.type==="metalloid");if(!match||!ok)return;const b=document.createElement("button");b.className="element "+e.type;b.innerHTML=`<small>${e.num}</small><strong>${e.symbol}</strong><span class="ename">${e.name}</span>`;b.title=e.name;b.onclick=()=>showElement(e);const p=positions[e.num];if(p){b.style.gridColumn=p[0];b.style.gridRow=p[1]}else{b.style.gridColumn="auto";b.style.gridRow="8"}table.appendChild(b)});if(!table.children.length)table.innerHTML='<p style="grid-column:1/-1;text-align:center;padding:25px;color:#aabbd3">No matching element found.</p>'}
function setFilter(f,btn){activeFilter=f;document.querySelectorAll(".filters button").forEach(x=>x.classList.remove("active"));btn.classList.add("active");renderTable()}
function shellConfig(n){const caps=[2,8,18,32,32,18,8],out=[];let left=n;for(const cap of caps){if(left<=0)break;const count=Math.min(left,cap);out.push(count);left-=count}return out}
function showElement(e){selected=e;document.getElementById("details").style.display="block";document.getElementById("detailTitle").textContent=`${e.name} (${e.symbol})`;const shells=shellConfig(e.num).join(", ");const props=[["Atomic Number",e.num],["Chemical Symbol",e.symbol],["Element Name",e.name],["Element Category",e.type],["Protons",e.num],["Electrons (neutral atom)",e.num],["Approx. Shell Distribution",shells],["Atomic Number Meaning","Number of protons"]];document.getElementById("detailInfo").innerHTML=props.map(([k,v])=>`<div class="info"><small>${k}</small><h3>${v}</h3></div>`).join("");document.getElementById("detailUse").textContent=uses[e.symbol]||`${e.name} is a chemical element with atomic number ${e.num}. Its properties and applications depend on its chemical form and conditions.`;document.getElementById("atomCaption").textContent=`${e.name}: ${e.num} protons and ${e.num} electrons in a neutral atom. Shell distribution: ${shells}.`;drawAtom();document.getElementById("details").scrollIntoView({behavior:"smooth",block:"start"})}
const uses={H:"Hydrogen is used in ammonia production, petroleum refining and fuel cells.",He:"Helium is used in cryogenics, leak detection and shielding atmospheres.",C:"Carbon is essential in organic chemistry and is used in steel, electrodes and many materials.",N:"Nitrogen is used to manufacture ammonia and fertilizers and to provide inert atmospheres.",O:"Oxygen is used in medical applications, combustion and steelmaking.",Na:"Sodium compounds are widely used in chemical manufacturing and glass production.",Al:"Aluminium is used in transport, packaging, heat exchangers and lightweight structures.",Si:"Silicon is used in glass, ceramics, semiconductors and solar cells.",Cl:"Chlorine is used in water disinfection and the manufacture of many chemicals.",Fe:"Iron is the main ingredient in steel and is widely used in construction and machinery.",Cu:"Copper is used in electrical wiring, motors and heat exchangers.",Ni:"Nickel is used in stainless steel, alloys, batteries and catalysts.",Ti:"Titanium is used in corrosion-resistant equipment, aerospace and medical devices.",Pt:"Platinum is used as a catalyst in chemical processes and vehicle exhaust systems.",Au:"Gold is used in electronics, jewellery and specialist applications."};
const canvas=document.getElementById("atomCanvas"),ctx=canvas.getContext("2d");
function drawAtom(){const rect=canvas.getBoundingClientRect(),dpr=window.devicePixelRatio||1;canvas.width=Math.max(1,rect.width*dpr);canvas.height=Math.max(1,rect.height*dpr);ctx.setTransform(dpr,0,0,dpr,0,0);const w=rect.width,h=rect.height,cx=w/2,cy=h/2,scale=Math.min(w,h)/2.7;ctx.clearRect(0,0,w,h);ctx.save();ctx.translate(cx,cy);ctx.rotate(rotation);const shells=shellConfig(selected?selected.num:6);shells.forEach((count,i)=>{const r=scale*(.35+i*.29);ctx.beginPath();ctx.ellipse(0,0,r,r*.58,i*.55,0,Math.PI*2);ctx.strokeStyle="#00d9ff99";ctx.lineWidth=1.5;ctx.stroke();for(let j=0;j<count;j++){const a=(Math.PI*2*j/count)+i*.7+animFrame*.012,x=Math.cos(a)*r,y=Math.sin(a)*r*.58;ctx.beginPath();ctx.arc(x,y,4,0,Math.PI*2);ctx.fillStyle="#a855f7";ctx.fill()}});ctx.beginPath();ctx.arc(0,0,Math.max(9,Math.min(18,scale*.11)),0,Math.PI*2);ctx.fillStyle="#00d9ff";ctx.shadowColor="#00d9ff";ctx.shadowBlur=20;ctx.fill();ctx.restore();animFrame++;if(document.getElementById("details").style.display==="block")requestAnimationFrame(drawAtom)}
canvas.addEventListener("pointerdown",e=>{dragging=true;lastX=e.clientX;canvas.setPointerCapture(e.pointerId)});
canvas.addEventListener("pointermove",e=>{if(!dragging)return;rotation+=(e.clientX-lastX)*.01;lastX=e.clientX;drawAtom()});
canvas.addEventListener("pointerup",()=>dragging=false);canvas.addEventListener("pointercancel",()=>dragging=false);
window.addEventListener("resize",()=>{if(selected)drawAtom()});
const questions=[{q:"What is the chemical symbol of Oxygen?",a:["Ox","O","Og","On"],c:1},{q:"How many elements are currently in the periodic table?",a:["108","112","118","120"],c:2},{q:"Which element is used in pencil lead?",a:["Lead","Carbon","Iron","Silicon"],c:1},{q:"What is the chemical symbol of Gold?",a:["Gd","Go","Au","Ag"],c:2},{q:"Which gas is commonly used to fill balloons?",a:["Oxygen","Helium","Chlorine","Nitrogen"],c:1}];
let qi=0,answered=false,score=0;
function loadQuestion(){answered=false;const q=questions[qi%questions.length];document.getElementById("question").textContent=`Q${qi+1}. ${q.q}`;document.getElementById("options").innerHTML="";document.getElementById("result").textContent="";q.a.forEach((a,i)=>{const b=document.createElement("button");b.className="option";b.textContent=a;b.onclick=()=>checkAnswer(i,b);document.getElementById("options").appendChild(b)})}
function checkAnswer(i,btn){if(answered)return;answered=true;const q=questions[qi%questions.length];document.querySelectorAll(".option").forEach((b,j)=>{b.disabled=true;if(j===q.c)b.style.borderColor="#22c55e"});if(i===q.c){score++;document.getElementById("result").textContent="✓ Correct answer! Score: "+score}else{btn.style.borderColor="#ef4444";document.getElementById("result").textContent="✗ Correct answer: "+q.a[q.c]}}
function nextQuestion(){qi++;loadQuestion()}
renderTable();loadQuestion();
</script>
</body>
</html>
