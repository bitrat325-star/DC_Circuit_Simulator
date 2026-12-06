##PROMPT 1:
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Nodal Circuit Bench</title>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Schibsted+Grotesk:wght@400;600;700&display=swap">
<style>
:root{--bg:#eef3ef;--panel:#fbfdfb;--fg:#17302f;--muted:#5d7472;--grid:#b9cbc6;--part:#0f5c63;--sel:#c77d00;--gnd:#17302f;--tag:#a3361f;--line:#c5d5d0;
box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#11191a;--panel:#192425;--fg:#e2efec;--muted:#8fa8a4;--grid:#34494a;--part:#5fc3c8;--sel:#f0b04a;--gnd:#e2efec;--tag:#ff9a80;--line:#2c3f40}}
*{box-sizing:border-box}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
body{margin:0;background:var(--bg);color:var(--fg);font-family:"Schibsted Grotesk",system-ui,sans-serif;line-height:1.45}
main{max-width:860px;margin:0 auto;padding:16px 14px 40px}
h1{font-size:1.35rem;margin:4px 0 2px}
.sub{color:var(--muted);margin:0 0 12px;font-size:.92rem}
.bar{display:flex;flex-wrap:wrap;gap:6px;margin-bottom:8px}
button{font:inherit;color:var(--fg);background:var(--panel);border:1.5px solid var(--line);border-radius:8px;padding:8px 12px;cursor:pointer;min-height:40px}
button[aria-pressed="true"]{border-color:var(--part);background:var(--part);color:var(--bg);font-weight:600}
button.run{background:var(--sel);border-color:var(--sel);color:#1b1200;font-weight:700;margin-left:auto}
button:focus-visible,input:focus-visible{outline:3px solid var(--sel);outline-offset:2px}
#status{min-height:1.4em;font-size:.9rem;color:var(--muted);margin:0 0 8px}
.board{background:var(--panel);border:1.5px solid var(--line);border-radius:10px;overflow-x:auto}
svg{display:block;width:100%;min-width:520px;height:auto;touch-action:manipulation;user-select:none}
.edit{display:none;align-items:center;gap:8px;flex-wrap:wrap;margin:10px 0;padding:10px;background:var(--panel);border:1.5px solid var(--line);border-radius:10px}
.edit.on{display:flex}
.edit input{font:inherit;width:9em;padding:7px 9px;border:1.5px solid var(--line);border-radius:6px;background:var(--bg);color:var(--fg)}
#out{margin-top:14px;background:var(--panel);border:1.5px solid var(--line);border-radius:10px;padding:12px 14px}
#out h2{font-size:1rem;margin:10px 0 4px}
#out h2:first-child{margin-top:0}
#out table{border-collapse:collapse;width:100%;font-variant-numeric:tabular-nums}
#out td,#out th{text-align:left;padding:4px 6px;border-bottom:1px solid var(--line);font-size:.92rem}
#out th{font-weight:600;color:var(--muted)}
.err{color:var(--tag);font-weight:600}
.note{color:var(--muted);font-size:.82rem;margin:8px 0 0}
.wrap{overflow-x:auto}
</style>
</head>
<body>
<main>
<h1>Nodal circuit bench</h1>
<p class="sub">Pick a part, tap two grid points to place it, then press Solve.</p>
<div class="bar" id="tools" role="group" aria-label="Tools"></div>
<p id="status" aria-live="polite"></p>
<div class="board"><svg id="svg" role="img" aria-label="Circuit grid"></svg></div>
<div class="edit" id="edit">
  <label for="val" id="vlabel">Value</label>
  <input id="val" autocomplete="off" inputmode="text">
  <span id="unit"></span>
  <button id="del">Delete part</button>
</div>
<div id="out" hidden></div>
</main>
<script>
"use strict";
/* ---------- State ---------- */
const COLS=12, ROWS=8, S=50, PAD=30;
const W=(COLS-1)*S+2*PAD, H=(ROWS-1)*S+2*PAD;
const TOOLS=[["select","Select"],["V","Voltage source"],["R","Resistor"],["W","Wire"],["G","Ground"]];
const state={parts:[],grounds:[],tool:"select",pending:null,sel:null,result:null,nextId:1};
const $=id=>document.getElementById(id);
const px=p=>[PAD+p[0]*S,PAD+p[1]*S];
const key=p=>p[0]+","+p[1];

/* Starting circuit: 10 V source, R1 and R2 in series, ground at the source minus */
function addPart(type,a,b,val){state.parts.push({id:state.nextId++,type,a,b,val})}
addPart("V",[2,2],[2,5],10);
addPart("R",[2,2],[5,2],1000);
addPart("R",[5,2],[5,5],2000);
addPart("W",[5,5],[2,5],0);
state.grounds.push([2,5]);

/* ---------- Value helpers ---------- */
function parseVal(s){
  const m=/^\s*([-+]?(?:\d+\.?\d*|\.\d+)(?:e[-+]?\d+)?)\s*([kMmuµ]?)/.exec(s);
  if(!m) return NaN;
  return parseFloat(m[1])*({k:1e3,M:1e6,m:1e-3,u:1e-6,"µ":1e-6}[m[2]]||1);
}
function fmt(x,unit){
  if(Math.abs(x)<1e-12) return "0 "+unit;
  const P=[[1e6,"M"],[1e3,"k"],[1,""],[1e-3,"m"],[1e-6,"µ"]];
  for(const [f,s] of P){ if(Math.abs(x)>=f*0.9995) return +(x/f).toPrecision(4)+" "+s+unit; }
  return x.toExponential(2)+" "+unit;
}

/* ---------- Solver: modified nodal analysis ---------- */
function solve(){
  if(!state.grounds.length) throw new Error("Place a ground so the circuit has a 0 V reference.");
  const par={};
  const find=k=>{ if(!(k in par)) par[k]=k; while(par[k]!==k){par[k]=par[par[k]];k=par[k]} return k };
  const union=(a,b)=>{par[find(a)]=find(b)};
  state.parts.filter(p=>p.type==="W").forEach(p=>union(key(p.a),key(p.b)));
  state.grounds.forEach(g=>union(key(g),key(state.grounds[0])));
  const elems=state.parts.filter(p=>p.type!=="W");
  if(!elems.length) throw new Error("Add at least one source or resistor.");
  const gnd=find(key(state.grounds[0]));
  const nodeIdx={}; const nodeKeys=[];
  const idx=k=>{const r=find(k); if(r===gnd) return -1; if(!(r in nodeIdx)){nodeIdx[r]=nodeKeys.length;nodeKeys.push(r)} return nodeIdx[r]};
  elems.forEach(p=>{p.ia=idx(key(p.a));p.ib=idx(key(p.b))});
  const srcs=elems.filter(p=>p.type==="V");
  const n=nodeKeys.length, N=n+srcs.length;
  const A=Array.from({length:N},()=>new Array(N).fill(0)), z=new Array(N).fill(0);
  elems.forEach(p=>{
    if(p.type==="R"){
      if(!(p.val>0)) throw new Error("Resistor values must be greater than 0.");
      const g=1/p.val;
      if(p.ia>=0) A[p.ia][p.ia]+=g;
      if(p.ib>=0) A[p.ib][p.ib]+=g;
      if(p.ia>=0&&p.ib>=0){A[p.ia][p.ib]-=g;A[p.ib][p.ia]-=g}
    }
  });
  srcs.forEach((p,k)=>{
    const r=n+k;
    if(p.ia>=0){A[p.ia][r]+=1;A[r][p.ia]+=1}
    if(p.ib>=0){A[p.ib][r]-=1;A[r][p.ib]-=1}
    z[r]=p.val;
  });
  const x=gauss(A,z);
  const volt=k=>{const r=find(k);return r===gnd?0:x[nodeIdx[r]]};
  const nodes=[{name:"GND",v:0,pts:[]}].concat(nodeKeys.map((r,i)=>({name:"N"+(i+1),v:x[i],pts:[]})));
  const nameOf={}; nodes.forEach((nd,i)=>{nameOf[i===0?gnd:nodeKeys[i-1]]=nd});
  for(const k in par){const nd=nameOf[find(k)]; if(nd) nd.pts.push(k)}
  const used=new Set(); elems.forEach(p=>{used.add(key(p.a));used.add(key(p.b))});
  nodes.forEach(nd=>nd.pts=nd.pts.filter(k=>used.has(k)||nd.name==="GND"));
  const branches=elems.map(p=>{
    const va=volt(key(p.a)),vb=volt(key(p.b));
    if(p.type==="R") return {p,label:"R"+p.id,i:(va-vb)/p.val,note:"a → b"};
    return {p,label:"V"+p.id,i:-x[n+srcs.indexOf(p)],note:"out of + terminal"};
  });
  return {nodes,branches};
}
function gauss(A,z){
  const N=z.length; const M=A.map((r,i)=>r.concat([z[i]]));
  for(let c=0;c<N;c++){
    let piv=c; for(let r=c+1;r<N;r++) if(Math.abs(M[r][c])>Math.abs(M[piv][c])) piv=r;
    if(Math.abs(M[piv][c])<1e-12) throw new Error("The circuit can’t be solved. Check for parts not connected to ground, or sources wired in parallel or as a short.");
    [M[c],M[piv]]=[M[piv],M[c]];
    for(let r=0;r<N;r++){ if(r===c) continue; const f=M[r][c]/M[c][c]; if(f) for(let k=c;k<=N;k++) M[r][k]-=f*M[c][k]; }
  }
  return M.map((r,i)=>r[N]/r[i]);
}

/* ---------- Rendering ---------- */
function partSVG(p){
  const [x1,y1]=px(p.a),[x2,y2]=px(p.b);
  const dx=x2-x1,dy=y2-y1,L=Math.hypot(dx,dy),ang=Math.atan2(dy,dx)*180/Math.PI;
  const mx=(x1+x2)/2,my=(y1+y2)/2,ux=dx/L,uy=dy/L;
  let px_=-uy,py_=ux; if(py_>0||(py_===0&&px_<0)){px_=-px_;py_=-py_}
  const cls="part"+(state.sel===p.id?" sel":"");
  let body="",label="";
  if(p.type==="W") body=`<line x1="${x1}" y1="${y1}" x2="${x2}" y2="${y2}"/>`;
  else{
    const sh=p.type==="R"
      ?`M${-L/2} 0L-20 0L-15 -9L-5 9L5 -9L15 9L20 0L${L/2} 0`
      :`M${-L/2} 0H-5M5 0H${L/2}M-5 -13V13M5 -6V6`;
    body=`<g transform="translate(${mx} ${my}) rotate(${ang})"><path d="${sh}"/></g>`;
    const t=fmt(p.val,p.type==="R"?"Ω":"V");
    label=`<text class="lbl" x="${mx+px_*24}" y="${my+py_*24+4}" text-anchor="middle">${(p.type==="R"?"R":"V")+p.id} ${t}</text>`;
    if(p.type==="V") label+=`<text class="lbl" x="${x1+ux*16+px_*13}" y="${y1+uy*16+py_*13+4}" text-anchor="middle">+</text>`;
  }
  const hit=state.tool==="select"?`<line class="hit" data-part="${p.id}" x1="${x1}" y1="${y1}" x2="${x2}" y2="${y2}"/>`:"";
  return `<g class="${cls}">${body}</g>${label}${hit}`;
}
function render(){
  let s=`<style>.part path,.part line{fill:none;stroke:var(--part);stroke-width:2.4;stroke-linecap:round;stroke-linejoin:round}
  .part.sel path,.part.sel line{stroke:var(--sel);stroke-width:3.4}
  .lbl{font:600 12px "Schibsted Grotesk",system-ui,sans-serif;fill:var(--fg)}
  .tag{font:700 12px "Schibsted Grotesk",system-ui,sans-serif;fill:var(--tag)}
  .hit{stroke:transparent;stroke-width:22;cursor:pointer;pointer-events:stroke}
  .pt{fill:transparent;cursor:pointer}
  .gnd{fill:none;stroke:var(--gnd);stroke-width:2.4;stroke-linecap:round}</style>`;
  s+=`<g viewBox="0 0 ${W} ${H}"></g>`;
  for(let y=0;y<ROWS;y++)for(let x=0;x<COLS;x++){
    const [cx,cy]=px([x,y]);
    s+=`<circle cx="${cx}" cy="${cy}" r="2.2" fill="var(--grid)"/>`;
  }
  state.parts.forEach(p=>s+=partSVG(p));
  state.grounds.forEach((g,i)=>{
    const [cx,cy]=px(g);
    s+=`<g class="gnd" transform="translate(${cx} ${cy})"><path d="M0 0V9M-12 9H12M-8 14H8M-4 19H4"/></g>`;
    if(state.tool==="select") s+=`<circle class="pt" data-gnd="${i}" cx="${cx}" cy="${cy+10}" r="14"/>`;
  });
  if(state.pending){const [cx,cy]=px(state.pending);s+=`<circle cx="${cx}" cy="${cy}" r="7" fill="none" stroke="var(--sel)" stroke-width="3"/>`}
  if(state.result){
    state.result.nodes.forEach(nd=>{
      if(!nd.pts.length) return;
      const [a,b]=nd.pts[0].split(",").map(Number); const [cx,cy]=px([a,b]);
      s+=`<text class="tag" x="${cx+7}" y="${cy-8}">${nd.name} ${fmt(nd.v,"V")}</text>`;
    });
  }
  if(state.tool!=="select"){
    for(let y=0;y<ROWS;y++)for(let x=0;x<COLS;x++){
      const [cx,cy]=px([x,y]);
      s+=`<circle class="pt" data-x="${x}" data-y="${y}" cx="${cx}" cy="${cy}" r="${S*0.4}"/>`;
    }
  }
  $("svg").setAttribute("viewBox",`0 0 ${W} ${H}`);
  $("svg").innerHTML=s;
  renderEdit(); renderTools(); renderStatus(); renderOut();
}
function renderTools(){
  $("tools").innerHTML=TOOLS.map(([k,n])=>`<button data-tool="${k}" aria-pressed="${state.tool===k}">${n}</button>`).join("")
   +`<button class="run" id="run">Solve</button>`;
}
function renderStatus(){
  const t=state.tool;
  $("status").textContent=t==="select"?"Tap a part or ground to edit it."
   :t==="G"?"Tap a grid point to place or remove a ground."
   :state.pending?"Now tap the second point."
   :"Tap the first point of the "+(t==="V"?"voltage source (the + side)":t==="R"?"resistor":"wire")+".";
}
function renderEdit(){
  const p=state.parts.find(q=>q.id===state.sel), box=$("edit");
  box.classList.toggle("on",state.sel!==null);
  if(state.sel===null) return;
  const isW=p&&p.type==="W";
  $("val").style.display=$("unit").style.display=$("vlabel").style.display=(p&&!isW)?"":"none";
  if(p&&!isW){
    $("vlabel").textContent=p.type==="R"?"Resistance":"Voltage";
    $("unit").textContent=p.type==="R"?"Ω (k, M allowed)":"V";
    if(document.activeElement!==$("val")) $("val").value=p.val;
  }
  $("del").textContent=p?"Delete "+(p.type==="W"?"wire":p.type+p.id):"Delete";
}
function renderOut(){
  const o=$("out"); const r=state.result;
  if(!r){o.hidden=true;return}
  o.hidden=false;
  if(r.error){o.innerHTML=`<p class="err">${r.error}</p>`;return}
  o.innerHTML=`<h2>Node voltages</h2><div class="wrap"><table><tr><th>Node</th><th>Voltage</th></tr>`
   +r.nodes.map(n=>`<tr><td>${n.name}</td><td>${fmt(n.v,"V")}</td></tr>`).join("")+`</table></div>
   <h2>Branch currents</h2><div class="wrap"><table><tr><th>Part</th><th>Current</th><th>Direction</th></tr>`
   +r.branches.map(b=>`<tr><td>${b.label}</td><td>${fmt(b.i,"A")}</td><td>${b.note}</td></tr>`).join("")+`</table></div>
   <p class="note">Resistor current is positive from terminal a (first tap) to terminal b. Source current is positive when it leaves the + terminal.</p>`;
}

/* ---------- Interaction ---------- */
function reset(){state.result=null}
$("tools").addEventListener("click",e=>{
  const b=e.target.closest("button"); if(!b) return;
  if(b.id==="run"){
    try{state.result=solve()}catch(err){state.result={error:err.message}}
    render(); return;
  }
  state.tool=b.dataset.tool; state.pending=null; state.sel=null; render();
});
$("svg").addEventListener("click",e=>{
  const t=e.target;
  if(t.dataset.part){state.sel=+t.dataset.part;render();return}
  if(t.dataset.gnd!==undefined){state.grounds.splice(+t.dataset.gnd,1);reset();render();return}
  if(state.tool==="select"){state.sel=null;render();return}
  if(t.dataset.x===undefined) return;
  const pt=[+t.dataset.x,+t.dataset.y];
  if(state.tool==="G"){
    const i=state.grounds.findIndex(g=>key(g)===key(pt));
    if(i>=0) state.grounds.splice(i,1); else state.grounds.push(pt);
    reset(); render(); return;
  }
  if(!state.pending){state.pending=pt;render();return}
  if(key(state.pending)===key(pt)){state.pending=null;render();return}
  addPart(state.tool,state.pending,pt,state.tool==="V"?5:state.tool==="R"?1000:0);
  state.sel=state.tool==="W"?null:state.parts[state.parts.length-1].id;
  state.pending=null; state.tool="select"; reset(); render();
});
$("val").addEventListener("input",e=>{
  const p=state.parts.find(q=>q.id===state.sel); if(!p) return;
  const v=parseVal(e.target.value);
  if(!isNaN(v)){p.val=v;reset();const keep=e.target;render();keep.focus()}
});
$("del").addEventListener("click",()=>{
  state.parts=state.parts.filter(p=>p.id!==state.sel); state.sel=null; reset(); render();
});
render();
</script>
</body>
</html>

##RESULT: successfull

##STATUS:
webpage generated,saved and running in browser 