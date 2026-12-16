<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>周期表パネルゲーム</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;padding:12px;background:#eef2f7;color:#172033;
 font-family:Arial,"Noto Sans JP",sans-serif
}
header{
 display:flex;flex-wrap:wrap;gap:10px;align-items:center;
 justify-content:space-between;margin-bottom:12px
}
h1{font-size:22px;margin:4px 0}
button,select{
 padding:9px 12px;border:1px solid #b8c4d3;
 border-radius:8px;background:white;font-size:14px
}
button{cursor:pointer}
.info{display:flex;gap:12px;flex-wrap:wrap;margin:8px 0 14px}
.info span{background:white;padding:8px 12px;border-radius:8px}
main{
 display:grid;grid-template-columns:minmax(0,1fr) 310px;gap:14px
}
.board-area,.side{
 background:white;border-radius:12px;padding:12px;min-width:0
}
.board{
 display:grid;grid-template-columns:repeat(18,minmax(0,1fr));
 gap:3px;width:100%
}
.cell{
 aspect-ratio:1;min-width:0;border:1px solid #d3dce7;
 border-radius:4px;display:flex;align-items:center;
 justify-content:center;text-align:center;background:#f7f9fc;
 position:relative;font-size:10px;overflow:hidden
}
.cell.empty{border:0;background:transparent}
.cell .symbol{font-size:clamp(9px,1.2vw,16px);font-weight:bold}
.cell .number{position:absolute;top:2px;left:2px;font-size:7px}
.cell.correct{background:#d9f4df;border-color:#4ca76a}
.cell.selected{outline:3px solid #3478db}
.fblock-title{font-size:13px;margin:12px 0 5px;color:#475569}
.fblock{
 display:grid;grid-template-columns:repeat(15,minmax(0,1fr));gap:3px
}
.side{display:flex;flex-direction:column;min-height:300px}
.side h2{font-size:17px;margin:2px 0 8px}
.bank-tools{display:flex;gap:6px;margin-bottom:8px}
.bank-tools input{
 width:100%;min-width:0;padding:8px;
 border:1px solid #cbd5e1;border-radius:7px
}
.bank{
 display:grid;grid-template-columns:repeat(3,minmax(0,1fr));
 gap:6px;overflow-y:auto;max-height:75vh;padding:3px
}
.panel{
 min-width:0;min-height:66px;border:1px solid #b9c9da;
 border-radius:7px;background:#f8fbff;display:flex;
 flex-direction:column;align-items:center;justify-content:center;
 cursor:grab;user-select:none;touch-action:pan-y
}
.panel .symbol{font-size:20px;font-weight:bold}
.panel .name{font-size:10px;overflow-wrap:anywhere;text-align:center}
.panel.selected{outline:3px solid #3478db;background:#e4efff}
.panel:active{cursor:grabbing}
.controls{display:flex;flex-wrap:wrap;gap:7px;margin:10px 0}
.message{min-height:24px;margin:8px 0;font-size:14px}
@media(max-width:900px){
 main{grid-template-columns:1fr}
 .side{position:static}
 .bank{grid-template-columns:repeat(4,minmax(0,1fr));max-height:360px}
 .cell{font-size:8px}
 .cell .number{font-size:6px}
}
@media(max-width:480px){
 body{padding:6px}
 .board-area,.side{padding:7px}
 .board{gap:2px}
 .fblock{gap:2px}
 .cell{border-radius:2px}
 .bank{grid-template-columns:repeat(3,minmax(0,1fr))}
}
</style>
</head>
<body>

<header>
 <h1 id="title">周期表パネルゲーム</h1>
 <select id="language" aria-label="Language">
  <option value="ja">日本語</option>
  <option value="en">English</option>
  <option value="zh">中文</option>
 </select>
</header>

<div class="info">
 <span id="scoreLabel">正解：<b id="score">0</b></span>
 <span id="mistakeLabel">間違い：<b id="mistakes">0</b></span>
 <span id="modeLabel">モード：
  <select id="mode">
   <option value="learn">学習</option>
   <option value="challenge">チャレンジ</option>
  </select>
 </span>
</div>

<main>
<section class="board-area">
 <div class="board" id="board"></div>

 <div class="fblock-title" id="lanthanideTitle">ランタノイド</div>
 <div class="fblock" id="lanthanides"></div>

 <div class="fblock-title" id="actinideTitle">アクチノイド</div>
 <div class="fblock" id="actinides"></div>

 <div class="controls">
  <button id="hint">ヒント</button>
  <button id="reset">リセット</button>
 </div>
 <div class="message" id="message" aria-live="polite"></div>
</section>

<aside class="side">
 <h2 id="bankTitle">元素パネル（118個）</h2>
 <div class="bank-tools">
  <input id="search" type="search" placeholder="元素を検索">
  <button id="shuffle">シャッフル</button>
 </div>
 <div class="bank" id="bank"></div>
</aside>
</main>

<script>
"use strict";

/* =================================
   118元素データ
================================= */

const raw = `
H|水素|Hydrogen|氢
He|ヘリウム|Helium|氦
Li|リチウム|Lithium|锂
Be|ベリリウム|Beryllium|铍
B|ホウ素|Boron|硼
C|炭素|Carbon|碳
N|窒素|Nitrogen|氮
O|酸素|Oxygen|氧
F|フッ素|Fluorine|氟
Ne|ネオン|Neon|氖
Na|ナトリウム|Sodium|钠
Mg|マグネシウム|Magnesium|镁
Al|アルミニウム|Aluminium|铝
Si|ケイ素|Silicon|硅
P|リン|Phosphorus|磷
S|硫黄|Sulfur|硫
Cl|塩素|Chlorine|氯
Ar|アルゴン|Argon|氩
K|カリウム|Potassium|钾
Ca|カルシウム|Calcium|钙
Sc|スカンジウム|Scandium|钪
Ti|チタン|Titanium|钛
V|バナジウム|Vanadium|钒
Cr|クロム|Chromium|铬
Mn|マンガン|Manganese|锰
Fe|鉄|Iron|铁
Co|コバルト|Cobalt|钴
Ni|ニッケル|Nickel|镍
Cu|銅|Copper|铜
Zn|亜鉛|Zinc|锌
Ga|ガリウム|Gallium|镓
Ge|ゲルマニウム|Germanium|锗
As|ヒ素|Arsenic|砷
Se|セレン|Selenium|硒
Br|臭素|Bromine|溴
Kr|クリプトン|Krypton|氪
Rb|ルビジウム|Rubidium|铷
Sr|ストロンチウム|Strontium|锶
Y|イットリウム|Yttrium|钇
Zr|ジルコニウム|Zirconium|锆
Nb|ニオブ|Niobium|铌
Mo|モリブデン|Molybdenum|钼
Tc|テクネチウム|Technetium|锝
Ru|ルテニウム|Ruthenium|钌
Rh|ロジウム|Rhodium|铑
Pd|パラジウム|Palladium|钯
Ag|銀|Silver|银
Cd|カドミウム|Cadmium|镉
In|インジウム|Indium|铟
Sn|スズ|Tin|锡
Sb|アンチモン|Antimony|锑
Te|テルル|Tellurium|碲
I|ヨウ素|Iodine|碘
Xe|キセノン|Xenon|氙
Cs|セシウム|Cesium|铯
Ba|バリウム|Barium|钡
La|ランタン|Lanthanum|镧
Ce|セリウム|Cerium|铈
Pr|プラセオジム|Praseodymium|镨
Nd|ネオジム|Neodymium|钕
Pm|プロメチウム|Promethium|钷
Sm|サマリウム|Samarium|钐
Eu|ユウロピウム|Europium|铕
Gd|ガドリニウム|Gadolinium|钆
Tb|テルビウム|Terbium|铽
Dy|ジスプロシウム|Dysprosium|镝
Ho|ホルミウム|Holmium|钬
Er|エルビウム|Erbium|铒
Tm|ツリウム|Thulium|铥
Yb|イッテルビウム|Ytterbium|镱
Lu|ルテチウム|Lutetium|镥
Hf|ハフニウム|Hafnium|铪
Ta|タンタル|Tantalum|钽
W|タングステン|Tungsten|钨
Re|レニウム|Rhenium|铼
Os|オスミウム|Osmium|锇
Ir|イリジウム|Iridium|铱
Pt|白金|Platinum|铂
Au|金|Gold|金
Hg|水銀|Mercury|汞
Tl|タリウム|Thallium|铊
Pb|鉛|Lead|铅
Bi|ビスマス|Bismuth|铋
Po|ポロニウム|Polonium|钋
At|アスタチン|Astatine|砹
Rn|ラドン|Radon|氡
Fr|フランシウム|Francium|钫
Ra|ラジウム|Radium|镭
Ac|アクチニウム|Actinium|锕
Th|トリウム|Thorium|钍
Pa|プロトアクチニウム|Protactinium|镤
U|ウラン|Uranium|铀
Np|ネプツニウム|Neptunium|镎
Pu|プルトニウム|Plutonium|钚
Am|アメリシウム|Americium|镅
Cm|キュリウム|Curium|锔
Bk|バークリウム|Berkelium|锫
Cf|カリホルニウム|Californium|锎
Es|アインスタイニウム|Einsteinium|锿
Fm|フェルミウム|Fermium|镄
Md|メンデレビウム|Mendelevium|钔
No|ノーベリウム|Nobelium|锘
Lr|ローレンシウム|Lawrencium|铹
Rf|ラザホージウム|Rutherfordium|𬬻
Db|ドブニウム|Dubnium|𬭊
Sg|シーボーギウム|Seaborgium|𬭳
Bh|ボーリウム|Bohrium|𬭛
Hs|ハッシウム|Hassium|𬭶
Mt|マイトネリウム|Meitnerium|鿏
Ds|ダームスタチウム|Darmstadtium|𫟼
Rg|レントゲニウム|Roentgenium|𬬭
Cn|コペルニシウム|Copernicium|鎶
Nh|ニホニウム|Nihonium|鉨
Fl|フレロビウム|Flerovium|𫓧
Mc|モスコビウム|Moscovium|镆
Lv|リバモリウム|Livermorium|𫟷
Ts|テネシン|Tennessine|鿬
Og|オガネソン|Oganesson|鿫
`.trim();

const elements = raw.split("\n").map((line,i)=>{
 const [symbol,ja,en,zh] = line.split("|");
 return {z:i+1,symbol,ja,en,zh};
});

/* =================================
   表示言語
================================= */

const translations = {
 ja:{
  title:"周期表パネルゲーム",
  bank:"元素パネル（118個）",
  score:"正解：",
  mistakes:"間違い：",
  learn:"学習",
  challenge:"チャレンジ",
  hint:"ヒント",
  reset:"リセット",
  shuffle:"シャッフル",
  search:"元素を検索",
  lan:"ランタノイド",
  act:"アクチノイド",
  selected:"選択中：",
  correct:"正解です！",
  wrong:"違います。もう一度。",
  complete:"全元素を配置しました！おめでとうございます。",
  hintText:"ヒント：次の元素は ",
  empty:"パネルを選択してください。",
  mode:"モード："
 },
 en:{
  title:"Periodic Table Panel Game",
  bank:"Element Panels (118)",
  score:"Correct: ",
  mistakes:"Mistakes: ",
  learn:"Learn",
  challenge:"Challenge",
  hint:"Hint",
  reset:"Reset",
  shuffle:"Shuffle",
  search:"Search elements",
  lan:"Lanthanides",
  act:"Actinides",
  selected:"Selected: ",
  correct:"Correct!",
  wrong:"Incorrect. Try again.",
  complete:"All elements placed! Congratulations.",
  hintText:"Next element: ",
  empty:"Select a panel.",
  mode:"Mode: "
 },
 zh:{
  title:"元素周期表拼图游戏",
  bank:"元素面板（118个）",
  score:"正确：",
  mistakes:"错误：",
  learn:"学习",
  challenge:"挑战",
  hint:"提示",
  reset:"重置",
  shuffle:"打乱",
  search:"搜索元素",
  lan:"镧系元素",
  act:"锕系元素",
  selected:"已选择：",
  correct:"正确！",
  wrong:"不正确，请再试一次。",
  complete:"所有元素都已放置！恭喜！",
  hintText:"下一个元素：",
  empty:"请先选择一个面板。",
  mode:"模式："
 }
};

/* =================================
   ゲーム状態
================================= */

let lang="ja";
let score=0;
let mistakes=0;
let selected=null;
let placed=new Set();
let panelOrder=[];

const $=id=>document.getElementById(id);
const board=$("board");
const bank=$("bank");

function nameOf(e){
 return e[lang];
}

function shuffleArray(arr){
 const a=[...arr];
 for(let i=a.length-1;i>0;i--){
  const j=Math.floor(Math.random()*(i+1));
  [a[i],a[j]]=[a[j],a[i]];
 }
 return a;
}

/* =================================
   周期表の配置
================================= */

function position(z){
 if(z===1)return {p:1,g:1};
 if(z===2)return {p:1,g:18};

 if(z>=3&&z<=4)return {p:2,g:z-2};
 if(z>=5&&z<=10)return {p:2,g:z+8};

 if(z>=11&&z<=12)return {p:3,g:z-10};
 if(z>=13&&z<=18)return {p:3,g:z};

 if(z>=19&&z<=30)return {p:4,g:z-18};
 if(z>=31&&z<=36)return {p:4,g:z-18};

 if(z>=37&&z<=48)return {p:5,g:z-36};
 if(z>=49&&z<=54)return {p:5,g:z-36};

 if(z>=55&&z<=56)return {p:6,g:z-54};
 if(z>=57&&z<=71)return {p:6,f:true};
 if(z>=72&&z<=86)return {p:6,g:z-68};

 if(z>=87&&z<=88)return {p:7,g:z-86};
 if(z>=89&&z<=103)return {p:7,f:true};
 if(z>=104&&z<=118)return {p:7,g:z-100};

 return null;
}

function cellHTML(e){
 return `<span class="number">${e.z}</span>
 <span class="symbol">${e.symbol}</span>`;
}

function createBoard(){
 board.innerHTML="";

 for(let p=1;p<=7;p++){
  for(let g=1;g<=18;g++){
   const e=elements.find(x=>{
    const pos=position(x.z);
    return pos.p===p&&!pos.f&&pos.g===g;
   });

   const cell=document.createElement("div");
   cell.className="cell"+(e?"":" empty");

   if(e){
    cell.dataset.z=e.z;
    if(placed.has(e.z)){
     cell.innerHTML=cellHTML(e);
     cell.classList.add("correct");
    }

    cell.addEventListener("click",()=>placeElement(e.z));

    cell.addEventListener("dragover",ev=>ev.preventDefault());

    cell.addEventListener("drop",ev=>{
     ev.preventDefault();
     const z=Number(ev.dataTransfer.getData("text/plain"));
     if(z)placeElement(z);
    });
   }

   board.appendChild(cell);
  }
 }

 createFBlock("lanthanides",57,71);
 createFBlock("actinides",89,103);
}

function createFBlock(id,start,end){
 const root=$(id);
 root.innerHTML="";

 for(let z=start;z<=end;z++){
  const e=elements[z-1];
  const cell=document.createElement("div");
  cell.className="cell";
  cell.dataset.z=z;

  if(placed.has(z)){
   cell.innerHTML=cellHTML(e);
   cell.classList.add("correct");
  }

  cell.addEventListener("click",()=>placeElement(z));

  cell.addEventListener("dragover",ev=>ev.preventDefault());

  cell.addEventListener("drop",ev=>{
   ev.preventDefault();
   const n=Number(ev.dataTransfer.getData("text/plain"));
   if(n)placeElement(n);
  });

  root.appendChild(cell);
 }
}

/* =================================
   元素パネルの表示
================================= */

function renderBank(){
 bank.innerHTML="";

 const query=$("search").value.trim().toLowerCase();

 panelOrder.forEach(z=>{
  if(placed.has(z))return;

  const e=elements[z-1];

  const searchText=(
   e.symbol+" "+e.ja+" "+e.en+" "+e.zh+" "+e.z
  ).toLowerCase();

  if(query&&!searchText.includes(query))return;

  const panel=document.createElement("div");
  panel.className="panel";
  panel.draggable=true;
  panel.dataset.z=z;

  /* 中国語では漢字だけを表示 */
  const displayName=lang==="zh"?e.zh:nameOf(e);

  panel.innerHTML=`
   <span class="symbol">${e.symbol}</span>
   <span class="name">${displayName}</span>
   <span class="name">${e.z}</span>
  `;

  panel.addEventListener("click",()=>{
   selected=z;
   updateSelection();
  });

  panel.addEventListener("dragstart",ev=>{
   ev.dataTransfer.setData("text/plain",String(z));
   selected=z;
   updateSelection();
  });

  bank.appendChild(panel);
 });
}

function updateSelection(){
 document.querySelectorAll(".panel").forEach(panel=>{
  panel.classList.toggle(
   "selected",
   Number(panel.dataset.z)===selected
  );
 });

 if(selected){
  const e=elements[selected-1];
  $("message").textContent=
   translations[lang].selected+e.symbol+" "+nameOf(e);
 }
}

/* =================================
   元素の配置と判定
================================= */

function placeElement(targetZ){
 if(selected===null){
  $("message").textContent=translations[lang].empty;
  return;
 }

 if(selected!==targetZ){
  mistakes++;
  $("mistakes").textContent=mistakes;
  $("message").textContent=translations[lang].wrong;
  return;
 }

 if(placed.has(selected))return;

 placed.add(selected);
 score++;

 $("score").textContent=score;
 selected=null;

 createBoard();
 renderBank();

 if(placed.size===118){
  $("message").textContent=translations[lang].complete;
 }else{
  $("message").textContent=translations[lang].correct;
 }
}

/* =================================
   リセット・シャッフル
================================= */

function resetGame(){
 score=0;
 mistakes=0;
 selected=null;
 placed.clear();

 panelOrder=shuffleArray(elements.map(e=>e.z));

 $("score").textContent="0";
 $("mistakes").textContent="0";
 $("search").value="";
 $("message").textContent="";

 createBoard();
 renderBank();
}

/* =================================
   言語切り替え
================================= */

function setLanguage(){
 lang=$("language").value;

 const t=translations[lang];

 document.documentElement.lang=lang;
 $("title").textContent=t.title;
 $("bankTitle").textContent=t.bank;

 $("scoreLabel").childNodes[0].textContent=t.score;
 $("mistakeLabel").childNodes[0].textContent=t.mistakes;

 $("hint").textContent=t.hint;
 $("reset").textContent=t.reset;
 $("shuffle").textContent=t.shuffle;

 $("search").placeholder=t.search;

 $("lanthanideTitle").textContent=t.lan;
 $("actinideTitle").textContent=t.act;

 $("modeLabel").childNodes[0].textContent=t.mode;

 $("mode").options[0].text=t.learn;
 $("mode").options[1].text=t.challenge;

 renderBank();
 updateSelection();
}

/* =================================
   ボタンなどのイベント
================================= */

$("language").addEventListener("change",setLanguage);

$("search").addEventListener("input",renderBank);

$("reset").addEventListener("click",resetGame);

$("shuffle").addEventListener("click",()=>{
 panelOrder=shuffleArray(elements.map(e=>e.z));
 renderBank();
});

$("hint").addEventListener("click",()=>{
 const next=elements.find(e=>!placed.has(e.z));

 if(next){
  $("message").textContent=
   translations[lang].hintText+
   next.symbol+" "+nameOf(next);
 }
});

/* =================================
   初期表示
================================= */

resetGame();
setLanguage();

</script>
</body>
</html>
