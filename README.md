<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<meta name="theme-color" content="#EEF4F1">
<script>try{var t=localStorage.getItem('pmkTheme')||'auto';if(t==='dark'||(t==='auto'&&matchMedia('(prefers-color-scheme: dark)').matches))document.documentElement.dataset.theme='dark';}catch(e){}</script>
<title>Petualangan Malika dan Keandra 🐱</title>
<link rel="icon" type="image/svg+xml" href="favicon.svg">
<link rel="icon" type="image/png" sizes="32x32" href="favicon-32.png">
<link rel="apple-touch-icon" sizes="180x180" href="apple-touch-icon.png">
<link rel="manifest" href="manifest.webmanifest">
<meta name="mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-title" content="Malika & Kean">
<link href="https://fonts.googleapis.com/css2?family=Nunito:wght@400;600;700;800;900&display=swap" rel="stylesheet">
<style>
:root{--pri:#4E9381;--soft:#E6F2EE;--peach:#F0A88F;--mint:#BFE0D6;--sky:#9DC3E6;--text:#3E4A4F;--tl:#7C8A8F;--w:#fff;--ok:#5BA67A;--warn:#E8B866;--err:#D98080;--line:#DCE5E2;
--card:#fff;--bg1:#EEF4F1;--bg2:#E7EFF4;--ink:#3E4A4F;--chip:#F2F6F5;--okbg:#E8F8EC;--okfg:#2b6b53;--nobg:#FFEBEE;--nofg:#c62828;--pdbg:#FFF4E0;--pdfg:#B07700;--mintbg:#F0FFF8;--yelbg:#FFFCF0;--donebg:#F8FFF8;--pendbg:#FFFBF0;--bal1:#4E9381;--bal2:#76B5A4}
html[data-theme="dark"]{color-scheme:dark;--pri:#6FB3A0;--soft:#24403A;--sky:#4F7DA6;--text:#DCE6E3;--tl:#9AAEAA;--ok:#4D8F68;--warn:#C99A4B;--err:#B86565;--line:#36484A;
--card:#202C2D;--bg1:#121A1C;--bg2:#162024;--ink:#0B1112;--chip:#2A3A3A;--okbg:#1F3D2E;--okfg:#8FD6AE;--nobg:#45282A;--nofg:#F2A5A5;--pdbg:#45391F;--pdfg:#F0C878;--mintbg:#1D3430;--yelbg:#363122;--donebg:#1E3229;--pendbg:#37311F;--bal1:#2F6B5C;--bal2:#4E9381}
*{box-sizing:border-box;-webkit-tap-highlight-color:transparent}
html,body{margin:0;padding:0}
body{font-family:'Nunito',system-ui,sans-serif;background:linear-gradient(160deg,var(--bg1),var(--bg2));background-attachment:fixed;min-height:100vh;color:var(--text);overflow-x:hidden;transition:background .3s}
.screen{display:none;min-height:100vh;padding:16px 16px 110px}.screen.active{display:block}
h2{font-size:22px;font-weight:800;margin:0 0 8px}h3{font-size:18px;font-weight:800;margin:0 0 8px}p{margin:4px 0}
.btn{display:flex;align-items:center;justify-content:center;gap:8px;padding:14px 20px;border:none;border-radius:22px;font:800 17px inherit;font-family:inherit;color:var(--w);cursor:pointer;width:100%;margin:6px 0;box-shadow:0 4px 0 rgba(0,0,0,.12)}
.btn:active{transform:translateY(2px);box-shadow:0 2px 0 rgba(0,0,0,.12)}
.btn-primary{background:var(--pri)}.btn-secondary{background:var(--sky)}.btn-danger{background:var(--err)}.btn-warn{background:var(--warn);color:#6b4a12}
.btn-sm{padding:8px 14px;font-size:14px;border-radius:14px;width:auto;margin:0}
.btn-ghost{background:transparent;color:var(--text);box-shadow:none;border:2px solid var(--line)}
.card{background:var(--card);border-radius:22px;padding:16px;margin:10px 0;box-shadow:0 3px 10px rgba(80,110,110,.10)}
.t-pink{background:var(--soft);border-left:6px solid var(--pri)}.t-mint{background:var(--mintbg);border-left:6px solid var(--mint)}.t-yellow{background:var(--yelbg);border-left:6px solid #FFDAC1}
input,select{width:100%;padding:14px 16px;border-radius:16px;border:2px solid var(--line);background:var(--card);font-family:inherit;font-size:16px;font-weight:600;color:var(--text);margin:6px 0;outline:none}
input:focus,select:focus{border-color:var(--pri)}
label{font-weight:700;color:var(--tl);font-size:14px;margin-top:8px;display:block}
.hero{text-align:center;padding:40px 0 20px}.hero h1{font-size:26px;font-weight:900;margin:0}
.hero-icon{font-size:80px;display:inline-block;animation:fl 3s ease-in-out infinite}
@keyframes fl{50%{transform:translateY(-10px)}}
.sub{color:var(--tl);font-size:13px}
#screen-loading.active{display:flex;align-items:center;justify-content:center;flex-direction:column}
.spinner{font-size:60px;animation:sp 1.4s linear infinite}@keyframes sp{to{transform:rotate(360deg)}}
.bottom-nav{position:fixed;bottom:0;left:0;right:0;background:var(--card);border-radius:24px 24px 0 0;display:flex;justify-content:space-around;padding:10px 4px calc(10px + env(safe-area-inset-bottom));box-shadow:0 -4px 16px rgba(160,140,170,.15);z-index:50;overflow-x:auto}
.nav-item{display:flex;flex-direction:column;align-items:center;gap:2px;padding:6px 4px;border:none;background:none;font:700 10px inherit;font-family:inherit;color:var(--tl);cursor:pointer;min-width:46px;border-radius:14px;flex-shrink:0}
.nav-icon{font-size:22px}.nav-item.active{color:var(--pri);background:var(--soft)}
.avatar-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:10px;margin:10px 0}
.avatar-btn{aspect-ratio:1;border-radius:18px;border:3px solid transparent;background:var(--chip);font-size:34px;cursor:pointer;display:flex;align-items:center;justify-content:center}
.avatar-btn.selected{border-color:var(--pri);background:var(--soft)}
.color-grid{display:grid;grid-template-columns:repeat(8,1fr);gap:8px;margin:10px 0}
.color-btn{aspect-ratio:1;border-radius:50%;border:3px solid transparent;cursor:pointer}.color-btn.selected{border-color:var(--text);transform:scale(1.15)}
.child-card{display:flex;align-items:center;gap:14px;padding:16px;background:var(--card);border-radius:22px;margin:10px 0;cursor:pointer;box-shadow:0 3px 10px rgba(80,110,110,.10)}
.child-avatar{font-size:40px;width:60px;height:60px;display:flex;align-items:center;justify-content:center;border-radius:50%;flex-shrink:0}
.task-card{display:flex;align-items:center;gap:12px;padding:14px;background:var(--card);border-radius:20px;margin:8px 0;box-shadow:0 3px 8px rgba(160,140,170,.1)}
.task-card.done{opacity:.75;background:var(--donebg)}.task-card.pending{background:var(--pendbg)}
.task-icon{font-size:30px;width:50px;height:50px;display:flex;align-items:center;justify-content:center;border-radius:14px;background:var(--soft);flex-shrink:0}
.task-body{flex:1;min-width:0;font-weight:800;font-size:15px}.pts{font-size:13px;font-weight:700;color:var(--pri)}
.badge{font-size:12px;font-weight:700;padding:4px 10px;border-radius:12px;flex-shrink:0}
.b-pend{background:var(--pdbg);color:var(--pdfg)}.b-ok{background:var(--okbg);color:var(--okfg)}.b-no{background:var(--nobg);color:var(--nofg)}
.balance-box{background:linear-gradient(135deg,var(--bal1),var(--bal2));border-radius:26px;padding:24px;text-align:center;color:var(--w);margin:12px 0}
.balance-num{font-size:56px;font-weight:900;line-height:1}
.reward-grid{display:grid;grid-template-columns:1fr 1fr;gap:12px}
.reward-card{background:var(--card);border-radius:22px;padding:16px;text-align:center;box-shadow:0 3px 10px rgba(80,110,110,.10)}
.reward-name{font-weight:800;font-size:14px;min-height:36px}
.empty{text-align:center;padding:30px 20px;color:var(--tl)}
.toast{position:fixed;top:20px;left:50%;transform:translateX(-50%) translateY(-100px);background:var(--ink);color:var(--w);padding:14px 22px;border-radius:18px;font-weight:700;font-size:14px;z-index:200;transition:transform .3s;max-width:90vw;text-align:center}
.toast.show{transform:translateX(-50%)}.toast.success{background:var(--ok)}.toast.error{background:var(--err)}
.modal-root{position:fixed;inset:0;background:rgba(60,40,70,.5);display:none;align-items:flex-end;justify-content:center;z-index:100}
.modal-root.active{display:flex}
.modal-root.center{align-items:center;padding:16px}.modal-root.center .modal-content{border-radius:28px;padding:24px;max-width:360px;box-shadow:0 12px 40px rgba(0,0,0,.25)}
.modal-root.center .pin{text-align:center;font-size:26px;letter-spacing:10px;padding:14px}
.act{margin-top:4px;font-size:12px;font-weight:700;line-height:1.35}.act.g{color:var(--okfg)}.act.y{color:var(--pdfg)}.act.r{color:var(--nofg)}.act.n{color:var(--tl)}
.act span{display:block;font-weight:600;color:var(--tl)}
.idle-warn{display:flex;align-items:center;gap:10px;background:var(--nobg);color:var(--nofg);border-radius:18px;padding:12px 14px;margin:6px 0 4px;font-weight:800;font-size:14px}
.idle-warn div{flex:1}.idle-warn .ib{background:transparent;color:var(--nofg);width:30px;height:30px}
.modal-content{background:var(--card);border-radius:28px 28px 0 0;padding:24px 24px calc(24px + env(safe-area-inset-bottom));width:100%;max-width:500px;max-height:88vh;overflow-y:auto}
.hdr{display:flex;align-items:center;gap:12px;padding:8px 0 12px}.hdr-av{font-size:44px}.hdr-info{flex:1;font-weight:900;font-size:20px}
.sec{font-weight:900;font-size:15px;margin:16px 0 8px;color:var(--tl)}
.tabs{display:flex;gap:6px;overflow-x:auto;padding:4px 0;margin:4px 0}
.tab{flex-shrink:0;padding:10px 14px;border-radius:14px;border:none;background:var(--card);font:800 13px inherit;font-family:inherit;color:var(--tl);cursor:pointer;box-shadow:0 2px 6px rgba(160,140,170,.1)}
.tab.active{background:var(--pri);color:var(--w)}
.row{display:flex;align-items:center;gap:10px;padding:12px;background:var(--card);border-radius:18px;margin:8px 0;box-shadow:0 3px 8px rgba(160,140,170,.1)}
.row-icon{font-size:26px;width:44px;height:44px;display:flex;align-items:center;justify-content:center;background:var(--soft);border-radius:12px;flex-shrink:0}
.row-body{flex:1;min-width:0;font-weight:800;font-size:14px}.acts{display:flex;gap:6px}
.ib{width:36px;height:36px;border-radius:50%;border:none;font-size:16px;cursor:pointer;display:flex;align-items:center;justify-content:center}
.ib.ok{background:var(--okbg);color:var(--okfg)}.ib.no{background:var(--nobg);color:var(--nofg)}.ib.sf{background:var(--soft);color:var(--text)}
.fid{background:var(--ink);color:var(--w);padding:14px;border-radius:16px;text-align:center;margin:8px 0}
.fid b{display:block;font-size:22px;letter-spacing:1.5px;margin:4px 0}
/* TABEL JADWAL */
.st{width:100%;border-collapse:collapse;background:var(--card);font-size:13px;margin:8px 0}
.st th,.st td{border:1px solid var(--line);padding:8px 6px;text-align:center;vertical-align:middle}
.st th{background:var(--soft);font-weight:800}.st .tm{white-space:nowrap;font-weight:700}.st .nt{font-style:italic;color:var(--tl)}
.st .ac{white-space:nowrap}.st .ac .ib{display:inline-flex;width:30px;height:30px;font-size:14px}
.seg{display:flex;gap:6px}.seg .tab{flex:1;white-space:normal}
.two{display:flex;gap:10px}.two>div{flex:1}
.chk{display:flex;align-items:center;gap:10px;font-size:15px;color:var(--text)}.chk input{width:auto;margin:0}
.theme-fab{position:fixed;top:14px;right:14px;z-index:20}
/* NILAI RUPIAH */
.rpbox{display:flex;align-items:center;gap:12px;background:var(--yelbg);border:1.5px dashed var(--warn);border-radius:18px;padding:12px 14px;margin-bottom:12px}
.rpbox .ic{font-size:34px}.rpbox b{font-size:16px}.rpbox .sub{margin-top:2px}
.rp{font-size:12px;font-weight:800;color:var(--tl)}
/* RIWAYAT LENGKAP */
.fchips{display:flex;gap:6px;overflow-x:auto;padding:2px 0 8px;scrollbar-width:none}.fchips::-webkit-scrollbar{display:none}
.fchip{flex:none;padding:7px 12px;border-radius:14px;border:1.5px solid var(--line);background:var(--card);font-weight:800;font-size:12px;font-family:inherit;color:var(--text);cursor:pointer}
.fchip.on{background:var(--pri);border-color:var(--pri);color:#fff}
.hday{margin:14px 0 6px;display:flex;align-items:baseline;gap:8px;flex-wrap:wrap}.hday b{font-size:15px}.hday .sum{font-size:12px;font-weight:800;color:var(--tl)}
.hrow{display:flex;gap:10px;align-items:flex-start;padding:10px 12px;border-radius:16px;background:var(--card);margin:6px 0;box-shadow:0 2px 8px rgba(0,0,0,.04)}
.hrow .ic{font-size:24px;width:30px;text-align:center}.hrow .bd{flex:1;min-width:0;font-weight:800}.hrow .bd .sub{font-weight:600}
.hrow .dl{font-weight:900;font-size:16px;white-space:nowrap;text-align:right}.hrow .dl.plus{color:var(--ok)}.hrow .dl.min{color:var(--err)}.hrow .dl.zero{color:var(--tl)}
.hrow.no{opacity:.8}.hrow .badge{font-size:10px;padding:2px 8px;margin-top:3px;display:inline-block}
/* HARI AKTIF TUGAS */
.dchips{display:flex;gap:4px;margin:6px 0}.dchip{flex:1;padding:9px 0;border-radius:12px;border:2px solid var(--line);background:var(--card);font:800 12px inherit;font-family:inherit;color:var(--tl);cursor:pointer}
.dchip.on{background:var(--pri);border-color:var(--pri);color:#fff}
.dpre{display:flex;gap:6px;flex-wrap:wrap}.dpre button{padding:6px 10px;border-radius:12px;border:1.5px dashed var(--pri);background:none;color:var(--pri);font:800 12px inherit;font-family:inherit;cursor:pointer}
/* PENGINGAT DI DALAM APP */
.rem-ic{font-size:60px;line-height:1.1}
.chg{display:flex;gap:10px;align-items:center;padding:8px 10px;border-radius:12px;font-size:14px;margin:4px 0;background:var(--chip)}
.chg .tm{font-weight:900;min-width:44px;font-size:13px}.chg .tt{flex:1;font-weight:700}
.chg.new{background:var(--okbg)}.chg.mod{background:var(--pdbg)}.chg.gone{background:var(--nobg);text-decoration:line-through;opacity:.8}
.chg .tag{font-size:10px;font-weight:900;padding:2px 7px;border-radius:8px;background:var(--card)}
/* PILIH HARI JADWAL */
.daysel{display:flex;align-items:center;gap:10px;margin:4px 0 10px}.daysel label{margin:0;white-space:nowrap}.daysel select{margin:0;flex:1;font-weight:800}
/* STREAK TUGAS */
.sk-row{display:flex;align-items:center;gap:10px;padding:10px 12px;border-radius:16px;background:var(--pdbg);margin:6px 0}
.sk-row .ic{font-size:26px}.sk-row .bd{flex:1;min-width:0;font-weight:800}.sk-row .bd .sub{font-weight:600}
.sk-row .n{font-weight:900;font-size:18px;color:var(--pdfg);white-space:nowrap}
.sk-row.near{background:var(--soft)}.sk-row.near .n{color:var(--pri);font-size:14px}
.sk-bar{height:6px;border-radius:4px;background:var(--line);margin-top:5px;overflow:hidden}.sk-bar i{display:block;height:100%;background:var(--warn);border-radius:4px}
.warnbox{background:var(--nobg);color:var(--nofg);border-radius:16px;padding:12px 14px;font-size:13px;font-weight:700;margin-top:10px;line-height:1.5}
.cheer{text-align:center;font-weight:800;font-size:15px;margin:10px 0;padding:10px;border-radius:16px;background:var(--soft)}
.big-fire{font-size:84px;line-height:1;animation:pl 0.9s ease-in-out infinite}
.wow{font-size:34px;font-weight:900;letter-spacing:1px;background:linear-gradient(90deg,#F6C85F,#E98E7C,#4E9381,#F6C85F);background-size:300% 100%;-webkit-background-clip:text;background-clip:text;color:transparent;animation:wv 2s linear infinite}
@keyframes wv{to{background-position:300% 0}}
canvas.fw{position:fixed;inset:0;width:100%;height:100%;pointer-events:none;z-index:2000}
.rchk.skl{background:var(--pdbg)}.rchk.skl b{color:var(--pdfg)}
.newdot{display:inline-block;width:8px;height:8px;border-radius:50%;background:var(--err);margin-left:4px;vertical-align:middle}
.dayhd{font-size:12px;font-weight:900;color:var(--tl);margin:14px 0 2px;text-transform:uppercase;letter-spacing:.5px}
/* ATURAN BONUS/HUKUMAN */
.rule{display:flex;flex-wrap:wrap;gap:6px;align-items:center;margin:6px 0;padding:6px 6px 6px 10px;border-radius:14px;font-size:13px;font-weight:800}
.rule.bonus{background:var(--okbg);color:var(--okfg)}.rule.penalty{background:var(--nobg);color:var(--nofg)}
.rule input{margin:0;padding:8px 10px;font-size:14px}.rule .rw{flex:1 1 calc(100% - 80px);min-width:0}.rule .mk{padding-left:4px}.rule .ib{margin-left:auto}.rule .rp{width:62px;flex:none}.rule .ib{width:32px;height:32px;flex:none}
.rchk{padding:10px 12px;border-radius:14px;margin:6px 0;font-weight:700}.rchk.bonus{background:var(--okbg)}.rchk.penalty{background:var(--nobg)}
.rchk b{margin-left:auto;white-space:nowrap}.rchk.bonus b{color:var(--okfg)}.rchk.penalty b{color:var(--nofg)}
.rv-total{text-align:center;font-size:15px;font-weight:800;padding:12px;border-radius:16px;background:var(--soft);margin-top:12px}.rv-total b{font-size:26px;color:var(--pri);display:block}
/* KABAR POIN UNTUK ANAK */
.news{display:flex;gap:10px;align-items:flex-start;padding:10px 0;border-bottom:1px dashed var(--line)}.news:last-child{border:none}
.news .ic{font-size:24px;width:30px;text-align:center}.news .bd{flex:1;min-width:0;font-weight:800}.news .bd .sub{font-weight:600}
.news .dl{font-weight:900;font-size:17px;white-space:nowrap}.news .dl.plus{color:var(--ok)}.news .dl.min{color:var(--err)}
.why{display:block;font-size:12px;font-weight:700;margin-top:2px}.why.plus{color:var(--okfg)}.why.min{color:var(--nofg)}
/* PIN: titik-titik tanpa kolom "password", agar tidak dianggap login oleh pengelola sandi Google */
.pin{-webkit-text-security:disc;text-security:disc;letter-spacing:4px}
/* PC / tablet: tampil seperti HP di tengah layar */
/* v2.15: efek, kelinci, saldo, surat, ulang tahun */
textarea{width:100%;padding:14px 16px;border-radius:16px;border:2px solid var(--line);background:var(--card);font-family:inherit;font-size:16px;font-weight:600;color:var(--text);margin:6px 0;outline:none;resize:vertical}
textarea:focus{border-color:var(--pri)}
.fxt{position:fixed;z-index:2001;pointer-events:none;font-weight:900;font-size:22px;color:var(--pri);text-shadow:0 2px 0 var(--card),0 0 10px var(--card);transform:translate(-50%,-50%);animation:fxup 1.3s ease-out forwards;white-space:nowrap}
.fxt.big{font-size:26px;animation:fxbig 2.8s ease-out forwards;white-space:pre-line;text-align:center;width:86vw;max-width:420px;background:var(--card);color:var(--pri);border-radius:24px;padding:18px;box-shadow:0 10px 30px rgba(0,0,0,.2);text-shadow:none}
@keyframes fxup{0%{opacity:0;transform:translate(-50%,-30%) scale(.6)}20%{opacity:1;transform:translate(-50%,-80%) scale(1.15)}100%{opacity:0;transform:translate(-50%,-280%) scale(1)}}
@keyframes fxbig{0%{opacity:0;transform:translate(-50%,-50%) scale(.5)}12%{opacity:1;transform:translate(-50%,-50%) scale(1.08)}20%{transform:translate(-50%,-50%) scale(1)}85%{opacity:1}100%{opacity:0;transform:translate(-50%,-60%)}}
.fly-star{position:fixed;z-index:2001;pointer-events:none;font-size:22px;margin:-11px 0 0 -11px;transition:transform .75s cubic-bezier(.55,-.25,.75,1),opacity .75s}
.bal-bump{animation:bump .5s}@keyframes bump{40%{transform:scale(1.35)}}
#bunny{position:fixed;left:0;top:0;z-index:45;pointer-events:none;will-change:transform;display:none}
#bunny .bb{width:58px;height:58px;pointer-events:auto;cursor:pointer;transform-origin:50% 100%}
#bunny .bb.flip{transform:scaleX(-1)}
#bunny svg{display:block;width:100%;height:100%;overflow:visible;filter:drop-shadow(0 2px 3px rgba(60,80,80,.25))}
#bunny .ears{transform-origin:34px 21px;animation:ear 2.8s ease-in-out infinite}
@keyframes ear{0%,78%,100%{transform:rotate(0)}86%{transform:rotate(-9deg)}93%{transform:rotate(6deg)}}
#bunny .eye{transform-box:fill-box;transform-origin:center;animation:blink 4.2s infinite}
@keyframes blink{0%,93%,100%{transform:scaleY(1)}96%{transform:scaleY(.1)}}
#bunny .say{position:absolute;bottom:62px;left:27px;transform:translateX(-50%);background:var(--card);color:var(--text);border-radius:16px;padding:8px 12px;font-weight:800;font-size:13px;box-shadow:0 4px 14px rgba(0,0,0,.2);width:max-content;max-width:220px;text-align:center;animation:pop .25s}
#bunny .say:after{content:'';position:absolute;bottom:-6px;left:var(--tail,50%);margin-left:-6px;border:6px solid transparent;border-top-color:var(--card);border-bottom:0}
@keyframes pop{from{opacity:0;transform:translateX(-50%) scale(.5)}}
.bday-bar{background:linear-gradient(90deg,#FFD6E0,#FFF1C1,#D6F0FF);color:#7a3b52;border-radius:16px;padding:8px 12px;font-weight:900;font-size:13px;text-align:center;margin:0 0 6px}
#balloons{position:fixed;inset:0;pointer-events:none;z-index:-1;overflow:hidden}
#balloons i{position:absolute;bottom:-70px;font-style:normal;font-size:34px;opacity:.8;animation:rise linear infinite}
@keyframes rise{to{transform:translateY(-120vh) rotate(10deg)}}
.hdr-av{position:relative}.hat{position:absolute;top:-14px;right:-10px;font-size:24px;transform:rotate(18deg)}
.x2{display:inline-block;background:#FFE3EC;color:#B03A62;border-radius:10px;padding:1px 7px;font-size:11px;font-weight:900;margin-left:4px;vertical-align:middle}
.cake{font-size:80px;display:inline-block;animation:wob 1.4s ease-in-out infinite}
.env{font-size:88px;display:inline-block;animation:wob 1.2s ease-in-out infinite}
@keyframes wob{0%,100%{transform:rotate(-7deg)}50%{transform:rotate(7deg) scale(1.07)}}
.letter{background-color:#FFFDF5;color:#4a3f35;border-radius:18px;padding:16px 18px;margin:4px 0 12px;box-shadow:inset 0 0 0 2px #F3E3C3;background-image:repeating-linear-gradient(transparent 0 27px,#F1E6CF 27px 28px);line-height:28px;font-size:16px;font-weight:700;white-space:pre-wrap;word-break:break-word;text-align:left}
.letter .stk{font-size:42px;float:right;margin:0 0 0 8px;line-height:1.2}
.letter .from{display:block;text-align:right;font-style:italic;margin-top:4px}
@media (min-width:640px){
  .screen{max-width:560px;margin:0 auto}
  .bottom-nav{max-width:560px;margin:0 auto}
  .theme-fab{right:calc(50% - 266px)}
  #screen-loading.active{max-width:none}
}
html[data-theme="dark"] .btn-primary,html[data-theme="dark"] .tab.active,html[data-theme="dark"] .nav-item.active{background-color:#3B7E6C;color:#fff}
/* REKAP */
.wk{display:flex;align-items:center;gap:8px;margin:6px 0}.wk b{flex:1;text-align:center}
.stat{display:grid;grid-template-columns:repeat(3,1fr);gap:8px;margin:10px 0}
.stat div{background:var(--soft);border-radius:14px;padding:10px 6px;text-align:center;font-size:12px;color:var(--tl);font-weight:700}
.stat b{display:block;font-size:20px;color:var(--text)}
.days7{display:grid;grid-template-columns:repeat(7,1fr);gap:4px;margin:8px 0}
.days7 div{border-radius:10px;padding:6px 0;text-align:center;font-size:11px;font-weight:700;color:var(--tl);background:var(--chip)}
.days7 div b{display:block;font-size:15px;color:var(--text)}.days7 .on{background:var(--soft)}.days7 .on b{color:var(--pri)}
.mini{display:flex;justify-content:space-between;gap:8px;font-size:13px;padding:4px 0;border-bottom:1px dashed var(--line)}.mini:last-child{border:none}
/* v2.4: HARI INI, TARGET, LENCANA, MISI */
.tl{display:flex;align-items:center;gap:10px;padding:12px;background:var(--card);border-radius:18px;margin:8px 0;box-shadow:0 3px 8px rgba(160,140,170,.1);border-left:6px solid transparent;transition:opacity .3s}
.tl.past>.tl-t,.tl.past .tl-b>b,.tl.past .tl-b>.sub,.tl.past>.badge,.tl.past>.sub{opacity:.5}.tl.past .tl-b>b{text-decoration:line-through;text-decoration-thickness:2px}
/* TUGAS NYEMPIL DI JADWAL */
.tchips{display:flex;flex-wrap:wrap;gap:6px;margin-top:8px}
.tchip{display:inline-flex;align-items:center;gap:5px;padding:4px 6px 4px 9px;border-radius:14px;font-weight:800;font-size:12px;font-family:inherit;line-height:1.2;color:var(--text);background:var(--card);border:1.5px dashed var(--pri);cursor:pointer;max-width:100%}
.tchip .nm{text-align:left}
.tchip .pt{color:var(--pri);font-weight:900}.tchip .tm{color:var(--tl);font-weight:700;font-size:11px}
.tchip .ck{width:20px;height:20px;border-radius:50%;border:2px solid var(--pri);display:inline-flex;align-items:center;justify-content:center;font-size:11px;flex-shrink:0}
.tchip.pend{border:1.5px solid transparent;background:var(--pdbg);color:var(--pdfg);cursor:default}.tchip.pend .ck{border:none}
.tchip.done{border:1.5px solid transparent;background:var(--okbg);color:var(--okfg);cursor:default}.tchip.done .ck{border:none;background:var(--ok);color:#fff}
.tstrip{display:flex;align-items:center;gap:8px;margin:2px 0 2px 22px;padding:6px 8px 6px 12px;border-left:3px dashed var(--pri);border-radius:0 14px 14px 0;font-size:13px}
.tstrip .tm{min-width:38px;font-weight:800;font-size:12px;color:var(--tl)}.tstrip .ic{font-size:18px}
.tstrip .nm{flex:1;min-width:0;font-weight:800}.tstrip .pt{color:var(--pri);font-weight:900;font-size:12px}
.tstrip .ck{width:30px;height:30px;border-radius:50%;border:2px solid var(--pri);background:var(--card);color:var(--pri);font-size:15px;font-weight:900;display:flex;align-items:center;justify-content:center;cursor:pointer;flex-shrink:0}
.tstrip.pend{background:var(--pdbg)}.tstrip.pend .ck{border:none;background:none;cursor:default}
.tstrip.done{opacity:.6}.tstrip.done .ck{border:none;background:var(--ok);color:#fff;cursor:default}
.st tr.trow td{background:var(--soft);color:var(--tl);font-size:12px;padding:5px 6px}.st tr.trow b{color:var(--text);font-weight:800}
.tl.now{border-left-color:var(--pri);background:var(--soft);box-shadow:0 4px 14px rgba(78,147,129,.25)}
.tl-t{min-width:50px;text-align:center;font-weight:900;font-size:14px;color:var(--text)}.tl-t span{font-weight:700;font-size:11px;color:var(--tl)}
.tl-b{flex:1;min-width:0;font-size:15px}
.task-card .tl-t{min-width:44px}
.nowbox{background:linear-gradient(135deg,var(--bal1),var(--bal2));color:#fff;border-radius:22px;padding:14px 16px;margin:8px 0}
.nowbox .sub{color:rgba(255,255,255,.85)}.nowbox b{font-size:18px}
.pulse{animation:pl 1.6s ease-in-out infinite}@keyframes pl{50%{transform:scale(1.15)}}
.prog{height:14px;background:var(--chip);border-radius:10px;overflow:hidden}.prog>i{display:block;height:100%;border-radius:10px;background:linear-gradient(90deg,var(--bal1),var(--bal2));transition:width .5s}
.chip{display:inline-block;background:var(--chip);border-radius:12px;padding:4px 10px;font-size:12px;font-weight:800}
.streak{display:inline-block;background:var(--pdbg);color:var(--pdfg);border-radius:12px;padding:2px 8px;font-size:12px;font-weight:900}
.badge-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:8px}
.bdg{background:var(--card);border-radius:18px;padding:10px 6px;text-align:center;box-shadow:0 3px 8px rgba(160,140,170,.1)}
.bdg div{font-size:36px}.bdg b{display:block;font-size:12px}.bdg span{font-size:10px;color:var(--tl);display:block;line-height:1.2}
.bdg.off div{filter:grayscale(1);opacity:.35}.bdg.off b{color:var(--tl)}
.goal-on{outline:3px solid var(--pri)}
</style>
</head>
<body>

<div id="screen-loading" class="screen active"><img class="hero-icon" src="favicon.svg" alt="" width="96" height="96" style="border-radius:24px"><p class="sub">Menyiapkan petualangan...</p></div>

<div id="screen-onboarding" class="screen">
  <div class="hero"><img class="hero-icon" src="favicon.svg" alt="" width="110" height="110" style="border-radius:28px;box-shadow:0 8px 20px rgba(61,124,107,.25)"><h1>Petualangan Malika dan Keandra</h1><p class="sub">Jadwal harian, tugas, poin, dan hadiah</p></div>
  <button class="btn btn-primary" data-action="go-create">🏠 Buat Keluarga Baru</button>
  <button class="btn btn-secondary" data-action="go-join">🔗 Gabung Keluarga</button>
</div>

<div id="screen-create" class="screen">
  <h2>🏠 Buat Keluarga Baru</h2>
  <form id="form-create" autocomplete="off">
    <label>Nama Keluarga</label><input id="c-fam" autocomplete="off" required maxlength="40" placeholder="Keluarga Ceria">
    <label>Nama Kamu</label><input id="c-name" autocomplete="off" required maxlength="20" placeholder="Ayah / Ibu">
    <label>PIN Orang Tua (4-6 angka)</label><input id="c-pin" type="text" class="pin" autocomplete="off" autocorrect="off" autocapitalize="off" spellcheck="false" data-lpignore="true" data-1p-ignore inputmode="numeric" pattern="[0-9]{4,6}" required maxlength="6">
    <label>Ulangi PIN</label><input id="c-pin2" type="text" class="pin" autocomplete="off" autocorrect="off" autocapitalize="off" spellcheck="false" data-lpignore="true" data-1p-ignore inputmode="numeric" pattern="[0-9]{4,6}" required maxlength="6">
    <button type="submit" class="btn btn-primary" style="margin-top:16px">Buat Keluarga</button>
    <button type="button" class="btn btn-ghost" data-action="back">Kembali</button>
  </form>
</div>

<div id="screen-join" class="screen">
  <h2>🔗 Gabung Keluarga</h2>
  <p class="sub">Minta ID keluarga dari orang tua. Anak tidak perlu PIN.</p>
  <form id="form-join" autocomplete="off">
    <label>ID Keluarga</label><input id="j-fid" required maxlength="20" placeholder="FAM-XXXXXXXX" style="text-transform:uppercase">
    <button type="submit" class="btn btn-primary" style="margin-top:16px">Lanjut</button>
    <button type="button" class="btn btn-ghost" data-action="back">Kembali</button>
  </form>
</div>

<div id="screen-landing" class="screen">
  <button class="ib sf theme-fab" data-action="toggle-theme" title="Ganti tema">🌙</button>
  <div class="hero"><img class="hero-icon" src="favicon.svg" alt="" width="110" height="110" style="border-radius:28px;box-shadow:0 8px 20px rgba(61,124,107,.25)"><h1>Petualangan Malika dan Keandra</h1><p class="sub" id="land-fam"></p><p class="sub" style="font-size:11px;opacity:.7">v2.15</p></div>
  <h2 style="text-align:center;margin:8px 0 16px">Kamu siapa hari ini?</h2>
  <button class="btn btn-primary" style="padding:24px" data-action="land-parent">👨‍👩‍👧 Aku Orang Tua</button>
  <button class="btn btn-secondary" style="padding:24px" data-action="land-child">🧒 Aku Anak</button>
  <button class="btn btn-ghost" style="margin-top:28px;font-size:14px" data-action="reset-device">Ganti keluarga / keluar dari HP ini</button>
</div>

<div id="screen-pick-child" class="screen"><h2>Pilih Profilmu</h2><p class="sub">Ketuk namamu.</p><div id="pick-list"></div><button class="btn btn-ghost" data-action="go-landing">Kembali</button></div>

<div id="screen-child" class="screen">
  <div id="child-header"></div><div id="child-body"></div>
  <nav class="bottom-nav" id="child-nav">
    <button class="nav-item" data-action="child-tab" data-tab="today"><span class="nav-icon">📅</span>Hari Ini</button>
    <button class="nav-item" data-action="child-tab" data-tab="week"><span class="nav-icon">🗓️</span>Jadwal</button>
    <button class="nav-item" data-action="child-tab" data-tab="tasks"><span class="nav-icon">✅</span>Tugas</button>
    <button class="nav-item" data-action="child-tab" data-tab="rewards"><span class="nav-icon">🎁</span>Hadiah</button>
    <button class="nav-item" data-action="child-tab" data-tab="points"><span class="nav-icon">⭐</span>Poin</button>
    <button class="nav-item" data-action="child-tab" data-tab="news"><span class="nav-icon">📬</span>Kabar</button>
  </nav>
</div>

<div id="screen-parent" class="screen">
  <div id="parent-header"></div><div id="parent-body"></div>
  <nav class="bottom-nav" id="parent-nav">
    <button class="nav-item" data-action="parent-tab" data-tab="approval"><span class="nav-icon">✅</span>Setujui</button>
    <button class="nav-item" data-action="parent-tab" data-tab="schedule"><span class="nav-icon">🗓️</span>Jadwal</button>
    <button class="nav-item" data-action="parent-tab" data-tab="tasks"><span class="nav-icon">📝</span>Tugas</button>
    <button class="nav-item" data-action="parent-tab" data-tab="rewards"><span class="nav-icon">🎁</span>Hadiah</button>
    <button class="nav-item" data-action="parent-tab" data-tab="children"><span class="nav-icon">🧒</span>Anak</button>
    <button class="nav-item" data-action="parent-tab" data-tab="recap"><span class="nav-icon">📊</span>Rekap</button>
    <button class="nav-item" data-action="parent-tab" data-tab="more"><span class="nav-icon">⚙️</span>Lain</button>
  </nav>
</div>

<div id="toast" class="toast"></div>
<div id="modal-root" class="modal-root" data-action="close-modal-bg"><div class="modal-content" id="modal-content"></div></div>

<script type="module">
/* ===== PWA: bisa di-install ===== */
if('serviceWorker' in navigator)addEventListener('load',()=>navigator.serviceWorker.register('sw.js').catch(e=>console.warn('SW',e)));
let installEvt=null;
addEventListener('beforeinstallprompt',e=>{e.preventDefault();installEvt=e;if(typeof rerender==='function')rerender();});
addEventListener('appinstalled',()=>{installEvt=null;});
const firebaseConfig = {
  apiKey: "AIzaSyAWVFJtJ_k5Ov-Awdg3vUNZAWRUYrB8Jow",
  authDomain: "my-task-and-schedule.firebaseapp.com",
  projectId: "my-task-and-schedule",
  storageBucket: "my-task-and-schedule.firebasestorage.app",
  messagingSenderId: "84616585057",
  appId: "1:84616585057:web:b44acc0904767752966f20",
  measurementId: "G-9Z77FSZKQR"
};
import { initializeApp } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-app.js";
import { getAuth, signInAnonymously, onAuthStateChanged } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-auth.js";
import { getFirestore, initializeFirestore, persistentLocalCache, persistentMultipleTabManager,
  doc, getDoc, setDoc, updateDoc, deleteDoc, collection, onSnapshot, serverTimestamp, writeBatch, increment, getDocs
} from "https://www.gstatic.com/firebasejs/10.12.2/firebase-firestore.js";

const app = initializeApp(firebaseConfig);
const auth = getAuth(app);
let db;
try { db = initializeFirestore(app, { localCache: persistentLocalCache({ tabManager: persistentMultipleTabManager() }) }); }
catch (e) { db = getFirestore(app); }

const DK=['sun','mon','tue','wed','thu','fri','sat'], MON=['mon','tue','wed','thu','fri','sat','sun'];
const DN={sun:'Minggu',mon:'Senin',tue:'Selasa',wed:'Rabu',thu:'Kamis',fri:'Jumat',sat:'Sabtu'};
const ANIMALS=['🐶','🐱','🐰','🐼','🦊','🐨','🐯','🦁','🐸','🐷','🐵','🐔','🐧','🦄','🐻','🐮'];
const COLORS=['#FF9AA2','#A2D2FF','#B5EAD7','#FFDAC1','#C7CEEA','#FFB7B2','#E2F0CB','#FFC8DD'];
const TICONS=['🛏️','💧','🦷','🧸','🧹','🍽️','👕','🚿','📚','🌱','🐶','🗑️','🧺','🍎','⭐','🎨'];
const MICONS=['🏕️','🏖️','🍕','🎡','🎬','🏊','🦁','🍦','🎳','🚂','🍜','🎉','⛺','🎢','🧺','🎠'];
const RICONS=['🎁','🎮','🎬','🍦','🌳','🍕','📱','🎨','⚽','🎪','🍫','🧁','🚲','🎯','🎈','🏊'];

const state={uid:null,familyId:null,role:null,childId:null,family:null,children:[],tasks:[],rewards:[],schedules:{},overrides:{},completions:[],redemptions:[],ledger:[],devices:[],unsubs:[],childTab:'today',parentTab:'approval',recapWeek:0,ed:{childId:null,day:'mon',mode:'perm'},pending:null};

const $=s=>document.querySelector(s), $$=s=>[...document.querySelectorAll(s)];
const esc=s=>String(s??'').replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const fmt=d=>`${d.getFullYear()}-${String(d.getMonth()+1).padStart(2,'0')}-${String(d.getDate()).padStart(2,'0')}`;
const nf=n=>Number(n||0).toLocaleString('id-ID');
const todayStr=()=>fmt(new Date()), todayKey=()=>DK[new Date().getDay()];
// tanggal hari tertentu pada minggu ini (Senin-Minggu)
const weekDate=dk=>{const n=new Date();const dow=(n.getDay()+6)%7;return fmt(new Date(n.getFullYear(),n.getMonth(),n.getDate()-dow+MON.indexOf(dk)));};
const uid=()=>Math.random().toString(36).slice(2,9)+Date.now().toString(36).slice(-4);
const genFid=()=>{const c='ABCDEFGHJKLMNPQRSTUVWXYZ23456789';let o='FAM-';for(let i=0;i<8;i++)o+=c[Math.floor(Math.random()*c.length)];return o;};
async function hashPin(p){const b=await crypto.subtle.digest('SHA-256',new TextEncoder().encode('petualangan-hewan-v1:'+p));return [...new Uint8Array(b)].map(x=>x.toString(16).padStart(2,'0')).join('');}
let tt;
function toast(m,t=''){const e=$('#toast');e.textContent=m;e.className='toast show '+t;clearTimeout(tt);tt=setTimeout(()=>e.classList.remove('show'),2800);}
function showScreen(id){$$('.screen').forEach(s=>s.classList.remove('active'));$('#'+id)?.classList.add('active');window.scrollTo(0,0);}
const openModal=(h,o)=>{$('#modal-content').innerHTML=h;$('#modal-root').classList.toggle('center',!!o?.center);$('#modal-root').classList.add('active');};
let popQ=[]; // antrean pop-up anak (kembang api → kabar → streak harian)
const closeModal=()=>{$('#modal-root').classList.remove('active');if(exitAsk){exitAsk=false;armBack();}if(popQ.length)setTimeout(nextPop,280);};
function nextPop(){if(state.role==='parent'){popQ=[];return;}if($('#modal-root').classList.contains('active'))return;const f=popQ.shift();if(f)f();}
/* ===== TOMBOL KEMBALI (back) ===== */
let exitAsk=false;
const modalOpen=()=>$('#modal-root').classList.contains('active');
function armBack(){if(history.state?.pmk!=='guard')history.pushState({pmk:'guard'},'');}
function initBack(){
  if(history.state?.pmk==='guard')return;           // sudah terpasang (mis. setelah refresh)
  if(history.state?.pmk!=='base')history.replaceState({pmk:'base'},'');
  history.pushState({pmk:'guard'},'');
}
function askExit(){
  exitAsk=true;
  $('#modal-content').innerHTML=`<div style="text-align:center"><img src="favicon.svg" alt="" width="64" height="64" style="border-radius:16px"><h3>Yakin mau keluar?</h3><p class="sub">Tekan tombol <b>kembali</b> sekali lagi untuk keluar dari aplikasi.</p></div>
  <button class="btn btn-primary" style="margin-top:16px" data-action="close-modal">👍 Tetap di sini</button>
  <button class="btn btn-ghost" data-action="exit-app">Keluar</button>`;
  $('#modal-root').classList.remove('center');$('#modal-root').classList.add('active');
}
addEventListener('popstate',()=>{
  if(exitAsk){exitAsk=false;$('#modal-root').classList.remove('active');history.back();return;} // tekan kembali lagi = keluar
  const scr=$('.screen.active')?.id;
  if(modalOpen()){closeModal();armBack();return;}
  if(scr==='screen-create'||scr==='screen-join'){showScreen('screen-onboarding');armBack();return;}
  if(scr==='screen-pick-child'){goLanding();armBack();return;}
  askExit();
});
initBack();
const getPairing=()=>{try{return JSON.parse(localStorage.getItem('animalRoutinePairing')||'null');}catch{return null;}};
const savePairing=p=>localStorage.setItem('animalRoutinePairing',JSON.stringify(p));
const fcol=n=>collection(db,'families',state.familyId,n);
const fdoc=(n,id)=>doc(db,'families',state.familyId,n,id);
/* ===== TEMA (terang / gelap / ikuti HP) ===== */
const darkMQ=matchMedia('(prefers-color-scheme: dark)');
const getTheme=()=>{try{return localStorage.getItem('pmkTheme')||'auto';}catch{return 'auto';}};
const isDark=()=>document.documentElement.dataset.theme==='dark';
function applyTheme(){
  const t=getTheme(),dark=t==='dark'||(t==='auto'&&darkMQ.matches);
  document.documentElement.dataset.theme=dark?'dark':'light';
  document.querySelector('meta[name="theme-color"]').content=dark?'#121A1C':'#EEF4F1';
  $$('[data-action="toggle-theme"]').forEach(b=>b.textContent=dark?'☀️':'🌙');
}
function setTheme(t){try{localStorage.setItem('pmkTheme',t);}catch{}applyTheme();rerender();}
const themeBtn=()=>`<button class="ib sf" data-action="toggle-theme" title="Ganti tema">${isDark()?'☀️':'🌙'}</button>`;
darkMQ.addEventListener?.('change',applyTheme);
applyTheme();
/* ===== MINGGUAN ===== */
// awal minggu (Senin 00:00) dengan geseran off minggu (0 = minggu ini, -1 = minggu lalu)
function weekRange(off=0){
  const n=new Date(),dow=(n.getDay()+6)%7,mon=new Date(n.getFullYear(),n.getMonth(),n.getDate()-dow+7*off),nxt=new Date(mon.getFullYear(),mon.getMonth(),mon.getDate()+7),sun=new Date(nxt-864e5);
  const f=d=>d.toLocaleDateString('id-ID',{day:'numeric',month:'short'});
  return {mon,start:fmt(mon),end:fmt(sun),s0:mon.getTime()/1000,s1:nxt.getTime()/1000,label:`${f(mon)} – ${f(sun)}`,days:MON.map((dk,i)=>fmt(new Date(mon.getFullYear(),mon.getMonth(),mon.getDate()+i)))};
}
function weekStats(cid,w){
  const led=state.ledger.filter(x=>x.childId===cid&&(x.createdAt?.seconds??Date.now()/1000)>=w.s0&&(x.createdAt?.seconds??Date.now()/1000)<w.s1);
  const sum=t=>led.filter(x=>x.type===t).reduce((a,x)=>a+(x.delta||0),0);
  const comps=state.completions.filter(x=>x.childId===cid&&x.date>=w.start&&x.date<=w.end);
  const ap=comps.filter(x=>x.status==='approved');
  const top={};ap.forEach(x=>top[x.taskName]=(top[x.taskName]||0)+1);
  return {earn:sum('earn'),bonus:sum('bonus'),penalty:sum('penalty'),redeem:sum('redeem'),net:led.reduce((a,x)=>a+(x.delta||0),0),
    approved:ap.length,pending:comps.filter(x=>x.status==='pending').length,rejected:comps.filter(x=>x.status==='rejected').length,
    perDay:w.days.map(d=>ap.filter(x=>x.date===d).length),top:Object.entries(top).sort((a,b)=>b[1]-a[1]).slice(0,3),
    rewards:led.filter(x=>x.type==='redeem').map(x=>x.note),manual:led.filter(x=>x.type==='bonus'||x.type==='penalty')};
}
const LICON={earn:'✅',redeem:'🎁',bonus:'🎉',penalty:'⚠️'};
const POINT_RP=500; // nilai tukar: 1 poin = Rp500
const rp=n=>'Rp'+((n||0)*POINT_RP).toLocaleString('id-ID');
const rpBox=(bal,who)=>`<div class="rpbox"><div class="ic">💰</div><div><b>1 poin = Rp${POINT_RP.toLocaleString('id-ID')}</b><div class="sub">${bal!=null?`${who||'Poinmu'} ⭐ ${nf(bal)} senilai <b>${rp(bal)}</b>. `:''}Nilai setiap hadiah dihitung dari poinnya.</div></div></div>`;
/* ===== v2.4: WAKTU, STREAK, LENCANA, TARGET, MISI ===== */
const toMin=s=>{if(!/^\d{1,2}:\d{2}$/.test(s||''))return null;const [h,m]=s.split(':').map(Number);return h*60+m;};
const nowMin=()=>{const n=new Date();return n.getHours()*60+n.getMinutes();};
const durTxt=m=>m<60?`${m} menit`:`${Math.floor(m/60)} jam${m%60?` ${m%60} menit`:''}`;
const addDays=(s,k)=>{const [y,m,d]=s.split('-').map(Number);return fmt(new Date(y,m-1,d+k));};
const tsec=x=>x.createdAt?.seconds??Date.now()/1000;
// streak: hari berturut-turut dengan minimal 1 tugas disetujui. Jika hari ini belum ada, hitung dari kemarin (streak belum putus).
/* Hari Bebas Streak: tanggal yang dilewati saat menghitung streak (mis. app mati, anak sakit). Disimpan di dokumen keluarga: streakSkip */
const skipDay=d=>(state.family?.streakSkip||[]).includes(d);
function prevSkip(d){let k=addDays(d,-1);for(let i=0;i<60&&skipDay(k);i++)k=addDays(k,-1);return k;}
function streakOf(ds){const t=todayStr();let d=ds.has(t)?t:prevSkip(t),n=0;while(ds.has(d)){n++;d=prevSkip(d);}return n;}
function bestStreak(ds){let b=0,c=0,prev=null;[...ds].sort().forEach(d=>{c=prev&&addDays(prev,1)===d?c+1:1;b=Math.max(b,c);prev=d;});return b;}
const apDates=(cid,tid)=>new Set(state.completions.filter(x=>x.childId===cid&&x.status==='approved'&&(!tid||x.taskId===tid)).map(x=>x.date));
/* ===== STREAK TUGAS =====
   Satuan streak: HARIAN (tiap hari aktif tugas) atau MINGGUAN (tiap minggu Sen–Min; semua hari aktif minggu itu harus selesai).
   Satu satuan dihitung bila disetujui TANPA pengurangan nilai. Putus bila terlewat (kecuali punya 🛡️ perisai) atau kena pengurangan.
   Hari libur tugas & Hari Bebas Streak (khusus orang tua) dilewati. */
const STREAK_MIN=5,STREAK_MIN_W=7;   // bonus mulai hari ke-5 (harian) / minggu ke-7 (mingguan)
const BONUS_D=1,BONUS_W=5;           // bonus per hari / per minggu
const SHIELD_EVERY=7,SHIELD_MAX=2;   // 🛡️ 1 perisai tiap kelipatan 7 streak, maksimal disimpan 2
const hasCut=x=>(x.adj||[]).some(a=>a.delta<0);
const apprOf=(cid,tid)=>state.completions.filter(x=>x.childId===cid&&x.taskId===tid&&x.status==='approved');
function badDates(cid,tid){return new Set(apprOf(cid,tid).filter(hasCut).map(x=>x.date));}
function cleanDates(cid,tid){const xs=apprOf(cid,tid),bad=badDates(cid,tid);return new Set(xs.map(x=>x.date).filter(d=>!bad.has(d)));}
const isWeekly=t=>t?.streakMode?t.streakMode==='weekly':(t?.days?.length>0&&t.days.length<=2); // default: tugas ≤2 hari/minggu = mingguan
const mondayOf=d=>{const [y,m,dd]=d.split('-').map(Number);return addDays(d,-((new Date(y,m-1,dd).getDay()+6)%7));};
const unitOf=(t,d)=>isWeekly(t)?mondayOf(d):d;
function unitDays(t,u){const r=[],n=isWeekly(t)?7:1;for(let i=0;i<n;i++){const d=addDays(u,i);if(taskOn(t,dkOf(d))&&!skipDay(d))r.push(d);}return r;}
const sUnit=t=>isWeekly(t)?'minggu':'hari';
const sMin=t=>isWeekly(t)?STREAK_MIN_W:STREAK_MIN;
const sPts=t=>isWeekly(t)?BONUS_W:BONUS_D;
// simulasi streak dari awal riwayat sampai sebelum satuan stopU (eksklusif)
function simStreak(t,ds,bad,stopU){
  let n=0,sh=0;const used=[];const all=[...ds,...bad].sort();
  if(!t||!all.length)return {n,s:sh,used};
  const step=isWeekly(t)?7:1;
  for(let u=unitOf(t,all[0]),i=0;u<stopU&&i<4000;u=addDays(u,step),i++){
    const days=unitDays(t,u);if(!days.length)continue;
    if(days.some(d=>bad.has(d))){n=0;continue;}                       // kena pengurangan: putus (perisai tidak menolong)
    if(days.every(d=>ds.has(d))){n++;if(n%SHIELD_EVERY===0)sh=Math.min(SHIELD_MAX,sh+1);continue;}
    if(n>0&&sh>0){sh--;used.push(u);}else n=0;                         // terlewat: pakai perisai bila ada
  }
  return {n,s:sh,used};
}
function streakState(cid,tid){
  const t=state.tasks.find(k=>k.id===tid);if(!t)return {n:0,s:0,used:[],weekly:false,curDone:false};
  const ds=cleanDates(cid,tid),bad=badDates(cid,tid),cu=unitOf(t,todayStr()),r=simStreak(t,ds,bad,cu),days=unitDays(t,cu);
  const curBad=days.some(d=>bad.has(d)),curDone=!curBad&&days.length>0&&days.every(d=>ds.has(d));
  if(curBad)r.n=0;else if(curDone){r.n++;if(r.n%SHIELD_EVERY===0)r.s=Math.min(SHIELD_MAX,r.s+1);}
  return {...r,weekly:isWeekly(t),curDone};
}
const taskStreak=(cid,tid)=>streakState(cid,tid).n;
function streakBefore(cid,tid,d){const t=state.tasks.find(k=>k.id===tid);return simStreak(t,cleanDates(cid,tid),badDates(cid,tid),unitOf(t,d)).n;}
// apakah pengajuan x berhak bonus streak (dihitung saat verifikasi orang tua). extra: tanggal yang ikut disetujui dalam proses yang sama
function streakBonusFor(x,extra){
  const t=state.tasks.find(k=>k.id===x.taskId);if(!t)return {ok:false,prev:0,n:0};
  const ds=cleanDates(x.childId,x.taskId),bad=badDates(x.childId,x.taskId);
  extra?.forEach(k=>{const [c,tid,d]=k.split('|');if(c===x.childId&&tid===x.taskId)ds.add(d);});
  const u=unitOf(t,x.date),prev=simStreak(t,ds,bad,u).n,n=prev+1,days=unitDays(t,u);
  const b={prev,n,weekly:isWeekly(t),min:sMin(t),pts:sPts(t),unit:sUnit(t)};
  if(!days.includes(x.date)||days.some(d=>bad.has(d)))return {...b,ok:false};
  if(!days.every(d=>d===x.date||ds.has(d)))return {...b,ok:false,partial:true};   // minggu belum lengkap
  if(apprOf(x.childId,x.taskId).some(k=>days.includes(k.date)&&(k.adj||[]).some(a=>a.streak)))return {...b,ok:false,given:true};
  return {...b,ok:n>=b.min};
}
const streakAdj=sb=>({label:`Streak ${sb.n} ${sb.unit} berturut-turut`,delta:sb.pts,streak:sb.n,...(sb.weekly?{weekly:true}:{})});
function childStats(cid){
  const ds=apDates(cid),led=state.ledger.filter(x=>x.childId===cid);
  return {tasks:state.completions.filter(x=>x.childId===cid&&x.status==='approved').length,streak:streakOf(ds),best:bestStreak(ds),
    earned:led.filter(x=>x.type==='earn'||x.type==='bonus').reduce((a,x)=>a+(x.delta||0),0),
    redeems:led.filter(x=>x.type==='redeem').length,
    missions:(state.family?.missionHistory||[]).filter(m=>(m.contrib?.[cid]||0)>0).length};
}
const BADGES=[
  ['🐣','Anak Ayam','Tugas pertama disetujui',s=>s.tasks>=1],
  ['🐰','Kelinci Rajin','10 tugas selesai',s=>s.tasks>=10],
  ['🦊','Rubah Cerdik','50 tugas selesai',s=>s.tasks>=50],
  ['🐼','Panda Hebat','100 tugas selesai',s=>s.tasks>=100],
  ['🦁','Raja Hutan','250 tugas selesai',s=>s.tasks>=250],
  ['🐢','Kura-kura Tekun','Rajin 3 hari berturut-turut',s=>s.best>=3],
  ['🐝','Lebah Disiplin','Rajin 7 hari berturut-turut',s=>s.best>=7],
  ['🦅','Elang Juara','Rajin 14 hari berturut-turut',s=>s.best>=14],
  ['🐘','Gajah Setia','Rajin 30 hari berturut-turut',s=>s.best>=30],
  ['🐿️','Tupai Penabung','Kumpulkan 100 poin',s=>s.earned>=100],
  ['🦉','Burung Hantu Bijak','Kumpulkan 500 poin',s=>s.earned>=500],
  ['🐳','Paus Raksasa','Kumpulkan 1.000 poin',s=>s.earned>=1000],
  ['🐧','Penguin Gembira','Tukar hadiah pertama',s=>s.redeems>=1],
  ['🐜','Semut Kompak','Ikut menyelesaikan misi keluarga',s=>s.missions>=1],
];
const myBadges=s=>BADGES.filter(b=>b[3](s));
// beri tahu anak bila ada lencana baru (disimpan per HP)
let badgeT=null;
function checkNewBadges(c,s){
  if(!state.completions.length&&!state.ledger.length)return;
  clearTimeout(badgeT);badgeT=setTimeout(()=>{ // tunggu data selesai dimuat
    const k='pmkBadges_'+c.id;let seen;try{seen=JSON.parse(localStorage.getItem(k)||'null');}catch{seen=null;}
    const got=myBadges(childStats(c.id)).map(b=>b[0]);
    if(seen===null){try{localStorage.setItem(k,JSON.stringify(got));}catch{}return;} // pertama kali: jangan banjiri notifikasi
    const nw=BADGES.filter(b=>got.includes(b[0])&&!seen.includes(b[0]));
    if(nw.length){toast(`🏅 Lencana baru: ${nw[0][0]} ${nw[0][1]}${nw.length>1?` (+${nw.length-1} lagi)`:''}!`,'success');try{localStorage.setItem(k,JSON.stringify(got));}catch{}}
  },1500);
}
// rata-rata poin masuk per hari (7 hari terakhir)
function avgDaily(cid){const s0=Date.now()/1000-7*86400;return state.ledger.filter(x=>x.childId===cid&&(x.type==='earn'||x.type==='bonus')&&tsec(x)>=s0).reduce((a,x)=>a+(x.delta||0),0)/7;}
const goalOf=c=>state.rewards.find(r=>r.id===c?.goalRewardId&&r.active!==false);
function goalCard(c,forChild){
  const r=goalOf(c);
  if(!r)return forChild?`<div class="card t-mint"><b>🎯 Target Tabungan</b><p class="sub">Belum ada target. Buka tab 🎁 Hadiah, lalu ketuk <b>🎯 Jadikan target</b> pada hadiah impianmu.</p></div>`:'';
  const bal=c.balance||0,pct=Math.min(100,Math.floor(bal/r.cost*100)),left=Math.max(0,r.cost-bal),avg=avgDaily(c.id);
  const est=left&&avg>0?` • kira-kira ${Math.ceil(left/avg)} hari lagi`:'';
  return `<div class="card t-mint"><div style="display:flex;align-items:center;gap:12px"><div style="font-size:44px">${r.icon||'🎁'}</div><div style="flex:1"><div class="sub" style="font-weight:800">🎯 Target ${forChild?'Tabunganku':'Tabungan'}</div><b style="font-size:16px">${esc(r.name)}</b></div><b style="font-size:18px;color:var(--pri)">${pct}%</b></div>
  <div class="prog" style="margin:10px 0 6px"><i style="width:${pct}%"></i></div>
  <div class="sub" style="font-weight:700">⭐ ${nf(Math.min(bal,r.cost))} / ${nf(r.cost)} ${left?`— kurang ${nf(left)}${est}`:'— 🎉 Poin sudah cukup!'}</div>
  ${forChild&&!left?`<button class="btn btn-primary btn-sm" style="margin-top:8px" data-action="redeem-reward" data-id="${r.id}">🎁 Tukar sekarang</button>`:''}</div>`;
}
async function setGoal(cid,rid){
  try{await updateDoc(fdoc('children',cid),{goalRewardId:rid||null});}
  catch(e){console.error(e);throw new Error('Belum bisa dari HP ini. Minta Ayah/Ibu memasang target lewat tab Anak ✎.');}
  toast(rid?'🎯 Target dipasang!':'Target dilepas','success');
}
// misi keluarga: semua poin masuk (tugas + bonus) semua anak sejak misi dimulai. Saldo anak TIDAK berkurang.
function missionProg(m){
  const contrib={};let total=0;
  state.ledger.filter(x=>(x.type==='earn'||x.type==='bonus')&&tsec(x)>=(m.start||0)).forEach(x=>{contrib[x.childId]=(contrib[x.childId]||0)+(x.delta||0);total+=x.delta||0;});
  return {total,contrib,pct:Math.min(100,Math.floor(total/(m.target||1)*100)),done:total>=(m.target||1)};
}
function missionCard(parent){
  const m=state.family?.mission,hist=state.family?.missionHistory||[];
  if(!m)return parent?`<div class="card t-yellow"><b>🤝 Misi Keluarga</b><p class="sub">Target poin bersama untuk semua anak, misalnya "Piknik ke pantai". Poin yang didapat anak ikut mengisi misi tanpa mengurangi saldo mereka.${hist.length?` Misi selesai: ${hist.length}.`:''}</p><button class="btn btn-primary btn-sm" style="margin-top:8px" data-action="mission-edit">➕ Buat Misi</button></div>`:'';
  const p=missionProg(m);
  return `<div class="card t-yellow"><div style="display:flex;align-items:center;gap:12px"><div style="font-size:44px" class="${p.done?'pulse':''}">${m.icon||'🏕️'}</div><div style="flex:1"><div class="sub" style="font-weight:800">🤝 Misi Keluarga</div><b style="font-size:16px">${esc(m.name)}</b></div><b style="font-size:18px;color:var(--pri)">${p.pct}%</b></div>
  <div class="prog" style="margin:10px 0 6px"><i style="width:${p.pct}%"></i></div>
  <div class="sub" style="font-weight:700">⭐ ${nf(p.total)} / ${nf(m.target)} ${p.done?'— 🎉 Misi berhasil!':`— kurang ${nf(m.target-p.total)}`}</div>
  <div style="display:flex;gap:6px;flex-wrap:wrap;margin-top:8px">${state.children.map(c=>`<span class="chip">${c.avatar||'🐶'} ${esc(c.name)} +${nf(p.contrib[c.id]||0)}</span>`).join('')}</div>
  ${parent?`<div style="display:flex;gap:6px;flex-wrap:wrap;margin-top:10px">${p.done?`<button class="btn btn-primary btn-sm" data-action="mission-finish">🎉 Tandai Selesai</button>`:''}<button class="btn btn-ghost btn-sm" data-action="mission-edit">✎ Ubah</button><button class="btn btn-ghost btn-sm" data-action="mission-cancel">Batalkan</button></div>`
  :`<p class="sub" style="margin-top:8px">${p.done?'Hore! Tunggu Ayah/Ibu mewujudkannya 🎉':'Setiap poin yang kalian dapat ikut mengisi misi ini. Poinmu tidak berkurang!'}</p>`}</div>`;
}
function missionModal(){
  const m=state.family?.mission;
  openModal(`<h3>${m?'Ubah':'Buat'} Misi Keluarga</h3><form id="form-mission" autocomplete="off">
  <label>Nama Misi</label><input name="name" required maxlength="50" value="${esc(m?.name||'')}" placeholder="Piknik ke pantai">
  <label>Ikon</label>${grid(MICONS,m?.icon||MICONS[0],'icon')}
  <label>Target poin bersama</label><input name="target" type="number" min="1" max="999999" required inputmode="numeric" value="${m?.target??200}">
  <p class="sub">${m?'Poin dihitung sejak misi ini dibuat.':'Poin dihitung mulai sekarang.'} Saldo anak tidak berkurang.</p>
  <button type="submit" class="btn btn-primary" style="margin-top:16px">Simpan</button><button type="button" class="btn btn-ghost" data-action="close-modal">Batal</button></form>`);
}
async function finishMission(){
  const m=state.family?.mission;if(!m)return;
  const p=missionProg(m);
  if(!confirm(`Tandai misi "${m.name}" selesai?`))return;
  const hist=[...(state.family?.missionHistory||[]),{name:m.name,icon:m.icon,target:m.target,start:m.start,end:Math.floor(Date.now()/1000),total:p.total,contrib:p.contrib}].slice(-30);
  await updateDoc(doc(db,'families',state.familyId),{mission:null,missionHistory:hist});
  toast('🎉 Misi selesai! Selamat bersenang-senang','success');
}

onAuthStateChanged(auth,async user=>{
  if(!user||state.uid)return;
  state.uid=user.uid;
  const p=getPairing();
  if(!p){showScreen('screen-onboarding');return;}
  state.familyId=p.familyId;state.role=null;state.childId=null;
  try{const d=await getDoc(doc(db,'families',p.familyId,'devices',user.uid));if(!d.exists()){localStorage.removeItem('animalRoutinePairing');showScreen('screen-onboarding');return;}}catch(e){console.warn('offline',e);}
  startListeners();resumeOrLanding();
});
(async()=>{try{await signInAnonymously(auth);}catch(e){console.error(e);showScreen('screen-onboarding');toast('Gagal konek. Cek Firebase (Anonymous Auth) & internet.','error');}})();
/* ===== SESI: lanjut ke halaman terakhir setelah refresh ===== */
const IDLE_MS=5*60*1000; // kembali ke halaman awal bila tidak disentuh selama 5 menit
const SESS='pmkSession';
let lastAct=Date.now(),actSaved=0;
function saveSession(){
  if(!state.role){try{localStorage.removeItem(SESS);}catch{}return;}
  try{localStorage.setItem(SESS,JSON.stringify({fid:state.familyId,role:state.role,childId:state.childId,childTab:state.childTab,parentTab:state.parentTab,ed:state.ed,recapWeek:state.recapWeek,at:lastAct}));}catch{}
}
function loadSession(){
  try{const x=JSON.parse(localStorage.getItem(SESS)||'null');if(x&&x.fid===state.familyId&&x.role&&Date.now()-(x.at||0)<IDLE_MS)return x;}catch{}
  return null;
}
function touchActivity(){lastAct=Date.now();if(state.role&&lastAct-actSaved>15000){actSaved=lastAct;saveSession();}}
['pointerdown','keydown','scroll','touchstart'].forEach(ev=>addEventListener(ev,touchActivity,{passive:true,capture:true}));
function checkIdle(){if(state.role&&Date.now()-lastAct>IDLE_MS){goLanding();toast('Kembali ke halaman awal karena lama tidak dipakai');}}
setInterval(checkIdle,30000);
// Hari Ini: perbarui sorotan & hitung mundur tiap 30 detik
setInterval(()=>{if(state.role==='child'&&state.childTab==='today'&&!modalOpen()&&!document.hidden)renderChild();},30000);
document.addEventListener('visibilitychange',()=>{if(document.hidden)saveSession();else checkIdle();});
addEventListener('pagehide',saveSession);
function resumeOrLanding(){
  const x=loadSession();
  if(!x){goLanding();return;}
  lastAct=x.at;
  Object.assign(state,{childTab:x.childTab||'today',parentTab:x.parentTab||'approval',ed:x.ed||state.ed,recapWeek:x.recapWeek||0});
  if(x.role==='parent'){state.role='parent';showScreen('screen-parent');renderParent();}
  else if(x.role==='child'&&x.childId){state.role='child';state.childId=x.childId;markSeen(x.childId);showScreen('screen-child');renderChild();setTimeout(showChildNews,1500);setTimeout(remInit,1600);}
  else goLanding();
}
function goLanding(){popQ=[];toggleBalloons(false);state.role=null;state.childId=null;closeModal();saveSession();$('#land-fam').textContent=state.family?.name||'';applyTheme();showScreen('screen-landing');}
function enterParent(){toggleBalloons(false);state.role='parent';state.parentTab='approval';lastAct=Date.now();showScreen('screen-parent');renderParent();saveSession();}
/* ===== v2.14: CATAT KAPAN ANAK MEMBUKA APP ===== */
// disimpan di dokumen HP ini sendiri: devices/{uid}.lastSeen.{childId}. Paling sering tiap 10 menit per anak.
const SEEN_MS=10*60*1000;
async function markSeen(cid){
  if(!cid||!state.familyId||!state.uid)return;
  const k='pmkSeenAt_'+cid;let t=0;try{t=+localStorage.getItem(k)||0;}catch{}
  if(Date.now()-t<SEEN_MS)return;
  try{localStorage.setItem(k,String(Date.now()));}catch{}
  try{await setDoc(doc(db,'families',state.familyId,'devices',state.uid),{lastSeen:{[cid]:serverTimestamp()}},{merge:true});}
  catch(e){console.warn('lastSeen',e);}
}
setInterval(()=>{if(state.role==='child'&&!document.hidden)markSeen(state.childId);},60000);
document.addEventListener('visibilitychange',()=>{if(!document.hidden&&state.role==='child')markSeen(state.childId);});
function enterChild(cid){markSeen(cid);newsCid=null;state.role='child';state.childId=cid;state.childTab='today';state.weekDay=null;state.pointsView='sum';state.histFilter='all';state.histDays=14;lastAct=Date.now();showScreen('screen-child');renderChild();saveSession();setTimeout(remInit,500);setTimeout(showChildNews,400);}
// kembali ke halaman awal jika app ditinggal > 2 menit

async function createFamily(name,pname,pin){
  const fid=genFid(),h=await hashPin(pin);
  await setDoc(doc(db,'families',fid),{name,createdAt:serverTimestamp(),version:2});
  await setDoc(doc(db,'families',fid,'private','pin'),{hash:h});
  await setDoc(doc(db,'families',fid,'devices',state.uid),{role:'parent',label:pname,pinHash:h,pairedAt:serverTimestamp()});
  savePairing({familyId:fid,role:'parent',childId:null});
  Object.assign(state,{familyId:fid,role:null,childId:null});
  const b=writeBatch(db);
  [['Rapikan tempat tidur','🛏️',2,1],['Minum segelas air','💧',1,8],['Rapikan mainan','🧸',2,1],['Bantu menyapu','🧹',3,1]].forEach((t,i)=>b.set(fdoc('tasks','seed'+i),{name:t[0],icon:t[1],points:t[2],maxPerDay:t[3],forChild:'all',active:true,sortOrder:i}));
  [['Main game 30 menit','🎮',10],['Nonton film','🎬',15],['Es krim','🍦',20],['Main ke taman','🌳',25]].forEach((r,i)=>b.set(fdoc('rewards','seed'+i),{name:r[0],icon:r[1],cost:r[2],active:true,sortOrder:i}));
  await b.commit();
  startListeners();toast('Keluarga dibuat! ID: '+fid,'success');goLanding();
}
async function joinFamily(fid){
  fid=fid.trim().toUpperCase();
  const s=await getDoc(doc(db,'families',fid));
  if(!s.exists())throw new Error('Keluarga tidak ditemukan');
  await setDoc(doc(db,'families',fid,'devices',state.uid),{role:'child',label:'HP',pairedAt:serverTimestamp()},{merge:true});
  savePairing({familyId:fid});
  Object.assign(state,{familyId:fid,role:null,childId:null});
  startListeners();toast('Berhasil bergabung!','success');goLanding();
}
async function parentLogin(pin){
  const h=await hashPin(pin);
  try{await setDoc(doc(db,'families',state.familyId,'devices',state.uid),{role:'parent',pinHash:h},{merge:true});}
  catch(e){console.error(e);const i=$('#modal-content input[name="pin"]');if(i){i.value='';i.focus();}throw new Error('PIN salah, coba lagi');}
  closeModal();enterParent();
}
function renderPick(){
  const l=state.children;
  $('#pick-list').innerHTML=l.length?l.map(c=>`<div class="child-card" data-action="pick-child" data-id="${c.id}"><div class="child-avatar" style="background:${c.color||'var(--soft)'}">${c.avatar||'🐶'}</div><div style="flex:1;font-weight:900;font-size:18px">${esc(c.name)}</div>→</div>`).join(''):`<div class="empty"><p>Belum ada anak.<br>Minta orang tua menambah anak dulu.</p></div>`;
}

function startListeners(){
  state.unsubs.forEach(u=>{try{u();}catch{}});state.unsubs=[];
  const sub=(ref,fn)=>state.unsubs.push(onSnapshot(ref,fn,e=>console.error(e)));
  const list=(k,sort)=>s=>{let a=s.docs.map(d=>({id:d.id,...d.data()}));if(sort)a.sort((x,y)=>(x.sortOrder??0)-(y.sortOrder??0));state[k]=a;rerender();};
  const map=k=>s=>{const m={};s.docs.forEach(d=>m[d.id]=d.data());state[k]=m;rerender();};
  sub(doc(db,'families',state.familyId),s=>{state.family=s.exists()?s.data():null;rerender();});
  sub(fcol('children'),list('children',1));sub(fcol('tasks'),list('tasks',1));sub(fcol('rewards'),list('rewards',1));
  sub(fcol('schedules'),map('schedules'));sub(fcol('overrides'),map('overrides'));
  sub(fcol('completions'),list('completions'));sub(fcol('redemptions'),list('redemptions'));sub(fcol('ledger'),list('ledger'));
  sub(fcol('devices'),list('devices')); // v2.14: catatan terakhir buka app (dibaca orang tua)
}
function rerender(){
  if(state.role==='parent')renderParent();else if(state.role==='child')renderChild();
  else{const l=$('#land-fam');if(l)l.textContent=state.family?.name||'';if($('#screen-pick-child').classList.contains('active'))renderPick();}
}

const child=id=>state.children.find(c=>c.id===id);
const byStart=(a,b)=>(a.start||'99:99').localeCompare(b.start||'99:99');
// jadwal efektif: override tanggal tsb (jika ada), kalau tidak template mingguan
function getSched(cid,dk){
  const ov=state.overrides[`${weekDate(dk)}_${cid}`];
  return [...(ov?.items||state.schedules[cid]?.days?.[dk]||[])].sort(byStart);
}
const hasOv=(cid,dk)=>!!state.overrides[`${weekDate(dk)}_${cid}`];
// semua kiriman (pending/approved) satu tugas pada tanggal tsb; yang ditolak tidak dihitung
const getComps=(cid,tid,date)=>state.completions.filter(c=>c.childId===cid&&c.taskId===tid&&c.date===date&&c.status!=='rejected');
const maxOf=t=>Math.min(10,Math.max(1,parseInt(t?.maxPerDay,10)||1));
// hari aktif tugas: t.days = ['mon',...]; kosong/tidak ada = setiap hari
const dkOf=ds=>{const [y,m,d]=ds.split('-').map(Number);return DK[new Date(y,m-1,d).getDay()];};
const taskOn=(t,dk)=>!t?.days?.length||t.days.includes(dk);
const WEEKDAYS=['mon','tue','wed','thu','fri'],WEEKEND=['sat','sun'];
function daysLabel(days){
  if(!days?.length||days.length===7)return 'Setiap hari';
  const set=[...days].sort((a,b)=>MON.indexOf(a)-MON.indexOf(b)).join();
  if(set===WEEKDAYS.join())return 'Senin–Jumat';
  if(set===WEEKEND.join())return 'Sabtu–Minggu';
  return MON.filter(k=>days.includes(k)).map(k=>DN[k].slice(0,3)).join(', ');
}
// dk: hari yang dilihat (default hari ini); null = semua hari
const myTasks=(cid,dk=todayKey())=>state.tasks.filter(t=>t.active!==false&&(!t.forChild||t.forChild==='all'||t.forChild===cid)&&(dk===null||taskOn(t,dk)));

function schedTable(items,edit,tasks){
  if(tasks?.length){ // sisipkan baris tugas (tipis) sesuai jam
    const rows=[...items.map(a=>({a,s:toMin(a.start)??9999})),...tasks.map(t=>({t,s:toMin(t.time)}))].sort((x,y)=>x.s-y.s||(x.t?1:-1));
    let n=0;
    const act=a=>edit?`<td class="ac">${a?`<button class="ib ok" data-action="edit-item" data-id="${a.id}">✎</button><button class="ib no" data-action="del-item" data-id="${a.id}">🗑</button>`:''}</td>`:'';
    return `<div style="overflow-x:auto"><table class="st"><thead><tr><th>No</th><th>Waktu</th><th>Kegiatan</th><th>Keterangan</th>${edit?'<th></th>':''}</tr></thead><tbody>${rows.map(r=>r.t
      ?`<tr class="trow"><td>${r.t.icon||'⭐'}</td><td class="tm">${r.t.time}</td><td><b>${esc(r.t.name)}</b></td><td>tugas<br>+${r.t.points} poin</td>${act()}</tr>`
      :`<tr><td>${++n}</td><td class="tm">${r.a.start||'-'}${r.a.end?'<br>'+r.a.end:''}</td><td><b>${esc(r.a.title)}</b></td><td class="nt">${esc(r.a.notes)}</td>${act(r.a)}</tr>`).join('')}</tbody></table></div>`;
  }
  if(!items.length)return `<p class="sub" style="padding:8px">Belum ada jadwal.</p>`;
  return `<div style="overflow-x:auto"><table class="st"><thead><tr><th>No</th><th>Waktu</th><th>Kegiatan</th><th>Keterangan</th>${edit?'<th></th>':''}</tr></thead><tbody>${items.map((a,i)=>`<tr><td>${i+1}</td><td class="tm">${a.start||'-'}${a.end?'<br>'+a.end:''}</td><td><b>${esc(a.title)}</b></td><td class="nt">${esc(a.notes)}</td>${edit?`<td class="ac"><button class="ib ok" data-action="edit-item" data-id="${a.id}">✎</button><button class="ib no" data-action="del-item" data-id="${a.id}">🗑</button></td>`:''}</tr>`).join('')}</tbody></table></div>`;
}

/* ===== ANAK ===== */
function renderChild(){
  saveSession();
  const c=child(state.childId);
  if(!c){$('#child-header').innerHTML='';$('#child-body').innerHTML=state.children.length?`<div class="empty"><p>Profil anak tidak ditemukan.</p><button class="btn btn-ghost" data-action="go-landing">Kembali</button></div>`:`<div class="empty"><div class="spinner" style="font-size:40px">🐶</div><p>Memuat...</p></div>`;return;}
  const st=childStats(c.id);checkNewBadges(c,st);
  const bd=isBday(c);toggleBalloons(bd&&animOn());
  $('#child-header').innerHTML=(bd?`<div class="bday-bar">🎂 Selamat ulang tahun, ${esc(c.name)}! Hari ini semua poin tugas DOBEL ×2 🎉</div>`:'')+`<div class="hdr"><div class="hdr-av">${c.avatar||'🐶'}${bd?'<span class="hat">🎉</span>':''}</div><div class="hdr-info">Hai, ${esc(c.name)}! 🎉<div class="sub">${DN[todayKey()]}, ${new Date().toLocaleDateString('id-ID',{day:'numeric',month:'long'})}${st.streak?` <span class="streak">🔥 ${st.streak} hari</span>`:''}</div></div><div style="text-align:right;font-size:24px;font-weight:900;color:var(--pri)">⭐ <span id="bal-num">${nf(balNow(c))}</span></div>${themeBtn()}<button class="ib sf" data-action="go-landing" title="Ganti pengguna">🏠</button></div>`;
  $$('#child-nav .nav-item').forEach(b=>b.classList.toggle('active',b.dataset.tab===state.childTab));
  const B=$('#child-body'),t=state.childTab;
  if(t==='today')childToday(c,B);
  else if(t==='week'){
    const dk=state.weekDay||todayKey();
    B.innerHTML=`<div class="daysel"><label for="week-day">📅 Lihat hari</label><select id="week-day" data-change="week-day">${MON.map(k=>`<option value="${k}" ${k===dk?'selected':''}>${DN[k]}${k===todayKey()?' (hari ini)':''}${hasOv(c.id,k)?' • khusus':''}</option>`).join('')}</select></div>
    <div class="sec" style="color:var(--pri)">Jadwal ${DN[dk]}${dk===todayKey()?' — hari ini':''}${hasOv(c.id,dk)?' <span class="sub">(jadwal khusus)</span>':''}</div>${schedTable(getSched(c.id,dk),false,myTasks(c.id,dk).filter(t=>toMin(t.time)!=null))}
    ${dk!==todayKey()?`<button class="btn btn-ghost" style="margin-top:10px" data-action="week-today">↩ Kembali ke hari ini</button>`:''}`;}
  else if(t==='news')childNewsPage(c,B);
  else if(t==='tasks')childTasks(c,B);
  else if(t==='rewards')childRewards(c,B);
  else childPoints(c,B);
  checkLetters(c);bunnyWake();
}
// kartu satu tugas (dipakai di tab Tugas dan di Hari Ini)
function taskCard(c,t,d,withTime){
  const xs=getComps(c.id,t.id,d),max=maxOf(t),ap=xs.filter(x=>x.status==='approved').length,pd=xs.length-ap,left=max-xs.length;
  const cls=left>0?(pd?'pending':''):(pd?'pending':'done');
  const right=left>0?`<button class="btn btn-primary btn-sm" data-action="complete-task" data-id="${t.id}">Selesai</button>`:pd?`<span class="badge b-pend">⏳ Menunggu</span>`:`<span class="badge b-ok">✓ Disetujui</span>`;
  const prog=max>1?`<div class="sub">Hari ini: ${xs.length}/${max} kali${ap?` • ✓ ${ap}`:''}${pd?` • ⏳ ${pd}`:''}</div>`:(left>0&&pd?`<div class="sub">⏳ Menunggu</div>`:'');
  const ss=streakState(c.id,t.id),sk=ss.n,su=ss.weekly?'minggu':'hari',smin=ss.weekly?STREAK_MIN_W:STREAK_MIN,spts=ss.weekly?BONUS_W:BONUS_D;
  return `<div class="task-card ${cls}">${withTime?`<div class="tl-t">${t.time||''}</div>`:''}<div class="task-icon">${t.icon||'⭐'}</div><div class="task-body">${esc(t.name)}<div class="pts">+${t.points} poin${isBday(c,d)?'<span class="x2">🎂 ×2</span>':''}${max>1?' tiap kali':''}${sk>=(ss.weekly?1:2)?` <span class="streak">🔥 ${sk} ${su}${sk>=smin?` • +${spts}/${su}`:''}${ss.s?` • 🛡️${ss.s}`:''}</span>`:''}</div>${prog}</div>${right}</div>`;
}
// status satu tugas hari ini untuk tampilan ringkas di jadwal
function tState(c,t,d){
  const xs=getComps(c.id,t.id,d),max=maxOf(t),ap=xs.filter(x=>x.status==='approved').length,pd=xs.length-ap,left=max-xs.length;
  return {max,ap,pd,left,cls:left>0?'todo':pd?'pend':'done',cnt:max>1?` ${xs.length}/${max}`:''};
}
function taskChip(c,t,d){
  const s=tState(c,t,d),ck=s.cls==='done'?'✓':s.cls==='pend'?'⏳':'';
  const inner=`<span>${t.icon||'⭐'}</span><span class="nm">${esc(t.name)}</span>${s.cnt?`<span class="tm">${s.cnt}</span>`:''}${s.cls==='todo'&&s.pd?'<span class="tm">⏳</span>':''}${s.cls==='todo'?`<span class="pt">+${t.points}${isBday(c,d)?'×2':''}</span>`:''}<span class="ck">${ck}</span>`;
  return s.cls==='todo'?`<button class="tchip todo" data-action="complete-task" data-id="${t.id}" title="Ketuk bila sudah selesai">${inner}</button>`:`<span class="tchip ${s.cls}">${inner}</span>`;
}
function taskStrip(c,t,d){
  const s=tState(c,t,d);
  const ck=s.cls==='todo'?`<button class="ck" data-action="complete-task" data-id="${t.id}" title="Selesai">✓</button>`:s.cls==='pend'?`<span class="ck">⏳</span>`:`<span class="ck">✓</span>`;
  return `<div class="tstrip ${s.cls}"><span class="tm">${t.time||''}</span><span class="ic">${t.icon||'⭐'}</span><span class="nm">${esc(t.name)}${s.cnt?` <span class="sub">${s.cnt}</span>`:''}</span>${s.cls==='todo'?`<span class="pt">+${t.points}⭐${isBday(c,d)?' ×2':''}</span>`:''}${ck}</div>`;
}
function childToday(c,B){
  const dk=todayKey(),d=todayStr(),now=nowMin();
  const sch=getSched(c.id,dk).map(a=>({k:'s',a,s:toMin(a.start)}));
  const timed=sch.filter(x=>x.s!=null);
  // akhir kegiatan: jam selesai, atau mulai kegiatan berikutnya, atau +60 menit
  sch.forEach(x=>{if(x.s==null)return;let e=toMin(x.a.end);if(e==null||e<=x.s){const nx=timed.find(y=>y.s>x.s);e=nx?nx.s:x.s+60;}x.e=e;x.past=e<=now;x.now=x.s<=now&&now<e;});
  const ts=myTasks(c.id),tTasks=ts.filter(t=>toMin(t.time)!=null).map(t=>({k:'t',t,s:toMin(t.time)})),loose=ts.filter(t=>toMin(t.time)==null);
  // tugas berjam ditempel (chip) di kartu kegiatan yang berlangsung pada jam itu; bila tidak ada, tampil sebagai baris tipis
  const free=[];
  tTasks.forEach(x=>{const host=sch.find(y=>y.s!=null&&y.s<=x.s&&x.s<y.e);if(host)(host.tasks=host.tasks||[]).push(x.t);else free.push(x);});
  const all=[...sch,...free].sort((a,b)=>(a.s??9999)-(b.s??9999)||(a.k==='s'?-1:1));
  const cur=sch.filter(x=>x.now),nxt=timed.find(x=>x.s>now);
  let box='';
  if(cur.length||nxt)box=`<div class="nowbox">${cur.map(x=>`<div class="sub">📍 Sekarang${x.a.end?` (sampai ${x.a.end})`:''}</div><b>${esc(x.a.title)}</b>`).join('<div style="height:6px"></div>')}
    ${nxt?`<div class="sub" style="margin-top:${cur.length?'10px':'0'}">⏰ <b style="font-size:15px;display:inline-block" class="${nxt.s-now<=10?'pulse':''}">${durTxt(nxt.s-now)} lagi</b> (${nxt.a.start})</div><div style="font-weight:800">${esc(nxt.a.title)}</div>`:''}</div>`;
  else if(timed.length)box=`<div class="nowbox"><b>🌙 Kegiatan hari ini sudah selesai.</b><div class="sub">Hebat! Saatnya istirahat.</div></div>`;
  const row=x=>x.k==='t'?taskStrip(c,x.t,d)
    :`<div class="tl ${x.now?'now':x.past?'past':''}"><div class="tl-t">${x.a.start||'-'}${x.a.end?`<br><span>${x.a.end}</span>`:''}</div><div class="tl-b"><b>${esc(x.a.title)}</b>${x.a.notes?`<div class="sub" style="font-style:italic">${esc(x.a.notes)}</div>`:''}${x.tasks?`<div class="tchips">${x.tasks.map(t=>taskChip(c,t,d)).join('')}</div>`:''}</div>${x.now?'<span class="badge b-ok">Sekarang</span>':x.past?'<span class="sub">✓</span>':''}</div>`;
  B.innerHTML=box+`<div class="sec">Jadwal Hari Ini (${DN[dk]})</div>`+(all.length?all.map(row).join(''):`<p class="sub" style="padding:8px">Belum ada jadwal.</p>`)
    +(loose.length?`<div class="sec">Tugas Hari Ini — dapat poin!</div>${loose.map(t=>taskCard(c,t,d)).join('')}`:'');
}
function childTasks(c,B){
  const d=todayStr(),ts=myTasks(c.id);
  if(!ts.length){B.innerHTML=`<div class="empty"><div style="font-size:50px">📝</div><p>Belum ada tugas tambahan.</p></div>`;return;}
  B.innerHTML=`<div class="sec">Tugas Tambahan — dapat poin!</div>`+ts.map(t=>taskCard(c,t,d,false)).join('');
}
function childRewards(c,B){
  const l=state.rewards.filter(r=>r.active!==false),bal=c.balance||0;
  if(!l.length){B.innerHTML=rpBox(bal)+missionCard(false)+`<div class="empty"><p>Belum ada hadiah.</p></div>`;return;}
  B.innerHTML=rpBox(bal)+goalCard(c,true)+missionCard(false)+`<div class="sec">Hadiah yang Bisa Ditukar</div><div class="reward-grid">${l.map(r=>{const p=state.redemptions.find(x=>x.childId===c.id&&x.rewardId===r.id&&x.status==='pending'),g=c.goalRewardId===r.id;return `<div class="reward-card ${g?'goal-on':''}"><div style="font-size:48px">${r.icon||'🎁'}</div><div class="reward-name">${esc(r.name)}</div><div class="pts" style="font-size:16px;margin:4px 0 0">⭐ ${nf(r.cost)}</div><div class="rp" style="margin-bottom:4px">senilai ${rp(r.cost)}</div>${p?`<span class="badge b-pend">⏳ Menunggu</span>`:bal>=r.cost?`<button class="btn btn-primary btn-sm" style="width:100%" data-action="redeem-reward" data-id="${r.id}">Tukar</button>`:`<div class="sub">Kurang ${nf(r.cost-bal)} poin</div>`}
    <button class="btn btn-ghost btn-sm" style="width:100%;margin-top:6px;font-size:12px;padding:6px" data-action="set-goal" data-id="${g?'':r.id}">${g?'🎯 Target • lepas':'🎯 Jadikan target'}</button></div>`;}).join('')}</div>`;
}
function badgesBlock(s){
  const got=myBadges(s).length;
  return `<div class="sec">🏅 Lencana (${got}/${BADGES.length})</div><div class="badge-grid">${BADGES.map(b=>{const on=b[3](s);return `<div class="bdg ${on?'':'off'}"><div>${b[0]}</div><b>${b[1]}</b><span>${b[2]}</span></div>`;}).join('')}</div>`;
}
const daysRow=(arr,w)=>`<div class="days7">${MON.map((dk,i)=>`<div class="${arr[i]?'on':''}${w.days[i]===todayStr()?'" style="outline:2px solid var(--pri)':''}">${DN[dk].slice(0,3)}<b>${arr[i]||'·'}</b></div>`).join('')}</div>`;
// rincian bonus/hukuman satu tugas (dipakai di riwayat & kabar)
const adjLines=x=>x.adj?.length?`${x.base!=null?`<span class="why" style="color:var(--tl)">Poin dasar +${x.base}</span>`:''}${x.adj.map(a=>`<span class="why ${a.delta>0?'plus':'min'}">${a.streak?'🔥':a.bday?'🎂':a.delta>0?'🎉':'⚠️'} ${esc(a.label||(a.delta>0?'Bonus':'Dikurangi'))} ${a.delta>0?'+':'−'}${Math.abs(a.delta)}</span>`).join('')}`:'';
const seenKey=cid=>'pmkSeen_'+cid;
function childNews(c,since){
  if(!since)since=Date.now()/1000-86400; // pertama kali: tampilkan kabar 24 jam terakhir
  const T=o=>o?.seconds??0,out=[];
  state.completions.filter(x=>x.childId===c.id&&(x.status==='approved'||x.status==='rejected')&&T(x.reviewedAt)>since).forEach(x=>out.push({t:T(x.reviewedAt),html:x.status==='approved'
    ?`<div class="news"><div class="ic">✅</div><div class="bd">${esc(x.taskName)}<div class="sub">tugas disetujui</div>${adjLines(x)}</div><div class="dl plus">+${x.points||0}</div></div>`
    :`<div class="news"><div class="ic">❌</div><div class="bd">${esc(x.taskName)}<div class="sub">tugas ditolak, boleh dicoba lagi</div></div><div class="dl">0</div></div>`,d:x.status==='approved'?(x.points||0):0,
    streak:(()=>{const a=x.status==='approved'&&(x.adj||[]).find(k=>k.streak);if(!a)return null;const t=state.tasks.find(k=>k.id===x.taskId);return {name:x.taskName,icon:t?.icon||'⭐',n:a.streak,d:a.delta,w:!!a.weekly};})()}));
  state.ledger.filter(x=>x.childId===c.id&&(x.type==='bonus'||x.type==='penalty')&&T(x.createdAt)>since).forEach(x=>out.push({t:T(x.createdAt),d:x.delta,html:`<div class="news"><div class="ic">${LICON[x.type]}</div><div class="bd">${x.type==='bonus'?'Bonus dari orang tua':'Poin dikurangi orang tua'}<span class="why ${x.delta>0?'plus':'min'}">Karena: ${esc(x.note||'-')}</span></div><div class="dl ${x.delta>0?'plus':'min'}">${x.delta>0?'+':'−'}${nf(Math.abs(x.delta))}</div></div>`}));
  state.redemptions.filter(x=>x.childId===c.id&&(x.status==='approved'||x.status==='rejected')&&T(x.reviewedAt)>since).forEach(x=>out.push({t:T(x.reviewedAt),d:x.status==='approved'?-(x.cost||0):0,html:`<div class="news"><div class="ic">🎁</div><div class="bd">${esc(x.rewardName)}<div class="sub">hadiah ${x.status==='approved'?'disetujui, selamat!':'belum disetujui'}</div></div><div class="dl ${x.status==='approved'?'min':''}">${x.status==='approved'?'−'+nf(x.cost):'0'}</div></div>`}));
  return out.sort((a,b)=>b.t-a.t);
}
/* ---- kembang api (canvas) ---- */
function fireworks(ms=5000){
  if(matchMedia('(prefers-reduced-motion: reduce)').matches)return;
  const cv=document.createElement('canvas');cv.className='fw';document.body.appendChild(cv);
  const g=cv.getContext('2d'),dpr=Math.min(2,devicePixelRatio||1);
  const size=()=>{cv.width=innerWidth*dpr;cv.height=innerHeight*dpr;};size();
  const C=['#F6C85F','#E98E7C','#76B5A4','#9DC3E6','#F4B9A8','#FFFFFF','#B48EE0'],P=[];
  const burst=()=>{const x=(0.15+Math.random()*0.7)*cv.width,y=(0.12+Math.random()*0.4)*cv.height,c=C[Math.random()*C.length|0],n=46+Math.random()*24|0;
    for(let i=0;i<n;i++){const a=Math.PI*2*i/n,v=(2.2+Math.random()*3.2)*dpr;P.push({x,y,vx:Math.cos(a)*v,vy:Math.sin(a)*v,l:1,c:Math.random()<.25?'#fff':c});}};
  const t0=performance.now();let last=0;
  (function loop(t){
    if(t-t0<ms-1200&&t-last>380){burst();if(Math.random()<.5)burst();last=t;}
    g.globalCompositeOperation='destination-out';g.fillStyle='rgba(0,0,0,.22)';g.fillRect(0,0,cv.width,cv.height);g.globalCompositeOperation='lighter';
    for(let i=P.length-1;i>=0;i--){const q=P[i];q.vx*=.985;q.vy=q.vy*.985+.045*dpr;q.x+=q.vx;q.y+=q.vy;q.l-=.012;if(q.l<=0){P.splice(i,1);continue;}
      g.globalAlpha=q.l;g.fillStyle=q.c;g.beginPath();g.arc(q.x,q.y,2.4*dpr,0,7);g.fill();}
    g.globalAlpha=1;
    if(t-t0<ms||P.length)requestAnimationFrame(loop);else cv.remove();
  })(t0);
}
/* ===== v2.15: KEMBANG API KECIL, KELINCI, ANIMASI SALDO, SURAT, ULANG TAHUN ===== */
const animPref=()=>{try{return localStorage.getItem('pmkAnim')==='off'?'off':'on';}catch{return 'on';}};
const animOn=()=>animPref()==='on'&&!matchMedia('(prefers-reduced-motion: reduce)').matches;
const CHEER_FX=['Hebat! 🎉','Keren! ⭐','Mantap! 💪','Luar biasa! 🌟','Pintar! 🧠','Yeay! 🥳','Juara! 🏆','Top! 👍'];
// ledakan kecil dari titik (x,y) layar
function miniBurst(x,y,text){
  if(!animOn())return;
  const cv=document.createElement('canvas');cv.className='fw';document.body.appendChild(cv);
  const g=cv.getContext('2d'),dpr=Math.min(2,devicePixelRatio||1);cv.width=innerWidth*dpr;cv.height=innerHeight*dpr;
  const C=['#F6C85F','#E98E7C','#76B5A4','#9DC3E6','#F4B9A8','#B48EE0','#FF8FB1'],P=[];
  const burst=(bx,by,n)=>{const c=C[Math.random()*C.length|0];for(let i=0;i<n;i++){const a=Math.PI*2*i/n+Math.random()*.25,v=(1.5+Math.random()*2.6)*dpr;P.push({x:bx,y:by,vx:Math.cos(a)*v,vy:Math.sin(a)*v-1.3*dpr,l:1,c:Math.random()<.3?C[Math.random()*C.length|0]:c,s:Math.random()<.2});}};
  const X=x*dpr,Y=y*dpr;burst(X,Y,34);
  setTimeout(()=>burst(X-42*dpr,Y-48*dpr,24),150);setTimeout(()=>burst(X+44*dpr,Y-36*dpr,24),290);
  const star=(px,py,r)=>{g.beginPath();for(let i=0;i<10;i++){const a=Math.PI/5*i-Math.PI/2,rr=i%2?r*.45:r;g.lineTo(px+Math.cos(a)*rr,py+Math.sin(a)*rr);}g.closePath();g.fill();};
  const t0=performance.now();
  (function loop(t){
    g.clearRect(0,0,cv.width,cv.height);
    for(let i=P.length-1;i>=0;i--){const q=P[i];q.vx*=.97;q.vy=q.vy*.97+.07*dpr;q.x+=q.vx;q.y+=q.vy;q.l-=.017;if(q.l<=0){P.splice(i,1);continue;}
      g.globalAlpha=q.l;g.fillStyle=q.c;if(q.s)star(q.x,q.y,5.5*dpr);else{g.beginPath();g.arc(q.x,q.y,2.3*dpr,0,7);g.fill();}}
    g.globalAlpha=1;
    if(P.length||t-t0<450)requestAnimationFrame(loop);else cv.remove();
  })(t0);
  if(text)fxText(text,Math.min(innerWidth-70,Math.max(70,x)),y);
}
function fxText(text,x,y,big){const e=document.createElement('div');e.className='fxt'+(big?' big':'');e.textContent=text;e.style.left=x+'px';e.style.top=y+'px';document.body.appendChild(e);setTimeout(()=>e.remove(),big?2900:1400);}
// dipanggil saat anak menekan Selesai (sebelum menunggu server, agar terasa langsung)
function celebrate(fx,c,all){
  try{navigator.vibrate?.(all?[40,60,40]:30);}catch{}
  if(fx)miniBurst(fx.x,fx.y,CHEER_FX[Math.random()*CHEER_FX.length|0]);
  if(!all)return;
  const k='pmkAllDone_'+c.id+todayStr();let done;try{done=localStorage.getItem(k);}catch{}
  if(done)return;try{localStorage.setItem(k,'1');}catch{}
  setTimeout(()=>{if(animOn())fireworks(3500);fxText(`🏆 Semua tugas hari ini beres!\nHebat, ${c.name}!`,innerWidth/2,innerHeight*.42,true);},600);
}

/* ---- kelinci yang jalan-jalan di halaman anak ---- */
const BUNNY_SVG=`<svg viewBox="0 0 56 56" aria-hidden="true"><g class="ears"><ellipse cx="30" cy="11" rx="4.3" ry="11" fill="#fff" stroke="#E3D3D8" stroke-width="1.3" transform="rotate(-14 30 21)"/><ellipse cx="30" cy="11.5" rx="2" ry="7.5" fill="#FFC1D2" transform="rotate(-14 30 21)"/><ellipse cx="38.5" cy="10.5" rx="4.3" ry="11" fill="#fff" stroke="#E3D3D8" stroke-width="1.3" transform="rotate(12 38.5 21)"/><ellipse cx="38.5" cy="11" rx="2" ry="7.5" fill="#FFC1D2" transform="rotate(12 38.5 21)"/></g><circle cx="9.5" cy="38" r="5" fill="#fff" stroke="#E3D3D8" stroke-width="1.3"/><ellipse cx="23" cy="40.5" rx="15" ry="11.5" fill="#fff" stroke="#E3D3D8" stroke-width="1.3"/><circle cx="36" cy="28.5" r="10.5" fill="#fff" stroke="#E3D3D8" stroke-width="1.3"/><ellipse class="eye" cx="39.5" cy="26.5" rx="1.7" ry="2.3" fill="#3E4A4F"/><circle cx="40.2" cy="25.6" r=".65" fill="#fff"/><ellipse cx="45.8" cy="30" rx="1.6" ry="1.2" fill="#F08DA8"/><ellipse cx="38.5" cy="32.3" rx="2.8" ry="1.6" fill="#FFC9D6" opacity=".85"/><ellipse cx="31" cy="50.8" rx="5.2" ry="2.7" fill="#fff" stroke="#E3D3D8" stroke-width="1.3"/><ellipse cx="16" cy="51" rx="5.2" ry="2.7" fill="#fff" stroke="#E3D3D8" stroke-width="1.3"/></svg>`;
const BUN={el:null,x:-1,a:0,b:0,tx:0,mode:'sit',until:0,hopT:0,jumpT:-9999,dir:1,raf:0,sayUntil:0};
const bunnyOk=()=>state.role==='child'&&animOn()&&!modalOpen()&&!document.hidden&&$('#screen-child')?.classList.contains('active')&&!!$('#child-nav');
function bunnyWake(){
  if(!bunnyOk()){if(BUN.el)BUN.el.style.display='none';return;}
  if(!BUN.el){BUN.el=document.createElement('div');BUN.el.id='bunny';BUN.el.innerHTML=`<div class="bb" data-action="bunny" title="Ketuk aku!">${BUNNY_SVG}</div>`;document.body.appendChild(BUN.el);}
  BUN.el.style.display='block';
  if(!BUN.raf)BUN.raf=requestAnimationFrame(bunnyTick);
}
function bunnyTick(t){
  BUN.raf=0;
  if(!bunnyOk()){if(BUN.el)BUN.el.style.display='none';return;}
  const n=$('#child-nav').getBoundingClientRect(),L=n.left+6,R=n.right-60,baseY=n.top-50;
  if(BUN.x<0){BUN.x=L+(R-L)*Math.random();BUN.a=BUN.b=BUN.x;BUN.until=t+1200;}
  BUN.x=Math.min(R,Math.max(L,BUN.x));
  let yo=0;
  if(BUN.mode==='sit'){
    if(t>BUN.until&&t>BUN.sayUntil){let tx;do{tx=L+(R-L)*Math.random();}while(Math.abs(tx-BUN.x)<60&&R-L>120);BUN.tx=tx;BUN.mode='hop';BUN.a=BUN.x;BUN.b=BUN.x+Math.sign(tx-BUN.x)*Math.min(34,Math.abs(tx-BUN.x));BUN.hopT=t;}
  }else{
    const p=Math.min(1,(t-BUN.hopT)/430);
    BUN.x=BUN.a+(BUN.b-BUN.a)*p;yo=-Math.sin(Math.PI*p)*15;BUN.dir=BUN.b>=BUN.a?1:-1;
    if(p>=1){
      if(Math.abs(BUN.tx-BUN.x)<2||t<BUN.sayUntil){BUN.mode='sit';BUN.until=t+1600+Math.random()*3800;}
      else{BUN.a=BUN.x;BUN.b=BUN.x+Math.sign(BUN.tx-BUN.x)*Math.min(34,Math.abs(BUN.tx-BUN.x));BUN.hopT=t+90;}
    }
  }
  const q=(t-BUN.jumpT)/650;if(q>=0&&q<1)yo+=-Math.sin(Math.PI*q)*50;
  BUN.el.style.transform=`translate(${BUN.x.toFixed(1)}px,${(baseY+yo).toFixed(1)}px)`;
  BUN.el.firstChild.classList.toggle('flip',BUN.dir<0);
  const say=BUN.el.querySelector('.say');if(say&&t>BUN.sayUntil)say.remove();
  BUN.raf=requestAnimationFrame(bunnyTick);
}
function bunnyMsg(){
  const c=child(state.childId),d=todayStr(),m=['Ayo semangat! 💪','Sudah minum air? 💧','Kamu hebat hari ini! 🌟','Hop hop hop! 🐰','Jangan lupa senyum ya! 😊','Aku suka wortel! 🥕','Main bareng yuk! 🎈'];
  if(c){
    const ts=myTasks(c.id),left=ts.filter(t=>getComps(c.id,t.id,d).length<maxOf(t)).length;
    if(left)m.push(`Tugasmu tinggal ${left} lagi! ✨`,`${left} tugas lagi, kamu pasti bisa! 💪`);else if(ts.length)m.push('Semua tugas beres! Kereeen! 🏆');
    const st=childStats(c.id).streak;if(st>1)m.push(`Streak ${st} hari! Pertahankan! 🔥`);
    const g=goalOf(c);if(g){const k=Math.max(0,g.cost-(c.balance||0));m.push(k?`${nf(k)} poin lagi untuk ${g.name}! 🎯`:`Poinmu cukup untuk ${g.name}! 🎁`);}
    if(isBday(c))m.push(`Selamat ulang tahun, ${c.name}! 🎂`,`Hari ini poinmu DOBEL! 🎂`);
  }
  return m[Math.random()*m.length|0];
}
function bunnyTap(){
  if(!BUN.el)return;
  const t=performance.now();BUN.jumpT=t;BUN.sayUntil=t+2800;BUN.mode='sit';BUN.until=t+2800;
  try{navigator.vibrate?.(15);}catch{}
  BUN.el.querySelector('.say')?.remove();
  const s=document.createElement('div');s.className='say';s.textContent=bunnyMsg();BUN.el.appendChild(s);
  // jaga balon kata tetap di dalam layar
  const w=s.offsetWidth,cx=BUN.x+27,lo=8+w/2,hi=innerWidth-8-w/2,nx=Math.min(hi,Math.max(lo,cx));
  s.style.left=(27+nx-cx)+'px';s.style.setProperty('--tail',`${Math.min(w-14,Math.max(14,w/2+cx-nx))}px`);
}
setInterval(bunnyWake,1000);
addEventListener('resize',()=>{if(BUN.el)BUN.x=-1;});

/* ---- animasi saldo: angka menghitung naik + bintang terbang ---- */
let BAL=null;
function balNow(c){
  const to=c.balance||0,k='pmkBal_'+c.id;let prev=null;try{prev=localStorage.getItem(k);}catch{}
  if(prev!==null&&+prev!==to){
    try{localStorage.setItem(k,String(to));}catch{}
    if(to>+prev&&animOn()){BAL={cid:c.id,from:BAL&&BAL.cid===c.id?balCur():+prev,to,t0:performance.now()+600,st:0};requestAnimationFrame(balLoop);}
    else BAL=null;
  }else if(prev===null){try{localStorage.setItem(k,String(to));}catch{}}
  return BAL&&BAL.cid===c.id?balCur():to;
}
function balCur(){const p=Math.min(1,Math.max(0,(performance.now()-BAL.t0)/1200));return Math.round(BAL.from+(BAL.to-BAL.from)*(1-Math.pow(1-p,3)));}
function balLoop(){
  if(!BAL)return;
  const e=$('#bal-num');if(!e||state.role!=='child'||state.childId!==BAL.cid){BAL=null;return;}
  if(modalOpen()){BAL.t0=performance.now()+600;requestAnimationFrame(balLoop);return;} // tunggu pop-up ditutup
  if(!BAL.st){BAL.st=1;balStars();}
  e.textContent=nf(balCur());
  if(performance.now()-BAL.t0>=1200){e.textContent=nf(BAL.to);e.parentElement.classList.remove('bal-bump');void e.offsetWidth;e.parentElement.classList.add('bal-bump');BAL=null;return;}
  requestAnimationFrame(balLoop);
}
function balStars(){
  const e=$('#bal-num');if(!e)return;const r=e.getBoundingClientRect(),tx=r.left+r.width/2,ty=r.top+r.height/2;
  for(let i=0;i<7;i++){const s=document.createElement('div');s.className='fly-star';s.textContent='⭐';const sx=innerWidth*(.25+Math.random()*.5),sy=innerHeight*(.45+Math.random()*.25);
    s.style.left=sx+'px';s.style.top=sy+'px';document.body.appendChild(s);
    setTimeout(()=>{s.style.transform=`translate(${tx-sx}px,${ty-sy}px) scale(.55)`;s.style.opacity='.15';},30+i*80);setTimeout(()=>s.remove(),900+i*80);}
}

/* ---- surat dari Ayah/Ibu (disimpan di dokumen keluarga: families.letters) ---- */
const STICKERS=['❤️','🌟','🏆','🌈','🦄','🐻','🎉','👍','🌸','🚀','🍀','🤗'];
const FROMS=['Ayah','Ibu','Ayah & Ibu'];
const lettersFor=cid=>(state.family?.letters||[]).filter(l=>l.to==='all'||l.to===cid).sort((a,b)=>b.at-a.at);
const readKey=cid=>'pmkLetterRead_'+cid;
function readSet(cid){try{return new Set(JSON.parse(localStorage.getItem(readKey(cid))||'[]'));}catch{return new Set();}}
function markRead(cid,id){const s=readSet(cid);s.add(id);try{localStorage.setItem(readKey(cid),JSON.stringify([...s].slice(-80)));}catch{}}
// surat belum dibaca di HP ini (14 hari terakhir), urut dari yang terlama
const unreadLetters=c=>{const r=readSet(c.id),s0=Date.now()/1000-14*86400;return lettersFor(c.id).filter(l=>!r.has(l.id)&&l.at>=s0).reverse();};
const letterQ=new Set();let newsCid=null;
function envelopePop(c,l){
  if(readSet(c.id).has(l.id)){nextPop();return;}
  openModal(`<div style="text-align:center"><div class="env">💌</div><h3>Ada surat dari ${esc(l.from||'Ayah/Ibu')}!</h3><p class="sub">Untuk ${esc(c.name)} • ${whenTxt(l.at)}</p></div>
  <button class="btn btn-primary" style="margin-top:14px" data-action="letter-open" data-id="${l.id}">💌 Buka surat</button>`,{center:true});
}
function letterView(c,l,again){
  markRead(c.id,l.id);
  openModal(`<div class="letter"><span class="stk">${l.sticker||'❤️'}</span>Untuk ${esc(c.name)} tersayang,\n\n${esc(l.text)}<span class="from">— ${esc(l.from||'Ayah/Ibu')}</span></div>
  <button class="btn btn-primary" data-action="news-ok">Terima kasih ❤️</button>`,{center:true});
  if(!again)setTimeout(()=>miniBurst(innerWidth/2,innerHeight*.3),250);
}
// surat baru yang datang saat app sedang terbuka
function checkLetters(c){
  if(newsCid!==c.id)return;
  unreadLetters(c).forEach(l=>{if(letterQ.has(l.id))return;letterQ.add(l.id);pushPop(()=>envelopePop(c,l));});
}
function mailBox(c){
  const ls=lettersFor(c.id).slice(0,10);if(!ls.length)return '';const r=readSet(c.id);
  return `<div class="sec">💌 Kotak Surat</div><div class="card">${ls.map(l=>`<div class="mini" style="align-items:center;cursor:pointer" data-action="letter-again" data-id="${l.id}"><span>${r.has(l.id)?'✉️':'💌'} <b>Dari ${esc(l.from||'Ayah/Ibu')}</b> ${l.sticker||''}<div class="sub">${esc(l.text.slice(0,42))}${l.text.length>42?'…':''} • ${whenTxt(l.at)}</div></span><span style="font-size:18px">›</span></div>`).join('')}</div>`;
}
function letterModal(){
  openModal(`<h3>💌 Kirim Surat</h3><form id="form-letter" autocomplete="off">
  <label>Untuk</label><select name="to"><option value="all">Semua anak</option>${state.children.map(c=>`<option value="${c.id}">${c.avatar||''} ${esc(c.name)}</option>`).join('')}</select>
  <label>Dari</label><select name="from">${FROMS.map(f=>`<option>${f}</option>`).join('')}</select>
  <label>Stiker</label>${grid(STICKERS,STICKERS[0],'sticker')}
  <label>Isi surat</label><textarea name="text" required maxlength="200" rows="4" placeholder="Ayah bangga sama kamu! Terus semangat ya ❤️"></textarea>
  <p class="sub">Maksimal 200 huruf. Surat muncul sebagai amplop saat anak membuka aplikasi.</p>
  <button type="submit" class="btn btn-primary" style="margin-top:12px">Kirim 💌</button><button type="button" class="btn btn-ghost" data-action="close-modal">Batal</button></form>`);
}
function sentLetters(){
  const ls=(state.family?.letters||[]).slice().sort((a,b)=>b.at-a.at).slice(0,5);if(!ls.length)return '';
  return `<div class="sec">💌 Surat Terkirim</div><div class="card">${ls.map(l=>`<div class="mini" style="align-items:center"><span>${l.sticker||''} <b>${l.to==='all'?'Semua anak':esc(child(l.to)?.name||'?')}</b> • dari ${esc(l.from)}<div class="sub">${esc(l.text.slice(0,50))}${l.text.length>50?'…':''} • ${whenTxt(l.at)}</div></span><button class="ib no" data-action="letter-del" data-id="${l.id}" title="Hapus">✕</button></div>`).join('')}</div>`;
}

/* ---- ulang tahun: children.bday = "MM-DD" ---- */
const MONTHS=['Januari','Februari','Maret','April','Mei','Juni','Juli','Agustus','September','Oktober','November','Desember'];
function bdayOf(c,date){
  if(!c?.bday||!date)return false;const md=date.slice(5);
  if(c.bday==='02-29'){const y=+date.slice(0,4),leap=(y%4===0&&y%100!==0)||y%400===0;return md===(leap?'02-29':'02-28');}
  return md===c.bday;
}
const isBday=(c,d=todayStr())=>bdayOf(c,d);
const bdayLabel=b=>{const [m,d]=b.split('-').map(Number);return `${d} ${MONTHS[m-1]}`;};
// poin ×2: poin dasar + bonus positif (aturan & streak) digandakan; hukuman/potongan tidak
const bdayAdj=(base,adj)=>({label:'Ulang tahun ×2',delta:base+adj.filter(a=>a.delta>0&&!a.bday).reduce((s,a)=>s+a.delta,0),bday:true});
function bdayPop(c){
  openModal(`<div style="text-align:center"><div class="cake">🎂</div><div class="wow" style="font-size:26px">Selamat Ulang Tahun,<br>${esc(c.name)}! 🎉</div>
  <p style="font-weight:700;margin-top:8px">Semoga sehat, pintar, dan bahagia selalu! ❤️</p>
  <div class="cheer">🎁 Hadiah spesial: hari ini semua poin tugasmu <b>DOBEL ×2</b>!</div></div>
  <button class="btn btn-primary" style="margin-top:12px" data-action="news-ok">Terima kasih! 🥳</button>`,{center:true});
  if(animOn())fireworks(4500);
}
function toggleBalloons(on){
  let b=$('#balloons');
  if(!on){b?.remove();return;}
  if(b)return;
  b=document.createElement('div');b.id='balloons';
  b.innerHTML=['🎈','🎈','🎉','🎈','🎊'].map((e,i)=>`<i style="left:${8+i*19}%;animation-duration:${11+i*2.3}s;animation-delay:${-i*3.1}s">${e}</i>`).join('');
  document.body.appendChild(b);
}

function streakPop(c,evs){
  openModal(`<div style="text-align:center"><div class="big-fire">🔥</div><div class="wow">STREAK!</div>
    <p style="font-weight:800;margin-top:6px">Hebat, ${esc(c.name)}! Kamu konsisten banget! 🎉</p></div>
    <div style="margin-top:10px">${evs.map(e=>`<div class="sk-row"><div class="ic">${e.icon}</div><div class="bd">${esc(e.name)}<div class="sub">${e.n} ${e.w?'minggu':'hari'} berturut-turut!</div></div><div class="n">+${e.d} ⭐</div></div>`).join('')}</div>
    <div class="cheer">Bonus streak sudah disetujui Ayah/Ibu. Pertahankan terus ya! 💪</div>
    <button class="btn btn-primary" data-action="news-ok">Hore! 🎆</button>`);
  fireworks();
}
const CHEERS=['Sedikit demi sedikit, lama-lama jadi bukit! ⛰️','Kamu hebat! Terus semangat ya! 💪','Konsisten itu kekuatan super! 🦸','Satu hari lagi, satu langkah lebih hebat! 🚀','Ayah & Ibu bangga sama kamu! ❤️','Jangan putus ya, kamu pasti bisa! 🌟'];
function streakInfo(c){
  const ts=myTasks(c.id,null),today=todayStr();
  return ts.map(t=>{const ss=streakState(c.id,t.id),ds=cleanDates(c.id,t.id);return {t,...ss,min:sMin(t),pts:sPts(t),unit:sUnit(t),off:!taskOn(t,todayKey())||skipDay(today),done:ds.has(today),pend:getComps(c.id,t.id,today).some(x=>x.status==='pending')};}).filter(o=>o.n>0||o.s>0).sort((a,b)=>b.n-a.n);
}
function streakBody(c){
  const all=streakInfo(c),hot=all.filter(o=>o.n>=o.min),near=all.filter(o=>o.n<o.min);
  const st=o=>o.weekly?(o.curDone?'✅ minggu ini sudah lengkap':o.off?`😴 libur hari ini (${daysLabel(o.t.days)})`:o.done?'✅ hari ini sudah, lengkapi minggu ini':o.pend?'⏳ hari ini menunggu persetujuan':'❗ belum dikerjakan hari ini')
    :o.off?`😴 libur hari ini (${daysLabel(o.t.days)}), streak aman`:o.done?'✅ hari ini sudah aman':o.pend?'⏳ hari ini menunggu persetujuan':'❗ belum dikerjakan hari ini';
  const sh=o=>o.s?` <span style="white-space:nowrap">🛡️×${o.s}</span>`:'';
  // perisai yang baru saja terpakai (hari/minggu terakhir)
  const saved=all.filter(o=>o.used.length&&o.used[o.used.length-1]>=(o.weekly?addDays(mondayOf(todayStr()),-7):addDays(todayStr(),-3)));
  return `${saved.map(o=>`<div class="sk-row" style="background:var(--okbg)"><div class="ic">🛡️</div><div class="bd">Perisai menyelamatkan streak <b>${esc(o.t.name)}</b>!<div class="sub">Kemarin terlewat, tapi streakmu tetap aman. Jangan sampai terlewat lagi ya!</div></div></div>`).join('')}
  ${hot.length?`<div class="sec">🔥 Streak berbonus (${hot.length})</div>${hot.map(o=>`<div class="sk-row"><div class="ic">${o.t.icon||'⭐'}</div><div class="bd">${esc(o.t.name)}<div class="sub">${st(o)} • +${o.pts}/${o.unit}</div></div><div class="n">🔥 ${o.n} ${o.unit}${sh(o)}</div></div>`).join('')}`
    :`<p class="sub" style="text-align:center;margin-top:6px">Belum ada streak berbonus. Kerjakan tugas yang sama <b>${STREAK_MIN} hari</b> berturut-turut untuk bonus <b>+${BONUS_D} poin/hari</b>, atau tugas mingguan <b>${STREAK_MIN_W} minggu</b> berturut-turut untuk bonus <b>+${BONUS_W} poin/minggu</b>!</p>`}
  ${near.length?`<div class="sec">🌱 Menuju streak</div>${near.slice(0,6).map(o=>`<div class="sk-row near"><div class="ic">${o.t.icon||'⭐'}</div><div class="bd">${esc(o.t.name)}<div class="sub">${st(o)}</div><div class="sk-bar"><i style="width:${o.n/o.min*100}%"></i></div></div><div class="n">${o.n}/${o.min}${sh(o)}<br>${o.min-o.n} ${o.unit} lagi</div></div>`).join('')}`:''}
  <div class="cheer">${CHEERS[new Date().getDate()%CHEERS.length]}</div>
  <div class="card" style="margin:10px 0 0;padding:12px 14px;font-size:13px;line-height:1.5"><b>🛡️ Perisai Streak</b><br>Setiap streak mencapai kelipatan ${SHIELD_EVERY} (7, 14, 21, …) kamu dapat 1 perisai (maks. ${SHIELD_MAX}). Kalau suatu hari terlewat, perisai otomatis menyelamatkan streakmu.</div>
  <div class="warnbox">⚠️ <b>Streak akan HILANG kalau:</b><br>1. Lupa mengerjakan tugasnya dan tidak punya 🛡️ perisai.<br>2. Tugasnya kena pengurangan nilai/hukuman dari Ayah atau Ibu (perisai tidak bisa menolong).<br>Kerjakan dengan baik dan rapi ya!</div>`;
}
function dailyStreakPop(c){
  openModal(`<div style="text-align:center"><div style="font-size:48px" class="pulse">🔥</div><h3>Streak Tugasmu Hari Ini</h3><p class="sub">${DN[todayKey()]}, ${new Date().toLocaleDateString('id-ID',{day:'numeric',month:'long'})}</p></div>
  ${streakBody(c)}
  <button class="btn btn-primary" style="margin-top:12px" data-action="news-ok">Siap, semangat! 💪</button>`);
}
function newsPop(c,ns){
  const tot=ns.reduce((a,n)=>a+n.d,0);
  openModal(`<div style="text-align:center"><div style="font-size:44px">📬</div><h3>Kabar poin untuk ${esc(c.name)}</h3><p class="sub">Sejak terakhir kamu buka aplikasi</p></div>
  <div style="margin-top:8px">${ns.map(n=>n.html).join('')}</div>
  <div class="rv-total">Total perubahan <b style="color:var(${tot<0?'--err':'--ok'})">${tot>=0?'+':'−'}${nf(Math.abs(tot))}</b>Poinmu sekarang ⭐ ${nf(c.balance||0)}</div>
  <button class="btn btn-primary" style="margin-top:12px" data-action="news-ok">Oke! 👍</button>`);
}
// dipanggil saat anak membuka app: kembang api streak → kabar poin → streak harian (sekali sehari)
function showChildNews(){
  if(state.role!=='child'||modalOpen())return;
  const c=child(state.childId);if(!c)return;
  let since;try{since=parseFloat(localStorage.getItem(seenKey(c.id)));}catch{}
  if(since>1e11)since=since/1000; // perbaikan v2.15: nilai lama tersimpan dalam milidetik
  const ns=childNews(c,since);
  try{localStorage.setItem(seenKey(c.id),String(Date.now()/1000));}catch{}
  popQ=[];newsCid=c.id;
  const bk='pmkBdayPop_'+c.id+todayStr();let bseen;try{bseen=localStorage.getItem(bk);}catch{}
  if(isBday(c)&&!bseen){try{localStorage.setItem(bk,'1');}catch{}popQ.push(()=>bdayPop(c));}
  unreadLetters(c).forEach(l=>{letterQ.add(l.id);popQ.push(()=>envelopePop(c,l));});
  const evs=ns.filter(n=>n.streak).map(n=>n.streak);
  if(evs.length)popQ.push(()=>streakPop(c,evs));
  if(ns.length)popQ.push(()=>newsPop(c,ns));
  const dk='pmkDaily_'+c.id;let last;try{last=localStorage.getItem(dk);}catch{}
  if(last!==todayStr()&&myTasks(c.id).length){try{localStorage.setItem(dk,todayStr());}catch{}popQ.push(()=>dailyStreakPop(c));}
  nextPop();
}
// halaman Kabar: semua notifikasi 14 hari terakhir + status streak (bisa dibuka lagi kapan saja)
function childNewsPage(c,B){
  const ns=childNews(c,Date.now()/1000-14*86400),evs=ns.filter(n=>n.streak);
  const lbl=t=>{const d=fmt(new Date(t*1000));return d===todayStr()?'Hari ini':d===addDays(todayStr(),-1)?'Kemarin':new Date(t*1000).toLocaleDateString('id-ID',{weekday:'long',day:'numeric',month:'short'});};
  let cur='',list='';
  ns.forEach(n=>{const l=lbl(n.t);if(l!==cur){cur=l;list+=`<div class="dayhd">${l}</div>`;}list+=n.html;});
  B.innerHTML=mailBox(c)+`<div class="card"><div style="display:flex;align-items:center;gap:8px"><b style="flex:1">🔥 Streak Tugas</b>${evs.length?`<button class="btn btn-sm btn-primary" data-action="replay-streak">🎆 Rayakan lagi</button>`:''}</div>${streakBody(c)}</div>
  <div class="sec">📬 Kabar Poin (14 hari terakhir)</div>
  <div class="card">${list||`<p class="sub" style="text-align:center">Belum ada kabar. Ayo kerjakan tugas! ✨</p>`}</div>`;
}
const HFIL=[['all','Semua'],['ok','✅ Disetujui'],['no','❌ Ditolak'],['pend','⏳ Menunggu'],['streak','🔥 Streak'],['reward','🎁 Hadiah'],['manual','⚖️ Bonus/Potong']];
// semua pengajuan & perubahan poin anak, dikelompokkan per hari
function historyEntries(c){
  const out=[],T=o=>o?.seconds??0,hm=o=>o?.toDate?o.toDate().toLocaleTimeString('id-ID',{hour:'2-digit',minute:'2-digit'}):'';
  const dOf=o=>o?.toDate?fmt(o.toDate()):todayStr();
  state.completions.filter(x=>x.childId===c.id).forEach(x=>{
    const t=state.tasks.find(k=>k.id===x.taskId),sk=(x.adj||[]).find(a=>a.streak),st=x.status;
    const tags=[st==='approved'?'ok':st==='rejected'?'no':'pend'];if(sk)tags.push('streak');
    out.push({date:x.date,t:T(x.createdAt),tags,pts:st==='approved'?(x.points||0):0,st,
      html:`<div class="hrow ${st==='rejected'?'no':''}"><div class="ic">${t?.icon||'⭐'}</div><div class="bd">${esc(x.taskName)}
        <div class="sub">${hm(x.createdAt)?`dikirim ${hm(x.createdAt)}`:''}${x.reviewedAt&&st!=='pending'?` • diperiksa ${hm(x.reviewedAt)}${x.reviewedAt?.toDate&&fmt(x.reviewedAt.toDate())!==x.date?` (${x.reviewedAt.toDate().toLocaleDateString('id-ID',{day:'numeric',month:'short'})})`:''}`:''}</div>
        <span class="badge ${st==='approved'?'b-ok':st==='rejected'?'b-no':'b-pend'}">${st==='approved'?'✓ Disetujui':st==='rejected'?'✕ Ditolak':'⏳ Menunggu'}</span>${sk?` <span class="badge b-pend">🔥 Streak ${sk.streak} ${sk.weekly?'minggu':'hari'}</span>`:''}
        ${st==='approved'?adjLines(x):''}</div>
        <div class="dl ${st==='approved'?((x.points||0)>0?'plus':'zero'):'zero'}">${st==='approved'?'+'+(x.points||0):st==='rejected'?'0':'…'}</div></div>`});
  });
  state.redemptions.filter(x=>x.childId===c.id).forEach(x=>{const st=x.status;
    out.push({date:dOf(x.createdAt),t:T(x.createdAt),tags:['reward',st==='pending'?'pend':st==='approved'?'':'no'],pts:st==='approved'?-(x.cost||0):0,st:st==='approved'?'reward':st,
      html:`<div class="hrow ${st==='rejected'?'no':''}"><div class="ic">🎁</div><div class="bd">Tukar hadiah: ${esc(x.rewardName)}<div class="sub">${hm(x.createdAt)?`diajukan ${hm(x.createdAt)} • `:''}${nf(x.cost)} poin (${rp(x.cost)})</div>
        <span class="badge ${st==='approved'?'b-ok':st==='rejected'?'b-no':'b-pend'}">${st==='approved'?'✓ Disetujui':st==='rejected'?'✕ Tidak disetujui':'⏳ Menunggu'}</span></div>
        <div class="dl ${st==='approved'?'min':'zero'}">${st==='approved'?'−'+nf(x.cost):st==='rejected'?'0':'…'}</div></div>`});});
  state.ledger.filter(x=>x.childId===c.id&&(x.type==='bonus'||x.type==='penalty')).forEach(x=>{
    out.push({date:dOf(x.createdAt),t:T(x.createdAt),tags:['manual'],pts:x.delta||0,st:'manual',
      html:`<div class="hrow"><div class="ic">${LICON[x.type]}</div><div class="bd">${x.type==='bonus'?'Bonus dari orang tua':'Poin dikurangi orang tua'}<span class="why ${x.delta>0?'plus':'min'}">Karena: ${esc(x.note||'-')}</span><div class="sub">${hm(x.createdAt)}</div></div>
        <div class="dl ${x.delta>0?'plus':'min'}">${x.delta>0?'+':'−'}${nf(Math.abs(x.delta))}</div></div>`});});
  return out;
}
function childHistory(c,B){
  const f=state.histFilter||'all',days=state.histDays||14,all=historyEntries(c);
  const ls=all.filter(e=>f==='all'||e.tags.includes(f));
  const from=addDays(todayStr(),-(days-1)),shown=ls.filter(e=>e.date>=from),older=ls.some(e=>e.date<from);
  const by={};shown.forEach(e=>(by[e.date]=by[e.date]||[]).push(e));
  const dates=Object.keys(by).sort().reverse();
  const lbl=d=>d===todayStr()?'Hari ini':d===addDays(todayStr(),-1)?'Kemarin':(()=>{const [y,m,dd]=d.split('-').map(Number);return new Date(y,m-1,dd).toLocaleDateString('id-ID',{weekday:'long',day:'numeric',month:'long',year:'numeric'});})();
  const cs=all.filter(e=>e.tags[0]==='ok'||e.tags[0]==='no'||e.tags[0]==='pend');
  const cnt=k=>cs.filter(e=>e.tags.includes(k)).length;
  B.innerHTML=`<div class="card"><b>📜 Semua pengajuan tugas</b><div class="stat"><div><b style="color:var(--ok)">${cnt('ok')}</b>disetujui</div><div><b style="color:var(--err)">${cnt('no')}</b>ditolak</div><div><b>${cnt('streak')}</b>🔥 streak</div></div>
    <div class="sub">Total poin dari tugas: <b>+${nf(cs.reduce((a,e)=>a+e.pts,0))}</b> (${rp(cs.reduce((a,e)=>a+e.pts,0))})${cnt('pend')?` • ⏳ ${cnt('pend')} menunggu`:''}</div></div>
  <div class="fchips">${HFIL.map(([k,n])=>`<button class="fchip ${k===f?'on':''}" data-action="hist-filter" data-v="${k}">${n}</button>`).join('')}</div>
  ${dates.length?dates.map(d=>{const es=by[d].sort((a,b)=>b.t-a.t),sum=es.reduce((a,e)=>a+e.pts,0),ok=es.filter(e=>e.tags.includes('ok')).length,no=es.filter(e=>e.tags.includes('no')&&e.st!=='reward').length;
    return `<div class="hday"><b>${lbl(d)}</b><span class="sum">${sum>=0?'+':'−'}${nf(Math.abs(sum))} poin${ok?` • ✅ ${ok}`:''}${no?` • ❌ ${no}`:''}</span></div>${es.map(e=>e.html).join('')}`;}).join('')
    :`<div class="empty"><p>${f==='all'?'Belum ada riwayat.':'Tidak ada data untuk filter ini.'}${older?' Coba lihat hari-hari sebelumnya.':''}</p></div>`}
  ${older?`<button class="btn btn-ghost" style="margin-top:10px" data-action="hist-more">Tampilkan 14 hari sebelumnya</button>`:`<p class="sub" style="text-align:center;margin-top:10px">— Sudah semua riwayat —</p>`}`;
}
function childPoints(c,B){
  const pv=state.pointsView||'sum';
  const seg=`<div class="seg" style="margin-bottom:12px"><button class="tab ${pv==='sum'?'active':''}" data-action="points-view" data-v="sum">⭐ Ringkasan</button><button class="tab ${pv==='hist'?'active':''}" data-action="points-view" data-v="hist">📜 Riwayat Lengkap</button></div>`;
  if(pv==='hist'){B.innerHTML='';childHistory(c,B);B.insertAdjacentHTML('afterbegin',seg);return;}
  const l=state.ledger.filter(x=>x.childId===c.id).sort((a,b)=>(b.createdAt?.seconds||0)-(a.createdAt?.seconds||0)).slice(0,30);
  const w=weekRange(0),s=weekStats(c.id,w),st=childStats(c.id);
  B.innerHTML=seg+`<div class="balance-box"><div>Saldo Poinmu</div><div class="balance-num">⭐ ${nf(c.balance)}</div><div style="font-weight:800;opacity:.9">senilai ${rp(c.balance)}</div></div>
  ${goalCard(c,true)}
  <div class="card" style="display:flex;align-items:center;gap:12px"><div style="font-size:44px" class="${st.streak?'pulse':''}">${st.streak?'🔥':'🌱'}</div><div style="flex:1">${st.streak?`<b style="font-size:17px">${st.streak} hari berturut-turut!</b><div class="sub">${state.completions.some(x=>x.childId===c.id&&x.date===todayStr()&&x.status==='approved')?'Hari ini sudah aman. Hebat!':state.completions.some(x=>x.childId===c.id&&x.date===todayStr()&&x.status==='pending')?'Tugas hari ini menunggu persetujuan ⏳':'Selesaikan 1 tugas hari ini agar apinya tetap menyala.'}</div>`:`<b style="font-size:17px">Mulai streak-mu!</b><div class="sub">Selesaikan minimal 1 tugas setiap hari.</div>`}<div class="sub">Rekor terbaik: ${st.best} hari</div></div></div>
  <div class="card"><b>Minggu ini</b> <span class="sub">(${w.label})</span><div class="stat"><div><b>${s.approved}</b>tugas selesai</div><div><b style="color:var(--ok)">+${s.earn+s.bonus}</b>poin didapat</div><div><b>${s.net>=0?'+':''}${s.net}</b>total</div></div>${daysRow(s.perDay,w)}</div>
  ${badgesBlock(st)}
  <div class="sec">Riwayat Poin</div>${l.length?l.map(x=>{const m=(x.delta||0)<0,d=x.createdAt?.toDate?x.createdAt.toDate().toLocaleDateString('id-ID',{day:'numeric',month:'short'}):'';return `<div class="card" style="padding:12px;display:flex;justify-content:space-between;align-items:center"><div><b>${LICON[x.type]||'⭐'} ${esc(x.note||'Poin')}</b><div class="sub">${d}${x.type==='bonus'?' • bonus dari orang tua':x.type==='penalty'?' • dikurangi orang tua':''}</div>${adjLines(x)}</div><b style="font-size:18px;color:var(${m?'--err':'--ok'})">${m?'':'+'}${x.delta}</b></div>`;}).join(''):`<div class="empty"><p>Belum ada riwayat.</p></div>`}`;
}

/* ===== ORANG TUA ===== */
function renderParent(){
  saveSession();
  $('#parent-header').innerHTML=`<div class="hdr"><div class="hdr-av">👨‍👩‍👧</div><div class="hdr-info">${esc(state.family?.name||'Keluarga')}<div class="sub">Mode Orang Tua</div></div>${themeBtn()}<button class="ib sf" data-action="go-landing" title="Kunci">🔒</button></div>`;
  $$('#parent-nav .nav-item').forEach(b=>b.classList.toggle('active',b.dataset.tab===state.parentTab));
  const B=$('#parent-body');
  ({approval:pApproval,schedule:pSchedule,tasks:pTasks,rewards:pRewards,children:pChildren,recap:pRecap,more:pMore})[state.parentTab](B);
}
/* ===== v2.14: LAPORAN TIDAK AKTIF ===== */
const IDLE_RED=3; // hari tanpa membuka app → merah & peringatan
const secOf=v=>v?.seconds??(v?.toDate?v.toDate().getTime()/1000:null);
const dayDiff=sec=>{const a=new Date(sec*1000),n=new Date();return Math.round((new Date(n.getFullYear(),n.getMonth(),n.getDate())-new Date(a.getFullYear(),a.getMonth(),a.getDate()))/864e5);};
const whenTxt=sec=>{const d=new Date(sec*1000),k=dayDiff(sec),j=d.toLocaleTimeString('id-ID',{hour:'2-digit',minute:'2-digit'});return k===0?`hari ini ${j}`:k===1?`kemarin ${j}`:`${d.toLocaleDateString('id-ID',{weekday:'short',day:'numeric',month:'short'})} ${j}`;};
function childActivity(cid){
  const seen=Math.max(0,...state.devices.map(d=>secOf(d.lastSeen?.[cid])||0));
  const task=Math.max(0,...state.completions.filter(x=>x.childId===cid).map(x=>secOf(x.createdAt)||0),...state.redemptions.filter(x=>x.childId===cid).map(x=>secOf(x.createdAt)||0));
  const last=Math.max(seen,task); // kirim tugas/tukar hadiah juga berarti memakai app
  return {seen:seen||null,task:task||null,days:last?dayDiff(last):null};
}
function activityLine(cid){
  const a=childActivity(cid);
  if(a.days===null)return `<div class="act n">⚪ Belum ada catatan pemakaian app</div>`;
  const cls=a.days===0?'g':a.days>=IDLE_RED?'r':'y';
  const head=a.days===0?`🟢 Aktif hari ini${a.seen&&dayDiff(a.seen)===0?` (buka ${new Date(a.seen*1000).toLocaleTimeString('id-ID',{hour:'2-digit',minute:'2-digit'})})`:''}`:`${cls==='r'?'🔴':'🟡'} ${a.days} hari tidak buka app`;
  return `<div class="act ${cls}">${head}${a.days>0||!a.seen?`<span>Terakhir buka: ${a.seen?whenTxt(a.seen):'belum tercatat'}</span><span>Terakhir kirim tugas: ${a.task?whenTxt(a.task):'—'}</span>`:''}</div>`;
}
function idleWarn(){
  const key='pmkIdleHide_'+todayStr();let hid=[];try{hid=JSON.parse(localStorage.getItem(key)||'[]');}catch{}
  return state.children.map(c=>({c,a:childActivity(c.id)})).filter(x=>x.a.days!==null&&x.a.days>=IDLE_RED&&!hid.includes(x.c.id))
    .map(x=>`<div class="idle-warn"><span style="font-size:22px">⚠️</span><div>${x.c.avatar||'🐶'} ${esc(x.c.name)} sudah ${x.a.days} hari tidak membuka aplikasi<div class="sub" style="color:inherit;opacity:.8;font-weight:600">Terakhir: ${whenTxt(Math.max(x.a.seen||0,x.a.task||0))}</div></div><button class="ib" data-action="idle-hide" data-id="${x.c.id}" title="Tutup">✕</button></div>`).join('');
}
function pApproval(B){
  const ts=state.completions.filter(c=>c.status==='pending').sort((a,b)=>(b.createdAt?.seconds||0)-(a.createdAt?.seconds||0));
  const rs=state.redemptions.filter(r=>r.status==='pending');
  const ok=(a,id)=>`<div class="acts"><button class="ib ok" data-action="approve-${a}" data-id="${id}">✓</button><button class="ib no" data-action="reject-${a}" data-id="${id}">✕</button></div>`;
  B.innerHTML=idleWarn()+`<div class="sec">Tugas Menunggu (${ts.length})</div>`+(ts.length>1?`<button class="btn btn-primary" data-action="approve-all">✓ Setujui Semua (${ts.length}) • +${nf(ts.reduce((a,x)=>a+(state.tasks.find(t=>t.id===x.taskId)?.points||0)*(bdayOf(child(x.childId),x.date)?2:1),0))} poin</button><p class="sub" style="margin:-4px 0 8px">Setujui Semua memakai poin dasar (+ bonus streak bila berhak). Untuk bonus/hukuman/pengurangan, tekan ✓ satu per satu.</p>`:'')+(ts.length?ts.map(x=>{const c=child(x.childId),t=state.tasks.find(k=>k.id===x.taskId);return `<div class="row"><div class="row-icon">${c?.avatar||'🐶'}</div><div class="row-body">${esc(x.taskName)}<div class="sub">${esc(c?.name||'?')} • ${x.date} • +${t?.points??0} poin${bdayOf(c,x.date)?'<span class="x2">🎂 ×2</span>':''}</div></div>${ok('task',x.id)}</div>`;}).join(''):`<div class="card t-mint" style="text-align:center">🎉 Tidak ada tugas menunggu.</div>`)
  +`<div class="sec">Tukar Hadiah (${rs.length})</div>`+(rs.length?rs.map(x=>{const c=child(x.childId);return `<div class="row"><div class="row-icon">${c?.avatar||'🐶'}</div><div class="row-body">${esc(x.rewardName)}<div class="sub">${esc(c?.name||'?')} • ${nf(x.cost)} poin</div></div>${ok('redemption',x.id)}</div>`;}).join(''):`<div class="card t-mint" style="text-align:center">✨ Tidak ada permintaan tukar.</div>`);
}
function curItems(){
  const {childId:c,day:d,mode}=state.ed,tpl=state.schedules[c]?.days?.[d]||[],ov=state.overrides[`${weekDate(d)}_${c}`];
  return [...(mode==='date'?(ov?.items||tpl):tpl)].sort(byStart);
}
function pSchedule(B){
  if(!state.children.length){B.innerHTML=`<div class="empty"><p>Tambahkan anak dulu di tab "Anak".</p></div>`;return;}
  if(!child(state.ed.childId))state.ed.childId=state.children[0].id;
  const {childId:cid,day,mode}=state.ed,dt=weekDate(day),ov=hasOv(cid,day);
  B.innerHTML=`<div class="tabs">${state.children.map(c=>`<button class="tab ${c.id===cid?'active':''}" data-action="sched-child" data-id="${c.id}">${c.avatar||'🐶'} ${esc(c.name)}</button>`).join('')}</div>
  <div class="tabs">${MON.map(d=>`<button class="tab ${d===day?'active':''}" data-action="sched-day" data-day="${d}">${DN[d].slice(0,3)}${hasOv(cid,d)?' •':''}</button>`).join('')}</div>
  <div class="card t-yellow"><b>Perubahan berlaku untuk:</b>
    <div class="seg" style="margin-top:8px"><button class="tab ${mode==='perm'?'active':''}" data-action="sched-mode" data-mode="perm">🔁 Permanen<br><span style="font-weight:600">setiap ${DN[day]}</span></button><button class="tab ${mode==='date'?'active':''}" data-action="sched-mode" data-mode="date">📌 Sekali saja<br><span style="font-weight:600">${DN[day]}, ${dt}</span></button></div>
    ${mode==='date'?(ov?`<p class="sub" style="margin-top:8px">Hari ini punya jadwal khusus.</p><button class="btn btn-warn btn-sm" style="margin-top:6px" data-action="reset-ov">↩ Kembali ke jadwal normal</button>`:`<p class="sub" style="margin-top:8px">Belum ada perubahan khusus. Edit apa saja di bawah akan jadi jadwal khusus tanggal ini, jadwal normal tidak berubah.</p>`):''}
  </div>
  <div class="sec">Jadwal ${DN[day]} — ${esc(child(cid).name)}</div>
  ${(()=>{const tk=myTasks(cid,day).filter(t=>toMin(t.time)!=null);return schedTable(curItems(),true,tk)+(tk.length?`<p class="sub" style="margin:-2px 0 8px">Baris berwarna = tugas berjam (hanya tampilan). Jam & poinnya diatur di tab 📝 Tugas.</p>`:'');})()}
  <button class="btn btn-primary" data-action="add-item">➕ Tambah Kegiatan</button>
  ${mode==='perm'&&curItems().length?`<button class="btn btn-ghost" data-action="copy-day">📋 Salin jadwal ${DN[day]} ke hari lain</button>`:''}`;
}
async function saveItems(items){
  const {childId:c,day:d,mode}=state.ed;
  if(mode==='date'){const dt=weekDate(d);await setDoc(fdoc('overrides',`${dt}_${c}`),{childId:c,date:dt,items,updatedAt:serverTimestamp()});}
  else await setDoc(fdoc('schedules',c),{days:{[d]:items},updatedAt:serverTimestamp()},{merge:true});
  toast('Jadwal disimpan','success');
}
function itemModal(id){
  const a=id?curItems().find(x=>x.id===id):null;
  openModal(`<h3>${a?'Edit':'Tambah'} Kegiatan</h3><p class="sub">${state.ed.mode==='perm'?'🔁 Berlaku permanen tiap '+DN[state.ed.day]:'📌 Hanya untuk '+weekDate(state.ed.day)}</p>
  <form id="form-item" autocomplete="off" data-id="${id||''}">
    <div class="two"><div><label>Mulai</label><input type="time" name="start" value="${a?.start||''}"></div><div><label>Selesai</label><input type="time" name="end" value="${a?.end||''}"></div></div>
    <label>Kegiatan</label><input name="title" required maxlength="80" value="${esc(a?.title||'')}" placeholder="Sekolah / Mengaji / Les">
    <label>Keterangan (opsional)</label><input name="notes" maxlength="100" value="${esc(a?.notes||'')}" placeholder="Bawa buku Iqro">
    <button type="submit" class="btn btn-primary" style="margin-top:16px">Simpan</button><button type="button" class="btn btn-ghost" data-action="close-modal">Batal</button></form>`);
}
function copyModal(){
  openModal(`<h3>Salin jadwal ${DN[state.ed.day]}</h3><p class="sub">Ke hari mana? (menimpa jadwal permanen hari itu)</p>
  <form id="form-copy" autocomplete="off">${MON.filter(d=>d!==state.ed.day).map(d=>`<label class="chk"><input type="checkbox" name="d" value="${d}">${DN[d]}</label>`).join('')}
  <button type="submit" class="btn btn-primary" style="margin-top:16px">Salin</button><button type="button" class="btn btn-ghost" data-action="close-modal">Batal</button></form>`);
}
function pTasks(B){
  B.innerHTML=`<button class="btn btn-primary" data-action="add-task">➕ Tambah Tugas</button><div class="sec">Daftar Tugas (${state.tasks.length})</div>`+(state.tasks.length?state.tasks.map(t=>`<div class="row"><div class="row-icon">${t.icon||'⭐'}</div><div class="row-body">${esc(t.name)}<div class="sub">+${t.points} poin${maxOf(t)>1?` • maks ${maxOf(t)}x/hari`:''}${t.days?.length&&t.days.length<7?` • 📅 ${daysLabel(t.days)}`:''}${isWeekly(t)?' • 🔥 streak mingguan':''}${toMin(t.time)!=null?` • 🕒 ${t.time}`:''} • ${t.forChild&&t.forChild!=='all'?esc(child(t.forChild)?.name||'?'):'Semua anak'}${t.active===false?' • nonaktif':''}</div></div><div class="acts"><button class="ib ok" data-action="edit-task" data-id="${t.id}">✎</button><button class="ib no" data-action="del-task" data-id="${t.id}">🗑</button></div></div>`).join(''):`<div class="empty"><p>Belum ada tugas.</p></div>`);
}
function pRewards(B){
  B.innerHTML=rpBox(null)+missionCard(true)+`<button class="btn btn-primary" data-action="add-reward">➕ Tambah Hadiah</button><div class="sec">Daftar Hadiah (${state.rewards.length})</div>`+(state.rewards.length?state.rewards.map(r=>`<div class="row"><div class="row-icon">${r.icon||'🎁'}</div><div class="row-body">${esc(r.name)}<div class="sub">${nf(r.cost)} poin (${rp(r.cost)})${r.active===false?' • nonaktif':''}</div></div><div class="acts"><button class="ib ok" data-action="edit-reward" data-id="${r.id}">✎</button><button class="ib no" data-action="del-reward" data-id="${r.id}">🗑</button></div></div>`).join(''):`<div class="empty"><p>Belum ada hadiah.</p></div>`);
}
function pChildren(B){
  B.innerHTML=`<div class="fid"><span class="sub" style="color:#ccc">ID Keluarga (untuk HP anak, tanpa PIN)</span><b data-action="copy-fid">${state.familyId}</b><span class="sub" style="color:#ccc">Ketuk untuk salin</span></div><button class="btn btn-primary" data-action="add-child">➕ Tambah Anak</button><button class="btn btn-secondary" data-action="letter-new">💌 Kirim Surat</button><div class="sec">Daftar Anak (${state.children.length})</div>`+state.children.map(c=>`<div class="row"><div class="row-icon" style="background:${c.color||'var(--soft)'}">${c.avatar||'🐶'}</div><div class="row-body">${esc(c.name)}${c.bday?`<span class="x2">🎂 ${isBday(c)?"hari ini!":bdayLabel(c.bday)}</span>`:""}<div class="sub">⭐ ${nf(c.balance)} poin${(k=>k.streak?` • 🔥 ${k.streak} hari`:'')(childStats(c.id))} • 🏅 ${myBadges(childStats(c.id)).length}${goalOf(c)?` • 🎯 ${esc(goalOf(c).name)} ${Math.min(100,Math.floor((c.balance||0)/goalOf(c).cost*100))}%`:''}</div>${activityLine(c.id)}</div><div class="acts"><button class="ib sf" style="font-weight:900" data-action="adjust-points" data-id="${c.id}" title="Tambah/kurangi poin">±</button><button class="ib ok" data-action="edit-child" data-id="${c.id}">✎</button><button class="ib no" data-action="del-child" data-id="${c.id}">🗑</button></div></div>`).join('')+sentLetters();
}
function pRecap(B){
  const off=state.recapWeek,w=weekRange(off);
  if(!state.children.length){B.innerHTML=`<div class="empty"><p>Tambahkan anak dulu di tab "Anak".</p></div>`;return;}
  B.innerHTML=`<div class="wk"><button class="ib sf" data-action="recap-week" data-d="-1">◀</button><b>${off===0?'Minggu ini':off===-1?'Minggu lalu':`${-off} minggu lalu`}<div class="sub">${w.label}</div></b><button class="ib sf" data-action="recap-week" data-d="1" ${off>=0?'disabled style="opacity:.3"':''}>▶</button></div>`
  +state.children.map(c=>{const s=weekStats(c.id,w);return `<div class="card">
    <div style="display:flex;align-items:center;gap:10px"><div class="child-avatar" style="width:44px;height:44px;font-size:28px;background:${c.color||'var(--soft)'}">${c.avatar||'🐶'}</div><div style="flex:1"><b style="font-size:17px">${esc(c.name)}</b><div class="sub">Saldo sekarang ⭐ ${nf(c.balance)}</div></div><b style="font-size:20px;color:var(${s.net<0?'--err':'--ok'})">${s.net>=0?'+':''}${s.net}</b></div>
    <div class="stat"><div><b>${s.approved}</b>tugas disetujui</div><div><b style="color:var(--ok)">+${s.earn+s.bonus}</b>poin masuk</div><div><b style="color:var(--err)">${s.redeem+s.penalty}</b>poin keluar</div></div>
    <div class="sub" style="font-weight:700">Tugas disetujui per hari</div>${daysRow(s.perDay,w)}
    ${s.top.length?`<div class="sub" style="font-weight:700;margin-top:8px">Paling sering</div>${s.top.map(([n,k])=>`<div class="mini"><span>${esc(n)}</span><b>${k}x</b></div>`).join('')}`:''}
    ${s.rewards.length?`<div class="sub" style="font-weight:700;margin-top:8px">Hadiah ditukar</div>${s.rewards.map(n=>`<div class="mini"><span>🎁 ${esc(n)}</span></div>`).join('')}`:''}
    ${s.manual.length?`<div class="sub" style="font-weight:700;margin-top:8px">Poin manual</div>${s.manual.map(x=>`<div class="mini"><span>${LICON[x.type]} ${esc(x.note)}</span><b>${x.delta>0?'+':''}${x.delta}</b></div>`).join('')}`:''}
    ${s.pending||s.rejected?`<p class="sub" style="margin-top:8px">${s.pending?`⏳ ${s.pending} menunggu persetujuan`:''}${s.pending&&s.rejected?' • ':''}${s.rejected?`✕ ${s.rejected} ditolak`:''}</p>`:''}
  </div>`;}).join('');
}
function adjustModal(cid){
  const c=child(cid);if(!c)return;
  const hist=state.ledger.filter(x=>x.childId===cid&&(x.type==='bonus'||x.type==='penalty')).sort((a,b)=>(b.createdAt?.seconds||0)-(a.createdAt?.seconds||0)).slice(0,5);
  openModal(`<h3>± Poin ${esc(c.name)}</h3><p class="sub">Saldo sekarang: ⭐ <b>${c.balance||0}</b></p>
  <form id="form-adjust" autocomplete="off" data-id="${cid}">
    <div class="seg" style="margin-top:10px"><button type="button" class="tab active" data-pick="kind" data-v="bonus">🎉 Bonus<br><span style="font-weight:600">tambah poin</span></button><button type="button" class="tab" data-pick="kind" data-v="penalty">⚠️ Kurangi<br><span style="font-weight:600">potong poin</span></button></div>
    <input type="hidden" name="kind" value="bonus">
    <label>Jumlah poin</label><input name="amount" type="number" min="1" max="999" required inputmode="numeric" placeholder="5">
    <label>Alasan (dilihat anak)</label><input name="note" required maxlength="60" placeholder="Membantu adik / Lupa merapikan">
    <button type="submit" class="btn btn-primary" style="margin-top:16px">Simpan</button><button type="button" class="btn btn-ghost" data-action="close-modal">Batal</button></form>
  ${hist.length?`<div class="sec">Poin manual terakhir</div>${hist.map(x=>`<div class="mini"><span>${LICON[x.type]} ${esc(x.note)}</span><b>${x.delta>0?'+':''}${x.delta}</b></div>`).join('')}`:''}`);
}
async function adjustPoints(cid,kind,amount,note){
  const c=child(cid),n=parseInt(amount,10);
  if(!c)throw new Error('Anak tidak ditemukan');
  if(!(n>0))throw new Error('Jumlah poin harus lebih dari 0');
  if(!note)throw new Error('Isi alasannya dulu');
  const delta=kind==='penalty'?-n:n;
  if(delta<0&&(c.balance||0)+delta<0)throw new Error(`Poin ${c.name} hanya ${c.balance||0}, tidak bisa dikurangi ${n}`);
  const b=writeBatch(db);
  b.update(fdoc('children',cid),{balance:increment(delta)});
  b.set(doc(fcol('ledger')),{childId:cid,delta,type:kind==='penalty'?'penalty':'bonus',note,refId:'manual',createdAt:serverTimestamp()});
  await b.commit();
  closeModal();toast(delta>0?`🎉 +${n} poin untuk ${c.name}`:`⚠️ ${c.name} −${n} poin`,'success');
}
function pMore(B){
  const t=getTheme();
  B.innerHTML=(installEvt?`<button class="btn btn-primary" data-action="install-app">📲 Install aplikasi di HP ini</button>`:'')+`<div class="card"><b>🎨 Tampilan</b><div class="seg" style="margin-top:8px">${[['light','☀️ Terang'],['dark','🌙 Gelap'],['auto','📱 Ikuti HP']].map(([k,n])=>`<button class="tab ${t===k?'active':''}" data-action="set-theme" data-v="${k}">${n}</button>`).join('')}</div><p class="sub" style="margin-top:6px">Berlaku di HP ini saja.</p></div>
  <div class="card"><b>✨ Animasi</b><div class="seg" style="margin-top:8px">${[['on','🐰 Hidup'],['off','⏸️ Mati']].map(([k,n])=>`<button class="tab ${animPref()===k?'active':''}" data-action="set-anim" data-v="${k}">${n}</button>`).join('')}</div><p class="sub" style="margin-top:6px">Kelinci jalan-jalan, kembang api kecil, dan animasi saldo di halaman anak. Matikan bila HP terasa lambat. Berlaku di HP ini saja.</p></div>
  <div class="card"><b>🛡️ Hari Bebas Streak</b><p class="sub" style="margin:4px 0 8px">Khusus untuk hari ketika aplikasi bermasalah (error atau tidak bisa dibuka). Tanggal di sini dilewati saat menghitung streak, jadi streak anak tidak putus.</p>
    ${(()=>{const all=(state.family?.streakSkip||[]).slice().sort().reverse(),why=state.family?.streakSkipWhy||{},mo=todayStr().slice(0,7);
      const row=d=>{const [y,m,dd]=d.split('-').map(Number);return `<div class="mini" style="align-items:center"><span>🛡️ ${new Date(y,m-1,dd).toLocaleDateString('id-ID',{weekday:'long',day:'numeric',month:'long',year:'numeric'})}<div class="sub">${esc(why[d]||'(tanpa alasan)')}</div></span><button class="ib no" data-action="skip-del" data-v="${d}" title="Hapus">✕</button></div>`;};
      const cur=all.filter(d=>d.startsWith(mo)),old=all.filter(d=>!d.startsWith(mo));
      return (cur.map(row).join('')||'<p class="sub">Belum ada tanggal bulan ini.</p>')
        +(old.length?(state.skipOpen?`<div class="sub" style="font-weight:800;margin-top:8px">Hari bebas streak sebelumnya</div>${old.map(row).join('')}<button class="btn btn-ghost btn-sm" data-action="skip-open">▲ Sembunyikan</button>`:`<button class="btn btn-ghost btn-sm" style="margin-top:8px" data-action="skip-open">▼ +${old.length} hari bebas streak sebelumnya</button>`):'');})()}
    <div style="display:flex;gap:8px;margin-top:10px"><input type="date" id="skip-date" max="${todayStr()}" value="${addDays(todayStr(),-1)}" style="margin:0;flex:1"></div>
    <div style="display:flex;gap:8px;margin-top:6px"><input id="skip-why" maxlength="60" placeholder="Alasan, mis. aplikasi error / akun GitHub disuspend" style="margin:0;flex:1"><button class="btn btn-primary btn-sm" style="width:auto" data-action="skip-add">➕ Tambah</button></div>
    <p class="sub" style="margin-top:6px">Hanya terlihat oleh orang tua. Anak tidak melihat daftar ini.</p></div>
  <div class="card t-pink"><b>${esc(state.family?.name||'Keluarga')}</b><div class="sub">ID: ${state.familyId}</div></div><button class="btn btn-secondary" data-action="change-family-name">✏️ Ganti Nama Keluarga</button><button class="btn btn-warn" data-action="change-pin">🔒 Ganti PIN Orang Tua</button><button class="btn btn-danger" data-action="reset-device">🚪 Keluar dari HP Ini</button>`;
}

/* ===== MODAL FORM ===== */
const grid=(list,sel,key)=>`<div class="avatar-grid">${list.map(i=>`<button type="button" class="avatar-btn ${i===sel?'selected':''}" data-pick="${key}" data-v="${i}">${i}</button>`).join('')}</div><input type="hidden" name="${key}" value="${sel}">`;
const ruleRow=(r={type:'bonus',when:'',pts:1})=>`<div class="rule ${r.type}" data-type="${r.type}"><span>${r.type==='bonus'?'🎉':'⚠️'} Jika</span><input class="rw" maxlength="50" placeholder="${r.type==='bonus'?'dikerjakan tanpa disuruh':'kurang rapi'}" value="${esc(r.when||'')}"><span class="mk">maka ${r.type==='bonus'?'+':'−'}</span><input class="rp" type="number" min="1" max="99" inputmode="numeric" value="${r.pts||1}"><button type="button" class="ib no" data-action="del-rule" title="Hapus aturan">✕</button></div>`;
function readRules(){return [...$$('#rules .rule')].map(el=>({type:el.dataset.type==='penalty'?'penalty':'bonus',when:el.querySelector('.rw').value.trim(),pts:Math.min(99,Math.max(1,parseInt(el.querySelector('.rp').value,10)||1))})).filter(r=>r.when);}
function taskModal(id){
  const t=id?state.tasks.find(x=>x.id===id):null;
  openModal(`<h3>${t?'Edit':'Tambah'} Tugas</h3><form id="form-task" autocomplete="off" data-id="${id||''}">
  <label>Nama Tugas</label><input name="name" required maxlength="60" value="${esc(t?.name||'')}">
  <label>Ikon</label>${grid(TICONS,t?.icon||TICONS[0],'icon')}
  <label>Poin</label><input name="points" type="number" min="0" max="100" required value="${t?.points??1}">
  <div id="rules-box" style="display:${(t?.points??1)>=2?'':'none'}">
    <label>Aturan Bonus & Hukuman (opsional)</label>
    <p class="sub">Dipilih orang tua saat memverifikasi tugas. Kalimatnya akan dibaca anak sebagai alasan.</p>
    <div id="rules">${(t?.rules||[]).map(ruleRow).join('')}</div>
    <div class="seg" style="margin-top:6px"><button type="button" class="tab" data-action="add-rule" data-v="bonus">🎉 + Bonus</button><button type="button" class="tab" data-action="add-rule" data-v="penalty">⚠️ + Hukuman</button></div>
  </div>
  <label>Boleh dikerjakan berapa kali sehari?</label><input name="maxPerDay" type="number" min="1" max="10" required value="${maxOf(t)}">
  <p class="sub">Isi 1 jika cukup sekali sehari. Contoh: "Minum air" bisa 8 kali, poin didapat tiap kali disetujui.</p>
  <label>Jam muncul di "Hari Ini" (opsional)</label><input name="time" type="time" value="${t?.time||''}">
  <p class="sub">Jika diisi, tugas tampil di jadwal Hari Ini anak pada jam tersebut lengkap dengan tombol Selesai. Kosongkan bila tidak terikat jam.</p>
  <label>Hari aktif</label>
  <div class="dchips" id="task-days">${MON.map(k=>`<button type="button" class="dchip ${taskOn(t,k)?'on':''}" data-action="day-tog" data-v="${k}">${DN[k].slice(0,3)}</button>`).join('')}</div>
  <div class="dpre"><button type="button" data-action="day-preset" data-v="all">Setiap hari</button><button type="button" data-action="day-preset" data-v="weekday">Senin–Jumat</button><button type="button" data-action="day-preset" data-v="weekend">Sabtu–Minggu</button></div>
  <p class="sub">Tugas hanya muncul (di Hari Ini, jadwal, dan pengingat) pada hari yang dipilih. Hari libur tugas tidak memutus streak.</p>
  <label>Jenis streak</label><select name="streakMode"><option value="daily" ${!isWeekly(t)?'selected':''}>🔥 Harian: bonus +${BONUS_D}/hari mulai hari ke-${STREAK_MIN}</option><option value="weekly" ${isWeekly(t)?'selected':''}>📅 Mingguan: bonus +${BONUS_W}/minggu mulai minggu ke-${STREAK_MIN_W}</option></select>
  <p class="sub">Mingguan cocok untuk tugas yang hanya muncul 1–2 hari per minggu. Satu minggu dihitung bila semua hari aktifnya selesai.</p>
  <label>Untuk</label><select name="forChild"><option value="all">Semua anak</option>${state.children.map(c=>`<option value="${c.id}" ${t?.forChild===c.id?'selected':''}>${esc(c.name)}</option>`).join('')}</select>
  <label class="chk"><input type="checkbox" name="active" ${t?.active!==false?'checked':''}>Aktif</label>
  <button type="submit" class="btn btn-primary" style="margin-top:16px">Simpan</button><button type="button" class="btn btn-ghost" data-action="close-modal">Batal</button></form>`);
}
function rewardModal(id){
  const r=id?state.rewards.find(x=>x.id===id):null;
  openModal(`<h3>${r?'Edit':'Tambah'} Hadiah</h3><form id="form-reward" autocomplete="off" data-id="${id||''}">
  <label>Nama Hadiah</label><input name="name" required maxlength="60" value="${esc(r?.name||'')}">
  <label>Ikon</label>${grid(RICONS,r?.icon||RICONS[0],'icon')}
  <label>Harga (poin)</label><input name="cost" type="number" min="1" max="999999" required inputmode="numeric" value="${r?.cost??10}"><p class="sub">Maksimal 999.999 poin.</p>
  <label class="chk"><input type="checkbox" name="active" ${r?.active!==false?'checked':''}>Aktif</label>
  <button type="submit" class="btn btn-primary" style="margin-top:16px">Simpan</button><button type="button" class="btn btn-ghost" data-action="close-modal">Batal</button></form>`);
}
function childModal(id){
  const c=id?child(id):null;
  openModal(`<h3>${c?'Edit':'Tambah'} Anak</h3><form id="form-child" autocomplete="off" data-id="${id||''}">
  <label>Nama Anak</label><input name="name" required maxlength="20" value="${esc(c?.name||'')}">
  <label>Avatar</label>${grid(ANIMALS,c?.avatar||ANIMALS[0],'avatar')}
  <label>Warna</label><div class="color-grid">${COLORS.map(x=>`<button type="button" class="color-btn ${x===(c?.color||COLORS[0])?'selected':''}" style="background:${x}" data-pick="color" data-v="${x}"></button>`).join('')}</div><input type="hidden" name="color" value="${c?.color||COLORS[0]}">
  <label>🎂 Tanggal lahir (opsional)</label><div class="two"><div><select name="bd"><option value="">Tanggal</option>${Array.from({length:31},(_,i)=>String(i+1).padStart(2,'0')).map(x=>`<option value="${x}" ${c?.bday?.slice(3)===x?'selected':''}>${+x}</option>`).join('')}</select></div><div><select name="bm"><option value="">Bulan</option>${MONTHS.map((m,i)=>{const x=String(i+1).padStart(2,'0');return `<option value="${x}" ${c?.bday?.slice(0,2)===x?'selected':''}>${m}</option>`;}).join('')}</select></div></div>
  <p class="sub">Tahun tidak perlu. Di hari ulang tahun ada perayaan dan semua poin tugas jadi ×2.</p>
  ${c?`<label>🎯 Target tabungan</label><select name="goal"><option value="">— Tidak ada —</option>${state.rewards.filter(r=>r.active!==false).map(r=>`<option value="${r.id}" ${c.goalRewardId===r.id?'selected':''}>${r.icon||'🎁'} ${esc(r.name)} (${nf(r.cost)})</option>`).join('')}</select><p class="sub">Anak juga bisa memilih sendiri dari tab Hadiah.</p>`:''}
  <button type="submit" class="btn btn-primary" style="margin-top:16px">Simpan</button><button type="button" class="btn btn-ghost" data-action="close-modal">Batal</button></form>`);
}

/* ===== AKSI POIN ===== */
/* ===== PENGINGAT DI DALAM APP (hanya saat app terbuka di mode anak) =====
   1) tugas berjam yang sampai waktunya  2) kegiatan jadwal yang dimulai  3) jadwal hari ini diubah orang tua */
const REM={key:null,seen:new Set(),base:null,cid:null}; // cid: anak terakhir di HP ini (pengingat tetap jalan walau app kembali ke halaman awal karena diam)
const schedSig=items=>JSON.stringify(items.map(a=>[a.id,a.start||'',a.end||'',a.title||'',a.notes||'']));
const remChild=()=>state.role==='child'?child(state.childId):state.role===null&&REM.cid?child(REM.cid):null;
function remInit(){
  const c=remChild();if(!c)return;REM.cid=c.id;
  const nm=nowMin(),d=todayStr();REM.key=c.id+d;REM.seen=new Set();
  // yang waktunya sudah lewat saat app dibuka tidak dimunculkan (agar tidak menumpuk)
  myTasks(c.id).forEach(t=>{const m=toMin(t.time);if(m!=null&&m<=nm)REM.seen.add('t'+t.id);});
  getSched(c.id,todayKey()).forEach(a=>{const m=toMin(a.start);if(m!=null&&m<=nm)REM.seen.add('a'+a.id+a.start);});
  REM.base=getSched(c.id,todayKey());
}
function pushPop(f){popQ.push(f);if(!modalOpen())nextPop();}
function remTick(){
  if(document.hidden)return;
  const c=remChild();if(!c)return;
  if(REM.key!==c.id+todayStr()){remInit();return;}
  const nm=nowMin(),d=todayStr(),items=getSched(c.id,todayKey());
  // 3) jadwal hari ini berubah
  if(REM.base&&schedSig(items)!==schedSig(REM.base)){
    const old=REM.base;REM.base=items;
    items.forEach(a=>{const m=toMin(a.start);if(m!=null&&m<=nm)REM.seen.add('a'+a.id+a.start);});
    pushPop(()=>schedChangedPop(c,old,items));
  }
  // 2) kegiatan yang baru dimulai (ambil yang paling akhir bila beberapa sekaligus)
  const started=items.filter(a=>{const m=toMin(a.start);return m!=null&&m<=nm&&!REM.seen.has('a'+a.id+a.start);});
  started.forEach(a=>REM.seen.add('a'+a.id+a.start));
  if(started.length){const a=started.sort(byStart).pop();pushPop(()=>activityPop(a));}
  // 1) tugas berjam yang sampai waktunya dan belum dikerjakan
  myTasks(c.id).forEach(t=>{const m=toMin(t.time);if(m==null||m>nm||REM.seen.has('t'+t.id))return;REM.seen.add('t'+t.id);
    const xs=getComps(c.id,t.id,d);if(xs.length>=maxOf(t)||xs.some(x=>x.status==='pending'))return;
    pushPop(()=>taskDuePop(c,t));});
}
setInterval(remTick,20000);
document.addEventListener('visibilitychange',()=>{if(!document.hidden&&remChild())remInit();}); // kembali dari latar belakang: jangan munculkan yang terlewat
function taskDuePop(c,t){
  const xs=getComps(c.id,t.id,todayStr());if(xs.length>=maxOf(t)){nextPop();return;} // sudah dikerjakan sementara menunggu antrean
  openModal(`<div style="text-align:center"><div class="rem-ic pulse">${t.icon||'⭐'}</div><h3>${esc(c.name)}, waktunya ${esc(t.name)}!</h3>
    <p class="sub">⏰ ${t.time} • <b style="color:var(--pri)">+${t.points} poin</b> menunggumu</p></div>
    <button class="btn btn-primary" style="margin-top:14px" data-action="rem-done" data-id="${t.id}" data-cid="${c.id}">✓ Sudah selesai</button>
    <button class="btn btn-ghost" data-action="news-ok">Nanti saja</button>`);
}
function activityPop(a){
  openModal(`<div style="text-align:center"><div class="rem-ic">⏰</div><p class="sub" style="font-weight:800">Sekarang waktunya</p><h3 style="font-size:24px">${esc(a.title)}</h3>
    <p class="sub">${a.start}${a.end?` – ${a.end}`:''}</p>${a.notes?`<div class="cheer">📝 ${esc(a.notes)}</div>`:''}</div>
    <button class="btn btn-primary" style="margin-top:14px" data-action="news-ok">Oke! 👍</button>`);
}
function schedChangedPop(c,old,items){
  const om=new Map(old.map(a=>[a.id,a])),nm=new Set(items.map(a=>a.id));
  const rows=[...items.map(a=>{const o=om.get(a.id),k=!o?'new':(o.start!==a.start||o.end!==a.end||o.title!==a.title||(o.notes||'')!==(a.notes||''))?'mod':'';return {a,k};}),
    ...old.filter(a=>!nm.has(a.id)).map(a=>({a,k:'gone'}))].sort((x,y)=>(toMin(x.a.start)??9999)-(toMin(y.a.start)??9999));
  const tag={new:'BARU',mod:'DIUBAH',gone:'DIHAPUS'};
  openModal(`<div style="text-align:center"><div class="rem-ic">📝</div><h3>Jadwal hari ini diubah</h3><p class="sub">Ayah/Ibu baru saja mengubah jadwalmu hari ini.</p></div>
    <div style="margin-top:10px">${rows.map(({a,k})=>`<div class="chg ${k}"><span class="tm">${a.start||'-'}</span><span class="tt">${esc(a.title)}${a.notes&&k!=='gone'?`<div class="sub">${esc(a.notes)}</div>`:''}</span>${k?`<span class="tag">${tag[k]}</span>`:''}</div>`).join('')||'<p class="sub">Jadwal hari ini dikosongkan.</p>'}</div>
    <button class="btn btn-primary" style="margin-top:14px" data-action="rem-sched">Lihat jadwal hari ini</button><button class="btn btn-ghost" data-action="news-ok">Oke</button>`);
}
async function completeTask(tid,fx){
  const c=child(state.childId),t=state.tasks.find(x=>x.id===tid),d=todayStr();
  if(!c||!t)return;
  if(getComps(c.id,tid,d).length>=maxOf(t))throw new Error('Tugas ini sudah cukup untuk hari ini');
  // 🎆 rayakan langsung; "semua beres" dihitung sebelum data baru masuk
  celebrate(fx,c,myTasks(c.id).every(k=>getComps(c.id,k.id,d).length+(k.id===tid?1:0)>=maxOf(k)));
  await setDoc(doc(fcol('completions')),{childId:c.id,taskId:tid,taskName:t.name,date:d,status:'pending',createdAt:serverTimestamp()});
  toast('Terkirim! Menunggu persetujuan','success');
}
async function redeem(rid){
  const c=child(state.childId),r=state.rewards.find(x=>x.id===rid);
  if(!c||!r)return;
  if((c.balance||0)<r.cost)throw new Error('Poin belum cukup');
  if(state.redemptions.find(x=>x.childId===c.id&&x.rewardId===rid&&x.status==='pending'))throw new Error('Sudah ada permintaan yang sama');
  await setDoc(doc(fcol('redemptions')),{childId:c.id,rewardId:rid,rewardName:r.name,cost:r.cost,status:'pending',createdAt:serverTimestamp()});
  toast('Permintaan dikirim!','success');
}
// tambahkan satu persetujuan ke batch; kembalikan poinnya
// adj: daftar penyesuaian [{label, delta}] dari aturan bonus/hukuman atau potongan manual
function addApproval(b,x,adj=[]){
  const base=state.tasks.find(t=>t.id===x.taskId)?.points||0; // poin diambil dari data tugas, bukan dari anak
  if(bdayOf(child(x.childId),x.date)&&!adj.some(a=>a.bday)){const ba=bdayAdj(base,adj);if(ba.delta>0)adj=[...adj,ba];} // 🎂 ulang tahun: ×2
  const pts=Math.max(0,base+adj.reduce((a,k)=>a+k.delta,0));
  b.update(fdoc('completions',x.id),{status:'approved',points:pts,base,adj,reviewedAt:serverTimestamp()});
  if(pts>0){b.update(fdoc('children',x.childId),{balance:increment(pts)});b.set(doc(fcol('ledger')),{childId:x.childId,delta:pts,type:'earn',note:x.taskName,base,adj,refId:x.id,createdAt:serverTimestamp()});}
  return pts;
}
function reviewModal(id){
  const x=state.completions.find(k=>k.id===id),t=state.tasks.find(k=>k.id===x?.taskId),c=child(x?.childId);
  if(!x||!t)return;
  const base=t.points||0,rules=t.rules||[];
  const rr=(type,title)=>{const ls=rules.map((r,i)=>({...r,i})).filter(r=>r.type===type);return ls.length?`<div class="sec" style="margin-top:12px">${title}</div>${ls.map(r=>`<label class="chk rchk ${type}"><input type="checkbox" name="rule" value="${r.i}">${type==='bonus'?'🎉':'⚠️'} Jika ${esc(r.when)}<b>${type==='bonus'?'+':'−'}${r.pts}</b></label>`).join('')}`:'';};
  openModal(`<h3>${t.icon||'⭐'} ${esc(x.taskName)}</h3><p class="sub">${c?.avatar||''} ${esc(c?.name||'?')} • ${x.date} • poin dasar <b>+${base}</b></p>
  <form id="form-review" autocomplete="off" data-id="${id}">
    ${rr('bonus','🎉 Bonus')}${rr('penalty','⚠️ Hukuman')}
    ${(()=>{const sb=streakBonusFor(x);return sb.ok?`<div class="sec" style="margin-top:12px">🔥 Streak</div><label class="chk rchk skl"><input type="checkbox" name="streak" value="${sb.n}" checked>🔥 Streak ${sb.n} ${sb.unit} berturut-turut<b>+${sb.pts}</b></label>`
      :sb.partial?`<p class="sub" style="margin-top:10px">🔥 Streak mingguan ${sb.prev} minggu • minggu ini belum lengkap, bonus dihitung saat semua hari minggu ini disetujui</p>`
      :sb.prev?`<p class="sub" style="margin-top:10px">🔥 Streak saat ini ${sb.prev} ${sb.unit}${sb.n<sb.min?` • bonus +${sb.pts}/${sb.unit} mulai ${sb.unit} ke-${sb.min}`:''}</p>`:'';})()}
    <p class="sub" id="streak-warn" style="display:none;color:var(--nofg);font-weight:800">⚠️ Ada pengurangan nilai: streak tugas ini akan PUTUS dan bonus streak tidak diberikan.</p>
    ${base>1?`<div class="sec" style="margin-top:12px">✂️ Kurangi poin (opsional)</div>
    <div style="display:flex;gap:8px"><input name="cut" type="number" min="0" max="${base-1}" value="0" inputmode="numeric" style="width:80px;flex:none"><input name="cutWhy" maxlength="60" placeholder="Alasan, mis. belum selesai semua"></div>
    <p class="sub">Maksimal ${base-1} poin. Untuk tidak memberi poin sama sekali, pakai tombol ✕ Tolak.</p>`:''}
    <div class="rv-total">Poin yang diterima <b id="rv-sum">+${base}</b></div>
    <button type="submit" class="btn btn-primary" style="margin-top:12px">✓ Setujui</button><button type="button" class="btn btn-ghost" data-action="close-modal">Batal</button>
  </form>`);  $('#rv-sum').textContent='+'+reviewAdj($('#form-review')).sum; // total awal sudah termasuk bonus streak
}
function reviewAdj(f){
  const x=state.completions.find(k=>k.id===f.dataset.id),t=state.tasks.find(k=>k.id===x?.taskId),rules=t?.rules||[],base=t?.points||0;
  const adj=[...f.querySelectorAll('input[name=rule]:checked')].map(el=>rules[+el.value]).filter(Boolean).map(r=>({label:r.when,delta:r.type==='bonus'?r.pts:-r.pts}));
  const cut=Math.min(Math.max(0,parseInt(f.cut?.value,10)||0),Math.max(0,base-1)),why=(f.cutWhy?.value||'').trim();
  if(cut>0)adj.push({label:why,delta:-cut,manual:true});
  const neg=adj.some(a=>a.delta<0),sk=f.querySelector('input[name=streak]');
  if(sk){if(neg){if(sk.checked)sk.dataset.auto='1';sk.checked=false;sk.disabled=true;}else{sk.disabled=false;if(sk.dataset.auto){sk.checked=true;delete sk.dataset.auto;}}}
  const sw=f.querySelector('#streak-warn');if(sw)sw.style.display=neg&&streakBefore(x.childId,x.taskId,x.date)>0?'':'none';
  if(sk&&sk.checked&&!neg){const sb=streakBonusFor(x);if(sb.ok)adj.push(streakAdj(sb));}
  if(bdayOf(child(x.childId),x.date)){const ba=bdayAdj(base,adj);if(ba.delta>0)adj.push(ba);}
  return {adj,base,cut,why,sum:Math.max(0,base+adj.reduce((a,k)=>a+k.delta,0))};
}
async function approveTask(id){
  const x=state.completions.find(k=>k.id===id);
  if(!x||x.status!=='pending')return;
  if((state.tasks.find(t=>t.id===x.taskId)?.points||0)>1||streakBonusFor(x).ok){reviewModal(id);return;} // tugas ≥2 poin / berhak streak: verifikasi dulu
  const b=writeBatch(db),pts=addApproval(b,x);
  await b.commit();toast('Disetujui! +'+pts+' poin','success');
}
async function approveAll(){
  const ps=state.completions.filter(c=>c.status==='pending');
  if(!ps.length)return;
  if(!confirm(`Setujui semua ${ps.length} tugas yang menunggu?`))return;
  let tot=0;
  const given=new Set(),extra=new Set(); // given: cegah bonus dobel per tugas & satuan; extra: tanggal yang ikut disetujui di proses ini
  ps.sort((a,b)=>a.date.localeCompare(b.date));
  for(let i=0;i<ps.length;i+=100){const b=writeBatch(db);ps.slice(i,i+100).forEach(x=>{const t=state.tasks.find(k=>k.id===x.taskId),k=x.childId+x.taskId+(t?unitOf(t,x.date):x.date),sb=streakBonusFor(x,extra);const adj=sb.ok&&!given.has(k)?[streakAdj(sb)]:[];if(adj.length)given.add(k);tot+=addApproval(b,x,adj);extra.add(`${x.childId}|${x.taskId}|${x.date}`);});await b.commit();} // batas batch Firestore 500 operasi
  toast(`✓ ${ps.length} tugas disetujui • +${nf(tot)} poin`,'success');
}
async function approveRedemption(id){
  const r=state.redemptions.find(k=>k.id===id);
  if(!r||r.status!=='pending')return;
  const rw=state.rewards.find(k=>k.id===r.rewardId),cost=rw?.cost??r.cost;
  if((child(r.childId)?.balance||0)<cost)throw new Error('Poin anak tidak cukup');
  const b=writeBatch(db);
  b.update(fdoc('redemptions',id),{status:'approved',reviewedAt:serverTimestamp()});
  b.update(fdoc('children',r.childId),{balance:increment(-cost)});
  b.set(doc(fcol('ledger')),{childId:r.childId,delta:-cost,type:'redeem',note:r.rewardName,refId:id,createdAt:serverTimestamp()});
  await b.commit();toast('Hadiah disetujui!','success');
}
const reject=async(col,id)=>{await updateDoc(fdoc(col,id),{status:'rejected',reviewedAt:serverTimestamp()});toast('Ditolak','error');};
async function del(col,id){if(!confirm('Hapus item ini?'))return;await deleteDoc(fdoc(col,id));toast('Dihapus','success');}

/* ===== EVENT ===== */
document.body.addEventListener('change',e=>{
  if(e.target.dataset?.change==='week-day'){state.weekDay=e.target.value;renderChild();}
});
document.body.addEventListener('input',e=>{
  const f=e.target.closest('form');if(!f)return;
  if(f.id==='form-task'&&e.target.name==='points'){const box=$('#rules-box');if(box)box.style.display=(parseInt(e.target.value,10)||0)>=2?'':'none';}
  if(f.id==='form-review'){const r=reviewAdj(f);$('#rv-sum').textContent='+'+r.sum;}
});
document.body.addEventListener('click',async e=>{
  const pk=e.target.closest('[data-pick]');
  if(pk){const k=pk.dataset.pick;$$(`#modal-content [data-pick="${k}"]`).forEach(b=>b.classList.toggle(b.classList.contains('tab')?'active':'selected',b===pk));$(`#modal-content input[name="${k}"]`).value=pk.dataset.v;return;}
  const el=e.target.closest('[data-action]');if(!el)return;
  const a=el.dataset.action,id=el.dataset.id;
  try{
    switch(a){
      case 'go-create':showScreen('screen-create');break;
      case 'go-join':showScreen('screen-join');break;
      case 'back':state.pending=null;showScreen('screen-onboarding');break;
      case 'close-modal-bg':if(e.target.id==='modal-root')closeModal();break;
      case 'close-modal':closeModal();break;
      case 'child-tab':state.childTab=el.dataset.tab;renderChild();break;
      case 'parent-tab':state.parentTab=el.dataset.tab;renderParent();break;
      case 'land-parent':openModal(`<h3 style="text-align:center">🔒 PIN Orang Tua</h3><form id="form-plogin" autocomplete="off"><input name="pin" type="text" class="pin" autocomplete="off" autocorrect="off" autocapitalize="off" spellcheck="false" data-lpignore="true" data-1p-ignore inputmode="numeric" pattern="[0-9]{4,6}" required maxlength="6" placeholder="••••" autofocus><button type="submit" class="btn btn-primary">Masuk</button><button type="button" class="btn btn-ghost" data-action="close-modal">Batal</button></form>`,{center:true});{const i=$('#modal-content input[name="pin"]');i.focus();}break;
      case 'land-child':renderPick();showScreen('screen-pick-child');break;
      case 'pick-child':enterChild(id);break;
      case 'go-landing':goLanding();break;
      case 'add-rule':$('#rules').insertAdjacentHTML('beforeend',ruleRow({type:el.dataset.v,when:'',pts:1}));$('#rules .rule:last-child .rw').focus();break;
      case 'del-rule':el.closest('.rule').remove();break;
      case 'news-ok':closeModal();break;
      case 'skip-add':{const d=$('#skip-date')?.value,why=($('#skip-why')?.value||'').trim();if(!d)throw new Error('Pilih tanggalnya dulu');if(d>todayStr())throw new Error('Tanggal tidak boleh di masa depan');if(!why)throw new Error('Isi alasannya dulu, supaya nanti ingat kenapa');
        const cur=state.family?.streakSkip||[];if(cur.includes(d)){toast('Tanggal itu sudah ada');break;}
        await updateDoc(doc(db,'families',state.familyId),{streakSkip:[...cur,d].sort(),streakSkipWhy:{...(state.family?.streakSkipWhy||{}),[d]:why}});toast('🛡️ Hari bebas streak ditambahkan','success');break;}
      case 'skip-del':{const v=el.dataset.v,cur=state.family?.streakSkip||[],w={...(state.family?.streakSkipWhy||{})};delete w[v];await updateDoc(doc(db,'families',state.familyId),{streakSkip:cur.filter(x=>x!==v),streakSkipWhy:w});toast('Tanggal dihapus');break;}
      case 'skip-open':state.skipOpen=!state.skipOpen;renderParent();break;
      case 'points-view':state.pointsView=el.dataset.v;state.histDays=14;renderChild();break;
      case 'hist-filter':state.histFilter=el.dataset.v;state.histDays=14;renderChild();break;
      case 'hist-more':state.histDays=(state.histDays||14)+14;renderChild();break;
      case 'day-tog':el.classList.toggle('on');break;
      case 'day-preset':{const on=el.dataset.v==='weekday'?WEEKDAYS:el.dataset.v==='weekend'?WEEKEND:MON;$$('#task-days .dchip').forEach(b=>b.classList.toggle('on',on.includes(b.dataset.v)));break;}
      case 'week-today':state.weekDay=todayKey();renderChild();break;
      case 'replay-streak':{const c=child(state.childId);const evs=childNews(c,Date.now()/1000-14*86400).filter(n=>n.streak).map(n=>n.streak).slice(0,5);if(evs.length)streakPop(c,evs);break;}
      case 'install-app':if(installEvt){installEvt.prompt();const r=await installEvt.userChoice;installEvt=null;renderParent();if(r.outcome==='accepted')toast('Aplikasi di-install!','success');}break;
      case 'exit-app':exitAsk=false;$('#modal-root').classList.remove('active');history.back();setTimeout(()=>{try{window.close();}catch{}},150);setTimeout(()=>{if(!document.hidden){armBack();toast('Tutup aplikasi dari layar HP ya');}},600);break;
      case 'toggle-theme':setTheme(isDark()?'light':'dark');break;
      case 'set-theme':setTheme(el.dataset.v);break;
      case 'recap-week':state.recapWeek=Math.min(0,state.recapWeek+parseInt(el.dataset.d,10));renderParent();break;
      case 'adjust-points':adjustModal(id);break;
      case 'complete-task':{const r=el.getBoundingClientRect();await completeTask(id,{x:r.left+r.width/2,y:r.top+r.height/2});break;}
      case 'rem-done':{const cid=el.dataset.cid,r=el.getBoundingClientRect();closeModal();popQ=[];if(state.role!=='child'||state.childId!==cid)enterChild(cid);await completeTask(id,{x:r.left+r.width/2,y:r.top});break;}
      case 'bunny':bunnyTap();break;
      case 'letter-open':case 'letter-again':{const c=child(state.childId),l=(state.family?.letters||[]).find(k=>k.id===id);if(c&&l)letterView(c,l,a==='letter-again');break;}
      case 'letter-new':letterModal();break;
      case 'letter-del':if(confirm('Hapus surat ini? Anak tidak akan bisa membacanya lagi.')){await updateDoc(doc(db,'families',state.familyId),{letters:(state.family?.letters||[]).filter(l=>l.id!==id)});toast('Surat dihapus');}break;
      case 'set-anim':try{localStorage.setItem('pmkAnim',el.dataset.v);}catch{}renderParent();toast(el.dataset.v==='on'?'✨ Animasi dihidupkan':'Animasi dimatikan');break;
      case 'rem-sched':closeModal();if(state.role!=='child'&&REM.cid)enterChild(REM.cid);else{state.childTab='today';renderChild();}break;
      case 'redeem-reward':await redeem(id);break;
      case 'approve-task':await approveTask(id);break;
      case 'idle-hide':{const k='pmkIdleHide_'+todayStr();let h=[];try{h=JSON.parse(localStorage.getItem(k)||'[]');}catch{}h.push(id);try{localStorage.setItem(k,JSON.stringify(h));}catch{}renderParent();break;}
      case 'approve-all':await approveAll();break;
      case 'set-goal':await setGoal(state.childId,id);break;
      case 'mission-edit':missionModal();break;
      case 'mission-finish':await finishMission();break;
      case 'mission-cancel':if(confirm('Batalkan misi ini? Poin anak tidak terpengaruh.')){await updateDoc(doc(db,'families',state.familyId),{mission:null});toast('Misi dibatalkan');}break;
      case 'reject-task':await reject('completions',id);break;
      case 'approve-redemption':await approveRedemption(id);break;
      case 'reject-redemption':await reject('redemptions',id);break;
      case 'sched-child':state.ed.childId=id;renderParent();break;
      case 'sched-day':state.ed.day=el.dataset.day;renderParent();break;
      case 'sched-mode':state.ed.mode=el.dataset.mode;renderParent();break;
      case 'add-item':itemModal();break;
      case 'edit-item':itemModal(id);break;
      case 'del-item':if(confirm('Hapus kegiatan ini dari jadwal?'))await saveItems(curItems().filter(x=>x.id!==id));break;
      case 'reset-ov':await deleteDoc(fdoc('overrides',`${weekDate(state.ed.day)}_${state.ed.childId}`));toast('Kembali ke jadwal normal','success');break;
      case 'copy-day':copyModal();break;
      case 'add-task':taskModal();break;
      case 'edit-task':taskModal(id);break;
      case 'del-task':await del('tasks',id);break;
      case 'add-reward':rewardModal();break;
      case 'edit-reward':rewardModal(id);break;
      case 'del-reward':await del('rewards',id);break;
      case 'add-child':childModal();break;
      case 'edit-child':childModal(id);break;
      case 'del-child':await del('children',id);break;
      case 'copy-fid':try{await navigator.clipboard.writeText(state.familyId);toast('ID disalin!','success');}catch{toast('Gagal salin','error');}break;
      case 'change-family-name':openModal(`<h3>Ganti Nama Keluarga</h3><form id="form-fname" autocomplete="off"><input name="name" required maxlength="40" value="${esc(state.family?.name||'')}"><button type="submit" class="btn btn-primary">Simpan</button><button type="button" class="btn btn-ghost" data-action="close-modal">Batal</button></form>`);break;
      case 'change-pin':openModal(`<h3>Ganti PIN</h3><form id="form-pin" autocomplete="off"><label>PIN Lama</label><input name="old" type="text" class="pin" autocomplete="off" autocorrect="off" autocapitalize="off" spellcheck="false" data-lpignore="true" data-1p-ignore inputmode="numeric" pattern="[0-9]{4,6}" required><label>PIN Baru</label><input name="new" type="text" class="pin" autocomplete="off" autocorrect="off" autocapitalize="off" spellcheck="false" data-lpignore="true" data-1p-ignore inputmode="numeric" pattern="[0-9]{4,6}" required><button type="submit" class="btn btn-primary" style="margin-top:12px">Simpan</button><button type="button" class="btn btn-ghost" data-action="close-modal">Batal</button></form>`);break;
      case 'reset-device':if(confirm('Keluar dari keluarga di HP ini? Data di cloud tidak hilang.')){localStorage.removeItem('animalRoutinePairing');location.reload();}break;
    }
  }catch(err){console.error(err);toast(err.message||'Terjadi kesalahan','error');}
});

document.body.addEventListener('submit',async e=>{
  e.preventDefault();
  const f=e.target,v=Object.fromEntries(new FormData(f)),fid=f.id,eid=f.dataset.id;
  try{
    if(fid==='form-create'){const pin=$('#c-pin').value;if(pin!==$('#c-pin2').value)throw new Error('PIN tidak sama');if(!/^\d{4,6}$/.test(pin))throw new Error('PIN harus 4-6 angka');await createFamily($('#c-fam').value.trim(),$('#c-name').value.trim(),pin);}
    else if(fid==='form-join')await joinFamily($('#j-fid').value);
    else if(fid==='form-plogin')await parentLogin(v.pin);
    else if(fid==='form-item'){
      let items=curItems();const it={id:eid||uid(),start:v.start||'',end:v.end||'',title:v.title.trim(),notes:(v.notes||'').trim()};
      items=eid?items.map(x=>x.id===eid?it:x):[...items,it];
      await saveItems(items.sort(byStart));closeModal();
    }
    else if(fid==='form-copy'){
      const days=new FormData(f).getAll('d');if(!days.length)throw new Error('Pilih minimal satu hari');
      const items=curItems(),cur={};days.forEach(d=>cur[d]=items);
      await setDoc(fdoc('schedules',state.ed.childId),{days:cur,updatedAt:serverTimestamp()},{merge:true});closeModal();toast('Jadwal disalin','success');
    }
    else if(fid==='form-task'){
      const pts=parseInt(v.points,10)||0;
      const days=[...$$('#task-days .dchip.on')].map(b=>b.dataset.v);if(!days.length)throw new Error('Pilih minimal satu hari aktif');
      const d={streakMode:v.streakMode==='weekly'?'weekly':'daily',days:days.length===7?[]:days,name:v.name.trim(),icon:v.icon,points:pts,rules:pts>=2?readRules():[],maxPerDay:maxOf({maxPerDay:v.maxPerDay}),time:toMin(v.time)!=null?v.time:'',forChild:v.forChild||'all',active:!!v.active};
      if(eid)await updateDoc(fdoc('tasks',eid),d);else await setDoc(doc(fcol('tasks')),{...d,sortOrder:state.tasks.length});
      closeModal();toast('Tugas disimpan','success');
    }
    else if(fid==='form-reward'){
      const d={name:v.name.trim(),icon:v.icon,cost:Math.min(999999,Math.max(1,parseInt(v.cost,10)||1)),active:!!v.active};
      if(eid)await updateDoc(fdoc('rewards',eid),d);else await setDoc(doc(fcol('rewards')),{...d,sortOrder:state.rewards.length});
      closeModal();toast('Hadiah disimpan','success');
    }
    else if(fid==='form-child'){
      const d={name:v.name.trim(),avatar:v.avatar,color:v.color,active:true};
      if(eid&&'goal' in v)d.goalRewardId=v.goal||null;
      if(!!v.bd!==!!v.bm)throw new Error('Pilih tanggal dan bulan lahir, atau kosongkan keduanya');
      if(v.bd&&v.bm){const dm=new Date(2024,+v.bm,0).getDate();if(+v.bd>dm)throw new Error(`${MONTHS[+v.bm-1]} hanya sampai tanggal ${dm}`);}
      d.bday=v.bd&&v.bm?`${v.bm}-${v.bd}`:null;
      if(eid)await updateDoc(fdoc('children',eid),d);else await setDoc(doc(fcol('children')),{...d,sortOrder:state.children.length,balance:0});
      closeModal();toast('Data anak disimpan','success');
    }
    else if(fid==='form-mission'){
      const old=state.family?.mission,tg=Math.min(999999,Math.max(1,parseInt(v.target,10)||1));
      await updateDoc(doc(db,'families',state.familyId),{mission:{name:v.name.trim(),icon:v.icon,target:tg,start:old?.start||Math.floor(Date.now()/1000)}});
      closeModal();toast(old?'Misi diperbarui':'🤝 Misi keluarga dimulai!','success');
    }
    else if(fid==='form-review'){
      const x=state.completions.find(k=>k.id===eid);if(!x||x.status!=='pending'){closeModal();return;}
      const r=reviewAdj(f);if(r.cut>0&&!r.why)throw new Error('Isi alasan pengurangan poin');
      const b=writeBatch(db),pts=addApproval(b,x,r.adj);await b.commit();closeModal();
      toast(`Disetujui! +${pts} poin${r.adj.length?` (dasar ${r.base})`:''}`,'success');
    }
    else if(fid==='form-letter'){
      const text=(v.text||'').trim();if(!text)throw new Error('Isi suratnya dulu');
      const l={id:uid(),to:v.to||'all',from:v.from||'Ayah',sticker:v.sticker||'❤️',text:text.slice(0,200),at:Math.floor(Date.now()/1000)};
      await updateDoc(doc(db,'families',state.familyId),{letters:[...(state.family?.letters||[]),l].slice(-30)});
      closeModal();toast('💌 Surat terkirim!','success');
    }
    else if(fid==='form-adjust')await adjustPoints(eid,v.kind,v.amount,(v.note||'').trim());
    else if(fid==='form-fname'){await updateDoc(doc(db,'families',state.familyId),{name:v.name.trim()});closeModal();toast('Nama diubah','success');}
    else if(fid==='form-pin'){
      if(!/^\d{4,6}$/.test(v.new))throw new Error('PIN baru harus 4-6 angka');
      const me=await getDoc(doc(db,'families',state.familyId,'devices',state.uid));
      if(me.data()?.pinHash!==await hashPin(v.old))throw new Error('PIN lama salah');
      const h=await hashPin(v.new);
      await updateDoc(doc(db,'families',state.familyId,'private','pin'),{hash:h});
      await updateDoc(doc(db,'families',state.familyId,'devices',state.uid),{pinHash:h});
      closeModal();toast('PIN diubah','success');
    }
  }catch(err){console.error(err);toast(err.message||'Gagal','error');}
});
</script>
</body>
</html>
