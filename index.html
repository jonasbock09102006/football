<!doctype html>
<html lang="de"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<title>NFL GameLab Pro – Spielsimulator</title>
<meta name="claude:search" content="Football-Simulator für NFL-Spiele. Man wählt zwei Teams, passt Teamstärken und Wetter an und simuliert einen Spielverlauf mit Siegchancen aus vielen Wiederholungen. Dunkles Layout mit Anzeigetafel in Gelb und Blau. Ähnlich einer Spielprognose- oder Monte-Carlo-Simulations-App.">

<link rel="preconnect" href="https://fonts.googleapis.com"><link href="https://fonts.googleapis.com/css2?family=Barlow+Condensed:wght@600;700&display=swap" rel="stylesheet">
<style>
:root{color-scheme:dark;--bg:#0c1611;--s1:#13221a;--s2:#1a2e23;--line:#2b4637;--text:#eef3ec;--mute:#9db3a5;--home:#f5b83d;--away:#6fb8e8;--ok:#7fd99a;--r:14px}
*{box-sizing:border-box}html{scroll-padding-top:120px}
body{margin:0;background:var(--bg);color:var(--text);font:15px/1.5 system-ui,-apple-system,"Segoe UI",Roboto,sans-serif;padding-bottom:env(safe-area-inset-bottom,0)}
h1,h2,h3,.num{font-family:"Barlow Condensed","Arial Narrow",Impact,system-ui,sans-serif;letter-spacing:.01em}
header{position:sticky;top:0;z-index:10;background:#0c1611ee;backdrop-filter:blur(12px);border-bottom:1px solid var(--line);padding:calc(10px + env(safe-area-inset-top,0px)) 16px 0}
.bar-in{max-width:1080px;margin:auto;display:flex;align-items:center;justify-content:space-between;gap:12px;flex-wrap:wrap}
h1{font-size:28px;margin:0;font-weight:700}h1 span{color:var(--home)}
nav{display:flex;gap:4px}nav button{background:none;border:0;color:var(--mute);padding:12px 14px;font-weight:600;border-bottom:3px solid transparent;border-radius:0;cursor:pointer}
nav button[aria-selected=true]{color:var(--text);border-color:var(--home)}
main{max-width:1080px;margin:auto;padding:18px 16px 56px}
.view{display:none}.view.on{display:block}
.panel{background:var(--s1);border:1px solid var(--line);border-radius:var(--r);padding:18px;margin-bottom:16px}
h2{font-size:24px;margin:0 0 12px;font-weight:700}h3{font-size:19px;margin:0 0 8px;font-weight:600}
label{display:block;color:var(--mute);font-size:13px;margin:0 0 5px}
select,input[type=number]{width:100%;background:var(--bg);color:var(--text);border:1px solid #3a5a48;border-radius:10px;padding:11px;font:inherit;min-height:44px}
input[type=range]{width:100%;accent-color:var(--home)}
button{font:inherit;border:0;border-radius:10px;padding:11px 16px;min-height:44px;background:var(--home);color:#241a02;font-weight:700;cursor:pointer}
button.sec{background:var(--s2);color:var(--text);border:1px solid #3a5a48}button:disabled{opacity:.5;cursor:wait}
:focus-visible{outline:2px solid var(--ok);outline-offset:2px}
.matchup{display:grid;grid-template-columns:1fr auto 1fr;gap:10px;align-items:end}
.swap{padding:0;width:44px;font-size:20px}
.g2{display:grid;grid-template-columns:1fr 1fr;gap:14px}.mt{margin-top:14px}
.act{display:flex;gap:10px;flex-wrap:wrap;margin-top:16px}
.note,small{color:var(--mute);font-size:13px}.msg{color:#ff9d8a;min-height:20px;margin:8px 0 0}
.rl{display:grid;grid-template-columns:104px 1fr 34px;gap:8px;align-items:center;margin:8px 0}.rl label{margin:0}.rl b{text-align:right}
.dotH,.dotA{display:inline-block;width:10px;height:10px;border-radius:50%;margin-right:6px}.dotH{background:var(--home)}.dotA{background:var(--away)}
.empty{text-align:center;padding:36px 12px;color:var(--mute)}.empty button{margin-top:12px}
/* scoreboard */
.board{display:grid;grid-template-columns:1fr auto 1fr;align-items:center;gap:8px;background:#070d09;border:1px solid var(--line);border-radius:var(--r);padding:18px 12px;text-align:center}
.board strong{display:block;font-size:20px;font-family:"Barlow Condensed","Arial Narrow",system-ui,sans-serif}
.board .num{font-size:68px;line-height:1;font-weight:700;font-variant-numeric:tabular-nums}
#hscore{color:var(--home)}#ascore{color:var(--away)}.board .vs{color:var(--mute);font-size:13px}
.win{margin:16px 0 6px}.win .t{display:flex;justify-content:space-between;font-weight:700}
.field{height:22px;border-radius:6px;display:flex;overflow:hidden;border:1px solid var(--line);margin-top:6px;position:relative;
background-image:repeating-linear-gradient(90deg,transparent 0 9.9%,#0006 9.9% 10%)}
.field i{background:var(--home);display:block}.field b{background:var(--away);display:block}
.kpis{display:grid;grid-template-columns:repeat(2,1fr);gap:10px;margin:14px 0}
.kpi{background:var(--s2);border-radius:12px;padding:12px}.kpi span{color:var(--mute);font-size:12px}.kpi strong{display:block;font-size:26px;font-family:"Barlow Condensed","Arial Narrow",system-ui,sans-serif}
table{width:100%;border-collapse:collapse;font-size:14px;text-align:center}th,td{padding:7px;border-bottom:1px solid var(--line)}th:first-child,td:first-child{text-align:left}th{color:var(--mute);font-weight:600}
.cmp{margin:11px 0}.cmp .t{display:flex;justify-content:space-between;font-size:13px}.cmp .t span{color:var(--mute)}
.cmp .bb{display:flex;height:7px;margin-top:4px;background:var(--s2);border-radius:9px;overflow:hidden;gap:2px}.cmp .bb i{background:var(--home)}.cmp .bb b{background:var(--away)}
.hist{display:flex;align-items:flex-end;gap:3px;height:120px;margin-top:8px}.hist div{flex:1;min-width:0;display:flex;flex-direction:column;justify-content:flex-end;align-items:center;height:100%;font-size:10px;color:var(--mute)}
.hist i{display:block;width:100%;border-radius:3px 3px 0 0;min-height:2px}
.log{max-height:420px;overflow:auto;border:1px solid var(--line);border-radius:12px}
.ev{padding:9px 12px;border-bottom:1px solid var(--line);border-left:4px solid var(--home);font-size:14px}.ev.a{border-left-color:var(--away)}
.ev small{display:block}.ev.sc{background:var(--s2);font-weight:600}
.slate{display:grid;grid-template-columns:repeat(auto-fill,minmax(290px,1fr));gap:12px;margin-top:14px}
.card{background:var(--s2);border-radius:12px;padding:14px}.card .m{font-family:"Barlow Condensed","Arial Narrow",system-ui,sans-serif;font-size:21px;font-weight:700;margin:2px 0}
.card button{margin-top:10px;width:100%}
details{margin-top:8px}summary{cursor:pointer;color:var(--mute);padding:8px 0}
@media(min-width:861px){.kpis{grid-template-columns:repeat(4,1fr)}.board .num{font-size:88px}.two{display:grid;grid-template-columns:1fr 1fr;gap:16px}}
@media(max-width:560px){.matchup{grid-template-columns:1fr}.swap{width:100%}.g2.rat{grid-template-columns:1fr}nav button{padding:12px 6px;font-size:14px}h1{font-size:24px}}
@media(prefers-reduced-motion:reduce){*{scroll-behavior:auto!important}}
.bd{display:inline-block;font-size:12px;padding:2px 9px;border-radius:99px;background:var(--s1);border:1px solid var(--line);margin:6px 5px 0 0}.bd.g{border-color:var(--ok);color:var(--ok)}.sc{height:6px;background:var(--bg);border-radius:6px;overflow:hidden;margin-top:8px}.sc i{display:block;height:100%;background:var(--ok)}.pk{padding:8px 0;border-bottom:1px solid var(--line)}
.tv{display:flex;flex-wrap:wrap;align-items:center;gap:6px;margin:6px 0 8px;font-size:13px;color:var(--mute)}
.tv b{font-size:15px;padding:3px 10px;border-radius:6px;color:#fff}
.tv .rtl{background:#c8102e;border:2px solid #fff}.tv .rtlp{background:#6a2bd9}.tv .nfx{background:#000;color:#ff3b45;border:2px solid #e50914}.tv .prm{background:#00a8e1;color:#00141f}
.card.hl{border:2px solid var(--home);box-shadow:0 0 0 3px #f5b83d33}
.avg{margin:10px 0;padding:10px;background:#070d09;border-radius:10px;text-align:center}.avg span{display:block;color:var(--mute);font-size:13px}
.avg strong{display:flex;justify-content:center;align-items:baseline;gap:12px;font:700 48px/1.1 "Barlow Condensed","Arial Narrow",system-ui,sans-serif}.avg strong i{font-style:normal;font-size:18px;color:var(--mute)}.avg .a{color:var(--away)}.avg .h{color:var(--home)}
</style></head><body>
<header><div class="bar-in"><h1>🏈 NFL <span>GameLab</span></h1>
<nav role="tablist"><button role="tab" data-v="slate" aria-selected="true">Spieltag</button><button role="tab" data-v="setup" aria-selected="false">Matchup</button><button role="tab" data-v="result" aria-selected="false">Ergebnis</button><button role="tab" data-v="po" aria-selected="false">Playoffs</button><button role="tab" data-v="game" aria-selected="false">Spielen</button><button role="tab" data-v="sz" aria-selected="false">Saison</button></nav></div></header>
<main>
<section class="view" id="v-setup">
 <div class="panel"><h2>Matchup</h2>
  <div class="matchup"><div><label for="home"><span class="dotH"></span>Heimteam</label><select id="home"></select></div>
  <button class="sec swap" id="swap" title="Teams tauschen" aria-label="Teams tauschen">⇄</button>
  <div><label for="away"><span class="dotA"></span>Auswärtsteam</label><select id="away"></select></div></div>
  <div class="g2 mt"><div><label for="weather">Wetter</label><select id="weather"><option value="1">Normal / Indoor</option><option value=".97">Leichter Regen</option><option value=".92">Starker Regen</option><option value=".94">Windig</option><option value=".98">Kalt</option></select></div>
 </div>
  <div class="act"><button id="run">▶ Spiel simulieren</button></div><p class="msg" id="msg" role="alert"></p>
  </div>
</section>
<section class="view" id="v-result">
 <div id="empty" class="panel empty">Noch keine Simulation.<br><button id="toSetup">Matchup wählen</button></div>
 <div id="result" hidden>
  <div class="panel"><div class="board"><div><strong id="rhome"></strong><span class="num" id="hscore">0</span></div><div class="vs">Endstand</div><div><strong id="raway"></strong><span class="num" id="ascore">0</span></div></div>
  <div id="rtv"></div>
  <div class="win"><div class="t"><span id="hpT" style="color:var(--home)"></span><span id="apT" style="color:var(--away)"></span></div><div class="field" id="wbar"><i></i><b></b></div><small>Siegchance laut Prognose</small></div>
  <div class="kpis"><div class="kpi"><span>Ø Punkte Heim</span><strong id="hav"></strong></div><div class="kpi"><span>Ø Punkte Auswärts</span><strong id="aav"></strong></div></div>
  <div class="act" style="margin-top:0"><button id="again">↻ Anderen Spielverlauf zeigen</button><button class="sec" id="edit">Teams ändern</button></div></div>
  <div class="panel"><details><summary>Simulierter Spielverlauf</summary><div id="quarters"></div><div class="log" id="playlog"></div></details></div>
 </div>
</section>
<section class="view on" id="v-slate"><div class="panel"><h2>Spieltag</h2>
 <div><div><label for="wk">Woche</label><select id="wk"></select>
 <div class="act"><button class="sec" id="loadLive">↻ Ergebnisse aktualisieren</button></div>
 <p class="note" id="wkInfo"></p><p class="note" id="dataStatus"></p>
 <div class="slate" id="slateList"></div></div></section>
<section class="view" id="v-po"><div class="panel"><h2>Playoffs</h2><p class="note">Simuliert die offenen Spiele und danach die Playoffs (Wild Card bis Super Bowl) viele Male.</p>
 <div class="act"><button id="runPO">▶ Playoffs simulieren</button></div>
 <p class="note" id="poInfo"></p><div style="overflow-x:auto" id="poTable"></div></div></section>
<style>#gWrap{position:relative;margin:8px 0}#gJoy{position:absolute;left:8px;bottom:8px;width:31%;max-width:130px;aspect-ratio:1;border-radius:50%;background:#0007;border:2px solid #fff8;touch-action:none;user-select:none}#gJoy i{position:absolute;inset:28%;border-radius:50%;background:#f5b83d;border:2px solid #fff;pointer-events:none}#gSnapF{position:absolute;right:8px;bottom:8px;width:22%;max-width:96px;aspect-ratio:1;border-radius:50%;padding:0;font-weight:800;font-size:15px;border:3px solid #fff;touch-action:manipulation}#gSnapF:disabled{opacity:.4}#gWrap.swap #gJoy{left:auto;right:8px}#gWrap.swap #gSnapF{right:auto;left:8px}.ro{display:grid;grid-template-columns:36px 1fr 70px;gap:6px;align-items:center;margin:4px 0}.ro input{min-width:0;width:100%}nav{overflow-x:auto}nav button{flex:none;font-size:13px!important;padding-left:5px!important;padding-right:5px!important}#gPad{display:grid;grid-template-columns:repeat(4,1fr);gap:6px}#gPad button{padding:14px 0;touch-action:none;user-select:none}.rcv{display:grid;grid-template-columns:repeat(5,1fr);gap:6px;margin:6px 0}.rcv[hidden]{display:none}.rcv button{background:#0b2a55;color:#fff;border:3px solid #fff;font-size:17px;padding:12px 0;touch-action:manipulation}.tabs{grid-column:1/-1;display:flex;gap:4px}.bk .tabs button{flex:1;padding:8px 2px;min-height:40px;font-size:12px}.bk{display:grid;grid-template-columns:repeat(3,1fr);gap:6px;margin:8px 0}.bk button{background:#0b2a55;color:#fff;border:2px solid #3a5a8a;padding:4px;font-size:11px;line-height:1.2}.bk button.on{border-color:#ffd21f;box-shadow:0 0 0 2px #ffd21f}.bk svg{display:block;width:100%;background:#2f7d43;border-radius:6px;margin-bottom:4px}</style><section class="view" id="v-game"><div class="panel"><h2>Spielen</h2>
<div class="g2"><div><label for="gMe">Dein Team</label><select id="gMe"></select></div><div><label for="gOp">Gegner (Computer)</label><select id="gOp"></select></div>
<div><label for="gMode">Modus</label><select id="gMode"><option value="game">Ganzes Spiel</option><option value="test">Spielzüge testen</option></select></div><div><label for="gLen">Viertellänge</label><select id="gLen"><option value="300">5 Minuten</option><option value="900">15 Minuten</option></select></div></div>
<div class="act"><button id="gNew">▶ Neues Spiel</button></div></div>
<div class="panel"><b id="gHud"></b><div id="gWrap"><canvas id="gCv" width="1440" height="960" style="aspect-ratio:3/2;touch-action:manipulation;width:100%;border-radius:10px;display:block;background:#8fb8d8" aria-label="3D-Spielfeld"></canvas><div id="gJoy" role="application" aria-label="Steuerknüppel"><i></i></div><button type="button" id="gSnapF">SNAP</button></div>
<div id="gRcv" class="rcv" hidden></div><div class="act" style="margin:6px 0"><button type="button" class="sec" id="gCam">Kamera</button><button type="button" class="sec" id="gSide">⇄ Seiten</button><button type="button" class="sec" id="gTO">Timeout</button><button type="button" class="sec" id="gLoad">Spiel fortsetzen</button></div><p id="gTxt" role="status"></p><p class="note" id="gBox"></p><details><summary>Kader und Spielerstatistik</summary><div id="gPs" class="note"></div><label for="gRt">Kader von</label><select id="gRt"><option value="0">Dein Team</option><option value="1">Gegner</option></select><div id="gRos"></div><div class="act"><button type="button" class="sec" id="gEsp">Kader von ESPN laden</button></div><p class="note" id="gRm">Stärke 60 bis 99, 80 ist Durchschnitt.</p></details>
<div id="gPen" class="act" style="margin:0 0 12px"></div><div class="g2 rat"><div id="gOffB"><b>Angriff: Playbook</b><div id="bkO" class="bk"></div><select id="gPlay" hidden></select><label for="gTgt" class="mt">Wurfziel vorab (optional, sonst beim Spielzug antippen)</label><select id="gTgt"></select></div>
<div id="gDefB"><b>Verteidigung: Playbook</b><div id="bkD" class="bk"></div><select id="gDef" hidden></select><label for="gDbl" class="mt">Doppeln</label><select id="gDbl"></select></div></div>
<div class="act"><button id="gSnap">Snap!</button><button class="sec" id="gRe">↻ Zeitlupe</button><button class="sec" id="g100">100× testen</button></div><p class="note" id="gStat"></p></div></section>
<section class="view" id="v-sz"><div class="panel"><h2>Meine Saison</h2><label for="szT">Dein Team</label><select id="szT"></select><div class="act"><button class="sec" id="szN">Neue Saison</button></div><div id="szBody"></div></div></section></main>
<script>
const API="https://site.api.espn.com/apis/site/v2/sports/football/nfl";
const teams=[
["Arizona Cardinals","ARI"],["Atlanta Falcons","ATL"],["Baltimore Ravens","BAL"],["Buffalo Bills","BUF"],["Carolina Panthers","CAR"],["Chicago Bears","CHI"],["Cincinnati Bengals","CIN"],["Cleveland Browns","CLE"],["Dallas Cowboys","DAL"],["Denver Broncos","DEN"],["Detroit Lions","DET"],["Green Bay Packers","GB"],["Houston Texans","HOU"],["Indianapolis Colts","IND"],["Jacksonville Jaguars","JAX"],["Kansas City Chiefs","KC"],["Las Vegas Raiders","LV"],["Los Angeles Chargers","LAC"],["Los Angeles Rams","LAR"],["Miami Dolphins","MIA"],["Minnesota Vikings","MIN"],["New England Patriots","NE"],["New Orleans Saints","NO"],["New York Giants","NYG"],["New York Jets","NYJ"],["Philadelphia Eagles","PHI"],["Pittsburgh Steelers","PIT"],["San Francisco 49ers","SF"],["Seattle Seahawks","SEA"],["Tampa Bay Buccaneers","TB"],["Tennessee Titans","TEN"],["Washington Commanders","WSH"]];
const base={
ARI:[48,48,48,47],ATL:[53,53,51,50],BAL:[67,68,65,66],BUF:[68,67,65,67],CAR:[43,43,45,44],CHI:[56,57,55,54],CIN:[61,64,48,57],CLE:[48,49,54,49],DAL:[59,61,51,56],DEN:[65,64,68,62],DET:[72,73,66,69],GB:[65,66,62,64],HOU:[63,64,62,61],IND:[56,58,51,54],JAX:[58,59,54,55],KC:[63,64,63,64],LV:[47,48,47,47],LAC:[62,62,63,61],LAR:[67,68,61,65],MIA:[55,58,49,54],MIN:[64,65,61,63],NE:[54,54,58,54],NO:[48,48,51,48],NYG:[44,45,47,44],NYJ:[49,49,57,48],PHI:[70,71,68,68],PIT:[63,60,67,62],SF:[67,68,66,65],SEA:[63,64,61,62],TB:[61,62,59,60],TEN:[46,46,49,46],WSH:[57,59,50,55]};
const GAMES="1 SEA NE 13 10 h;1 SF LAR 27 7 n;1 PIT ATL 20 13 h;1 BUF HOU 36 31 a;1 CHI CAR 59 37 a;1 CIN TB 33 27 h;1 JAX CLE 34 10 h;1 BAL IND 41 23 a;1 DET NO 31 30 h;1 NYJ TEN 23 10 a;1 ARI LAC 26 14 a;1 MIN GB 39 22 h;1 LV MIA 27 13 h;1 PHI WSH 24 22 h;1 NYG DAL 28 20 h;1 KC DEN 31 10 h;2 BUF DET 41 31 h;2 CAR ATL 34 3 a;2 MIN CHI 9 3 a;2 CIN HOU 20 6 a;2 CLE TB 23 19 a;2 GB NYJ 20 17 a;2 NO BAL 24 17 a;2 NE PIT 20 3 h;2 PHI TEN 24 20 a;2 DEN JAX 20 13 h;2 LV LAC 26 14 a;2 SEA ARI 31 7 a;2 DAL WSH 37 20 h;2 SF MIA 35 13 h;2 KC IND 33 30 h;2 LAR NYG 28 6 h;3 ATL GB 35 14 a;3 BUF LAC 24 16 h;3 CLE CAR 21 18 h;3 PIT CIN 30 27 h;3 IND HOU 19 17 h;3 DET NYJ 31 24 h;3 JAX NE 35 6 h;3 KC MIA 24 10 a;3 NYG TEN 12 7 h;3 WSH SEA 33 31 h;3 SF ARI 36 30 h;3 MIN TB 23 16 a;3 BAL DAL 34 31 a;3 LV NO 35 27 a;3 DEN LAR 30 26 h;3 CHI PHI 27 7 h;4 CLE PIT 27 24 h;4 IND WSH 30 13 n;4 NE BUF 29 26 a;4 CHI NYJ 23 12 h;4 JAX CIN 22 17 a;4 NYG ARI 36 24 h;4 DAL HOU 34 30 a;4 GB TB 17 14 a;4 BAL TEN 24 18 h;4 LAR PHI 24 20 a;4 MIN MIA 15 10 h;4 SF DEN 24 14 h;4 KC LV 30 27 a;4 SEA LAC 30 23 h;4 CAR DET 32 26 h;4 ATL NO 45 24 a;5 TB DAL 24 16 a;5 JAX PHI 19 17 n;5 GB CHI 31 7 h;5 CIN MIA 31 24 a;5 NYJ CLE 17 12 h;5 PIT IND 34 22 h;5 HOU TEN 26 3 a;5 MIN NO 23 13 a;5 NE LV 45 17 h;5 WSH NYG 27 27 h;5 DEN LAC 23 17 a;5 DET ARI 45 21 a;5 SF SEA 32 29 a;5 BAL ATL 30 23 a;5 BUF LAR 37 34 a;6 DEN SEA 17 14 h;6 HOU JAX 34 31 n;6 CAR PHI 25 14 a;6 CHI ATL 31 23 a;6 CLE BAL 13 10 h;6 TEN IND 26 20 a;6 NO NYG 34 27 a;6 NE NYJ 26 19 h;6 PIT TB 26 19 a;6 ARI LAR 18 16 a;6 KC LAC 22 6 h;6 BUF LV 33 30 a;6 GB DAL 23 13 h;6 SF WSH 23 17 h;7 CHI NE 30 24 h;7 PIT NO 16 10 n;7 TB CAR 43 13 a;7 CIN BAL 35 13 a;7 MIA NYJ 28 25 a;7 ATL SF 29 20 h;7 CLE TEN 27 24 a;7 MIN IND 16 10 h;7 NYG HOU 27 21 a;7 DEN ARI 30 16 a;7 DET GB 20 17 h;7 LAR LV 35 21 a;7 SEA KC 20 3 h;7 DAL PHI 38 21 a;8 GB CAR 27 19 h;8 BUF BAL 36 10 h;8 CIN TEN 43 36 h;8 DET MIN 19 15 h;8 TB ATL 16 0 h;8 PIT CLE 27 6 h;8 JAX IND 42 7 h;8 ARI DAL 33 30 a;8 LV NYJ 38 33 a;8 LAR LAC 24 9 h;8 NE MIA 24 19 a;8 DEN KC 28 24 h;8 WSH PHI 27 10 h;8 CHI SEA 34 17 a;9 JAX BAL 33 10 a;9 CIN ATL 34 17 n;9 DEN CAR 26 21 a;9 DET MIA 19 9 a;9 KC NYJ 35 12 h;9 NYG PHI 19 11 a;9 NO CLE 23 22 h;9 DAL IND 27 23 a;9 LAR WSH 20 13 a;9 HOU LAC 44 22 a;9 SEA ARI 17 3 h;9 GB NE 45 27 a;9 SF LV 38 17 h;9 CHI TB 27 24 h;9 BUF MIN 23 6 a;10 WSH NYG 24 21 a;10 DET NE 35 10 n;10 BUF NYJ 31 12 a;10 CAR NO 20 17 a;10 JAX TEN 40 23 a;10 KC ATL 35 13 a;10 CLE HOU 27 24 h;10 IND MIA 24 22 h;10 MIN GB 30 10 a;10 LAR ARI 34 6 a;10 SEA LV 21 13 a;10 SF DAL 46 40 a;10 CIN PIT 38 18 h;10 LAC BAL 23 20 a;11 HOU IND 26 3 h;11 BUF MIA 26 9 h;11 CAR BAL 35 33 h;11 CHI NO 21 13 h;11 DET TB 31 21 h;11 PHI PIT 19 16 h;11 KC ARI 34 7 h;11 DAL TEN 51 30 h;11 NYJ LAC 27 24 a;11 DEN LV 38 24 h;11 NYG JAX 23 18 h;11 SF MIN 35 10 h;11 WSH CIN 22 20 h;12 LAR GB 26 13 h;12 CHI DET 39 35 a;12 PHI DAL 39 38 a;12 BUF KC 13 10 h;12 PIT DEN 27 5 h;12 MIN ATL 28 14 h;12 CIN NO 19 9 h;12 HOU BAL 26 23 h;12 JAX TEN 37 20 h;12 NYJ MIA 23 12 a;12 NYG IND 34 30 a;12 NE LAC 35 10 a;12 SF SEA 20 17 h;12 WSH ARI 27 17 a;12 LV CLE 16 13 a;12 CAR TB 38 20 a;13 KC LAR 17 10 a;13 DET ATL 20 12 a;13 CHI JAX 27 9 h;13 CLE CIN 27 10 h;13 GB NO 33 20 a;13 SF NYG 33 23 a;13 TEN WSH 27 20 h;13 TB LAC 20 12 h;13 DEN MIA 41 10 h;13 ARI PHI 39 38 h;13 NE BUF 26 24 h;13 MIN CAR 30 17 h;13 PIT HOU 13 10 h;13 SEA DAL 36 10 h;14 MIN NE 10 9 a;14 CLE ATL 27 13 h;14 CAR NO 52 35 h;14 CHI MIA 29 23 a;14 CIN KC 30 20 h;14 IND PHI 27 0 a;14 DEN NYJ 24 22 a;14 DET TEN 31 24 h;14 WSH HOU 22 19 h;14 TB BAL 33 32 a;14 LAC LV 41 18 a;14 SEA NYG 38 10 h;14 SF LAR 27 12 h;14 BUF GB 40 37 a;14 JAX PIT 27 9 h",SCHED="15 SF LAC;15 SEA PHI;15 CHI BUF;15 ATL WSH;15 NO TB;15 MIA GB;15 JAX HOU;15 BAL PIT;15 IND TEN;15 CLE NYG;15 CIN CAR;15 NYJ ARI;15 DAL LAR;15 DEN LV;15 DET MIN;15 NE KC;16 HOU PHI;16 GB CHI;16 BUF DEN;16 LAR SEA;16 CLE BAL;16 NE NYJ;16 WSH MIN;16 CAR PIT;16 LAC MIA;16 TB ATL;16 ARI NO;16 CIN IND;16 TEN LV;16 SF KC;16 JAX DAL;16 NYG DET;17 BAL CIN;17 LAR TB;17 SEA CAR;17 PIT TEN;17 WSH JAX;17 NO ATL;17 BUF MIA;17 MIN NYJ;17 IND CLE;17 DEN NE;17 NYG DAL;17 KC LAC;17 LV ARI;17 DET CHI;17 PHI SF;17 HOU GB;18 LV KC;18 JAX IND;18 PIT BAL;18 DET GB;18 MIA NE;18 LAC DEN;18 PHI NYG;18 DAL WSH;18 SEA LAR;18 TEN HOU;18 CLE CIN;18 SF ARI;18 CHI MIN;18 TB NO;18 NYJ BUF;18 ATL CAR";
let PL=GAMES.split(";").map(l=>{const p=l.split(" "),aw=p[5]==="a";return {wk:+p[0],h:aw?p[2]:p[1],a:aw?p[1]:p[2],hp:aw?+p[4]:+p[3],ap:aw?+p[3]:+p[4],n:p[5]==="n",done:1}});
let FU=SCHED.split(";").map(l=>{const p=l.split(" ");return {wk:+p[0],a:p[1],h:p[2],done:0}}),ALL=PL.concat(FU);
/* Nachgetragene Endstände: Woche Team Punkte Team Punkte */
"15 SF 31 LAC 21;15 SEA 25 PHI 17;15 CHI 28 BUF 34;15 CIN 20 CAR 45;15 MIA 7 GB 28;15 JAX 16 HOU 10;15 CLE 13 NYG 21;15 BAL 13 PIT 13;15 NO 32 TB 20;15 IND 14 TEN 20;15 ATL 22 WSH 21;15 NYJ 35 ARI 14;15 DAL 23 LAR 30;15 DEN 31 LV 30;15 DET 27 MIN 24;15 NE 23 KC 20;16 HOU 17 PHI 13;16 GB 19 CHI 21;16 BUF 24 DEN 20;16 LAR 13 SEA 20;16 CIN 41 IND 23;16 WSH 17 MIN 10".split(";").forEach(l=>{const [w,x,xp,y,yp]=l.split(" "),i=FU.findIndex(g=>g.wk===+w&&[g.h,g.a].sort().join()===[x,y].sort().join());if(i<0)return;const g=FU.splice(i,1)[0];PL.push({...g,hp:+(g.h===x?xp:yp),ap:+(g.a===x?xp:yp),done:1})});ALL=PL.concat(FU);
let selG=null,userWk=0;
const DIVS=[["BUF","MIA","NE","NYJ"],["BAL","CIN","CLE","PIT"],["HOU","IND","JAX","TEN"],["DEN","KC","LAC","LV"],["DAL","NYG","PHI","WSH"],["CHI","DET","GB","MIN"],["ATL","CAR","NO","TB"],["ARI","LAR","SEA","SF"]];
const K=2.4,nm={};teams.forEach(t=>nm[t[1]]=t[0]);const HFA0=1.3;let HFA=HFA0;
let season={},LG=0,ADJ=null,custom={};
let PRIOR=null,KS=3;const DPRI=(()=>{const o={};teams.forEach(t=>o[t[1]]=[(base[t[1]][0]-50)/K,(base[t[1]][1]-50)/K]);return o})();
function curPrior(){return PRIOR||DPRI}
function fitG(rows,maxWk,pri,k,lg){const off={},def={};for(const ab in pri){off[ab]=pri[ab][0];def[ab]=pri[ab][1]}
 const rs=rows.filter(g=>g.wk<=maxWk),by={};for(const g of rs){(by[g.h]??=[]).push(g);(by[g.a]??=[]).push(g)}
 for(let it=0;it<30;it++)for(const ab in off){let no=0,nd=0,dn=0;for(const g of by[ab]||[]){const m=g.h===ab,o=m?g.a:g.h,sc=m?g.hp:g.ap,al=m?g.ap:g.hp;no+=sc-lg+def[o];nd+=lg+off[o]-al;dn++}off[ab]=(no+k*pri[ab][0])/(dn+k);def[ab]=(nd+k*pri[ab][1])/(dn+k)}
 return {off,def}}
function fitAdj(maxWk,o={}){return fitG(PL,maxWk,curPrior(),o.k??(maxWk<4?6:KS),LG)}
function ratingsFor(ab){const x=season[ab],k=6,n=x.n,pp=(x.pf+k*(LG+(base[ab][0]-50)/K))/(n+k),pa=(x.pa+k*(LG-(base[ab][1]-50)/K))/(n+k),pct=(x.w+x.t/2+1.5)/(n+3);let sk=0;for(let i=n-1;i>=0;i--){if(!sk)sk=x.res[i];else if(Math.sign(sk)===x.res[i])sk+=x.res[i];else break}
return [clamp(Math.round(50+ADJ.off[ab]*K),25,85),clamp(Math.round(50+ADJ.def[ab]*K),25,85),clamp(Math.round(50+(base[ab][2]-50)*.6),25,85),clamp(Math.round(50+(pct-.5)*30+clamp(sk,-6,6)*1.2*n/(n+3)),25,85)]}
rebuild();
let slate=[],injuryByTeam={},liveRecords={},lastLoaded="";
const QB0={ATL:2,PHI:2,NE:1,JAX:1,LAR:1},qbS={};teams.forEach(t=>qbS[t[0]]=QB0[t[1]]||0);
const $=id=>document.getElementById(id);
const esc=s=>String(s).replace(/[&<>"]/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;"}[c]));
let lastRun=null;
function show(v){document.querySelectorAll(".view").forEach(e=>e.classList.toggle("on",e.id==="v-"+v));document.querySelectorAll("nav button").forEach(b=>b.setAttribute("aria-selected",b.dataset.v===v));scrollTo({top:0})}
document.querySelectorAll("nav button").forEach(b=>b.onclick=()=>show(b.dataset.v));
function fillSelect(id,sel){$(id).innerHTML=teams.map(t=>`<option value="${t[0]}" ${t[0]===sel?"selected":""}>${t[0]}</option>`).join("")}
fillSelect("home","Detroit Lions");fillSelect("away","Minnesota Vikings");
function controls(){}
["home","away"].forEach(s=>$(s).addEventListener("change",()=>{$("msg").textContent="";selG=null;const o=$(s==="home"?"away":"home");if(o.value===$(s).value)o.value=teams.find(t=>t[0]!==o.value)[0]}));controls("home");controls("away");
$("swap").onclick=()=>{let h=$("home").value;$("home").value=$("away").value;$("away").value=h;controls("home");controls("away")};
function rng(seed){let x=seed>>>0;return ()=>{x+=0x6D2B79F5;let t=x;t=Math.imul(t^t>>>15,t|1);t^=t+Math.imul(t^t>>>7,t|61);return ((t^t>>>14)>>>0)/4294967296}}
function clamp(x,a,b){return Math.max(a,Math.min(b,x))}
function gauss(r){return (r()+r()+r()+r()+r()+r()-3)*1.414}
function seedRng(){return Math.random}
function teamInfo(name){return teams.find(t=>t[0]===name)||[name,""]}
const INJ={DET:[["OL","out"],["RB","questionable"]],MIN:[["LB","out"]],NE:[["TE","out"]],CAR:[["LB","out"]],SF:[["WR","questionable"],["CB","questionable"]],PHI:[["CB","questionable"],["CB","questionable"],["WR","questionable"],["C","questionable"]],CHI:[["TE","questionable"],["OL","questionable"],["DE","questionable"],["S","questionable"],["CB","questionable"]],LAC:[["LB","questionable"],["RB","questionable"]],BUF:[["TE","questionable"]]};
let liveInj=null,adjC={};
const injW=x=>{x=(x||"").toLowerCase();return /out|ir|injured reserve/.test(x)?1:/doubtful/.test(x)?.65:/question/.test(x)?.25:0};
function adj(name){if(adjC[name])return adjC[name];const ab=teamInfo(name)[1];let p=0;for(const x of (liveInj?liveInj[ab]||[]:INJ[ab]||[])){const pos=(x[0]||"").toUpperCase();if(pos==="QB")continue;p+=injW(x[1])*(["WR","RB","TE"].includes(pos)?1.1:["CB","S","LB","DE","DT","DL"].includes(pos)?.8:.35)}p=Math.min(10,p);return adjC[name]=[p*.7+[0,3,8][qbS[name]],p*.45]}
const fmtWk=w=>w<=18?"Woche "+w:"";
function simPlayoffs(){
 const N=5000,cnt={};teams.forEach(t=>cnt[t[1]]={po:0,dv:0,s1:0,cc:0,sb:0});let sample=[];
 function pg(h,a,neu,lg,rnd){HFA=neu?0:HFA0;const g=simGame(nm[h],nm[a],1,Math.random);let hw=g.hs>g.as;if(g.hs===g.as)hw=Math.random()<.5;if(lg)lg.push(`${rnd}: ${a} ${g.as} @ ${h} ${g.hs} → ${hw?h:a}`);return hw?h:a}
 function season1(lg){const R={};for(const ab in season){const x=season[ab];R[ab]={w:x.w+x.t/2,pd:x.pf-x.pa,r:Math.random()}}
  for(const g of FU){HFA=g.n?0:HFA0;const q=simGame(nm[g.h],nm[g.a],1,Math.random);R[g.h].pd+=q.hs-q.as;R[g.a].pd+=q.as-q.hs;if(q.hs>q.as)R[g.h].w++;else if(q.hs<q.as)R[g.a].w++;else{R[g.h].w+=.5;R[g.a].w+=.5}}
  const cmp=(a,b)=>R[b].w-R[a].w||R[b].pd-R[a].pd||R[b].r-R[a].r,ch=[];
  for(let c=0;c<2;c++){const dw=[],rest=[];for(let d=c*4;d<c*4+4;d++){const t=DIVS[d].slice().sort(cmp);dw.push(t[0]);rest.push(...t.slice(1))}
   dw.sort(cmp);rest.sort(cmp);const sd=dw.concat(rest.slice(0,3)),cf=c?"NFC":"AFC";sd.forEach((ab,i)=>{cnt[ab].po++;if(i<4)cnt[ab].dv++;if(i===0)cnt[ab].s1++});
   const wc=[[1,6],[2,5],[3,4]].map(([x,y])=>pg(sd[x],sd[y],0,lg,cf+" Wild Card"));
   const r=[sd[0],...wc].sort((x,y)=>sd.indexOf(x)-sd.indexOf(y)),d1=pg(r[0],r[3],0,lg,cf+" Divisional"),d2=pg(r[1],r[2],0,lg,cf+" Divisional"),f=[d1,d2].sort((x,y)=>sd.indexOf(x)-sd.indexOf(y));
   const w=pg(f[0],f[1],0,lg,cf+" Finale");cnt[w].cc++;ch.push(w)}
  const w=pg(ch[0],ch[1],1,lg,"Super Bowl");cnt[w].sb++;return w}
 const b=$("runPO");b.disabled=true;$("poInfo").textContent="Simuliere "+N.toLocaleString("de-DE")+" Saisons …";
 setTimeout(async()=>{for(let i=0;i<N;i++){season1(null);if(i%100===99){HFA=HFA0;$("poInfo").textContent=`Simuliere … ${Math.round((i+1)/N*100)} %`;await new Promise(r=>setTimeout(r,0))}}HFA=HFA0;
  const rows=teams.map(t=>[t[1],cnt[t[1]]]).sort((x,y)=>y[1].sb-x[1].sb||y[1].po-x[1].po).filter(x=>x[1].po),pc=v=>(v/N*100).toFixed(1).replace(".",",");
  $("poTable").innerHTML=`<table><tr><th>Team</th><th>Bilanz</th><th>Playoffs</th><th>Division</th><th>Seed 1</th><th>Titel</th></tr>${rows.map(([ab,c])=>{const x=season[ab];return `<tr><td>${ab}</td><td>${x.w}-${x.l}${x.t?"-"+x.t:""}</td><td>${pc(c.po)} %</td><td>${pc(c.dv)} %</td><td>${pc(c.s1)} %</td><td><b>${pc(c.sb)} %</b></td></tr>`}).join("")}</table>`;
  
  $("poInfo").textContent=`${N.toLocaleString("de-DE")} Saisons simuliert (offene Spiele, dann Playoffs). Tiebreaker vereinfacht: Siege, dann Punktedifferenz.`;b.disabled=false},30)}
function simGame(home,away,weather,r,inj=true){
 const H=custom[home].slice(),A=custom[away].slice();
 {const x=adj(home),y=adj(away);H[0]-=x[0];H[1]-=x[1];A[0]-=y[0];A[1]-=y[1]}
 const T=[H,A],nm=x=>x?away:home;
 const lam=(O,D,hm)=>Math.max(8,(LG+(O[0]-50)/K-(D[1]-50)/K+(O[3]-50)*.08+(hm?HFA:0))*weather);
 const L=[lam(H,A,true),lam(A,H,false)];
 const score=[0,0],qs=[[0,0],[0,0],[0,0],[0,0]],log=[],stats=[0,1].map(()=>({yards:0,pass:0,rush:0,first:0,turn:0,td:0,fg:0,plays:0,pos:0}));
 const mmss=x=>`${Math.floor(x/60)}:${String(Math.floor(x%60)).padStart(2,"0")}`;
 function drive(s,limit){
  const O=T[s],sc=L[s]/10.5/1.93;
  const pTD=clamp(.22*sc,.04,.5),pFG=clamp(.15*(.6+.4*sc),.05,.26),pTO=clamp(.11/Math.pow(sc,.35),.05,.2),u=r();
  let kind=u<pTD?"td":u<pTD+pFG?"fg":u<pTD+pFG+pTO?"to":"punt",yd,pts=0,txt="";
  yd=kind==="td"?45+Math.round(r()*40):kind==="fg"?28+Math.round(r()*30):kind==="to"?6+Math.round(r()*45):Math.round(r()*28)-2;
  const plays=Math.max(3,Math.round(yd/7.5+1+r()*2));let dur=Math.round(plays*(22+r()*8)+(kind==="punt"?8:0));
  if(dur>limit){if(r()<limit/dur){dur=limit}else{kind="end";dur=limit}}
  const info=`${plays} Plays, ${yd} Yards, ${mmss(dur)}`;
  if(kind==="td"){pts=r()<.94?7:6;txt=`${info} – Touchdown${pts===7?" + PAT":" (PAT verschossen)"}`}
  else if(kind==="fg"){if(r()<clamp(.86+(O[2]-50)*.003,.7,.96)){pts=3;txt=`${info} – Field Goal (${20+Math.round(r()*34)} Yards)`}else{kind="miss";txt=`${info} – Field Goal verfehlt`}}
  else if(kind==="to")txt=`${info} – ${r()<.6?"Interception":"Fumble verloren"}`;
  else if(kind==="punt")txt=`${info} – Punt`;
  else txt="Zeit abgelaufen";
  return {kind,pts,yd:Math.max(0,yd),plays:kind==="end"?0:plays,dur,txt}}
 function apply(s,d,t,q){
  const st=stats[s],ps=clamp(.58+(T[s][0]-50)*.002,.45,.68);
  score[s]+=d.pts;if(q<=4)qs[q-1][s]+=d.pts;else qs[4][s]+=d.pts;
  st.yards+=d.yd;st.pass+=Math.round(d.yd*ps);st.rush+=d.yd-Math.round(d.yd*ps);st.plays+=d.plays;st.first+=Math.round(d.yd/11.5);st.pos+=d.dur/60;
  if(d.kind==="td")st.td++;if(d.pts===3)st.fg++;if(d.kind==="to")st.turn++;
  const clk=q<=4?mmss(900-t%900):mmss(600-t);
  log.push({q,clock:clk,team:nm(s),side:s,txt:d.txt,score:score.slice()})}
 const first=r()<.5?0:1;
 for(let h=0;h<2;h++){let rem=1800,s=h===0?first:1-first;
  while(rem>12){const t=h*1800+1800-rem,d=drive(s,rem);rem-=d.dur;apply(s,d,t,Math.floor(t/900)+1);s=1-s}}
 if(score[0]===score[1]){qs.push([0,0]);let rem=600,s=r()<.5?0:1,k=0;
  while(rem>12){const t=600-rem,d=drive(s,rem);rem-=d.dur;k++;apply(s,d,t,5);
   if(score[0]!==score[1]&&(k>=2||d.pts>=6))break;s=1-s}
  if(score[0]!==score[1])log.push({q:5,clock:"",team:nm(score[0]>score[1]?0:1),side:score[0]>score[1]?0:1,txt:"Overtime: Spiel entschieden",score:score.slice()})}
 return {hs:score[0],as:score[1],log,stats,quarters:qs}
}
function runMonte(home,away,n,weather,r){
 let wins=0,ties=0,sumH=0,sumA=0,bins={};for(let i=0;i<n;i++){let g=simGame(home,away,weather,r,true);if(g.hs>g.as)wins++;else if(g.hs===g.as)ties++;sumH+=g.hs;sumA+=g.as;let b=Math.round((g.hs-g.as)/7)*7;bins[b]=(bins[b]||0)+1}
 let ph=(wins+ties/2)/n;ph=.5+(ph-.5)*.9;ph=applyNN(ph,home,away);return {hp:ph*100,ap:(1-ph)*100,avgH:sumH/n,avgA:sumA/n,bins};
}

function odds(wk,home,away,weather=1){let h=2166136261;for(const c of wk+home+away)h=Math.imul(h^c.charCodeAt(0),16777619);return runMonte(home,away,3000,weather,rng(h))}
const pairGame=(home,away)=>{const h=teamInfo(home)[1],a=teamInfo(away)[1],m=x=>(x.h===h&&x.a===a)||(x.h===a&&x.a===h);return selG&&m(selG)?selG:FU.find(m)||PL.filter(m).pop()};
function simulateOne(){
 let home=$("home").value,away=$("away").value;if(home===away){$("msg").textContent="Bitte zwei unterschiedliche Teams wählen.";show("setup");return}
 $("msg").textContent="";let btn=$("run");btn.disabled=true;
 setTimeout(()=>{let weather=+$("weather").value,r=seedRng(),g=(HFA=pairGame(home,away)?.n?0:HFA0,simGame(home,away,weather,r,true)),n=3000,pm=pairGame(home,away);HFA=pm?.n?0:HFA0;const mc=odds(pm?pm.wk:0,home,away,weather);HFA=HFA0;btn.disabled=false;renderResult(home,away,g,mc,n)},20)}
function renderResult(home,away,g,mc,n){{const ab=id=>teams.find(t=>t[0]===$(id).value)?.[1],h=ab("home"),a=ab("away"),m=x=>(x.h===h&&x.a===a)||(x.h===a&&x.a===h),g=selG&&m(selG)?selG:FU.find(m)||PL.filter(m).pop();$("rtv").innerHTML=g?tvHTML(g):'<div class="tv">📺 Kein Spiel dieser Paarung im Spielplan</div>'}
 $("empty").hidden=true;$("result").hidden=false;$("rhome").textContent=home;$("raway").textContent=away;$("hscore").textContent=g.hs;$("ascore").textContent=g.as;
 $("hpT").textContent=mc.hp.toFixed(1)+" %";$("apT").textContent=mc.ap.toFixed(1)+" %";$("hav").textContent=mc.avgH.toFixed(1);$("aav").textContent=mc.avgA.toFixed(1);
 $("wbar").innerHTML=`<i style="width:${mc.hp}%"></i><b style="width:${mc.ap}%"></b>`;
 let q=g.quarters,lab=q.map((_,i)=>i<4?"Q"+(i+1):"OT");
 $("quarters").innerHTML=`<table><tr><th></th>${lab.map(l=>`<th>${l}</th>`).join("")}<th>Σ</th></tr><tr><td>${esc(teamInfo(home)[1])}</td>${q.map(x=>`<td>${x[0]}</td>`).join("")}<td><b>${g.hs}</b></td></tr><tr><td>${esc(teamInfo(away)[1])}</td>${q.map(x=>`<td>${x[1]}</td>`).join("")}<td><b>${g.as}</b></td></tr></table>`;
 $("playlog").innerHTML=g.log.map(d=>`<div class="ev ${d.side?"a":""} ${/Touchdown|Field Goal|Safety|Overtime/.test(d.txt)?"sc":""}"><small>${d.q>4?"OT":"Q"+d.q} ${d.clock} · ${esc(d.team)} · Stand ${d.score[0]}:${d.score[1]}</small>${esc(d.txt)}</div>`).join("");
 {const id=x=>teams.find(t=>t[0]===x)?.[1],h=id(home),a=id(away),m=x=>(x.h===h&&x.a===a)||(x.h===a&&x.a===h),r=selG&&m(selG)?selG:FU.find(m)||PL.filter(m).pop(),vs=document.querySelector(".board .vs");
 if(r&&r.done){$("hscore").textContent=r.h===h?r.hp:r.ap;$("ascore").textContent=r.h===h?r.ap:r.hp;vs.innerHTML="Echtes Ergebnis<br>Woche "+r.wk+"<br><small>Spielverlauf unten ist simuliert</small>"}else vs.textContent="Simuliert"}
 show("result")}
$("run").onclick=()=>{selG=null;HFA=HFA0;simulateOne()};$("again").onclick=simulateOne;$("edit").onclick=()=>show("setup");$("toSetup").onclick=()=>show("setup");
/* ===== Datenhub, neuronales Netz, Spielvorschau ===== */
function rebuild(){
 season={};teams.forEach(t=>season[t[1]]={n:0,pf:0,pa:0,w:0,l:0,t:0,res:[]});
 PL.forEach(g=>{const H=season[g.h],A=season[g.a],r=Math.sign(g.hp-g.ap);H.n++;A.n++;H.pf+=g.hp;H.pa+=g.ap;A.pf+=g.ap;A.pa+=g.hp;H.res.push(r);A.res.push(-r);if(r>0){H.w++;A.l++}else if(r<0){A.w++;H.l++}else{H.t++;A.t++}});
 let pf=0,n=0;for(const k in season){pf+=season[k].pf;n+=season[k].n}LG=n?pf/n:22;
 ADJ=fitAdj(Math.max(1,...PL.map(g=>g.wk)));custom={};teams.forEach(t=>custom[t[0]]=ratingsFor(t[1]));ALL=PL.concat(FU)}
const ESPN="https://site.api.espn.com/apis/site/v2/sports/football/nfl",CK="nflgamelab_pro_v1";
const SY=(()=>{const d=new Date();return d.getMonth()>=7?d.getFullYear():d.getFullYear()-1})();
let predLog={},lastSyncMs=0,syncing=false;
try{const c=JSON.parse(localStorage.getItem(CK)||"null");if(c)predLog=c.predLog||{}}catch(e){}
function persist(){try{localStorage.setItem(CK,JSON.stringify({predLog}))}catch(e){}}
function parseBoard(d,wk){const out=[];for(const ev of d.events||[]){const c=ev.competitions?.[0],cs=c?.competitors||[],H=cs.find(x=>x.homeAway==="home"),A=cs.find(x=>x.homeAway==="away");if(!H||!A)continue;const h=ABM[H.team?.abbreviation]||H.team?.abbreviation,a=ABM[A.team?.abbreviation]||A.team?.abbreviation;if(!nm[h]||!nm[a])continue;
 const done=!!(ev.status?.type?.completed||c.status?.type?.completed);out.push({wk:+(ev.week?.number||wk),h,a,hp:+(H.score||0),ap:+(A.score||0),n:!!c.neutralSite,done:done?1:0,live:(ev.status||c.status)?.type?.state==="in",date:ev.date})}return out}
async function syncData(){
 const parts=await Promise.all(Array.from({length:18},(_,i)=>fetch(`${ESPN}/scoreboard?dates=${SY}&seasontype=2&week=${i+1}`,{cache:"no-store"}).then(r=>{if(!r.ok)throw Error("HTTP "+r.status);return r.json()}).then(d=>parseBoard(d,i+1))));
 const rows=parts.flat();if(rows.length<200)throw Error("unvollständige Antwort ("+rows.length+" Spiele)");
 const fin=rows.filter(g=>g.done),open=rows.filter(g=>!g.done);if(fin.length<PL.length)throw Error("weniger Ergebnisse als bereits bekannt");
 const added=fin.filter(g=>!PL.some(p=>p.wk===g.wk&&p.h===g.h&&p.a===g.a)).length;
 PL=fin;FU=open.map(g=>({wk:g.wk,h:g.h,a:g.a,n:g.n,done:0,live:g.live,hp:g.hp,ap:g.ap,date:g.date}));return {added}}
async function loadInj(){const r=await fetch(ESPN+"/injuries",{cache:"no-store"});if(!r.ok)throw Error("HTTP "+r.status);const d=await r.json(),m={};
 (d.injuries||[]).forEach(t=>{const tm=teams.find(x=>x[0]===t.displayName);if(tm)m[tm[1]]=(t.injuries||[]).map(i=>[i.athlete?.position?.abbreviation||"",i.status||i.type?.description||""])});
 if(Object.keys(m).length<16)throw Error("zu wenige Teams");liveInj=m;
 teams.forEach(t=>{qbS[t[0]]=0;const q=(m[t[1]]||[]).find(x=>x[0]==="QB"&&injW(x[1])>=.65);if(q)qbS[t[0]]=injW(q[1])===1?2:1});adjC={}}
async function syncAll(manual){
 if(syncing)return;syncing=true;const b=$("loadLive"),st=$("dataStatus");b.disabled=true;if(manual)st.textContent="Lade Ergebnisse, Spielplan und Verletzungen von ESPN …";
 const msg=[];let ok=0,added=0;
 try{const r=await syncData();added=r.added;ok++;msg.push(`Ergebnisse: ${PL.length} gespielt, ${FU.length} offen${added?`, ${added} neu`:""}`)}catch(e){msg.push(`Ergebnisse: Abruf nicht möglich (${e.message}), eingebauter Stand 27.12.2026`)}
 try{await loadInj();ok++;msg.push("Verletzungen: live")}catch(e){msg.push(`Verletzungen: eingebauter Stand 16.12.2026 (${e.message})`)}
 if(ok){lastSyncMs=Date.now()}
 if(added||manual){const wkSel=+$("wk").value;rebuild();await trainNN();["home","away"].forEach(controls);setWeekOptions(userWk);predictWeek();renderNN()}
 else if(ok){adjC={};predictWeek()}
 st.textContent=ok?msg.join(" · ")+` · Stand ${new Date(lastSyncMs).toLocaleTimeString("de-DE",{hour:"2-digit",minute:"2-digit"})} Uhr`:"Keine Verbindung zu ESPN. Gezeigt wird der eingebaute Stand (27.12.2026).";
 persist();b.disabled=false;syncing=false}
function curWeek(){const o=FU.filter(g=>!g.done).map(g=>g.wk);return o.length?Math.min(...o):18}
function setWeekOptions(sel){const c=curWeek();sel=sel||c;$("wk").innerHTML=Array.from({length:18},(_,i)=>`<option value="${i+1}" ${i+1===sel?"selected":""}>Woche ${i+1}${i+1<c?" (gespielt)":i+1===c?" (aktuell)":""}</option>`).join("")}
/* --- Neuronales Netz: lernt aus echten Ergebnissen, wie die Simulation zu korrigieren ist --- */
const NH=6,NI=7;let NN={W1:[],b1:[],w2:[],b2:0,on:false,n:0,ev:null,hist:null};
const sg=z=>1/(1+Math.exp(-z)),logit=p=>Math.log(p/(1-p));
const HK="nflgamelab_hist_v1",ABM={OAK:"LV",SD:"LAC",STL:"LAR",WAS:"WSH",JAC:"JAX",LA:"LAR"};
let HIST={},histBusy=false;try{HIST=JSON.parse(localStorage.getItem(HK)||"{}")}catch(e){}
const enc=rows=>rows.map(g=>[g.wk,g.h,g.a,g.hp,g.ap,g.n?1:0].join(",")).join(";"),dec=t=>t.split(";").map(l=>{const q=l.split(",");return {wk:+q[0],h:q[1],a:q[2],hp:+q[3],ap:+q[4],n:q[5]==="1"}});
function featRaw(H,A,neu,lg,wf){const lam=(O,D,hm)=>lg+(O[0]-50)/K-(D[1]-50)/K+(O[3]-50)*.08+(hm&&!neu?HFA0:0),mH=lam(H,A,1),mA=lam(A,H,0),mg=mH-mA;
 return {x:[(H[0]-A[0])/20,(H[1]-A[1])/20,(H[3]-A[3])/25,mg/10,(mH+mA-2*lg)/10,neu?1:0,wf],z0:logit(.5+(sg(1.702*mg/13.2)-.5)*.9)}}
function formAt(rows){const st={};teams.forEach(t=>st[t[1]]={n:0,w:0,t:0,res:[]});rows.forEach(g=>{const A=st[g.h],B=st[g.a];if(!A||!B)return;const r=Math.sign(g.hp-g.ap);A.n++;B.n++;A.res.push(r);B.res.push(-r);if(r>0)A.w++;else if(r<0)B.w++;else{A.t++;B.t++}});
 const o={};for(const ab in st){const x=st[ab],n=x.n,pct=(x.w+x.t/2+1.5)/(n+3);let sk=0;for(let i=n-1;i>=0;i--){if(!sk)sk=x.res[i];else if(Math.sign(sk)===x.res[i])sk+=x.res[i];else break}o[ab]=(pct-.5)*30+clamp(sk,-6,6)*1.2*n/(n+3)}return o}
function ratingsAt(w){const keep=LG;let tp=0,tg=0;PL.forEach(g=>{if(g.wk<w){tp+=g.hp+g.ap;tg+=2}});LG=(tp+23*40)/(tg+40);const f=fitAdj(w-1),F=formAt(PL.filter(g=>g.wk<w)),out={lg:LG};
 for(const ab in F)out[ab]=[clamp(Math.round(50+f.off[ab]*K),25,85),clamp(Math.round(50+f.def[ab]*K),25,85),50,clamp(Math.round(50+F[ab]),25,85)];LG=keep;return out}
/* Walk-forward-Stichproben einer Saison: Stärken nur aus den Wochen davor */
function seasonSamples(games,pri,k0){const maxW=Math.max(...games.map(g=>g.wk)),S=[];
 for(let w=2;w<=maxW;w++){const gs=games.filter(g=>g.wk===w);if(!gs.length)continue;const prev=games.filter(g=>g.wk<w);let tp=0;prev.forEach(g=>tp+=g.hp+g.ap);const lg=(tp+23*40)/(prev.length*2+40),f=fitG(games,w-1,pri,w<4?6:k0,lg),F=formAt(prev);
  const R=x=>[clamp(Math.round(50+f.off[x]*K),25,85),clamp(Math.round(50+f.def[x]*K),25,85),50,clamp(Math.round(50+F[x]),25,85)];
  for(const g of gs){if(!f.off[g.h]||!f.off[g.a]&&f.off[g.a]!==0)continue;const q=featRaw(R(g.h),R(g.a),g.n,lg,(w-1)/17);S.push({x:q.x,z0:q.z0,y:g.hp===g.ap?.5:g.hp>g.ap?1:0,w})}}
 return S}
const zeroPri=()=>{const o={};teams.forEach(t=>o[t[1]]=[0,0]);return o};
function histSeasons(){return Object.keys(HIST).map(Number).filter(y=>y<SY&&HIST[y]).sort((a,b)=>a-b).map(y=>({y,g:dec(HIST[y]).filter(g=>nm[g.h]&&nm[g.a])}))}
function chain(seas,k0,preg){let pri=null;const S=[];for(const s of seas){const p0=pri||zeroPri();seasonSamples(s.g,p0,k0).forEach(x=>{x.y0=s.y;S.push(x)});
  let tp=0;s.g.forEach(g=>tp+=g.hp+g.ap);const f=fitG(s.g,99,p0,k0,tp/(2*s.g.length));pri={};for(const ab in f.off)pri[ab]=[f.off[ab]*preg,f.def[ab]*preg]}return {S,pri}}
const brierBase=S=>S.reduce((a,s)=>a+(sg(s.z0)-s.y)**2,0)/S.length;
function calibrate(seas){const key=seas.map(s=>s.y+":"+s.g.length).join("|");try{const c=JSON.parse(localStorage.getItem(HK+"_cal")||"null");if(c&&c.key===key)return c}catch(e){}
 let best={b:9};const tr=(k,pg)=>{const b=brierBase(chain(seas,k,pg).S);if(b<best.b)best={b,k,preg:pg}};for(const k of [2,4,8])tr(k,.5);tr(best.k,.3);tr(best.k,.7);
 const out={key,k:best.k,preg:best.preg,b:best.b};try{localStorage.setItem(HK+"_cal",JSON.stringify(out))}catch(e){}return out}
function nnInit(){const r=rng(12345);NN.W1=Array.from({length:NH},()=>Array.from({length:NI},()=>(r()-.5)*.4));NN.b1=Array(NH).fill(0);NN.w2=Array(NH).fill(0);NN.b2=0}
function nnFwd(x){const h=NN.W1.map((w,j)=>Math.tanh(w.reduce((s,v,i)=>s+v*x[i],NN.b1[j])));return {h,d:h.reduce((s,v,j)=>s+v*NN.w2[j],NN.b2)}}
function nnFit(D,ep){nnInit();const lr=D.length>1000?.012:.03,l2=.01,r=rng(7),ix=D.map((_,i)=>i);
 for(let e=0;e<ep;e++){for(let i=ix.length-1;i>0;i--){const j=Math.floor(r()*(i+1));[ix[i],ix[j]]=[ix[j],ix[i]]}
  for(const q of ix){const s=D[q],{h,d}=nnFwd(s.x),g=sg(s.z0+d)-s.y;for(let j=0;j<NH;j++){const gh=g*NN.w2[j]*(1-h[j]*h[j]);NN.w2[j]-=lr*(g*h[j]+l2*NN.w2[j]);for(let i=0;i<NI;i++)NN.W1[j][i]-=lr*(gh*s.x[i]+l2*NN.W1[j][i]);NN.b1[j]-=lr*gh}NN.b2-=lr*g}}}
async function trainNN(){const yl=()=>new Promise(r=>setTimeout(r,0)),seas=histSeasons();let TSh=[];
 if(seas.length>=3){await yl();const c=calibrate(seas),r=chain(seas,c.k,c.preg);KS=c.k;TSh=r.S;PRIOR=r.pri;NN.hist={seasons:seas.length,games:seas.reduce((n,x)=>n+x.g.length,0),k:c.k,preg:c.preg}}else{PRIOR=null;KS=3;NN.hist=null}
 rebuild();await yl();const TSc=seasonSamples(PL,curPrior(),KS);NN.n=TSh.length+TSc.length;NN.on=false;NN.ev=null;if(NN.n<60){nnInit();return}
 const br=(D,f)=>D.reduce((a,s)=>a+(sg(s.z0+(f?clamp(nnFwd(s.x).d,-.6,.6):0))-s.y)**2,0)/D.length,ev={};
 if(seas.length>=4){const ly=seas.slice(-2).map(x=>x.y),tr=TSh.filter(s=>!ly.includes(s.y0)),te=TSh.filter(s=>ly.includes(s.y0));nnFit(tr,60);await yl();ev.A={n:te.length,b0:br(te,0),b1:br(te,1)};
  nnFit(TSh,60);await yl();const t2=TSc.filter(s=>s.w>=4);if(t2.length>=40)ev.B={n:t2.length,b0:br(t2,0),b1:br(t2,1)}}
 else{const tr=TSc.filter(s=>s.w<8),te=TSc.filter(s=>s.w>=8);if(tr.length>=40&&te.length>=40){nnFit(tr,100);ev.A={n:te.length,b0:br(te,0),b1:br(te,1)}}}
 nnFit(TSh.concat(TSc),seas.length>=3?60:100);NN.ev=ev;NN.on=!!(ev.A&&ev.A.b1<ev.A.b0-.001&&(!ev.B||ev.B.b1<ev.B.b0+.002))}
async function loadHistory(force){if(histBusy)return;histBusy=true;const st={textContent:""},b={};b.disabled=true;const years=Array.from({length:10},(_,i)=>SY-10+i);let fail=0;
 for(const y of years){if(!force&&HIST[y]&&HIST[y].split(";").length>=240)continue;st.textContent=`Historie: lade Saison ${y} …`;
  try{const parts=await Promise.all(Array.from({length:18},(_,i)=>fetch(`${ESPN}/scoreboard?dates=${y}&seasontype=2&week=${i+1}`,{cache:"no-store"}).then(r=>{if(!r.ok)throw Error("HTTP "+r.status);return r.json()}).then(d=>parseBoard(d,i+1))));
   const fin=parts.flat().filter(g=>g.done&&g.hp+g.ap>0);if(fin.length<240)throw Error(fin.length+" Spiele");HIST[y]=enc(fin);try{localStorage.setItem(HK,JSON.stringify(HIST))}catch(e){}}
  catch(e){fail++;st.textContent=`Historie: Saison ${y} nicht ladbar (${e.message})`;await new Promise(r=>setTimeout(r,300))}}
 const have=years.filter(y=>HIST[y]);st.textContent=have.length?`Historie: ${have.length} von 10 Saisons im Lernspeicher (${have.reduce((n,y)=>n+HIST[y].split(";").length,0)} Spiele)${fail?`, ${fail} nicht ladbar`:""}.`:"Historie nicht verfügbar. Live-Abrufe funktionieren nur, wenn die Datei lokal im Browser geöffnet ist.";
 if(have.length){st.textContent+=" Trainiere Lernmodell …";await trainNN();["home","away"].forEach(controls);renderNN();predictWeek();st.textContent=st.textContent.replace(" Trainiere Lernmodell …","")}
 b.disabled=false;histBusy=false}
function applyNN(ph,home,away){if(!NN.on)return ph;const H=custom[home].slice(),A=custom[away].slice(),x=adj(home),y=adj(away);H[0]-=x[0];H[1]-=x[1];A[0]-=y[0];A[1]-=y[1];
 const f=featRaw(H,A,HFA===0,LG,(curWeek()-1)/17);return sg(logit(clamp(ph,.02,.98))+clamp(nnFwd(f.x).d,-.6,.6))}
function renderNN(){}
/* --- Übertragung in Deutschland (Stand 27.12.2026) --- */
const TVFIX={};const tvKey=(w,a,h)=>w+"-"+[a,h].sort().join("-");
"1 SF LAR N;12 GB LAR N;12 DEN PIT P;12 KC BUF R,S;16 HOU PHI R,+,S;16 GB CHI N;16 BUF DEN N;16 LAR SEA G;16 CAR PIT R;16 NE NYJ +;16 CLE BAL S;16 SF KC R;16 JAX DAL R,S;16 NYG DET R,S;17 BAL CIN R;17 HOU GB R".split(";").forEach(l=>{const [w,a,h,c]=l.split(" ");TVFIX[tvKey(w,a,h)]=c.split(",")});
const TVN={R:["RTL","rtl"],"+":["RTL+","rtlp"],N:["Netflix","nfx"],P:["Prime Video","prm"]};
/* Feste Regel ohne Eintrag: Nachtspiele (Fr/Mo/Di früh) und Europa-Spiele laufen bei RTL */
function tvCodes(g){const c=TVFIX[tvKey(g.wk,g.a,g.h)];if(c)return {c};if(!g.date)return null;
 const p=Object.fromEntries(new Intl.DateTimeFormat("en-US",{timeZone:"Europe/Berlin",weekday:"short",hour:"2-digit",hourCycle:"h23"}).formatToParts(new Date(g.date)).map(x=>[x.type,x.value])),hr=+p.hour;
 if((["Fri","Mon","Tue"].includes(p.weekday)&&hr<6)||(g.n&&p.weekday==="Sun"&&hr>=14&&hr<18))return {c:["R"],rule:1};return null}
const tvBig=g=>!!tvCodes(g)?.c.some(k=>TVN[k]);
function tvHTML(g){const t=tvCodes(g);if(!t)return `<div class="tv">📺 ${g.done?"NFL Game Pass (DAZN)":"Sender noch offen, sicher im NFL Game Pass (DAZN)"}</div>`;
 if(t.c[0]==="G")return '<div class="tv">📺 Nur NFL Game Pass (DAZN)</div>';
 return `<div class="tv">📺 ${t.c.map(k=>TVN[k]?`<b class="${TVN[k][1]}">${TVN[k][0]}</b>`:"Sky").join(" ")}${t.rule?" (laut RTL-Regel)":""}</div>`}
/* --- Spielvorschau --- */
function predictWeek(){const w=+$("wk").value,gs=ALL.filter(g=>g.wk===w);let hit=0,dn=0;const items=[];
 gs.forEach((g,i)=>{HFA=g.n?0:HFA0;const m=odds(g.wk,nm[g.h],nm[g.a]),p=m.hp/100,k=w+"-"+g.h+"-"+g.a;if(!g.done&&!g.live&&!(g.date&&Date.parse(g.date)<=Date.now())&&!(k in predLog))predLog[k]=+p.toFixed(3);
  const H=custom[nm[g.h]],A=custom[nm[g.a]],q=x=>clamp(((x[0]+x[1])/2-45)/25,0,1),close=1-Math.abs(2*p-1),qual=(q(H)+q(A))/2,show=clamp((m.avgH+m.avgA-LG*2+14)/28,0,1),watch=Math.round(100*(.45*close+.4*qual+.15*show));
  let ok="";if(g.done&&g.hp!==g.ap&&k in predLog){dn++;const o=(predLog[k]>=.5)===(g.hp>g.ap);hit+=o;ok=o?"✓ richtig":"✗ falsch"}items.push({g,i,m,p,watch,ok,close,qual})});
 HFA=HFA0;const at=x=>x.g.date?Date.parse(x.g.date):x.i;items.sort((a,b)=>a.g.done-b.g.done||at(a)-at(b));
 const when=g=>g.date?new Date(g.date).toLocaleString("de-DE",{weekday:"short",day:"2-digit",month:"2-digit",hour:"2-digit",minute:"2-digit"}):"";
 $("slateList").innerHTML=items.map((x,j)=>{const g=x.g,fav=x.p>=.5?g.h:g.a,fp=Math.max(x.p,1-x.p)*100,bd=[];
  if(fp>=75)bd.push(`<span class="bd g">Klarer Favorit: ${fav} ${fp.toFixed(0)} %</span>`);if(x.close>.85)bd.push('<span class="bd">Enges Duell</span>');if(x.close>.6&&x.qual>.6)bd.push('<span class="bd g">Topspiel</span>');
  return `<div class="card${tvBig(g)?" hl":""}"><small>${g.done?"Beendet":g.live?"Live":(when(g)||"Noch nicht gespielt")}</small><div class="m">${g.a} @ ${g.h}</div>${tvHTML(g)}<div class="avg"><span>${g.done?"Endergebnis":g.live?"🔴 Läuft gerade":"Ø Ergebnis der Simulation"}</span><strong><i>${g.a}</i><b class="a">${g.done||g.live?g.ap:x.m.avgA.toFixed(0)}</b>:<b class="h">${g.done||g.live?g.hp:x.m.avgH.toFixed(0)}</b><i>${g.h}</i></strong></div>${g.done?(x.ok?`<small>Prognose-Tipp: ${x.ok}</small>`:""):`<div class="field" style="height:12px"><i style="width:${x.m.hp}%"></i><b style="width:${x.m.ap}%"></b></div><small>${g.h} ${x.m.hp.toFixed(0)} % · ${g.a} ${x.m.ap.toFixed(0)} % ${x.ok}</small><div>${bd.join("")}</div>`}<button class="sec" data-i="${j}">Detailliert simulieren</button></div>`}).join("");
 $("wkInfo").textContent=dn?`Vor Spielbeginn gespeicherte Tipps: ${hit} von ${dn} richtig.`:"";
 $("slateList").querySelectorAll("button").forEach(b=>b.onclick=()=>{const g=items[+b.dataset.i].g;selG=g;$("home").value=nm[g.h];$("away").value=nm[g.a];controls("home");controls("away");HFA=g.n?0:HFA0;simulateOne()});
 persist();renderNN()}
$("wk").onchange=()=>{userWk=+$("wk").value;predictWeek()};$("loadLive").onclick=()=>syncAll(true);document.querySelectorAll("nav button").forEach(b=>b.addEventListener("click",()=>{if(b.dataset.v==="slate")predictWeek()}));$("runPO").onclick=simPlayoffs;
setInterval(()=>{if(!document.hidden&&Date.now()-lastSyncMs>(FU.some(g=>g.live)?110000:290000))syncAll(false)},60000);
document.addEventListener("visibilitychange",()=>{if(!document.hidden&&Date.now()-lastSyncMs>300000)syncAll(false)});
(async()=>{setWeekOptions();predictWeek();await trainNN();setWeekOptions(userWk);predictWeek();renderNN();await syncAll(false);loadHistory(false)})();
</script><script>
(()=>{const R=[["X","WR links"],["Z","WR rechts"],["S","Slot"],["TE","Tight End"],["RB","Running Back"]];
const rnd=(a,b)=>a+Math.random()*(b-a),pick=a=>a[Math.random()*a.length|0],ab=n=>teamInfo(n)[1];
/* Routen: [Tiefe, nach innen] in Yards */
const RT={go:[[40,0]],seam:[[32,1]],slant:[[2,0],[9,7]],out:[[7,0],[7,-6]],curl:[[12,0],[10,1]],hitch:[[6,0],[5,0]],dig:[[13,0],[13,11]],post:[[13,0],[32,10]],corner:[[12,0],[25,-8]],drag:[[3,1],[5,15]],cross:[[5,2],[14,17]],flat:[[0,-3],[3,-9]],wheel:[[1,-9],[28,-11]],come:[[17,0],[14,-3]],scr:[[-3,-1],[-2,-3]],blk:[[-1,0]]};
/* Pässe: Name, Kategorie, Routen X Z S TE RB. Läufe: Name, Kategorie, Lücke x, [Mittel, Streuung], Verzögerung, Ballträger */
const O={iz:["Inside Zone","Lauf",.8,[4.2,3],0],oz:["Outside Zone","Lauf",8,[4.4,4],.1],pow:["Power","Lauf",3.5,[4,2.6],.1],ctr:["Counter","Lauf",-6,[4.4,4.5],.35],draw:["Draw","Lauf",-.5,[4.6,4.2],.6],toss:["Toss außen","Lauf",15,[4.5,6],0],jet:["Jet Sweep","Lauf",15,[5,5.5],0,"S"],dive:["Dive","Lauf",0,[3.6,2.2],0],duo:["Duo","Lauf",2,[4,2.8],.1],trap:["Trap","Lauf",-2.5,[4.3,3.8],.2],str:["Stretch","Lauf",11,[4.3,4.6],.1],swl:["Sweep links","Lauf",-15,[4.5,6],.1],rev:["Reverse","Lauf",-14,[5.5,7.5],.5,"Z"],qbd:["QB Draw","Lauf",1,[4.4,4],.5,"QB"],qbk:["QB Keeper","Lauf",10,[4.8,4.5],.3,"QB"],
stick:["Stick","Kurz","go slant hitch out flat"],spc:["Spacing","Kurz","curl hitch drag hitch flat"],snag:["Snag","Kurz","corner slant flat hitch flat"],texas:["Texas","Kurz","go go out curl slant"],dslt:["Double Slant Flat","Kurz","slant slant flat flat blk"],
smash:["Smash","Mittel","hitch corner corner drag flat"],lvl:["Levels","Mittel","dig go drag seam flat"],ycr:["Y-Cross","Mittel","go curl out cross flat"],shal:["Shallow Cross","Mittel","drag dig go seam flat"],spot:["PA Crossers","Mittel","cross cross post blk flat",1],
mills:["Mills","Tief","post dig drag blk blk"],yank:["PA Yankee","Tief","post cross blk blk flat",1],sail:["Sail","Tief","go post corner drag flat"],scis:["Scissors","Tief","post go corner blk flat"],dgo:["Double Go","Tief","go go drag flat blk"],
snk:["QB Sneak","Lauf",0,[1.4,.8],0,"QB"],
sl:["Slants","Kurz","slant slant slant flat blk"],qo:["Quick Outs","Kurz","out out slant hitch flat"],stk:["Sticks","Kurz","hitch hitch out curl flat"],mesh:["Mesh","Kurz","go corner drag drag flat"],scrn:["RB Screen","Kurz","go go go blk scr"],wrs:["WR Screen","Kurz","scr blk blk blk blk"],
cur:["Curls","Mittel","curl curl out seam flat"],drv:["Drive","Mittel","dig post drag curl flat"],dag:["Dagger","Mittel","go dig seam flat blk"],fld:["Flood","Mittel","post go corner flat blk"],boot:["PA Bootleg","Mittel","cross corner drag flat blk",1],come:["Comeback","Mittel","come come seam hitch blk"],
vert:["Four Verticals","Tief","go go seam seam flat"],pc:["Post-Corner","Tief","post corner drag blk blk"],wh:["Wheel","Tief","post go slant drag wheel"],pad:["PA Deep Post","Tief","post go cross blk blk",1],bomb:["Hail Mary","Tief","go go go go blk"],
fg:["Field Goal","Spezial"],punt:["Punt","Spezial"],kneel:["Abknien","Spezial"],spike:["Spike","Spezial"]};
const isRun=k=>Array.isArray(O[k][3]),isPass=k=>typeof O[k][2]==="string";
/* Verteidigung: Name, Kategorie, Bonus Angriff kurz/mittel/tief, Lauf-Yards, Sack, INT, Blitzer, tiefe Safetys, Mann */
const Dd={c1:["Cover 1","Mann",0,-.02,.03,0,0,0,0,1,1],press:["Press Man","Mann",-.09,-.02,.09,0,.01,.005,0,1,1],man2:["2-Man Under","Mann",-.08,-.08,-.07,1.3,0,.005,0,2,1],
c2:["Cover 2","Zone",-.04,-.05,.02,.4,-.01,.005,0,2,0],tam:["Tampa 2","Zone",0,-.08,-.05,.6,-.01,.01,0,2,0],c3:["Cover 3","Zone",.07,-.02,-.08,-.3,0,0,0,1,0],c4:["Quarters","Zone",.1,-.01,-.15,.5,-.01,.005,0,2,0],prev:["Prevent","Zone",.17,.08,-.22,2.8,-.04,.005,0,3,0],
c1rob:["Cover 1 Robber","Mann",.01,-.06,.04,0,0,.008,0,1,1],brk:["Press Robber","Mann",-.07,-.07,.08,0,.01,.01,0,1,1],
c6:["Cover 6","Zone",.02,-.04,-.1,.4,-.01,.005,0,2,0],c3cl:["Cover 3 Cloud","Zone",.02,-.03,-.06,-.1,0,.005,0,1,0],sink:["Cover 2 Sink","Zone",.08,-.08,-.06,1,-.01,.01,0,2,0],drop8:["Drop 8","Zone",.08,-.06,-.18,2,-.05,.01,-1,3,0],
fire:["Fire Zone","Blitz",.06,.03,.03,-.5,.08,.012,1,1,0],safb:["Safety Blitz","Blitz",.06,.04,.07,-.7,.09,.005,1,1,1],edge:["Edge Blitz","Blitz",.05,.03,.04,-.3,.11,.005,1,1,0],over:["Overload Blitz","Blitz",.09,.05,.07,-.8,.12,.008,2,1,0],
bear:["Bear Front","Lauf",.06,.07,.06,-1.9,.04,0,1,1,1],f46:["46 Defense","Lauf",.07,.08,.08,-1.8,.05,0,1,1,1],
c0:["Cover 0 Blitz","Blitz",.04,.04,.14,-.6,.15,.01,2,0,1],nick:["Nickel Blitz","Blitz",.06,.03,.05,-.4,.10,0,1,1,1],zbl:["Zone Blitz","Blitz",.08,.04,0,-.6,.08,.015,2,1,0],agap:["A-Gap Blitz","Blitz",.08,.05,.05,-1,.12,.005,2,1,1],
box:["8 Mann Box","Lauf",.08,.09,.06,-1.6,0,0,0,1,1],rblz:["Run Blitz","Lauf",.12,.13,.11,-2.1,.05,-.005,2,1,1],gl:["Goal Line","Lauf",.1,.14,.16,-2.4,.02,-.005,1,0,1]};
const PN=Object.fromEntries(Object.entries(O).map(([k,v])=>[k,v[0]])),DN=Object.fromEntries(Object.entries(Dd).map(([k,v])=>[k,v[0]]));
const SP={X:[-15,-.5],Z:[15,-.5],S:[-10,-1],TE:[6,-.8],RB:[2,-6]},IDS=Object.keys(SP);
const way=(play,k)=>{const [x,z]=SP[k],i=x<0?1:-1,n=O[play][2].split(" ")[IDS.indexOf(k)];return {n,p:[[x,z],...RT[n].map(([d,in_])=>[x+in_*i,z+d+(k==="RB"&&n!=="scr"&&n!=="blk"?6:0)])]}};
/* Punkt bei Anteil u (0..1) der Route */
function along(p,u){const L=p.slice(1).map((q,i)=>Math.hypot(q[0]-p[i][0],q[1]-p[i][1]));let d=Math.min(1,Math.max(0,u))*L.reduce((a,b)=>a+b,0);for(let i=0;i<L.length;i++){if(d<=L[i]||i===L.length-1){const k=L[i]?d/L[i]:0;return [p[i][0]+(p[i+1][0]-p[i][0])*k,p[i][1]+(p[i+1][1]-p[i][1])*k]}d-=L[i]}}
let G,anim=null,raf=0;
["gMe","gOp"].forEach((id,i)=>fillSelect(id,i?"Kansas City Chiefs":"Detroit Lions"));
$("gPlay").innerHTML=Object.keys(O).map(k=>`<option value="${k}">`).join("");$("gDef").innerHTML=Object.keys(Dd).map(k=>`<option value="${k}">`).join("");$("gPlay").value="sl";$("gDef").value="c1";
$("gTgt").innerHTML='<option value="">Automatisch</option>'+R.map(r=>`<option value="${r[0]}">${r[1]}</option>`).join("");
$("gDbl").innerHTML='<option value="">Niemanden</option>'+R.map(r=>`<option value="${r[0]}">${r[1]}</option>`).join("");
function runRes(off,def,play,tgt,call,dbl){const e=(custom[off][0]-custom[def][1])/100,o=O[play],d=Dd[call];
 if(play==="kneel")return {type:"run",yards:-1,rec:"QB"};if(play==="spike")return {type:"inc",yards:0,rec:"X",air:0};
 if(isRun(play)){const [m,sd]=o[3],rec=o[5]||"RB",sn=play==="snk";let y=m+(rnd(-1,1)+rnd(-1,1))*sd+e*5+d[5]*(sn?.25:play==="draw"?-.5:1)+(dbl?.6:0);
  if(!sn&&Math.random()<.08+Math.max(0,-d[5])*.05)y=-rnd(0,4);else if(!sn&&Math.random()<(d[8]?.07:.035))y+=rnd(10,45);
  return {type:Math.random()<.011?"fumble":"run",yards:Math.round(y),rec,out:Math.abs(o[2])>9&&Math.random()<.3}}
 let open=IDS.filter(k=>!["blk"].includes(way(play,k).n));if(play==="scrn")open=["RB"];if(play==="wrs")open=["X"];
 let rec=tgt&&open.includes(tgt)?tgt:pick(open);if(!tgt&&rec===dbl)rec=pick(open);
 const w=way(play,rec),scr=w.n==="scr",[cx,cz_]=along(w.p,["go","seam","wheel"].includes(w.n)?rnd(.5,.95):1),air=Math.round(cz_),tt={Kurz:1,Mittel:1.6,Tief:2.3}[o[1]]+(o[3]?.4:0);
 const base={rec,air,tx:cx,tt};
 if(Math.random()<Math.max(.005,.02+(tt-1)*.035+(scr?d[6]*-.4:d[6])-e*.08))return {...base,type:"sack",yards:-Math.round(rnd(3,10))};
 if(!scr&&Math.random()<(d[10]?.06:.025))return {...base,type:"scramble",yards:Math.round(rnd(1,13))};
 const b=air<8?d[2]:air<18?d[3]:d[4];let c=(scr?.84:.77-Math.max(0,air)*.0115)+e*.6+(scr?(d[8]?.08:0):b)+(o[3]?(d[1]==="Lauf"?.08:.03):0),it=(scr?.004:.01+air*.0014)+d[7]-e*.03;
 if(play==="bomb"){c-=.12;it+=.06}if(dbl===rec){c-=.22;it+=.03}else if(dbl)c+=.04;
 const r=Math.random();if(r<it)return {...base,type:"int",yards:air};if(r>c)return {...base,type:"inc",yards:0};
 let yac=scr?rnd(-3,11)+(d[8]?3:0)-(call==="press"?2:0):rnd(0,d[9]===3?8:5);if(Math.random()<(dbl===rec?.02:.07))yac+=rnd(10,35);
 return {...base,type:"complete",yards:(scr?0:air)+Math.round(yac),out:Math.abs(cx)>10&&Math.random()<.35}}
const cv=$("gCv"),c=cv.getContext("2d");let cz=0;cv.width=1440;cv.height=960;c.setTransform(2,0,0,2,0,0);
function P(x,y,z){const d=z-cz+CAM[cam][0],h=y-CAM[cam][1],depth=d*.894-h*.447,up=h*.894+d*.447,f=CAM[cam][2]/Math.max(depth,2);return [360+x*f,190-up*f,f]}
function quad(x0,x1,z0,z1,col){const a=Math.max(z0,cz-12),b=Math.max(z1,cz-12);if(b<=a)return;c.fillStyle=col;c.beginPath();[[x0,a],[x1,a],[x1,b],[x0,b]].forEach((p,i)=>{const q=P(p[0],0,p[1]);i?c.lineTo(q[0],q[1]):c.moveTo(q[0],q[1])});c.fill()}
const line3=(a,b,col,w)=>{const p=P(...a),q=P(...b);c.strokeStyle=col;c.lineWidth=Math.max(1,w*p[2]);c.beginPath();c.moveTo(p[0],p[1]);c.lineTo(q[0],q[1]);c.stroke()};
const ell=(x,y,rx,ry,col)=>{c.fillStyle=col;c.beginPath();c.ellipse(x,y,rx,ry,0,0,7);c.fill()};
function man(p,col,pants,num,ring){const [x,y,f]=P(p[0],0,p[1]);if(f<4)return;ell(x,y,f*.75,f*.25,"#0006");
 if(ring){c.strokeStyle=ring;c.lineWidth=3;c.beginPath();c.ellipse(x,y,f*1.05,f*.4,0,0,7);c.stroke()}
 c.lineCap="round";if(p[4]){c.strokeStyle=col;c.lineWidth=f*.7;c.beginPath();c.moveTo(x-f*.8,y-f*.3);c.lineTo(x+f*.5,y-f*.3);c.stroke();ell(x+f*.95,y-f*.35,f*.3,f*.3,pants);return}
 const s=p[2]?Math.sin(performance.now()/65+p[0]*3):0;
 for(const i of [-1,1]){c.strokeStyle=pants;c.lineWidth=f*.26;c.beginPath();c.moveTo(x+i*f*.18,y-f*.85);c.lineTo(x+i*f*.28+i*s*f*.12,y-f*.45);c.lineTo(x+i*f*.3,y-Math.max(0,i*s)*f*.35);c.stroke();
  c.strokeStyle="#c9966b";c.lineWidth=f*.15;c.beginPath();c.moveTo(x+i*f*.45,y-f*1.6);c.lineTo(x+i*f*.66,y-f*1.25+i*s*f*.2);c.lineTo(x+i*f*.55,y-f*.95+i*s*f*.3);c.stroke()}
 c.fillStyle=col;c.beginPath();c.moveTo(x-f*.55,y-f*1.68);c.quadraticCurveTo(x,y-f*1.85,x+f*.55,y-f*1.68);c.lineTo(x+f*.3,y-f*.82);c.lineTo(x-f*.3,y-f*.82);c.fill();
 c.fillStyle="#fff";c.textAlign="center";c.font=`bold ${f*.42}px sans-serif`;c.fillText(num,x,y-f*1.15);
 ell(x,y-f*1.98,f*.3,f*.31,pants);ell(x-f*.08,y-f*2.08,f*.09,f*.07,"#fff8");c.fillStyle=col;c.fillRect(x-f*.04,y-f*2.29,f*.08,f*.5)}
function draw(off,def,ball,mark){if(!G)return;const yl=G.yl,g=c.createLinearGradient(0,0,0,480);g.addColorStop(0,"#0b1830");g.addColorStop(.3,"#46638f");c.fillStyle=g;c.fillRect(0,0,720,480);
 const far=110-yl,hz=P(0,0,far+4)[1];c.fillStyle="#1b2233";c.fillRect(0,hz-62,720,62);for(let i=0;i<420;i++)ell((i*97)%720,hz-5-(i*53)%52,2,2.4,["#d8d2c4","#c8413a","#3a6fb0","#e0b23c","#555c70"][i%5]);
 for(const x of [40,680]){line3([x<360?-32:32,0,cz+30],[x<360?-32:32,16,cz+30],"#8d97a8",.2);ell(x,20,26,7,"#fffbe0")}
 quad(-60,60,cz-14,far+4,"#23602f");for(let y=-10;y<110;y+=5)quad(-26.6,26.6,y-yl,y+5-yl,y<0?"#1d4f8a":y>=100?"#8a2d1d":(y/5)&1?"#2e8041":"#37914a");
 for(const x of [-26.9,26.6])quad(x,x+.35,-yl-10,far,"#fff");
 for(let y=0;y<=100;y++){const z=y-yl;if(z<cz-12||z>cz+80)continue;if(y%5===0)quad(-26.6,26.6,z,z+.16,"#ffffffb8");else for(const x of [-6.2,5.6])quad(x,x+.6,z,z+.1,"#fff9");
  if(y%10===0&&y>0&&y<100)for(const x of [-18,18]){const q=P(x,0,z);c.save();c.translate(q[0],q[1]-2);c.scale(1,.6);c.fillStyle="#ffffffd0";c.textAlign="center";c.font=`bold ${q[2]*2.6}px sans-serif`;c.fillText(50-Math.abs(50-y),0,0);c.restore()}}
 quad(-26.6,26.6,0,.28,"#3da5ff");if(G.togo<100-yl)quad(-26.6,26.6,G.togo,G.togo+.28,"#ffd21f");
 const gp=far;if(gp<cz+80){line3([0,0,gp],[0,3.3,gp],"#ffd21f",.25);line3([-3.1,3.3,gp],[3.1,3.3,gp],"#ffd21f",.22);for(const x of [-3.1,3.1])line3([x,3.3,gp],[x,11,gp],"#ffd21f",.18)}
 [...off.map(p=>[p,"#d99a12","#f4d27a"]),...def.map(p=>[p,"#1f4e93","#dfe6f2"])].sort((a,b)=>b[0][1]-a[0][1]).forEach(([p,col,pants],i)=>{const k=p[3],n={QB:12,X:11,Z:18,S:14,TE:87,RB:26,"●":"●"}[k]??(col==="#d99a12"?70+i%8:20+i*3%40);man(p,col,pants,n,mark&&mark[k])});
 if(mark)off.forEach(p=>{if(mark[p[3]]){const q=P(p[0],3.1,p[1]);ell(q[0],q[1]-2,13,10,"#000b");c.strokeStyle=mark[p[3]];c.lineWidth=2.5;c.stroke();c.fillStyle="#fff";c.font="bold 11px sans-serif";c.textAlign="center";c.fillText(p[3],q[0],q[1]+2)}});
 off.forEach(p=>{const t=short(G.poss?G.op:G.me,p[3]);if(t){const q=P(p[0],0,p[1]);c.font="bold 10px sans-serif";c.textAlign="center";c.fillStyle="#fff";c.strokeStyle="#000";c.lineWidth=3;c.strokeText(t,q[0],q[1]+12);c.fillText(t,q[0],q[1]+12)}});
 if(ball){const s=P(ball[0],0,ball[2]),q=P(...ball);ell(s[0],s[1],q[2]*.3,q[2]*.1,"#0007");ell(q[0],q[1],q[2]*.42,q[2]*.26,"#7a3b10");c.strokeStyle="#fff";c.lineWidth=1.5;c.beginPath();c.moveTo(q[0]-q[2]*.2,q[1]);c.lineTo(q[0]+q[2]*.2,q[1]);c.stroke()}}
const start=()=>({QB:[0,-5],RB:[2,-6],X:[-15,-.5],Z:[15,-.5],S:[-11,-1],TE:[6,-.8]});
const lerp=(a,b,k)=>a+(b-a)*Math.min(1,Math.max(0,k));
/* Positionen aller 22 Spieler und des Balls zur Zeit t */
function runFrame(a,t){const {play,call,dbl,res}=a,o=O[play],d=Dd[call],rs=res.type,pass=isPass(play)&&rs!=="scramble",runPlay=isRun(play),kn=!pass&&!runPlay&&!isPass(play);
 const tt=res.tt||1.2,fl=pass?.35+Math.max(0,res.air||0)/40:0,end=pass?tt+fl+1.5:kn?1.5:3.2,P_={};
 for(const k of IDS){let p=SP[k],mv=1;if(isPass(play)){const w=way(play,k);p=k===res.rec&&pass?along([...w.p.slice(0,-1),[res.tx,res.air]],t/(tt+fl)):along(w.p,t/(tt+fl+.3));mv=t<tt+fl}else p=[p[0],p[1]+(k==="RB"||kn?0:Math.min(t*2.5,6))];P_[k]=[p[0],p[1],mv,k]}
 let qb=[0,lerp(-5,-4-tt*2,t/(tt*.7)),t<tt*.7,"QB"],car=null,ball=null,t0=.5;
 if(o[3]===1&&t<.7)P_.RB=[lerp(2,0,t/.5),lerp(-6,-4,t/.5),1,"RB"];
 if(play==="boot")qb[0]=lerp(0,9,(t-.5)/1.2);
 if(runPlay){const id=o[5]||"RB",w=o[4],s0=id==="QB"?[0,-1.2]:SP[id],gap=o[2]*(id==="S"?1:1),u=Math.max(0,t-w);let p;
   if(u<.55)p=[lerp(s0[0],gap*.3,u/.55),lerp(s0[1],id==="S"?-4:id==="QB"?-.6:-3.5,u/.55)];
   else{const k=(u-.55)/(end-w-.9);p=[lerp(gap*.3,gap,k*2)+Math.sin(k*7)*.7*(k<1),lerp(id==="S"?-4:id==="QB"?-.6:-3.5,res.yards,k)]}
   car=[p[0],p[1],t<end-.35,"●"];if(id==="QB")qb=car;else{P_[id]=car;qb=[0,-4.2,0,"QB"]}t0=.3+w}
 else if(rs==="sack"){qb=[0,lerp(-5,res.yards,t/2),t<2,"QB"];car=qb}
 else if(rs==="scramble"){if(t>1.2){qb=[lerp(0,7,(t-1.2)/.8),lerp(-7,res.yards,(t-1.2)/1.6),t<end-.4,"QB"]}car=qb;t0=1.3}
 else if(kn){car=qb=[0,play==="kneel"?-2:-5,0,"QB"]}
 else if(t<tt){car=qb;t0=99}
 else{t0=tt+fl;const k=(t-tt)/fl,Q=[qb[0],-4-tt*2];
  if(k<1)ball=[lerp(Q[0],res.tx,k),2+Math.sin(k*Math.PI)*(1+res.air/4),lerp(Q[1],res.air,k)];
  else if(rs==="complete"){const q=(t-t0)/1.2;car=P_[res.rec]=[res.tx+Math.sin(q*5)*(q<1),lerp(res.air,res.yards,q),t<end-.3,"●"]}
  else if(rs==="inc"){ball=[res.tx+(t-t0)*3,Math.max(.2,2-(t-t0)*5),res.air+1];P_[res.rec][2]=0}
  else car=[res.tx,res.air+.5,0]}
 const ol=[-3.6,-1.8,0,1.8,3.6].map((x,i)=>[x+(runPlay?Math.sign(o[2])*Math.min(t*1.5,2):0),runPlay?Math.min(t*2,2+Math.sin(i))-.5:-.5-Math.min(t,1.8),t<1.6,""]);
 const D=[],bl=d[8];
 [-4.6,-1.6,1.6,4.6].forEach((x,i)=>D.push([rs==="sack"&&i%2===0?lerp(x,0,t/2):x*(runPlay?1:lerp(1,.6,t/2.5)),runPlay?lerp(.8,.3,t):rs==="sack"&&i%2===0?lerp(.8,res.yards,t/2):lerp(.8,-2.6,t/2),t<1.8,""]));
 const zs={X:[-13,8],Z:[13,8],S:[-8,9],TE:[8,9],RB:[0,7]},deepZ=d[0]==="Prevent"?14:0;
 IDS.forEach(k=>{const m=P_[k],wide=k==="X"||k==="Z",rush=["RB","TE","S"].slice(0,Math.max(0,bl)).includes(k),lag=Math.min(1,t/1.3),up=call==="press"?1.5:call==="c4"||call==="prev"?7:wide?4:5;let x,z;
  if(rush){x=lerp(SP[k][0]*.5,rs==="sack"?0:SP[k][0]*.2,t/1.8);z=lerp(3,rs==="sack"?res.yards:-3.5,t/1.8)}
  else if(d[10]){x=m[0]+(wide?0:.8);z=lerp(up,m[1]+1.8-lag,lag)}
  else{const zn=zs[k];x=lerp(SP[k][0],zn[0]+(m[0]-zn[0])*.3,t/1.5);z=lerp(up,zn[1]+deepZ+(k==="RB"&&call==="tam"?8:0),t/1.5)}
  if(d[1]==="Lauf"&&!wide){z=lerp(3,1.5,t)}D.push([x,z,t<2.5,""])});
 const deep=d[9],spots=deep===0?[[-3,5],[3,6]]:deep===1?[[0,16],[5,6]]:deep===2?[[-9,15],[9,15]]:[[-12,24],[12,24]];
 spots.forEach(([x,z],i)=>{let zz=z+(isPass(play)&&o[1]==="Tief"&&z>10?t*6:0),xx=x;if(dbl&&i===(SP[dbl][0]<0?0:1)){const m=P_[dbl],k=Math.min(1,t);xx=lerp(x,m[0],k);zz=lerp(z,m[1]+2.5,k)}D.push([xx,zz,t<2.5,""])});
 if(car&&t>t0){const stop=end-.3-t0;D.forEach((p,i)=>{const wait=i<4?.1:d[1]==="Lauf"?.25:.4+(i%3)*.2,k=Math.min(1,Math.max(0,(t-t0-wait)/Math.max(.4,stop-wait))),m=i<9?1:.85;
   p[0]=lerp(p[0],car[0]+(i%5-2)*.6,k*m);p[1]=lerp(p[1],car[1]+(rs==="sack"?0:.5)+(i%4)*.35,k*m);p[2]=k>0&&k<1})}
 if(car&&t>end-.3&&!kn)car[4]=1;
 if(car&&!ball)ball=[car[0]+.4,car[4]?.3:1.2,car[1]];
 return {o:[...ol,qb,...IDS.map(k=>P_[k])],d:D,ball:ball||[0,.3,0],end}}
function run(a,done){$("gCv").scrollIntoView({block:"center",behavior:"smooth"});cancelAnimationFrame(raf);a.at={yl:G.yl,togo:G.togo};const t0=performance.now();anim=a;$("gSnap").disabled=true;
 const step=now=>{const t=(now-t0)/1000*spd,f=frame(a,t);cz=lerp(0,f.ball[2],.85);if(f.ball[2]<0)cz=0;draw(f.o,f.d,f.ball);if(t<f.end+.3)raf=requestAnimationFrame(step);else{$("gSnap").disabled=false;done&&done()}};raf=requestAnimationFrame(step)}
const still=()=>{if(!G)return;cz=0;const f=frame({play:"iz",call:"c1",dbl:"",res:{type:"run",yards:0,rec:"RB"}},0);draw(f.o,f.d,f.ball)};
/* Spielstand */
function hud(){const test=G.mode==="test",off=G.poss?G.op:G.me,fp=G.yl<=50?"eigene "+G.yl:"gegn. "+(100-G.yl);
 $("gHud").textContent=test?`Testfeld: ${ab(G.me)} gegen ${ab(G.op)}`:`${ab(G.me)} ${G.pts[0]} : ${G.pts[1]} ${ab(G.op)} · ${G.q>4?"OT":"Q"+G.q} ${G.clock/60|0}:${String(G.clock%60).padStart(2,"0")} · ${ab(off)}: ${G.down}. & ${G.togo>=100-G.yl?"Goal":G.togo} (${fp})`;
 $("gOffB").hidden=!test&&G.poss===1;$("gDefB").hidden=!test&&G.poss===0;$("g100").hidden=!test;$("gSnap").hidden=G.over}
function newGame(){cancelAnimationFrame(raf);liveSim=null;$("gRcv").hidden=true;$("gSnap").disabled=false;const me=$("gMe").value,op=$("gOp").value;if(me===op){$("gTxt").textContent="Bitte zwei verschiedene Teams wählen.";return}
 anim=null;G={me,op,mode:$("gMode").value,pts:[0,0],st:[[0,0,0],[0,0,0]],to:[3,3],refund:0,poss:0,q:1,clock:+$("gLen").value,len:+$("gLen").value,yl:35,down:1,togo:10,over:false};
 $("gTxt").textContent=G.mode==="test"?"Wähle Angriff und Verteidigung und drücke Snap.":"Dein Ball. Wähle einen Spielzug.";$("gStat").textContent="";$("gPen").innerHTML="";hud();still();books();extras()}
function flip(yl){G.poss^=1;G.yl=Math.max(1,Math.min(99,Math.round(yl)));G.down=1;G.togo=10}
const score=(side,n)=>{G.pts[side]+=n};
function kickoff(receiver){G.poss=receiver;G.down=1;G.togo=10;const r=Math.random();if(r<.006){score(receiver,7);G.kick=" Kickoff-Return-TOUCHDOWN!";G.poss=1-receiver;G.yl=35;return}G.yl=r<.55?35:Math.round(rnd(20,44));G.kick=G.yl===35?" Touchback.":` Kickoff-Return bis zur eigenen ${G.yl}.`}
function apply(play,res){const p=G.poss,goal=100-G.yl;let msg="",sec=35;
 if(play==="fg"){const d=goal+17,ok=Math.random()<Math.max(.05,Math.min(.99,1.45-d/70));sec=6;if(ok){score(p,3);msg=`Field Goal aus ${d} Yards ist gut!`;kickoff(1-p)}else{msg=`Field Goal aus ${d} Yards vorbei.`;flip(Math.max(20,100-G.yl+7))}}
 else if(play==="punt"){const n=Math.round(rnd(38,52));sec=10;msg=`Punt über ${n} Yards.`;flip(G.yl+n>=100?20:100-G.yl-n)}
 else if(res.type==="int"||res.type==="fumble"){msg=res.type==="int"?"INTERCEPTION!":"FUMBLE! Ball verloren.";sec=12;const spot=G.yl+Math.min(res.yards,goal);G.st[p][2]++;flip(spot>=100?20:100-spot)}
 else if(play==="kneel"||play==="spike"){sec=play==="kneel"?40:1;msg=play==="kneel"?"Der QB kniet ab.":"Spike, die Uhr steht.";G.yl+=res.yards;G.togo-=res.yards;if(++G.down>4){msg+=" Turnover on Downs.";flip(100-G.yl)}}
 else{const y=Math.min(res.yards,goal),who=R.find(r=>r[0]===res.rec)?.[1]||"Quarterback";if(res.type==="complete")G.st[p][0]+=y;if(res.type==="run"||res.type==="scramble")G.st[p][1]+=y;
  msg={complete:`Pass auf ${who}: ${y} Yards.`,inc:`Unvollständiger Pass auf ${who}.`,sack:`SACK! ${-y} Yards Verlust.`,run:`${PN[play]}: ${y} Yards.`,scramble:`QB läuft selbst: ${y} Yards.`}[res.type];if(res.type==="inc")sec=8;if(res.out){sec=10;msg+=" Ins Aus."}
  G.yl+=y;G.togo-=y;
  if(G.yl>=100){if(p===0){score(p,6);G.conv=true;msg+=" TOUCHDOWN!"}else{const two=G.q===4&&[2,5].includes(G.pts[0]-G.pts[1]-6),ok=Math.random()<(two?.48:.94);score(p,6+(ok?two?2:1:0));msg+=" TOUCHDOWN! "+(two?"2-Punkte-Versuch ":"Extrapunkt ")+(ok?"gut.":"gescheitert.")};kickoff(1-p)}
  else if(G.yl<=0){score(1-p,2);msg+=" SAFETY!";kickoff(1-p)}
  else if(G.togo<=0){G.down=1;G.togo=Math.min(10,100-G.yl);msg+=" First Down!"}
  else if(++G.down>4){msg+=" Turnover on Downs.";flip(100-G.yl)}}
 const was=G.clock;G.clock-=Math.min(sec,G.clock);if((G.q===2||G.q===4)&&was>120&&G.clock<=120){G.clock=120;msg+=" Two-Minute Warning."}
 msg+=G.kick||"";G.kick="";G.refund=Math.max(0,Math.min(was-G.clock,sec-6));
 if(G.q===4&&G.clock<120&&G.pts[1]<G.pts[0]&&p===0&&G.to[1]&&G.refund){G.to[1]--;G.clock+=G.refund;G.refund=0;msg+=" Timeout Gegner."}
 const diff=G.pts[0]!==G.pts[1];
 if(G.q>4){if(G.poss!==p||/Field Goal|TOUCHDOWN/.test(msg))G.drv++;if(diff&&(G.drv>=2||(G.drv===1&&G.pts[G.poss]>G.pts[1-G.poss])))G.over=true;else if(!G.clock)G.clock=G.len}
 else if(!G.clock){if(G.q===4&&diff)G.over=true;else{G.q++;G.clock=G.len;G.refund=0;if(G.q===3){G.to=[3,3];kickoff(1);msg+=" Halbzeit."+G.kick;G.kick=""}if(G.q===5){G.drv=0;G.to=[2,2];kickoff(Math.random()<.5?1:0);msg+=" Verlängerung: Beide Teams bekommen den Ball."+G.kick;G.kick=""}}}
 if(G.conv&&G.over&&Math.abs(G.pts[0]-G.pts[1])<3)G.over=false;
 if(G.over)msg+=` Spielende: ${ab(G.me)} ${G.pts[0]}, ${ab(G.op)} ${G.pts[1]}. ${G.pts[0]>G.pts[1]?"Du gewinnst!":"Du verlierst."}`;
 return msg}
function cpuPlay(){const goal=100-G.yl,lead=G.pts[1]-G.pts[0],two=(G.q===2||G.q>=4)&&G.clock<120,cat=c=>pick(Object.keys(O).filter(k=>O[k][1]===c&&k!=="bomb"&&k!=="snk"));
 if(G.q>=4&&lead>0&&G.clock<=(4-G.down)*40)return "kneel";if(G.down===4){if(goal<=37)return "fg";if(!(G.togo<=1&&goal<60)&&!(G.q>=4&&lead<0&&G.clock<120))return "punt";return G.togo<=1?"snk":cat("Mittel")}
 if(two&&lead<=0)return G.clock<12&&goal>30?"bomb":cat(pick(["Kurz","Mittel","Mittel","Tief"]));if(G.togo<=1&&Math.random()<.35)return "snk";
 return cat(pick(G.togo<=3?["Lauf","Lauf","Lauf","Kurz"]:G.togo>=8?["Kurz","Mittel","Mittel","Tief","Lauf"]:["Lauf","Lauf","Kurz","Kurz","Mittel","Tief"]))}
const cpuDef=()=>({call:pick(100-G.yl<=3?["gl","gl","box","c0","bear","f46"]:G.togo<=2?["box","rblz","c1","agap","bear","f46"]:G.togo>=15?["c4","c2","tam","prev","zbl","drop8","sink","c6"]:["c1","c1rob","brk","c2","c3","c3","c3cl","c4","c6","tam","man2","press","nick","zbl","fire","safb","edge","over","box","c0"]),dbl:Math.random()<.25?pick(["X","Z","S","TE"]):""});
const svg=d=>`<svg viewBox="0 0 80 46" fill="none" stroke="#ffd21f" stroke-width="1.6">${d}</svg>`,line='<path d="M26 34h28" stroke="#fff" stroke-width="4" stroke-dasharray="4 2"/>';
const XY=([x,z])=>`${40+x*2.1},${34-Math.max(-8,Math.min(z,27))*1.2}`;
function artO(k){if(isPass(k))return svg(line+IDS.map(i=>`<polyline points="${way(k,i).p.map(XY).join(" ")}"/>`).join(""));if(isRun(k))return svg(line+`<polyline stroke-width="3" points="40,42 ${40+O[k][2]},36 ${40+O[k][2]*2.2},10"/>`);return svg(line+'<path d="M40 40Q48 18 62 6"/>')}
function artD(k){const d=Dd[k],c=(x,y)=>`<circle cx="${x}" cy="${y}" r="2.4" fill="#6fb8e8" stroke="none"/>`;let t=[28,36,44,52].map(x=>c(x,34)).join("");
 [10,22,40,58,70].forEach((x,i)=>{const y=d[10]?26:20;t+=c(x,y)+(d[10]?`<path stroke="#ff8a75" d="M${x} ${y}v-8"/>`:`<ellipse stroke="#ff8a75" cx="${x}" cy="${y-4}" rx="7" ry="5"/>`)});
 for(let i=0;i<d[8];i++){const x=[34,46,20][i];t+=c(x,27)+`<path stroke="#ffd21f" stroke-width="2.5" d="M${x} 27l${i<2?2:6} 15"/>`}
 (d[9]===3?[18,40,62]:d[9]===2?[24,56]:d[9]===1?[40]:[]).forEach(x=>t+=c(x,6));return svg(t)}
let chosen=false;const tabs={bkO:"Lauf",bkD:"Mann"};
function book(el,sel,M,art){const cats=[...new Set(Object.values(M).map(v=>v[1]))];
 $(el).innerHTML=`<div class="tabs">${cats.map(x=>`<button type="button" data-c="${x}" class="${x===tabs[el]?"on":""}">${x}</button>`).join("")}</div>`+Object.keys(M).filter(k=>M[k][1]===tabs[el]).map(k=>`<button type="button" data-k="${k}" class="${chosen&&$(sel).value===k?"on":""}">${art(k)}${M[k][0]}</button>`).join("");
 $(el).querySelectorAll("[data-c]").forEach(b=>b.onclick=()=>{tabs[el]=b.dataset.c;book(el,sel,M,art)});
 $(el).querySelectorAll("[data-k]").forEach(b=>b.onclick=()=>{$(sel).value=b.dataset.k;chosen=true;book(el,sel,M,art);$("gSnap").disabled=false})}
function books(){chosen=false;book("bkO","gPlay",O,artO);book("bkD","gDef",Dd,artD);$("gSnap").disabled=G.mode!=="test";
 $("gBox").textContent=G.mode==="game"?[G.me,G.op].map((t,i)=>`${ab(t)}: ${G.st[i][0]} Pass-Yds, ${G.st[i][1]} Lauf-Yds, ${G.st[i][2]} Ballverluste`).join(" | "):""}
/* Strafen: [Text, Team (o=Angriff), Yards, neues First Down, vor dem Snap] */
function flag(play,res){if(G.mode!=="game"||O[play][1]==="Spezial"||Math.random()>.09)return null;const pass=isPass(play),L=[["False Start","o",5,0,1],["Offside","d",5,0,1]];
 if(res.type!=="inc")L.push(["Holding Angriff","o",10,0],["Holding Angriff","o",10,0]);
 if(pass)L.push(["Holding Verteidigung","d",5,1],["Roughing the Passer","d",15,1]);if(pass&&(res.type==="inc"||res.type==="int"))L.push(["Pass Interference","d",0,1],["Pass Interference","d",0,1]);
 if(res.type==="run"||res.type==="complete"||res.type==="sack")L.push(["Face Mask","d",15,1]);return pick(L)}
function enforce([name,who,n,first],res){const goal=100-G.yl;if(name==="Pass Interference")n=Math.max(1,Math.min(res.air,goal-1));
 else if(name==="Face Mask"){const y=Math.min(res.yards,goal-1);G.yl+=y;G.togo-=y}
 if(who==="o"){const y=Math.min(n,Math.floor(G.yl/2));G.yl-=y;G.togo+=y}else{const y=Math.min(n,Math.ceil((100-G.yl)/2));G.yl=Math.min(99,G.yl+y);G.togo-=y;if(first||G.togo<=0){G.down=1;G.togo=Math.min(10,100-G.yl)}}
 G.clock=Math.max(1,G.clock-5);return `🚩 ${name}${name==="Face Mask"?" (+15)":`: ${n} Yards`}.`}
const copy=()=>({...G,to:[...G.to],pts:[...G.pts],st:G.st.map(x=>[...x])});
/* Wert eines Spielstands aus Sicht des Teams side */
const worth=side=>(G.pts[side]-G.pts[1-side])*100+(G.poss===side?1:-1)*(30+G.yl-G.down*8-G.togo);
function settle(play,res,pen,info){const done=m=>{G.pen=false;$("gPen").innerHTML="";$("gTxt").textContent=info+": "+m;hud();still();books();extras()};
 if(!pen)return done(apply(play,res));
 const base=copy(),mA=apply(play,res),A=copy(),wa=s=>worth(s);const va=[wa(0),wa(1)];G={...base,to:[...base.to],pts:[...base.pts],st:base.st.map(x=>[...x])};const mB=enforce(pen,res),B=copy(),vb=[wa(0),wa(1)];
 const chooser=pen[1]==="o"?1-base.poss:base.poss,take=()=>{G=B;done(mB)},leave=()=>{G=A;done("🚩 "+pen[0]+" abgelehnt. "+mA)};
 if(chooser===1)return vb[1]>va[1]?take():leave();
 G=base;G.pen=true;$("gTxt").textContent=`🚩 Flagge: ${pen[0]} gegen den Gegner. Deine Entscheidung:`;$("gSnap").disabled=true;
 [["Annehmen",mB,take],["Ablehnen",mA,leave]].forEach(([t,m,f],i)=>{const b=document.createElement("button");b.className=i?"sec":"";b.textContent=`${t}: ${m.replace("🚩 ","")}`;b.onclick=f;$("gPen").append(b)})}
/* ===== Passspiel: Coverage wird Schritt für Schritt berechnet, das Ergebnis folgt aus der Trennung ===== */
const DT=.05,dist=(a,b)=>Math.hypot(a[0]-b[0],a[1]-b[1]);
/* Zonen [x,Tiefe,Radius]; Zonen ab Tiefe 14 sind tiefe Zonen */
const C2=[[-12,17],[12,17],[-13,5,7],[13,5,7],[-6,10,6],[6,10,6],[0,7,5]],ZC={c2:C2,tam:[...C2.slice(0,6),[0,17]],c3:[[-13,17],[13,17],[0,19],[-12,5,7],[12,5,7],[-4,9,6],[5,9,6]],c4:[[-15,15],[15,15],[-5,15],[5,15],[-11,5,8],[11,5,8],[0,7,6]],prev:[[-15,27],[15,27],[-5,29],[5,29],[-11,13,7],[11,13,7],[0,12,6]],c6:[[-15,15],[11,18],[-5,15],[13,5,7],[-11,5,7],[0,7,6],[6,10,6]],c3cl:[[-13,5,7],[12,17],[-4,19],[-12,18],[11,6,8],[-4,9,6],[5,9,6]],sink:[[-12,19],[12,19],[-13,10,7],[13,10,7],[-6,12,6],[6,12,6],[0,10,6]],drop8:[[-15,22],[0,24],[15,22],[-13,7,8],[-6,10,7],[0,8,7],[6,10,7],[13,7,8]],fire:[[-12,16],[12,16],[0,18],[-10,6,8],[0,8,7],[10,6,8]],edge:[[-12,16],[12,16],[0,18],[-9,6,8],[1,9,7],[10,6,8]],over:[[-12,16],[12,16],[0,18],[-7,6,8],[7,6,8]],zbl:[[-12,16],[12,16],[0,18],[-8,6,8],[8,6,8]]};
const DEEPMAN={c1:[[0,16],[0,8,6]],press:[[0,17],[0,7,6]],man2:[[-10,16],[10,16]],c0:[],nick:[[0,17]],agap:[],box:[[0,14],[0,7,6]],c1rob:[[0,18],[0,9,9]],brk:[[0,18],[0,6,9]],safb:[[0,17]],bear:[[0,12]],f46:[[0,9,7]],rblz:[],gl:[[0,8]]};
function passSim(off,def,play,call,dbl){const d=Dd[call],e=(custom[off][0]-custom[def][1])/100,bl=d[8],scr=way(play,play==="scrn"?"RB":"X").n==="scr"||play==="scrn";
 const rc={};IDS.forEach(k=>{const w=way(play,k);rc[k]={p:w.p,n:w.n,len:w.p.slice(1).reduce((s,q,i)=>s+dist(w.p[i],q),0),pos:[...SP[k]],go:0}});
 const D=[],man=(k,i)=>D.push({man:k,pos:[SP[k][0]+(SP[k][0]<0?.8:-.8),call==="press"||call==="brk"?1.2:Math.abs(SP[k][0])>9?6:4.5],i});
 if(ZC[call])ZC[call].forEach(([x,z,r],i)=>D.push({zone:[x,z],r,i,pos:[x*.9,z>14?Math.min(z,12):4.5]}));
 else{IDS.forEach(man);DEEPMAN[call].forEach(([x,z,r])=>D.push({zone:[x,z],r,pos:[x*.7,Math.min(z,11)],i:D.length}))}
 if(dbl){const free=D.find(q=>q.zone&&q.man!==dbl);if(free){free.man=dbl;free.zone=null;free.help=1}}
 const RU=[[-4.6,.8],[-1.6,.8],[1.6,.8],[4.6,.8],...({safb:[[5,11]],edge:[[9,2]],over:[[6,3],[8,2]]}[call]||[[0,4],[3,4],[-3,4]])].slice(0,4+bl),Q=[0,-5];let me=null;
 const pocket=Math.max(1.5,3.7-bl*.55-d[6]*3+e*1.5+rnd(-.5,.8)),track=[];let t=0,thrown=null,res=null,after=0;
 const spd=(custom[def][1]-50)/60,rs=(custom[off][0]-50)/60;
 const move=(o,to,v)=>{const n=dist(o,to),k=Math.min(1,v*DT/(n||1));o[0]+=(to[0]-o[0])*k;o[1]+=(to[1]-o[1])*k};
 const sim={rc,D,track,pocket,get t(){return t},get res(){return res},get thrown(){return thrown},
 open(k){return Math.min(...D.map(q=>dist(q.pos,rc[k].pos)))},
 step(){t+=DT;const jam=call==="press"||call==="brk"?.3:0;
  for(const k of IDS){const r=rc[k];if(thrown&&res.rec===k&&t>=thrown.at)continue;const d0=Math.max(0,t-(Math.abs(SP[k][0])>9?jam:0))*(7.4+rs)*(1+mod(off,k)*.35)*(r.n==="scr"?.5:1);const q=along(r.p,d0/(r.len||1));r.go=dist(q,r.pos)>.05;r.pos=q;(r.h||=[]).push(q)}
  if(!thrown){Q[0]+=ctl.x*(noTap?0:5)*DT;Q[1]=Math.max(-12,Math.min(-1,Q[1]+ctl.z*(noTap?0:4)*DT))}me||=D.find(q=>q.zone)||D[4];
  for(const q of D){let to,v=7.1+spd;
   if(noTap&&q===me&&(ctl.x||ctl.z)){move(q.pos,[q.pos[0]+ctl.x*5,q.pos[1]+ctl.z*5],7.8);continue}
   if(thrown&&q.brk&&t>thrown.t0+.3){const n=dist(q.pos,thrown.to)||1,gap=.9;to=[thrown.to[0]+(q.pos[0]-thrown.to[0])/n*gap,thrown.to[1]+(q.pos[1]-thrown.to[1])/n*gap]}
   else if(q.man){const r=rc[q.man],h=t>(q.help?.2:.35);const s0=r.h[Math.max(0,r.h.length-(q.help?3:6))];to=h?[s0[0]+(s0[0]<0?.7:-.7),s0[1]+(q.help?3:call==="man2"?-.8:1)]:[q.pos[0],q.pos[1]+DT*4]}
   else{const [zx,zz]=q.zone,deep=zz>=14,near=IDS.map(k=>rc[k].pos).filter(p=>deep?Math.abs(p[0]-zx)<9:dist(p,q.zone)<q.r);
    if(deep){const far=near.sort((a,b)=>b[1]-a[1])[0];to=far?[zx+(far[0]-zx)*.6,Math.max(zz,far[1]+2.5)]:[zx,zz]}
    else{const n=near.sort((a,b)=>dist(a,q.pos)-dist(b,q.pos))[0];to=n&&t>.6?[(n[0]*2+zx)/3,(n[1]*2+zz)/3+.5]:[zx,zz];v-=.6}
    if(t<.3)to=q.pos}
   move(q.pos,to,v)}
  RU.forEach((p,i)=>{if(!thrown)move(p,Q,(i<4?5.5/pocket:6.5/pocket)*(1+(i>3)*.1))});
  if(thrown){after+=DT;
   if(!thrown.done&&t>=thrown.at){thrown.done=1;sim.judge()}
   if(thrown.done&&res.type==="complete"){const r=rc[res.rec],k=Math.min(1,(t-thrown.at)/1.1);r.pos=[thrown.to[0]+Math.sin(k*6)*(k<1),thrown.to[1]+(res.yards-thrown.to[1])*k];r.go=k<1}}
  else if(t>=pocket){const esc=Math.random()<(bl?.15:.35);res=esc?{type:"scramble",yards:Math.round(rnd(0,11)),rec:"X",air:0}:{type:"sack",yards:-Math.round(rnd(4,9)),rec:"X",air:0};thrown={at:t,done:1,from:[...Q],to:[0,res.yards],fl:.1}}
  sim.record()},
 record(){const off_={};IDS.forEach(k=>off_[k]=[...rc[k].pos,rc[k].go,k]);let qb=[Q[0],Q[1]+Math.max(0,4-t*5),t<.8,"QB"],ball=null,car=null;
  if(res&&(res.type==="sack"||res.type==="scramble")){const k=Math.min(1,(t-thrown.at)/.9);qb=[res.type==="sack"?0:5*k,-5+(res.yards+5)*k,k<1,"QB"];car=qb;if(k>=1)qb[4]=1}
  else if(thrown){qb[2]=false;const k=(t-thrown.t0)/thrown.fl;
   if(k<1)ball=[qb[0]+(thrown.to[0]-qb[0])*k,2+Math.sin(k*Math.PI)*(1+res_air()/5),Q[1]+(thrown.to[1]-Q[1])*k];
   else if(res.type==="complete"){car=off_[res.rec];car[3]="●";if(t-thrown.at>1.1)car[4]=1}
   else if(res.type==="int"){car=D.reduce((a,q)=>dist(q.pos,thrown.to)<dist(a.pos,thrown.to)?q:a).pos;car=[car[0],car[1],1]}
   else ball=[thrown.to[0]+(t-thrown.at)*3,Math.max(.2,2-(t-thrown.at)*5),thrown.to[1]+.8]}
  else car=qb;
  const ol=[-3.6,-1.8,0,1.8,3.6].map((x,i)=>[x,-.4-Math.min(t,1.2),t<1.2,""]);
  const Dp=[...RU,...D.map(q=>q.pos)].map(p=>{const tackle=car&&(res&&res.type!=="int")&&dist(p,car)<6&&t>(thrown?thrown.at:0);if(tackle)move(p,[car[0]+.4,car[1]+.4],3);return [p[0],p[1],t<thrown?.at+1,""]});
  if(car&&!ball)ball=[car[0]+.4,car[4]?.3:1.2,car[1]];
  track.push({o:[...ol,qb,...IDS.map(k=>off_[k])],d:Dp,ball})},
 throwTo(k){if(thrown||res||t<.4)return false;const r=rc[k];let fl=.4,to=r.pos;for(let i=0;i<2;i++){to=along(r.p,(t+fl)*(7.4+rs)/(r.len||1)*(r.n==="scr"?.5:1));fl=.3+dist([0,-5],to)/27}
  res={rec:k,air:Math.round(to[1]),type:"pending",yards:0};thrown={t0:t,at:t+fl,fl,to,pr:t>pocket-.45};
  [...D].sort((a,b)=>dist(a.pos,to)-dist(b.pos,to)).slice(0,2).forEach(q=>q.brk=1);return true},
 judge(){const k=res.rec,air=res.air,sep=Math.min(...D.map(q=>dist(q.pos,thrown.to)));
  const c=clamp(.52+sep*.13-Math.max(0,air)*.008+e*.35-(thrown.pr?.18:0),.06,.95),it=clamp((sep<1?.042:sep<2?.015:.003)+air*.0005+(thrown.pr?.02:0),0,.3),r=Math.random();
  res.sep=sep;res.pressure=thrown.pr;const bonus=(mod(off,k)+mod(off,"QB"))*.5;
  if(r<it*(1-mod(off,"QB")*3))Object.assign(res,{type:"int",yards:air});else if(r>it+(c+bonus)*(1-it))Object.assign(res,{type:"inc"});
  else{let y=scr?rnd(-2,9)+(d[1]==="Blitz"?3:0):air+rnd(0,Math.min(sep*1.6,8));if(Math.random()<.06)y+=rnd(10,30);Object.assign(res,{type:"complete",yards:Math.round(y),out:Math.abs(thrown.to[0])>11&&Math.random()<.35})}},
 get over(){return !!thrown&&t>thrown.at+(res.type==="complete"?1.6:.9)},
 /* Computer wirft: erst nach dem Routenbruch, auf den freiesten Mann */
 auto(pref){const when=Math.min(pocket-.1,{Kurz:1.1,Mittel:1.8,Tief:2.6}[O[play][1]]+rnd(-.2,.4));if(!thrown&&t>=when){const el=IDS.filter(k=>rc[k].n!=="blk"&&(play!=="scrn"||k==="RB")&&(play!=="wrs"||k==="X"));
   const score=k=>Math.min(4,sim.open(k))+(/flat|blk/.test(rc[k].n)?0:1.4)+Math.max(0,rc[k].pos[1])*({Kurz:.12,Mittel:.2,Tief:.22}[O[play][1]])+rnd(0,1.5);sim.throwTo(el.includes(pref)?pref:el.map(k=>[score(k),k]).sort((a,b)=>b[0]-a[0])[0][1])}}};
 const res_air=()=>Math.max(0,res.air);sim.record();return sim}
function resolve(off,def,play,tgt,call,dbl){if(play==="kneel"||play==="spike")return runRes(off,def,play,tgt,call,dbl);if(!isPass(play)){const r=runSim(off,def,play,call);while(!r.over)r.step();return {...r.res,track:r.track}}const s=passSim(off,def,play,call,dbl);while(!s.over&&s.t<9){s.auto(tgt);s.step()}return {...s.res,track:s.track}}
function frame(a,t){const tr=a.res.track;if(!tr)return runFrame(a,t);const f=tr[Math.min(tr.length-1,t/DT|0)];return {...f,end:(tr.length-1)*DT}}
/* Spieler während des Spielzugs wählen */
let liveSim=null;
const openCol=s=>s>3?"#3ddc6a":s>1.6?"#ffd21f":"#ff5a4a";
function throwNow(k){if(!noTap&&liveSim&&liveSim.throwTo(k))$("gRcv").hidden=true}
function live(sim,pref,done){cancelAnimationFrame(raf);liveSim=sim;$("gSnap").disabled=true;$("gRcv").hidden=false;$("gCv").scrollIntoView({block:"center"});
 $("gRcv").innerHTML=IDS.map(k=>`<button type="button" data-r="${k}">${k} ${esc(short(G.poss?G.op:G.me,k))}</button>`).join("");$("gRcv").querySelectorAll("button").forEach(b=>b.onpointerdown=b.onclick=()=>throwNow(b.dataset.r));
 let last=performance.now(),acc=0;const step=now=>{acc+=Math.min(.1,(now-last)/1000)*.65;last=now;while(acc>=DT&&!sim.over){acc-=DT;if(pref&&!sim.thrown)sim.auto(pref);sim.step()}
  const f=sim.track[sim.track.length-1],mark=sim.thrown?null:Object.fromEntries(IDS.map(k=>[k,openCol(sim.open(k))]));cz=f.ball?lerp(0,f.ball[2],.8):0;if(cz<0)cz=0;draw(f.o,f.d,f.ball,mark);
  if(mark)$("gRcv").querySelectorAll("button").forEach(b=>b.style.borderColor=mark[b.dataset.r]);else $("gRcv").hidden=true;
  if(!sim.over)raf=requestAnimationFrame(step);else{liveSim=null;$("gSnap").disabled=false;done({...sim.res,track:sim.track})}};raf=requestAnimationFrame(step)}
$("gCv").onpointerdown=ev=>{if(!liveSim||liveSim.thrown)return;const r=$("gCv").getBoundingClientRect(),x=(ev.clientX-r.left)/r.width*720,y=(ev.clientY-r.top)/r.height*480;
 const best=IDS.map(k=>{const q=P(liveSim.rc[k].pos[0],1,liveSim.rc[k].pos[1]);return [Math.hypot(q[0]-x,q[1]-y),k]}).sort((a,b)=>a[0]-b[0])[0];if(best[0]<60)throwNow(best[1])};

/* Laufspiel mit Blocking: jeder Block und jeder Tackle entscheidet sich auf dem Feld */
const ctl={x:0,z:0},CAM=[[22,15,500],[31,22,610],[15,9,410]];let cam=0,spd=1,noTap=false,ac=null;
function runSim(off,def,play,call){const o=O[play],d=Dd[call],e=(custom[off][0]-custom[def][1])/100,id=o[5]||"RB",gap=o[2],goal=G?100-G.yl:65;
 const st=id==="QB"?[0,-1.2]:[...SP[id]],C={pos:[...st]},front=[-4.6,-1.6,1.6,4.6].map(x=>({pos:[x,.8],v:5.8,dl:1}));
 const box=d[1]==="Lauf"?3.2:d[8]>0?3.8:4.8,back=[[-4,box],[0,box+.5],[4,box],[-15,5],[15,5],[-7,d[9]>1?12:d[1]==="Lauf"?5:9],[7,d[9]?13:6]].map(p=>({pos:[p[0],p[1]],v:rnd(7.45,8.05)}));
 const D=[...front,...back],B=[-3.6,-1.8,0,1.8,3.6].map(x=>({pos:[x,-.4],ol:1})),WR=IDS.filter(k=>k!==id).map(k=>({k,pos:[...SP[k]]}));
 for(const b of [...B,...WR]){const t=D.filter(q=>!q.by).sort((a,c)=>dist(a.pos,b.pos)-dist(c.pos,b.pos))[0];if(t&&dist(t.pos,b.pos)<13){b.t=t;t.by=b;t.hold=rnd(0.66,b.ol||b.k==="TE"?2.2:1.87)*(1+e*1.6)*(d[1]==="Lauf"?.7:1)}}
 let t=0,done=0,res=null;const sneak=rnd(.2,2.8);const track=[],react=d[1]==="Lauf"?0.28:d[8]>0?0.43000000000000005:0.5800000000000001;
 const move=(p,x,z,v)=>{const n=Math.hypot(x-p[0],z-p[1]),k=Math.min(1,v*DT/(n||1));p[0]+=(x-p[0])*k;p[1]+=(z-p[1])*k};
 const end=(type,y)=>{res={type,yards:Math.round(y),rec:id,out:Math.abs(C.pos[0])>26};done=t};
 const sim={D,rc:{},track,thrown:true,me:back[1],open:()=>9,auto(){},throwTo:()=>false,get t(){return t},get res(){return res},get over(){return done&&t>done+.7},
 step(){t+=DT;const c=C.pos;
  for(const b of [...B,...WR])if(b.t)move(b.pos,b.t.pos[0]+(b.t.pos[0]>gap?.5:-.5),b.t.pos[1]-.6,b.ol?4.5:6.5);
  if(!done){if(t>o[4]){let x=t<o[4]+.6?gap*.6:gap,z=c[1]+5;
     if(ctl.x||ctl.z){x=c[0]+ctl.x*6;if(ctl.z<0)z=c[1]+1.5}else if(c[1]>-1){const n=D.filter(q=>!q.by&&q.pos[1]>c[1]-.5&&dist(q.pos,c)<4)[0];x=n?c[0]+(c[0]>n.pos[0]?3:-3):c[0]+(gap-c[0])*.1}
     else z=Math.abs(x-c[0])>4?c[1]+1.5:c[1]+5;
     move(c,x,z,(mod(off,id)*1.5)+(c[1]<0?7.0:7.8)+e)}else move(c,st[0]*.4,-4,4);
   for(const q of D){if(q===sim.me&&noTap&&(ctl.x||ctl.z)){move(q.pos,q.pos[0]+ctl.x*5,q.pos[1]+ctl.z*5,7.8);if(q.by&&q.by.t===q)q.hold-=DT}
    else if(q.by&&t<q.hold){const b=q.by;move(q.pos,q.pos[0]+(q.pos[0]>gap?1:-1),q.pos[1]+(e>0?1:.2),1.1+Math.max(0,e)*2)}
    else{if(q.by){q.by.t=null;q.by=null}if(t>(q.dl?.3:react)&&!(t<q.stun)){const lead=Math.min(1,dist(q.pos,c)/12);move(q.pos,c[0]+ctl.x*lead,c[1]+(q.pos[1]>c[1]+3?Math.min(6,dist(q.pos,c)*.45):0),q.v)}}
    if(!done&&!(t<q.stun)&&dist(q.pos,c)<(q.by&&t<q.hold?.3:.9)){if(Math.random()<.24+e*.3+mod(off,id)*.5)q.stun=t+1.2;else end(Math.random()<.012?"fumble":"run",c[1])}}
   if(!done){if(c[1]>=goal)end("run",goal);else if(play==="snk"&&c[1]>=sneak)end("run",c[1]);else if(Math.abs(c[0])>26.6||t>12)end("run",c[1])}}
  const run_=!done,carry=[c[0],c[1],run_,"●"];if(done)carry[4]=1;const mv=p=>[p.pos[0],p.pos[1],run_,""];
  const qb=id==="QB"?carry:[0,-4.2,0,"QB"];track.push({o:[...B.map(mv),qb,...(id==="QB"?[]:[carry]),...WR.map(mv)],d:D.map(mv),ball:[c[0]+.4,done?.3:1.2,c[1]]})}};
 sim.step();return sim}
/* Ton */
function snd(cheer){try{ac||=new AudioContext();const n=cheer?1.4:.18,b=ac.createBuffer(1,ac.sampleRate*n,ac.sampleRate),a=b.getChannelData(0);for(let i=0;i<a.length;i++){const k=i/a.length;a[i]=cheer?(Math.random()-.5)*.35*Math.sin(Math.PI*k):Math.sin(i*2*Math.PI*2300/ac.sampleRate)*.12*(1-k)}const q=ac.createBufferSource();q.buffer=b;q.connect(ac.destination);q.start()}catch(e){}}
/* Regeln: Kickoff, Conversion, Timeout, Speichern */
function save(){try{if(G.mode==="game")localStorage.setItem("gl_game",JSON.stringify({...G,pen:false}))}catch(e){}}
function extras(){$("gTO").textContent=`Timeout (${G.to?G.to[0]:0})`;$("gTO").disabled=!G.to||!G.to[0]||!G.refund||G.over;
 if(G.conv){G.pen=true;$("gPen").innerHTML="";[["Extrapunkt (1)",.94,1],["2-Punkte-Versuch",.48,2]].forEach(([n,p,v])=>{const b=document.createElement("button");b.textContent=n;b.onclick=()=>{const ok=Math.random()<p;if(ok)score(0,v);G.conv=G.pen=false;$("gPen").innerHTML="";$("gTxt").textContent=`${n}: ${ok?"gut!":"gescheitert."}`;if(G.q>=5||(G.q===4&&!G.clock))G.over=G.pts[0]!==G.pts[1];hud();extras()};$("gPen").append(b)})}save()}
$("gTO").onclick=()=>{if(!G.refund||G.pen)return;G.to[0]--;G.clock+=G.refund;G.refund=0;$("gTxt").textContent="Timeout. Die Uhr steht.";hud();extras()};
$("gLoad").onclick=()=>{try{const x=JSON.parse(localStorage.getItem("gl_game"));if(!x)throw 0;G=x;$("gMe").value=x.me;$("gOp").value=x.op;$("gMode").value="game";$("gPen").innerHTML="";anim=null;hud();still();books();extras();$("gTxt").textContent="Spiel fortgesetzt."}catch(e){$("gTxt").textContent="Kein gespeichertes Spiel gefunden."}};
$("gCam").onclick=()=>{cam=(cam+1)%3;if(!liveSim)still()};
{const J=$("gJoy"),K=J.firstElementChild;let id=null;
 const set=ev=>{const r=J.getBoundingClientRect(),R=r.width/2;let x=(ev.clientX-r.left-R)/R,y=(ev.clientY-r.top-R)/R;const L=Math.hypot(x,y);if(L>1){x/=L;y/=L}K.style.transform=`translate(${x*R*.6}px,${y*R*.6}px)`;ctl.x=Math.abs(x)<.2?0:x;ctl.z=Math.abs(y)<.2?0:-y},stop=()=>{id=null;ctl.x=ctl.z=0;K.style.transform=""};
 J.onpointerdown=ev=>{ev.preventDefault();id=ev.pointerId;try{J.setPointerCapture(id)}catch(e){}set(ev)};J.onpointermove=ev=>{if(ev.pointerId===id)set(ev)};J.onpointerup=J.onpointercancel=J.onlostpointercapture=stop;
 const B=$("gSnapF"),A=$("gSnap"),sync=()=>{B.disabled=A.disabled;B.hidden=A.hidden};B.onclick=()=>A.click();new MutationObserver(sync).observe(A,{attributes:true});sync();
 const W=$("gWrap"),side=v=>W.classList.toggle("swap",v);try{side(localStorage.getItem("gl_side")==="1")}catch(e){};$("gSide").onclick=()=>{const v=!W.classList.contains("swap");side(v);try{localStorage.setItem("gl_side",v?1:0)}catch(e){}}}
/* Kader, Stärken, Statistiken */
const ROLES=[["QB","QB"],["X","WR"],["Z","WR"],["S","WR"],["TE","TE"],["RB","RB"]],load=k=>{try{return JSON.parse(localStorage.getItem(k))}catch(e){return null}},keep=(k,v)=>{try{localStorage.setItem(k,JSON.stringify(v))}catch(e){}};
const RS=load("gl_ros")||{},esc=t=>String(t).replace(/[&<>"]/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;"}[c]));
const pname=(team,k)=>RS[ab(team)]?.[k]?.[0]||"",mod=(team,k)=>((RS[ab(team)]?.[k]?.[1]||80)-80)/100,short=(team,k)=>pname(team,k).split(" ").slice(1).join(" ")||pname(team,k);
function roster(){const t=$("gMe").value,a=ab($("gRt").value==="1"?$("gOp").value:t),r=RS[a]||={};
 $("gRos").innerHTML=ROLES.map(([k,pos])=>`<div class="ro"><b>${k}</b><input list="dl${pos}" data-k="${k}" data-i="0" value="${esc(r[k]?.[0]||"")}" placeholder="Name" aria-label="Name ${k}"><input type="number" min="60" max="99" data-k="${k}" data-i="1" value="${r[k]?.[1]||80}" aria-label="Stärke ${k}"></div>`).join("")+["QB","WR","TE","RB"].map(p=>`<datalist id="dl${p}">${(r.list||[]).filter(x=>x[1]===p).map(x=>`<option value="${esc(x[0])}">`).join("")}</datalist>`).join("");
 $("gRos").querySelectorAll("input").forEach(i=>i.onchange=()=>{const v=r[i.dataset.k]||=["",80];v[+i.dataset.i]=+i.dataset.i?Math.max(60,Math.min(99,+i.value||80)):i.value;keep("gl_ros",RS)})}
async function espn(){const msg=$("gRm");msg.textContent="Lade Kader …";try{for(const t of [$("gMe").value,$("gOp").value]){const a=ab(t),j=await(await fetch(`https://site.api.espn.com/apis/site/v2/sports/football/nfl/teams/${a.toLowerCase()}/roster`)).json();
  const all=j.athletes.flatMap(g=>g.items||[g]).sort((x,y)=>(y.experience?.years||0)-(x.experience?.years||0)),r=RS[a]||={},used={};r.list=all.map(x=>[x.displayName,x.position?.abbreviation]);
  ROLES.forEach(([k,p])=>{const n=used[p]||0,x=r.list.filter(y=>y[1]===p)[n];used[p]=n+1;if(x)r[k]=[x[0],r[k]?.[1]||80]})}
  keep("gl_ros",RS);msg.textContent="Kader geladen. Prüfe die Stammspieler: vorausgewählt sind die erfahrensten.";roster()}catch(e){msg.textContent="Kader konnten nicht geladen werden. Du kannst die Namen selbst eintragen."}}
function record(res){const t=G.poss?G.op:G.me,add=(k,f)=>{const id=ab(t)+" "+(short(t,k)||k),v={...(G.ps||{})[id]};for(const x in f)v[x]=(v[x]||0)+f[x];G.ps={...G.ps,[id]:v}},y=Math.min(res.yards,100-G.yl),td=res.yards>=100-G.yl?1:0;
 if(res.type==="complete"){add("QB",{pa:1,pc:1,py:y,ptd:td});add(res.rec,{rc:1,ry:y,rtd:td})}else if(res.type==="inc"&&!res.away||res.type==="int")add("QB",{pa:1,int:res.type==="int"?1:0});else if(res.type==="run")add(res.rec,{la:1,ly:y,ltd:td});else if(res.type==="scramble")add("QB",{la:1,ly:y,ltd:td})}
function stats(){$("gPs").innerHTML=Object.entries(G?.ps||{}).map(([n,v])=>`<div>${esc(n)}: ${[v.pa?`${v.pc||0}/${v.pa} Pässe, ${v.py||0} Yds, ${v.ptd||0} TD, ${v.int||0} INT`:"",v.rc?`${v.rc} Fänge, ${v.ry} Yds, ${v.rtd||0} TD`:"",v.la?`${v.la} Läufe, ${v.ly} Yds, ${v.ltd||0} TD`:""].filter(Boolean).join(" · ")}</div>`).join("")||"Noch keine Werte."}
const apply0=apply;apply=(play,res)=>{if(res&&play!=="kneel"&&play!=="spike")record(res);return apply0(play,res)};
/* Eigene Saison */
let Z=load("gl_sz");
const sim=(h,a,neu)=>{HFA=neu?0:HFA0;const g=simGame(nm[h],nm[a],1,Math.random);HFA=HFA0;let hs=g.hs,as=g.as;if(hs===as)Math.random()<.5?hs+=3:as+=3;return {hs,as}};
function table(){const R={};Object.keys(nm).forEach(k=>R[k]={w:0,l:0,pd:0});Z.games.forEach(g=>{if(g.hs==null)return;const d=g.hs-g.as;R[g.h].pd+=d;R[g.a].pd-=d;if(d){R[d>0?g.h:g.a].w++;R[d>0?g.a:g.h].l++}});return R}
const order=R=>(a,b)=>R[b].w-R[a].w||R[b].pd-R[a].pd||a.localeCompare(b);
function seeds(c){const R=table(),win=[],rest=[];for(let d=c*4;d<c*4+4;d++){const t=[...DIVS[d]].sort(order(R));win.push(t[0]);rest.push(...t.slice(1))}return [...win.sort(order(R)),...rest.sort(order(R)).slice(0,3)]}
function pairs(){const p=Z.po;if(p.r===4)return [{h:p.alive[0][0],a:p.alive[1][0],n:1}];return p.alive.flatMap(l=>{const s=p.r===1?l.slice(1):l,out=[];for(let i=0;i<s.length/2;i++)out.push({h:s[i],a:s[s.length-1-i]});return out})}
const current=()=>Z.po?pairs():Z.games.filter(g=>g.w===Z.week&&g.hs==null);
function newSeason(){const seen=new Set;Z={me:ab($("szT").value),week:1,po:null,log:[],champ:"",games:PL.concat(FU).filter(g=>{const k=g.wk+g.h+g.a;return !seen.has(k)&&seen.add(k)}).map(g=>({w:g.wk,h:g.h,a:g.a,n:g.n?1:0}))};keep("gl_sz",Z);season_()}
/* mine: eigenes Ergebnis [eigene Punkte, Gegner] oder null (simulieren) */
function advance(mine){if(!Z||Z.champ)return;const list=current();list.forEach(g=>{const me=g.h===Z.me||g.a===Z.me;Object.assign(g,me&&mine?{hs:g.h===Z.me?mine[0]:mine[1],as:g.h===Z.me?mine[1]:mine[0]}:sim(g.h,g.a,g.n));if(me||Z.po)Z.log.unshift(`${Z.po?["Wild Card","Divisional","Conference","Super Bowl"][Z.po.r-1]:"Woche "+Z.week}: ${g.a} ${g.as} @ ${g.h} ${g.hs}`)});
 if(Z.po){const p=Z.po,won=list.map(g=>g.hs>g.as?g.h:g.a);if(p.r===4)Z.champ=won[0];else{p.alive=p.alive.map(l=>l.filter((t,i)=>(p.r===1&&i===0)||won.includes(t)));p.r++}}
 else if(++Z.week>18)Z.po={r:1,alive:[seeds(0),seeds(1)]};keep("gl_sz",Z);season_()}
function playOwn(){const g=current().find(g=>g.h===Z.me||g.a===Z.me);$("gMe").value=nm[Z.me];$("gOp").value=nm[g.h===Z.me?g.a:g.h];$("gMode").value="game";show("game");newGame();G.sz={key:Z.week+"-"+(Z.po?.r||0),me:Z.me};roster();save()}
function season_(){const el=$("szBody");if(!Z){el.innerHTML="<p>Wähle dein Team und starte eine Saison.</p>";return}
 const g=current().find(g=>g.h===Z.me||g.a===Z.me),R=table(),c=DIVS.findIndex(d=>d.includes(Z.me))<4?0:1;
 el.innerHTML=`<h3>${Z.champ?`🏆 Super-Bowl-Sieger: ${nm[Z.champ]}`:Z.po?["Wild Card","Divisional Round","Conference Championship","Super Bowl"][Z.po.r-1]:"Woche "+Z.week+" von 18"}</h3>`+(Z.champ?"":`<p>${g?`${g.a} @ ${g.h}`:Z.po?`${Z.me} spielt in dieser Runde nicht.`:"Bye Week"}</p><div class="act">${g?'<button id="szP">▶ Selbst spielen</button>':""}<button class="sec" id="szS">Simulieren</button></div>`)+`<p class="note">${Z.log.slice(0,8).join("<br>")}</p><h3>${c?"NFC":"AFC"}</h3>`+[0,1,2,3].map(i=>`<p>${[...DIVS[c*4+i]].sort(order(R)).map(t=>`${t===Z.me?"<b>":""}${t} ${R[t].w}-${R[t].l}${t===Z.me?"</b>":""}`).join(" · ")}</p>`).join("");
 if($("szP"))$("szP").onclick=playOwn;if($("szS"))$("szS").onclick=()=>advance(null)}
const hud0=hud;hud=()=>{hud0();stats();if(G.over&&!G.conv&&G.sz&&!G.sz.done&&Z&&G.sz.me===Z.me&&G.sz.key===Z.week+"-"+(Z.po?.r||0)){G.sz={...G.sz,done:1};advance([G.pts[0],G.pts[1]]);$("gRm").textContent="Ergebnis in deine Saison übernommen."}};
fillSelect("szT",nm[Z?.me]||"Detroit Lions");$("szN").onclick=()=>{if($("szN").dataset.ok||!Z){delete $("szN").dataset.ok;$("szN").textContent="Neue Saison";newSeason()}else{$("szN").dataset.ok=1;$("szN").textContent="Wirklich? Alte Saison wird gelöscht"}};
$("gEsp").onclick=espn;$("gRt").onchange=roster;["gMe","gOp"].forEach(i=>$(i).addEventListener("change",roster));
document.querySelector('[data-v="sz"]').onclick=()=>{show("sz");season_()};roster();
$("gNew").onclick=newGame;
$("gSnap").onclick=()=>{if(!G||G.over||G.pen||liveSim||(G.mode==="game"&&!chosen))return;const test=G.mode==="test",myO=test||G.poss===0,off=myO?G.me:G.op,def=myO?G.op:G.me;
 const play=myO?$("gPlay").value:cpuPlay(),d=test||G.poss===1?{call:$("gDef").value,dbl:$("gDbl").value}:cpuDef();
 if(play==="fg"||play==="punt"){if(test){$("gTxt").textContent="Kicks gibt es nur im ganzen Spiel.";return}$("gTxt").textContent=apply(play);hud();still();books();return}
 const info=`${PN[play]} gegen ${DN[d.call]}${d.dbl?", "+R.find(r=>r[0]===d.dbl)[1]+" gedoppelt":""}`,tgt=myO?$("gTgt").value:"";
 const after=(res,played)=>{let pen=flag(play,res);if(pen&&pen[4]){if(played)pen=null;else{$("gTxt").textContent=enforce(pen,res)+" Down wird wiederholt.";hud();still();books();return}}
  const end=()=>{snd(res.yards>=20||100-G.yl<=res.yards);setTimeout(extras,0);if(test){const t={complete:`${res.yards} Yards gefangen`,inc:"unvollständig",int:"Interception",sack:`Sack, ${res.yards} Yards`,run:`${res.yards} Yards Raumgewinn`,fumble:"Fumble",scramble:`QB-Lauf über ${res.yards} Yards`}[res.type];$("gTxt").textContent=info+": "+t+"."+why(res)}else{settle(play,res,pen,info);if(!G.pen)$("gTxt").textContent+=why(res)}};
  anim={play,...d,res,at:{yl:G.yl,togo:G.togo}};if(played)end();else{$("gTxt").textContent=info+" …";run(anim,end)}};
 noTap=!myO;ctl.x=ctl.z=0;snd();if(!test&&!myO&&play!=="kneel"&&play!=="spike"){$("gTxt").textContent="Du verteidigst: Mit dem Steuerknüppel steuerst du einen Linebacker oder Zonenspieler.";live(isPass(play)?passSim(off,def,play,d.call,d.dbl):runSim(off,def,play,d.call),isPass(play)?"auto":null,r=>after(r,true))}else if(myO&&isRun(play)){$("gTxt").textContent="Lenke den Ballträger mit dem Steuerknüppel.";live(runSim(off,def,play,d.call),null,r=>after(r,true))}else if(myO&&isPass(play)){$("gTxt").textContent="Tippe einen Receiver an, um zu werfen. Grün ist frei, Rot ist gedeckt.";live(passSim(off,def,play,d.call,d.dbl),tgt,r=>after(r,true))}else after(resolve(off,def,play,tgt,d.call,d.dbl))};
const why=r=>r.sep==null?"":` (${r.sep>3?"Receiver frei":r.sep>1.6?"leicht gedeckt":"eng gedeckt"}${r.pressure?", unter Druck geworfen":""})`;
$("gRe").onclick=()=>{if(!anim||G.pen||liveSim)return;cancelAnimationFrame(raf);const now={yl:G.yl,togo:G.togo};Object.assign(G,anim.at);spd=.4;run(anim,()=>{spd=1;Object.assign(G,now);still()})};
$("g100").onclick=()=>{const play=$("gPlay").value;if(O[play][1]==="Spezial")return;let y=0,good=0,bad=0,big=0;for(let i=0;i<100;i++){const r=resolve(G.me,G.op,play,$("gTgt").value,$("gDef").value,$("gDbl").value);if(r.type==="int"||r.type==="fumble")bad++;else{y+=r.yards;if(r.yards>=4)good++;if(r.yards>=20)big++}}
 $("gStat").textContent=`100 Versuche ${PN[play]} gegen ${DN[$("gDef").value]}: Ø ${(y/100).toFixed(1).replace(".",",")} Yards, ${good}× mindestens 4 Yards, ${big}× über 20, ${bad} Ballverluste.`};
["gMe","gOp","gMode","gLen"].forEach(i=>$(i).onchange=newGame);
document.querySelector('[data-v="game"]').onclick=()=>{show("game");if(!G)newGame()};
})();
</script>
</body></html>
