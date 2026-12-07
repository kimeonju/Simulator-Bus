<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>연두 Yeondoo FCEV</title>
<style>
:root{color-scheme:dark;--bg:#0b1119;--panel:#141f2d;--line:#2b3d50;--text:#eef6ff;--muted:#94a9bf;--green:#49e0a0;--blue:#258dff;--red:#ff6576;--amber:#ffc45c}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--text);font:14px/1.5 system-ui,sans-serif}
header{padding:18px;background:#111b28;border-bottom:1px solid var(--line);display:flex;justify-content:space-between;align-items:center;gap:12px;flex-wrap:wrap}
h1{font-size:21px;margin:0}h2{font-size:15px;margin:0 0 12px}
small,.muted{color:var(--muted)}
button,input,select{font:inherit}
button{background:#223348;color:var(--text);border:1px solid #3a5068;border-radius:8px;padding:9px 11px;cursor:pointer}
button:hover{border-color:var(--green)}button.active{background:#145c48;border-color:var(--green)}
main{max-width:1450px;margin:auto;padding:14px;display:grid;gap:14px}
.grid{display:grid;grid-template-columns:minmax(0,1.7fr) minmax(300px,1fr);gap:14px}
.panel{background:var(--panel);border:1px solid var(--line);border-radius:13px;padding:14px;min-width:0}
.hud{display:grid;grid-template-columns:repeat(6,minmax(0,1fr));gap:9px;margin-bottom:12px}
.metric{background:#0b1520;border:1px solid #24374a;border-radius:9px;padding:10px}
.metric .value{font-size:23px;font-weight:750}.metric small{display:block}
canvas{display:block;width:100%;border-radius:8px;background:#101b26}
#road{aspect-ratio:16/7}#map{height:155px}
.mirrors{display:grid;grid-template-columns:1fr 1fr;gap:8px;margin-top:10px}.mirrors canvas{height:78px}
.section{margin-top:14px;padding-top:13px;border-top:1px solid var(--line)}
.row{display:flex;flex-wrap:wrap;gap:7px;align-items:center}
.between{display:flex;justify-content:space-between;align-items:center;gap:8px}
.status{padding:7px 10px;border-radius:7px;background:#0b1520;margin:8px 0}
.good{color:var(--green)}.bad{color:var(--red)}
.bar{height:9px;background:#263548;border-radius:20px;overflow:hidden;margin:7px 0 12px}
.fill{height:100%;width:100%;background:var(--green)}.fill.blue{background:var(--blue)}
.gears{display:grid;grid-template-columns:repeat(5,1fr);gap:5px}.gears button{padding:8px 3px}
.controls{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:7px}.controls button{min-height:44px}
#log{height:160px;overflow:auto;font-size:12px;color:#bdcddd}
#log div{padding:4px 0;border-bottom:1px solid #233243}
kbd{border:1px solid #51647a;border-radius:4px;padding:1px 5px;background:#101923}
input[type=range]{width:100%;accent-color:var(--green)}
input[type=checkbox]{accent-color:var(--green)}
.freq{display:grid;grid-template-columns:1fr 1fr;gap:12px}
.cargo-layout{background:#0b1520;border:1px solid #26384a;border-radius:10px;padding:12px;margin-top:8px}
.bus-bottom{display:flex;gap:8px;align-items:stretch;max-width:620px;margin:10px auto}
.cargo{background:#203246;border:2px solid #4b647b;border-radius:8px;min-height:86px;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:5px;padding:6px}
.cargo.small{flex:1}.cargo.large{flex:2}.cargo.open{background:#145c48;border-color:var(--green)}
.cargo svg{width:100%;height:28px}
.tag{display:inline-block;border:1px solid #3a5068;border-radius:20px;padding:2px 8px;color:var(--muted);font-size:12px}
.seatmap{background:#0b1520;border:1px solid #26384a;border-radius:10px;padding:10px;display:grid;gap:6px;max-width:320px;margin:8px auto}
.srow{display:grid;grid-template-columns:1fr 1fr 16px 1fr;gap:6px}.srow.last{grid-template-columns:repeat(4,1fr)}
.seat{padding:6px 2px;font-size:11px;line-height:1.2;min-height:44px;user-select:none;-webkit-user-select:none}
.seat.sel{outline:3px solid var(--amber);outline-offset:-2px}.seat.taken{background:#145c48;border-color:var(--green)}
@media(max-width:850px){.grid{grid-template-columns:1fr}.hud{grid-template-columns:repeat(2,minmax(0,1fr))}.freq{grid-template-columns:1fr}}
</style>
</head>
<body>
<header>
<div><h1>🚌 연두 Yeondoo FCEV</h1><small>경부고속도로 기반 · 25석 수소전기버스</small></div>
<div class="row">
<button id="savePosBtn" style="border-color:var(--green);color:var(--green)">💾 위치 저장</button>
<button id="loadPosBtn">📂 위치 불러오기</button>
<span id="modeBadge" class="good">수동변속</span>
<button id="modeBtn">자동변속으로 전환</button>
<button id="pauseBtn">일시정지</button>
<button id="resetBtn">초기화</button>
</div>
</header>
<main>
<section class="hud">
<div class="metric"><small>속도</small><div class="value"><span id="speed">0</span> <small>km/h</small></div></div>
<div class="metric"><small>주행 거리</small><div class="value"><span id="distance">0.0</span> <small>km</small></div></div>
<div class="metric"><small>기어</small><div class="value" id="gearDisplay">1</div></div>
<div class="metric"><small>승객</small><div class="value"><span id="passengers">0</span><small> / 25명</small></div></div>
<div class="metric"><small>다음 정류장 · <span id="nextName">판교</span> <span id="stopRange" class="tag"></span></small><div class="value"><span id="nextDist">0.0</span> <small>km</small></div></div>
<div class="metric"><small>다음 휴게소 · <span id="restName">판교휴게소</span></small><div class="value"><span id="restDist">0.0</span> <small>km</small></div></div>
</section>
<div class="grid">
<div>
<section class="panel">
<div class="between"><h2>전방 도로</h2><span id="roadStatus" class="good">서울 반포</span></div>
<canvas id="road" width="960" height="420"></canvas>
<div class="mirrors">
<div><small>좌측 사이드미러</small><canvas id="mirrorL" width="400" height="90"></canvas></div>
<div><small>우측 사이드미러</small><canvas id="mirrorR" width="400" height="90"></canvas></div>
</div>
<div class="section"><div class="between"><h2>경부고속도로 노선도</h2><small>파란색: 버스전용차로 구간</small></div>
<canvas id="map" width="960" height="155"></canvas>
<small>서울반포 → 판교 → 판교휴게소 → 죽전 → 동탄 → 평택지제 → 천안호두휴게소 → 천안아산 → 오송 → 신탄진 → 대전 → 옥천 → 영동 → 김천 → 구미 → 왜관 → 대구 → 동대구 → 경산 → 영천 → 경주 → 북울산 → 울산시내 → 부산센텀</small>
</div>
</section>
<section class="panel" style="margin-top:14px">
<h2>운전 조작</h2>
<div class="controls">
<button id="accelerate">▲ 가속</button><button id="brake">▼ 브레이크</button><button id="horn">📢 경적 B</button>
<button id="left">◀ 좌측 변경</button><button id="center">핸들 중앙</button><button id="right">우측 변경 ▶</button>
<button id="sigL">좌측 방향지시등 A</button><button id="hazard">비상등</button><button id="sigR">우측 방향지시등 F</button>
</div>
<div class="section"><div class="between"><b>핸들</b><span id="steerDisplay">0°</span></div><div class="bar"><div id="steerBar" class="fill blue"></div></div><div class="between"><b>현재 차로</b><span id="laneDisplay">3차로</span></div><small id="laneDescription">일반 주행 차로</small></div>
<div class="section"><div class="between"><b>회생제동 강도</b><b id="regenText">OFF</b></div><input id="regen" type="range" min="0" max="5" step="1" value="0"><div class="between"><small>OFF</small><small>1</small><small>2</small><small>3</small><small>4</small><small>5</small></div><div class="between" style="margin-top:8px"><span>누적 회수 전력</span><b id="regenKwh">0.00 kWh</b></div><small><kbd>Y</kbd> 제동 더 걸기 · <kbd>H</kbd> 제동 빼기 (액셀을 떼면 단계에 따라 감속하며 배터리 충전)</small></div>
</section>
</div>
<div>
<section class="panel">
<h2>운전 계기판</h2>
<div class="status">운행 상태: <b id="state">정차</b></div>
<div class="status">문 상태: <b id="doorState">모든 문 닫힘</b></div>
<div class="status">클러치: <b id="clutchState">해제</b> · 방향지시등: <b id="signalState">꺼짐</b></div>
<div class="status">수소: <b id="h2Text">33.00 kg</b><div class="bar"><div id="h2Bar" class="fill"></div></div>배터리: <b id="batteryText">47.0 kWh</b><div class="bar"><div id="batteryBar" class="fill blue"></div></div></div>
<div class="section"><h2>변속기 · 수동 기본</h2><div class="gears" id="gearButtons"></div><div class="row" style="margin-top:8px"><button id="clutchBtn">클러치 Shift</button><span id="gearHelp" class="muted">수동변속 모드</span></div><small>변속하려면 클러치를 밟으세요.</small></div>
<div class="section">
<h2>출입문 · 부저 설정</h2>
<div class="row"><button id="openL">좌측 문 열기 (W+O)</button><button id="closeL">좌측 문 닫기 (W+P)</button></div>
<div class="row" style="margin-top:7px"><button id="openR">우측 문 열기 (E+O)</button><button id="closeR">우측 문 닫기 (E+P)</button></div>
<div class="freq">
<div><div class="between"><label for="openFreq">열림 부저 주파수</label><b><span id="openFreqText">500</span> Hz</b></div><input id="openFreq" type="range" min="500" max="580" step="10" value="500"></div>
<div><div class="between"><label for="closeFreq">닫힘 부저 주파수</label><b><span id="closeFreqText">580</span> Hz</b></div><input id="closeFreq" type="range" min="500" max="580" step="10" value="580"></div>
</div>
<div class="row"><button id="testOpen">열림 부저 시험</button><button id="testClose">닫힘 부저 시험</button></div>
<small>주행 중에도 문을 열고 닫을 수 있습니다. 문이 열린 상태에서도 주행이 가능합니다. 부저 주파수는 슬라이더로 조절하세요.</small>
</div>
<div class="section">
<h2>하부 짐칸</h2><div class="status">짐칸 상태: <b id="cargoState">모든 짐칸 닫힘</b></div>
<div class="cargo-layout"><small>버스 측면 하부 배치 개념도 · 앞쪽 → 뒤쪽</small><div class="bus-bottom">
<div class="cargo small" id="cargoBox1"><b>짐칸 1</b><span class="tag">절반 크기</span><svg viewBox="0 0 100 28"><rect x="8" y="4" width="84" height="20" rx="3" fill="none" stroke="currentColor" stroke-width="2"/></svg><div class="row"><button id="cargo1Open">열기</button><button id="cargo1Close">닫기</button></div></div>
<div class="cargo large" id="cargoBox2"><b>짐칸 2</b><span class="tag">일반</span><svg viewBox="0 0 100 28"><rect x="8" y="4" width="84" height="20" rx="3" fill="none" stroke="currentColor" stroke-width="2"/></svg><div class="row"><button id="cargo2Open">열기</button><button id="cargo2Close">닫기</button></div></div>
<div class="cargo large" id="cargoBox3"><b>짐칸 3</b><span class="tag">일반</span><svg viewBox="0 0 100 28"><rect x="8" y="4" width="84" height="20" rx="3" fill="none" stroke="currentColor" stroke-width="2"/></svg><div class="row"><button id="cargo3Open">열기</button><button id="cargo3Close">닫기</button></div></div>
</div><small>짐칸 1은 짐칸 2·3의 절반 크기입니다.</small></div>
<small>짐칸은 정차 상태에서만 조작할 수 있습니다.</small>
</div>
<div class="section"><h2>승객 좌석 · 요금</h2>
<div class="row" id="modBtns"></div>
<div class="status">선택: <b id="modText">없음</b> · 적용 운임 <b id="fareText">55</b>원/km</div>
<div class="seatmap" id="seatMap"></div><div class="status">선택 좌석: <b id="selText">없음</b></div><div class="row"><button id="selOk" style="border-color:var(--green);color:var(--green)">✔ 확인</button><button id="selCancel">✖ 취소</button></div>
<small>① 할인/할증을 고르고 ② 좌석을 클릭(여러 개 선택 가능) ③ <b>확인</b>을 누르면 빈 좌석은 승차, 승객 있는 좌석은 하차합니다. 승차한 승객에게는 그때 선택한 항목이 하차할 때까지 55원/km에 곱해집니다. <b>조건을 바꿔 다시 좌석을 선택하고 확인</b>하면 다른 조건으로 또 일괄 승차할 수 있습니다. (정차·문 열림 필요)</small></div>
<div class="section"><h2>정류장 업무</h2><div class="row"><button id="departBtn">출발 준비</button></div><div class="row" style="margin-top:7px"><button id="fuelBtn">수소 충전</button><button id="chargeBtn">배터리 충전</button></div><div class="row" style="margin-top:7px"><button id="requestRest">다음 휴게소 정차 요청</button></div><small id="stopInfo">서울반포: 승차 24명 예정</small><small id="restInfo" style="display:block;margin-top:6px">필요 시 정차: 판교·천안호두·김천·경주 휴게소</small></div>
</section>
<section class="panel" style="margin-top:14px"><h2>냉난방</h2>
<div class="between"><label for="ac">에어컨 단계 <small>(1단 300W)</small></label><b id="acText">OFF</b></div><input id="ac" type="range" min="0" max="5" step="1" value="0">
<div class="between"><label for="heater">난방 단계 <small>(1단 300W)</small></label><b id="heaterText">OFF</b></div><input id="heater" type="range" min="0" max="5" step="1" value="0">
<div class="between"><label for="fan">송풍 단계 <small>(1단 200W)</small></label><b id="fanText">OFF</b></div><input id="fan" type="range" min="0" max="5" step="1" value="0">
<div class="between status"><span>냉난방 소비 전력</span><b id="hvacW">0 W</b></div><small>에어컨과 난방은 동시에 사용할 수 없습니다(하나를 올리면 다른 하나는 OFF). 가동 중 배터리에서 소모됩니다.</small></section>
<section class="panel" style="margin-top:14px"><h2>정속 주행</h2><div class="row"><button class="cruise" data-speed="85">85</button><button class="cruise" data-speed="90">90</button><button class="cruise" data-speed="95">95</button><button class="cruise" data-speed="100">100</button><button class="cruise" data-speed="105">105</button><button class="cruise" data-speed="110">110</button><button id="cruiseOff">해제</button></div><div class="status">설정 속도: <b id="cruiseText">해제</b></div></section>
<section class="panel" style="margin-top:14px"><h2>운행 정산</h2><div class="between"><span>운임 수입</span><b id="revenue">₩0</b></div><div class="between"><span>수소 충전 비용</span><b id="fuelCost">₩0</b></div><div class="between"><span>전기 충전 비용</span><b id="electricCost">₩0</b></div><div class="between"><b>순이익</b><b id="net" class="good">₩0</b></div><small>운임 55원/km·승객 (할인/할증 곱 적용) · 수소 12,000원/kg · 전기 190원/kWh</small></section>
<section class="panel" style="margin-top:14px"><div class="between"><h2>운행 기록</h2><button id="clearLog">기록 지우기</button></div><div id="log"></div></section>
</div></div>
<section class="panel"><h2>키보드 안내</h2><div class="row"><span><kbd>↑</kbd> 가속</span><span><kbd>↓</kbd> 제동</span><span><kbd>←</kbd><kbd>→</kbd> 차로 변경</span><span><kbd>A</kbd> 좌측 깜빡이</span><span><kbd>F</kbd> 우측 깜빡이</span><span><kbd>B</kbd> 경적</span><span><kbd>Y</kbd> 회생제동 +</span><span><kbd>H</kbd> 회생제동 −</span><span><kbd>Shift</kbd> 클러치</span></div><div class="row" style="margin-top:8px"><span><kbd>5</kbd> 1단</span><span><kbd>6</kbd> 2단</span><span><kbd>7</kbd> 3단</span><span><kbd>8</kbd> 4단</span><span><kbd>9</kbd> 5단</span><span><kbd>4</kbd> N</span><span><kbd>3</kbd> R1</span><span><kbd>2</kbd> R2</span><span><kbd>1</kbd> R3</span></div><div class="row" style="margin-top:8px"><span><kbd>W</kbd>+<kbd>O</kbd> 좌측 문 열기</span><span><kbd>W</kbd>+<kbd>P</kbd> 좌측 문 닫기</span><span><kbd>E</kbd>+<kbd>O</kbd> 우측 문 열기</span><span><kbd>E</kbd>+<kbd>P</kbd> 우측 문 닫기</span></div></section>
</main>
<footer style="text-align:center;padding:14px;color:var(--muted)">연두 Yeondoo FCEV · 경부고속도로 · 25석 · 시뮬레이션</footer>
<script>
"use strict";
const $=id=>document.getElementById(id),clamp=(v,a,b)=>Math.max(a,Math.min(b,v)),fmt=n=>Math.round(n).toLocaleString("ko-KR"),SEATS=25,CAPACITY=SEATS,pressed=new Set();
const BASE_FARE=55,MODS=[["transfer","환승 25% 할인",.75],["univ","대학생 10% 할인",.9],["senior","경로/중고생 15% 할인",.85],["child","초등생이하 10% 할인",.9],["night","심야 10% 할증",1.1]];
const GEAR_MAP={Digit5:"1",Numpad5:"1",Digit6:"2",Numpad6:"2",Digit7:"3",Numpad7:"3",Digit8:"4",Numpad8:"4",Digit9:"5",Numpad9:"5",Digit4:"N",Numpad4:"N",Digit3:"R1",Numpad3:"R1",Digit2:"R2",Numpad2:"R2",Digit1:"R3",Numpad1:"R3"},FCAP={"1":25,"2":45,"3":70,"4":105,"5":197},RCAP={R1:10,R2:20,R3:30};
const STOPS=[["서울반포",0,24,0],["판교",22,3,2],["죽전",35,2,3],["동탄",53,3,2],["평택지제",72,2,3],["천안아산",100,3,4],["오송",128,2,3],["신탄진",150,1,2],["대전",160,4,5],["옥천",180,1,2],["영동",208,1,2],["김천",245,3,3],["구미",285,2,4],["왜관",305,1,2],["대구",322,3,4],["동대구",330,2,3],["경산",340,1,2],["영천",355,1,2],["경주",375,2,3],["북울산",392,1,2],["울산시내",405,1,3],["부산센텀",416.2,0,25]];
const MAIN_STOPS=STOPS.map(p=>p[1]),STOP_NAMES=STOPS.map(p=>p[0]),STOP_PLAN=STOPS.map(p=>({b:p[2],a:p[3]})),LAST=STOPS.length-1;
const REST_STOPS=[{name:"판교휴게소",km:18},{name:"천안호두휴게소",km:95},{name:"김천휴게소",km:255},{name:"경주휴게소",km:365}];
let s,steerCooldown=0,audioCtx=null;
function freshState(){return{speed:0,distance:0,lane:3,steer:0,mode:"manual",gear:"D1",manualGear:"1",clutch:false,leftDoor:false,rightDoor:false,doorBusy:false,signal:"off",hazard:false,passengers:0,h2:33,battery:47,revenue:0,fuelCost:0,electricCost:0,ac:0,heater:0,fan:0,cruise:null,paused:false,finished:false,stopIndex:0,log:[],doorTimer:null,boardDone:false,lastDirection:"forward",cargo:[false,false,false],restRequest:false,nextRestIndex:0,atRest:null,regen:0,regenKwh:0,seats:Array(SEATS).fill(null),mods:[],sel:[]}}
s=freshState();
const hvacW=()=>s.fan*200+(s.ac||s.heater)*300;
const modMul=()=>s.mods.reduce((a,k)=>a*MODS.find(m=>m[0]===k)[2],1);
const syncPax=()=>{s.passengers=s.seats.filter(Boolean).length};
const seatName=i=>i<21?(Math.floor(i/3)+1)+"ABC"[i%3]:"8"+"ABCD"[i-21];

// --- 위치 저장 및 불러오기 ---
$("savePosBtn").onclick=()=>{
 try{localStorage.setItem("yeondoo_bus_state",JSON.stringify(s));notify("💾 현재 운행 상태(위치)가 저장되었습니다.")}
 catch(e){notify("❌ 위치 저장 실패")}
};
$("loadPosBtn").onclick=()=>{
 try{
  const saved=localStorage.getItem("yeondoo_bus_state");
  if(saved){s=Object.assign(freshState(),JSON.parse(saved));if(!Array.isArray(s.seats)||s.seats.length!==SEATS)s.seats=Array(SEATS).fill(null);if(!Array.isArray(s.mods))s.mods=[];s.ac=+s.ac||0;s.heater=+s.heater||0;s.fan=Number(s.fan)||0;syncPax();s.stopIndex=Math.max(0,MAIN_STOPS.filter(m=>m<=s.distance+.08).length-1);notify("📂 저장된 운행 상태(위치)를 불러왔습니다.");render()}
  else notify("⚠️ 저장된 위치 데이터가 없습니다.");
 }catch(e){notify("❌ 위치 불러오기 실패")}
};

function log(m){s.log.unshift("["+new Date().toLocaleTimeString("ko-KR",{hour12:false})+"] "+m);s.log=s.log.slice(0,100);$("log").innerHTML=s.log.map(v=>"<div>"+v.replace(/[&<>]/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;"}[c]))+"</div>").join("")}
function notify(m){$("roadStatus").textContent=m;log(m)}
function atStop(){return s.speed<.1&&(Math.abs(s.distance-MAIN_STOPS[s.stopIndex])<.08||s.atRest!==null)}
function gear(){return s.mode==="auto"?s.gear:s.manualGear}
function capSpeed(){const g=gear();if(g==="N")return 0;if(g.startsWith("R"))return RCAP[g]||10;return s.mode==="auto"?197:(FCAP[g]||25)}
function canDrive(){return !s.paused&&!s.finished&&s.h2>.001&&!(s.mode==="manual"&&s.clutch)&&gear()!=="N"&&s.cargo.every(v=>!v)}
function getAudio(){const AC=window.AudioContext||window.webkitAudioContext;if(!AC)return null;if(!audioCtx)audioCtx=new AC();return audioCtx}
function beep(freq,duration=.22){try{const ctx=getAudio();if(!ctx)return;const play=()=>{const now=ctx.currentTime+.02,horn=duration>.5,vol=horn?.35:.3,g=ctx.createGain(),fs=horn?[Number(freq),Number(freq)*1.25]:[Number(freq)];g.gain.setValueAtTime(.0001,now);g.gain.exponentialRampToValueAtTime(vol,now+.02);g.gain.setValueAtTime(vol,now+duration*.7);g.gain.exponentialRampToValueAtTime(.0001,now+duration);g.connect(ctx.destination);fs.forEach(f=>{const o=ctx.createOscillator();o.type="square";o.frequency.setValueAtTime(f,now);o.connect(g);o.start(now);o.stop(now+duration+.05)})};if(ctx.state==="running")play();else ctx.resume().then(play).catch(()=>{})}catch(e){console.warn(e)}}
["pointerdown","keydown"].forEach(ev=>window.addEventListener(ev,()=>{try{const ctx=getAudio();if(ctx&&ctx.state!=="running")ctx.resume()}catch(e){}},{passive:true}));
function doorBeep(kind){beep(kind==="open"?$("openFreq").value:$("closeFreq").value,kind==="open"?.22:.32)}
function shiftGear(g){if(s.mode!=="manual"){notify("자동변속 모드입니다. 수동변속으로 전환하세요.");return}if(!s.clutch){notify("변속하려면 Shift 클러치를 밟으세요.");return}const old=s.manualGear,oldDir=old==="N"?s.lastDirection:old.startsWith("R")?"reverse":"forward",newDir=g==="N"?null:g.startsWith("R")?"reverse":"forward";if(s.speed>.1&&newDir!==null&&newDir!==oldDir){notify("전진과 후진 사이의 변속은 완전히 정차한 뒤 가능합니다.");return}s.manualGear=g;if(newDir)s.lastDirection=newDir;if(g==="N"||g.startsWith("R"))s.cruise=null;notify(old+" → "+g+" 변속 완료");render()}
function toggleMode(){if(s.speed>.1){notify("모드 변경은 완전 정차 상태에서 가능합니다.");return}s.mode=s.mode==="auto"?"manual":"auto";s.clutch=false;s.manualGear="1";s.gear="D1";s.cruise=null;notify(s.mode==="auto"?"자동변속 모드":"수동변속 모드");render()}
function setClutch(v){if(s.mode!=="manual"){if(v)notify("클러치는 수동 모드에서만 작동합니다.");return}s.clutch=v;render()}
function setRegen(n){n=clamp(Math.round(n),0,5);if(n===s.regen){render();return}s.regen=n;notify(n?"회생제동 "+n+"단":"회생제동 OFF");render()}
function setSignal(v){s.hazard=false;s.signal=s.signal===v?"off":v;render()}

/* 출입문은 주행 여부와 관계없이 언제든 열고 닫을 수 있음 */
function setDoor(side,open){
 if(s.doorBusy)return;
 if(open){
  if(side==="left")s.leftDoor=true;else s.rightDoor=true;
  s.cruise=null;
  doorBeep("open");
  notify((side==="left"?"좌측":"우측")+" 문 열림 · 열림 부저");
  render();
  return;
 }
 const opened=side==="left"?s.leftDoor:s.rightDoor;
 if(!opened){notify("해당 문은 이미 닫혀 있습니다.");return}
 s.doorBusy=true;
 doorBeep("close");
 notify("문 닫는 중… · 닫힘 부저");
 render();
 clearTimeout(s.doorTimer);
 s.doorTimer=setTimeout(()=>{
  s.doorBusy=false;
  if(side==="left")s.leftDoor=false;else s.rightDoor=false;
  notify((side==="left"?"좌측":"우측")+" 문 닫힘");
  render();
 },1000);
}
/* 좌석 클릭=선택/해제(복수 가능) → 확인: 빈 좌석은 승차(현재 선택한 할인/할증 부착), 승객 있는 좌석은 하차 */
function seatToggle(i){s.sel=s.sel.includes(i)?s.sel.filter(k=>k!==i):[...s.sel,i];render()}
function applySel(){
 if(!s.sel.length){notify("좌석을 먼저 선택하세요.");return}
 if(!atStop()||(!s.leftDoor&&!s.rightDoor)){notify("정류장에 정차하고 문을 열어야 승하차할 수 있습니다.");return}
 if(s.atRest!==null){notify(s.atRest+" 정차 중에는 승하차할 수 없습니다. 출발 준비를 누르세요.");return}
 const m=modMul(),t=s.mods.slice(),on=[],off=[];
 s.sel.slice().sort((x,y)=>x-y).forEach(i=>{if(s.seats[i]){s.seats[i]=null;off.push(seatName(i))}else{s.seats[i]={m,t:t.slice()};on.push(seatName(i))}});
 s.sel=[];syncPax();s.boardDone=true;
 const label=t.length?t.map(k=>MODS.find(x=>x[0]===k)[1]).join("+"):"일반";
 notify((on.length?on.length+"명 승차("+on.join(",")+") · "+label+" · "+ +(BASE_FARE*m).toFixed(2)+"원/km":"")+(on.length&&off.length?" / ":"")+(off.length?off.length+"명 하차("+off.join(",")+")":"")+" · 현재 "+s.passengers+"/"+CAPACITY+"명");
 render()
}
function depart(){if(!atStop()){notify("정류장 또는 휴게소에 완전히 정차해야 합니다.");return}if(s.atRest!==null){notify(s.atRest+" 출발");s.atRest=null;s.restRequest=false;s.boardDone=true;render();return}if(s.stopIndex===LAST){s.finished=true;notify("부산센텀 종점. 운행 종료!");render();return}if(gear().startsWith("R")){notify("전진 기어를 선택하세요.");return}s.signal="left";notify("출발 준비 완료. ↑ 키로 가속하세요.");render()}
function refuel(){if(!atStop()){notify("정류장 정차 상태에서 충전하세요.");return}const n=33-s.h2;if(n<.001){notify("수소가 가득 찼습니다.");return}s.h2=33;s.fuelCost+=n*12000;notify(`수소 ${n.toFixed(2)} kg 충전 · ${fmt(n*12000)}원`);render()}
function recharge(){if(!atStop()){notify("정류장 정차 상태에서 충전하세요.");return}const n=47-s.battery;if(n<.001){notify("배터리가 가득 찼습니다.");return}s.battery=47;s.electricCost+=n*190;notify(`배터리 ${n.toFixed(1)} kWh 충전 · ${fmt(n*190)}원`);render()}
function setCruise(v){if(v!==null&&(s.speed<1||!canDrive())){notify("주행 중에 정속 주행을 설정하세요.");return}s.cruise=v;notify(v===null?"정속 주행 해제":`정속 주행 ${v} km/h`);render()}
function laneChange(d){if(s.speed<.1)return;const maxLane=s.distance<160?4:3,n=clamp(s.lane+d,1,maxLane);if(n===s.lane)return;s.lane=n;notify(n+"차로로 변경")}
function stopAt(i){s.speed=0;s.cruise=null;s.stopIndex=i;s.boardDone=false;s.atRest=null;if(s.mode==="auto")s.gear="D1";else s.manualGear="1";notify(STOP_NAMES[i]+" 정류장 도착");if(i===LAST){s.finished=true;notify("부산센텀 종점 도착. 운행 종료!")}}
function stopAtRest(rest){s.speed=0;s.cruise=null;s.atRest=rest.name;s.boardDone=true;s.restRequest=false;if(s.mode==="auto")s.gear="D1";else s.manualGear="1";notify(rest.name+" 도착 · 필요 시 정차");render()}
function autoShift(){if(s.mode==="auto")s.gear=s.speed<18?"D1":s.speed<38?"D2":s.speed<62?"D3":s.speed<95?"D4":"D5"}
function update(dt){
 if(s.paused||s.finished)return;
 if(pressed.has("ArrowLeft")){s.steer=clamp(s.steer-20*dt,-60,60);if(steerCooldown<=0){laneChange(-1);steerCooldown=2}}
 else if(pressed.has("ArrowRight")){s.steer=clamp(s.steer+20*dt,-60,60);if(steerCooldown<=0){laneChange(1);steerCooldown=2}}
 else{s.steer+=(0-s.steer)*Math.min(1,dt*5);steerCooldown=0}
 steerCooldown=Math.max(0,steerCooldown-dt);
 const accel=pressed.has("ArrowUp"),brake=pressed.has("ArrowDown");
 const v0=s.speed,rg=s.regen||0,fwd=canDrive()&&!gear().startsWith("R");
 if(s.cruise!==null&&canDrive()){if(s.speed<s.cruise-1)s.speed+=3*dt;else if(s.speed>s.cruise+1)s.speed-=3*dt}
 else if(accel&&canDrive())s.speed+=3*dt;
 else if(!accel&&!brake)s.speed=Math.max(0,s.speed-(.25+(fwd?rg*.9:0))*dt);
 if(brake){s.speed=Math.max(0,s.speed-6*dt);s.cruise=null}
 if(!canDrive()&&accel)s.speed=Math.max(0,s.speed-1.5*dt);
 s.speed=clamp(s.speed,0,capSpeed());
 if(rg>0&&fwd&&s.speed<v0){const a=v0/3.6,b=s.speed/3.6,e=.5*14000*(a*a-b*b)/3.6e6*Math.min(.7,.2+.1*rg);s.battery=Math.min(47,s.battery+e);s.regenKwh=(s.regenKwh||0)+e}
 const km=s.speed*dt/3600;
 if(km>0&&s.speed>0){
  const rev=gear().startsWith("R");
  if(rev){
   const prev=MAIN_STOPS[Math.max(0,s.stopIndex-1)];
   if(s.distance-km<=prev){s.distance=prev;s.speed=0;notify("이전 정류장까지만 후진할 수 있습니다.")}
   else{s.distance-=km;s.h2=Math.max(0,s.h2-km*.036)}
  }else{
   const target=MAIN_STOPS[Math.min(LAST,s.stopIndex+1)];
   let restHit=null;
   if(s.restRequest)restHit=REST_STOPS.find(r=>r.km>s.distance&&r.km<=s.distance+km);
   const earn=d=>{s.revenue+=d*BASE_FARE*s.seats.reduce((a,p)=>a+(p?p.m:0),0)};
   if(restHit){earn(restHit.km-s.distance);s.distance=restHit.km;stopAtRest(restHit)}
   else if(target-s.distance<=km){earn(target-s.distance);s.distance=target;stopAt(Math.min(LAST,s.stopIndex+1))}
   else{s.distance+=km;earn(km);s.h2=Math.max(0,s.h2-km*.036)}
  }
 }
 s.battery=Math.max(0,s.battery-hvacW()/1000*dt/3600);
 autoShift();render();
}
function drawRoad(){
 const c=$("road"),x=c.getContext("2d"),w=c.width,h=c.height;x.clearRect(0,0,w,h);
 const g=x.createLinearGradient(0,0,0,h*.55);g.addColorStop(0,"#17344b");g.addColorStop(1,"#8bb3c3");x.fillStyle=g;x.fillRect(0,0,w,h);
 x.fillStyle="#263d36";x.fillRect(0,h*.4,w,h*.6);x.fillStyle="#344f4d";x.beginPath();x.moveTo(0,h*.48);for(let a=0;a<=w;a+=60)x.lineTo(a,h*(.34+Math.abs(Math.sin(a*.012))*.12));x.lineTo(w,h*.6);x.lineTo(0,h*.6);x.fill();
 const hy=h*.4,ny=h*.96,cx=w/2,rn=w*.94,rf=w*.22,n=s.distance<160?4:3;
 x.fillStyle="#343b43";x.beginPath();x.moveTo(cx-rf/2,hy);x.lineTo(cx+rf/2,hy);x.lineTo(cx+rn/2,ny);x.lineTo(cx-rn/2,ny);x.closePath();x.fill();
 for(let i=0;i<n;i++){const xn=cx-rn/2+rn*i/n,xf=cx-rf/2+rf*i/n;if(s.distance<160&&i===0){x.fillStyle="#0876df";x.beginPath();x.moveTo(xf,hy);x.lineTo(xf+rf/n,hy);x.lineTo(xn+rn/n,ny);x.lineTo(xn,ny);x.closePath();x.fill();x.fillStyle="white";x.font="bold 13px sans-serif";x.fillText("BUS",xn+15,ny-20)}if(i>0){x.strokeStyle="#f4f5f5";x.lineWidth=2;x.setLineDash([12,13]);x.beginPath();x.moveTo(xf,hy);x.lineTo(xn,ny);x.stroke();x.setLineDash([])}}
 x.strokeStyle="#f7d86d";x.lineWidth=4;x.beginPath();x.moveTo(cx-rn/2,ny);x.lineTo(cx-rf/2,hy);x.moveTo(cx+rn/2,ny);x.lineTo(cx+rf/2,hy);x.stroke();
 const rw=rn,lw=rw/n,bx=cx-rw/2+lw*(s.lane-.5),by=h*.83;x.save();x.translate(bx,by);x.rotate(s.steer*Math.PI/180*.08);x.fillStyle="#0a1a26";x.fillRect(-36,-54,72,78);x.fillStyle="#3bc9b0";x.fillRect(-32,-52,64,69);x.fillStyle="#b9edee";x.fillRect(-27,-47,54,24);x.fillStyle="#102c3b";x.fillRect(-27,-18,54,28);x.fillStyle="#ffdf85";x.fillRect(-31,12,10,7);x.fillRect(21,12,10,7);x.fillStyle="#102c3b";x.font="bold 11px sans-serif";x.textAlign="center";x.fillText("FCEV",0,-30);x.restore();
 x.textAlign="left";x.fillStyle="rgba(0,0,0,.55)";x.fillRect(12,12,280,52);x.fillStyle="#fff";x.font="bold 17px sans-serif";x.fillText(`${s.distance.toFixed(1)} km · ${Math.round(s.speed)} km/h`,22,34);x.font="12px sans-serif";x.fillText(`${s.lane}차로 · ${n}차로 도로`,22,52);
 if((s.signal!=="off"||s.hazard)&&Math.floor(performance.now()/400)%2===0){x.fillStyle="#ffbf45";x.font="bold 26px sans-serif";if(s.hazard||s.signal==="left")x.fillText("◀",w*.27,h*.78);if(s.hazard||s.signal==="right")x.fillText("▶",w*.68,h*.78)}
}
function drawMirror(id){const c=$(id),x=c.getContext("2d"),w=c.width,h=c.height;x.clearRect(0,0,w,h);x.fillStyle="#172b38";x.fillRect(0,0,w,h);x.fillStyle="#303c44";x.beginPath();x.moveTo(w*.35,0);x.lineTo(w*.65,0);x.lineTo(w,h);x.lineTo(0,h);x.closePath();x.fill();x.strokeStyle="#e2e7e9";x.setLineDash([10,10]);x.beginPath();x.moveTo(w*.5,0);x.lineTo(w*.5,h);x.stroke();x.setLineDash([])}
function drawMap(){const c=$("map"),x=c.getContext("2d"),w=c.width,h=c.height;x.fillStyle="#101923";x.fillRect(0,0,w,h);const a=40,z=w-40,y=55;x.strokeStyle="#4c5b69";x.lineWidth=18;x.beginPath();x.moveTo(a,y);x.lineTo(z,y);x.stroke();x.strokeStyle="#238dff";x.lineWidth=7;x.beginPath();x.moveTo(a,y-7);x.lineTo(a+(z-a)*.385,y-7);x.stroke();x.strokeStyle="#a6b4c2";x.lineWidth=2;x.setLineDash([8,7]);x.beginPath();x.moveTo(a,y+2);x.lineTo(z,y+2);x.stroke();x.setLineDash([]);STOPS.forEach((p,i)=>{const px=a+(z-a)*p[1]/416.2;x.fillStyle="#d9e7f2";x.beginPath();x.arc(px,y,4,0,Math.PI*2);x.fill();x.fillStyle="#dce8f4";x.font="10px sans-serif";x.fillText(p[0],clamp(px-14,2,w-40),y+(i%2?36:24))});REST_STOPS.forEach(r=>{const px=a+(z-a)*r.km/416.2;x.fillStyle="#ffc45c";x.beginPath();x.arc(px,y,5,0,Math.PI*2);x.fill();x.font="10px sans-serif";x.fillText("휴",px-5,y-14)});const p=a+(z-a)*s.distance/416.2;x.fillStyle="#fff";x.beginPath();x.arc(p,y,9,0,Math.PI*2);x.fill();x.strokeStyle="#49e0a0";x.lineWidth=3;x.stroke();x.fillStyle="#8fbaff";x.font="12px sans-serif";x.fillText("경부고속도로 · 휴게소는 필요 시 정차",a,120)}
function render(){
 syncPax();
 $("speed").textContent=Math.round(s.speed);$("distance").textContent=s.distance.toFixed(1);$("passengers").textContent=s.passengers;$("stopRange").textContent=STOPS.some(p=>Math.abs(s.distance-p[1])<=0.1)?"정류소":"";{const ni=Math.min(LAST,s.stopIndex+1);$("nextName").textContent=s.stopIndex>=LAST?"종점":STOP_NAMES[ni];$("nextDist").textContent=s.stopIndex>=LAST?"0.0":Math.max(0,MAIN_STOPS[ni]-s.distance).toFixed(1);{const nr=REST_STOPS.find(r=>r.km>s.distance+.1);$("restName").textContent=nr?nr.name:"없음";$("restDist").textContent=nr?(nr.km-s.distance).toFixed(1):"-"}}$("gearDisplay").textContent=gear();$("modeBadge").textContent=s.mode==="auto"?"자동변속":"수동변속";$("modeBtn").textContent=s.mode==="auto"?"수동변속으로 전환":"자동변속으로 전환";
 $("clutchState").textContent=s.clutch?"밟음":"해제";$("signalState").textContent=s.hazard?"비상등":s.signal==="off"?"꺼짐":s.signal==="left"?"좌측":"우측";
 $("doorState").textContent=s.doorBusy?"문 닫는 중":s.leftDoor&&s.rightDoor?"양쪽 문 열림":s.leftDoor?"좌측 문 열림":s.rightDoor?"우측 문 열림":"모든 문 닫힘";
 $("state").textContent=s.finished?"운행 종료":s.paused?"일시정지":s.speed>0?"주행 중":atStop()?"정류장 정차":"정차";
 $("h2Text").textContent=s.h2.toFixed(2)+" kg";$("batteryText").textContent=s.battery.toFixed(1)+" kWh";$("h2Bar").style.width=s.h2/33*100+"%";$("batteryBar").style.width=s.battery/47*100+"%";$("h2Bar").style.background=s.h2<5?"var(--red)":"var(--green)";
 $("revenue").textContent="₩"+fmt(s.revenue);$("fuelCost").textContent="₩"+fmt(s.fuelCost);$("electricCost").textContent="₩"+fmt(s.electricCost);const net=s.revenue-s.fuelCost-s.electricCost;$("net").textContent=(net<0?"−":"")+"₩"+fmt(Math.abs(net));$("net").className=net<0?"bad":"good";
 $("steerDisplay").textContent=Math.round(s.steer)+"°";$("steerBar").style.width=Math.abs(s.steer)/60*100+"%";$("laneDisplay").textContent=s.lane+"차로";$("laneDescription").textContent=s.distance<160?["버스전용차로","추월 차로","일반 주행 차로","시설 진출입 차로"][s.lane-1]:["추월 차로","주행 차로","시설 진출입 차로"][s.lane-1];
 $("cruiseText").textContent=s.cruise===null?"해제":s.cruise+" km/h";$("fanText").textContent=s.fan?s.fan+"단 · "+s.fan*200+"W":"OFF";$("fan").value=s.fan;$("acText").textContent=s.ac?s.ac+"단 · "+s.ac*300+"W":"OFF";$("heaterText").textContent=s.heater?s.heater+"단 · "+s.heater*300+"W":"OFF";$("hvacW").textContent=fmt(hvacW())+" W";$("ac").value=s.ac;$("heater").value=s.heater;$("regenText").textContent=s.regen?s.regen+"단":"OFF";$("regen").value=s.regen;$("regenKwh").textContent=(s.regenKwh||0).toFixed(2)+" kWh";$("gearHelp").textContent=s.mode==="auto"?"자동변속 모드":"클러치를 밟고 변속";
 $("stopInfo").textContent=s.atRest?`${s.atRest}: 필요 시 정차 완료`:(s.stopIndex===LAST?STOP_NAMES[LAST]+": 하차 후 운행 종료":STOP_NAMES[s.stopIndex]+": "+(STOP_PLAN[s.stopIndex].a?"하차 "+STOP_PLAN[s.stopIndex].a+"명 · ":"")+"승차 "+STOP_PLAN[s.stopIndex].b+"명 예정 (좌석 선택 후 확인으로 승하차)");
 $("departBtn").disabled=!atStop()||s.finished;$("fuelBtn").disabled=!atStop()||s.h2>=32.999;$("chargeBtn").disabled=!atStop()||s.battery>=46.999;
 $("clutchBtn").classList.toggle("active",s.clutch);$("sigL").classList.toggle("active",s.signal==="left");$("sigR").classList.toggle("active",s.signal==="right");$("hazard").classList.toggle("active",s.hazard);
 $("cargoState").textContent=s.cargo.every(v=>!v)?"모든 짐칸 닫힘":s.cargo.map((v,i)=>v?`짐칸 ${i+1} 열림`:null).filter(Boolean).join(" · ");s.cargo.forEach((v,i)=>$("cargoBox"+(i+1)).classList.toggle("open",v));
 $("openFreqText").textContent=$("openFreq").value;$("closeFreqText").textContent=$("closeFreq").value;
 document.querySelectorAll(".cruise").forEach(b=>b.classList.toggle("active",Number(b.dataset.speed)===s.cruise));document.querySelectorAll("#gearButtons button").forEach(b=>b.classList.toggle("active",b.textContent===gear()));
 document.querySelectorAll("#modBtns button").forEach(b=>b.classList.toggle("active",s.mods.includes(b.dataset.mod)));
 $("modText").textContent=s.mods.length?s.mods.map(k=>MODS.find(m=>m[0]===k)[1]).join(" + "):"없음";$("fareText").textContent=+(BASE_FARE*modMul()).toFixed(2);
 document.querySelectorAll(".seat").forEach((b,i)=>{const p=s.seats[i],t=seatName(i)+(p?" ×"+ +p.m.toFixed(3):"");if(b.dataset.t!==t){b.dataset.t=t;b.textContent=t;b.title=p?(p.t.length?p.t.map(k=>MODS.find(m=>m[0]===k)[1]).join("+"):"일반")+" · "+ +(BASE_FARE*p.m).toFixed(2)+"원/km":"빈 좌석"}b.classList.toggle("taken",!!p);b.classList.toggle("sel",s.sel.includes(i))});$("selText").textContent=s.sel.length?s.sel.slice().sort((x,y)=>x-y).map(i=>seatName(i)+(s.seats[i]?"(하차)":"(승차)")).join(", "):"없음";$("selOk").disabled=!s.sel.length;$("selCancel").disabled=!s.sel.length;
 drawRoad();drawMirror("mirrorL");drawMirror("mirrorR");drawMap()
}
function bindHold(id,key){const el=$(id);el.addEventListener("pointerdown",e=>{e.preventDefault();pressed.add(key);if(el.setPointerCapture)el.setPointerCapture(e.pointerId)});const release=()=>pressed.delete(key);el.addEventListener("pointerup",release);el.addEventListener("pointercancel",release);el.addEventListener("lostpointercapture",release);el.addEventListener("contextmenu",e=>e.preventDefault())}
bindHold("accelerate","ArrowUp");bindHold("brake","ArrowDown");bindHold("left","ArrowLeft");bindHold("right","ArrowRight");
$("modeBtn").onclick=toggleMode;
$("pauseBtn").onclick=()=>{s.paused=!s.paused;$("pauseBtn").textContent=s.paused?"운행 재개":"일시정지";notify(s.paused?"일시정지":"운행 재개");render()};
$("resetBtn").onclick=()=>{clearTimeout(s.doorTimer);pressed.clear();s=freshState();steerCooldown=0;$("pauseBtn").textContent="일시정지";$("log").innerHTML="";notify("초기화 완료. 수동변속 1단 · 정원 25석.");render()};
$("clutchBtn").onclick=()=>setClutch(!s.clutch);$("sigL").onclick=()=>setSignal("left");$("sigR").onclick=()=>setSignal("right");
$("hazard").onclick=()=>{s.hazard=!s.hazard;s.signal="off";render()};$("horn").onclick=()=>{beep(220,.7);notify("경적 작동")};$("center").onclick=()=>{s.steer=0;render()};
$("openL").onclick=()=>setDoor("left",true);$("closeL").onclick=()=>setDoor("left",false);
$("openR").onclick=()=>setDoor("right",true);$("closeR").onclick=()=>setDoor("right",false);
$("testOpen").onclick=()=>doorBeep("open");$("testClose").onclick=()=>doorBeep("close");$("openFreq").oninput=render;$("closeFreq").oninput=render;
for(let i=1;i<=3;i++){
 $("cargo"+i+"Open").onclick=()=>{if(s.speed>.1){notify("정차 후 짐칸을 조작하세요.");return}s.cargo[i-1]=true;s.cruise=null;notify("하부 짐칸 "+i+" 열림");render()};
 $("cargo"+i+"Close").onclick=()=>{if(s.speed>.1){notify("주행 중에는 짐칸을 조작할 수 없습니다.");return}s.cargo[i-1]=false;notify("하부 짐칸 "+i+" 닫힘");render()}
}
$("selOk").onclick=applySel;$("selCancel").onclick=()=>{s.sel=[];notify("좌석 선택 취소");render()};$("departBtn").onclick=depart;$("fuelBtn").onclick=refuel;$("chargeBtn").onclick=recharge;
MODS.forEach(m=>{const b=document.createElement("button");b.textContent=m[1];b.dataset.mod=m[0];b.onclick=()=>{s.mods=s.mods.includes(m[0])?s.mods.filter(k=>k!==m[0]):[...s.mods,m[0]];render()};$("modBtns").appendChild(b)});
{const map=$("seatMap");let idx=0;const mk=()=>{const i=idx++,b=document.createElement("button");b.className="seat";b.onclick=()=>seatToggle(i);return b};
 for(let r=0;r<7;r++){const row=document.createElement("div");row.className="srow";row.append(mk(),mk(),document.createElement("div"),mk());map.appendChild(row)}
 const last=document.createElement("div");last.className="srow last";for(let k=0;k<4;k++)last.appendChild(mk());map.appendChild(last)}
$("cruiseOff").onclick=()=>setCruise(null);
$("requestRest").onclick=()=>{const next=REST_STOPS.find(r=>r.km>s.distance+.1);if(!next){notify("앞으로 남은 지정 휴게소가 없습니다.");return}s.restRequest=true;s.nextRestIndex=REST_STOPS.indexOf(next);notify(`${next.name} 정차 요청 접수 · 필요 시 정차`);render()};
document.querySelectorAll(".cruise").forEach(b=>b.onclick=()=>setCruise(Number(b.dataset.speed)));
$("ac").oninput=e=>{s.ac=Number(e.target.value);if(s.ac)s.heater=0;render()};
$("heater").oninput=e=>{s.heater=Number(e.target.value);if(s.heater)s.ac=0;render()};
$("fan").oninput=e=>{s.fan=Number(e.target.value);render()};$("regen").oninput=e=>setRegen(Number(e.target.value));$("regen").onchange=e=>e.target.blur();$("clearLog").onclick=()=>{s.log=[];$("log").innerHTML=""};
["1","2","3","4","5","N","R1","R2","R3"].forEach(g=>{const b=document.createElement("button");b.textContent=g;b.onclick=()=>shiftGear(g);$("gearButtons").appendChild(b)});
function keyDown(e){
 if(e.target&&["INPUT","TEXTAREA","SELECT"].includes(e.target.tagName))return;
 if(["ArrowUp","ArrowDown","ArrowLeft","ArrowRight","Space"].includes(e.code))e.preventDefault();
 if(e.repeat)return;pressed.add(e.code);
 if(e.code==="ShiftLeft"||e.code==="ShiftRight")setClutch(true);
 if(e.code==="KeyA")setSignal("left");if(e.code==="KeyF")setSignal("right");
 if(e.code==="KeyB"){beep(220,.7);notify("경적 작동")}
 if(e.code==="KeyO"){if(pressed.has("KeyW"))setDoor("left",true);if(pressed.has("KeyE"))setDoor("right",true)}
 if(e.code==="KeyP"){if(pressed.has("KeyW"))setDoor("left",false);if(pressed.has("KeyE"))setDoor("right",false)}
 if(GEAR_MAP[e.code])shiftGear(GEAR_MAP[e.code]);
 if(e.code==="KeyY")setRegen((s.regen||0)+1);
 if(e.code==="KeyH")setRegen((s.regen||0)-1)
}
function keyUp(e){pressed.delete(e.code);if((e.code==="ShiftLeft"||e.code==="ShiftRight")&&!pressed.has("ShiftLeft")&&!pressed.has("ShiftRight"))setClutch(false)}
window.addEventListener("keydown",keyDown);window.addEventListener("keyup",keyUp);
window.addEventListener("blur",()=>{pressed.clear();s.steer=0;steerCooldown=0;if(s.mode==="manual")s.clutch=false});
document.addEventListener("visibilitychange",()=>{if(document.hidden){pressed.clear();steerCooldown=0}});
let last=performance.now();
function frame(now){const dt=Math.min((now-last)/1000,.05);last=now;update(dt);requestAnimationFrame(frame)}
log("준비 완료. 경부고속도로 노선 · 수동변속 기본 · 25석.");
log("출입문은 주행 여부와 관계없이 언제든 열고 닫을 수 있습니다.");
render();requestAnimationFrame(frame);
</script>
</body>
</html>
