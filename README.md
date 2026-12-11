[Uploading 方块战区3D.html…]()
<!DOCTYPE html>
<html lang="zh-CN">
<head><meta property="og:title" content="方块战区3D"><meta property="og:image" content="https://lf3-static.bytednsdoc.com/obj/eden-cn/ylcylz_fsph_ryhs/ljhwZthlaukjlkulzlp/feisuda/avatar/6.svg"><link rel="icon" href="https://lf3-static.bytednsdoc.com/obj/eden-cn/ylcylz_fsph_ryhs/ljhwZthlaukjlkulzlp/feisuda/avatar/6.svg">
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no,viewport-fit=cover">
<title>方块战区 3D · 第一人称枪战</title>
<script>window.addEventListener('error',function(e){document.documentElement.setAttribute('data-err',(e.message||'')+' @'+e.lineno);});</script>
<style>
  *{margin:0;padding:0;box-sizing:border-box;-webkit-tap-highlight-color:transparent}
  html,body{width:100%;height:100%;overflow:hidden;background:#0b0e14;color:#fff;
    font-family:"Microsoft YaHei","PingFang SC",system-ui,-apple-system,sans-serif;user-select:none}
  #game{display:block;width:100%;height:100%;cursor:crosshair}

  /* ===== HUD ===== */
  #hud{position:fixed;inset:0;pointer-events:none;z-index:10}

  #crosshair{position:absolute;left:50%;top:50%;width:30px;height:30px;transform:translate(-50%,-50%)}
  #crosshair i{position:absolute;background:#fff;box-shadow:0 0 4px rgba(0,0,0,.95);transition:background .08s}
  #crosshair .t{left:14px;top:0;width:2px;height:9px}
  #crosshair .b{left:14px;bottom:0;width:2px;height:9px}
  #crosshair .l{top:14px;left:0;height:2px;width:9px}
  #crosshair .r{top:14px;right:0;height:2px;width:9px}
  #crosshair .dot{left:14px;top:14px;width:2px;height:2px;background:#ff3b3b}
  #crosshair.hit i{background:#ff3b3b}
  #crosshair.off{display:none}

  #topbar{position:absolute;top:16px;left:0;right:0;text-align:center;
    font-size:15px;letter-spacing:1px;text-shadow:0 2px 8px #000}
  #topbar .wave{font-size:24px;font-weight:800;letter-spacing:2px}
  #topbar .sub{opacity:.8;font-size:13px;margin-top:2px}

  #hpWrap{position:absolute;left:28px;bottom:28px;width:230px}
  #hpWrap .label{font-size:12px;letter-spacing:2px;opacity:.75;margin-bottom:6px}
  #hpBar{height:14px;border-radius:7px;background:rgba(0,0,0,.55);
    border:1px solid rgba(255,255,255,.18);overflow:hidden}
  #hpFill{height:100%;width:100%;border-radius:6px;
    background:linear-gradient(90deg,#3ddc84,#7cf0b0);transition:width .12s linear,background .3s}
  #hpNum{position:absolute;right:0;top:0;font-size:13px;font-weight:700}

  #ammoWrap{position:absolute;right:32px;bottom:26px;text-align:right;text-shadow:0 2px 8px #000}
  #wname{font-size:17px;font-weight:800;letter-spacing:2px;color:#7cf0b0;margin-bottom:2px}
  #ammoNum{font-size:44px;font-weight:900;line-height:1;font-variant-numeric:tabular-nums}
  #ammoNum small{font-size:19px;opacity:.55;font-weight:600}
  #ammoLabel{font-size:11px;letter-spacing:3px;opacity:.65;margin-top:4px}
  #reloadTip{font-size:13px;color:#ffcc4d;margin-top:6px;height:16px}

  #weaponBar{position:absolute;left:50%;bottom:26px;transform:translateX(-50%);
    display:flex;gap:6px;flex-wrap:wrap;justify-content:center;
    max-width:min(94vw,900px);text-shadow:0 2px 8px #000}
  #weaponBar div{padding:5px 10px;border-radius:8px;font-size:11.5px;letter-spacing:.3px;
    background:rgba(0,0,0,.42);border:1px solid rgba(255,255,255,.12);opacity:.5;transition:.15s}
  #weaponBar div.on{opacity:1;background:rgba(124,240,176,.16);
    border-color:rgba(124,240,176,.6);color:#b9ffd8;box-shadow:0 0 18px rgba(124,240,176,.25)}
  #weaponBar b{font-size:11px;opacity:.6;margin-right:4px}

  #hitmarker{position:absolute;left:50%;top:50%;width:26px;height:26px;
    transform:translate(-50%,-50%) rotate(45deg);opacity:0;transition:opacity .1s}
  #hitmarker i{position:absolute;background:#ff3b3b;box-shadow:0 0 6px #ff0000}
  #hitmarker .v{left:12px;top:0;width:2px;height:26px}
  #hitmarker .h{top:12px;left:0;height:2px;width:26px}
  #hitmarker.on{opacity:1}

  #dmgFlash{position:fixed;inset:0;pointer-events:none;z-index:11;opacity:0;
    background:radial-gradient(ellipse at center,rgba(255,0,0,0) 35%,rgba(190,0,0,.75) 100%);
    transition:opacity .22s}

  #muzzle{position:fixed;inset:0;pointer-events:none;z-index:9;opacity:0;
    background:radial-gradient(ellipse at 52% 62%,rgba(255,225,150,.30),rgba(255,200,80,0) 45%)}

  #lockTip{position:fixed;left:50%;top:12px;transform:translateX(-50%);z-index:12;
    padding:7px 16px;border-radius:999px;font-size:12.5px;letter-spacing:.5px;
    background:rgba(0,0,0,.62);border:1px solid rgba(255,255,255,.16);
    color:#ffe08a;opacity:0;transition:opacity .25s;pointer-events:none;white-space:nowrap}
  #lockTip.on{opacity:1}

  #clickLock{position:fixed;inset:0;z-index:11;display:none;align-items:center;justify-content:center;
    background:rgba(0,0,0,.22);cursor:pointer}
  #clickLock.on{display:flex}
  #clickLock span{padding:14px 26px;border-radius:999px;font-size:15px;letter-spacing:.5px;
    color:#fff;background:rgba(20,22,26,.86);border:1px solid rgba(120,200,255,.55);
    box-shadow:0 6px 26px rgba(0,0,0,.5);animation:pulseLock 1.4s ease-in-out infinite}
  @keyframes pulseLock{0%,100%{transform:scale(1);opacity:.92}50%{transform:scale(1.04);opacity:1}}

  
  #aiChip{position:fixed;right:14px;top:46px;z-index:12;pointer-events:none;
    font:11.5px/1.5 ui-monospace,"Cascadia Mono",Consolas,monospace;letter-spacing:.5px;
    padding:4px 10px;border-radius:7px;color:#ffd48a;
    background:rgba(0,0,0,.48);border:1px solid rgba(255,212,138,.35)}
  #aiChip b{color:#fff;font-weight:700;margin-right:6px;opacity:.85;font-size:10.5px}
  #btnEndRun{position:fixed;right:14px;top:86px;z-index:14;display:none;padding:6px 13px;border-radius:9px;
    font:600 12px/1.4 ui-monospace,"Cascadia Mono",Consolas,monospace;letter-spacing:1px;
    color:#ffd6d6;background:rgba(120,20,20,.5);border:1px solid rgba(255,120,120,.45);
    cursor:pointer;pointer-events:auto}
  #btnEndRun:hover{background:rgba(170,32,32,.72)}
  body.playing #btnEndRun{display:block}
  #perf{position:fixed;right:14px;top:14px;z-index:12;pointer-events:none;
    font:11.5px/1.5 ui-monospace,"Cascadia Mono",Consolas,monospace;letter-spacing:.5px;
    padding:4px 10px;border-radius:7px;color:#9fe6c4;
    background:rgba(0,0,0,.48);border:1px solid rgba(255,255,255,.12)}

  /* ===== 狙击镜 ===== */
  #scope{position:fixed;inset:0;z-index:8;pointer-events:none;display:none}
  #scope.on{display:block}
  #scope .mask{position:absolute;inset:0;
    background:radial-gradient(circle at 50% 50%,rgba(0,0,0,0) 27%,rgba(0,0,0,.55) 27.6%,rgba(0,0,0,.99) 30%)}
  #scope .ring{position:absolute;left:50%;top:50%;width:44vh;height:44vh;transform:translate(-50%,-50%);
    border-radius:50%;border:2px solid rgba(0,0,0,.75)}
  #scope .lx, #scope .ly{position:absolute;background:rgba(0,0,0,.85)}
  #scope .lx{left:50%;top:50%;width:44vh;height:1px;transform:translate(-50%,-50%)}
  #scope .ly{left:50%;top:50%;height:44vh;width:1px;transform:translate(-50%,-50%)}

  /* ===== 遮罩面板 ===== */
  .panel{position:fixed;inset:0;z-index:20;display:flex;align-items:center;justify-content:center;
    background:radial-gradient(ellipse at 50% 40%,rgba(18,26,40,.94),rgba(6,9,14,.98));backdrop-filter:blur(3px)}
  .panel.hidden{display:none}
  .card{width:min(600px,92vw);padding:38px 36px;border-radius:20px;text-align:center;
    background:linear-gradient(180deg,rgba(255,255,255,.075),rgba(255,255,255,.025));
    border:1px solid rgba(255,255,255,.12);box-shadow:0 30px 80px rgba(0,0,0,.6)}
  .card h1{font-size:34px;letter-spacing:2px;margin-bottom:6px;
    background:linear-gradient(90deg,#7cf0b0,#4aa8ff);-webkit-background-clip:text;background-clip:text;color:transparent}
  .card .tag{font-size:13px;opacity:.55;letter-spacing:3px;margin-bottom:22px}
  .keys{display:grid;grid-template-columns:1fr 1fr;gap:9px 16px;margin:0 0 14px;text-align:left}
  .keys span{font-size:13px;opacity:.85;line-height:1.6}
  .keys b{display:inline-block;min-width:54px;padding:2px 7px;margin-right:7px;border-radius:6px;
    background:rgba(255,255,255,.1);border:1px solid rgba(255,255,255,.14);
    font-size:11.5px;text-align:center;letter-spacing:.5px}
  .guns{display:flex;justify-content:center;gap:7px;flex-wrap:wrap;margin-bottom:22px}
  .guns em{font-style:normal;font-size:11.5px;padding:4px 10px;border-radius:999px;
    background:rgba(124,240,176,.1);border:1px solid rgba(124,240,176,.3);color:#a9f7cd;letter-spacing:.5px}
  .btn{display:inline-block;padding:14px 46px;border-radius:999px;cursor:pointer;
    font-size:16px;font-weight:700;letter-spacing:2px;color:#05221a;
    background:linear-gradient(135deg,#7cf0b0,#3ddc84);
    box-shadow:0 10px 30px rgba(61,220,132,.35);transition:transform .12s,box-shadow .12s}
  .btn:hover{transform:translateY(-2px);box-shadow:0 16px 36px rgba(61,220,132,.45)}
  .big{font-size:56px;font-weight:900;letter-spacing:1px;color:#7cf0b0;line-height:1.1}
  .stat{font-size:14px;opacity:.7;margin:10px 0 26px;letter-spacing:1px}
  .stat b{color:#fff;font-size:18px}

  /* ===== 首页 UI ===== */
  #menu{backdrop-filter:none;background:
    radial-gradient(1200px 620px at 16% 10%,rgba(124,240,176,.15),transparent 62%),
    radial-gradient(900px 520px at 84% 82%,rgba(74,168,255,.13),transparent 60%),
    linear-gradient(160deg,#0a0f16,#0b1119 55%,#070a0f)}
  #menu::before{content:"";position:absolute;inset:0;pointer-events:none;
    background-image:linear-gradient(rgba(255,255,255,.04) 1px,transparent 1px),
                     linear-gradient(90deg,rgba(255,255,255,.04) 1px,transparent 1px);
    background-size:48px 48px;
    -webkit-mask-image:radial-gradient(ellipse at 50% 45%,#000 28%,transparent 76%);
    mask-image:radial-gradient(ellipse at 50% 45%,#000 28%,transparent 76%)}
  .home{position:relative;z-index:1;width:min(1200px,94vw);display:grid;
    grid-template-columns:1.02fr .98fr;gap:52px;align-items:center}
  .home .kicker{font-size:11.5px;letter-spacing:5px;color:#7cf0b0;opacity:.9;font-weight:700}
  .home h1{font-size:clamp(40px,5.1vw,64px);line-height:1.04;letter-spacing:1px;font-weight:900;
    margin:14px 0 12px;
    background:linear-gradient(100deg,#fff 8%,#9ff5c9 46%,#4aa8ff 96%);
    -webkit-background-clip:text;background-clip:text;color:transparent}
  .home .lead{font-size:14px;color:rgba(255,255,255,.58);letter-spacing:.8px;
    line-height:1.8;margin-bottom:28px}
  .qrow{display:flex;align-items:center;gap:14px;margin-bottom:26px}
  .qrow .ql{font-size:11.5px;letter-spacing:2px;color:rgba(255,255,255,.42)}
  .qseg{display:inline-flex;flex-wrap:wrap;gap:4px;padding:4px;border-radius:12px;
    background:rgba(0,0,0,.42);border:1px solid rgba(255,255,255,.1)}
  .qseg button{all:unset;cursor:pointer;padding:7px 12px;border-radius:9px;
    font-size:12.5px;letter-spacing:.6px;color:rgba(255,255,255,.52);transition:.16s}
  .qseg button:hover{color:rgba(255,255,255,.85)}
  .qseg button.on{background:rgba(124,240,176,.16);color:#b9ffd8;
    box-shadow:inset 0 0 0 1px rgba(124,240,176,.5)}
  .home .btns{display:flex;align-items:center;gap:18px}
  .hintline{font-size:11.5px;color:rgba(255,255,255,.34);letter-spacing:.4px;margin-top:18px}
  .hintline b{color:rgba(255,255,255,.66);font-weight:700}
  .home-right{display:grid;grid-template-columns:1fr 1fr;gap:8px}
  .wcard{padding:11px 14px;border-radius:12px;
    background:linear-gradient(180deg,rgba(255,255,255,.065),rgba(255,255,255,.018));
    border:1px solid rgba(255,255,255,.085);
    transition:transform .18s,border-color .18s,background .18s}
  .wcard:hover{transform:translateY(-3px);border-color:rgba(124,240,176,.42);
    background:linear-gradient(180deg,rgba(124,240,176,.09),rgba(255,255,255,.02))}
  .wcard .wn{font-size:14px;font-weight:800;letter-spacing:1px}
  .wcard .wt{font-size:10px;opacity:.42;margin-top:3px;letter-spacing:1.2px}
  @media (max-width:880px){
    .home{grid-template-columns:1fr;gap:24px;text-align:center}
    .qrow,.home .btns{justify-content:center}
    .home-right{display:none}
  }

  #perf::before{content:"";display:inline-block;width:6px;height:6px;border-radius:50%;
    background:#3ddc84;margin-right:7px;vertical-align:1px;box-shadow:0 0 8px #3ddc84}
  #perf.low::before{background:#ff5a4d;box-shadow:0 0 8px #ff5a4d}
  #perf.low{color:#ffb3aa}

  /* ================= 大厅 ================= */
  .lobby{position:relative;z-index:1;width:min(1180px,95vw);height:min(740px,90vh);
    display:flex;flex-direction:column;gap:12px}

  .lb-top{display:flex;align-items:center;justify-content:space-between;
    padding:9px 14px;border-radius:15px;flex:none;
    background:rgba(255,255,255,.035);border:1px solid rgba(255,255,255,.075)}
  .lb-brand{display:flex;align-items:center;gap:11px}
  .lb-logo{width:35px;height:35px;border-radius:11px;display:grid;place-items:center;
    font-size:12.5px;font-weight:900;letter-spacing:.5px;color:#04241a;
    background:linear-gradient(135deg,#7cf0b0,#3ddc84);
    box-shadow:0 6px 20px rgba(61,220,132,.32)}
  .lb-name{font-size:14.5px;font-weight:800;letter-spacing:1.6px}
  .lb-sub{font-size:9px;letter-spacing:2.8px;color:rgba(255,255,255,.32);margin-top:2px}
  .lb-user{display:flex;align-items:center;gap:8px}
  .chip{display:inline-flex;align-items:center;gap:6px;padding:6px 12px;border-radius:999px;
    font-size:11.5px;letter-spacing:.4px;background:rgba(0,0,0,.4);
    border:1px solid rgba(255,255,255,.1);color:rgba(255,255,255,.72)}
  .chip b{color:#ffd166;font-weight:800;font-variant-numeric:tabular-nums}
  .chip.tier{border-color:rgba(124,240,176,.3);color:#a9f7cd}
  .chip.tier.vip{border-color:rgba(255,209,102,.48);color:#ffd166;background:rgba(255,209,102,.08)}
  .chip.tier.svip{border-color:rgba(255,120,220,.5);color:#ff9be0;background:rgba(255,120,220,.09)}
  .avatar{width:33px;height:33px;border-radius:50%;display:grid;place-items:center;
    font-size:15px;background:linear-gradient(135deg,#2b3d55,#1a2432);
    border:1px solid rgba(255,255,255,.14)}

  .lb-body{flex:1;min-height:0;display:grid;grid-template-columns:200px 1fr;gap:12px}
  .lb-nav{display:flex;flex-direction:column;gap:5px;padding:9px;border-radius:15px;
    background:rgba(255,255,255,.028);border:1px solid rgba(255,255,255,.06);min-height:0}
  .nv{all:unset;cursor:pointer;display:flex;align-items:center;gap:10px;
    padding:11px 12px;border-radius:11px;font-size:13px;letter-spacing:.9px;
    color:rgba(255,255,255,.6);transition:.16s;position:relative;flex:none}
  .nv i{font-style:normal;font-size:13px;width:17px;text-align:center;opacity:.85}
  .nv:hover{background:rgba(255,255,255,.05);color:#fff}
  .nv.on{background:linear-gradient(90deg,rgba(124,240,176,.16),rgba(124,240,176,.025));
    color:#d6ffee;box-shadow:inset 0 0 0 1px rgba(124,240,176,.26)}
  .nv.on::before{content:"";position:absolute;left:0;top:24%;width:3px;height:52%;
    border-radius:0 3px 3px 0;background:#7cf0b0;box-shadow:0 0 10px #3ddc84}
  .nv-foot{margin-top:auto;font-size:9.5px;letter-spacing:1px;
    color:rgba(255,255,255,.2);text-align:center;padding:6px 0 2px}

  .lb-main{position:relative;min-height:0;border-radius:15px;overflow:hidden;
    background:linear-gradient(180deg,rgba(255,255,255,.042),rgba(255,255,255,.01));
    border:1px solid rgba(255,255,255,.07)}
  .view{position:absolute;inset:0;padding:24px 26px;overflow:auto;display:none}
  .view.on{display:block}
  #v-play.on{display:flex;flex-direction:column;justify-content:center}
  .view::-webkit-scrollbar{width:6px}
  .view::-webkit-scrollbar-thumb{background:rgba(255,255,255,.14);border-radius:3px}

  .vp-kicker{font-size:10px;letter-spacing:4.2px;color:#7cf0b0;font-weight:700}
  .vp-title{font-size:clamp(28px,3.2vw,42px);font-weight:900;letter-spacing:1px;
    line-height:1.08;margin:7px 0 9px;
    background:linear-gradient(100deg,#fff 8%,#9ff5c9 52%,#4aa8ff 100%);
    -webkit-background-clip:text;background-clip:text;color:transparent}
  .vp-lead{font-size:12.5px;line-height:1.85;color:rgba(255,255,255,.52);letter-spacing:.4px}
  .vp-lead b{color:rgba(255,255,255,.82);font-weight:700}

  .rowline{display:flex;align-items:center;gap:10px;margin-top:16px;flex-wrap:wrap}
  .rowline .ql{font-size:10.5px;letter-spacing:2px;color:rgba(255,255,255,.36)}
  .btn2{all:unset;cursor:pointer;padding:12px 34px;border-radius:999px;
    font-size:14.5px;font-weight:800;letter-spacing:2.5px;color:#04241a;
    background:linear-gradient(135deg,#7cf0b0,#3ddc84);
    box-shadow:0 10px 28px rgba(61,220,132,.32);transition:.14s;display:inline-block}
  .btn2:hover{transform:translateY(-2px);box-shadow:0 15px 34px rgba(61,220,132,.44)}
  .btn3{all:unset;cursor:pointer;padding:11px 24px;border-radius:999px;font-size:12.5px;
    letter-spacing:1.5px;color:rgba(255,255,255,.82);
    background:rgba(255,255,255,.06);border:1px solid rgba(255,255,255,.14);transition:.14s;
    display:inline-block}
  .btn3:hover{background:rgba(255,255,255,.1);border-color:rgba(255,255,255,.24)}
  .btn-gold{all:unset;cursor:pointer;padding:12px 30px;border-radius:999px;font-size:13.5px;
    font-weight:800;letter-spacing:2px;color:#2a1a00;
    background:linear-gradient(135deg,#ffe08a,#f5b942);
    box-shadow:0 10px 26px rgba(245,185,66,.32);transition:.14s;display:inline-block}
  .btn-gold:hover{transform:translateY(-2px)}

  .wgrid{display:grid;grid-template-columns:repeat(5,minmax(0,1fr));gap:6px;margin-top:18px}
  .wcard2{padding:8px 10px;border-radius:10px;
    background:linear-gradient(180deg,rgba(255,255,255,.06),rgba(255,255,255,.014));
    border:1px solid rgba(255,255,255,.075);transition:.16s}
  .wcard2:hover{border-color:rgba(124,240,176,.36);background:rgba(124,240,176,.07)}
  .wcard2 .n2{font-size:12px;font-weight:800;letter-spacing:.6px;display:block}
  .wcard2 .t2{font-size:9px;opacity:.4;margin-top:2px;letter-spacing:1px;display:block}

  .hintline2{font-size:10.5px;color:rgba(255,255,255,.3);letter-spacing:.4px;margin-top:14px}
  .hintline2 b{color:rgba(255,255,255,.62);font-weight:700}

  /* Boss 视图 */
  .boss-wrap{display:grid;grid-template-columns:1.1fr .9fr;gap:18px;margin-top:16px}
  .boss-hero{padding:20px;border-radius:14px;position:relative;overflow:hidden;
    background:radial-gradient(120% 130% at 20% 0%,rgba(255,90,90,.16),transparent 62%),
               rgba(255,255,255,.03);border:1px solid rgba(255,120,120,.2)}
  .boss-hero .bt1{font-size:10px;letter-spacing:4px;color:#ff9b8a;font-weight:700}
  .boss-hero h3{font-size:24px;font-weight:900;letter-spacing:1.5px;margin:6px 0 8px;
    color:#ffd7cf}
  .boss-hero p{font-size:12px;line-height:1.8;color:rgba(255,255,255,.52)}
  .boss-face{position:absolute;right:-14px;bottom:-24px;font-size:96px;opacity:.16;
    filter:blur(.4px)}
  .boss-stat{display:grid;grid-template-columns:1fr 1fr;gap:8px;margin-top:14px}
  .boss-stat div{padding:9px 12px;border-radius:10px;background:rgba(0,0,0,.3);
    border:1px solid rgba(255,255,255,.07)}
  .boss-stat span{display:block;font-size:9.5px;letter-spacing:1.6px;
    color:rgba(255,255,255,.34)}
  .boss-stat b{font-size:15px;font-weight:800;color:#ffd166}

  /* 个人信息 */
  .pf-top{display:flex;align-items:center;gap:16px;margin-top:14px}
  .pf-avatar{width:66px;height:66px;border-radius:20px;display:grid;place-items:center;
    font-size:30px;background:linear-gradient(135deg,#2b3d55,#18202c);
    border:1px solid rgba(255,255,255,.14);cursor:pointer;transition:.15s}
  .pf-avatar:hover{border-color:rgba(124,240,176,.5)}
  .pf-emoji{display:flex;gap:6px;margin-top:10px;flex-wrap:wrap}
  .pf-emoji button{all:unset;cursor:pointer;width:30px;height:30px;border-radius:9px;
    display:grid;place-items:center;font-size:15px;background:rgba(255,255,255,.05);
    border:1px solid rgba(255,255,255,.08);transition:.14s}
  .pf-emoji button:hover{background:rgba(124,240,176,.14)}
  .field{margin-top:14px}
  .field label{display:block;font-size:10.5px;letter-spacing:1.8px;
    color:rgba(255,255,255,.36);margin-bottom:7px}
  .field input{width:100%;max-width:300px;padding:10px 13px;border-radius:10px;
    font-size:13px;color:#fff;background:rgba(0,0,0,.34);
    border:1px solid rgba(255,255,255,.12);outline:none;font-family:inherit}
  .field input:focus{border-color:rgba(124,240,176,.5)}
  .statgrid{display:grid;grid-template-columns:repeat(4,1fr);gap:8px;margin-top:16px}
  .statgrid div{padding:12px;border-radius:11px;background:rgba(255,255,255,.035);
    border:1px solid rgba(255,255,255,.07);text-align:center}
  .statgrid span{display:block;font-size:9.5px;letter-spacing:1.4px;
    color:rgba(255,255,255,.34);margin-bottom:4px}
  .statgrid b{font-size:19px;font-weight:800;color:#b9ffd8}

  /* 设置 */
  .set-row{display:flex;align-items:center;justify-content:space-between;gap:18px;
    padding:13px 4px;border-bottom:1px solid rgba(255,255,255,.055)}
  .set-row:last-child{border-bottom:0}
  .set-row .sl{font-size:12.5px;letter-spacing:1px;color:rgba(255,255,255,.78)}
  .set-row .sd{font-size:10px;color:rgba(255,255,255,.3);margin-top:3px;letter-spacing:.4px}
  .set-row input[type=range]{width:170px;accent-color:#3ddc84;cursor:pointer}
  .val{font-size:11.5px;color:#7cf0b0;font-variant-numeric:tabular-nums;min-width:44px;
    text-align:right;display:inline-block}

  /* 会员 */
  .tiers{display:grid;grid-template-columns:repeat(3,1fr);gap:10px;margin-top:16px}
  .tier{padding:16px;border-radius:14px;background:rgba(255,255,255,.032);
    border:1px solid rgba(255,255,255,.08);position:relative;transition:.16s}
  .tier.vip{border-color:rgba(255,209,102,.32);background:rgba(255,209,102,.05)}
  .tier.svip{border-color:rgba(255,120,220,.3);
    background:radial-gradient(120% 120% at 50% 0%,rgba(255,120,220,.11),transparent 60%),rgba(255,255,255,.03)}
  .tier .tt{font-size:14px;font-weight:900;letter-spacing:1.6px}
  .tier .tp{font-size:10.5px;letter-spacing:1px;color:rgba(255,255,255,.35);margin:5px 0 12px}
  .tier ul{list-style:none;display:flex;flex-direction:column;gap:6px;margin-bottom:14px}
  .tier li{font-size:11.5px;color:rgba(255,255,255,.62);letter-spacing:.4px;
    padding-left:15px;position:relative}
  .tier li::before{content:"✓";position:absolute;left:0;color:#3ddc84;font-size:11px}
  .tier .own{display:inline-block;font-size:10px;letter-spacing:1.5px;padding:5px 12px;
    border-radius:999px;background:rgba(61,220,132,.16);color:#a9f7cd;
    border:1px solid rgba(61,220,132,.35)}
  .tier .buy{all:unset;cursor:pointer;font-size:11px;letter-spacing:1.2px;padding:7px 14px;
    border-radius:999px;background:rgba(255,255,255,.08);
    border:1px solid rgba(255,255,255,.14);color:#fff;transition:.14s;display:inline-block}
  .tier .buy:hover{background:rgba(255,255,255,.14)}
  .tier .buy.no{opacity:.42;cursor:not-allowed}

  /* Boss 血条 */
  #bossBar{position:fixed;left:50%;top:74px;transform:translateX(-50%);z-index:11;
    width:min(520px,70vw);display:none;pointer-events:none}
  #bossBar.on{display:block}
  #bossBar .bn{font-size:11.5px;letter-spacing:3px;color:#ffb3aa;text-align:center;
    margin-bottom:5px;text-shadow:0 2px 8px #000}
  #bossBar .bt{height:10px;border-radius:5px;background:rgba(0,0,0,.6);
    border:1px solid rgba(255,255,255,.18);overflow:hidden}
  #bossBar .bf{height:100%;width:100%;border-radius:4px;
    background:linear-gradient(90deg,#ff4d4d,#ff9a6b);transition:width .1s linear}

  /* ===== 排行榜 ===== */
  .rank-tabs{display:flex;gap:6px;margin-top:16px}
  .rt{all:unset;cursor:pointer;padding:7px 16px;border-radius:9px;font-size:11.5px;
    letter-spacing:1px;color:rgba(255,255,255,.5);background:rgba(255,255,255,.05);
    border:1px solid rgba(255,255,255,.08);transition:.14s}
  .rt:hover{color:#fff}
  .rt.on{background:rgba(124,240,176,.15);color:#b9ffd8;border-color:rgba(124,240,176,.4)}
  .rank-list{margin-top:12px;display:flex;flex-direction:column;gap:5px}
  .rk{display:flex;align-items:center;gap:11px;padding:9px 12px;border-radius:10px;
    background:rgba(255,255,255,.03);border:1px solid rgba(255,255,255,.06)}
  .rk .no{width:26px;font-size:12px;font-weight:800;color:rgba(255,255,255,.4);text-align:center}
  .rk.top1{border-color:rgba(255,209,102,.45);background:rgba(255,209,102,.07)}
  .rk.top2{border-color:rgba(200,210,230,.32)}
  .rk.top3{border-color:rgba(214,150,90,.32)}
  .rk .nm{flex:1;font-size:12.5px;letter-spacing:.5px}
  .rk .sc{font-size:13px;font-weight:800;color:#b9ffd8;font-variant-numeric:tabular-nums}
  .rk .dt{font-size:9.5px;color:rgba(255,255,255,.28);width:80px;text-align:right}
  .rk-empty{padding:26px;text-align:center;font-size:12px;color:rgba(255,255,255,.28)}

  /* ===== 房间 ===== */
  .room-acts{display:flex;align-items:center;gap:10px;flex-wrap:wrap;margin-top:16px}
  .joinrow{display:flex;gap:8px}
  .joinrow input{padding:10px 13px;border-radius:10px;font-size:12.5px;color:#fff;width:132px;
    background:rgba(0,0,0,.34);border:1px solid rgba(255,255,255,.12);outline:none;
    font-family:inherit;letter-spacing:4px;text-transform:uppercase}
  .joinrow input:focus{border-color:rgba(124,240,176,.5)}
  .room-head{display:flex;align-items:center;justify-content:space-between;margin-top:16px;
    padding:11px 14px;border-radius:12px;background:rgba(124,240,176,.07);
    border:1px solid rgba(124,240,176,.22)}
  .rh-code{font-size:22px;font-weight:900;letter-spacing:6px;color:#b9ffd8}
  .rh-sub{font-size:9.5px;letter-spacing:1.4px;color:rgba(255,255,255,.34);margin-top:2px}
  .room-body{display:grid;grid-template-columns:176px 1fr;gap:10px;margin-top:10px;height:296px}
  .room-members{padding:12px;border-radius:12px;background:rgba(255,255,255,.03);
    border:1px solid rgba(255,255,255,.07);overflow:auto}
  .rm-title{font-size:10px;letter-spacing:1.6px;color:rgba(255,255,255,.4);margin-bottom:9px}
  .mb{display:flex;align-items:center;gap:7px;font-size:12px;padding:5px 0;
    color:rgba(255,255,255,.6)}
  .mb .dot{width:6px;height:6px;border-radius:50%;background:#3ddc84;box-shadow:0 0 7px #3ddc84}
  .mb.me{color:#b9ffd8;font-weight:700}
  .room-chat{display:flex;flex-direction:column;border-radius:12px;overflow:hidden;
    background:rgba(0,0,0,.24);border:1px solid rgba(255,255,255,.07);min-height:0}
  .chat-log{flex:1;overflow:auto;padding:10px 12px;display:flex;flex-direction:column;gap:5px}
  .chat-log div{font-size:12px;line-height:1.6;color:rgba(255,255,255,.78);word-break:break-all}
  .chat-log b{color:#7cf0b0;font-weight:700}
  .chat-log .sys{font-size:10.5px;color:rgba(255,255,255,.3)}
  .chat-send{display:flex;gap:7px;padding:8px;border-top:1px solid rgba(255,255,255,.07)}
  .chat-send input{flex:1;padding:9px 12px;border-radius:9px;font-size:12px;color:#fff;
    background:rgba(0,0,0,.3);border:1px solid rgba(255,255,255,.1);outline:none;font-family:inherit}
  .chat-send input:focus{border-color:rgba(124,240,176,.45)}
  .chat-warn{font-size:10.5px;color:#ffb3aa;padding:4px;min-height:15px;letter-spacing:.3px}

  /* ===== 装备 ===== */
  .gear-sec{margin-top:18px}
  .gs-title{font-size:11px;letter-spacing:2.5px;color:rgba(255,255,255,.55);margin-bottom:9px}
  .gs-sub{font-size:9.5px;color:rgba(255,255,255,.26);letter-spacing:.4px;margin-left:8px}
  .armor-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:7px}
  .ar{padding:10px 12px;border-radius:11px;background:rgba(255,255,255,.03);
    border:1px solid rgba(255,255,255,.07);cursor:pointer;transition:.15s}
  .ar:hover{background:rgba(255,255,255,.06)}
  .ar.own{border-color:rgba(124,240,176,.28);background:rgba(124,240,176,.05)}
  .ar.cur{box-shadow:inset 0 0 0 1px #7cf0b0;background:rgba(124,240,176,.1)}
  .ar .an{font-size:12.5px;font-weight:800;letter-spacing:.8px}
  .ar .ad{font-size:9.5px;color:rgba(255,255,255,.34);margin-top:3px}
  .ar .ap{font-size:9.5px;color:#ffd166;margin-top:4px}
  .ar.own .ap{color:#a9f7cd}
  .skin-grid{display:grid;grid-template-columns:repeat(5,1fr);gap:7px}
  .sk{padding:9px 8px;border-radius:11px;background:rgba(255,255,255,.03);
    border:1px solid rgba(255,255,255,.07);cursor:pointer;text-align:center;transition:.15s}
  .sk:hover{background:rgba(255,255,255,.06)}
  .sk.cur{box-shadow:inset 0 0 0 1px #7cf0b0;background:rgba(124,240,176,.08)}
  .sk .sw{height:32px;border-radius:7px;margin-bottom:6px;border:1px solid rgba(255,255,255,.1)}
  .sk .sn{font-size:10.5px;letter-spacing:.5px;color:rgba(255,255,255,.8)}
  .sk .sp{font-size:9px;color:#ffd166;margin-top:2px}
  .sign-row{display:flex;align-items:center;justify-content:space-between;gap:16px;
    padding:14px 16px;border-radius:12px;background:rgba(255,209,102,.06);
    border:1px solid rgba(255,209,102,.2)}
  .sign-day{font-size:13.5px;font-weight:700;color:#ffd166;letter-spacing:.5px}
  .sign-sub{font-size:10.5px;color:rgba(255,255,255,.35);margin-top:4px;letter-spacing:.3px}

  /* 战利品 */
  .loot-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:8px}
  .lt{padding:11px 12px;border-radius:11px;background:rgba(255,255,255,.035);
    border:1px solid rgba(255,255,255,.07);text-align:center}
  .lt .ln{font-size:12px;letter-spacing:1px;color:rgba(255,255,255,.72)}
  .lt .lc{font-size:18px;font-weight:900;color:#b9ffd8;margin:3px 0}
  .lt .lp{font-size:9px;color:rgba(255,255,255,.28);letter-spacing:.3px}
  .loot-foot{display:flex;align-items:center;justify-content:space-between;margin-top:9px;
    font-size:11px;color:rgba(255,255,255,.42)}

  /* 过关横幅 */
  #clearBanner{position:fixed;left:50%;top:38%;transform:translate(-50%,-50%) scale(.9);
    z-index:14;pointer-events:none;text-align:center;
    padding:20px 46px;border-radius:18px;
    background:linear-gradient(180deg,rgba(8,20,16,.86),rgba(6,12,10,.9));
    border:1px solid rgba(124,240,176,.42);
    box-shadow:0 22px 60px rgba(0,0,0,.55),0 0 42px rgba(61,220,132,.18);
    opacity:0;transition:opacity .25s,transform .25s}
  #clearBanner.on{opacity:1;transform:translate(-50%,-50%) scale(1)}
  #clearBanner em{display:block;font-style:normal;font-size:12px;letter-spacing:6px;
    color:#7cf0b0;opacity:.9;margin-bottom:6px}
  #clearBanner b{font-size:30px;font-weight:900;letter-spacing:2px;
    background:linear-gradient(100deg,#fff,#9ff5c9,#4aa8ff);
    -webkit-background-clip:text;background-clip:text;color:transparent}

  @media (max-width:900px){
    .lb-body{grid-template-columns:1fr}
    .lb-nav{flex-direction:row;overflow-x:auto;padding:7px}
    .nv span{display:none}
    .nv-foot{display:none}
    .wgrid{grid-template-columns:repeat(3,1fr)}
    .boss-wrap,.tiers{grid-template-columns:1fr}
    .statgrid{grid-template-columns:repeat(2,1fr)}
  }
  /* ===== 大厅提示条 / 地图工坊 ===== */
  #lbToast{position:fixed;left:50%;bottom:64px;transform:translateX(-50%) translateY(10px);
    z-index:60;pointer-events:none;padding:9px 20px;border-radius:999px;
    font-size:13px;color:#ffe08a;background:rgba(0,0,0,.8);
    border:1px solid rgba(255,224,138,.3);opacity:0;transition:.22s}
  #lbToast.on{opacity:1;transform:translateX(-50%) translateY(0)}
  .cm-item{display:flex;align-items:center;gap:8px;padding:8px 10px;border-radius:9px;
    background:rgba(255,255,255,.045);margin-bottom:6px;font-size:12px}
  .cm-item b{flex:1;font-size:12.5px;font-weight:700}
  .cm-item span{font-size:10.5px;color:rgba(255,255,255,.35)}
  #mapModal input,#mapModal textarea{width:100%;box-sizing:border-box;margin-top:8px;
    background:rgba(255,255,255,.05);border:1px solid rgba(255,255,255,.12);border-radius:9px;
    color:#fff;padding:9px 11px;font-size:12.5px;outline:none;
    font-family:ui-monospace,Consolas,monospace}
  #mapModal textarea{resize:vertical;line-height:1.6}

#mapCard{width:min(1020px,96vw);max-width:1020px;padding:16px 16px 14px;max-height:94vh;overflow:auto}
  .edhead{display:flex;align-items:center;gap:9px;flex-wrap:wrap}
  .edhead h1{font-size:19px;margin:0;letter-spacing:.5px}
  .edhead .tag{margin:0;font-size:9.5px;padding:3px 8px}
  .edstat{margin-left:auto;font-size:11px;color:rgba(124,240,176,.75);font-family:ui-monospace,Consolas,monospace}
  #edTools{display:flex;align-items:center;gap:5px;flex-wrap:wrap;margin-top:10px}
  #edTools .btn3{padding:5px 10px;font-size:11px}
  #edTools .btn3.on{background:#7cf0b0;color:#08130d;border-color:#7cf0b0}
  #edTools i{font-style:normal;font-size:10px;color:rgba(255,255,255,.32);margin:0 2px 0 7px}
  #edWrap{position:relative;margin-top:9px;border-radius:12px;overflow:hidden;
    border:1px solid rgba(255,255,255,.11);background:#0b1118;
    height:min(54vh,460px);min-height:250px}
  #edCanvas{display:block;width:100%;height:100%;touch-action:none;cursor:crosshair}
  #edHint{position:absolute;left:10px;bottom:8px;right:120px;font-size:10.5px;line-height:1.5;
    color:rgba(255,255,255,.42);pointer-events:none;text-shadow:0 1px 3px #000}
  #edViews{position:absolute;right:8px;top:8px;display:flex;gap:4px;flex-wrap:wrap;justify-content:flex-end}
  #edViews .btn3{padding:4px 9px;font-size:10.5px;background:rgba(10,18,26,.8);border-color:rgba(255,255,255,.16)}
  #edViews .btn3.on{background:#7cf0b0;color:#08130d;border-color:#7cf0b0}
  #edAxis{position:absolute;left:10px;top:9px;font-size:10.5px;color:rgba(124,240,176,.7);
    pointer-events:none;text-shadow:0 1px 3px #000}
  #edBar2{display:flex;align-items:center;gap:5px;flex-wrap:wrap;margin-top:9px}
  #edBar2 .btn3{padding:5px 10px;font-size:11px}
  #edBar2 .btn3.on{background:#7cf0b0;color:#08130d;border-color:#7cf0b0}
  #edBar2 span{font-size:10.5px;color:rgba(255,255,255,.32);margin-left:auto}

  /* ===== 手机版：窄屏大厅与按钮 ===== */
  @media (max-width:760px){
    .lobby{width:100vw;height:100vh;height:100dvh;max-height:none;padding:6px;gap:7px}
    .lb-top{padding:7px 9px;gap:6px;flex-wrap:wrap}
    .lb-logo{width:30px;height:30px;font-size:11px}
    .lb-name{font-size:12.5px;letter-spacing:1px}
    .lb-sub{font-size:8px;letter-spacing:1.6px}
    .lb-user{gap:4px;flex-wrap:wrap}
    .chip{padding:4px 8px;font-size:10px}
    .avatar{width:26px;height:26px;font-size:12px}
    .lb-body{gap:6px;grid-template-rows:auto 1fr;align-content:start}
    .lb-nav{padding:4px;gap:2px;flex:0 0 auto;align-items:center;height:42px;overflow-y:hidden}
    .nv{padding:7px 8px;font-size:11px;align-self:center}
    .nv i{width:auto;font-size:12px}
    .lb-main{border-radius:11px}
    .view{padding:12px 12px}
    #v-play.on{justify-content:flex-start}
    .vp-title{font-size:24px;margin:4px 0 6px}
    .vp-kicker{font-size:9px;letter-spacing:2.4px}
    .vp-lead{font-size:11.5px;line-height:1.55}
    .home{gap:14px}
    .wgrid{grid-template-columns:repeat(2,1fr)}
    .btns{flex-wrap:wrap;gap:7px}
    .set-row{flex-direction:column;align-items:flex-start;gap:7px}
    .qseg{flex-wrap:wrap}
    .qseg button{padding:5px 9px;font-size:10.5px}
    .statgrid{grid-template-columns:repeat(2,1fr)}
  }


  /* ===== 联机匹配 / 自制地图 ===== */
  .mp-modes{display:grid;grid-template-columns:1fr 1fr;gap:9px;margin-top:14px}
  .mp-mode{padding:12px 14px;border-radius:12px;cursor:pointer;background:rgba(255,255,255,.04);
    border:1px solid rgba(255,255,255,.09);transition:.15s}
  .mp-mode:hover{background:rgba(255,255,255,.07)}
  .mp-mode.on{border-color:#7cf0b0;background:rgba(124,240,176,.1);box-shadow:inset 0 0 0 1px rgba(124,240,176,.5)}
  .mp-mode b{display:block;font-size:14px;color:#eafff4}
  .mp-mode span{display:block;font-size:10.5px;color:rgba(255,255,255,.42);margin-top:4px}
  .mp-bar{display:flex;align-items:center;gap:10px;flex-wrap:wrap;margin-top:14px}
  .mp-note{font-size:10.5px;color:rgba(255,255,255,.42)}
  .mp-rooms{display:grid;grid-template-columns:1fr 1fr;gap:8px;margin-top:12px}
  .mp-room{display:flex;align-items:center;gap:10px;padding:10px 12px;border-radius:12px;
    background:rgba(255,255,255,.035);border:1px solid rgba(255,255,255,.08)}
  .mp-room .mp-rn{flex:1;min-width:0}
  .mp-room .mp-rn b{display:block;font-size:12.5px;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
  .mp-room .mp-rn span{display:block;font-size:10px;color:rgba(255,255,255,.4);margin-top:3px}
  .mp-pill{font-size:10px;padding:2px 7px;border-radius:999px;background:rgba(124,240,176,.14);color:#9fe6c4}
  .mp-pill.full{background:rgba(255,120,120,.16);color:#ffb3b3}
  .mp-ping{font:10.5px/1 ui-monospace,Consolas,monospace;color:#9fe6c4}
  .mp-lobby{margin-top:14px;padding:14px;border-radius:14px;background:rgba(0,0,0,.3);
    border:1px solid rgba(124,240,176,.25)}
  .mp-lobby.hidden{display:none}
  .mp-lb-top{display:flex;align-items:center;justify-content:space-between;gap:10px}
  .mp-lb-top b{font-size:15px}
  .mp-lb-top span{display:block;font-size:10.5px;color:rgba(255,255,255,.42);margin-top:3px}
  .mp-cd{font:900 34px/1 ui-monospace,Consolas,monospace;color:#7cf0b0;text-shadow:0 0 18px rgba(124,240,176,.5)}
  .mp-teams{display:grid;grid-template-columns:1fr 1fr;gap:10px;margin-top:12px}
  .mp-team{padding:10px;border-radius:11px;background:rgba(255,255,255,.035);border:1px solid rgba(255,255,255,.07)}
  .mp-team.red{border-color:rgba(255,110,110,.35)}
  .mp-team.blue{border-color:rgba(90,170,255,.35)}
  .mp-team h4{font-size:10.5px;letter-spacing:1.6px;margin:0 0 7px;color:rgba(255,255,255,.5)}
  .mp-team.red h4{color:#ff9b9b}
  .mp-team.blue h4{color:#9ccaff}
  .mp-p{display:flex;align-items:center;gap:7px;font-size:11.5px;padding:4px 0;color:rgba(255,255,255,.75)}
  .mp-p .lv{font:10px/1 ui-monospace,Consolas,monospace;color:#ffd166}
  .mp-p .st{margin-left:auto;font-size:9.5px;color:#7cf0b0}
  .mp-lb-foot{display:flex;align-items:center;gap:10px;flex-wrap:wrap;margin-top:12px}
  .mp-lb-foot span{flex:1;font-size:10.5px;color:rgba(255,255,255,.42)}
  .mp-real{margin-top:18px;padding-top:12px;border-top:1px dashed rgba(255,255,255,.1)}
  .mp-real-t{font-size:10px;letter-spacing:1.4px;color:rgba(255,255,255,.35);margin-bottom:8px}
  .cmap-grid{display:grid;grid-template-columns:1fr 1fr;gap:9px;margin-top:14px}
  .cmap-card{display:flex;align-items:center;gap:10px;padding:11px 12px;border-radius:12px;
    background:rgba(255,255,255,.04);border:1px solid rgba(255,255,255,.08);cursor:pointer;transition:.15s}
  .cmap-card:hover{background:rgba(255,255,255,.07)}
  .cmap-card.on{border-color:#7cf0b0;background:rgba(124,240,176,.1)}
  .cmap-ico{width:38px;height:38px;border-radius:10px;display:grid;place-items:center;font-size:19px;
    background:linear-gradient(135deg,#3a4a5f,#22303f);border:1px solid rgba(255,255,255,.09)}
  .cmap-info{flex:1;min-width:0}
  .cmap-info b{display:block;font-size:12.5px;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
  .cmap-info span{display:block;font-size:10px;color:rgba(255,255,255,.4);margin-top:3px}
  .cmap-acts{display:flex;gap:6px}
  .cmap-empty{grid-column:1/-1;padding:22px;text-align:center;font-size:12px;line-height:1.8;
    color:rgba(255,255,255,.42);border:1px dashed rgba(255,255,255,.12);border-radius:12px}
  #mpTop{position:fixed;left:50%;top:12px;transform:translateX(-50%);z-index:12;display:none;
    align-items:center;gap:10px;padding:6px 16px;border-radius:999px;
    background:rgba(0,0,0,.62);border:1px solid rgba(255,255,255,.14);
    font:700 13px/1.2 ui-monospace,Consolas,monospace;color:#fff;pointer-events:none}
  #mpTop.on{display:flex}
  #mpTop .rd{color:#ff9b9b}#mpTop .bl{color:#9ccaff}#mpTop .tg{font-size:10.5px;color:rgba(255,255,255,.45)}
  #mpFeed{position:fixed;left:14px;bottom:74px;z-index:12;display:none;flex-direction:column;gap:4px;
    pointer-events:none;font-size:11.5px;line-height:1.4}
  #mpFeed.on{display:flex}
  #mpFeed div{padding:3px 9px;border-radius:7px;background:rgba(0,0,0,.55);color:#dff;animation:mpIn .2s}
  #mpFeed b{color:#ff9b9b}#mpFeed i{color:#9ccaff;font-style:normal}
  #mpFeed div.say{color:#ffe08a}#mpFeed div.say b{color:#ffe08a;font-weight:700}
  body.mpmatch #topbar{top:52px}
  body.mpmatch #topbar .wave{display:none}
  body.mpmatch #lockTip{top:88px}
  body.mpmatch #aiChip{top:86px}
  @keyframes mpIn{from{opacity:0;transform:translateX(-8px)}to{opacity:1;transform:none}}
  #mpBoard{position:fixed;left:50%;top:50%;transform:translate(-50%,-50%);z-index:13;display:none;
    width:min(520px,92vw);padding:16px 18px;border-radius:14px;background:rgba(6,10,14,.94);
    border:1px solid rgba(255,255,255,.14);font-size:12px;color:#eaf5ff}
  #mpBoard.on{display:block}
  #mpBoard h3{margin:0 0 10px;font-size:13px;letter-spacing:2px;color:#7cf0b0}
  #mpBoard .brow{display:flex;justify-content:space-between;padding:4px 0;border-bottom:1px solid rgba(255,255,255,.06)}
  #mpBoard .brow.me{color:#7cf0b0;font-weight:800}
  @media (max-width:760px){
    .mp-rooms,.mp-teams,.cmap-grid,.mp-modes{grid-template-columns:1fr}
  }
</style>
</head>
<body>

<canvas id="game"></canvas>

<!-- ===== 抬头显示 ===== -->
<div id="hud">
  <button id="btnEndRun">结束游戏</button>
  <div id="crosshair"><i class="t"></i><i class="b"></i><i class="l"></i><i class="r"></i><i class="dot"></i></div>

  <div id="topbar">
    <div class="wave">第 <span id="waveNum">1</span> 波</div>
    <div class="sub">剩余敌人 <span id="enemyLeft">0</span> · 得分 <span id="scoreNum">0</span></div>
  </div>

  <div id="hpWrap">
    <div class="label">生命值</div>
    <div id="hpBar"><div id="hpFill"></div></div>
    <div id="hpNum">100</div>
  </div>

  <div id="ammoWrap">
    <div id="wname">AK47</div>
    <div id="ammoNum">30<small>/30</small></div>
    <div id="ammoLabel">弹药</div>
    <div id="reloadTip"></div>
  </div>

  <div id="weaponBar"></div>

  <div id="hitmarker"><i class="v"></i><i class="h"></i></div>
</div>

<div id="scope"><div class="mask"></div><div class="ring"></div><div class="lx"></div><div class="ly"></div></div>
<div id="dmgFlash"></div>
<div id="muzzle"></div>
<div id="lockTip"></div>
<div id="clickLock"><span>🖱 点击这里 或 按 <b>F2</b> · 锁定鼠标自由转视角</span></div>
<div id="perf">4K · -- FPS</div>
<div id="aiChip"><b>AI 战术</b>正面突击</div>
<div id="lbToast"></div>
<div id="clearBanner"><em>恭喜你</em><b id="clearText">已通过第 1 关</b></div>
<div id="bossBar"><div class="bn">蹦蹦大王</div><div class="bt"><div class="bf" id="bossFill"></div></div></div>

<!-- ===== 首页大厅 ===== -->
<div class="panel" id="menu">
  <div class="lobby">
    <div class="lb-top">
      <div class="lb-brand">
        <div class="lb-logo">BZ</div>
        <div>
          <div class="lb-name">方块战区 3D</div>
          <div class="lb-sub">3Dqz：V1.0 · HAO_JIAXIANG 制作</div>
        </div>
      </div>
      <div class="lb-user">
        <div class="chip"><span>金币</span><b id="topCoin">0</b></div>
        <div class="chip" id="accChip" style="cursor:pointer"><span id="accName">未登录</span></div>
        <div class="chip tier" id="topTier"><span>普通玩家</span></div>
        <div class="avatar" id="topAvatar">🐣</div>
      </div>
    </div>

    <div class="lb-body">
      <nav class="lb-nav">
        <button class="nv on" data-view="play"><i>▶</i><span>开始游戏</span></button>
        <button class="nv" data-view="boss"><i>☠</i><span>打 Boss</span></button>
        <button class="nv" data-view="cmap"><i>🧱</i><span>自制地图</span></button>
        <button class="nv" data-view="rank"><i>🏆</i><span>排行榜</span></button>
        <button class="nv" data-view="room"><i>🎮</i><span>联机对战</span></button>
        <button class="nv" data-view="gear"><i>🛡</i><span>装备</span></button>
        <button class="nv" data-view="profile"><i>👤</i><span>个人信息</span></button>
        <button class="nv" data-view="settings"><i>⚙</i><span>设置</span></button>
        <button class="nv" data-view="vip"><i>👑</i><span>会员中心</span></button>
        <div class="nv-foot">HAO_JIAXIANG 制作<br>举报与意见请拨打 13612507069</div>
      </nav>

      <section class="lb-main">

        <div class="view on" id="v-play">
          <div class="vp-kicker">CAMPAIGN · 无尽波次</div>
          <div class="vp-title">方块战区 3D</div>
          <div class="vp-lead">十把武器 · 一蹦一跳的小怪 · 一波接一波<br>
            想不让鼠标滑到任务栏，先点右边的 <b>全屏 + 锁定鼠标</b></div>

          <div class="rowline">
            <span class="ql">画质</span>
            <div class="qseg" id="qseg">
              <button data-q="0">4K 极致</button>
              <button data-q="1">1620P</button>
              <button data-q="2">2K 高清</button>
              <button data-q="3" class="on">1080P 流畅</button>
              <button data-q="4">省电 720P</button>
            </div>
          </div>

          <div class="rowline">
            <span class="ql">地图</span>
            <div class="qseg" id="mapSeg"></div>
            <button class="btn3" id="btnMapShop" style="margin-left:10px">地图工坊</button>
            <span id="cmTag" style="font-size:11px;color:#ffd166;margin-left:8px"></span>
          </div>

          <div class="rowline">
            <button class="btn2" id="btnStart">进入战场</button>
            <button class="btn3" id="btnFull">全屏 + 锁定鼠标</button>
          </div>

          <div class="wgrid" id="wgrid"></div>
          <div class="hintline2">WASD 移动 · Shift 冲刺 · R 换弹 · 空格跳跃 · <b>T</b> 180° 快速转身 · <b>G</b>/<b>F4</b> 切换视角 · <b>Alt</b> 释放鼠标 · <b>F2</b> 锁定鼠标 · <b>Esc</b> 暂停</div>
        </div>

        <div class="view" id="v-boss">
          <div class="vp-kicker">BOSS RAID</div>
          <div class="vp-title">挑战 巨型小怪</div>
          <div class="boss-wrap">
            <div class="boss-hero">
              <div class="bt1">LEVEL 1</div>
              <h3>蹦蹦大王</h3>
              <p>三倍大的圆滚滚，血厚、跑得慢，一巴掌能拍掉你半管血。打赢它还有 4 只跟班要清。</p>
              <div class="boss-face">😈</div>
              <div class="boss-stat">
                <div><span>生命</span><b>2200</b></div>
                <div><span>奖励</span><b>+500 金币</b></div>
                <div><span>跟班</span><b>4 只</b></div>
                <div><span>难度</span><b>★★★☆☆</b></div>
              </div>
            </div>
            <div class="boss-hero" style="background:rgba(255,255,255,.03);border-color:rgba(255,255,255,.08)">
              <div class="bt1" style="color:#7cf0b0">RECORD</div>
              <h3 style="color:#d6ffee;font-size:19px">历史记录</h3>
              <div class="boss-stat">
                <div><span>最高分</span><b id="bstBest">0</b></div>
                <div><span>最高波次</span><b id="bstWave">0</b></div>
                <div><span>总击杀</span><b id="bstKills">0</b></div>
                <div><span>Boss 击杀</span><b id="bstBoss">0</b></div>
              </div>
              <div style="margin-top:16px"><button class="btn-gold" id="btnBoss">开打 Boss</button></div>
            </div>
          </div>
        </div>

        <div class="view" id="v-profile">
          <div class="vp-kicker">PROFILE</div>
          <div class="vp-title">个人信息</div>
          <div class="pf-top">
            <div class="pf-avatar" id="pfAvatar">🐣</div>
            <div style="flex:1">
              <div class="field" style="margin-top:0">
                <label>游戏昵称</label>
                <input id="pfName" maxlength="12" placeholder="输入你的名字">
              </div>
            </div>
          </div>
          <div class="pf-emoji" id="pfEmoji"></div>
          <div class="statgrid">
            <div><span>等级</span><b id="pfLevel">1</b></div>
            <div><span>金币</span><b id="pfCoin">0</b></div>
            <div><span>最高分</span><b id="pfBest">0</b></div>
            <div><span>总击杀</span><b id="pfKills">0</b></div>
          </div>
          <div class="rowline"><button class="btn2" id="btnSavePf">保存资料</button>
            <span style="font-size:10.5px;color:rgba(255,255,255,.3)">存在这台电脑的浏览器里</span></div>
        </div>

        <div class="view" id="v-settings">
          <div class="vp-kicker">SETTINGS</div>
          <div class="vp-title">设置</div>
          <div style="font-size:12px;color:#ffd166;margin:6px 0 0">举报与意见请拨打：13612507069</div>
          <div style="margin-top:4px">
            <div class="set-row">
              <div><div class="sl">画质</div><div class="sd">越上面越清楚越吃显卡，卡就往下选</div></div>
              <div class="qseg" id="qseg2">
                <button data-q="0">4K</button>
                <button data-q="1">1620P</button>
                <button data-q="2">2K</button>
                <button data-q="3" class="on">1080P</button>
                <button data-q="4">720P</button>
              </div>
            </div>
            <div class="set-row">
              <div><div class="sl">性能模式</div><div class="sd">关掉阴影、降低采样，老电脑更流畅</div></div>
              <div><button class="btn3" id="btnPerfMode">关闭</button></div>
            </div>
            <div class="set-row">
              <div><div class="sl">视角上下范围</div><div class="sd">水平永远能转满 360°；上下默认各 90°，想翻过头顶选 360°</div></div>
              <div class="qseg" id="seg360">
                <button data-f="0">上下 180°（标准）</button>
                <button data-f="1">上下 360°（翻滚）</button>
              </div>
            </div>
            <div class="set-row">
              <div><div class="sl">鼠标灵敏度</div><div class="sd">转视角的快慢</div></div>              <div><input type="range" id="setSens" min="20" max="300" step="5" value="100"><span class="val" id="setSensV">1.00</span></div>
            </div>
            <div class="set-row">
              <div><div class="sl">音量</div><div class="sd">枪声和命中的音效</div></div>
              <div><input type="range" id="setVol" min="0" max="100" step="5" value="70"><span class="val" id="setVolV">70%</span></div>
            </div>
            <div class="set-row">
              <div><div class="sl">语言</div><div class="sd">切换界面语言，改完马上生效</div></div>
              <div class="qseg" id="langSeg">
                <button data-lang="zh" class="on">中文</button>
                <button data-lang="en">English</button>
              </div>
            </div>
            <div class="set-row">
              <div><div class="sl">全屏 + 锁定鼠标</div><div class="sd">防止鼠标滑到任务栏，推荐打开</div></div>
              <div><button class="btn3" id="btnFull2">切换全屏</button></div>
            </div>
            <div class="set-row">
              <div><div class="sl">清空存档</div><div class="sd">金币 / 昵称 / 记录全部重置</div></div>
              <div><button class="btn3" id="btnWipe">重置</button></div>
            </div>
          </div>
        </div>

        <div class="view" id="v-vip">
          <div class="vp-kicker">MEMBERSHIP</div>
          <div class="vp-title">会员中心</div>
          <div class="vp-lead">全部用 <b>游戏金币</b> 解锁，不花一分钱。金币靠打怪和打 Boss 攒。</div>
          <div class="tiers">
            <div class="tier">
              <div class="tt">普通玩家</div>
              <div class="tp">默认身份</div>
              <ul><li>十把武器全解锁</li><li>无尽波次</li><li>Boss 挑战</li></ul>
              <span class="own">已拥有</span>
            </div>
            <div class="tier vip">
              <div class="tt" style="color:#ffd166">VIP</div>
              <div class="tp">1000 金币</div>
              <ul><li>金色昵称牌</li><li>金币 ×1.5</li><li>专属头像框</li></ul>
              <button class="buy" id="btnVip" data-tier="1">解锁 VIP</button>
            </div>
            <div class="tier svip">
              <div class="tt" style="color:#ff9be0">SVIP</div>
              <div class="tp">3000 金币</div>
              <ul><li>粉色炫光昵称</li><li>金币 ×2</li><li>血量上限 +30</li><li>Boss 奖励翻倍</li></ul>
              <button class="buy" id="btnSvip" data-tier="2">解锁 SVIP</button>
            </div>
          </div>
        </div>

        <div class="view" id="v-rank">
          <div class="vp-kicker">LEADERBOARD</div>
          <div class="vp-title">排行榜</div>
          <div class="vp-lead">这台电脑上打过的每一局都在这里，前三名有奖牌。</div>
          <div class="rank-tabs">
            <button class="rt on" data-sort="score">最高分</button>
            <button class="rt" data-sort="kills">击杀数</button>
            <button class="rt" data-sort="wave">波次</button>
          </div>
          <div class="rank-list" id="rankList"></div>
        </div>

        <div class="view" id="v-cmap">
          <div class="vp-kicker">CUSTOM · 自制地图</div>
          <div class="vp-title">游玩自定义地图</div>
          <div class="vp-lead">地图工坊里捏好的图都会出现在这里，选一张直接开打。<br>
            方块越多越卡，手机上建议选 300 块以内的。</div>
          <div class="mp-bar">
            <button class="btn2" id="btnCmapPlay">开始战斗</button>
            <button class="btn3" id="btnCmapRand">随机一张</button>
            <button class="btn3" id="btnCmapShop">打开地图工坊</button>
            <span class="mp-note" id="cmapNote"></span>
          </div>
          <div class="cmap-grid" id="cmapList"></div>
        </div>

        <div class="view" id="v-room">
          <div class="vp-kicker">MULTIPLAYER · 联机对战</div>
          <div class="vp-title">快速匹配</div>
          <div class="vp-lead">跟 Poki 上的枪战一样：选模式 → 匹配 → 倒计时 → 开打。<br>
            队友和对手都是 <b>电脑玩家</b>（人机对战），不用等真人。匹配会用你现在选的地图。</div>

          <div class="mp-modes" id="mpModes">
            <div class="mp-mode on" data-mode="tdm"><b>团队对抗</b><span>红队 vs 蓝队 · 先拿 50 分</span></div>
            <div class="mp-mode" data-mode="ffa"><b>个人竞技</b><span>各打各的 · 先拿 30 杀</span></div>
          </div>

          <div class="mp-bar">
            <button class="btn2" id="btnQuickMatch">快速匹配</button>
            <button class="btn3" id="btnRoomRefresh">刷新房间</button>
            <span class="mp-note" id="mpNote">正在找房间…</span>
          </div>

          <div class="mp-rooms" id="mpRooms"></div>

          <div class="mp-lobby hidden" id="mpLobby">
            <div class="mp-lb-top">
              <div><b id="mpRoomName">方块①号房</b><span id="mpRoomMeta">团队对抗 · 沙漠基地</span></div>
              <div class="mp-cd" id="mpCd">5</div>
            </div>
            <div class="mp-teams" id="mpTeams"></div>
            <div class="mp-lb-foot">
              <span id="mpFoot">5 秒后自动开始</span>
              <button class="btn2" id="btnMpStart">准备好了，开打</button>
              <button class="btn3" id="btnMpLeave">退出匹配</button>
            </div>
          </div>

          <div class="mp-real">
            <div class="mp-real-t">真·双标签页联机（同一台电脑开两个标签页，朋友异地还不行）</div>

          <div id="roomOut">
            <div class="room-acts">
              <button class="btn2" id="btnCreateRoom">创建房间</button>
              <div class="joinrow">
                <input id="roomCodeInput" maxlength="6" placeholder="六位房号">
                <button class="btn3" id="btnJoinRoom">加入房间</button>
              </div>
            </div>
            <div class="hintline2">开第二个标签页打开同一个网址，用同一个房号就能看到对方。</div>
          </div>

          <div id="roomIn" style="display:none">
            <div class="room-head">
              <div>
                <div class="rh-code" id="roomCodeShow">------</div>
                <div class="rh-sub">房号 · 复制发给另一个标签页</div>
              </div>
              <div class="room-acts">
                <span class="rh-sub" style="margin:0 4px">血量 <b id="netHp" style="color:#b9ffd8">100</b></span>
                <button class="btn2" id="btnOnline" style="padding:10px 20px;font-size:12.5px;letter-spacing:1.5px">进入联机对战</button>
                <button class="btn3" id="btnCopyRoom">复制房号</button>
                <button class="btn3" id="btnLeaveRoom">退出房间</button>
              </div>
            </div>
            <div class="room-body">
              <div class="room-members">
                <div class="rm-title">房间成员 <span id="roomCount">1</span>/8</div>
                <div id="roomMembers"></div>
              </div>
              <div class="room-chat">
                <div class="chat-log" id="chatLog"></div>
                <div class="chat-send">
                  <input id="chatInput" maxlength="60" placeholder="说点什么…（骂人 3 次封号 15 天）">
                  <button class="btn3" id="btnChatSend">发送</button>
                </div>
                <div class="chat-warn" id="chatWarn"></div>
              </div>
            </div>
          </div>
        </div>

        <div class="view" id="v-gear">
          <div class="vp-kicker">GEAR · 装备</div>
          <div class="vp-title">装备与皮肤</div>
          <div class="vp-lead">铠甲真的减伤，皮肤真的换枪，每天签到领金币。</div>

          <div class="gear-sec">
            <div class="gs-title">铠甲 <span class="gs-sub">1 套到 6 套，穿上立刻生效</span></div>
            <div class="armor-grid" id="armorGrid"></div>
          </div>

          <div class="gear-sec">
            <div class="gs-title">皮肤<span class="gs-sub">整套枪一起换色</span></div>
            <div class="skin-grid" id="skinGrid"></div>
          </div>

          <div class="gear-sec">
            <div class="gs-title">背包<span class="gs-sub">打怪掉的战利品，能卖金币</span></div>
            <div class="loot-grid" id="lootGrid"></div>
            <div class="loot-foot"><span>可卖 <b id="lootTotal" style="color:#ffd166">0</b> 金币</span>
              <button class="btn3" id="btnSell">全部卖掉</button></div>
          </div>

          <div class="gear-sec">
            <div class="gs-title">每日签到</div>
            <div class="sign-row">
              <div>
                <div class="sign-day" id="signDay">今天还没签到</div>
                <div class="sign-sub" id="signSub">每天 +200 金币，连签每天多 50，最多 +500</div>
              </div>
              <button class="btn2" id="btnSign" style="padding:11px 26px;font-size:13px;letter-spacing:1.5px">签到</button>
            </div>
          </div>
        </div>

      </section>
    </div>
  </div>
</div>

<!-- ===== 地图工坊 · 3D 建模 ===== -->
<div class="panel hidden" id="mapModal">
  <div class="card" id="mapCard">
    <div class="edhead">
      <h1>地图工坊</h1>
      <div class="tag">3D 建模 · MAP STUDIO</div>
      <div class="edstat" id="edStat">0 根 · 0 块</div>
    </div>

    <div id="edTools">
      <i>工具</i>
      <button class="btn3 on" data-tool="add">放置</button>
      <button class="btn3" data-tool="del">拆除</button>
      <i>笔刷</i>
      <button class="btn3 on" data-brush="1">1×1</button>
      <button class="btn3" data-brush="3">3×3</button>
      <button class="btn3" data-brush="5">5×5</button>
      <i>高度</i>
      <button class="btn3 on" data-h="2">1 层</button>
      <button class="btn3" data-h="4">2 层</button>
      <button class="btn3" data-h="6">3 层</button>
      <button class="btn3" data-h="10">5 层</button>
      <i>材质</i>
      <button class="btn3 on" data-mat="0">木箱</button>
      <button class="btn3" data-mat="1">石头</button>
      <button class="btn3" data-mat="2">铁皮</button>
    </div>

    <div id="edWrap">
      <canvas id="edCanvas"></canvas>
      <div id="edAxis">绿色圆环 = 你的出生点（0, 34）</div>
      <div id="edViews">
        <button class="btn3 on" data-view="iso">斜视</button>
        <button class="btn3" data-view="top">俯视</button>
        <button class="btn3" data-view="front">正面</button>
        <button class="btn3" data-view="reset">复位</button>
      </div>
      <div id="edHint">左键拖动转视角 · 滚轮缩放 · 右键拖动平移 · 点地面造一根 · 再点它往上加一层 · 换材质再点会改颜色</div>
    </div>

    <div id="edBar2">
      <button class="btn3" id="btnEdUndo">撤销</button>
      <button class="btn3 on" id="btnEdGrid">网格</button>
      <button class="btn3" id="btnEdClear">全部清空</button>
      <span id="edTip">80m × 80m 建造区 · 41 × 41 格</span>
    </div>

    <input id="cmName" maxlength="12" placeholder="给地图起个名字">
    <div style="display:flex;gap:8px;flex-wrap:wrap;margin-top:10px">
      <button class="btn2" id="btnSaveMap" style="padding:9px 18px;font-size:12.5px">保存并使用</button>
      <button class="btn3" id="btnExportMap">生成分享码</button>
      <button class="btn3" id="btnImportMap">导入分享码</button>
      <button class="btn3" id="btnCloseMap">关闭</button>
    </div>
    <textarea id="cmCode" rows="2" placeholder="分享码会出现在这里（平时不用管）" style="margin-top:8px"></textarea>
    <div style="font-size:11px;opacity:.45;margin-top:10px">我的地图</div>
    <div id="cmList" style="margin-top:6px;max-height:120px;overflow:auto"></div>
  </div>
</div>

<!-- ===== 暂停界面 ===== -->
<div class="panel hidden" id="pause">
  <div class="card">
    <h1 style="font-size:26px">已暂停</h1>
    <div class="tag">MOUSE RELEASED</div>
    <div class="btn" id="btnResume">按 F2 继续</div>
    <div class="btn" id="btnPauseQuit" style="background:rgba(120,20,20,.5);border-color:rgba(255,120,120,.45)">结束本局回大厅</div>
    <div style="margin-top:18px;font-size:12.5px;opacity:.5">鼠标已恢复，可以正常操作电脑；点上面的按钮或按 F2 重新锁定鼠标回到战斗</div>
  </div>
</div>

<!-- ===== 结束界面 ===== -->
<div class="panel hidden" id="over">
  <div class="card">
    <h1 style="font-size:26px;border:0">阵亡</h1>
    <div class="tag">GAME OVER</div>
    <div class="big" id="finalScore">0</div>
    <div class="stat">坚持到第 <b id="finalWave">1</b> 波 · 击杀 <b id="finalKills">0</b> 个</div>
    <div class="btn" id="btnRestart">再来一局</div>
    <div style="margin-top:14px"><span class="btn3" id="btnOverBack" style="cursor:pointer">回到大厅</span></div>
  </div>
</div>

<!-- ===== 胜利界面 ===== -->
<div class="panel hidden" id="win">
  <div class="card">
    <h1 style="font-size:26px">Boss 已击败</h1>
    <div class="tag">VICTORY</div>
    <div class="big" id="winScore">0</div>
    <div class="stat">获得 <b id="winCoins">0</b> 金币 · 击杀 <b id="winKills">0</b> 个</div>
    <div class="btn" id="btnWinBack">回到大厅</div>
  </div>
</div>

<!-- ===== 账号弹窗 ===== -->
<div class="panel hidden" id="accModal">
  <div class="card" style="width:min(420px,92vw);padding:28px 26px;text-align:left">
    <div style="display:flex;align-items:center;justify-content:space-between">
      <h1 style="font-size:21px;letter-spacing:1px">账号</h1>
      <span id="accClose" style="cursor:pointer;opacity:.45;font-size:22px;line-height:1">×</span>
    </div>
    <div class="tag" style="margin:6px 0 18px;text-align:left">本地账号 · 只在这台电脑生效</div>
    <div class="field" style="margin-top:0"><label>昵称</label><input id="accUser" maxlength="12" placeholder="你的名字"></div>
    <div class="field"><label>密码</label><input id="accPass" type="password" maxlength="20" placeholder="自己记得住就行"></div>
    <div class="rowline" style="margin-top:20px">
      <button class="btn2" id="btnLogin" style="padding:11px 24px;font-size:13px;letter-spacing:1.5px">登录 / 注册</button>
      <button class="btn3" id="btnLogout">退出登录</button>
    </div>
    <div class="chat-warn" id="accMsg"></div>
  </div>
</div>

<script src="https://fastly.jsdelivr.net/npm/three@0.150.1/build/three.min.js"></script>
<script>
(function () {
  'use strict';

  /* ==================================================================
     1. 渲染器 / 场景 / 相机
     ================================================================== */
  var canvas = document.getElementById('game');
  var renderer = new THREE.WebGLRenderer({
    canvas: canvas, antialias: true, powerPreference: 'high-performance', stencil: false
  });
  renderer.autoClear = false;
  renderer.outputEncoding = THREE.sRGBEncoding;
  renderer.toneMapping = THREE.ACESFilmicToneMapping;
  renderer.toneMappingExposure = 1.0;
  renderer.shadowMap.enabled = true;
  renderer.shadowMap.type = THREE.PCFSoftShadowMap;

  /* ---------- 触屏判定 ---------- */
  var FORCE_MOBILE = !!window.__MOBILE_BUILD__;   // 手机版文件里写死
  var TOUCH = false;
  try {
    var mqCoarse = window.matchMedia && window.matchMedia('(pointer: coarse)').matches;
    var mqHover = window.matchMedia && window.matchMedia('(hover: hover)').matches;
    TOUCH = FORCE_MOBILE || ((navigator.maxTouchPoints || 0) > 0 &&
      (mqCoarse || !mqHover || window.innerWidth < 820));
  } catch (e) { TOUCH = FORCE_MOBILE; }

  /* ---------- 画质档位：按显卡自动挑，卡了再按 [ 降 / ] 升 ---------- */
  var QUALITY = [
    { n: '4K', h: 2160, sh: 2048 },
    { n: '1620P', h: 1620, sh: 1792 },
    { n: '2K', h: 1440, sh: 1536 },
    { n: '1080P', h: 1080, sh: 1024 },
    { n: '720P', h: 720, sh: 512 }
  ];
  var qi = 3;

  var QC = { gpu: '', weak: true };
  (function detectGpu() {
    try {
      var gl = renderer.getContext();
      var dbg = gl.getExtension('WEBGL_debug_renderer_info');
      QC.gpu = dbg ? String(gl.getParameter(dbg.UNMASKED_RENDERER_WEBGL) || '') : '';
    } catch (e) { QC.gpu = ''; }
    QC.weak = /intel|uhd|hd graphics|iris|mali|adreno|powervr|swiftshader|llvmpipe|software|basic render/i.test(QC.gpu)
      || (navigator.hardwareConcurrency || 8) <= 4
      || (window.innerHeight || 0) < 780;
  })();

  function defaultQuality() { return FORCE_MOBILE ? 4 : (QC.weak ? 3 : 2); }
  qi = defaultQuality();

  function applyQuality() {
    var w = window.innerWidth, h = window.innerHeight;
    var pr = Math.max(0.65, Math.min(QUALITY[qi].h / h, 4));
    if (TOUCH) pr = Math.min(pr, 1.1);      // 手机像素比太高会直接卡死，封顶
    if (perfMode) pr = 1;
    var pv = location.search.match(/[?&]pr=([0-9.]+)/);
    if (pv) pr = parseFloat(pv[1]) || pr;
    renderer.setPixelRatio(pr);
    renderer.setSize(w, h, false);

    // 阴影分辨率跟着画质走，低档位能明显提速
    var sm = QUALITY[qi].sh || 1024;
    if (sun && sun.shadow && sun.shadow.mapSize.x !== sm) {
      sun.shadow.mapSize.set(sm, sm);
      if (sun.shadow.map) { sun.shadow.map.dispose(); sun.shadow.map = null; }
    }
    if (typeof updatePerf === 'function') updatePerf();
    if (typeof syncQSeg === 'function') syncQSeg();
  }

  var scene = new THREE.Scene();
  scene.background = new THREE.Color(0xc9b79a);
  scene.fog = new THREE.Fog(0xcbb99c, 72, 320);

  var camera = new THREE.PerspectiveCamera(76, window.innerWidth / window.innerHeight, 0.1, 700);
  camera.rotation.order = 'YXZ';
  var PITCH_MAX = 1.55;        // 上下各 88.8°，合计约 180°
  var FREE360 = false;         // 默认：水平无限 360°，上下 ±90°
  function wrapA(a) {
    var P2 = Math.PI * 2;
    a = a % P2;
    if (a > Math.PI) a -= P2;
    if (a < -Math.PI) a += P2;
    return a;
  }
  scene.add(camera);

  /* ---------- 渐变天空 + 太阳光斑 ---------- */
  var skyMat = new THREE.ShaderMaterial({
    uniforms: {
      cTop: { value: new THREE.Color(0x2f5f9a) },
      cMid: { value: new THREE.Color(0xa2c3da) },
      cBot: { value: new THREE.Color(0xdcc6a2) },
      sunDir: { value: new THREE.Vector3(0.58, 0.63, -0.51).normalize() }
    },
    vertexShader: [
      'varying vec3 vDir;',
      'void main(){',
      '  vDir = normalize(position);',
      '  gl_Position = projectionMatrix * modelViewMatrix * vec4(position, 1.0);',
      '}'
    ].join('\n'),
    fragmentShader: [
      'varying vec3 vDir;',
      'uniform vec3 cTop, cMid, cBot, sunDir;',
      'void main(){',
      '  vec3 d = normalize(vDir);',
      '  float h = clamp(d.y * 0.5 + 0.5, 0.0, 1.0);',
      '  vec3 col = mix(cBot, cMid, smoothstep(0.42, 0.57, h));',
      '  col = mix(col, cTop, smoothstep(0.55, 0.95, h));',
      '  float s = max(dot(d, normalize(sunDir)), 0.0);',
      '  col += vec3(1.0, 0.90, 0.70) * pow(s, 320.0) * 3.4;',
      '  col += vec3(1.0, 0.82, 0.58) * pow(s, 10.0) * 0.20;',
      '  gl_FragColor = vec4(col, 1.0);',
      '}'
    ].join('\n'),
    side: THREE.BackSide,
    depthWrite: false
  });
  var skyMesh = new THREE.Mesh(new THREE.SphereGeometry(430, 32, 20), skyMat);
  skyMesh.frustumCulled = false;
  scene.add(skyMesh);

  /* ---------- 实时光照 ---------- */
  scene.add(new THREE.HemisphereLight(0xa9cbff, 0x6d5c44, 0.28));

  var sun = new THREE.DirectionalLight(0xfff0d4, 1.15);
  sun.position.set(48, 52, -42);
  sun.castShadow = true;
  sun.shadow.mapSize.set(2048, 2048);
  sun.shadow.camera.left = -58;
  sun.shadow.camera.right = 58;
  sun.shadow.camera.top = 58;
  sun.shadow.camera.bottom = -58;
  sun.shadow.camera.near = 1;
  sun.shadow.camera.far = 230;
  sun.shadow.bias = -0.0004;
  sun.shadow.normalBias = 0.045;
  sun.shadow.camera.updateProjectionMatrix();
  scene.add(sun);
  scene.add(sun.target);

  var fill = new THREE.DirectionalLight(0xc8dcff, 0.46);
  fill.position.set(12, 30, 80);
  scene.add(fill);

  scene.add(new THREE.AmbientLight(0xffffff, 0.05));

  /* ---------- 用天空烘焙环境光照（IBL），金属和贴图才有真实反射 ---------- */
  var ENV_TEX = null;
  try {
    var pmrem = new THREE.PMREMGenerator(renderer);
    pmrem.compileCubemapShader();
    var envScene = new THREE.Scene();
    envScene.add(skyMesh.clone());
    var envGround = new THREE.Mesh(new THREE.PlaneGeometry(1400, 1400),
      new THREE.MeshBasicMaterial({ color: 0x707b4d }));
    envGround.rotation.x = -Math.PI / 2;
    envGround.position.y = -1.7;
    envScene.add(envGround);
    var envRT = pmrem.fromScene(envScene, 0.02, 0.1, 1200);
    ENV_TEX = envRT.texture;
    scene.environment = ENV_TEX;
    pmrem.dispose();
    envGround.geometry.dispose();
    envGround.material.dispose();
  } catch (e) { ENV_TEX = null; }

  /* ==================================================================
     2. 地图
     ================================================================== */
  var ARENA = 60;
  var LIMIT = ARENA - 1.4;
  var obstacles = [];

  /* ---------- 程序化高清贴图（512px，含凹凸贴图） ---------- */
  var MAXANI = renderer.capabilities.getMaxAnisotropy ? Math.min(8, renderer.capabilities.getMaxAnisotropy()) : 4;

  function makeTex(S, draw, rx, ry) {
    var c = document.createElement('canvas'); c.width = c.height = S;
    var g = c.getContext('2d');
    draw(g, S);

    var map = new THREE.CanvasTexture(c);
    map.encoding = THREE.sRGBEncoding;
    map.wrapS = map.wrapT = THREE.RepeatWrapping;
    map.repeat.set(rx, ry);
    map.anisotropy = MAXANI;

    var b = document.createElement('canvas'); b.width = b.height = S;
    var bg = b.getContext('2d');
    bg.drawImage(c, 0, 0);
    var im = bg.getImageData(0, 0, S, S), d = im.data;
    for (var i = 0; i < d.length; i += 4) {
      var l = (d[i] * 0.299 + d[i + 1] * 0.587 + d[i + 2] * 0.114) | 0;
      d[i] = d[i + 1] = d[i + 2] = l;
    }
    bg.putImageData(im, 0, 0);
    var bump = new THREE.CanvasTexture(b);
    bump.wrapS = bump.wrapT = THREE.RepeatWrapping;
    bump.repeat.set(rx, ry);

    return { map: map, bump: bump };
  }

  function drawGround(g, S) {
    g.fillStyle = '#6f7a4c'; g.fillRect(0, 0, S, S);
    var cols = ['#5d6a3e', '#79854f', '#6a7647', '#556336', '#828e5b', '#8a7a58'];
    for (var i = 0; i < 1100; i++) {
      g.globalAlpha = 0.16 + Math.random() * 0.3;
      g.fillStyle = cols[i % cols.length];
      g.beginPath();
      g.arc(Math.random() * S, Math.random() * S, 3 + Math.random() * 30, 0, 6.2832);
      g.fill();
    }
    g.globalAlpha = 1;
    for (var j = 0; j < 4200; j++) {
      g.globalAlpha = 0.18 + Math.random() * 0.45;
      g.fillStyle = Math.random() > 0.45 ? '#8d7d5d' : '#4a5730';
      var w2 = 1 + Math.random() * 3;
      g.fillRect(Math.random() * S, Math.random() * S, w2, w2);
    }
    g.globalAlpha = 1;
  }

  function drawWood(g, S) {
    var planks = 4, ph = S / planks;
    var bases = ['#a5814f', '#96734a', '#b08a58', '#9c7a4f'];
    for (var p = 0; p < planks; p++) {
      g.fillStyle = bases[p % 4];
      g.fillRect(0, p * ph, S, ph);
      for (var i = 0; i < 170; i++) {
        g.globalAlpha = 0.05 + Math.random() * 0.13;
        g.strokeStyle = Math.random() > 0.5 ? '#6d4c2c' : '#c39a63';
        g.lineWidth = 0.6 + Math.random() * 1.8;
        var y = p * ph + Math.random() * ph;
        g.beginPath();
        g.moveTo(0, y);
        g.bezierCurveTo(S * 0.33, y + (Math.random() - 0.5) * 9, S * 0.66, y + (Math.random() - 0.5) * 9, S, y + (Math.random() - 0.5) * 5);
        g.stroke();
      }
      g.globalAlpha = 1;
      g.fillStyle = 'rgba(40,26,14,.55)';
      g.fillRect(0, p * ph, S, 2.6);
      g.fillStyle = 'rgba(58,48,38,.7)';
      g.beginPath(); g.arc(10, p * ph + ph / 2, 3.2, 0, 6.2832); g.fill();
      g.beginPath(); g.arc(S - 10, p * ph + ph / 2, 3.2, 0, 6.2832); g.fill();
    }
    g.strokeStyle = 'rgba(72,60,46,.4)';
    g.lineWidth = 10; g.strokeRect(5, 5, S - 10, S - 10);
  }

  function drawConcrete(g, S) {
    g.fillStyle = '#8d949a'; g.fillRect(0, 0, S, S);
    for (var i = 0; i < 5400; i++) {
      g.globalAlpha = 0.06 + Math.random() * 0.14;
      g.fillStyle = Math.random() > 0.5 ? '#aab1b7' : '#727a80';
      g.fillRect(Math.random() * S, Math.random() * S, 2, 2);
    }
    g.globalAlpha = 1;
    for (var k = 0; k < 26; k++) {
      var x = Math.random() * S, y = Math.random() * S, r = 12 + Math.random() * 48;
      var grd = g.createRadialGradient(x, y, 0, x, y, r);
      grd.addColorStop(0, 'rgba(70,66,58,.22)');
      grd.addColorStop(1, 'rgba(70,66,58,0)');
      g.fillStyle = grd; g.beginPath(); g.arc(x, y, r, 0, 6.2832); g.fill();
    }
    g.strokeStyle = 'rgba(55,55,52,.42)';
    for (var c = 0; c < 7; c++) {
      g.lineWidth = 0.8 + Math.random() * 1.4;
      g.beginPath();
      var px = Math.random() * S, py = Math.random() * S;
      g.moveTo(px, py);
      for (var s = 0; s < 7; s++) {
        px += (Math.random() - 0.5) * 48;
        py += (Math.random() - 0.5) * 48;
        g.lineTo(px, py);
      }
      g.stroke();
    }
    g.strokeStyle = 'rgba(60,64,66,.35)';
    g.lineWidth = 3;
    g.strokeRect(2, 2, S - 4, S - 4);
    g.beginPath(); g.moveTo(0, S / 2); g.lineTo(S, S / 2); g.stroke();
    g.beginPath(); g.moveTo(S / 2, 0); g.lineTo(S / 2, S); g.stroke();
  }

  function drawMetal(g, S) {
    g.fillStyle = '#6a6f74'; g.fillRect(0, 0, S, S);
    for (var i = 0; i < 900; i++) {
      g.globalAlpha = 0.05 + Math.random() * 0.12;
      g.fillStyle = Math.random() > 0.5 ? '#8d9298' : '#4d5257';
      g.fillRect(Math.random() * S, 0, 1 + Math.random() * 2, S);
    }
    g.globalAlpha = 1;
    for (var k = 0; k < 18; k++) {
      var x = Math.random() * S, y = Math.random() * S, r = 8 + Math.random() * 34;
      var grd = g.createRadialGradient(x, y, 0, x, y, r);
      grd.addColorStop(0, 'rgba(140,74,32,.5)');
      grd.addColorStop(1, 'rgba(140,74,32,0)');
      g.fillStyle = grd; g.beginPath(); g.arc(x, y, r, 0, 6.2832); g.fill();
    }
    g.strokeStyle = 'rgba(45,48,52,.5)';
    g.lineWidth = 4; g.strokeRect(2, 2, S - 4, S - 4);
  }

  var TEX_FLOOR = makeTex(512, drawGround, 20, 20);
  var TEX_WALL = makeTex(512, drawConcrete, 14, 2);
  var TEX_METAL = makeTex(256, drawMetal, 1, 1);
  var TEX_WOOD = [
    makeTex(512, drawWood, 1, 1),
    makeTex(512, drawWood, 1, 1),
    makeTex(512, drawWood, 1, 1)
  ];

  var M_FLOOR = new THREE.MeshStandardMaterial({
    map: TEX_FLOOR.map, bumpMap: TEX_FLOOR.bump, bumpScale: 0.12,
    roughness: 0.97, metalness: 0.0
  });
  var M_WALL = new THREE.MeshStandardMaterial({
    map: TEX_WALL.map, bumpMap: TEX_WALL.bump, bumpScale: 0.08,
    roughness: 0.9, metalness: 0.0
  });
  var M_WOOD = TEX_WOOD.map(function (t) {
    return new THREE.MeshStandardMaterial({
      map: t.map, bumpMap: t.bump, bumpScale: 0.05,
      roughness: 0.85, metalness: 0.0
    });
  });
  var M_METAL = new THREE.MeshStandardMaterial({
    map: TEX_METAL.map, bumpMap: TEX_METAL.bump, bumpScale: 0.04,
    roughness: 0.45, metalness: 0.7
  });
  var M_SAND = new THREE.MeshStandardMaterial({ color: 0xbfa878, roughness: 0.96, metalness: 0 });
  var M_ROCK = new THREE.MeshStandardMaterial({ color: 0x7d7669, roughness: 0.95, metalness: 0, flatShading: true });
  var M_HILL = new THREE.MeshStandardMaterial({ color: 0x8b8069, roughness: 1, metalness: 0, flatShading: true });

  [M_FLOOR, M_WALL, M_METAL, M_SAND, M_ROCK, M_HILL].forEach(function (m) { m.envMapIntensity = 0.5; });
  M_WOOD.forEach(function (m) { m.envMapIntensity = 0.45; });

  function addBlock(x, y, z, w, h, d, mat, solid) {
    var mesh = new THREE.Mesh(new THREE.BoxGeometry(w, h, d), mat);
    mesh.position.set(x, y, z);
    mesh.castShadow = true;
    mesh.receiveShadow = true;
    scene.add(mesh);
    if (solid !== false) obstacles.push({ x: x, z: z, hw: w / 2, hd: d / 2, top: y + h / 2 });
    return mesh;
  }

  var floor = new THREE.Mesh(new THREE.PlaneGeometry(ARENA * 2, ARENA * 2), M_FLOOR);
  floor.rotation.x = -Math.PI / 2;
  floor.receiveShadow = true;
  scene.add(floor);

  addBlock(0, 4.5, -ARENA, ARENA * 2, 9, 2, M_WALL);
  addBlock(0, 4.5, ARENA, ARENA * 2, 9, 2, M_WALL);
  addBlock(-ARENA, 4.5, 0, 2, 9, ARENA * 2, M_WALL);
  addBlock(ARENA, 4.5, 0, 2, 9, ARENA * 2, M_WALL);

  // 出生点附近保持开阔，正前方不挡东西
  var LAYOUT = [
    [-17, -17, 5, 7, 5], [17, -17, 5, 7, 5],
    [-17, 17, 5, 7, 5], [17, 17, 5, 7, 5],
    [-11, -4, 3, 2, 3], [11, -4, 3, 2, 3],
    [-11, 6, 3, 2, 3], [11, 6, 3, 2, 3],
    [0, -13, 8, 2.2, 3], [0, 13, 8, 2.2, 3],
    [-26, 0, 3, 3.2, 12], [26, 0, 3, 3.2, 12],
    [-6, -26, 12, 3.2, 3],
    [-20, 28, 6, 2.4, 4], [20, 30, 8, 3.2, 4],
    [-30, -12, 2.4, 1.6, 2.4], [30, 12, 2.4, 1.6, 2.4],
    [-32, 14, 2.4, 1.6, 2.4], [32, -14, 2.4, 1.6, 2.4]
  ];
  for (var i = 0; i < LAYOUT.length; i++) {
    var L = LAYOUT[i];
    addBlock(L[0], L[3] / 2, L[1], L[2], L[3], L[4], M_WOOD[i % 3]);
  }

  /* ---------- 环境道具：油桶 / 沙袋 / 岩石 / 远山 ---------- */
  var DRUM_GEO = new THREE.CylinderGeometry(0.42, 0.42, 1.15, 16, 1);
  var DRUMS = [
    [-36, -30], [-38, 7], [34, -32], [37, 21],
    [-13, 33], [27, 33], [-35, -9], [9, -34]
  ];
  for (var dI = 0; dI < DRUMS.length; dI++) {
    var dm = new THREE.Mesh(DRUM_GEO, M_METAL);
    dm.position.set(DRUMS[dI][0], 0.58, DRUMS[dI][1]);
    dm.rotation.y = Math.random() * 6.28;
    dm.castShadow = true; dm.receiveShadow = true;
    scene.add(dm);
    obstacles.push({ x: DRUMS[dI][0], z: DRUMS[dI][1], hw: 0.55, hd: 0.55 });
  }

  var SAND_GEO = new THREE.BoxGeometry(0.8, 0.32, 0.5);
  function sandbagStack(cx, cz, rows, cols, rotY) {
    var g = new THREE.Group();
    for (var r = 0; r < rows; r++) {
      for (var c = 0; c < cols; c++) {
        var b = new THREE.Mesh(SAND_GEO, M_SAND);
        b.position.set((c - (cols - 1) / 2) * 0.82 + (r % 2) * 0.2, 0.16 + r * 0.31, 0);
        b.rotation.y = (Math.random() - 0.5) * 0.18;
        b.castShadow = true; b.receiveShadow = true;
        g.add(b);
      }
    }
    g.position.set(cx, 0, cz);
    g.rotation.y = rotY;
    scene.add(g);
    obstacles.push({ x: cx, z: cz, hw: cols * 0.46, hd: 0.55 });
    return g;
  }
  sandbagStack(-13.5, 17.5, 3, 4, 0);
  sandbagStack(13.5, -18.5, 3, 4, 0);

  var ROCK_POS = [[-38, -34], [-39, 12], [35, -35], [39, 26], [-15, 36], [28, 36], [-37, -14], [10, -36]];
  for (var rI = 0; rI < ROCK_POS.length; rI++) {
    var rg = new THREE.IcosahedronGeometry(0.5 + Math.random() * 0.85, 0);
    var rm = new THREE.Mesh(rg, M_ROCK);
    rm.position.set(ROCK_POS[rI][0], 0.22, ROCK_POS[rI][1]);
    rm.scale.set(1, 0.55 + Math.random() * 0.5, 1);
    rm.rotation.set(Math.random(), Math.random(), Math.random());
    rm.castShadow = true; rm.receiveShadow = true;
    scene.add(rm);
  }

  for (var hI = 0; hI < 18; hI++) {
    var ang = (hI / 18) * 6.2832 + Math.random() * 0.22;
    var rad = 126 + Math.random() * 62;
    var hgt = 16 + Math.random() * 34;
    var hill = new THREE.Mesh(new THREE.ConeGeometry(24 + Math.random() * 24, hgt, 7, 1), M_HILL);
    hill.position.set(Math.cos(ang) * rad, hgt / 2 - 7, Math.sin(ang) * rad);
    hill.rotation.y = Math.random() * 6.28;
    scene.add(hill);
  }

  /* ==================================================================
     3. 玩家
     ================================================================== */
  var EYE = 1.72;
  var player = { pos: new THREE.Vector3(0, EYE, 34), vy: 0, onGround: true, hp: 100, maxHp: 100, radius: 0.45 };
  var yaw = 0, pitch = 0;

  function resolve(pos, radius) {
    pos.x = Math.max(-LIMIT, Math.min(LIMIT, pos.x));
    pos.z = Math.max(-LIMIT, Math.min(LIMIT, pos.z));
    for (var i = 0; i < obstacles.length; i++) {
      var o = obstacles[i];
      if (o.top && (pos.y - EYE) >= o.top - 0.15) continue;
      var dx = pos.x - o.x, dz = pos.z - o.z;
      var ox = o.hw + radius - Math.abs(dx);
      var oz = o.hd + radius - Math.abs(dz);
      if (ox > 0 && oz > 0) {
        if (ox < oz) pos.x += dx >= 0 ? ox : -ox;
        else pos.z += dz >= 0 ? oz : -oz;
      }
    }
  }

  /* ==================================================================
     4. 武器数据
     ================================================================== */
  var WEAPONS = [
    { key: 'ak47', name: 'AK47', cat: '突击步枪', mode: 'auto', dmg: 34, rpm: 600, mag: 30,
      reloadTime: 2.0, spread: 0.0075, recoil: 0.017, zoom: 0 },
    { key: 'm4a1', name: 'M4A1', cat: '突击步枪', mode: 'auto', dmg: 28, rpm: 750, mag: 30,
      reloadTime: 1.9, spread: 0.0060, recoil: 0.013, zoom: 0 },
    { key: 'scar', name: 'SCAR-H', cat: '战斗步枪', mode: 'auto', dmg: 46, rpm: 550, mag: 20,
      reloadTime: 2.3, spread: 0.0066, recoil: 0.022, zoom: 0 },
    { key: 'm7', name: 'M7', cat: '精确射手步枪', mode: 'semi', dmg: 62, rpm: 400, mag: 20,
      reloadTime: 2.1, spread: 0.0030, recoil: 0.024, zoom: 0 },
    { key: 'awm', name: 'AWM', cat: '狙击步枪', mode: 'bolt', dmg: 300, rpm: 48, mag: 5,
      reloadTime: 3.2, spread: 0.0006, recoil: 0.062, zoom: 22 },
    { key: 'm870', name: 'M870', cat: '霰弹枪', mode: 'pump', dmg: 26, rpm: 75, mag: 7,
      reloadTime: 3.4, spread: 0.052, recoil: 0.050, zoom: 0, pellets: 8 },
    { key: 'p90', name: 'P90', cat: '冲锋枪', mode: 'auto', dmg: 22, rpm: 900, mag: 50,
      reloadTime: 2.2, spread: 0.0105, recoil: 0.010, zoom: 0 },
    { key: 'mp5', name: 'MP5', cat: '冲锋枪', mode: 'auto', dmg: 24, rpm: 800, mag: 30,
      reloadTime: 2.0, spread: 0.0090, recoil: 0.011, zoom: 0 },
    { key: 'deagle', name: '沙漠之鹰', cat: '手枪', mode: 'semi', dmg: 95, rpm: 220, mag: 7,
      reloadTime: 2.0, spread: 0.0045, recoil: 0.048, zoom: 0 },
    { key: 'knife', name: '战术刀', cat: '近战', mode: 'melee', dmg: 150, rpm: 150, mag: 0,
      reloadTime: 0, spread: 0, recoil: 0.006, zoom: 0 }
  ];

  var ammoState = {};
  var curIdx = 0;

  /* ==================================================================
     5. 枪械模型（全部用方块拼）
     ================================================================== */
  var weaponHolder = new THREE.Group();
  weaponHolder.position.set(0.44, -0.30, -0.88);
  weaponHolder.rotation.y = 0.22;
  weaponHolder.scale.setScalar(0.94);

  // 武器单独一层：先画世界，清掉深度缓冲，再画武器 → 永远不会插进墙里
  var weaponScene = new THREE.Scene();
  weaponScene.add(new THREE.HemisphereLight(0xffffff, 0x445566, 0.34));
  var weaponSun = new THREE.DirectionalLight(0xfff2dc, 0.34);
  weaponSun.position.set(0.6, 1.2, 0.8);
  weaponScene.add(weaponSun);
  weaponScene.add(new THREE.AmbientLight(0xffffff, 0.05));
  if (ENV_TEX) weaponScene.environment = ENV_TEX;
  var weaponCamera = new THREE.PerspectiveCamera(78, window.innerWidth / window.innerHeight, 0.01, 10);
  weaponScene.add(weaponHolder);

  var MAT = {
    dark:   new THREE.MeshStandardMaterial({ color: 0x24282e, roughness: 0.58, metalness: 0.40 }),
    dark2:  new THREE.MeshStandardMaterial({ color: 0x171a1f, roughness: 0.46, metalness: 0.55 }),
    steel:  new THREE.MeshStandardMaterial({ color: 0x9aa1ab, roughness: 0.28, metalness: 0.94 }),
    wood:   new THREE.MeshStandardMaterial({ color: 0x6f4520, roughness: 0.74, metalness: 0.0 }),
    olive:  new THREE.MeshStandardMaterial({ color: 0x3b4a36, roughness: 0.76, metalness: 0.08 }),
    gray:   new THREE.MeshStandardMaterial({ color: 0x6a6f76, roughness: 0.40, metalness: 0.75 }),
    blade:  new THREE.MeshStandardMaterial({ color: 0xd6dce6, roughness: 0.10, metalness: 1.0 }),
    tan:    new THREE.MeshStandardMaterial({ color: 0x8f8266, roughness: 0.74, metalness: 0.10 }),
    poly:   new THREE.MeshStandardMaterial({ color: 0x1c2024, roughness: 0.86, metalness: 0.06 }),
    chrome: new THREE.MeshStandardMaterial({ color: 0xc6ced8, roughness: 0.16, metalness: 1.0 }),
    green:  new THREE.MeshBasicMaterial({ color: 0x7cf0b0 })
  };
  for (var mkKey in MAT) { if (MAT[mkKey].isMeshStandardMaterial) MAT[mkKey].envMapIntensity = 0.22; }

  function mk(parent, w, h, d, x, y, z, mat, rx, ry, rz) {
    var m = new THREE.Mesh(new THREE.BoxGeometry(w, h, d), mat);
    m.position.set(x, y, z);
    if (rx) m.rotation.x = rx;
    if (ry) m.rotation.y = ry;
    if (rz) m.rotation.z = rz;
    parent.add(m);
    return m;
  }

  function cyl(parent, r, len, x, y, z, mat, axis) {
    var m = new THREE.Mesh(new THREE.CylinderGeometry(r, r, len, 14, 1), mat);
    if (axis === 'z') m.rotation.x = Math.PI / 2;
    else if (axis === 'x') m.rotation.z = Math.PI / 2;
    m.position.set(x, y, z);
    parent.add(m);
    return m;
  }

  /* ---------- AK47 ---------- */
  var ak47 = new THREE.Group();
  mk(ak47, 0.100, 0.118, 0.44, 0, 0, -0.30, MAT.dark);
  mk(ak47, 0.092, 0.030, 0.40, 0, 0.070, -0.31, MAT.dark2);
  mk(ak47, 0.030, 0.016, 0.34, 0, 0.090, -0.31, MAT.dark);
  mk(ak47, 0.078, 0.150, 0.25, 0, 0.004, 0.01, MAT.wood);
  mk(ak47, 0.070, 0.060, 0.24, 0, 0.028, -0.62, MAT.wood);
  mk(ak47, 0.070, 0.068, 0.24, 0, -0.030, -0.62, MAT.wood);
  cyl(ak47, 0.019, 0.52, 0, 0.012, -0.94, MAT.steel, 'z');
  cyl(ak47, 0.013, 0.32, 0, 0.050, -0.74, MAT.steel, 'z');
  mk(ak47, 0.030, 0.056, 0.028, 0, 0.086, -1.12, MAT.dark2);
  mk(ak47, 0.026, 0.026, 0.026, 0, 0.110, -1.13, MAT.dark2);
  mk(ak47, 0.042, 0.024, 0.030, 0, 0.088, -0.44, MAT.dark2);
  mk(ak47, 0.072, 0.150, 0.098, 0, -0.150, -0.30, MAT.dark, 0.20);
  mk(ak47, 0.070, 0.120, 0.092, 0, -0.268, -0.345, MAT.dark, 0.48);
  mk(ak47, 0.076, 0.028, 0.100, 0, -0.312, -0.398, MAT.dark2, 0.48);
  mk(ak47, 0.078, 0.148, 0.090, 0, -0.126, -0.02, MAT.wood, 0.24);
  mk(ak47, 0.018, 0.030, 0.018, 0, 0.098, -0.52, MAT.green);

  /* ---------- M4A1 ---------- */
  var m4a1 = new THREE.Group();
  mk(m4a1, 0.092, 0.092, 0.40, 0, 0.022, -0.28, MAT.poly);
  mk(m4a1, 0.088, 0.070, 0.24, 0, -0.042, -0.22, MAT.dark);
  mk(m4a1, 0.078, 0.080, 0.32, 0, 0.010, -0.62, MAT.poly);
  for (var m4i = 0; m4i < 5; m4i++) {
    mk(m4a1, 0.084, 0.011, 0.018, 0, 0.010, -0.50 - m4i * 0.055, MAT.dark2);
  }
  cyl(m4a1, 0.016, 0.40, 0, 0.014, -0.98, MAT.steel, 'z');
  cyl(m4a1, 0.024, 0.070, 0, 0.014, -1.19, MAT.dark2, 'z');
  mk(m4a1, 0.050, 0.018, 0.32, 0, 0.080, -0.30, MAT.dark2);
  mk(m4a1, 0.040, 0.058, 0.030, 0, 0.106, -0.44, MAT.dark2);
  mk(m4a1, 0.030, 0.068, 0.028, 0, 0.084, -0.80, MAT.dark2);
  cyl(m4a1, 0.024, 0.09, 0, 0.012, -0.015, MAT.dark2, 'z');
  mk(m4a1, 0.072, 0.092, 0.22, 0, 0.014, 0.10, MAT.poly);
  mk(m4a1, 0.058, 0.198, 0.092, 0, -0.158, -0.22, MAT.dark, 0.10);
  mk(m4a1, 0.062, 0.028, 0.098, 0, -0.258, -0.230, MAT.dark2, 0.10);
  mk(m4a1, 0.052, 0.140, 0.085, 0, -0.112, 0.02, MAT.poly, 0.32);
  mk(m4a1, 0.017, 0.026, 0.017, 0, 0.094, -0.50, MAT.green);

  /* ---------- SCAR-H ---------- */
  var scar = new THREE.Group();
  mk(scar, 0.100, 0.110, 0.50, 0, 0.010, -0.32, MAT.tan);
  mk(scar, 0.088, 0.086, 0.30, 0, 0.006, -0.68, MAT.tan);
  mk(scar, 0.092, 0.028, 0.26, 0, 0.068, -0.66, MAT.dark2);
  cyl(scar, 0.018, 0.44, 0, 0.012, -1.00, MAT.dark2, 'z');
  cyl(scar, 0.026, 0.080, 0, 0.012, -1.25, MAT.dark2, 'z');
  mk(scar, 0.082, 0.112, 0.24, 0, 0.004, 0.10, MAT.tan);
  mk(scar, 0.056, 0.070, 0.10, 0, -0.010, -0.04, MAT.dark2);
  mk(scar, 0.062, 0.220, 0.100, 0, -0.168, -0.26, MAT.dark2, 0.06);
  mk(scar, 0.054, 0.150, 0.086, 0, -0.118, 0.03, MAT.tan, 0.30);
  mk(scar, 0.040, 0.030, 0.030, 0, 0.102, -0.90, MAT.dark2);
  mk(scar, 0.019, 0.026, 0.018, 0, 0.110, -0.50, MAT.green);

  /* ---------- M7 ---------- */
  var m7 = new THREE.Group();
  mk(m7, 0.100, 0.108, 0.52, 0, 0, -0.30, MAT.olive);
  cyl(m7, 0.017, 0.54, 0, 0.014, -0.95, MAT.dark2, 'z');
  mk(m7, 0.076, 0.078, 0.34, 0, 0.004, -0.66, MAT.olive);
  mk(m7, 0.084, 0.020, 0.30, 0, 0.052, -0.66, MAT.dark2);
  mk(m7, 0.070, 0.190, 0.100, 0, -0.148, -0.26, MAT.dark2, 0.10);
  mk(m7, 0.078, 0.145, 0.088, 0, -0.124, -0.02, MAT.dark2, 0.28);
  mk(m7, 0.090, 0.118, 0.22, 0, -0.004, 0.06, MAT.olive);
  mk(m7, 0.070, 0.066, 0.30, 0, 0.104, -0.34, MAT.dark2);
  mk(m7, 0.096, 0.096, 0.055, 0, 0.104, -0.52, MAT.dark2);
  mk(m7, 0.086, 0.086, 0.045, 0, 0.104, -0.16, MAT.dark2);
  mk(m7, 0.020, 0.020, 0.020, 0, 0.146, -0.36, MAT.green);

  /* ---------- AWM ---------- */
  var awm = new THREE.Group();
  mk(awm, 0.092, 0.108, 0.60, 0, 0, -0.36, MAT.olive);
  cyl(awm, 0.020, 0.68, 0, 0.010, -1.02, MAT.dark2, 'z');
  cyl(awm, 0.028, 0.09, 0, 0.010, -1.38, MAT.dark2, 'z');
  mk(awm, 0.092, 0.145, 0.24, 0, -0.010, 0.09, MAT.olive);
  mk(awm, 0.076, 0.078, 0.38, 0, 0.124, -0.34, MAT.dark2);
  mk(awm, 0.098, 0.098, 0.060, 0, 0.124, -0.56, MAT.dark2);
  mk(awm, 0.088, 0.088, 0.048, 0, 0.124, -0.14, MAT.dark2);
  mk(awm, 0.072, 0.175, 0.088, 0, -0.138, -0.12, MAT.dark2, 0.06);
  mk(awm, 0.058, 0.118, 0.090, 0, -0.138, -0.32, MAT.dark2, 0.30);
  mk(awm, 0.014, 0.014, 0.016, 0.058, 0.030, -0.60, MAT.steel);
  mk(awm, 0.010, 0.140, 0.010, 0.030, -0.090, -1.12, MAT.dark2, 0, 0, 0.20);
  mk(awm, 0.010, 0.140, 0.010, -0.030, -0.090, -1.12, MAT.dark2, 0, 0, -0.20);
  mk(awm, 0.016, 0.016, 0.016, 0, 0.170, -0.34, MAT.green);

  /* ---------- M870 霰弹枪 ---------- */
  var m870 = new THREE.Group();
  mk(m870, 0.090, 0.108, 0.28, 0, 0, -0.20, MAT.dark);
  cyl(m870, 0.023, 0.78, 0, 0.036, -0.68, MAT.dark2, 'z');
  cyl(m870, 0.018, 0.60, 0, -0.030, -0.60, MAT.dark2, 'z');
  mk(m870, 0.080, 0.070, 0.22, 0, -0.012, -0.58, MAT.wood);
  mk(m870, 0.082, 0.044, 0.20, 0, 0.024, -0.56, MAT.wood);
  mk(m870, 0.080, 0.132, 0.26, 0, -0.008, 0.09, MAT.wood);
  mk(m870, 0.056, 0.128, 0.080, 0, -0.108, 0.01, MAT.wood, 0.22);
  mk(m870, 0.028, 0.028, 0.028, 0, 0.070, -1.02, MAT.chrome);
  mk(m870, 0.018, 0.024, 0.018, 0, 0.068, -0.44, MAT.green);

  /* ---------- P90 ---------- */
  var p90 = new THREE.Group();
  mk(p90, 0.112, 0.142, 0.50, 0, 0, -0.24, MAT.gray);
  mk(p90, 0.052, 0.052, 0.26, 0, 0.016, -0.60, MAT.dark2);
  mk(p90, 0.124, 0.052, 0.17, 0, -0.112, -0.10, MAT.dark2);
  mk(p90, 0.072, 0.056, 0.10, 0, 0.092, -0.22, MAT.dark2);
  mk(p90, 0.070, 0.150, 0.085, 0, -0.130, -0.02, MAT.gray);
  mk(p90, 0.090, 0.016, 0.16, 0, -0.076, -0.30, MAT.steel);
  mk(p90, 0.070, 0.014, 0.30, 0, 0.072, -0.30, MAT.dark2);
  mk(p90, 0.018, 0.024, 0.018, 0, 0.070, -0.44, MAT.green);

  /* ---------- MP5 ---------- */
  var mp5 = new THREE.Group();
  mk(mp5, 0.086, 0.100, 0.34, 0, 0.012, -0.22, MAT.poly);
  mk(mp5, 0.060, 0.062, 0.16, 0, 0.020, -0.46, MAT.dark2);
  cyl(mp5, 0.015, 0.20, 0, 0.018, -0.62, MAT.steel, 'z');
  mk(mp5, 0.070, 0.014, 0.22, 0, 0.066, -0.30, MAT.dark2);
  mk(mp5, 0.036, 0.028, 0.030, 0, 0.086, -0.56, MAT.dark2);
  mk(mp5, 0.058, 0.165, 0.090, 0, -0.148, -0.26, MAT.dark, 0.16);
  mk(mp5, 0.056, 0.125, 0.086, 0, -0.262, -0.300, MAT.dark, 0.44);
  mk(mp5, 0.054, 0.118, 0.078, 0, -0.098, 0.00, MAT.poly, 0.30);
  cyl(mp5, 0.011, 0.13, 0.026, 0.012, 0.095, MAT.steel, 'z');
  cyl(mp5, 0.011, 0.13, -0.026, 0.012, 0.095, MAT.steel, 'z');
  mk(mp5, 0.066, 0.066, 0.024, 0, 0.012, 0.160, MAT.dark2);
  mk(mp5, 0.017, 0.024, 0.017, 0, 0.076, -0.44, MAT.green);

  /* ---------- 沙漠之鹰 ---------- */
  var deagle = new THREE.Group();
  mk(deagle, 0.056, 0.078, 0.30, 0, 0.030, -0.20, MAT.chrome);
  mk(deagle, 0.062, 0.026, 0.24, 0, 0.070, -0.20, MAT.dark2);
  mk(deagle, 0.052, 0.060, 0.20, 0, -0.018, -0.18, MAT.dark);
  cyl(deagle, 0.019, 0.16, 0, 0.030, -0.40, MAT.chrome, 'z');
  mk(deagle, 0.020, 0.020, 0.020, 0, 0.060, -0.34, MAT.steel);
  mk(deagle, 0.048, 0.150, 0.080, 0, -0.108, -0.02, MAT.dark, 0.28);
  mk(deagle, 0.038, 0.046, 0.058, 0, -0.050, -0.10, MAT.dark2);
  mk(deagle, 0.014, 0.020, 0.014, 0, 0.076, -0.30, MAT.green);
  deagle.scale.setScalar(0.96);

  /* ---------- 战术刀 ---------- */
  var knife = new THREE.Group();
  mk(knife, 0.020, 0.094, 0.36, 0, 0.030, -0.44, MAT.blade);
  mk(knife, 0.024, 0.024, 0.10, 0, 0.030, -0.66, MAT.blade, 0.7);
  mk(knife, 0.038, 0.052, 0.18, 0, 0.014, -0.17, MAT.dark);
  mk(knife, 0.042, 0.070, 0.030, 0, 0.020, -0.27, MAT.steel);
  knife.rotation.z = -0.10;
  knife.position.set(0.02, -0.02, 0.05);

  var weaponModels = [ak47, m4a1, scar, m7, awm, m870, p90, mp5, deagle, knife];
  for (var wm = 0; wm < weaponModels.length; wm++) {
    weaponModels[wm].visible = (wm === 0);
    weaponHolder.add(weaponModels[wm]);
  }

  var gunBaseZ = -0.88;
  var gunBaseY = -0.30;
  var gunBaseX = 0.44;
  var gunYaw = 0.22;
  var gunRecoil = 0;

  /* ==================================================================
     6. 敌人
     ================================================================== */
  var enemies = [];

  /* ---------- 可爱小怪：圆滚滚的身体 + 大眼睛 + 腮红 ---------- */
  var PET_GEO = {
    body:  new THREE.SphereGeometry(0.62, 22, 16),
    belly: new THREE.SphereGeometry(0.42, 18, 14),
    eyeW:  new THREE.SphereGeometry(0.165, 16, 12),
    pupil: new THREE.SphereGeometry(0.088, 14, 10),
    glare: new THREE.SphereGeometry(0.032, 10, 8),
    cheek: new THREE.SphereGeometry(0.09, 12, 10),
    mouth: new THREE.SphereGeometry(0.062, 12, 10),
    foot:  new THREE.SphereGeometry(0.15, 12, 10),
    ear:   new THREE.ConeGeometry(0.14, 0.28, 12)
  };

  function petMat(color, rough) {
    var m = new THREE.MeshStandardMaterial({ color: color, roughness: rough || 0.7, metalness: 0 });
    m.envMapIntensity = 0.45;
    return m;
  }

  var PET_PAL = [
    { body: petMat(0x8fe3a8), belly: petMat(0xeafff1), cheek: petMat(0xff9db4) },
    { body: petMat(0x9fd4ff), belly: petMat(0xeaf5ff), cheek: petMat(0xffa8c4) },
    { body: petMat(0xffc98f), belly: petMat(0xfff2e2), cheek: petMat(0xff9a9a) },
    { body: petMat(0xc7b3ff), belly: petMat(0xf1ecff), cheek: petMat(0xffa6d8) }
  ];
  var PET_BOSS = { body: petMat(0xff8f8f), belly: petMat(0xffeaea), cheek: petMat(0xd93b3b) };
  var PET_SPIKE = { body: petMat(0xff9d7a), belly: petMat(0xffe6d6), cheek: petMat(0xd94a4a) };
  var PET_TANK = { body: petMat(0x9aa4ae), belly: petMat(0xe4ebf0), cheek: petMat(0x7f8b96) };
  var PET_GHOST = { body: petMat(0xd8e8ff), belly: petMat(0xffffff), cheek: petMat(0xbcd6f0) };
  var PET_EYE_W = petMat(0xffffff, 0.25);
  var PET_EYE_B = petMat(0x2a2438, 0.3);

  function createEnemy(x, z, hp, speed, cfg) {
    cfg = cfg || {};
    var size = cfg.size || 1;
    var root = new THREE.Group();
    var pal = PET_PAL[(Math.random() * PET_PAL.length) | 0];
    if (cfg.boss) pal = PET_BOSS;
    else if (cfg.kind === 'spiky') pal = PET_SPIKE;
    else if (cfg.kind === 'tank') pal = PET_TANK;
    else if (cfg.kind === 'ghost') pal = PET_GHOST;

    function put(geo, mat, px, py, pz, sx, sy, sz) {
      var m = new THREE.Mesh(geo, mat);
      m.position.set(px, py, pz);
      if (sx !== undefined) m.scale.set(sx, sy, sz);
      m.castShadow = true;
      root.add(m);
      return m;
    }

    // 圆滚滚的身体
    put(PET_GEO.body, pal.body, 0, 0.62, 0, 1, 0.94, 1);
    // 浅色肚皮
    put(PET_GEO.belly, pal.belly, 0, 0.50, 0.24, 1, 0.92, 0.62);

    // 大眼睛：眼白 + 瞳孔 + 高光
    function eye(sx) {
      put(PET_GEO.eyeW, PET_EYE_W, sx, 0.74, 0.44, 1, 1.1, 0.72);
      put(PET_GEO.pupil, PET_EYE_B, sx, 0.74, 0.56);
      put(PET_GEO.glare, PET_EYE_W, sx + 0.045, 0.785, 0.60);
    }
    eye(-0.22); eye(0.22);

    // 腮红
    put(PET_GEO.cheek, pal.cheek, -0.40, 0.50, 0.46, 1, 0.72, 0.4);
    put(PET_GEO.cheek, pal.cheek, 0.40, 0.50, 0.46, 1, 0.72, 0.4);

    // 小嘴
    put(PET_GEO.mouth, PET_EYE_B, 0, 0.54, 0.585, 1.35, 0.55, 0.4);

    // 小脚
    put(PET_GEO.foot, pal.body, -0.26, 0.11, 0.08, 1, 0.55, 1.25);
    put(PET_GEO.foot, pal.body, 0.26, 0.11, 0.08, 1, 0.55, 1.25);

    // 两只小耳朵
    var e1 = put(PET_GEO.ear, pal.body, -0.26, 1.10, 0, 1, 1, 1);
    e1.rotation.z = 0.30;
    var e2 = put(PET_GEO.ear, pal.body, 0.26, 1.10, 0, 1, 1, 1);
    e2.rotation.z = -0.30;

    // 尖刺怪：头顶一圈小刺
    if (cfg.kind === 'spiky') {
      for (var q = 0; q < 6; q++) {
        var ang = (q / 6) * Math.PI * 2;
        var sp2 = new THREE.Mesh(PET_GEO.ear, PET_EYE_B);
        sp2.castShadow = true;
        sp2.scale.set(0.5, 0.62, 0.5);
        sp2.position.set(Math.cos(ang) * 0.40, 0.92, Math.sin(ang) * 0.40);
        sp2.rotation.z = -Math.cos(ang) * 0.9;
        sp2.rotation.x = Math.sin(ang) * 0.9;
        root.add(sp2);
      }
    }

    root.position.set(x, 0, z);
    root.scale.setScalar(size);
    scene.add(root);

    var en = {
      mesh: root, hp: hp, maxHp: hp, speed: speed, size: size,
      phase: Math.random() * 6.28, dead: false, side: Math.random() < 0.5 ? -1 : 1,
      dps: cfg.dps || 16, hitT: 0, boss: !!cfg.boss, skill: cfg.skill || null
    };
    root.userData.enemy = en;
    enemies.push(en);
    return en;
  }


  /* ==================================================================
     6.5 联机 AI 角色（方块小人 + 头顶名字 + 说话气泡）
     ================================================================== */
  var BOT_GEO = null;
  var BOT_SKIN = [0xf3cbaa, 0xe6b088, 0xc98f68, 0x9c6644];
  var BOT_SHIRT = ['#7cf0b0', '#7cc4ff', '#ffb27c', '#ff9ad5', '#c7b3ff', '#ffd166', '#9be7ff', '#ff8f8f'];

  function botGeo() {
    if (BOT_GEO) return BOT_GEO;
    BOT_GEO = {
      head: new THREE.BoxGeometry(0.46, 0.46, 0.46),
      body: new THREE.BoxGeometry(0.5, 0.62, 0.28),
      arm: new THREE.BoxGeometry(0.15, 0.56, 0.16),
      leg: new THREE.BoxGeometry(0.19, 0.62, 0.2),
      eye: new THREE.BoxGeometry(0.08, 0.08, 0.02),
      cap: new THREE.BoxGeometry(0.49, 0.09, 0.49),
      gun: new THREE.BoxGeometry(0.09, 0.11, 0.6)
    };
    return BOT_GEO;
  }
  function botMat(c) {
    var m = new THREE.MeshStandardMaterial({ color: c, roughness: 0.78, metalness: 0 });
    m.envMapIntensity = 0.35;
    return m;
  }
  function botNameSprite(name, teamCol) {
    var c = document.createElement('canvas');
    c.width = 256; c.height = 64;
    var g = c.getContext('2d');
    g.fillStyle = 'rgba(8,12,18,.72)';
    g.beginPath();
    if (g.roundRect) g.roundRect(4, 10, 248, 38, 9); else g.rect(4, 10, 248, 38);
    g.fill();
    g.strokeStyle = teamCol; g.lineWidth = 2; g.stroke();
    g.font = 'bold 23px "Microsoft YaHei", system-ui, sans-serif';
    g.textAlign = 'center'; g.textBaseline = 'middle';
    g.fillStyle = '#ffffff';
    g.fillText(name, 128, 29, 230);
    var tex = new THREE.CanvasTexture(c);
    tex.minFilter = THREE.LinearFilter;
    var sp = new THREE.Sprite(new THREE.SpriteMaterial({
      map: tex, transparent: true, depthTest: false, depthWrite: false
    }));
    sp.scale.set(2.0, 0.5, 1);
    sp.position.y = 2.42;
    sp.renderOrder = 6;
    return sp;
  }
  function botBubble(text) {
    var c = document.createElement('canvas');
    c.width = 512; c.height = 128;
    var g = c.getContext('2d');
    g.fillStyle = 'rgba(255,255,255,.95)';
    g.beginPath();
    if (g.roundRect) g.roundRect(6, 4, 500, 84, 18); else g.rect(6, 4, 500, 84);
    g.fill();
    g.beginPath();
    g.moveTo(238, 86); g.lineTo(274, 86); g.lineTo(256, 114); g.closePath();
    g.fill();
    g.fillStyle = '#12202c';
    g.font = 'bold 29px "Microsoft YaHei", system-ui, sans-serif';
    g.textAlign = 'center'; g.textBaseline = 'middle';
    g.fillText(text, 256, 46, 470);
    var tex = new THREE.CanvasTexture(c);
    tex.minFilter = THREE.LinearFilter;
    var sp = new THREE.Sprite(new THREE.SpriteMaterial({
      map: tex, transparent: true, depthTest: false, depthWrite: false
    }));
    sp.scale.set(2.7, 0.68, 1);
    sp.position.y = 3.0;
    sp.renderOrder = 7;
    return sp;
  }

  function createBotEnemy(x, z, hp, speed, name, charIdx, ally) {
    var ci = (charIdx == null) ? ((Math.random() * CHARS.length) | 0) : charIdx;
    var useChar = CHARS[ci] && Math.random() < 0.6;
    var shirt = useChar ? CHARS[ci].col : BOT_SHIRT[(Math.random() * BOT_SHIRT.length) | 0];
    var shirtHex = new THREE.Color(shirt).getHex();
    if (ci === 2) { hp *= 1.35; speed *= 0.9; }
    else if (ci === 1) { hp *= 0.85; speed *= 1.15; }
    var skin = BOT_SKIN[(Math.random() * BOT_SKIN.length) | 0];
    var g = botGeo();
    var root = new THREE.Group();
    var bodyM = botMat(shirtHex), skinM = botMat(skin), darkM = botMat(0x2b3442);

    var head = new THREE.Mesh(g.head, skinM);
    head.position.y = 1.57; head.castShadow = true; root.add(head);

    var eyeL = new THREE.Mesh(g.eye, botMat(0x18202b));
    eyeL.position.set(-0.1, 1.61, 0.236); root.add(eyeL);
    var eyeR = new THREE.Mesh(g.eye, botMat(0x18202b));
    eyeR.position.set(0.1, 1.61, 0.236); root.add(eyeR);

    var cap = new THREE.Mesh(g.cap, darkM);
    cap.position.y = 1.79; cap.castShadow = true; root.add(cap);

    var body = new THREE.Mesh(g.body, bodyM);
    body.position.y = 1.03; body.castShadow = true; root.add(body);

    var armL = new THREE.Mesh(g.arm, skinM);
    armL.position.set(-0.325, 1.02, 0); armL.castShadow = true; root.add(armL);
    var armR = new THREE.Mesh(g.arm, skinM);
    armR.position.set(0.325, 1.02, 0); armR.castShadow = true; root.add(armR);

    var legL = new THREE.Mesh(g.leg, darkM);
    legL.position.set(-0.135, 0.31, 0); legL.castShadow = true; root.add(legL);
    var legR = new THREE.Mesh(g.leg, darkM);
    legR.position.set(0.135, 0.31, 0); legR.castShadow = true; root.add(legR);

    var gun = new THREE.Mesh(g.gun, botMat(0x1b1f24));
    gun.position.set(0.36, 1.12, 0.26); root.add(gun);

    var ring = new THREE.Mesh(new THREE.TorusGeometry(0.6, 0.06, 8, 24),
      new THREE.MeshBasicMaterial({ color: ally ? 0xff6b6b : 0x4ea8ff }));
    ring.rotation.x = Math.PI / 2; ring.position.y = 0.045; root.add(ring);

    root.add(botNameSprite(name, ally ? '#ff9b9b' : shirt));

    root.position.set(x, 0, z);
    scene.add(root);

    var en = {
      mesh: root, hp: hp, maxHp: hp, speed: speed, size: 1,
      phase: Math.random() * 6.28, dead: false, side: Math.random() < 0.5 ? -1 : 1,
      dps: 16, hitT: 0, boss: false, skill: null,
      botName: name, charIdx: ci, animT: Math.random() * 6, team: ally ? 'red' : 'blue',
      fireCd: 0.6 + Math.random(), strafeT: 0, strafeDir: 1, hold: false,
      targetT: 0, tgt: null, respawnT: 0, ally: !!ally,
      botParts: { armL: armL, armR: armR, legL: legL, legR: legR }
    };
    root.userData.enemy = en;
    if (!ally) enemies.push(en);
    return en;
  }

  /* ---------- 联机 AI：真人式走位 + 端枪射击 ---------- */
  var MP_ALLIES = [];
  var MP_LOS_H = 1.25;

  function mpAnimateBot(en, dt, moving) {
    if (!en.botParts || en.dead) return;
    var dxm = en.lastX === undefined ? 0 : Math.abs(en.mesh.position.x - en.lastX);
    var dzm = en.lastZ === undefined ? 0 : Math.abs(en.mesh.position.z - en.lastZ);
    var walk = moving || (dxm + dzm) > 0.012;
    en.lastX = en.mesh.position.x; en.lastZ = en.mesh.position.z;
    en.animT += dt * (walk ? 10 : 2.2);
    var sw = Math.sin(en.animT) * (walk ? 0.62 : 0.06);
    en.botParts.legL.rotation.x = sw;
    en.botParts.legR.rotation.x = -sw;
    en.botParts.armL.rotation.x = -sw * 0.8;
    en.botParts.armR.rotation.x = 0.35 + sw * 0.2;
    if (en.hitT > 0) en.hitT -= dt;
  }

  function mpLOS(x1, z1, x2, z2) {
    var steps = 14;
    for (var i = 1; i < steps; i++) {
      var t = i / steps;
      var x = x1 + (x2 - x1) * t;
      var z = z1 + (z2 - z1) * t;
      for (var o = 0; o < obstacles.length; o++) {
        var ob = obstacles[o];
        if (!ob.top || ob.top < 1.4) continue;
        if (x > ob.x - ob.hw && x < ob.x + ob.hw && z > ob.z - ob.hd && z < ob.z + ob.hd) return false;
      }
    }
    return true;
  }

  var MP_MUZZLE_GEO = null, MP_MUZZLE_MAT = null;
  function mpMuzzle(x, z) {
    if (!MP_MUZZLE_GEO) {
      MP_MUZZLE_GEO = new THREE.SphereGeometry(0.17, 8, 6);
      MP_MUZZLE_MAT = new THREE.MeshBasicMaterial({ color: 0xffd166 });
    }
    var m = new THREE.Mesh(MP_MUZZLE_GEO, MP_MUZZLE_MAT);
    m.position.set(x, 1.35, z);
    scene.add(m);
    setTimeout(function () { scene.remove(m); }, 55);
  }

  function mpTracer(x1, z1, x2, z2) {
    var g = new THREE.BufferGeometry().setFromPoints([
      new THREE.Vector3(x1, 1.32, z1), new THREE.Vector3(x2, 1.3, z2)
    ]);
    var line = new THREE.Line(g, new THREE.LineBasicMaterial({
      color: 0xffe08a, transparent: true, opacity: 0.85
    }));
    scene.add(line);
    setTimeout(function () {
      scene.remove(line);
      g.dispose();
      line.material.dispose();
    }, 75);
  }

  function mpBotTarget(en) {
    if (en.targetT > 0) en.targetT -= 0.016;
    var tgt = en.tgt;
    var stale = !tgt || (tgt.obj && tgt.obj.dead) ||
      (tgt.isPlayer && (MATCH.dead || state !== 'playing'));
    if (tgt) {
      var ddx = tgt.x - en.mesh.position.x, ddz = tgt.z - en.mesh.position.z;
      if (Math.hypot(ddx, ddz) > 46) stale = true;
    }
    if (en.targetT <= 0) stale = true;

    if (!stale && tgt) {
      tgt.x = tgt.isPlayer ? player.pos.x : tgt.obj.mesh.position.x;
      tgt.z = tgt.isPlayer ? player.pos.z : tgt.obj.mesh.position.z;
      return tgt;
    }

    en.targetT = 1.8 + Math.random() * 1.6;
    var pAlive = !MATCH.dead && state === 'playing';
    var allies = [];
    for (var i = 0; i < MP_ALLIES.length; i++) if (!MP_ALLIES[i].dead) allies.push(MP_ALLIES[i]);

    if (pAlive && (Math.random() < 0.6 || !allies.length)) {
      en.tgt = { x: player.pos.x, z: player.pos.z, isPlayer: true };
      return en.tgt;
    }
    if (allies.length) {
      var a = allies[(Math.random() * allies.length) | 0];
      en.tgt = { x: a.mesh.position.x, z: a.mesh.position.z, obj: a };
      return en.tgt;
    }
    if (pAlive) {
      en.tgt = { x: player.pos.x, z: player.pos.z, isPlayer: true };
      return en.tgt;
    }
    en.tgt = null;
    return null;
  }

  function updateBotAI(en, dt) {
    if (en.dead || !MATCH.on || MATCH.ended) return;
    if (en.fireCd > 0) en.fireCd -= dt;
    if (en.strafeT > 0) en.strafeT -= dt;

    var tp = mpBotTarget(en);
    if (!tp) { mpAnimateBot(en, dt, 0); return; }

    var mx = en.mesh.position.x, mz = en.mesh.position.z;
    var dx = tp.x - mx, dz = tp.z - mz;
    var dist = Math.hypot(dx, dz) || 1;
    var nx = dx / dist, nz = dz / dist;

    if (en.strafeT <= 0) {
      en.strafeT = 0.9 + Math.random() * 1.5;
      en.strafeDir = Math.random() < 0.5 ? -1 : 1;
      en.hold = Math.random() < 0.22;
    }

    var mvx = 0, mvz = 0;
    if (dist > 18) { mvx += nx; mvz += nz; }
    else if (dist < 8) { mvx -= nx * 1.1; mvz -= nz * 1.1; }
    if (!en.hold) { mvx += -nz * en.strafeDir * 0.9; mvz += nx * en.strafeDir * 0.9; }
    mvx += -nz * en.strafeDir * 0.25;
    mvz += nx * en.strafeDir * 0.25;

    // 别挤在一起
    for (var j = 0; j < enemies.length; j++) {
      var o = enemies[j];
      if (o === en || o.dead || !o.botParts) continue;
      var sx = mx - o.mesh.position.x, sz = mz - o.mesh.position.z;
      var sd = Math.hypot(sx, sz);
      if (sd > 0.01 && sd < 1.5) { mvx += (sx / sd) * (1.5 - sd) * 1.4; mvz += (sz / sd) * (1.5 - sd) * 1.4; }
    }

    var ml = Math.hypot(mvx, mvz);
    var moving = 0;
    if (ml > 0.01) {
      var step = en.speed * 0.55 * dt;
      en.mesh.position.x += (mvx / ml) * step;
      en.mesh.position.z += (mvz / ml) * step;
      resolve(en.mesh.position, 0.55);
      moving = 1;
    }
    en.mesh.rotation.y = Math.atan2(dx, dz);
    mpAnimateBot(en, dt, moving);

    if (en.fireCd <= 0 && dist < 34) {
      if (mpLOS(mx, mz, tp.x, tp.z)) {
        en.fireCd = 1.2 + Math.random() * 0.9;
        mpTracer(mx + nx * 0.35, mz + nz * 0.35, tp.x, tp.z);
        mpMuzzle(mx + nx * 0.42, mz + nz * 0.42);
        if (dist < 30 && Math.random() < 0.35) soundShot(1.5, 0.10);
        if (Math.random() < 0.68) {
          if (tp.isPlayer) damagePlayer(3 + Math.random() * 4);
          else if (tp.obj && !tp.obj.dead) mpAllyHurt(tp.obj, 4 + Math.random() * 5, en.botName);
        }
      } else {
        en.fireCd = 0.35;
      }
    }
  }

  function mpAllyHit(en, dmg, ally) {
    if (!en || en.dead) return;
    en.hp -= dmg;
    en.hitT = 0.1;
    if (en.hp <= 0) {
      en.dead = true;
      scene.remove(en.mesh);
      MATCH.us++;
      var bp = mpFind('blue', en.botName);
      if (bp) bp.d++;
      if (ally && ally.roster) ally.roster.k++;
      mpFeed('我方·' + (ally ? ally.botName : '队友'), '蓝队·' + (en.botName || '小怪'));
      updateMpHud();
      checkMatchEnd();
      if (allDead()) pendingWave = 1.0;
    }
  }

  function mpAllyHurt(ally, dmg, shooter) {
    if (!ally || ally.dead) return;
    ally.hp -= dmg;
    ally.hitT = 0.12;
    if (ally.hp <= 0) {
      ally.dead = true;
      ally.respawnT = 6;
      ally.mesh.visible = false;
      MATCH.them++;
      if (ally.roster) ally.roster.d++;
      var nm = shooter || (mpRandOf('blue') ? mpRandOf('blue').name : '蓝队');
      mpFeed('蓝队·' + nm, '我方·' + ally.botName);
      updateMpHud();
      checkMatchEnd();
    }
  }

  function mpRespawnAlly(ally) {
    ally.dead = false;
    ally.hp = ally.maxHp;
    ally.mesh.visible = true;
    var ang = Math.random() * Math.PI * 2;
    var px = player.pos.x + Math.cos(ang) * 6;
    var pz = player.pos.z + Math.sin(ang) * 6;
    ally.mesh.position.set(px, 0, pz);
    ally.lastX = px; ally.lastZ = pz;
    mpFeed('我方·' + ally.botName, '重新上场');
  }

  function mpBuildAllies() {
    mpClearAllies();
    var reds = [];
    for (var i = 0; i < MATCH.roster.length; i++) {
      if (MATCH.roster[i].team === 'red' && !MATCH.roster[i].me) reds.push(MATCH.roster[i]);
    }
    var sy = Math.sin(yaw), cy = Math.cos(yaw);
    for (var k = 0; k < reds.length; k++) {
      var ax = player.pos.x + sy * 6 + cy * (k - 1) * 2.4;
      var az = player.pos.z + cy * 6 - sy * (k - 1) * 2.4;
      var a = createBotEnemy(ax, az, 130, 4.6, reds[k].name, (k + 1) % CHARS.length, true);
      a.roster = reds[k];
      a.hp = 130; a.maxHp = 130;
      MP_ALLIES.push(a);
    }
  }

  function mpClearAllies() {
    for (var i = 0; i < MP_ALLIES.length; i++) {
      scene.remove(MP_ALLIES[i].mesh);
    }
    MP_ALLIES = [];
  }

  function updateAlly(ally, dt) {
    if (ally.dead) {
      ally.respawnT -= dt;
      if (ally.respawnT <= 0) mpRespawnAlly(ally);
      return;
    }
    if (ally.fireCd > 0) ally.fireCd -= dt;
    if (ally.strafeT > 0) ally.strafeT -= dt;

    var target = null, bd = 1e9;
    for (var i = 0; i < enemies.length; i++) {
      var en = enemies[i];
      if (en.dead || !en.botParts) continue;
      var d = Math.hypot(en.mesh.position.x - ally.mesh.position.x, en.mesh.position.z - ally.mesh.position.z);
      if (d < bd) { bd = d; target = en; }
    }
    if (!target) {
      // 没敌人就跟着玩家
      var fdx = player.pos.x - ally.mesh.position.x, fdz = player.pos.z - ally.mesh.position.z;
      var fd = Math.hypot(fdx, fdz);
      if (fd > 4) {
        var fs = Math.min(ally.speed * 0.8 * dt, fd - 3.5);
        ally.mesh.position.x += (fdx / fd) * fs;
        ally.mesh.position.z += (fdz / fd) * fs;
        resolve(ally.mesh.position, 0.55);
        ally.mesh.rotation.y = Math.atan2(fdx, fdz);
        mpAnimateBot(ally, dt, 1);
      } else {
        mpAnimateBot(ally, dt, 0);
      }
      return;
    }

    var mx = ally.mesh.position.x, mz = ally.mesh.position.z;
    var dx = target.mesh.position.x - mx, dz = target.mesh.position.z - mz;
    var dist = Math.hypot(dx, dz) || 1;
    var nx = dx / dist, nz = dz / dist;

    if (ally.strafeT <= 0) {
      ally.strafeT = 1 + Math.random() * 1.6;
      ally.strafeDir = Math.random() < 0.5 ? -1 : 1;
      ally.hold = Math.random() < 0.2;
    }
    var mvx = 0, mvz = 0;
    if (dist > 16) { mvx += nx; mvz += nz; }
    else if (dist < 7) { mvx -= nx * 0.8; mvz -= nz * 0.8; }
    if (!ally.hold) { mvx += -nz * ally.strafeDir; mvz += nx * ally.strafeDir; }
    var pdx = ally.mesh.position.x - player.pos.x, pdz = ally.mesh.position.z - player.pos.z;
    var pd = Math.hypot(pdx, pdz);
    if (pd < 2.8) { mvx += (pdx / (pd || 1)) * 1.8; mvz += (pdz / (pd || 1)) * 1.8; }
    var ml = Math.hypot(mvx, mvz);
    var moving = 0;
    if (ml > 0.01) {
      var step = ally.speed * 0.5 * dt;
      ally.mesh.position.x += (mvx / ml) * step;
      ally.mesh.position.z += (mvz / ml) * step;
      resolve(ally.mesh.position, 0.55);
      moving = 1;
    }
    ally.mesh.rotation.y = Math.atan2(dx, dz);
    mpAnimateBot(ally, dt, moving);

    if (ally.fireCd <= 0 && dist < 30 && mpLOS(mx, mz, target.mesh.position.x, target.mesh.position.z)) {
      ally.fireCd = 1.2 + Math.random() * 1.0;
      mpTracer(mx + nx * 0.35, mz + nz * 0.35, target.mesh.position.x, target.mesh.position.z);
      mpMuzzle(mx + nx * 0.42, mz + nz * 0.42);
      if (Math.random() < 0.45) mpAllyHit(target, 12 + Math.random() * 9, ally);
    }
  }

  /* ==================================================================
     7. 特效
     ================================================================== */
  var hitmarkerEl = document.getElementById('hitmarker');
  var hitTimer = 0;
  function showHit() { hitmarkerEl.classList.add('on'); hitTimer = 0.12; }

  var particles = [];
  var pGeo = new THREE.BoxGeometry(0.09, 0.09, 0.09);
  var pMats = {};
  function pMat(color) {
    if (!pMats[color]) pMats[color] = new THREE.MeshBasicMaterial({ color: color });
    return pMats[color];
  }

  function burst(point, color) {
    for (var i = 0; i < 5; i++) {
      var m = new THREE.Mesh(pGeo, pMat(color));
      m.position.copy(point);
      scene.add(m);
      particles.push({ mesh: m, vx: (Math.random() - 0.5) * 5, vy: Math.random() * 4 + 1.5,
        vz: (Math.random() - 0.5) * 5, life: 0.55 });
    }
  }

  function updateParticles(dt) {
    for (var i = particles.length - 1; i >= 0; i--) {
      var p = particles[i];
      p.life -= dt;
      if (p.life <= 0) {
        scene.remove(p.mesh); particles.splice(i, 1);
        continue;
      }
      p.vy -= 14 * dt;
      p.mesh.position.x += p.vx * dt;
      p.mesh.position.y += p.vy * dt;
      p.mesh.position.z += p.vz * dt;
      p.mesh.scale.setScalar(Math.max(0.05, p.life / 0.55));
    }
  }

  var actx = null, masterGain = null, volMul = 0.7;
  function initAudio() {
    if (actx) return;
    try {
      actx = new (window.AudioContext || window.webkitAudioContext)();
      masterGain = actx.createGain();
      masterGain.gain.value = volMul;
      masterGain.connect(actx.destination);
    } catch (e) { actx = null; }
  }

  function soundShot(pitchMul, vol) {
    if (!actx) return;
    var t = actx.currentTime;
    var o = actx.createOscillator();
    var g = actx.createGain();
    o.type = 'square';
    o.frequency.setValueAtTime(210 * pitchMul, t);
    o.frequency.exponentialRampToValueAtTime(45 * pitchMul, t + 0.09);
    g.gain.setValueAtTime(vol, t);
    g.gain.exponentialRampToValueAtTime(0.0008, t + 0.13);
    o.connect(g); g.connect(masterGain || actx.destination);
    o.start(t); o.stop(t + 0.14);
  }

  function soundHit() {
    if (!actx) return;
    var t = actx.currentTime;
    var o = actx.createOscillator();
    var g = actx.createGain();
    o.type = 'triangle';
    o.frequency.setValueAtTime(900, t);
    o.frequency.exponentialRampToValueAtTime(1400, t + 0.05);
    g.gain.setValueAtTime(0.06, t);
    g.gain.exponentialRampToValueAtTime(0.0006, t + 0.08);
    o.connect(g); g.connect(masterGain || actx.destination);
    o.start(t); o.stop(t + 0.09);
  }

  function soundSlash() {
    if (!actx) return;
    var t = actx.currentTime;
    var o = actx.createOscillator();
    var g = actx.createGain();
    o.type = 'sawtooth';
    o.frequency.setValueAtTime(1200, t);
    o.frequency.exponentialRampToValueAtTime(280, t + 0.12);
    g.gain.setValueAtTime(0.05, t);
    g.gain.exponentialRampToValueAtTime(0.0006, t + 0.14);
    o.connect(g); g.connect(masterGain || actx.destination);
    o.start(t); o.stop(t + 0.15);
  }

  var muzzleEl = document.getElementById('muzzle');
  var muzzleT = 0;

  /* ==================================================================
     8. 状态
     ================================================================== */
  var state = 'menu';
  var wave = 1, score = 0, kills = 0;
  var reloading = false, reloadT = 0;
  var switching = 0, pendingWave = 0;
  var nextFire = 0, firing = false;
  var scoped = false, swingT = 0;
  var fallbackLook = false;
  var mouseSX = 0, mouseSY = 0;   // 光标位置（鼠标转向模式用）
  var bossMode = false;
  var sensMul = 1;

  var menuEl = document.getElementById('menu');
  var pauseEl = document.getElementById('pause');
  var overEl = document.getElementById('over');
  var scopeEl = document.getElementById('scope');
  var crosshairEl = document.getElementById('crosshair');

  var hpFill = document.getElementById('hpFill');
  var hpNum = document.getElementById('hpNum');
  var ammoNum = document.getElementById('ammoNum');
  var wname = document.getElementById('wname');
  var waveNum = document.getElementById('waveNum');
  var enemyLeft = document.getElementById('enemyLeft');
  var scoreNum = document.getElementById('scoreNum');
  var reloadTip = document.getElementById('reloadTip');
  var dmgFlash = document.getElementById('dmgFlash');
  var weaponBar = document.getElementById('weaponBar');
  var lockTip = document.getElementById('lockTip');

  // 武器栏按 WEAPONS 自动生成（1-9 与 0 对应十个槽位）
  (function buildWeaponBar() {
    var labels = ['1', '2', '3', '4', '5', '6', '7', '8', '9', '0'];
    var html = '';
    for (var i = 0; i < WEAPONS.length; i++) {
      html += '<div data-i="' + i + '"><b>' + (labels[i] || '') + '</b>' + WEAPONS[i].name + '</div>';
    }
    weaponBar.innerHTML = html;
  })();

  function updateHud() {
    var pct = Math.max(0, player.hp) / player.maxHp;
    hpFill.style.width = (pct * 100) + '%';
    hpFill.style.background = pct > 0.6
      ? 'linear-gradient(90deg,#3ddc84,#7cf0b0)'
      : (pct > 0.3 ? 'linear-gradient(90deg,#f5a623,#ffd066)' : 'linear-gradient(90deg,#e0402f,#ff7a6b)');
    hpNum.textContent = Math.max(0, Math.ceil(player.hp));

    var w = WEAPONS[curIdx];
    wname.textContent = w.name;
    if (w.mode === 'melee') {
      ammoNum.innerHTML = '∞';
    } else {
      ammoNum.innerHTML = ammoState[w.key] + '<small>/' + w.mag + '</small>';
    }

    waveNum.textContent = wave;
    scoreNum.textContent = score;

    var alive = 0;
    for (var i = 0; i < enemies.length; i++) if (!enemies[i].dead) alive++;
    enemyLeft.textContent = alive;

    reloadTip.textContent = reloading ? '换弹中…' : (w.mode !== 'melee' && ammoState[w.key] === 0 ? '按 R 换弹' : '');

    var slots = weaponBar.children;
    for (var s = 0; s < slots.length; s++) {
      if (s === curIdx) slots[s].classList.add('on');
      else slots[s].classList.remove('on');
    }
  }

  function damagePlayer(amount) {
    if (state !== 'playing') return;
    var red = (typeof ARMOR !== 'undefined' && ARMOR) ? ARMOR[SAVE.armor || 0].r : 0;
    player.hp -= amount * (1 - red);
    dmgFlash.style.opacity = Math.min(0.85, (1 - player.hp / player.maxHp) * 0.9 + 0.25);
    setTimeout(function () { dmgFlash.style.opacity = 0; }, 130);
    if (player.hp <= 0) {
      player.hp = 0;
      updateHud();
      gameOver();
    } else {
      updateHud();
    }
  }

  /* ==================================================================
     9. 波次
     ================================================================== */
  function spawnOne(extraHp) {
    var ang = Math.random() * Math.PI * 2;
    var r = 16 + Math.random() * 24;
    var x = Math.cos(ang) * r;
    var z = Math.sin(ang) * r;
    if (Math.hypot(x - player.pos.x, z - player.pos.z) < 16) { x = -x; z = -z; }

    var sp = new THREE.Vector3(x, 0, z);
    resolve(sp, 0.9);
    x = sp.x; z = sp.z;

    var hp = 100 + extraHp;
    var speed = 2.0 + Math.random() * 1.4 + Math.min(wave * 0.16, 1.8);

    var roll = Math.random();
    var kind = 'normal', size = 1, hpMul = 1, spMul = 1;
    if (roll > 0.86) { kind = 'tank'; size = 1.32; hpMul = 2.2; spMul = 0.72; }
    else if (roll > 0.70) { kind = 'spiky'; hpMul = 1.25; spMul = 1.18; }
    else if (roll > 0.55) { kind = 'ghost'; hpMul = 0.7; spMul = 1.38; }

    if (typeof MATCH !== 'undefined' && MATCH.on && !MATCH.ended) {
      mpSpawnBot(x, z, hp * hpMul, speed * spMul);
      return;
    }
    createEnemy(x, z, hp * hpMul, speed * spMul, { kind: kind, size: size });
  }

  function refillAmmo() {
    ammoState = {};
    for (var wi = 0; wi < WEAPONS.length; wi++) ammoState[WEAPONS[wi].key] = WEAPONS[wi].mag;
    reloading = false;
  }

  function startWave() {
    if (bossMode) {
      createEnemy(0, 8, 2200, 1.3, { boss: true, size: 2.5, dps: 26 });
      for (var b = 0; b < 4; b++) spawnOne(60);
      refillAmmo();
      updateBossBar();
      updateHud();
      return;
    }
    var count = Math.min(3 + wave * 2, 15);
    var extra = (wave - 1) * 22;
    for (var i = 0; i < count; i++) spawnOne(extra);
    refillAmmo();
    updateHud();
  }

  /* ==================================================================
     10. 射击
     ================================================================== */
  var raycaster = new THREE.Raycaster();
  var aimPoint = new THREE.Vector2(0, 0);

  function startReload() {
    var w = WEAPONS[curIdx];
    if (w.mode === 'melee') return;
    if (reloading || ammoState[w.key] === w.mag) return;
    reloading = true;
    reloadT = w.reloadTime;
    updateHud();
  }

  function shootRay(spread, dmg, range) {
    aimPoint.set((Math.random() - 0.5) * 2 * spread, (Math.random() - 0.5) * 2 * spread);
    raycaster.setFromCamera(aimPoint, camera);
    raycaster.far = range;

    var meshes = [];
    for (var i = 0; i < enemies.length; i++) if (!enemies[i].dead) meshes.push(enemies[i].mesh);
    var netList = netMeshes();
    for (var nn = 0; nn < netList.length; nn++) meshes.push(netList[nn]);

    var hits = raycaster.intersectObjects(meshes, true);
    if (hits.length > 0 && hits[0].distance <= range) {
      var obj = hits[0].object;
      while (obj && !obj.userData.enemy && !obj.userData.netId) obj = obj.parent;
      if (obj && obj.userData.enemy) {
        hitEnemy(obj.userData.enemy, dmg, hits[0].point);
        return true;
      }
      if (obj && obj.userData.netId) {
        hitNet(obj.userData.netId, dmg, hits[0].point);
        return true;
      }
    }
    var gh = raycaster.intersectObject(floor, false);
    if (gh.length > 0) burst(gh[0].point, 0x9a8b6a);
    raycaster.far = 600;
    return false;
  }

  function fireOnce(now) {
    if (state !== 'playing' || reloading || switching > 0) return;
    if (now < nextFire) return;

    var w = WEAPONS[curIdx];
    nextFire = now + 60 / w.rpm;

    if (w.mode === 'melee') {
      swingT = 0.26;
      soundSlash();
      setTimeout(function () { shootRay(0.02, w.dmg, 3.0); }, 90);
      gunRecoil = 0.10;
      return;
    }

    if (ammoState[w.key] <= 0) { startReload(); return; }

    ammoState[w.key]--;
    updateHud();

    soundShot(w.key === 'awm' ? 0.62 : (w.key === 'p90' ? 1.35 : (w.key === 'm870' ? 0.55 : (w.key === 'deagle' ? 0.78 : 1.0))),
              w.key === 'awm' ? 0.16 : (w.key === 'm870' ? 0.17 : 0.10));

    muzzleT = 0.06;
    gunRecoil = w.recoil * 1.4;
    pitch += w.recoil * (scoped ? 0.35 : 1);
    if (FREE360) pitch = wrapA(pitch); else pitch = Math.min(pitch, PITCH_MAX);

    if (w.pellets) {
      for (var pi = 0; pi < w.pellets; pi++) shootRay(w.spread, w.dmg, 55);
    } else {
      shootRay(w.spread, w.dmg, 200);
    }

    if (ammoState[w.key] === 0) startReload();
  }

  function hitEnemy(en, dmg, point) {
    en.hp -= dmg;
    showHit();
    soundHit();
    burst(point, 0xff8c42);

    if (en.hp <= 0) {
      en.dead = true;
      scene.remove(en.mesh);
      score += en.boss ? 1200 : 100;
      kills++;
      if (typeof MATCH !== 'undefined' && MATCH.on && !MATCH.ended) mpOnKill(en);
      awardCoins(en.boss ? 500 : 5);
      updateBossBar();
      updateHud();
      if (allDead()) {
        if (bossMode) setTimeout(winGame, 850);
        else if (typeof MATCH !== 'undefined' && MATCH.on) { pendingWave = 1.0; }
        else { pendingWave = 1.6; showClear(wave); }
      }
    } else {
      en.hitT = 0.10;
    }
  }

  function allDead() {
    for (var i = 0; i < enemies.length; i++) if (!enemies[i].dead) return false;
    return true;
  }

  function clearDead() {
    var alive = [];
    for (var i = 0; i < enemies.length; i++) if (!enemies[i].dead) alive.push(enemies[i]);
    enemies = alive;
  }

  /* ==================================================================
     11. 切枪 / 开镜
     ================================================================== */
  function switchTo(idx) {
    if (idx < 0) idx = WEAPONS.length - 1;
    if (idx >= WEAPONS.length) idx = 0;
    if (idx === curIdx) return;

    curIdx = idx;
    reloading = false;
    switching = 0.34;
    setScope(false);

    for (var k = 0; k < weaponModels.length; k++) weaponModels[k].visible = (k === idx);
    updateHud();
  }

  function setScope(on) {
    var w = WEAPONS[curIdx];
    if (on && w.zoom === 0) return;
    scoped = on;
    weaponHolder.visible = !on;
    if (on) {
      camera.fov = w.zoom;
      scopeEl.classList.add('on');
      crosshairEl.classList.add('off');
    } else {
      camera.fov = 76;
      scopeEl.classList.remove('on');
      crosshairEl.classList.remove('off');
    }
    camera.updateProjectionMatrix();
  }

  /* ==================================================================
     12. 输入
     ================================================================== */
  var keys = {};
  var lockRetryT = 0;

  function isLocked() { return document.pointerLockElement === canvas; }
  var clickLockEl = null, lockAskT = 0;
  function showClickLock() {
    if (TOUCH || fallbackLook || state !== 'playing') return;
    if (!clickLockEl) clickLockEl = document.getElementById('clickLock');
    if (clickLockEl) clickLockEl.classList.add('on');
  }
  function hideClickLock() {
    if (!clickLockEl) clickLockEl = document.getElementById('clickLock');
    if (clickLockEl) clickLockEl.classList.remove('on');
  }

  function requestLock(force) {
    if (TOUCH) return;
    initAudio();
    if (isLocked()) { hideClickLock(); return; }
    var now = performance.now();
    if (!force && now < lockRetryT) {
      setTimeout(function () { requestLock(false); }, (lockRetryT - now) + 60);
      return;
    }
    var p = null;
    try {
      p = canvas.requestPointerLock({ unadjustedMovement: true });
    } catch (e1) {
      try { p = canvas.requestPointerLock(); } catch (e2) { lockRetryT = performance.now() + 800; }
    }
    if (p && typeof p.then === 'function') {
      p.catch(function () {
        try { canvas.requestPointerLock(); } catch (e) {}
        lockRetryT = performance.now() + 800;
      });
    }
  }

  document.addEventListener('keydown', function (e) {
    var k = e.key.toLowerCase();

    // F2：锁定鼠标（键盘事件也算用户操作，浏览器会允许锁定）
    if (e.key === 'F2') {
      e.preventDefault();
      if (TOUCH) return;
      if (state === 'paused') {
        state = 'playing';
        pauseEl.classList.add('hidden');
      }
      if (state === 'playing' || state === 'paused') {
        canvas.style.cursor = 'none';
        requestLock(true);
        hideClickLock();
        showTip('F2 · 已锁定鼠标，可以自由转视角', 1400);
      }
      return;
    }

    // Alt：松开 / 收回鼠标
    if (e.key === 'Alt') {
      e.preventDefault();
      if (isLocked()) {
        document.exitPointerLock();
      } else if (state === 'playing' && fallbackLook) {
        state = 'paused';
        pauseEl.classList.remove('hidden');
        canvas.style.cursor = 'crosshair';
        lockTip.classList.remove('on');
      } else if (state === 'paused') {
        state = 'playing';
        pauseEl.classList.add('hidden');
        canvas.style.cursor = 'none';
        requestLock();
      }
      return;
    }

    keys[k] = true;

    if (k === 'r') startReload();
    if (k === ' ') {
      if (state === 'playing') { tryJump(); e.preventDefault(); }
      else if (state === 'paused') { e.preventDefault(); }
    }
    if (k === 't' && !e.repeat) {
      yaw = wrapA(yaw + Math.PI);
      showTip('已转身 180°', 900);
    }
    if (k === 'g' && !e.repeat) {
      FREE360 = !FREE360;
      SAVE.free360 = FREE360 ? 1 : 0;
      writeSave();
      sync360();
      showTip(FREE360 ? '视角：上下 360°（能翻过头顶）' : '视角：上下 180°（标准）', 1400);
    }
    var numIdx = -1;
    if (k >= '1' && k <= '9') numIdx = parseInt(k, 10) - 1;
    else if (k === '0') numIdx = 9;
    if (numIdx >= 0 && numIdx < WEAPONS.length) switchTo(numIdx);
    if (k === 'escape' && state === 'playing') document.exitPointerLock();
  });

  document.addEventListener('keyup', function (e) {
    if (e.key === 'Alt') { e.preventDefault(); return; }
    keys[e.key.toLowerCase()] = false;
  });

  document.addEventListener('mousemove', function (e) {
    if (state !== 'playing') return;
    // 指针锁定失效时（例如页面被 iframe 包着）自动降级为直接跟随鼠标
    mouseSX = e.clientX; mouseSY = e.clientY;
    var s;
    if (isLocked()) {
      s = (scoped ? 0.0009 : 0.0021) * sensMul;
    } else {
      var wpx = Math.max(640, window.innerWidth);
      s = (scoped ? 2.6 : 6.6) / wpx * sensMul;
    }
    var mx = e.movementX || 0;
    var my = e.movementY || 0;
    yaw -= mx * s;
    pitch -= my * s;
    yaw = wrapA(yaw);
    if (FREE360) { pitch = wrapA(pitch); }
    else {
      var c0 = pitch;
      pitch = Math.max(-PITCH_MAX, Math.min(PITCH_MAX, pitch));
      if (c0 !== pitch) hitLimitTip();
    }
  });

  document.addEventListener('mousedown', function (e) {
    if (state !== 'playing') return;
    if (e.target && e.target.closest && e.target.closest('button')) return;
    if (e.button === 2) {
      setScope(true);
      return;
    }
    if (e.button === 0) {
      firing = true;
      var now = performance.now() / 1000;
      fireOnce(now);
    }
  });

  document.addEventListener('mouseup', function (e) {
    if (e.button === 0) firing = false;
    if (e.button === 2) setScope(false);
  });

  document.addEventListener('contextmenu', function (e) { e.preventDefault(); });

  document.addEventListener('wheel', function (e) {
    if (state !== 'playing') return;
    switchTo(curIdx + (e.deltaY > 0 ? 1 : -1));
  }, { passive: true });

  var wasLocked = false;
  document.addEventListener('pointerlockchange', function () {
    if (isLocked()) {
      wasLocked = true;
      fallbackLook = false;
      lockTip.classList.remove('on');
      canvas.style.cursor = 'none';
      if (state === 'paused') state = 'playing';
      pauseEl.classList.add('hidden');
      hideClickLock();
    } else {
      setScope(false);
      firing = false;
      if (state === 'playing' && !fallbackLook) showClickLock();
      if (wasLocked) {
        // 真的锁过又被 Esc 放出来 → 暂停
        wasLocked = false;
        if (state === 'playing') {
          state = 'paused';
          pauseEl.classList.remove('hidden');
          canvas.style.cursor = 'crosshair';
        }
      } else if (state === 'playing') {
        // 还没锁上：让用户点一下（点击就是手势，浏览器才会给锁）
        showClickLock();
      }
    }
  });

  /* ==================================================================
     13. 循环
     ================================================================== */
  var clock = new THREE.Clock();
  var limitTipT = 0;
  function hitLimitTip() {
    var nowS = performance.now() / 1000;
    if (nowS - limitTipT < 6) return;
    limitTipT = nowS;
    showTip('上下已到 90° · 水平还能继续转 360°，按 G 可开上下 360°', 1700);
  }
  var lookHudEl = null;
  function pad3(n) { n = Math.abs(n) % 360; return (n < 100 ? (n < 10 ? '00' : '0') : '') + n; }
  function updateLookHud() {
    if (!lookHudEl) {
      lookHudEl = document.createElement('div');
      lookHudEl.style.cssText = 'position:absolute;left:14px;top:40px;font:11.5px/1.5 ui-monospace,Consolas,monospace;' +
        'color:rgba(159,230,196,.72);pointer-events:none;text-shadow:0 1px 3px #000;letter-spacing:.4px';
      document.getElementById('hud').appendChild(lookHudEl);
    }
    var hd = ((-yaw * 180 / Math.PI) % 360 + 360) % 360;
    var deg = pitch * 180 / Math.PI;
    if (FREE360) {
      var pv = ((deg % 360) + 360) % 360;
      lookHudEl.textContent = '方位 ' + pad3(Math.round(hd)) + '°/360°  俯仰 ' + pad3(Math.round(pv)) + '°/360°';
    } else {
      lookHudEl.textContent = '方位 ' + pad3(Math.round(hd)) + '°/360°  俯仰 ' +
        (deg >= 0 ? '+' : '-') + pad3(Math.round(Math.abs(deg))) + '/90°';
    }
  }
  var bobT = 0;
  var lastYaw = 0, lastPitch = 0, swayX = 0, swayY = 0;

  /* ---------- 跳跃手感：按下立刻离地，落地前一瞬按也能弹 ---------- */
  var GRAV = 26;              // 原来 18，下落太飘才显得“迟缓”
  var JUMP_V = 10.4;          // 起跳速度，最高约 2.08m，还能上箱子
  var jumpBufT = 0, coyoteT = 0;

  function tryJump() {
    if (state !== 'playing') return;
    if (player.onGround || coyoteT > 0) {
      player.vy = JUMP_V;
      player.onGround = false;
      coyoteT = 0; jumpBufT = 0;
      player.pos.y += 0.05;   // 当帧就抬起来，不等下一个渲染帧
    } else {
      jumpBufT = 0.2;         // 空中提前按，落地瞬间自动补一次
    }
  }

  function updatePlayer(dt) {
    if (typeof MATCH !== 'undefined' && MATCH && MATCH.dead) return;
    var slowMul = (typeof slowT !== 'undefined' && slowT > 0) ? 0.55 : 1;
    var charMul = (typeof CHAR_SPD !== 'undefined' && CHAR_SPD) ? CHAR_SPD : 1;
    var speed = (keys['shift'] ? (scoped ? 2.2 : 9.2) : (scoped ? 2.6 : 5.6)) * slowMul * charMul;
    var mf = (keys['w'] ? 1 : 0) - (keys['s'] ? 1 : 0);
    var mr = (keys['d'] ? 1 : 0) - (keys['a'] ? 1 : 0);
    var len = Math.hypot(mf, mr);
    if (len > 0) { mf /= len; mr /= len; }

    var sinY = Math.sin(yaw), cosY = Math.cos(yaw);
    var fx = -sinY, fz = -cosY;
    var rx = cosY, rz = -sinY;

    var vx = (fx * mf + rx * mr) * speed;
    var vz = (fz * mf + rz * mr) * speed;

    player.pos.x += vx * dt;
    player.pos.z += vz * dt;

    // 垂直：可以落到箱子顶上
    if (jumpBufT > 0) jumpBufT -= dt;
    if (coyoteT > 0) coyoteT -= dt;
    var feetPrev = player.pos.y - EYE;
    player.vy -= GRAV * dt;
    player.pos.y += player.vy * dt;
    var feet = player.pos.y - EYE;

    var groundY = 0;
    for (var oi = 0; oi < obstacles.length; oi++) {
      var ob = obstacles[oi];
      if (!ob.top || ob.top <= 0.3) continue;
      if (player.pos.x > ob.x - ob.hw + 0.18 && player.pos.x < ob.x + ob.hw - 0.18 &&
          player.pos.z > ob.z - ob.hd + 0.18 && player.pos.z < ob.z + ob.hd - 0.18) {
        if (feetPrev >= ob.top - 0.5 && ob.top > groundY) groundY = ob.top;
      }
    }
    if (feet <= groundY + 0.03) {
      player.pos.y = groundY + EYE;
      player.vy = 0;
      player.onGround = true;
      coyoteT = 0.12;                 // 刚离开边缘也还能跳
      if (jumpBufT > 0) { jumpBufT = 0; tryJump(); }
    } else {
      player.onGround = false;
    }

    resolve(player.pos, player.radius);

    var moving = (Math.abs(vx) + Math.abs(vz)) > 0.1;
    bobT += dt * (moving ? (keys['shift'] ? 12 : 8) : 0);
    var bob = moving ? Math.sin(bobT) * 0.032 : 0;

    var eyeY = player.pos.y + bob;
    if (CAMMODE === 0) {
      camera.position.set(player.pos.x, eyeY, player.pos.z);
      camera.rotation.y = yaw;
      camera.rotation.x = pitch;
      camera.rotation.z = 0;
      updateLookHud();
    } else {
      var back = CAMMODE === 1 ? 2.0 : 3.8;
      var side = CAMMODE === 1 ? 0.62 : 0;
      var up = CAMMODE === 1 ? 0.30 : 0.55;
      camera.position.set(
        player.pos.x - fx * back + rx * side,
        eyeY + up,
        player.pos.z - fz * back + rz * side
      );
      camera.rotation.y = yaw;
      camera.rotation.x = pitch;
      camera.rotation.z = 0;
      updateLookHud();
    }
  }

  function updateEnemies(dt, t) {
    var px = player.pos.x, pz = player.pos.z;
    for (var i = 0; i < enemies.length; i++) {
      var en = enemies[i];
      if (en.dead) continue;
      if (en.botParts) { updateBotAI(en, dt); continue; }
      if (en.stunT > 0) { en.stunT -= dt; en.mesh.rotation.y = Math.atan2(px - mx, pz - mz); continue; }

      var mx = en.mesh.position.x, mz = en.mesh.position.z;
      var dx = px - mx, dz = pz - mz;
      var dist = Math.hypot(dx, dz);

      if (dist > 1.75 * en.size) {
        // —— AI 战术：先算这只怪这一帧要去的目标点 ——
        var txp = px, tzp = pz, spd = 1, sd = en.side || 1;
        if (aiIdx === 1 && dist < 26) {
          var ppx = -dz / (dist || 1), ppz = dx / (dist || 1);
          var ox2 = px + ppx * 8 * sd, oz2 = pz + ppz * 8 * sd;
          if (Math.hypot(ox2 - mx, oz2 - mz) > 2.6) { txp = ox2; tzp = oz2; spd = 1.08; }
        } else if (aiIdx === 2 && dist < 22) {
          if (dist > 15.5) { spd = 1.10; }
          else if (dist < 11) { txp = mx - dx; tzp = mz - dz; spd = 1.05; }
          else {
            var cx2 = -dz / (dist || 1), cz2 = dx / (dist || 1);
            txp = mx + cx2 * 6 * sd; tzp = mz + cz2 * 6 * sd; spd = 1.15;
          }
        } else if (aiIdx === 3) { spd = 1.22; } else { spd = 1.06; }
        var ax2 = txp - mx, az2 = tzp - mz, al2 = Math.hypot(ax2, az2) || 1;
        var nx = ax2 / al2, nz = az2 / al2;
        var sepX = 0, sepZ = 0;
        for (var j = 0; j < enemies.length; j++) {
          if (j === i) continue;
          var o = enemies[j];
          if (o.dead) continue;
          var ox = mx - o.mesh.position.x, oz = mz - o.mesh.position.z;
          var od = Math.hypot(ox, oz);
          if (od > 0.001 && od < 1.6) {
            sepX += (ox / od) * (1.6 - od);
            sepZ += (oz / od) * (1.6 - od);
          }
        }
        nx += sepX * 1.2; nz += sepZ * 1.2;
        var nl = Math.hypot(nx, nz) || 1;
        nx /= nl; nz /= nl;

        var step = en.speed * dt * spd;
        en.mesh.position.x += nx * step;
        en.mesh.position.z += nz * step;
        resolve(en.mesh.position, 0.75 * en.size);
      } else {
        damagePlayer(en.dps * dt);
      }

      en.mesh.rotation.y = Math.atan2(dx, dz);

      // 一蹦一跳：腾空 + 落地压扁（squash & stretch）
      var hop = Math.sin(t * (3.1 + en.speed * 0.10) + en.phase) * (en.boss ? 0.7 : 1);
      var air = Math.max(0, hop);
      var sq = 1 - air;
      en.mesh.position.y = air * 0.58 * en.size;
      var sy = 1 - 0.17 * sq + 0.07 * air;
      var sxz = 1 + 0.13 * sq - 0.05 * air;
      if (en.hitT > 0) { en.hitT -= dt; sy *= 0.85; sxz *= 1.06; }
      en.mesh.scale.set(sxz * en.size, sy * en.size, sxz * en.size);
    }
  }

  function animate() {
    requestAnimationFrame(animate);
    var dt = Math.min(clock.getDelta(), 0.05);
    var t = clock.elapsedTime;
    var now = performance.now() / 1000;

    // 打开 3D 地图工坊时先停掉主画面渲染，两个 WebGL 抢显卡会卡成 PPT
    if (typeof ED !== 'undefined' && ED && ED.open) return;

    tickPerf(dt);

    if (state === 'playing') {
      tickAI(dt);
      tickV2(dt);
      updatePlayer(dt);
      updateEnemies(dt, t);
      updateNet(dt);
      if (MATCH.on) updateMatch(dt);

      // 全自动连发
      var cw = WEAPONS[curIdx];
      if (firing && cw.mode === 'auto') fireOnce(now);

      if (reloading) {
        reloadT -= dt;
        if (reloadT <= 0) {
          reloading = false;
          var rw = WEAPONS[curIdx];
          ammoState[rw.key] = rw.mag;
          updateHud();
        }
      }

      if (pendingWave > 0) {
        pendingWave -= dt;
        if (pendingWave <= 0) {
          clearDead();
          wave++;
          player.hp = Math.min(player.maxHp, player.hp + 25);
          startWave();
        }
      }
    } else {
      camera.position.set(player.pos.x, player.pos.y, player.pos.z);
      camera.rotation.y = yaw;
      camera.rotation.x = pitch;
    }

    // 枪姿态：后坐 + 走动 + 转向滞后 + 切枪 + 挥刀
    gunRecoil *= 0.82;

    var dYaw = yaw - lastYaw;
    var dPitch = pitch - lastPitch;
    lastYaw = yaw; lastPitch = pitch;

    var ease = Math.min(1, dt * 9);
    var tX = Math.max(-0.09, Math.min(0.09, dYaw * 1.8));
    var tY = Math.max(-0.09, Math.min(0.09, -dPitch * 1.8));
    swayX += (tX - swayX) * ease;
    swayY += (tY - swayY) * ease;

    var swayAmt = scoped ? 0.25 : 1;
    var bobY = Math.sin(bobT * 0.5) * (state === 'playing' ? 0.008 : 0);
    var switchDip = switching > 0 ? -0.55 * (switching / 0.34) : 0;
    if (switching > 0) switching = Math.max(0, switching - dt);

    var swingX = 0, swingRot = 0;
    if (swingT > 0) {
      swingT -= dt;
      var kk = 1 - (swingT / 0.26);
      swingRot = -1.5 * Math.sin(kk * Math.PI);
      swingX = -0.12 * Math.sin(kk * Math.PI);
    }

    weaponHolder.position.x = gunBaseX + swayX * swayAmt + swingX;
    weaponHolder.position.y = gunBaseY + bobY + gunRecoil * 0.35 + switchDip + swayY * 0.6 * swayAmt;
    weaponHolder.position.z = gunBaseZ + gunRecoil;
    weaponHolder.rotation.x = gunRecoil * 2.2 + swayY * 1.0 * swayAmt;
    weaponHolder.rotation.y = gunYaw - swayX * 1.3 * swayAmt;
    weaponHolder.rotation.z = switchDip * 0.6 + swingRot;

    if (muzzleT > 0) {
      muzzleT -= dt;
      muzzleEl.style.opacity = Math.max(0, muzzleT / 0.06) * 0.85;
    } else {
      muzzleEl.style.opacity = 0;
    }

    if (hitTimer > 0) {
      hitTimer -= dt;
      if (hitTimer <= 0) hitmarkerEl.classList.remove('on');
    }

    updateParticles(dt);

    // 两趟渲染：世界 → 清深度 → 武器
    renderer.clear();
    renderer.render(scene, camera);
    if (weaponHolder.visible) {
      renderer.clearDepth();
      renderer.render(weaponScene, weaponCamera);
    }
  }

  /* ==================================================================
     14. 流程
     ================================================================== */
  function resetGame() {
    for (var i = 0; i < enemies.length; i++) scene.remove(enemies[i].mesh);
    enemies = [];
    for (var j = particles.length - 1; j >= 0; j--) scene.remove(particles[j].mesh);
    particles = [];

    player.pos.set(0, EYE, 34);
    player.vy = 0;
    player.hp = player.maxHp;
    player.onGround = true;
    yaw = 0; pitch = 0;
    lastYaw = 0; lastPitch = 0; swayX = 0; swayY = 0;

    wave = 1; score = 0; kills = 0;
    aiIdx = 0; aiT = 0; updateAiChip();
    ammoState = {};
    for (var wi = 0; wi < WEAPONS.length; wi++) ammoState[WEAPONS[wi].key] = WEAPONS[wi].mag;
    reloading = false; reloadT = 0; pendingWave = 0;
    nextFire = 0; firing = false; switching = 0; swingT = 0;

    curIdx = 0;
    for (var k = 0; k < weaponModels.length; k++) weaponModels[k].visible = (k === 0);
    setScope(false);
    updateBossBar();
    updateHud();
  }

  function checkLock(tries) {
    if (TOUCH) { fallbackLook = false; lockTip.classList.remove('on'); return; }
    if (state !== 'playing') return;
    if (isLocked()) {
      fallbackLook = false;
      lockTip.classList.remove('on');
      canvas.style.cursor = 'none';
      return;
    }
    tries = tries || 0;
    if (tries < 3) {
      setTimeout(function () {
        if (state === 'playing' && !isLocked()) requestLock();
        checkLock(tries + 1);
      }, 340);
      return;
    }
    // 锁不上：提示点一下屏幕（点击是浏览器认可的手势）
    canvas.style.cursor = 'crosshair';
    showClickLock();
  }

  function startGame(mode) {
    bossMode = (mode === 'boss');
    applyTier();
    resetGame();
    applyMap(SAVE.map || 0);
    menuEl.classList.add('hidden');
    overEl.classList.add('hidden');
    pauseEl.classList.add('hidden');
    var wEl = document.getElementById('win');
    if (wEl) wEl.classList.add('hidden');
    state = 'playing';
    fallbackLook = false;
    hideClickLock();
    mouseSX = window.innerWidth / 2; mouseSY = window.innerHeight / 2;
    startWave();
    goFullscreen();
    requestLock(true);
    setTimeout(function () { checkLock(0); }, 420);
    setTimeout(function () { if (state === 'playing' && !isLocked() && !fallbackLook) showClickLock(); }, 900);
  }

  function gameOver() {
    state = 'over';
    hideClickLock();
    setScope(false);
    canvas.style.cursor = 'crosshair';
    lockTip.classList.remove('on');
    try { document.exitPointerLock(); } catch (e) {}
    updateBossBar();
    finishRun();
    document.getElementById('finalScore').textContent = score;
    document.getElementById('finalWave').textContent = wave;
    document.getElementById('finalKills').textContent = kills;
    overEl.classList.remove('hidden');
  }

  document.getElementById('btnStart').addEventListener('click', function () { startGame('normal'); });
  document.getElementById('btnRestart').addEventListener('click', function () { startGame('normal'); });
  document.getElementById('btnResume').addEventListener('click', function () {
    state = 'playing';
    pauseEl.classList.add('hidden');
    canvas.style.cursor = 'none';
    requestLock(true);
  });

  var clickLockEl2 = document.getElementById('clickLock');
  if (clickLockEl2) {
    clickLockEl2.addEventListener('mousedown', function (e) {
      e.preventDefault(); e.stopPropagation();
      requestLock(true);
      var t1 = setTimeout(function () {
        if (isLocked() || state !== 'playing') return;
        requestLock(true);
        var t2 = setTimeout(function () {
          if (isLocked() || state !== 'playing') return;
          requestLock(true);
          setTimeout(function () {
            if (isLocked() || state !== 'playing') return;
            fallbackLook = true;
            hideClickLock();
            canvas.style.cursor = 'crosshair';
            showTip('这个窗口不允许锁鼠标：直接甩鼠标转视角，鼠标停视角就停', 5600);
          }, 700);
        }, 650);
        if (!t2) return;
      }, 480);
      if (!t1) return;
    });
  }

  canvas.addEventListener('click', function () {
    if (TOUCH) return;
    if (state !== 'playing' && state !== 'paused') return;
    if (isLocked()) return;
    if (state === 'paused') {
      state = 'playing';
      pauseEl.classList.add('hidden');
    }
    canvas.style.cursor = 'none';
    requestLock();
  });

  window.addEventListener('resize', function () {
    camera.aspect = window.innerWidth / window.innerHeight;
    camera.updateProjectionMatrix();
    weaponCamera.aspect = camera.aspect;
    weaponCamera.updateProjectionMatrix();
    applyQuality();
  });

  /* ==================================================================
     12. 帧数监控 / 画质快捷键
     ================================================================== */
  var perfEl = document.getElementById('perf');
  var fpsAcc = 0, fpsN = 0, fpsTimer = 0, fpsShow = 0, lowTimer = 0, perfWarm = 0;
  var tipTimer = null;

  function updatePerf() {
    perfEl.textContent = QUALITY[qi].n + ' · ' + (fpsShow || '--') + ' FPS';
    perfEl.classList.toggle('low', fpsShow > 0 && fpsShow < 24);
  }

  function showTip(msg, ms) {
    lockTip.textContent = msg;
    lockTip.classList.add('on');
    var lb = document.getElementById('lbToast');
    if (lb) {
      lb.textContent = msg;
      lb.classList.add('on');
      if (lbToastT) clearTimeout(lbToastT);
      lbToastT = setTimeout(function () { lb.classList.remove('on'); }, ms || 2000);
    }
    if (tipTimer) clearTimeout(tipTimer);
    tipTimer = setTimeout(function () { lockTip.classList.remove('on'); }, ms || 2000);
  }

  function tickPerf(dt) {
    perfWarm += dt;
    fpsAcc += dt; fpsN++; fpsTimer += dt;
    if (fpsTimer < 0.5) return;
    fpsShow = Math.round(fpsN / Math.max(fpsAcc, 0.001));
    fpsAcc = 0; fpsN = 0; fpsTimer = 0;
    updatePerf();

    if (perfWarm > 3 && fpsShow > 0 && fpsShow < 40 && qi < QUALITY.length - 1) {
      lowTimer += 0.5;
      if (lowTimer >= 1.5) {
        lowTimer = 0;
        var steps = fpsShow < 22 ? 2 : 1;
        qi = Math.min(QUALITY.length - 1, qi + steps);
        SAVE.quality = qi;
        writeSave();
        applyQuality();
        showTip('帧数偏低（' + fpsShow + ' FPS），已自动降到 ' + QUALITY[qi].n + ' · 按 ] 可切回更高画质', 3200);
      }
    } else if (fpsShow >= 40) {
      lowTimer = 0;
    }
  }

  window.addEventListener('keydown', function (e) {
    if (e.code === 'BracketLeft') {
      qi = Math.min(QUALITY.length - 1, qi + 1);
      applyQuality();
      showTip('画质：' + QUALITY[qi].n, 1200);
    } else if (e.code === 'BracketRight') {
      qi = Math.max(0, qi - 1);
      applyQuality();
      showTip('画质：' + QUALITY[qi].n, 1200);
    }
  });

  /* ==================================================================
     14. 大厅：存档 / 视图 / 会员 / 全屏
     ================================================================== */
  var SAVE_KEY = 'blockzone3d_save_v1';
  var SAVE = {
    name: '小玩家', avatar: '🐣', coins: 0, tier: 0,
    best: 0, bestWave: 0, totalKills: 0, bossKills: 0,
    sens: 100, vol: 70, quality: -1, perf: 0, badCount: 0, banUntil: 0,
    exp: 0, armor: 0, armorOwn: 0, skin: 'stock', skins: ['stock'],
    signDate: '', streak: 0, map: 0, free360: 1, lang: 'zh', loot: { scrap: 0, alloy: 0, crystal: 0 }
  };

  (function loadSave() {
    try {
      var raw = localStorage.getItem(SAVE_KEY);
      if (raw) {
        var o = JSON.parse(raw);
        for (var k in SAVE) if (o[k] !== undefined && o[k] !== null) SAVE[k] = o[k];
      }
    } catch (e) {}
  })();

  function writeSave() {
    try { localStorage.setItem(SAVE_KEY, JSON.stringify(SAVE)); } catch (e) {}
    if (typeof CUR_USER !== 'undefined' && CUR_USER && typeof ACC !== 'undefined' && ACC[CUR_USER]) {
      ACC[CUR_USER].save = SAVE;
      saveAcc();
    }
  }

  FREE360 = false;  // 默认标准视角：水平 360°，上下 180°
  sensMul = Math.max(0.2, Math.min(3, SAVE.sens / 100));
  volMul = Math.max(0, Math.min(1, SAVE.vol / 100));
  qi = (SAVE.quality < 0) ? defaultQuality() : Math.max(0, Math.min(QUALITY.length - 1, SAVE.quality | 0));

  function coinMul() { return SAVE.tier === 2 ? 2 : (SAVE.tier === 1 ? 1.5 : 1); }
  function tierName() { return SAVE.tier === 2 ? 'SVIP' : (SAVE.tier === 1 ? 'VIP' : '普通玩家'); }
  function setTxt(id, v) { var e = document.getElementById(id); if (e) e.textContent = v; }

  var coinDirty = 0;
  function awardCoins(n) {
    if (n > 0) SAVE.coins += Math.round(n * coinMul());
    coinDirty++;
    if (coinDirty >= 4) { coinDirty = 0; writeSave(); }
    refreshTop();
  }

  function refreshTop() {
    setTxt('topCoin', SAVE.coins);
    var t = document.getElementById('topTier');
    if (t) {
      var sp = t.querySelector('span');
      if (sp) sp.textContent = tierName();
      t.className = 'chip tier' + (SAVE.tier === 2 ? ' svip' : (SAVE.tier === 1 ? ' vip' : ''));
    }
    setTxt('topAvatar', SAVE.avatar);
    setTxt('pfCoin', SAVE.coins);
  }

  function refreshLobby() {
    refreshTop();
    var lv = (typeof levelOf === 'function') ? levelOf() : (1 + Math.floor(SAVE.best / 1500));
    setTxt('pfLevel', lv);
    setTxt('pfBest', SAVE.best);
    setTxt('pfKills', SAVE.totalKills);
    setTxt('bstBest', SAVE.best);
    setTxt('bstWave', SAVE.bestWave);
    setTxt('bstKills', SAVE.totalKills);
    setTxt('bstBoss', SAVE.bossKills);
    var bv = document.getElementById('btnVip');
    if (bv) {
      if (SAVE.tier >= 1) { bv.textContent = '已拥有'; bv.classList.add('no'); }
      else { bv.textContent = '解锁 VIP（1000 金币）'; bv.classList.remove('no'); }
    }
    var bs = document.getElementById('btnSvip');
    if (bs) {
      if (SAVE.tier >= 2) { bs.textContent = '已拥有'; bs.classList.add('no'); }
      else { bs.textContent = '解锁 SVIP（3000 金币）'; bs.classList.remove('no'); }
    }
  }

  function applyTier() {
    player.maxHp = 100 + (SAVE.tier === 2 ? 30 : 0);
    if (player.hp > player.maxHp) player.hp = player.maxHp;
  }

  function finishRun() {
    SAVE.totalKills += kills;
    if (score > SAVE.best) SAVE.best = score;
    if (wave > SAVE.bestWave) SAVE.bestWave = wave;
    SAVE.exp = (SAVE.exp || 0) + kills * 12 + Math.floor(score / 8) + (bossMode ? 300 : 0);
    addLoot(kills, bossMode);
    writeSave();
    pushBoard();
    refreshLobby();
  }

  /* ---------- 视图切换 ---------- */
  function showView(v) {
    var navs = document.querySelectorAll('.lb-nav .nv');
    for (var i = 0; i < navs.length; i++) {
      navs[i].classList.toggle('on', navs[i].getAttribute('data-view') === v);
    }
    var all = document.querySelectorAll('.lb-main .view');
    for (var j = 0; j < all.length; j++) all[j].classList.toggle('on', all[j].id === 'v-' + v);
    if (v === 'profile') fillProfile();
    if (v === 'boss' || v === 'vip') refreshLobby();
    if (v === 'rank') renderRank();
    if (v === 'gear') { renderGear(); renderLoot(); renderMaps(); }
    if (v === 'cmap') renderCmapLobby();
  }

  (function bindNav() {
    var navs = document.querySelectorAll('.lb-nav .nv');
    for (var i = 0; i < navs.length; i++) {
      navs[i].addEventListener('click', function () {
        showView(this.getAttribute('data-view'));
      });
    }
  })();

  /* ---------- 个人信息 ---------- */
  var EMOJIS = ['🐣', '🐱', '🐶', '🦊', '🐼', '🐸', '🐵', '🦄', '🐧', '🐯', '🐨', '🦖'];

  (function buildEmoji() {
    var box = document.getElementById('pfEmoji');
    if (!box) return;
    for (var i = 0; i < EMOJIS.length; i++) {
      var b = document.createElement('button');
      b.textContent = EMOJIS[i];
      b.setAttribute('data-e', EMOJIS[i]);
      box.appendChild(b);
    }
    box.addEventListener('click', function (e) {
      var t = e.target;
      if (!t || t.tagName !== 'BUTTON') return;
      SAVE.avatar = t.getAttribute('data-e');
      writeSave();
      fillProfile();
    });
  })();

  function fillProfile() {
    var n = document.getElementById('pfName');
    if (n && document.activeElement !== n) n.value = SAVE.name;
    setTxt('pfAvatar', SAVE.avatar);
    refreshLobby();
  }

  var savePfBtn = document.getElementById('btnSavePf');
  if (savePfBtn) savePfBtn.addEventListener('click', function () {
    var n = document.getElementById('pfName');
    var v = n && n.value ? n.value.trim().slice(0, 12) : '';
    SAVE.name = v || '小玩家';
    writeSave();
    fillProfile();
    showTip('资料已保存', 1400);
  });

  /* ---------- 设置 ---------- */
  var sensEl = document.getElementById('setSens');
  if (sensEl) {
    sensEl.value = SAVE.sens;
    setTxt('setSensV', (SAVE.sens / 100).toFixed(2));
    sensEl.addEventListener('input', function () {
      SAVE.sens = parseInt(this.value, 10) || 100;
      sensMul = SAVE.sens / 100;
      setTxt('setSensV', (SAVE.sens / 100).toFixed(2));
      writeSave();
    });
  }

  var volEl = document.getElementById('setVol');
  if (volEl) {
    volEl.value = SAVE.vol;
    setTxt('setVolV', SAVE.vol + '%');
    volEl.addEventListener('input', function () {
      SAVE.vol = parseInt(this.value, 10);
      if (isNaN(SAVE.vol)) SAVE.vol = 70;
      volMul = SAVE.vol / 100;
      if (masterGain) masterGain.gain.value = volMul;
      setTxt('setVolV', SAVE.vol + '%');
      writeSave();
    });
  }

  var wipeBtn = document.getElementById('btnWipe');
  if (wipeBtn) wipeBtn.addEventListener('click', function () {
    if (!window.confirm('确定清空存档吗？金币和记录都会清零。')) return;
    SAVE = { name: '小玩家', avatar: '🐣', coins: 0, tier: 0, best: 0, bestWave: 0,
      totalKills: 0, bossKills: 0, sens: 100, vol: 70, quality: -1 };
    sensMul = 1; volMul = 0.7;
    if (masterGain) masterGain.gain.value = 0.7;
    writeSave();
    applyTier();
    fillProfile();
    refreshLobby();
    qi = defaultQuality();
    applyQuality();
    showTip('存档已重置', 1500);
  });

  /* ---------- 会员 ---------- */
  function buyTier(t) {
    if (SAVE.tier >= t) { showTip('你已经拥有了', 1400); return; }
    if (t === 2 && SAVE.tier < 1) { showTip('先解锁 VIP 吧', 1600); return; }
    var price = t === 1 ? 1000 : 3000;
    if (SAVE.coins < price) {
      showTip('金币不够，还差 ' + (price - SAVE.coins) + ' 个', 2000);
      return;
    }
    SAVE.coins -= price;
    SAVE.tier = t;
    writeSave();
    applyTier();
    refreshLobby();
    showTip(t === 1 ? 'VIP 已激活！金币 ×1.5' : 'SVIP 已激活！血量 +30', 2200);
  }

  var vipBtn = document.getElementById('btnVip');
  if (vipBtn) vipBtn.addEventListener('click', function () { buyTier(1); });
  var svipBtn = document.getElementById('btnSvip');
  if (svipBtn) svipBtn.addEventListener('click', function () { buyTier(2); });

  /* ---------- 武器一览 ---------- */
  (function buildWGrid() {
    var box = document.getElementById('wgrid');
    if (!box) return;
    var labels = ['1', '2', '3', '4', '5', '6', '7', '8', '9', '0'];
    var html = '';
    for (var i = 0; i < WEAPONS.length; i++) {
      html += '<div class="wcard2"><span class="n2">' + WEAPONS[i].name +
        '</span><span class="t2">按键 ' + (labels[i] || '') + '</span></div>';
    }
    box.innerHTML = html;
  })();

  /* ---------- 全屏 ---------- */
  function isFull() {
    return !!(document.fullscreenElement || document.webkitFullscreenElement);
  }

  function goFullscreen() {
    if (isFull()) return;
    var el = document.documentElement;
    try {
      var p = el.requestFullscreen ? el.requestFullscreen({ navigationUI: 'hide' }) : null;
      if (p && p.catch) p.catch(function () {});
    } catch (e) {}
  }

  function toggleFull() {
    if (isFull()) {
      try { document.exitFullscreen && document.exitFullscreen(); } catch (e) {}
    } else {
      goFullscreen();
    }
  }

  var fullBtn = document.getElementById('btnFull');
  if (fullBtn) fullBtn.addEventListener('click', function () {
    toggleFull();
    setTimeout(function () { if (!isFull()) showTip('浏览器拦了全屏，按 F11 手动开', 2400); }, 500);
  });
  var fullBtn2 = document.getElementById('btnFull2');
  if (fullBtn2) fullBtn2.addEventListener('click', function () { toggleFull(); });

  /* ---------- Boss ---------- */
  function updateBossBar() {
    var bar = document.getElementById('bossBar');
    if (!bar) return;
    var b = null;
    for (var i = 0; i < enemies.length; i++) {
      if (enemies[i].boss && !enemies[i].dead) { b = enemies[i]; break; }
    }
    if (!b || state === 'menu' || state === 'over') { bar.classList.remove('on'); return; }
    bar.classList.add('on');
    var f = document.getElementById('bossFill');
    if (f) f.style.width = Math.max(0, (b.hp / b.maxHp) * 100) + '%';
  }

  function winGame() {
    if (state !== 'playing') return;
    state = 'over';
    setScope(false);
    canvas.style.cursor = 'crosshair';
    try { document.exitPointerLock(); } catch (e) {}
    SAVE.bossKills++;
    awardCoins(bossMode ? (SAVE.tier === 2 ? 500 : 0) : 0);
    finishRun();
    updateBossBar();
    setTxt('winScore', score);
    setTxt('winCoins', bossMode ? Math.round(500 * coinMul()) : 0);
    setTxt('winKills', kills);
    var w = document.getElementById('win');
    if (w) w.classList.remove('hidden');
  }

  function endRunNow() {
    if (state === 'menu') return;
    firing = false;
    try { for (var q in keys) keys[q] = false; } catch (e) {}
    PREP = 0;
    try { document.exitPointerLock(); } catch (e) {}
    backToMenu();
    showTip('已结束本局，回到大厅', 1600);
  }
  document.getElementById('btnEndRun').addEventListener('click', function (e) {
    e.preventDefault(); e.stopPropagation();
    endRunNow();
  });
  document.getElementById('btnPauseQuit').addEventListener('click', function (e) {
    e.preventDefault(); e.stopPropagation();
    endRunNow();
  });

  function backToMenu() {
    state = 'menu';
    try { document.exitPointerLock(); } catch (e) {}
    try { mpReset(); } catch (e) {}
    stopNet();
    overEl.classList.add('hidden');
    pauseEl.classList.add('hidden');
    var w = document.getElementById('win');
    if (w) w.classList.add('hidden');
    menuEl.classList.remove('hidden');
    canvas.style.cursor = 'crosshair';
    updateBossBar();
    refreshLobby();
  }

  var bw = document.getElementById('btnWinBack');
  if (bw) bw.addEventListener('click', backToMenu);
  var bo = document.getElementById('btnOverBack');
  if (bo) bo.addEventListener('click', backToMenu);

  var bossBtn = document.getElementById('btnBoss');
  if (bossBtn) bossBtn.addEventListener('click', function () { RUN_CUSTOM = false; startGame('boss'); });

  applyTier();
  refreshLobby();
  fillProfile();

  /* ==================================================================
     19. 枪战 AI 战术系统（本地规则引擎）
     ================================================================== */
  var AI_STRAT = [
    { n: '正面突击' },
    { n: '两翼包抄' },
    { n: '远程游走' },
    { n: '集火一点' }
  ];
  var aiIdx = 0, aiT = 0;

  function updateAiChip() {
    var el = document.getElementById('aiChip');
    if (!el) return;
    el.innerHTML = '<b>AI 战术</b>' + AI_STRAT[aiIdx].n;
  }

  function tickAI(dt) {
    aiT += dt;
    if (aiT >= 9) {
      aiT = 0;
      aiIdx = (aiIdx + 1) % AI_STRAT.length;
      updateAiChip();
    }
  }

  /* ---------- 画质分段控件（首页 + 设置各一份） ---------- */
  var qsegEls = [document.getElementById('qseg'), document.getElementById('qseg2')];

  function syncQSeg() {
    if (!qsegEls) return;
    for (var s = 0; s < qsegEls.length; s++) {
      var box = qsegEls[s];
      if (!box) continue;
      var bs = box.querySelectorAll('button');
      for (var i = 0; i < bs.length; i++) bs[i].classList.toggle('on', i === qi);
    }
  }

  (function bindQS() {
    for (var s = 0; s < qsegEls.length; s++) {
      (function (box) {
        if (!box) return;
        box.addEventListener('click', function (e) {
          var b = e.target;
          while (b && b !== box && b.tagName !== 'BUTTON') b = b.parentNode;
          if (!b || b.tagName !== 'BUTTON') return;
          qi = parseInt(b.getAttribute('data-q'), 10) || 0;
          SAVE.quality = qi;
          writeSave();
          applyQuality();
        });
      })(qsegEls[s]);
    }
  })();

  resetGame();
  applyQuality();
  animate();

  /* ==================================================================
     15. 账号 / 排行榜 / 房间联机 / 聊天
     ================================================================== */
  var ACC_KEY = 'blockzone3d_accounts_v1';
  var BOARD_KEY = 'blockzone3d_board_v1';
  var ACC = {};
  var CUR_USER = '';

  (function loadAcc() {
    try {
      var raw = localStorage.getItem(ACC_KEY);
      if (raw) ACC = JSON.parse(raw) || {};
      CUR_USER = localStorage.getItem('blockzone3d_cur') || '';
    } catch (e) {}
  })();

  function hashPass(s) {
    var h = 5381;
    for (var i = 0; i < s.length; i++) h = ((h << 5) + h + s.charCodeAt(i)) | 0;
    return 'h' + (h >>> 0).toString(36);
  }

  function saveAcc() {
    try {
      localStorage.setItem(ACC_KEY, JSON.stringify(ACC));
      localStorage.setItem('blockzone3d_cur', CUR_USER);
    } catch (e) {}
  }

  function refreshAcc() {
    setTxt('accName', CUR_USER || '未登录');
    var msg = document.getElementById('accMsg');
    if (msg) msg.textContent = CUR_USER ? ('当前账号：' + CUR_USER) : '';
  }

  function closeAcc() {
    var m = document.getElementById('accModal');
    if (m) m.classList.add('hidden');
  }

  function openAcc() {
    var u = document.getElementById('accUser');
    if (u) u.value = CUR_USER || SAVE.name || '';
    var p = document.getElementById('accPass');
    if (p) p.value = '';
    var m = document.getElementById('accModal');
    if (m) m.classList.remove('hidden');
    refreshAcc();
  }

  function doLogin() {
    var uEl = document.getElementById('accUser');
    var pEl = document.getElementById('accPass');
    var msg = document.getElementById('accMsg');
    var u = uEl ? uEl.value.trim().slice(0, 12) : '';
    var p = pEl ? pEl.value : '';
    if (!u) { if (msg) msg.textContent = '先填昵称'; return; }
    if (p.length < 4) { if (msg) msg.textContent = '密码至少 4 位'; return; }

    if (CUR_USER) writeSave();          // 先把当前账号存回去

    var rec = ACC[u];
    if (rec) {
      if (rec.pass !== hashPass(p)) { if (msg) msg.textContent = '密码不对'; return; }
      if (rec.save) {
        for (var k in SAVE) if (rec.save[k] !== undefined && rec.save[k] !== null) SAVE[k] = rec.save[k];
      }
    } else {
      ACC[u] = { pass: hashPass(p), save: null };
    }

    CUR_USER = u;
    SAVE.name = u;
    writeSave();

    sensMul = Math.max(0.2, Math.min(3, SAVE.sens / 100));
    volMul = Math.max(0, Math.min(1, SAVE.vol / 100));
    qi = (SAVE.quality < 0) ? defaultQuality() : Math.max(0, Math.min(QUALITY.length - 1, SAVE.quality | 0));
    perfMode = !!SAVE.perf;
    applyPerfMode();
    applyTier();
    applyQuality();
    refreshLobby();
    fillProfile();
    refreshAcc();
    closeAcc();
    showTip('已登录：' + u, 1600);
  }

  function doLogout() {
    if (CUR_USER) writeSave();
    CUR_USER = '';
    saveAcc();
    refreshAcc();
    showTip('已退出登录', 1400);
  }

  var accChip = document.getElementById('accChip');
  if (accChip) accChip.addEventListener('click', openAcc);
  var accClose = document.getElementById('accClose');
  if (accClose) accClose.addEventListener('click', closeAcc);
  var loginBtn = document.getElementById('btnLogin');
  if (loginBtn) loginBtn.addEventListener('click', doLogin);
  var logoutBtn = document.getElementById('btnLogout');
  if (logoutBtn) logoutBtn.addEventListener('click', doLogout);

  /* ---------- 排行榜 ---------- */
  var BOARD = [];
  (function loadBoard() {
    try {
      var r = localStorage.getItem(BOARD_KEY);
      if (r) BOARD = JSON.parse(r) || [];
    } catch (e) {}
  })();

  var rankSort = 'score';

  function pushBoard() {
    BOARD.push({
      n: SAVE.name || '玩家', s: score, k: kills, w: wave,
      b: bossMode ? 1 : 0, t: Date.now()
    });
    if (BOARD.length > 120) BOARD = BOARD.slice(-120);
    try { localStorage.setItem(BOARD_KEY, JSON.stringify(BOARD)); } catch (e) {}
    renderRank();
  }

  function renderRank() {
    var box = document.getElementById('rankList');
    if (!box) return;
    var arr = BOARD.slice().sort(function (a, b) {
      if (rankSort === 'kills') return b.k - a.k;
      if (rankSort === 'wave') return b.w - a.w;
      return b.s - a.s;
    }).slice(0, 20);

    if (!arr.length) {
      box.innerHTML = '<div class="rk-empty">还没有战绩，先去打一局</div>';
      return;
    }

    var html = '';
    for (var i = 0; i < arr.length; i++) {
      var e = arr[i];
      var cls = i === 0 ? ' top1' : (i === 1 ? ' top2' : (i === 2 ? ' top3' : ''));
      var medal = i === 0 ? '🥇' : (i === 1 ? '🥈' : (i === 2 ? '🥉' : (i + 1)));
      var val = rankSort === 'kills' ? (e.k + ' 杀')
        : (rankSort === 'wave' ? ('第 ' + e.w + ' 波') : e.s);
      var d = new Date(e.t || Date.now());
      var dt = (d.getMonth() + 1) + '/' + d.getDate();
      html += '<div class="rk' + cls + '"><div class="no">' + medal + '</div><div class="nm">' +
        e.n + (e.b ? ' <span style="color:#ff9b8a;font-size:10px">BOSS</span>' : '') +
        '</div><div class="sc">' + val + '</div><div class="dt">' + dt + '</div></div>';
    }
    box.innerHTML = html;
  }

  (function bindRankTabs() {
    var ts = document.querySelectorAll('.rank-tabs .rt');
    for (var i = 0; i < ts.length; i++) {
      ts[i].addEventListener('click', function () {
        rankSort = this.getAttribute('data-sort') || 'score';
        for (var j = 0; j < ts.length; j++) ts[j].classList.toggle('on', ts[j] === this);
        renderRank();
      });
    }
  })();

  /* ---------- 房间联机（同浏览器多标签页） ---------- */
  var ROOM = { code: '', ch: null, members: {}, timer: null };
  var MY_ID = 'p' + Math.random().toString(36).slice(2, 9);

  function setChatWarn(t) {
    var w = document.getElementById('chatWarn');
    if (w) w.textContent = t || '';
  }

  function addChat(who, text) {
    var log = document.getElementById('chatLog');
    if (!log) return;
    var d = document.createElement('div');
    var b = document.createElement('b');
    b.textContent = who + '：';
    d.appendChild(b);
    d.appendChild(document.createTextNode(text));
    log.appendChild(d);
    log.scrollTop = log.scrollHeight;
  }

  function addSys(text) {
    var log = document.getElementById('chatLog');
    if (!log) return;
    var d = document.createElement('div');
    d.className = 'sys';
    d.textContent = text;
    log.appendChild(d);
    log.scrollTop = log.scrollHeight;
  }

  function broadcast(type, extra) {
    if (!ROOM.ch) return;
    var msg = { id: MY_ID, type: type, name: (SAVE.name || '玩家') };
    if (extra) for (var k in extra) msg[k] = extra[k];
    try { ROOM.ch.postMessage(msg); } catch (e) {}
  }

  function renderMembers() {
    var box = document.getElementById('roomMembers');
    if (!box) return;
    var html = '<div class="mb me"><span class="dot"></span><span>' +
      (SAVE.name || '我') + '（我）</span></div>';
    var n = 1;
    for (var id in ROOM.members) {
      if (!ROOM.members.hasOwnProperty(id)) continue;
      n++;
      html += '<div class="mb"><span class="dot"></span><span>' + ROOM.members[id].name + '</span></div>';
    }
    box.innerHTML = html;
    setTxt('roomCount', n);
  }

  function onRoomMsg(ev) {
    var m = ev.data;
    if (!m || !m.id || m.id === MY_ID) return;
    if (m.type === 'p' || m.type === 'hit' || m.type === 'die') { netOnMsg(m); return; }
    if (m.type === 'hello' || m.type === 'hi') {
      ROOM.members[m.id] = { name: m.name, t: Date.now() };
      if (m.type === 'hello') broadcast('hi', {});
      renderMembers();
    } else if (m.type === 'bye') {
      delete ROOM.members[m.id];
      renderMembers();
    } else if (m.type === 'chat') {
      addChat(m.name || '玩家', String(m.text || '').slice(0, 60));
    }
  }

  function pruneMembers() {
    var now = Date.now(), changed = false;
    for (var id in ROOM.members) {
      if (!ROOM.members.hasOwnProperty(id)) continue;
      if (now - ROOM.members[id].t > 5200) { delete ROOM.members[id]; changed = true; }
    }
    if (changed) renderMembers();
  }

  function leaveRoom(silent) {
    if (ROOM.ch) {
      broadcast('bye', {});
      try { ROOM.ch.close(); } catch (e) {}
      ROOM.ch = null;
    }
    if (ROOM.timer) { clearInterval(ROOM.timer); ROOM.timer = null; }
    ROOM.members = {};
    ROOM.code = '';
    if (!silent) {
      var o = document.getElementById('roomOut'), i2 = document.getElementById('roomIn');
      if (o) o.style.display = 'block';
      if (i2) i2.style.display = 'none';
    }
  }

  function enterRoom(code) {
    if (typeof BroadcastChannel === 'undefined') {
      setChatWarn('这个浏览器不支持房间联机');
      return;
    }
    leaveRoom(true);
    ROOM.code = code;
    ROOM.members = {};
    ROOM.ch = new BroadcastChannel('blockzone_room_' + code);
    ROOM.ch.onmessage = onRoomMsg;

    var o = document.getElementById('roomOut'), i2 = document.getElementById('roomIn');
    if (o) o.style.display = 'none';
    if (i2) i2.style.display = 'block';
    setTxt('roomCodeShow', code);
    var log = document.getElementById('chatLog');
    if (log) log.innerHTML = '';
    setChatWarn('');
    addSys('房间 ' + code + ' 已就绪，把房号发给另一个标签页');
    if (banLeft() > 0) setChatWarn('你被禁言中，还剩 ' + Math.ceil(banLeft() / 86400000) + ' 天');

    broadcast('hello', {});
    ROOM.timer = setInterval(function () { broadcast('hello', {}); pruneMembers(); }, 1800);
    renderMembers();
  }

  function genCode() {
    var s = 'ABCDEFGHJKLMNPQRSTUVWXYZ23456789';
    var c = '';
    for (var i = 0; i < 6; i++) c += s[(Math.random() * s.length) | 0];
    return c;
  }

  var btnCreate = document.getElementById('btnCreateRoom');
  if (btnCreate) btnCreate.addEventListener('click', function () { enterRoom(genCode()); });

  var btnJoin = document.getElementById('btnJoinRoom');
  if (btnJoin) btnJoin.addEventListener('click', function () {
    var inp = document.getElementById('roomCodeInput');
    var c = inp ? inp.value.trim().toUpperCase() : '';
    if (c.length !== 6) { showTip('房号是 6 位', 1600); return; }
    enterRoom(c);
  });

  var btnLeave = document.getElementById('btnLeaveRoom');
  if (btnLeave) btnLeave.addEventListener('click', function () { leaveRoom(false); });

  var btnCopy = document.getElementById('btnCopyRoom');
  if (btnCopy) btnCopy.addEventListener('click', function () {
    var c = ROOM.code;
    if (!c) return;
    try {
      if (navigator.clipboard) navigator.clipboard.writeText(c);
      showTip('房号已复制：' + c, 1600);
    } catch (e) { showTip('房号：' + c, 2000); }
  });

  /* ---------- 聊天 + 骂人检测 ---------- */
  var BAD = ['傻逼', '煞笔', '沙比', 'sb', '草泥马', '操你', '你妈', '尼玛', '狗东西',
    '废物', '智障', '脑残', '去死', 'nmsl', 'cnm', 'fuck', 'shit', 'bitch'];

  function normText(s) {
    return String(s).toLowerCase().replace(/[\s\.\,\!\?\~\-\_\*\#\@\(\)\[\]\{\}]/g, '');
  }

  function isBad(s) {
    var t = normText(s);
    for (var i = 0; i < BAD.length; i++) if (t.indexOf(BAD[i]) >= 0) return true;
    return false;
  }

  function banLeft() {
    if (!SAVE.banUntil) return 0;
    var d = SAVE.banUntil - Date.now();
    return d > 0 ? d : 0;
  }

  function sendChat() {
    var inp = document.getElementById('chatInput');
    if (!inp) return;
    var txt = inp.value.trim();
    if (!txt) return;

    var left = banLeft();
    if (left > 0) {
      setChatWarn('你还在封号期，还剩 ' + Math.ceil(left / 86400000) + ' 天');
      return;
    }

    if (isBad(txt)) {
      SAVE.badCount = (SAVE.badCount || 0) + 1;
      if (SAVE.badCount >= 3) {
        SAVE.banUntil = Date.now() + 15 * 86400000;
        SAVE.badCount = 0;
        writeSave();
        setChatWarn('骂人 3 次，已封号 15 天');
        addSys('系统：' + (SAVE.name || '玩家') + ' 多次骂人，封号 15 天');
        return;
      }
      writeSave();
      setChatWarn('检测到骂人，警告 ' + SAVE.badCount + '/3，再骂 ' +
        (3 - SAVE.badCount) + ' 次就封号 15 天');
      return;
    }

    SAVE.badCount = 0;
    inp.value = '';
    setChatWarn('');
    addChat(SAVE.name || '我', txt);
    broadcast('chat', { text: txt });
  }

  var chatSend = document.getElementById('btnChatSend');
  if (chatSend) chatSend.addEventListener('click', sendChat);
  var chatInput = document.getElementById('chatInput');
  if (chatInput) chatInput.addEventListener('keydown', function (e) {
    if (e.key === 'Enter') { e.preventDefault(); sendChat(); }
  });

  /* ---------- 性能模式 ---------- */
  var perfMode = !!SAVE.perf;

  function applyPerfMode() {
    var btn = document.getElementById('btnPerfMode');
    if (btn) btn.textContent = perfMode ? '已开启' : '关闭';
    if (!sun) return;
    if (perfMode) {
      renderer.shadowMap.enabled = false;
      sun.castShadow = false;
      scene.traverse(function (o) {
        if (o.isMesh && o.material) o.material.needsUpdate = true;
      });
    } else {
      renderer.shadowMap.enabled = true;
      sun.castShadow = true;
    }
  }

  function sync360() {
    var box = document.getElementById('seg360');
    if (!box) return;
    var bs = box.querySelectorAll('button');
    for (var i = 0; i < bs.length; i++) {
      bs[i].classList.toggle('on', (bs[i].getAttribute('data-f') === '1') === FREE360);
    }
  }
  function set360(v) {
    FREE360 = !!v;
    SAVE.free360 = FREE360 ? 1 : 0;
    writeSave();
    sync360();
    if (!FREE360) pitch = Math.max(-PITCH_MAX, Math.min(PITCH_MAX, pitch));
    showTip(FREE360 ? '视角：上下 360°（能翻过头顶）' : '视角：上下 180°（标准，水平仍可转满 360°）', 1800);
  }
  sync360();
  (function bind360() {
    var box = document.getElementById('seg360');
    if (!box) return;
    box.addEventListener('click', function (e) {
      var b = e.target && e.target.closest ? e.target.closest('button') : null;
      if (!b) return;
      set360(b.getAttribute('data-f') === '1');
    });
  })();
  var perfBtn = document.getElementById('btnPerfMode');
  if (perfBtn) perfBtn.addEventListener('click', function () {
    perfMode = !perfMode;
    SAVE.perf = perfMode ? 1 : 0;
    writeSave();
    applyPerfMode();
    applyQuality();
    showTip(perfMode ? '性能模式已开启' : '性能模式已关闭', 1500);
  });

  refreshAcc();
  renderRank();
  applyPerfMode();

  /* ==================================================================
     16. 等级 / 铠甲 / 皮肤 / 签到
     ================================================================== */
  var ARMOR = [
    { n: '不穿甲', r: 0.00, c: 0 },
    { n: '1 套 · 轻型', r: 0.10, c: 200 },
    { n: '2 套 · 标准', r: 0.20, c: 600 },
    { n: '3 套 · 加强', r: 0.30, c: 1400 },
    { n: '4 套 · 重装', r: 0.40, c: 2600 },
    { n: '5 套 · 特种', r: 0.50, c: 4200 },
    { n: '6 套 · 泰坦', r: 0.62, c: 6800 }
  ];

  var SKINS = [
    { key: 'stock', n: '原厂', p: 0, sw: 'linear-gradient(135deg,#3a4048,#22262c)', c: null },
    { key: 'desert', n: '沙漠', p: 500, sw: 'linear-gradient(135deg,#b0a077,#7a6a44)',
      c: { dark: 0x3a352c, dark2: 0x2a251d, olive: 0x9c8a63, wood: 0x8a6a3a, poly: 0x2a251d, tan: 0xa89b7a, gray: 0x8f8266 } },
    { key: 'snow', n: '雪地', p: 800, sw: 'linear-gradient(135deg,#e6eef4,#a9b7c2)',
      c: { dark: 0x5b6670, dark2: 0x424c55, olive: 0xc9d3da, wood: 0xb9c2c9, poly: 0x3a444d, tan: 0xd5dde3, gray: 0xdfe7ec } },
    { key: 'neon', n: '霓虹', p: 1500, sw: 'linear-gradient(135deg,#2ff0d0,#0b3a44)',
      c: { dark: 0x10161c, dark2: 0x0a1016, olive: 0x123a3f, wood: 0x0f2f36, poly: 0x0a1016, tan: 0x1c5a63, steel: 0x2ff0d0 } },
    { key: 'gold', n: '黄金', p: 2500, sw: 'linear-gradient(135deg,#ffe08a,#b8892a)',
      c: { dark: 0x2b2412, dark2: 0x1c170c, olive: 0x8c6f1f, wood: 0xb08a2a, poly: 0x1c170c, tan: 0xc9a83c, steel: 0xffd166, chrome: 0xffe08a } },
    { key: 'camo', n: '迷彩', p: 900, sw: 'linear-gradient(135deg,#7d8a58,#39412a)',
      c: { dark: 0x33382a, dark2: 0x232719, olive: 0x6b7a4a, wood: 0x5a4a2a, poly: 0x2a2f22, tan: 0x8a8a5a, gray: 0x7a7f66 } },
    { key: 'forest', n: '森林', p: 1100, sw: 'linear-gradient(135deg,#5d8a4a,#1f3320)',
      c: { dark: 0x24301f, dark2: 0x17210f, olive: 0x3f6a3a, wood: 0x6b5030, poly: 0x1b2417, tan: 0x4f7248, gray: 0x6f7a5e } },
    { key: 'ocean', n: '深海', p: 1400, sw: 'linear-gradient(135deg,#2f8fb8,#0c2b3a)',
      c: { dark: 0x1d2f3a, dark2: 0x122029, olive: 0x2f7fa8, wood: 0x2a4a5a, poly: 0x16242c, tan: 0x3d6d84, gray: 0x4a7d94, steel: 0x9fd8f0 } },
    { key: 'lava', n: '熔岩', p: 2000, sw: 'linear-gradient(135deg,#ff7a3d,#4a1608)',
      c: { dark: 0x2e1810, dark2: 0x1d0f0a, olive: 0xb84a1f, wood: 0x7a3a18, poly: 0x20120c, tan: 0xc46a2a, steel: 0xffb066 } }
  ];

  var BASECOL = {};
  for (var bk in MAT) {
    if (MAT[bk] && MAT[bk].color) BASECOL[bk] = MAT[bk].color.getHex();
  }

  function applySkin(key) {
    var sk = SKINS[0];
    for (var i = 0; i < SKINS.length; i++) if (SKINS[i].key === key) sk = SKINS[i];
    for (var k in BASECOL) {
      if (!MAT[k] || !MAT[k].color) continue;
      var col = (sk.c && sk.c[k] !== undefined) ? sk.c[k] : BASECOL[k];
      MAT[k].color.setHex(col);
    }
  }

  function levelOf() { return 1 + Math.floor((SAVE.exp || 0) / 150); }
  function expInLevel() { return (SAVE.exp || 0) % 150; }

  function todayStr() {
    var d = new Date();
    return d.getFullYear() + '-' + (d.getMonth() + 1) + '-' + d.getDate();
  }

  function renderGear() {
    var ag = document.getElementById('armorGrid');
    if (ag) {
      var own = SAVE.armorOwn || 0;
      var cur = SAVE.armor || 0;
      var html = '';
      for (var i = 0; i < ARMOR.length; i++) {
        var a = ARMOR[i];
        var has = i <= own;
        var cls = 'ar' + (has ? ' own' : '') + (i === cur ? ' cur' : '');
        var price = has ? (i === cur ? '正在装备' : '点击装备')
          : (SAVE.coins >= a.c ? '买下 · ' + a.c + ' 金币' : '还差 ' + (a.c - SAVE.coins) + ' 金币');
        html += '<div class="' + cls + '" data-armor="' + i + '">' +
          '<div class="an">' + a.n + '</div>' +
          '<div class="ad">减伤 ' + Math.round(a.r * 100) + '%</div>' +
          '<div class="ap">' + price + '</div></div>';
      }
      ag.innerHTML = html;
    }

    var sg = document.getElementById('skinGrid');
    if (sg) {
      var owned = SAVE.skins || ['stock'];
      var wear = SAVE.skin || 'stock';
      var h2 = '';
      for (var s = 0; s < SKINS.length; s++) {
        var sk = SKINS[s];
        var hasIt = owned.indexOf(sk.key) >= 0;
        h2 += '<div class="sk' + (wear === sk.key ? ' cur' : '') + '" data-skin="' + sk.key + '">' +
          '<div class="sw" style="background:' + sk.sw + '"></div>' +
          '<div class="sn">' + sk.n + '</div>' +
          '<div class="sp">' + (hasIt ? (wear === sk.key ? '使用中' : '点击穿上')
            : (SAVE.coins >= sk.p ? '买下 · ' + sk.p + ' 金币' : '还差 ' + (sk.p - SAVE.coins) + ' 金币')) + '</div></div>';
      }
      sg.innerHTML = h2;
    }

    var d = document.getElementById('signDay');
    if (d) {
      if (SAVE.signDate === todayStr()) d.textContent = '今天已签到 · 连签 ' + (SAVE.streak || 1) + ' 天';
      else d.textContent = '今天还没签到';
    }
    var sub = document.getElementById('signSub');
    if (sub && SAVE.streak > 1 && SAVE.signDate === todayStr()) {
      sub.textContent = '连签 ' + SAVE.streak + ' 天，明天再签能拿 ' +
        (200 + Math.min(SAVE.streak, 6) * 50) + ' 金币';
    }
  }

  function buyOrEquipArmor(i) {
    var own = SAVE.armorOwn || 0;
    if (i <= own) {
      SAVE.armor = i;
      writeSave();
      renderGear();
      updateArmorLabel();
      showTip('已装备 ' + ARMOR[i].n, 1400);
      return;
    }
    var cost = ARMOR[i].c;
    if (SAVE.coins < cost) { showTip('金币不够，还差 ' + (cost - SAVE.coins) + ' 个', 2200); return; }
    SAVE.coins -= cost;
    SAVE.armorOwn = i;
    SAVE.armor = i;
    writeSave();
    refreshLobby();
    renderGear();
    updateArmorLabel();
    showTip('已装备 ' + ARMOR[i].n, 1800);
  }

  function buyOrWearSkin(key) {
    var sk = SKINS[0];
    for (var i = 0; i < SKINS.length; i++) if (SKINS[i].key === key) sk = SKINS[i];
    var owned = SAVE.skins || ['stock'];
    if (owned.indexOf(key) >= 0) {
      SAVE.skin = key;
      writeSave();
      applySkin(key);
      renderGear();
      showTip('已换皮肤：' + sk.n, 1400);
      return;
    }
    if (SAVE.coins < sk.p) { showTip('金币不够，还差 ' + (sk.p - SAVE.coins) + ' 个', 2200); return; }
    SAVE.coins -= sk.p;
    owned.push(key);
    SAVE.skins = owned;
    SAVE.skin = key;
    writeSave();
    applySkin(key);
    refreshLobby();
    renderGear();
    showTip('解锁皮肤：' + sk.n, 1800);
  }

  function doSign() {
    if (SAVE.signDate === todayStr()) { showTip('今天已经签过了，明天再来', 1800); return; }
    var y = new Date();
    y.setDate(y.getDate() - 1);
    var ys = y.getFullYear() + '-' + (y.getMonth() + 1) + '-' + y.getDate();
    SAVE.streak = (SAVE.signDate === ys) ? ((SAVE.streak || 1) + 1) : 1;
    var bonus = 200 + Math.min(SAVE.streak - 1, 6) * 50;
    SAVE.signDate = todayStr();
    SAVE.coins += bonus;
    writeSave();
    refreshLobby();
    renderGear();
    showTip('签到成功 +' + bonus + ' 金币', 2200);
  }

  (function bindGear() {
    var ag = document.getElementById('armorGrid');
    if (ag) ag.addEventListener('click', function (e) {
      var t = e.target;
      while (t && t !== ag && !t.getAttribute('data-armor')) t = t.parentNode;
      if (!t || t === ag) return;
      buyOrEquipArmor(parseInt(t.getAttribute('data-armor'), 10) || 0);
    });
    var sg = document.getElementById('skinGrid');
    if (sg) sg.addEventListener('click', function (e) {
      var t = e.target;
      while (t && t !== sg && !t.getAttribute('data-skin')) t = t.parentNode;
      if (!t || t === sg) return;
      buyOrWearSkin(t.getAttribute('data-skin'));
    });
    var sb = document.getElementById('btnSign');
    if (sb) sb.addEventListener('click', doSign);
  })();

  function updateArmorLabel() {
    var el = document.querySelector('#hpWrap .label');
    if (!el) return;
    var lv = SAVE.armor || 0;
    el.textContent = lv > 0 ? ('生命值 · ' + ARMOR[lv].n) : '生命值';
  }

  applySkin(SAVE.skin || 'stock');
  updateArmorLabel();
  renderGear();

  /* ==================================================================
     17. 联机对战（同一浏览器多标签页）
     ================================================================== */
  var NET = { on: false, others: {}, lastSend: 0, hp: 100 };

  var NET_GEO = {
    head: new THREE.BoxGeometry(0.46, 0.46, 0.46),
    body: new THREE.BoxGeometry(0.50, 0.56, 0.28),
    arm: new THREE.BoxGeometry(0.17, 0.50, 0.17),
    leg: new THREE.BoxGeometry(0.19, 0.54, 0.19)
  };

  function nameSprite(text) {
    var c = document.createElement('canvas');
    c.width = 256; c.height = 64;
    var g = c.getContext('2d');
    g.fillStyle = 'rgba(6,10,16,.55)';
    g.fillRect(0, 0, 256, 64);
    g.font = 'bold 30px "Microsoft YaHei",sans-serif';
    g.fillStyle = '#9ff5c9';
    g.textAlign = 'center';
    g.textBaseline = 'middle';
    g.fillText(String(text).slice(0, 8), 128, 34);
    var tex = new THREE.CanvasTexture(c);
    var sp = new THREE.Sprite(new THREE.SpriteMaterial({ map: tex, transparent: true, depthTest: false }));
    sp.scale.set(1.5, 0.375, 1);
    sp.position.y = 2.35;
    sp.raycast = function () {};
    return sp;
  }

  function netSpawn(id, name) {
    var g = new THREE.Group();
    var hue = (id.charCodeAt(id.length - 1) % 12) / 12;
    var skin = new THREE.MeshStandardMaterial({ color: 0xf2c9a0, roughness: 0.85 });
    var cloth = new THREE.MeshStandardMaterial({
      color: new THREE.Color().setHSL(hue, 0.5, 0.52), roughness: 0.8
    });
    var pants = new THREE.MeshStandardMaterial({ color: 0x2f3a4a, roughness: 0.85 });

    function part(geo, mat, x, y, z) {
      var m = new THREE.Mesh(geo, mat);
      m.position.set(x, y, z);
      m.castShadow = true;
      g.add(m);
      return m;
    }
    part(NET_GEO.head, skin, 0, 1.60, 0);
    part(NET_GEO.body, cloth, 0, 1.02, 0);
    part(NET_GEO.arm, cloth, -0.335, 1.02, 0);
    part(NET_GEO.arm, cloth, 0.335, 1.02, 0);
    part(NET_GEO.leg, pants, -0.125, 0.40, 0);
    part(NET_GEO.leg, pants, 0.125, 0.40, 0);
    g.add(nameSprite(name));

    g.userData.netId = id;
    g.position.set(0, 0, 20);
    scene.add(g);

    var o = { group: g, tgt: new THREE.Vector3(0, 0, 20), yaw: 0, seen: performance.now() };
    NET.others[id] = o;
    return o;
  }

  function netMeshes() {
    var arr = [];
    for (var id in NET.others) {
      if (NET.others.hasOwnProperty(id)) arr.push(NET.others[id].group);
    }
    return arr;
  }

  function hitNet(id, dmg, point) {
    showHit();
    soundHit();
    burst(point, 0xff6b6b);
    broadcast('hit', { to: id, dmg: Math.min(45, Math.round(dmg)) });
  }

  function updateNet(dt) {
    if (!NET.on) return;
    var now = performance.now() / 1000;
    if (ROOM.ch && now - NET.lastSend > 0.11) {
      NET.lastSend = now;
      broadcast('p', {
        x: player.pos.x, y: player.pos.y, z: player.pos.z, yaw: yaw, pitch: pitch
      });
    }
    for (var id in NET.others) {
      if (!NET.others.hasOwnProperty(id)) continue;
      var o = NET.others[id];
      o.group.position.lerp(o.tgt, Math.min(1, dt * 12));
      o.group.rotation.y = o.yaw;
      if (performance.now() - o.seen > 7000) {
        scene.remove(o.group);
        delete NET.others[id];
      }
    }
    setTxt('netHp', NET.hp);
  }

  function netOnMsg(m) {
    if (!NET.on) return;

    if (m.type === 'p') {
      var o = NET.others[m.id] || netSpawn(m.id, m.name || '玩家');
      o.tgt.set(m.x || 0, 0, m.z || 0);
      o.yaw = m.yaw || 0;
      o.seen = performance.now();
    } else if (m.type === 'hit') {
      if (m.to !== MY_ID) return;
      NET.hp -= (m.dmg || 20);
      dmgFlash.style.opacity = 0.55;
      setTimeout(function () { dmgFlash.style.opacity = 0; }, 110);
      if (NET.hp <= 0) {
        NET.hp = 100;
        broadcast('die', { by: m.id });
        player.pos.set((Math.random() - 0.5) * 20, EYE, 30);
        showTip('你被 ' + (m.name || '对手') + ' 打倒了，换个地方重生', 2200);
      }
    } else if (m.type === 'die') {
      if (m.by === MY_ID) {
        score += 200;
        kills++;
        awardCoins(25);
        updateHud();
        addSys('你击败了 ' + (m.name || '对手'));
      }
    }
  }

  function stopNet() {
    NET.on = false;
    for (var k in NET.others) {
      if (NET.others.hasOwnProperty(k)) scene.remove(NET.others[k].group);
    }
    NET.others = {};
  }

  function startOnline() {
    if (!ROOM.ch) { showTip('先进房间再打', 1800); return; }
    RUN_CUSTOM = false;
    stopNet();
    NET.on = true;
    NET.hp = 100;
    startGame('online');
    showTip('联机对战开始 · 队友在同一片战场', 2400);
  }

  var btnOnline = document.getElementById('btnOnline');
  if (btnOnline) btnOnline.addEventListener('click', startOnline);

  /* ==================================================================
     18. 地图 / 战利品 / 过关横幅 / 手部
     ================================================================== */
  var MAPS = [
    { key: 'desert', n: '沙漠基地', fog: 0xcbb99c, bg: 0xc9b79a,
      sky: [0x2f5f9a, 0xa2c3da, 0xdcc6a2], ground: 0xffffff },
    { key: 'snow', n: '雪原哨站', fog: 0xd3e0ec, bg: 0xd3e0ec,
      sky: [0x2a5680, 0xa6c6de, 0xe6f0f7], ground: 0xcfe0ef },
    { key: 'night', n: '夜城废墟', fog: 0x232a38, bg: 0x1a2130,
      sky: [0x070c16, 0x14203a, 0x2a3550], ground: 0x7f8898 }
  ];

  function applyMap(idx) {
    var m = MAPS[idx] || MAPS[0];
    if (scene.fog) scene.fog.color.setHex(m.fog);
    if (scene.background && scene.background.setHex) scene.background.setHex(m.bg);
    if (skyMat && skyMat.uniforms) {
      skyMat.uniforms.cTop.value.setHex(m.sky[0]);
      skyMat.uniforms.cMid.value.setHex(m.sky[1]);
      skyMat.uniforms.cBot.value.setHex(m.sky[2]);
    }
    if (M_FLOOR && M_FLOOR.color) M_FLOOR.color.setHex(m.ground);
    applyCustomBlocks(RUN_CUSTOM ? SAVE.customMap : '');
  }

  function renderMaps() {
    var box = document.getElementById('mapSeg');
    if (!box) return;
    var html = '';
    for (var i = 0; i < MAPS.length; i++) {
      html += '<button data-map="' + i + '"' +
        ((SAVE.map || 0) === i ? ' class="on"' : '') + '>' + MAPS[i].n + '</button>';
    }
    box.innerHTML = html;
  }

  (function bindMaps() {
    var box = document.getElementById('mapSeg');
    if (!box) return;
    box.addEventListener('click', function (e) {
      var b = e.target;
      while (b && b !== box && b.tagName !== 'BUTTON') b = b.parentNode;
      if (!b || b.tagName !== 'BUTTON') return;
      SAVE.map = parseInt(b.getAttribute('data-map'), 10) || 0;
      writeSave();
      applyMap(SAVE.map);
      renderMaps();
      showTip('地图：' + MAPS[SAVE.map].n, 1400);
    });
  })();

  /* ---------- 战利品 ---------- */
  var LOOT = [
    { key: 'scrap', n: '废铁', p: 5 },
    { key: 'alloy', n: '合金', p: 25 },
    { key: 'crystal', n: '晶石', p: 120 }
  ];

  function ensureLoot() {
    if (!SAVE.loot || typeof SAVE.loot !== 'object') SAVE.loot = {};
    for (var i = 0; i < LOOT.length; i++) {
      if (typeof SAVE.loot[LOOT[i].key] !== 'number') SAVE.loot[LOOT[i].key] = 0;
    }
  }

  function addLoot(k, boss) {
    ensureLoot();
    SAVE.loot.scrap += k;
    SAVE.loot.alloy += Math.floor(k / 3);
    if (boss) SAVE.loot.crystal += 3;
    else if (Math.random() < 0.34) SAVE.loot.crystal += 1;
  }

  function renderLoot() {
    ensureLoot();
    var box = document.getElementById('lootGrid');
    if (!box) return;
    var html = '';
    for (var i = 0; i < LOOT.length; i++) {
      var it = LOOT[i];
      html += '<div class="lt"><div class="ln">' + it.n + '</div><div class="lc">×' +
        SAVE.loot[it.key] + '</div><div class="lp">' + it.p + ' 金币 / 个</div></div>';
    }
    box.innerHTML = html;
    var total = 0;
    for (var j = 0; j < LOOT.length; j++) total += SAVE.loot[LOOT[j].key] * LOOT[j].p;
    setTxt('lootTotal', total);
  }

  function sellAll() {
    ensureLoot();
    var total = 0;
    for (var i = 0; i < LOOT.length; i++) {
      total += SAVE.loot[LOOT[i].key] * LOOT[i].p;
      SAVE.loot[LOOT[i].key] = 0;
    }
    if (total <= 0) { showTip('背包里没东西可卖', 1600); return; }
    SAVE.coins += total;
    writeSave();
    refreshLobby();
    renderLoot();
    showTip('卖出全部战利品 +' + total + ' 金币', 2200);
  }

  var btnSell = document.getElementById('btnSell');
  if (btnSell) btnSell.addEventListener('click', sellAll);

  /* ---------- 过关横幅 ---------- */
  var clearTimer = 0;

  function showClear(n) {
    var el = document.getElementById('clearBanner');
    if (!el) return;
    setTxt('clearText', '已通过第 ' + n + ' 关');
    el.classList.add('on');
    clearTimeout(clearTimer);
    clearTimer = setTimeout(function () { el.classList.remove('on'); }, 2300);
  }

  /* ---------- 手部（握枪） ---------- */
  (function buildHands() {
    var skinMat = new THREE.MeshStandardMaterial({ color: 0xe6b088, roughness: 0.72, metalness: 0 });
    skinMat.envMapIntensity = 0.24;
    var sleeveMat = new THREE.MeshStandardMaterial({ color: 0x33402c, roughness: 0.92 });
    sleeveMat.envMapIntensity = 0.16;
    var fistGeo = new THREE.BoxGeometry(0.078, 0.098, 0.092);
    var sleeveGeo = new THREE.BoxGeometry(0.092, 0.10, 0.135);

    function hand(x, y, z, rx, ry, rz) {
      var g = new THREE.Group();
      g.add(new THREE.Mesh(fistGeo, skinMat));
      var s = new THREE.Mesh(sleeveGeo, sleeveMat);
      s.position.set(0.004, -0.042, 0.108);
      g.add(s);
      g.position.set(x, y, z);
      g.rotation.set(rx, ry, rz);
      weaponHolder.add(g);
    }
    hand(0.006, -0.138, 0.030, -0.20, 0, 0.06);
    hand(-0.008, -0.052, -0.298, 0.28, 0, -0.12);
  })();

  renderMaps();
  renderLoot();
  /* ==================================================================
     22. 地图工坊 · 3D 建模版
     ================================================================== */
  var CMAPS_KEY = 'blockzone3d_custommaps_v1';
  var CMAPS = [];
  try { CMAPS = JSON.parse(localStorage.getItem(CMAPS_KEY) || '[]'); } catch (e) { CMAPS = []; }
  if (!CMAPS || !CMAPS.length) CMAPS = [];
  var customObst = [];
  var RUN_CUSTOM = false;   // 只有从「自制地图」进的局才铺自制方块
  var lbToastT = 0;

  var ED_R = 20;            // 半径 20 格 → 41 × 41 格建造区（80m × 80m）
  var ED_CELL = 2;          // 每格 2 米
  var ED_MAXH = 12;         // 最高 6 层
  var ED_H = 2;             // 当前放置高度
  var ED_BRUSH = 1;         // 笔刷 1 / 3 / 5
  var ED_TOOL = 'add';      // add | del
  var ED_MAT = 0;           // 0 木箱 1 石头 2 铁皮
  var EDB = {};             // "i_j" -> {h, m}
  var ED_UNDO = [];
  var ED_COL = [0xb08556, 0x8f959c, 0x6b7f8f];
  var ED = { ready: false, open: false, raf: 0, w: 0, h: 0,
             theta: Math.PI * 0.25, phi: 0.62, dist: 96, tx: 0, tz: 4 };

  function edC(hex) {
    var c = new THREE.Color(hex);
    if (!THREE.ColorManagement || THREE.ColorManagement.enabled !== true) c.convertSRGBToLinear();
    return c;
  }

  function saveCMaps() {
    try { localStorage.setItem(CMAPS_KEY, JSON.stringify(CMAPS)); } catch (e) {}
  }

  function clearCustomBlocks() {
    for (var i = 0; i < customObst.length; i++) {
      scene.remove(customObst[i].mesh);
      var oi = obstacles.indexOf(customObst[i].obst);
      if (oi >= 0) obstacles.splice(oi, 1);
    }
    customObst = [];
  }

  function applyCustomBlocks(name) {
    clearCustomBlocks();
    if (!name) return;
    var def = null;
    for (var i = 0; i < CMAPS.length; i++) if (CMAPS[i].n === name) def = CMAPS[i];
    if (!def || !def.b) return;
    for (var j = 0; j < def.b.length && j < 700; j++) {
      var b = def.b[j];
      var mi = (b.length > 5 && b[5] >= 0 && b[5] < 3) ? b[5] : 0;
      var mat = (mi === 2) ? M_METAL : M_WOOD[mi];
      var mesh = addBlock(b[0], b[4] / 2, b[1], b[2], b[4], b[3], mat);
      customObst.push({ mesh: mesh, obst: obstacles[obstacles.length - 1] });
    }
  }

  /* ---------- 建模器：初始化 ---------- */
  var _edTex = null;
  function edTex() {
    if (_edTex) return _edTex;
    var S = 128, c = document.createElement('canvas');
    c.width = c.height = S;
    var g = c.getContext('2d');
    g.fillStyle = '#ffffff';
    g.fillRect(0, 0, S, S);
    for (var i = 0; i < 700; i++) {
      g.globalAlpha = 0.02 + Math.random() * 0.06;
      g.fillStyle = Math.random() > 0.5 ? '#000000' : '#ffffff';
      g.fillRect(Math.random() * S, Math.random() * S, 1 + Math.random() * 4, 1 + Math.random() * 4);
    }
    g.globalAlpha = 1;
    g.strokeStyle = 'rgba(0,0,0,.30)';
    g.lineWidth = 8;
    g.strokeRect(4, 4, S - 8, S - 8);
    g.strokeStyle = 'rgba(255,255,255,.20)';
    g.lineWidth = 2;
    g.strokeRect(11, 11, S - 22, S - 22);
    _edTex = new THREE.CanvasTexture(c);
    if (THREE.sRGBEncoding !== undefined) _edTex.encoding = THREE.sRGBEncoding;
    return _edTex;
  }

  function edInit() {
    if (ED.ready) return true;
    var cv = document.getElementById('edCanvas');
    if (!cv) return false;
    var ren;
    try {
      ren = new THREE.WebGLRenderer({ canvas: cv, antialias: true });
    } catch (e) { return false; }
    ren.setPixelRatio(Math.min(window.devicePixelRatio || 1, 1.6));
    if (THREE.sRGBEncoding !== undefined) ren.outputEncoding = THREE.sRGBEncoding;
    if (THREE.ACESFilmicToneMapping !== undefined) {
      ren.toneMapping = THREE.ACESFilmicToneMapping;
      ren.toneMappingExposure = 1.18;
    }

    var sc = new THREE.Scene();
    sc.background = edC(0x0b1118);
    var cam = new THREE.PerspectiveCamera(46, 1, 0.4, 900);

    sc.add(new THREE.HemisphereLight(edC(0xc9dcff), edC(0x1d2430), 1.5));
    var d1 = new THREE.DirectionalLight(0xffffff, 1.45);
    d1.position.set(50, 80, 40); sc.add(d1);
    var d2 = new THREE.DirectionalLight(edC(0x93b6ff), 0.55);
    d2.position.set(-60, 40, -50); sc.add(d2);

    var gp = new THREE.Mesh(
      new THREE.PlaneGeometry(ED_R * ED_CELL * 2 + 10, ED_R * ED_CELL * 2 + 10),
      new THREE.MeshStandardMaterial({ color: edC(0x1b2733), roughness: 1, metalness: 0 })
    );
    gp.rotation.x = -Math.PI / 2;
    sc.add(gp);

    var grid = new THREE.GridHelper(ED_R * ED_CELL * 2 + 2, ED_R * 2 + 1, edC(0x4f86ad), edC(0x24384a));
    grid.position.y = 0.02;
    sc.add(grid);

    var half = ED_R * ED_CELL + 1;
    var pts = [
      new THREE.Vector3(-half, 0.05, -half), new THREE.Vector3(half, 0.05, -half),
      new THREE.Vector3(half, 0.05, half), new THREE.Vector3(-half, 0.05, half),
      new THREE.Vector3(-half, 0.05, -half)
    ];
    sc.add(new THREE.Line(new THREE.BufferGeometry().setFromPoints(pts),
      new THREE.LineBasicMaterial({ color: edC(0x3f8fbb) })));

    var ring = new THREE.Mesh(
      new THREE.RingGeometry(1.1, 1.8, 36),
      new THREE.MeshBasicMaterial({ color: edC(0x7cf0b0), side: THREE.DoubleSide, transparent: true, opacity: 0.9 })
    );
    ring.rotation.x = -Math.PI / 2;
    ring.position.set(0, 0.06, 34);
    sc.add(ring);

    var cap = (ED_R * 2 + 1) * (ED_R * 2 + 1) * (ED_MAXH / 2);
    var inst = new THREE.InstancedMesh(
      new THREE.BoxGeometry(1, 1, 1),
      new THREE.MeshStandardMaterial({ color: 0xffffff, map: edTex(), roughness: 0.84, metalness: 0.06 }),
      cap
    );
    inst.instanceMatrix.setUsage(THREE.DynamicDrawUsage);
    var colBuf = new Float32Array(cap * 3);
    for (var ci0 = 0; ci0 < colBuf.length; ci0++) colBuf[ci0] = 1;
    inst.instanceColor = new THREE.InstancedBufferAttribute(colBuf, 3);
    inst.count = 0;
    sc.add(inst);

    var ghost = new THREE.Mesh(
      new THREE.BoxGeometry(1, 1, 1),
      new THREE.MeshBasicMaterial({ color: edC(0x7cf0b0), transparent: true, opacity: 0.24, depthWrite: false })
    );
    ghost.add(new THREE.LineSegments(
      new THREE.EdgesGeometry(new THREE.BoxGeometry(1, 1, 1)),
      new THREE.LineBasicMaterial({ color: edC(0x7cf0b0), transparent: true, opacity: 0.95 })
    ));
    ghost.visible = false;
    sc.add(ghost);

    ED.ren = ren; ED.scene = sc; ED.cam = cam; ED.inst = inst; ED.ghost = ghost;
    ED.grid = grid; ED.ground = gp; ED.dummy = new THREE.Object3D(); ED.order = [];
    ED.ready = true;
    edBind();
    return true;
  }

  /* ---------- 建模器：重建实例 ---------- */
  function edRebuild() {
    if (!ED.ready) return;
    var dummy = ED.dummy, inst = ED.inst, col = new THREE.Color();
    var order = [], n = 0, cols = 0;
    var cap = inst.instanceMatrix.count;
    for (var k in EDB) {
      var cell = EDB[k];
      if (!cell || !(cell.h > 0)) continue;
      var p = k.split('_');
      var i = parseInt(p[0], 10), j = parseInt(p[1], 10);
      var tiers = Math.round(cell.h / 2) || 1;
      if (tiers > ED_MAXH / 2) tiers = ED_MAXH / 2;
      cols++;
      col.copy(edC(ED_COL[cell.m] || ED_COL[0]));
      for (var t = 0; t < tiers; t++) {
        if (n >= cap) break;
        dummy.position.set(i * ED_CELL, t * 2 + 1, j * ED_CELL);
        dummy.scale.set(ED_CELL - 0.05, 2 - 0.05, ED_CELL - 0.05);
        dummy.rotation.set(0, 0, 0);
        dummy.updateMatrix();
        inst.setMatrixAt(n, dummy.matrix);
        inst.setColorAt(n, col);
        order[n] = k;
        n++;
      }
    }
    inst.count = n;
    inst.boundingSphere = null;      // 实例变了必须重算，否则射线拾取会失效
    inst.instanceMatrix.needsUpdate = true;
    inst.instanceColor.needsUpdate = true;
    ED.order = order;
    var st = document.getElementById('edStat');
    if (st) st.textContent = cols + ' 根 · ' + n + ' 块';
  }

  /* ---------- 建模器：拾取 ---------- */
  var edRay = new THREE.Raycaster();
  var edPtr = new THREE.Vector2();

  function edPick(ev) {
    var cv = document.getElementById('edCanvas');
    if (!cv || !ED.ready) return null;
    var rc = cv.getBoundingClientRect();
    if (!rc.width || !rc.height) return null;
    edPtr.x = ((ev.clientX - rc.left) / rc.width) * 2 - 1;
    edPtr.y = -((ev.clientY - rc.top) / rc.height) * 2 + 1;
    edRay.setFromCamera(edPtr, ED.cam);

    var hits = edRay.intersectObject(ED.inst, false);
    if (hits.length) {
      var h = hits[0];
      var k = ED.order[h.instanceId];
      if (k) {
        var p = k.split('_');
        var nx = h.face ? Math.round(h.face.normal.x) : 0;
        var ny = h.face ? Math.round(h.face.normal.y) : 0;
        var nz = h.face ? Math.round(h.face.normal.z) : 0;
        return { i: parseInt(p[0], 10), j: parseInt(p[1], 10), nx: nx, ny: ny, nz: nz, ground: false };
      }
    }
    var g = edRay.intersectObject(ED.ground, false);
    if (g.length) {
      var pt = g[0].point;
      var ci = Math.round(pt.x / ED_CELL), cj = Math.round(pt.z / ED_CELL);
      if (Math.abs(ci) <= ED_R && Math.abs(cj) <= ED_R) {
        return { i: ci, j: cj, nx: 0, ny: 0, nz: 0, ground: true };
      }
    }
    return null;
  }

  /* ---------- 建模器：编辑 ---------- */
  function edPaint(i0, j0, mode) {
    var snap = JSON.stringify(EDB);
    var r = (ED_BRUSH - 1) / 2;
    var changed = false;
    for (var di = -r; di <= r; di++) {
      for (var dj = -r; dj <= r; dj++) {
        var i = i0 + di, j = j0 + dj;
        if (Math.abs(i) > ED_R || Math.abs(j) > ED_R) continue;
        var k = i + '_' + j;
        var cur = EDB[k];
        if (mode === 'del') {
          if (cur) { delete EDB[k]; changed = true; }
        } else if (mode === 'raise') {
          var h = (cur ? cur.h : 0) + 2;
          if (h > ED_MAXH) h = ED_MAXH;
          if (!cur || h !== cur.h) {
            EDB[k] = { h: h, m: cur ? cur.m : ED_MAT };
            changed = true;
          }
        } else {
          if (!cur) { EDB[k] = { h: ED_H, m: ED_MAT }; changed = true; }
          else if (cur.m !== ED_MAT) { cur.m = ED_MAT; changed = true; }
          else if (cur.h < ED_MAXH) { cur.h = Math.min(ED_MAXH, cur.h + 2); changed = true; }
        }
      }
    }
    if (changed) {
      ED_UNDO.push(snap);
      if (ED_UNDO.length > 40) ED_UNDO.shift();
      edRebuild();
    }
    return changed;
  }

  function edHover(ev) {
    if (!ED.ready || !ED.ghost) return;
    var p = edPick(ev);
    var gh = ED.ghost;
    if (!p || ED_TOOL === 'del') { gh.visible = false; return; }
    var ci = p.i, cj = p.j;
    if (!p.ground) {
      var cur = EDB[ci + '_' + cj];
      var ch = cur ? cur.h : 0;
      if (ch + 2 > ED_MAXH) { gh.visible = false; return; }
      gh.position.set(ci * ED_CELL, ch + 1, cj * ED_CELL);
      gh.scale.set(ED_CELL, 2, ED_CELL);
    } else {
      if (Math.abs(ci) > ED_R || Math.abs(cj) > ED_R) { gh.visible = false; return; }
      var c2 = EDB[ci + '_' + cj];
      if (c2 && c2.h >= ED_H) { gh.visible = false; return; }
      gh.position.set(ci * ED_CELL, ED_H / 2, cj * ED_CELL);
      gh.scale.set(ED_CELL, ED_H, ED_CELL);
    }
    gh.visible = true;
  }

  function edClick(ev) {
    var p = edPick(ev);
    if (!p) return;
    edPaint(p.i, p.j, ED_TOOL === 'del' ? 'del' : 'place');
    edHover(ev);
  }

  /* ---------- 建模器：相机与循环 ---------- */
  function edPan(dx, dy) {
    var k = ED.dist * 0.0016;
    var rx = Math.cos(ED.theta), rz = -Math.sin(ED.theta);
    var fx = -Math.sin(ED.theta), fz = -Math.cos(ED.theta);
    ED.tx += (-rx * dx + fx * dy) * k;
    ED.tz += (-rz * dx + fz * dy) * k;
    var lim = ED_R * ED_CELL + 40;
    ED.tx = Math.max(-lim, Math.min(lim, ED.tx));
    ED.tz = Math.max(-lim, Math.min(lim, ED.tz));
  }

  function edResize() {
    var cv = document.getElementById('edCanvas');
    if (!cv || !ED.ready) return;
    var w = Math.round(cv.clientWidth), h = Math.round(cv.clientHeight);
    if (!w || !h || (ED.w === w && ED.h === h)) return;
    ED.w = w; ED.h = h;
    ED.ren.setSize(w, h, false);
    ED.cam.aspect = w / h;
    ED.cam.updateProjectionMatrix();
  }

  function edLoop() {
    if (!ED.open) { ED.raf = 0; return; }
    ED.raf = requestAnimationFrame(edLoop);
    edResize();
    var cp = Math.cos(ED.phi), sp = Math.sin(ED.phi);
    ED.cam.position.set(
      ED.tx + Math.sin(ED.theta) * cp * ED.dist,
      sp * ED.dist + 4,
      ED.tz + Math.cos(ED.theta) * cp * ED.dist
    );
    ED.cam.lookAt(ED.tx, 0, ED.tz);
    ED.ren.render(ED.scene, ED.cam);
  }

  function edBind() {
    var cv = document.getElementById('edCanvas');
    if (!cv || cv.__edBound) return;
    cv.__edBound = true;
    var down = false, moved = false, btn = 0, lx = 0, ly = 0;

    cv.addEventListener('contextmenu', function (e) { e.preventDefault(); });
    cv.addEventListener('pointerdown', function (e) {
      try { cv.setPointerCapture(e.pointerId); } catch (er) {}
      down = true; moved = false; btn = e.button; lx = e.clientX; ly = e.clientY;
      e.preventDefault();
    });
    cv.addEventListener('pointermove', function (e) {
      if (!down) { edHover(e); return; }
      var dx = e.clientX - lx, dy = e.clientY - ly;
      if (Math.abs(dx) + Math.abs(dy) > 3) moved = true;
      lx = e.clientX; ly = e.clientY;
      if (btn === 2) edPan(dx, dy);
      else {
        ED.theta -= dx * 0.0075;
        ED.phi = Math.max(0.05, Math.min(1.53, ED.phi + dy * 0.006));
      }
    });
    cv.addEventListener('pointerup', function (e) {
      if (down && !moved && btn === 0) edClick(e);
      down = false;
    });
    cv.addEventListener('pointercancel', function () { down = false; });
    cv.addEventListener('pointerleave', function () { if (ED.ghost) ED.ghost.visible = false; });
    cv.addEventListener('wheel', function (e) {
      e.preventDefault();
      ED.dist = Math.max(24, Math.min(230, ED.dist * (e.deltaY > 0 ? 1.12 : 0.89)));
    }, { passive: false });
  }

  /* ---------- 建模器：数据互转 ---------- */
  function edCellsToBlocks() {
    var out = [];
    for (var k in EDB) {
      var cell = EDB[k];
      if (!cell || !(cell.h > 0)) continue;
      var p = k.split('_');
      out.push([parseInt(p[0], 10) * ED_CELL, parseInt(p[1], 10) * ED_CELL, ED_CELL, ED_CELL, cell.h, cell.m || 0]);
    }
    return out;
  }

  function edBlocksToCells(blocks) {
    EDB = {};
    ED_UNDO = [];
    for (var i = 0; i < blocks.length; i++) {
      var b = blocks[i];
      if (!b) continue;
      var ci = Math.round(b[0] / ED_CELL), cj = Math.round(b[1] / ED_CELL);
      if (Math.abs(ci) > ED_R || Math.abs(cj) > ED_R) continue;
      var h = b[4] || 2;
      if (h < 2) h = 2;
      if (h > ED_MAXH) h = ED_MAXH;
      EDB[ci + '_' + cj] = { h: h, m: (b.length > 5 ? b[5] : 0) || 0 };
    }
  }

  function renderCMaps() {
    var box = document.getElementById('cmList');
    var tag = document.getElementById('cmTag');
    if (tag) tag.textContent = '';
    if (!box) return;
    if (!CMAPS.length) {
      box.innerHTML = '<div style="font-size:11.5px;color:rgba(255,255,255,.35);padding:6px 0">还没有自制地图</div>';
      return;
    }
    var h = '';
    for (var i = 0; i < CMAPS.length; i++) {
      h += '<div class="cm-item"><b>' + CMAPS[i].n + '</b><span>' +
        (CMAPS[i].b ? CMAPS[i].b.length : 0) + ' 块</span>' +
        '<button class="btn3" data-use="' + i + '">使用</button>' +
        '<button class="btn3" data-edit="' + i + '">改</button>' +
        '<button class="btn3" data-del="' + i + '">删</button></div>';
    }
    box.innerHTML = h;
  }

  function workshopLocked() { return levelOf() < 3; }

  function openMapShop() {
    if (workshopLocked()) {
      showTip('地图工坊 3 级解锁 · 你现在 ' + levelOf() + ' 级，再打几局', 2400);
      return;
    }
    var m = document.getElementById('mapModal');
    if (!m) return;
    m.classList.remove('hidden');
    if (!edInit()) { showTip('3D 建模器没能启动（显卡不支持）', 2600); return; }
    ED.open = true;
    var cur = null;
    for (var i = 0; i < CMAPS.length; i++) if (CMAPS[i].n === SAVE.customMap) cur = CMAPS[i];
    if (cur && cur.b) {
      document.getElementById('cmName').value = cur.n;
      edBlocksToCells(cur.b);
    }
    edRebuild();
    ED.w = 0; ED.h = 0;
    edResize();
    if (!ED.raf) edLoop();
    renderCMaps();
  }

  function closeMapShop() {
    document.getElementById('mapModal').classList.add('hidden');
    ED.open = false;
    if (ED.ghost) ED.ghost.visible = false;
  }

  (function bindMapShop() {
    var btn = document.getElementById('btnMapShop');
    if (btn) btn.addEventListener('click', openMapShop);

    var tools = document.getElementById('edTools');
    if (tools) tools.addEventListener('click', function (e) {
      var t = e.target;
      if (!t || t.tagName !== 'BUTTON') return;
      var tv = t.getAttribute('data-tool');
      if (tv) {
        ED_TOOL = tv;
        var ts = tools.querySelectorAll('button[data-tool]');
        for (var a = 0; a < ts.length; a++) ts[a].classList.toggle('on', ts[a] === t);
        if (ED.ghost) ED.ghost.visible = false;
        return;
      }
      var bv = t.getAttribute('data-brush');
      if (bv) {
        ED_BRUSH = parseInt(bv, 10) || 1;
        var bs = tools.querySelectorAll('button[data-brush]');
        for (var b = 0; b < bs.length; b++) bs[b].classList.toggle('on', bs[b] === t);
        return;
      }
      var hv = t.getAttribute('data-h');
      if (hv) {
        ED_H = parseInt(hv, 10) || 2;
        var hs = tools.querySelectorAll('button[data-h]');
        for (var c = 0; c < hs.length; c++) hs[c].classList.toggle('on', hs[c] === t);
        return;
      }
      var mv = t.getAttribute('data-mat');
      if (mv !== null) {
        ED_MAT = parseInt(mv, 10) || 0;
        var ms = tools.querySelectorAll('button[data-mat]');
        for (var d = 0; d < ms.length; d++) ms[d].classList.toggle('on', ms[d] === t);
      }
    });

    var views = document.getElementById('edViews');
    if (views) views.addEventListener('click', function (e) {
      var t = e.target;
      if (!t || t.tagName !== 'BUTTON') return;
      var v = t.getAttribute('data-view');
      if (!v) return;
      var vs = views.querySelectorAll('button[data-view]');
      for (var i = 0; i < vs.length; i++) vs[i].classList.toggle('on', vs[i] === t && v !== 'reset');
      if (v === 'iso') { ED.theta = Math.PI * 0.25; ED.phi = 0.62; ED.dist = 96; }
      else if (v === 'top') { ED.theta = 0; ED.phi = 1.52; ED.dist = 104; }
      else if (v === 'front') { ED.theta = 0; ED.phi = 0.14; ED.dist = 86; }
      else { ED.theta = Math.PI * 0.25; ED.phi = 0.62; ED.dist = 96; ED.tx = 0; ED.tz = 4; }
    });

    var undo = document.getElementById('btnEdUndo');
    if (undo) undo.addEventListener('click', function () {
      if (!ED_UNDO.length) { showTip('没有可撤销的了', 1200); return; }
      try { EDB = JSON.parse(ED_UNDO.pop()); } catch (er) {}
      edRebuild();
    });

    var gridBtn = document.getElementById('btnEdGrid');
    if (gridBtn) gridBtn.addEventListener('click', function () {
      if (!ED.grid) return;
      ED.grid.visible = !ED.grid.visible;
      gridBtn.classList.toggle('on', ED.grid.visible);
    });

    var clear = document.getElementById('btnEdClear');
    if (clear) clear.addEventListener('click', function () {
      if (!Object.keys(EDB).length) { showTip('已经是空的了', 1200); return; }
      ED_UNDO.push(JSON.stringify(EDB));
      EDB = {};
      edRebuild();
      showTip('已清空（可以撤销）', 1500);
    });

    var close = document.getElementById('btnCloseMap');
    if (close) close.addEventListener('click', closeMapShop);

    var sv = document.getElementById('btnSaveMap');
    if (sv) sv.addEventListener('click', function () {
      var nm = (document.getElementById('cmName').value || '').trim() || ('我的地图 ' + (CMAPS.length + 1));
      var blocks = edCellsToBlocks();
      if (!blocks.length) { showTip('先放几个方块', 2000); return; }
      var found = -1;
      for (var i = 0; i < CMAPS.length; i++) if (CMAPS[i].n === nm) found = i;
      if (found >= 0) CMAPS[found].b = blocks;
      else CMAPS.push({ n: nm, b: blocks });
      saveCMaps();
      SAVE.customMap = nm;
      writeSave();
      applyCustomBlocks(nm);
      renderCMaps();
      showTip('已保存并启用：' + nm, 2000);
    });

    var ex = document.getElementById('btnExportMap');
    if (ex) ex.addEventListener('click', function () {
      var nm = (document.getElementById('cmName').value || '').trim() || '分享地图';
      var blocks = edCellsToBlocks();
      if (!blocks.length) { showTip('先放几个方块', 2000); return; }
      var payload = { n: nm.slice(0, 12), b: blocks };
      var code = '';
      try { code = btoa(unescape(encodeURIComponent(JSON.stringify(payload)))); } catch (e) { code = ''; }
      if (!code) { showTip('生成失败，换个短名字', 2000); return; }
      document.getElementById('cmCode').value = code;
      document.getElementById('cmName').value = payload.n;
      showTip('分享码已生成，复制发给同学', 3000);
    });

    var im = document.getElementById('btnImportMap');
    if (im) im.addEventListener('click', function () {
      var raw = (document.getElementById('cmCode').value || '').trim();
      if (!raw) { showTip('把分享码粘到这个框里', 2000); return; }
      var def = null;
      try { def = JSON.parse(decodeURIComponent(escape(atob(raw)))); } catch (e) { def = null; }
      if (!def || !def.b || !def.b.length) { showTip('分享码不对', 2000); return; }
      var nm = String(def.n || '分享地图').slice(0, 12);
      var found = -1;
      for (var i = 0; i < CMAPS.length; i++) if (CMAPS[i].n === nm) found = i;
      if (found >= 0) CMAPS[found].b = def.b;
      else CMAPS.push({ n: nm, b: def.b });
      saveCMaps();
      SAVE.customMap = nm;
      writeSave();
      applyCustomBlocks(nm);
      document.getElementById('cmName').value = nm;
      edBlocksToCells(def.b);
      edRebuild();
      renderCMaps();
      showTip('已导入：' + nm, 2000);
    });

    var list = document.getElementById('cmList');
    if (list) list.addEventListener('click', function (e) {
      var t = e.target;
      if (!t || t.tagName !== 'BUTTON') return;
      var u = t.getAttribute('data-use'), d = t.getAttribute('data-del'), ed = t.getAttribute('data-edit');
      if (u !== null) {
        var m = CMAPS[parseInt(u, 10)];
        if (!m) return;
        SAVE.customMap = m.n;
        writeSave();
        applyCustomBlocks(m.n);
        document.getElementById('cmName').value = m.n;
        if (m.b) { edBlocksToCells(m.b); edRebuild(); }
        renderCMaps();
        showTip('已启用：' + m.n, 1600);
      } else if (ed !== null) {
        var em = CMAPS[parseInt(ed, 10)];
        if (!em) return;
        document.getElementById('cmName').value = em.n;
        if (em.b) { edBlocksToCells(em.b); edRebuild(); }
        showTip('已载入，改完记得保存', 1600);
      } else if (d !== null) {
        var k = parseInt(d, 10);
        var del = CMAPS[k];
        if (!del) return;
        if (SAVE.customMap === del.n) { SAVE.customMap = ''; writeSave(); applyCustomBlocks(''); }
        CMAPS.splice(k, 1);
        saveCMaps();
        renderCMaps();
        showTip('已删除', 1400);
      }
    });
  })();

  /* ==================================================================
     23. V2：三视角 / 关卡 / 选枪 / 道具 / 角色 / 等级解锁
     ================================================================== */
  var CAMMODE = 0;
  var slowT = 0;
  var CHAR_SPD = 1, CHAR_ID = 0;
  var PREP = 0, LEVEL = 1;
  var SHIELD_T = 0, GRAPPLE = null, GRAP_T = 0;
  var flashCD = 0, shieldCD = 0, grapCD = 0;
  var GADGET = 'grapple';
  var healT = 0;
  var LOAD = { c: 0, w: 0, g: 'grapple', m: 0 };

  var CHARS = [
    { n: '突击兵 · 小郝', hp: 100, spd: 1.00, desc: '全能型，换弹快', col: '#7cf0b0' },
    { n: '侦察兵 · 闪电', hp: 85, spd: 1.18, desc: '跑得快、跳得高', col: '#7cc4ff' },
    { n: '重装兵 · 铁壁', hp: 145, spd: 0.90, desc: '血厚，受伤少 15%', col: '#ffb27c' },
    { n: '医疗兵 · 白鸽', hp: 95, spd: 1.05, desc: '每 15 秒回 20', col: '#ff9ad5' }
  ];
  var GADGETS = [
    { k: 'grapple', n: '钩爪', tip: 'E 键 · 飞向瞄准点' },
    { k: 'shield', n: '护盾', tip: 'Q 键 · 8 秒减伤 65%' },
    { k: 'flash', n: '致盲弹', tip: 'F 键 · 周围怪晕 6 秒' }
  ];
  var MELEES = [{ n: '战术刀', dmg: 55 }, { n: '消防斧', dmg: 80 }, { n: '长刀', dmg: 65 }];
  var WEAPON_UNLOCK = [1, 1, 2, 3, 5, 7, 9, 11, 13, 15];
  var MKINDS = ['spiky', 'tank', 'ghost'];
  var MSKILLS = ['frost', 'bomb', 'heal', 'dash'];

  /* ---------- 样式 ---------- */
  (function v2css() {
    var st = document.createElement('style');
    st.textContent =
      '#hud2{position:fixed;inset:0;pointer-events:none;z-index:11}' +
      '#prepHud{position:fixed;left:50%;top:26%;transform:translateX(-50%);text-align:center;' +
      'font:700 44px/1.1 ui-monospace,Consolas,monospace;color:#7cf0b0;text-shadow:0 4px 22px rgba(0,0,0,.7);opacity:0;transition:.2s}' +
      '#prepHud.on{opacity:1}' +
      '#prepHud small{display:block;font:400 13px/1.6 system-ui;color:#fff;opacity:.75;margin-top:8px}' +
      '#lvlHud{position:fixed;left:14px;top:14px;font:12px/1.4 ui-monospace,Consolas,monospace;color:#9fe6c4;' +
      'background:rgba(0,0,0,.5);border:1px solid rgba(124,240,176,.3);border-radius:7px;padding:4px 10px}' +
      '#gadHud{position:fixed;left:14px;bottom:18px;font:12px/1.5 ui-monospace,Consolas,monospace;color:#ffd48a;' +
      'background:rgba(0,0,0,.5);border:1px solid rgba(255,212,138,.3);border-radius:7px;padding:5px 11px}' +
      '#camHud{position:fixed;right:14px;bottom:18px;font:11.5px/1.5 ui-monospace,Consolas,monospace;color:#9fd3ff;' +
      'background:rgba(0,0,0,.5);border:1px solid rgba(159,211,255,.3);border-radius:7px;padding:4px 10px}' +
      '#loadModal .ld-sec{margin-top:14px}' +
      '#loadModal .ld-t{font-size:11.5px;letter-spacing:1.5px;color:rgba(255,255,255,.45);margin-bottom:7px}' +
      '#loadModal .ld-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:7px}' +
      '#loadModal .ld-card{padding:9px 10px;border-radius:10px;cursor:pointer;' +
      'background:rgba(255,255,255,.04);border:1px solid rgba(255,255,255,.09);transition:.15s}' +
      '#loadModal .ld-card:hover{background:rgba(255,255,255,.08)}' +
      '#loadModal .ld-card.on{border-color:#7cf0b0;background:rgba(124,240,176,.12);box-shadow:inset 0 0 0 1px #7cf0b0}' +
      '#loadModal .ld-card.lock{opacity:.35;cursor:not-allowed}' +
      '#loadModal .ld-n{font-size:12.5px;font-weight:800}' +
      '#loadModal .ld-d{font-size:9.5px;color:rgba(255,255,255,.4);margin-top:3px;line-height:1.5}';
    document.head.appendChild(st);
  })();

  /* ---------- 等级 / 解锁 ---------- */
  function weaponLocked(i) {
    return i < WEAPON_UNLOCK.length && levelOf() < WEAPON_UNLOCK[i];
  }
  var _switchTo = switchTo;
  switchTo = function (idx) {
    if (weaponLocked(idx)) {
      showTip('等级不够：' + WEAPON_UNLOCK[idx] + ' 级解锁 ' + WEAPONS[idx].name, 1800);
      return;
    }
    return _switchTo(idx);
  };

  /* ---------- 受伤修正（护盾 / 重装兵） ---------- */
  var _damagePlayer = damagePlayer;
  damagePlayer = function (amount) {
    if (SHIELD_T > 0) amount *= 0.35;
    if (CHAR_ID === 2) amount *= 0.85;
    return _damagePlayer(amount);
  };

  /* ---------- HUD ---------- */
  function ensureHud2() {
    if (document.getElementById('hud2')) return;
    var w = document.createElement('div');
    w.id = 'hud2';
    w.innerHTML = '<div id="prepHud"></div><div id="lvlHud">第 1 关</div>' +
      '<div id="gadHud"></div><div id="camHud">第一人称</div>';
    document.body.appendChild(w);
  }
  function updatePrepHud() {
    var el = document.getElementById('prepHud');
    if (!el) return;
    if (PREP > 0) {
      el.classList.add('on');
      el.innerHTML = '准备 ' + Math.ceil(PREP) + ' 秒<small>按 Enter 直接开打</small>';
    } else el.classList.remove('on');
  }
  function updateLvlHud() {
    var el = document.getElementById('lvlHud');
    if (el) el.textContent = '第 ' + LEVEL + ' 关 / 1000';
  }
  function updateGadgetHud() {
    var el = document.getElementById('gadHud');
    if (!el) return;
    var g = GADGETS[0], cd = 0;
    for (var i = 0; i < GADGETS.length; i++) if (GADGETS[i].k === GADGET) g = GADGETS[i];
    if (GADGET === 'grapple') cd = grapCD;
    else if (GADGET === 'shield') cd = shieldCD;
    else cd = flashCD;
    var key = GADGET === 'grapple' ? 'E' : (GADGET === 'shield' ? 'Q' : 'F');
    el.textContent = g.n + ' [' + key + '] ' + (cd > 0 ? cd.toFixed(1) + 's' : '就绪');
  }

  /* ---------- 选装界面 ---------- */
  function buildLoadout() {
    if (document.getElementById('loadModal')) return;
    var d = document.createElement('div');
    d.id = 'loadModal';
    d.className = 'panel hidden';
    d.innerHTML =
      '<div class="card" style="width:min(740px,95vw);max-height:92vh;overflow:auto;text-align:left;padding:26px 24px">' +
      '<h1 style="font-size:24px">出击准备</h1><div class="tag">LOADOUT</div>' +
      '<div class="ld-sec"><div class="ld-t">① 选角色（技能不同）</div><div class="ld-grid" id="ldChars"></div></div>' +
      '<div class="ld-sec"><div class="ld-t">② 选主武器 <span id="ldLv" style="color:#ffd166"></span></div><div class="ld-grid" id="ldWeapons"></div></div>' +
      '<div class="ld-sec"><div class="ld-t">③ 选道具</div><div class="ld-grid" id="ldGadgets"></div></div>' +
      '<div class="ld-sec"><div class="ld-t">④ 选近战</div><div class="ld-grid" id="ldMelee"></div></div>' +
      '<div style="display:flex;gap:10px;margin-top:18px;align-items:center;flex-wrap:wrap">' +
      '<button class="btn2" id="ldStart" style="padding:12px 30px;font-size:13px">开始战斗</button>' +
      '<button class="btn3" id="ldCancel">取消</button>' +
      '<span style="font-size:11.5px;opacity:.5">开局有 20 秒准备时间</span></div></div>';
    document.body.appendChild(d);

    var lv = levelOf();
    var lvEl = d.querySelector('#ldLv');
    if (lvEl) lvEl.textContent = '· 当前等级 ' + lv;

    var hc = '';
    for (var i = 0; i < CHARS.length; i++) {
      hc += '<div class="ld-card' + (LOAD.c === i ? ' on' : '') + '" data-c="' + i + '">' +
        '<div class="ld-n" style="color:' + CHARS[i].col + '">' + CHARS[i].n + '</div>' +
        '<div class="ld-d">' + CHARS[i].desc + '<br>血量 ' + CHARS[i].hp + '</div></div>';
    }
    d.querySelector('#ldChars').innerHTML = hc;

    var hw = '';
    for (var w = 0; w < 9; w++) {
      var lk = weaponLocked(w);
      hw += '<div class="ld-card' + (LOAD.w === w ? ' on' : '') + (lk ? ' lock' : '') + '" data-w="' + w + '">' +
        '<div class="ld-n">' + WEAPONS[w].name + '</div>' +
        '<div class="ld-d">' + WEAPONS[w].cat + '<br>' + (lk ? '需 ' + WEAPON_UNLOCK[w] + ' 级' : '伤害 ' + WEAPONS[w].dmg) + '</div></div>';
    }
    d.querySelector('#ldWeapons').innerHTML = hw;

    var hg = '';
    for (var g = 0; g < GADGETS.length; g++) {
      hg += '<div class="ld-card' + (LOAD.g === GADGETS[g].k ? ' on' : '') + '" data-g="' + GADGETS[g].k + '">' +
        '<div class="ld-n">' + GADGETS[g].n + '</div><div class="ld-d">' + GADGETS[g].tip + '</div></div>';
    }
    d.querySelector('#ldGadgets').innerHTML = hg;

    var hm = '';
    for (var m = 0; m < MELEES.length; m++) {
      hm += '<div class="ld-card' + (LOAD.m === m ? ' on' : '') + '" data-m="' + m + '">' +
        '<div class="ld-n">' + MELEES[m].n + '</div><div class="ld-d">近战伤害 ' + MELEES[m].dmg + '</div></div>';
    }
    d.querySelector('#ldMelee').innerHTML = hm;

    d.addEventListener('click', function (e) {
      var t = e.target;
      while (t && t !== d && !t.getAttribute('data-c') && !t.getAttribute('data-w') &&
        !t.getAttribute('data-g') && !t.getAttribute('data-m')) t = t.parentNode;
      if (!t || t === d) return;
      var c = t.getAttribute('data-c'), w = t.getAttribute('data-w'),
        g2 = t.getAttribute('data-g'), m2 = t.getAttribute('data-m');
      if (c !== null) { LOAD.c = parseInt(c, 10) || 0; refreshLoadout(); }
      else if (w !== null) {
        var wi = parseInt(w, 10) || 0;
        if (weaponLocked(wi)) { showTip('还差等级，先玩前面的关', 1600); return; }
        LOAD.w = wi; refreshLoadout();
      } else if (g2 !== null) { LOAD.g = g2; refreshLoadout(); }
      else if (m2 !== null) { LOAD.m = parseInt(m2, 10) || 0; refreshLoadout(); }
    });

    d.querySelector('#ldCancel').addEventListener('click', function () {
      d.classList.add('hidden');
    });
    d.querySelector('#ldStart').addEventListener('click', launchRun);
  }

  function refreshLoadout() {
    var d = document.getElementById('loadModal');
    if (!d) return;
    var secs = [['ldChars', 'data-c', LOAD.c], ['ldWeapons', 'data-w', LOAD.w],
      ['ldGadgets', 'data-g', LOAD.g], ['ldMelee', 'data-m', LOAD.m]];
    for (var i = 0; i < secs.length; i++) {
      var box = d.querySelector('#' + secs[i][0]);
      if (!box) continue;
      var kids = box.children;
      for (var j = 0; j < kids.length; j++) {
        var v = kids[j].getAttribute(secs[i][1]);
        var on = (secs[i][1] === 'data-g') ? (v === secs[i][2]) : (parseInt(v, 10) === secs[i][2]);
        kids[j].classList.toggle('on', on);
      }
    }
  }

  function launchRun() {
    var m = document.getElementById('loadModal');
    if (m) m.classList.add('hidden');
    ensureHud2();
    CHAR_ID = LOAD.c;
    CHAR_SPD = CHARS[CHAR_ID].spd;
    startGame('wave');
    for (var i = 0; i < enemies.length; i++) scene.remove(enemies[i].mesh);
    enemies = [];
    player.maxHp = CHARS[CHAR_ID].hp;
    player.hp = player.maxHp;
    curIdx = LOAD.w;
    for (var k = 0; k < weaponModels.length; k++) weaponModels[k].visible = (k === curIdx);
    GADGET = LOAD.g;
    grapCD = shieldCD = flashCD = 0;
    if (MATCH.pending) {
      MATCH.pending = false;
      MATCH.on = true;
      MATCH.ended = false;
      MATCH.dead = false;
      MATCH.us = 0; MATCH.them = 0; MATCH.k = 0; MATCH.d = 0;
      MATCH.botT = 6; MATCH.allyT = 11; MATCH.respawnT = 0; MATCH.invT = 0;
      MATCH.sayT = 3 + Math.random() * 3; MATCH.teamSayT = 8 + Math.random() * 4;
      PREP = 0;
      updatePrepHud();
      startWave();
      mpBuildAllies();
      for (var mi = 0; mi < enemies.length; mi++) {
        if (!enemies[mi].botName) mpTagEnemy(enemies[mi]);
      }
      ensureMpHud();
      mpRosterRender();
      updateMpHud();
      showTip('团队对抗开始 · 先拿到 ' + MATCH.target + ' 分', 2600);
      mpFeed('系统', '比赛开始');
    } else {
      PREP = 20;
      var lvh = document.getElementById('lvlHud');
      if (lvh) lvh.style.display = '';
    }
    healT = 0;
    LEVEL = 1;
    updateHud();
    updateLvlHud();
    updateGadgetHud();
    updatePrepHud();
  }

  /* ---------- 关卡刷怪 ---------- */
  startWave = function () {
    LEVEL = wave;
    var lv = LEVEL;
    var n = Math.min(24, 3 + Math.floor(lv * 0.7));
    var hpMul = 1 + (lv - 1) * 0.15;
    var dpsMul = 1 + (lv - 1) * 0.06;
    for (var i = 0; i < n; i++) {
      var ang = (i / n) * Math.PI * 2 + Math.random() * 0.35;
      var rr = 17 + Math.random() * 18;
      var cfg = {
        kind: MKINDS[(Math.random() * MKINDS.length) | 0],
        dps: (9 + lv * 1.1) * dpsMul,
        skill: lv >= 3 ? MSKILLS[(Math.random() * MSKILLS.length) | 0] : null
      };
      var roll = Math.random();
      if (roll > 0.88) { cfg.size = 1.35; cfg.dps *= 1.3; }
      else if (roll > 0.74) { cfg.size = 0.78; }
      createEnemy(Math.cos(ang) * rr, Math.sin(ang) * rr,
        (26 + lv * 5) * hpMul, 1.5 + Math.random() * 0.9, cfg);
    }
    if (lv % 10 === 0) {
      createEnemy(0, -28, (520 + lv * 130), 1.15,
        { boss: true, size: 2.2, dps: 20 + lv, kind: 'tank' });
      showTip('BOSS 关！', 2200);
    }
    updateLvlHud();
  };

  /* ---------- 怪物技能 ---------- */
  function tickMonsterSkills(dt) {
    var px = player.pos.x, pz = player.pos.z;
    for (var i = 0; i < enemies.length; i++) {
      var en = enemies[i];
      if (en.dead) {
        if (en.skill === 'bomb' && !en.boomed) {
          en.boomed = true;
          var bd = Math.hypot(px - en.mesh.position.x, pz - en.mesh.position.z);
          if (bd < 4.5) damagePlayer(22);
        }
        continue;
      }
      if (!en.skill) continue;
      en.cd = (en.cd || 2) - dt;
      if (en.cd > 0) continue;
      var dx = px - en.mesh.position.x, dz = pz - en.mesh.position.z;
      var d = Math.hypot(dx, dz) || 1;
      if (en.skill === 'frost' && d < 10) {
        en.cd = 6; slowT = 2.5;
        showTip('被冰霜怪冻住了，跑不动', 1200);
      } else if (en.skill === 'heal') {
        en.cd = 7;
        for (var j = 0; j < enemies.length; j++) {
          var o = enemies[j];
          if (o === en || o.dead) continue;
          o.hp = Math.min(o.maxHp, o.hp + o.maxHp * 0.18);
        }
      } else if (en.skill === 'dash' && d < 14) {
        en.cd = 5;
        en.mesh.position.x += (dx / d) * Math.min(6, d - 2);
        en.mesh.position.z += (dz / d) * Math.min(6, d - 2);
        resolve(en.mesh.position, 0.75 * en.size);
      }
    }

  }

  /* ---------- 主循环钩子 ---------- */
  function tickV2(dt) {
    if (state !== 'playing') return;
    if (PREP > 0) {
      PREP -= dt;
      if (PREP <= 0) { PREP = 0; updatePrepHud(); startWave(); }
      else updatePrepHud();
    }
    healT += dt;
    var iv = CHAR_ID === 3 ? 15 : 30;
    if (healT >= iv) {
      healT = 0;
      if (player.hp < player.maxHp) {
        player.hp = Math.min(player.maxHp, player.hp + 20);
        updateHud();
      }
    }
    if (slowT > 0) slowT -= dt;
    if (SHIELD_T > 0) { SHIELD_T -= dt; if (SHIELD_T <= 0) showTip('护盾消失', 1200); }
    if (grapCD > 0) grapCD -= dt;
    if (shieldCD > 0) shieldCD -= dt;
    if (flashCD > 0) flashCD -= dt;

    if (GRAP_T > 0 && GRAPPLE) {
      GRAP_T -= dt;
      var gx = GRAPPLE.x - player.pos.x, gz = GRAPPLE.z - player.pos.z;
      var gd = Math.hypot(gx, gz) || 1;
      var sp = Math.min(gd, 30 * dt);
      player.pos.x += gx / gd * sp;
      player.pos.z += gz / gd * sp;
      resolve(player.pos, player.radius);
    }
    tickMonsterSkills(dt);
    updateGadgetHud();
  }

  /* ---------- 手机触屏操作 ---------- */
  function buildTouchUI() {
    if (!TOUCH || buildTouchUI.done) return;
    buildTouchUI.done = true;
    var st = document.createElement('style');
    st.textContent = [
      '#game{touch-action:none}',
      '#tui{position:fixed;inset:0;z-index:60;display:none;pointer-events:none}',
      'body.playing #tui{display:block}',
      '#tStick{position:absolute;left:16px;bottom:26px;width:132px;height:132px;border-radius:50%;',
      'background:rgba(255,255,255,.05);border:2px solid rgba(124,240,176,.3);pointer-events:auto;touch-action:none}',
      '#tStick b{position:absolute;left:50%;top:50%;width:58px;height:58px;margin:-29px 0 0 -29px;border-radius:50%;',
      'background:rgba(124,240,176,.5);box-shadow:0 0 18px rgba(124,240,176,.45);transition:transform .04s linear}',
      '#tFire{position:absolute;right:18px;bottom:30px;width:94px;height:94px;border-radius:50%;',
      'background:rgba(255,86,86,.2);border:2px solid rgba(255,120,120,.66);color:#ffd6d6;font-size:15px;',
      'line-height:94px;text-align:center;letter-spacing:2px;pointer-events:auto;touch-action:none}',
      '#tFire:active{background:rgba(255,86,86,.42)}',
      '#tSide{position:absolute;right:12px;bottom:136px;display:flex;flex-direction:row;gap:6px}',
      '#tSide button{pointer-events:auto;width:46px;height:46px;border-radius:50%;font-size:10.5px;color:#d9f4e8;',
      'background:rgba(255,255,255,.09);border:1px solid rgba(255,255,255,.22);touch-action:none;padding:0}',
      'body.playing #weaponBar{top:68px;bottom:auto;transform:translateX(-50%) scale(.74);transform-origin:50% 0;opacity:.92}',
      'body.playing #hpWrap{bottom:180px;left:14px;width:176px;transform:scale(.9);transform-origin:0 100%}',
      'body.playing #ammoWrap{bottom:208px;right:14px;transform:scale(.88);transform-origin:100% 100%}',
      'body.playing #perf{display:none}',
      '#tTop{position:absolute;right:14px;top:14px}',
      '#tTop button{pointer-events:auto;width:46px;height:46px;border-radius:12px;font-size:14px;color:#d9f4e8;',
      'background:rgba(0,0,0,.38);border:1px solid rgba(255,255,255,.18);touch-action:none}'
    ].join('');
    document.head.appendChild(st);

    var box = document.createElement('div');
    box.id = 'tui';
    box.innerHTML = '<div id="tStick"><b></b></div>' +
      '<div id="tSide"><button id="tTurn">转身</button><button id="tWep">换枪</button><button id="tCam">视角</button><button id="tReload">换弹</button><button id="tJump">跳</button></div>' +
      '<div id="tFire">开火</div>' +
      '<div id="tTop"><button id="tPause">II</button></div>';
    document.body.appendChild(box);

    /* 摇杆行走 */
    var stick = document.getElementById('tStick');
    var knob = stick.querySelector('b');
    var sid = null, cx = 0, cy = 0, R = 52;

    function stickReset() {
      sid = null;
      knob.style.transform = '';
      keys['w'] = keys['a'] = keys['s'] = keys['d'] = keys['shift'] = false;
    }
    function stickApply(t) {
      var dx = t.clientX - cx, dy = t.clientY - cy;
      var len = Math.sqrt(dx * dx + dy * dy);
      var k = (len > R && len > 0) ? R / len : 1;
      var ox = dx * k, oy = dy * k;
      knob.style.transform = 'translate(' + ox.toFixed(1) + 'px,' + oy.toFixed(1) + 'px)';
      var nx = ox / R, ny = oy / R;
      keys['w'] = ny < -0.3;
      keys['s'] = ny > 0.3;
      keys['a'] = nx < -0.3;
      keys['d'] = nx > 0.3;
      keys['shift'] = len > R * 0.86;
    }
    stick.addEventListener('touchstart', function (e) {
      e.preventDefault();
      if (!e.changedTouches || !e.changedTouches.length) return;
      var r = stick.getBoundingClientRect();
      cx = r.left + r.width / 2;
      cy = r.top + r.height / 2;
      var t = e.changedTouches[0];
      sid = t.identifier;
      stickApply(t);
    }, { passive: false });
    stick.addEventListener('touchmove', function (e) {
      if (sid === null || !e.changedTouches) return;
      e.preventDefault();
      for (var i = 0; i < e.changedTouches.length; i++) {
        if (e.changedTouches[i].identifier === sid) stickApply(e.changedTouches[i]);
      }
    }, { passive: false });
    stick.addEventListener('touchend', function (e) {
      if (!e.changedTouches) return;
      for (var i = 0; i < e.changedTouches.length; i++) {
        if (e.changedTouches[i].identifier === sid) { e.preventDefault(); stickReset(); }
      }
    }, { passive: false });
    stick.addEventListener('touchcancel', stickReset);

    /* 空白处滑动转视角 */
    var looks = {};
    document.addEventListener('touchstart', function (e) {
      if (state !== 'playing' || !e.changedTouches) return;
      for (var i = 0; i < e.changedTouches.length; i++) {
        var t = e.changedTouches[i];
        var el = t.target;
        if (el && el.closest && el.closest('#tui')) continue;
        looks[t.identifier] = { x: t.clientX, y: t.clientY };
      }
    }, { passive: true });
    document.addEventListener('touchmove', function (e) {
      if (state !== 'playing' || !e.changedTouches) return;
      var used = false;
      for (var i = 0; i < e.changedTouches.length; i++) {
        var t = e.changedTouches[i];
        var p = looks[t.identifier];
        if (!p) continue;
        used = true;
        var dx = t.clientX - p.x, dy = t.clientY - p.y;
        p.x = t.clientX; p.y = t.clientY;
        var sm = (scoped ? 0.0024 : 0.0054) * sensMul;
        yaw -= dx * sm;
        pitch -= dy * sm;
        yaw = wrapA(yaw);
        if (FREE360) { pitch = wrapA(pitch); }
        else {
          var c1 = pitch;
          pitch = Math.max(-PITCH_MAX, Math.min(PITCH_MAX, pitch));
          if (c1 !== pitch) hitLimitTip();
        }
      }
      if (used) e.preventDefault();
    }, { passive: false });
    function dropLook(e) {
      if (!e || !e.changedTouches) return;
      for (var i = 0; i < e.changedTouches.length; i++) delete looks[e.changedTouches[i].identifier];
    }
    document.addEventListener('touchend', dropLook, { passive: true });
    document.addEventListener('touchcancel', dropLook, { passive: true });

    /* 开火 */
    var fireBtn = document.getElementById('tFire');
    fireBtn.addEventListener('touchstart', function (e) {
      e.preventDefault();
      if (PREP > 0) { PREP = 0; updatePrepHud(); startWave(); return; }
      if (state !== 'playing') return;
      firing = true;
      fireOnce(performance.now() / 1000);
    }, { passive: false });
    fireBtn.addEventListener('touchend', function (e) { e.preventDefault(); firing = false; }, { passive: false });
    fireBtn.addEventListener('touchcancel', function () { firing = false; });

    /* 跳 / 换弹 / 视角 / 暂停 */
    document.getElementById('tJump').addEventListener('touchstart', function (e) {
      e.preventDefault();
      tryJump();
    }, { passive: false });
    document.getElementById('tReload').addEventListener('touchstart', function (e) {
      e.preventDefault();
      if (state === 'playing') startReload();
    }, { passive: false });
    document.getElementById('tCam').addEventListener('touchstart', function (e) {
      e.preventDefault();
      if (state !== 'playing') return;
      CAMMODE = (CAMMODE + 1) % 3;
      var c = document.getElementById('camHud');
      if (c) c.textContent = ['第一人称', '越肩视角', '第三人称'][CAMMODE];
      weaponHolder.visible = (CAMMODE === 0);
      showTip(['第一人称', '越肩视角', '第三人称'][CAMMODE], 900);
    }, { passive: false });
    setInterval(function () {
      var on = (state === 'playing');
      if (on !== document.body.classList.contains('playing')) {
        document.body.classList.toggle('playing', on);
      }
    }, 180);

    var tTurn = document.getElementById('tTurn');
    if (tTurn) tTurn.addEventListener('touchstart', function (e) {
      e.preventDefault(); e.stopPropagation();
      if (state !== 'playing') return;
      yaw = wrapA(yaw + Math.PI);
      showTip('已转身 180°', 800);
    }, { passive: false });

    var tWep = document.getElementById('tWep');
    if (tWep) tWep.addEventListener('touchstart', function (e) {
      e.preventDefault(); e.stopPropagation();
      for (var k = 1; k <= WEAPONS.length; k++) {
        var nx = (curIdx + k) % WEAPONS.length;
        if (!weaponLocked(nx)) { switchTo(nx); break; }
      }
    }, { passive: false });

    document.getElementById('tPause').addEventListener('touchstart', function (e) {
      e.preventDefault();
      if (state !== 'playing') return;
      firing = false;
      stickReset();
      state = 'paused';
      pauseEl.classList.remove('hidden');
      canvas.style.cursor = 'crosshair';
    }, { passive: false });
  }
  buildTouchUI();

  setInterval(function () {
    var on = (state === 'playing');
    if (on !== document.body.classList.contains('playing')) {
      document.body.classList.toggle('playing', on);
    }
  }, 160);

  // 手机网页容器有时识别不出 pointer:coarse —— 第一次触摸就直接开启触屏操作
  if (!TOUCH) {
    window.addEventListener('touchstart', function () {
      if (TOUCH) return;
      TOUCH = true;
      buildTouchUI();
      applyQuality();
      showTip('已切换为触屏操作', 1600);
    }, { passive: true });
  }

  /* ---------- 键位 ---------- */
  document.addEventListener('keydown', function (e) {
    if (state !== 'playing') return;
    var k = e.key.toLowerCase();
    if (k === 'v' || k === 'f4') {
      e.preventDefault();
      CAMMODE = (CAMMODE + 1) % 3;
      var c = document.getElementById('camHud');
      if (c) c.textContent = ['第一人称', '越肩视角', '第三人称'][CAMMODE];
      weaponHolder.visible = (CAMMODE === 0);
      showTip(['第一人称', '越肩视角', '第三人称'][CAMMODE], 1000);
    } else if (k === 'enter' && PREP > 0) {
      PREP = 0; updatePrepHud(); startWave();
    } else if (k === 'e' && GADGET === 'grapple' && grapCD <= 0) {
      var ray = new THREE.Raycaster();
      ray.setFromCamera(new THREE.Vector2(0, 0), camera);
      var hits = ray.intersectObjects(scene.children, true);
      for (var i = 0; i < hits.length; i++) {
        if (hits[i].distance < 42) {
          GRAPPLE = hits[i].point.clone();
          GRAP_T = 0.55;
          grapCD = 6;
          showTip('钩爪！', 900);
          break;
        }
      }
    } else if (k === 'q' && GADGET === 'shield' && shieldCD <= 0) {
      SHIELD_T = 8; shieldCD = 20;
      showTip('护盾开启 8 秒', 1400);
    } else if (k === 'f' && GADGET === 'flash' && flashCD <= 0) {
      flashCD = 18;
      var cnt = 0;
      for (var j = 0; j < enemies.length; j++) {
        var en = enemies[j];
        if (en.dead) continue;
        if (Math.hypot(player.pos.x - en.mesh.position.x, player.pos.z - en.mesh.position.z) < 18) {
          en.stunT = 6; cnt++;
        }
      }
      showTip('致盲 ' + cnt + ' 只怪，6 秒不能动', 1600);
    }
  });

  /* ---------- 拦截「进入战场」 ---------- */
  (function hookStart() {
    var b = document.getElementById('btnStart');
    if (!b) return;
    b.addEventListener('click', function (ev) {
      ev.stopImmediatePropagation();
      ev.preventDefault();
      RUN_CUSTOM = false;
      buildLoadout();
      refreshLoadout();
      var lvEl = document.querySelector('#loadModal #ldLv');
      if (lvEl) lvEl.textContent = '· 当前等级 ' + levelOf();
      document.getElementById('loadModal').classList.remove('hidden');
    }, true);
  })();

  (function extraBuildings() {
    var placed = 0, tries = 0;
    while (placed < 30 && tries < 400) {
      tries++;
      var a = Math.random() * Math.PI * 2;
      var rr = 24 + Math.random() * 30;
      var x = Math.cos(a) * rr, z = Math.sin(a) * rr;
      if (Math.hypot(x, z - 34) < 9) continue;
      var w = 2 + Math.random() * 3.5, d = 2 + Math.random() * 3.5;
      var hgt = 1.2 + Math.random() * 3.4;
      addBlock(x, hgt / 2, z, w, hgt, d, Math.random() > 0.5 ? M_WOOD[0] : M_METAL, true);
      placed++;
    }
  })();


  /* ==================================================================
     20. 大厅：自制地图 + Poki 式联机匹配
     ================================================================== */
  var MP_BOTNAMES = ['小虎','阿凯','豆豆','老王','闪电','铁蛋','阿福','小北','可乐','夜猫',
                     '大熊','阿蒙','果冻','雷子','小七','阿呆','钢盔','旋风'];
  var MP_LINES = ['来啊，别躲了！', '这边有人！', '掩护我！', '我要冲了！', '你打得不错',
                  '谁在打我？', '小心后面！', '这图我熟', '别跑！', '换枪了',
                  '箱子后面有人', '跟我走', '我血不多了', '冲塔！'];
  function mpLine() { return MP_LINES[(Math.random() * MP_LINES.length) | 0]; }
  var MP_ROOMS = [], MP_TIMER = null, MP_PICKED = '';

  var MATCH = {
    on: false, pending: false, ended: false, dead: false,
    mode: 'tdm', target: 50, us: 0, them: 0, k: 0, d: 0,
    room: null, roster: [], botT: 7, allyT: 12, respawnT: 0, invT: 0,
    sayT: 4, teamSayT: 9
  };

  function mpRandInt(a, b) { return a + ((Math.random() * (b - a + 1)) | 0); }
  function mpRandOf(team) {
    var pool = [];
    for (var i = 0; i < MATCH.roster.length; i++) if (MATCH.roster[i].team === team) pool.push(MATCH.roster[i]);
    return pool.length ? pool[(Math.random() * pool.length) | 0] : null;
  }
  function mpFind(team, name) {
    for (var i = 0; i < MATCH.roster.length; i++) {
      if (MATCH.roster[i].team === team && MATCH.roster[i].name === name) return MATCH.roster[i];
    }
    return null;
  }
  function mpEsc(t) {
    return String(t == null ? '' : t).replace(/[&<>"]/g, function (c) {
      return { '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;' }[c];
    });
  }

  function mpBuildRoster(blueN) {
    var pool = MP_BOTNAMES.slice();
    for (var i = pool.length - 1; i > 0; i--) {
      var j = (Math.random() * (i + 1)) | 0, t = pool[i]; pool[i] = pool[j]; pool[j] = t;
    }
    var list = [{ name: SAVE.name || 'HAO_JIAXIANG', team: 'red', lv: levelOf(), k: 0, d: 0, me: true }];
    for (var r = 0; r < 4; r++) list.push({ name: pool.pop(), team: 'red', lv: mpRandInt(3, 32), k: 0, d: 0 });
    for (var b = 0; b < (blueN || 5); b++) list.push({ name: pool.pop() || ('蓝' + b), team: 'blue', lv: mpRandInt(3, 38), k: 0, d: 0 });
    return list;
  }

  function mpRoomsBuild() {
    var names = ['方块①号房', '方块②号房', '萌新练习房', '老手进阶房', '午夜混战房', '冲锋小分队'];
    MP_ROOMS = [];
    for (var i = 0; i < names.length; i++) {
      MP_ROOMS.push({
        id: i, name: names[i], mode: (i % 3 === 2 ? 'ffa' : 'tdm'),
        map: MAPS[(i * 2) % MAPS.length].n,
        players: mpRandInt(4, 9), max: 10, ping: mpRandInt(12, 88)
      });
    }
  }

  function mpRoomsRender() {
    var box = document.getElementById('mpRooms');
    if (!box) return;
    var h = '';
    for (var i = 0; i < MP_ROOMS.length; i++) {
      var r = MP_ROOMS[i], full = r.players >= r.max;
      h += '<div class="mp-room"><div class="mp-rn"><b>' + mpEsc(r.name) + '</b><span>' +
        (r.mode === 'ffa' ? '个人竞技' : '团队对抗') + ' · ' + mpEsc(r.map) + '</span></div>' +
        '<span class="mp-pill' + (full ? ' full' : '') + '">' + r.players + '/' + r.max + '</span>' +
        '<span class="mp-ping">' + r.ping + 'ms</span>' +
        '<button class="btn3" data-join="' + i + '"' + (full ? ' disabled' : '') + '>' +
        (full ? '满员' : '加入') + '</button></div>';
    }
    box.innerHTML = h;
    var note = document.getElementById('mpNote');
    if (note) note.textContent = '在线房间 ' + MP_ROOMS.length + ' 个 · 平均等待 2 秒';
  }

  function mpRosterRender() {
    var box = document.getElementById('mpTeams');
    if (!box) return;
    var red = '', blue = '', rc = 0, bc = 0;
    for (var i = 0; i < MATCH.roster.length; i++) {
      var p = MATCH.roster[i];
      var row = '<div class="mp-p"><span>' + (p.me ? '★ ' : '') + mpEsc(p.name) + '</span>' +
        '<span class="lv">Lv.' + p.lv + '</span><span class="st">' + (p.me ? '你' : '已准备') + '</span></div>';
      if (p.team === 'red') { red += row; rc++; } else { blue += row; bc++; }
    }
    box.innerHTML = '<div class="mp-team red"><h4>红队 ' + rc + '/5</h4>' + red + '</div>' +
      '<div class="mp-team blue"><h4>蓝队 ' + bc + '/5</h4>' + blue + '</div>';
  }

  function mpJoin(i) {
    var r = MP_ROOMS[i];
    if (!r) return;
    RUN_CUSTOM = false;
    applyCustomBlocks('');
    MATCH.room = r;
    MATCH.mode = r.mode;
    MATCH.target = (r.mode === 'ffa' ? 30 : 50);
    MATCH.roster = mpBuildRoster(5);
    MATCH.us = 0; MATCH.them = 0; MATCH.k = 0; MATCH.d = 0;
    MATCH.ended = false; MATCH.on = false; MATCH.dead = false;
    MATCH.botT = 7; MATCH.allyT = 12; MATCH.sayT = 5; MATCH.teamSayT = 10;
    r.players = Math.min(r.max, r.players + 1);
    var lb = document.getElementById('mpLobby');
    if (lb) lb.classList.remove('hidden');
    var n = document.getElementById('mpRoomName');
    if (n) n.textContent = r.name;
    var m = document.getElementById('mpRoomMeta');
    if (m) m.textContent = (r.mode === 'ffa' ? '个人竞技' : '团队对抗') + ' · ' + r.map + ' · 5v5 · 先到 ' + MATCH.target + ' 分';
    mpRosterRender();
    mpCountdown(5);
    showTip('已加入 ' + r.name, 1600);
  }

  function mpCountdown(sec) {
    if (MP_TIMER) clearInterval(MP_TIMER);
    var left = sec;
    var el = document.getElementById('mpCd');
    var foot = document.getElementById('mpFoot');
    if (foot) foot.textContent = '5 秒后自动开始，点「准备好了」可以提前';
    if (el) el.textContent = left;
    MP_TIMER = setInterval(function () {
      left--;
      if (el) el.textContent = left > 0 ? left : 'GO';
      if (left <= 0) {
        clearInterval(MP_TIMER); MP_TIMER = null;
        mpBeginMatch();
      }
    }, 1000);
  }

  function mpOpenLoadout(tip) {
    buildLoadout();
    refreshLoadout();
    var lvEl = document.querySelector('#loadModal #ldLv');
    if (lvEl) lvEl.textContent = '· 当前等级 ' + levelOf();
    document.getElementById('loadModal').classList.remove('hidden');
    if (tip) showTip(tip, 2200);
  }

  function mpBeginMatch() {
    if (MP_TIMER) { clearInterval(MP_TIMER); MP_TIMER = null; }
    var cd = document.getElementById('mpCd');
    if (cd) cd.textContent = 'GO';
    MATCH.pending = true;
    mpOpenLoadout('匹配成功，选好枪点「开始战斗」');
  }

  function mpLeaveLobby() {
    MATCH.pending = false;
    if (MP_TIMER) { clearInterval(MP_TIMER); MP_TIMER = null; }
    var lb = document.getElementById('mpLobby');
    if (lb) lb.classList.add('hidden');
    mpRoomsBuild();
    mpRoomsRender();
  }

  function ensureMpHud() {
    if (document.getElementById('mpTop')) return;
    var top = document.createElement('div');
    top.id = 'mpTop';
    top.innerHTML = '<span class="rd">红队 <b id="mpA">0</b></span><span class="tg">:</span>' +
      '<span class="bl"><b id="mpB">0</b> 蓝队</span><span class="tg" id="mpGoal">先到 50 分</span>';
    document.body.appendChild(top);

    var f = document.createElement('div');
    f.id = 'mpFeed';
    document.body.appendChild(f);

    var b = document.createElement('div');
    b.id = 'mpBoard';
    document.body.appendChild(b);

    var e = document.createElement('div');
    e.id = 'mpEnd';
    e.className = 'panel hidden';
    e.innerHTML = '<div class="card" style="width:min(460px,92vw)">' +
      '<h1 id="mpEndTitle" style="font-size:38px">胜利</h1><div class="tag">MATCH OVER</div>' +
      '<div style="display:flex;gap:30px;justify-content:center;margin:18px 0 4px">' +
      '<div><div id="mpEndScore" style="font-size:26px;font-weight:900;color:#7cf0b0">0 : 0</div>' +
      '<div style="font-size:10.5px;opacity:.45;letter-spacing:1.5px">比分</div></div>' +
      '<div><div id="mpEndKd" style="font-size:26px;font-weight:900">0 / 0</div>' +
      '<div style="font-size:10.5px;opacity:.45;letter-spacing:1.5px">击杀 / 死亡</div></div></div>' +
      '<div style="display:flex;gap:10px;justify-content:center;margin-top:20px">' +
      '<button class="btn2" id="btnMpAgain">再来一局</button>' +
      '<button class="btn3" id="btnMpBack">回到大厅</button></div></div>';
    document.body.appendChild(e);

    e.querySelector('#btnMpAgain').addEventListener('click', function () {
      e.classList.add('hidden');
      MATCH.ended = false; MATCH.dead = false;
      MATCH.us = 0; MATCH.them = 0; MATCH.k = 0; MATCH.d = 0;
      MATCH.pending = true;
      mpOpenLoadout('再来一局，选枪开打');
    });
    e.querySelector('#btnMpBack').addEventListener('click', function () {
      e.classList.add('hidden');
      mpReset();
      backToMenu();
    });
  }

  function updateMpHud() {
    ensureMpHud();
    var live = MATCH.on && !MATCH.ended && (state === 'playing' || state === 'paused');
    var t = document.getElementById('mpTop');
    if (t) t.classList.toggle('on', !!live);
    var f = document.getElementById('mpFeed');
    if (f) f.classList.toggle('on', !!MATCH.on && !MATCH.ended);
    var a = document.getElementById('mpA'), b = document.getElementById('mpB');
    if (a) a.textContent = MATCH.us;
    if (b) b.textContent = MATCH.them;
    var g = document.getElementById('mpGoal');
    if (g) g.textContent = '先到 ' + MATCH.target + ' 分';
    var lv = document.getElementById('lvlHud');
    if (lv) lv.style.display = MATCH.on ? 'none' : '';
    document.body.classList.toggle('mpmatch', !!MATCH.on && !MATCH.ended);
  }

  function mpFeed(killer, victim) {
    ensureMpHud();
    var f = document.getElementById('mpFeed');
    if (!f) return;
    var d = document.createElement('div');
    var b1 = document.createElement('b'); b1.textContent = killer;
    var sp = document.createElement('span'); sp.textContent = ' ⚔ ';
    var b2 = document.createElement('i'); b2.textContent = victim;
    d.appendChild(b1); d.appendChild(sp); d.appendChild(b2);
    f.appendChild(d);
    while (f.children.length > 5) f.removeChild(f.firstChild);
    setTimeout(function () { if (d.parentNode) d.parentNode.removeChild(d); }, 6000);
  }

  function mpBoardRender() {
    ensureMpHud();
    var box = document.getElementById('mpBoard');
    if (!box) return;
    var h = '<h3>战况 · 红队 ' + MATCH.us + ' : ' + MATCH.them + ' 蓝队</h3>';
    for (var i = 0; i < MATCH.roster.length; i++) {
      var p = MATCH.roster[i];
      h += '<div class="brow' + (p.me ? ' me' : '') + '"><span>' +
        (p.team === 'red' ? '红队' : '蓝队') + ' · ' + (p.me ? '你' : mpEsc(p.name)) +
        '</span><span>' + p.k + ' 杀 / ' + p.d + ' 死</span></div>';
    }
    h += '<div style="margin-top:10px;font-size:10.5px;opacity:.45">按住 Tab 看战况</div>';
    box.innerHTML = h;
  }

  function mpSpawnBot(x, z, hp, speed) {
    var p = mpRandOf('blue');
    var nm = p ? p.name : '小虎';
    var dup = 1;
    for (var i = 0; i < enemies.length; i++) {
      if (!enemies[i].dead && enemies[i].botName === nm) dup++;
    }
    if (dup > 1) nm = nm + dup;
    return createBotEnemy(x, z, hp, speed, nm, (Math.random() * CHARS.length) | 0);
  }

  function mpChat(text) {
    ensureMpHud();
    var f = document.getElementById('mpFeed');
    if (!f) return;
    var d = document.createElement('div');
    d.className = 'say';
    d.textContent = text;
    f.appendChild(d);
    while (f.children.length > 5) f.removeChild(f.firstChild);
    setTimeout(function () { if (d.parentNode) d.parentNode.removeChild(d); }, 7000);
  }

  function mpSay(en, text) {
    if (!en || en.dead || !en.mesh || !MATCH.on) return;
    if (en.bubble) {
      en.mesh.remove(en.bubble);
      if (en.bubble.material.map) en.bubble.material.map.dispose();
      en.bubble.material.dispose();
      en.bubble = null;
    }
    var b = botBubble(text);
    en.mesh.add(b);
    en.bubble = b;
    setTimeout(function () {
      if (en.bubble === b) {
        en.mesh.remove(b);
        if (b.material.map) b.material.map.dispose();
        b.material.dispose();
        en.bubble = null;
      }
    }, 3600);
    mpChat('蓝队·' + (en.botName || '?') + '：' + text);
  }

  function mpTagEnemy(en) {
    var pick = mpRandOf('blue');
    en.botName = pick ? pick.name : '小虎';
    var ring = new THREE.Mesh(new THREE.TorusGeometry(0.52, 0.075, 8, 22),
      new THREE.MeshBasicMaterial({ color: 0x4ea8ff }));
    ring.rotation.x = Math.PI / 2;
    ring.position.y = 0.06;
    en.mesh.add(ring);
  }

  function mpOnKill(en) {
    if (!MATCH.on || MATCH.ended) return;
    MATCH.k++; MATCH.us++;
    var nm = en.botName || '小怪';
    var p = mpFind('blue', nm);
    if (p) p.d++;
    mpFeed('你', '蓝队·' + nm);
    updateMpHud();
    checkMatchEnd();
  }

  function mpPlayerDown() {
    if (MATCH.dead || MATCH.ended) return;
    MATCH.dead = true;
    MATCH.d++; MATCH.them++;
    MATCH.respawnT = 3;
    var killer = mpRandOf('blue');
    mpFeed('蓝队·' + (killer ? killer.name : '小怪'), '你');
    player.hp = 0;
    setScope(false);
    updateHud();
    showTip('你被打倒了，3 秒后重生', 1800);
    updateMpHud();
    checkMatchEnd();
  }

  function mpRespawnNow() {
    MATCH.dead = false;
    MATCH.respawnT = 0;
    MATCH.invT = 1.6;
    player.pos.set((Math.random() - 0.5) * 24, EYE, 30);
    player.vy = 0;
    player.hp = player.maxHp;
    updateHud();
    showTip('重生完成 · 1.6 秒无敌', 1200);
  }

  function checkMatchEnd() {
    if (!MATCH.on || MATCH.ended) return;
    if (MATCH.us >= MATCH.target) mpEndMatch(true);
    else if (MATCH.them >= MATCH.target) mpEndMatch(false);
  }

  function mpEndMatch(win) {
    MATCH.ended = true;
    MATCH.on = false;
    state = 'over';
    firing = false;
    try { document.exitPointerLock(); } catch (e) {}
    canvas.style.cursor = 'crosshair';
    ensureMpHud();
    var e = document.getElementById('mpEnd');
    if (e) {
      var tEl = e.querySelector('#mpEndTitle');
      tEl.textContent = win ? '胜利' : '失败';
      tEl.style.color = win ? '#7cf0b0' : '#ff9b9b';
      e.querySelector('#mpEndScore').textContent = MATCH.us + ' : ' + MATCH.them;
      e.querySelector('#mpEndKd').textContent = MATCH.k + ' / ' + MATCH.d;
      e.classList.remove('hidden');
    }
    var t = document.getElementById('mpTop'); if (t) t.classList.remove('on');
    var f = document.getElementById('mpFeed'); if (f) f.classList.remove('on');
    awardCoins(win ? 80 : 20);
  }

  function mpReset() {
    MATCH.on = false; MATCH.pending = false; MATCH.ended = false; MATCH.dead = false;
    MATCH.respawnT = 0; MATCH.invT = 0;
    if (MP_TIMER) { clearInterval(MP_TIMER); MP_TIMER = null; }
    var top = document.getElementById('mpTop'); if (top) top.classList.remove('on');
    var f = document.getElementById('mpFeed'); if (f) { f.classList.remove('on'); f.innerHTML = ''; }
    var b = document.getElementById('mpBoard'); if (b) b.classList.remove('on');
    var e = document.getElementById('mpEnd'); if (e) e.classList.add('hidden');
    var lb = document.getElementById('mpLobby'); if (lb) lb.classList.add('hidden');
    try { mpClearAllies(); } catch (e) {}
    document.body.classList.remove('mpmatch');
  }

  function updateMatch(dt) {
    if (!MATCH.on || MATCH.ended) return;

    MATCH.sayT -= dt;
    if (MATCH.sayT <= 0) {
      MATCH.sayT = 10 + Math.random() * 6;
      var aliveBots = [];
      for (var ab = 0; ab < enemies.length; ab++) {
        if (!enemies[ab].dead && enemies[ab].botParts) aliveBots.push(enemies[ab]);
      }
      for (var ab2 = 0; ab2 < MP_ALLIES.length; ab2++) {
        if (!MP_ALLIES[ab2].dead) aliveBots.push(MP_ALLIES[ab2]);
      }
      if (aliveBots.length) mpSay(aliveBots[(Math.random() * aliveBots.length) | 0], mpLine());
    }
    MATCH.teamSayT -= dt;
    if (MATCH.teamSayT <= 0) {
      MATCH.teamSayT = 20 + Math.random() * 8;
      var mate = mpRandOf('red');
      if (mate && !mate.me) mpChat('我方·' + mate.name + '：' + mpLine());
    }

    for (var ai = 0; ai < MP_ALLIES.length; ai++) updateAlly(MP_ALLIES[ai], dt);

    if (MATCH.dead) {
      MATCH.respawnT -= dt;
      if (MATCH.respawnT <= 0) mpRespawnNow();
    }
    if (MATCH.invT > 0) MATCH.invT -= dt;

    MATCH.botT -= dt;
    if (MATCH.botT <= 0) {
      MATCH.botT = 6.5 + Math.random() * 4.5;
      var k1 = mpRandOf('blue'), v1 = mpRandOf('red');
      MATCH.them++;
      if (k1) k1.k++;
      if (v1 && !v1.me) v1.d++;
      mpFeed('蓝队·' + (k1 ? k1.name : '小怪'), (v1 && v1.me ? '你' : '我方·' + (v1 ? v1.name : '队友')));
      updateMpHud();
      checkMatchEnd();
    }
    MATCH.allyT -= dt;
    if (MATCH.allyT <= 0) {
      MATCH.allyT = 9 + Math.random() * 6;
      var k2 = mpRandOf('red'), v2 = mpRandOf('blue');
      if (k2 && !k2.me) {
        MATCH.us++; k2.k++;
        if (v2) v2.d++;
        mpFeed('我方·' + k2.name, '蓝队·' + (v2 ? v2.name : '小怪'));
        updateMpHud();
        checkMatchEnd();
      }
    }
  }

  /* ---------- 自制地图：大厅直接开打 ---------- */
  function renderCmapLobby() {
    var box = document.getElementById('cmapList');
    if (!box) return;
    var note = document.getElementById('cmapNote');
    var play = document.getElementById('btnCmapPlay');
    var rand = document.getElementById('btnCmapRand');
    var shop = document.getElementById('btnCmapShop');
    if (workshopLocked()) {
      var cur = levelOf();
      box.innerHTML = '<div class="cmap-empty">🔒 地图工坊要 <b style="color:#ffd166">3 级</b> 才解锁<br>' +
        '你现在 ' + cur + ' 级 · 还差 ' + (3 - cur) + ' 级<br>' +
        '先去「开始游戏」打几局，升级后就能自己捏地图了</div>';
      if (note) note.textContent = '3 级解锁（当前 ' + cur + ' 级）';
      if (play) play.disabled = true;
      if (rand) rand.disabled = true;
      if (shop) shop.textContent = '🔒 地图工坊 3 级解锁';
      return;
    }
    if (shop) shop.textContent = '打开地图工坊';
    if (rand) rand.disabled = false;
    if (play) play.disabled = false;
    if (!CMAPS.length) {
      box.innerHTML = '<div class="cmap-empty">还没有自制地图。<br>点上面「打开地图工坊」捏一张，保存后就会出现在这里。</div>';
      if (note) note.textContent = '';
      if (play) play.disabled = true;
      if (rand) rand.disabled = true;
      return;
    }
    if (!MP_PICKED || !mpCmapExists(MP_PICKED)) MP_PICKED = SAVE.customMap && mpCmapExists(SAVE.customMap) ? SAVE.customMap : CMAPS[0].n;
    var h = '';
    for (var i = 0; i < CMAPS.length; i++) {
      var n = CMAPS[i].b ? CMAPS[i].b.length : 0;
      h += '<div class="cmap-card' + (CMAPS[i].n === MP_PICKED ? ' on' : '') + '" data-name="' + mpEsc(CMAPS[i].n) + '">' +
        '<div class="cmap-ico">🧱</div>' +
        '<div class="cmap-info"><b>' + mpEsc(CMAPS[i].n) + '</b><span>' + n + ' 块方块' +
        (n > 400 ? ' · 可能有点卡' : '') + '</span></div>' +
        '<div class="cmap-acts"><button class="btn3" data-play="' + i + '">开打</button>' +
        '<button class="btn3" data-edit="' + i + '">改</button></div></div>';
    }
    box.innerHTML = h;
    if (note) note.textContent = '共 ' + CMAPS.length + ' 张 · 已选：' + MP_PICKED;
    if (play) play.disabled = false;
  }

  function mpCmapExists(name) {
    for (var i = 0; i < CMAPS.length; i++) if (CMAPS[i].n === name) return true;
    return false;
  }

  function playCmap(name) {
    if (!name) return;
    if (workshopLocked()) { showTip('地图工坊 3 级解锁，先在「开始游戏」升到 3 级', 2400); return; }
    RUN_CUSTOM = true;
    MP_PICKED = name;
    SAVE.customMap = name;
    writeSave();
    applyCustomBlocks(name);
    MATCH.pending = false;
    renderCmapLobby();
    renderCMaps();
    mpOpenLoadout('地图：' + name + ' · 选枪开打');
  }

  (function bindMpAndCmap() {
    mpRoomsBuild();
    mpRoomsRender();

    var modes = document.getElementById('mpModes');
    if (modes) modes.addEventListener('click', function (e) {
      var t = e.target;
      while (t && t !== modes && !t.getAttribute('data-mode')) t = t.parentNode;
      if (!t || t === modes) return;
      var ms = modes.querySelectorAll('.mp-mode');
      for (var i = 0; i < ms.length; i++) ms[i].classList.toggle('on', ms[i] === t);
      MATCH.mode = t.getAttribute('data-mode') || 'tdm';
      MATCH.target = (MATCH.mode === 'ffa' ? 30 : 50);
      for (var j = 0; j < MP_ROOMS.length; j++) MP_ROOMS[j].mode = MATCH.mode;
      mpRoomsRender();
    });

    var rooms = document.getElementById('mpRooms');
    if (rooms) rooms.addEventListener('click', function (e) {
      var t = e.target;
      while (t && t !== rooms && t.getAttribute('data-join') === null) t = t.parentNode;
      if (!t || t === rooms) return;
      mpJoin(parseInt(t.getAttribute('data-join'), 10) || 0);
    });

    var q = document.getElementById('btnQuickMatch');
    if (q) q.addEventListener('click', function () {
      var best = -1;
      for (var i = 0; i < MP_ROOMS.length; i++) {
        if (MP_ROOMS[i].mode !== MATCH.mode || MP_ROOMS[i].players >= MP_ROOMS[i].max) continue;
        if (best < 0 || MP_ROOMS[i].players > MP_ROOMS[best].players) best = i;
      }
      if (best < 0) { mpRoomsBuild(); best = 0; mpRoomsRender(); }
      mpJoin(best);
    });

    var rf = document.getElementById('btnRoomRefresh');
    if (rf) rf.addEventListener('click', function () { mpRoomsBuild(); mpRoomsRender(); showTip('房间列表已刷新', 1200); });

    var st = document.getElementById('btnMpStart');
    if (st) st.addEventListener('click', function () { mpBeginMatch(); });
    var lv = document.getElementById('btnMpLeave');
    if (lv) lv.addEventListener('click', function () { mpLeaveLobby(); showTip('已退出匹配', 1200); });

    var cl = document.getElementById('cmapList');
    if (cl) cl.addEventListener('click', function (e) {
      var t = e.target;
      var play = t.getAttribute && t.getAttribute('data-play');
      var edit = t.getAttribute && t.getAttribute('data-edit');
      if (play !== null && play !== undefined) {
        playCmap(CMAPS[parseInt(play, 10)].n);
        return;
      }
      if (edit !== null && edit !== undefined) {
        var cm = CMAPS[parseInt(edit, 10)];
        if (!cm) return;
        SAVE.customMap = cm.n; writeSave(); applyCustomBlocks(cm.n);
        openMapShop();
        return;
      }
      while (t && t !== cl && !t.getAttribute('data-name')) t = t.parentNode;
      if (!t || t === cl) return;
      MP_PICKED = t.getAttribute('data-name');
      renderCmapLobby();
    });

    var pc = document.getElementById('btnCmapPlay');
    if (pc) pc.addEventListener('click', function () {
      if (!CMAPS.length) { showTip('还没有自制地图，先去工坊捏一张', 1800); return; }
      playCmap(MP_PICKED || CMAPS[0].n);
    });
    var pr = document.getElementById('btnCmapRand');
    if (pr) pr.addEventListener('click', function () {
      if (!CMAPS.length) { showTip('还没有自制地图，先去工坊捏一张', 1800); return; }
      playCmap(CMAPS[(Math.random() * CMAPS.length) | 0].n);
    });
    var ps = document.getElementById('btnCmapShop');
    if (ps) ps.addEventListener('click', function () { openMapShop(); });

    document.addEventListener('click', function (e) {
      if (e.target && e.target.id === 'ldCancel') MATCH.pending = false;
    }, true);

    document.addEventListener('keydown', function (e) {
      if (e.key === 'Tab' && MATCH.on) {
        e.preventDefault();
        mpBoardRender();
        var b = document.getElementById('mpBoard');
        if (b) b.classList.add('on');
      }
    });
    document.addEventListener('keyup', function (e) {
      if (e.key === 'Tab') {
        var b = document.getElementById('mpBoard');
        if (b) b.classList.remove('on');
      }
    });

    window.addEventListener('blur', function () {
      var b = document.getElementById('mpBoard');
      if (b) b.classList.remove('on');
    });
  })();
  renderCmapLobby();

  /* ---------- 界面语言（中文 / English，静态文字） ---------- */
  var LANG_PAIRS = [
    ['开始游戏', 'Play'], ['打 Boss', 'Boss Fight'], ['自制地图', 'Custom Maps'],
    ['联机对战', 'Multiplayer'], ['排行榜', 'Leaderboard'], ['装备', 'Gear'],
    ['个人信息', 'Profile'], ['设置', 'Settings'], ['会员中心', 'VIP'],
    ['进入战场', 'Enter Battle'], ['全屏 + 锁定鼠标', 'Fullscreen + Lock Mouse'],
    ['地图工坊', 'Map Workshop'], ['画质', 'Quality'], ['地图', 'Map'],
    ['快速匹配', 'Quick Match'], ['刷新房间', 'Refresh Rooms'], ['团队对抗', 'Team Deathmatch'],
    ['个人竞技', 'Free For All'], ['加入', 'Join'], ['满员', 'Full'],
    ['游玩自定义地图', 'Play Custom Maps'], ['开始战斗', 'Start Battle'],
    ['随机一张', 'Random Map'], ['打开地图工坊', 'Open Workshop'],
    ['语言', 'Language'], ['性能模式', 'Performance Mode'], ['视角上下范围', 'Pitch Range'],
    ['鼠标灵敏度', 'Mouse Sensitivity'], ['音量', 'Volume'], ['清空存档', 'Reset Save'],
    ['生命值', 'HP'], ['弹药', 'Ammo'], ['结束游戏', 'End Game'], ['得分', 'Score'],
    ['剩余敌人', 'Enemies Left'], ['切换全屏', 'Toggle Fullscreen'],
    ['重置', 'Reset'], ['保存资料', 'Save']
  ];
  var LANG_ZH2EN = {}, LANG_EN2ZH = {};
  (function () {
    for (var i = 0; i < LANG_PAIRS.length; i++) {
      LANG_ZH2EN[LANG_PAIRS[i][0]] = LANG_PAIRS[i][1];
      LANG_EN2ZH[LANG_PAIRS[i][1]] = LANG_PAIRS[i][0];
    }
  })();

  function langSwap(root, map) {
    if (!root || !document.createTreeWalker) return;
    var walker = document.createTreeWalker(root, NodeFilter.SHOW_TEXT, null);
    var arr = [], n;
    while ((n = walker.nextNode())) arr.push(n);
    for (var i = 0; i < arr.length; i++) {
      var raw = arr[i].nodeValue;
      if (!raw) continue;
      var m = raw.match(/^(\s*)([\s\S]*?)(\s*)$/);
      if (!m) continue;
      if (map[m[2]]) arr[i].nodeValue = m[1] + map[m[2]] + m[3];
    }
  }

  function applyLang() {
    var roots = [document.getElementById('menu'), document.getElementById('hud')];
    for (var i = 0; i < roots.length; i++) {
      if (!roots[i]) continue;
      langSwap(roots[i], LANG_EN2ZH);
      if (SAVE.lang === 'en') langSwap(roots[i], LANG_ZH2EN);
    }
    var seg = document.getElementById('langSeg');
    if (seg) {
      var bs = seg.querySelectorAll('button');
      for (var j = 0; j < bs.length; j++) {
        bs[j].classList.toggle('on', bs[j].getAttribute('data-lang') === (SAVE.lang === 'en' ? 'en' : 'zh'));
      }
    }
  }

  (function bindLang() {
    var seg = document.getElementById('langSeg');
    if (!seg) return;
    seg.addEventListener('click', function (e) {
      var b = e.target && e.target.closest ? e.target.closest('button') : null;
      if (!b) return;
      SAVE.lang = b.getAttribute('data-lang') === 'en' ? 'en' : 'zh';
      writeSave();
      applyLang();
      showTip(SAVE.lang === 'en' ? 'Language: English (only main menu)' : '语言：中文', 1800);
    });
  })();
  applyLang();

  /* ---------- 对局钩子 ---------- */
  var _startWaveMp = startWave;
  startWave = function () {
    if (MATCH.on && !MATCH.ended) {
      var mn = 5;
      var mhp = 1 + (wave - 1) * 0.15;
      for (var i = 0; i < mn; i++) {
        var ang = (i / mn) * Math.PI * 2 + Math.random() * 0.35;
        var rr = 17 + Math.random() * 18;
        var bx = Math.cos(ang) * rr, bz = Math.sin(ang) * rr;
        if (Math.hypot(bx - player.pos.x, bz - player.pos.z) < 14) { bx = -bx; bz = -bz; }
        var sp = new THREE.Vector3(bx, 0, bz);
        if (typeof resolve === 'function') resolve(sp, 0.9);
        mpSpawnBot(sp.x, sp.z, 100 * mhp, 2.0 + Math.random() * 1.4 + Math.min(wave * 0.16, 1.8));
      }
      refillAmmo();
      updateHud();
      return;
    }
    _startWaveMp();
    updateHud();
  };
  var _gameOverMp = gameOver;
  gameOver = function () {
    if (MATCH.on && !MATCH.ended) { mpPlayerDown(); return; }
    return _gameOverMp();
  };
  var _damageMp = damagePlayer;
  damagePlayer = function (amount) {
    if (MATCH.on && (MATCH.ended || MATCH.dead || MATCH.invT > 0)) return;
    return _damageMp(amount);
  };

  ensureHud2();
  updateLvlHud();
  updateGadgetHud();

  applyMap(SAVE.map || 0);

  // 调试用：URL 带 ?auto 时自动开局（方便截图检查画面）
  if (location.search.indexOf('auto') >= 0) {
    var am = location.search.match(/auto=(\w+)/);
    setTimeout(function () { startGame(am ? am[1] : 'normal'); }, 500);
  }
  if (location.search.indexOf('close') >= 0) {
    setTimeout(function () { if (enemies[0]) enemies[0].mesh.position.set(0.5, 0, 29.4); }, 900);
  }
  var vm = location.search.match(/view=(\w+)/);
  if (vm) setTimeout(function () { showView(vm[1]); }, 350);
})();
</script>
</body>
</html>
