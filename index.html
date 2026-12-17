<!doctype html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>떡이 키우기</title>
<meta name="google-site-verification" content="qgPhxwWHz9BLdDIymK9wEI70CAzMOvv7NTDDz1PggFc" />

<style>
*{box-sizing:border-box}
body{
  margin:0;
  background:#eef6ed;
  color:#294332;
  font:14px/1.5 system-ui,'Malgun Gothic',sans-serif
}
main{max-width:720px;padding:12px;margin:auto}
header{
  padding:20px;
  border-radius:18px;
  background:linear-gradient(120deg,#266d4b,#49a46f);
  color:#fff
}
h1{font-size:26px;margin:0 0 4px}
h3{font-size:16px;margin:0 0 12px}

.stats{
  display:flex;
  gap:9px;
  flex-wrap:wrap;
  margin-top:12px
}
.stats span{
  padding:7px 12px;
  background:#ffffff29;
  border-radius:25px;
  font-weight:700
}

nav{
  display:grid;
  grid-template-columns:repeat(6,minmax(0,1fr));
  gap:5px;
  margin:12px 0
}

button{
  cursor:pointer;
  border:none;
  border-radius:10px;
  padding:11px 8px;
  font:700 13px/1.45 inherit;
  font-family:inherit
}
button:disabled{
  opacity:.45;
  cursor:not-allowed
}
nav button{background:#dbe9d9}
nav button.active{
  background:#28784e;
  color:#fff
}

.card{
  background:white;
  border:1px solid #d7e6d6;
  border-radius:16px;
  padding:15px;
  margin-bottom:12px
}

.grid{
  display:grid;
  grid-template-columns:1fr 1fr;
  gap:8px
}
.triple{
  display:grid;
  grid-template-columns:repeat(3,1fr);
  gap:7px
}
.row{
  display:flex;
  align-items:center;
  justify-content:space-between;
  gap:8px
}
.center{text-align:center}
.muted{color:#6a806e;font-size:12px}
.green{background:#328957;color:white}
.blue{background:#deebff;color:#2a5791}
.red{background:#ffe2e2;color:#9f3d3d}
.light{background:#e6f3e5;color:#286641}
.gold{background:#fff0c6;color:#825d1e}
.pill{
  background:#e4f0e1;
  padding:4px 8px;
  border-radius:30px;
  font-size:12px
}
.hidden{display:none!important}

.farm-scene{
  height:190px;
  border:2px solid #c8dfc2;
  border-radius:14px;
  background:linear-gradient(#e3f6ed 65%,#c8e1aa 65%);
  display:grid;
  place-items:center
}

.unit,.team-unit{
  display:flex;
  align-items:center;
  gap:8px;
  width:100%;
  padding:8px;
  border:1px solid #dce9d9;
  background:#f9fcf8;
  text-align:left;
  border-radius:12px;
  margin:5px 0
}

.unit.selected,.team-unit.selected{
  border:2px solid #4b9e65;
  background:#e6f5e8;
  padding:7px
}

.unit svg,.team-unit svg{flex:0 0 auto}
.grow{flex:1;min-width:0}
.truncate{
  overflow:hidden;
  text-overflow:ellipsis;
  white-space:nowrap
}

input[type=text]{
  width:100%;
  padding:9px;
  border:1px solid #c3d5c0;
  border-radius:9px
}

#message{
  background:#e1f0de;
  color:#315f3e;
  padding:13px;
  border-radius:12px;
  min-height:43px;
  font-size:13px
}

.arena{
  border:2px solid #cde1cd;
  border-radius:13px;
  padding:10px;
  background:#f6fbf6
}

.fighters{
  min-height:85px;
  display:flex;
  flex-wrap:wrap;
  justify-content:center;
  align-items:flex-start;
  gap:7px;
  padding:10px 0
}

.fighter{
  width:86px;
  min-width:68px;
  text-align:center;
  font-size:11px
}
.fighter svg{max-width:75px}
.fighter.dead{opacity:.28}

.hpbar{
  height:7px;
  border-radius:8px;
  background:#f1c6c6;
  overflow:hidden;
  margin-top:5px
}
.hpfill{
  height:100%;
  background:#4aa973
}
.fighter .hptext{
  font-size:10px;
  font-weight:700;
  margin-top:3px;
  white-space:nowrap
}
.fighter .mini-stat{
  font-size:10px;
  color:#5e7868
}

.battle-team-list{
  max-height:265px;
  overflow:auto
}
.battle-team-list .team-unit input{
  accent-color:#33875a;
  width:18px;
  height:18px
}

.field-area{
  width:min(100%,560px);
  max-width:100%;
  aspect-ratio:1 / 1;
  height:auto;
  box-sizing:border-box;
  margin-left:auto;
  margin-right:auto;
  position:relative;
  border:5px solid #82ad83;
  border-radius:18px;
  overflow:hidden;
  background:radial-gradient(circle at 21% 20%,#f9fff7,#dcf3dc 65%,#c5e6ba);
  touch-action:pan-y;
  contain:layout paint
}
.field-area:before{
  content:'🌼  ·  🌱  ·  🌼  ·  🌿  ·  🌼';
  position:absolute;
  bottom:8px;
  left:10px;
  color:#75a86e;
  opacity:.65
}
.field-agent{
  position:absolute;
  left:0;
  top:0;
  width:78px;
  height:77px;
  will-change:transform;
  pointer-events:none;
  text-align:center
}
.field-agent svg{
  width:78px;
  max-height:59px
}
.field-agent .agent-name{
  font-size:10px;
  line-height:13px;
  white-space:nowrap;
  text-overflow:ellipsis;
  overflow:hidden;
  background:#ffffffbb;
  border-radius:8px;
  padding:1px 3px
}
.field-note{
  font-size:12px;
  color:#57745e;
  margin-top:9px
}
.bottom{
  text-align:center;
  font-size:11px;
  color:#78907b;
  padding:10px
}

.battle-stage{
  position:relative;
  overflow:hidden;
  border-radius:14px
}

.skill-list{
  display:grid;
  grid-template-columns:repeat(2,minmax(0,1fr));
  gap:7px
}
.skill-button{
  background:#eef7ed;
  color:#285d3c;
  display:flex;
  align-items:center;
  gap:7px;
  text-align:left;
  min-width:0;
  border:1px solid #d4e6d2;
  min-height:64px
}
.skill-button svg{
  flex-shrink:0;
  width:43px;
  height:auto
}
.skill-button .skill-name{
  overflow:hidden;
  text-overflow:ellipsis;
  white-space:nowrap;
  display:block;
  font-weight:800
}
.skill-button .skill-detail{
  font-size:11px;
  font-weight:400;
  display:block;
  opacity:.85
}

.fx-layer{
  position:absolute;
  inset:0;
  pointer-events:none;
  z-index:6;
  overflow:hidden
}

.fx-fire{
  position:absolute;
  inset:0;
  background:radial-gradient(
    ellipse at 50% 35%,
    #ffb12f7d,
    #ff573446 52%,
    #ff280019
  );
  animation:fireHold 2s ease-in-out both
}

.fx-fire .flame{
  position:absolute;
  bottom:15%;
  font-size:clamp(35px,10vw,74px);
  animation:flicker .34s infinite alternate ease-in-out
}

.fx-vine{
  position:absolute;
  inset:0;
  display:flex;
  align-items:center;
  transform:translateX(-120%);
  animation:vineSweep 1.3s ease-in-out both
}

.fx-vine svg{
  width:140%;
  height:90%;
  min-width:650px;
  overflow:visible
}

.fx-water{
  position:absolute;
  inset:0;
  overflow:hidden
}

.fx-water .drop{
  position:absolute;
  top:70%;
  left:var(--dx);
  font-size:clamp(25px,7vw,52px);
  animation:waterSpray 1.45s ease-in both;
  animation-delay:var(--delay)
}

.fx-neutral{
  position:absolute;
  inset:0;
  display:grid;
  place-items:center;
  font-size:110px;
  color:#ffe08b;
  text-shadow:0 0 15px #ffce69;
  animation:neutralFlash .8s ease-out both
}

.fx-label{
  position:absolute;
  top:8px;
  left:50%;
  transform:translateX(-50%);
  font-weight:900;
  font-size:19px;
  white-space:nowrap;
  color:#fff;
  text-shadow:0 2px 5px #122,0 0 15px #111
}

@keyframes fireHold{
  0%{opacity:0;filter:brightness(1.3)}
  12%{opacity:1}
  85%{opacity:1}
  100%{opacity:0}
}

@keyframes flicker{
  from{transform:translateY(5px) scale(.9)}
  to{transform:translateY(-9px) scale(1.12)}
}

@keyframes vineSweep{
  0%{transform:translateX(-120%)}
  20%{transform:translateX(-45%)}
  70%{transform:translateX(4%)}
  100%{transform:translateX(140%)}
}

@keyframes waterSpray{
  0%{
    transform:translate(-45px,25px) rotate(-24deg);
    opacity:0
  }
  15%{opacity:1}
  75%{opacity:1}
  100%{
    transform:translate(50px,-250px) rotate(25deg);
    opacity:0
  }
}

@keyframes neutralFlash{
  0%{transform:scale(.3);opacity:0}
  30%{opacity:1}
  100%{transform:scale(1.8);opacity:0}
}

.tutorial-overlay{
  position:fixed;
  inset:0;
  background:#183323aa;
  display:flex;
  align-items:center;
  justify-content:center;
  padding:16px;
  z-index:1000
}

.tutorial-panel{
  width:min(100%,520px);
  max-height:85vh;
  overflow:auto;
  background:#fff;
  border-radius:18px;
  padding:20px;
  box-shadow:0 18px 55px #102a1b55
}

.tutorial-panel h2{
  margin:0 0 10px;
  color:#286641
}
.tutorial-panel p{
  margin:8px 0;
  color:#4c6651
}
.tutorial-actions{
  display:flex;
  gap:8px;
  margin-top:16px
}
.tutorial-actions button{flex:1}

#sellModal .tutorial-panel{
  border:2px solid #e7b8b8
}
#sellMessage{
  background:#f5faf3;
  padding:13px;
  border-radius:12px;
  margin:12px 0;
  font-weight:700
}

.tutorial-page{min-height:245px}
.tutorial-page h3{
  color:#286641;
  margin:8px 0
}
.tutorial-page p{
  margin:10px 0;
  color:#4c6651
}
.tutorial-progress{
  height:7px;
  background:#e4eee1;
  border-radius:10px;
  overflow:hidden;
  margin:8px 0 16px
}
.tutorial-progress span{
  display:block;
  height:100%;
  background:#49a46f;
  transition:width .2s
}

@media(max-width:380px){
  .stats{font-size:12px}
  .triple button{
    font-size:11px;
    padding:9px 3px
  }
  nav button{
    font-size:12px;
    padding:10px 2px
  }
}

/* 미니게임 */
.jump-frame{display:block;width:100%;height:760px;border:3px solid #cde1cd;border-radius:14px;background:#d7efe6}
.mini-stat{background:#f1f9ee;border-radius:12px;padding:10px;text-align:center;font-size:12px;color:#56705c}
.mini-stat b{display:block;font-size:17px;color:#245b3b;margin-top:2px}
@media(max-width:480px){
  nav{gap:4px}
  nav button{font-size:11.5px;padding:10px 2px;letter-spacing:-.3px}
}

/* =========================================
   필드 건축 시스템
========================================= */
.field-area .field-agent{z-index:2}
.field-area.is-building:before{opacity:0}
.build-layer{
  position:absolute;
  inset:0;
  z-index:0;
  pointer-events:none
}
.build-layer.grid{
  background-image:
    linear-gradient(to right,#2f7d5733 1px,transparent 1px),
    linear-gradient(to bottom,#2f7d5733 1px,transparent 1px);
  background-size:calc(100% / var(--field-cols, 10)) calc(100% / var(--field-rows, 10))
}
.bld{
  position:absolute;
  pointer-events:auto;
  cursor:pointer;
  -webkit-tap-highlight-color:transparent
}
.bld svg{
  width:100%;
  height:100%;
  display:block;
  overflow:visible
}
.build-layer[data-mode="build"] .bld,
.build-layer[data-mode="move"] .bld{pointer-events:none}
.build-layer[data-mode="delete"] .bld:hover{
  filter:drop-shadow(0 0 4px #e25b5b)
}
.bld.src{opacity:.25}
.bld.target{
  outline:3px solid #e05656;
  outline-offset:-2px;
  border-radius:8px;
  background:#e0565622;
  animation:bldPulse 1s ease-in-out infinite
}
@keyframes bldPulse{
  50%{outline-color:#f2a0a0}
}
.bld-prog{
  position:absolute;
  left:14%;
  right:14%;
  bottom:-2px;
  height:5px;
  background:#00000030;
  border-radius:3px;
  overflow:hidden
}
.bld-prog i{
  display:block;
  height:100%;
  width:0;
  background:#4fc27f
}
.bld-preview{
  position:absolute;
  pointer-events:none;
  z-index:3;
  border-radius:8px;
  display:none
}
.bld-preview.show{display:block}
.bld-preview .pv-art{
  position:absolute;
  inset:0;
  opacity:.62
}
.bld-preview .pv-art svg{
  width:100%;
  height:100%;
  display:block;
  overflow:visible
}
.bld-preview:after{
  content:'';
  position:absolute;
  inset:0;
  border-radius:8px;
  border:3px dashed #2f9e62;
  background:#53be8238
}
.bld-preview.bad:after{
  border-color:#d95757;
  background:#e65a5a47
}
#buildHit{
  position:absolute;
  inset:0;
  z-index:5;
  touch-action:none;
  display:none;
  cursor:crosshair
}
.build-bar{margin-top:12px}
.build-bar-row{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(104px,1fr));
  gap:8px
}
.build-bar button,
.bplace-btns button,
.bdpad button{min-height:44px}
.bmode{
  padding:9px 12px;
  border-radius:12px;
  font-weight:700;
  margin:0 0 8px;
  font-size:13px
}
.bmode.build{background:#e3f5e8;color:#226644}
.bmode.move{background:#deebff;color:#2a5791}
.bmode.del{background:#ffe6e6;color:#9f3d3d}
.bplace-info{
  background:#f5faf3;
  border:1px solid #d7e6d6;
  border-radius:12px;
  padding:10px 12px;
  margin-bottom:8px;
  font-weight:700
}
.bplace-info small{
  display:block;
  font-weight:600;
  color:#6a806e
}
.bplace-info .ok{color:#23814f}
.bplace-info .bad{color:#c24545}
.bplace-ctl{
  display:flex;
  gap:10px;
  align-items:stretch;
  margin-bottom:10px
}
.bdpad{
  display:grid;
  grid-template-columns:repeat(3,46px);
  grid-template-rows:repeat(2,46px);
  gap:4px
}
.bdpad button{
  padding:0;
  background:#dbe9d9;
  color:#286641;
  font-size:16px
}
.bdpad .u{grid-column:2;grid-row:1}
.bdpad .l{grid-column:1;grid-row:2}
.bdpad .d{grid-column:2;grid-row:2}
.bdpad .r{grid-column:3;grid-row:2}
.bplace-btns{
  flex:1;
  display:flex;
  flex-direction:column;
  gap:6px
}
.bplace-btns button{flex:1}
.bcat-title{
  font-weight:800;
  color:#286641;
  margin:10px 0 6px
}
.bcat-grid{
  display:grid;
  grid-template-columns:repeat(auto-fill,minmax(150px,1fr));
  gap:8px
}
.bcard{
  display:flex;
  align-items:center;
  gap:8px;
  width:100%;
  padding:8px;
  border:2px solid #dce9d9;
  background:#f9fcf8;
  border-radius:12px;
  text-align:left;
  color:#294332
}
.bcard.sel{
  border-color:#2f9e62;
  background:#eaf8ee
}
.bcard .bthumb{
  flex:none;
  width:50px;
  height:50px
}
.bcard .bthumb svg{
  width:100%;
  height:100%;
  display:block
}
.bcard b{display:block;font-size:13px}
.bcard small{
  display:block;
  color:#6a806e;
  font-weight:600;
  font-size:11px;
  line-height:1.35
}
.bcard .price{color:#2a5791;font-weight:800;font-size:12px}
.bcard .price.short{color:#c24545}
.binfo-art{
  flex:none;
  width:92px;
  height:92px;
  background:#f1f8ef;
  border-radius:14px;
  padding:6px
}
.binfo-art svg{
  width:100%;
  height:100%;
  display:block
}
.binfo-row{
  display:flex;
  justify-content:space-between;
  gap:12px;
  padding:7px 0;
  border-bottom:1px dashed #dce9d9;
  font-size:13px
}
.binfo-row span:first-child{color:#6a806e;flex:none}
.binfo-row span:last-child{font-weight:700;text-align:right}
.bbar-prog{
  height:8px;
  background:#e3eee1;
  border-radius:6px;
  overflow:hidden;
  margin:10px 0 2px
}
.bbar-prog i{
  display:block;
  height:100%;
  width:0;
  background:#4fc27f;
  transition:width .4s linear
}
#bInfoModal .tutorial-actions,
#bWarehouseModal .tutorial-actions{flex-wrap:wrap}
#bInfoModal .tutorial-actions button{min-width:96px;min-height:44px}
#bConfirmModal .tutorial-panel{border:2px solid #e7b8b8}
#bConfirmModal .tutorial-actions button{min-height:46px}
#bConfirmMsg{
  background:#f5faf3;
  padding:13px;
  border-radius:12px;
  margin:12px 0;
  font-weight:700;
  white-space:pre-line
}
.bwh-sum{
  display:grid;
  grid-template-columns:1fr 1fr;
  gap:8px;
  margin:10px 0
}
.bwh-sum div{
  background:#f1f8ef;
  border-radius:12px;
  padding:9px 11px;
  font-size:12px;
  color:#5e7868
}
.bwh-sum b{
  display:block;
  font-size:16px;
  color:#226644
}
.bwh-row{
  display:flex;
  align-items:center;
  gap:10px;
  padding:8px 0;
  border-bottom:1px dashed #dce9d9
}
.bwh-row .bthumb{
  flex:none;
  width:40px;
  height:40px
}
.bwh-row .bthumb svg{width:100%;height:100%;display:block}
.bwh-row .bwh-txt{flex:1;font-size:12px;line-height:1.4}
.bwh-row .bwh-txt b{font-size:13px}
.bwh-row button{padding:8px 10px;min-height:40px}
#bToast{
  position:fixed;
  left:50%;
  bottom:84px;
  transform:translateX(-50%) translateY(18px);
  opacity:0;
  pointer-events:none;
  z-index:1300;
  background:#183323ee;
  color:#fff;
  padding:10px 16px;
  border-radius:14px;
  font-weight:700;
  font-size:13px;
  max-width:min(92vw,420px);
  text-align:center;
  transition:opacity .25s,transform .25s
}
#bToast.show{
  opacity:1;
  transform:translateX(-50%) translateY(0)
}
#bToast.warn{background:#8a3a3aee}
#bToast.good{background:#226644f2}
.field-agent.resting .agent-name:after{content:' 💤'}
@media (max-width:420px){
  .bcat-grid{grid-template-columns:1fr 1fr}
  .bcard{padding:6px;gap:6px}
  .bcard .bthumb{width:40px;height:40px}
}

/* =========================================
   스냅샷 v2.4.0 — 업그레이드 / 낮·밤·날씨 / 쓰다듬기
========================================= */
.bld-lv{
  position:absolute;
  left:2px;
  top:2px;
  background:#fff;
  border:1.5px solid #2f9e62;
  color:#226644;
  font:800 9px/1 sans-serif;
  padding:2px 4px;
  border-radius:8px;
  pointer-events:none
}
.bld.lv3{filter:drop-shadow(0 0 5px #ffd36b)}
.bld.lv3 .bld-lv{border-color:#d9a21b;color:#8a5f00;background:#fff7d6}
#fieldAmbient{
  position:absolute;
  inset:0;
  z-index:1;
  pointer-events:none;
  overflow:hidden;
  transition:background-color .8s
}
.amb-dawn #fieldAmbient{background-color:rgba(255,170,190,.14)}
.amb-dusk #fieldAmbient{background-color:rgba(255,140,60,.17)}
.amb-night #fieldAmbient{background-color:rgba(24,34,92,.30)}
.amb-night .bld[data-type="lamp"],
.amb-dusk .bld[data-type="lamp"],
.amb-night .bld[data-type="pavilion"]{filter:drop-shadow(0 0 7px #ffd36b)}
#fieldAmbient.w-rain{
  background-image:repeating-linear-gradient(105deg,transparent 0 9px,rgba(190,215,245,.6) 9px 10px);
  background-size:60px 60px;
  animation:ambRain .55s linear infinite
}
#fieldAmbient.w-snow{
  background-image:
    radial-gradient(circle at 20% 30%,#fff 0 2px,transparent 3px),
    radial-gradient(circle at 70% 60%,#fff 0 1.6px,transparent 2.6px);
  background-size:42px 42px,57px 57px;
  animation:ambSnow 4s linear infinite
}
@keyframes ambRain{to{background-position:-18px 60px}}
@keyframes ambSnow{to{background-position:12px 42px,-10px 57px}}
#fieldAmbient .ff{
  position:absolute;
  width:5px;
  height:5px;
  border-radius:50%;
  background:#fff6a8;
  box-shadow:0 0 8px 3px #fff6a888;
  animation:ambFly 5s ease-in-out infinite
}
@keyframes ambFly{
  0%,100%{opacity:.15;transform:translate(0,0)}
  50%{opacity:1;transform:translate(10px,-12px)}
}
.pet-fx{
  position:absolute;
  z-index:6;
  pointer-events:none;
  font-size:20px;
  animation:petUp 1s ease-out forwards
}
@keyframes petUp{
  from{opacity:1;transform:translateY(0) scale(.8)}
  to{opacity:0;transform:translateY(-38px) scale(1.25)}
}
.pet-say{
  position:absolute;
  z-index:6;
  pointer-events:none;
  background:#fffffff2;
  border:2px solid #cfe4cf;
  color:#2c5a3d;
  font-weight:800;
  font-size:11px;
  padding:4px 8px;
  border-radius:10px;
  white-space:nowrap;
  transform:translate(-50%,-100%)
}
.exp-panel{
  margin-top:10px;
  background:#f5faf3;
  border:1px solid #d7e6d6;
  border-radius:12px;
  padding:8px 12px;
  font-size:13px
}
.exp-panel summary{cursor:pointer;font-weight:800;color:#286641;min-height:32px;display:flex;align-items:center}
.exp-row{display:flex;align-items:center;gap:8px;padding:7px 0;font-weight:600}
.exp-row input{width:20px;height:20px}
@media (prefers-reduced-motion:reduce){
  #fieldAmbient,#fieldAmbient *,.pet-fx{animation:none!important}
}

/* 26w47b 진행 시스템 */
.mission-row{background:#f7fbf5;border:1px solid #dcebd8;border-radius:12px;padding:11px;margin:8px 0}
.mission-track{height:8px;background:#e4eee1;border-radius:9px;overflow:hidden;margin-top:8px}
.mission-track i{display:block;height:100%;background:linear-gradient(90deg,#a4d66f,#27834d);border-radius:9px}
.collection-icon{font-size:24px}
#progress .mini-stat{min-width:0}
@media(max-width:420px){nav{grid-template-columns:repeat(3,minmax(0,1fr))!important}}

</style>
</head>

<body>

<main>

<header>
  <h1>🌱 떡이 키우기</h1>

  <div class="row">
    <span>떡이를 모으고 키우는 작은 세상</span>
    <button class="light" onclick="openTutorial()">📖 튜토리얼</button>
  </div>

  <div class="stats">
    <span>💧 <b id="water">5,000</b>ml</span>
    <span>🌱 <b id="count">1</b> / <b id="slots">5</b>칸</span>
    <span>🏆 <b id="wins">0</b>승</span>
  </div>
</header>

<nav>
  <button id="nav-farm" onclick="showTab('farm')">🏡 농장</button>
  <button id="nav-field" onclick="showTab('field')">🌿 필드</button>
  <button id="nav-bag" onclick="showTab('bag')">🎒 가방</button>
  <button id="nav-battle" onclick="showTab('battle')">⚔️ 전투</button>
  <button id="nav-minigame" onclick="showTab('minigame')">🎮 미니게임</button>
  <button id="nav-progress" onclick="showTab('progress')">🏅 도전</button>
</nav>

<section id="farm">

  <div class="card">

    <div class="row">

      <button class="light" onclick="move(-1)">
        ◀
      </button>

      <div class="center">
        <h3 id="farmName"></h3>
        <div id="farmInfo" class="muted"></div>
      </div>

      <button class="light" onclick="move(1)">
        ▶
      </button>

    </div>

    <div id="mainTteok" class="farm-scene"></div>

    <div class="triple center" style="margin-top:12px">

      <div>
        ⚔️ 공격력<br>
        <b id="atk"></b>
      </div>

      <div>
        ❤️ 체력<br>
        <b id="hp"></b>
      </div>

      <div>
        🍓 토핑<br>
        <b id="top"></b>
      </div>

    </div>

  </div>

  <div class="card">

    <div class="row">
      <h3>🌱 내 떡이</h3>
      <span id="slotText" class="pill"></span>
    </div>

    <div id="roster"></div>

    <div
      class="row"
      style="
        background:#f1f9ee;
        padding:12px;
        border-radius:12px;
        margin-top:12px
      "
    >

      <div>
        <b>🔓 보유 슬롯 확장</b>
        <div id="slotCost" class="muted"></div>
      </div>

      <button
        id="buySlot"
        class="green"
        onclick="expandSlot()"
      >
        💧 슬롯 +1
      </button>

    </div>

  </div>

  <div class="card">

    <h3>🛠️ 떡이 관리</h3>

    <div class="triple">

      <button
        class="light"
        onclick="toggleHealer()"
      >
        💚 힐러
      </button>

      <button
        class="gold"
        onclick="cycleTopping()"
      >
        🍓 토핑 변경
      </button>

      <button
        class="blue"
        onclick="rename()"
      >
        ✏️ 이름 변경
      </button>

    </div>

    <button
      class="red"
      style="
        width:100%;
        margin-top:9px
      "
      onclick="askSellTteok()"
    >
      💧 선택한 떡이 판매
    </button>

    <div
      id="renameArea"
      class="hidden"
      style="margin-top:12px"
    >

      <input
        type="text"
        maxlength="15"
        id="newName"
        placeholder="떡이 이름"
      >

      <button
        class="green"
        style="margin-top:8px"
        onclick="saveName()"
      >
        변경 완료
      </button>

    </div>

  </div>

  <div class="card">

    <h3>🎁 뽑기와 성장</h3>

    <button
      id="attendance"
      class="green"
      style="
        width:100%;
        margin-bottom:9px
      "
      onclick="claimAttendance()"
    >
      📅 출석 보상
    </button>

    <div class="grid">

      <button
        class="blue"
        onclick="drawTteok()"
      >
        🥚 떡이 뽑기<br>
        1,000ml
      </button>

      <button
        class="blue"
        onclick="drawItem()"
      >
        🎁 아이템 뽑기<br>
        1,000ml
      </button>

      <button
        id="levelUpBtn"
        class="light"
        onclick="levelUp()"
      >
        ⬆️ 레벨업
      </button>

      <button
        class="red"
        onclick="showTab('battle')"
      >
        ⚔️ 출전 인원 선택
      </button>

    </div>

  </div>

</section>

<section
  id="field"
  class="hidden"
>

  <div class="card">

    <h3>🌿 떡이들의 필드</h3>

    <p class="muted">
      보유하신 떡이들이 자유롭게 돌아다닙니다.
      어떤 떡이들은 폴짝폴짝 뛰어다닙니다!
    </p>

    <div id="fieldViewport" style="width:100%;max-width:100%;overflow:hidden;border-radius:14px;box-sizing:border-box">
      <div id="fieldArea" class="field-area">
        <div id="buildLayer" class="build-layer" data-mode="normal"><div id="buildPreview" class="bld-preview"></div></div>
        <div id="buildHit"></div>
      </div>
    </div>
    <div class="row" style="margin-top:10px;gap:8px;flex-wrap:wrap">
      <div class="grow">
        <b>🗺️ 필드 확장</b>
        <div id="fieldExpandInfo" class="muted">현재 필드 10×10 · 확장 0/4단계</div>
      </div>
      <button id="fieldExpandBtn" class="blue" onclick="tteokBuild.expandField()">💧 땅 넓히기 (2,000ml)</button>
    </div>
    <div id="buildBar" class="build-bar">
  <div id="bNormal">
    <div class="build-bar-row">
      <button class="green" onclick="TteokBuild.enterBuild()">🏗️ 건축하기</button>
      <button class="gold" onclick="TteokBuild.enterDelete()">🗑️ 삭제하기</button>
      <button id="bWarehouseBtn" class="blue hidden" onclick="TteokBuild.openWarehouse()">📦 창고</button>
    </div>
    <p class="muted" style="margin:8px 0 0">
      건축물을 터치하면 정보를 볼 수 있어요.
      설치 <b id="bCount">0</b>개 · 시간당 💧 <b id="bRate">0</b>ml 생산
    </p>
  </div>
  <div id="bBuild" class="hidden">
    <div class="bmode build">🏗️ 건축 모드 — 건축물을 고른 뒤 필드 격자를 터치(드래그)하세요. <b>배치 완료</b>를 눌러야 설치됩니다.</div>
  </div>
  <div id="bMove" class="hidden">
    <div class="bmode move" id="bMoveMsg">↔️ 이동 모드</div>
  </div>
  <div id="bDelete" class="hidden">
    <div class="bmode del">🗑️ 삭제 모드 — 삭제할 건축물을 터치하세요. 삭제해도 건축 비용은 환불되지 않습니다.</div>
    <div class="build-bar-row">
      <button class="light" onclick="TteokBuild.exitMode()">✔ 삭제 모드 종료</button>
      <button class="red" onclick="TteokBuild.deleteAll()">🧨 전체 삭제</button>
    </div>
  </div>
  <div id="bPlace" class="hidden">
    <div class="bplace-info" id="bPlaceInfo"></div>
    <div class="bplace-ctl">
      <div class="bdpad" aria-label="위치 미세 조정">
        <button class="u" onclick="TteokBuild.nudge(0,-1)" aria-label="위로">▲</button>
        <button class="l" onclick="TteokBuild.nudge(-1,0)" aria-label="왼쪽">◀</button>
        <button class="d" onclick="TteokBuild.nudge(0,1)" aria-label="아래로">▼</button>
        <button class="r" onclick="TteokBuild.nudge(1,0)" aria-label="오른쪽">▶</button>
      </div>
      <div class="bplace-btns">
        <button id="bConfirmBtn" class="green" onclick="TteokBuild.commit()">✅ 배치 완료</button>
        <button id="bCancelBtn" class="light" onclick="TteokBuild.cancelPlace()">취소</button>
      </div>
    </div>
  </div>
  <div id="bCatalogWrap" class="hidden">
    <div id="bCatalog"></div>
    <div class="build-bar-row" style="margin-top:10px">
      <button class="light" onclick="TteokBuild.exitMode()">✔ 건축 종료</button>
    </div>
  </div>
</div>


    <div class="field-note">
      🔒 떡이들은 울타리 안에서만 움직입니다.
      떡이가 늘어나면 필드에도 함께 등장합니다.
    </div>

    <div
      class="row"
      style="margin-top:12px"
    >

      <span
        class="pill"
        id="fieldCount"
      ></span>

      <button id="btnShuffle" class="light" onclick="resetFieldPositions()">
        ↻ 위치 섞기
      </button>

    </div>

  </div>

</section>

<section
  id="bag"
  class="hidden"
>

  <div class="card">

    <h3>🎒 아이템 가방</h3>

    <p class="muted">
      선택하신 떡이에게 아이템을 사용할 수 있습니다.
    </p>

    <div
      class="grid"
      id="bagItems"
    ></div>

  </div>

</section>

<section
  id="battle"
  class="hidden"
>

  <div class="card">

    <div class="row">

      <h3>🛡️ 전투 출전 인원</h3>

      <span
        class="pill"
        id="teamCount"
      >
        0/5명 선택
      </span>

    </div>

    <p class="muted">
      보유한 떡이 중 1~5마리를 선택해
      전투에 출전시킬 수 있습니다.
      선택한 떡이만 싸우며 힐러 능력도
      출전한 떡이에게 적용됩니다.
      힐러는 한 팀에 최대 2마리까지 효과가 있습니다.
    </p>

    <p
      id="powerInfo"
      class="muted"
      style="margin:6px 0;font-weight:700"
    ></p>
    <div
      id="teamList"
      class="battle-team-list"
    ></div>

    <button
      id="battleStart"
      class="green"
      style="
        width:100%;
        margin-top:10px
      "
      onclick="startBattle()"
    >
      ⚔️ 선택한 군단으로 전투 시작
    </button>

  </div>

  <div class="card">

    <div class="row">

      <h3>⚔️ 군단 전투</h3>

      <span
        id="clock"
        class="pill"
      >
        0 / 30초
      </span>

    </div>

    <p class="muted">
      30초가 지나면 남아 있는 HP의 합계를
      비교해 승패를 결정합니다.
    </p>

    <div
      id="battleStage"
      class="battle-stage"
    >

      <div
        class="arena"
        style="background:#fff3f2"
      >

        <div class="row">

          <b>🔴 적군</b>

          <span id="enemyHp">
            대기 중
          </span>

        </div>

        <div class="hpbar">

          <div
            id="enemyBar"
            class="hpfill"
            style="
              width:100%;
              background:#df6e6e
            "
          ></div>

        </div>

        <div
          id="enemies"
          class="fighters"
        ></div>

      </div>

      <div
        id="effect"
        class="center"
        style="
          min-height:28px;
          color:#ba6d2c;
          font-weight:800;
          margin:8px
        "
      >
        VS
      </div>

      <div class="arena">

        <div class="row">

          <b>🟢 아군</b>

          <span id="allyCount"></span>

        </div>

        <div
          id="allies"
          class="fighters"
        ></div>

      </div>

      <div
        id="fxLayer"
        class="fx-layer"
        aria-hidden="true"
      ></div>

    </div>

    <div
      id="result"
      class="center"
      style="
        font-size:18px;
        font-weight:800;
        margin:12px 0
      "
    ></div>

    <h3 style="margin-top:10px">
      ✨ 떡이별 특수 공격
    </h3>

    <p class="muted">
      각 떡이의 특수 공격은 독립적으로 충전되며,
      5초마다 사용할 수 있습니다.
    </p>

    <div
      id="skills"
      class="skill-list"
    ></div>

    <div
      class="grid"
      style="margin-top:10px"
    >

      <button
        class="light"
        onclick="showTab('farm')"
      >
        🏡 마을로
      </button>

      <button
        class="blue"
        onclick="showTab('battle')"
      >
        🛡️ 군단 편성
      </button>

    </div>

  </div>

  <div
    id="battleLog"
    class="card muted"
  >
    전투 대기 중
  </div>

</section>

<section
  id="minigame"
  class="hidden"
>

  <div class="card">

    <div class="row">
      <h3>🎮 미니게임</h3>
      <span class="pill">점프맵 첫 클리어 💧100ml</span>
    </div>

    <p class="muted">
      점프맵 스테이지를 처음 클리어할 때마다 물 100ml를 받습니다.
      진행 상황은 이 브라우저에 자동 저장됩니다.
    </p>

    <div class="grid" style="margin-bottom:12px">
      <div class="mini-stat">클리어한 스테이지<b id="jumpClear">0 / 100</b></div>
      <div class="mini-stat">누적 물 보상<b id="jumpReward">0ml</b></div>
    </div>

    <div id="miniMenu">
      <button
        class="green"
        style="width:100%"
        onclick="stopBattleGame();startJumpGame()"
      >
        🌱 점프맵 미니게임 가기
      </button>
      <button
        class="green"
        style="width:100%;margin-top:8px"
        onclick="startBattleGame()"
      >
        ⚔️ 떡이 전투 가기
      </button>
    </div>

    <div id="battleBox" class="hidden">
      <div class="row">
        <b>⚔️ 떡이 전투</b>
        <button class="light" onclick="stopBattleGame()">← 미니게임 목록</button>
      </div>
      <div id="battleFrameHost" style="margin-top:9px"></div>
      <div class="muted" style="margin-top:7px">
        승리하면 물 100ml를 받습니다. 진행 상황은 이 브라우저에 자동 저장됩니다.
      </div>
    </div>
    <div id="jumpBox" class="hidden">

      <div class="row">
        <b>🌱 새싹 슬라임 점프맵</b>
        <button class="light" onclick="stopJumpGame()">← 미니게임 목록</button>
      </div>

      <div id="jumpFrameHost" style="margin-top:9px"></div>

      <div class="muted" style="margin-top:7px">
        이미 보상을 받은 스테이지는 다시 깨도 물이 추가로 지급되지 않습니다.
      </div>

    </div>

  </div>

</section>

<section id="progress" class="hidden">
  <div class="card">
    <div class="row"><h3>📅 오늘의 임무</h3><span class="pill" id="dailyDate"></span></div>
    <p class="muted">매일 자정에 진행도가 초기화됩니다. 임무를 완료하면 물을 받을 수 있습니다.</p>
    <div id="dailyMissions"></div>
  </div>
  <div class="card">
    <div class="row"><h3>🏅 업적</h3><span class="pill" id="achievementCount">0 / 0</span></div>
    <p class="muted">조건을 달성한 뒤 보상을 직접 수령하세요.</p>
    <div id="achievementList"></div>
  </div>
  <div class="card">
    <h3>📊 나의 기록</h3>
    <div id="recordSummary" class="grid"></div>
  </div>

</section>

<div
  id="message"
  role="status"
>
  💬 떡이 키우기에 오신 것을 환영합니다!
</div>

<div style="display:flex;align-items:center;gap:12px;margin-top:10px;flex-wrap:wrap">
  <button
    class="light"
    onclick="resetGame()"
  >
    게임 초기화
  </button>
  <span class="muted" id="gameVersion" style="font-weight:700">떡이 키우기 3.0.0 · 26w47d</span>
</div>

<footer class="bottom">
  게임 데이터는 현재 브라우저에 저장됩니다.
</footer>

</main>

<div
  id="tutorialModal"
  class="tutorial-overlay hidden"
  role="dialog"
  aria-modal="true"
  aria-labelledby="tutorialTitle"
>

  <div class="tutorial-panel">

    <div class="row">

      <h2 id="tutorialTitle">
        🌱 떡이 키우기
      </h2>

      <span
        class="pill"
        id="tutorialPageCount"
      >
        1 / 7
      </span>

    </div>

    <div id="tutorialPageContent"></div>

    <div class="tutorial-actions">

      <button
        id="tutorialPrev"
        class="light"
        onclick="tutorialPrev()"
      >
        이전
      </button>

      <button
        id="tutorialNext"
        class="green"
        onclick="tutorialNext()"
      >
        다음
      </button>

    </div>

  </div>

</div>

<div
  id="sellModal"
  class="tutorial-overlay hidden"
  role="dialog"
  aria-modal="true"
  aria-labelledby="sellTitle"
>

  <div class="tutorial-panel">

    <h2 id="sellTitle">
      💧 떡이 판매 확인
    </h2>

    <div id="sellMessage"></div>

    <p class="muted">
      판매하면 해당 떡이는 군단에서 사라지며,
      되돌릴 수 없습니다.
    </p>

    <div class="tutorial-actions">

      <button
        class="light"
        onclick="closeSellModal()"
      >
        취소
      </button>

      <button
        class="red"
        onclick="confirmSellTteok()"
      >
        판매하기
      </button>

    </div>

  </div>

</div>

<div
  id="bInfoModal"
  class="tutorial-overlay hidden"
  role="dialog"
  aria-modal="true"
  aria-labelledby="bInfoTitle"
>
  <div class="tutorial-panel">
    <div class="row" style="align-items:flex-start;gap:12px;justify-content:flex-start">
      <div id="bInfoArt" class="binfo-art"></div>
      <div style="flex:1">
        <h2 id="bInfoTitle" style="margin:0 0 6px"></h2>
        <span class="pill" id="bInfoKind"></span>
      </div>
    </div>
    <div id="bInfoRows" style="margin-top:10px"></div>
    <div id="bInfoProg" class="bbar-prog hidden"><i></i></div>
    <div id="bInfoNote" class="muted" style="margin-top:6px"></div>
    <div class="tutorial-actions">
      <button class="light" onclick="TteokBuild.closeInfo()">닫기</button>
      <button id="bInfoWh" class="blue hidden" onclick="TteokBuild.openWarehouseFromInfo()">📦 창고 열기</button>
      <button id="bInfoUp" class="green hidden" onclick="TteokBuild.upgradeFromInfo()">⬆️ 업그레이드</button>
      <button class="blue" onclick="TteokBuild.moveFromInfo()">↔️ 이동</button>
      <button class="red" onclick="TteokBuild.deleteFromInfo()">🗑️ 삭제하기</button>
    </div>
  </div>
</div>
<div
  id="bWarehouseModal"
  class="tutorial-overlay hidden"
  role="dialog"
  aria-modal="true"
  aria-labelledby="bWhTitle"
>
  <div class="tutorial-panel">
    <h2 id="bWhTitle">📦 창고</h2>
    <p class="muted" style="margin:0">설치한 건축물과 생산 현황을 한눈에 확인해요.</p>
    <div id="bWhBody"></div>
    <div class="tutorial-actions">
      <button class="light" onclick="TteokBuild.closeWarehouse()">닫기</button>
    </div>
  </div>
</div>
<div
  id="bConfirmModal"
  class="tutorial-overlay hidden"
  role="dialog"
  aria-modal="true"
  aria-labelledby="bConfirmTitle"
>
  <div class="tutorial-panel">
    <h2 id="bConfirmTitle"></h2>
    <div id="bConfirmMsg"></div>
    <p class="muted" id="bConfirmSub"></p>
    <div class="tutorial-actions">
      <button class="light" id="bConfirmCancel">취소</button>
      <button class="red" id="bConfirmOk">확인</button>
    </div>
  </div>
</div>
<div id="bToast" role="status" aria-live="polite"></div>
<script>

const KEY='sprout_tteok_army_v3';

const MAX_SLOTS=20;

const GRADES={
  '보통':1,
  '희귀':1.5,
  '신화':2.2,
  '전설':3
};

const TOPS=[
  '없음',
  '딸기(불)',
  '멜론(풀)',
  '블루베리(물)'
];

const TOPITEM={
  '딸기(불)':'딸기토핑',
  '멜론(풀)':'멜론토핑',
  '블루베리(물)':'블루베리토핑'
};

const ITEMS=[
  '회복약',
  '딸기토핑',
  '멜론토핑',
  '블루베리토핑',
  '레벨업권'
];

const EMOJI=[
  '🧪',
  '🍓',
  '🍈',
  '🫐',
  '⬆️'
];

const $=
  id=>
  document.getElementById(id);

const rand=
  (a,b)=>
  Math.floor(
    Math.random()*(b-a+1)
  )+a;

const safe=
  text=>
  String(text).replace(
    /[&<>"']/g,
    c=>({
      '&':'&amp;',
      '<':'&lt;',
      '>':'&gt;',
      '"':'&quot;',
      "'":'&#39;'
    })[c]
  );

/* =========================================
   밸런스 설정 (숫자만 바꿔서 조정하세요)
========================================= */
const MAX_HEALERS=2;            /* 한 팀에서 효과가 있는 힐러 수 */
const ENEMY_START_POWER=1;      /* 0승일 때 적 전투력 (보통 LV.1 = 1) */
const ENEMY_POWER_PER_WIN=0.28; /* 1승마다 오르는 적 전투력 */
const ENEMY_MAX_POWER=15;       /* 적 전투력 상한 (전설 LV.5 = 15) */
const ENEMY_POWER_JITTER=15;    /* 적마다 ±% 편차 */
const WIN_BONUS_PER_POWER=40;   /* 승리 보상: 적 평균 전투력 1당 추가 물(ml) */
const CRIT_CHANCE=25;           /* 상성 치명타 확률(%) */
const CRIT_MULT=2;              /* 치명타 = 일반 특수공격 × 이 값 */
const CRIT_MAX_HP_RATIO=0.4;    /* 치명타 피해 상한 = 대상 최대 체력 × 이 값 */

/* 전투력 = 레벨 × 등급 배율 (공격력·체력 공식과 동일) */
function enemyPowerTarget(){
  return Math.min(
    ENEMY_MAX_POWER,
    ENEMY_START_POWER+(Number(game.wins)||0)*ENEMY_POWER_PER_WIN
  );
}
/* 적 등급 사다리: 전투력이 오를수록 등급·레벨이 자연스럽게 올라갑니다 */
const ENEMY_LADDER=[
  ['보통',1],['보통',2],['보통',3],['보통',4],['보통',5],
  ['희귀',4],['희귀',5],
  ['신화',4],['신화',5],
  ['전설',4],['전설',5]
];
function enemyTierFor(power){
  let best=null;
  for(const [grade,level] of ENEMY_LADDER){
    const pw=level*GRADES[grade];
    const diff=Math.abs(pw-power);
    if(!best||diff<best.diff){
      best={grade,level,power:pw,diff};
    }
  }
  return best;
}

/* 출전 팀(인덱스 배열)에서 실제로 효과가 있는 힐러 */
function activeHealerIdx(team){
  return team
    .filter(i=>game.inv[i]&&game.inv[i].healer)
    .slice(0,MAX_HEALERS);
}
function lineupHealerCount(){
  return game.lineup
    .filter(i=>game.inv[i]&&game.inv[i].healer)
    .length;
}

/* 치명타 피해: 일반 피해의 CRIT_MULT배, 단 대상 최대 체력의 일정 비율을 넘지 않음 */
function critDamage(normal,target){
  return Math.max(
    normal,
    Math.min(
      Math.round(normal*CRIT_MULT),
      Math.round(target.maxHp*CRIT_MAX_HP_RATIO)
    )
  );
}

/* 출전 팀 전투력 / 다음 적 전투력 / 힐러 수 표시 */
function renderPowerInfo(){
  const el=$('powerInfo');
  if(!el){return;}
  const team=
    game.lineup
      .map(i=>game.inv[i])
      .filter(Boolean);
  const mine=
    team.length
    ?
    team.reduce(
      (sum,t)=>
      sum+(Number(t.level)||1)*(GRADES[t.grade]||1),
      0
    )/team.length
    :
    0;
  el.textContent=
    `🛡️ 내 팀 평균 전투력 ${mine.toFixed(1)} · ⚔️ 다음 적 약 ${enemyPowerTarget().toFixed(1)} · 💚 힐러 ${lineupHealerCount()}/${MAX_HEALERS}`;
}

function stats(t){

  const b=
    GRADES[t.grade] || 1;

  t.atk=
    Math.floor(
      10*t.level*b
    );

  t.maxHp=
    Math.floor(
      100*t.level*b
    );

  t.hp=
    t.maxHp;

}

function make(
  name,
  grade
){

  const t={
    name,
    grade,
    level:1,
    topping:'없음',
    healer:false
  };

  stats(t);

  return t;

}

function fresh(){

  return{
    water:5000,
    slots:5,

    inv:[
      make(
        '기본 떡이',
        '보통'
      )
    ],

    items:[],
    selected:0,
    lineup:[0],
    wins:0,
    day:1,
    claimedDate:'',
    needHeal:false,
    pvpWins:0,
    jumpClaimed:{},
 buildings:[],
 fieldLevel:0,
 exp:{ambient:true,pet:true},
 pet:{day:'',count:0},
 buildSys:{version:1,nextId:1,lastSyncAt:0}
 };

}

let game=
  fresh();


/*
 기존 저장 데이터 불러오기

 초월 5성 → 신화 LV.5
 최고 레벨 → 전설 LV.5

 기존 HP 비율은 유지하면서
 공격력과 최대체력을 새 등급 기준으로 다시 계산합니다.
*/

try{

  const old=
    JSON.parse(
      localStorage.getItem(KEY)
    );

  if(
    old &&
    Array.isArray(old.inv) &&
    old.inv.length
  ){

    game={
      ...game,
      ...old
    };


    game.slots=
      Math.min(
        MAX_SLOTS,

        Math.max(
          5,
          game.slots || 5,
          game.inv.length
        )
      );


    game.inv.forEach(
      t=>{

        const oldMax=
          Number(
            t.maxHp
          );

        const oldHp=
          Number(
            t.hp
          );


        const hpRatio=

          Number.isFinite(oldMax) &&
          oldMax>0 &&
          Number.isFinite(oldHp)

          ?

          Math.max(
            0,
            Math.min(
              1,
              oldHp/oldMax
            )
          )

          :

          1;


        if(
          t.topping==='소다(물)'
        ){

          t.topping=
            '블루베리(물)';

        }


        if(
          t.grade==='초월 5성'
        ){

          t.grade='신화';
          t.level=5;

        }


        if(
          t.grade==='최고 레벨'
        ){

          t.grade='전설';
          t.level=5;

        }


        if(
          ![
            '보통',
            '희귀',
            '신화',
            '전설'
          ].includes(
            t.grade
          )
        ){

          t.grade=
            '보통';

        }


        t.level=
          Math.max(
            1,
            Math.min(
              5,
              Number(t.level)||1
            )
          );


        if(
          typeof t.healer!=='boolean'
        ){

          t.healer=
            !!t.is_healer;

        }


        const b=
          GRADES[t.grade]||1;


        t.atk=
          Math.floor(
            10*t.level*b
          );


        t.maxHp=
          Math.floor(
            100*t.level*b
          );


        t.hp=
          Math.max(
            0,
            Math.min(
              t.maxHp,

              Math.round(
                t.maxHp*hpRatio
              )
            )
          );

      }
    );


    game.items=
      (
        game.items || []
      ).map(
        x=>
        x==='소다토핑'
        ?
        '블루베리토핑'
        :
        x
      );


    game.lineup=
      Array.isArray(
        game.lineup
      )

      ?

      game.lineup

      :

      [0];


    game.lineup=
      [
        ...new Set(
          game.lineup.filter(
            i=>
            Number.isInteger(i) &&
            i>=0 &&
            i<game.inv.length
          )
        )
      ].slice(
        0,
        5
      );


    game.selected=
      Math.max(
        0,
        Math.min(
          game.inv.length-1,
          game.selected||0
        )
      );

  }

}catch(e){}


let battle=null;
let battleTimer=null;
let currentTab='farm';


function save(){

  try{

    localStorage.setItem(
      KEY,
      JSON.stringify(game)
    );

  }catch(e){}

}


function log(m){

  $('message')
    .textContent=
    '💬 '+m;

}


function chosen(){

  return(
    game.inv[
      game.selected
    ]
    ||
    game.inv[0]
  );

}


function slotPrice(){

  return(
    game.slots-3
  )*1000;

}


/* =========================================
   떡이 SVG
========================================= */

function tteokSVG(
  t,
  enemy=false,
  width=150
){

  const top=
    t.topping ||
    '없음';

  let fruit='';


  if(
    top==='딸기(불)'
  ){

    fruit=`
    <g transform="translate(99 33)">

      <path
        d="M0 1Q-13 -4 -11 10Q-8 24 0 27Q8 24 11 10Q13 -4 0 1Z"
        fill="#ee555a"
        stroke="#222"
        stroke-width="2"
      />

      <path
        d="M-10 2L-4 -4L0 2L5 -4L10 2"
        fill="#4aaf55"
        stroke="#222"
        stroke-width="1.5"
      />

      <g fill="#ffe6ae">
        <circle cx="-5" cy="9" r="1.4"/>
        <circle cx="5" cy="10" r="1.4"/>
        <circle cy="18" r="1.4"/>
      </g>

    </g>
    `;

  }


  if(
    top==='멜론(풀)'
  ){

    fruit=`
    <g transform="translate(104 40)">

      <circle
        r="17"
        fill="#b8da89"
        stroke="#222"
        stroke-width="2"
      />

      <path
        d="
          M-14 -8Q0 3 14 -8
          M-15 1Q0 11 15 1
          M-12 9Q0 17 12 9
          M-7 -15Q-15 0 -7 15
          M7 -15Q15 0 7 15
        "
        fill="none"
        stroke="#83ad61"
        stroke-width="2"
      />

    </g>
    `;

  }


  if(
    top==='블루베리(물)'
  ){

    fruit=`
    <g
      stroke="#222"
      stroke-width="2"
    >

      <circle
        cx="99"
        cy="43"
        r="12"
        fill="#556ccf"
      />

      <circle
        cx="115"
        cy="40"
        r="12"
        fill="#5369bd"
      />

      <circle
        cx="109"
        cy="53"
        r="11"
        fill="#3e56ad"
      />

      <path
        d="M111 28L115 23"
        stroke="#3e874f"
        stroke-width="3"
      />

    </g>
    `;

  }


  const leaf=
    enemy
    ?
    '#c27a7a'
    :
    '#67bb75';


  const level=
    enemy
    ?
    1
    :
    Math.max(
      1,
      Math.min(
        5,
        Number(t.level)||1
      )
    );


  let growth='';


  if(
    !enemy &&
    level>=2
  ){

    growth+=`

    <path
      d="M91 49Q91 25 91 3"
      stroke="#222"
      stroke-width="7"
      fill="none"
      stroke-linecap="round"
    />

    <path
      d="M91 23Q70 4 59 12Q60 31 91 30Z"
      fill="${leaf}"
      stroke="#222"
      stroke-width="6"
      stroke-linejoin="round"
    />

    <path
      d="M91 13Q108 -7 123 1Q123 20 91 23Z"
      fill="${leaf}"
      stroke="#222"
      stroke-width="6"
      stroke-linejoin="round"
    />

    `;

  }


  if(
    !enemy &&
    level>=3
  ){

    growth+=`

    <path
      d="M91 9Q112 -10 132 -19"
      stroke="#222"
      stroke-width="6"
      fill="none"
      stroke-linecap="round"
    />

    <path
      d="M119 -13Q127 -34 145 -31Q151 -13 119 -13Z"
      fill="${leaf}"
      stroke="#222"
      stroke-width="6"
      stroke-linejoin="round"
    />

    `;

  }


  if(
    !enemy &&
    level===4
  ){

    growth+=`

    <path
      d="M91 4L91 -28"
      stroke="#222"
      stroke-width="5"
      fill="none"
      stroke-linecap="round"
    />

    <path
      d="M91 -28Q73 -43 82 -55Q91 -61 91 -43Q101 -61 110 -55Q119 -43 91 -28Z"
      fill="#f3a9c1"
      stroke="#222"
      stroke-width="4"
      stroke-linejoin="round"
    />

    `;

  }


  if(
    !enemy &&
    level>=5
  ){

    growth+=`

    <path
      d="M91 4L91 -31"
      stroke="#222"
      stroke-width="6"
      fill="none"
      stroke-linecap="round"
    />

    <g
      transform="translate(91 -39)"
      stroke="#222"
      stroke-width="3"
    >

      <ellipse
        cy="-13"
        rx="8"
        ry="14"
        fill="#ffcf55"
      />

      <ellipse
        cy="13"
        rx="8"
        ry="14"
        fill="#ffcf55"
      />

      <ellipse
        cx="-13"
        rx="14"
        ry="8"
        fill="#ffcf55"
      />

      <ellipse
        cx="13"
        rx="14"
        ry="8"
        fill="#ffcf55"
      />

      <ellipse
        cx="-9"
        cy="-9"
        rx="7"
        ry="12"
        transform="rotate(-45 -9 -9)"
        fill="#ffd978"
      />

      <ellipse
        cx="9"
        cy="-9"
        rx="7"
        ry="12"
        transform="rotate(45 9 -9)"
        fill="#ffd978"
      />

      <circle
        r="8"
        fill="#8b5b32"
      />

    </g>

    `;

  }


  return`

  <svg
    viewBox="0 -68 180 198"
    width="${width}"
    aria-label="레벨 ${level} 떡이"
    style="
      display:block;
      max-width:100%;
      overflow:visible
    "
  >

    <ellipse
      cx="91"
      cy="120"
      rx="63"
      ry="5"
      fill="#79977b"
      opacity=".16"
    />

    <path
      d="M91 53L80 20"
      stroke="#222"
      stroke-width="9"
      fill="none"
      stroke-linecap="round"
    />

    <ellipse
      cx="61"
      cy="18"
      rx="27"
      ry="15"
      transform="rotate(8 61 18)"
      fill="${leaf}"
      stroke="#222"
      stroke-width="8"
    />

    <ellipse
      cx="109"
      cy="15"
      rx="25"
      ry="15"
      transform="rotate(-10 109 15)"
      fill="${leaf}"
      stroke="#222"
      stroke-width="8"
    />

    ${growth}

    <path
      d="
        M34 69
        Q40 47 81 48
        Q122 40 151 67
        Q170 91 143 108
        Q98 130 49 108
        Q12 98 34 69Z
      "
      fill="#fffefa"
      stroke="#222"
      stroke-width="7"
      stroke-linejoin="round"
    />

    ${
      enemy

      ?

      `
      <path
        d="
          M65 81L75 85
          M116 79L106 83
        "
        stroke="#222"
        stroke-width="5"
        stroke-linecap="round"
      />
      `

      :

      `
      <circle
        cx="66"
        cy="83"
        r="5"
        fill="#222"
      />

      <circle
        cx="116"
        cy="77"
        r="5"
        fill="#222"
      />
      `
    }

    ${fruit}

  </svg>

  `;

}


/* =========================================
   화면
========================================= */

function showTab(tab){

  currentTab=
    tab;

  if(
    tab!=='minigame' &&
    typeof stopJumpGame==='function'
  ){

    stopJumpGame();

  }

  if(
    tab==='minigame' &&
    typeof jumpRefresh==='function'
  ){

    jumpRefresh();

  }


  for(
    const t of [
      'farm',
      'field',
      'bag',
      'battle',
      'minigame'
    ]
  ){

    $(t).classList.toggle(
      'hidden',
      t!==tab
    );

    $('nav-'+t)
      .classList.toggle(
        'active',
        t===tab
      );

  }

  render();

  if(
    tab==='field'
  ){

    syncField();

  }

}


function render(){

  const t=
    chosen();


  $('water')
    .textContent=
    game.water.toLocaleString();


  $('count')
    .textContent=
    game.inv.length;


  $('slots')
    .textContent=
    game.slots;


  $('wins')
    .textContent=
    game.wins;


  $('farmName')
    .textContent=
    t.name+'의 농장';


  $('farmInfo')
    .textContent=
    t.grade+
    ' · LV.'+
    t.level+
    (
      t.healer
      ?
      ' · 힐러'
      :
      ''
    );


  $('mainTteok')
    .innerHTML=
    tteokSVG(
      t,
      false,
      187
    );


  $('atk')
    .textContent=
    t.atk;


  $('hp')
    .textContent=
    t.hp+
    '/'+
    t.maxHp;


  $('top')
    .textContent=
    t.topping;


  $('slotText')
    .textContent=
    game.inv.length+
    ' / '+
    game.slots+
    '칸';


  $('slotCost')
    .textContent=

    game.slots>=MAX_SLOTS

    ?

    '최대 20칸'

    :

    `다음 슬롯: ${slotPrice().toLocaleString()}ml`;


  $('buySlot')
    .disabled=

    game.slots>=MAX_SLOTS

    ||

    game.water<slotPrice();


  $('buySlot')
    .textContent=

    game.slots>=MAX_SLOTS

    ?

    '최대 확장 완료'

    :

    '💧 슬롯 +1';


  $('roster')
    .innerHTML=

    Array.from(
      {
        length:
          game.slots
      },

      (_,i)=>{

        const u=
          game.inv[i];


        return u

        ?

        `
        <button
          class="
            unit
            ${
              game.selected===i
              ?
              'selected'
              :
              ''
            }
          "
          data-roster="${i}"
        >

          ${
            tteokSVG(
              u,
              false,
              65
            )
          }

          <div class="grow">

            <b>
              ${safe(u.name)}
              ${u.healer?'💚':''}
            </b>

            <div class="muted truncate">
              ${u.grade}
              · LV.${u.level}
              · ${u.topping}
            </div>

            <div class="muted">
              ATK ${u.atk}
              · HP
              ${Math.max(0,u.hp)}
              /
              ${u.maxHp}
            </div>

          </div>

        </button>
        `

        :

        `
        <div
          class="unit muted"
          style="padding:12px"
        >
          ＋ 빈 슬롯 ${i+1}
        </div>
        `;

      }

    ).join('');


  document
    .querySelectorAll(
      '[data-roster]'
    )
    .forEach(
      el=>

      el.onclick=
      ()=>{

        game.selected=
          Number(
            el.dataset.roster
          );

        save();

        render();

      }
    );


  const date=
    new Date()
      .toLocaleDateString(
        'en-CA'
      );


  $('attendance')
    .disabled=

    game.claimedDate===date

    ||

    game.day>50;


  $('attendance')
    .textContent=

    game.claimedDate===date

    ?

    '✅ 오늘 출석 완료'

    :

    `📅 ${game.day}일차 출석 (+물 ${game.day===1?500:100}ml · 회복약 5개)`;


  const levelCost=
    t.level*200;


  $('levelUpBtn')
    .disabled=

    t.level>=5

    ||

    game.water<levelCost;


  $('levelUpBtn')
    .innerHTML=

    t.level>=5

    ?

    '⭐ LV.5 최고 레벨'

    :

    `⬆️ 레벨업<br>💧 ${levelCost.toLocaleString()}ml`;


  $('bagItems')
    .innerHTML=

    ITEMS.map(
      (
        item,
        i
      )=>{

        const n=
          game.items.filter(
            x=>x===item
          ).length;


        return`

        <button
          class="light"
          data-item="${item}"
          ${n?'':'disabled'}
        >

          ${EMOJI[i]}
          ${item}

          <br>

          × ${n}

        </button>

        `;

      }
    ).join('');


  document
    .querySelectorAll(
      '[data-item]'
    )
    .forEach(
      el=>

      el.onclick=
      ()=>useItem(
        el.dataset.item
      )
    );


  renderTeam();
  renderBattle();


  if(
    currentTab==='field'
  ){

    syncField();

  }

}


/* =========================================
   농장 기능
========================================= */

function move(dir){

  game.selected=
    (
      game.selected+
      dir+
      game.inv.length
    )
    %
    game.inv.length;

  save();
  render();

}


function expandSlot(){

  if(
    game.slots>=MAX_SLOTS
  ){

    return log(
      '최대 20칸까지 확장할 수 있습니다.'
    );

  }


  const p=
    slotPrice();


  if(
    game.water<p
  ){

    return log(
      `물 ${p.toLocaleString()}ml가 필요합니다.`
    );

  }


  game.water-=p;
  game.slots++;


  log(
    `슬롯을 확장했습니다! 최대 ${game.slots}마리를 보유할 수 있습니다.`
  );


  save();
  render();

}


function claimAttendance(){

  const today=
    new Date()
      .toLocaleDateString(
        'en-CA'
      );


  if(
    game.claimedDate===today
  ){

    return log(
      '오늘은 이미 출석했습니다.'
    );

  }


  if(
    game.day>50
  ){

    return log(
      '50일 출석 미션을 완료했습니다!'
    );

  }


  const n=
    game.day===1
    ?
    500
    :
    100;


  game.water+=n;


  game.items.push(
    ...Array(5)
      .fill(
        '회복약'
      )
  );


  game.claimedDate=
    today;


  game.day++;


  log(
    `출석 완료! 물 ${n}ml와 회복약 5개를 받았습니다.`
  );


  save();
  render();

}


function drawTteok(){

  if(
    game.water<1000
  ){

    return log(
      '물 1,000ml가 필요합니다.'
    );

  }


  if(
    game.inv.length>=game.slots
  ){

    return log(
      '보유 슬롯이 가득 찼습니다. 슬롯을 확장해 주세요.'
    );

  }


  game.water-=1000;


  const n=
    rand(
      1,
      100
    );


  let msg='';


  if(
    n<=10
  ){

    game.water+=500;

    msg=
      '꽝! 물 500ml를 돌려받았습니다.';

  }

  else if(
    n<=98
  ){

    const grade=

      n<=60

      ?

      '보통'

      :

      n<=80

      ?

      '희귀'

      :

      n<=95

      ?

      '신화'

      :

      '전설';


    game.inv.push(
      make(
        grade+' 떡이',
        grade
      )
    );


    msg=
      `${grade} 떡이를 획득했습니다!`;

  }

  else{

    const room=
      game.slots-
      game.inv.length;


    const grades=
      [
        '보통',
        '희귀',
        '신화',
        '전설'
      ].slice(
        -room
      );


    grades.forEach(
      g=>

      game.inv.push(
        make(
          g+' 떡이',
          g
        )
      )
    );


    msg=
      '울트라 팩! '+
      grades.join(', ')+
      ' 획득!';

  }


  log(
    `[${n}] ${msg}`
  );


  save();
  render();

}


function drawItem(){

  if(
    game.water<1000
  ){

    return log(
      '물 1,000ml가 필요합니다.'
    );

  }


  game.water-=1000;


  const item=
    ITEMS[
      rand(
        0,
        ITEMS.length-1
      )
    ];


  game.items.push(
    item
  );


  log(
    `${item}을(를) 획득했습니다!`
  );


  save();
  render();

}


function levelUp(){

  const t=
    chosen();


  if(
    t.level>=5
  ){

    return log(
      `${t.name}은(는) 이미 최고 레벨입니다.`
    );

  }


  const p=
    t.level*200;


  if(
    game.water<p
  ){

    return log(
      `레벨업에 물 ${p.toLocaleString()}ml가 필요합니다.`
    );

  }


  game.water-=p;

  t.level++;

  stats(t);


  log(

    t.level===5

    ?

    `${t.name}이(가) LV.5 최고 레벨에 도달했습니다!`

    :

    `${t.name}이(가) LV.${t.level}이 되었습니다!`

  );


  save();
  render();

}


function toggleHealer(){
  const t=
    chosen();
  if(!t.healer){
    const idx=
      game.inv.indexOf(t);
    if(
      game.lineup.includes(idx) &&
      lineupHealerCount()>=MAX_HEALERS
    ){
      return log(
        `힐러는 한 팀에 최대 ${MAX_HEALERS}마리까지만 둘 수 있습니다. 출전에서 빼거나 다른 힐러를 해제해 주세요.`
      );
    }
  }
  t.healer=
    !t.healer;


  log(
    `${t.name}의 힐러 설정이 ${t.healer?'활성화':'해제'}되었습니다.`
  );


  save();
  render();

}


function cycleTopping(){

  const t=
    chosen();


  const pos=
    TOPS.indexOf(
      t.topping
    );


  for(
    let j=1;
    j<=4;
    j++
  ){

    const next=
      TOPS[
        (pos+j)%4
      ];


    if(
      next==='없음'
    ){

      if(
        t.topping!=='없음'
      ){

        game.items.push(
          TOPITEM[
            t.topping
          ]
        );

      }


      t.topping=
        '없음';


      log(
        '현재 토핑을 가방에 넣었습니다.'
      );


      save();
      render();

      return;

    }


    const item=
      TOPITEM[next];


    const idx=
      game.items.indexOf(
        item
      );


    if(
      idx>=0
    ){

      if(
        t.topping!=='없음'
      ){

        game.items.push(
          TOPITEM[
            t.topping
          ]
        );

      }


      game.items.splice(
        idx,
        1
      );


      t.topping=
        next;


      log(
        `${next} 토핑을 장착했습니다!`
      );


      save();
      render();

      return;

    }

  }


  log(
    '장착할 토핑 아이템이 없습니다.'
  );

}


function rename(){

  $('renameArea')
    .classList.toggle(
      'hidden'
    );


  $('newName')
    .value=
    chosen().name;

}


function saveName(){

  const name=
    $('newName')
      .value
      .trim()
      .slice(
        0,
        15
      );


  if(
    !name
  ){

    return log(
      '이름을 입력해 주세요.'
    );

  }


  chosen().name=
    name;


  $('renameArea')
    .classList.add(
      'hidden'
    );


  log(
    '이름을 변경했습니다.'
  );


  save();
  render();

}


function useItem(item){

  let i=
    game.items.indexOf(
      item
    );


  if(
    i<0
  ){

    return;

  }


  const t=
    chosen();


  if(
    item==='회복약'
  ){

    if(
      t.hp>=t.maxHp
    ){

      return log(
        '체력이 이미 가득 차 있습니다.'
      );

    }


    t.hp=
      t.maxHp;


    game.items.splice(
      i,
      1
    );


    if(
      game.inv.every(
        x=>x.hp>0
      )
    ){

      game.needHeal=
        false;

    }


    log(
      `${t.name}의 체력을 회복했습니다!`
    );

  }

  else if(
    item==='레벨업권'
  ){

    if(
      t.level>=5
    ){

      return log(
        '이미 LV.5 최고 레벨입니다.'
      );

    }


    game.items.splice(
      i,
      1
    );


    t.level++;

    stats(t);


    log(
      `${t.name}이(가) LV.${t.level}이 되었습니다!`
    );

  }

  else{

    const next=
      Object.keys(
        TOPITEM
      ).find(
        x=>
        TOPITEM[x]===item
      );


    if(
      t.topping!=='없음'
    ){

      game.items.push(
        TOPITEM[
          t.topping
        ]
      );

    }


    game.items.splice(
      game.items.indexOf(item),
      1
    );


    t.topping=
      next;


    log(
      `${next} 토핑을 장착했습니다!`
    );

  }


  save();
  render();

}


/* =========================================
   전투 출전 군단
========================================= */

function renderTeam(){

  const locked=
    !!(
      battle &&
      !battle.finished
    );


  $('teamCount')
    .textContent=
    game.lineup.length+
    '/5명 선택';
  renderPowerInfo();
  $('teamList')
    .innerHTML=

    game.inv.map(
      (
        t,
        i
      )=>`

      <label
        class="
          team-unit
          ${
            game.lineup.includes(i)
            ?
            'selected'
            :
            ''
          }
        "
      >

        <input
          type="checkbox"
          data-team="${i}"
          ${
            game.lineup.includes(i)
            ?
            'checked'
            :
            ''
          }
          ${
            locked
            ?
            'disabled'
            :
            ''
          }
        >

        ${
          tteokSVG(
            t,
            false,
            55
          )
        }

        <span class="grow">

          <b>
            ${safe(t.name)}
          </b>

          <span
            class="muted"
            style="display:block"
          >

            ${t.grade}
            · LV.${t.level}
            · HP ${t.maxHp}
            ${t.healer?'· 💚 힐러':''}

          </span>

        </span>

      </label>

      `

    ).join('');


  document
    .querySelectorAll(
      '[data-team]'
    )
    .forEach(
      box=>

      box.onchange=
      ()=>toggleTeam(
        Number(
          box.dataset.team
        )
      )
    );


  $('battleStart')
    .disabled=

    locked

    ||

    game.lineup.length===0;


  $('battleStart')
    .textContent=

    locked

    ?

    '전투 진행 중'

    :

    `⚔️ 선택한 ${game.lineup.length}마리로 전투 시작`;

}


function toggleTeam(i){

  if(
    battle &&
    !battle.finished
  ){

    return log(
      '전투 중에는 출전 인원을 변경할 수 없습니다.'
    );

  }


  const p=
    game.lineup.indexOf(
      i
    );


  if(
    p>=0
  ){

    game.lineup.splice(
      p,
      1
    );

  }

  else if(
    game.lineup.length>=5
  ){

    return log(
      '출전할 수 있는 떡이는 최대 5마리입니다.'
    );

  }

  else if(
    game.inv[i] &&
    game.inv[i].healer &&
    lineupHealerCount()>=MAX_HEALERS
  ){
    return log(
      `힐러는 한 팀에 최대 ${MAX_HEALERS}마리까지만 출전할 수 있습니다.`
    );
  }
  else{
    game.lineup.push(
      i
    );
  }


  save();
  renderTeam();

}


/* =========================================
   싱글 전투
========================================= */

function advantage(
  a,
  b
){

  return(

    a==='딸기(불)' &&
    b==='멜론(풀)'

    ||

    a==='멜론(풀)' &&
    b==='블루베리(물)'

    ||

    a==='블루베리(물)' &&
    b==='딸기(불)'

  );

}


function livingEnemies(){

  return battle

  ?

  battle.enemies.filter(
    e=>e.hp>0
  )

  :

  [];

}


function livingAllies(){

  return battle

  ?

  battle.team
    .map(
      i=>game.inv[i]
    )
    .filter(
      t=>t.hp>0
    )

  :

  [];

}


function sumHP(items){

  return items.reduce(
    (
      n,
      t
    )=>

    n+
    Math.max(
      0,
      t.hp
    ),

    0
  );

}


function teamHP(){

  return battle

  ?

  sumHP(
    battle.team.map(
      i=>game.inv[i]
    )
  )

  :

  0;

}


function enemyHP(){

  return battle

  ?

  sumHP(
    battle.enemies
  )

  :

  0;

}


function drawEnemyFor(
  t,
  i
){
  /* 적은 내 팀을 복사하지 않고, 지금까지의 승수에 따라 강해집니다. */
  const jitter=
    1+
    rand(
      -ENEMY_POWER_JITTER,
      ENEMY_POWER_JITTER
    )/100;
  const tier=
    enemyTierFor(
      Math.max(
        1,
        enemyPowerTarget()*jitter
      )
    );
  const b=
    GRADES[tier.grade]||1;
  const health=
    Math.max(
      20,
      Math.round(
        100*tier.level*b*
        (88+rand(0,24))/100
      )
    );
  const atk=
    Math.max(
      5,
      Math.round(
        10*tier.level*b*
        (88+rand(0,24))/100
      )
    );
  return{
    name:'적군 '+(i+1),
    level:tier.level,
    grade:tier.grade,
    topping:TOPS[rand(0,3)],
    maxHp:health,
    hp:health,
    atk
  };
}
function startBattle(){

  if(
    battle &&
    !battle.finished
  ){

    return log(
      '이미 진행 중인 전투가 있습니다.'
    );

  }


  const team=
    [
      ...new Set(
        game.lineup.filter(
          i=>
          Number.isInteger(i) &&
          i>=0 &&
          i<game.inv.length
        )
      )
    ].slice(
      0,
      5
    );


  if(
    !team.length
  ){

    return log(
      '출전할 떡이를 한 마리 이상 선택해 주세요.'
    );

  }


  if(
    game.needHeal
  ){

    const p=
      game.items.indexOf(
        '회복약'
      );


    if(
      p<0
    ){

      return log(
        '패배 상태입니다. 회복약이 필요합니다.'
      );

    }


    game.items.splice(
      p,
      1
    );


    game.needHeal=
      false;

  }


  team.forEach(
    i=>{

      game.inv[i].hp=
        game.inv[i].maxHp;

    }
  );


  const enemies=
    team.map(
      (
        i,
        j
      )=>

      drawEnemyFor(
        game.inv[i],
        j
      )
    );


  battle={

    team,

    enemies,

    frames:0,

    cooldowns:{},

    finished:false,

    result:'',

    effect:'VS',

    log:
      '전투를 시작했습니다.',

    outcome:null

  };


  $('fxLayer')
    .innerHTML='';


  if(
    battleTimer
  ){

    clearInterval(
      battleTimer
    );

  }


  $('skills')
    .dataset.team='';


  showTab(
    'battle'
  );


  battleTimer=
    setInterval(
      battleTick,
      1000/30
    );


  log(
    '⚔️ 적군은 승수에 따라 강해집니다. (현재 '+
    (game.wins||0)+'승)'+
    (
      team.filter(i=>game.inv[i].healer).length>MAX_HEALERS
      ?
      ` 힐러는 ${MAX_HEALERS}마리까지만 효과가 있습니다.`
      :
      ''
    )
  );


  save();

}


function finishBattle(
  result,
  message
){

  const b=
    battle;


  if(
    !b ||
    b.finished
  ){

    return;

  }


  b.finished=
    true;


  b.outcome=
    result;


  if(
    result==='win'
  ){

    const avgPower=
      b.enemies.length
      ?
      b.enemies.reduce(
        (sum,e)=>
        sum+e.level*(GRADES[e.grade]||1),
        0
      )/b.enemies.length
      :
      0;
    const reward=
      rand(500,1500)+
      Math.round(
        avgPower*WIN_BONUS_PER_POWER
      );


    game.water+=
      reward;


    game.wins++;


    b.result=
      message+
      ` (+${reward.toLocaleString()}ml)`;

  }

  else if(
    result==='lose'
  ){

    game.needHeal=
      true;


    b.result=
      message;

  }

  else{

    b.result=
      message;

  }


  b.log=
    b.result;


  if(
    battleTimer
  ){

    clearInterval(
      battleTimer
    );

  }


  battleTimer=
    null;


  save();
  render();

}


function checkBattleEnd(){

  if(
    !battle ||
    battle.finished
  ){

    return true;

  }


  const ours=
    teamHP();


  const theirs=
    enemyHP();


  if(
    theirs===0 &&
    ours>0
  ){

    finishBattle(
      'win',
      '적군이 전멸했습니다. 승리!'
    );

    return true;

  }


  if(
    ours===0 &&
    theirs>0
  ){

    finishBattle(
      'lose',
      '아군이 전멸했습니다. 패배했습니다.'
    );

    return true;

  }


  if(
    ours===0 &&
    theirs===0
  ){

    finishBattle(
      'draw',
      '양쪽 군단이 모두 전멸했습니다. 무승부입니다.'
    );

    return true;

  }


  return false;

}


function battleTick(){

  const b=
    battle;


  if(
    !b ||
    b.finished
  ){

    return;

  }


  b.frames++;


  for(
    const k of
    Object.keys(
      b.cooldowns
    )
  ){

    if(
      b.cooldowns[k]>0
    ){

      b.cooldowns[k]--;

    }

  }


  if(
    b.frames%30===0
  ){

    for(
      const idx of
      b.team
    ){

      const t=
        game.inv[idx];


      const alive=
        livingEnemies();


      if(
        t.hp<=0 ||
        !alive.length
      ){

        continue;

      }


      const target=
        alive[
          rand(
            0,
            alive.length-1
          )
        ];


      let dmg=
        Math.max(
          3,

          Math.round(
            t.atk*.36+
            rand(
              1,
              5
            )
          )
        );


      if(
        advantage(
          t.topping,
          target.topping
        )
      ){

        dmg=
          Math.round(
            dmg*1.25
          );

      }


      target.hp=
        Math.max(
          0,
          target.hp-dmg
        );

    }


    for(
      const e of
      b.enemies
    ){

      const alive=
        livingAllies();


      if(
        e.hp<=0 ||
        !alive.length
      ){

        continue;

      }


      const target=
        alive[
          rand(
            0,
            alive.length-1
          )
        ];


      let dmg=
        Math.max(
          3,

          Math.round(
            e.atk*.36+
            rand(
              1,
              5
            )
          )
        );


      if(
        advantage(
          e.topping,
          target.topping
        )
      ){

        dmg=
          Math.round(
            dmg*1.25
          );

      }


      target.hp=
        Math.max(
          0,
          target.hp-dmg
        );

    }


    if(
      checkBattleEnd()
    ){

      return;

    }

  }


  if(
    b.frames%150===0
  ){

    activeHealerIdx(b.team).forEach(
      i=>{

        const healer=
          game.inv[i];


        if(
          !healer.healer ||
          healer.hp<=0
        ){

          return;

        }


        b.team.forEach(
          j=>{

            const t=
              game.inv[j];


            if(
              t.hp>0 &&
              t.topping===
              healer.topping
            ){

              t.hp=
                Math.min(
                  t.maxHp,

                  t.hp+
                  Math.max(
                    1,

                    Math.floor(
                      (
                        t.maxHp-
                        t.hp
                      )
                      /
                      2
                    )
                  )
                );

            }

          }
        );

      }
    );

  }


  if(
    b.frames>=900
  ){

    const ours=
      teamHP();


    const theirs=
      enemyHP();


    const score=
      `(아군 ${ours.toLocaleString()} HP / 적군 ${theirs.toLocaleString()} HP)`;


    if(
      ours>theirs
    ){

      finishBattle(
        'win',
        '30초 종료! 남은 HP 판정승 '+score
      );

    }

    else if(
      ours<theirs
    ){

      finishBattle(
        'lose',
        '30초 종료! 남은 HP 판정패 '+score
      );

    }

    else{

      finishBattle(
        'draw',
        '30초 종료! 남은 HP가 같아 무승부입니다. '+score
      );

    }


    return;

  }


  if(
    b.frames%6===0
  ){

    renderBattle();

  }

}


function specialName(top){

  return(

    top==='딸기(불)'

    ?

    '🔥 불꽃 폭발'

    :

    top==='멜론(풀)'

    ?

    '🌿 덩굴 휩쓸기'

    :

    top==='블루베리(물)'

    ?

    '💦 물보라'

    :

    '✨ 반짝 공격'

  );

}


function specialAttack(index){

  const b=
    battle;


  if(
    !b ||
    b.finished
  ){

    return log(
      '진행 중인 전투가 없습니다.'
    );

  }


  if(
    !b.team.includes(
      index
    )
  ){

    return log(
      '출전한 떡이만 공격할 수 있습니다.'
    );

  }


  const t=
    game.inv[index];


  if(
    t.hp<=0
  ){

    return log(
      '쓰러진 떡이는 특수 공격을 사용할 수 없습니다.'
    );

  }


  if(
    (
      b.cooldowns[index]
      ||
      0
    )>0
  ){

    return log(
      '특수 공격이 충전 중입니다.'
    );

  }


  const alive=
    livingEnemies();


  if(
    !alive.length
  ){

    return;

  }


  const target=
    alive[
      rand(
        0,
        alive.length-1
      )
    ];


  const normalDamage=
    Math.max(
      18,

      Math.round(
        t.atk*1.4+
        rand(
          12,
          25
        )
      )
    );


  const critical=

    t.topping!=='없음'

    &&

    advantage(
      t.topping,
      target.topping
    )

    &&

    rand(1,100)<=CRIT_CHANCE;


  const damage=

    critical

    ?

    critDamage(normalDamage,target)

    :

    normalDamage;


  target.hp=
    Math.max(
      0,
      target.hp-damage
    );


  b.cooldowns[index]=
    150;


  b.log=
    `${t.name}의 ${specialName(t.topping)}! ${target.name}에게 ${damage} 피해${critical?' (상성 치명타)':''}`;


  b.effect=
    b.log;


  showSkillEffect(
    t.topping,
    t.name
  );


  if(
    !checkBattleEnd()
  ){

    renderBattle();

  }

}


let fxSerial=0;


function showSkillEffect(
  top,
  name
){

  const layer=
    $('fxLayer');


  const token=
    ++fxSerial;


  let html='';
  let duration=1100;


  if(
    top==='딸기(불)'
  ){

    duration=2000;


    html=
      '<div class="fx-fire">'+

      Array.from(
        {
          length:9
        },

        (_,i)=>

        `<span
          class="flame"
          style="
            left:${i*12-3}%;
            animation-delay:${i*.07}s
          "
        >🔥</span>`

      ).join('')

      +

      '</div>';

  }

  else if(
    top==='멜론(풀)'
  ){

    duration=1300;


    html=`

    <div class="fx-vine">

      <svg
        viewBox="0 0 690 220"
        preserveAspectRatio="none"
      >

        <path
          d="M-40 170Q110 -10 210 100T420 75T730 20"
          fill="none"
          stroke="#306b36"
          stroke-width="25"
          stroke-linecap="round"
        />

        <path
          d="M-40 170Q110 -10 210 100T420 75T730 20"
          fill="none"
          stroke="#80c25f"
          stroke-width="14"
          stroke-linecap="round"
        />

        ${
          [
            60,
            130,
            200,
            270,
            350,
            430,
            520,
            600
          ].map(
            (
              x,
              i
            )=>`

            <ellipse
              cx="${x}"
              cy="${i%2?50:150}"
              rx="29"
              ry="15"
              transform="rotate(${i%2?-35:35} ${x} ${i%2?50:150})"
              fill="#5baa47"
              stroke="#337832"
              stroke-width="3"
            />

            `

          ).join('')
        }

      </svg>

    </div>

    `;

  }

  else if(
    top==='블루베리(물)'
  ){

    duration=1450;


    html=

      '<div class="fx-water">'+

      Array.from(
        {
          length:21
        },

        (_,i)=>

        `<span
          class="drop"
          style="
            --dx:${3+i*4.5}%;
            --delay:${(i%6)*.07}s
          "
        >💧</span>`

      ).join('')

      +

      '</div>';

  }

  else{

    html=
      '<div class="fx-neutral">✦</div>';

  }


  layer.innerHTML=

    html+

    `<div class="fx-label">${safe(name)} 필살기!</div>`;


  setTimeout(
    ()=>{

      if(
        token===fxSerial
      ){

        layer.innerHTML='';

      }

    },

    duration
  );

}


function renderBattle(){

  const b=
    battle;


  if(
    !b
  ){

    $('clock')
      .textContent=
      '0 / 30초';


    $('enemyHp')
      .textContent=
      '대기 중';


    $('enemyBar')
      .style.width=
      '100%';


    $('enemies')
      .textContent=
      '전투 전';


    $('allies')
      .textContent=
      '출전 인원을 선택해 주세요.';


    $('effect')
      .textContent=
      'VS';


    $('result')
      .textContent='';


    $('skills')
      .innerHTML='';


    return;

  }


  const ourHP=
    teamHP();


  const theirHP=
    enemyHP();


  const maxEnemy=
    sumHP(
      b.enemies.map(
        e=>({
          hp:e.maxHp
        })
      )
    );


  $('clock')
    .textContent=

    Math.min(
      30,

      Math.floor(
        b.frames/30
      )
    )

    +

    ' / 30초';


  $('enemyHp')
    .textContent=

    `합계 ${theirHP.toLocaleString()} / ${maxEnemy.toLocaleString()} HP`;


  $('enemyBar')
    .style.width=

    (
      maxEnemy

      ?

      100*theirHP/maxEnemy

      :

      0
    )

    +

    '%';


  $('enemies')
    .innerHTML=

    b.enemies.map(
      e=>`

      <div
        class="
          fighter
          ${e.hp<=0?'dead':''}
        "
      >

        ${
          tteokSVG(
            e,
            true,
            70
          )
        }

        <div class="truncate">
          ${safe(e.name)}
        </div>

        <div class="hpbar">

          <div
            class="hpfill"
            style="
              background:#e16a6a;
              width:${100*e.hp/e.maxHp}%
            "
          ></div>

        </div>

        <div class="hptext">
          ${e.hp} / ${e.maxHp}
        </div>

        <div class="mini-stat">
          ATK ${e.atk}
          · ${e.topping}
        </div>

      </div>

      `

    ).join('');


  $('allies')
    .innerHTML=

    b.team.map(
      i=>{

        const t=
          game.inv[i];


        return`

        <div
          class="
            fighter
            ${t.hp<=0?'dead':''}
          "
        >

          ${
            tteokSVG(
              t,
              false,
              70
            )
          }

          <div class="truncate">
            ${safe(t.name)}
          </div>

          <div class="hpbar">

            <div
              class="hpfill"
              style="
                width:${100*t.hp/t.maxHp}%
              "
            ></div>

          </div>

          <div class="hptext">
            ${t.hp} / ${t.maxHp}
          </div>

        </div>

        `;

      }

    ).join('');


  $('allyCount')
    .textContent=
    `합계 ${ourHP.toLocaleString()} HP`;


  $('effect')
    .textContent=
    b.effect;


  $('result')
    .textContent=
    b.result;


  $('battleLog')
    .textContent=
    b.log;


  const sig=
    b.team.join(',');


  if(
    $('skills')
      .dataset.team!==sig
  ){

    $('skills')
      .dataset.team=
      sig;


    $('skills')
      .innerHTML=

      b.team.map(
        i=>{

          const t=
            game.inv[i];


          return`

          <button
            class="skill-button"
            data-skill="${i}"
          >

            ${
              tteokSVG(
                t,
                false,
                44
              )
            }

            <span class="grow">

              <span class="skill-name">
                ${safe(t.name)}
              </span>

              <span class="skill-detail">
                ${specialName(t.topping)}
              </span>

              <span
                class="skill-detail"
                data-cooldown="${i}"
              ></span>

            </span>

          </button>

          `;

        }

      ).join('');


    $('skills')
      .querySelectorAll(
        '[data-skill]'
      )
      .forEach(
        btn=>

        btn.onclick=
        ()=>specialAttack(
          Number(
            btn.dataset.skill
          )
        )
      );

  }


  b.team.forEach(
    i=>{

      const btn=
        $('skills')
          .querySelector(
            `[data-skill="${i}"]`
          );


      if(
        !btn
      ){

        return;

      }


      const c=
        b.cooldowns[i]||0;


      const t=
        game.inv[i];


      btn.disabled=

        b.finished

        ||

        t.hp<=0

        ||

        c>0;


      const label=
        btn.querySelector(
          '[data-cooldown]'
        );


      if(
        label
      ){

        label.textContent=

        b.finished

        ?

        '전투 종료'

        :

        t.hp<=0

        ?

        '전투 불가'

        :

        c>0

        ?

        `충전 ${Math.ceil(c/30)}초`

        :

        '사용 가능';

      }

    }
  );

}


/* =========================================
   필드
========================================= */

const AGENT_W=78;
const AGENT_H=77;

let agents=[];
let lastFrame=0;


function syncField(){

  if(
    currentTab!=='field'
  ){

    return;

  }


  const area=
    $('fieldArea');


  if(
    !area.clientWidth
  ){

    return;

  }


  let changed=
    agents.length!==
    game.inv.length;


  if(
    !changed
  ){

    for(
      let i=0;
      i<agents.length;
      i++
    ){

      if(
        agents[i].name!==
        game.inv[i].name

        ||

        agents[i].topping!==
        game.inv[i].topping
      ){

        changed=true;
        break;

      }

    }

  }


  if(
    !changed
  ){

    return;

  }


  area.querySelectorAll('.field-agent').forEach(n=>n.remove());
 agents=
    game.inv.map(
      (
        t,
        i
      )=>{

        const node=
          document.createElement(
            'div'
          );


        node.className=
          'field-agent';


        node.innerHTML=

          tteokSVG(
            t,
            false,
            78
          )

          +

          `<div class="agent-name">${safe(t.name)}</div>`;


        area.appendChild(
          node
        );


        const w=
          Math.max(
            0,

            area.clientWidth-
            AGENT_W
          );


        const h=
          Math.max(
            0,

            area.clientHeight-
            AGENT_H
          );


        const jumping=
          i%3===0
          ||
          i%4===1;


        return{

          node,

          name:
            t.name,

          topping:
            t.topping,

          jumping,

          x:
            rand(
              0,
              Math.floor(w)
            ),

          y:
            rand(
              42,
              Math.max(
                42,
                Math.floor(h)
              )
            ),

          vx:
            (
              Math.random()<.5
              ?
              -1
              :
              1
            )
            *
            rand(
              18,
              48
            ),

          vy:
            (
              Math.random()<.5
              ?
              -1
              :
              1
            )
            *
            rand(
              12,
              35
            ),

          phase:
            Math.random()*6.28,

          speed:
            2.8+
            Math.random()*2.2

        };

      }
    );


  $('fieldCount')
    .textContent=
    agents.length+
    '마리가 필드에 있습니다.';

}


function resetFieldPositions(){

  agents=[];

  syncField();

  log(
    '떡이들이 새로운 위치로 이동했습니다.'
  );

}


function animateField(time){

  const dt=
    Math.min(
      .04,

      (
        time-
        (
          lastFrame ||
          time
        )
      )
      /
      1000
    );


  lastFrame=
    time;


  if(
    currentTab==='field'
 &&
 agents.length
 &&
 !(window.tteokBuild&&window.tteokBuild.frozen())
 ){

    const area=
      $('fieldArea');


    const w=
      Math.max(
        0,

        area.clientWidth-
        AGENT_W
      );


    const h=
      Math.max(
        42,

        area.clientHeight-
        AGENT_H
      );


    for(
 const a of agents
 ){
 const holding=(window.tteokBuild&&window.tteokBuild.steerRest)?window.tteokBuild.steerRest(a,dt):false;
 a.x+=holding?0:a.vx*dt;
 a.y+=holding?0:a.vy*dt;


      if(
        a.x<0
      ){

        a.x=0;

        a.vx=
          Math.abs(
            a.vx
          );

      }


      if(
        a.x>w
      ){

        a.x=w;

        a.vx=
          -Math.abs(
            a.vx
          );

      }


      if(
        a.y<42
      ){

        a.y=42;

        a.vy=
          Math.abs(
            a.vy
          );

      }


      if(
        a.y>h
      ){

        a.y=h;

        a.vy=
          -Math.abs(
            a.vy
          );

      }


      a.phase+=
        a.speed*dt;


      const jump=
 (a.jumping&&!a.resting)

        ?

        Math.abs(
          Math.sin(
            a.phase
          )
        )
        *
        31

        :

        0;


      const py=
        Math.max(
          0,

          Math.min(
            h,
            a.y-jump
          )
        );


      a.node
        .style.transform=

        `translate3d(${a.x}px,${py}px,0)`;

    }

  }


  requestAnimationFrame(
    animateField
  );

}


requestAnimationFrame(
  animateField
);


/* =========================================
   게임 초기화
========================================= */

function resetGame(){

  if(
    !confirm(
      '게임 데이터를 모두 초기화하시겠습니까?'
    )
  ){

    return;

  }


  if(
    battleTimer
  ){

    clearInterval(
      battleTimer
    );

  }


  battleTimer=null;
  battle=null;

  game=fresh();

  try{localStorage.removeItem('sprout-slime-stars');}catch(e){}

  agents=[];


  save();

  showTab(
    'farm'
  );


  log(
    '새 게임을 시작했습니다!'
  );

}


/* =========================================
   판매
========================================= */

const SALE_BASE={
  '보통':100,
  '희귀':200,
  '신화':300,
  '전설':400
};


let pendingSale=null;


function salePriceInfo(t){

  const base=
    SALE_BASE[t.grade]||100;


  const effectiveLevel=
    Number(t.level)||1;


  const core=
    base+
    effectiveLevel*20;


  return{

    min:
      Math.max(
        0,
        core-50
      ),

    max:
      core+50,

    amount:
      Math.max(
        0,

        core+
        rand(
          -50,
          50
        )
      )

  };

}


function askSellTteok(){

  if(
    battle &&
    !battle.finished
  ){

    return log(
      '전투 중에는 떡이를 판매할 수 없습니다.'
    );

  }


  const t=
    chosen();


  if(
    game.inv.length<=1
  ){

    return log(
      '마지막 떡이는 판매할 수 없습니다.'
    );

  }


  const price=
    salePriceInfo(t);


  pendingSale={

    index:
      game.selected,

    name:
      t.name,

    amount:
      price.amount

  };


  $('sellMessage')
    .innerHTML=

    `
    <div>
      <b>${safe(t.name)}</b>을(를)
      판매하시겠습니까?
    </div>

    <div style="margin-top:8px">
      예상 판매 금액:
      <b>
        ${price.min.toLocaleString()}
        ~
        ${price.max.toLocaleString()}ml
      </b>
    </div>
    `;


  $('sellModal')
    .classList.remove(
      'hidden'
    );

}


function closeSellModal(){

  pendingSale=null;


  $('sellModal')
    .classList.add(
      'hidden'
    );

}


function confirmSellTteok(){

  if(
    !pendingSale
  ){

    return;

  }


  if(
    battle &&
    !battle.finished
  ){

    closeSellModal();


    return log(
      '전투 중에는 떡이를 판매할 수 없습니다.'
    );

  }


  const{
    index,
    name,
    amount
  }=
    pendingSale;


  if(
    !game.inv[index]

    ||

    game.inv.length<=1
  ){

    closeSellModal();


    return log(
      '판매할 수 없습니다.'
    );

  }


  game.water+=
    amount;


  game.inv.splice(
    index,
    1
  );


  battle=null;


  $('skills')
    .dataset.team='';


  game.selected=
    Math.max(
      0,

      Math.min(
        game.inv.length-1,

        index>0
        ?
        index-1
        :
        0
      )
    );


  game.lineup=

    game.lineup
      .filter(
        i=>i!==index
      )
      .map(
        i=>
        i>index
        ?
        i-1
        :
        i
      );


  if(
    !game.lineup.length
  ){

    game.lineup=[
      game.selected
    ];

  }


  closeSellModal();

  agents=[];

  save();
  render();
  syncField();


  log(
    `${name} 판매 완료! 물 ${amount.toLocaleString()}ml를 받았습니다.`
  );

}


/* =========================================
   튜토리얼
========================================= */

const tutorialPages=[

`
<div class="tutorial-page">

  <h3>🌱 환영합니다!</h3>

  <p>
    떡이 키우기에 오신 것을 환영합니다!
    떡이를 모으고 성장시키며
    농장과 필드, 전투를 즐겨 보세요.
  </p>

</div>
`,

`
<div class="tutorial-page">

  <h3>🏡 농장과 떡이 관리</h3>

  <p>
    보유한 떡이를 선택하고 이름, 토핑,
    힐러 능력을 관리할 수 있습니다.
    레벨업할수록 공격력과 체력이 증가합니다.
  </p>

</div>
`,

`
<div class="tutorial-page">

  <h3>💧 물과 뽑기</h3>

  <p>
    물은 떡이·아이템 뽑기,
    레벨업, 보유 슬롯 확장에 사용됩니다.
    출석 보상도 받아 보세요.
  </p>

</div>
`,

`
<div class="tutorial-page">

  <h3>🌿 필드</h3>

  <p>
    보유한 떡이들이 울타리 안에서
    자유롭게 돌아다니거나
    폴짝폴짝 뛰어다닙니다.
  </p>

</div>
`,

`
<div class="tutorial-page">

  <h3>⚔️ 전투와 특수 공격</h3>

  <p>
    떡이 1~5마리를 출전시킬 수 있습니다.
    적군은 승리 횟수가 늘수록 점점 강해집니다.
    떡이를 키워서 대비하세요!
  </p>

  <p>
    각 떡이는 자신의 속성에 맞는
    특수 공격을 사용하며,
    30초 종료 시 남은 HP 합계로 판정합니다.
  </p>

</div>
`,

`
<div class="tutorial-page">

  <h3>💧 떡이 판매</h3>

  <p>
    등급별 기본 가격에 레벨 × 20ml를 더한 뒤
    ±50ml를 적용합니다.
    모든 등급은 LV.5가 최고 레벨이며
    마지막 떡이는 판매할 수 없습니다.
  </p>

</div>
`,

`
<div class="tutorial-page">

  <h3>⚠️ 저장과 초기화</h3>

  <p>
    게임 데이터는 현재 브라우저에 저장됩니다.
    초기화하면 진행 상황이 삭제되므로
    주의해 주세요.
  </p>

  <p>
    즐거운 플레이 되세요!
  </p>

</div>
`
,
`
<div class="tutorial-page">
 <h3>🏗️ 필드 건축</h3>
 <p>
 필드에서 <b>건축하기</b>로 물(ml)을 써서 건축물을 지을 수 있어요.
 온실과 우물은 접속하지 않아도 물을 만들어 줘요. (최대 24시간 누적)
 건축물을 터치하면 정보를 볼 수 있고, 이동하거나 삭제할 수 있어요.
 삭제하면 건축 비용은 환불되지 않아요.
 </p>
</div>
`
];


let tutorialPage=0;


function renderTutorialPage(){

  $('tutorialPageContent')
    .innerHTML=

    `
    <div class="tutorial-progress">

      <span
        style="
          width:${
            (
              tutorialPage+1
            )
            /
            tutorialPages.length
            *
            100
          }%
        "
      ></span>

    </div>
    `

    +

    tutorialPages[
      tutorialPage
    ];


  $('tutorialPageCount')
    .textContent=

    (
      tutorialPage+1
    )
    +
    ' / '
    +
    tutorialPages.length;


  $('tutorialPrev')
    .disabled=

    tutorialPage===0;


  $('tutorialNext')
    .textContent=

    tutorialPage===
    tutorialPages.length-1

    ?

    '확인했습니다'

    :

    '다음';

}


function openTutorial(){

  tutorialPage=0;

  renderTutorialPage();


  $('tutorialModal')
    .classList.remove(
      'hidden'
    );

}


function tutorialPrev(){

  if(
    tutorialPage>0
  ){

    tutorialPage--;

    renderTutorialPage();

  }

}


function tutorialNext(){

  if(
    tutorialPage<
    tutorialPages.length-1
  ){

    tutorialPage++;

    renderTutorialPage();

  }

  else{

    closeTutorial();

  }

}


function closeTutorial(){

  $('tutorialModal')
    .classList.add(
      'hidden'
    );


  try{

    localStorage.setItem(
      'sprout_tutorial_seen',
      '1'
    );

  }catch(e){}

}


showTab(
  'farm'
);


try{

  if(
    !localStorage.getItem(
      'sprout_tutorial_seen'
    )
  ){

    openTutorial();

  }

}catch(e){

  openTutorial();

}

</script>
<script>
/* 건축물 일러스트 (SVG) — viewBox는 건축물이 차지하는 격자(1칸=40)와 정확히 일치 */
const BUILDING_ART=(function(){
  const sh=(cx,cy,rx,ry)=>`<ellipse cx="${cx}" cy="${cy}" rx="${rx}" ry="${ry}" fill="#00000024"/>`;
  const svg=(w,h,body)=>`<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 ${w*40} ${h*40}" preserveAspectRatio="xMidYMid meet" aria-hidden="true">${body}</svg>`;
  const flower=(x,y,c,r=3)=>{
    let p='';
    for(let i=0;i<5;i++){
      const a=i*1.2566;
      p+=`<circle cx="${(x+Math.cos(a)*r*1.05).toFixed(1)}" cy="${(y+Math.sin(a)*r*1.05).toFixed(1)}" r="${r*.72}" fill="${c}"/>`;
    }
    return p+`<circle cx="${x}" cy="${y}" r="${r*.55}" fill="#ffd95e"/>`;
  };
  return{
    greenhouse:svg(3,3,`
      ${sh(60,108,54,8)}
      <rect x="10" y="52" width="100" height="52" rx="3" fill="#e4f7f3" stroke="#69a995" stroke-width="3"/>
      <polygon points="4,54 60,12 116,54" fill="#bfe9df" stroke="#69a995" stroke-width="3" stroke-linejoin="round"/>
      <path d="M35 52V104M85 52V104M10 78H110M60 14V52M32 36L60 52M88 36L60 52" stroke="#69a995" stroke-width="2" fill="none"/>
      <ellipse cx="24" cy="94" rx="8" ry="10" fill="#4fae6d"/><ellipse cx="96" cy="94" rx="8" ry="10" fill="#4fae6d"/>
      <circle cx="21" cy="90" r="3" fill="#e8605d"/><circle cx="27" cy="97" r="3" fill="#e8605d"/><circle cx="94" cy="90" r="3" fill="#e8605d"/><circle cx="99" cy="96" r="3" fill="#e8605d"/>
      <rect x="47" y="78" width="26" height="26" rx="2" fill="#b8e6dc" stroke="#69a995" stroke-width="2.5"/>
      <path d="M60 78V104" stroke="#69a995" stroke-width="2"/><circle cx="68" cy="92" r="2" fill="#69a995"/>
      <path d="M60 22c-4 5-6 8-6 11a6 6 0 0 0 12 0c0-3-2-6-6-11z" fill="#7fc8ee" stroke="#4d9bc4" stroke-width="1.5"/>`),
    well:svg(2,2,`
      ${sh(40,73,31,6)}
      <rect x="14" y="40" width="52" height="30" rx="4" fill="#cfc7bd" stroke="#8d8479" stroke-width="2.5"/>
      <ellipse cx="40" cy="40" rx="26" ry="9" fill="#9fd4ee" stroke="#8d8479" stroke-width="2.5"/>
      <path d="M14 52H66M27 46V52M40 52V70M53 46V52" stroke="#8d8479" stroke-width="1.5" opacity=".7" fill="none"/>
      <rect x="16" y="14" width="5" height="30" fill="#a8703f"/><rect x="59" y="14" width="5" height="30" fill="#a8703f"/>
      <polygon points="8,18 40,3 72,18" fill="#d9704f" stroke="#a8503a" stroke-width="2" stroke-linejoin="round"/>
      <path d="M40 17V31" stroke="#6b4a2b" stroke-width="2"/>
      <rect x="35" y="30" width="10" height="9" rx="2" fill="#b98a55" stroke="#6b4a2b" stroke-width="1.5"/>`),
    warehouse:svg(2,2,`
      ${sh(40,74,33,6)}
      <rect x="8" y="34" width="64" height="38" fill="#e0a56b" stroke="#a8693a" stroke-width="2.5"/>
      <polygon points="3,37 40,9 77,37" fill="#c76d4a" stroke="#9a4a30" stroke-width="2.5" stroke-linejoin="round"/>
      <rect x="26" y="46" width="28" height="26" fill="#b98050" stroke="#8a5a33" stroke-width="2"/>
      <path d="M26 46L54 72M54 46L26 72M40 46V72" stroke="#8a5a33" stroke-width="2" fill="none"/>
      <circle cx="40" cy="25" r="4.5" fill="#fff3d0" stroke="#9a4a30" stroke-width="1.5"/>
      <rect x="58" y="60" width="10" height="10" fill="#d8a45c" stroke="#8a5a33" stroke-width="1.5"/>
      <rect x="12" y="62" width="9" height="9" fill="#d8a45c" stroke="#8a5a33" stroke-width="1.5"/>`),
    pavilion:svg(2,2,`
      ${sh(40,74,34,6)}
      <rect x="10" y="62" width="60" height="9" rx="2" fill="#e3d4b0" stroke="#9b8860" stroke-width="2"/>
      <rect x="14" y="28" width="5" height="36" fill="#efe3c7" stroke="#9b8860" stroke-width="1.5"/>
      <rect x="61" y="28" width="5" height="36" fill="#efe3c7" stroke="#9b8860" stroke-width="1.5"/>
      <rect x="29" y="32" width="4" height="30" fill="#e6d8b8" stroke="#9b8860" stroke-width="1.2"/>
      <rect x="47" y="32" width="4" height="30" fill="#e6d8b8" stroke="#9b8860" stroke-width="1.2"/>
      <rect x="25" y="50" width="30" height="5" rx="1.5" fill="#c48f55" stroke="#8a5a33" stroke-width="1.2"/>
      <path d="M28 55v7M52 55v7" stroke="#8a5a33" stroke-width="2"/>
      <polygon points="5,30 40,7 75,30" fill="#6fb7a8" stroke="#3f8577" stroke-width="2.5" stroke-linejoin="round"/>
      <path d="M5 30Q22.5 36 40 30Q57.5 36 75 30" fill="#6fb7a8" stroke="#3f8577" stroke-width="2"/>
      <path d="M40 31V37" stroke="#8d6a40" stroke-width="1.5"/><circle cx="40" cy="41" r="3.5" fill="#ffd36b" stroke="#c9972f" stroke-width="1"/>
      <circle cx="40" cy="6" r="2.6" fill="#f0c75a"/>
      <text x="40" y="21" text-anchor="middle" font-size="9" fill="#fff">zZ</text>`),
    fountain:svg(1,1,`
      ${sh(20,35,16,3.5)}
      <ellipse cx="20" cy="30" rx="17" ry="7" fill="#d8d2c8" stroke="#8d8479" stroke-width="1.8"/>
      <ellipse cx="20" cy="28.5" rx="13" ry="5" fill="#8fd0ee"/>
      <rect x="18" y="14" width="4" height="14" fill="#d8d2c8" stroke="#8d8479" stroke-width="1.2"/>
      <ellipse cx="20" cy="14" rx="7" ry="2.8" fill="#e6e1d7" stroke="#8d8479" stroke-width="1.2"/>
      <path d="M20 12Q14 3 10 12M20 12Q26 3 30 12M20 12V3" stroke="#7fc8ee" fill="none" stroke-width="2" stroke-linecap="round"/>
      <circle cx="9" cy="14" r="1.3" fill="#7fc8ee"/><circle cx="31" cy="14" r="1.3" fill="#7fc8ee"/>`),
    pond:svg(3,3,`
      <path d="M18 62C12 34 44 16 70 20C98 22 114 44 108 70C102 96 72 108 44 102C26 98 20 80 18 62Z" fill="#8fd4ef" stroke="#6aaed1" stroke-width="3"/>
      <path d="M32 58C32 44 50 34 66 36" stroke="#d6f1fb" stroke-width="3" stroke-linecap="round" fill="none"/>
      <ellipse cx="46" cy="76" rx="11" ry="7" fill="#5cb872"/><path d="M46 76L56 72" stroke="#8fd4ef" stroke-width="3"/>
      <ellipse cx="82" cy="52" rx="9" ry="6" fill="#4fae6d"/><path d="M82 52L90 49" stroke="#8fd4ef" stroke-width="2.5"/>
      ${flower(86,84,'#ff9ec1',3.4)}
      <ellipse cx="66" cy="92" rx="8" ry="5" fill="#5cb872"/>
      <ellipse cx="14" cy="80" rx="8" ry="6" fill="#b9b2a6" stroke="#8d8479" stroke-width="1.5"/>
      <ellipse cx="108" cy="42" rx="7" ry="5" fill="#b9b2a6" stroke="#8d8479" stroke-width="1.5"/>
      <path d="M100 100v-14M105 101v-18M110 99v-12" stroke="#5a9a52" stroke-width="2.5" stroke-linecap="round"/>
      <ellipse cx="105" cy="82" rx="2.4" ry="5" fill="#8a5a33"/>`),
    bench:svg(1,1,`
      ${sh(20,35,15,3)}
      <rect x="8" y="10" width="3" height="16" fill="#a8693a"/><rect x="29" y="10" width="3" height="16" fill="#a8693a"/>
      <rect x="6" y="10" width="28" height="4.5" rx="1.5" fill="#cf9a5f" stroke="#8a5a33" stroke-width="1"/>
      <rect x="6" y="16.5" width="28" height="4.5" rx="1.5" fill="#cf9a5f" stroke="#8a5a33" stroke-width="1"/>
      <rect x="4" y="23" width="32" height="5" rx="1.5" fill="#dca96c" stroke="#8a5a33" stroke-width="1.2"/>
      <rect x="7" y="28" width="3.5" height="7" fill="#a8693a"/><rect x="29.5" y="28" width="3.5" height="7" fill="#a8693a"/>`),
    lamp:svg(1,1,`
      <circle cx="20" cy="11" r="15" fill="#ffe08a" opacity=".28"/>
      ${sh(20,37,9,2.5)}
      <rect x="18.5" y="15" width="3" height="21" fill="#4f5b6b"/>
      <rect x="14" y="34" width="12" height="4" rx="1.5" fill="#3f4a58"/>
      <path d="M12 15H28L25 6H15Z" fill="#4f5b6b"/>
      <rect x="15.5" y="7" width="9" height="7" fill="#ffe08a" stroke="#3f4a58" stroke-width="1"/>
      <rect x="16" y="3" width="8" height="3.5" rx="1.5" fill="#3f4a58"/>`),
    flowerbed:svg(2,2,`
      <rect x="6" y="14" width="68" height="58" rx="14" fill="#8b5e3c" stroke="#bcb3a4" stroke-width="5"/>
      <g fill="#4fae6d"><ellipse cx="22" cy="40" rx="3" ry="6"/><ellipse cx="40" cy="30" rx="3" ry="6"/><ellipse cx="58" cy="42" rx="3" ry="6"/><ellipse cx="30" cy="58" rx="3" ry="6"/><ellipse cx="52" cy="60" rx="3" ry="6"/></g>
      ${flower(22,32,'#ff8fb4')}${flower(40,22,'#ffffff')}${flower(58,34,'#ffb3d0')}
      ${flower(30,50,'#ffd95e',3.2)}${flower(52,52,'#ff8fb4')}${flower(40,38,'#c8a2ff',3.2)}
      ${flower(18,56,'#ffffff',2.6)}${flower(62,58,'#ffd95e',2.6)}`),
    fence:svg(1,1,`
      ${sh(20,37,17,2.5)}
      <rect x="1" y="15" width="38" height="3.5" fill="#d9a066" stroke="#a8693a" stroke-width="1"/>
      <rect x="1" y="25" width="38" height="3.5" fill="#d9a066" stroke="#a8693a" stroke-width="1"/>
      <g fill="#e8b97a" stroke="#a8693a" stroke-width="1.2" stroke-linejoin="round">
        <polygon points="3,11 6.5,5 10,11 10,34 3,34"/><polygon points="13,11 16.5,5 20,11 20,34 13,34"/>
        <polygon points="23,11 26.5,5 30,11 30,34 23,34"/><polygon points="33,11 36.5,5 40,11 40,34 33,34"/>
      </g>`),
    windmill:svg(2,2,`
      ${sh(40,74,28,5)}
      <polygon points="24,72 56,72 50,30 30,30" fill="#f3e3c8" stroke="#b79a6a" stroke-width="2.5" stroke-linejoin="round"/>
      <path d="M27 60H53M29 48H51M31 39H49" stroke="#d6bf94" stroke-width="1.5"/>
      <polygon points="27,32 40,16 53,32" fill="#c76d4a" stroke="#9a4a30" stroke-width="2.5" stroke-linejoin="round"/>
      <rect x="34.5" y="56" width="11" height="16" rx="5" fill="#9a6b3f" stroke="#6b4a2b" stroke-width="1.5"/>
      <rect x="36" y="38" width="8" height="8" rx="2" fill="#bfe3f5" stroke="#8d8479" stroke-width="1.5"/>
      <g transform="translate(40 26)">
        <g><animateTransform attributeName="transform" type="rotate" from="0" to="360" dur="9s" repeatCount="indefinite"/>
          <g id="mwb"><rect x="-1.6" y="-24" width="3.2" height="24" fill="#a8693a"/><rect x="1.6" y="-24" width="9" height="13" fill="#fff7e6" stroke="#a8693a" stroke-width="1.2"/></g>
          <g transform="rotate(90)"><rect x="-1.6" y="-24" width="3.2" height="24" fill="#a8693a"/><rect x="1.6" y="-24" width="9" height="13" fill="#fff7e6" stroke="#a8693a" stroke-width="1.2"/></g>
          <g transform="rotate(180)"><rect x="-1.6" y="-24" width="3.2" height="24" fill="#a8693a"/><rect x="1.6" y="-24" width="9" height="13" fill="#fff7e6" stroke="#a8693a" stroke-width="1.2"/></g>
          <g transform="rotate(270)"><rect x="-1.6" y="-24" width="3.2" height="24" fill="#a8693a"/><rect x="1.6" y="-24" width="9" height="13" fill="#fff7e6" stroke="#a8693a" stroke-width="1.2"/></g>
        </g>
        <circle r="3.6" fill="#8a5a33" stroke="#6b4a2b" stroke-width="1.2"/>
      </g>`),
    arch:svg(2,2,`
      ${sh(40,74,32,5)}
      <rect x="9" y="30" width="7" height="44" fill="#a8703f" stroke="#7a4f2a" stroke-width="1.2"/>
      <rect x="64" y="30" width="7" height="44" fill="#a8703f" stroke="#7a4f2a" stroke-width="1.2"/>
      <path d="M12.5 36C12.5 -2 67.5 -2 67.5 36" fill="none" stroke="#a8703f" stroke-width="6.5" stroke-linecap="round"/>
      <path d="M12.5 36C12.5 -2 67.5 -2 67.5 36" fill="none" stroke="#4fae6d" stroke-width="2.6" stroke-dasharray="7 4" stroke-linecap="round"/>
      <g fill="#5cb872"><ellipse cx="14" cy="50" rx="5" ry="3"/><ellipse cx="66" cy="54" rx="5" ry="3"/><ellipse cx="14" cy="64" rx="5" ry="3"/><ellipse cx="66" cy="66" rx="5" ry="3"/></g>
      ${flower(22,13,'#ff8fb4',3)}${flower(40,6,'#ffffff',3)}${flower(58,13,'#ff8fb4',3)}
      ${flower(13,42,'#ffb3d0',2.6)}${flower(67,44,'#ffb3d0',2.6)}${flower(31,8,'#c8a2ff',2.2)}`)
  };
})();

const TteokBuild=(function(){
'use strict';
let COLS=10,ROWS=10;const HOUR=3600000,MAX_OFFLINE_MS=24*HOUR,REST_CAP=4;
const DEFS={
 greenhouse:{name:'온실',w:3,h:3,cost:2000,group:'func',produce:{periodMs:HOUR,amount:100},desc:'시간이 지나면 물을 생산합니다.'},
 well:{name:'우물',w:2,h:2,cost:1000,group:'func',produce:{periodMs:HOUR,amount:50},desc:'시간이 지나면 물을 생산합니다.'},
 warehouse:{name:'창고',w:2,h:2,cost:1500,group:'func',role:'storage',desc:'설치된 건축물과 생산 현황을 관리하고 확인합니다.'},
 pavilion:{name:'휴식 정자',w:2,h:2,cost:1200,group:'func',role:'rest',desc:`떡이들이 쉬는 공간입니다. (정자 1개당 최대 ${REST_CAP}마리)`},
 fountain:{name:'분수대',w:1,h:1,cost:500,group:'decor',desc:'필드를 예쁘게 꾸미는 장식입니다.'},
 pond:{name:'연못',w:3,h:3,cost:1500,group:'decor',desc:'연꽃이 핀 아담한 연못입니다.'},
 bench:{name:'벤치',w:1,h:1,cost:300,group:'decor',desc:'잠시 앉아 쉬어 가는 벤치입니다.'},
 lamp:{name:'가로등',w:1,h:1,cost:400,group:'decor',desc:'따뜻한 불빛의 가로등입니다.'},
 flowerbed:{name:'꽃밭',w:2,h:2,cost:600,group:'decor',desc:'알록달록 꽃이 핀 꽃밭입니다.'},
 fence:{name:'울타리',w:1,h:1,cost:200,group:'decor',desc:'나무 울타리 한 칸입니다.'},
 windmill:{name:'풍차',w:2,h:2,cost:900,group:'decor',desc:'천천히 돌아가는 풍차입니다.'},
 arch:{name:'아치',w:2,h:2,cost:700,group:'decor',desc:'꽃덩굴이 감긴 아치입니다.'}
};
const ORDER={func:['greenhouse','well','warehouse','pavilion'],decor:['fountain','pond','bench','lamp','flowerbed','fence','windmill','arch']};
const REST_OFF=[[.55,.95],[1.45,.95],[.55,1.6],[1.45,1.6]];
/* 업그레이드: m=생산량 배수, c=해당 레벨로 올리는 비용(ml) */
const UPG={greenhouse:[{m:1,c:0},{m:1.5,c:3000},{m:2,c:6000}],well:[{m:1,c:0},{m:1.5,c:1500},{m:2,c:3000}]};
const maxLv=t=>UPG[t]?UPG[t].length:1;
const lvOf=b=>Math.max(1,Math.min(maxLv(b.type),Math.floor(Number(b.level))||1));
const amtOf=b=>{const p=DEFS[b.type]&&DEFS[b.type].produce;if(!p)return 0;return Math.round(p.amount*(UPG[b.type]?UPG[b.type][lvOf(b)-1].m:1));};
const E=id=>document.getElementById(id);
const fmt=n=>Math.floor(Number(n)||0).toLocaleString();
const el={};
let mode='normal',sel=null,pos={x:0,y:0},moving=null,pendingDelete=null,infoId=null,committing=false,dragging=false,toastT=0,confirmCb=null,cancelCb=null,confirmTok=0;
function dur(ms){ms=Math.max(0,Math.ceil(ms/1000));const h=Math.floor(ms/3600),m=Math.floor(ms%3600/60),s=ms%60;return h?`${h}시간 ${String(m).padStart(2,'0')}분`:m?`${m}분 ${String(s).padStart(2,'0')}초`:`${s}초`;}
function toast(msg,type){const t=el.toast;t.textContent=msg;t.className='show'+(type?' '+type:'');clearTimeout(toastT);toastT=setTimeout(()=>{t.className=''},2800);try{log(msg);}catch(e){}}
/* ---------- 데이터 ---------- */
function newId(used){let n=Math.max(1,Math.floor(Number(game.buildSys&&game.buildSys.nextId))||1),id;do{id='building_'+String(n++).padStart(3,'0');}while(used.has(id));game.buildSys.nextId=n;return id;}
function sanitize(){
 const now=Date.now();
 if(!game.buildSys||typeof game.buildSys!=='object'||Array.isArray(game.buildSys))game.buildSys={};
 game.buildSys.version=1;
 if(!Number.isFinite(Number(game.buildSys.nextId)))game.buildSys.nextId=1;
 if(!Number.isFinite(Number(game.buildSys.lastSyncAt)))game.buildSys.lastSyncAt=now;
 const src=Array.isArray(game.buildings)?game.buildings:[],out=[],occ=new Set(),ids=new Set();
 for(const r of src){
  if(!r||typeof r!=='object')continue;
  const d=DEFS[r.type];if(!d)continue;
  const x=Math.floor(Number(r.x)),y=Math.floor(Number(r.y));
  if(!Number.isFinite(x)||!Number.isFinite(y)||x<0||y<0||x+d.w>COLS||y+d.h>ROWS)continue;
  const cells=[];for(let i=0;i<d.w;i++)for(let j=0;j<d.h;j++)cells.push((x+i)+','+(y+j));
  if(cells.some(c=>occ.has(c)))continue;
  cells.forEach(c=>occ.add(c));
  let id=String(r.id||'');if(!/^building_\d+$/.test(id)||ids.has(id))id=newId(ids);
  ids.add(id);
  const b={id,type:r.type,x,y,width:d.w,height:d.h,builtAt:Number(r.builtAt)>0?Number(r.builtAt):now,totalProduced:Math.max(0,Math.floor(Number(r.totalProduced))||0)};
  if(UPG[r.type])b.level=Math.max(1,Math.min(maxLv(r.type),Math.floor(Number(r.level))||1));
  if(d.produce){let l=Number(r.lastProductionAt);b.lastProductionAt=(Number.isFinite(l)&&l>0)?l:now;}
  out.push(b);
 }
 let mx=0;out.forEach(b=>{mx=Math.max(mx,parseInt(b.id.slice(9),10)||0);});
 game.buildSys.nextId=Math.max(Math.floor(Number(game.buildSys.nextId))||1,mx+1);
 game.buildings=out;
}
const find=id=>game.buildings.find(b=>b.id===id);
function check(type,x,y,ignoreId,forBuild){
 const d=DEFS[type];
 if(!d)return{ok:false,msg:'알 수 없는 건축물입니다.'};
 if(x<0||y<0||x+d.w>COLS||y+d.h>ROWS)return{ok:false,code:'bounds',msg:'필드 밖으로 벗어납니다.'};
 for(const b of game.buildings){if(b.id===ignoreId)continue;if(x<b.x+b.width&&x+d.w>b.x&&y<b.y+b.height&&y+d.h>b.y)return{ok:false,code:'overlap',msg:'다른 건축물과 겹칩니다.'};}
 if(forBuild){const s=d.cost-(Number(game.water)||0);if(s>0)return{ok:false,code:'water',short:s,msg:`물이 ${fmt(s)}ml 부족합니다.`};}
 return{ok:true};
}
function rate(){let r=0;for(const b of game.buildings){const p=DEFS[b.type].produce;if(p)r+=amtOf(b)*HOUR/p.periodMs;}return r;}
/* ---------- 생산 ---------- */
function processProduction(now){
 now=now||Date.now();
 let gained=0,cycles=0,dirty=false;
 for(const b of game.buildings){
  const p=DEFS[b.type]&&DEFS[b.type].produce;if(!p)continue;
  const last=Number(b.lastProductionAt);
  if(!Number.isFinite(last)||last<=0){b.lastProductionAt=now;dirty=true;continue;}
  if(last>now)continue;                       /* 기기 시간이 과거로 돌아감 → 대기(지급 없음) */
  const el0=now-last;if(el0<p.periodMs)continue;
  const n=Math.floor(Math.min(el0,MAX_OFFLINE_MS)/p.periodMs);if(n<=0)continue;
  b.lastProductionAt=el0>MAX_OFFLINE_MS?now:last+n*p.periodMs;   /* 24시간 초과분은 버림 */
  const g=n*amtOf(b);b.totalProduced=(Number(b.totalProduced)||0)+g;gained+=g;cycles+=n;dirty=true;
 }
 if(gained>0)game.water=Math.max(0,Math.floor(Number(game.water)||0))+gained;
 if(dirty){game.buildSys.lastSyncAt=now;save();}
 return{gained,cycles};
}
/* ---------- 렌더 ---------- */
const art=t=>BUILDING_ART[t]||'';
function upd(){
 el.count.textContent=game.buildings.length;el.rate.textContent=fmt(rate());
 el.whBtn.classList.toggle('hidden',!game.buildings.some(b=>b.type==='warehouse'));
}
function renderBuildings(){
 el.layer.querySelectorAll('.bld').forEach(n=>n.remove());
 const f=document.createDocumentFragment();
 [...game.buildings].sort((a,b)=>(a.y+a.height)-(b.y+b.height)).forEach(b=>{
  const d=DEFS[b.type],n=document.createElement('div');
  n.className='bld'+(moving&&moving.id===b.id?' src':'')+(pendingDelete===b.id?' target':'')+(UPG[b.type]&&lvOf(b)>1?' lv'+lvOf(b):'');n.dataset.type=b.type;
  n.dataset.id=b.id;n.setAttribute('role','button');n.setAttribute('aria-label',d.name);
  n.style.cssText=`left:${b.x*100/COLS}%;top:${b.y*100/ROWS}%;width:${b.width*100/COLS}%;height:${b.height*100/ROWS}%`;
  n.innerHTML=art(b.type)+(d.produce?'<div class="bld-prog"><i></i></div>':'')+(UPG[b.type]&&lvOf(b)>1?'<span class="bld-lv">Lv.'+lvOf(b)+'</span>':'');
  f.appendChild(n);
 });
 el.layer.insertBefore(f,el.preview);
 upd();assignRest();progress(Date.now());
}
function progress(now){
 if(currentTab!=='field')return;
 el.layer.querySelectorAll('.bld').forEach(n=>{
  const b=find(n.dataset.id),p=b&&DEFS[b.type].produce,i=n.querySelector('.bld-prog i');
  if(p&&i)i.style.width=Math.max(0,Math.min(100,(now-b.lastProductionAt)/p.periodMs*100))+'%';
 });
}
function renderCatalog(){
 let h='';
 [['func','⚙️ 기능성 건축물'],['decor','🌸 장식용 건축물']].forEach(([g,t])=>{
  h+=`<div class="bcat-title">${t}</div><div class="bcat-grid">`;
  ORDER[g].forEach(k=>{const d=DEFS[k],s=d.cost-game.water;
   h+=`<button class="bcard${sel===k?' sel':''}" data-type="${k}"><span class="bthumb">${art(k)}</span><span><b>${d.name}</b><small>${d.w}×${d.h}${d.produce?` · 시간당 ${d.produce.amount}ml`:''}</small><span class="price${s>0?' short':''}">💧 ${fmt(d.cost)}ml${s>0?` (${fmt(s)} 부족)`:''}</span></span></button>`;});
  h+='</div>';
 });
 el.catalog.innerHTML=h;
}
function refreshPlace(){
 const pv=el.preview,info=el.placeInfo,btn=el.confirmBtn;
 if(!sel||(mode!=='build'&&mode!=='move')){pv.classList.remove('show');info.innerHTML='건축물을 선택해 주세요.<small>아래 목록에서 건축물을 고르면 필드에 미리보기가 나타납니다.</small>';btn.disabled=true;btn.textContent='✅ 배치 완료';return;}
 const d=DEFS[sel],isB=mode==='build',v=check(sel,pos.x,pos.y,moving&&moving.id,isB);
 pv.style.cssText=`left:${pos.x*100/COLS}%;top:${pos.y*100/ROWS}%;width:${d.w*100/COLS}%;height:${d.h*100/ROWS}%`;
 pv.innerHTML=`<div class="pv-art">${art(sel)}</div>`;
 pv.className='bld-preview show'+(v.ok?'':' bad');
 info.innerHTML=`<b>${d.name}</b> (${d.w}×${d.h})${isB?` · 💧 ${fmt(d.cost)}ml`:' · 이동은 무료'}<small class="${v.ok?'ok':'bad'}">${v.ok?'✅ 설치 가능! 배치 완료를 눌러 주세요.':'⚠️ '+v.msg}</small>`;
 btn.disabled=!v.ok;btn.textContent=v.ok?'✅ 배치 완료':(v.code==='water'?`💧 ${fmt(v.short)}ml 부족`:'배치 불가');
}
/* ---------- 모드 ---------- */
function setMode(m){
 mode=m;el.layer.dataset.mode=m;
 const g=m==='build'||m==='move';
 el.layer.classList.toggle('grid',g);el.hit.style.display=g?'block':'none';el.area.classList.toggle('is-building',m!=='normal');
 el.normal.classList.toggle('hidden',m!=='normal');el.build.classList.toggle('hidden',m!=='build');
 el.move.classList.toggle('hidden',m!=='move');el.del.classList.toggle('hidden',m!=='delete');
 el.place.classList.toggle('hidden',!g);el.catWrap.classList.toggle('hidden',m!=='build');
 const sh=E('btnShuffle');if(sh)sh.disabled=m!=='normal';
 pendingDelete=null;if(m!=='move')moving=null;
 renderBuildings();refreshPlace();
}
function exitMode(){sel=null;moving=null;dragging=false;setMode('normal');}
function enterBuild(){if(currentTab!=='field')return;closeInfo();sel=null;renderCatalog();setMode('build');}
function enterDelete(){if(currentTab!=='field')return;closeInfo();setMode('delete');}
function selectType(t){
 if(mode!=='build'||!DEFS[t])return;
 sel=t;const d=DEFS[t],cx=(COLS-d.w)/2,cy=(ROWS-d.h)/2;let best=null,bd=1e9;
 for(let y=0;y+d.h<=ROWS;y++)for(let x=0;x+d.w<=COLS;x++)if(check(t,x,y).ok){const q=(x-cx)**2+(y-cy)**2;if(q<bd){bd=q;best={x,y};}}
 pos=best||{x:Math.floor(cx),y:Math.floor(cy)};
 renderCatalog();refreshPlace();
 try{el.area.scrollIntoView({behavior:'smooth',block:'start'});}catch(e){}
}
function nudge(dx,dy){if(!sel)return;pos={x:pos.x+dx,y:pos.y+dy};refreshPlace();}
function cancelPlace(){if(mode==='build'&&sel){sel=null;renderCatalog();refreshPlace();}else exitMode();}
function commit(){
 if(committing||!sel)return;committing=true;
 try{
  if(mode==='build'){
   const d=DEFS[sel],v=check(sel,pos.x,pos.y,null,true);
   if(!v.ok){toast(v.msg,'warn');refreshPlace();return;}
   game.water=Math.floor(game.water)-d.cost;
   const used=new Set(game.buildings.map(b=>b.id)),now=Date.now();
   const b={id:newId(used),type:sel,x:pos.x,y:pos.y,width:d.w,height:d.h,builtAt:now,totalProduced:0};
   if(d.produce)b.lastProductionAt=now;
   game.buildings.push(b);save();render();
   const nm=d.name;sel=null;renderCatalog();renderBuildings();refreshPlace();
   toast(`🏗️ ${nm} 건축 완료! (💧 -${fmt(d.cost)}ml)`,'good');
  }else if(mode==='move'&&moving){
   const v=check(sel,pos.x,pos.y,moving.id,false);
   if(!v.ok){toast(v.msg,'warn');return;}
   moving.x=pos.x;moving.y=pos.y;save();const nm=DEFS[moving.type].name;
   exitMode();toast(`↔️ ${nm}을(를) 옮겼어요.`,'good');
  }
 }finally{committing=false;}
}
/* ---------- 삭제 ---------- */
function deleteBuilding(id){
 const i=game.buildings.findIndex(b=>b.id===id);if(i<0)return;
 const nm=DEFS[game.buildings[i].type].name;game.buildings.splice(i,1);
 if(infoId===id)closeInfo();if(pendingDelete===id)pendingDelete=null;
 save();renderBuildings();toast(`🗑️ ${nm}을(를) 삭제했어요. (환불 없음)`,'good');
}
function askDelete(id){
 const b=find(id);if(!b)return;const d=DEFS[b.type];pendingDelete=id;renderBuildings();
 ask({title:'🗑️ 건축물 삭제',msg:`${d.name}을(를) 삭제할까요?`,sub:`삭제하면 건축 비용(💧 ${fmt(d.cost)}ml)은 환불되지 않으며 되돌릴 수 없습니다.${d.produce?' 생산도 즉시 멈춥니다.':''}`,ok:'삭제',onOk:()=>deleteBuilding(id),onCancel:()=>{pendingDelete=null;renderBuildings();}});
}
function deleteAll(){
 const n=game.buildings.length;if(!n){toast('삭제할 건축물이 없어요.','warn');return;}
 ask({title:'🧨 전체 삭제',msg:`설치된 건축물 ${n}개를 모두 삭제합니다.`,sub:'사용한 물은 환불되지 않습니다.',ok:'계속',onOk:()=>setTimeout(()=>ask({title:'⚠️ 마지막 확인',msg:`정말로 건축물 ${game.buildings.length}개를 전부 삭제할까요?`,sub:'이 작업은 되돌릴 수 없습니다.',ok:'모두 삭제',delay:1500,onOk:()=>{const c=game.buildings.length;game.buildings=[];closeInfo();save();renderBuildings();toast(`🧨 건축물 ${c}개를 모두 삭제했어요. (환불 없음)`,'good');}}),0)});
}
/* ---------- 모달 ---------- */
function ask(o){
 E('bConfirmTitle').textContent=o.title;E('bConfirmMsg').textContent=o.msg;E('bConfirmSub').textContent=o.sub||'';
 const ok=E('bConfirmOk');ok.textContent=o.ok||'확인';ok.className=o.okClass||'red';confirmCb=o.onOk||null;cancelCb=o.onCancel||null;
 const tok=++confirmTok;ok.disabled=!!o.delay;if(o.delay)setTimeout(()=>{if(tok===confirmTok)ok.disabled=false;},o.delay);
 E('bConfirmModal').classList.remove('hidden');
}
function closeConfirm(callCancel){
 confirmTok++;E('bConfirmModal').classList.add('hidden');const c=cancelCb;confirmCb=cancelCb=null;if(callCancel&&c)c();
}
function confirmOk(){const ok=E('bConfirmOk');if(ok.disabled)return;const cb=confirmCb;closeConfirm(false);if(cb)cb();}
function openInfo(id){if(!find(id))return;infoId=id;E('bInfoModal').classList.remove('hidden');renderInfo();}
function closeInfo(){infoId=null;E('bInfoModal').classList.add('hidden');}
function renderInfo(){
 const b=infoId&&find(infoId);if(!b){closeInfo();return;}
 const d=DEFS[b.type],now=Date.now(),row=(a,c)=>`<div class="binfo-row"><span>${a}</span><span>${c}</span></div>`;
 E('bInfoArt').innerHTML=art(b.type);E('bInfoTitle').textContent=d.name;E('bInfoKind').textContent=d.group==='func'?'기능성 건축물':'장식용 건축물';
 let h=row('크기',`${d.w}×${d.h}`)+row('건축 비용',`💧 ${fmt(d.cost)}ml`)+row('기능',d.desc)+row('위치',`${b.x+1}열 ${b.y+1}행`);
 const pr=E('bInfoProg');let note='';
 if(d.produce){
  const p=d.produce,wait=b.lastProductionAt>now;
  h+=row('생산 주기',dur(p.periodMs).replace(' 00분',''))+row('생산량',`💧 ${fmt(amtOf(b))}ml`)+row('다음 생산까지',wait?'⏸ 대기 중':dur(b.lastProductionAt+p.periodMs-now))+row('누적 생산량',`💧 ${fmt(b.totalProduced)}ml`);
  pr.classList.remove('hidden');pr.firstChild.style.width=Math.max(0,Math.min(100,(now-b.lastProductionAt)/p.periodMs*100))+'%';
  if(wait)note='기기 시간이 과거로 바뀐 것을 감지해 해당 시각이 지날 때까지 생산을 잠시 멈췄어요.';
 }else pr.classList.add('hidden');
 if(d.role==='storage')h+=row('설치된 건축물',`${game.buildings.length}개`)+row('시간당 총 생산',`💧 ${fmt(rate())}ml`);
 if(d.role==='rest'){const n=(typeof agents!=='undefined'?agents:[]).filter(a=>a.resting&&a.restBld===b.id).length;h+=row('쉬는 떡이',`${n} / ${REST_CAP}마리`);}
 const up=E('bInfoUp');
 if(UPG[b.type]){
  const lv=lvOf(b),mx=maxLv(b.type);
  if(lv<mx){const nx=UPG[b.type][lv];h+=row('레벨',`Lv.${lv} / ${mx}`)+row('다음 레벨',`Lv.${lv+1} · 💧 ${fmt(Math.round(d.produce.amount*nx.m))}ml / 주기`);up.classList.remove('hidden');up.disabled=(Number(game.water)||0)<nx.c;up.textContent=`⬆️ 업그레이드 (💧 ${fmt(nx.c)})`;}
  else{h+=row('레벨',`Lv.${lv} / ${mx} (최대)`);up.classList.add('hidden');}
 }else up.classList.add('hidden');
 E('bInfoRows').innerHTML=h;E('bInfoNote').textContent=note;
 E('bInfoWh').classList.toggle('hidden',d.role!=='storage');
}
function moveFromInfo(){const b=infoId&&find(infoId);if(!b)return;closeInfo();moving=b;sel=b.type;pos={x:b.x,y:b.y};setMode('move');
 E('bMoveMsg').textContent=`↔️ ${DEFS[b.type].name} 이동 — 새 위치를 터치하고 배치 완료를 누르세요. (무료)`;refreshPlace();}
function upgradeFromInfo(){
 const b=infoId&&find(infoId);if(!b||!UPG[b.type])return;
 const lv=lvOf(b),mx=maxLv(b.type);
 if(lv>=mx){toast('이미 최대 레벨입니다.','warn');return;}
 const nx=UPG[b.type][lv],d=DEFS[b.type],id=b.id;
 if((Number(game.water)||0)<nx.c){toast(`업그레이드에는 물 ${fmt(nx.c)}ml가 필요합니다. (${fmt(nx.c-(Number(game.water)||0))}ml 부족)`,'warn');return;}
 const a1=amtOf(b),a2=Math.round(d.produce.amount*nx.m);
 ask({title:'⬆️ 건축물 업그레이드',msg:`${d.name}을(를) Lv.${lv} → Lv.${lv+1}로 올릴까요?`,sub:`물 ${fmt(nx.c)}ml를 사용합니다. 생산량이 주기마다 ${fmt(a1)}ml → ${fmt(a2)}ml로 늘어납니다.`,ok:'업그레이드',okClass:'green',
  onOk:()=>{
   const t=find(id);if(!t)return;
   if(lvOf(t)!==lv||lv>=mx)return;
   const r=processProduction(Date.now());   /* 이전 레벨 기준으로 먼저 정산 */
   if(r.gained>0)render();
   if((Number(game.water)||0)<nx.c){toast('물이 부족해 업그레이드하지 못했어요.','warn');return;}
   game.water=Math.floor(Number(game.water)||0)-nx.c;t.level=lv+1;
   save();render();renderBuildings();if(infoId===id)renderInfo();
   toast(`⬆️ ${d.name} Lv.${t.level} 달성! 생산량 ${fmt(amtOf(t))}ml`,'good');
  }});
}
function deleteFromInfo(){const id=infoId;if(!id)return;closeInfo();askDelete(id);}
function openWarehouse(){if(!game.buildings.some(b=>b.type==='warehouse')){toast('먼저 창고를 건설해 주세요.','warn');return;}E('bWarehouseModal').classList.remove('hidden');renderWarehouse();}
function openWarehouseFromInfo(){closeInfo();openWarehouse();}
function closeWarehouse(){E('bWarehouseModal').classList.add('hidden');}
function renderWarehouse(){
 if(E('bWarehouseModal').classList.contains('hidden'))return;
 const now=Date.now(),pb=game.buildings.filter(b=>DEFS[b.type].produce),tot=pb.reduce((s,b)=>s+(b.totalProduced||0),0),cnt={};
 game.buildings.forEach(b=>{cnt[b.type]=(cnt[b.type]||0)+1;});
 let h=`<div class="bwh-sum"><div>설치된 건축물<b>${game.buildings.length}개</b></div><div>시간당 생산<b>💧 ${fmt(rate())}ml</b></div><div>누적 생산<b>💧 ${fmt(tot)}ml</b></div><div>종류별<b style="font-size:12px">${Object.keys(cnt).map(k=>`${DEFS[k].name} ${cnt[k]}`).join(' · ')||'-'}</b></div></div>`;
 game.buildings.forEach(b=>{const d=DEFS[b.type],p=d.produce;
  h+=`<div class="bwh-row"><span class="bthumb">${art(b.type)}</span><div class="bwh-txt"><b>${d.name}${UPG[b.type]?' Lv.'+lvOf(b):''}</b> <span class="muted">(${b.x+1},${b.y+1})</span><br>${p?(b.lastProductionAt>now?'⏸ 대기 중':'다음 생산 '+dur(b.lastProductionAt+p.periodMs-now))+` · 누적 💧 ${fmt(b.totalProduced)}ml`:'<span class="muted">장식/보조 건축물</span>'}</div><button class="light" onclick="TteokBuild.infoFromWarehouse('${b.id}')">정보</button></div>`;});
 E('bWhBody').innerHTML=h;
}
function infoFromWarehouse(id){closeWarehouse();openInfo(id);}
/* ---------- 휴식 정자 ---------- */
function assignRest(){
 if(typeof agents==='undefined')return;
 const slots=[];game.buildings.forEach(b=>{if(DEFS[b.type].role==='rest')REST_OFF.slice(0,REST_CAP).forEach(o=>slots.push({cx:b.x+o[0],cy:b.y+o[1],bid:b.id}));});
 agents.forEach((a,i)=>{const s=slots[i]||null;a.restSlot=s;a.restBld=s?s.bid:null;if(!s&&a.resting){a.resting=false;if(a.node)a.node.classList.remove('resting');}});
}
function steerRest(a,dt){
 const s=a.restSlot;if(!s)return false;const area=el.area,cw=area.clientWidth;if(!cw)return false;
 const cell=cw/COLS,wMax=Math.max(0,cw-AGENT_W),hMax=Math.max(42,area.clientHeight-AGENT_H);
 const tx=Math.max(0,Math.min(wMax,s.cx*cell-AGENT_W/2)),ty=Math.max(42,Math.min(hMax,s.cy*cell-AGENT_H/2));
 const dx=tx-a.x,dy=ty-a.y,d=Math.hypot(dx,dy);
 if(d>2){const st=Math.min(d,90*dt);a.x+=dx/d*st;a.y+=dy/d*st;if(a.resting){a.resting=false;a.node.classList.remove('resting');}return true;}
 a.x=tx;a.y=ty;if(!a.resting){a.resting=true;a.node.classList.add('resting');}return true;
}
/* ---------- 틱 ---------- */
function tick(){
 const r=processProduction(Date.now());
 if(r.gained>0){render();if(mode==='build'||mode==='move')renderCatalog();
  toast(r.cycles>1?`🌙 자리를 비운 동안 물 ${fmt(r.gained)}ml가 생산됐어요!`:`💧 건축물이 물 ${fmt(r.gained)}ml를 생산했어요!`,'good');}
 assignRest();
 if(currentTab==='field'){progress(Date.now());if(infoId)renderInfo();if(mode==='build'||mode==='move')refreshPlace();}
 renderWarehouse();upd();
}
/* ---------- 입력 ---------- */
function posFrom(e){
 if(!sel)return;const r=el.hit.getBoundingClientRect(),d=DEFS[sel];
 const col=Math.floor((e.clientX-r.left)/r.width*COLS),row=Math.floor((e.clientY-r.top)/r.height*ROWS);
 pos={x:col-Math.floor((d.w-1)/2),y:row-Math.floor((d.h-1)/2)};refreshPlace();
}
function exitAll(){closeConfirm(false);closeInfo();closeWarehouse();exitMode();}
function refreshExpansionUI(){
 const lv=Math.max(0,Math.min(4,Math.floor(Number(game.fieldLevel)||0)));
 const n=10+lv*2,costs=[2000,5000,10000,20000];
 if(el.area){el.area.style.width='min(100%, '+(n*56)+'px)';el.area.style.height='auto';el.area.style.setProperty('--field-cols',n);el.area.style.setProperty('--field-rows',n);}
 const info=E('fieldExpandInfo'),btn=E('fieldExpandBtn');
 if(info)info.textContent=`현재 필드 ${n}×${n} · 확장 ${lv}/4단계`;
 if(btn){btn.disabled=lv>=4;btn.textContent=lv>=4?'최대 확장 완료':`💧 땅 넓히기 (${fmt(costs[lv])}ml)`;}
}
function applyFieldLevel(){
 game.fieldLevel=Math.max(0,Math.min(4,Math.floor(Number(game.fieldLevel)||0)));
 COLS=ROWS=10+game.fieldLevel*2;
 refreshExpansionUI();
}
function expandField(){
 const costs=[2000,5000,10000,20000],lv=Math.max(0,Math.min(4,Math.floor(Number(game.fieldLevel)||0)));
 if(lv>=4){toast('필드가 이미 최대 크기입니다.','warn');return;}
 const cost=costs[lv];
 if((Number(game.water)||0)<cost){toast(`필드 확장에는 물 ${fmt(cost)}ml가 필요합니다. (${fmt(cost-(Number(game.water)||0))}ml 부족)`,'warn');return;}
 const from=10+lv*2,to=from+2;
 ask({title:'🗺️ 땅 넓히기',msg:`필드를 ${from}×${from}에서 ${to}×${to}로 확장할까요?`,sub:`물 ${fmt(cost)}ml를 사용합니다. 확장한 땅은 되돌릴 수 없습니다.`,ok:'확장',okClass:'green',
  onOk:()=>{
   /* 확인창이 열려 있는 동안 상태가 바뀌었을 수 있으니 다시 검사 */
   const lv2=Math.max(0,Math.min(4,Math.floor(Number(game.fieldLevel)||0)));
   if(lv2!==lv||lv2>=4)return;
   if((Number(game.water)||0)<cost){toast('물이 부족해 확장하지 못했어요.','warn');return;}
   game.water=Math.max(0,Math.floor(Number(game.water)||0)-cost);
   game.fieldLevel=lv2+1;applyFieldLevel();
   save();renderBuildings();render();
   toast(`🌿 필드가 ${to}×${to}으로 확장되었습니다!`,'good');
  }});
}
function init(){
 ['toast','count','rate'].forEach(k=>{});
 el.toast=E('bToast');el.count=E('bCount');el.rate=E('bRate');el.whBtn=E('bWarehouseBtn');el.area=E('fieldArea');
 el.layer=E('buildLayer');el.preview=E('buildPreview');el.hit=E('buildHit');el.normal=E('bNormal');el.build=E('bBuild');el.move=E('bMove');
 applyFieldLevel();
 el.del=E('bDelete');el.place=E('bPlace');el.placeInfo=E('bPlaceInfo');el.confirmBtn=E('bConfirmBtn');el.catWrap=E('bCatalogWrap');el.catalog=E('bCatalog');
 sanitize();save();
 el.catalog.addEventListener('click',e=>{const c=e.target.closest('.bcard');if(c)selectType(c.dataset.type);});
 el.layer.addEventListener('click',e=>{const n=e.target.closest('.bld');if(!n)return;if(mode==='normal')openInfo(n.dataset.id);else if(mode==='delete')askDelete(n.dataset.id);});
 el.hit.addEventListener('pointerdown',e=>{e.preventDefault();dragging=true;try{el.hit.setPointerCapture(e.pointerId);}catch(x){}posFrom(e);});
 el.hit.addEventListener('pointermove',e=>{if(dragging||e.pointerType==='mouse')posFrom(e);});
 const up=()=>{dragging=false;};el.hit.addEventListener('pointerup',up);el.hit.addEventListener('pointercancel',up);
 E('bConfirmOk').addEventListener('click',confirmOk);E('bConfirmCancel').addEventListener('click',()=>closeConfirm(true));
 document.addEventListener('keydown',e=>{if(e.key!=='Escape')return;if(!E('bConfirmModal').classList.contains('hidden'))closeConfirm(true);else if(!E('bWarehouseModal').classList.contains('hidden'))closeWarehouse();else if(infoId)closeInfo();else if(mode!=='normal')exitMode();});
 const _show=window.showTab;window.showTab=function(t){if(t!=='field')exitAll();const r=_show.apply(this,arguments);if(t==='field'){renderBuildings();}return r;};
 const _reset=window.resetGame;window.resetGame=function(){const before=game;const r=_reset.apply(this,arguments);if(game!==before){exitAll();applyFieldLevel();sanitize();save();renderBuildings();}return r;};
 const p0=processProduction(Date.now());
 renderCatalog();renderBuildings();
 if(p0.gained>0){render();setTimeout(()=>toast(`🌙 자리를 비운 동안 물 ${fmt(p0.gained)}ml가 생산됐어요!`,'good'),400);}
 setInterval(tick,1000);
 document.addEventListener('visibilitychange',()=>{if(!document.hidden)tick();else{game.buildSys.lastSyncAt=Date.now();save();}});
 window.addEventListener('pageshow',tick);window.addEventListener('focus',tick);
}
const api={upgradeFromInfo,UPG,amtOf,lvOf,expandField,enterBuild,enterDelete,exitMode,commit,cancelPlace,nudge,deleteAll,openWarehouse,openWarehouseFromInfo,closeWarehouse,infoFromWarehouse,closeInfo,moveFromInfo,deleteFromInfo,steerRest,frozen:()=>mode!=='normal',DEFS,check,processProduction,sanitize,mode:()=>mode};
window.tteokBuild=api;
init();
return api;
})();

</script>
<script>
const TteokSnap=(function(){
'use strict';
const E=id=>document.getElementById(id);
const PET_MAX=5,PET_WATER=10;
const area=E('fieldArea');
function exp(){
 if(!game.exp||typeof game.exp!=='object'||Array.isArray(game.exp))game.exp={};
 // 실험 기능 토글 UI를 제거했으므로 두 기능은 항상 활성화합니다.
 game.exp.ambient=true;
 game.exp.pet=true;
 return game.exp;
}
/* ---------- 낮 / 밤 / 날씨 ---------- */
const amb=document.createElement('div');amb.id='fieldAmbient';amb.setAttribute('aria-hidden','true');area.appendChild(amb);
const chip=document.createElement('span');chip.className='pill';chip.id='ambChip';
const fc=E('fieldCount');if(fc)fc.insertAdjacentElement('afterend',chip);
const slot=h=>(h>=7&&h<17)?'day':(h>=17&&h<19)?'dusk':(h>=19||h<5)?'night':'dawn';
function weatherOf(d){
 const s=d.getFullYear()+'-'+(d.getMonth()+1)+'-'+d.getDate();let h=0;
 for(let i=0;i<s.length;i++)h=(h*31+s.charCodeAt(i))>>>0;
 const r=h%100;return r<60?'clear':r<85?'rain':'snow';
}
const SL={day:'☀️ 낮',dusk:'🌇 저녁',night:'🌙 밤',dawn:'🌅 새벽'},WL={rain:'비',snow:'눈'};
function updateAmbient(date){
 const d=date instanceof Date?date:new Date(),sl=slot(d.getHours()),w=weatherOf(d);
 area.classList.remove('amb-day','amb-dusk','amb-night','amb-dawn');
 amb.className='';amb.innerHTML='';
 if(!exp().ambient){chip.style.display='none';return;}
 area.classList.add('amb-'+sl);amb.className='w-'+w+' s-'+sl;
 if(w==='clear'&&sl==='night'){
  let f='';for(let i=0;i<9;i++)f+=`<i class="ff" style="left:${(i*37+11)%92+2}%;top:${(i*53+7)%78+8}%;animation-delay:${(i*.7)%5}s"></i>`;
  amb.innerHTML=f;
 }
 chip.style.display='';chip.textContent=`${SL[sl]} · ${w==='clear'?'맑음':WL[w]}`;
}
/* ---------- 떡이 쓰다듬기 ---------- */
const HEART=['💕','💗','💖','✨'],SAY=['기분 좋아요!','꼬물꼬물~','더 쓰다듬어 주세요','헤헤, 간지러워요','오늘도 힘내요!'];
const today=()=>new Date().toLocaleDateString('en-CA');
function petState(){
 if(!game.pet||typeof game.pet!=='object'||Array.isArray(game.pet))game.pet={day:'',count:0};
 const t=today();if(game.pet.day!==t){game.pet.day=t;game.pet.count=0;}
 game.pet.count=Math.max(0,Math.min(PET_MAX,Math.floor(Number(game.pet.count))||0));
 return game.pet;
}
let sayEl=null,sayT=0;
function pet(a){
 const r=document.createElement('div');r.className='pet-fx';
 r.textContent=HEART[Math.floor(Math.random()*HEART.length)];
 r.style.left=(a.x+AGENT_W/2-10+Math.random()*24-12)+'px';r.style.top=(a.y+4)+'px';
 area.appendChild(r);setTimeout(()=>r.remove(),1000);
 const s=petState();let msg=SAY[Math.floor(Math.random()*SAY.length)];
 if(s.count<PET_MAX){
  s.count++;game.water=(Math.floor(Number(game.water))||0)+PET_WATER;save();render();
  msg+=` (+${PET_WATER}ml · ${s.count}/${PET_MAX})`;
 }else msg+=' (오늘 보상은 모두 받았어요)';
 if(!sayEl){sayEl=document.createElement('div');sayEl.className='pet-say';area.appendChild(sayEl);}
 sayEl.textContent=msg;sayEl.style.display='block';
 sayEl.style.left=Math.max(60,Math.min(area.clientWidth-60,a.x+AGENT_W/2))+'px';sayEl.style.top=Math.max(22,a.y)+'px';
 clearTimeout(sayT);sayT=setTimeout(()=>{sayEl.style.display='none';},1700);
}
area.addEventListener('click',e=>{
 if(!exp().pet||typeof agents==='undefined'||!agents.length)return;
 if(window.tteokBuild&&window.tteokBuild.mode()!=='normal')return;
 /* 점프 중인 떡이도 눈에 보이는 위치 그대로 터치되도록 실제 화면 좌표로 판정 */
 for(let i=agents.length-1;i>=0;i--){
  const a=agents[i];if(!a.node)continue;
  const r=a.node.getBoundingClientRect();
  if(e.clientX>=r.left+6&&e.clientX<=r.right-6&&e.clientY>=r.top+4&&e.clientY<=r.bottom-2){e.stopPropagation();e.preventDefault();pet(a);return;}
 }
},true);
/* ---------- 실험 기능: 항상 활성화 ---------- */
const _reset=window.resetGame;
window.resetGame=function(){const before=game,r=_reset.apply(this,arguments);if(game!==before){updateAmbient();}return r;};
updateAmbient();
setInterval(updateAmbient,60000);
document.addEventListener('visibilitychange',()=>{if(!document.hidden)updateAmbient();});
const api={updateAmbient,slot,weatherOf,PET_MAX,PET_WATER};
window.tteokSnap=api;
return api;
})();

</script>


<!-- =========================================
     친구 대전
========================================= -->

<script>
/* PeerJS를 여러 CDN에서 순서대로 시도해서 불러옵니다 (한 곳이 막혀도 동작) */
(function(){
  var URLS=[
    'https://unpkg.com/peerjs@1.5.5/dist/peerjs.min.js',
    'https://cdn.jsdelivr.net/npm/peerjs@1.5.5/dist/peerjs.min.js'
  ];
  var loading=false;
  function tryLoad(i){
    if(typeof window.Peer!=='undefined'||i>=URLS.length){
      loading=false;
      return;
    }
    loading=true;
    var sc=document.createElement('script');
    sc.src=URLS[i];
    sc.onload=function(){loading=false;};
    sc.onerror=function(){
      try{sc.remove();}catch(e){}
      tryLoad(i+1);
    };
    document.head.appendChild(sc);
  }
  window.tteokLoadPeerJS=function(){
    if(typeof window.Peer!=='undefined'||loading){return;}
    tryLoad(0);
  };
  window.tteokLoadPeerJS();
})();
</script>

<style>

#pvpCard .pvp-code{
  font-size:27px;
  font-weight:900;
  letter-spacing:.18em;
  color:#245b3b;
  background:#eef7ec;
  border:2px dashed #8fba92;
  border-radius:13px;
  padding:12px;
  text-align:center;
  user-select:all
}

#pvpCard .pvp-status{
  font-size:12px;
  background:#e9f2e6;
  border-radius:20px;
  padding:5px 9px;
  white-space:nowrap
}

#pvpCard .pvp-log{
  margin-top:9px;
  background:#f4f9f2;
  padding:10px;
  border-radius:10px;
  font-size:12px;
  color:#56705c;
  min-height:39px
}

#pvpCard .pvp-team{
  display:flex;
  flex-wrap:wrap;
  justify-content:center;
  gap:7px;
  min-height:92px;
  align-items:flex-start
}

#pvpCard .pvp-unit{
  width:82px;
  text-align:center;
  font-size:10px
}

#pvpCard .pvp-unit.dead{
  opacity:.27
}

#pvpCard .pvp-hp{
  height:7px;
  background:#edc3c3;
  border-radius:8px;
  overflow:hidden;
  margin-top:3px
}

#pvpCard .pvp-hp>span{
  display:block;
  height:100%;
  background:#4aa973;
  transition:width .16s
}

#pvpCard .pvp-enemy .pvp-hp>span{
  background:#df6e6e
}

#pvpCard .pvp-skills{
  display:grid;
  grid-template-columns:repeat(2,minmax(0,1fr));
  gap:7px;
  margin-top:9px
}

#pvpCard .pvp-skill{
  background:#edf7ec;
  color:#285d3c;
  border:1px solid #d1e3cf;
  min-height:61px;
  text-align:left
}

#pvpCard .pvp-skill small{
  display:block;
  font-weight:400;
  opacity:.82
}

#pvpCard .pvp-arena{
  position:relative;
  overflow:hidden;
  border:2px solid #cde1cd;
  border-radius:14px;
  padding:10px;
  background:#f8fcf7
}

#pvpCard .pvp-fx{
  position:absolute;
  inset:0;
  pointer-events:none;
  z-index:8;
  overflow:hidden
}

#pvpCard .pvp-fx-label{
  position:absolute;
  left:50%;
  top:8px;
  transform:translateX(-50%);
  font-size:18px;
  font-weight:900;
  color:#fff;
  text-shadow:0 2px 4px #111,0 0 12px #111;
  white-space:nowrap
}

#pvpCard .pvp-fire{
  position:absolute;
  inset:0;
  background:radial-gradient(
    ellipse at 50% 58%,
    #ffb12f75,
    #ff573443 55%,
    #ff280015
  );
  animation:pvpFire 2s ease both
}

#pvpCard .pvp-fire i{
  position:absolute;
  bottom:10%;
  font-style:normal;
  font-size:clamp(32px,9vw,65px);
  animation:pvpFlick .32s infinite alternate ease-in-out
}

#pvpCard .pvp-vine{
  position:absolute;
  inset:0;
  display:flex;
  align-items:center;
  transform:translateX(-125%);
  animation:pvpVine 1.25s ease-in-out both
}

#pvpCard .pvp-vine svg{
  width:150%;
  min-width:700px;
  height:90%
}

#pvpCard .pvp-water{
  position:absolute;
  inset:0
}

#pvpCard .pvp-water i{
  position:absolute;
  left:var(--x);
  top:75%;
  font-style:normal;
  font-size:clamp(24px,7vw,49px);
  animation:pvpWater 1.35s ease-in both;
  animation-delay:var(--d)
}

#pvpCard .pvp-neutral{
  position:absolute;
  inset:0;
  display:grid;
  place-items:center;
  font-size:100px;
  color:#ffe07d;
  text-shadow:0 0 18px #ffc84d;
  animation:pvpNeutral .85s ease-out both
}

@keyframes pvpFire{
  0%{opacity:0}
  12%{opacity:1}
  85%{opacity:1}
  100%{opacity:0}
}

@keyframes pvpFlick{
  from{
    transform:translateY(5px) scale(.9)
  }
  to{
    transform:translateY(-8px) scale(1.12)
  }
}

@keyframes pvpVine{
  0%{transform:translateX(-125%)}
  25%{transform:translateX(-35%)}
  70%{transform:translateX(5%)}
  100%{transform:translateX(135%)}
}

@keyframes pvpWater{
  0%{
    transform:translate(-30px,20px) rotate(-18deg);
    opacity:0
  }
  12%{opacity:1}
  75%{opacity:1}
  100%{
    transform:translate(40px,-245px) rotate(23deg);
    opacity:0
  }
}

@keyframes pvpNeutral{
  0%{
    transform:scale(.25);
    opacity:0
  }
  30%{opacity:1}
  100%{
    transform:scale(1.8);
    opacity:0
  }
}

@media(max-width:420px){

  #pvpCard .pvp-skills{
    grid-template-columns:1fr
  }

  .pvp-code{
    font-size:23px!important
  }

}

</style>

<script>

(function(){

'use strict';


const battleSection=
  document.getElementById(
    'battle'
  );


if(
  !battleSection ||
  document.getElementById(
    'pvpCard'
  )
){

  return;

}


battleSection.insertAdjacentHTML(
  'afterbegin',

`
<div
  class="card"
  id="pvpCard"
>

  <div class="row">

    <h3>🌐 친구 대전</h3>

    <span
      id="pvpStatus"
      class="pvp-status"
    >
      연결 안 됨
    </span>

  </div>

  <p class="muted">
    방을 만든 뒤 6자리 코드를 친구에게 알려 주세요.
    두 사람 모두 현재 선택한 전투 군단
    1~5마리로 대전합니다.
  </p>

  <div id="pvpLobby">

    <div class="grid">

      <button
        class="green"
        id="pvpCreate"
      >
        🏠 방 만들기
      </button>

      <button
        class="blue"
        id="pvpShowJoin"
      >
        🔑 방 참가하기
      </button>

    </div>


    <div
      id="pvpHostBox"
      class="hidden"
      style="margin-top:10px"
    >

      <div class="muted">
        친구에게 아래 방 코드를 보내 주세요.
      </div>

      <div
        id="pvpRoomCode"
        class="pvp-code"
      >
        ------
      </div>

    </div>


    <div
      id="pvpJoinBox"
      class="hidden"
      style="margin-top:10px"
    >

      <input
        id="pvpCodeInput"
        type="text"
        maxlength="6"
        autocomplete="off"
        placeholder="6자리 방 코드"
        style="text-transform:uppercase"
      >

      <button
        class="green"
        id="pvpJoin"
        style="
          width:100%;
          margin-top:7px
        "
      >
        방 참가
      </button>

    </div>


    <div
      id="pvpConnectedBox"
      class="hidden"
      style="margin-top:10px"
    >

      <div class="row">

        <div>

          <b id="pvpOpponent">
            상대 연결됨
          </b>

          <div
            class="muted"
            id="pvpLineupInfo"
          ></div>

        </div>

        <button
          class="red"
          id="pvpDisconnect"
        >
          연결 종료
        </button>

      </div>

      <button
        class="green"
        id="pvpReady"
        style="
          width:100%;
          margin-top:9px
        "
      >
        ✅ 이 군단으로 준비 완료
      </button>

      <div
        class="pvp-log"
        id="pvpLobbyLog"
      >
        상대방의 준비를 기다립니다.
      </div>

    </div>

  </div>


  <div
    id="pvpBattleBox"
    class="hidden"
    style="margin-top:12px"
  >

    <div class="row">

      <b>
        ⚔️ 실시간 친구 대전
      </b>

      <span
        id="pvpClock"
        class="pill"
      >
        0 / 30초
      </span>

    </div>


    <div
      id="pvpArena"
      class="pvp-arena"
      style="margin-top:9px"
    >

      <div class="row">

        <b>
          🔴 상대 군단
        </b>

        <span
          id="pvpEnemyTotal"
          class="muted"
        ></span>

      </div>

      <div
        id="pvpEnemies"
        class="pvp-team pvp-enemy"
      ></div>


      <div
        class="center"
        style="
          font-weight:900;
          color:#98703b;
          margin:4px 0
        "
        id="pvpBattleText"
      >
        VS
      </div>


      <div class="row">

        <b>
          🟢 내 군단
        </b>

        <span
          id="pvpMyTotal"
          class="muted"
        ></span>

      </div>

      <div
        id="pvpAllies"
        class="pvp-team"
      ></div>

      <div
        id="pvpFx"
        class="pvp-fx"
      ></div>

    </div>


    <div
      id="pvpResult"
      class="center"
      style="
        font-size:18px;
        font-weight:900;
        margin:10px 0
      "
    ></div>


    <div class="muted">
      ✨ 각 떡이의 특수 공격은
      5초마다 사용할 수 있습니다.
    </div>


    <div
      id="pvpSkills"
      class="pvp-skills"
    ></div>


    <div
      class="pvp-log"
      id="pvpBattleLog"
    >
      대전 준비 중입니다.
    </div>


    <button
      class="light"
      id="pvpBackLobby"
      style="
        width:100%;
        margin-top:9px
      "
    >
      대전 로비로 돌아가기
    </button>

  </div>

</div>
`
);


const P=
  id=>
  document.getElementById(id);


const ROOM_PREFIX=
  'tteokgrow-pvp-';


const VERSION=1;


const pvp={

  peer:null,
  conn:null,
  role:null,
  room:'',
  connected:false,
  ready:false,
  remoteReady:false,
  myTeam:null,
  remoteTeam:null,
  battle:null,
  timer:null,
  endedRecorded:false

};


function pvpSay(msg){

  P('pvpLobbyLog')
    .textContent=
    msg;


  P('pvpBattleLog')
    .textContent=
    msg;

}


function pvpStatus(msg){

  P('pvpStatus')
    .textContent=
    msg;

}


const PVP_ERRORS={
  1:{name:'연결 끊김',hint:'상대방과의 연결이 끊어졌습니다. 방을 다시 만들거나 참가해 주세요.'},
  2:{name:'방 코드 없음',hint:'해당 방 코드를 찾을 수 없습니다. 코드를 다시 확인해 주세요.'},
  3:{name:'서버 연결 실패',hint:'서버에 연결하지 못했습니다. 인터넷 상태를 확인하고 잠시 후 다시 시도해 주세요.'}
};
/* opts: {hint:안내문 교체, cleanup:true면 잠시 뒤 로비로 초기화, guardConn:그 사이 연결이 바뀌면 취소} */
function pvpFail(code,detail,opts){
  const info=PVP_ERRORS[code]||PVP_ERRORS[3];
  const hint=(opts&&opts.hint)||info.hint;
  const text=`에러 코드 ${code}: ${info.name} — ${hint}`;
  pvp.failPeer=pvp.peer;
  try{console.warn('[PvP] E'+code,detail||'');}catch(e){}
  if(opts&&opts.cleanup){
    setTimeout(()=>{
      if(opts.guardConn&&pvp.conn!==opts.guardConn){return;}
      pvpCleanupConnection(text,code);
    },200);
  }
  else{
    pvpSay(text);
    pvpStatus('에러 '+code);
  }
}
/* PeerJS 오류 종류 -> 에러코드 */
function pvpErrorCodeFor(err){
  const type=err&&err.type;
  if(type==='peer-unavailable'){return 2;}
  if(type==='webrtc'){return 1;}
  return 3;
}
function pvpCode(){

  const chars=
    'ABCDEFGHJKLMNPQRSTUVWXYZ23456789';


  let s='';


  for(
    let i=0;
    i<6;
    i++
  ){

    s+=
      chars[
        Math.floor(
          Math.random()*
          chars.length
        )
      ];

  }


  return s;

}


function pvpSend(data){

  if(
    pvp.conn &&
    pvp.conn.open
  ){

    try{

      pvp.conn.send(
        data
      );

    }catch(e){}

  }

}


function pvpCleanupConnection(msg,code){
  const note=typeof msg==='string'?msg:'';
  if(pvp.conn){
    pvp.conn._tteokClosing=true;
  }

  if(
    pvp.timer
  ){

    clearInterval(
      pvp.timer
    );


    pvp.timer=null;

  }


  try{

    if(
      pvp.conn
    ){

      pvp.conn.close();

    }

  }catch(e){}


  try{

    if(
      pvp.peer
    ){

      pvp.peer.destroy();

    }

  }catch(e){}


  pvp.peer=null;
  pvp.conn=null;
  pvp.role=null;
  pvp.room='';
  pvp.connected=false;
  pvp.ready=false;
  pvp.remoteReady=false;
  pvp.myTeam=null;
  pvp.remoteTeam=null;
  pvp.battle=null;
  pvp.endedRecorded=false;


  P('pvpHostBox')
    .classList.add(
      'hidden'
    );


  P('pvpJoinBox')
    .classList.add(
      'hidden'
    );


  P('pvpConnectedBox')
    .classList.add(
      'hidden'
    );


  P('pvpBattleBox')
    .classList.add(
      'hidden'
    );


  P('pvpLobby')
    .classList.remove(
      'hidden'
    );


  P('pvpCreate')
    .disabled=
    false;


  P('pvpShowJoin')
    .disabled=
    false;


  pvp.failPeer=null;
  pvpStatus(
    note&&code?('에러 '+code):'연결 안 됨'
  );
  pvpSay(
    note||'새 방을 만들거나 방 코드로 참가해 주세요.'
  );

}


function pvpTeamSnapshot(){

  const lineup=
    (
      game.lineup || []
    )
    .filter(
      i=>
      Number.isInteger(i) &&
      i>=0 &&
      i<game.inv.length
    )
    .slice(
      0,
      5
    );


  return lineup.map(
    (
      idx,
      pos
    )=>{

      const t=
        game.inv[idx];


      return{

        pos,

        name:
          String(
            t.name ||
            (
              '떡이 '+
              (pos+1)
            )
          ).slice(
            0,
            15
          ),

        grade:
          t.grade,

        level:
          Number(t.level)||1,

        topping:
          t.topping ||
          '없음',

        healer:
          !!t.healer,

        atk:
          Number(t.atk)||10,

        maxHp:
          Number(t.maxHp)||100,

        hp:
          Number(t.maxHp)||100,

        cooldown:
          0

      };

    }
  );

}


function pvpSpecialName(top){

  if(
    top==='딸기(불)'
  ){

    return(
      '🔥 불꽃 폭발'
    );

  }


  if(
    top==='멜론(풀)'
  ){

    return(
      '🌿 덩굴 휩쓸기'
    );

  }


  if(
    top==='블루베리(물)'
  ){

    return(
      '💦 물보라'
    );

  }


  return(
    '✨ 반짝 공격'
  );

}


function pvpAdv(
  a,
  b
){

  return(

    a==='딸기(불)' &&
    b==='멜론(풀)'

    ||

    a==='멜론(풀)' &&
    b==='블루베리(물)'

    ||

    a==='블루베리(물)' &&
    b==='딸기(불)'

  );

}


function pvpSum(team){

  return(
    team || []
  ).reduce(
    (
      n,
      t
    )=>

    n+
    Math.max(
      0,
      Number(t.hp)||0
    ),

    0
  );

}


function pvpAlive(team){

  return(
    team || []
  ).filter(
    t=>t.hp>0
  );

}


function pvpRandomAlive(team){

  const a=
    pvpAlive(
      team
    );


  return a.length

  ?

  a[
    Math.floor(
      Math.random()*
      a.length
    )
  ]

  :

  null;

}


/* 상대가 보낸 팀 데이터를 그대로 믿지 않고 등급·레벨로 스탯을 다시 계산 */
function pvpSanitizeTeam(team){
  if(!Array.isArray(team)){return [];}
  return team.slice(0,5).map((raw,pos)=>{
    const t=(raw&&typeof raw==='object')?raw:{};
    const grade=
      Object.prototype.hasOwnProperty.call(GRADES,t.grade)
      ?t.grade
      :'보통';
    const level=
      Math.min(5,Math.max(1,Math.floor(Number(t.level))||1));
    const topping=
      TOPS.includes(t.topping)?t.topping:'없음';
    const b=GRADES[grade]||1;
    const maxHp=Math.floor(100*level*b);
    return{
      pos,
      name:String(t.name||('떡이 '+(pos+1))).slice(0,15),
      grade,
      level,
      topping,
      healer:!!t.healer,
      atk:Math.floor(10*level*b),
      maxHp,
      hp:maxHp,
      cooldown:0
    };
  });
}
function pvpCloneTeam(team){

  return team.map(
    t=>({
      ...t
    })
  );

}


function pvpPackBattle(){

  const b=
    pvp.battle;


  if(
    !b
  ){

    return null;

  }


  return{

    frames:
      b.frames,

    hostTeam:
      b.hostTeam,

    guestTeam:
      b.guestTeam,

    finished:
      b.finished,

    winner:
      b.winner,

    result:
      b.result,

    log:
      b.log

  };

}


function pvpSetupConn(conn){

  pvp.conn=
    conn;


  conn.on(
    'open',
    ()=>{

      pvp.connected=
        true;


      pvpStatus(
        '친구 연결됨'
      );


      P('pvpConnectedBox')
        .classList.remove(
          'hidden'
        );


      P('pvpCreate')
        .disabled=
        true;


      P('pvpShowJoin')
        .disabled=
        true;


      P('pvpOpponent')
        .textContent=
        '👥 친구와 연결되었습니다.';


      pvp.ready=
        false;


      pvp.remoteReady=
        false;


      pvpSend({

        type:
          'hello',

        version:
          VERSION

      });


      pvpSay(
        '연결되었습니다. 전투 출전 인원을 확인한 뒤 준비 완료를 눌러 주세요.'
      );


      pvpRefreshLobbyInfo();

    }
  );


  conn.on(
    'data',
    pvpHandleData
  );


  conn.on(
    'close',
    ()=>{
      if(
        conn._tteokClosing ||
        pvp.conn!==conn ||
        (
          pvp.failPeer &&
          pvp.failPeer===pvp.peer
        )
      ){
        return;
      }
      pvpFail(
        1,
        'close',
        {cleanup:true,guardConn:conn}
      );
    }
  );


  conn.on(
    'error',
    err=>{
      if(conn._tteokClosing){return;}
      pvpFail(
        1,
        err
      );
    }
  );

}


function pvpCreateRoom(){

  /*
   싱글 전투와 친구 대전의 동시 실행 방지
  */

  if(
    battle &&
    !battle.finished
  ){

    pvpSay(
      '싱글 전투가 진행 중입니다. 전투가 끝난 후 친구 대전을 이용해 주세요.'
    );

    return;

  }


  pvpCleanupConnection();


  if(
    typeof Peer==='undefined'
  ){

    try{
      if(window.tteokLoadPeerJS){
        window.tteokLoadPeerJS();
      }
    }catch(e){}
    pvpFail(
      3,
      'PeerJS not loaded',
      {hint:'PeerJS를 불러오지 못했습니다. 인터넷 연결(광고 차단 포함)을 확인하고 몇 초 뒤 다시 눌러 주세요.'}
    );

    return;

  }


  pvp.role=
    'host';


  pvp.room=
    pvpCode();


  pvpStatus(
    '방 만드는 중'
  );


  P('pvpHostBox')
    .classList.remove(
      'hidden'
    );


  P('pvpRoomCode')
    .textContent=
    pvp.room;


  const peer=
    new Peer(
      ROOM_PREFIX+
      pvp.room
    );


  pvp.peer=
    peer;


  peer.on(
    'open',
    ()=>{

      pvpStatus(
        '친구 대기 중'
      );


      pvpSay(
        '방이 만들어졌습니다. 친구가 참가할 때까지 기다려 주세요.'
      );

    }
  );


  peer.on(
    'connection',
    conn=>{

      if(
        pvp.conn &&
        pvp.conn.open
      ){

        try{

          conn.close();

        }catch(e){}


        return;

      }


      pvpSetupConn(
        conn
      );

    }
  );


  peer.on(
    'error',
    err=>{
      if(pvp.peer!==peer){return;}
      if(
        err &&
        err.type==='unavailable-id'
      ){
        pvpFail(
          3,
          'unavailable-id',
          {hint:'방 코드가 우연히 겹쳤습니다. 방 만들기를 다시 눌러 주세요.'}
        );
      }
      else{
        pvpFail(
          pvpErrorCodeFor(err),
          err&&(err.type||err.message)
        );
      }
    }
  );
  peer.on(
    'disconnected',
    ()=>{
      if(
        pvp.peer!==peer ||
        pvp.connected ||
        pvp.failPeer===peer
      ){
        return;
      }
      pvpFail(
        3,
        'disconnected'
      );
      try{
        peer.reconnect();
      }catch(e){}
    }
  );
  setTimeout(
    ()=>{
      if(
        pvp.peer===peer &&
        !peer.open &&
        pvp.failPeer!==peer
      ){
        pvpFail(
          3,
          'open timeout'
        );
      }
    },
    10000
  );

}


function pvpJoinRoom(){

  /*
   싱글 전투와 친구 대전의 동시 실행 방지
  */

  if(
    battle &&
    !battle.finished
  ){

    pvpSay(
      '싱글 전투가 진행 중입니다. 전투가 끝난 후 친구 대전을 이용해 주세요.'
    );

    return;

  }


  const code=
    P('pvpCodeInput')
      .value
      .toUpperCase()
      .replace(
        /[^A-Z0-9]/g,
        ''
      )
      .slice(
        0,
        6
      );


  if(
    code.length!==6
  ){

    pvpFail(
      2,
      'invalid code',
      {hint:'6자리 방 코드를 입력해 주세요.'}
    );

    return;

  }


  pvpCleanupConnection();


  if(
    typeof Peer==='undefined'
  ){

    try{
      if(window.tteokLoadPeerJS){
        window.tteokLoadPeerJS();
      }
    }catch(e){}
    pvpFail(
      3,
      'PeerJS not loaded',
      {hint:'PeerJS를 불러오지 못했습니다. 인터넷 연결(광고 차단 포함)을 확인하고 몇 초 뒤 다시 눌러 주세요.'}
    );

    return;

  }


  pvp.role=
    'guest';


  pvp.room=
    code;


  pvpStatus(
    '접속 중'
  );


  P('pvpJoinBox')
    .classList.remove(
      'hidden'
    );


  P('pvpCodeInput')
    .value=
    code;


  const peer=
    new Peer();


  pvp.peer=
    peer;


  peer.on(
    'open',
    ()=>{
      const conn=
        peer.connect(
          ROOM_PREFIX+code,
          {reliable:true}
        );
      pvpSetupConn(
        conn
      );
      setTimeout(
        ()=>{
          if(
            pvp.peer===peer &&
            !pvp.connected &&
            !conn.open &&
            pvp.failPeer!==peer
          ){
            pvpFail(
              1,
              'connect timeout'
            );
          }
        },
        15000
      );
    }
  );


  peer.on(
    'error',
    err=>{
      if(pvp.peer!==peer){return;}
      pvpFail(
        pvpErrorCodeFor(err),
        err&&(err.type||err.message)
      );
    }
  );
  peer.on(
    'disconnected',
    ()=>{
      if(
        pvp.peer!==peer ||
        pvp.connected ||
        pvp.failPeer===peer
      ){
        return;
      }
      pvpFail(
        3,
        'disconnected'
      );
    }
  );
  setTimeout(
    ()=>{
      if(
        pvp.peer===peer &&
        !peer.open &&
        pvp.failPeer!==peer
      ){
        pvpFail(
          3,
          'open timeout'
        );
      }
    },
    10000
  );

}


function pvpRefreshLobbyInfo(){

  const team=
    pvpTeamSnapshot();


  P('pvpLineupInfo')
    .textContent=

    team.length

    ?

    `현재 선택된 출전 떡이: ${team.length}마리`

    :

    '출전 떡이를 먼저 선택해 주세요.';


  P('pvpReady')
    .disabled=

    !pvp.connected

    ||

    team.length===0;


  P('pvpReady')
    .textContent=

    pvp.ready

    ?

    '✅ 준비 완료 취소'

    :

    '✅ 이 군단으로 준비 완료';

}


function pvpToggleReady(){

  if(
    !pvp.connected
  ){

    return;

  }


  const team=
    pvpTeamSnapshot();


  if(
    !team.length
  ){

    pvpSay(
      '전투 편성에서 출전 떡이를 1마리 이상 선택해 주세요.'
    );

    return;

  }


  pvp.ready=
    !pvp.ready;


  if(
    pvp.ready
  ){

    pvp.myTeam=
      team;

  }


  pvpSend({

    type:
      'ready',

    ready:
      pvp.ready,

    team:
      pvp.ready
      ?
      team
      :
      null

  });


  pvpRefreshLobbyInfo();


  pvpSay(

    pvp.ready

    ?

    (
      pvp.remoteReady

      ?

      '두 군단 모두 준비되었습니다. 전투를 시작합니다.'

      :

      '준비 완료했습니다. 상대방을 기다립니다.'
    )

    :

    '준비를 취소했습니다.'

  );


  if(
    pvp.role===
    'host'
  ){

    pvpMaybeStart();

  }

}


function pvpMaybeStart(){

  if(
    pvp.role!=='host'

    ||

    !pvp.ready

    ||

    !pvp.remoteReady

    ||

    !pvp.myTeam

    ||

    !pvp.remoteTeam
  ){

    return;

  }


  const hostTeam=
    pvpCloneTeam(
      pvp.myTeam
    );


  const guestTeam=
    pvpCloneTeam(
      pvp.remoteTeam
    );


  pvp.battle={

    frames:0,

    hostTeam,

    guestTeam,

    finished:false,

    winner:null,

    result:'',

    log:
      '친구 대전을 시작했습니다.'

  };


  pvp.endedRecorded=
    false;


  P('pvpBattleBox')
    .classList.remove(
      'hidden'
    );


  P('pvpLobby')
    .classList.add(
      'hidden'
    );


  pvpSend({

    type:
      'battleStart',

    battle:
      pvpPackBattle()

  });


  pvpRenderBattle();


  if(
    pvp.timer
  ){

    clearInterval(
      pvp.timer
    );

  }


  pvp.timer=
    setInterval(
      pvpHostTick,
      1000/30
    );

}


function pvpHandleData(data){

  if(
    !data ||
    typeof data!=='object'
  ){

    return;

  }


  if(
    data.type==='hello'
  ){

    if(
      data.version!==
      VERSION
    ){

      pvpSay(
        '상대방과 게임 버전이 다를 수 있습니다.'
      );

    }

  }

  else if(
    data.type==='ready'
  ){

    pvp.remoteReady=
      !!data.ready;


    pvp.remoteTeam=
        data.ready &&
        Array.isArray(data.team) &&
        pvpSanitizeTeam(data.team).length
        ?
        pvpSanitizeTeam(data.team)
        :
        null;


    pvpSay(

      pvp.remoteReady

      ?

      '상대방이 준비 완료했습니다.'

      :

      '상대방이 준비를 취소했습니다.'

    );


    if(
      pvp.role==='host'
    ){

      pvpMaybeStart();

    }

  }

  else if(
    data.type==='battleStart'

    &&

    pvp.role==='guest'
  ){

    pvp.battle=
      data.battle;


    pvp.endedRecorded=
      false;


    P('pvpBattleBox')
      .classList.remove(
        'hidden'
      );


    P('pvpLobby')
      .classList.add(
        'hidden'
      );


    pvpRenderBattle();

  }

  else if(
    data.type==='battleState'

    &&

    pvp.role==='guest'
  ){

    pvp.battle=
      data.battle;


    pvpRenderBattle();

  }

  else if(
    data.type==='skill'

    &&

    pvp.role==='host'
  ){

    pvpHostUseSkill(
      'guest',
      Number(
        data.pos
      )
    );

  }

  else if(
    data.type==='effect'
  ){

    pvpShowEffect(
      data.topping,
      data.name,
      data.fromRole
    );

  }

  else if(
    data.type==='backLobby'
  ){

    pvpReturnLobby(
      false
    );

  }

}


function pvpHostTick(){

  const b=
    pvp.battle;


  if(
    !b ||
    b.finished
  ){

    return;

  }


  b.frames++;


  for(
    const t of[
      ...b.hostTeam,
      ...b.guestTeam
    ]
  ){

    if(
      t.cooldown>0
    ){

      t.cooldown--;

    }

  }


  if(
    b.frames%30===0
  ){

    pvpAutoSide(
      b.hostTeam,
      b.guestTeam
    );


    pvpAutoSide(
      b.guestTeam,
      b.hostTeam
    );


    if(
      pvpCheckEnd()
    ){

      return;

    }

  }


  if(
    b.frames%150===0
  ){

    pvpHealSide(
      b.hostTeam
    );


    pvpHealSide(
      b.guestTeam
    );

  }


  if(
    b.frames>=900
  ){

    const h=
      pvpSum(
        b.hostTeam
      );


    const g=
      pvpSum(
        b.guestTeam
      );


    if(
      h>g
    ){

      pvpFinish(
        'host',

        `30초 종료! 남은 HP 판정승 (방장 ${h} / 참가자 ${g})`
      );

    }

    else if(
      g>h
    ){

      pvpFinish(
        'guest',

        `30초 종료! 남은 HP 판정승 (참가자 ${g} / 방장 ${h})`
      );

    }

    else{

      pvpFinish(
        'draw',

        `30초 종료! 남은 HP가 같아 무승부입니다. (${h} / ${g})`
      );

    }


    return;

  }


  if(
    b.frames%6===0
  ){

    pvpSend({

      type:
        'battleState',

      battle:
        pvpPackBattle()

    });


    pvpRenderBattle();

  }

}


function pvpAutoSide(
  attacking,
  defending
){

  for(
    const a of attacking
  ){

    if(
      a.hp<=0
    ){

      continue;

    }


    const target=
      pvpRandomAlive(
        defending
      );


    if(
      !target
    ){

      break;

    }


    let dmg=
      Math.max(
        3,

        Math.round(
          a.atk*.36+
          rand(
            1,
            5
          )
        )
      );


    if(
      pvpAdv(
        a.topping,
        target.topping
      )
    ){

      dmg=
        Math.round(
          dmg*1.25
        );

    }


    target.hp=
      Math.max(
        0,
        target.hp-dmg
      );

  }

}


function pvpHealSide(team){
  let healerCount=0;
  for(
    const h of team
  ){
    if(!h.healer){
      continue;
    }
    healerCount++;
    if(
      healerCount>MAX_HEALERS ||
      h.hp<=0
    ){
      continue;
    }


    for(
      const t of team
    ){

      if(
        t.hp>0

        &&

        t.topping===
        h.topping
      ){

        const amount=
          Math.max(
            1,

            Math.floor(
              (
                t.maxHp-
                t.hp
              )
              /
              2
            )
          );


        t.hp=
          Math.min(
            t.maxHp,
            t.hp+amount
          );

      }

    }

  }

}


function pvpCheckEnd(){

  const b=
    pvp.battle;


  const h=
    pvpSum(
      b.hostTeam
    );


  const g=
    pvpSum(
      b.guestTeam
    );


  if(
    h===0 &&
    g===0
  ){

    pvpFinish(
      'draw',
      '양쪽 군단이 모두 전멸하여 무승부입니다.'
    );

    return true;

  }


  if(
    g===0
  ){

    pvpFinish(
      'host',
      '상대 군단을 전멸시켰습니다.'
    );

    return true;

  }


  if(
    h===0
  ){

    pvpFinish(
      'guest',
      '상대 군단을 전멸시켰습니다.'
    );

    return true;

  }


  return false;

}


function pvpFinish(
  winner,
  msg
){

  const b=
    pvp.battle;


  if(
    !b ||
    b.finished
  ){

    return;

  }


  b.finished=
    true;


  b.winner=
    winner;


  b.result=
    msg;


  b.log=
    msg;


  if(
    pvp.timer
  ){

    clearInterval(
      pvp.timer
    );


    pvp.timer=
      null;

  }


  pvpSend({

    type:
      'battleState',

    battle:
      pvpPackBattle()

  });


  pvpRenderBattle();

}


function pvpUseSkill(pos){

  if(
    !pvp.battle ||
    pvp.battle.finished
  ){

    return;

  }


  if(
    pvp.role==='host'
  ){

    pvpHostUseSkill(
      'host',
      pos
    );

  }

  else{

    pvpSend({

      type:
        'skill',

      pos

    });

  }

}


function pvpHostUseSkill(
  sideName,
  pos
){

  const b=
    pvp.battle;


  if(
    !b ||
    b.finished
  ){

    return;

  }


  const attacking=

    sideName==='host'

    ?

    b.hostTeam

    :

    b.guestTeam;


  const defending=

    sideName==='host'

    ?

    b.guestTeam

    :

    b.hostTeam;


  const t=
    attacking[pos];


  if(
    !t ||
    t.hp<=0 ||
    t.cooldown>0
  ){

    return;

  }


  const target=
    pvpRandomAlive(
      defending
    );


  if(
    !target
  ){

    return;

  }


  let damage=
    Math.max(
      18,

      Math.round(
        t.atk*1.4+
        rand(
          12,
          25
        )
      )
    );


  const critical=

    t.topping!=='없음'

    &&

    pvpAdv(
      t.topping,
      target.topping
    )

    &&

    rand(1,100)<=CRIT_CHANCE;


  if(
    critical
  ){

    damage=
      critDamage(damage,target);

  }


  target.hp=
    Math.max(
      0,
      target.hp-damage
    );


  t.cooldown=
    150;


  b.log=
    `${t.name}의 ${pvpSpecialName(t.topping)}! ${target.name}에게 ${damage} 피해${critical?' (상성 치명타)':''}`;


  pvpShowEffect(
    t.topping,
    t.name,
    sideName
  );


  pvpSend({

    type:
      'effect',

    topping:
      t.topping,

    name:
      t.name,

    fromRole:
      sideName

  });


  if(
    !pvpCheckEnd()
  ){

    pvpSend({

      type:
        'battleState',

      battle:
        pvpPackBattle()

    });


    pvpRenderBattle();

  }

}


let pvpFxToken=0;


function pvpShowEffect(
  top,
  name,
  fromRole
){

  const layer=
    P('pvpFx');


  if(
    !layer
  ){

    return;

  }


  const token=
    ++pvpFxToken;


  let html='';
  let duration=950;


  if(
    top==='딸기(불)'
  ){

    duration=2000;


    html=

      '<div class="pvp-fire">'+

      Array.from(
        {
          length:9
        },

        (_,i)=>

        `<i
          style="
            left:${i*12-3}%;
            animation-delay:${i*.06}s
          "
        >🔥</i>`

      ).join('')

      +

      '</div>';

  }

  else if(
    top==='멜론(풀)'
  ){

    duration=1250;


    html=`

    <div class="pvp-vine">

      <svg
        viewBox="0 0 700 220"
        preserveAspectRatio="none"
      >

        <path
          d="M-50 170Q105 -15 215 105T430 70T750 15"
          fill="none"
          stroke="#2e6d37"
          stroke-width="26"
          stroke-linecap="round"
        />

        <path
          d="M-50 170Q105 -15 215 105T430 70T750 15"
          fill="none"
          stroke="#7dc35c"
          stroke-width="14"
          stroke-linecap="round"
        />

        ${
          [
            65,
            140,
            220,
            300,
            390,
            480,
            570,
            650
          ].map(
            (
              x,
              i
            )=>`

            <ellipse
              cx="${x}"
              cy="${i%2?55:150}"
              rx="28"
              ry="14"
              transform="rotate(${i%2?-35:35} ${x} ${i%2?55:150})"
              fill="#58a94a"
              stroke="#307735"
              stroke-width="3"
            />

            `
          ).join('')
        }

      </svg>

    </div>

    `;

  }

  else if(
    top==='블루베리(물)'
  ){

    duration=1350;


    html=

      '<div class="pvp-water">'+

      Array.from(
        {
          length:20
        },

        (_,i)=>

        `<i
          style="
            --x:${4+i*4.6}%;
            --d:${(i%6)*.06}s
          "
        >💧</i>`

      ).join('')

      +

      '</div>';

  }

  else{

    html=
      '<div class="pvp-neutral">✦</div>';

  }


  const mine=

    fromRole===pvp.role

    ?

    '내'

    :

    '상대';


  layer.innerHTML=

    html+

    `<div class="pvp-fx-label">${mine} ${safe(name)}의 특수 공격!</div>`;


  setTimeout(
    ()=>{

      if(
        token===
        pvpFxToken
      ){

        layer.innerHTML='';

      }

    },

    duration
  );

}


function pvpRenderBattle(){

  const b=
    pvp.battle;


  if(
    !b
  ){

    return;

  }


  const myTeam=

    pvp.role==='host'

    ?

    b.hostTeam

    :

    b.guestTeam;


  const enemyTeam=

    pvp.role==='host'

    ?

    b.guestTeam

    :

    b.hostTeam;


  P('pvpClock')
    .textContent=

    Math.min(
      30,

      Math.floor(
        (
          b.frames||0
        )
        /
        30
      )
    )

    +

    ' / 30초';


  P('pvpMyTotal')
    .textContent=

    '합계 '+
    pvpSum(
      myTeam
    ).toLocaleString()
    +
    ' HP';


  P('pvpEnemyTotal')
    .textContent=

    '합계 '+
    pvpSum(
      enemyTeam
    ).toLocaleString()
    +
    ' HP';


  P('pvpEnemies')
    .innerHTML=

    enemyTeam
      .map(
        t=>
        pvpUnitHTML(
          t,
          true
        )
      )
      .join('');


  P('pvpAllies')
    .innerHTML=

    myTeam
      .map(
        t=>
        pvpUnitHTML(
          t,
          false
        )
      )
      .join('');


  P('pvpBattleText')
    .textContent=

    b.finished

    ?

    '전투 종료'

    :

    'VS';


  P('pvpResult')
    .textContent=
    pvpResultText(
      b
    );


  P('pvpBattleLog')
    .textContent=

    b.log

    ||

    '전투 중입니다.';


  P('pvpSkills')
    .innerHTML=

    myTeam.map(
      (
        t,
        i
      )=>`

      <button
        class="pvp-skill"
        data-pvp-skill="${i}"
        ${
          b.finished
          ||
          t.hp<=0
          ||
          t.cooldown>0

          ?

          'disabled'

          :

          ''
        }
      >

        <b>
          ${safe(t.name)}
        </b>

        <small>
          ${pvpSpecialName(t.topping)}
        </small>

        <small>

          ${
            t.hp<=0

            ?

            '전투 불가'

            :

            t.cooldown>0

            ?

            '충전 '+
            Math.ceil(
              t.cooldown/30
            )
            +
            '초'

            :

            '사용 가능'
          }

        </small>

      </button>

      `

    ).join('');


  P('pvpSkills')
    .querySelectorAll(
      '[data-pvp-skill]'
    )
    .forEach(
      btn=>

      btn.onclick=
      ()=>pvpUseSkill(
        Number(
          btn.dataset.pvpSkill
        )
      )
    );


  if(
    b.finished

    &&

    !pvp.endedRecorded
  ){

    pvp.endedRecorded=
      true;


    const win=
      b.winner===
      pvp.role;


    if(
      win
    ){

      game.pvpWins=
        (
          Number(
            game.pvpWins
          )
          ||
          0
        )
        +
        1;


      save();

    }

  }

}


function pvpUnitHTML(
  t,
  enemy
){

  const pct=

    t.maxHp

    ?

    Math.max(
      0,

      100*
      t.hp/
      t.maxHp
    )

    :

    0;


  return`

  <div
    class="
      pvp-unit
      ${enemy?'pvp-enemy':''}
      ${t.hp<=0?'dead':''}
    "
  >

    ${
      tteokSVG(
        t,
        enemy,
        67
      )
    }

    <div class="truncate">

      <b>
        ${safe(t.name)}
      </b>

    </div>

    <div class="pvp-hp">

      <span
        style="
          width:${pct}%
        "
      ></span>

    </div>

    <div>

      ${
        Math.max(
          0,
          Math.round(
            t.hp
          )
        )
      }

      /

      ${
        Math.round(
          t.maxHp
        )
      }

    </div>

    <div class="muted">
      ${t.topping}
    </div>

  </div>

  `;

}


function pvpResultText(b){

  if(
    !b.finished
  ){

    return '';

  }


  if(
    b.winner===
    'draw'
  ){

    return(
      '🤝 무승부입니다.'
    );

  }


  return(

    b.winner===
    pvp.role

    ?

    '🏆 승리했습니다!'

    :

    '💥 패배했습니다.'

  );

}


function pvpReturnLobby(
  send=true
){

  if(
    pvp.timer
  ){

    clearInterval(
      pvp.timer
    );


    pvp.timer=null;

  }


  pvp.battle=null;
  pvp.ready=false;
  pvp.remoteReady=false;
  pvp.myTeam=null;
  pvp.remoteTeam=null;
  pvp.endedRecorded=false;


  P('pvpBattleBox')
    .classList.add(
      'hidden'
    );


  P('pvpLobby')
    .classList.remove(
      'hidden'
    );


  pvpRefreshLobbyInfo();


  pvpSay(
    '다시 군단을 선택하고 준비해 주세요.'
  );


  if(
    send
  ){

    pvpSend({
      type:
        'backLobby'
    });

  }

}


P('pvpCreate')
  .onclick=
  pvpCreateRoom;


P('pvpShowJoin')
  .onclick=
  ()=>{

    P('pvpJoinBox')
      .classList.toggle(
        'hidden'
      );


    P('pvpHostBox')
      .classList.add(
        'hidden'
      );

  };


P('pvpJoin')
  .onclick=
  pvpJoinRoom;


P('pvpCodeInput')
  .oninput=
  e=>{

    e.target.value=

      e.target.value
        .toUpperCase()
        .replace(
          /[^A-Z0-9]/g,
          ''
        )
        .slice(
          0,
          6
        );

  };


P('pvpReady')
  .onclick=
  pvpToggleReady;


P('pvpDisconnect')
  .onclick=
  pvpCleanupConnection;


P('pvpBackLobby')
  .onclick=
  ()=>pvpReturnLobby(
    true
  );


/*
 기존 편성 변경 시
 PvP 준비 상태를 자동 취소합니다.
*/

const oldToggleTeam=
  window.toggleTeam;


if(
  typeof oldToggleTeam===
  'function'
){

  window.toggleTeam=
  function(i){

    const beforeLineup=
      JSON.stringify(
        game.lineup
      );

    oldToggleTeam(i);

    /* 편성이 실제로 바뀌지 않았다면(힐러 제한 등) 준비 상태를 유지 */
    if(
      JSON.stringify(
        game.lineup
      )===beforeLineup
    ){
      return;
    }


    if(
      pvp.connected &&
      pvp.ready
    ){

      pvp.ready=
        false;


      pvpSend({

        type:
          'ready',

        ready:
          false,

        team:
          null

      });


      pvpSay(
        '출전 인원이 변경되어 준비 상태가 취소되었습니다.'
      );

    }


    pvpRefreshLobbyInfo();

  };

}


window.addEventListener(
  'beforeunload',
  ()=>{

    try{

      if(
        pvp.conn
      ){

        pvp.conn.close();

      }


      if(
        pvp.peer
      ){

        pvp.peer.destroy();

      }

    }catch(e){}

  }
);


pvpRefreshLobbyInfo();

})();

</script>


<!-- =========================================
     미니게임 : 점프맵 (새싹 슬라임)
     게임 전체가 아래 text/html 블록에 들어 있고, 버튼을 누르면 iframe(srcdoc)으로 실행됩니다.
     (게임 코드 안의 스크립트 닫는 태그는 백슬래시로 이스케이프되어 있음)
========================================= -->
<script type="text/html" id="battleGameSrc"><!doctype html>
<html lang="ko">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>떡이 전투</title>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Do+Hyeon&display=swap">
<style>
:root{--bg:#f3f6f2;--grid:#dbe5dd;--ink:#1c2330;--panel:#fff;--sub:#5d6a78;--me:#2b5cff;--foe:#e8356d;color-scheme:light;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#161b22;--grid:#222a35;--ink:#e8edf3;--panel:#1f2630;--sub:#98a4b3;--me:#6c8cff;--foe:#ff6b95;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#161b22;--grid:#222a35;--ink:#e8edf3;--panel:#1f2630;--sub:#98a4b3;--me:#6c8cff;--foe:#ff6b95;color-scheme:dark}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font-family:"Do Hyeon","Apple SD Gothic Neo","Malgun Gothic",sans-serif}
main{max-width:860px;margin:0 auto;padding:12px}
.hud{display:flex;flex-wrap:wrap;justify-content:space-between;align-items:center;gap:8px;font-size:18px;margin-bottom:8px}
.hud span{background:var(--panel);padding:4px 10px;border-radius:8px}
.hud .me{color:var(--me)}.hud .foe{color:var(--foe)}
.stage{position:relative}
canvas{display:block;width:100%;height:auto;border-radius:10px;border:2px solid var(--ink)}
.ov{position:absolute;inset:0;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:12px;padding:20px;text-align:center;background:color-mix(in srgb,var(--bg) 88%,transparent);border-radius:10px}
.ov[hidden]{display:none}
.ov h1{margin:0;font-size:40px;font-weight:400}
.ov p{margin:0;max-width:34em;line-height:1.5;color:var(--sub);font-size:16px}
button{font:inherit;color:inherit;cursor:pointer}
.go{background:var(--me);color:#fff;border:0;border-radius:10px;padding:10px 28px;font-size:22px}
#ctl{display:grid;grid-template-columns:repeat(5,1fr);gap:8px;margin-top:10px}
#ctl button{background:var(--panel);border:2px solid var(--grid);border-radius:10px;padding:8px 4px;display:flex;flex-direction:column;align-items:center;gap:2px;font-size:16px}
#ctl button small{color:var(--sub);font-size:12px}
#ctl svg{width:30px;height:30px;fill:var(--me);stroke:var(--ink);stroke-width:2;stroke-linejoin:round}
#ctl button[aria-pressed="true"]{border-color:var(--me)}
#ctl button:disabled{opacity:.45;cursor:default}
button:focus-visible{outline:3px solid var(--me);outline-offset:2px}
#sel{text-align:center}#sel h1{font-weight:400;font-size:40px;margin:16px 0 4px}#sel p{color:var(--sub);margin:0}body.sel .gm,body:not(.sel) #sel{display:none}
#stg{display:grid;grid-template-columns:repeat(5,1fr);gap:8px;max-width:520px;margin:14px auto}#stg button{aspect-ratio:1;background:var(--panel);border:2px solid var(--grid);border-radius:12px;display:flex;flex-direction:column;align-items:center;justify-content:center;font-size:22px}#stg small{font-size:12px;color:var(--sub);min-height:14px}#stg button.done{border-color:var(--me)}#stg button.boss{border-color:var(--foe)}#stg button:disabled{opacity:.4;cursor:default}
.go.alt{background:var(--panel);color:var(--ink);border:2px solid var(--ink)}
.tools button:disabled{opacity:.45;cursor:default}
#upg{display:flex;flex-wrap:wrap;gap:8px;justify-content:center;max-width:520px;margin:0 auto 16px}#upg p{width:100%;margin:0;color:var(--sub)}#upg button{flex:1 1 150px;background:var(--panel);border:2px solid var(--grid);border-radius:10px;padding:8px;font-size:15px}#upg button:disabled{opacity:.45}
#tree{display:grid;grid-template-columns:repeat(4,1fr);gap:6px;max-width:560px;margin:0 auto 20px}#tree button{background:var(--panel);border:2px solid var(--grid);border-radius:10px;padding:6px 4px;font-size:13px;line-height:1.25;min-height:64px}#tree button.own{border-color:var(--me)}#tree button:disabled{opacity:.45}#tree .x{grid-column:1/-1}
#gear{max-width:560px;margin:0 auto 24px;text-align:left}#gear h3{font-weight:400;color:var(--sub);margin:8px 0}#gear .sl{display:grid;grid-template-columns:repeat(5,1fr);gap:6px}#gear .sl div{border:2px dashed var(--grid);border-radius:10px;padding:6px 4px;font-size:12px;min-height:70px;text-align:center}#gear .inv{display:flex;flex-direction:column;gap:6px}#gear .inv button{background:var(--panel);border:2px solid var(--grid);border-radius:10px;padding:8px;font-size:14px;text-align:left}#tree h3{grid-column:1/-1;margin:0;font-weight:400;color:var(--sub)}
.tools{display:flex;flex-wrap:wrap;gap:6px;margin-top:8px}.tools button{flex:1 1 72px;background:var(--panel);border:2px solid var(--grid);border-radius:10px;padding:6px;font-size:15px}
.rule{text-align:center;color:var(--sub);font-size:15px;margin:10px 0 0}
@media (max-width:480px){#ctl{gap:4px}#ctl button{font-size:14px;padding:6px 2px}}
</style>
</head>
<body class="sel">
<main>
<section id="sel"><h1>떡이 전투</h1><p>적 기지를 부수고 다음 스테이지를 열어요. 5의 배수는 보스!</p><div id="stg"></div><div id="upg"></div><div id="tree"></div><div id="gear"></div></section>
<div class="gm">
<div class="hud"><span id="gold"></span><span class="me" id="mylv"></span><span class="foe" id="foelv"></span></div>
<div class="stage">
<canvas id="c" width="800" height="450"></canvas>
<div class="ov" id="ov" hidden><h1 id="ot">떡이 전투</h1><p id="od">기지가 일정 시간마다 떡이를 소환해요. 아래에서 다음에 소환할 떡이를 고르고, 골드로 기지를 레벨업하면 소환 간격이 줄어들어요. 적 기지를 부수면 승리!</p><button class="go" id="gb">다시 하기</button><button class="go alt" id="gs">스테이지 선택</button></div>
</div>
<div class="tools"><button id="wl">벽 설치 (30)</button><button id="wo">벽: 가로</button><button id="pz">일시정지</button><button id="sp">속도 ×1</button><button id="sn">소리 켜짐</button></div>
<div class="tools" id="sk"></div>
<div id="ctl"><button id="up"></button></div>
<p class="rule">궁수 → 딜러 → 탱커 → 궁수 (화살표 방향이 상성 우위, 대포는 상성 없음) · 키보드 1·2·3·4 선택, L 레벨업</p>
</div>
</main>
<script>
const cv=document.getElementById('c'),ctx=cv.getContext('2d'),dpr=Math.min(window.devicePixelRatio||1,2);
cv.width=800*dpr;cv.height=450*dpr;ctx.scale(dpr,dpr);
const C={};
let BG;function mkbg(){BG=document.createElement('canvas');BG.width=800*dpr;BG.height=450*dpr;const g=BG.getContext('2d');g.scale(dpr,dpr);g.fillStyle=C.bg;g.fillRect(0,0,800,450);g.strokeStyle=C.grid;g.beginPath();for(let x=0;x<=800;x+=40){g.moveTo(x,0);g.lineTo(x,450)}for(let y=0;y<=450;y+=40){g.moveTo(0,y);g.lineTo(800,y)}g.stroke();const gr=g.createLinearGradient(0,0,800,0);gr.addColorStop(0,C.me);gr.addColorStop(.35,'transparent');gr.addColorStop(.65,'transparent');gr.addColorStop(1,C.foe);g.globalAlpha=.14;g.fillStyle=gr;g.fillRect(0,0,800,450);g.globalAlpha=1}
function readC(){const s=getComputedStyle(document.documentElement);['bg','grid','ink','me','foe'].forEach(k=>C[k]=s.getPropertyValue('--'+k).trim());mkbg()}
readC();matchMedia('(prefers-color-scheme: dark)').addEventListener('change',readC);
const T={
 d:{n:'궁수',role:'궁수',hp:40,dmg:9,rng:150,spd:45,cd:1,r:12,beats:'t',pts:[[0,-1],[1,0],[0,1],[-1,0]]},
 s:{n:'탱커',role:'탱커',hp:130,dmg:6,rng:4,spd:38,cd:.8,r:17,beats:'d',pts:[[-.85,-.85],[.85,-.85],[.85,.85],[-.85,.85]]},
 t:{n:'딜러',role:'딜러',hp:55,dmg:15,rng:4,spd:58,cd:.7,r:12,beats:'s',pts:[[1,0],[-.5,.87],[-.5,-.87]]},
 h:{n:'대포',role:'대포',hp:50,dmg:28,rng:200,spd:24,cd:2.2,r:13,w:1.75,beats:null,pts:[[1,0],[.5,.87],[-.5,.87],[-1,0],[-.5,-.87],[.5,-.87]]}
};
Object.defineProperty(T,'w',{value:{n:'벽',hp:300,dmg:0,rng:0,spd:0,cd:99,r:20,beats:null,pts:[[-3,-1],[3,-1],[3,1],[-3,1]]}});
const VP=[[-1,-3],[1,-3],[1,3],[-1,3]];
Object.values(T).forEach(t=>t.top=Math.max(...t.pts.map(p=>-p[1])));
function blob(x,y,rx,ry){ctx.beginPath();ctx.ellipse(x,y,rx,ry,0,0,6.2832)}
function char(x,y,rx,ry,col,dir,m,type,lg){
const lw=Math.max(1.6,ry*.17),R='#222',ty=y-ry;
ctx.lineJoin='round';ctx.lineCap='round';ctx.strokeStyle=R;
ctx.lineWidth=lw*1.1;ctx.beginPath();ctx.moveTo(x,ty+lw*.5);ctx.lineTo(x-rx*.05,ty-ry*.28);ctx.stroke();
ctx.fillStyle=col;ctx.lineWidth=lw;
[[-1,.44],[1,.36]].forEach(([k,ox])=>{ctx.beginPath();ctx.ellipse(x+k*rx*ox,ty-ry*.42,rx*.34,ry*.24,-k*.18,0,6.2832);ctx.fill();ctx.stroke()});
const ex=rx*.36,er=Math.max(1.5,ry*.14)*(m===2?1.25:1),fy=y+ry*.05;ctx.fillStyle=R;
if(m===1){ctx.lineWidth=Math.max(1.2,lw*.7);ctx.beginPath();[-1,1].forEach(k=>{const cx=x+k*ex;ctx.moveTo(cx-er,fy-er);ctx.lineTo(cx+er,fy+er);ctx.moveTo(cx+er,fy-er);ctx.lineTo(cx-er,fy+er)});ctx.stroke()}
else[-1,1].forEach(k=>{ctx.beginPath();ctx.arc(x+k*ex+dir*er*.4,fy-k*ry*.04,er,0,6.2832);ctx.fill()});
ctx.save();
if(type==='d'){ctx.translate(x+dir*rx*.8,y);ctx.scale(dir,1);const B=ry*1.35,ax=-B*.45,ex2=ax+Math.cos(1.1)*B,sy=Math.sin(1.1)*B,dr=lg>0?0:1;ctx.strokeStyle='#8b5a2b';ctx.lineWidth=lw*1.3;ctx.beginPath();ctx.arc(ax,0,B,-1.1,1.1);ctx.stroke();ctx.strokeStyle=R;ctx.lineWidth=1;ctx.beginPath();ctx.moveTo(ex2,-sy);ctx.lineTo(ex2-dr*B*.3,0);ctx.lineTo(ex2,sy);ctx.stroke();if(dr){ctx.lineWidth=lw*.8;ctx.beginPath();ctx.moveTo(ex2-B*.3,0);ctx.lineTo(B*.95,0);ctx.stroke()}}
else if(type==='t'){ctx.translate(x+dir*rx*.7,y+ry*.25);ctx.scale(dir,1);ctx.rotate(lg>0?-1.1+(1-lg/.12)*2.4:-1);ctx.lineWidth=lw*1.2;ctx.strokeStyle='#8b5a2b';ctx.beginPath();ctx.moveTo(-3,0);ctx.lineTo(2,0);ctx.stroke();ctx.strokeStyle=R;ctx.lineWidth=lw;ctx.beginPath();ctx.moveTo(2,-ry*.3);ctx.lineTo(2,ry*.3);ctx.stroke();ctx.beginPath();ctx.moveTo(2,0);ctx.lineTo(2+rx*1.5,0);ctx.lineWidth=lw*1.9;ctx.stroke();ctx.strokeStyle='#eaf0f7';ctx.lineWidth=lw*.8;ctx.stroke()}
else if(type==='h'){ctx.translate(x+dir*rx*.15,y-ry*.45);ctx.scale(dir,1);ctx.fillStyle='#6b7a5a';ctx.strokeStyle=R;ctx.lineWidth=lw;ctx.beginPath();ctx.rect(-rx*.7,-ry*.26,rx*2,ry*.52);ctx.fill();ctx.stroke();ctx.fillStyle='#4a5640';ctx.beginPath();ctx.rect(rx*1.15,-ry*.34,rx*.2,ry*.68);ctx.fill();ctx.stroke();if(lg>0){ctx.fillStyle='#ffd23f';ctx.beginPath();ctx.arc(rx*1.5,0,ry*.55,0,6.2832);ctx.fill()}}
ctx.restore()}
const AM=Array.from({length:14},(_,i)=>({x:Math.random()*800,y:20+Math.random()*410,v:6+Math.random()*10,r:10+Math.random()*16,p:Object.values(T)[i%4].pts}));
const PENT=[0,1,2,3,4].map(i=>[Math.cos(-Math.PI/2+i*1.2566),Math.sin(-Math.PI/2+i*1.2566)]);
const MAXLV=8,BY=225,COUNTER={t:'d',s:'t',d:'s',h:'t'};
const itv=l=>Math.max(1.2,4*Math.pow(.8,l-1)),cost=l=>Math.round(40*Math.pow(1.55,l-1)),need=s=>itv(s.lv)*(T[s.pick].w||1);
let G,running=false,ST=1,prog=0;const NST=30;try{prog=+localStorage.getItem('tteokbattle')||0}catch(e){}
let SR={};try{SR=JSON.parse(localStorage.getItem('sbstars'))||{}}catch(e){}
let UP={a:0,h:0,g:0};try{UP=Object.assign(UP,JSON.parse(localStorage.getItem('sbup')))}catch(e){}
let TR={};try{TR=JSON.parse(localStorage.getItem('sbtree'))||{}}catch(e){}
const TN=[['a1','날카로운 날','공격 +10%',1],['a2','궁수 연마','궁수 사거리+25, 공격+15%',2,'a1'],['a3','대포 강화','대포 공격 +30%',3,'a2'],['d1','강화 장갑','체력 +10%',1],['d2','탱커 훈련','탱커 체력 +30%',2,'d1'],['d3','재생','초당 체력 1% 회복',3,'d2'],['e1','광산','골드 수입 +15%',1],['e2','약탈','처치 골드 +4',2,'e1'],['e3','견고한 벽','벽 체력 +50%',3,'e2'],['s1','단축','스킬 쿨타임 -20%',2],['s2','넓은 치유','힐링 60% 회복',2,'s1'],['s3','대운석','운석 피해 100',3,'s2']];
const tri=x=>x*(x+1)/2,spent=()=>tri(UP.a)+tri(UP.h)+tri(UP.g)+TN.reduce((a,n)=>a+(TR[n[0]]?n[3]:0),0),stT=()=>Object.values(SR).reduce((a,b)=>a+b,0);
function cfg(n){const b=n%5===0;return{hp:(400+n*60)*(b?1.6:1),lv:1+((n-1)/6|0)+(b?1:0),inc:3.5+n*.12,m:1+(n-1)*.015,cc:Math.min(.9,.3+n*.025),cn:n>=4}}
function reset(){G={cf:cfg(ST),sk:[0,0,0],rage:0,combo:0,ct:0,bt:12,u:[],fx:[],p:[],shake:0,kills:0,time:0,side:[0,1].map(i=>({x:i?740:60,dir:i?-1:1,gold:30,lv:1,hp:600,max:600,timer:0,pick:'s',hit:0}))};const e=G.side[1],c=G.cf;e.hp=e.max=c.hp;e.lv=c.lv;const p0=G.side[0];p0.hp=p0.max=Math.round(600*(1+.1*UP.h+gv('b','bh')))}
function lvUp(i){const s=G.side[i];if(s.lv>=MAXLV||s.gold<cost(s.lv))return;s.gold-=cost(s.lv);s.lv++;s.max+=150;s.hp=Math.min(s.max,s.hp+150);pop(s.x,BY-80,'LEVEL UP!',i?C.foe:C.me);burst(s.x,BY,i?C.foe:C.me,16);sfx(520,.3,'triangle',.06)}
function spawn(i,type){
 if(G.u.filter(u=>u.s===i).length>=36)return;
 const s=G.side[i],m=(1+.08*(s.lv-1))*(i?G.cf.m:1+.06*UP.a),h=T[type].hp*m*(i?1:(1+gv(type,'h'))*(TR.d1?1.1:1)*(type==='s'&&TR.d2?1.3:1));
 G.u.push({s:i,type,x:s.x+s.dir*55,y:BY+(Math.random()-.5)*170,hp:h,max:h,m,cd:Math.random()*.5,hit:0,age:0});
}
function aiPick(){
 const n={d:0,s:0,t:0,h:0};G.u.forEach(u=>{if(u.s===0&&n[u.type]!=null)n[u.type]++});
 const top=Object.keys(n).sort((a,b)=>n[b]-n[a])[0],ks=Object.keys(T);
 return n[top]&&Math.random()<G.cf.cc?COUNTER[top]:ks[Math.floor(Math.random()*(G.cf.cn?ks.length:3))];
}
function update(dt){if(G.end)dt*=.35;G.time+=dt;G.sk=G.sk.map(c=>Math.max(0,c-dt));G.rage=Math.max(0,G.rage-dt);G.ct-=dt;if(G.ct<=0)G.combo=0;if(ST%5===0&&!G.end){G.bt-=dt;if(G.bt<=0){G.bt=14;['d','s','t'].forEach(k=>spawn(1,k));pop(600,BY-100,'보스 증원!',C.foe)}}
 G.side.forEach((s,i)=>{
  s.gold+=dt*(i?G.cf.inc:5*(1+.08*UP.g+gv('b','bg'))*(TR.e1?1.15:1));s.hit-=dt;s.timer+=dt;
  if(s.timer>=need(s)){s.timer=0;spawn(i,s.pick);if(!i)sfx(300,.06,'triangle',.03);if(i)s.pick=aiPick()}
  if(i&&s.lv<MAXLV&&s.gold>=cost(s.lv)+15)lvUp(1);
 });
 const U=G.u;
 for(const u of U){
  if(u.type==='w'){u.hit-=dt;u.age+=dt;continue}u.cd-=dt;u.hit-=dt;u.age+=dt;u.lg-=dt;u.mv=0;if(!u.s&&TR.d3)u.hp=Math.min(u.max,u.hp+u.max*.01*dt);
  const e=1-u.s,B=G.side[e],st=T[u.type];
  let tg=null,best=230;
  for(const v of U){if(v.s!==e||v.hp<=0)continue;const d=v.type==='w'?Math.hypot(u.x-Math.min(v.x+v.hw,Math.max(v.x-v.hw,u.x)),u.y-Math.min(v.y+v.hh,Math.max(v.y-v.hh,u.y)))-45:Math.hypot(v.x-u.x,v.y-u.y);if(d<best){best=d;tg=v}}
  const isB=!tg,iw=!isB&&tg.type==='w',tx=isB?B.x:iw?Math.min(tg.x+tg.hw,Math.max(tg.x-tg.hw,u.x)):tg.x,ty=isB?BY:iw?Math.min(tg.y+tg.hh,Math.max(tg.y-tg.hh,u.y)):tg.y,tr=isB?38:iw?0:T[tg.type].r;
  const dx=tx-u.x,dy=ty-u.y,d=Math.hypot(dx,dy)||1;
  if(d-st.r-tr<=st.rng+(!u.s&&u.type==='d'&&TR.a2?25:0)){
   if(u.cd<=0){
    let m=1;
    if(!isB){if(st.beats===tg.type)m=1.6;else if(T[tg.type].beats===u.type)m=.75}
    const dmg=st.dmg*u.m*m*(!u.s&&G.rage>0?1.5:1)*(u.s?1:(1+gv(u.type,'a'))*(TR.a1?1.1:1)*(u.type==='d'&&TR.a2?1.15:1)*(u.type==='h'&&TR.a3?1.3:1));
    if(isB){B.hp-=dmg;B.hit=.12;if(e===0){G.shake=Math.max(G.shake,5);sfx(90,.15,'sawtooth',.05)}}
    else{const was=tg.hp>0;tg.hp-=dmg;tg.hit=.12;if(m>1&&Math.random()<.5)pop(tg.x,tg.y-18,Math.round(dmg)+'!','#ff9d00');else if(Math.random()<.15)pop(tg.x,tg.y-18,Math.round(dmg),C.ink);if(was&&tg.hp<=0){G.side[u.s].gold+=6+(!u.s&&TR.e2?4:0);if(!u.s){G.kills++;G.combo++;G.ct=2.5;if(G.combo>=3){G.side[0].gold+=G.combo;pop(tg.x,tg.y-30,'COMBO x'+G.combo,'#ff4d6d')}}if(tg.type==='w'){for(let k=0;k<4;k++)burst(tg.x+(Math.random()-.5)*100,tg.y,'#8a7a68',8);sfx(110,.3,'square',.06);G.shake=Math.max(G.shake,4)}else{burst(tg.x,tg.y,tg.s?C.foe:C.me,10);sfx(140,.18,'sawtooth',.05)}}}
    u.cd=st.cd;u.lg=.12;if(st.rng>20){burst(tx,ty,'#ff9d00',st.w?8:3);sfx(st.w?90:420,st.w?.25:.05,st.w?'sawtooth':'square',st.w?.06:.02)}else sfx(200,.05,'square',.02);
    if(st.rng>20)G.fx.push({x1:u.x,y1:u.y,x2:tx,y2:ty,t:.15,s:u.s,w:u.type==='h'?5:2});
   }
  }else{const sp2=st.spd*(!u.s&&G.rage>0?1.3:1)*(u.s?1:1+gv(u.type,'s'));u.x+=dx/d*sp2*dt;u.y+=dy/d*sp2*dt;u.mv=1}
 }
 for(let i=0;i<U.length;i++)for(let j=i+1;j<U.length;j++){
  const a=U[i],b=U[j],dx=b.x-a.x,dy=b.y-a.y,d=Math.hypot(dx,dy)||.01,o=T[a.type].r+T[b.type].r-d;
  if(o>0){const px=dx/d*o*.5,py=dy/d*o*.5;if(a.type!=='w'&&b.type!=='w'){a.x-=px;a.y-=py;b.x+=px;b.y+=py}}
 }
 U.forEach(w=>{if(w.type!=='w')return;U.forEach(u=>{if(u.type==='w')return;const cx=Math.min(w.x+w.hw,Math.max(w.x-w.hw,u.x)),cy=Math.min(w.y+w.hh,Math.max(w.y-w.hh,u.y)),dx=u.x-cx,dy=u.y-cy,d=Math.hypot(dx,dy),r=T[u.type].r;if(d<r){if(d>.01){u.x+=dx/d*(r-d);u.y+=dy/d*(r-d)}else{const l=u.x-(w.x-w.hw),rr=w.x+w.hw-u.x,t=u.y-(w.y-w.hh),b=w.y+w.hh-u.y,m=Math.min(l,rr,t,b);if(m===l)u.x=w.x-w.hw-r;else if(m===rr)u.x=w.x+w.hw+r;else if(m===t)u.y=w.y-w.hh-r;else u.y=w.y+w.hh+r}}})});
 U.forEach(u=>{u.x=Math.min(790,Math.max(10,u.x));u.y=Math.min(430,Math.max(20,u.y))});
 G.u=U.filter(u=>u.hp>0);
 G.fx.forEach(f=>f.t-=dt);G.fx=G.fx.filter(f=>f.t>0);
 G.p.forEach(p=>{p.t-=dt;p.x+=p.vx*dt;p.y+=p.vy*dt});G.p=G.p.filter(p=>p.t>0);G.shake=Math.max(0,G.shake-dt*30);
 if(!G.end&&(G.side[0].hp<=0||G.side[1].hp<=0)){G.end=G.side[1].hp<=0?1:2;G.et=1.4;const b=G.side[G.end===1?1:0];for(let k=0;k<5;k++)burst(b.x+(Math.random()-.5)*50,BY+(Math.random()-.5)*50,G.end===1?C.foe:C.me,24);G.shake=14;sfx(70,.6,'sawtooth',.08)}if(G.end){G.et-=dt;if(G.et<=0)finish(G.end===1)}
}
function poly(pts,x,y,k,dir){ctx.beginPath();pts.forEach((p,i)=>ctx[i?'lineTo':'moveTo'](x+p[0]*k*dir,y+p[1]*k));ctx.closePath()}
function bar(x,y,w,f,col){ctx.fillStyle='rgba(128,128,128,.35)';ctx.fillRect(x-w/2,y,w,4);ctx.fillStyle=col;ctx.fillRect(x-w/2,y,w*Math.max(0,f),4)}
function burst(x,y,c,n){if(G.p.length>200)return;for(let i=0;i<n;i++){const a=Math.random()*6.283,v=40+Math.random()*90;G.p.push({x,y,vx:Math.cos(a)*v,vy:Math.sin(a)*v,t:.5,c})}}
function pop(x,y,txt,c){if(G.p.length>220)return;G.p.push({x,y,vx:0,vy:-30,t:.8,c,txt})}
function pdraw(){G.p.forEach(p=>{ctx.globalAlpha=Math.min(1,p.t*2);ctx.fillStyle=p.c;if(p.txt){ctx.font='16px Do Hyeon,sans-serif';ctx.textAlign='center';ctx.fillText(p.txt,p.x,p.y)}else ctx.fillRect(p.x-2,p.y-2,4,4)});ctx.globalAlpha=1;if(G.time<1.8){ctx.globalAlpha=Math.min(1,1.8-G.time);ctx.fillStyle=C.ink;ctx.font='56px Do Hyeon,sans-serif';ctx.textAlign='center';ctx.fillText('STAGE '+ST+(ST%5?'':' · BOSS'),400,215);ctx.globalAlpha=1}G.side.forEach((s,i)=>{const w=300,x=i?788-w:12,f=Math.max(0,s.hp/s.max);ctx.fillStyle='rgba(128,128,128,.35)';ctx.fillRect(x,10,w,10);ctx.fillStyle=i?C.foe:C.me;ctx.fillRect(i?x+w*(1-f):x,10,w*f,10)});
if(PL){const W=T.w;ctx.setLineDash([6,6]);ctx.strokeStyle=C.me;ctx.lineWidth=2;;ctx.setLineDash([]);ctx.globalAlpha=.55;poly(WO?VP:W.pts,mx,my,W.r,1);ctx.fillStyle=okW(mx,my)?'#8a7a68':C.foe;ctx.fill();ctx.strokeStyle=C.ink;ctx.stroke();ctx.globalAlpha=1}}
function draw(){ctx.save();if(G.shake>0)ctx.translate((Math.random()-.5)*G.shake,(Math.random()-.5)*G.shake);scene();pdraw();ctx.restore()}
function scene(){
 ctx.drawImage(BG,0,0,800,450);ctx.globalAlpha=.07;AM.forEach(a=>{poly(a.p,(a.x+G.time*a.v)%840-20,a.y+Math.sin(G.time*.5+a.x)*8,a.r,1);ctx.fillStyle=C.ink;ctx.fill()});ctx.globalAlpha=1;
 ctx.beginPath();
 
 
 ctx.stroke();
 ctx.lineJoin='round';
 G.side.forEach((s,i)=>{
  const col=i?C.foe:C.me;
  ctx.strokeStyle=col;ctx.globalAlpha=.5;ctx.lineWidth=4;ctx.beginPath();
  ctx.arc(s.x,BY,52,-Math.PI/2,-Math.PI/2+6.2832*Math.min(1,s.timer/need(s)));ctx.stroke();ctx.globalAlpha=1;
  blob(s.x,BY+4,46,34);ctx.fillStyle=s.hit>0?'#ff8a8a':'#fdfdf8';ctx.fill();ctx.strokeStyle='#222';ctx.lineWidth=5;ctx.stroke();char(s.x,BY+4,46,34,col,s.dir,s.hit>0?1:0,'b',0);
  ctx.fillStyle='#222';ctx.font='18px "Do Hyeon",sans-serif';ctx.textAlign='center';ctx.fillText('Lv.'+s.lv,s.x,BY+27);
  bar(s.x,BY-64,90,s.hp/s.max,col);
 });
 G.fx.forEach(f=>{ctx.globalAlpha=f.t/.15;ctx.strokeStyle=f.s?C.foe:C.me;ctx.lineWidth=f.w;ctx.beginPath();ctx.moveTo(f.x1,f.y1);ctx.lineTo(f.x2,f.y2);ctx.stroke();ctx.globalAlpha=1});
 G.u.forEach(u=>{
  const t=T[u.type],col=u.type==='w'?'#8a7a68':u.s?C.foe:C.me,dir=u.s?-1:1;
  const sc=Math.min(1,.3+u.age*4),bob=u.mv?Math.sin(G.time*12+u.x*.1)*1.5:0,ux=u.x+(u.lg>0?u.lg/.12*5*dir:0),uy=u.y+bob;ctx.fillStyle=col;ctx.globalAlpha=.4;ctx.beginPath();ctx.ellipse(u.x,u.y+t.r*.9,t.r*1.4*sc,t.r*.45*sc,0,0,6.2832);ctx.fill();ctx.globalAlpha=1;const pt=u.o?VP:t.pts;if(u.type==='w')poly(pt,ux,uy,t.r*sc,dir);else blob(ux,uy,t.r*sc*1.25,t.r*sc*.9);const iw=u.type==='w';ctx.fillStyle=iw?(u.hit>0?'#fff':col):u.hit>0?'#ff8a8a':'#fdfdf8';ctx.fill();ctx.strokeStyle=!u.s&&G.rage>0?'#ff9d00':'#222';ctx.lineWidth=Math.max(2,t.r*sc*.17);ctx.stroke();if(u.type!=='w')char(ux,uy,t.r*sc*1.25,t.r*sc*.9,col,dir,u.hit>0?1:u.lg>0?2:0,u.type,u.lg);
  if(u.type==='h'){ctx.lineWidth=5;ctx.lineCap='round';ctx.strokeStyle=C.ink;ctx.beginPath();ctx.moveTo(u.x,u.y);ctx.lineTo(u.x+dir*(t.r+6),u.y);ctx.stroke();ctx.lineCap='butt'}
  if(u.type==='w'){bar(u.x,u.y-(u.o?68:28),70,u.hp/u.max,'#c9b79c');if(u.hp<u.max*.66){ctx.save();ctx.translate(ux,uy);if(u.o)ctx.rotate(1.5708);ctx.beginPath();ctx.moveTo(-20,-20);ctx.lineTo(-8,0);ctx.lineTo(-18,20);ctx.moveTo(25,-20);ctx.lineTo(12,4);ctx.strokeStyle=C.ink;ctx.lineWidth=1.5;ctx.stroke();ctx.restore()}}else if(u.hp<u.max)bar(u.x,u.y-t.r-20,24,u.hp/u.max,col);
 });
}
const $=id=>document.getElementById(id),ctl=$('ctl'),up=$('up');
Object.keys(T).forEach((k,i)=>{
 const t=T[k],b=document.createElement('button');b.dataset.t=k;
 b.innerHTML='<svg viewBox="-14 -14 28 28" aria-hidden="true"><ellipse cx="0" cy="3" rx="11" ry="8" fill="#fdfdf8"/><ellipse cx="-4" cy="-6" rx="4.5" ry="2.6" style="fill:var(--me)"/><ellipse cx="4" cy="-6.5" rx="4.5" ry="2.6" style="fill:var(--me)"/><circle cx="-4" cy="3" r="1.3" fill="#222" stroke="none"/><circle cx="4" cy="3" r="1.3" fill="#222" stroke="none"/></svg><b>'+t.n+'</b><small>단축키 '+(i+1)+'</small>';
 b.onclick=()=>pick(k);ctl.insertBefore(b,up);
});
const SB=[...ctl.querySelectorAll('[data-t]')],set=(el,v)=>{if(el._v!==v){el._v=v;el.textContent=v}};
function pick(k){if(G)G.side[0].pick=k}
up.onclick=()=>lvUp(0);
addEventListener('keydown',e=>{
 if(e.key==='1')pick('d');else if(e.key==='2')pick('s');else if(e.key==='3')pick('t');else if(e.key==='4')pick('h');else if(e.key==='l'||e.key==='L')lvUp(0);else if(e.key==='r'||e.key==='R')wo.click();else if(e.key.length===1&&'qwe'.includes(e.key.toLowerCase()))useSk('qwe'.indexOf(e.key.toLowerCase()));
});
function hud(){
 const m=G.side[0],f=G.side[1];
 set($('gold'),'골드 '+(m.gold|0));
 set($('mylv'),'내 기지 Lv.'+m.lv+' · 소환 '+need(m).toFixed(1)+'초');
 set($('foelv'),'스테이지 '+ST+(ST%5?'':' BOSS')+' · 적 Lv.'+f.lv);
 set(up,m.lv>=MAXLV?'최대 레벨':'레벨업 ('+cost(m.lv)+')');
 up.disabled=m.lv>=MAXLV||m.gold<cost(m.lv);wl.disabled=!PL&&m.gold<30;SKB.forEach((b,i)=>{const c=G.sk[i];set(b,SK[i][0]+(c>0?' '+Math.ceil(c)+'s':' ✓'));b.disabled=c>0});
 SB.forEach(b=>{const on=b.dataset.t===m.pick;if(b._o!==on){b._o=on;b.setAttribute('aria-pressed',on)}});
}
function finish(win){
 if(win){try{parent.postMessage({type:'tteok-battle-win'},'*')}catch(e){}}
 running=false;$('ot').textContent=win?'승리!':'패배';
 $('od').textContent=(win?'적 기지를 무너뜨렸어요.':'내 기지가 무너졌어요. 상성을 살려 다시 도전해 보세요.')+' 처치 '+G.kills+' · '+(G.time|0)+'초';
 G.won=win;const hr=G.side[0].hp/G.side[0].max,stars=win?(hr>.66?3:hr>.33?2:1):0;if(win){SR[ST]=Math.max(SR[ST]||0,stars);if(ST>prog){const dr=[drop(ST%5===0)];if(ST%5===0)dr.push(drop(true));gsave();$('od').textContent+=' 획득: '+dr.map(gname).join(' / ')}else $('od').textContent+=' (기어는 최초 클리어 때만 받아요)';try{localStorage.setItem('sbstars',JSON.stringify(SR))}catch(e){}}$('ot').textContent=win?'승리! '+'★'.repeat(stars)+'☆'.repeat(3-stars):'패배';sfx(win?660:100,.6,'triangle',.07);if(win&&ST>prog){prog=ST;try{localStorage.setItem('tteokbattle',prog)}catch(e){}}$('gb').textContent=win&&ST<NST?'다음 스테이지':'다시 하기';$('ov').hidden=false;
}
const pz=$('pz'),sp=$('sp'),sn=$('sn');let AC,mute=false,lastS=0;
const SK=[['힐링',25,()=>{G.u.forEach(u=>{if(u.s===0&&u.type!=='w'){u.hp=Math.min(u.max,u.hp+u.max*(TR.s2?.6:.4));burst(u.x,u.y,'#3ddc84',3)}});pop(150,BY-100,'HEAL','#3ddc84')}],['광폭화',40,()=>{G.rage=8;pop(150,BY-100,'RAGE!','#ff9d00')}],['운석',30,()=>{G.u.forEach(v=>{if(v.s===1){v.hp-=TR.s3?100:60;burst(v.x,v.y,'#ff9d00',8);if(v.hp<=0){G.side[0].gold+=6;G.kills++}}});G.side[1].hp-=40;G.side[1].hit=.12;G.shake=12;pop(600,BY-100,'METEOR!','#ff9d00')}]];
const SKB=SK.map((s,i)=>{const b=document.createElement('button');b.onclick=()=>useSk(i);$('sk').appendChild(b);return b});
function useSk(i){if(!running||paused||G.end||G.sk[i]>0)return;G.sk[i]=SK[i][1]*(TR.s1?.8:1)*(1-gv('b','bc'));SK[i][2]();sfx(400+i*120,.3,'triangle',.06)}
function mkUp(){const g=$('upg'),av=stT()-spent();g.innerHTML='<p>★ '+av+' 보유 · 영구 강화</p>';[['a','공격력','+6%'],['h','기지 체력','+10%'],['g','골드 수입','+8%']].forEach(([k,n,d])=>{const b=document.createElement('button'),c=UP[k]+1;b.textContent=n+' Lv.'+UP[k]+' ('+d+') · ★'+c;b.disabled=UP[k]>=5||av<c;b.onclick=()=>{UP[k]++;try{localStorage.setItem('sbup',JSON.stringify(UP))}catch(e){}mkUp();mkTree()};g.appendChild(b)})}
function mkTree(){const g=$('tree'),av=stT()-spent();g.innerHTML='<h3>기술 트리 · 위에서 아래로 연구</h3>';['공격','방어','경제','스킬'].forEach(n=>{const s=document.createElement('span');s.textContent=n;s.style.cssText='text-align:center;color:var(--sub)';g.appendChild(s)});const mk=n=>{const [id,nm,ds,c,rq]=n,ok=!rq||rq.split(',').every(r=>TR[r]),b=document.createElement('button');b.innerHTML='<b>'+nm+'</b><br>'+ds+'<br>'+(TR[id]?'✓':'★'+c);b.className=(TR[id]?'own ':'')+(id==='x'?'x':'');b.disabled=!!TR[id]||!ok||av<c;b.onclick=()=>{TR[id]=1;try{localStorage.setItem('sbtree',JSON.stringify(TR))}catch(e){}mkUp();mkTree()};g.appendChild(b)};for(let r=0;r<3;r++)for(let b=0;b<4;b++)mk(TN[b*3+r])}
let GR={inv:[],eq:{},n:1};try{GR=Object.assign(GR,JSON.parse(localStorage.getItem('sbgear')))}catch(e){}
const SL={d:'궁수',s:'탱커',t:'딜러',h:'대포',b:'기지'},PN={a:'공격',h:'체력',s:'이동속도',bh:'기지 체력',bg:'골드 수입',bc:'스킬 쿨타임 감소'},GP={a:[8,14,22,35],h:[8,14,22,35],s:[6,10,15,22],bh:[10,20,35,60],bg:[8,15,25,40],bc:[5,8,12,18]},RN=['일반','희귀','영웅','전설'],RC=['#8a8f98','#2fa7ff','#a45cff','#ffb300'];
const gsave=()=>{try{localStorage.setItem('sbgear',JSON.stringify(GR))}catch(e){}};
function gv(t,p){const it=GR.inv.find(i=>i.id===GR.eq[t]);return it&&it.p===p?GP[p][it.r]/100:0}
function gname(i){return RN[i.r]+' '+SL[i.t]+(i.t==='b'?' 유물':' 장비')+' · '+PN[i.p]+' +'+GP[i.p][i.r]+'%'}
function drop(boss){const x=Math.random()+ST*.006+(boss?.25:0),r=x<.6?0:x<.9?1:x<1.1?2:3,t=Object.keys(SL)[Math.random()*5|0],ps=t==='b'?['bh','bg','bc']:['a','h','s'],it={id:GR.n++,t,r,p:ps[Math.random()*ps.length|0]};GR.inv.push(it);if(!GR.eq[t])GR.eq[t]=it.id;while(GR.inv.length>24){const c=GR.inv.filter(v=>!Object.values(GR.eq).includes(v.id)).sort((a,b)=>a.r-b.r||a.id-b.id)[0];if(!c)break;GR.inv=GR.inv.filter(v=>v!==c)}return it}
function mkGear(){const g=$('gear'),eq=Object.values(GR.eq);g.innerHTML='<h3>기어 · 장착 슬롯</h3><div class="sl"></div><h3>보관함 ('+GR.inv.length+'/24) · 탭해서 장착/해제</h3><div class="inv"></div>';const sl=g.querySelector('.sl'),iv=g.querySelector('.inv');Object.keys(SL).forEach(t=>{const it=GR.inv.find(v=>v.id===GR.eq[t]),d=document.createElement('div');d.innerHTML='<b>'+SL[t]+'</b><br>'+(it?'<span style="color:'+RC[it.r]+'">'+RN[it.r]+'<br>'+PN[it.p]+' +'+GP[it.p][it.r]+'%</span>':'비어 있음');sl.appendChild(d)});if(!GR.inv.length)iv.textContent='스테이지를 클리어하면 기어가 드롭돼요.';GR.inv.slice().reverse().forEach(it=>{const b=document.createElement('button'),on=eq.includes(it.id);b.innerHTML='<span style="color:'+RC[it.r]+'">■</span> '+gname(it)+(on?' ✓':'');b.style.borderColor=on?'var(--me)':'';b.style.flex='1';b.onclick=()=>{if(on)delete GR.eq[it.t];else GR.eq[it.t]=it.id;gsave();mkGear()};const x=document.createElement('button'),row=document.createElement('div');row.style.cssText='display:flex;gap:6px';x.textContent='삭제';x.style.cssText='background:var(--panel);border:2px solid var(--foe);color:var(--foe);border-radius:10px;padding:8px;font-size:14px;cursor:pointer';x.onclick=()=>{if(x.dataset.c){if(GR.eq[it.t]===it.id)delete GR.eq[it.t];GR.inv=GR.inv.filter(v=>v!==it);gsave();mkGear()}else{x.dataset.c=1;x.textContent='정말?';setTimeout(()=>{x.dataset.c='';x.textContent='삭제'},2500)}};row.append(b,x);iv.appendChild(row)})}
let PL=false,WO=0,mx=0,my=0;const wl=$('wl'),wo=$('wo'),HW=()=>WO?20:60,HH=()=>WO?60:20;wo.onclick=()=>{WO=1-WO;wo.textContent='벽: '+(WO?'세로':'가로')};
function okW(x,y){const b=G.side[0];return x-HW()>=0&&x+HW()<=800&&y-HH()>=0&&y+HH()<=450&&G.side.every(s=>Math.hypot(s.x-Math.min(x+HW(),Math.max(x-HW(),s.x)),BY-Math.min(y+HH(),Math.max(y-HH(),BY)))>=42)&&G.u.filter(u=>u.type==='w'&&Math.abs(u.x-x)<u.hw+HW()+4&&Math.abs(u.y-y)<u.hh+HH()+4).length===0&&G.u.filter(u=>u.type==='w').length<8}
wl.onclick=()=>{if(!running||paused||G.end)return;PL=!PL;wl.textContent=PL?'취소':'벽 설치 (30)'};
function cpos(e){const r=cv.getBoundingClientRect();mx=(e.clientX-r.left)/r.width*800;my=(e.clientY-r.top)/r.height*450}
cv.addEventListener('pointermove',cpos);
cv.addEventListener('pointerdown',e=>{if(!PL||!running||paused)return;cpos(e);const m=G.side[0];if(okW(mx,my)&&m.gold>=30){m.gold-=30;G.u.push({s:0,type:'w',o:WO,hw:HW(),hh:HH(),x:mx,y:my,hp:TR.e3?450:300,max:TR.e3?450:300,m:1,cd:0,hit:0,age:0});G.u.forEach(u=>{if(u.type!=='w'&&Math.abs(u.x-mx)<HW()+T[u.type].r&&Math.abs(u.y-my)<HH()+T[u.type].r)burst(u.x,u.y,'#fff',6)});burst(mx,my,'#8a7a68',8);sfx(180,.12,'square',.05);PL=false;wl.textContent='벽 설치 (30)'}});
sn.onclick=()=>{mute=!mute;sn.textContent=mute?'소리 꺼짐':'소리 켜짐'};
function sfx(f,d,ty,v){if(mute)return;const n=performance.now();if(n-lastS<35&&d<.2)return;lastS=n;try{AC=AC||new(window.AudioContext||window.webkitAudioContext)();if(AC.state==='suspended')AC.resume();const o=AC.createOscillator(),g=AC.createGain(),t=AC.currentTime;o.type=ty||'square';o.frequency.setValueAtTime(f,t);o.frequency.exponentialRampToValueAtTime(Math.max(30,f*.5),t+d);g.gain.setValueAtTime(v||.04,t);g.gain.exponentialRampToValueAtTime(.0001,t+d);o.connect(g);g.connect(AC.destination);o.start(t);o.stop(t+d)}catch(e){}}
pz.onclick=()=>{paused=!paused;pz.textContent=paused?'계속':'일시정지'};
sp.onclick=()=>{speed=speed%3+1;sp.textContent='속도 ×'+speed};
document.addEventListener('visibilitychange',()=>{if(document.hidden&&running){paused=true;pz.textContent='계속'}});
function go(n){ST=n;reset();PL=false;wl.textContent='벽 설치 (30)';document.body.classList.remove('sel');running=true;paused=false;acc=0;pz.textContent='일시정지';$('ov').hidden=true}
function mkSel(){const g=$('stg');g.innerHTML='';for(let n=1;n<=NST;n++){const b=document.createElement('button');b.innerHTML='<b>'+n+'</b><small>'+(SR[n]?'★'.repeat(SR[n])+'☆'.repeat(3-SR[n]):n<=prog?'클리어':n%5?'':'보스')+'</small>';b.disabled=n>prog+1;b.className=(n<=prog?'done ':'')+(n%5?'':'boss');b.onclick=()=>go(n);g.appendChild(b)}mkUp();mkTree();mkGear()}
$('gb').onclick=()=>go(G.won&&ST<NST?ST+1:ST);
$('gs').onclick=()=>{running=false;mkSel();$('ov').hidden=true;document.body.classList.add('sel')};
mkSel();
reset();
let paused=false,speed=1,acc=0;const STEP=1/60;let last=performance.now(),lastHud=0;
(function loop(now){
 const dt=Math.min(.05,(now-last)/1000);last=now;
 if(running&&!paused){acc+=dt*speed;let n=0;while(running&&acc>=STEP&&n++<9){update(STEP);acc-=STEP}}
 if(!document.body.classList.contains('sel')){draw();if(now-lastHud>=100){hud();lastHud=now}requestAnimationFrame(loop)}else{setTimeout(()=>requestAnimationFrame(loop),250)}
})(last);
<\/script>
</body>
</html>
</script>
<script>
(function(){
  var BKEYS=['tteokbattle','sbstars','sbup','sbtree','sbgear'],ro=null;
  function $(id){return document.getElementById(id);}
  window.stopBattleGame=function(){
    if(ro){ro.disconnect();ro=null;}
    var h=$('battleFrameHost');if(h)h.innerHTML='';
    $('battleBox').classList.add('hidden');
    $('miniMenu').classList.remove('hidden');
  };
  window.startBattleGame=function(){
    if(window.stopJumpGame)window.stopJumpGame();
    window.stopBattleGame();
    $('miniMenu').classList.add('hidden');
    $('battleBox').classList.remove('hidden');
    var f=document.createElement('iframe');
    f.id='battleFrame';f.className='jump-frame';f.title='떡이 전투';
    f.style.background='transparent';
    f.addEventListener('load',function(){
      try{
        var m=f.contentDocument.querySelector('main');
        var fit=function(){f.style.height=Math.ceil(m.offsetHeight+40)+'px';};
        fit();
        if(window.ResizeObserver){ro=new ResizeObserver(fit);ro.observe(m);}
        f.contentWindow.focus();
      }catch(e){}
    });
    f.srcdoc=$('battleGameSrc').textContent.replace(/<\\\/script>/g,'<\/script>');
    $('battleFrameHost').appendChild(f);
  };
  window.addEventListener('message',function(e){
    var f=$('battleFrame'),d=e.data;
    if(!f||e.source!==f.contentWindow||!d||d.type!=='tteok-battle-win')return;
    game.water=Math.max(0,Math.floor(Number(game.water)||0))+100;
    save();render();log('⚔️ 떡이 전투 승리 보상으로 물 100ml를 받았습니다!');
  });
  var _reset=window.resetGame;
  window.resetGame=function(){
    var before=game,r=_reset.apply(this,arguments);
    if(game!==before){
      window.stopBattleGame();
      try{BKEYS.forEach(function(k){localStorage.removeItem(k);});}catch(e){}
    }
    return r;
  };
})();
</script>
<script type="text/html" id="jumpGameSrc"><!doctype html><html><head><meta charset=utf8><meta name=viewport content="width=device-width,initial-scale=1,viewport-fit=cover"><style>:root{color-scheme:light;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}html{scroll-padding-top:env(safe-area-inset-top,0px)}body{margin:0;padding:0;font:14px -apple-system,BlinkMacSystemFont,sans-serif;background:#fff;color:#000}img{max-width:100%}[hidden]:not([hidden=until-found i]){display:none!important}</style></head><body>
<title>새싹 슬라임</title>
<meta name="claude:viewport-fit-sides" content="cover">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Jua&family=Noto+Sans+KR:wght@400;500;700&display=swap" rel="stylesheet">
<style>
/* Layout: one centered game card (HUD bar, 16:9 canvas with overlay panels), controls listed below.
   Look: the mint-sky / grass-band palette of the sprout character, thick ink outlines, single light look by choice. */
:root {
  color-scheme: light;
  --sky: #d7efe6;
  --grass: #c4e0a4;
  --leaf: #6db66a;
  --ink: #1b1b1b;
  --paper: #ffffff;
  --coral: #ef6f5e;
  --soft: #4a5a50;
  --veil: rgba(215, 239, 230, 0.86);
  --font-display: 'Jua', 'Apple SD Gothic Neo', 'Malgun Gothic', sans-serif;
  --font-body: 'Noto Sans KR', 'Apple SD Gothic Neo', 'Malgun Gothic', sans-serif;
}
* { box-sizing: border-box; }
html, body { min-height: 100%; }
body {
  background: var(--sky);
  background-image: linear-gradient(var(--sky) 0 64%, var(--grass) 64% 100%);
  color: var(--ink);
  font-family: var(--font-body);
  padding-block: 20px 28px;
  padding-left: max(16px, env(safe-area-inset-left, 0px));
  padding-right: max(16px, env(safe-area-inset-right, 0px));
}
.wrap { max-width: 980px; margin: 0 auto; display: flex; flex-direction: column; gap: 14px; }
.top { display: flex; align-items: baseline; gap: 14px; flex-wrap: wrap; }
h1 { font-family: var(--font-display); font-weight: 400; font-size: 2rem; margin: 0; letter-spacing: 0.01em; text-wrap: balance; }
.sub { margin: 0; color: var(--soft); font-size: 0.95rem; }
.card { background: var(--paper); border: 4px solid var(--ink); border-radius: 22px; overflow: hidden; }
.hud { display: flex; align-items: center; gap: 12px; padding: 10px 14px; border-bottom: 4px solid var(--ink); flex-wrap: wrap; font-family: var(--font-display); font-size: 1.1rem; }
.hud .grow { flex: 1 1 auto; min-width: 0; }
.hud .meta { font-family: var(--font-body); font-size: 0.9rem; color: var(--soft); font-variant-numeric: tabular-nums; }
.btns { display: flex; gap: 8px; flex-wrap: wrap; }
button { font-family: var(--font-display); font-size: 1rem; color: var(--ink); background: var(--paper); border: 3px solid var(--ink); border-radius: 999px; padding: 6px 16px; cursor: pointer; }
button:hover { background: var(--grass); }
button:focus-visible { outline: 3px solid var(--leaf); outline-offset: 2px; }
button.primary { background: var(--leaf); font-size: 1.2rem; padding: 8px 26px; }
button.primary:hover { background: #7cc579; }
.stage { position: relative; background: var(--sky); }
canvas { display: block; width: 100%; aspect-ratio: 16 / 9; touch-action: none; cursor: crosshair; }
.overlay { position: absolute; inset: 0; display: flex; background: var(--veil); padding: 12px; overflow: auto; }
.panel { display: flex; flex-direction: column; align-items: center; gap: 12px; text-align: center; max-width: 100%; margin: auto; }
.panel h2 { font-family: var(--font-display); font-weight: 400; font-size: clamp(1.8rem, 5vw, 2.6rem); margin: 0; }
.lead { margin: 0; color: var(--soft); max-width: 36ch; text-wrap: balance; }
.grid { display: grid; grid-template-columns: repeat(10, minmax(0, 1fr)); gap: 6px; width: 100%; }
.world { width: min(760px, 100%); }
.wt { display: flex; justify-content: space-between; align-items: baseline; font-family: var(--font-display); font-size: 1.05rem; margin: 6px 4px 4px; }
.lv { display: flex; flex-direction: column; align-items: center; gap: 2px; border-radius: 16px; padding: 8px 4px; min-width: 0; }
.lv .n { font-size: 1.3rem; }
.lv .nm { font-family: var(--font-body); font-size: 0.72rem; color: var(--soft); white-space: nowrap; overflow: hidden; text-overflow: ellipsis; max-width: 100%; }
.lv .st { font-family: var(--font-body); font-size: 0.85rem; letter-spacing: 0.1em; }
.row { display: flex; gap: 8px; flex-wrap: wrap; justify-content: center; }
.stars { font-size: 2.2rem; letter-spacing: 0.15em; }
.help { background: var(--paper); border: 3px solid var(--ink); border-radius: 16px; padding: 10px 14px; font-size: 0.9rem; line-height: 1.6; margin: 0; }
.help table { border-collapse: collapse; width: 100%; }
.help th, .help td { text-align: left; padding: 3px 10px 3px 0; vertical-align: top; }
.help th { white-space: nowrap; font-weight: 700; width: 1%; }
@media (max-width: 560px) {
  .grid { grid-template-columns: repeat(5, minmax(0, 1fr)); }
  h1 { font-size: 1.6rem; }
}
@media (prefers-reduced-motion: reduce) { button { transition: none; } }
</style>

<main class="wrap">
  <header class="top">
    <h1>새싹 슬라임</h1>
    <p class="sub">당겼다 놓으면 점프. 가시를 피해 포털까지 가요.</p>
  </header>

  <section class="card" aria-label="게임">
    <div class="hud">
      <div class="grow" id="lvl">1 / 100</div>
      <div class="meta" id="jumps">점프 0</div>
      <div class="btns">
        <button id="btnRetry" type="button">다시 시작 (R)</button>
        <button id="btnMenu" type="button">레벨 선택</button>
      </div>
    </div>
    <div class="stage">
      <canvas id="cv" width="960" height="540" aria-label="새싹 슬라임 게임 화면"></canvas>
      <div class="overlay" id="overlay" hidden></div>
    </div>
  </section>

  <p class="help">
    <table>
      <tr><th>마우스·터치</th><td>화면을 눌러 슬라임에서 먼저 멀어지는 쪽으로 끌었다가 놓으면, 반대 방향으로 날아가요. 멀리 끌수록 세게 뛰어요.</td></tr>
      <tr><th>키보드</th><td>←/→ (또는 A/D)로 각도를 맞추고, Space를 누르고 있다가 놓으면 점프해요. R은 다시 시작이에요.</td></tr>
      <tr><th>규칙</th><td>착지하면 슬라임이 달라붙어요. 벽에서는 튕겨요. 빨간 가시에 닿거나 아래로 떨어지면 처음부터 다시 해요.</td></tr>
    </table>
  </p>
</main>

<script>
//<LOGIC>
const W = 960, H = 540, R = 22, G = 1700, VMAX = 860, E_WALL = 0.55;

// 레벨 데이터. plats [x,y,w,h], spikes [x,y,w,h,방향 u/d/l/r], movers [중심x,y,w,h,진폭,속도,위상]
const LEVELS = [
  { name: '첫 점프', par: 3, start: [80, 458], goal: [860, 450],
    plats: [[0, 480, 960, 60]], spikes: [], movers: [] },
  { name: '구덩이', par: 4, start: [80, 458], goal: [880, 450],
    plats: [[0, 480, 380, 60], [580, 480, 380, 60]], spikes: [[380, 505, 200, 35, 'u']], movers: [] },
  { name: '계단', par: 4, start: [80, 458], goal: [880, 170],
    plats: [[0, 480, 200, 60], [250, 410, 130, 26], [440, 340, 130, 26], [630, 270, 130, 26], [800, 200, 160, 26]],
    spikes: [[200, 505, 760, 35, 'u']], movers: [] },
  { name: '낮은 천장', par: 4, start: [80, 458], goal: [900, 450],
    plats: [[0, 480, 960, 60], [260, 260, 440, 40]],
    spikes: [[260, 300, 440, 36, 'd'], [440, 458, 80, 22, 'u']], movers: [] },
  { name: '움직이는 발판', par: 4, start: [80, 458], goal: [880, 450],
    plats: [[0, 480, 260, 60], [700, 480, 260, 60]],
    spikes: [[260, 505, 440, 35, 'u']], movers: [[480, 440, 120, 24, 110, 1.1, 0]] },
  { name: '하늘 계단', par: 5, start: [80, 458], goal: [790, 130],
    plats: [[0, 480, 200, 60], [260, 400, 120, 24], [60, 320, 120, 24], [260, 240, 120, 24], [480, 200, 120, 24], [700, 160, 160, 24]],
    spikes: [[200, 505, 760, 35, 'u']], movers: [] },
  { name: '기둥 넘기', par: 4, start: [80, 458], goal: [820, 170],
    plats: [[0, 480, 960, 60], [300, 390, 130, 24], [470, 250, 90, 230], [620, 200, 300, 24]],
    spikes: [[570, 458, 300, 22, 'u']], movers: [] },
  { name: '새싹의 모험', par: 4, start: [80, 458], goal: [900, 200],
    plats: [[0, 480, 150, 60], [500, 330, 100, 24], [840, 230, 120, 24]],
    spikes: [[150, 505, 690, 35, 'u'], [380, 0, 160, 30, 'd']],
    movers: [[320, 410, 110, 24, 70, 1.2, 0], [700, 290, 100, 24, 70, 1.0, 1.5]] }
];

function clamp(v, a, b) { return Math.max(a, Math.min(b, v)); }

// 9~100번 스테이지: 시드 기반 생성. 발판 사이 간격(70~160px)과 높이차(최대 약 75px)를 점프 도달 범위 안으로 제한해 항상 클리어 가능하게 만든다.
const WORLDS = ['새싹 마을', '징검다리', '가시 바닥', '움직이는 길', '기둥 숲', '구름 계단', '가시 정원', '흔들리는 숲', '좁은 틈', '새싹 정상'];
function genLevel(n) {
  const w = Math.floor(n / 10), k = n % 10, d = n / 99;
  let seed = n * 7919 + 13;
  const rnd = () => { seed = (seed + 0x6D2B79F5) | 0; let t = Math.imul(seed ^ (seed >>> 15), 1 | seed); t = (t + Math.imul(t ^ (t >>> 7), 61 | t)) ^ t; return ((t ^ (t >>> 14)) >>> 0) / 4294967296; };
  const rg = (a, b) => a + rnd() * (b - a), sum = a => a.reduce((x, y) => x + y, 0);
  // 발판 개수·폭·간격: 레벨마다 다르게 (간격은 항상 약 55~155px)
  const m = clamp(2 + Math.floor(d * 3.5) + (k % 3) - 1, 2, 4), T = m + 1, W0 = 120 - 7 * w;
  const sw = Math.round(rg(90, 150)), gw = Math.round(rg(100, 150));
  let ws = []; for (let i = 0; i < m; i++) ws.push(Math.max(64, rg(W0 * 0.7, W0 * 1.25)));
  let G = 960 - gw - sw - sum(ws);
  if (G / T > 150) { const e = (G - 150 * T) / m; ws = ws.map(v => v + e); }
  else if (G / T < 90) { const e = (90 * T - G) / m; ws = ws.map(v => Math.max(64, v - e)); }
  G = 960 - gw - sw - sum(ws);
  const gr = []; for (let i = 0; i < T; i++) gr.push(rg(0.8, 1.2));
  const gaps = gr.map(v => v / sum(gr) * G);
  const nodes = [{ x: 0, w: sw }]; let x = sw;
  for (let i = 0; i < m; i++) { x += gaps[i]; nodes.push({ x: Math.round(x), w: Math.round(ws[i]) }); x += ws[i]; }
  nodes.push({ x: 960 - gw, w: gw });
  // 높이 윤곽: 계단 오르기 / 내려가기 / 골짜기 / 언덕 / 지그재그 …
  const types = w === 5 ? [1, 6, 1, 4, 1, 6, 3, 1, 6, 5] : [0, 1, 2, 3, 4, 5, 6, 7, 1, 5];
  const ty = types[(k + w * 3) % 10], smax = w === 0 ? 60 : 90, c = [0];
  for (let i = 0; i < T; i++) {
    const t = i / T, dirs = [0.25 * (rnd() * 2 - 1), -1, 1, t < 0.5 ? 1 : -1, t < 0.5 ? -1 : 1, (i + k) % 2 ? -1 : 1, t < 0.5 ? -1 : 0, t < 0.5 ? 1.3 : -0.7];
    c.push(c[i] + dirs[ty] * rg(smax * 0.5, smax));
  }
  const mx = Math.max(...c), mn = Math.min(...c), ry = mx - mn, sc = ry > 260 ? 260 / ry : 1;
  const base = 470 - mx * sc - rg(0, Math.max(0, 260 - ry * sc));
  nodes.forEach((o, i) => { o.y = Math.round(base + c[i] * sc); });
  // 장애물: 월드가 쓸 수 있는 종류 중 어떤 걸 켤지는 스테이지 번호(k)로 정함
  const A = [['spike'], ['spike', 'pillar'], ['spike', 'ceil', 'mover'], ['mover', 'spike', 'ceil'], ['pillar', 'spike', 'mover'], ['ceil', 'spike', 'mover'], ['spike', 'pillar', 'mover', 'ceil'], ['mover', 'pillar', 'spike', 'ceil'], ['mover', 'pillar', 'spike', 'ceil'], ['mover', 'pillar', 'spike', 'ceil']][w];
  const on = f => { const j = A.indexOf(f); return j >= 0 && (k + j) % 5 !== 1; };
  nodes.forEach((o, i) => { o.mv = on('mover') && i >= 1 && i <= m && (i + k) % 2 === 0; });
  const plats = [], spikes = [], movers = [], pil = {};
  nodes.forEach((o, i) => {
    if (o.mv) movers.push([o.x + o.w / 2, o.y, o.w, 24, Math.round(Math.min(rg(50, 90), 0.5 * Math.min(gaps[i - 1], gaps[i]))), +rg(1.0, 1.9).toFixed(2), +rg(0, 6.28).toFixed(2)]);
    else plats.push([o.x, o.y, o.w, 26]);
    if (on('spike') && !o.mv && i >= 1 && i <= m && o.w >= 92 && rnd() < 0.85) { const pw = Math.round(Math.min(56, o.w - 62)); spikes.push([o.x + o.w - pw, o.y - 22, pw, 22, 'u']); }
  });
  for (let i = 0; i <= m; i++) {
    const a = nodes[i], b = nodes[i + 1], gap = b.x - (a.x + a.w), cx = a.x + a.w + gap / 2;
    if (w > 0 && k % 2 === 1) spikes.push([a.x + a.w, 505, gap, 35, 'u']);
    if (on('pillar') && !a.mv && !b.mv && gap >= 75 && Math.abs(a.y - b.y) <= 35 && rnd() < 0.85) {
      const top = Math.min(a.y, b.y) - rg(60, 80); plats.push([cx - 17, top, 34, 540 - top]); pil[i] = 1;
    } else if (on('ledge') && !pil[i] && gap >= 75 && Math.max(a.y, b.y) + 80 <= 470 && rnd() < 0.7) plats.push([cx - 28, Math.max(a.y, b.y) + 80, 56, 22]);
  }
  if (w > 0 && k % 2 === 0) spikes.push([0, 505, 960, 35, 'u']);
  if (on('ceil')) for (let t = 0; t < 8; t++) { const bx = Math.round(rg(200, 700)), bl = Math.round(rg(120, 220)); if (!plats.some(p => p[3] > 100 && p[0] < bx + bl + 40 && p[0] + p[2] > bx - 40)) { spikes.push([bx, 0, bl, Math.round(rg(55, 100)), 'd']); break; } }
  // 좌우 반전: 일부 스테이지는 오른쪽에서 왼쪽으로 진행
  const flip = (k * 3 + w) % 5 < 2, fx = (x0, ww) => flip ? 960 - x0 - ww : x0, x0 = Math.max(50, sw / 2);
  return {
    name: WORLDS[w] + ' ' + (k + 1), par: T,
    start: [flip ? 960 - x0 : x0, nodes[0].y - 22], goal: [flip ? gw / 2 : 960 - gw / 2, nodes[T].y - 30],
    plats: plats.map(p => [fx(p[0], p[2]), p[1], p[2], p[3]]),
    spikes: spikes.map(s => [fx(s[0], s[2]), s[1], s[2], s[3], s[4]]),
    movers: movers.map(v => [fx(v[0], 0), v[1], v[2], v[3], v[4], v[5], v[6]])
  };
}
while (LEVELS.length < 100) LEVELS.push(genLevel(LEVELS.length));

function makeWorld(L) {
  const w = {
    plats: L.plats.map(p => ({ x: p[0], y: p[1], w: p[2], h: p[3], dx: 0 })),
    spikes: L.spikes.map(s => ({ x: s[0], y: s[1], w: s[2], h: s[3], d: s[4] })),
    movers: (L.movers || []).map(m => ({ cx: m[0], y: m[1], w: m[2], h: m[3], amp: m[4], sp: m[5], ph: m[6], x: 0, dx: 0 })),
    goal: { x: L.goal[0], y: L.goal[1] },
    t: 0
  };
  w.movers.forEach(m => { m.x = m.cx + m.amp * Math.sin(m.ph) - m.w / 2; });
  w.solids = w.plats.concat(w.movers);
  return w;
}

function makeSlime(L, w) {
  const s = { x: L.start[0], y: L.start[1], vx: 0, vy: 0, grounded: false, on: null, dead: false, won: false, landed: 0, hit: 0, landSpeed: 0 };
  for (const o of w.solids) {
    if (s.x > o.x && s.x < o.x + o.w && Math.abs(o.y - (s.y + R)) < 1) { s.grounded = true; s.on = o; }
  }
  return s;
}

function collide(s, o) {
  const cx = clamp(s.x, o.x, o.x + o.w), cy = clamp(s.y, o.y, o.y + o.h);
  const dx = s.x - cx, dy = s.y - cy, d2 = dx * dx + dy * dy;
  if (d2 >= R * R) return;
  let nx, ny, pen;
  if (d2 > 1e-6) {
    const d = Math.sqrt(d2); nx = dx / d; ny = dy / d; pen = R - d;
  } else {
    const l = s.x - o.x, r = o.x + o.w - s.x, t = s.y - o.y, b = o.y + o.h - s.y;
    const m = Math.min(l, r, t, b);
    if (m === t) { nx = 0; ny = -1; pen = t + R; }
    else if (m === b) { nx = 0; ny = 1; pen = b + R; }
    else if (m === l) { nx = -1; ny = 0; pen = l + R; }
    else { nx = 1; ny = 0; pen = r + R; }
  }
  s.x += nx * pen; s.y += ny * pen;
  const vn = s.vx * nx + s.vy * ny;
  if (vn < 0) {
    if (ny < -0.75) {
      s.grounded = true; s.on = o; s.landSpeed = -vn; s.landed = 1;
      s.vx = 0; s.vy = 0; s.y = o.y - R;
    } else {
      const e = ny > 0.75 ? 0.3 : E_WALL;
      s.vx -= (1 + e) * vn * nx; s.vy -= (1 + e) * vn * ny;
      s.hit = Math.max(s.hit, -vn);
    }
  }
}

function spikeBox(sp) {
  const i = 5;
  switch (sp.d) {
    case 'u': return [sp.x + i, sp.y + sp.h * 0.3, sp.w - 2 * i, sp.h * 0.7];
    case 'd': return [sp.x + i, sp.y, sp.w - 2 * i, sp.h * 0.7];
    case 'l': return [sp.x + sp.w * 0.3, sp.y + i, sp.w * 0.7, sp.h - 2 * i];
    default: return [sp.x, sp.y + i, sp.w * 0.7, sp.h - 2 * i];
  }
}
function hitSpike(s, sp) {
  const b = spikeBox(sp);
  const cx = clamp(s.x, b[0], b[0] + b[2]), cy = clamp(s.y, b[1], b[1] + b[3]);
  const dx = s.x - cx, dy = s.y - cy, rr = R * 0.8;
  return dx * dx + dy * dy < rr * rr;
}

function step(w, s, dt) {
  w.t += dt;
  for (const m of w.movers) {
    const nx = m.cx + m.amp * Math.sin(m.sp * w.t + m.ph) - m.w / 2;
    m.dx = nx - m.x; m.x = nx;
  }
  if (s.dead || s.won) return;
  if (s.grounded && s.on) {
    const o = s.on;
    s.x += o.dx || 0;
    if (!(s.x > o.x - R * 0.7 && s.x < o.x + o.w + R * 0.7)) { s.grounded = false; s.on = null; s.vx = 0; s.vy = 0; }
    else s.y = o.y - R;
  }
  if (!s.grounded) {
    s.vy += G * dt; s.x += s.vx * dt; s.y += s.vy * dt;
    for (const o of w.solids) { collide(s, o); if (s.grounded) break; }
    if (s.x < R) { s.x = R; if (s.vx < 0) { s.hit = Math.max(s.hit, -s.vx); s.vx = -s.vx * E_WALL; } }
    if (s.x > W - R) { s.x = W - R; if (s.vx > 0) { s.hit = Math.max(s.hit, s.vx); s.vx = -s.vx * E_WALL; } }
    if (s.y < R) { s.y = R; if (s.vy < 0) s.vy = -s.vy * 0.3; }
    if (s.y > H + 90) s.dead = true;
  }
  for (const sp of w.spikes) if (hitSpike(s, sp)) s.dead = true;
  if (!s.dead && Math.abs(s.x - w.goal.x) < 28 && Math.abs(s.y - w.goal.y) < 40) s.won = true;
}

function launch(s, ang, p) {
  s.vx = Math.cos(ang) * VMAX * p; s.vy = -Math.sin(ang) * VMAX * p;
  s.grounded = false; s.on = null;
}
//</LOGIC>

// ───────── 화면 ─────────
const css = n => getComputedStyle(document.documentElement).getPropertyValue(n).trim();
const C = { sky: css('--sky'), grass: css('--grass'), leaf: css('--leaf'), ink: css('--ink'), paper: css('--paper'), coral: css('--coral') };
const cv = document.getElementById('cv'), ctx = cv.getContext('2d');
const overlay = document.getElementById('overlay');
const lvlEl = document.getElementById('lvl'), jumpEl = document.getElementById('jumps');

let mode = 'menu', cur = 0, world, slime, jumps = 0, retries = 0;
let deadT = 0, winT = 0, acc = 0, last = performance.now();
let pointerAim = false, ptr = { x: 0, y: 0 };
let charging = false, charge = 0, kAng = 60;
const keys = { left: false, right: false };
const sq = { q: 0, qv: 0 };
let lookX = 0;
const particles = [];
const DRAG_MAX = 140;

let save = { stars: {} };
try { const raw = localStorage.getItem('sprout-slime-stars'); if (raw) save = JSON.parse(raw) || save; } catch (e) {}
function persist() { try { localStorage.setItem('sprout-slime-stars', JSON.stringify(save)); } catch (e) {} }
const starStr = n => '★'.repeat(n) + '☆'.repeat(3 - n);

function resize() {
  const dpr = Math.min(window.devicePixelRatio || 1, 2);
  const w = cv.clientWidth || 960;
  cv.width = Math.round(w * dpr);
  cv.height = Math.round(w * 9 / 16 * dpr);
}
window.addEventListener('resize', resize);

function hud() {
  lvlEl.textContent = (cur + 1) + ' / ' + LEVELS.length + ' · ' + LEVELS[cur].name;
  jumpEl.textContent = '점프 ' + jumps + ' · 목표 ' + LEVELS[cur].par + ' · 실패 ' + retries;
}
function loadLevel(i) {
  cur = i; const L = LEVELS[i];
  world = makeWorld(L); slime = makeSlime(L, world);
  jumps = 0; deadT = 0; winT = 0; charging = false; charge = 0; pointerAim = false;
  sq.q = 0; sq.qv = 0; particles.length = 0;
  kAng = L.goal[0] >= L.start[0] ? 60 : 120;
  hud();
}
function resetLevel() { loadLevel(cur); }

function burst(x, y, n, col, speed, up) {
  for (let i = 0; i < n; i++) {
    const a = Math.random() * Math.PI * 2, v = speed * (0.4 + Math.random() * 0.8);
    particles.push({ x, y, vx: Math.cos(a) * v, vy: Math.sin(a) * v - (up || 0), life: 0.6 + Math.random() * 0.4, max: 1, r: 2 + Math.random() * 3, col });
  }
}

// ───────── 입력 ─────────
function toWorld(e) {
  const r = cv.getBoundingClientRect();
  return { x: (e.clientX - r.left) / r.width * W, y: (e.clientY - r.top) / r.height * H };
}
function aimFromPointer() {
  const dx = slime.x - ptr.x, dy = slime.y - ptr.y, len = Math.hypot(dx, dy);
  const p = Math.min(1, len / DRAG_MAX);
  if (len < 16 || p < 0.12) return null;
  let ang = Math.atan2(-dy, dx);
  if (Math.sin(ang) < 0.14) ang = dx >= 0 ? 0.14 : Math.PI - 0.14;
  return { ang, p };
}
function curAim() {
  if (mode !== 'play' || !slime.grounded || slime.dead || slime.won) return null;
  if (pointerAim) return aimFromPointer();
  if (charging) return { ang: kAng * Math.PI / 180, p: Math.max(charge, 0.08) };
  return null;
}
function canAct() { return mode === 'play' && slime.grounded && !slime.dead && !slime.won && !winT && !deadT; }
function doLaunch(ang, p) {
  if (!canAct()) return;
  launch(slime, ang, Math.max(p, 0.2));
  jumps++; hud();
  sq.q = -0.2; sq.qv = 0;
  burst(slime.x, slime.y + R, 6, C.paper, 120, 20);
}

cv.addEventListener('pointerdown', e => {
  if (!canAct()) return;
  e.preventDefault();
  try { cv.setPointerCapture(e.pointerId); } catch (err) {}
  pointerAim = true; ptr = toWorld(e);
});
cv.addEventListener('pointermove', e => { if (pointerAim) ptr = toWorld(e); });
function endPtr(fire) {
  if (!pointerAim) return;
  const a = aimFromPointer();
  pointerAim = false;
  if (fire && a) doLaunch(a.ang, a.p);
}
cv.addEventListener('pointerup', () => endPtr(true));
cv.addEventListener('pointercancel', () => endPtr(false));

window.addEventListener('keydown', e => {
  const k = e.key;
  if (k === 'r' || k === 'R') { if (mode === 'play') { retries++; resetLevel(); } return; }
  if (mode !== 'play') return;
  if (k === 'ArrowLeft' || k === 'a' || k === 'A') { keys.left = true; e.preventDefault(); }
  else if (k === 'ArrowRight' || k === 'd' || k === 'D') { keys.right = true; e.preventDefault(); }
  else if (k === ' ' || k === 'Spacebar') {
    e.preventDefault();
    if (!e.repeat && canAct() && !pointerAim) { charging = true; charge = 0; }
  }
});
window.addEventListener('keyup', e => {
  const k = e.key;
  if (k === 'ArrowLeft' || k === 'a' || k === 'A') keys.left = false;
  else if (k === 'ArrowRight' || k === 'd' || k === 'D') keys.right = false;
  else if (k === ' ' || k === 'Spacebar') {
    if (charging) { charging = false; if (canAct()) doLaunch(kAng * Math.PI / 180, Math.max(charge, 0.15)); charge = 0; }
  }
});

// ───────── 오버레이 ─────────
function showMenu() {
  mode = 'menu'; overlay.hidden = false;
  let next = 0; while (next < LEVELS.length - 1 && (save.stars[next] || 0) > 0) next++;
  const played = Object.keys(save.stars).length > 0;
  let html = '<div class="panel"><h2>새싹 슬라임</h2>' +
    '<p class="lead">당겼다 놓아서 점프하고, 가시를 피해 초록 포털까지 가세요.</p>' +
    '<button class="primary" type="button" data-act="start">' + (played ? '이어하기 · ' + (next + 1) : '시작하기') + '</button>';
  for (let w = 0; w * 10 < LEVELS.length; w++) {
    let got = 0, cells = '';
    for (let i = w * 10; i < Math.min(LEVELS.length, w * 10 + 10); i++) {
      got += save.stars[i] || 0;
      cells += '<button class="lv" type="button" data-i="' + i + '" title="' + LEVELS[i].name + '"><span class="n">' + (i + 1) + '</span><span class="st">' + starStr(save.stars[i] || 0) + '</span></button>';
    }
    html += '<div class="world"><div class="wt"><span>' + (w + 1) + '. ' + WORLDS[w] + '</span><span class="meta">★ ' + got + ' / 30</span></div><div class="grid">' + cells + '</div></div>';
  }
  overlay.innerHTML = html + '</div>';
  overlay.scrollTop = 0;
  const b = overlay.querySelector('[data-act="start"]'); if (b) b.focus({ preventScroll: true });
}
function showWin(stars, reward) {
  mode = 'win'; overlay.hidden = false;
  const lastLevel = cur === LEVELS.length - 1;
  const total = Object.values(save.stars).reduce((a, b) => a + b, 0);
  overlay.innerHTML =
    '<div class="panel"><h2>' + (lastLevel ? '모두 클리어!' : '클리어!') + '</h2>' +
    '<div class="stars" aria-label="별 ' + stars + '개">' + starStr(stars) + '</div>' +
    '<p class="lead">점프 ' + jumps + '번 (목표 ' + LEVELS[cur].par + '번)' + (lastLevel ? ' · 전체 별 ' + total + ' / ' + LEVELS.length * 3 : '') + '</p>' +
    (reward > 0 ? '<p class="lead">💧 물 ' + reward + 'ml 획득!</p>' : reward === 0 ? '<p class="lead">이미 보상을 받은 스테이지예요</p>' : '') +
    '<div class="row">' +
    (lastLevel ? '' : '<button class="primary" type="button" data-act="next">다음 레벨</button>') +
    '<button type="button" data-act="again">다시 하기</button>' +
    '<button type="button" data-act="menu">레벨 선택</button></div></div>';
  const b = overlay.querySelector('.primary') || overlay.querySelector('button'); if (b) b.focus();
}
function startLevel(i) { overlay.hidden = true; mode = 'play'; loadLevel(i); }
overlay.addEventListener('click', e => {
  const t = e.target.closest('button'); if (!t) return;
  if (t.dataset.i !== undefined) { startLevel(+t.dataset.i); return; }
  const a = t.dataset.act;
  if (a === 'start') { let i = 0; while (i < LEVELS.length - 1 && (save.stars[i] || 0) > 0) i++; startLevel(i); }
  else if (a === 'next') startLevel(cur + 1);
  else if (a === 'again') startLevel(cur);
  else if (a === 'menu') showMenu();
});
document.getElementById('btnRetry').addEventListener('click', e => { e.currentTarget.blur(); if (mode === 'play') { retries++; resetLevel(); } else if (mode === 'win') startLevel(cur); });
document.getElementById('btnMenu').addEventListener('click', e => { e.currentTarget.blur(); showMenu(); });

function finishLevel() {
  const par = LEVELS[cur].par;
  const stars = jumps <= par ? 3 : jumps <= par + 1 ? 2 : 1;
  if (stars > (save.stars[cur] || 0)) { save.stars[cur] = stars; persist(); }
  showWin(stars, claimReward(cur));
}
// 메인 게임(부모 창)에 보상 지급 요청. 지급 금액 / 이미 수령 0 / 단독 실행·실패 -1
function claimReward(i) {
  if (window.parent === window) return -1;
  try { return window.parent.tteokJumpReward(i); } catch (e) {}
  try { window.parent.postMessage({ type: 'tteok-jump-clear', level: i }, '*'); } catch (e) {}
  return -1;
}

// ───────── 업데이트 ─────────
const FIXED = 1 / 120;
function tick(dt) {
  if (mode === 'play' && slime.grounded && !slime.dead && !slime.won) {
    if (keys.left) kAng = Math.min(170, kAng + 90 * dt);
    if (keys.right) kAng = Math.max(10, kAng - 90 * dt);
    if (charging) charge = Math.min(1, charge + dt / 1.0);
  }
  step(world, slime, dt);

  const aim = curAim();
  const target = slime.grounded ? (aim ? 0.4 * aim.p : 0) : -clamp(Math.abs(slime.vy) / 3500, 0, 0.18);
  sq.qv += (260 * (target - sq.q) - 16 * sq.qv) * dt;
  sq.q = clamp(sq.q + sq.qv * dt, -0.3, 0.5);
  const lt = aim ? Math.cos(aim.ang) : clamp(slime.vx / 400, -1, 1);
  lookX += (lt - lookX) * Math.min(1, dt * 12);

  if (slime.landed) {
    slime.landed = 0;
    sq.q = Math.min(0.45, 0.1 + slime.landSpeed / 2500); sq.qv = 0;
    burst(slime.x, slime.y + R, 7, C.paper, 110, 30);
  }
  if (slime.hit > 0) { if (slime.hit > 120) burst(slime.x, slime.y, 4, C.paper, 80, 0); slime.hit = 0; }
  if (slime.dead && !deadT && mode === 'play') {
    deadT = 0.7; burst(slime.x, clamp(slime.y, 0, H - 20), 18, C.paper, 260, 60);
  }
  if (deadT) { deadT -= dt; if (deadT <= 0) { deadT = 0; retries++; resetLevel(); } }
  if (slime.won && !winT && mode === 'play') {
    winT = 0.8; burst(world.goal.x, world.goal.y, 22, C.leaf, 260, 80);
  }
  if (winT) { winT -= dt; if (winT <= 0) { winT = 0; finishLevel(); } }

  for (let i = particles.length - 1; i >= 0; i--) {
    const p = particles[i];
    p.vy += 900 * dt; p.x += p.vx * dt; p.y += p.vy * dt; p.life -= dt;
    if (p.life <= 0) particles.splice(i, 1);
  }
}
function update(dt) {
  acc += dt;
  while (acc >= FIXED) { tick(FIXED); acc -= FIXED; }
}

// ───────── 그리기 ─────────
function rr(x, y, w, h, r) {
  r = Math.min(r, w / 2, h / 2);
  ctx.beginPath();
  ctx.moveTo(x + r, y); ctx.lineTo(x + w - r, y); ctx.quadraticCurveTo(x + w, y, x + w, y + r);
  ctx.lineTo(x + w, y + h - r); ctx.quadraticCurveTo(x + w, y + h, x + w - r, y + h);
  ctx.lineTo(x + r, y + h); ctx.quadraticCurveTo(x, y + h, x, y + h - r);
  ctx.lineTo(x, y + r); ctx.quadraticCurveTo(x, y, x + r, y); ctx.closePath();
}
function drawPlat(o) {
  ctx.save();
  rr(o.x, o.y, o.w, o.h, 10); ctx.clip();
  ctx.fillStyle = '#cfe6b4'; ctx.fillRect(o.x, o.y, o.w, o.h);
  ctx.fillStyle = C.leaf; ctx.fillRect(o.x, o.y, o.w, Math.min(10, o.h));
  ctx.restore();
  ctx.lineWidth = 4; ctx.strokeStyle = C.ink; ctx.lineJoin = 'round';
  rr(o.x, o.y, o.w, o.h, 10); ctx.stroke();
}
function drawSpike(sp) {
  const vert = sp.d === 'u' || sp.d === 'd';
  const n = Math.max(1, Math.round((vert ? sp.w : sp.h) / 18));
  ctx.fillStyle = C.coral; ctx.strokeStyle = C.ink; ctx.lineWidth = 3; ctx.lineJoin = 'round';
  for (let i = 0; i < n; i++) {
    ctx.beginPath();
    if (vert) {
      const tw = sp.w / n, x0 = sp.x + i * tw;
      if (sp.d === 'u') { ctx.moveTo(x0, sp.y + sp.h); ctx.lineTo(x0 + tw / 2, sp.y); ctx.lineTo(x0 + tw, sp.y + sp.h); }
      else { ctx.moveTo(x0, sp.y); ctx.lineTo(x0 + tw / 2, sp.y + sp.h); ctx.lineTo(x0 + tw, sp.y); }
    } else {
      const th = sp.h / n, y0 = sp.y + i * th;
      if (sp.d === 'l') { ctx.moveTo(sp.x + sp.w, y0); ctx.lineTo(sp.x, y0 + th / 2); ctx.lineTo(sp.x + sp.w, y0 + th); }
      else { ctx.moveTo(sp.x, y0); ctx.lineTo(sp.x + sp.w, y0 + th / 2); ctx.lineTo(sp.x, y0 + th); }
    }
    ctx.closePath(); ctx.fill(); ctx.stroke();
  }
}
function drawPortal(g, t) {
  const pulse = 1 + 0.06 * Math.sin(t * 4);
  ctx.lineWidth = 4; ctx.strokeStyle = C.ink;
  ctx.fillStyle = C.paper; ctx.beginPath(); ctx.ellipse(g.x, g.y, 21 * pulse, 33 * pulse, 0, 0, Math.PI * 2); ctx.fill(); ctx.stroke();
  ctx.fillStyle = C.leaf; ctx.beginPath(); ctx.ellipse(g.x, g.y, 14 * pulse, 25 * pulse, 0, 0, Math.PI * 2); ctx.fill(); ctx.stroke();
  ctx.fillStyle = C.paper; ctx.beginPath(); ctx.ellipse(g.x, g.y, 6, 13, 0, 0, Math.PI * 2); ctx.fill();
  for (let i = 0; i < 3; i++) {
    const a = t * 1.5 + i * 2.1;
    ctx.fillStyle = C.ink; ctx.beginPath(); ctx.arc(g.x + Math.cos(a) * 30, g.y + Math.sin(a) * 40, 2.2, 0, Math.PI * 2); ctx.fill();
  }
}

// 첨부 이미지의 새싹 캐릭터: 흰 몸통, 점 눈 두 개, 초록 떡잎, 굵은 외곽선
function drawSlime(x, y, scale, t) {
  const sy = 1 - sq.q, sx = 1 + sq.q * 0.6;
  const rx = R * 1.15, ry = R;
  ctx.save();
  ctx.translate(x, y + R); ctx.scale(sx * scale, sy * scale);
  ctx.lineWidth = 4 / Math.max(0.5, scale); ctx.lineJoin = 'round'; ctx.lineCap = 'round'; ctx.strokeStyle = C.ink;
  const sway = clamp(-slime.vy * 0.0004, -0.35, 0.35) + Math.sin(t * 2.2) * 0.04;
  // 떡잎
  ctx.save();
  ctx.translate(0, -2 * R + 3);
  ctx.beginPath(); ctx.moveTo(0, 2); ctx.quadraticCurveTo(1, -4, 0, -7); ctx.stroke();
  ctx.fillStyle = C.leaf;
  ctx.save(); ctx.rotate(-0.12 + sway); ctx.beginPath(); ctx.ellipse(-15, -8, 16, 9, -0.2, 0, Math.PI * 2); ctx.fill(); ctx.stroke(); ctx.restore();
  ctx.save(); ctx.rotate(0.12 + sway); ctx.beginPath(); ctx.ellipse(14, -9, 14, 8, 0.25, 0, Math.PI * 2); ctx.fill(); ctx.stroke(); ctx.restore();
  ctx.restore();
  // 몸통
  const cy = -ry;
  ctx.beginPath();
  ctx.moveTo(-rx, cy + ry * 0.2);
  ctx.bezierCurveTo(-rx, cy - ry * 0.7, -rx * 0.55, cy - ry, 0, cy - ry);
  ctx.bezierCurveTo(rx * 0.55, cy - ry, rx, cy - ry * 0.7, rx, cy + ry * 0.2);
  ctx.bezierCurveTo(rx, cy + ry * 0.75, rx * 0.6, cy + ry, 0, cy + ry);
  ctx.bezierCurveTo(-rx * 0.6, cy + ry, -rx, cy + ry * 0.75, -rx, cy + ry * 0.2);
  ctx.closePath(); ctx.fillStyle = C.paper; ctx.fill(); ctx.stroke();
  // 눈
  const blink = (t % 3.7) < 0.12 ? 0.15 : 1;
  ctx.fillStyle = C.ink;
  const ey = cy - ry * 0.05;
  ctx.beginPath(); ctx.ellipse(-rx * 0.45 + lookX * 3, ey, 3.7, 3.7 * blink, 0, 0, Math.PI * 2); ctx.fill();
  ctx.beginPath(); ctx.ellipse(rx * 0.3 + lookX * 3, ey - 1, 3.7, 3.7 * blink, 0, 0, Math.PI * 2); ctx.fill();
  ctx.restore();
}

const clouds = [[90, 70, 1], [420, 40, 0.8], [760, 95, 1.1]];
function drawBg(t) {
  ctx.fillStyle = C.sky; ctx.fillRect(0, 0, W, H);
  ctx.fillStyle = 'rgba(255,255,255,0.65)';
  for (const c of clouds) {
    const x = ((c[0] + t * 6 * c[2]) % (W + 240)) - 120, y = c[1], s = 28 * c[2];
    ctx.beginPath(); ctx.ellipse(x, y, s * 1.8, s * 0.7, 0, 0, Math.PI * 2); ctx.ellipse(x - s, y + 4, s, s * 0.55, 0, 0, Math.PI * 2); ctx.ellipse(x + s * 0.9, y + 5, s * 1.1, s * 0.55, 0, 0, Math.PI * 2); ctx.fill();
  }
}
function trajectory(ang, p) {
  const vx = Math.cos(ang) * VMAX * Math.max(p, 0.2), vy = -Math.sin(ang) * VMAX * Math.max(p, 0.2), pts = [];
  for (let t = 0.05; t < 1.1; t += 0.06) {
    const x = slime.x + vx * t, y = slime.y + vy * t + 0.5 * G * t * t;
    if (x < 0 || x > W || y > H) break;
    if (world.solids.some(o => x > o.x - R * 0.5 && x < o.x + o.w + R * 0.5 && y > o.y - R * 0.5 && y < o.y + o.h + R * 0.5)) break;
    pts.push([x, y]);
  }
  return pts;
}
function draw(t) {
  const sc = cv.width / W;
  ctx.setTransform(sc, 0, 0, sc, 0, 0);
  drawBg(t);
  for (const o of world.solids) drawPlat(o);
  for (const sp of world.spikes) drawSpike(sp);
  drawPortal(world.goal, t);

  const aim = curAim();
  if (aim) {
    const pts = trajectory(aim.ang, aim.p);
    pts.forEach((q, i) => {
      const r = Math.max(2, 5.5 - i * 0.25);
      ctx.beginPath(); ctx.arc(q[0], q[1], r, 0, Math.PI * 2);
      ctx.fillStyle = C.paper; ctx.fill(); ctx.lineWidth = 2; ctx.strokeStyle = C.ink; ctx.stroke();
    });
    const bx = slime.x - 32, by = slime.y - R * 2 - 38;
    rr(bx, by, 64, 10, 5); ctx.fillStyle = C.paper; ctx.fill(); ctx.lineWidth = 3; ctx.strokeStyle = C.ink; ctx.stroke();
    if (aim.p > 0.02) { rr(bx + 2, by + 2, Math.max(6, 60 * aim.p), 6, 3); ctx.fillStyle = aim.p > 0.85 ? C.coral : C.leaf; ctx.fill(); }
  }

  if (!slime.dead) {
    if (winT) {
      const k = clamp(winT / 0.8, 0, 1), px = slime.x + (world.goal.x - slime.x) * (1 - k), py = slime.y + (world.goal.y - R - slime.y) * (1 - k);
      drawSlime(px, py, Math.max(0.05, k), t);
    } else drawSlime(slime.x, slime.y, 1, t);
  }
  for (const p of particles) {
    ctx.globalAlpha = clamp(p.life / 0.5, 0, 1);
    ctx.beginPath(); ctx.arc(p.x, p.y, p.r, 0, Math.PI * 2); ctx.fillStyle = p.col; ctx.fill();
    ctx.lineWidth = 1.5; ctx.strokeStyle = C.ink; ctx.stroke();
  }
  ctx.globalAlpha = 1;
}

function frame(now) {
  const dt = Math.min(0.05, (now - last) / 1000); last = now;
  update(dt);
  draw(now / 1000);
  requestAnimationFrame(frame);
}

resize();
if (window.ResizeObserver) new ResizeObserver(resize).observe(cv);
loadLevel(0);
showMenu();
requestAnimationFrame(frame);
<\/script>

</body></html></script>
<script>
(function(){
'use strict';

const TOTAL=100;     /* 점프맵 스테이지 수 */
const REWARD=100;    /* 스테이지 첫 클리어 보상 (ml) */
let ro=null;

/* 보상 받은 스테이지 기록은 game.jumpClaimed 에 저장되고,
   기존 save() 가 localStorage(sprout_tteok_army_v3)에 함께 저장합니다.
   슬라임 게임의 레벨·별 기록은 게임 자체가 localStorage('sprout-slime-stars')에 저장합니다. */
function claimed(){
  if(!game.jumpClaimed || typeof game.jumpClaimed!=='object') game.jumpClaimed={};
  return game.jumpClaimed;
}

function refresh(){
  const n=Object.keys(claimed()).length;
  $('jumpClear').textContent=n+' / '+TOTAL;
  $('jumpReward').textContent=(n*REWARD).toLocaleString()+'ml';
}
window.jumpRefresh=refresh;

/* 슬라임 게임(iframe)이 스테이지를 깰 때 호출합니다.
   반환: 지급 금액 / 이미 받았으면 0 / 잘못된 요청 -1 */
window.tteokJumpReward=function(level){
  level=Number(level);
  if(!Number.isInteger(level) || level<0 || level>=TOTAL) return -1;
  const c=claimed();
  if(c[level]) return 0;
  c[level]=1;
  game.water+=REWARD;
  log('점프맵 '+(level+1)+'단계 클리어! 물 '+REWARD+'ml를 받았습니다.');
  save();
  render();
  refresh();
  return REWARD;
};

/* 직접 호출이 막힌 환경을 위한 예비 경로 */
window.addEventListener('message',function(e){
  const f=$('jumpFrame');
  if(!f || e.source!==f.contentWindow) return;
  const d=e.data;
  if(d && d.type==='tteok-jump-clear') window.tteokJumpReward(d.level);
});

function stop(){
  if(ro){ ro.disconnect(); ro=null; }
  const h=$('jumpFrameHost');
  if(h) h.innerHTML='';
  $('jumpBox').classList.add('hidden');
  $('miniMenu').classList.remove('hidden');
}
window.stopJumpGame=stop;

window.startJumpGame=function(){
  stop();
  $('miniMenu').classList.add('hidden');
  $('jumpBox').classList.remove('hidden');

  const f=document.createElement('iframe');
  f.id='jumpFrame';
  f.className='jump-frame';
  f.title='새싹 슬라임';

  f.addEventListener('load',function(){
    try{
      const w=f.contentDocument.querySelector('.wrap');
      const fit=function(){ f.style.height=Math.ceil(w.offsetHeight+60)+'px'; };
      fit();
      if(window.ResizeObserver){ ro=new ResizeObserver(fit); ro.observe(w); }
      f.contentWindow.focus();
    }catch(e){}
  });

  f.srcdoc=$('jumpGameSrc').textContent.replace(/<\\\/script>/g,'<\/script>');
  $('jumpFrameHost').appendChild(f);
};

refresh();
})();
</script>


<script>
/* 26w47c: 일일 임무 · 업적 · 기록 */
(function(){
'use strict';
const el=id=>document.getElementById(id);
const today=()=>{const d=new Date();return [d.getFullYear(),String(d.getMonth()+1).padStart(2,'0'),String(d.getDate()).padStart(2,'0')].join('-');};
const fmt=n=>(Number(n)||0).toLocaleString('ko-KR');
const esc=v=>String(v).replace(/[&<>\"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','\"':'&quot;',"'":'&#39;'}[c]));
function ensure(){
 if(!game.daily||typeof game.daily!=='object'||Array.isArray(game.daily))game.daily={date:today(),draws:0,items:0,wins:0,claimed:{}};
 if(game.daily.date!==today())game.daily={date:today(),draws:0,items:0,wins:0,claimed:{}};
 if(!game.daily.claimed||typeof game.daily.claimed!=='object')game.daily.claimed={};
 if(!game.achievementClaims||typeof game.achievementClaims!=='object'||Array.isArray(game.achievementClaims))game.achievementClaims={};
 return game.daily;
}
const missions=[
 {id:'draw',name:'새 떡이 만나기',desc:'떡이 뽑기 1회',goal:1,reward:300,key:'draws'},
 {id:'item',name:'도구 준비하기',desc:'아이템 뽑기 1회',goal:1,reward:250,key:'items'},
 {id:'win',name:'전투에서 승리하기',desc:'전투 1회 승리',goal:1,reward:500,key:'wins'}
];
const achievements=[
 {id:'own3',name:'작은 가족',desc:'떡이 3마리 보유',reward:300,ok:()=>game.inv.length>=3},
 {id:'own5',name:'북적이는 농장',desc:'떡이 5마리 보유',reward:600,ok:()=>game.inv.length>=5},
 {id:'own10',name:'떡이 수집가',desc:'떡이 10마리 보유',reward:1200,ok:()=>game.inv.length>=10},
 {id:'win1',name:'첫 승리',desc:'전투에서 1회 승리',reward:300,ok:()=>game.wins>=1},
 {id:'win10',name:'전투 숙련자',desc:'전투에서 10회 승리',reward:1000,ok:()=>game.wins>=10},
 {id:'win50',name:'전설의 지휘관',desc:'전투에서 50회 승리',reward:3000,ok:()=>game.wins>=50},
 {id:'lv10',name:'성장의 시작',desc:'떡이 레벨 합계 10 달성',reward:500,ok:()=>game.inv.reduce((a,t)=>a+(Number(t.level)||1),0)>=10},
 {id:'lv30',name:'성장 전문가',desc:'떡이 레벨 합계 30 달성',reward:1500,ok:()=>game.inv.reduce((a,t)=>a+(Number(t.level)||1),0)>=30},
 {id:'field1',name:'나만의 터전',desc:'필드 1회 확장',reward:500,ok:()=>Number(game.fieldLevel)>=1},
 {id:'field4',name:'넓은 정원',desc:'필드 최대 단계 확장',reward:2000,ok:()=>Number(game.fieldLevel)>=4},
 {id:'build5',name:'건축가',desc:'필드에 건축물 5개 배치',reward:1000,ok:()=>Array.isArray(game.buildings)&&game.buildings.length>=5},
 {id:'jump5',name:'점프 도전자',desc:'점프맵 5개 스테이지 보상 획득',reward:700,ok:()=>game.jumpClaimed&&Object.keys(game.jumpClaimed).length>=5},
 {id:'pvp1',name:'친구와 첫 대전',desc:'친구 대전에서 1회 승리',reward:500,ok:()=>Number(game.pvpWins)>=1}
];
function render(){
 const d=ensure();
 const date=el('dailyDate');if(date)date.textContent=d.date;
 const m=el('dailyMissions');if(m)m.innerHTML=missions.map(q=>{const n=Math.min(q.goal,Number(d[q.key])||0),done=n>=q.goal,claimed=!!d.claimed[q.id];return `<div class="mission-row"><div class="row"><b>${q.name}</b><span class="pill">${n}/${q.goal}</span></div><div class="muted">${q.desc} · 보상 💧 ${fmt(q.reward)}ml</div><div class="mission-track"><i style="width:${n/q.goal*100}%"></i></div><button class="${claimed?'light':'green'}" style="width:100%;margin-top:7px" ${!done||claimed?'disabled':''} onclick="tteokProgress.claimMission('${q.id}')">${claimed?'수령 완료':done?'보상 받기':'진행 중'}</button></div>`;}).join('');
 const a=el('achievementList');let unlocked=0,claimed=0;
 if(a)a.innerHTML=achievements.map(q=>{const ok=q.ok(),got=!!game.achievementClaims[q.id];if(ok)unlocked++;if(got)claimed++;return `<div class="mission-row"><div class="row"><b>${q.name}</b><span class="pill">${got?'수령 완료':ok?'달성!':'미달성'}</span></div><div class="muted">${q.desc} · 💧 ${fmt(q.reward)}ml</div><button class="${got?'light':'green'}" style="width:100%;margin-top:7px" ${!ok||got?'disabled':''} onclick="tteokProgress.claimAchievement('${q.id}')">${got?'보상 수령 완료':ok?'보상 받기':'조건을 달성해 보세요'}</button></div>`;}).join('');
 const ac=el('achievementCount');if(ac)ac.textContent=`${claimed} / ${achievements.length} 수령`;
 const records=el('recordSummary');if(records)records.innerHTML=[['💧 보유 물',fmt(game.water)+'ml'],['🏆 일반 전투 승리',fmt(game.wins)+'회'],['🤝 친구 대전 승리',fmt(game.pvpWins)+'회'],['🎒 아이템 보유',fmt(game.items.length)+'개'],['🏡 필드 건축물',fmt((game.buildings||[]).length)+'개'],['🌿 필드 확장',fmt(game.fieldLevel||0)+'단계'],['🧪 점프맵 보상',fmt(Object.keys(game.jumpClaimed||{}).length)+'개'],['🌱 보유 떡이',fmt(game.inv.length)+'마리']].map(([k,v])=>`<div class="mini-stat">${k}<b>${v}</b></div>`).join('');
}
function claimMission(id){const q=missions.find(x=>x.id===id),d=ensure();if(!q||d.claimed[id]||(Number(d[q.key])||0)<q.goal)return;d.claimed[id]=true;game.water=(Number(game.water)||0)+q.reward;save();render();log(`일일 임무 완료! 물 ${q.reward}ml를 받았습니다.`);}
function claimAchievement(id){const q=achievements.find(x=>x.id===id);if(!q||game.achievementClaims[id]||!q.ok())return;game.achievementClaims[id]=true;game.water=(Number(game.water)||0)+q.reward;save();render();log(`업적 '${q.name}' 달성! 물 ${q.reward}ml를 받았습니다.`);}
function wrap(name,after){const original=window[name];if(typeof original!=='function'||original._progressWrapped)return;const wrapped=function(){const before={inv:game.inv.length,items:game.items.length,wins:game.wins,level:game.inv[game.selected]?.level,claimed:game.claimedDate};const result=original.apply(this,arguments);try{const d=ensure();after(d,before);}catch(e){}return result;};wrapped._progressWrapped=true;window[name]=wrapped;}
wrap('drawTteok',(d,b)=>{if(game.inv.length>b.inv)d.draws++;save();});
wrap('drawItem',(d,b)=>{if(game.items.length>b.items)d.items++;save();});
wrap('finishBattle',(d,b)=>{if(game.wins>b.wins)d.wins+=game.wins-b.wins;save();});
const oldShow=window.showTab;window.showTab=function(tab){const r=oldShow.apply(this,arguments);const p=el('progress');if(p)p.classList.toggle('hidden',tab!=='progress');const n=el('nav-progress');if(n)n.classList.toggle('active',tab==='progress');if(tab==='progress')render();return r;};
const oldRender=window.render;window.render=function(){const r=oldRender.apply(this,arguments);if(!el('progress').classList.contains('hidden'))render();return r;};
ensure();window.tteokProgress={render,claimMission,claimAchievement};
})();
</script>
<style>
  body.xmas-theme {
    background: linear-gradient(#fce8e8 0%, #eaf6ea 50%, #e8f0e8 100%) !important;
  }

  #xmasPreview {
    display: none;
    margin: 18px 12px 10px;
    padding: 14px 16px;
    background: #fff8f0;
    border: 1.5px solid #e8c9a8;
    border-radius: 14px;
    color: #6b4a2e;
    font-size: 13px;
    line-height: 1.55;
  }
  #xmasPreview b {
    color: #b54a2e;
  }

  .xmas-tree-deco {
    position: absolute;
    pointer-events: none;
    z-index: 3;
    filter: drop-shadow(0 2px 4px rgba(0,0,0,.15));
  }

  #xmasTreeCard {
    display: flex;
    align-items: center;
    gap: 8px;
    width: 100%;
    padding: 8px;
    border: 2px solid #c45c4a;
    background: #fff8f0;
    border-radius: 12px;
    text-align: left;
    color: #294332;
    margin-bottom: 8px;
    cursor: pointer;
  }
  #xmasTreeCard:hover {
    background: #ffefdf;
  }
  #xmasTreeCard .bthumb {
    flex: none;
    width: 50px;
    height: 50px;
  }
  #xmasTreeCard b {
    display: block;
    font-size: 13px;
  }
  #xmasTreeCard small {
    display: block;
    color: #6a806e;
    font-weight: 600;
    font-size: 11px;
    line-height: 1.35;
  }
  #xmasTreeCard .price {
    color: #2a5791;
    font-weight: 800;
    font-size: 12px;
  }
</style>

<div id="xmasPreview">
  <b>🎄 크리스마스 특집 예고</b><br>
  12월 24일부터 26일까지 아이템 뽑기에서 진저브레드맨 토핑이 등장하고,<br>
  필드에 크리스마스 트리를 세울 수 있으며 화면 분위기가 바뀝니다.
</div>

<script>
(function () {
  'use strict';

  function getXmasPhase() {
    const d = new Date();
    if (d.getMonth() !== 11) return 'none';
    const day = d.getDate();
    if (day >= 1 && day <= 23) return 'preview';
    if (day >= 24 && day <= 26) return 'active';
    return 'none';
  }

  const phase = getXmasPhase();

  const previewEl = document.getElementById('xmasPreview');
  if (previewEl) {
    previewEl.style.display = (phase === 'preview') ? 'block' : 'none';
  }

  if (phase === 'active') {
    document.body.classList.add('xmas-theme');
  }

  // 쿠키(진저) 토핑과 쿠키토핑 아이템은 크리스마스 기간에만 등록한다.
  // 기간 밖에는 뽑기/토핑 선택 목록에서 제외하되, 이미 보유한 데이터는 삭제하지 않는다.
  try {
    if (phase === 'active') {
      if (typeof TOPS !== 'undefined' && Array.isArray(TOPS) && !TOPS.includes('쿠키(진저)')) {
        TOPS.push('쿠키(진저)');
      }
      if (typeof TOPITEM !== 'undefined' && TOPITEM) {
        TOPITEM['쿠키(진저)'] = '쿠키토핑';
      }
      if (typeof ITEMS !== 'undefined' && Array.isArray(ITEMS) && !ITEMS.includes('쿠키토핑')) {
        ITEMS.push('쿠키토핑');
      }
      if (typeof EMOJI !== 'undefined' && Array.isArray(EMOJI)) {
        while (EMOJI.length < ITEMS.length - 1) EMOJI.push('🎁');
        if (EMOJI.length < ITEMS.length) EMOJI.push('🍪');
      }
    }
  } catch (e) {}

  if (phase === 'active' && typeof window.drawItem === 'function') {
    window.drawItem = function () {
      if (game.water < 1000) {
        return log('물 1,000ml가 필요합니다.');
      }

      game.water -= 1000;

      const r = Math.random() * 100;
      let item;

      if (r < 20) {
        item = '쿠키토핑';
      } else if (r < 45) {
        item = '회복약';
      } else if (r < 60) {
        item = '딸기토핑';
      } else if (r < 75) {
        item = '멜론토핑';
      } else if (r < 90) {
        item = '블루베리토핑';
      } else {
        item = '레벨업권';
      }

      game.items.push(item);
      log(item + '을(를) 획득했습니다!');
      save();
      render();
    };
  }

  if (typeof window.tteokSVG === 'function') {
    const _originalTteokSVG = window.tteokSVG;

    window.tteokSVG = function (t, enemy, width) {
      enemy = !!enemy;
      width = width || 150;

      let svg = _originalTteokSVG(t, enemy, width);

      if (!enemy && t && t.topping === '쿠키(진저)') {
        const ginger = `
          <g transform="translate(106, 50) rotate(-30) scale(0.5)" aria-label="진저브레드맨 토핑">
            <g stroke="#6e4119" stroke-width="9" fill="none" stroke-linecap="round" stroke-linejoin="round">
              <path d="M-8 -6 Q-16 -4 -17 2"/>
              <path d="M8 -6 Q16 -4 17 2"/>
              <path d="M-4 9 L-6.5 24 Q-7 27 -10 26"/>
              <path d="M4 9 L6.5 24 Q7 27 10 26"/>
            </g>
            <g fill="#6e4119">
              <circle cx="0" cy="-22" r="11.2"/>
              <rect x="-11.2" y="-13.2" width="22.4" height="25.4" rx="9"/>
            </g>
            <g stroke="#d9a563" stroke-width="6.2" fill="none" stroke-linecap="round" stroke-linejoin="round">
              <path d="M-8 -6 Q-16 -4 -17 2"/>
              <path d="M8 -6 Q16 -4 17 2"/>
              <path d="M-4 9 L-6.5 24 Q-7 27 -10 26"/>
              <path d="M4 9 L6.5 24 Q7 27 10 26"/>
            </g>
            <g fill="#d9a563">
              <circle cx="0" cy="-22" r="9.8"/>
              <rect x="-9.8" y="-11.8" width="19.6" height="22" rx="7.5"/>
            </g>
            <g stroke="#fff8ea" stroke-width="1.5" fill="none" stroke-linecap="round">
              <path d="M-4.5 0 q1.5 2.2 3 0 t3 0 t3 0" transform="translate(-12.5 -2) rotate(-42)"/>
              <path d="M-4.5 0 q1.5 2.2 3 0 t3 0 t3 0" transform="translate(12.5 -2) rotate(42)"/>
              <path d="M-4.5 0 q1.5 2.2 3 0 t3 0 t3 0" transform="translate(-5.25 16.5) rotate(99.5)"/>
              <path d="M-4.5 0 q1.5 2.2 3 0 t3 0 t3 0" transform="translate(5.25 16.5) rotate(80.5)"/>
            </g>
            <circle cx="-3.4" cy="-24" r="1.5" fill="#24402e"/>
            <circle cx="3.4" cy="-24" r="1.5" fill="#24402e"/>
            <path d="M-4.2 -18.5 Q0 -14.2 4.2 -18.5" fill="none" stroke="#24402e" stroke-width="1.5" stroke-linecap="round"/>
            <path d="M0 -9.5 L-6.5 -13.5 L-6.5 -5.5 Z M0 -9.5 L6.5 -13.5 L6.5 -5.5 Z" fill="#d64535" stroke="#8e2319" stroke-width="0.8" stroke-linejoin="round"/>
            <circle cx="0" cy="-9.5" r="1.8" fill="#b8332a"/>
            <circle cx="0" cy="-2" r="1.3" fill="#24402e"/>
            <circle cx="0" cy="3" r="1.3" fill="#24402e"/>
            <circle cx="0" cy="8" r="1.3" fill="#24402e"/>
          </g>
        `;
        svg = svg.replace('</svg>', ginger + '</svg>');
      }

      return svg;
    };
  }

  function treeSVG(size) {
    size = size || 56;
    return `
      <svg viewBox="0 0 64 78" width="${size}" height="${size * 1.2}">
        <rect x="28" y="58" width="8" height="16" rx="1" fill="#6b4a2e" stroke="#3d2a18" stroke-width="1.4"/>
        <path d="M32 4 L52 30 L42 30 L58 52 L10 52 L26 30 L14 30 Z"
              fill="#2e8b57" stroke="#1a5c38" stroke-width="1.7" stroke-linejoin="round"/>
        <circle cx="32" cy="8" r="3.4" fill="#f5d76e" stroke="#c9a227" stroke-width="1"/>
        <circle cx="24" cy="36" r="2.5" fill="#e74c3c"/>
        <circle cx="40" cy="40" r="2.5" fill="#f1c40f"/>
        <circle cx="30" cy="46" r="2.3" fill="#e74c3c"/>
        <circle cx="38" cy="28" r="2.2" fill="#3498db"/>
        <circle cx="22" cy="44" r="2" fill="#9b59b6"/>
      </svg>
    `;
  }

  if (phase === 'active') {
    try {
      if (!game.xmas) game.xmas = { trees: [] };

      function placeXmasTree() {
        if (game.water < 2500) {
          return log('크리스마스 트리 설치에 물 2,500ml가 필요합니다.');
        }
        if (game.xmas.trees.length >= 3) {
          return log('트리는 최대 3개까지 세울 수 있습니다.');
        }

        game.water -= 2500;
        game.xmas.trees.push({
          id: Date.now(),
          x: 18 + Math.random() * 60,
          y: 22 + Math.random() * 48
        });
        save();
        renderXmasTrees();
        log('🎄 크리스마스 트리를 세웠습니다!');
        render();
      }

      function renderXmasTrees() {
        const area = document.getElementById('fieldArea');
        if (!area) return;

        area.querySelectorAll('.xmas-tree-deco').forEach(el => el.remove());

        (game.xmas.trees || []).forEach(t => {
          const wrap = document.createElement('div');
          wrap.className = 'xmas-tree-deco';
          wrap.style.left = t.x + '%';
          wrap.style.top = t.y + '%';
          wrap.style.transform = 'translate(-50%, -70%)';
          wrap.innerHTML = treeSVG(58);
          area.appendChild(wrap);
        });
      }

      function injectTreeCard() {
        const catalog = document.getElementById('bCatalog');
        if (!catalog) return;
        if (document.getElementById('xmasTreeCard')) return;

        const card = document.createElement('button');
        card.id = 'xmasTreeCard';
        card.type = 'button';
        card.innerHTML = `
          <div class="bthumb">${treeSVG(48)}</div>
          <div class="grow">
            <b>크리스마스 트리</b>
            <small>장식용 · 최대 3개</small>
            <span class="price">💧 2,500ml</span>
          </div>
        `;
        card.onclick = placeXmasTree;

        catalog.insertBefore(card, catalog.firstChild);
      }

      const catalog = document.getElementById('bCatalog');
      if (catalog) {
        const observer = new MutationObserver(function () {
          injectTreeCard();
        });
        observer.observe(catalog, { childList: true, subtree: false });
        injectTreeCard();
      }

      if (window.TteokBuild && typeof TteokBuild.enterBuild === 'function') {
        const _enterBuild = TteokBuild.enterBuild;
        TteokBuild.enterBuild = function () {
          _enterBuild.apply(this, arguments);
          setTimeout(injectTreeCard, 50);
          setTimeout(injectTreeCard, 200);
        };
      }

      const oldSyncField = window.syncField;
      if (typeof oldSyncField === 'function') {
        window.syncField = function () {
          oldSyncField.apply(this, arguments);
          renderXmasTrees();
        };
      }

      const oldRender = window.render;
      if (typeof oldRender === 'function') {
        window.render = function () {
          oldRender.apply(this, arguments);
          if (typeof currentTab !== 'undefined' && currentTab === 'field') {
            renderXmasTrees();
            setTimeout(injectTreeCard, 30);
          }
        };
      }

      setTimeout(renderXmasTrees, 400);
      setTimeout(injectTreeCard, 500);
    } catch (e) {
      console.warn('Xmas tree error', e);
    }
  }

  console.log('[Xmas Event] phase =', phase);
})();
</script>
</body>
</html>
