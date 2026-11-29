# -<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>蘇我バトル</title>
<style>
body{margin:0;background:#1a1512;color:#fff;font-family:sans-serif;display:flex;justify-content:center;align-items:center;min-height:100vh}
#g{width:680px;max-width:96vw;background:#2c221e;border:2px solid #d4af37;border-radius:10px;padding:14px;box-sizing:border-box;text-align:center;position:relative}
.s{display:none;min-height:360px;flex-direction:column;justify-content:center;align-items:center;position:relative;border-radius:8px;padding:12px;box-sizing:border-box}
.s.on{display:flex}
#s0{background:radial-gradient(circle at 50% 80%,#8e2800,#3d1308 65%,#140704)}
#s1{background:linear-gradient(#1e3799,#4a69bd 55%,#1e824c 56%)}
#s2{background:#221a17;border:1px solid #8d6e63;justify-content:flex-start;padding-top:40px}
#s3{background:#191412;border:1px solid #d4af37;justify-content:space-between}
.lg{font-size:36px;font-weight:700;color:#f1c40f;text-shadow:3px 3px 0 #96281b;margin-bottom:8px}
.tg{position:absolute;top:10px;left:12px;font-size:14px;font-weight:700;color:#f1c40f}
.kb{position:absolute;top:10px;right:12px;font-size:12px;font-weight:700;color:#ffd32a;background:rgba(0,0,0,.6);padding:3px 9px;border-radius:10px}
.mb{padding:9px 18px;font-size:14px;font-weight:700;color:#fff;background:#b33939;border:2px solid #f1c40f;border-radius:8px;cursor:pointer}
.mb:disabled{background:#57606f;border-color:#7f8fa6;color:#a4b0be;cursor:default}
.bb{position:absolute;bottom:10px;left:10px;padding:4px 10px;font-size:11px;background:#7f1d1d;color:#fff;border:1px solid #a4b0be;border-radius:4px;cursor:pointer}
.sb{position:absolute;bottom:10px;right:10px;padding:4px 9px;font-size:11px;background:#2f3640;color:#f1c40f;border:1px solid #f1c40f;border-radius:4px;cursor:pointer}
.box{background:rgba(0,0,0,.55);border:1px solid #d4af37;border-radius:8px;padding:12px;width:94%;margin:6px 0}
.sg{display:grid;grid-template-columns:repeat(3,1fr);gap:6px;width:96%;margin:8px 0}
.sc{background:#382b26;border:1px solid #a1887f;border-radius:6px;padding:7px 4px;font-size:12px}
.tb{width:96%;height:16px;background:#111;border:1px solid #d4af37;border-radius:8px;overflow:hidden;margin:6px 0}
.tf{height:100%;background:linear-gradient(90deg,#e67e22,#f1c40f);transition:width .3s}
.bs{width:100%;height:155px;background:radial-gradient(#4a352f,#1c1412);border:1px solid #8d6e63;border-radius:8px;display:flex;justify-content:space-around;align-items:center}
.ch{width:130px;padding:8px;border-radius:8px;background:rgba(0,0,0,.5);border:2px solid #fff}
.hb{width:100%;height:8px;background:#333;border-radius:4px;margin-top:4px;overflow:hidden}
.hi{height:100%;background:#2ecc71;transition:width .2s}
.cg{display:grid;grid-template-columns:repeat(2,1fr);gap:7px;width:100%;margin-top:8px}
.lgb{width:100%;height:50px;background:#111;border:1px solid #7f8fa6;border-radius:6px;padding:6px;box-sizing:border-box;font-size:13px;color:#ffeaa7;display:flex;align-items:center;justify-content:center}
@keyframes shk{0%,100%{transform:translateX(0)}25%{transform:translateX(-7px)}75%{transform:translateX(7px)}}
.hit{animation:shk .22s}
</style>
</head>
<body>
<div id="g">
  <div id="s0" class="s on">
    <div style="font-size:12px;color:#ff7979;letter-spacing:2px">乙巳の変・歴史討伐RPG</div>
    <div class="lg">蘇我バトル</div>
    <div style="font-size:13px;color:#f5cd79;margin-bottom:20px;line-height:1.5">中大兄皇子と中臣鎌足は、飛鳥から旅立ち<br>全30階建ての要塞「蘇我城」最上階の蘇我入鹿を目指す！</div>
    <button class="mb" onclick="jIdx=0;go(1);rnJ()">旅立ちへ</button>
    <button class="mb" id="b-ct" onclick="go(2)" style="display:none;margin-top:8px;background:#27ae60">続きから（<span id="c-fl">1</span>階）</button>
    <button class="sb snd" onclick="tgSnd()">🔊音ON</button>
  </div>
  <div id="s1" class="s">
    <div class="tg">飛鳥の道中 〜蘇我城への旅路〜</div>
    <div id="j-st" style="font-size:12px;color:#ffeaa7">旅程 1/3</div>
    <div class="box" style="min-height:130px;display:flex;flex-direction:column;justify-content:center">
      <div id="j-tt" style="font-size:18px;font-weight:700;color:#f1c40f;margin-bottom:8px"></div>
      <div id="j-tx" style="font-size:13px;line-height:1.6"></div>
    </div>
    <button class="mb" id="j-bt" onclick="nxJ()" style="margin-top:12px">先へ進む</button>
    <button class="sb snd" onclick="tgSnd()">🔊音ON</button>
  </div>
  <div id="s2" class="s">
    <div class="tg">🏯 蘇我城（三十重の天守）</div>
    <div class="kb">銭:<span id="gd">100</span>文 ／ Lv.<span id="lv">1</span></div>
    <div style="width:96%;display:flex;justify-content:space-between;font-size:12px;color:#f5cd79">
      <span>現在地: <b id="fl" style="font-size:14px;color:#fff">1階</b> / 30階</span>
      <span>10・20・30階に大ボス出現！</span>
    </div>
    <div class="tb"><div class="tf" id="tf" style="width:3%"></div></div>
    <div class="sg">
      <div class="sc"><b>❤️ 体力</b><br><span id="sh">120</span><br><button class="mb" id="uh" onclick="up('hp')" style="padding:4px 8px;font-size:11px;margin-top:4px">鍛錬(50文)</button></div>
      <div class="sc"><b>⚔️ 攻撃</b><br><span id="sa">25</span><br><button class="mb" id="ua" onclick="up('atk')" style="padding:4px 8px;font-size:11px;margin-top:4px">鍛錬(50文)</button></div>
      <div class="sc"><b>📜 防御</b><br><span id="sd">10</span><br><button class="mb" id="ud" onclick="up('def')" style="padding:4px 8px;font-size:11px;margin-top:4px">鍛錬(50文)</button></div>
    </div>
    <div class="box" style="padding:7px;font-size:12px">同行の志士：<b style="color:#70a1ff">中臣鎌足・佐伯子麻呂・葛城稚犬養網田・海犬養勝麻呂</b></div>
    <button class="mb" id="b-cl" onclick="ent()" style="margin-top:6px;font-size:15px;padding:10px 24px">⚔️ 1階へ攻め上がる</button>
    <button class="bb" onclick="rst()">最初から</button>
    <button class="sb snd" onclick="tgSnd()">🔊音ON</button>
  </div>
  <div id="s3" class="s">
    <div style="width:100%;display:flex;justify-content:space-between;font-size:13px;font-weight:700">
      <span style="color:#f1c40f" id="bf">蘇我城 1階</span>
      <span style="color:#ff7979" id="bbt"></span>
      <button class="snd" onclick="tgSnd()" style="background:#2f3640;color:#f1c40f;border:1px solid #f1c40f;border-radius:4px;font-size:11px;cursor:pointer">🔊音ON</button>
    </div>
    <div class="bs">
      <div class="ch" id="pb" style="border-color:#70a1ff">
        <div style="font-size:11px;color:#70a1ff">皇子＆鎌足</div>
        <div style="font-size:15px;font-weight:700">中大兄皇子</div>
        <div style="font-size:12px">HP: <span id="ph">120</span>/<span id="pm">120</span></div>
        <div class="hb"><div class="hi" id="pbr"></div></div>
        <div style="font-size:11px;color:#f1c40f;margin-top:3px">改新ゲージ: <span id="ps">0</span>%</div>
      </div>
      <div style="font-size:20px;font-weight:700;color:#ff6b81">VS</div>
      <div class="ch" id="eb" style="border-color:#ff4757">
        <div style="font-size:11px;color:#ff7979" id="er">刺客</div>
        <div style="font-size:15px;font-weight:700" id="en">門番兵</div>
        <div style="font-size:12px">HP: <span id="eh">80</span>/<span id="em">80</span></div>
        <div class="hb"><div class="hi" id="ebr" style="background:#ff4757"></div></div>
        <div style="font-size:11px;color:#dfe6e9;margin-top:3px">攻撃力: <span id="ea">15</span></div>
      </div>
    </div>
    <div class="lgb" id="blg">敵が現れた！コマンドを選べ！</div>
    <div class="cg" id="cmds">
      <button class="mb" onclick="act('atk')">⚔️ 斬撃（攻撃）</button>
      <button class="mb" onclick="act('def')" style="background:#2980b9">🛡️ 鎌足の策（防御＆反撃）</button>
      <button class="mb" onclick="act('heal')" style="background:#27ae60">🍵 秘薬（HP45%回復）</button>
      <button class="mb" id="b-ul" onclick="act('ult')" style="background:#8e44ad" disabled>🔥 奥義・大化の改新（100%）</button>
    </div>
    <div id="bend" style="display:none;margin-top:6px"><button class="mb" id="bnx" onclick="go(2)">次の階へ進む</button></div>
  </div>
</div>
<script>
const $=i=>document.getElementById(i),SK='soga_v1';
let ac,snd=1,btT,btM='';
function iAu(){if(!ac)ac=new(window.AudioContext||window.webkitAudioContext)();if(ac.state==='suspended')ac.resume()}
function tn(f,d,t='triangle',v=.15,sl=0,dl=0){
  if(!snd||!ac||!f)return;const n=ac.currentTime+dl,o=ac.createOscillator(),g=ac.createGain();
  o.type=t;o.frequency.setValueAtTime(f,n);if(sl)o.frequency.exponentialRampToValueAtTime(sl,n+d);
  g.gain.setValueAtTime(v,n);g.gain.exponentialRampToValueAtTime(.001,n+d);o.connect(g);g.connect(ac.destination);o.start(n);o.stop(n+d);
}
function sBgm(m){
  if(btM===m&&btT)return;btM=m;clearInterval(btT);btT=null;if(!m||!snd)return;
  let s=0,mh='330,0,392,440,494,0,440,392'.split(',').map(Number),mb='440,494,523,659,523,494,440,392,440,523,659,784,659,523,494,440'.split(',').map(Number);
  btT=setInterval(()=>{if(!snd||btM!==m)return;iAu();if(m==='h'){let i=s++%8;if(i%4===0)tn(110,.3,'sine',.2,55);if(mh.at(i))tn(mh.at(i),.25,'sine',.08)}else{let i=s++%16;if(i%2===0)tn(i%4?123.5:110,.14,'triangle',.16,65);if(mb.at(i))tn(mb.at(i),.15,'square',.06)}},m==='h'?420:180);
}
function tgSnd(){snd^=1;document.querySelectorAll('.snd').forEach(b=>b.textContent=snd?'🔊音ON':'🔇音OFF');if(!snd){clearInterval(btT);btT=null}else{let m=btM;btM='';sBgm(m)}}

const J=new Array(
  {t:'第一幕：法興寺の蹴鞠',d:'飛鳥の法興寺で行われた蹴鞠の会。中大兄皇子の脱げた靴を中臣鎌足が拾い上げたことから、討蘇我の密約が始まった！'},
  {t:'第二幕：同志の集結',d:'二人の志に呼応し、剛剣使いの佐伯子麻呂、葛城稚犬養網田、海犬養勝麻呂らが仲間として加わった！'},
  {t:'第三幕：蘇我城到達！',d:'甘樫丘にそびえる三十重の巨大要塞「蘇我城」に到達！10階・20階・30階の大ボスを討ち、最上階の蘇我入鹿を目指せ！'}
);
const ZK='蘇我の門番兵,甘樫の槍兵,物部の残党,東漢の弓兵,蘇我の鉄壁武者,大極殿の衛士'.split(',');
const BS=new Array(
  {fl:10,r:'【10階中ボス】蘇我の懐刀',n:'東漢直駒',hp:450,atk:34,rw:250},
  {fl:20,r:'【20階大ボス】蘇我本宗家大臣',n:'蘇我蝦夷',hp:1100,atk:62,rw:500},
  {fl:30,r:'【30階最終大ボス】飛鳥の覇王',n:'蘇我入鹿',hp:2200,atk:95,rw:1000}
);
let st={fl:1,lv:1,exp:0,gold:100,mhp:120,atk:25,def:10,cl:0},jIdx=0,bt={};
function sv(){try{localStorage.setItem(SK,JSON.stringify(st))}catch(e){}}
function ld(){try{const d=JSON.parse(localStorage.getItem(SK));if(d&&typeof d.fl==='number'){st=Object.assign(st,d);$('b-ct').style.display='inline-block';$('c-fl').textContent=st.fl}}catch(e){}}
function rst(){if(confirm('最初からやり直しますか？')){localStorage.removeItem(SK);st={fl:1,lv:1,exp:0,gold:100,mhp:120,atk:25,def:10,cl:0};go(0);$('b-ct').style.display='none'}}
function go(n){iAu();document.querySelectorAll('.s').forEach(e=>e.classList.remove('on'));$('s'+n).classList.add('on');if(n===2)syT();sBgm(n===0?'':n===3?'b':'h')}
function rnJ(){const j=J.at(jIdx);$('j-st').textContent='旅程 '+(jIdx+1)+'/3';$('j-tt').textContent=j.t;$('j-tx').textContent=j.d;$('j-bt').textContent=jIdx<2?'先へ進む':'蘇我城へ突入する！'}
function nxJ(){tn(523,.15,'triangle',.15,659);if(jIdx<2){jIdx++;rnJ()}else{sv();go(2)}}
function syT(){
$('gd').textContent=st.gold;$('lv').textContent=st.lv;$('fl').textContent=st.cl?'全30階制覇👑':st.fl+'階';
$('tf').style.width=Math.min(100,Math.round(st.fl/30100))+'%';$('sh').textContent=st.mhp;$('sa').textContent=st.atk;$('sd').textContent=st.def;
$('uh').disabled=$('ua').disabled=$('ud').disabled=st.gold<50;
const isB=st.fl===10||st.fl===20||st.fl===30;
$('b-cl').innerHTML=st.cl?'👑 30階（蘇我入鹿）に再挑戦':(isB?'🔥 【ボス戦】'+st.fl+'階へ攻め上がる':'⚔️ '+st.fl+'階へ攻め上がる');
}
function up(k){if(st.gold<50)return;st.gold-=50;if(k==='hp')st.mhp+=30;else if(k==='atk')st.atk+=7;else st.def+=4;tn(660,.15,'triangle',.18,880);sv();syT()}
function ent(){
go(3);$('bend').style.display='none';$('cmds').style.display='grid';
const b=BS.find(x=>x.fl===st.fl);
if(b){bt={ph:st.mhp,sp:0,eh:b.hp,em:b.hp,ea:b.atk,en:b.n,er:b.r,bs:1,rw:b.rw,ov:0};$('bbt').textContent='⚠️ ボス決戦！';tn(220,.4,'sawtooth',.2,110)}
else{const eh=70+st.fl28;bt={ph:st.mhp,sp:0,eh,em:eh,ea:12+Math.floor(st.fl2.4),en:ZK.at((st.fl-1)%6)+' Lv.'+st.fl,er:'蘇我の刺客('+st.fl+'階)',bs:0,rw:25+st.fl5,ov:0};$('bbt').textContent='';tn(440,.15,'triangle',.15,587)}
$('bf').textContent='蘇我城 '+st.fl+'階';$('er').textContent=bt.er;$('en').textContent=bt.en;$('ea').textContent=bt.ea;$('blg').textContent=bt.en+'が現れた！コマンドを選べ！';syB();
}
function syB(){
$('ph').textContent=Math.max(0,bt.ph);$('pm').textContent=st.mhp;$('pbr').style.width=Math.max(0,bt.ph/st.mhp100)+'%';$('ps').textContent=bt.sp;
$('eh').textContent=Math.max(0,bt.eh);$('em').textContent=bt.em;$('ebr').style.width=Math.max(0,bt.eh/bt.em100)+'%';$('b-ul').disabled=bt.sp<100;
}
function hit(i){const e=$(i);e.classList.remove('hit');void e.offsetWidth;e.classList.add('hit')}
function act(t){
if(bt.ov)return;iAu();let m='',dm=1;
if(t==='atk'){const d=Math.max(5,st.atk+Math.floor(Math.random()8)-2);bt.eh-=d;bt.sp=Math.min(100,bt.sp+35);tn(523,.12,'sawtooth',.18,220);hit('eb');m='中大兄皇子の斬撃！ '+d+' のダメージ！'}
else if(t==='def'){const c=Math.max(4,Math.floor(st.atk.65));bt.eh-=c;bt.sp=Math.min(100,bt.sp+45);dm=.3;tn(659,.15,'triangle',.16,880);hit('eb');m='鎌足の策！攻撃を軽減し '+c+' の反撃！'}
else if(t==='heal'){const r=Math.floor(st.mhp*.45);bt.ph=Math.min(st.mhp,bt.ph+r);bt.sp=Math.min(100,bt.sp+20);tn(587,.2,'sine',.18,880);m='仲間が秘薬を差し出した！HPが '+r+' 回復！'}
else{if(bt.sp<100)return;bt.sp=0;const d=Math.floor(st.atk2.8)+30;bt.eh-=d;tn(880,.35,'sawtooth',.22,1318);hit('eb');m='🔥 奥義「大化の改新」炸裂！！ '+d+' の特大ダメージ！！'}
if(bt.eh<=0){
bt.eh=0;bt.ov=1;syB();st.gold+=bt.rw;st.exp+=bt.bs?50:20;let lm='';
while(st.exp>=st.lv40){st.exp-=st.lv40;st.lv++;st.mhp+=20;st.atk+=5;st.def+=3;lm=' 🆙Lv.'+st.lv+'に上昇！'}
'523,659,784'.split(',').forEach((f,i)=>tn(+f,i===2?.4:.15,'triangle',.2,0,i.14));
if(st.fl===30){st.cl=1;sv();$('blg').innerHTML='🎉 蘇我入鹿を討伐！乙巳の変・大成功！！全30階制覇！';$('bnx').textContent='蘇我城の天守へ'}
else{st.fl++;sv();$('blg').textContent='勝利！'+bt.rw+'文を獲得！'+lm;$('bnx').textContent='次の階（'+st.fl+'階）へ進む'}
$('cmds').style.display='none';$('bend').style.display='flex';return;
}
const ed=Math.max(1,Math.floor((bt.ea-st.def*.5)*dm)+Math.floor(Math.random()*5)-2);bt.ph-=ed;
setTimeout(()=>{if(!bt.ov){tn(160,.18,'sawtooth',.16,80);hit('pb')}},160);m+=' ／ '+bt.en+'の攻撃！ '+ed+' のダメージ！';
if(bt.ph<=0){bt.ph=0;bt.ov=1;syB();tn(200,.5,'sawtooth',.18,90);$('blg').innerHTML='皇子たちは力尽きた…鍛錬して再挑戦しよう！';$('bnx').textContent='拠点へ戻る';$('cmds').style.display='none';$('bend').style.display='flex';return}
$('blg').textContent=m;syB();
}
ld();

