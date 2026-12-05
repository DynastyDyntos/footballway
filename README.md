git init                  # Инициализируем git в папке
git add .                 # Готовим все файлы к отправке
git commit -m "Первый коммит" # Фиксируем изменения
git branch -M main        # Называем главную ветку main
git remote add origin ВСТАВЬ_СЮДА_ССЫЛКУ_ИЗ_ШАГА_1 # Связываем с GitHub
git push -u origin main   # Отправляем код на GitHub (нокаут!)
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<title>Путь Футболиста — карьера легенды</title>
<link rel="stylesheet" media="print" onload="this.media='all'" href="https://cdn.jsdelivr.net/npm/@fontsource/unbounded@5.0.8/cyrillic-700.css">
<link rel="stylesheet" media="print" onload="this.media='all'" href="https://cdn.jsdelivr.net/npm/@fontsource/unbounded@5.0.8/cyrillic-900.css">
<link rel="stylesheet" media="print" onload="this.media='all'" href="https://cdn.jsdelivr.net/npm/@fontsource/rubik@5.0.18/cyrillic-400.css">
<link rel="stylesheet" media="print" onload="this.media='all'" href="https://cdn.jsdelivr.net/npm/@fontsource/rubik@5.0.18/cyrillic-500.css">
<link rel="stylesheet" media="print" onload="this.media='all'" href="https://cdn.jsdelivr.net/npm/@fontsource/rubik@5.0.18/cyrillic-700.css">
<style>
:root{
--pitch:#04100c;--pitch2:#08191a;--turf:#0b3227;--turf2:#124a34;
--card:#0d2029;--card2:#14303a;--line:#1d4450;--line2:#2a6070;
--grass:#25e07a;--grass2:#12b45f;--gold:#ffc93c;--gold2:#e39a10;
--red:#ff3d5e;--blue:#2fb8ff;--violet:#b18cff;--pink:#ff6fa8;--amber:#ff9a2e;--cyan:#37e6d4;
--txt:#eafff6;--mut:#8fb3ad;
--disp:'Unbounded','Rubik',system-ui,sans-serif;--body:'Rubik',system-ui,-apple-system,'Segoe UI',sans-serif}
*{box-sizing:border-box;margin:0;padding:0;-webkit-tap-highlight-color:transparent}
html,body{height:100%}
body{background:var(--pitch);color:var(--txt);font-family:var(--body);overflow:hidden;display:flex;justify-content:center}
body::before{content:"";position:fixed;inset:0;z-index:0;pointer-events:none;background:
radial-gradient(55% 38% at 8% -10%,rgba(47,184,255,.20),transparent 60%),
radial-gradient(55% 36% at 92% -8%,rgba(37,224,122,.22),transparent 60%),
radial-gradient(80% 60% at 50% 118%,rgba(11,50,39,.95),transparent 66%),
repeating-linear-gradient(90deg,transparent 0 78px,rgba(37,224,122,.035) 78px 156px)}
body::after{content:"";position:fixed;inset:0;z-index:0;pointer-events:none;opacity:.5;background-image:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='120' height='120'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='.9' numOctaves='2'/%3E%3CfeColorMatrix values='0 0 0 0 1 0 0 0 0 1 0 0 0 0 1 0 0 0 .05 0'/%3E%3C/filter%3E%3Crect width='120' height='120' filter='url(%23n)'/%3E%3C/svg%3E")}
#sprite{position:absolute;width:0;height:0;overflow:hidden}
.i{width:1.05em;height:1.05em;flex:0 0 auto;stroke:currentColor;fill:none;stroke-width:1.9;stroke-linecap:round;stroke-linejoin:round;display:inline-block;vertical-align:-.16em}
.i.lg{width:1.45em;height:1.45em}.i.xl{width:40px;height:40px;stroke-width:1.5}
#app{width:100%;max-width:580px;height:100dvh;position:relative;z-index:1;display:flex;flex-direction:column;background:linear-gradient(180deg,rgba(8,25,26,.6),rgba(4,16,12,.95));box-shadow:0 0 0 1px var(--line),0 0 110px rgba(0,0,0,.7)}
::-webkit-scrollbar{width:10px;height:10px}
::-webkit-scrollbar-track{background:var(--pitch2);border-left:1px solid var(--line)}
::-webkit-scrollbar-thumb{background:linear-gradient(180deg,var(--grass),var(--turf2));border-radius:6px;border:2px solid var(--pitch2)}
::-webkit-scrollbar-thumb:hover{background:linear-gradient(180deg,#5cffa4,var(--grass2))}
*{scrollbar-width:thin;scrollbar-color:var(--grass2) var(--pitch2)}
#top{flex:0 0 auto;display:flex;align-items:center;justify-content:space-between;gap:8px;padding:9px 12px;border-bottom:1px solid var(--line);background:rgba(4,16,12,.9);backdrop-filter:blur(9px);z-index:40}
.brand{display:flex;align-items:center;gap:8px;font-family:var(--disp);font-weight:700;font-size:10.5px;letter-spacing:.12em;color:var(--grass)}
.brand .i{width:22px;height:22px}
.topr{display:flex;gap:6px}
.tbtn{display:flex;align-items:center;gap:5px;background:var(--card);border:1px solid var(--line2);color:var(--txt);border-radius:99px;padding:6px 11px;font-family:var(--body);font-weight:700;font-size:11px;cursor:pointer}
.tbtn:active{transform:scale(.94)}
.tbtn.off{color:var(--mut);border-color:var(--line)}
#screens{flex:1;position:relative;overflow:hidden}
.sc{position:absolute;inset:0;display:none;overflow-y:auto;overflow-x:hidden;padding:15px 13px 100px;animation:in .3s cubic-bezier(.2,.8,.3,1)}
.sc.on{display:block}
@keyframes in{from{opacity:0;transform:translateY(12px)}to{opacity:1;transform:none}}
h1{font-family:var(--disp);font-weight:900;font-size:clamp(22px,6vw,30px);text-align:center;line-height:1.1;background:linear-gradient(100deg,var(--grass),var(--gold));-webkit-background-clip:text;background-clip:text;-webkit-text-fill-color:transparent;margin:10px 0 6px}
h2{font-family:var(--disp);font-weight:700;font-size:15.5px;text-align:center;margin:2px 0 12px;display:flex;align-items:center;justify-content:center;gap:7px}
.sub{color:var(--mut);text-align:center;font-size:12.5px;margin-bottom:13px;line-height:1.55}
.back{background:none;border:none;color:var(--mut);font-family:var(--body);font-size:12.5px;font-weight:500;padding:3px 0 9px;cursor:pointer;display:inline-flex;align-items:center;gap:5px}
.back:hover{color:var(--grass)}
.btn{width:100%;padding:12px 14px;margin-bottom:8px;border:none;border-radius:12px;font-family:var(--body);font-size:14px;font-weight:700;cursor:pointer;color:#03130c;display:flex;align-items:center;justify-content:center;gap:7px;transition:transform .12s,filter .15s}
.btn:active{transform:scale(.975)}
.btn:disabled{opacity:.38;cursor:not-allowed;filter:saturate(.3)}
.bg{background:linear-gradient(120deg,var(--grass),var(--grass2));box-shadow:0 6px 18px rgba(37,224,122,.24),inset 0 1px 0 rgba(255,255,255,.3)}
.bgo{background:linear-gradient(120deg,var(--gold),var(--gold2));color:#1d1400;box-shadow:0 6px 18px rgba(255,201,60,.2),inset 0 1px 0 rgba(255,255,255,.36)}
.bd{background:var(--card2);color:var(--txt);border:1px solid var(--line2)}
.bd:hover{border-color:var(--grass2)}
.br{background:linear-gradient(120deg,var(--red),#d31f3c);color:#fff}
.bb{background:linear-gradient(120deg,var(--blue),#1585d6);color:#02121d}
.bv{background:linear-gradient(120deg,var(--violet),#7d51e8);color:#fff}
.bp{background:linear-gradient(120deg,var(--pink),#e0407f);color:#fff}
.bgh{background:transparent;color:var(--mut);border:1px dashed var(--line2)}
.bs{padding:8px 11px;font-size:12px;width:auto;margin:0;border-radius:9px}
.r2{display:flex;gap:7px}.r2 .btn{flex:1}
.r3{display:flex;gap:6px}.r3 .btn{flex:1}
.fg{margin-bottom:11px}
.fg label{display:block;color:var(--mut);font-size:11.5px;font-weight:500;margin-bottom:5px}
.fg input,.fg select,.fg textarea{width:100%;padding:10px 11px;background:var(--card);border:1px solid var(--line2);border-radius:10px;color:var(--txt);font-family:var(--body);font-size:14px;outline:none}
.fg input:focus,.fg select:focus{border-color:var(--grass)}
.fg select option,.fg select optgroup{background:var(--card);color:var(--txt)}
.card{background:linear-gradient(158deg,var(--card),var(--card2));border:1px solid var(--line);border-radius:14px;padding:12px;margin-bottom:10px}
.ct{font-family:var(--disp);font-weight:700;font-size:11.5px;margin-bottom:8px;display:flex;justify-content:space-between;align-items:center;gap:7px}
.ctl{display:inline-flex;align-items:center;gap:6px}
.row{display:flex;justify-content:space-between;align-items:center;padding:3px 0;font-size:12.5px;gap:8px}
.row .l{color:var(--mut);display:inline-flex;align-items:center;gap:5px}.row .v{font-weight:700}
.chip{display:inline-flex;align-items:center;gap:4px;padding:3px 9px;border-radius:99px;font-size:10px;font-weight:700}
.cg{background:rgba(37,224,122,.14);color:var(--grass);border:1px solid rgba(37,224,122,.32)}
.cgo{background:rgba(255,201,60,.13);color:var(--gold);border:1px solid rgba(255,201,60,.32)}
.cr{background:rgba(255,61,94,.13);color:var(--red);border:1px solid rgba(255,61,94,.32)}
.cb{background:rgba(47,184,255,.13);color:var(--blue);border:1px solid rgba(47,184,255,.32)}
.cv{background:rgba(177,140,255,.14);color:var(--violet);border:1px solid rgba(177,140,255,.32)}
.flag{display:inline-block;width:21px;height:14px;border-radius:3px;overflow:hidden;box-shadow:0 0 0 1px rgba(255,255,255,.22);vertical-align:-2px;flex:0 0 auto;background:#08191a}
.flag svg{display:block;width:100%;height:100%}
.flag.sm{width:17px;height:11px}.flag.lg{width:32px;height:21px}.flag.xl{width:50px;height:33px;border-radius:5px}
.crest{width:28px;height:30px;flex:0 0 auto;display:inline-block}
.crest svg{width:100%;height:100%;display:block}
.crest.sm{width:22px;height:24px}.crest.lg{width:42px;height:46px}
.warn{background:rgba(255,61,94,.1);border:1px solid rgba(255,61,94,.4);color:#ffb8c4;border-radius:10px;padding:9px 11px;font-size:12px;margin-bottom:9px;line-height:1.45;display:flex;gap:8px;align-items:flex-start}
.note{background:rgba(47,184,255,.08);border-left:3px solid var(--blue);border-radius:8px;padding:9px 11px;font-size:12px;margin-bottom:10px;line-height:1.5;color:#d5f0ff}
.gnote{background:rgba(255,201,60,.08);border-left-color:var(--gold);color:#ffeeb8}
.hub{display:flex;align-items:center;gap:10px;background:linear-gradient(140deg,var(--turf),var(--card2));border:1px solid var(--line2);border-radius:15px;padding:11px;margin-bottom:10px;position:relative;overflow:hidden}
.hub::after{content:"";position:absolute;right:-30px;top:-30px;width:104px;height:104px;border:2px solid rgba(234,255,246,.07);border-radius:50%}
.hub .who{flex:1;min-width:0}
.hn{font-family:var(--disp);font-weight:700;font-size:14px;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.hs{display:flex;align-items:center;gap:5px;font-size:10.5px;color:var(--mut);margin-top:4px;flex-wrap:wrap}
.money{font-family:var(--disp);font-weight:900;font-size:19px;text-align:center;color:var(--gold);text-shadow:0 0 20px rgba(255,201,60,.3);margin:2px 0 8px}
.g3{display:grid;grid-template-columns:repeat(3,1fr);gap:6px;margin-bottom:9px}
.g4{display:grid;grid-template-columns:repeat(4,1fr);gap:5px;margin-bottom:9px}
.st{background:var(--card);border:1px solid var(--line);border-radius:10px;padding:6px 3px;text-align:center;font-size:9px;color:var(--mut)}
.st b{display:block;font-family:var(--disp);font-weight:700;font-size:14px;color:var(--txt);margin-top:2px}
.bar{height:7px;background:var(--pitch2);border-radius:5px;overflow:hidden;margin-top:3px;border:1px solid var(--line)}
.bar i{display:block;height:100%;border-radius:5px;transition:width .45s cubic-bezier(.2,.8,.3,1)}
.rel{display:flex;align-items:center;gap:7px;margin-bottom:6px}
.rel .rl{width:106px;font-size:10.5px;color:var(--mut);flex:0 0 auto;display:inline-flex;align-items:center;gap:5px}
.rel .bar{flex:1;margin:0}
.rel .rv{width:28px;text-align:right;font-size:11px;font-weight:700}
.pick{background:linear-gradient(155deg,var(--card),var(--card2));border:1.5px solid var(--line);border-radius:14px;padding:12px;margin-bottom:8px;cursor:pointer;position:relative}
.pick:active{transform:scale(.985)}
.pick.sel{border-color:var(--gold);box-shadow:0 0 0 1px var(--gold),0 0 22px rgba(255,201,60,.18)}
.pick .ico{margin-bottom:5px;color:var(--gold)}
.pick .nm{font-family:var(--disp);font-weight:700;font-size:13px;margin-bottom:3px}
.pick .ds{font-size:11px;color:var(--mut);line-height:1.5}
.pick .bn{font-size:10.5px;color:var(--gold);margin-top:5px;font-weight:500}
.pick .od{position:absolute;top:10px;right:10px}
.roul{position:relative;height:110px;background:var(--pitch2);border:1px solid var(--line2);border-radius:13px;overflow:hidden;margin:10px 0}
.roul::before,.roul::after{content:"";position:absolute;top:0;bottom:0;width:46px;z-index:3;pointer-events:none}
.roul::before{left:0;background:linear-gradient(90deg,var(--pitch2),transparent)}
.roul::after{right:0;background:linear-gradient(-90deg,var(--pitch2),transparent)}
.ptr{position:absolute;left:50%;top:0;bottom:0;width:3px;transform:translateX(-50%);background:var(--gold);z-index:4;box-shadow:0 0 12px var(--gold)}
.strip{display:flex;position:absolute;top:50%;left:0;transform:translateY(-50%);will-change:transform}
.ri{flex:0 0 90px;width:90px;height:88px;margin-right:8px;border-radius:10px;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:2px;font-size:9px;font-weight:700;text-align:center;padding:4px;color:#fff;text-shadow:0 1px 3px rgba(0,0,0,.75);border:1px solid rgba(255,255,255,.2);overflow:hidden}
.ri .lg{font-family:var(--disp);font-weight:900;font-size:14px}
.rres{text-align:center;font-size:13px;min-height:40px;margin:5px 0 8px;line-height:1.5}
.rres b{color:var(--gold);font-family:var(--disp);font-size:14px}
.jwrap{display:flex;justify-content:center;margin:5px 0 12px}
.jersey{width:140px;height:168px;border-radius:13px 13px 20px 20px;position:relative;display:flex;flex-direction:column;align-items:center;justify-content:center;box-shadow:0 14px 32px rgba(0,0,0,.5),inset 0 0 0 2px rgba(255,255,255,.14);overflow:hidden;background:#1f9fe0}
.jersey::before{content:"";position:absolute;inset:0;background:repeating-linear-gradient(90deg,transparent 0 20px,var(--j2,#fff) 20px 40px);opacity:var(--stp,.6)}
.jersey .jn{position:relative;font-family:var(--disp);font-weight:900;font-size:52px;color:#fff;text-shadow:0 3px 0 rgba(0,0,0,.35);line-height:1}
.jersey .jnm{position:relative;font-size:10px;font-weight:900;letter-spacing:.2em;color:#fff;text-shadow:0 1px 2px rgba(0,0,0,.55);margin-top:5px;text-transform:uppercase}
.jersey .jb{position:absolute;top:8px;left:9px;width:20px;height:22px}
.jersey .jf{position:absolute;top:8px;right:9px}
.ms{display:flex;justify-content:space-between;align-items:center;font-size:11px;color:var(--mut);margin-bottom:5px;gap:6px}
.ms b{font-family:var(--disp);color:var(--txt);font-size:15px}
.ms span{display:inline-flex;align-items:center;gap:5px;min-width:0}
.tl{position:relative;height:28px;background:var(--pitch2);border:1px solid var(--line);border-radius:8px;overflow:hidden;margin:5px 0 8px}
.tl .fill{position:absolute;left:0;top:0;bottom:0;background:linear-gradient(90deg,rgba(37,224,122,.5),rgba(255,201,60,.55));transition:width .3s linear}
.tl .cur{position:absolute;top:0;bottom:0;width:2px;background:var(--gold);box-shadow:0 0 8px var(--gold);z-index:3}
.tl .dot{position:absolute;top:50%;transform:translate(-50%,-50%);z-index:2;display:flex;animation:pop .35s cubic-bezier(.2,1.6,.4,1)}
.tl .dot .i{width:13px;height:13px;stroke-width:2.2}
@keyframes pop{from{transform:translate(-50%,-50%) scale(0)}to{transform:translate(-50%,-50%) scale(1)}}
.mc{display:flex;gap:5px;justify-content:center;flex-wrap:wrap}
.mc button{padding:6px 10px;background:var(--card);border:1px solid var(--line2);border-radius:8px;color:var(--txt);font-family:var(--body);font-size:11px;font-weight:700;cursor:pointer;display:inline-flex;align-items:center;gap:5px}
.mc button.on{background:var(--grass);color:#03130c;border-color:var(--grass)}
#feed{max-height:210px;overflow-y:auto;font-size:11.5px}
#feed .ev{padding:5px 2px;border-bottom:1px dashed var(--line);display:flex;gap:7px;align-items:flex-start;animation:in .22s}
#feed .ev .mn{color:var(--gold);font-weight:700;min-width:22px;font-size:10px}
#feed .ev .ei{margin-top:1px;color:var(--cyan);display:flex}
#feed .ev.goal .ei{color:var(--grass)}#feed .ev.bad .ei{color:var(--red)}#feed .ev.warn .ei{color:var(--gold)}
#key{display:none;margin-top:8px}#key.on{display:block;animation:in .25s}
.kb{height:5px;background:var(--pitch2);border-radius:4px;overflow:hidden;margin-top:7px}
.kb i{display:block;height:100%;background:var(--gold);width:100%}
.tbl{width:100%;border-collapse:collapse;font-size:11px}
.tbl th{text-align:left;color:var(--mut);font-weight:500;padding:5px 3px;border-bottom:1px solid var(--line2);font-size:9.5px;text-transform:uppercase}
.tbl td{padding:5px 3px;border-bottom:1px solid rgba(29,68,80,.5);white-space:nowrap}
.tbl tr.me{background:rgba(37,224,122,.12)}
.tbl tr.me td{font-weight:700;color:var(--grass)}
.zn{display:inline-block;width:4px;height:14px;border-radius:2px;margin-right:4px;vertical-align:-2px}
.num{font-family:var(--disp);font-size:10px}
.rk{display:flex;align-items:center;gap:8px;background:var(--card);border:1px solid var(--line);border-radius:10px;padding:6px 9px;margin-bottom:5px}
.rk .p{width:27px;height:27px;border-radius:50%;display:flex;align-items:center;justify-content:center;font-family:var(--disp);font-weight:700;font-size:10.5px;background:var(--card2);flex:0 0 auto}
.rk .p.g1{background:linear-gradient(140deg,#ffeaa6,var(--gold2));color:#241a00}
.rk .p.g2{background:linear-gradient(140deg,#e9f2fa,#9db4c8);color:#101d2b}
.rk .p.g3{background:linear-gradient(140deg,#e0a06a,#9a5b26);color:#fff}
.rk.me{border-color:var(--grass);box-shadow:0 0 0 1px var(--grass)}
.rk.me .p{background:var(--grass);color:#03130c}
.rk .inf{flex:1;min-width:0}
.rk .nm{font-weight:700;font-size:11.5px;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;display:flex;align-items:center;gap:5px}
.rk .mt{font-size:9.5px;color:var(--mut);margin-top:2px}
.rk .pt{font-family:var(--disp);font-weight:700;font-size:11px;color:var(--gold)}
.item{background:var(--card);border:1px solid var(--line);border-radius:11px;padding:9px 10px;margin-bottom:7px;display:flex;align-items:center;gap:9px}
.item .inf{flex:1;min-width:0}
.item .nm{font-weight:700;font-size:12px;display:flex;align-items:center;gap:5px}
.item .ds{font-size:10px;color:var(--mut);margin-top:3px;line-height:1.45}
.item .pr{font-size:11px;color:var(--gold);font-weight:700;white-space:nowrap}
.diary{background:var(--card);border-left:3px solid var(--grass);border-radius:10px;padding:9px 11px;margin-bottom:7px}
.diary .dt{font-size:9.5px;color:var(--mut);margin-bottom:3px}
.diary .tx{font-size:11.5px;line-height:1.55}
.tro{display:inline-flex;align-items:center;gap:5px;background:linear-gradient(130deg,#ffeaa6,var(--gold2));color:#241a00;border-radius:9px;padding:6px 10px;margin:3px;font-size:11px;font-weight:700;box-shadow:0 4px 13px rgba(255,201,60,.22)}
.news{background:rgba(47,184,255,.07);border-left:3px solid var(--blue);border-radius:8px;padding:9px 11px;font-size:11.5px;margin-bottom:7px;line-height:1.5;display:flex;gap:8px}
.news .dt{font-size:9px;color:var(--mut);margin-top:3px}
.news.leak{border-left-color:var(--red);background:rgba(255,61,94,.08)}
.yc{padding:5px 10px;border-radius:99px;background:var(--card);border:1px solid var(--line2);color:var(--mut);font-size:11px;font-weight:700;cursor:pointer;white-space:nowrap}
.yc.on{background:var(--grass);color:#03130c;border-color:var(--grass)}
.phone{background:linear-gradient(180deg,#0a1c26,#050f14);border:2px solid var(--line2);border-radius:26px;padding:16px 13px;min-height:300px}
.apps{display:grid;grid-template-columns:repeat(3,1fr);gap:11px}
.app{display:flex;flex-direction:column;align-items:center;gap:5px;cursor:pointer;padding:6px 3px;border-radius:13px}
.app:active{transform:scale(.93);background:var(--card)}
.app .ic2{width:50px;height:50px;border-radius:15px;display:flex;align-items:center;justify-content:center;box-shadow:0 8px 16px rgba(0,0,0,.45),inset 0 1px 0 rgba(255,255,255,.24);color:#fff}
.app .ic2 .i{width:25px;height:25px}
.app .lb{font-size:9.5px;font-weight:500}
.chat{max-height:230px;overflow-y:auto;margin-bottom:8px;display:flex;flex-direction:column;gap:6px}
.msg{max-width:84%;padding:8px 11px;border-radius:12px;font-size:11.5px;line-height:1.45}
.msg.them{background:var(--card2);border:1px solid var(--line);align-self:flex-start;border-bottom-left-radius:4px}
.msg.me{background:linear-gradient(120deg,var(--grass),var(--grass2));color:#03130c;align-self:flex-end;border-bottom-right-radius:4px;font-weight:500}
.msg .who{font-size:9px;color:var(--gold);font-weight:700;margin-bottom:2px}
#nav{flex:0 0 auto;display:none;justify-content:space-around;background:rgba(4,16,12,.96);border-top:1px solid var(--line);padding:6px 2px calc(8px + env(safe-area-inset-bottom));backdrop-filter:blur(9px);z-index:40}
#nav.on{display:flex}
.ni{flex:1;display:flex;flex-direction:column;align-items:center;gap:2px;color:var(--mut);font-size:8.5px;font-weight:500;cursor:pointer;padding:3px 1px;border-radius:9px;position:relative}
.ni .i{width:19px;height:19px}
.ni.act{color:var(--grass)}
.ni:active{transform:scale(.92)}
.ni .bdg{position:absolute;top:-1px;right:16%;min-width:14px;height:14px;padding:0 3px;border-radius:8px;background:var(--red);color:#fff;font-size:8px;font-weight:700;display:flex;align-items:center;justify-content:center}
.modal{position:fixed;inset:0;background:rgba(2,8,6,.88);backdrop-filter:blur(5px);z-index:90;display:none;align-items:flex-end;justify-content:center}
.modal.on{display:flex}
.sheet{width:100%;max-width:580px;max-height:86dvh;overflow-y:auto;background:linear-gradient(180deg,var(--card2),var(--card));border:1px solid var(--line2);border-bottom:none;border-radius:20px 20px 0 0;padding:15px 13px calc(16px + env(safe-area-inset-bottom));animation:up .3s cubic-bezier(.2,.9,.3,1)}
@keyframes up{from{transform:translateY(56px);opacity:0}to{transform:none;opacity:1}}
#toast{position:fixed;top:58px;left:50%;transform:translateX(-50%) translateY(-8px);background:linear-gradient(120deg,var(--grass),var(--grass2));color:#03130c;padding:9px 15px;border-radius:11px;font-weight:700;font-size:12px;opacity:0;pointer-events:none;transition:.26s;z-index:120;max-width:90%;text-align:center;box-shadow:0 10px 28px rgba(0,0,0,.5);display:flex;align-items:center;gap:7px}
#toast.on{opacity:1;transform:translateX(-50%) translateY(0)}
#toast.warn{background:linear-gradient(120deg,var(--gold),var(--gold2));color:#241a00}
#toast.err{background:linear-gradient(120deg,var(--red),#d31f3c);color:#fff}
#toast.info{background:linear-gradient(120deg,var(--blue),#1585d6);color:#02121d}
.conf{position:fixed;top:-14px;width:9px;height:13px;z-index:110;pointer-events:none;animation:fall linear forwards}
@keyframes fall{to{transform:translateY(108vh) rotate(740deg);opacity:.15}}
.lb{display:flex;justify-content:center;margin:12px 0 2px;color:var(--grass)}
.lb .i{width:92px;height:92px;stroke-width:1.2}
.cal{display:grid;grid-template-columns:repeat(2,1fr);gap:6px}
.mo{background:var(--card);border:1px solid var(--line);border-radius:12px;padding:9px;position:relative;overflow:hidden}
.mo.cur{border-color:var(--gold);box-shadow:0 0 0 1px var(--gold)}
.mo.done{opacity:.6}
.mo .mn{font-family:var(--disp);font-weight:700;font-size:11.5px;margin-bottom:3px}
.mo .mt{font-size:10px;color:var(--mut);line-height:1.4}
.mo .badge{position:absolute;top:7px;right:7px;font-size:8.5px;padding:2px 6px;border-radius:99px;font-weight:700}
.mo.club .badge{background:rgba(37,224,122,.16);color:var(--grass)}
.mo.pause .badge{background:rgba(47,184,255,.16);color:var(--blue)}
.mo.off .badge{background:rgba(177,140,255,.16);color:var(--violet)}
.mo .tw{display:inline-flex;align-items:center;gap:4px;margin-top:5px;font-size:8.5px;font-weight:700;padding:2px 6px;border-radius:99px;background:rgba(255,201,60,.15);color:var(--gold);border:1px solid rgba(255,201,60,.3)}
.dgrid{display:grid;grid-template-columns:repeat(2,1fr);gap:6px}
.dcard{background:linear-gradient(150deg,var(--card),var(--card2));border:1px solid var(--line);border-radius:11px;padding:9px;cursor:pointer;text-align:left;color:var(--txt);font-family:var(--body)}
.dcard:active{transform:scale(.97)}
.dcard:disabled{opacity:.4}
.dcard .di{color:var(--pink)}
.dcard .dn{font-weight:700;font-size:11px;margin:3px 0}
.dcard .dd{font-size:9px;color:var(--mut);line-height:1.35}
.dcard .dp{font-size:10px;color:var(--gold);font-weight:700;margin-top:4px}
.brk{display:flex;align-items:center;gap:6px;font-size:11px;padding:5px 0;border-bottom:1px dashed var(--line)}
.brk .vs{color:var(--mut);font-size:10px;font-family:var(--disp)}
.tut{position:fixed;inset:0;z-index:130;display:none;align-items:center;justify-content:center;background:rgba(2,8,6,.92);backdrop-filter:blur(6px);padding:14px}
.tut.on{display:flex}
.tutbox{width:100%;max-width:470px;background:linear-gradient(160deg,var(--card2),var(--card));border:1px solid var(--line2);border-radius:20px;padding:18px;box-shadow:0 30px 80px rgba(0,0,0,.7);max-height:88dvh;overflow-y:auto}
.tuticon{display:flex;justify-content:center;color:var(--grass);margin-bottom:8px}
.tuttitle{font-family:var(--disp);font-weight:900;font-size:16px;text-align:center;margin-bottom:7px;color:var(--gold)}
.tuttext{font-size:12.5px;line-height:1.6;margin-bottom:12px}
.tutdots{display:flex;justify-content:center;gap:4px;margin-bottom:12px;flex-wrap:wrap}
.tutdots i{width:7px;height:7px;border-radius:50%;background:var(--line2)}
.tutdots i.on{background:var(--grass);box-shadow:0 0 8px var(--grass)}
.hint{background:linear-gradient(120deg,rgba(255,201,60,.12),rgba(37,224,122,.08));border:1px solid rgba(255,201,60,.35);border-radius:11px;padding:9px 11px;font-size:11.5px;line-height:1.5;margin-bottom:9px;color:#ffeeb8;display:flex;gap:8px}
.winbar{display:flex;align-items:center;gap:10px;border-radius:12px;padding:10px 12px;margin-bottom:9px;font-size:11.5px;line-height:1.45;border:1px solid}
.winbar.open{background:linear-gradient(120deg,rgba(37,224,122,.14),rgba(255,201,60,.08));border-color:rgba(37,224,122,.4);color:#d9ffe9}
.winbar.closed{background:rgba(143,179,173,.08);border-color:var(--line2);color:var(--mut)}
.winbar .wi{display:flex;color:var(--gold)}.winbar .wi .i{width:26px;height:26px;stroke-width:1.7}
.winbar b{color:var(--gold);font-family:var(--disp);font-size:12px}
.alert{background:linear-gradient(120deg,rgba(47,184,255,.14),rgba(177,140,255,.08));border:1px solid rgba(47,184,255,.4);border-radius:12px;padding:10px 11px;margin-bottom:9px;font-size:11.5px;line-height:1.5}
.alert .at{font-family:var(--disp);font-weight:700;font-size:11.5px;margin-bottom:4px;color:var(--blue);display:flex;align-items:center;gap:6px}
.qcard{background:linear-gradient(150deg,#173845,#0f2530);border:1px solid var(--line2);border-radius:14px;padding:13px;margin-bottom:10px}
.qq{font-size:13px;line-height:1.55;font-weight:500;margin-bottom:10px}
.ans{width:100%;text-align:left;background:var(--card);border:1px solid var(--line2);border-radius:11px;padding:10px;margin-bottom:6px;color:var(--txt);font-family:var(--body);font-size:12px;font-weight:600;cursor:pointer}
.ans:active{transform:scale(.985);border-color:var(--grass)}
.ans .ae{display:block;font-size:9.5px;color:var(--mut);font-weight:500;margin-top:4px;line-height:1.4}
.evcard{background:linear-gradient(155deg,#1c3a4a,#101f2c);border:1px solid var(--line2);border-radius:16px;padding:15px;text-align:center;margin-bottom:10px}
.evcard .ei{display:flex;justify-content:center;color:var(--gold);margin-bottom:7px}
.evcard .et{font-family:var(--disp);font-weight:900;font-size:14px;margin-bottom:5px;color:var(--gold)}
.evcard .ed{font-size:12px;color:var(--mut);line-height:1.55}
.notif{display:flex;gap:8px;align-items:flex-start;background:var(--card);border:1px solid var(--line);border-left:3px solid var(--gold);border-radius:10px;padding:8px 10px;margin-bottom:6px;font-size:11px;line-height:1.45}
.notif .nd{font-size:9px;color:var(--mut);margin-top:3px}
.notif.unread{border-left-color:var(--grass);background:linear-gradient(120deg,rgba(37,224,122,.08),var(--card))}
.hm{width:100%;aspect-ratio:1.5;border-radius:10px;border:1px solid var(--line2);display:block;background:#0a2018}
.swipe{position:relative;height:280px;margin-bottom:10px}
.swipecard{position:absolute;inset:0;background:linear-gradient(160deg,var(--card2),var(--card));border:1px solid var(--line2);border-radius:18px;padding:16px;display:flex;flex-direction:column;align-items:center;justify-content:center;text-align:center;box-shadow:0 16px 40px rgba(0,0,0,.5);transition:transform .3s,opacity .3s}
.swipecard .av{width:86px;height:86px;border-radius:50%;display:flex;align-items:center;justify-content:center;margin-bottom:10px;background:linear-gradient(140deg,var(--pink),var(--violet));color:#fff}
.swipecard .av .i{width:42px;height:42px}
.swipecard .sn{font-family:var(--disp);font-weight:900;font-size:17px}
.swipecard .sp{font-size:11.5px;color:var(--gold);margin-top:3px}
.swipecard .sd{font-size:11.5px;color:var(--mut);margin-top:8px;line-height:1.5}
.slot{background:var(--card);border:1px solid var(--line2);border-radius:12px;padding:11px;margin-bottom:8px;display:flex;align-items:center;gap:10px}
.slot .si{width:38px;height:38px;border-radius:10px;background:var(--card2);display:flex;align-items:center;justify-content:center;flex:0 0 auto;color:var(--grass)}
.slot .sinf{flex:1;min-width:0}
.slot .sn{font-weight:700;font-size:12px}
.slot .sd{font-size:10px;color:var(--mut);margin-top:2px}
.awrow{display:flex;align-items:center;gap:9px;padding:9px;border-radius:11px;background:var(--card);border:1px solid var(--line);margin-bottom:6px}
.awrow.win{border-color:var(--gold);background:linear-gradient(120deg,rgba(255,201,60,.18),var(--card));box-shadow:0 0 24px rgba(255,201,60,.2)}
.awrow.me{border-color:var(--grass)}
.awrow .ap{font-family:var(--disp);font-weight:900;font-size:15px;width:26px;color:var(--gold);display:flex}
.cyber{display:flex;flex-direction:column;align-items:center;gap:10px;padding:12px 0}
.cyberbar{width:100%;height:34px;background:var(--pitch2);border:1px solid var(--line2);border-radius:9px;position:relative;overflow:hidden}
.cyberzone{position:absolute;top:0;bottom:0;background:linear-gradient(90deg,rgba(37,224,122,.35),rgba(37,224,122,.6));border-left:2px solid var(--grass);border-right:2px solid var(--grass)}
.cybercur{position:absolute;top:0;bottom:0;width:4px;background:var(--gold);box-shadow:0 0 10px var(--gold)}
@media(max-height:560px){.lb .i{width:60px;height:60px}h1{margin-top:2px}.sc{padding-bottom:82px}}
</style>
</head>
<body>
<svg id="sprite" aria-hidden="true"><defs>
<symbol id="i-ball" viewBox="0 0 24 24"><circle cx="12" cy="12" r="9"/><path d="M12 7.5l3.6 2.6-1.4 4.3H9.8L8.4 10.1z"/><path d="M12 3v4.5M4.2 9.6l4.2.5M19.8 9.6l-4.2.5M7.6 20l2.2-5.6M16.4 20l-2.2-5.6"/></symbol>
<symbol id="i-window" viewBox="0 0 24 24"><rect x="3.5" y="4" width="17" height="16" rx="2"/><path d="M12 4v16M3.5 12h17M6.5 7.5h2.5M15 7.5h2.5"/></symbol>
<symbol id="i-stadium" viewBox="0 0 24 24"><ellipse cx="12" cy="10.5" rx="9" ry="5.5"/><ellipse cx="12" cy="10.5" rx="3.6" ry="2.2"/><path d="M3 10.5v3.5c0 3 4 5.5 9 5.5s9-2.5 9-5.5v-3.5M6 15.5v3M18 15.5v3"/></symbol>
<symbol id="i-whistle" viewBox="0 0 24 24"><circle cx="8.5" cy="13.5" r="5"/><path d="M13.5 11h6a2 2 0 0 1 0 4h-4M8.5 8.5V5.5h4"/></symbol>
<symbol id="i-mask" viewBox="0 0 24 24"><path d="M3.5 10.5h17v3.5a4.5 4.5 0 0 1-4.5 4.5h-1.6L12 16.4l-2.4 2.1H8a4.5 4.5 0 0 1-4.5-4.5z"/><path d="M6 10.5V8a2.5 2.5 0 0 1 2.5-2.5h7A2.5 2.5 0 0 1 18 8v2.5M9 13.5h6"/></symbol>
<symbol id="i-spy" viewBox="0 0 24 24"><path d="M3 8.5h18"/><circle cx="12" cy="10.5" r="3.5"/><path d="M5 20c.6-3.4 3.4-5 7-5s6.4 1.6 7 5M7.5 6.5l1-2.5h7l1 2.5"/></symbol>
<symbol id="i-scarf" viewBox="0 0 24 24"><path d="M6.5 4h11v5.5a5.5 5.5 0 0 1-11 0z"/><path d="M9.5 14.5L8 20.5M14.5 14.5L16 20.5M8 17.5h3M13 17.5h3"/></symbol>
<symbol id="i-mic" viewBox="0 0 24 24"><rect x="9" y="3" width="6" height="10" rx="3"/><path d="M5.5 11.5a6.5 6.5 0 0 0 13 0M12 18v3M8.5 21h7"/></symbol>
<symbol id="i-chart" viewBox="0 0 24 24"><path d="M4 20V4M4 20h16"/><rect x="7" y="12" width="3" height="5"/><rect x="12" y="8" width="3" height="9"/><rect x="17" y="14" width="3" height="3"/></symbol>
<symbol id="i-cal" viewBox="0 0 24 24"><rect x="3.5" y="5" width="17" height="15" rx="2"/><path d="M3.5 10h17M8 3v4M16 3v4M7.5 13.5h2M11 13.5h2M14.5 13.5h2M7.5 17h2M11 17h2"/></symbol>
<symbol id="i-heart" viewBox="0 0 24 24"><path d="M12 20s-7.5-4.6-7.5-9.4A4.1 4.1 0 0 1 12 8a4.1 4.1 0 0 1 7.5 2.6C19.5 15.4 12 20 12 20z"/></symbol>
<symbol id="i-users" viewBox="0 0 24 24"><circle cx="9" cy="8.5" r="3.5"/><path d="M2.5 20c.5-3.4 3.2-5.5 6.5-5.5s6 2.1 6.5 5.5M16 5.5a3.5 3.5 0 0 1 0 6.5M17.5 14.8c2.2.7 3.6 2.5 4 5.2"/></symbol>
<symbol id="i-phone" viewBox="0 0 24 24"><rect x="6" y="2.5" width="12" height="19" rx="3"/><path d="M10.5 5.5h3"/><circle cx="12" cy="18" r="1"/></symbol>
<symbol id="i-mail" viewBox="0 0 24 24"><rect x="3" y="5.5" width="18" height="13" rx="2"/><path d="M3.6 6.8L12 13l8.4-6.2"/></symbol>
<symbol id="i-gear" viewBox="0 0 24 24"><circle cx="12" cy="12" r="3.2"/><path d="M12 2.5l1.3 2.6 2.9-.5.6 2.9 2.6 1.3-1.6 2.4 1.6 2.4-2.6 1.3-.6 2.9-2.9-.5L12 21.5l-1.3-2.6-2.9.5-.6-2.9L4.6 15l1.6-2.4L4.6 10l2.6-1.3.6-2.9 2.9.5z"/></symbol>
<symbol id="i-brain" viewBox="0 0 24 24"><path d="M9.5 4.5A3 3 0 0 0 6.5 7a2.6 2.6 0 0 0-2 4.3A3 3 0 0 0 6 16.5a3 3 0 0 0 3.5 3V4.5z"/><path d="M14.5 4.5A3 3 0 0 1 17.5 7a2.6 2.6 0 0 1 2 4.3A3 3 0 0 1 18 16.5a3 3 0 0 1-3.5 3V4.5zM12 4v16"/></symbol>
<symbol id="i-target" viewBox="0 0 24 24"><circle cx="12" cy="12" r="8.5"/><circle cx="12" cy="12" r="4.5"/><circle cx="12" cy="12" r="1"/></symbol>
<symbol id="i-dumb" viewBox="0 0 24 24"><path d="M4 9v6M7 7v10M17 7v10M20 9v6M7 12h10"/></symbol>
<symbol id="i-bed" viewBox="0 0 24 24"><path d="M3 18v-8h13a4 4 0 0 1 4 4v4M3 14h17M3 18v2M20 18v2"/><circle cx="7" cy="12" r="1.6"/></symbol>
<symbol id="i-spa" viewBox="0 0 24 24"><path d="M12 20c0-5 3-9 8-11-1 6-4 9-8 11zM12 20C12 15 9 11 4 9c1 6 4 9 8 11zM12 20v-6"/></symbol>
<symbol id="i-ice" viewBox="0 0 24 24"><path d="M12 3v18M4 7.5l16 9M20 7.5l-16 9M12 6.5l2-2M12 6.5l-2-2M12 17.5l2 2M12 17.5l-2-2"/></symbol>
<symbol id="i-food" viewBox="0 0 24 24"><path d="M5 3v8a2.5 2.5 0 0 0 5 0V3M7.5 11v10M16 3c2 1.5 3 3.5 3 6s-1 4-3 4v8"/></symbol>
<symbol id="i-money" viewBox="0 0 24 24"><rect x="2.5" y="6" width="19" height="12" rx="2"/><circle cx="12" cy="12" r="3"/><path d="M6 9v6M18 9v6"/></symbol>
<symbol id="i-bank" viewBox="0 0 24 24"><path d="M3.5 9.5L12 4l8.5 5.5M5.5 10v8M9.5 10v8M14.5 10v8M18.5 10v8M3 20h18"/></symbol>
<symbol id="i-fire" viewBox="0 0 24 24"><path d="M12 21c3.9 0 6.5-2.5 6.5-6 0-4.5-4.5-6-4-12-3 2-5 4.5-5 7.5 0 1.5.5 2.5 1 3-1.5 0-2.5-1-3-2.5-.7 1.2-2 2.8-2 4.5 0 3.5 2.6 5.5 6.5 5.5z"/></symbol>
<symbol id="i-bal" viewBox="0 0 24 24"><path d="M12 4v16M6 20h12M4 8h16M4 8l-2 5h4zM20 8l-2 5h4z"/></symbol>
<symbol id="i-tech" viewBox="0 0 24 24"><circle cx="12" cy="12" r="8.5"/><path d="M8 8.5c2.5 1 5.5 1 8 0M8 15.5c2.5-1 5.5-1 8 0M12 3.5v17"/></symbol>
<symbol id="i-tac" viewBox="0 0 24 24"><rect x="3" y="4" width="18" height="16" rx="2"/><path d="M12 4v16"/><circle cx="12" cy="12" r="2.5"/><path d="M3 8h3v8H3M21 8h-3v8h3"/></symbol>
<symbol id="i-warn" viewBox="0 0 24 24"><path d="M12 3.5l9 16H3z"/><path d="M12 9v5M12 17h.01"/></symbol>
<symbol id="i-doc" viewBox="0 0 24 24"><rect x="3" y="6.5" width="18" height="13" rx="2"/><path d="M9 6.5V4h6v2.5M12 10v6M9 13h6"/></symbol>
<symbol id="i-var" viewBox="0 0 24 24"><rect x="2.5" y="4.5" width="19" height="12" rx="2"/><path d="M8 20h8M12 16.5V20M9 8.5l2.5 4 2.5-4"/></symbol>
<symbol id="i-trophy" viewBox="0 0 24 24"><path d="M7 4h10v5a5 5 0 0 1-10 0z"/><path d="M7 5.5H4.5V8a3 3 0 0 0 3 3M17 5.5h2.5V8a3 3 0 0 1-3 3M12 14v3M8.5 20h7l-.7-3h-5.6z"/></symbol>
<symbol id="i-medal" viewBox="0 0 24 24"><circle cx="12" cy="15" r="5.5"/><path d="M8.5 9.5L6 3h5l2 4.5M15.5 9.5L18 3h-5"/></symbol>
<symbol id="i-star" viewBox="0 0 24 24"><path d="M12 3.5l2.7 5.6 6.1.9-4.4 4.3 1 6.1L12 17.5l-5.4 2.9 1-6.1L3.2 10l6.1-.9z"/></symbol>
<symbol id="i-crown" viewBox="0 0 24 24"><path d="M3 8l3.5 3L12 4l5.5 7L21 8l-2 11H5zM5 19h14"/></symbol>
<symbol id="i-shirt" viewBox="0 0 24 24"><path d="M8.5 3.5L4 6l1.5 4 2-.8V20h9V9.2l2 .8L20 6l-4.5-2.5a3.5 3.5 0 0 1-7 0z"/></symbol>
<symbol id="i-clock" viewBox="0 0 24 24"><circle cx="12" cy="12" r="8.5"/><path d="M12 7v5.5l3.5 2"/></symbol>
<symbol id="i-plane" viewBox="0 0 24 24"><path d="M10.5 3.5l1.5-1 1.5 1v6l7 4v2l-7-2v4l2.5 2v1.5L12 20l-4 1.5V20l2.5-2v-4l-7 2v-2l7-4z"/></symbol>
<symbol id="i-home" viewBox="0 0 24 24"><path d="M4 11l8-7 8 7M6 10v10h12V10M10 20v-6h4v6"/></symbol>
<symbol id="i-gift" viewBox="0 0 24 24"><rect x="3.5" y="9" width="17" height="11" rx="1.5"/><path d="M3.5 13h17M12 9v11M12 9c-2.5 0-4-1-4-2.5S9.5 4 12 9zM12 9c2.5 0 4-1 4-2.5S14.5 4 12 9z"/></symbol>
<symbol id="i-ring" viewBox="0 0 24 24"><circle cx="12" cy="15" r="5.5"/><path d="M9 8l3-4 3 4-3 2.5z"/></symbol>
<symbol id="i-baby" viewBox="0 0 24 24"><circle cx="12" cy="9" r="5"/><path d="M9.5 8.5h.01M14.5 8.5h.01M10 11.5c1.2 1 2.8 1 4 0M6 20c1-3 3.2-4.5 6-4.5s5 1.5 6 4.5"/></symbol>
<symbol id="i-game" viewBox="0 0 24 24"><rect x="2.5" y="7.5" width="19" height="10" rx="4"/><path d="M7 10.5v4M5 12.5h4M15.5 11.5h.01M18 14h.01"/></symbol>
<symbol id="i-music" viewBox="0 0 24 24"><circle cx="7" cy="17.5" r="3"/><circle cx="17.5" cy="15" r="3"/><path d="M10 17.5V6l10.5-2v11"/></symbol>
<symbol id="i-book" viewBox="0 0 24 24"><path d="M4 4.5h6a3 3 0 0 1 3 3V20a3 3 0 0 0-3-2.5H4z"/><path d="M20 4.5h-6a3 3 0 0 0-3 3V20a3 3 0 0 1 3-2.5h6z"/></symbol>
<symbol id="i-scale" viewBox="0 0 24 24"><path d="M12 4v16M7 20h10M4 8h16M4 8l-2 5.5h4zM20 8l-2 5.5h4z"/></symbol>
<symbol id="i-tv" viewBox="0 0 24 24"><rect x="2.5" y="6" width="19" height="12.5" rx="2"/><path d="M8 21h8M8 3l4 3 4-3"/></symbol>
<symbol id="i-case" viewBox="0 0 24 24"><rect x="3" y="7.5" width="18" height="12" rx="2"/><path d="M9 7.5V5h6v2.5M3 13h18"/></symbol>
<symbol id="i-right" viewBox="0 0 24 24"><path d="M5 12h13M13 6.5l5.5 5.5-5.5 5.5"/></symbol>
<symbol id="i-left" viewBox="0 0 24 24"><path d="M19 12H6M11 6.5L5.5 12l5.5 5.5"/></symbol>
<symbol id="i-plus" viewBox="0 0 24 24"><path d="M12 5v14M5 12h14"/></symbol>
<symbol id="i-trash" viewBox="0 0 24 24"><path d="M4 7h16M9.5 7V4.5h5V7M6 7l1 13h10l1-13M10 11v6M14 11v6"/></symbol>
<symbol id="i-save" viewBox="0 0 24 24"><path d="M4.5 4.5h11l4 4v11h-15z"/><path d="M8 4.5v5h7v-5M8 19v-6h8v6"/></symbol>
<symbol id="i-cloud" viewBox="0 0 24 24"><path d="M7 18.5h10.5a3.5 3.5 0 0 0 .3-7A5.5 5.5 0 0 0 7.2 10 4.2 4.2 0 0 0 7 18.5z"/><path d="M12 15.5v-5M9.5 12.5L12 10l2.5 2.5"/></symbol>
<symbol id="i-check" viewBox="0 0 24 24"><path d="M4.5 12.5l5 5 10-11"/></symbol>
<symbol id="i-x" viewBox="0 0 24 24"><path d="M6 6l12 12M18 6L6 18"/></symbol>
<symbol id="i-pause" viewBox="0 0 24 24"><rect x="7" y="5" width="3.5" height="14" rx="1"/><rect x="13.5" y="5" width="3.5" height="14" rx="1"/></symbol>
<symbol id="i-skip" viewBox="0 0 24 24"><path d="M5 5l9 7-9 7zM17 5v14"/></symbol>
<symbol id="i-bolt" viewBox="0 0 24 24"><path d="M13.5 3L5 13.5h5.5L10 21l8.5-10.5H13z"/></symbol>
<symbol id="i-eye" viewBox="0 0 24 24"><path d="M2.5 12S6 6 12 6s9.5 6 9.5 6-3.5 6-9.5 6-9.5-6-9.5-6z"/><circle cx="12" cy="12" r="2.8"/></symbol>
<symbol id="i-lock" viewBox="0 0 24 24"><rect x="5" y="10.5" width="14" height="9.5" rx="2"/><path d="M8.5 10.5V8a3.5 3.5 0 0 1 7 0v2.5"/></symbol>
<symbol id="i-hand" viewBox="0 0 24 24"><path d="M3 12l4-3 4 2 3-1 7 3M6 13.5l4 4 3-1 3 1 4-3.5M3 12v4l3 2M21 13v3l-3 2"/></symbol>
<symbol id="i-ticket" viewBox="0 0 24 24"><path d="M3 8.5V6h18v2.5a2.5 2.5 0 0 0 0 5V18H3v-4.5a2.5 2.5 0 0 0 0-5z"/><path d="M12 6v12"/></symbol>
<symbol id="i-sun" viewBox="0 0 24 24"><circle cx="12" cy="12" r="4.2"/><path d="M12 2.5v2.5M12 19v2.5M2.5 12H5M19 12h2.5M5.2 5.2l1.8 1.8M17 17l1.8 1.8M18.8 5.2L17 7M7 17l-1.8 1.8"/></symbol>
<symbol id="i-snow" viewBox="0 0 24 24"><path d="M12 2.5v19M3.8 7.2l16.4 9.6M20.2 7.2L3.8 16.8M9.5 4.5L12 6.5l2.5-2M9.5 19.5l2.5-2 2.5 2"/></symbol>
<symbol id="i-flag" viewBox="0 0 24 24"><path d="M6 21V4M6 4.5h11l-2 3.5 2 3.5H6z"/></symbol>
<symbol id="i-net" viewBox="0 0 24 24"><rect x="3" y="6" width="18" height="12" rx="1"/><path d="M7 6v12M11 6v12M15 6v12M19 6v12M3 10h18M3 14h18"/></symbol>
<symbol id="i-card" viewBox="0 0 24 24"><rect x="4" y="3" width="16" height="18" rx="2"/><path d="M8 7h8M8 11h8M8 15h5"/></symbol>
<symbol id="i-key" viewBox="0 0 24 24"><circle cx="8" cy="12" r="4"/><path d="M12 12h9M18 12v3M15.5 12v2.5"/></symbol>
<symbol id="i-sad" viewBox="0 0 24 24"><circle cx="12" cy="12" r="8.5"/><path d="M9 9.5h.01M15 9.5h.01M8.5 16c1.2-1.6 5.8-1.6 7 0"/></symbol>
<symbol id="i-smile" viewBox="0 0 24 24"><circle cx="12" cy="12" r="8.5"/><path d="M9 9.5h.01M15 9.5h.01M8.5 14c1.2 1.6 5.8 1.6 7 0"/></symbol>
<symbol id="i-glove" viewBox="0 0 24 24"><path d="M6 11V7a2 2 0 0 1 4 0v3V5.5a2 2 0 0 1 4 0V10V7.5a2 2 0 0 1 4 0V15a5 5 0 0 1-5 5H10a4 4 0 0 1-4-4z"/></symbol>
<symbol id="i-redc" viewBox="0 0 24 24"><rect x="7" y="3.5" width="10" height="17" rx="1.5" fill="currentColor" stroke="none"/></symbol>
<symbol id="i-boot" viewBox="0 0 24 24"><path d="M4 6h5l1.5 5 6 2.5A3.5 3.5 0 0 1 19 17v2H4zM4 15h9"/></symbol>
<symbol id="i-boy" viewBox="0 0 24 24"><circle cx="12" cy="8" r="4"/><path d="M5.5 20c.7-3.6 3.3-5.5 6.5-5.5s5.8 1.9 6.5 5.5M9 4.5c2-1.5 4-1.5 6 0"/></symbol>
<symbol id="i-gate" viewBox="0 0 24 24"><path d="M4 20V8l8-4 8 4v12M9 20v-7h6v7M4 12h16"/></symbol>
<symbol id="i-globe" viewBox="0 0 24 24"><circle cx="12" cy="12" r="8.5"/><path d="M3.5 12h17M12 3.5c2.8 3 2.8 14 0 17M12 3.5c-2.8 3-2.8 14 0 17"/></symbol>
<symbol id="i-list" viewBox="0 0 24 24"><path d="M8 6h12M8 12h12M8 18h12M4 6h.01M4 12h.01M4 18h.01"/></symbol>
<symbol id="i-info" viewBox="0 0 24 24"><circle cx="12" cy="12" r="8.5"/><path d="M12 11v5.5M12 7.8h.01"/></symbol>
<symbol id="i-run" viewBox="0 0 24 24"><circle cx="14" cy="5" r="2"/><path d="M13 9l-3 3 2 3-1 5M10 12L6 13M12 15l4 1 1 4M13 9l4 2 2-1"/></symbol>
<symbol id="i-shield" viewBox="0 0 24 24"><path d="M12 3l7.5 3v6c0 4.5-3.2 7.7-7.5 9-4.3-1.3-7.5-4.5-7.5-9V6z"/><path d="M9 12l2 2 4-4"/></symbol>
</defs></svg>

<div id="app">
<div id="top">
<div class="brand"><svg class="i"><use href="#i-ball"/></svg>ПУТЬ ФУТБОЛИСТА</div>
<div class="topr">
<button class="tbtn" data-act="go" data-arg="mail"><svg class="i"><use href="#i-mail"/></svg><span id="mailN">0</span></button>
<button class="tbtn" data-act="mute" id="sndBtn"><svg class="i"><use href="#i-bolt"/></svg><span id="sndTxt">Звук</span></button>
</div>
</div>

<div id="screens">

<!-- MENU -->
<section class="sc on" id="s-menu">
<div class="lb"><svg class="i"><use href="#i-ball"/></svg></div>
<h1>ПУТЬ<br>ФУТБОЛИСТА</h1>
<p class="sub">Репутация, доверие, давление прессы и большие трофеи.<br>Полные лиги Беларуси, Казахстана, Турции и Грузии.</p>
<button class="btn bg" data-act="new"><svg class="i"><use href="#i-ball"/></svg>Новая карьера</button>
<button class="btn bb" data-act="resume" id="resumeBtn" style="display:none"><svg class="i"><use href="#i-bolt"/></svg>Продолжить карьеру</button>
<button class="btn bd" data-act="go" data-arg="saves"><svg class="i"><use href="#i-save"/></svg>Сохранения: 5 слотов + облако</button>
<button class="btn bgo" data-act="tut"><svg class="i"><use href="#i-book"/></svg>Обучение: как играть</button>
<button class="btn bgh" data-act="go" data-arg="settings"><svg class="i"><use href="#i-gear"/></svg>Настройки</button>
<div class="note" style="margin-top:12px">Совет: сначала пройди обучение — там объяснены репутация, доверие и трансферные окна.</div>
</section>

<!-- SAVES -->
<section class="sc" id="s-saves">
<button class="back" data-act="go" data-arg="menu"><svg class="i"><use href="#i-left"/></svg>В меню</button>
<h2><svg class="i lg"><use href="#i-save"/></svg>Сохранения</h2>
<div class="note">5 локальных слотов для разных карьерных путей + облако, чтобы продолжить на другом устройстве.</div>
<div id="slotList"></div>
<div class="card"><div class="ct"><span class="ctl"><svg class="i"><use href="#i-cloud"/></svg>Облако</span></div><div id="cloudBox"></div></div>
<div class="card"><div class="ct"><span class="ctl"><svg class="i"><use href="#i-key"/></svg>Код переноса</span></div>
<button class="btn bd bs" style="width:100%;margin-bottom:7px" data-act="exp"><svg class="i"><use href="#i-cloud"/></svg>Показать код карьеры</button>
<div class="fg" id="expWrap" style="display:none"><textarea id="expTa" rows="3" readonly></textarea></div>
<div class="fg"><label>Вставить код</label><textarea id="impTa" rows="2" placeholder="Код сохранения"></textarea></div>
<button class="btn bg bs" style="width:100%" data-act="imp"><svg class="i"><use href="#i-save"/></svg>Загрузить код</button></div>
</section>

<!-- CREATE -->
<section class="sc" id="s-create">
<button class="back" data-act="go" data-arg="menu"><svg class="i"><use href="#i-left"/></svg>В меню</button>
<h2><svg class="i lg"><use href="#i-shirt"/></svg>Создание легенды</h2>
<div class="fg"><label>Имя</label><input id="cF" value="Александр" maxlength="14"></div>
<div class="fg"><label>Фамилия</label><input id="cL" value="Горелов" maxlength="14"></div>
<div class="fg"><label>Гражданство</label><select id="cCountry"></select></div>
<div class="fg"><label>Родной город</label><select id="cCity"></select></div>
<div class="fg"><label>Позиция</label><select id="cPos">
<option value="ST">Нападающий (ST)</option><option value="WG">Вингер (WG)</option>
<option value="CM">Полузащитник (CM)</option><option value="CB">Защитник (CB)</option><option value="GK">Вратарь (GK)</option></select></div>
<div class="fg"><label>Старт карьеры</label><select id="cStart">
<option value="academy">Академия U-15 — репутация 10</option>
<option value="pro">Профконтракт, 17 лет — репутация 20</option>
<option value="known">Известный игрок, 22 года — репутация 30</option></select></div>
<div class="note" id="cityNote"></div>
<button class="btn bg" data-act="createNext"><svg class="i"><use href="#i-right"/></svg>Далее: семья</button>
</section>

<!-- FAMILY -->
<section class="sc" id="s-family">
<button class="back" data-act="go" data-arg="create"><svg class="i"><use href="#i-left"/></svg>Назад</button>
<h2><svg class="i lg"><use href="#i-users"/></svg>Кто твои родители?</h2>
<p class="sub">Выбери сам или доверься судьбе — у каждого типа ровно <b style="color:var(--gold)">33,33%</b>.</p>
<div id="famList"></div>
<div class="roul" id="famRoul" style="display:none"><div class="ptr"></div><div class="strip" id="famStrip"></div></div>
<div class="rres" id="famRes"></div>
<div class="r2"><button class="btn bgo" data-act="famSpin" id="famSpinBtn"><svg class="i"><use href="#i-bolt"/></svg>Рулетка</button>
<button class="btn bg" data-act="famNext" id="famNextBtn" disabled><svg class="i"><use href="#i-right"/></svg>Далее</button></div>
</section>

<!-- SETUP -->
<section class="sc" id="s-setup">
<button class="back" data-act="go" data-arg="family"><svg class="i"><use href="#i-left"/></svg>Назад</button>
<h2><svg class="i lg"><use href="#i-target"/></svg>Интересы, агент, цель</h2>
<p class="sub">Выбери 2 интереса, агента для переговоров и цель карьеры.</p>
<div class="ct"><span class="ctl"><svg class="i"><use href="#i-star"/></svg>Интересы</span><span class="chip cgo" id="intCount">0/2</span></div>
<div id="intList"></div>
<div class="ct" style="margin-top:12px"><span class="ctl"><svg class="i"><use href="#i-hand"/></svg>Агент</span></div>
<div id="agentList"></div>
<div class="ct" style="margin-top:12px"><span class="ctl"><svg class="i"><use href="#i-crown"/></svg>Цель карьеры</span></div>
<div id="goalList"></div>
<button class="btn bg" data-act="setupNext" id="setupNextBtn" disabled><svg class="i"><use href="#i-right"/></svg>К рулетке клубов</button>
</section>

<!-- CLUB ROULETTE -->
<section class="sc" id="s-club">
<button class="back" data-act="go" data-arg="setup"><svg class="i"><use href="#i-left"/></svg>Назад</button>
<h2><svg class="i lg"><use href="#i-ball"/></svg>Рулетка клубов</h2>
<div class="note" id="poolNote"></div>
<div class="roul"><div class="ptr"></div><div class="strip" id="clubStrip"></div></div>
<div class="rres" id="clubRes">Крути барабан — судьба выберет клуб</div>
<button class="btn bgo" data-act="clubSpin" id="clubSpinBtn"><svg class="i"><use href="#i-bolt"/></svg>Крутить</button>
<button class="btn bg" data-act="clubOk" id="clubOkBtn" disabled><svg class="i"><use href="#i-check"/></svg>Подписать контракт</button>
</section>

<!-- JERSEY -->
<section class="sc" id="s-jersey">
<button class="back" data-act="jBack"><svg class="i"><use href="#i-left"/></svg>Назад</button>
<h2><svg class="i lg"><use href="#i-shirt"/></svg>Форма и номер</h2>
<div class="jwrap"><div class="jersey" id="jPrev"><span class="jb" id="jBadge"></span><span class="jf" id="jFlag"></span><span class="jn" id="jNum">9</span><span class="jnm" id="jName">ИГРОК</span></div></div>
<div class="fg"><label>Дизайн формы</label><select id="jStyle" data-chg="jersey"><option value="solid">Однотонная</option><option value="stripes" selected>Полосы</option><option value="half">Две половины</option><option value="sash">Диагональ</option></select></div>
<div class="fg"><label>Номер на спине</label><select id="jNumber" data-chg="jersey"></select></div>
<div class="note" id="jInfo"></div>
<button class="btn bg" data-act="jDone" id="jDoneBtn"><svg class="i"><use href="#i-ball"/></svg>Начать карьеру</button>
</section>

<!-- HUB -->
<section class="sc" id="s-hub">
<div class="hub"><span class="crest lg" id="hCrest"></span><div class="who"><div class="hn" id="hName">—</div><div class="hs" id="hSub"></div></div><span class="chip cgo" id="hLevel">U-15</span></div>
<div class="money" id="hMoney">0 ₽</div>
<div class="g4">
<div class="st">Репутация<b id="hRep">10</b></div><div class="st">Давление<b id="hPrs">12</b></div>
<div class="st">Рейтинг<b id="hOvr">58</b></div><div class="st">Досуг<b id="hLei">3</b></div></div>
<div class="g3">
<div class="st">Матчи<b id="hMatches">0/14</b></div><div class="st">Голы<b id="hGoals">0</b></div><div class="st">Ассисты<b id="hAssists">0</b></div></div>
<div id="hWindow"></div><div id="hAlerts"></div><div id="hHint"></div><div id="hWarn"></div>
<div class="card" id="hTrust"></div>
<div class="card" id="hCond"></div>
<div class="card" id="hCal"></div>
<div id="hNews"></div>
<button class="btn bg" data-act="play" id="playBtn"><svg class="i"><use href="#i-ball"/></svg>Сыграть матч</button>
<div class="r2"><button class="btn bgo" data-act="go" data-arg="training"><svg class="i"><use href="#i-dumb"/></svg>Тренировки</button>
<button class="btn bd" data-act="go" data-arg="recovery"><svg class="i"><use href="#i-spa"/></svg>Отдых</button></div>
<div class="r2"><button class="btn bv" data-act="go" data-arg="press" id="pressBtn"><svg class="i"><use href="#i-mic"/></svg>Пресса</button>
<button class="btn bd" data-act="go" data-arg="transfers"><svg class="i"><use href="#i-window"/></svg>Трансферы</button></div>
<div class="r2"><button class="btn bb" data-act="go" data-arg="tables"><svg class="i"><use href="#i-list"/></svg>Таблицы</button>
<button class="btn bd" data-act="go" data-arg="relations"><svg class="i"><use href="#i-heart"/></svg>Отношения</button></div>
<div class="r2"><button class="btn bd" data-act="go" data-arg="profile"><svg class="i"><use href="#i-card"/></svg>Профиль</button>
<button class="btn bgh" data-act="exit"><svg class="i"><use href="#i-left"/></svg>В меню</button></div>
</section>

<section class="sc" id="s-profile"><button class="back" data-act="go" data-arg="hub"><svg class="i"><use href="#i-left"/></svg>В хаб</button><h2><svg class="i lg"><use href="#i-card"/></svg>Профиль и репутация</h2><div id="profBody"></div>
<button class="btn bd" data-act="jFromHub"><svg class="i"><use href="#i-shirt"/></svg>Сменить форму и номер</button></section>

<section class="sc" id="s-calendar"><button class="back" data-act="go" data-arg="hub"><svg class="i"><use href="#i-left"/></svg>В хаб</button><h2><svg class="i lg"><use href="#i-cal"/></svg>Календарь сезона</h2>
<div class="note">Летнее ТО: июль–август. Зимнее ТО: январь–февраль. Паузы на сборные: октябрь, декабрь, март.</div>
<div id="calNow"></div><div class="cal" id="calGrid"></div>
<div class="ct" style="margin:12px 0 7px"><span class="ctl"><svg class="i"><use href="#i-mail"/></svg>Уведомления</span></div><div id="calNotif"></div></section>

<section class="sc" id="s-tables"><button class="back" data-act="go" data-arg="hub"><svg class="i"><use href="#i-left"/></svg>В хаб</button><h2><svg class="i lg"><use href="#i-list"/></svg>Турнирные таблицы</h2>
<div class="fg"><label>Турнир</label><select id="tblSel" data-chg="tbl"></select></div><div id="tblBody"></div></section>

<section class="sc" id="s-mail"><button class="back" data-act="go" data-arg="hub"><svg class="i"><use href="#i-left"/></svg>В хаб</button><h2><svg class="i lg"><use href="#i-mail"/></svg>Почта</h2><div id="mailBody"></div></section>
<section class="sc" id="s-press"><button class="back" data-act="go" data-arg="hub"><svg class="i"><use href="#i-left"/></svg>В хаб</button><h2><svg class="i lg"><use href="#i-mic"/></svg>Пресс-конференция</h2><div id="pressBody"></div></section>
<section class="sc" id="s-event"><button class="back" data-act="go" data-arg="hub"><svg class="i"><use href="#i-left"/></svg>В хаб</button><h2><svg class="i lg"><use href="#i-bolt"/></svg>Событие</h2><div id="eventBody"></div></section>
<section class="sc" id="s-analytics"><button class="back" data-act="go" data-arg="hub"><svg class="i"><use href="#i-left"/></svg>В хаб</button><h2><svg class="i lg"><use href="#i-chart"/></svg>Аналитический центр</h2><div id="anaBody"></div></section>
<section class="sc" id="s-training"><button class="back" data-act="go" data-arg="hub"><svg class="i"><use href="#i-left"/></svg>В хаб</button><h2><svg class="i lg"><use href="#i-dumb"/></svg>Тренировочная база</h2><div id="trainBody"></div></section>
<section class="sc" id="s-recovery"><button class="back" data-act="go" data-arg="hub"><svg class="i"><use href="#i-left"/></svg>В хаб</button><h2><svg class="i lg"><use href="#i-spa"/></svg>Восстановление</h2><div id="recBody"></div></section>
<section class="sc" id="s-interests"><button class="back" data-act="go" data-arg="hub"><svg class="i"><use href="#i-left"/></svg>В хаб</button><h2><svg class="i lg"><use href="#i-target"/></svg>Интересы и учёба</h2><div id="intrBody"></div></section>

<section class="sc" id="s-relations"><button class="back" data-act="go" data-arg="hub"><svg class="i"><use href="#i-left"/></svg>В хаб</button><h2><svg class="i lg"><use href="#i-heart"/></svg>Отношения</h2>
<div class="r3" style="margin-bottom:10px">
<button class="btn bd bs" data-act="relTab" data-arg="girl" id="tabGirl"><svg class="i"><use href="#i-heart"/></svg>Девушки</button>
<button class="btn bd bs" data-act="relTab" data-arg="friend" id="tabFriend"><svg class="i"><use href="#i-users"/></svg>Друзья</button>
<button class="btn bd bs" data-act="relTab" data-arg="family" id="tabFamily"><svg class="i"><use href="#i-home"/></svg>Семья</button></div>
<div id="relBody"></div></section>

<section class="sc" id="s-transfers"><button class="back" data-act="go" data-arg="hub"><svg class="i"><use href="#i-left"/></svg>В хаб</button><h2><svg class="i lg"><use href="#i-window"/></svg>Трансферы</h2><div id="trBody"></div></section>

<!-- MATCH -->
<section class="sc" id="s-match">
<button class="back" data-act="mAbort"><svg class="i"><use href="#i-left"/></svg>Прервать матч</button>
<h2 id="mTitle">Матч</h2>
<div class="card"><div class="ms"><span id="mTeams">—</span><b id="mScore">0 : 0</b><span id="mMin">0'</span></div>
<div class="tl"><div class="fill" id="mFill"></div><div id="mDots"></div><div class="cur" id="mCur"></div></div>
<div class="mc">
<button data-act="speed" data-arg="0" id="sp0"><svg class="i"><use href="#i-pause"/></svg></button>
<button data-act="speed" data-arg="1" id="sp1" class="on">×1</button>
<button data-act="speed" data-arg="2" id="sp2">×2</button>
<button data-act="speed" data-arg="4" id="sp4">×4</button>
<button data-act="dive"><svg class="i"><use href="#i-mask"/></svg>Симуляция</button>
<button data-act="mSkip"><svg class="i"><use href="#i-skip"/></svg>Пропустить</button></div></div>
<div class="card" id="feed"></div><div id="key"></div>
</section>

<!-- RESULT -->
<section class="sc" id="s-result">
<h2 id="rTitle"><svg class="i lg"><use href="#i-flag"/></svg>Матч окончен</h2>
<div class="money" id="rScore" style="font-size:34px">0 : 0</div>
<div class="card" style="text-align:center"><div style="color:var(--mut);font-size:11px">Твоя оценка</div>
<div style="font-family:var(--disp);font-weight:900;font-size:34px;color:var(--gold)" id="rRat">6.0</div>
<div class="g3" style="margin-top:8px"><div class="st">Голы<b id="rG" style="color:var(--grass)">0</b></div><div class="st">Ассисты<b id="rA" style="color:var(--gold)">0</b></div><div class="st">xG<b id="rXg">0.00</b></div></div>
<div style="font-size:11.5px;color:var(--mut);margin-top:6px;line-height:1.5" id="rComment"></div>
<div style="font-size:11.5px;color:var(--gold);margin-top:6px;font-weight:700" id="rPay"></div></div>
<div id="rDelta"></div><div id="rExtra"></div>
<div class="r2"><button class="btn bb" data-act="go" data-arg="analytics"><svg class="i"><use href="#i-chart"/></svg>Аналитика</button>
<button class="btn bg" data-act="cont"><svg class="i"><use href="#i-right"/></svg>Продолжить</button></div>
</section>

<section class="sc" id="s-season"><h2 id="sTitle"><svg class="i lg"><use href="#i-trophy"/></svg>Сезон завершён</h2><div class="card" id="sSummary"></div><div id="sTrophies"></div>
<button class="btn bgo" data-act="awards"><svg class="i"><use href="#i-medal"/></svg>Церемония награждения</button></section>

<section class="sc" id="s-awards"><h2 id="awTitle"><svg class="i lg"><use href="#i-medal"/></svg>Церемония</h2><div id="awBody"></div></section>
<section class="sc" id="s-retire"><h2><svg class="i lg"><use href="#i-crown"/></svg>Карьера завершена</h2><div id="retBody"></div></section>

<!-- PHONE -->
<section class="sc" id="s-phone"><button class="back" data-act="go" data-arg="hub"><svg class="i"><use href="#i-left"/></svg>В хаб</button><h2><svg class="i lg"><use href="#i-phone"/></svg>Телефон</h2>
<div class="phone"><div style="text-align:center;font-size:10px;color:var(--mut);margin-bottom:11px" id="phTime">12:00 · 87%</div>
<div class="apps">
<div class="app" data-act="app" data-arg="tinder"><div class="ic2" style="background:linear-gradient(140deg,#ff6fa8,#e0407f)"><svg class="i"><use href="#i-heart"/></svg></div><div class="lb">Tinder</div></div>
<div class="app" data-act="app" data-arg="x"><div class="ic2" style="background:linear-gradient(140deg,#111,#333)"><svg class="i"><use href="#i-mic"/></svg></div><div class="lb">Twitter/X</div></div>
<div class="app" data-act="app" data-arg="tt"><div class="ic2" style="background:linear-gradient(140deg,#000,#2b2b2b)"><svg class="i"><use href="#i-music"/></svg></div><div class="lb">TikTok</div></div>
<div class="app" data-act="app" data-arg="wa"><div class="ic2" style="background:linear-gradient(140deg,#25d366,#128c4a)"><svg class="i"><use href="#i-phone"/></svg></div><div class="lb">WhatsApp</div></div>
<div class="app" data-act="go" data-arg="news"><div class="ic2" style="background:linear-gradient(140deg,#2fb8ff,#1585d6)"><svg class="i"><use href="#i-book"/></svg></div><div class="lb">Новости</div></div>
<div class="app" data-act="app" data-arg="cyber"><div class="ic2" style="background:linear-gradient(140deg,#b18cff,#7d51e8)"><svg class="i"><use href="#i-game"/></svg></div><div class="lb">Киберфутбол</div></div>
</div></div></section>

<section class="sc" id="s-app"><button class="back" data-act="go" data-arg="phone"><svg class="i"><use href="#i-left"/></svg>Телефон</button><h2 id="appTitle">Приложение</h2><div id="appBody"></div></section>
<section class="sc" id="s-news"><button class="back" data-act="go" data-arg="hub"><svg class="i"><use href="#i-left"/></svg>В хаб</button><h2><svg class="i lg"><use href="#i-book"/></svg>Новости футбола</h2><div id="newsBody"></div>
<button class="btn bd" data-act="newsRefresh"><svg class="i"><use href="#i-bolt"/></svg>Обновить ленту</button></section>
<section class="sc" id="s-trophies"><button class="back" data-act="go" data-arg="hub"><svg class="i"><use href="#i-left"/></svg>В хаб</button><h2><svg class="i lg"><use href="#i-trophy"/></svg>Трофеи и награды</h2><div id="troBody"></div></section>
<section class="sc" id="s-diary"><button class="back" data-act="go" data-arg="hub"><svg class="i"><use href="#i-left"/></svg>В хаб</button><h2><svg class="i lg"><use href="#i-book"/></svg>Дневник</h2>
<div style="display:flex;gap:5px;overflow-x:auto;padding-bottom:6px;margin-bottom:8px" id="diaryYears"></div><div id="diaryList"></div></section>
<section class="sc" id="s-national"><button class="back" data-act="go" data-arg="hub"><svg class="i"><use href="#i-left"/></svg>В хаб</button><h2><svg class="i lg"><use href="#i-globe"/></svg>Национальная сборная</h2><div id="natBody"></div></section>
<section class="sc" id="s-special"><button class="back" data-act="go" data-arg="hub"><svg class="i"><use href="#i-left"/></svg>В хаб</button><h2><svg class="i lg"><use href="#i-star"/></svg>Особые матчи</h2><div id="specBody"></div></section>

<!-- SETTINGS -->
<section class="sc" id="s-settings"><button class="back" data-act="setBack"><svg class="i"><use href="#i-left"/></svg>Назад</button><h2><svg class="i lg"><use href="#i-gear"/></svg>Настройки</h2>
<div class="card"><div class="ct"><span class="ctl"><svg class="i"><use href="#i-bolt"/></svg>Звук</span></div>
<div class="row"><span class="l">Громкость</span><input type="range" id="volRange" min="0" max="100" value="70" style="width:150px;accent-color:var(--grass)" data-chg="vol"></div>
<button class="btn bd bs" style="width:100%;margin-top:7px" data-act="mute" id="muteBtn2"><svg class="i"><use href="#i-x"/></svg>Выключить звук</button></div>
<div class="card"><div class="ct"><span class="ctl"><svg class="i"><use href="#i-game"/></svg>Игра</span></div>
<div class="row"><span class="l">Сложность</span><select id="diffSel" data-chg="diff" style="width:140px"><option value="easy">Лёгкая</option><option value="norm" selected>Обычная</option><option value="hard">Хардкор</option></select></div>
<div class="row"><span class="l">Скорость матча</span><select id="spdSel" data-chg="spd" style="width:140px"><option value="1">×1</option><option value="2" selected>×2</option><option value="4">×4</option></select></div></div>
<div class="card"><div class="ct"><span class="ctl"><svg class="i"><use href="#i-save"/></svg>Данные</span></div>
<button class="btn bd bs" style="width:100%;margin-bottom:7px" data-act="go" data-arg="saves"><svg class="i"><use href="#i-save"/></svg>Сохранения</button>
<button class="btn br bs" style="width:100%" data-act="reset"><svg class="i"><use href="#i-trash"/></svg>Сбросить текущую карьеру</button></div>
<div style="text-align:center;color:var(--mut);font-size:10px;line-height:1.6">Путь Футболиста · v14<br>Репутация · Доверие · FFP · VAR · Аналитика</div>
</section>

</div>

<nav id="nav">
<div class="ni act" data-act="go" data-arg="hub" id="nav0"><svg class="i"><use href="#i-stadium"/></svg>Хаб</div>
<div class="ni" data-act="go" data-arg="tables" id="nav1"><svg class="i"><use href="#i-list"/></svg>Таблицы</div>
<div class="ni" data-act="go" data-arg="relations" id="nav2"><svg class="i"><use href="#i-heart"/></svg>Связи</div>
<div class="ni" data-act="go" data-arg="phone" id="nav3"><svg class="i"><use href="#i-phone"/></svg>Телефон</div>
<div class="ni" data-act="more" id="nav4"><svg class="i"><use href="#i-plus"/></svg>Ещё<span class="bdg" id="navBadge" style="display:none">!</span></div>
</nav>
</div>

<div class="modal" id="moreModal"><div class="sheet">
<h2 style="margin-top:0"><svg class="i lg"><use href="#i-list"/></svg>Ещё</h2>
<button class="btn bd" data-act="go" data-arg="profile"><svg class="i"><use href="#i-card"/></svg>Профиль и репутация</button>
<button class="btn bd" data-act="go" data-arg="calendar"><svg class="i"><use href="#i-cal"/></svg>Календарь</button>
<button class="btn bd" data-act="go" data-arg="analytics"><svg class="i"><use href="#i-chart"/></svg>Аналитика</button>
<button class="btn bd" data-act="go" data-arg="interests"><svg class="i"><use href="#i-target"/></svg>Интересы и учёба</button>
<button class="btn bd" data-act="go" data-arg="national"><svg class="i"><use href="#i-globe"/></svg>Сборная</button>
<button class="btn bd" data-act="go" data-arg="special"><svg class="i"><use href="#i-star"/></svg>Особые матчи</button>
<button class="btn bd" data-act="go" data-arg="trophies"><svg class="i"><use href="#i-trophy"/></svg>Трофеи</button>
<button class="btn bd" data-act="go" data-arg="diary"><svg class="i"><use href="#i-book"/></svg>Дневник</button>
<button class="btn bd" data-act="go" data-arg="news"><svg class="i"><use href="#i-book"/></svg>Новости</button>
<button class="btn bd" data-act="go" data-arg="saves"><svg class="i"><use href="#i-save"/></svg>Сохранения</button>
<button class="btn bgo" data-act="tut"><svg class="i"><use href="#i-book"/></svg>Обучение</button>
<button class="btn bd" data-act="go" data-arg="settings"><svg class="i"><use href="#i-gear"/></svg>Настройки</button>
<button class="btn bgh" data-act="moreClose"><svg class="i"><use href="#i-x"/></svg>Закрыть</button>
</div></div>

<div class="tut" id="tutModal"><div class="tutbox">
<div class="tuticon" id="tutIcon"><svg class="i xl"><use href="#i-ball"/></svg></div>
<div class="tuttitle" id="tutTitle"></div><div class="tuttext" id="tutText"></div>
<div class="tutdots" id="tutDots"></div>
<div class="r2"><button class="btn bd bs" data-act="tutPrev" id="tutPrev"><svg class="i"><use href="#i-left"/></svg>Назад</button>
<button class="btn bg bs" data-act="tutNext" id="tutNext"><svg class="i"><use href="#i-right"/></svg>Дальше</button></div>
<button class="btn bgh bs" style="width:100%;margin-top:7px" data-act="tutClose"><svg class="i"><use href="#i-x"/></svg>Пропустить обучение</button>
</div></div>

<div id="toast"></div>

<script>
(function(){
'use strict';
var $=function(id){return document.getElementById(id);};
function svg(n,cls){return '<svg class="i '+(cls||'')+'"><use href="#i-'+n+'"/></svg>';}
function esc(s){return String(s).replace(/[&<>"]/g,function(c){return {'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;'}[c];});}
function cl(v,a,b){return Math.max(a,Math.min(b,v));}
function nf(v){return typeof v==='number'&&isFinite(v)?v:0;}
function rnd(a,b){return a+Math.random()*(b-a);}
function ri(a,b){return Math.floor(rnd(a,b+1));}
function pk(a){return a[Math.floor(Math.random()*a.length)];}
function money(n){n=Math.round(nf(n));var s=n<0?'−':'';n=Math.abs(n);
if(n>=1e9)return s+(n/1e9).toFixed(1).replace('.0','')+' млрд ₽';
if(n>=1e6)return s+(n/1e6).toFixed(1).replace('.0','')+' млн ₽';
if(n>=1e3)return s+Math.round(n/1e3)+' тыс ₽';return s+n+' ₽';}

/* ---------- FLAGS ---------- */
function bandsH(){var c=[].slice.call(arguments),h=40/c.length,o='';for(var i=0;i<c.length;i++)o+='<rect y="'+(i*h).toFixed(2)+'" width="60" height="'+(h+.05).toFixed(2)+'" fill="'+c[i]+'"/>';return o;}
function bandsV(){var c=[].slice.call(arguments),w=60/c.length,o='';for(var i=0;i<c.length;i++)o+='<rect x="'+(i*w).toFixed(2)+'" width="'+(w+.05).toFixed(2)+'" height="40" fill="'+c[i]+'"/>';return o;}
function nordic(bg,cr,w,ox){return '<rect width="60" height="40" fill="'+bg+'"/><rect x="'+ox+'" width="'+w+'" height="40" fill="'+cr+'"/><rect y="'+(20-w/2)+'" width="60" height="'+w+'" fill="'+cr+'"/>';}
function star(cx,cy,r,f,n){n=n||5;var p=[];for(var i=0;i<n*2;i++){var a=-Math.PI/2+i*Math.PI/n,rr=i%2?r*.42:r;p.push((cx+Math.cos(a)*rr).toFixed(1)+','+(cy+Math.sin(a)*rr).toFixed(1));}return '<polygon points="'+p.join(' ')+'" fill="'+f+'"/>';}
function crescent(cx,cy,r,f,bg){return '<circle cx="'+cx+'" cy="'+cy+'" r="'+r+'" fill="'+f+'"/><circle cx="'+(cx+r*.34)+'" cy="'+cy+'" r="'+(r*.8)+'" fill="'+bg+'"/>';}
var UJ='<rect width="30" height="20" fill="#00247D"/><path d="M0 0L30 20M30 0L0 20" stroke="#fff" stroke-width="4"/><path d="M0 0L30 20M30 0L0 20" stroke="#CF142B" stroke-width="2"/><rect x="12" width="6" height="20" fill="#fff"/><rect y="7" width="30" height="6" fill="#fff"/><rect x="13.5" width="3" height="20" fill="#CF142B"/><rect y="8.5" width="30" height="3" fill="#CF142B"/>';
var USSTR='';for(var ui=0;ui<13;ui++)USSTR+='<rect y="'+(ui*40/13).toFixed(2)+'" width="60" height="'+(40/13+.05).toFixed(2)+'" fill="'+(ui%2?'#fff':'#B22234')+'"/>';
var USST='';for(var uj=0;uj<20;uj++)USST+=star(3+(uj%5)*5.2,3+Math.floor(uj/5)*4.6,1.5,'#fff');
var GRSTR='';for(var gi=0;gi<9;gi++)GRSTR+='<rect y="'+(gi*40/9).toFixed(2)+'" width="60" height="'+(40/9+.05).toFixed(2)+'" fill="'+(gi%2?'#fff':'#0D5EAF')+'"/>';
var CVST='';for(var ci=0;ci<10;ci++){var ca=-Math.PI/2+ci*Math.PI/5;CVST+=star(22+Math.cos(ca)*8,26+Math.sin(ca)*8,1.5,'#F7D116');}
var FLAGS={
RU:bandsH('#fff','#0039A6','#D52B1E'),
GB:'<rect width="60" height="40" fill="#fff"/><rect x="25" width="10" height="40" fill="#CE1124"/><rect y="15" width="60" height="10" fill="#CE1124"/>',
SC:'<rect width="60" height="40" fill="#005EB8"/><path d="M0 0L60 40M60 0L0 40" stroke="#fff" stroke-width="8"/>',
ES:'<rect width="60" height="40" fill="#AA151B"/><rect y="10" width="60" height="20" fill="#F1BF00"/><rect x="11" y="14" width="9" height="12" rx="2" fill="#AA151B"/>',
DE:bandsH('#000','#DD0000','#FFCE00'),IT:bandsV('#009246','#fff','#CE2B37'),FR:bandsV('#002395','#fff','#ED2939'),
PT:'<rect width="60" height="40" fill="#FF0000"/><rect width="24" height="40" fill="#006600"/><circle cx="24" cy="20" r="8.5" fill="none" stroke="#FFD700" stroke-width="2.4"/><circle cx="24" cy="20" r="4.6" fill="#fff" stroke="#003399" stroke-width="2.4"/>',
NL:bandsH('#AE1C28','#fff','#21468B'),
TR:'<rect width="60" height="40" fill="#E30A17"/>'+crescent(23,20,9,'#fff','#E30A17')+star(38,20,5,'#fff'),
BY:'<rect width="60" height="40" fill="#CE1720"/><rect y="26" width="60" height="14" fill="#007C30"/><rect width="8" height="26" fill="#fff"/><path d="M4 3l2.5 3.5L4 10 1.5 6.5zM4 13l2.5 3.5L4 20l-2.5-3.5z" fill="#CE1720"/>',
KZ:'<rect width="60" height="40" fill="#00AFCA"/><circle cx="32" cy="17" r="7" fill="#FEC50C"/><path d="M20 26q12-6 24 0q-12 4-24 0z" fill="#FEC50C"/><rect x="2" width="5" height="40" fill="#FEC50C" opacity=".85"/>',
UA:bandsH('#0057B7','#FFD700'),
GE:'<rect width="60" height="40" fill="#fff"/><rect x="25" width="10" height="40" fill="#FF0000"/><rect y="15" width="60" height="10" fill="#FF0000"/><path d="M12 6v8M8 10h8M48 6v8M44 10h8M12 26v8M8 30h8M48 26v8M44 30h8" stroke="#FF0000" stroke-width="2.4"/>',
RS:bandsH('#C6363C','#0C4076','#fff')+'<path d="M17 12h11v11c0 5-5.5 8-5.5 8S17 28 17 23z" fill="#C6363C" stroke="#fff" stroke-width="1.2"/>',
HR:bandsH('#FF0000','#fff','#171796')+'<path d="M23 11h14v10c0 6-7 9-7 9s-7-3-7-9z" fill="#fff"/><path d="M23 11h3.5v3.5H23zM30 11h3.5v3.5H30zM26.5 14.5h3.5v3.5h-3.5zM33.5 14.5H37v3.5h-3.5zM23 18h3.5v3.5H23zM30 18h3.5v3.5H30z" fill="#D0021B"/>',
BE:bandsV('#000','#FDDA24','#EF3340'),SE:nordic('#006AA7','#FECC00',8,17),
NO:'<rect width="60" height="40" fill="#BA0C2F"/><rect x="15" width="12" height="40" fill="#fff"/><rect y="14" width="60" height="12" fill="#fff"/><rect x="18" width="6" height="40" fill="#00205B"/><rect y="17" width="60" height="6" fill="#00205B"/>',
PL:bandsH('#fff','#DC143C'),HU:bandsH('#CD2A3E','#fff','#436F4D'),
BR:'<rect width="60" height="40" fill="#009C3B"/><path d="M30 4L56 20 30 36 4 20z" fill="#FFDF00"/><circle cx="30" cy="20" r="9" fill="#002776"/><path d="M21.6 17.5q8.4-3.4 16.8 1.4" stroke="#fff" stroke-width="2.2" fill="none"/>',
AR:bandsH('#74ACDF','#fff','#74ACDF')+'<circle cx="30" cy="20" r="4.6" fill="#F6B40E"/>',
US:USSTR+'<rect width="26" height="21.6" fill="#3C3B6E"/>'+USST,
MX:bandsV('#006847','#fff','#CE1126')+'<circle cx="30" cy="20" r="6" fill="none" stroke="#0f6b32" stroke-width="1.6"/>',
CA:'<rect width="60" height="40" fill="#fff"/><rect width="15" height="40" fill="#FF0000"/><rect x="45" width="15" height="40" fill="#FF0000"/><path d="M30 8l2.2 5 4-1.4-2 4.6 4.4 1.4-4.6 3 .8 3.4-4.8-1v6h-1.2v-6l-4.8 1 .8-3.4-4.6-3 4.4-1.4-2-4.6 4 1.4z" fill="#FF0000"/>',
JP:'<rect width="60" height="40" fill="#fff"/><circle cx="30" cy="20" r="12" fill="#BC002D"/>',
KR:'<rect width="60" height="40" fill="#fff"/><path d="M30 12a8 8 0 0 1 0 16a4 4 0 0 1 0-8a4 4 0 0 0 0-8z" fill="#CD2E3A"/><path d="M30 12a8 8 0 0 0 0 16a4 4 0 0 0 0-8a4 4 0 0 1 0-8z" fill="#0047A0"/>',
NG:bandsV('#008751','#fff','#008751'),SN:bandsV('#00853F','#FDEF42','#E31B23')+star(30,20,6,'#00853F'),
EG:bandsH('#CE1126','#fff','#000')+'<path d="M30 14l4 3-1.5 6h-5L26 17z" fill="#C09300"/>',
MA:'<rect width="60" height="40" fill="#C1272D"/><polygon points="30,9 33.5,26 21,15 39,15 26.5,26" fill="none" stroke="#006233" stroke-width="2.2"/>',
DK:nordic('#C8102E','#fff',8,17),
GR:GRSTR+'<rect width="22" height="22" fill="#0D5EAF"/><rect x="9" width="4" height="22" fill="#fff"/><rect y="9" width="22" height="4" fill="#fff"/>',
CZ:'<rect width="60" height="20" fill="#fff"/><rect y="20" width="60" height="20" fill="#D7141A"/><path d="M0 0L30 20 0 40z" fill="#11457E"/>',
AT:bandsH('#ED2939','#fff','#ED2939'),
CH:'<rect width="60" height="40" fill="#D52B1E"/><rect x="26" y="8" width="8" height="24" fill="#fff"/><rect x="18" y="16" width="24" height="8" fill="#fff"/>',
QA:'<rect width="60" height="40" fill="#8A1538"/><path d="M0 0h18l6 2.2-6 2.2 6 2.2-6 2.2 6 2.2-6 2.2 6 2.2-6 2.2 6 2.2-6 2.2 6 2.2-6 2.2 6 2.2-6 2.2 6 2.2-6 2.2H0z" fill="#fff"/>',
SA:'<rect width="60" height="40" fill="#006C35"/><path d="M14 15q4-3 8 0t8 0t8 0t8 0" stroke="#fff" stroke-width="2" fill="none"/><rect x="12" y="26" width="36" height="2.2" rx="1" fill="#fff"/>',
IR:bandsH('#239F40','#fff','#DA0000')+'<path d="M30 15l3 5-3 5-3-5z" fill="#DA0000"/>',
AU:'<rect width="60" height="40" fill="#00247D"/>'+UJ+star(15,32,4.5,'#fff',7)+star(45,10,3,'#fff',7)+star(50,22,2.6,'#fff',7)+star(41,28,2.6,'#fff',7),
PY:bandsH('#D52B1E','#fff','#0038A8')+'<circle cx="30" cy="20" r="5.4" fill="#fff" stroke="#00923F" stroke-width="1.4"/>',
EC:'<rect width="60" height="20" fill="#FFDD00"/><rect y="20" width="60" height="10" fill="#034EA2"/><rect y="30" width="60" height="10" fill="#ED1C24"/>',
TN:'<rect width="60" height="40" fill="#E70013"/><circle cx="30" cy="20" r="11" fill="#fff"/>'+crescent(28,20,7,'#E70013','#fff')+star(33,20,4,'#E70013'),
NZ:'<rect width="60" height="40" fill="#00247D"/>'+UJ+star(46,10,2.4,'#CF142B')+star(52,22,2.4,'#CF142B')+star(42,28,2.4,'#CF142B')+star(48,34,2.4,'#CF142B'),
CV:'<rect width="60" height="40" fill="#003893"/><rect y="23" width="60" height="3" fill="#fff"/><rect y="26" width="60" height="3" fill="#CF2027"/><rect y="29" width="60" height="3" fill="#fff"/>'+CVST,
DZ:'<rect width="30" height="40" fill="#006233"/><rect x="30" width="30" height="40" fill="#fff"/>'+crescent(28,20,8,'#D21034','#fff')+star(37,20,5,'#D21034'),
UZ:bandsH('#0099B5','#fff','#1EB53A')+'<rect y="12.6" width="60" height="1.4" fill="#CE1126"/><rect y="26" width="60" height="1.4" fill="#CE1126"/>'+crescent(9,7,4.4,'#fff','#0099B5'),
ZA:'<rect width="60" height="40" fill="#fff"/><path d="M0 0h20l20 20-20 20H0z" fill="#007A4D"/><path d="M0 5l15 15L0 35z" fill="#000"/><path d="M0 9l11 11L0 31z" fill="#FFB612"/><path d="M24 0h36v13H37z" fill="#DE3831"/><path d="M24 40h36V27H37z" fill="#002395"/><path d="M20 0l20 20-20 20" stroke="#fff" stroke-width="6" fill="none"/><path d="M20 0l20 20-20 20" stroke="#007A4D" stroke-width="3" fill="none"/>'};
var CN={RU:"Россия",GB:"Англия",SC:"Шотландия",ES:"Испания",DE:"Германия",IT:"Италия",FR:"Франция",PT:"Португалия",NL:"Нидерланды",TR:"Турция",BY:"Беларусь",KZ:"Казахстан",UA:"Украина",GE:"Грузия",RS:"Сербия",HR:"Хорватия",BE:"Бельгия",SE:"Швеция",NO:"Норвегия",PL:"Польша",HU:"Венгрия",BR:"Бразилия",AR:"Аргентина",US:"США",MX:"Мексика",CA:"Канада",JP:"Япония",KR:"Южная Корея",NG:"Нигерия",SN:"Сенегал",EG:"Египет",MA:"Марокко",DK:"Дания",GR:"Греция",CZ:"Чехия",AT:"Австрия",CH:"Швейцария",QA:"Катар",SA:"Саудовская Аравия",IR:"Иран",AU:"Австралия",PY:"Парагвай",EC:"Эквадор",TN:"Тунис",NZ:"Новая Зеландия",CV:"Кабо-Верде",DZ:"Алжир",UZ:"Узбекистан",ZA:"ЮАР"};
var CC=Object.keys(CN);
function flag(c,cls){return '<span class="flag '+(cls||'')+'"><svg viewBox="0 0 60 40" preserveAspectRatio="none">'+(FLAGS[c]||'<rect width="60" height="40" fill="#345"/>')+'</svg></span>';}
var NATR={ES:96,AR:95,FR:95,GB:94,MA:90,PT:90,BR:90,BE:89,NL:88,DE:88,HR:86,IT:86,CH:83,DK:83,JP:83,SN:82,NO:82,IR:81,MX:81,US:81,EC:81,AT:80,KR:80,AU:79,UA:79,TR:79,RS:78,SE:77,EG:77,CZ:76,NG:76,PY:76,SC:75,PL:75,HU:75,DZ:75,RU:74,TN:74,CA:74,GE:73,QA:72,UZ:72,CV:70,ZA:69,SA:68,BY:65,KZ:63,NZ:62};
var UEFA={RU:1,GB:1,SC:1,ES:1,DE:1,IT:1,FR:1,PT:1,NL:1,TR:1,BY:1,KZ:1,UA:1,GE:1,RS:1,HR:1,BE:1,SE:1,NO:1,PL:1,HU:1,DK:1,GR:1,CZ:1,AT:1,CH:1};
var LEAG={RU:"РПЛ",GB:"АПЛ",SC:"Премьершип",ES:"Ла Лига",DE:"Бундеслига",IT:"Серия А",FR:"Лига 1",PT:"Примейра",NL:"Эредивизи",TR:"Суперлига",BY:"Высшая лига",KZ:"Премьер-лига",UA:"УПЛ",GE:"Эровнули лига",RS:"Суперлига",HR:"ХНЛ",BE:"Про-лига",SE:"Аллсвенскан",NO:"Элитсерия",PL:"Экстракласса",HU:"NB I",BR:"Серия A",AR:"Примера",US:"MLS",MX:"Лига MX",CA:"CPL",JP:"J1",KR:"K-лига",NG:"NPFL",SN:"Лига 1",EG:"Премьер-лига",MA:"Ботола",DK:"Суперлига",GR:"Суперлига",CZ:"Первая лига",AT:"Бундеслига",CH:"Суперлига",QA:"Лига звёзд",SA:"Про-лига",IR:"Про-лига",AU:"A-лига",PY:"Примера",EC:"Серия A",TN:"Лига 1",NZ:"Национальная",CV:"Чемпионат",DZ:"Лига 1",UZ:"Суперлига",ZA:"Премьер-лига"};
var RAW=[
"Акрон|Тольятти|RU|#d21f2e|#111111|64","Ахмат|Грозный|RU|#0f8a3d|#ffffff|66","Балтика|Калининград|RU|#1f4fa3|#ffffff|63","Динамо Москва|Москва|RU|#ffffff|#1f6fd6|72","Динамо Махачкала|Махачкала|RU|#ffffff|#1f4fa3|60","Зенит|Санкт-Петербург|RU|#1f9fe0|#ffffff|78","Краснодар|Краснодар|RU|#101418|#18a05a|76","Крылья Советов|Самара|RU|#ffffff|#57b7e8|63","Локомотив|Москва|RU|#c8102e|#0f8a3d|73","Оренбург|Оренбург|RU|#1f4fa3|#ffffff|61","Родина|Москва|RU|#ffffff|#57b7e8|58","Ростов|Ростов-на-Дону|RU|#ffd23f|#1f4fa3|67","Рубин|Казань|RU|#9b1b30|#0f8a3d|66","Спартак|Москва|RU|#c8102e|#ffffff|75","Факел|Воронеж|RU|#ffffff|#1f4fa3|59","ЦСКА|Москва|RU|#c8102e|#1f4fa3|74",
"БАТЭ|Борисов|BY|#1f4fa3|#f5c542|62","Динамо Минск|Минск|BY|#ffffff|#1f6fd6|61","Динамо Брест|Брест|BY|#12295c|#ffffff|58","Ислочь|Минский район|BY|#ffffff|#1f4fa3|56","Неман|Гродно|BY|#f5c542|#0f8a3d|57","Гомель|Гомель|BY|#0f8a3d|#ffffff|55","Витебск|Витебск|BY|#1f4fa3|#ffffff|54","Шахтёр Солигорск|Солигорск|BY|#f5c542|#111111|60","Торпедо-БелАЗ|Жодино|BY|#c8102e|#111111|57","Барановичи|Барановичи|BY|#c8102e|#ffffff|50","Днепр-Могилёв|Могилёв|BY|#c8102e|#ffffff|51","Белшина|Бобруйск|BY|#c8102e|#ffffff|52","Минск|Минск|BY|#1f4fa3|#ffffff|55","Сморгонь|Сморгонь|BY|#f58220|#ffffff|49","Нафтан|Новополоцк|BY|#c8102e|#111111|53","Арсенал Дзержинск|Дзержинск|BY|#c8102e|#ffffff|53",
"Кайрат|Алматы|KZ|#f5c542|#111111|60","Астана|Астана|KZ|#87d8f7|#f5c542|61","Тобол|Костанай|KZ|#0f8a3d|#f5c542|57","Ордабасы|Шымкент|KZ|#ffffff|#1f4fa3|57","Актобе|Актобе|KZ|#c8102e|#ffffff|58","Кайсар|Кызылорда|KZ|#0f8a3d|#111111|52","Шахтёр Караганда|Караганда|KZ|#f58220|#111111|53","Елимай|Семей|KZ|#c8102e|#ffffff|54","Окжетпес|Кокшетау|KZ|#1f4fa3|#ffffff|50","Иртыш|Павлодар|KZ|#1f4fa3|#ffffff|51","Алтай|Усть-Каменогорск|KZ|#f5c542|#111111|49","Каспий|Актау|KZ|#1f4fa3|#ffffff|48","Кызылжар|Петропавловск|KZ|#c8102e|#ffffff|50","Атырау|Атырау|KZ|#f5c542|#1f4fa3|50","Улытау|Жезказган|KZ|#1f4fa3|#ffffff|47","Женис|Астана|KZ|#c8102e|#ffffff|52",
"Галатасарай|Стамбул|TR|#a90432|#f5c542|79","Фенербахче|Стамбул|TR|#f5e042|#12295c|78","Бешикташ|Стамбул|TR|#111111|#ffffff|74","Трабзонспор|Трабзон|TR|#8b1a4a|#87d8f7|70","Башакшехир|Стамбул|TR|#12295c|#f58220|68","Аланьяспор|Аланья|TR|#f58220|#0f8a3d|61","Антальяспор|Анталья|TR|#c8102e|#ffffff|61","Газиантеп|Газиантеп|TR|#c8102e|#111111|63","Ризеспор|Ризе|TR|#1f4fa3|#ffffff|59","Эюпспор|Стамбул|TR|#592c82|#ffffff|60","Карагюмрюк|Стамбул|TR|#c8102e|#111111|60","Генчлербирлиги|Анкара|TR|#c8102e|#111111|57","Гёзтепе|Измир|TR|#c8102e|#f5c542|62","Касымпаша|Стамбул|TR|#1f4fa3|#ffffff|60","Кайсериспор|Кайсери|TR|#f5c542|#c8102e|62","Коджаэлиспор|Измит|TR|#c8102e|#ffffff|56","Самсунспор|Самсун|TR|#c8102e|#ffffff|64","Коньяспор|Конья|TR|#0f8a3d|#ffffff|62",
"Иберия 1999|Тбилиси|GE|#c8102e|#ffffff|58","Динамо Тбилиси|Тбилиси|GE|#1f4fa3|#ffffff|57","Торпедо Кутаиси|Кутаиси|GE|#ffffff|#111111|55","Динамо Батуми|Батуми|GE|#1f4fa3|#ffffff|56","Дила|Гори|GE|#c8102e|#1f4fa3|54","Рустави|Рустави|GE|#c8102e|#111111|50","Спаери|Тбилиси|GE|#f5c542|#111111|48","Самгурали|Цхалтубо|GE|#1f4fa3|#ffffff|49","Гагра|Гагра|GE|#f5c542|#111111|47","Мешахте|Ткибули|GE|#c8102e|#ffffff|46",
"Арсенал|Лондон|GB|#ef0107|#ffffff|93","Астон Вилла|Бирмингем|GB|#670e36|#95bfe5|84","Борнмут|Борнмут|GB|#c8102e|#111111|76","Брентфорд|Лондон|GB|#e30613|#ffffff|75","Брайтон|Брайтон|GB|#0057b8|#ffffff|78","Челси|Лондон|GB|#034694|#f5c542|88","Кристал Пэлас|Лондон|GB|#ffffff|#1b458f|75","Эвертон|Ливерпуль|GB|#003399|#f5c542|74","Фулхэм|Лондон|GB|#ffffff|#111111|74","Ливерпуль|Ливерпуль|GB|#8f1330|#c8102e|90","Манчестер Сити|Манчестер|GB|#6cabdd|#ffffff|91","Манчестер Юнайтед|Манчестер|GB|#da291c|#111111|85","Ньюкасл|Ньюкасл|GB|#241f20|#ffffff|82","Ноттингем Форест|Ноттингем|GB|#dd0000|#ffffff|76","Тоттенхэм|Лондон|GB|#ffffff|#132257|83","Вест Хэм|Лондон|GB|#7a263a|#1bb1e7|77","Лидс|Лидс|GB|#ffffff|#1d428a|72","Ипсвич|Ипсвич|GB|#0057b8|#ffffff|68","Вулверхэмптон|Вулверхэмптон|GB|#fdb913|#111111|73","Лестер|Лестер|GB|#003090|#ffffff|70",
"Селтик|Глазго|SC|#0f8a3d|#ffffff|76","Рейнджерс|Глазго|SC|#1f4fa3|#ffffff|74","Абердин|Абердин|SC|#c8102e|#ffffff|64","Хартс|Эдинбург|SC|#8b1a4a|#ffffff|65",
"Барселона|Барселона|ES|#a50044|#004d98|91","Реал Мадрид|Мадрид|ES|#ffffff|#0a5c36|94","Атлетико|Мадрид|ES|#cb3524|#ffffff|86","Атлетик|Бильбао|ES|#ee2523|#ffffff|79","Бетис|Севилья|ES|#0f8a3d|#ffffff|77","Сельта|Виго|ES|#8ac3ee|#ffffff|73","Хетафе|Хетафе|ES|#005999|#ffffff|72","Райо Вальекано|Мадрид|ES|#ffffff|#e53027|71","Валенсия|Валенсия|ES|#ffffff|#ee3524|74","Реал Сосьедад|Сан-Себастьян|ES|#0067b1|#ffffff|78","Эспаньол|Барселона|ES|#007fc8|#ffffff|70","Севилья|Севилья|ES|#ffffff|#d81e05|76","Алавес|Витория|ES|#0761af|#ffffff|68","Эльче|Эльче|ES|#ffffff|#0f8a3d|66","Леванте|Валенсия|ES|#a50044|#004d98|65","Осасуна|Памплона|ES|#d91a21|#0a1f44|70","Мальорка|Пальма|ES|#c8102e|#111111|70","Жирона|Жирона|ES|#c8102e|#ffffff|74","Вильярреал|Вильярреал|ES|#ffe667|#005187|79","Овьедо|Овьедо|ES|#1f4fa3|#ffffff|63",
"Бавария|Мюнхен|DE|#dc052d|#ffffff|93","Аугсбург|Аугсбург|DE|#f2ece1|#ba3733|70","Боруссия Дортмунд|Дортмунд|DE|#fde100|#111111|88","Байер|Леверкузен|DE|#e32221|#111111|87","Боруссия М|Мёнхенгладбах|DE|#ffffff|#0f8a3d|73","Кёльн|Кёльн|DE|#ffffff|#e30613|69","Вердер|Бремен|DE|#0f8a3d|#ffffff|72","Гамбург|Гамбург|DE|#a9d0f0|#1c2c5b|68","РБ Лейпциг|Лейпциг|DE|#ffffff|#dd0741|83","Унион|Берлин|DE|#e30613|#f5c542|72","Айнтрахт|Франкфурт|DE|#111111|#e1000f|78","Майнц|Майнц|DE|#c3141e|#ffffff|71","Фрайбург|Фрайбург|DE|#e30613|#ffffff|74","Хоффенхайм|Зинсхайм|DE|#1961b5|#ffffff|72","Штутгарт|Штутгарт|DE|#ffffff|#e32219|79","Санкт-Паули|Гамбург|DE|#6b4226|#ffffff|64","Хайденхайм|Хайденхайм|DE|#c8102e|#1f4fa3|65","Вольфсбург|Вольфсбург|DE|#65b32e|#ffffff|72",
"Милан|Милан|IT|#fb090b|#111111|85","Аталанта|Бергамо|IT|#111111|#1b458f|82","Болонья|Болонья|IT|#a21c26|#1b2f56|76","Кальяри|Кальяри|IT|#a21c26|#1b2f56|66","Комо|Комо|IT|#1b458f|#ffffff|72","Фиорентина|Флоренция|IT|#592c82|#ffffff|76","Кремонезе|Кремона|IT|#8f1330|#c0c0c0|63","Дженоа|Генуя|IT|#8f1330|#1b2f56|68","Интер|Милан|IT|#0068a8|#111111|91","Ювентус|Турин|IT|#111111|#ffffff|86","Лацио|Рим|IT|#87d8f7|#ffffff|78","Лечче|Лечче|IT|#f5c542|#c8102e|66","Наполи|Неаполь|IT|#12a0d7|#ffffff|87","Парма|Парма|IT|#f2ece1|#111111|68","Пиза|Пиза|IT|#1b2f56|#111111|62","Рома|Рим|IT|#8e1f2f|#f0bc42|80","Сассуоло|Сассуоло|IT|#0f8a3d|#111111|69","Торино|Турин|IT|#8b1a1a|#ffffff|70","Удинезе|Удине|IT|#111111|#ffffff|70","Верона|Верона|IT|#f5c542|#1b458f|66",
"ПСЖ|Париж|FR|#004170|#da291c|92","Марсель|Марсель|FR|#ffffff|#2faee0|80","Лион|Лион|FR|#ffffff|#da020e|77","Монако|Монако|FR|#e2001a|#ffffff|79","Лилль|Лилль|FR|#ffffff|#e01e13|78","Ренн|Ренн|FR|#e13327|#111111|74","Ницца|Ницца|FR|#c8102e|#111111|74","Ланс|Ланс|FR|#f5c542|#c8102e|75","Гавр|Гавр|FR|#87d8f7|#0a3a66|64","Брест|Брест|FR|#e30613|#ffffff|72","Страсбур|Страсбур|FR|#0057b8|#ffffff|71","Пари ФК|Париж|FR|#1b458f|#ffffff|66","Тулуза|Тулуза|FR|#592c82|#ffffff|69","Анже|Анже|FR|#111111|#ffffff|63","Лорьян|Лорьян|FR|#f58220|#111111|64","Осер|Осер|FR|#ffffff|#0057b8|66","Нант|Нант|FR|#f5e042|#0f8a3d|66","Мец|Мец|FR|#8b1a4a|#ffffff|62",
"Бенфика|Лиссабон|PT|#e30613|#ffffff|81","Порту|Порту|PT|#004191|#ffffff|80","Спортинг|Лиссабон|PT|#0f8a3d|#ffffff|81","Брага|Брага|PT|#c8102e|#ffffff|72",
"Аякс|Амстердам|NL|#ffffff|#c8102e|78","ПСВ|Эйндховен|NL|#e30613|#ffffff|80","Фейеноорд|Роттердам|NL|#c8102e|#111111|79","АЗ|Алкмар|NL|#e30613|#ffffff|72","Твенте|Энсхеде|NL|#e30613|#ffffff|70","Утрехт|Утрехт|NL|#e30613|#ffffff|67",
"Шахтёр|Донецк|UA|#f58220|#111111|74","Динамо Киев|Киев|UA|#ffffff|#1f6fd6|72","Днепр-1|Днепр|UA|#1f4fa3|#f5c542|64",
"Црвена Звезда|Белград|RS|#c8102e|#ffffff|72","Партизан|Белград|RS|#111111|#ffffff|68",
"Динамо Загреб|Загреб|HR|#1f4fa3|#ffffff|72","Хайдук|Сплит|HR|#ffffff|#c8102e|68",
"Брюгге|Брюгге|BE|#111111|#1f4fa3|76","Андерлехт|Брюссель|BE|#592c82|#ffffff|72","Генк|Генк|BE|#1f4fa3|#ffffff|71","Юнион СЖ|Брюссель|BE|#1f4fa3|#f5c542|73",
"Мальмё|Мальмё|SE|#87d8f7|#ffffff|66","АИК|Стокгольм|SE|#111111|#f5c542|63","Хаммарбю|Стокгольм|SE|#0f8a3d|#ffffff|63",
"Будё-Глимт|Будё|NO|#f5e042|#111111|72","Бранн|Берген|NO|#c8102e|#3a3f47|66","Мольде|Мольде|NO|#ffffff|#1f4fa3|65",
"Легия|Варшава|PL|#ffffff|#111111|66","Лех|Познань|PL|#ffffff|#1f4fa3|67","Ракув|Ченстохова|PL|#c8102e|#1f4fa3|63",
"Ференцварош|Будапешт|HU|#0f8a3d|#ffffff|68","Уйпешт|Будапешт|HU|#592c82|#ffffff|59",
"Фламенго|Рио-де-Жанейро|BR|#c8102e|#111111|78","Палмейрас|Сан-Паулу|BR|#0f8a3d|#ffffff|78","Ботафого|Рио-де-Жанейро|BR|#111111|#ffffff|73",
"Бока Хуниорс|Буэнос-Айрес|AR|#12295c|#f5c542|74","Ривер Плейт|Буэнос-Айрес|AR|#ffffff|#c8102e|75","Расинг|Авельянеда|AR|#87d8f7|#ffffff|68",
"Интер Майами|Майами|US|#f7b5cd|#111111|70","ЛАФК|Лос-Анджелес|US|#111111|#c39e6d|68","ЛА Гэлакси|Лос-Анджелес|US|#ffffff|#12295c|66",
"Америка|Мехико|MX|#f5e042|#12295c|70","Гвадалахара|Гвадалахара|MX|#c8102e|#ffffff|68","Монтеррей|Монтеррей|MX|#12295c|#ffffff|69",
"Торонто|Торонто|CA|#c8102e|#ffffff|63","Монреаль|Монреаль|CA|#1f4fa3|#ffffff|60",
"Виссел Кобе|Кобе|JP|#8b1a4a|#ffffff|66","Урава|Сайтама|JP|#c8102e|#ffffff|65","Кавасаки|Кавасаки|JP|#1f9fe0|#111111|65",
"Ульсан|Ульсан|KR|#1f4fa3|#ffffff|65","Чонбук|Чонджу|KR|#0f8a3d|#ffffff|64","Сеул|Сеул|KR|#c8102e|#111111|62",
"Эньимба|Аба|NG|#0f8a3d|#ffffff|55","Рейнджерс Энугу|Энугу|NG|#c8102e|#ffffff|52",
"Женерасьон Фут|Дакар|SN|#0f8a3d|#f5c542|55","АСК Жарааф|Дакар|SN|#0f8a3d|#ffffff|52",
"Аль-Ахли|Каир|EG|#c8102e|#ffffff|68","Замалек|Каир|EG|#ffffff|#c8102e|65",
"Раджа|Касабланка|MA|#0f8a3d|#ffffff|63","Видад|Касабланка|MA|#c8102e|#ffffff|64",
"Копенгаген|Копенгаген|DK|#ffffff|#1f4fa3|70","Мидтьюлланн|Хернинг|DK|#111111|#c8102e|68",
"Олимпиакос|Пирей|GR|#c8102e|#ffffff|73","Панатинаикос|Афины|GR|#0f8a3d|#ffffff|70","АЕК|Афины|GR|#f5c542|#111111|69",
"Славия|Прага|CZ|#c8102e|#ffffff|70","Спарта|Прага|CZ|#8b1a4a|#ffffff|69",
"Зальцбург|Зальцбург|AT|#ffffff|#c8102e|74","Штурм|Грац|AT|#111111|#ffffff|68",
"Янг Бойз|Берн|CH|#f5c542|#111111|68","Базель|Базель|CH|#c8102e|#1f4fa3|66",
"Аль-Садд|Доха|QA|#111111|#ffffff|64","Аль-Духаиль|Доха|QA|#c8102e|#111111|63",
"Аль-Хиляль|Эр-Рияд|SA|#1f4fa3|#ffffff|78","Аль-Наср|Эр-Рияд|SA|#f5c542|#1f4fa3|76","Аль-Иттихад|Джидда|SA|#f5c542|#111111|74",
"Персеполис|Тегеран|IR|#c8102e|#111111|63","Эстегляль|Тегеран|IR|#1f4fa3|#ffffff|62",
"Сидней|Сидней|AU|#87d8f7|#12295c|62","Мельбурн Сити|Мельбурн|AU|#87d8f7|#ffffff|63",
"Олимпия|Асунсьон|PY|#111111|#ffffff|64","Серро Портеньо|Асунсьон|PY|#c8102e|#1f4fa3|63",
"ЛДУ Кито|Кито|EC|#ffffff|#111111|66","Индепендьенте дель Валье|Сангольки|EC|#1f4fa3|#111111|67",
"Эсперанс|Тунис|TN|#c8102e|#f5c542|64","Этуаль дю Сахель|Сус|TN|#ffffff|#c8102e|61",
"Окленд Сити|Окленд|NZ|#1f4fa3|#ffffff|52","Веллингтон Финикс|Веллингтон|NZ|#f5c542|#111111|55",
"Минделенсе|Минделу|CV|#c8102e|#ffffff|45","Спортинг Прая|Прая|CV|#0f8a3d|#ffffff|44",
"МК Алжир|Алжир|DZ|#0f8a3d|#c8102e|62","ЖС Кабилия|Тизи-Узу|DZ|#f5c542|#0f8a3d|61",
"Пахтакор|Ташкент|UZ|#f5c542|#1f4fa3|60","Бунёдкор|Ташкент|UZ|#1f4fa3|#ffffff|58",
"Мамелоди Сандаунс|Претория|ZA|#f5c542|#0f8a3d|64","Орландо Пайретс|Йоханнесбург|ZA|#111111|#ffffff|62"];
var CLUBS=RAW.map(function(s,i){var p=s.split('|');return{id:i,n:p[0],ci:p[1],c:p[2],c1:p[3],c2:p[4],st:+p[5],lg:LEAG[p[2]]||'Лига',income:Math.round(Math.pow(+p[5],2.35)*260)};});
function shortName(n){var w=n.replace(/[«»]/g,'').split(' ').filter(function(x){return x.length>1;}).map(function(x){return x[0];}).join('');return (w||n).slice(0,3).toUpperCase();}
function crest(c,cls){
var shape=c.st>=84?'shield':c.st>=70?'round':'diamond';
var r=parseInt(c.c1.slice(1,3),16),g=parseInt(c.c1.slice(3,5),16),b=parseInt(c.c1.slice(5,7),16);
var ink=(r*299+g*587+b*114)/1000<128?'#fff':'#0b1520';
var body=shape==='shield'?'<path d="M4 3h24v16c0 9-12 14-12 14S4 28 4 19z" fill="'+c.c1+'" stroke="'+c.c2+'" stroke-width="2"/><path d="M16 3v30" stroke="'+c.c2+'" stroke-width="3" opacity=".55"/>':shape==='round'?'<circle cx="16" cy="17" r="14" fill="'+c.c1+'" stroke="'+c.c2+'" stroke-width="2.5"/><circle cx="16" cy="17" r="9.5" fill="none" stroke="'+c.c2+'" stroke-width="1.6" opacity=".7"/>':'<path d="M16 2l14 15-14 16L2 17z" fill="'+c.c1+'" stroke="'+c.c2+'" stroke-width="2"/><path d="M2 17h28" stroke="'+c.c2+'" stroke-width="2.4" opacity=".6"/>';
return '<span class="crest '+(cls||'')+'"><svg viewBox="0 0 32 34">'+body+'<text x="16" y="'+(shape==='round'?21:20)+'" font-family="Unbounded,Rubik,sans-serif" font-size="9" font-weight="900" text-anchor="middle" fill="'+ink+'">'+shortName(c.n)+'</text></svg></span>';}
var CITY_RU=["Москва","Санкт-Петербург","Кемерово","Новосибирск","Екатеринбург","Казань","Нижний Новгород","Самара","Ростов-на-Дону","Краснодар","Воронеж","Волгоград","Пермь","Уфа","Челябинск","Омск","Тюмень","Тольятти","Махачкала","Оренбург","Красноярск","Калининград","Сочи","Грозный","Новокузнецк","Прокопьевск","Междуреченск","Белово","Мыски","Таштагол"];
var CITY_W={GB:["Лондон","Манчестер","Ливерпуль"],SC:["Глазго","Эдинбург"],ES:["Мадрид","Барселона","Валенсия"],DE:["Мюнхен","Берлин","Дортмунд"],IT:["Милан","Рим","Неаполь"],FR:["Париж","Марсель","Лион"],PT:["Лиссабон","Порту"],NL:["Амстердам","Роттердам"],TR:["Стамбул","Измир","Трабзон","Анкара","Конья"],BY:["Минск","Борисов","Гомель","Брест","Солигорск","Жодино","Гродно","Витебск","Могилёв","Бобруйск","Новополоцк"],KZ:["Алматы","Астана","Костанай","Шымкент","Актобе","Караганда","Семей","Павлодар"],UA:["Киев","Донецк","Днепр"],GE:["Тбилиси","Кутаиси","Батуми","Гори","Рустави"],RS:["Белград"],HR:["Загреб","Сплит"],BE:["Брюссель","Брюгге"],SE:["Стокгольм","Мальмё"],NO:["Осло","Будё"],PL:["Варшава","Познань"],HU:["Будапешт"],BR:["Сан-Паулу","Рио-де-Жанейро"],AR:["Буэнос-Айрес"],US:["Майами","Лос-Анджелес"],MX:["Мехико","Монтеррей"],CA:["Торонто","Монреаль"],JP:["Токио","Кобе"],KR:["Сеул","Ульсан"],NG:["Лагос","Аба"],SN:["Дакар"],EG:["Каир"],MA:["Касабланка"],DK:["Копенгаген"],GR:["Афины","Пирей"],CZ:["Прага"],AT:["Вена","Зальцбург"],CH:["Берн","Базель"],QA:["Доха"],SA:["Эр-Рияд","Джидда"],IR:["Тегеран"],AU:["Сидней","Мельбурн"],PY:["Асунсьон"],EC:["Кито","Гуаякиль"],TN:["Тунис","Сус"],NZ:["Окленд"],CV:["Прая"],DZ:["Алжир"],UZ:["Ташкент"],ZA:["Йоханнесбург","Претория"]};
var FAMS=[{id:'ath',ic:'medal',nm:'Семья спортсменов',ds:'Гены, характер и связи в мире футбола.',bn:'+5 скорость · +5 удар · +5 техника · 500 тыс ₽',home:50,money:500000,st:{pace:5,shooting:5,technique:5},mor:0},
{id:'rich',ic:'money',nm:'Богатая семья',ds:'Лучшая академия, врачи, агенты. Деньги открывают двери.',bn:'+10 мораль · +5 решения · 3 млн ₽',home:80,money:3000000,st:{decisions:5},mor:10},
{id:'norm',ic:'home',nm:'Обычная семья',ds:'Только характер, улица и голод до победы.',bn:'+5 физика · +5 лидерство · 50 тыс ₽',home:95,money:50000,st:{physical:5,leadership:5},mor:0}];
var INTERESTS=[{id:'music',ic:'music',nm:'Музыка',ds:'+2 Харизма. Можно записать трек.',e:{charisma:2}},
{id:'box',ic:'shield',nm:'Бокс',ds:'+2 Физика, +1 Баланс. Меньше травм в борьбе.',e:{physical:2,balance:1}},
{id:'study',ic:'book',nm:'Учёба',ds:'+2 Интеллект. Открывает ветку тренера/директора.',e:{intellect:2}},
{id:'power',ic:'dumb',nm:'Пауэрлифтинг',ds:'+3 Физика, −1 Скорость. Мощнее в единоборствах.',e:{physical:3,pace:-1}},
{id:'cyber',ic:'game',nm:'Киберспорт',ds:'+1 Реакция. Риск ночных каток.',e:{reaction:1}}];
var AGENTS=[{id:'neg',ic:'hand',nm:'Переговорщик',ds:'+15% к зарплате при подписании.',bad:'Медленно ищет варианты',fee:.08,wage:1.15,speed:.6,leak:.15},
{id:'scandal',ic:'mic',nm:'Скандалист',ds:'Предложения на 50% быстрее.',bad:'20% скандал каждый месяц',fee:.07,wage:1,speed:1.5,leak:.3},
{id:'honest',ic:'shield',nm:'Честный',ds:'Нет риска утечек.',bad:'−10% к зарплате',fee:.05,wage:.9,speed:1,leak:0},
{id:'top',ic:'globe',nm:'Связи с топ-клубами',ds:'30% шанс интереса топ-клуба за сезон.',bad:'10% от зарплаты',fee:.10,wage:1.05,speed:1.1,leak:.12},
{id:'none',ic:'x',nm:'Без агента',ds:'Никаких комиссий.',bad:'Предложений на 40% меньше',fee:0,wage:1,speed:.6,leak:.05}];
var GOALS=[{id:'legend',ic:'crown',nm:'Легенда одного клуба',ds:'5+ сезонов и 2 трофея → прощальный матч и титул.'},{id:'world',ic:'globe',nm:'Мировая звезда',ds:'Трофеи с грандами, топ рейтинга, +20% бонус при трансфере.'}];
var NUMBERS=[1,2,3,4,5,6,7,8,9,10,11,14,17,20,23,27,33,45,77,99];
var ICONIC={1:{p:1500000,l:'№1 — стена команды'},7:{p:2500000,l:'№7 — икона фланга'},10:{p:5000000,l:'№10 — сердце и мозг'}};
var STARS=[["Ламин Ямаль","ES","Барселона",9400],["Джуд Беллингем","GB","Реал Мадрид",9200],["Килиан Мбаппе","FR","Реал Мадрид",9150],["Эрлинг Холанд","NO","Манчестер Сити",9000],["Винисиус Жуниор","BR","Реал Мадрид",8850],["Родри","ES","Манчестер Сити",8700],["Педри","ES","Барселона",8500],["Хвича Кварацхелия","GE","ПСЖ",8300],["Гарри Кейн","GB","Бавария",8250],["Лионель Месси","AR","Интер Майами",8100],["Криштиану Роналду","PT","Аль-Наср",7950],["Мохамед Салах","EG","Ливерпуль",7850],["Кевин Де Брёйне","BE","Манчестер Сити",7750],["Букайо Сака","GB","Арсенал",7650],["Фил Фоден","GB","Манчестер Сити",7550],["Флориан Вирц","DE","Байер",7450],["Джамал Мусиала","DE","Бавария",7350],["Рафинья","BR","Барселона",7250],["Роберт Левандовски","PL","Барселона",7150],["Вирджил ван Дейк","NL","Ливерпуль",7050],["Лаутаро Мартинес","AR","Интер",6950],["Коль Палмер","GB","Челси",6850]];
var FN=["Марко","Лука","Диего","Андре","Юсуф","Карим","Тьяго","Нико","Эмиль","Пабло","Ян","Оливер","Матео","Райан","Кай","Дани","Себа","Тео","Иван","Артур","Муса","Джек","Феликс","Габи","Хуго","Леон","Адам","Сами","Бруно","Эрик","Гиорги","Леван"];
var LN=["Силва","Коста","Мартинс","Вебер","Ларссон","Ковач","Туре","Диас","Ромеро","Янсен","Новак","Смит","Феррари","Дюпон","Окафор","Дембеле","Петренко","Гарсия","Мюллер","Сантос","Кейта","Браун","Келлер","Морено","Виссер","Кранц","Хаджи","Ибраими","Рибери","Стоянов","Кварацхелия","Бериани"];
var NEWS_T=[["fire","{p} оформил покер — {club} разгромил соперника!"],["money","{club} готовит рекордный трансфер за звезду из страны {country}"],["doc","Травма: капитан {club} выбыл на 3 месяца"],["crown","{p} признан игроком месяца в лиге"],["chart","{club} уволил тренера после трёх поражений"],["star","17-летний талант из страны {country} дебютировал за {club}"],["target","{p} забил с центра поля — 40 млн просмотров"],["hand","{club} продлил контракт с {p} до 2031 года"],["stadium","{club} анонсировал стадион на 80 000 мест"],["bolt","Дерби страны {country}: {club} вырвал победу на 95-й минуте"],["glove","Вратарь {club} отразил два пенальти"],["chart","Аналитика: {p} лидирует по xG в Европе"],["bank","УЕФА оштрафовал {club} за нарушение Squad Cost Ratio"]];
var PRESS=[
{id:'perf',type:'open',q:'«Вы довольны своей игрой в последних матчах?»',a:[{t:'«Команда важнее моих цифр»',k:'dip',e:{mates:6,coach:4,fans:3,media:3,rep:.5,mor:2}},{t:'«Я лучший на поле, дайте мяч»',k:'agr',e:{mates:-7,coach:-3,fans:2,media:-3,rep:-1,prs:8,charisma:2}},{t:'«Мне есть над чем работать»',k:'dip',e:{mates:2,coach:6,fans:1,media:2,mor:1}}]},
{id:'transfer',type:'prov',q:'«Правда, что вами интересуются топ-клубы?»',a:[{t:'«Я здесь, у меня контракт»',k:'loyal',e:{coach:5,fans:7,mates:3,media:3,rep:.5}},{t:'«Мечтаю о клубе уровнем выше»',k:'agr',e:{coach:-8,fans:-9,mates:-4,media:2,rep:-1,prs:10,offers:1}},{t:'«Спросите моего агента»',k:'dip',e:{coach:-2,fans:-2,media:1,prs:3}}]},
{id:'coach',type:'prov',q:'«Тренер редко выпускает вас в старте. Есть конфликт?»',a:[{t:'«Тренер решает, я работаю»',k:'loyal',e:{coach:9,mates:3,fans:1,media:3,rep:.5}},{t:'«Он не видит мой уровень»',k:'agr',e:{coach:-12,fans:4,mates:-3,media:-3,rep:-1,prs:12,charisma:2}},{t:'«Мы поговорим лично, без прессы»',k:'dip',e:{coach:4,mates:2,media:2}}]},
{id:'mate',type:'prov',q:'«Партнёр не отдал вам пас в големом моменте. Обиделись?»',a:[{t:'«Разберёмся в раздевалке»',k:'dip',e:{mates:8,coach:3,media:3,rep:.5}},{t:'«Он эгоист, это проблема команды»',k:'agr',e:{mates:-12,coach:-4,fans:2,media:-3,rep:-1,prs:10}},{t:'«Не заметил, главное — победа»',k:'dip',e:{mates:4,fans:3,mor:2,media:2}}]},
{id:'ref',type:'prov',q:'«Судья не назначил пенальти. Что скажете?»',a:[{t:'«Судьи тоже люди»',k:'dip',e:{coach:4,fans:1,media:3,rep:.5}},{t:'«Нас грабят каждую неделю»',k:'agr',e:{fans:8,coach:-3,media:-3,rep:-1,prs:12,money:-150000}},{t:'«Не хочу говорить о судьях»',k:'dip',e:{fans:-2,media:1}}]},
{id:'fans',type:'club',q:'«Болельщики скандировали ваше имя. Ответите им?»',a:[{t:'«Они — моя семья на трибунах»',k:'loyal',e:{fans:10,mates:2,mor:5,media:3,rep:.5}},{t:'«Пусть сначала перестанут свистеть»',k:'agr',e:{fans:-11,media:-3,rep:-1,prs:12}},{t:'«Спасибо за поддержку»',k:'dip',e:{fans:5,mor:2,media:2}}]},
{id:'money',type:'prov',q:'«Ваша зарплата выросла. Теперь мотивация другая?»',a:[{t:'«Играю за эмблему, не за деньги»',k:'loyal',e:{fans:8,coach:4,mates:3,media:3,rep:.5}},{t:'«Деньги — показатель уровня»',k:'agr',e:{fans:-6,mates:-5,media:-3,rep:-1,prs:10}},{t:'«Это личное»',k:'dip',e:{fans:-1,media:1}}]},
{id:'nation',type:'open',q:'«Ждёте вызова в сборную?»',a:[{t:'«Сначала клуб, потом сборная»',k:'loyal',e:{coach:6,mates:4,fans:3,media:3,rep:.5}},{t:'«Меня обязаны вызвать»',k:'agr',e:{coach:-4,fans:-3,media:-3,rep:-1,prs:10}},{t:'«Мечтаю, но работаю каждый день»',k:'dip',e:{fans:5,coach:3,mor:3,media:2}}]},
{id:'derby',type:'club',q:'«Впереди дерби. Обещаете победу?»',a:[{t:'«Обещаю биться за эмблему»',k:'loyal',e:{fans:8,mates:5,coach:3,mor:3,media:3,rep:.5}},{t:'«Мы их разгромим»',k:'agr',e:{fans:6,mates:2,coach:-2,media:1,prs:6,charisma:2}},{t:'«Соперник сильный, будет тяжело»',k:'dip',e:{coach:4,mates:2,fans:-2,media:2}}]},
{id:'social',type:'open',q:'«Ваш рилс набрал миллионы. Вы теперь блогер?»',a:[{t:'«Футбол всегда первый»',k:'dip',e:{coach:6,mates:3,media:3,rep:.5}},{t:'«Медиа — часть моей работы»',k:'agr',e:{fans:4,media:-1,coach:-2,pop:6}},{t:'«Закрою соцсети до конца сезона»',k:'dip',e:{coach:8,mates:4,fans:-3,media:2,pop:-4}}]},
{id:'youth',type:'open',q:'«Вы молоды. Не давит ли ответственность?»',a:[{t:'«Возраст — просто цифра»',k:'agr',e:{fans:5,coach:2,mor:4,pop:4,charisma:2}},{t:'«Иногда страшно, но я учусь»',k:'dip',e:{mates:5,coach:4,fans:4,mor:2,media:3,rep:.5}},{t:'«Я уже звезда, привык»',k:'agr',e:{mates:-6,fans:-4,media:-3,rep:-1,prs:8}}]},
{id:'legend',type:'club',q:'«Фанаты называют вас будущим клуба. Что ответите?»',a:[{t:'«Хочу остаться здесь надолго»',k:'loyal',e:{fans:11,coach:5,mates:3,media:3,rep:.5}},{t:'«Посмотрим, что предложат другие»',k:'agr',e:{fans:-8,coach:-4,media:1,prs:8,offers:1}},{t:'«Сначала трофеи, потом слова»',k:'dip',e:{fans:3,coach:4,mates:2,media:2}}]}];
var FOLLOW=[
{id:'viral',ic:'phone',t:'Цитата стала вирусной',d:'Ваш ответ разошёлся по соцсетям за ночь.',a:[{t:'Снять рилс на волне',e:{pop:8,fans:4,coach:-3,mor:3}},{t:'Извиниться и закрыть тему',e:{coach:5,mates:3,media:4,prs:-6}},{t:'Молчать и тренироваться',e:{coach:4,mates:2,prs:-4}}]},
{id:'locker',ic:'gate',t:'Раздевалка недовольна',d:'Партнёры считают, что вы вынесли сор из избы.',a:[{t:'Собрать команду и поговорить',e:{mates:10,coach:3,mor:2}},{t:'Извиниться публично',e:{mates:5,fans:3,media:5,prs:-4}},{t:'«Я сказал правду»',e:{mates:-8,fans:4,media:-3,prs:10}}]},
{id:'coachcall',ic:'whistle',t:'Тренер вызывает на разговор',d:'Ему не понравились ваши слова в прессе.',a:[{t:'Признать ошибку',e:{coach:12,mates:2,prs:-6}},{t:'Спокойно объяснить позицию',e:{coach:4,mor:2}},{t:'Потребовать больше игрового времени',e:{coach:-8,fans:3,prs:8}}]},
{id:'sponsor',ic:'case',t:'Спонсор после интервью',d:'Бренд хочет контракт после яркой цитаты.',a:[{t:'Подписать (+2 млн ₽)',e:{money:2000000,pop:6,coach:-2}},{t:'Отказаться: фокус на футболе',e:{coach:6,mates:3,media:3}},{t:'Поторговаться (+3,2 млн ₽)',e:{money:3200000,pop:8,fans:-3}}]},
{id:'banner',ic:'scarf',t:'Баннер на трибуне',d:'Фанаты вывесили огромный баннер с вашей фамилией.',a:[{t:'Подойти к трибуне после матча',e:{fans:10,mor:5}},{t:'Записать видео-обращение',e:{fans:6,pop:4}},{t:'Не реагировать',e:{fans:-4,coach:2}}]},
{id:'campaign',ic:'spy',t:'Пресса начала кампанию',d:'Доверие журналистов низкое — вышел разгромный материал.',a:[{t:'Дать большое открытое интервью',e:{media:12,prs:-8,fans:2}},{t:'Закрыться от прессы',e:{media:-6,prs:10,mor:-3}},{t:'Пригласить журналиста на тренировку',e:{media:8,coach:2,prs:-5}}]},
{id:'tabloid',ic:'book',t:'Таблоид исказил слова',d:'Заголовок: «Он хочет уйти из клуба». Это неправда.',a:[{t:'Дать опровержение',e:{fans:6,coach:5,media:4}},{t:'Подать в суд (−200 тыс ₽)',e:{fans:4,coach:3,money:-200000,media:3}},{t:'Игнорировать',e:{coach:4,mates:3,fans:-3,prs:6}}]}];
var EVENTS=[
{id:'dinner',ic:'food',t:'Командный ужин',d:'Партнёры зовут в ресторан после тренировки.',a:[{t:'Пойти и оплатить счёт (−60 тыс)',e:{mates:9,mor:5,money:-60000}},{t:'Пойти, но уйти рано',e:{mates:4,mor:2}},{t:'Отказаться: режим',e:{mates:-5,coach:3,form:3}}]},
{id:'party',ic:'music',t:'Вечеринка перед матчем',d:'Друзья зовут на день рождения за два дня до игры.',a:[{t:'Пойти и уйти рано',e:{mor:6,fatigue:8,fans:1}},{t:'Отказаться: режим важнее',e:{coach:6,form:5,mor:-3}},{t:'Гулять до утра',e:{mor:12,fatigue:26,coach:-7,form:-8,prs:6}}]},
{id:'leakreq',ic:'spy',t:'Инсайдер просит комментарий',d:'Журналист обещает «мягкий материал» за детали переговоров.',a:[{t:'Слить детали',e:{media:6,coach:-20,fans:-15,rep:-5,prs:12}},{t:'Отказать',e:{media:-5,coach:4,mates:2}},{t:'Дать нейтральный комментарий',e:{media:3,coach:-2}}]},
{id:'academy',ic:'boy',t:'Мальчик из академии',d:'Юный игрок хочет бросить футбол из-за критики.',a:[{t:'Провести с ним тренировку',e:{fans:5,mor:6,mates:3,rep:1}},{t:'Подарить бутсы (−80 тыс)',e:{fans:6,money:-80000,mor:4,rep:1}},{t:'«Это спорт, слабых тут нет»',e:{fans:-4,mor:-2,rep:-1}}]},
{id:'toxic',ic:'warn',t:'Друг сливает прессе',d:'Завистник из окружения рассказал о вашей вечеринке.',a:[{t:'Прекратить общение',e:{mor:-3,prs:-8,media:3}},{t:'Поговорить по-мужски',e:{mor:2,prs:-4}},{t:'Публично оправдаться',e:{fans:2,media:4,prs:5}}]}];
var GIRLS=[["Анна","Домашняя","home","+5 морали после побед, −5 популярность"],["Мария","Тусовщица","music","+10 популярность, риск скандала"],["София","Спортивная","run","+3 выносливость, требует времени"],["Виктория","Бизнес-леди","case","+5% к зарплате, редко на матчах"],["Алиса","Домашняя","home","+5 морали после побед"],["Полина","Тусовщица","music","+10 популярность, риск скандала"],["Дарья","Спортивная","run","+3 выносливость"],["Ксения","Бизнес-леди","case","+5% к зарплате"]];
var GPROF=["студентка","гимнастка","певица","врач","блогерша","модель","юрист","дочь тренера"];
var FRIEND_NAMES=["Артём","Максим","Даниил","Кирилл","Никита","Тимур","Гиорги","Леван"];
var TRAINS=[{id:'int',ic:'fire',nm:'Интенсивная',ds:'Максимальный прирост, тело на пределе.',fat:26,inj:.20,cost:0,gain:3,form:2,keys:'two'},
{id:'bal',ic:'bal',nm:'Баланс',ds:'Ровная нагрузка, минимальный риск.',fat:12,inj:.04,cost:0,gain:2,form:4,keys:'two'},
{id:'pos',ic:'target',nm:'Позиционная',ds:'Работа над твоими задачами на поле.',fat:15,inj:.07,cost:20000,gain:3,form:3,keys:'pos'},
{id:'str',ic:'dumb',nm:'Силовая',ds:'Выносливость, мощь, борьба.',fat:22,inj:.11,cost:50000,gain:4,form:1,keys:'str'},
{id:'tech',ic:'tech',nm:'Техника и мяч',ds:'Контроль, касание, финты.',fat:10,inj:.03,cost:15000,gain:2,form:5,keys:'tech'},
{id:'tac',ic:'tac',nm:'Тактика с тренером',ds:'Схемы и решения. Тренер ценит.',fat:6,inj:.01,cost:0,gain:3,form:3,keys:'tac',coach:3}];
var POSMAP={ST:['shooting','technique'],WG:['pace','dribbling'],CM:['passing','tactics'],CB:['defending','physical'],GK:['diving','reflexes']};
var SRU={pace:'Скорость',shooting:'Удар',passing:'Пас',dribbling:'Дриблинг',defending:'Защита',physical:'Физика',technique:'Техника',tactics:'Тактика',decisions:'Решения',leadership:'Лидерство',diving:'Прыжки',handling:'Руки',kicking:'Ноги',reflexes:'Реакция',sprintSpeed:'Рывки',positioning:'Позиция'};
var DATES=[{id:'walk',ic:'run',nm:'Прогулка в парке',cost:0,rel:4,mor:4,age:0},{id:'cinema',ic:'tv',nm:'Кино',cost:3000,rel:6,mor:5,age:0},
{id:'cook',ic:'food',nm:'Готовим вместе',cost:5000,rel:7,mor:7,age:0},{id:'dinner',ic:'ticket',nm:'Ресторан',cost:15000,rel:9,mor:8,age:18},
{id:'concert',ic:'music',nm:'Концерт',cost:30000,rel:10,mor:9,age:16},{id:'spa',ic:'spa',nm:'СПА для двоих',cost:40000,rel:9,mor:12,age:18},
{id:'gift',ic:'gift',nm:'Подарок',cost:50000,rel:10,mor:6,age:0},{id:'trip',ic:'plane',nm:'Путешествие',cost:120000,rel:10,mor:16,age:18}];
var MONTHS=[{n:'Июль',type:'club',matches:1,label:'Суперкубок / старт',tw:'summer'},
{n:'Август',type:'club',matches:2,label:'Лига · летнее ТО',tw:'summer'},
{n:'Сентябрь',type:'club',matches:2,label:'Лига + еврокубки',tw:null},
{n:'Октябрь',type:'pause',matches:0,label:'Пауза · сборные',tw:null},
{n:'Ноябрь',type:'club',matches:2,label:'Лига + еврокубки',tw:null},
{n:'Декабрь',type:'pause',matches:0,label:'Зимняя пауза · Матч звёзд',tw:null},
{n:'Январь',type:'club',matches:1,label:'Зимнее ТО',tw:'winter'},
{n:'Февраль',type:'club',matches:2,label:'Лига · зимнее ТО',tw:'winter'},
{n:'Март',type:'pause',matches:0,label:'Пауза · сборные',tw:null},
{n:'Апрель',type:'club',matches:2,label:'Решающие туры',tw:null},
{n:'Май',type:'club',matches:2,label:'Финиш сезона',tw:null},
{n:'Июнь',type:'off',matches:0,label:'Отпуск · церемония',tw:null}];
var STUDIES=[{id:'law',ic:'scale',nm:'Юрист',ds:'+10% к зарплате за уровень (макс +50%)'},
{id:'mgmt',ic:'chart',nm:'Менеджмент',ds:'После карьеры: тренер / директор'},
{id:'med',ic:'doc',nm:'Медицина',ds:'−5% риска травм за уровень'}];
var TUTS=[
{i:'ball',t:'Добро пожаловать',x:'Ты — футболист. Цель: пройти путь от академии до легенды. Главное в игре — не только статы, но и Репутация и Доверие четырёх групп: тренер, фанаты, журналисты, раздевалка.'},
{i:'save',t:'Сохранения: 5 слотов',x:'Вы можете сохранить игру в любой момент через меню или при выходе. Используйте 5 слотов, чтобы попробовать разные карьерные пути — например, легенда одного клуба против мировой звезды.'},
{i:'cloud',t:'Облако и перенос',x:'Используйте 5 локальных слотов для разных карьер и облако — чтобы продолжить на другом устройстве. Если забыли сохраниться, игра предложит продолжить карьеру при следующем запуске.'},
{i:'chart',t:'Репутация и доверие',x:'Репутация растёт от голов (+0.5), ассистов (+0.3), MVP (+1.5), трофеев (+8) и падает от скандалов (−5). Доверие тренера >60 и репутация >40 → стартовый состав. Доверие <30 → скамейка, <15 → дубль.'},
{i:'warn',t:'Нервный импульс',x:'Давление прессы = 100 − доверие журналистов. Выше 70 — дебафф к точности передач и ударов, выше риск травмы. Отдых, психолог и открытые интервью снижают давление.'},
{i:'mic',t:'Пресс-конференции',x:'После матчей 2–3 вопроса. Дипломатичный ответ снижает давление и растит доверие прессы. Агрессивный даёт харизму и фанатов, но бьёт по репутации. Лояльный клубу ответ поднимает фанатов.'},
{i:'window',t:'Трансферные окна и FFP',x:'Летнее ТО: июль–август. Зимнее: январь–февраль. Вне окна перейти нельзя. Клуб ограничен Squad Cost Ratio: зарплаты ≤70% дохода (еврокубки) или 85% (только лига). Слишком дорогое требование сорвёт переговоры.'},
{i:'cal',t:'Календарь и таблицы',x:'Сезон идёт по месяцам. В паузы вызывают в сборную. Параллельно идут чемпионат и еврокубки — смотри вкладку «Таблицы». Зоны еврокубков подсвечены цветом.'},
{i:'heart',t:'Отношения и досуг',x:'Девушки, друзья, семья — у каждого шкала и потребности. Действия тратят очки досуга (восстанавливаются после матчей). Отношения >70 дают +5 доверия тренера и +2 репутации каждый месяц.'},
{i:'medal',t:'Церемония и легенда',x:'В конце сезона — таблицы, шорт-листы (Золотой мяч: топ-10 из 50), тройка призёров и победитель. Награды дают перманентный бафф. 5+ сезонов и 2 трофея в клубе → прощальный матч и титул «Легенда».'}];

/* ---------- STATE ---------- */
var KEY='pf14';
function newState(){return{v:14,first:'Александр',last:'Горелов',country:'RU',city:'Москва',pos:'ST',age:15,fam:null,goal:null,level:'U-15',
stats:{pace:58,shooting:58,passing:52,dribbling:56,defending:34,physical:52,technique:54,tactics:44,decisions:46,leadership:38},
gk:{diving:52,handling:50,kicking:48,reflexes:56,sprintSpeed:46,positioning:52},
hidden:{charisma:3,intellect:3,reaction:3,balance:3,composure:3,popularity:5},
rep:10,trust:{coach:50,fans:40,media:45,mates:50},pressure:12,
club:5,clubSeasons:0,clubTrophies:0,jersey:{c1:'#1f9fe0',c2:'#ffffff',style:'stripes',num:9},
money:0,form:80,fatigue:0,morale:70,injDays:0,day:1,year:2026,season:1,leisure:3,
cal:{mi:0,slot:0},sm:{m:0,g:0,a:0,rt:0},tot:{m:0,g:0,a:0,best:0},recent:[],xgHist:[],
interests:[],agent:'none',study:{law:0,mgmt:0,med:0},recDay:0,
tt:{f:120,posts:0},tw:{posts:0},chat:{},girl:null,friends:[],family:{mom:70,dad:65,sib:55},kids:[],kidYear:0,ring:false,
wishlist:[],offers:[],interest:[],preDeal:null,transferReq:false,negot:null,
mail:[],notif:[],news:[],diary:[],trophies:[],awards:[],items:[],
tables:null,euro:null,euroType:null,rivals:null,
nat:{caps:0,g:0,callKey:'',called:false},
press:{queue:[],monthKey:'',count:0,log:[]},event:null,promo:{pending:false,declinedAt:-99,done:false},
scout:{watch:false,pre:false,notified:false,club:null},
allstar:{done:false,year:0},cyber:{monthKey:'',wins:0},supercup:{year:0,done:false},farewell:{done:false},
badRun:0,booing:false,lastMatch:null,seasonSummary:null,afterCareer:null,
win:{last:''},sound:true,vol:.7,diff:'norm',spd:2,dy:'all',jFrom:'club',setFrom:'menu',tutSeen:false,tutStep:0,relTab:'girl',tblSel:'league',anaCmp:null,slot:0};}
var S=newState(),M=null,timer=null,keyTO=null,spin=false,fspin=false,started=false,wonClub=null;
var swipePool=[],swipeIdx=0,cyRAF=null,cyPos=0,cyDir=1,cyRun=false,aw=null;
var LEVELS=["U-15","U-17","U-19","Дубль","Основа","Звезда","Легенда"];
var YOUTH={"U-15":1,"U-16":1,"U-17":1,"U-19":1,"Дубль":1};
var WF={"U-15":1,"U-17":4,"U-19":12,"Дубль":30,"Основа":70,"Звезда":220,"Легенда":600};
function club(){return CLUBS[S.club]||CLUBS[0];}
function agent(){for(var i=0;i<AGENTS.length;i++)if(AGENTS[i].id===S.agent)return AGENTS[i];return AGENTS[4];}
function ovr(){var t=S.pos==='GK'?S.gk:S.stats,k=['pace','shooting','passing','dribbling','defending','physical'];
if(S.pos==='GK')k=['diving','handling','kicking','reflexes','sprintSpeed','positioning'];
var s=0;for(var i=0;i<k.length;i++)s+=nf(t[k[i]]);return Math.round(s/k.length);}
function salMul(){var m=agent().wage*(1+Math.min(.5,S.study.law*.1))*(1+S.awards.length*.03);
if(S.girl&&S.girl.type==='Бизнес-леди')m*=1.05;if(S.items.indexOf('Семейный агент')>=0)m*=1.1;return m;}
function wage(){return Math.round(club().st*club().st*(WF[S.level]||1)*salMul());}
function points(){return Math.round(Math.max(0,ovr()-40)*25+S.tot.g*8+S.tot.a*5+S.trophies.length*150+S.rep*20+S.hidden.popularity*3);}
function month(){return MONTHS[S.cal.mi]||MONTHS[0];}
function repCol(v){return v<30?'var(--red)':v<=60?'var(--gold)':'var(--grass)';}
function save(slot){try{var k=slot?KEY+'_s'+slot:(S.slot?KEY+'_s'+S.slot:KEY+'_auto');localStorage.setItem(k,JSON.stringify(S));if(S.slot)localStorage.setItem(KEY+'_auto',JSON.stringify(S));}catch(e){}}
function readSlot(k){try{var r=localStorage.getItem(k);return r?JSON.parse(r):null;}catch(e){return null;}}
function toast(t,c,i){var e=$('toast');e.innerHTML=(i?svg(i):'')+'<span>'+esc(t)+'</span>';e.className='on '+(c||'');clearTimeout(e._t);e._t=setTimeout(function(){e.className='';},2500);}
function confetti(n){var cs=['#25e07a','#ffc93c','#2fb8ff','#ff3d5e','#b18cff','#fff'];
for(var i=0;i<(n||30);i++){var d=document.createElement('div');d.className='conf';d.style.left=rnd(2,98)+'vw';d.style.background=pk(cs);
d.style.animationDuration=rnd(1.6,3.2)+'s';d.style.animationDelay=rnd(0,.5)+'s';d.style.borderRadius=Math.random()<.4?'50%':'2px';
document.body.appendChild(d);(function(el){setTimeout(function(){if(el.parentNode)el.parentNode.removeChild(el);},4200);})(d);}}
function diary(tx,t){S.diary.unshift({d:S.day,y:S.year,age:S.age,t:t||'life',tx:tx});if(S.diary.length>170)S.diary.length=170;}
function mail(tx,kind){S.mail.unshift({tx:tx,kind:kind||'info',d:S.day,y:S.year,read:false});if(S.mail.length>40)S.mail.length=40;paintMail();}
function notify(tx,kind){S.notif.unshift({tx:tx,d:S.day,y:S.year,kind:kind||'info'});if(S.notif.length>20)S.notif.length=20;}
function paintMail(){var n=0;for(var i=0;i<S.mail.length;i++)if(!S.mail[i].read)n++;$('mailN').textContent=n;}
function rivals(){if(!S.rivals){S.rivals=STARS.map(function(s){return{n:s[0],c:s[1],cl:s[2],pts:s[3]};});
var p=6700;while(S.rivals.length<100){p-=ri(45,80);var c=pk(CC),pool=CLUBS.filter(function(x){return x.c===c;});
S.rivals.push({n:pk(FN)+' '+pk(LN),c:c,cl:pk(pool.length?pool:CLUBS).n,pts:Math.max(430,p)});}}return S.rivals;}
function genNews(){var o=[];for(var i=0;i<6;i++){var t=pk(NEWS_T),s=pk(STARS),c=pk(CLUBS),cc=pk(CC);
o.push({ic:t[0],tx:t[1].replace('{p}',s[0]).replace('{club}',c.n).replace('{country}',CN[cc]),d:S.day,y:S.year});}return o;}
function addStat(k,v){if(S.stats[k]!==undefined)S.stats[k]=cl(S.stats[k]+v,1,99);
else if(S.gk[k]!==undefined)S.gk[k]=cl(S.gk[k]+v,1,99);
else if(S.hidden[k]!==undefined)S.hidden[k]=cl(S.hidden[k]+v,0,20);
else if(k==='mor')S.morale=cl(S.morale+v,0,100);else if(k==='form')S.form=cl(S.form+v,0,100);}
function lineup(){if(S.trust.coach<15)return{t:'Дубль',c:'cr',d:'Тренер отправил вас в дубль: доверие ниже 15.'};
if(S.trust.coach<30)return{t:'Скамейка',c:'cr',d:'Доверие тренера ниже 30 — вы на скамейке.'};
if(S.trust.coach>60&&S.rep>40)return{t:'Старт',c:'cg',d:'Тренер доверяет вам место в стартовом составе.'};
return{t:'Ротация',c:'cgo',d:'Вы в ротации: то старт, то замена.'};}
function ffpLimit(c){return Math.round(c.income*(S.euro?0.70:0.85));}
function ffpOK(c,w){return Math.round(c.income*0.55)+w*10<=ffpLimit(c);}
function scandal(reason){var dbl=S.trust.media<30;S.rep=cl(S.rep-(dbl?10:5),0,100);S.trust.media=cl(S.trust.media-10,0,100);
var add=S.trust.media>80?5:S.trust.media<30?15:10;S.pressure=cl(S.pressure+add,0,100);
diary('Скандал: '+reason+'. Репутация −'+(dbl?10:5)+'.','event');notify('Скандал: '+reason,'scandal');
mail('Скандал: '+reason+'. Репутация −'+(dbl?10:5)+', давление +'+add+'.','bad');
toast('Скандал! Репутация −'+(dbl?10:5),'err','warn');SND.bad();save();}
function fx(e){if(!e)return;['coach','fans','media','mates'].forEach(function(k){if(e[k])S.trust[k]=cl(S.trust[k]+e[k],0,100);});
if(e.rep)S.rep=cl(S.rep+e.rep,0,100);if(e.prs)S.pressure=cl(S.pressure+e.prs,0,100);
if(e.pop)S.hidden.popularity=cl(S.hidden.popularity+e.pop,0,100);if(e.charisma)S.hidden.charisma=cl(S.hidden.charisma+e.charisma,0,20);
if(e.mor)S.morale=cl(S.morale+e.mor,0,100);if(e.form)S.form=cl(S.form+e.form,0,100);if(e.fatigue)S.fatigue=cl(S.fatigue+e.fatigue,0,100);
if(e.money)S.money=Math.max(0,S.money+e.money);if(e.offers)makeOffers();save();}
function fxText(e){var nm={coach:'Тренер',fans:'Фанаты',media:'Журналисты',mates:'Раздевалка',rep:'Репутация',prs:'Давление',pop:'Популярность',charisma:'Харизма',mor:'Мораль',money:'Деньги',form:'Форма',fatigue:'Усталость'};
var o=[];for(var k in e)if(nm[k])o.push(nm[k]+' '+(e[k]>0?'+':'')+(k==='money'?money(e[k]):e[k]));
return o.join(' · ')+(e.offers?' · новые предложения':'');}
function window_(){var mi=S.cal.mi;
if(mi===0||mi===1)return{k:'summer',open:true,name:'Летнее ТО',period:'1 июля — 31 августа'};
if(mi===6||mi===7)return{k:'winter',open:true,name:'Зимнее ТО',period:'1 января — 28 февраля'};
return{k:'closed',open:false,name:'Окно закрыто',period:'следующее: '+((mi>=2&&mi<=5)?'1 января (зимнее)':'1 июля (летнее)')};}
function checkWindow(){var w=window_();if(S.win.last===w.k)return;var prev=S.win.last;S.win.last=w.k;
if(w.open){var tx=w.name+' открыто! '+w.period+'.';notify(tx,'win');mail(tx,'win');diary(tx);
toast(w.name+' открыто!','info','window');SND.up();confetti(16);genInterest();
if(S.preDeal)mail('Предварительная сделка с «'+CLUBS[S.preDeal.id].n+'» готова к оформлению.','win');}
else if(prev){var t2='Трансферное окно закрыто. Переходы невозможны.';notify(t2,'win');mail(t2,'bad');diary(t2);toast('Окно закрыто','warn','lock');SND.bad();}
save();}
/* ---------- TABLES ---------- */
function row(x){return{id:x.id,n:x.n,c:x.c,p:0,w:0,d:0,l:0,gf:0,ga:0,pts:0};}
function buildTables(){var c=club(),pool=CLUBS.filter(function(x){return x.c===c.c;});
if(!pool.length)pool=CLUBS.slice(0,16);
S.tables={league:{name:c.lg,rows:pool.map(row)}};
var ec=CLUBS.slice().sort(function(a,b){return b.st-a.st;}).filter(function(x){return x.st>=68;}).slice(0,35);
if(!ec.some(function(x){return x.id===c.id;}))ec.push(c);
S.euroType=c.st>=84?'ucl':c.st>=74?'uel':'uecl';
S.euro={name:S.euroType==='ucl'?'Лига чемпионов':S.euroType==='uel'?'Лига Европы':'Лига конференций',rows:ec.slice(0,36).map(row)};
simRound();}
function sanitize(){[S.tables&&S.tables.league,S.euro].forEach(function(t){if(!t||!t.rows)return;
t.rows.forEach(function(r){['p','w','d','l','gf','ga','pts'].forEach(function(k){r[k]=nf(r[k]);});});});}
function simRound(){function sim(t){if(!t||!t.rows)return;var sh=t.rows.slice().sort(function(){return Math.random()-.5;});
for(var i=0;i<sh.length-1;i+=2){var a=sh[i],b=sh[i+1];if(!a||!b)continue;var ca=CLUBS[a.id],cb=CLUBS[b.id];if(!ca||!cb)continue;
var pa=cl(.5+(ca.st-cb.st)/60,.1,.9),ga=Math.random()<pa?ri(1,3):ri(0,2),gb=ri(0,ga>1?2:3);
a.p++;b.p++;a.gf+=ga;a.ga+=gb;b.gf+=gb;b.ga+=ga;
if(ga>gb){a.w++;b.l++;a.pts+=3;}else if(ga<gb){b.w++;a.l++;b.pts+=3;}else{a.d++;b.d++;a.pts++;b.pts++;}}
t.rows.sort(function(x,y){return y.pts-x.pts||(y.gf-y.ga)-(x.gf-x.ga)||y.gf-x.gf;});}
sim(S.tables&&S.tables.league);if(month().type==='club')sim(S.euro);sanitize();}
function tableHTML(t,zones){if(!t)return '';
var h='<div class="card"><div class="ct"><span class="ctl">'+svg('list')+esc(t.name)+'</span><span class="chip cb">'+t.rows.length+' клубов</span></div><table class="tbl"><thead><tr><th>#</th><th>Клуб</th><th>И</th><th>В</th><th>Н</th><th>П</th><th>РМ</th><th>О</th></tr></thead><tbody>';
t.rows.forEach(function(r,i){var c=CLUBS[r.id];if(!c)return;var gd=nf(r.gf)-nf(r.ga),z='transparent';
if(zones){if(i<4)z='var(--blue)';else if(i<6)z='var(--amber)';else if(i<7)z='var(--grass)';}
h+='<tr class="'+(r.id===S.club?'me':'')+'"><td><span class="zn" style="background:'+z+'"></span><span class="num">'+(i+1)+'</span></td><td><span style="display:inline-flex;align-items:center;gap:5px">'+flag(c.c,'sm')+esc(r.n)+'</span></td><td>'+nf(r.p)+'</td><td>'+nf(r.w)+'</td><td>'+nf(r.d)+'</td><td>'+nf(r.l)+'</td><td>'+(gd>0?'+':'')+gd+'</td><td><b>'+nf(r.pts)+'</b></td></tr>';});
h+='</tbody></table>';
if(zones)h+='<div style="font-size:10px;color:var(--mut);margin-top:8px;line-height:1.8"><span class="zn" style="background:var(--blue)"></span> Лига чемпионов · <span class="zn" style="background:var(--amber)"></span> Лига Европы · <span class="zn" style="background:var(--grass)"></span> Лига конференций</div>';
return h+'</div>';}
/* ---------- SOUND ---------- */
var AC=null;
function ac(){if(!AC){try{AC=new (window.AudioContext||window.webkitAudioContext)();}catch(e){}}if(AC&&AC.state==='suspended')AC.resume();return AC;}
function tone(f,d,ty,v,dl){if(!S.sound)return;var c=ac();if(!c)return;var t=c.currentTime+(dl||0),o=c.createOscillator(),g=c.createGain();
o.type=ty||'triangle';o.frequency.setValueAtTime(f,t);g.gain.setValueAtTime(.0001,t);
g.gain.exponentialRampToValueAtTime((v||.2)*S.vol,t+.012);g.gain.exponentialRampToValueAtTime(.0001,t+d);
o.connect(g);g.connect(c.destination);o.start(t);o.stop(t+d+.05);}
function noise(d,v,dl){if(!S.sound)return;var c=ac();if(!c)return;var t=c.currentTime+(dl||0),len=Math.floor(c.sampleRate*d),b=c.createBuffer(1,len,c.sampleRate),dt=b.getChannelData(0);
for(var i=0;i<len;i++)dt[i]=(Math.random()*2-1)*(1-i/len);
var s=c.createBufferSource();s.buffer=b;var f=c.createBiquadFilter();f.type='bandpass';f.frequency.value=900;
var g=c.createGain();g.gain.setValueAtTime((v||.15)*S.vol,t);g.gain.exponentialRampToValueAtTime(.0001,t+d);
s.connect(f);f.connect(g);g.connect(c.destination);s.start(t);}
var SND={click:function(){tone(760,.06,'triangle',.11);},whistle:function(){tone(2100,.12,'square',.09);tone(2100,.22,'square',.09,.16);},
goal:function(){tone(523,.14,'triangle',.23);tone(659,.14,'triangle',.23,.13);tone(784,.3,'triangle',.25,.26);noise(.9,.19,.1);},
bad:function(){tone(330,.2,'sawtooth',.12);tone(262,.34,'sawtooth',.12,.18);},
cash:function(){tone(1180,.07,'square',.11);tone(1560,.1,'square',.11,.08);},
card:function(){tone(180,.16,'square',.13);},save:function(){tone(880,.09,'triangle',.15);tone(990,.12,'triangle',.15,.09);},
up:function(){[523,659,784,1046,1318].forEach(function(f,i){tone(f,.22,'triangle',.21,i*.12);});noise(1.4,.2,.3);},
train:function(){tone(440,.1,'square',.12);tone(587,.14,'square',.12,.1);},
press:function(){tone(1200,.05,'square',.08);tone(900,.05,'square',.08,.07);},
boo:function(){noise(1.1,.16);tone(120,.9,'sawtooth',.07);},
varr:function(){tone(1400,.08,'square',.1);tone(1000,.08,'square',.1,.12);tone(1400,.12,'square',.1,.24);},
award:function(){[659,784,988,1319].forEach(function(f,i){tone(f,.3,'triangle',.2,i*.16);});noise(1.6,.18,.4);}};
/* ---------- NAV ---------- */
var NAVON={hub:1,tables:1,relations:1,phone:1,profile:1,calendar:1,analytics:1,interests:1,national:1,special:1,trophies:1,diary:1,news:1,saves:1,settings:1,mail:1,press:1,event:1,training:1,recovery:1,transfers:1,app:1,jersey:1};
function go(id){
var scs=document.querySelectorAll('.sc');for(var i=0;i<scs.length;i++)scs[i].classList.remove('on');
var e=$('s-'+id);if(e){e.classList.add('on');e.scrollTop=0;}
$('nav').className=NAVON[id]&&started?'on':'';
var nis=document.querySelectorAll('.ni');for(var j=0;j<nis.length;j++)nis[j].classList.remove('act');
var mp={hub:0,tables:1,relations:2,phone:3};if(mp[id]!==undefined)$('nav'+mp[id]).classList.add('act');
$('moreModal').classList.remove('on');
var R={hub:rHub,profile:rProf,calendar:rCal,tables:rTbl,mail:rMail,press:rPress,event:rEvent,analytics:rAna,
training:rTrain,recovery:rRec,interests:rIntr,relations:rRel,transfers:rTr,news:rNews,trophies:rTro,diary:rDiary,
national:rNat,special:rSpec,jersey:rJersey,saves:rSaves};
if(R[id]){try{R[id]();}catch(err){var box=e?e.querySelector('div[id$="Body"],div[id$="List"]'):null;if(box)box.innerHTML='<div class="warn">'+svg('warn')+'<span>Раздел временно недоступен. Вернитесь в хаб.</span></div>';}}
if(id!=='match')stopMatch();if(id!=='app')stopCyber();
$('navBadge').style.display=(S.press.queue.length||S.event||S.promo.pending||S.mail.some(function(m){return !m.read;}))?'flex':'none';}
/* ---------- CREATE ---------- */
function fillCountries(){var s=$('cCountry');s.innerHTML=CC.map(function(c){return '<option value="'+c+'"'+(c==='RU'?' selected':'')+'>'+CN[c]+'</option>';}).join('');}
function fillCities(cc){var list=cc==='RU'?CITY_RU:(CITY_W[cc]||['Столица']);
$('cCity').innerHTML=list.map(function(c){return '<option'+(cc==='RU'&&c==='Москва'?' selected':'')+'>'+c+'</option>';}).join('');cityNote();}
function cityNote(){var c=$('cCity').value;
$('cityNote').innerHTML=c==='Кемерово'?svg('star')+' <b>Кемерово — кузница талантов!</b> +5 физика, +5 мораль.':svg('home')+' Родной город: <b>'+esc(c)+'</b>. Малый бонус к стартовому стату.';}
function rFam(){$('famList').innerHTML=FAMS.map(function(f){
return '<div class="pick '+(S.fam===f.id?'sel':'')+'" data-act="famPick" data-arg="'+f.id+'"><span class="od chip cgo">33,33%</span><div class="ico">'+svg(f.ic,'xl')+'</div><div class="nm">'+f.nm+'</div><div class="ds">'+f.ds+'</div><div class="bn">'+f.bn+' · клуб на родине: <b>'+f.home+'%</b></div></div>';}).join('');
$('famNextBtn').disabled=!S.fam;}
function famSpin(){if(fspin)return;fspin=true;SND.click();$('famRoul').style.display='block';
$('famSpinBtn').disabled=true;$('famNextBtn').disabled=true;$('famRes').textContent='Барабан крутится…';
var w=FAMS[ri(0,2)],win=26,s=$('famStrip'),h='';
for(var i=0;i<34;i++){var f=i===win?w:FAMS[i%3];h+='<div class="ri" style="background:linear-gradient(150deg,#14303a,#0b3227)"><div class="lg">'+svg(f.ic,'lg')+'</div><div>'+f.nm.split(' ')[0]+'</div></div>';}
s.innerHTML=h;s.style.transition='none';s.style.transform='translateY(-50%) translateX(0)';
requestAnimationFrame(function(){requestAnimationFrame(function(){var W=$('famRoul').clientWidth;
s.style.transition='transform 3.4s cubic-bezier(.12,.75,.25,1)';s.style.transform='translateY(-50%) translateX('+(-(win*98)+W/2-45)+'px)';});});
setTimeout(function(){S.fam=w.id;fspin=false;$('famSpinBtn').disabled=false;$('famRes').innerHTML='Судьба решила: <b>'+w.nm+'</b>';rFam();SND.up();save();},3550);}
function rSetup(){
$('intList').innerHTML=INTERESTS.map(function(i){return '<div class="pick '+(S.interests.indexOf(i.id)>=0?'sel':'')+'" data-act="intPick" data-arg="'+i.id+'"><div class="ico">'+svg(i.ic,'lg')+'</div><div class="nm">'+i.nm+'</div><div class="ds">'+i.ds+'</div></div>';}).join('');
$('intCount').textContent=S.interests.length+'/2';
$('agentList').innerHTML=AGENTS.map(function(a){return '<div class="pick '+(S.agent===a.id?'sel':'')+'" data-act="agentPick" data-arg="'+a.id+'"><div class="ico">'+svg(a.ic,'lg')+'</div><div class="nm">'+a.nm+'</div><div class="ds">'+a.ds+'</div><div class="bn">Комиссия '+Math.round(a.fee*100)+'% · '+a.bad+'</div></div>';}).join('');
$('goalList').innerHTML=GOALS.map(function(g){return '<div class="pick '+(S.goal===g.id?'sel':'')+'" data-act="goalPick" data-arg="'+g.id+'"><div class="ico">'+svg(g.ic,'lg')+'</div><div class="nm">'+g.nm+'</div><div class="ds">'+g.ds+'</div></div>';}).join('');
$('setupNextBtn').disabled=!(S.interests.length===2&&S.goal);}
function clubPool(){var f=FAMS.filter(function(x){return x.id===S.fam;})[0]||FAMS[2];
var home=Math.random()*100<f.home,p=CLUBS.filter(function(c){return home?c.c===S.country:c.c!==S.country;});
if(!p.length)p=CLUBS.filter(function(c){return c.c!==S.country;});if(!p.length)p=CLUBS.slice();return{p:p,f:f};}
function rClubScreen(){var f=FAMS.filter(function(x){return x.id===S.fam;})[0]||FAMS[2];
$('poolNote').innerHTML=svg(f.ic)+' <b>'+f.nm+'</b>: клуб на родине — <b style="color:var(--gold)">'+f.home+'%</b>, зарубежье — <b>'+(100-f.home)+'%</b>. В игре '+CLUBS.length+' клубов, полные лиги Беларуси, Казахстана, Турции и Грузии.';
$('clubRes').textContent='Крути барабан — судьба выберет клуб';$('clubOkBtn').disabled=true;$('clubSpinBtn').disabled=false;
var s=$('clubStrip');s.style.transition='none';s.style.transform='translateY(-50%) translateX(0)';
var h='';for(var i=0;i<12;i++)h+=riTile(pk(CLUBS));s.innerHTML=h;}
function riTile(c){return '<div class="ri" style="background:linear-gradient(150deg,'+c.c1+','+c.c2+')">'+flag(c.c,'sm')+'<div class="lg">'+shortName(c.n)+'</div><div>'+esc(c.n)+'</div></div>';}
function clubSpin(){if(spin)return;spin=true;wonClub=null;SND.click();
$('clubSpinBtn').disabled=true;$('clubOkBtn').disabled=true;$('clubRes').textContent='Барабан крутится…';
var r=clubPool(),w=pk(r.p),win=30,s=$('clubStrip'),h='';
for(var i=0;i<38;i++)h+=riTile(i===win?w:pk(CLUBS));
s.innerHTML=h;s.style.transition='none';s.style.transform='translateY(-50%) translateX(0)';
requestAnimationFrame(function(){requestAnimationFrame(function(){var W=s.parentElement.clientWidth;
s.style.transition='transform 3.8s cubic-bezier(.1,.72,.22,1)';s.style.transform='translateY(-50%) translateX('+(-(win*98)+W/2-45)+'px)';});});
var k=0,tk=setInterval(function(){tone(500+k*18,.03,'square',.045);if(++k>26)clearInterval(tk);},110);
setTimeout(function(){spin=false;wonClub=w;$('clubSpinBtn').disabled=false;$('clubOkBtn').disabled=false;
$('clubRes').innerHTML=flag(w.c,'lg')+' <b>'+esc(w.n)+'</b><br><span style="font-size:11px;color:var(--mut)">'+esc(w.ci)+' · '+w.lg+' · сила '+w.st+' · доход '+money(w.income)+'</span>';
SND.up();confetti(20);},3950);}
function clubOk(){if(!wonClub)return;S.club=wonClub.id;S.clubSeasons=0;S.clubTrophies=0;
var f=FAMS.filter(function(x){return x.id===S.fam;})[0]||FAMS[2];
for(var k in f.st)addStat(k,f.st[k]);S.morale=cl(S.morale+f.mor,0,100);S.money=f.money;
S.jersey.c1=wonClub.c1;S.jersey.c2=wonClub.c2;
diary('Рулетка привела меня в «'+wonClub.n+'» ('+wonClub.ci+', '+CN[wonClub.c]+').');S.jFrom='club';go('jersey');}
function rJersey(){var c=club();$('jBadge').innerHTML=crest(c,'sm');$('jFlag').innerHTML=flag(S.country,'sm');
$('jName').textContent=S.last.toUpperCase();
$('jDoneBtn').innerHTML=svg(S.jFrom==='hub'?'save':'ball')+(S.jFrom==='hub'?'Сохранить форму':'Начать карьеру');
$('jNumber').innerHTML=NUMBERS.map(function(n){return '<option value="'+n+'"'+(S.jersey.num===n?' selected':'')+'>'+(ICONIC[n]?'★ ':'· ')+'№'+n+(ICONIC[n]?' — культовый ('+money(ICONIC[n].p)+')':'')+'</option>';}).join('');
$('jStyle').value=S.jersey.style;paintJersey();jerseyInfo();}
function paintJersey(){var j=$('jPrev'),st=$('jStyle').value;j.style.setProperty('--j2',S.jersey.c2);
if(st==='solid'){j.style.background=S.jersey.c1;j.style.setProperty('--stp','0');}
else if(st==='half'){j.style.background='linear-gradient(90deg,'+S.jersey.c1+' 50%,'+S.jersey.c2+' 50%)';j.style.setProperty('--stp','0');}
else if(st==='sash'){j.style.background='linear-gradient(135deg,'+S.jersey.c1+' 42%,'+S.jersey.c2+' 42% 58%,'+S.jersey.c1+' 58%)';j.style.setProperty('--stp','0');}
else{j.style.background=S.jersey.c1;j.style.setProperty('--stp','.6');}
$('jNum').textContent=$('jNumber').value;}
function jerseyInfo(){var n=+$('jNumber').value,i=ICONIC[n],e=$('jInfo');
if(!i){e.className='note';e.innerHTML=svg('check')+' Свободный номер — бесплатно.';return;}
e.className='note gnote';
if(S.money>=i.p)e.innerHTML=svg('star')+' <b>'+i.l+'</b>. Выкуп за <b>'+money(i.p)+'</b>. У тебя '+money(S.money)+'.';
else if(S.rep>=70)e.innerHTML=svg('star')+' <b>'+i.l+'</b>. Репутация '+Math.round(S.rep)+' — можно попросить номер (шанс '+Math.round(S.rep)+'%).';
else e.innerHTML=svg('lock')+' <b>'+i.l+'</b>. Нужно '+money(i.p)+' или репутация ≥70 (сейчас '+Math.round(S.rep)+').';}
function jerseyDone(){var n=+$('jNumber').value,i=ICONIC[n];
if(i&&S.jersey.num!==n){
if(S.money>=i.p){S.money-=i.p;SND.cash();toast('Культовый №'+n+' выкуплен!','info','star');}
else if(S.rep>=70){if(Math.random()*100<S.rep){toast('Клуб уступил №'+n+'!','info','hand');SND.up();}else{toast('Номер занят легендой','err','lock');SND.bad();return;}}
else{toast('Нужны деньги или репутация','err','lock');SND.bad();return;}}
S.jersey.num=n;S.jersey.style=$('jStyle').value;
if(S.jFrom==='hub'){save();toast('Форма обновлена','info','shirt');go('hub');return;}
rivals();S.news=genNews();buildTables();started=true;S.cal={mi:0,slot:0};save();checkWindow();
diary('Подписал первый контракт с «'+club().n+'» под номером '+n+'. Мне '+S.age+'.');
mail('Добро пожаловать в «'+club().n+'»! Агент: '+agent().nm+'. Репутация '+Math.round(S.rep)+'.','info');
go('hub');SND.up();confetti(30);toast('Карьера началась!','info','ball');
if(!S.tutSeen)setTimeout(function(){openTut(0);},800);}
/* ---------- HUB ---------- */
function trustBars(){var d=[['coach','whistle','Тренер'],['fans','scarf','Фанаты'],['media','mic','Журналисты'],['mates','users','Раздевалка']];
return d.map(function(x){return '<div class="rel"><span class="rl">'+svg(x[1])+x[2]+'</span><div class="bar"><i style="width:'+S.trust[x[0]]+'%;background:'+repCol(S.trust[x[0]])+'"></i></div><span class="rv" style="color:'+repCol(S.trust[x[0]])+'">'+Math.round(S.trust[x[0]])+'</span></div>';}).join('');}
function hint(){var m=month(),w=window_(),ls=lineup();
if(S.injDays>0)return'Травма. Сон и выходной ускоряют лечение.';
if(S.pressure>70)return'Давление выше 70: точность падает, риск травмы растёт. Отдых, психолог или открытое интервью помогут.';
if(S.press.queue.length)return'Журналисты ждут: '+S.press.queue.length+' вопрос(а). Ответы влияют на доверие и репутацию.';
if(S.promo.pending)return'Тренер готов перевести тебя в основу!';
if(S.trust.coach<30)return'Доверие тренера ниже 30 — вы на скамейке. Хорошие матчи и лояльные интервью исправят это.';
if(w.open)return w.name+' открыто. Клубы делают предложения — загляни в «Трансферы».';
if(m.type==='pause')return S.nat.called?'Тебя вызвали в сборную!':'Пауза: проведи сборы или потренируйся.';
return ls.d+' Досуг: '+S.leisure+' очк.';}
function rHub(){if(!started)return;ensureNat();var c=club(),m=month(),w=window_(),ls=lineup();
$('hCrest').innerHTML=crest(c,'lg');$('hName').textContent=S.first+' '+S.last;
$('hSub').innerHTML=flag(S.country,'sm')+'<span>'+esc(c.n)+'</span>·<span>'+S.age+' лет</span>·<span class="chip '+ls.c+'" style="padding:1px 6px">'+ls.t+'</span>';
$('hLevel').textContent=S.level;$('hMoney').textContent=money(S.money);
$('hRep').textContent=Math.round(S.rep);$('hRep').style.color=repCol(S.rep);
$('hPrs').textContent=Math.round(S.pressure);$('hPrs').style.color=S.pressure>70?'var(--red)':S.pressure>40?'var(--gold)':'var(--grass)';
$('hOvr').textContent=ovr();$('hLei').textContent=S.leisure;
$('hMatches').textContent=S.sm.m+'/14';$('hGoals').textContent=S.sm.g;$('hAssists').textContent=S.sm.a;
$('hWindow').innerHTML='<div class="winbar '+(w.open?'open':'closed')+'"><span class="wi">'+svg(w.open?'window':'lock')+'</span><div><b>'+w.name+'</b><br>'+w.period+'</div></div>';
var al='';
if(S.promo.pending)al+='<div class="alert" style="border-color:rgba(37,224,122,.5)"><div class="at" style="color:var(--grass)">'+svg('chart')+'Перевод в основу</div>'+promoSum()+' голевых действий за 10 матчей. Тренер готов повысить вас до «Основа».<div class="r2" style="margin-top:8px"><button class="btn bg bs" data-act="promoYes">'+svg('check')+'В основу</button><button class="btn bgh bs" data-act="promoNo">'+svg('x')+'Остаться</button></div></div>';
if(S.event){var ev=findEvent(S.event.id);if(ev)al+='<div class="alert" style="border-color:rgba(255,201,60,.45)"><div class="at" style="color:var(--gold)">'+svg(ev.ic)+'Событие</div>'+esc(ev.t)+'<div style="margin-top:7px"><button class="btn bgo bs" data-act="go" data-arg="event">'+svg('right')+'Разобраться</button></div></div>';}
if(S.press.queue.length)al+='<div class="alert" style="border-color:rgba(177,140,255,.45)"><div class="at" style="color:var(--violet)">'+svg('mic')+'Пресс-конференция</div>Вопросов в очереди: '+S.press.queue.length+'<div style="margin-top:7px"><button class="btn bv bs" data-act="go" data-arg="press">'+svg('right')+'Ответить</button></div></div>';
if(S.preDeal&&w.open){var pc=CLUBS[S.preDeal.id];al+='<div class="alert" style="border-color:rgba(37,224,122,.45)"><div class="at" style="color:var(--grass)">'+svg('hand')+'Сделка готова</div>«'+esc(pc.n)+'»: '+money(S.preDeal.w)+'/матч<div class="r2" style="margin-top:7px"><button class="btn bg bs" data-act="preAcc">'+svg('check')+'Подписать</button><button class="btn bgh bs" data-act="preNo">'+svg('x')+'Отменить</button></div></div>';}
if(S.scout.watch&&!S.scout.pre&&S.age>=16)al+='<div class="alert" style="border-color:rgba(255,201,60,.5)"><div class="at" style="color:var(--gold)">'+svg('eye')+'Предконтракт топ-клуба</div>Скауты следили за вами в U-15. Можно подписать предварительный контракт.<div style="margin-top:7px"><button class="btn bgo bs" data-act="scoutSign">'+svg('check')+'Подписать</button></div></div>';
$('hAlerts').innerHTML=al;
$('hHint').innerHTML='<div class="hint">'+svg('info')+'<span>'+hint()+'</span></div>';
var wr='';
if(S.injDays>0)wr+='<div class="warn">'+svg('doc')+'<span>Травма: ещё '+S.injDays+' дн.</span></div>';
if(S.booing)wr+='<div class="warn">'+svg('scarf')+'<span>Фанаты бууят вас лично. Забей или отдай голевую, чтобы остановить.</span></div>';
if(S.pressure>70)wr+='<div class="warn">'+svg('warn')+'<span>Высокое давление: −точность, +риск травмы.</span></div>';
if(S.trust.coach<15)wr+='<div class="warn">'+svg('whistle')+'<span>Вы в дубле. Доверие тренера критически низкое.</span></div>';
$('hWarn').innerHTML=wr;
$('hTrust').innerHTML='<div class="ct"><span class="ctl">'+svg('hand')+'Доверие</span><button class="btn bd bs" data-act="go" data-arg="profile">'+svg('right')+'Подробнее</button></div>'+trustBars();
var cond=[['Форма',S.form,S.form<50?'var(--red)':'var(--grass)'],['Усталость',S.fatigue,S.fatigue>80?'var(--red)':'var(--gold)'],['Мораль',S.morale,'var(--violet)']];
$('hCond').innerHTML='<div class="ct"><span class="ctl">'+svg('bolt')+'Состояние</span><span class="chip cb">День '+S.day+' · '+S.year+'</span></div>'+
cond.map(function(x,i){return '<div class="row"'+(i?' style="margin-top:5px"':'')+'><span class="l">'+x[0]+'</span><span class="v">'+Math.round(x[1])+'%</span></div><div class="bar"><i style="width:'+cl(x[1],0,100)+'%;background:'+x[2]+'"></i></div>';}).join('');
var ch='<div class="ct"><span class="ctl">'+svg('cal')+m.n+'</span><span class="chip '+(m.type==='club'?'cg':m.type==='pause'?'cb':'cv')+'">'+(m.type==='club'?'Клуб':m.type==='pause'?'Пауза':'Отпуск')+'</span></div>';
ch+='<div class="row"><span class="l">'+m.label+'</span><span class="v">'+(m.type==='club'?('матч '+(S.cal.slot+1)+'/'+m.matches):(m.type==='pause'?(S.nat.called?'вызов в сборную':'сборы'):'подготовка'))+'</span></div>';
ch+='<div class="r2" style="margin-top:8px"><button class="btn bd bs" data-act="go" data-arg="calendar">'+svg('cal')+'Календарь</button><button class="btn bb bs" data-act="go" data-arg="tables">'+svg('list')+'Таблицы</button></div>';
$('hCal').innerHTML=ch;
$('hNews').innerHTML=S.news.length?'<div class="news">'+svg(S.news[0].ic)+'<div>'+S.news[0].tx+'</div></div>':'';
var b=$('playBtn');
if(S.injDays>0){b.innerHTML=svg('doc')+'Лечиться';b.className='btn bd';b.dataset.act='go';b.dataset.arg='recovery';}
else if(m.type==='club'){b.innerHTML=svg('ball')+'Сыграть матч';b.className='btn bg';b.dataset.act='play';b.dataset.arg='';}
else if(m.type==='pause'&&S.nat.called){b.innerHTML=svg('globe')+'Матч сборной';b.className='btn bb';b.dataset.act='play';b.dataset.arg='';}
else{b.innerHTML=svg('run')+'Провести сборы';b.className='btn bv';b.dataset.act='play';b.dataset.arg='';}
$('pressBtn').innerHTML=svg('mic')+'Пресса'+(S.press.queue.length?' ('+S.press.queue.length+')':'');
paintMail();}
function rProf(){var ls=lineup(),ch=(S.rep/100)*(S.trust.media/100)*.8;
$('profBody').innerHTML='<div class="card" style="text-align:center"><div style="display:flex;justify-content:center;margin-bottom:6px">'+crest(club(),'lg')+'</div>'+
'<div style="font-family:var(--disp);font-weight:900;font-size:16px">'+esc(S.first)+' '+esc(S.last)+'</div>'+
'<div style="font-size:11.5px;color:var(--mut);margin-top:4px">'+S.age+' лет · '+S.pos+' · '+esc(club().n)+' · '+S.level+'</div></div>'+
'<div class="card"><div class="ct"><span class="ctl">'+svg('star')+'Мировая репутация</span><span class="chip" style="color:'+repCol(S.rep)+';border:1px solid '+repCol(S.rep)+'">'+Math.round(S.rep)+'/100</span></div>'+
'<div class="bar" style="height:11px"><i style="width:'+S.rep+'%;background:'+repCol(S.rep)+'"></i></div>'+
'<div style="font-size:10.5px;color:var(--mut);margin-top:7px;line-height:1.5">'+(S.rep>70?'Топ-клубы интересуются, пресса хвалит.':S.rep>=30?'Норма, стабильная карьера.':'Топ-клубы игнорируют, пресса атакует.')+'<br>Шанс интереса топ-клуба за окно: <b style="color:var(--gold)">'+(ch*100).toFixed(1)+'%</b></div></div>'+
'<div class="card"><div class="ct"><span class="ctl">'+svg('hand')+'Доверие</span></div>'+trustBars()+'<div class="note" style="margin-top:8px">Статус в команде: <b>'+ls.t+'</b>. '+ls.d+'</div></div>'+
'<div class="card"><div class="ct"><span class="ctl">'+svg('warn')+'Нервный импульс</span><span class="chip '+(S.pressure>70?'cr':'cgo')+'">'+Math.round(S.pressure)+'/100</span></div>'+
'<div class="bar" style="height:11px"><i style="width:'+S.pressure+'%;background:'+(S.pressure>70?'var(--red)':S.pressure>40?'var(--gold)':'var(--grass)')+'"></i></div>'+
'<div style="font-size:10.5px;color:var(--mut);margin-top:7px">Базовое давление = 100 − доверие журналистов = '+(100-Math.round(S.trust.media))+'.</div></div>'+
'<div class="card"><div class="ct"><span class="ctl">'+svg('brain')+'Скрытые статы</span></div>'+
[['charisma','Харизма'],['intellect','Интеллект'],['reaction','Реакция'],['balance','Баланс'],['composure','Хладнокровие'],['popularity','Популярность']].map(function(x){return '<div class="row"><span class="l">'+x[1]+'</span><span class="v">'+Math.round(S.hidden[x[0]])+'</span></div>';}).join('')+'</div>'+
'<div class="card"><div class="ct"><span class="ctl">'+svg('chart')+'Формулы</span></div><div style="font-size:10.5px;color:var(--mut);line-height:1.7">Гол +0.5 · Ассист +0.3 · MVP +1.5 · Дерби +3 · Трофей +8 · ЛЧ +15 · Скандал −5 (−10 при прессе &lt;30) · Красная −3 · Симуляция −2<br>Мораль дома = (фанаты − 50)/10 = <b style="color:var(--gold)">'+((S.trust.fans-50)/10).toFixed(1)+'</b></div></div>'+
'<div class="card"><div class="ct"><span class="ctl">'+svg('medal')+'Награды и предметы</span></div>'+(S.awards.length||S.items.length?S.awards.map(function(a){return '<span class="tro">'+svg(a.ico||'medal')+esc(a.n)+' · '+a.y+'</span>';}).join('')+S.items.map(function(i){return '<span class="tro">'+svg('star')+esc(i)+'</span>';}).join(''):'<div style="font-size:11px;color:var(--mut)">Пока нет.</div>')+'</div>';}
/* ---------- CALENDAR / TABLES / MAIL ---------- */
function ensureNat(){var m=month();if(m.type!=='pause')return;var key=S.season+'-'+S.cal.mi;if(S.nat.callKey===key)return;
S.nat.callKey=key;var need=S.age<=15?50:S.age<=17?58:S.age<=19?65:S.age<=21?70:76;
var ok=ovr()>=need&&S.form>65&&S.injDays<=0;S.nat.called=ok&&Math.random()<cl(.6+S.rep/200,.2,.95);
if(S.nat.called){mail('Вызов в сборную '+CN[S.country]+'! Пауза '+m.n.toLowerCase()+'.','nat');diary('Вызов в сборную '+CN[S.country]+'.');S.rep=cl(S.rep+2,0,100);}save();}
function rCal(){ensureNat();var m=month(),w=window_();
var now='<div class="card"><div class="ct"><span class="ctl">'+svg('cal')+m.n+' '+S.year+'</span><span class="chip '+(w.open?'cg':'cr')+'">'+(w.open?w.name:'ТО закрыто')+'</span></div>';
now+='<div class="row"><span class="l">'+m.label+'</span><span class="v">'+(m.type==='club'?('матч '+(S.cal.slot+1)+'/'+m.matches):(m.type==='pause'&&S.nat.called?'вызов':'сборы'))+'</span></div>';
now+='<button class="btn '+(m.type==='club'?'bg':m.type==='pause'&&S.nat.called?'bb':'bv')+' bs" style="width:100%;margin-top:8px" data-act="play">'+svg(m.type==='club'?'ball':m.type==='pause'&&S.nat.called?'globe':'run')+(m.type==='club'?'Играть':m.type==='pause'&&S.nat.called?'Сборная':'Сборы')+'</button></div>';
$('calNow').innerHTML=now;
$('calGrid').innerHTML=MONTHS.map(function(mo,i){var done=i<S.cal.mi,cur=i===S.cal.mi;
var d=mo.type==='club'?mo.matches+' матч(а)':mo.label;if(cur&&mo.type==='club')d='матч '+(S.cal.slot+1)+'/'+mo.matches;
return '<div class="mo '+mo.type+(cur?' cur':'')+(done?' done':'')+'"><span class="badge">'+(mo.type==='club'?'ЛИГА':mo.type==='pause'?'СБОРНЫЕ':'ОТДЫХ')+'</span><div class="mn">'+mo.n+'</div><div class="mt">'+d+'</div>'+(mo.tw?'<span class="tw">'+svg(mo.tw==='summer'?'sun':'snow')+(mo.tw==='summer'?'ЛЕТНЕЕ ТО':'ЗИМНЕЕ ТО')+'</span>':'')+'</div>';}).join('');
$('calNotif').innerHTML=S.notif.length?S.notif.map(function(n){
return '<div class="notif" style="border-left-color:'+(n.kind==='win'?'var(--gold)':n.kind==='scandal'?'var(--red)':n.kind==='promo'?'var(--grass)':'var(--blue)')+'">'+svg(n.kind==='win'?'window':n.kind==='scandal'?'warn':n.kind==='promo'?'chart':'info')+'<div>'+esc(n.tx)+'<div class="nd">День '+n.d+' · '+n.y+'</div></div></div>';}).join(''):'<div class="note">Пока нет уведомлений.</div>';}
function rTbl(){if(!S.tables)buildTables();sanitize();var s=$('tblSel'),cur=S.tblSel||'league';
s.innerHTML='<option value="league"'+(cur==='league'?' selected':'')+'>Чемпионат: '+esc(S.tables.league.name)+'</option>'+(S.euro?'<option value="euro"'+(cur==='euro'?' selected':'')+'>Еврокубок: '+esc(S.euro.name)+'</option>':'');
var t=cur==='euro'&&S.euro?S.euro:S.tables.league,h=tableHTML(t,cur==='league');
if(cur==='euro'&&S.euro){var mi=0;S.euro.rows.forEach(function(r,i){if(r.id===S.club)mi=i;});
h+='<div class="note">Общий этап из '+S.euro.rows.length+' клубов. Топ-8 → 1/8 финала, места 9–24 → стыки. Ваша позиция: <b style="color:var(--gold)">'+(mi+1)+'</b>.</div>';}
var pos=0;S.tables.league.rows.forEach(function(r,i){if(r.id===S.club)pos=i;});
h+='<div class="card"><div class="ct"><span class="ctl">'+svg('info')+'Ваша позиция в лиге</span></div><div class="row"><span class="l">Место</span><span class="v" style="color:var(--gold)">'+(pos+1)+' из '+S.tables.league.rows.length+'</span></div>'+
'<div class="row"><span class="l">Доход клуба</span><span class="v">'+money(club().income)+'</span></div>'+
'<div class="row"><span class="l">Лимит зарплат (SCR '+(S.euro?'70':'85')+'%)</span><span class="v">'+money(ffpLimit(club()))+'</span></div></div>';
$('tblBody').innerHTML=h;}
function rMail(){$('mailBody').innerHTML=S.mail.length?S.mail.map(function(m,i){
return '<div class="notif '+(m.read?'':'unread')+'" data-act="mailRead" data-arg="'+i+'" style="cursor:pointer;border-left-color:'+(m.kind==='bad'?'var(--red)':m.kind==='win'?'var(--gold)':m.kind==='interest'?'var(--violet)':'var(--grass)')+'">'+svg(m.kind==='bad'?'warn':m.kind==='win'?'window':m.kind==='interest'?'eye':m.kind==='nat'?'globe':'mail')+'<div>'+esc(m.tx)+'<div class="nd">День '+m.d+' · '+m.y+(m.read?'':' · новое')+'</div></div></div>';}).join(''):'<div class="note">Почта пуста.</div>';
S.mail.forEach(function(m){m.read=true;});save();paintMail();}
/* ---------- PRESS / EVENTS ---------- */
function findEvent(id){var all=FOLLOW.concat(EVENTS);for(var i=0;i<all.length;i++)if(all[i].id===id)return all[i];return null;}
function offerPress(n){var used=S.press.log.slice(0,5).map(function(l){return l.id;});
var pool=PRESS.filter(function(p){return used.indexOf(p.id)<0;});if(!pool.length)pool=PRESS;
for(var i=0;i<(n||2);i++)S.press.queue.push(pk(pool).id);save();}
function rPress(){var h='<div class="card"><div class="ct"><span class="ctl">'+svg('hand')+'Доверие и давление</span></div>'+trustBars()+
'<div class="row" style="margin-top:6px"><span class="l">'+svg('warn')+'Давление</span><span class="v" style="color:'+(S.pressure>70?'var(--red)':'var(--gold)')+'">'+Math.round(S.pressure)+'/100</span></div>'+
'<div style="font-size:10px;color:var(--mut);margin-top:6px;line-height:1.45">Дипломатичный ответ: −давление, +пресса. Агрессивный: +харизма, +фанаты, −репутация. Лояльный клубу: +фанаты, +тренер.</div></div>';
if(S.press.queue.length){var q=null;for(var i=0;i<PRESS.length;i++)if(PRESS[i].id===S.press.queue[0])q=PRESS[i];if(!q)q=PRESS[0];
h+='<div class="qcard"><div class="ct" style="color:var(--gold)"><span class="ctl">'+svg('mic')+'Вопрос '+(S.press.count+1)+' · '+(q.type==='prov'?'провокационный':q.type==='club'?'о клубе':'открытый')+'</span></div><div class="qq">'+esc(q.q)+'</div>'+
q.a.map(function(a,j){return '<button class="ans" data-act="pressAns" data-arg="'+j+'">'+esc(a.t)+'<span class="ae">'+fxText(a.e)+(a.k==='dip'?' · давление −6':a.k==='agr'?' · давление +6':'')+'</span></button>';}).join('')+
'<button class="btn bgh bs" style="width:100%;margin-top:4px" data-act="pressRefuse">'+svg('x')+'Отказаться (Журналисты −5)</button></div><div class="note">Осталось вопросов: '+S.press.queue.length+'</div>';}
else{var key=S.season+'-'+S.cal.mi,used=S.press.monthKey===key;
h+='<div class="card"><div class="ct"><span class="ctl">'+svg('mic')+'Пресс-конференция</span></div><div style="font-size:11.5px;color:var(--mut);line-height:1.5">После матчей журналисты приходят сами (2–3 вопроса). Можно созвать прессу вручную — раз в месяц.</div>'+
'<button class="btn '+(used?'bd':'bgo')+' bs" style="width:100%;margin-top:8px" data-act="pressHold"'+(used?' disabled':'')+'>'+svg(used?'check':'mic')+(used?'В этом месяце уже была':'Созвать (1 день)')+'</button></div>';}
h+='<div class="card"><div class="ct"><span class="ctl">'+svg('book')+'История</span><span class="chip cb">'+S.press.count+'</span></div>'+
(S.press.log.length?S.press.log.slice(0,8).map(function(l){return '<div class="diary" style="border-left-color:var(--violet)"><div class="dt">'+l.m+' '+l.y+'</div><div class="tx">'+esc(l.a)+'<div style="font-size:9.5px;color:var(--mut);margin-top:3px">'+esc(l.fx)+'</div></div></div>';}).join(''):'<div style="font-size:11px;color:var(--mut)">Пока ни одной.</div>')+'</div>';
$('pressBody').innerHTML=h;}
function pressAns(i){var q=null;for(var k=0;k<PRESS.length;k++)if(PRESS[k].id===S.press.queue[0])q=PRESS[k];if(!q)return;
var a=q.a[i];if(!a)return;S.press.queue.shift();fx(a.e);S.press.count++;S.day++;
if(a.k==='dip')S.pressure=cl(S.pressure-6,0,100);
if(a.k==='agr'){S.pressure=cl(S.pressure+6,0,100);S.hidden.charisma=cl(S.hidden.charisma+1,0,20);}
if(a.k==='loyal')S.trust.fans=cl(S.trust.fans+2,0,100);
S.press.log.unshift({id:q.id,a:a.t,fx:fxText(a.e),m:month().n,y:S.year});if(S.press.log.length>26)S.press.log.length=26;
diary(q.q+' — '+a.t,'press');SND.press();toast('Ответ записан','info','mic');
if(Math.random()<(S.trust.media<30?.6:.35)){var ev=S.trust.media<30?FOLLOW[5]:pk(FOLLOW);S.event={id:ev.id,src:'press'};mail('После пресс-конференции: '+ev.t,'bad');save();go('event');return;}
save();if(S.press.queue.length)rPress();else go('hub');}
function rEvent(){if(!S.event){$('eventBody').innerHTML='<div class="note">Нет активных событий.</div><button class="btn bd" data-act="go" data-arg="hub">'+svg('left')+'В хаб</button>';return;}
var ev=findEvent(S.event.id);if(!ev){S.event=null;save();rEvent();return;}
$('eventBody').innerHTML='<div class="evcard"><div class="ei">'+svg(ev.ic,'xl')+'</div><div class="et">'+esc(ev.t)+'</div><div class="ed">'+esc(ev.d)+'</div></div>'+
ev.a.map(function(a,i){return '<button class="ans" data-act="evAns" data-arg="'+i+'">'+esc(a.t)+'<span class="ae">'+fxText(a.e)+'</span></button>';}).join('')+
'<div class="note">'+(S.event.src==='press'?'Последствие пресс-конференции.':'Случайное событие карьеры.')+'</div>';}
function evAns(i){if(!S.event)return;var ev=findEvent(S.event.id);if(!ev)return;var a=ev.a[i];if(!a)return;
fx(a.e);if(ev.id==='leakreq'&&i===0)scandal('слив информации инсайдеру');
diary(ev.t+': '+a.t,'event');S.event=null;SND.click();toast('Решение принято','info','check');save();go('hub');}
/* ---------- TRAINING / RECOVERY ---------- */
function trainKeys(t){if(t.keys==='pos')return POSMAP[S.pos];if(t.keys==='str')return['physical','leadership'];
if(t.keys==='tech')return['technique','dribbling'];if(t.keys==='tac')return['tactics','decisions'];
var all=S.pos==='GK'?Object.keys(S.gk):['pace','shooting','passing','dribbling','defending','physical','technique'];
var a=pk(all),b=pk(all),g=0;while(b===a&&g++<9)b=pk(all);return[a,b];}
function rTrain(){var tired=S.fatigue>80;
$('trainBody').innerHTML='<div class="card"><div class="ct"><span class="ctl">'+svg('cal')+month().n+' · досуг</span><span class="chip '+(S.leisure>0?'cg':'cr')+'">'+S.leisure+'</span></div>'+
'<div class="row"><span class="l">Рейтинг OVR</span><span class="v" style="color:var(--gold)">'+ovr()+'</span></div>'+
'<div class="row"><span class="l">Усталость</span><span class="v" style="color:'+(tired?'var(--red)':'var(--txt)')+'">'+Math.round(S.fatigue)+'%</span></div>'+
'<div class="bar"><i style="width:'+S.fatigue+'%;background:'+(tired?'var(--red)':'var(--gold)')+'"></i></div>'+
(tired?'<div class="warn" style="margin-top:8px">'+svg('warn')+'<span>Усталость >80%: рост статов заблокирован, риск травмы удвоен.</span></div>':'')+
(S.injDays>0?'<div class="warn" style="margin-top:8px">'+svg('doc')+'<span>С травмой тренироваться нельзя.</span></div>':'')+
'<div style="font-size:10.5px;color:var(--mut);margin-top:7px">Тренировка стоит 1 очко досуга. Пропуск: доверие тренера −10, репутация −2.</div></div>'+
TRAINS.map(function(t){var ks=trainKeys(t),risk=Math.round(t.inj*(tired?2:1)*(1-Math.min(.25,S.study.med*.05))*100);
var dis=tired||S.leisure<=0||S.injDays>0||S.money<t.cost;
return '<div class="item"><div class="inf"><div class="nm">'+svg(t.ic)+t.nm+'</div><div class="ds">'+t.ds+'</div><div class="ds" style="color:var(--grass)">'+ks.map(function(k){return '+'+t.gain+' '+(SRU[k]||k);}).join(' · ')+(t.coach?' · Тренер +'+t.coach:'')+'</div><div class="ds">Усталость +'+t.fat+' · риск '+risk+'%</div></div>'+
'<div style="text-align:right"><div class="pr">'+(t.cost?money(t.cost):'0 ₽')+'</div><button class="btn '+(t.id==='int'?'br':'bg')+' bs" style="margin-top:5px" data-act="train" data-arg="'+t.id+'"'+(dis?' disabled':'')+'>'+svg('bolt')+'Начать</button></div></div>';}).join('')+
'<div class="item"><div class="inf"><div class="nm">'+svg('x')+'Пропустить тренировку</div><div class="ds">Отдых, но тренер недоволен: −10 доверия, −2 репутации</div></div><button class="btn bgh bs" data-act="skipTrain">'+svg('right')+'Пропустить</button></div>';}
function doTrain(id){var t=null;for(var i=0;i<TRAINS.length;i++)if(TRAINS[i].id===id)t=TRAINS[i];if(!t)return;
if(S.injDays>0){toast('Сначала вылечись','err','doc');return;}
if(S.leisure<=0){toast('Нет очков досуга','warn','target');return;}
if(S.fatigue>80){toast('Усталость выше 80%','warn','warn');return;}
if(S.money<t.cost){toast('Не хватает денег','err','money');SND.bad();return;}
S.money-=t.cost;S.leisure--;S.day++;var ks=trainKeys(t);ks.forEach(function(k){addStat(k,t.gain);});
S.fatigue=cl(S.fatigue+t.fat,0,100);S.form=cl(S.form+t.form,0,100);if(t.coach)S.trust.coach=cl(S.trust.coach+t.coach,0,100);
var risk=t.inj*(S.fatigue>80?2:1)*(1-Math.min(.25,S.study.med*.05))*(S.pressure>70?1.3:1);
if(Math.random()<risk){var d=ri(7,21);S.injDays=d;SND.bad();toast('Травма! '+d+' дней','err','doc');diary(t.nm+' закончилась травмой: '+d+' дней.');}
else{SND.train();toast(ks.map(function(k){return '+'+t.gain+' '+(SRU[k]||k);}).join(', '),'info','check');}
save();rTrain();}
function rRec(){var canT=S.day>S.recDay;
var o=[{id:'train',ic:'run',nm:'Восстановительная',ds:canT?'+10 формы · −15 усталости · −5 давления':'Сегодня уже была',pr:'0 ₽',dis:!canT},
{id:'sleep',ic:'bed',nm:'Сон',ds:'−30 усталости · +5 формы · −8 давления · +1 день',pr:'0 ₽'},
{id:'off',ic:'sun',nm:'Выходной',ds:'−50 усталости · +10 формы · −12 давления',pr:'0 ₽'},
{id:'psy',ic:'brain',nm:'Психолог',ds:'−25 давления · +10 морали · +3 доверия тренера',pr:money(300000)},
{id:'mass',ic:'spa',nm:'Массаж',ds:'+20 формы · −20 усталости',pr:money(500000)},
{id:'cryo',ic:'ice',nm:'Криокамера',ds:'+30 формы · −30 усталости',pr:money(1000000)}];
var cond=[['Форма',S.form,S.form<50?'var(--red)':'var(--grass)'],['Усталость',S.fatigue,S.fatigue>80?'var(--red)':'var(--gold)'],['Давление',S.pressure,S.pressure>70?'var(--red)':'var(--cyan)']];
$('recBody').innerHTML='<div class="card">'+cond.map(function(x,i){return '<div class="row"'+(i?' style="margin-top:5px"':'')+'><span class="l">'+x[0]+'</span><span class="v">'+Math.round(x[1])+'</span></div><div class="bar"><i style="width:'+cl(x[1],0,100)+'%;background:'+x[2]+'"></i></div>';}).join('')+
(S.injDays>0?'<div class="warn" style="margin-top:8px">'+svg('doc')+'<span>Травма: '+S.injDays+' дн.</span></div>':'')+'</div>'+
o.map(function(x){return '<div class="item"><div class="inf"><div class="nm">'+svg(x.ic)+x.nm+'</div><div class="ds">'+x.ds+'</div></div><div style="text-align:right"><div class="pr">'+x.pr+'</div><button class="btn bg bs" style="margin-top:5px" data-act="rec" data-arg="'+x.id+'"'+(x.dis?' disabled':'')+'>'+svg(x.dis?'check':'bolt')+(x.dis?'Готово':'Начать')+'</button></div></div>';}).join('');}
function recover(id){var cost={train:0,sleep:0,off:0,psy:300000,mass:500000,cryo:1000000}[id];
if(S.money<cost){toast('Не хватает денег','err','money');SND.bad();return;}
if(id==='train'&&S.day<=S.recDay)return;
var g={train:[10,-15,-5],sleep:[5,-30,-8],off:[10,-50,-12],psy:[0,-5,-25],mass:[20,-20,-3],cryo:[30,-30,-4]}[id];
S.money-=cost;var before=S.fatigue;S.fatigue=cl(S.fatigue+g[1],0,100);
if(before<=80||S.fatigue<=80||id==='sleep'||id==='off')S.form=cl(S.form+g[0],0,100);else toast('Форма не выросла','warn','warn');
S.pressure=cl(S.pressure+g[2],0,100);
if(id==='psy'){S.morale=cl(S.morale+10,0,100);S.trust.coach=cl(S.trust.coach+3,0,100);}
if(id==='sleep'||id==='off'){S.day++;if(S.injDays>0)S.injDays=Math.max(0,S.injDays-7);}
if(id==='train')S.recDay=S.day;
SND.save();toast('Восстановление выполнено','info','check');save();rRec();}
/* ---------- MATCH ---------- */
function stopMatch(){if(timer){clearInterval(timer);timer=null;}if(keyTO){clearTimeout(keyTO);keyTO=null;}$('key').classList.remove('on');$('key').innerHTML='';}
function play(){var m=month();
if(S.injDays>0){toast('Сначала вылечись','err','doc');go('recovery');return;}
if(m.type==='club'){if(S.form<50){toast('Форма ниже 50%!','warn','warn');go('recovery');return;}
if(S.cal.mi===0&&S.cal.slot===0&&!S.supercup.done){startMatch('supercup');return;}startMatch('league');return;}
if(m.type==='pause'){ensureNat();if(S.nat.called)startMatch('nat');else camp();return;}camp();}
function camp(){S.form=cl(S.form+12,0,100);S.fatigue=cl(S.fatigue-35,0,100);S.morale=cl(S.morale+5,0,100);
S.pressure=cl(S.pressure-10,0,100);S.day+=14;S.leisure=cl(S.leisure+2,0,6);
diary(month().n+': сборы и восстановление.');SND.save();toast('Сборы завершены','info','run');advanceMonth();if(started)go('hub');}
function startMatch(kind){stopMatch();var c=club(),foe,home=true,derby=false,label,isEuro=false;
if(kind==='nat'){var oc=pk(CC.filter(function(x){return x!==S.country;}));foe={n:CN[oc],c:oc,st:NATR[oc]||70,id:null};label='Сборные';home=false;}
else if(kind==='supercup'){var pool=CLUBS.filter(function(x){return x.c===c.c&&x.id!==c.id;}).sort(function(a,b){return b.st-a.st;});
foe=pool[0]||pk(CLUBS);label='Суперкубок';home=false;derby=true;}
else if(kind==='allstar'){foe={n:'Легенды лиги',c:c.c,st:80,id:null};label='Матч всех звёзд';home=false;}
else if(kind==='farewell'){foe={n:'Друзья игрока',c:c.c,st:70,id:null};label='Прощальный матч';home=true;}
else{isEuro=month().type==='club'&&!!S.euro&&Math.random()<.35&&[2,4,8,9,10].indexOf(S.cal.mi)>=0;
if(isEuro){var ep=S.euro.rows.filter(function(r){return r.id!==S.club&&CLUBS[r.id];});foe=CLUBS[pk(ep).id];label=S.euro.name;home=Math.random()<.5;}
else{var lp=CLUBS.filter(function(x){return x.c===c.c&&x.id!==c.id;});foe=pk(lp.length?lp:CLUBS.filter(function(x){return x.id!==c.id;}));label=c.lg;home=Math.random()<.5;derby=foe.ci===c.ci;}}
var mySt=kind==='nat'?(NATR[S.country]||70):c.st;
var prsPen=S.pressure>70?(S.pressure-70)/100:0;
var fanMor=home?(S.trust.fans-50)/10:0;
var awayMod=home?0:(S.hidden.composure<5?-3:S.hidden.composure>7?3:0);
M={kind:kind,min:0,speed:S.spd,paused:false,our:0,opp:0,pg:0,pa:0,saves:0,err:0,yell:0,red:0,sim:0,simOk:0,
shots:0,passes:0,passOk:0,duels:0,duelOk:0,dist:0,sprints:0,xg:0,keyAt:ri(16,68),keyDone:false,
varAt:ri(25,80),varDone:false,conAt:ri(30,75),conDone:false,bonus:0,stop:ri(1,4),done:false,
foe:foe,home:home,derby:derby,label:label,euro:isEuro,
tG:.021*(.72+S.form/220+mySt/300+S.trust.mates/1500)*(1-prsPen*.5),oG:.016*(foe.st/72),
awayMod:awayMod,fanMor:fanMor,heat:[0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0]};
$('mTitle').textContent=label+' · '+month().n;
$('mTeams').innerHTML=flag(c.c,'sm')+'<span>'+esc(kind==='nat'?CN[S.country]:c.n)+'</span><span style="color:var(--mut)">—</span><span>'+esc(foe.n)+'</span>'+flag(foe.c,'sm');
$('mScore').textContent='0 : 0';$('mMin').textContent="0'";$('mFill').style.width='0%';$('mCur').style.left='0%';
$('mDots').innerHTML='';$('feed').innerHTML='';setSpeed(S.spd);go('match');
feed(home?'stadium':'plane',home?'Домашний матч. Мораль '+(fanMor>=0?'+':'')+fanMor.toFixed(1)+' от фанатов.':'Выезд. '+(awayMod>0?'Вы заводитесь от давления (+'+awayMod+')':awayMod<0?'Враждебная атмосфера ('+awayMod+')':'Нейтральная атмосфера')+'.');
if(S.booing){feed('scarf','Трибуны бууят вас лично.','bad');SND.boo();}
if(kind==='nat'&&S.nat.caps===0){[392,440,494,523].forEach(function(f,i){tone(f,.3,'triangle',.18,i*.28);});feed('flag','Гимн страны. Мурашки по коже.');}
feed('whistle','Стартовый свисток!');SND.whistle();noise(1.2,.11);
timer=setInterval(tick,330);}
function setSpeed(v){if(!M)return;M.speed=v||1;M.paused=v===0;[0,1,2,4].forEach(function(x){var b=$('sp'+x);if(b)b.classList.toggle('on',x===v);});}
function feed(icon,tx,cls){var f=$('feed'),d=document.createElement('div');d.className='ev '+(cls||'');
d.innerHTML='<span class="mn">'+(M?Math.floor(M.min):0)+"'</span><span class=\"ei\">"+svg(icon)+'</span><span>'+tx+'</span>';
f.appendChild(d);f.scrollTop=f.scrollHeight;}
function dot(icon,color){var d=document.createElement('div');d.className='dot';d.style.left=cl(M.min/90*100,1,99)+'%';
d.style.color=color||'var(--txt)';d.innerHTML=svg(icon);$('mDots').appendChild(d);}
function heatAdd(){var z=S.pos==='GK'?ri(0,2):S.pos==='CB'?ri(2,7):S.pos==='CM'?ri(6,12):ri(11,18);
M.heat[cl(z,0,17)]++;M.dist+=rnd(.08,.16);if(Math.random()<.25)M.sprints++;}
function tick(){if(!M||M.paused||M.done)return;M.min+=M.speed;var tot=(M.kind==='farewell'?60:90)+M.stop;
if(M.min>=tot){M.min=tot;paintTL();endMatch();return;}paintTL();heatAdd();
if(!M.keyDone&&M.min>=M.keyAt){M.keyDone=true;keyMoment();return;}
if(!M.varDone&&M.min>=M.varAt&&(M.our+M.opp)>0){M.varDone=true;varMoment();return;}
if(!M.conDone&&M.min>=M.conAt){M.conDone=true;if(Math.random()<.5){concussion();return;}}
var p=S.pos,pen=S.pressure>70?.85:1;
if(Math.random()<M.tG*M.speed){M.shots++;M.xg+=rnd(.12,.4);
var share=p==='ST'?.5:p==='WG'?.42:p==='CM'?.24:p==='CB'?.07:0;
if(Math.random()<share*(S.stats.shooting/62)*pen){M.pg++;M.our++;dot('ball','var(--grass)');feed('ball','<b>ГОООЛ! '+esc(S.last)+'</b> забивает сам!','goal');SND.goal();noise(.8,.17);}
else{M.our++;dot('ball','var(--grass)');var a=(p==='CM'?.42:p==='WG'?.34:p==='ST'?.2:.08)*(1+S.trust.mates/300);M.passes++;
if(Math.random()<a*(S.stats.passing/60)*pen){M.pa++;M.passOk++;feed('target','Гол команды — голевая от <b>'+esc(S.last)+'</b>!','goal');}else feed('ball','Гол нашей команды!','goal');SND.goal();}}
if(p==='GK'){if(Math.random()<.034*(M.foe.st/72)*M.speed){var g=S.gk,sv=(g.reflexes+g.diving+g.handling)/3;
if(Math.random()<sv/103){M.saves++;dot('glove','var(--blue)');feed('glove','<b>СЕЙВ!</b> '+esc(S.last)+' тащит мёртвый мяч!');SND.save();}
else{M.opp++;dot('ball','var(--red)');feed('ball','Удар соперника достиг цели — гол.','bad');SND.bad();}}}
else if(Math.random()<M.oG*M.speed){M.opp++;dot('ball','var(--red)');feed('ball','Соперник забивает.','bad');SND.bad();}
if(Math.random()<.02*M.speed){M.passes++;if(Math.random()<S.stats.passing/100*pen)M.passOk++;}
if(Math.random()<.015*M.speed){M.duels++;if(Math.random()<(S.stats.physical+S.hidden.balance*2)/120)M.duelOk++;}
if(Math.random()<.0012*M.speed){M.yell++;dot('redc','var(--gold)');feed('redc','Жёлтая карточка за грубый подкат.','warn');SND.card();}
if(Math.random()<.0002*M.speed){M.red++;dot('redc','var(--red)');feed('redc','Прямая красная! Репутация −3.','bad');SND.bad();}
if(Math.random()<.0004*M.speed){S.injDays=14;dot('doc','var(--red)');feed('doc','Повреждение после стыка.','bad');SND.bad();}
$('mScore').textContent=M.our+' : '+M.opp;}
function paintTL(){var p=cl(M.min/90*100,0,100);$('mFill').style.width=p+'%';$('mCur').style.left=p+'%';$('mMin').textContent=Math.floor(M.min)+"'";}
function showKey(html,timeout,auto){$('key').innerHTML='<div class="card" style="border-color:var(--gold)">'+html+'<div class="kb"><i id="keyTimer"></i></div></div>';
$('key').classList.add('on');M.paused=true;var b=$('keyTimer');b.style.transition='none';b.style.width='100%';
requestAnimationFrame(function(){requestAnimationFrame(function(){b.style.transition='width '+(timeout/1000)+'s linear';b.style.width='0%';});});
tone(980,.1,'square',.13);keyTO=setTimeout(function(){hideKey();auto();},timeout);}
function hideKey(){if(keyTO){clearTimeout(keyTO);keyTO=null;}$('key').classList.remove('on');$('key').innerHTML='';if(M)M.paused=false;}
function keyMoment(){var gk=S.pos==='GK';
showKey('<div class="ct" style="color:var(--gold)"><span class="ctl">'+svg('bolt')+'КЛЮЧЕВОЙ МОМЕНТ</span></div><div style="font-size:11.5px;color:var(--mut);margin-bottom:8px">'+(gk?'Выход один на один! Твоё решение?':'Ты у штрафной. Секунда на решение!')+'</div><div class="r3">'+
(gk?'<button class="btn bg bs" data-act="key" data-arg="dive">'+svg('run')+'Прыжок</button><button class="btn bgo bs" data-act="key" data-arg="hands">'+svg('glove')+'Руки</button><button class="btn bd bs" data-act="key" data-arg="clear">'+svg('boot')+'Выбить</button>'
:'<button class="btn bg bs" data-act="key" data-arg="shoot">'+svg('ball')+'Удар</button><button class="btn bgo bs" data-act="key" data-arg="pass">'+svg('target')+'Пас</button><button class="btn bd bs" data-act="key" data-arg="drib">'+svg('tech')+'Финт</button>')+'</div>',4500,
function(){feed('clock','Момент ушёл — автопилот.','warn');M.bonus-=.1;});}
function keyChoose(a){if(!M||M.done)return;hideKey();var t=S.stats,g=S.gk,pen=S.pressure>70?.85:1;
if(a==='shoot'){M.shots++;M.xg+=rnd(.2,.5);if(Math.random()<t.shooting/125*pen){M.pg++;M.our++;M.bonus+=.4;dot('ball','var(--grass)');feed('ball','<b>УДАР — ГОЛ!</b>','goal');SND.goal();noise(.9,.19);}else{feed('net','Мимо — штанга дрогнула.','warn');M.bonus-=.1;}}
else if(a==='pass'){M.passes++;if(Math.random()<t.passing/130*pen){M.pa++;M.passOk++;M.our++;M.bonus+=.3;dot('target','var(--grass)');feed('target','Идеальный пас — партнёр замыкает!','goal');SND.goal();}else{feed('shield','Защитник перехватил.','warn');M.bonus-=.1;}}
else if(a==='drib'){M.duels++;if(Math.random()<t.dribbling/120){M.duelOk++;M.bonus+=.35;dot('tech','var(--cyan)');feed('tech','Финт удался! Трибуны в восторге.');noise(.5,.13);}else{M.err++;feed('x','Потеря после финта.','bad');M.bonus-=.15;}}
else if(a==='dive'){if(Math.random()<g.diving/105){M.saves++;M.bonus+=.4;dot('glove','var(--blue)');feed('glove','ПРЫЖОК! Из «девятки» — в перчатку!');SND.save();}else{M.opp++;feed('ball','Не дотянулся… гол.','bad');SND.bad();}}
else if(a==='hands'){if(Math.random()<g.handling/105){M.saves++;M.bonus+=.35;dot('glove','var(--blue)');feed('glove','Надёжно в руках!');SND.save();}else{M.opp++;feed('ball','Мяч выскользнул…','bad');SND.bad();}}
else{M.bonus+=.15;dot('boot','var(--cyan)');feed('boot','Выбил подальше — надёжно.');}
$('mScore').textContent=M.our+' : '+M.opp;}
function doDive(){if(!M||M.done||M.paused)return;M.sim++;
if(Math.random()<(.35+S.hidden.charisma*.02)){M.simOk++;dot('mask','var(--gold)');feed('mask','Судья купился! Пенальти.','warn');SND.whistle();
if(Math.random()<S.stats.shooting/110){M.pg++;M.our++;dot('ball','var(--grass)');feed('ball','Пенальти реализован!','goal');SND.goal();}else feed('net','Пенальти мимо!','bad');}
else{M.yell++;dot('redc','var(--gold)');feed('redc','Симуляция распознана! Жёлтая, фанаты −10, пресса −5, репутация −2.','bad');
S.trust.fans=cl(S.trust.fans-10,0,100);S.trust.media=cl(S.trust.media-5,0,100);S.rep=cl(S.rep-2,0,100);SND.card();}
$('mScore').textContent=M.our+' : '+M.opp;save();}
function varMoment(){SND.varr();
showKey('<div class="ct" style="color:var(--blue)"><span class="ctl">'+svg('var')+'VAR · стоп-кадр</span></div><div style="font-size:11.5px;color:var(--mut);margin-bottom:8px">Спорный эпизод. Судья идёт к монитору. В 95% случаев решение отменяют. Ваша реакция?</div><div class="r2"><button class="btn br bs" data-act="varReact" data-arg="angry">'+svg('warn')+'Апеллировать</button><button class="btn bg bs" data-act="varReact" data-arg="calm">'+svg('smile')+'Спокойствие</button></div>',5000,
function(){varReact('calm');});}
function varReact(k){if(!M||M.done)return;hideKey();
if(k==='angry'){S.pressure=cl(S.pressure+5,0,100);M.bonus-=.2;feed('warn','Вы яростно апеллируете. Давление +5.','warn');}
else feed('smile','Вы сохраняете спокойствие.');
if(Math.random()<.95){M.our++;dot('check','var(--grass)');feed('check','VAR отменил решение — гол в нашу пользу!','goal');
if(k==='angry'){S.morale=cl(S.morale+10,0,100);feed('bolt','Мораль +10.');}SND.goal();}
else{feed('x','VAR подтвердил решение судьи.','bad');SND.bad();}
$('mScore').textContent=M.our+' : '+M.opp;save();}
function concussion(){var push=S.trust.coach>70&&Math.random()<.4;
showKey('<div class="ct" style="color:var(--red)"><span class="ctl">'+svg('doc')+'Протокол сотрясения</span></div><div style="font-size:11.5px;color:var(--mut);margin-bottom:8px">Вы чувствуете головокружение. Медик спрашивает, как вы себя чувствуете.'+(push?' <b style="color:var(--gold)">Тренер просит отпустить вас на поле.</b>':'')+'</div><div class="r2"><button class="btn br bs" data-act="conChoose" data-arg="hide">'+svg('lock')+'Скрыть</button><button class="btn bg bs" data-act="conChoose" data-arg="admit">'+svg('doc')+'Признаться</button></div><div style="font-size:10px;color:var(--mut);margin-top:7px">Скрыть: +10 морали, 25% усугубление (4–8 недель), 5% «второй удар». Признаться: тренер −10, медики +15, лечение 1–2 недели.</div>',6000,
function(){conChoose('admit');});}
function conChoose(k){if(!M||M.done)return;hideKey();
if(k==='hide'){S.morale=cl(S.morale+10,0,100);feed('lock','Вы скрыли симптомы и остались на поле. Мораль +10.','warn');
var r=Math.random();
if(r<.05){S.injDays=ri(60,120);feed('warn','ВТОРОЙ УДАР. Карьера под угрозой!','bad');scandal('скрытое сотрясение и второй удар');S.hidden.intellect=cl(S.hidden.intellect-3,0,20);endMatch();return;}
if(r<.30){S.injDays=ri(28,56);S.hidden.intellect=cl(S.hidden.intellect-2,0,20);feed('doc','Усугубление травмы: 4–8 недель.','bad');SND.bad();endMatch();return;}
feed('smile','Обошлось. Но риск был огромным.');}
else{S.trust.coach=cl(S.trust.coach-10,0,100);S.injDays=ri(7,14);
if(S.items.indexOf('Доверие к штабу')<0)S.items.push('Доверие к штабу');
feed('doc','Вы признались. Замена. Тренер −10, медики +15. Лечение 1–2 недели.','warn');
diary('Признался в симптомах сотрясения. Штаб мне доверяет.');endMatch();return;}
save();}
function promoSum(){var s=0;S.recent.forEach(function(r){s+=nf(r.g)+nf(r.a);});return s;}
function checkPromo(){if(!YOUTH[S.level]||S.promo.pending||S.promo.done)return;if(S.recent.length<10)return;
if(promoSum()>9&&S.trust.coach>=30&&(S.tot.m-S.promo.declinedAt)>=5){S.promo.pending=true;
mail('Тренер предлагает перевод в основу: '+promoSum()+' голевых действий за 10 матчей!','info');
notify('Перевод в основу','promo');toast('Тренер зовёт в основу!','info','chart');SND.up();save();}}
function checkScout(){if(S.scout.notified||S.level!=='U-15')return;if(['ST','WG','CM'].indexOf(S.pos)<0)return;
if(promoSum()>10&&Math.random()<.7){S.scout.watch=true;S.scout.notified=true;
var top=pk(CLUBS.filter(function(c){return c.st>=88;}));S.scout.club=top.id;
mail('Скауты «'+top.n+'» следят за вашим прогрессом! Предконтракт возможен с 16 лет.','interest');
notify('Скауты «'+top.n+'» следят за вами','interest');toast('Топ-клуб следит за вами!','info','eye');save();}}
function checkFarewell(){if(S.farewell.done)return;if(S.clubSeasons>=5&&S.clubTrophies>=2){mail('Клуб предлагает прощальный матч! Откройте «Особые матчи».','info');notify('Доступен прощальный матч','promo');}}
function endMatch(){if(!M||M.done)return;M.done=true;stopMatch();
var gk=S.pos==='GK',passAcc=M.passes?Math.round(M.passOk/M.passes*100):0,duelPct=M.duels?Math.round(M.duelOk/M.duels*100):0;
var rt=6+M.pg*1.3+M.pa*.9+M.bonus-M.err*.5-M.yell*.3-M.red*1.2+M.awayMod/10+M.fanMor/10;
rt+=M.our>M.opp?.6:M.our<M.opp?-.4:.1;if(gk)rt+=M.saves*.16+(M.opp===0?.9:0)-M.opp*.12;
rt+=(S.trust.coach-50)/160+(S.trust.mates-50)/200;if(S.pressure>70)rt-=(S.pressure-70)/60;
rt=cl(Math.round(rt*10)/10,1,10);
var mvp=rt>=8.2,win=M.our>M.opp;
var dRep=M.pg*.5+M.pa*.3+(mvp?1.5:0)+(M.derby&&win?3:0)-M.sim*2-M.red*3;
var before={rep:S.rep,coach:S.trust.coach,fans:S.trust.fans,media:S.trust.media,mates:S.trust.mates};
S.rep=cl(S.rep+dRep,0,100);
if(rt>7)S.trust.coach=cl(S.trust.coach+3,0,100);else if(rt<5)S.trust.coach=cl(S.trust.coach-3,0,100);
S.trust.coach=cl(S.trust.coach+(M.pg+M.pa),0,100);
if(M.home&&M.pg>0)S.trust.fans=cl(S.trust.fans+5,0,100);
S.trust.fans=cl(S.trust.fans+(win?2:-2),0,100);
S.trust.mates=cl(S.trust.mates+M.pa*2-(M.shots>4&&M.pa===0?2:0),0,100);
if(M.sim-M.simOk>0)S.trust.fans=cl(S.trust.fans-5,0,100);
if(M.kind==='nat'){S.nat.caps++;S.nat.g+=M.pg;S.rep=cl(S.rep+M.pg,0,100);}
else if(M.kind==='league'||M.kind==='supercup'){
S.sm.m++;S.sm.g+=M.pg;S.sm.a+=M.pa;S.sm.rt+=rt;
S.recent.push({g:M.pg,a:M.pa,rt:rt,mins:90,xg:M.xg});if(S.recent.length>10)S.recent.shift();
S.xgHist.push(M.xg);if(S.xgHist.length>6)S.xgHist.shift();
if(S.xgHist.length>=3){var l=S.xgHist.slice(-3);if(l[2]>l[1]&&l[1]>l[0]){S.trust.coach=cl(S.trust.coach+5,0,100);mail('Тренер: «Твой xG растёт три матча подряд». Доверие +5.','info');}}
if(rt<6){S.badRun++;if(S.badRun>=3&&!S.booing){S.booing=true;S.pressure=cl(S.pressure+15,0,100);S.morale=cl(S.morale-10,0,100);S.trust.fans=cl(S.trust.fans-10,0,100);mail('Фанаты начали бууить вас лично. Давление +15, мораль −10.','bad');}}
else{S.badRun=0;if(S.booing&&(M.pg+M.pa)>0){S.booing=false;mail('Бууинг прекратился — вы ответили на поле!','info');}}
checkPromo();
var t=M.euro?S.euro:S.tables.league;
if(t&&t.rows&&M.foe.id!==null&&M.foe.id!==undefined){
var me=null,op=null;t.rows.forEach(function(r){if(r.id===S.club)me=r;if(r.id===M.foe.id)op=r;});
if(me&&op){me.p++;op.p++;me.gf+=M.our;me.ga+=M.opp;op.gf+=M.opp;op.ga+=M.our;
if(win){me.w++;op.l++;me.pts+=3;}else if(M.our<M.opp){op.w++;me.l++;op.pts+=3;}else{me.d++;op.d++;me.pts++;op.pts++;}
t.rows.sort(function(x,y){return y.pts-x.pts||(y.gf-y.ga)-(x.gf-x.ga)||y.gf-x.gf;});}}
simRound();}
S.tot.m++;S.tot.g+=M.pg;S.tot.a+=M.pa;S.tot.best=Math.max(S.tot.best,rt);
S.form=cl(S.form-6,0,100);S.fatigue=cl(S.fatigue+14,0,100);S.morale=cl(S.morale+(rt>=7?5:-3),0,100);
S.pressure=cl(S.pressure+(rt<6?6:-3)+(S.trust.media<30?4:0),0,100);S.leisure=cl(S.leisure+2,0,6);
var pay=0;
if(M.kind==='nat'){pay=Math.round(wage()*.4);S.money+=pay;}
else if(M.kind==='league'){pay=wage();S.money+=pay;S.money-=Math.round(pay*agent().fee);}
else{pay=Math.round(wage()*.5);S.money+=pay;}
S.day+=7;if(S.injDays>0)S.injDays=Math.max(0,S.injDays-7);
if(M.kind==='supercup'){S.supercup={year:S.year,done:true};
if(win){S.morale=cl(S.morale+10,0,100);S.trophies.push({n:'Суперкубок '+S.year,i:'trophy',y:S.year});S.clubTrophies++;S.rep=cl(S.rep+8,0,100);
if(M.pg>0){S.trust.coach=cl(S.trust.coach+5,0,100);S.trust.fans=cl(S.trust.fans+5,0,100);}}
else S.morale=cl(S.morale-5,0,100);}
if(M.kind==='allstar'){S.hidden.popularity=cl(S.hidden.popularity+5,0,100);S.trust.fans=cl(S.trust.fans+10,0,100);
if(M.pg+M.pa>0)S.hidden.charisma=cl(S.hidden.charisma+5,0,20);
if(mvp&&S.items.indexOf('Звезда шоу')<0){S.items.push('Звезда шоу');S.hidden.charisma=cl(S.hidden.charisma+1,0,20);mail('MVP Матча звёзд! Предмет «Звезда шоу»: +1 харизма навсегда.','info');}
S.allstar={done:true,year:S.year};}
if(M.kind==='farewell'){S.farewell.done=true;S.rep=cl(S.rep+10,0,100);S.trust.fans=cl(S.trust.fans+20,0,100);
S.items.push('Легенда «'+club().n+'»');mail('Прощальный матч состоялся. Титул «Легенда клуба» и ветка «Посол клуба» открыты.','info');}
S.lastMatch={kind:M.kind,foe:M.foe.n,our:M.our,oppG:M.opp,pg:M.pg,pa:M.pa,rt:rt,xg:M.xg,passAcc:passAcc,
duelPct:duelPct,dist:M.dist,sprints:M.sprints,heat:M.heat.slice(),mvp:mvp,home:M.home,shots:M.shots,saves:M.saves};
diary(M.label+': '+M.foe.n+' '+M.our+':'+M.opp+'. '+(gk?'Сейвы '+M.saves:'Голы '+M.pg+', ассисты '+M.pa)+'. Оценка '+rt.toFixed(1)+'. Репутация '+(dRep>=0?'+':'')+dRep.toFixed(1)+'.','match');
if(M.kind==='league'){S.news=genNews();if(Math.random()<.75)offerPress(ri(2,3));
if(!S.event&&Math.random()<.18){var ev=pk(EVENTS);S.event={id:ev.id,src:'life'};mail('Событие: '+ev.t,'info');}
if(Math.random()<.3)genInterest();checkScout();checkFarewell();}
$('rTitle').innerHTML=svg(M.kind==='nat'?'globe':'flag','lg')+(M.kind==='nat'?'Матч сборной окончен':'Матч окончен');
$('rScore').textContent=M.our+' : '+M.opp;$('rRat').textContent=rt.toFixed(1);
$('rG').textContent=M.pg;$('rA').textContent=M.pa;$('rXg').textContent=M.xg.toFixed(2);
$('rComment').textContent=mvp?'MVP матча! Репутация +1.5.':rt>=7.2?'Отличная игра — тренер доволен.':rt>=6?'Рабочий матч, без провалов.':'Слабый день. Работай дальше.';
$('rPay').textContent='Выплата: +'+money(pay)+(M.kind==='league'?' · комиссия агента −'+money(Math.round(pay*agent().fee)):'');
var dl=[['Репутация',S.rep-before.rep],['Тренер',S.trust.coach-before.coach],['Фанаты',S.trust.fans-before.fans],['Журналисты',S.trust.media-before.media],['Раздевалка',S.trust.mates-before.mates]].filter(function(x){return Math.abs(x[1])>.05;});
$('rDelta').innerHTML=dl.length?'<div class="card"><div class="ct"><span class="ctl">'+svg('chart')+'Изменения</span></div>'+dl.map(function(x){return '<div class="row"><span class="l">'+x[0]+'</span><span class="v" style="color:'+(x[1]>0?'var(--grass)':'var(--red)')+'">'+(x[1]>0?'+':'')+x[1].toFixed(1)+'</span></div>';}).join('')+'</div>':'';
var ex='';
if(S.press.queue.length)ex+='<div class="alert" style="border-color:rgba(177,140,255,.45)"><div class="at" style="color:var(--violet)">'+svg('mic')+'Пресса ждёт</div>Вопросов: '+S.press.queue.length+'<div style="margin-top:7px"><button class="btn bv bs" data-act="go" data-arg="press">'+svg('right')+'Ответить</button></div></div>';
if(S.promo.pending)ex+='<div class="alert" style="border-color:rgba(37,224,122,.5)"><div class="at" style="color:var(--grass)">'+svg('chart')+'Тренер зовёт в основу</div>Ответ в хабе.</div>';
$('rExtra').innerHTML=ex;
SND.whistle();if(rt>=7.2){SND.up();confetti(18);}save();go('result');}
function cont(){if(!M){go('hub');return;}var k=M.kind;M=null;
if(k==='nat'||k==='allstar'||k==='farewell'){advanceMonth();if(started)go('hub');return;}
S.cal.slot++;if(k==='supercup'){go('hub');return;}
var m=month();if(S.cal.slot>=m.matches){if(S.cal.mi===10){seasonEnd();return;}advanceMonth();}
if(started)go('hub');}
function advanceMonth(){S.cal.mi++;S.cal.slot=0;S.day+=20;S.nat.callKey='';S.nat.called=false;S.press.monthKey='';S.leisure=cl(S.leisure+2,0,6);
if(S.cal.mi>=MONTHS.length){seasonEnd();return;}
var ag=agent();
if(ag.id==='scandal'&&Math.random()<.2)scandal('агент-скандалист устроил утечку');
if(S.girl&&S.girl.rel>70){S.trust.coach=cl(S.trust.coach+5,0,100);S.rep=cl(S.rep+2,0,100);}
else if(S.girl&&S.girl.rel<30){S.trust.coach=cl(S.trust.coach-5,0,100);S.rep=cl(S.rep-3,0,100);S.pressure=cl(S.pressure+10,0,100);}
if(S.family.mom<30||S.family.dad<30)S.morale=cl(S.morale-5,0,100);
if(S.negot&&Math.random()<.15+ag.leak)leak();
checkWindow();ensureNat();genInterest();save();}
function leak(){var tgt=S.negot?CLUBS[S.negot.id]:club();
S.trust.coach=cl(S.trust.coach-20,0,100);S.trust.fans=cl(S.trust.fans-15,0,100);S.trust.media=cl(S.trust.media-15,0,100);
S.news.unshift({ic:'spy',tx:'Инсайдер: «'+club().n+'» согласовал условия с «'+tgt.n+'»',d:S.day,y:S.year,leak:true});
mail('Утечка! Тренер узнал из прессы (−20), фанаты чувствуют предательство (−15).','bad');
S.pressure=cl(S.pressure+10,0,100);toast('Утечка в прессу!','err','spy');SND.bad();
if(S.trust.mates>80&&Math.random()<.6){S.money=Math.max(0,S.money-200000);S.trust.coach=cl(S.trust.coach+10,0,100);mail('Агент «купил молчание» инсайдера за 200 тыс ₽.','info');}
save();}
/* ---------- SEASON / AWARDS ---------- */
function seasonEnd(){var avg=S.sm.rt/Math.max(1,S.sm.m),c=club(),nt=[];
var pos=0;S.tables.league.rows.forEach(function(r,i){if(r.id===S.club)pos=i;});pos++;
if(pos===1){nt.push({n:'Чемпион: '+c.lg,i:'trophy',y:S.year});S.rep=cl(S.rep+8,0,100);}
if(Math.random()<.25){nt.push({n:'Кубок '+CN[c.c],i:'medal',y:S.year});S.rep=cl(S.rep+8,0,100);}
if(S.euro){var ep=0;S.euro.rows.forEach(function(r,i){if(r.id===S.club)ep=i;});ep++;
if(ep===1){nt.push({n:S.euro.name,i:'star',y:S.year});S.rep=cl(S.rep+(S.euroType==='ucl'?15:8),0,100);}}
nt.forEach(function(t){S.trophies.push(t);S.clubTrophies++;diary('ТРОФЕЙ: '+t.n+' ('+t.y+')!','trophy');});
S.clubSeasons++;if(S.goal==='legend')S.morale=cl(S.morale+6,0,100);
var pro=avg>=6.8&&!S.promo.done,lm;
if(pro){var i=LEVELS.indexOf(S.level);if(i>=0&&i<LEVELS.length-1){S.level=LEVELS[i+1];lm='Повышение: <b style="color:var(--grass)">'+S.level+'</b>';}else lm='Вы уже Легенда — держите планку.';}
else lm='Оценка '+avg.toFixed(1)+' — остаётесь в '+S.level+'.';
S.seasonSummary={avg:avg,pos:pos};
$('sTitle').innerHTML=svg(pro?'chart':'list','lg')+(pro?'Сезон завершён — рост!':'Сезон завершён');
$('sSummary').innerHTML='<div class="row"><span class="l">Место в лиге</span><span class="v" style="color:var(--gold)">'+pos+'</span></div>'+
'<div class="row"><span class="l">Средняя оценка</span><span class="v">'+avg.toFixed(1)+'</span></div>'+
'<div class="row"><span class="l">Голы / ассисты</span><span class="v">'+S.sm.g+' / '+S.sm.a+'</span></div>'+
'<div class="row"><span class="l">Репутация</span><span class="v" style="color:'+repCol(S.rep)+'">'+Math.round(S.rep)+'</span></div>'+
'<div class="row"><span class="l">Уровень</span><span class="v">'+lm+'</span></div>'+
'<div class="row"><span class="l">Сезонов в клубе</span><span class="v">'+S.clubSeasons+'</span></div>';
$('sTrophies').innerHTML=nt.length?'<div class="card"><div class="ct"><span class="ctl">'+svg('trophy')+'Трофеи сезона</span></div>'+nt.map(function(t){return '<span class="tro">'+svg(t.i)+esc(t.n)+'</span>';}).join('')+'</div>':'<div class="note">Сезон без трофеев — они впереди.</div>';
save();go('season');if(nt.length||pro){SND.up();confetti(46);}}
function startAwards(){var avg=S.seasonSummary?S.seasonSummary.avg:6;
var me={n:S.first+' '+S.last,c:S.country,cl:club().n,pts:points(),me:true,g:S.sm.g};
var all=rivals().map(function(r){return{n:r.n,c:r.c,cl:r.cl,pts:r.pts,g:ri(2,30)};});all.push(me);
all.sort(function(a,b){return b.pts-a.pts;});
var myPos=1;all.forEach(function(x,i){if(x.me)myPos=i+1;});
aw={step:0,idx:0,list:[
{id:'ballon',nm:'Золотой мяч',ico:'medal',n:50,top:10,rows:all.slice(0,50),win:myPos===1&&avg>=7.5},
{id:'boot',nm:'Золотая бутса',ico:'boot',n:20,top:5,rows:all.slice().sort(function(a,b){return b.g-a.g;}).slice(0,20),win:S.sm.g>=22},
{id:'boy',nm:'Golden Boy',ico:'boy',n:20,top:5,rows:all.filter(function(x){return x.me?S.age<=21:true;}).slice(0,20),win:S.age<=21&&avg>=7.3&&S.sm.g>=8},
{id:'puskas',nm:'Премия Пушкаша',ico:'target',n:10,top:5,rows:all.slice(0,10),win:S.tot.best>=8.8}]};
renderAwards();go('awards');}
function renderAwards(){if(!aw)return;
if(aw.step===0){$('awTitle').innerHTML=svg('list','lg')+'Итоги сезона';
$('awBody').innerHTML='<div class="note">Шаг 1 из 3: финальные таблицы лиги и еврокубков.</div>'+tableHTML(S.tables.league,true)+(S.euro?tableHTML(S.euro,false):'')+
'<button class="btn bgo" data-act="awNext">'+svg('right')+'Шорт-листы</button>';return;}
if(aw.step===1){var L=aw.list[aw.idx],shown=L.rows.slice(0,L.top);
$('awTitle').innerHTML=svg('book','lg')+'Шорт-листы';
$('awBody').innerHTML='<div class="note">Шаг 2 из 3: '+svg(L.ico)+' <b>'+L.nm+'</b> — '+L.n+' претендентов, на экране топ-'+L.top+'.</div>'+
shown.map(function(r,i){return '<div class="rk '+(r.me?'me':'')+'"><div class="p '+(i===0?'g1':i===1?'g2':i===2?'g3':'')+'">'+(i+1)+'</div><div class="inf"><div class="nm">'+(FLAGS[r.c]?flag(r.c,'sm'):'')+esc(r.n)+(r.me?' (ВЫ)':'')+'</div><div class="mt">'+esc(r.cl)+'</div></div><div class="pt">'+(L.id==='boot'?r.g+' гол':r.pts)+'</div></div>';}).join('')+
'<div style="font-size:10.5px;color:var(--mut);margin:8px 0">…и ещё '+Math.max(0,L.n-L.top)+' претендентов вне экрана.</div>'+
'<button class="btn bgo" data-act="awNext">'+svg('mic')+'Объявление</button>';return;}
var L2=aw.list[aw.idx],top3=L2.rows.slice(0,3);
var winner=L2.win?{n:S.first+' '+S.last,c:S.country,cl:club().n}:top3[0];
$('awTitle').innerHTML=svg('mic','lg')+'Объявление';
$('awBody').innerHTML='<div class="evcard"><div class="ei">'+svg(L2.ico,'xl')+'</div><div class="et">'+L2.nm+'</div><div class="ed">Ведущий: «Тройка призёров…»</div></div>'+
top3.map(function(r,i){return '<div class="awrow '+(r.me?'me':'')+'"><span class="ap">'+(3-i)+'</span>'+(FLAGS[r.c]?flag(r.c,'sm'):'')+'<div style="flex:1"><b>'+esc(r.n)+'</b><div style="font-size:10px;color:var(--mut)">'+esc(r.cl)+'</div></div></div>';}).join('')+
'<div class="awrow win" style="margin-top:10px"><span class="ap">'+svg('trophy')+'</span>'+(FLAGS[winner.c]?flag(winner.c,'sm'):'')+'<div style="flex:1"><b style="font-size:14px">'+esc(winner.n)+'</b><div style="font-size:10px;color:var(--mut)">'+esc(winner.cl)+' · ПОБЕДИТЕЛЬ</div></div></div>'+
(L2.win?'<div class="note gnote" style="margin-top:9px">Вы получили награду! Перманентный бафф: +3% к зарплате и +5 репутации.</div>':'<div class="note" style="margin-top:9px">В этот раз награда ушла другому. Продолжайте работать — в следующем сезоне шансы выше.</div>')+
'<button class="btn '+(aw.idx<aw.list.length-1?'bgo':'bg')+'" data-act="awNext">'+svg('right')+(aw.idx<aw.list.length-1?'Следующая награда':'Завершить сезон')+'</button>';}
function awNext(){if(!aw)return;
if(aw.step===0){aw.step=1;aw.idx=0;renderAwards();return;}
if(aw.step===1){aw.step=2;renderAwards();SND.press();return;}
var L=aw.list[aw.idx];
if(L.win){S.awards.push({n:L.nm,y:S.year,ico:L.ico});S.rep=cl(S.rep+5,0,100);S.hidden.popularity=cl(S.hidden.popularity+8,0,100);
diary('Получил награду: '+L.nm+' '+S.year+'!','trophy');mail('Награда «'+L.nm+'» в инвентаре. +5 репутации, +3% к зарплате.','info');SND.award();confetti(60);}
if(aw.idx<aw.list.length-1){aw.idx++;aw.step=1;renderAwards();return;}
finishSeason();}
function finishSeason(){S.age++;S.year++;S.season++;S.day+=30;S.kidYear=0;S.leisure=cl(S.leisure+3,0,6);
S.cal={mi:0,slot:0};S.press.monthKey='';S.nat.callKey='';S.nat.called=false;S.supercup.done=false;S.allstar.done=false;
S.form=cl(S.form+22,0,100);S.fatigue=0;S.morale=cl(S.morale+8,0,100);S.pressure=cl(S.pressure-15,0,100);
rivals().forEach(function(r){r.pts=Math.round(r.pts*rnd(.97,1.04));});
S.sm={m:0,g:0,a:0,rt:0};S.recent=[];S.xgHist=[];S.news=genNews();S.offers=[];S.promo.pending=false;S.badRun=0;S.booing=false;
buildTables();checkWindow();aw=null;
if(S.age>=36){retire();return;}
save();go('hub');toast('Новый сезон начался!','info','cal');}
function retire(){var lg=S.farewell.done,prof=S.study.law+S.study.mgmt+S.study.med>=5;
$('retBody').innerHTML='<div class="card" style="text-align:center"><div style="display:flex;justify-content:center;color:var(--gold)">'+svg(lg?'crown':'medal','xl')+'</div>'+
'<div style="font-family:var(--disp);font-weight:900;font-size:15px;margin:8px 0">'+esc(S.first)+' '+esc(S.last)+' · '+S.age+' лет</div>'+
'<div class="row"><span class="l">Матчей</span><span class="v">'+S.tot.m+'</span></div>'+
'<div class="row"><span class="l">Голов / ассистов</span><span class="v">'+S.tot.g+' / '+S.tot.a+'</span></div>'+
'<div class="row"><span class="l">Репутация</span><span class="v" style="color:'+repCol(S.rep)+'">'+Math.round(S.rep)+'</span></div>'+
'<div class="row"><span class="l">Трофеев / наград</span><span class="v">'+S.trophies.length+' / '+S.awards.length+'</span></div>'+
'<div class="row"><span class="l">Состояние</span><span class="v">'+money(S.money)+'</span></div></div>'+
(prof?'<div class="card"><div class="ct"><span class="ctl">'+svg('book')+'Вторая профессия</span></div><div class="note">Уровень учёбы ≥5 — выберите путь после карьеры.</div>'+
'<button class="btn bg" data-act="after" data-arg="coach">'+svg('whistle')+'Тренер</button>'+
'<button class="btn bb" data-act="after" data-arg="director">'+svg('case')+'Спортивный директор</button>'+
'<button class="btn bv" data-act="after" data-arg="tv">'+svg('tv')+'Телеэксперт</button>'+
(lg?'<button class="btn bgo" data-act="after" data-arg="ambassador">'+svg('crown')+'Посол клуба</button>':'')+'</div>':'<div class="note">Учёба ниже 5 уровня — вторая профессия недоступна.</div>')+
'<button class="btn bgh" data-act="reset">'+svg('trash')+'Новая история</button>';
diary('Повесил бутсы на гвоздь. Карьера завершена.');save();go('retire');SND.up();confetti(60);}
/* ---------- TRANSFERS ---------- */
function makeOffers(){var ag=agent(),target=cl(52+ovr()*.45+S.rep*.3,50,94);
var pool=CLUBS.filter(function(c){return c.id!==S.club;}),o=[],used={};
var count=Math.max(1,Math.round(3*ag.speed*(S.transferReq?1.4:1)));
for(var i=0;i<count;i++){var best=null,bw=-1;
for(var j=0;j<26;j++){var c=pk(pool);if(used[c.id])continue;
var w=(1/(1+Math.abs(c.st-target)/9))*rnd(.6,1.4);if(S.wishlist.indexOf(c.id)>=0)w*=2.5;if(w>bw){bw=w;best=c;}}
if(!best)break;used[best.id]=1;
var wg=Math.round(best.st*best.st*(WF[S.level]||1)*rnd(1.05,1.5)*ag.wage);
o.push({id:best.id,w:wg,bonus:Math.round(wg*rnd(2,5)*(S.goal==='world'?1.2:1)),years:ri(2,4)});}
S.offers=o;save();}
function genInterest(){if(S.rep<30)return;var ch=(S.rep/100)*(S.trust.media/100)*.8,ag=agent();
if(Math.random()<ch*ag.speed){var c=pk(CLUBS.filter(function(x){return x.st>=84&&x.id!==S.club;}));
if(!S.interest.some(function(i){return i.id===c.id;})){var lvl=Math.round(cl((S.rep+c.st-140)/60,.2,1)*100);
S.interest.push({id:c.id,lvl:lvl,d:S.day});mail('«'+c.n+'» проявляет интерес к вам (уровень '+lvl+'%). Предложение возможно в ближайшее окно.','interest');}}
if(ag.id==='top'&&Math.random()<.3){var t=pk(CLUBS.filter(function(x){return x.st>=88&&x.id!==S.club;}));
mail('Агент: «'+t.n+'» готов обсуждать переход.','interest');
if(!S.offers.some(function(o){return o.id===t.id;}))S.offers.push({id:t.id,w:Math.round(t.st*t.st*(WF[S.level]||1)*1.3),bonus:Math.round(t.st*t.st*4),years:4});}
save();}
function rTr(){if(!S.offers.length)makeOffers();var c=club(),w=window_(),ag=agent();
var rec=S.recent.slice(-5),avgMin=90;
if(rec.length){var s=0;rec.forEach(function(r){s+=nf(r.mins);});avgMin=Math.round(s/rec.length);}
var h='<div class="winbar '+(w.open?'open':'closed')+'"><span class="wi">'+svg(w.open?'window':'lock')+'</span><div><b>'+w.name+'</b><br>'+w.period+'</div></div>'+
'<div class="card"><div class="ct"><span class="ctl">'+svg('case')+'Контракт и FFP</span></div>'+
'<div class="row"><span class="l">Клуб</span><span class="v">'+flag(c.c,'sm')+' '+esc(c.n)+'</span></div>'+
'<div class="row"><span class="l">Зарплата / матч</span><span class="v" style="color:var(--gold)">'+money(wage())+'</span></div>'+
'<div class="row"><span class="l">Доход клуба</span><span class="v">'+money(c.income)+'</span></div>'+
'<div class="row"><span class="l">Лимит SCR ('+(S.euro?'70':'85')+'%)</span><span class="v">'+money(ffpLimit(c))+'</span></div>'+
'<div class="row"><span class="l">Агент</span><span class="v">'+ag.nm+' ('+Math.round(ag.fee*100)+'%)</span></div>'+
'<div class="row"><span class="l">Средние минуты (5 матчей)</span><span class="v" style="color:'+(avgMin<45?'var(--red)':'var(--grass)')+'">'+avgMin+"'</span></div>"+
(avgMin<45?'<div class="note gnote" style="margin-top:8px">Вы играете меньше 45 минут в среднем. Можно попросить трансфер или аренду.</div><div class="r2"><button class="btn br bs" data-act="reqTransfer">'+svg('right')+'Трансфер</button><button class="btn bgo bs" data-act="reqLoan">'+svg('bolt')+'Аренда</button></div>':'')+'</div>';
if(S.interest.length)h+='<div class="card"><div class="ct"><span class="ctl">'+svg('eye')+'Интерес клубов</span></div>'+S.interest.slice(0,5).map(function(i){var ic=CLUBS[i.id];return '<div class="row"><span class="l">'+flag(ic.c,'sm')+' '+esc(ic.n)+'</span><span class="v" style="color:var(--violet)">'+i.lvl+'%</span></div>';}).join('')+'</div>';
h+='<div class="card"><div class="ct"><span class="ctl">'+svg('star')+'Список желаний</span></div><div class="fg"><select id="wishSel">'+
CLUBS.filter(function(x){return x.id!==S.club;}).sort(function(a,b){return b.st-a.st;}).slice(0,60).map(function(x){return '<option value="'+x.id+'">'+esc(x.n)+' · '+x.lg+' · '+x.st+'</option>';}).join('')+'</select></div>'+
'<button class="btn bgo bs" style="width:100%" data-act="wishAdd">'+svg('plus')+'Добавить в список</button>'+
(S.wishlist.length?'<div style="margin-top:8px">'+S.wishlist.map(function(id){return '<span class="chip cgo" style="margin:2px">'+esc(CLUBS[id].n)+' <span data-act="wishDel" data-arg="'+id+'" style="cursor:pointer">'+svg('x')+'</span></span>';}).join('')+'</div>':'<div style="font-size:10.5px;color:var(--mut);margin-top:6px">Клубы из списка чаще делают предложения.</div>')+'</div>';
h+='<div class="ct" style="margin:12px 0 7px"><span class="ctl">'+svg('mail')+'Предложения</span>'+(w.open?'':'<span class="chip cr">окно закрыто</span>')+'</div>';
h+=S.offers.map(function(o,i){var oc=CLUBS[o.id],ok=ffpOK(oc,o.w);
return '<div class="item">'+crest(oc,'sm')+'<div class="inf"><div class="nm">'+flag(oc.c,'sm')+esc(oc.n)+'</div><div class="ds">'+oc.lg+' · сила '+oc.st+' · '+o.years+' г.</div><div class="ds" style="color:var(--gold)">'+money(o.w)+'/матч · бонус '+money(o.bonus)+'</div>'+(ok?'':'<div class="ds" style="color:var(--red)">Не проходит по SCR</div>')+'</div>'+
(w.open?(ok?'<button class="btn bg bs" data-act="trAcc" data-arg="'+i+'">'+svg('check')+'Перейти</button>':'<button class="btn bd bs" data-act="trNeg" data-arg="'+i+'">'+svg('hand')+'Торг</button>'):'<button class="btn bd bs" data-act="preSet" data-arg="'+i+'">'+svg('hand')+'Согласовать</button>')+'</div>';}).join('');
h+='<button class="btn bd" data-act="trRef">'+svg('bolt')+'Обновить (1 день)</button>';
$('trBody').innerHTML=h;}
function doTransfer(id,w,bonus){var oc=CLUBS[id];
if(!ffpOK(oc,w)){toast('Клуб не может предложить такие условия из-за ограничений УЕФА','err','bank');SND.bad();return false;}
if(S.goal==='legend'&&S.clubSeasons>0&&!confirm('Путь легенды «'+club().n+'»: трансфер обнулит '+S.clubSeasons+' сезонов. Уйти?'))return false;
var rival=oc.c===club().c&&oc.ci===club().ci;
S.club=id;S.clubSeasons=0;S.clubTrophies=0;S.money+=bonus;S.jersey.c1=oc.c1;S.jersey.c2=oc.c2;
S.offers=[];S.preDeal=null;S.negot=null;
S.trust.coach=cl(S.trust.coach-5,0,100);S.trust.fans=cl(S.trust.fans-(rival?40:8),0,100);
if(rival)scandal('переход в клуб-враг');
buildTables();diary('Трансфер в «'+oc.n+'». Бонус '+money(bonus)+'.','transfer');mail('Трансфер оформлен: «'+oc.n+'».','win');
SND.cash();SND.up();confetti(24);toast('Добро пожаловать в «'+oc.n+'»!','info','plane');save();return true;}
/* ---------- RELATIONS ---------- */
function rRel(){[['girl','tabGirl'],['friend','tabFriend'],['family','tabFamily']].forEach(function(x){
var b=$(x[1]);if(b)b.className='btn '+(S.relTab===x[0]?'bg':'bd')+' bs';});
var h='<div class="card"><div class="ct"><span class="ctl">'+svg('target')+'Очки досуга</span><span class="chip '+(S.leisure>0?'cg':'cr')+'">'+S.leisure+'</span></div><div style="font-size:10.5px;color:var(--mut)">Действия тратят 1 очко. Восстанавливаются после матчей и сборов.</div></div>';
if(S.relTab==='girl'){
if(!S.girl)h+='<div class="card"><div class="ct"><span class="ctl">'+svg('heart')+'Ты пока один</span></div><button class="btn bp bs" style="width:100%" data-act="app" data-arg="tinder">'+svg('phone')+'Открыть Tinder</button></div>';
else{var g=S.girl,stage=g.rel>=80?'Предложение':g.rel>=50?'Серьёзные':g.rel>=20?'Встречания':'Знакомство';
var need=g.rel<20?'Внимание':g.rel<50?'Романтика':g.rel<80?'Поддержка':'Кольцо и свадьба';
h+='<div class="card"><div class="ct"><span class="ctl">'+svg(g.ico||'heart')+esc(g.name)+', '+g.age+'</span><span class="chip cgo">'+stage+'</span></div>'+
'<div style="font-size:11px;color:var(--gold);margin-bottom:6px">'+esc(g.type)+' · '+esc(g.bonus)+'</div>'+
'<div class="bar"><i style="width:'+g.rel+'%;background:var(--pink)"></i></div>'+
'<div class="row" style="margin-top:5px"><span class="l">Отношения</span><span class="v">'+Math.round(g.rel)+'/100</span></div>'+
'<div class="row"><span class="l">Потребность</span><span class="v" style="color:var(--cyan)">'+need+'</span></div>'+
(g.rel<30?'<div class="warn" style="margin-top:7px">'+svg('warn')+'<span>Отношения ниже 30: риск скандала и разрыва, давление +10.</span></div>':'')+'</div>'+
'<div class="ct" style="margin:10px 0 6px"><span class="ctl">'+svg('heart')+'Свидания</span></div><div class="dgrid">'+
DATES.map(function(d){var lock=S.age<d.age||S.money<d.cost||S.leisure<=0;
return '<button class="dcard" data-act="date" data-arg="'+d.id+'"'+(lock?' disabled':'')+'><div class="di">'+svg(d.ic,'lg')+'</div><div class="dn">'+d.nm+'</div><div class="dp">'+(d.cost?money(d.cost):'0 ₽')+' · +'+d.rel+'</div>'+(S.age<d.age?'<div class="dd" style="color:var(--red)">с '+d.age+' лет</div>':'')+'</button>';}).join('')+'</div>'+
'<div class="r2" style="margin-top:9px"><button class="btn bd bs" data-act="girlCall"'+(S.leisure<=0?' disabled':'')+'>'+svg('phone')+'Позвонить</button><button class="btn bgo bs" data-act="buyRing"'+(S.ring||S.money<300000?' disabled':'')+'>'+svg('ring')+'Кольцо 300к</button></div>'+
(S.age>=18&&S.ring&&g.rel>=80&&!g.married?'<button class="btn bp" style="margin-top:8px" data-act="wedding">'+svg('ring')+'Свадьба (1 млн ₽)</button>':'')+
(g.married&&S.kids.length<5&&S.kidYear===0&&g.rel>=85?'<button class="btn bg" style="margin-top:8px" data-act="kid">'+svg('baby')+'Планировать ребёнка</button>':'')+
'<button class="btn bgh" style="margin-top:8px" data-act="breakup">'+svg('x')+'Расстаться</button>';}
}else if(S.relTab==='friend'){
if(!S.friends.length)h+='<div class="card"><div class="ct"><span class="ctl">'+svg('users')+'Нет друзей</span></div><div style="font-size:11px;color:var(--mut);margin-bottom:8px">Друзья появляются через командные ужины.</div><button class="btn bg bs" style="width:100%" data-act="makeFriend"'+(S.leisure<=0?' disabled':'')+'>'+svg('food')+'Командный ужин (1 досуг)</button></div>';
else h+=S.friends.map(function(f,i){return '<div class="card"><div class="ct"><span class="ctl">'+svg('users')+esc(f.name)+'</span><span class="chip '+(f.type==='Завистник'?'cr':'cg')+'">'+f.type+'</span></div>'+
'<div class="bar"><i style="width:'+f.rel+'%;background:'+(f.type==='Завистник'?'var(--amber)':'var(--blue)')+'"></i></div>'+
'<div class="row" style="margin-top:5px"><span class="l">Дружба</span><span class="v">'+Math.round(f.rel)+'/100</span></div>'+
'<div class="row"><span class="l">Бонус</span><span class="v" style="font-size:10.5px">'+(f.type==='Завистник'?'Сливает прессе':'Поддержка +5 морали')+'</span></div>'+
'<div class="r3" style="margin-top:8px"><button class="btn bd bs" data-act="frAct" data-arg="'+i+'|game"'+(S.leisure<=0?' disabled':'')+'>'+svg('game')+'Приставка</button><button class="btn bd bs" data-act="frAct" data-arg="'+i+'|box"'+(S.leisure<=0?' disabled':'')+'>'+svg('shield')+'Бокс</button><button class="btn bd bs" data-act="frAct" data-arg="'+i+'|help"'+(S.leisure<=0?' disabled':'')+'>'+svg('hand')+'Помочь</button></div></div>';}).join('')+
'<button class="btn bg bs" style="width:100%" data-act="makeFriend"'+(S.leisure<=0?' disabled':'')+'>'+svg('plus')+'Новый друг (1 досуг)</button>';
}else{
h+='<div class="card"><div class="ct"><span class="ctl">'+svg('home')+'Родители</span></div>'+
[['mom','Мама'],['dad','Папа'],['sib','Брат/сестра']].map(function(x){return '<div class="rel"><span class="rl">'+svg('users')+x[1]+'</span><div class="bar"><i style="width:'+S.family[x[0]]+'%;background:'+repCol(S.family[x[0]])+'"></i></div><span class="rv">'+Math.round(S.family[x[0]])+'</span></div>';}).join('')+
'<div class="r2" style="margin-top:8px"><button class="btn bd bs" data-act="famAct" data-arg="call"'+(S.leisure<=0?' disabled':'')+'>'+svg('phone')+'Позвонить</button><button class="btn bd bs" data-act="famAct" data-arg="visit"'+(S.leisure<=0?' disabled':'')+'>'+svg('home')+'Приехать</button></div>'+
(S.family.mom>80?'<div class="note" style="margin-top:8px">Родители приходят на матч: +5 морали.</div>':'')+
(S.family.sib>70?'<div class="note gnote" style="margin-top:8px">Брат/сестра может стать агентом: +10% к зарплате.</div><button class="btn bgo bs" style="width:100%" data-act="sibAgent">'+svg('hand')+'Сделать агентом</button>':'')+'</div>'+
'<div class="card"><div class="ct"><span class="ctl">'+svg('baby')+'Дети ('+S.kids.length+'/5)</span></div>'+
(S.kids.length?S.kids.map(function(k,i){return '<div class="row"><span class="l">'+svg('baby')+esc(k.n)+'</span><span class="v">'+(S.year-k.y)+' лет</span></div><div class="r2" style="margin:5px 0 8px"><button class="btn bd bs" data-act="kidAct" data-arg="'+i+'|park"'+(S.leisure<=0?' disabled':'')+'>'+svg('run')+'В парк</button><button class="btn bd bs" data-act="kidAct" data-arg="'+i+'|home"'+(S.leisure<=0?' disabled':'')+'>'+svg('book')+'Уроки</button></div>';}).join(''):'<div style="font-size:11px;color:var(--mut)">Пока нет. Семья — с 18 лет после свадьбы.</div>')+
(S.kids.length?'<div class="note">«Счастливый отец»: +5 морали, +5 лояльности клубу.</div>':'')+'</div>';}
$('relBody').innerHTML=h;}
function makeFriend(){if(S.leisure<=0){toast('Нет очков досуга','warn','target');return;}
S.leisure--;S.day++;var toxic=Math.random()<.22,f={name:pk(FRIEND_NAMES),rel:45,type:toxic?'Завистник':'Верный'};
S.friends.push(f);S.trust.mates=cl(S.trust.mates+5,0,100);diary('Новый друг: '+f.name+' ('+f.type+').');
SND.save();toast('Новый друг: '+f.name,'info','users');save();rRel();}
function frAct(arg){var p=arg.split('|'),f=S.friends[+p[0]];if(!f||S.leisure<=0)return;
S.leisure--;S.day++;f.rel=cl(f.rel+(p[1]==='help'?9:6),0,100);S.morale=cl(S.morale+5,0,100);
if(f.type!=='Завистник')S.hidden.composure=cl(S.hidden.composure+1,0,20);
else if(Math.random()<.3){S.pressure=cl(S.pressure+5,0,100);mail(f.name+' слил детали вашей встречи прессе. Давление +5.','bad');}
SND.save();toast('Дружба и мораль выросли','info','users');save();rRel();}
function famAct(k){if(S.leisure<=0)return;S.leisure--;S.day++;var g=k==='visit'?12:6;
S.family.mom=cl(S.family.mom+g,0,100);S.family.dad=cl(S.family.dad+g,0,100);S.family.sib=cl(S.family.sib+g*.6,0,100);
S.morale=cl(S.morale+(k==='visit'?8:4),0,100);S.pressure=cl(S.pressure-5,0,100);
SND.save();toast('Семья довольна','info','home');save();rRel();}
function kidAct(arg){var p=arg.split('|'),kd=S.kids[+p[0]];if(!kd||S.leisure<=0)return;
S.leisure--;S.day++;S.morale=cl(S.morale+8,0,100);S.trust.coach=cl(S.trust.coach+2,0,100);
if(S.items.indexOf('Счастливый отец')<0)S.items.push('Счастливый отец');
diary('Провёл время с '+kd.n+'.');SND.save();toast('Мораль выросла','info','baby');save();rRel();}
/* ---------- APPS ---------- */
function openApp(id){go('app');
if(id==='tinder'){$('appTitle').innerHTML=svg('heart','lg')+'Tinder';
if(S.age<18){$('appBody').innerHTML='<div class="warn">'+svg('lock')+'<span>Tinder доступен с 18 лет.</span></div>';return;}
if(!swipePool.length){swipePool=[];for(var i=0;i<6;i++){var g=pk(GIRLS);swipePool.push({name:g[0],type:g[1],ico:g[2],bonus:g[3],age:ri(19,29),prof:pk(GPROF),rel:0});}swipeIdx=0;}
renderSwipe();return;}
if(id==='x'){$('appTitle').innerHTML=svg('mic','lg')+'Twitter/X';
$('appBody').innerHTML='<div class="card"><div class="ct"><span class="ctl">'+svg('chart')+'Аккаунт</span></div><div class="row"><span class="l">Подписчики</span><span class="v" style="color:var(--gold)">'+(S.tw.posts*1240+800).toLocaleString('ru')+'</span></div><div class="row"><span class="l">Постов</span><span class="v">'+S.tw.posts+'</span></div></div>'+
'<button class="btn bd" data-act="xAct" data-arg="like">'+svg('heart')+'Лайкнуть пост (риск)</button>'+
'<button class="btn bd" data-act="xAct" data-arg="train">'+svg('dumb')+'Пост с тренировки (+3)</button>'+
'<button class="btn bd" data-act="xAct" data-arg="hater">'+svg('warn')+'Ответить хейтеру</button>'+
'<button class="btn bg" data-act="xAct" data-arg="win">'+svg('trophy')+'Пост после победы</button>'+
'<button class="btn bgh" data-act="xAct" data-arg="loss">'+svg('sad')+'Пост после поражения</button>'+
'<div class="note">70% лайков проходят незаметно, 20% — фанаты заметили критику тренера (−15), 10% — восторг фаната (+5).</div>';return;}
if(id==='tt'){$('appTitle').innerHTML=svg('music','lg')+'TikTok';
$('appBody').innerHTML='<div class="card"><div class="row"><span class="l">Подписчики</span><span class="v" style="color:var(--gold)">'+S.tt.f.toLocaleString('ru')+'</span></div><div class="row"><span class="l">Публикаций</span><span class="v">'+S.tt.posts+'</span></div><div class="row"><span class="l">Популярность</span><span class="v">'+Math.round(S.hidden.popularity)+'</span></div></div>'+
'<button class="btn bd" data-act="ttPost" data-arg="post">'+svg('book')+'Пост (+100–600)</button>'+
'<button class="btn bgo" data-act="ttPost" data-arg="reels">'+svg('bolt')+'Рилс (×10 вирусность)</button>';return;}
if(id==='cyber'){$('appTitle').innerHTML=svg('game','lg')+'Киберфутбол';startCyber();return;}
$('appTitle').innerHTML=svg('phone','lg')+'WhatsApp';
var cs=['Мама'].concat(S.friends.map(function(f){return f.name;}));
$('appBody').innerHTML='<div class="card"><div class="ct"><span class="ctl">'+svg('mail')+'Чаты</span></div>'+cs.map(function(c){
return '<div class="item" style="cursor:pointer" data-act="chat" data-arg="'+esc(c)+'"><div class="inf"><div class="nm">'+svg('users')+esc(c)+'</div><div class="ds">открыть диалог</div></div>'+svg('right')+'</div>';}).join('')+'</div>';}
function renderSwipe(){if(swipeIdx>=swipePool.length){$('appBody').innerHTML='<div class="note">Профили закончились. Обновите список.</div><button class="btn bd" data-act="swipeReset">'+svg('bolt')+'Обновить</button>';return;}
var g=swipePool[swipeIdx];
$('appBody').innerHTML='<div class="swipe"><div class="swipecard" id="swCard"><div class="av">'+svg(g.ico)+'</div>'+
'<div class="sn">'+esc(g.name)+', '+g.age+'</div><div class="sp">'+esc(g.type)+' · '+esc(g.prof)+'</div><div class="sd">'+esc(g.bonus)+'</div></div></div>'+
'<div class="r2"><button class="btn br" data-act="swipe" data-arg="left">'+svg('left')+'Пропустить</button><button class="btn bp" data-act="swipe" data-arg="right">'+svg('heart')+'Мэтч</button></div>'+
'<div class="note">Шанс мэтча зависит от харизмы ('+Math.round(S.hidden.charisma)+') и популярности ('+Math.round(S.hidden.popularity)+').</div>';}
function doSwipe(dir){var g=swipePool[swipeIdx];if(!g)return;var card=$('swCard');
if(card){card.style.transform='translateX('+(dir==='right'?400:-400)+'px) rotate('+(dir==='right'?18:-18)+'deg)';card.style.opacity='0';}
SND.click();
setTimeout(function(){if(dir==='right'){var ch=cl(.35+S.hidden.charisma*.04+S.hidden.popularity*.004,.15,.9);
if(Math.random()<ch){if(S.girl){if(Math.random()<.5){scandal('измена в Tinder');S.girl.rel=cl(S.girl.rel-40,0,100);S.trust.fans=cl(S.trust.fans-15,0,100);toast('Измена! Отношения рухнули','err','warn');}else toast('Мэтч, но вы уже в отношениях','warn','info');}
else{S.girl={name:g.name,type:g.type,ico:g.ico,bonus:g.bonus,age:g.age,prof:g.prof,rel:22,married:false};
diary('Мэтч в Tinder: '+g.name+' ('+g.type+').');mail('Мэтч: '+g.name+'. Свидания доступны в «Отношения».','info');SND.up();confetti(20);toast('Мэтч с '+g.name+'!','info','heart');}}
else toast('Не мэтч','warn','x');}
swipeIdx++;save();if($('s-app').classList.contains('on'))renderSwipe();},320);}
function xAct(k){S.tw.posts++;S.day++;
if(k==='like'){var r=Math.random();
if(r<.7)toast('Лайк прошёл незаметно','info','check');
else if(r<.9){S.trust.coach=cl(S.trust.coach-15,0,100);S.pressure=cl(S.pressure+8,0,100);toast('Фанаты заметили лайк критики тренера! −15','err','warn');mail('Вы лайкнули критику тренера. Доверие −15.','bad');SND.bad();}
else{S.trust.fans=cl(S.trust.fans+5,0,100);toast('Фанат в восторге! +5','info','heart');}}
else if(k==='train'){S.hidden.popularity=cl(S.hidden.popularity+3,0,100);
if(S.badRun>0){S.pressure=cl(S.pressure+5,0,100);toast('«Лучше бы играл» — давление +5','warn','warn');}else toast('+3 популярности','info','chart');}
else if(k==='hater'){S.pressure=cl(S.pressure+10,0,100);
if(Math.random()<.3){S.trust.fans=cl(S.trust.fans+10,0,100);toast('Фанаты поддержали! +10','info','scarf');}else toast('Давление +10','warn','warn');}
else if(k==='win'){S.hidden.popularity=cl(S.hidden.popularity+5,0,100);S.trust.fans=cl(S.trust.fans+3,0,100);toast('+5 популярности, +3 фанатов','info','trophy');}
else{S.pressure=cl(S.pressure+10,0,100);S.trust.media=cl(S.trust.media-5,0,100);toast('«Празднует при поражении» — давление +10','err','warn');}
SND.click();save();openApp('x');}
function ttPost(k){var viral=k==='reels'&&Math.random()<.18,g=Math.floor(rnd(100,600)*(k==='reels'?10:1)*(viral?4:1));
S.tt.f+=g;S.tt.posts++;S.hidden.popularity=cl(S.hidden.popularity+g/220,0,100);SND.cash();
toast((viral?'ВИРУС! +':'+')+g.toLocaleString('ru'),'info','bolt');if(viral)confetti(22);save();openApp('tt');}
function openChat(n){if(!S.chat[n])S.chat[n]=[{me:false,tx:n==='Мама'?'Сынок, ты покушал? Не забывай про сон.':'Йо! Видел твой матч — красавчик!'}];drawChat(n);}
function drawChat(n){var l=S.chat[n];
$('appBody').innerHTML='<div class="card"><div class="ct"><span class="ctl">'+svg('phone')+esc(n)+'</span></div><div class="chat" id="chatBox">'+
l.map(function(m){return '<div class="msg '+(m.me?'me':'them')+'">'+(m.me?'':'<div class="who">'+esc(n)+'</div>')+esc(m.tx)+'</div>';}).join('')+'</div>'+
'<div class="fg" style="margin-bottom:7px"><input id="chatInp" placeholder="Сообщение…" maxlength="80"></div>'+
'<button class="btn bg bs" style="width:100%" data-act="send" data-arg="'+esc(n)+'">'+svg('right')+'Отправить</button></div>';
var b=$('chatBox');b.scrollTop=b.scrollHeight;
$('chatInp').addEventListener('keydown',function(e){if(e.key==='Enter')sendMsg(n);});}
function sendMsg(n){var i=$('chatInp'),tx=(i.value||'').trim();if(!tx)return;S.chat[n].push({me:true,tx:tx});
setTimeout(function(){S.chat[n].push({me:false,tx:n==='Мама'?pk(['Горжусь тобой!','Оденься теплее!','Главное — здоровье.']):pk(['Ахаха, жги!','Го в киберфутбол','Ты машина!'])});
S.morale=cl(S.morale+2,0,100);SND.click();save();if($('chatBox'))drawChat(n);},600);
drawChat(n);SND.click();save();}
function stopCyber(){if(cyRAF){cancelAnimationFrame(cyRAF);cyRAF=null;}cyRun=false;}
function startCyber(){var key=S.season+'-'+S.cal.mi,played=S.cyber.monthKey===key;
$('appBody').innerHTML='<div class="card"><div class="ct"><span class="ctl">'+svg('game')+'Турнир EA FC · '+month().n+'</span></div>'+
'<div class="row"><span class="l">Побед всего</span><span class="v" style="color:var(--gold)">'+S.cyber.wins+'</span></div>'+
'<div style="font-size:11px;color:var(--mut);margin-top:6px;line-height:1.5">Остановите курсор в зелёной зоне — точный удар в финале. Победа: +3 популярности, +1 реакции, +5 доверия прессы.</div></div>'+
'<div class="cyber"><div class="cyberbar"><div class="cyberzone" id="czZone"></div><div class="cybercur" id="czCur"></div></div>'+
'<button class="btn '+(played?'bd':'bv')+'" id="czBtn" data-act="cyberHit"'+(played?' disabled':'')+'>'+svg(played?'check':'bolt')+(played?'В этом месяце уже сыграно':'УДАР!')+'</button></div><div id="czRes"></div>';
var zw=S.diff==='hard'?18:S.diff==='easy'?32:24,zl=ri(18,58);
$('czZone').style.left=zl+'%';$('czZone').style.width=zw+'%';
S._cz={zl:zl,zw:zw};cyPos=0;cyDir=1;cyRun=!played;
if(cyRun){var loop=function(){if(!cyRun)return;cyPos+=cyDir*(S.diff==='hard'?2.2:1.5);
if(cyPos>=98){cyPos=98;cyDir=-1;}if(cyPos<=0){cyPos=0;cyDir=1;}
var el=$('czCur');if(el)el.style.left=cyPos+'%';cyRAF=requestAnimationFrame(loop);};cyRAF=requestAnimationFrame(loop);}}
function cyberHit(){if(!cyRun)return;cyRun=false;stopCyber();S.cyber.monthKey=S.season+'-'+S.cal.mi;S.day++;
var z=S._cz,hit=cyPos>=z.zl&&cyPos<=z.zl+z.zw;
if(hit){S.cyber.wins++;S.hidden.popularity=cl(S.hidden.popularity+3,0,100);S.hidden.reaction=cl(S.hidden.reaction+1,0,20);S.trust.media=cl(S.trust.media+5,0,100);
S.news.unshift({ic:'game',tx:'«Он лучший и в реальности, и в виртуале»: '+S.first+' '+S.last+' выиграл кибертурнир',d:S.day,y:S.year});
$('czRes').innerHTML='<div class="note gnote">ПОБЕДА! +3 популярности, +1 реакции, +5 прессы.</div>';SND.up();confetti(26);diary('Выиграл кибертурнир по EA FC.');}
else{S.morale=cl(S.morale-1,0,100);S.hidden.composure=cl(S.hidden.composure+1,0,20);
$('czRes').innerHTML='<div class="note">Поражение: −1 мораль, но +1 хладнокровие. Вы не сдались.</div>';SND.bad();}
var b=$('czBtn');if(b){b.disabled=true;b.innerHTML=svg('check')+'В этом месяце уже сыграно';b.className='btn bd';}save();}
/* ---------- INTERESTS / ANALYTICS ---------- */
function rIntr(){
$('intrBody').innerHTML='<div class="card"><div class="ct"><span class="ctl">'+svg('target')+'Очки досуга</span><span class="chip '+(S.leisure>0?'cg':'cr')+'">'+S.leisure+'</span></div><div style="font-size:10.5px;color:var(--mut)">1 очко = 1 час занятия. Восстанавливаются после матчей.</div></div>'+
'<div class="card"><div class="ct"><span class="ctl">'+svg('star')+'Мои интересы</span></div>'+
S.interests.map(function(id){var it=null;INTERESTS.forEach(function(x){if(x.id===id)it=x;});if(!it)return '';
return '<div class="item"><div class="inf"><div class="nm">'+svg(it.ic)+it.nm+'</div><div class="ds">'+it.ds+'</div></div><button class="btn bg bs" data-act="intDo" data-arg="'+id+'"'+(S.leisure<=0?' disabled':'')+'>'+svg('bolt')+'Заняться</button></div>';}).join('')+
(S.interests.indexOf('music')>=0&&S.items.indexOf('Трек')<0?'<button class="btn bgo bs" style="width:100%;margin-top:6px" data-act="recordTrack"'+(S.leisure<=0?' disabled':'')+'>'+svg('mic')+'Записать трек (+8 популярности)</button>':'')+'</div>'+
'<div class="card"><div class="ct"><span class="ctl">'+svg('book')+'Учёба</span><span class="chip cb">Уровень '+(S.study.law+S.study.mgmt+S.study.med)+'</span></div>'+
'<div style="font-size:10.5px;color:var(--mut);margin-bottom:8px">Каждый уровень: +1 Интеллект. Уровень ≥5 → вторая профессия после карьеры.</div>'+
STUDIES.map(function(s){return '<div class="item"><div class="inf"><div class="nm">'+svg(s.ic)+s.nm+' <span class="chip cgo">'+S.study[s.id]+'/5</span></div><div class="ds">'+s.ds+'</div></div><button class="btn bb bs" data-act="study" data-arg="'+s.id+'"'+(S.leisure<=0||S.study[s.id]>=5?' disabled':'')+'>'+svg(S.study[s.id]>=5?'check':'book')+(S.study[s.id]>=5?'Макс':'Учить')+'</button></div>';}).join('')+'</div>'+
'<div class="card"><div class="ct"><span class="ctl">'+svg('brain')+'Скрытые статы</span></div>'+
[['charisma','Харизма'],['intellect','Интеллект'],['reaction','Реакция'],['balance','Баланс'],['composure','Хладнокровие']].map(function(x){return '<div class="row"><span class="l">'+x[1]+'</span><span class="v">'+Math.round(S.hidden[x[0]])+'</span></div>';}).join('')+'</div>';}
function rAna(){var m=S.lastMatch;
if(!m){$('anaBody').innerHTML='<div class="note">Сыграйте матч, чтобы открыть аналитику.</div>';return;}
var opts=rivals().slice(0,30);if(!S.anaCmp)S.anaCmp=opts[0].n;
var cmp=opts[0];opts.forEach(function(o){if(o.n===S.anaCmp)cmp=o;});
var cmpXg=cmp.pts/9400*1.4+.1;
$('anaBody').innerHTML='<div class="card"><div class="ct"><span class="ctl">'+svg('fire')+'Тепловая карта · '+esc(m.foe)+'</span></div><canvas class="hm" id="hmCanvas" width="360" height="240"></canvas><div style="font-size:10px;color:var(--mut);margin-top:6px">Слева свои ворота, справа — чужие.</div></div>'+
'<div class="card"><div class="ct"><span class="ctl">'+svg('chart')+'Статистика матча</span></div>'+
[['Точность передач',m.passAcc+'%'],['Выигранные единоборства',m.duelPct+'%'],['Дистанция',m.dist.toFixed(1)+' км'],['Спринты',m.sprints],['Удары / xG',m.shots+' / '+m.xg.toFixed(2)],['Счёт',m.our+' : '+m.oppG],['Оценка',m.rt.toFixed(1)]].map(function(x){return '<div class="row"><span class="l">'+x[0]+'</span><span class="v">'+x[1]+'</span></div>';}).join('')+'</div>'+
'<div class="card"><div class="ct"><span class="ctl">'+svg('bal')+'Сравнение с игроком лиги</span></div>'+
'<div class="fg"><select id="cmpSel" data-chg="cmp">'+opts.map(function(o){return '<option'+(o.n===S.anaCmp?' selected':'')+'>'+esc(o.n)+'</option>';}).join('')+'</select></div>'+
'<div class="row"><span class="l">Ваш xG</span><span class="v" style="color:var(--grass)">'+m.xg.toFixed(2)+'</span></div>'+
'<div class="row"><span class="l">'+esc(cmp.n)+' xG</span><span class="v">'+cmpXg.toFixed(2)+'</span></div>'+
'<div class="note '+(m.xg>cmpXg?'gnote':'')+'">'+(m.xg>cmpXg?'Ваш xG выше на '+(m.xg-cmpXg).toFixed(2)+' — вы опаснее у ворот.':'Ваш xG ниже на '+(cmpXg-m.xg).toFixed(2)+' — конкурент создаёт больше.')+'</div></div>'+
'<div class="card"><div class="ct"><span class="ctl">'+svg('chart')+'Динамика xG</span></div>'+
(S.xgHist.length?S.xgHist.map(function(x,i){return '<div class="row"><span class="l">Матч '+(i+1)+'</span><span class="v">'+x.toFixed(2)+'</span></div><div class="bar"><i style="width:'+cl(x/2*100,3,100)+'%;background:var(--cyan)"></i></div>';}).join(''):'<div style="font-size:11px;color:var(--mut)">Мало данных.</div>')+'</div>';
var cv=$('hmCanvas');if(!cv)return;var ctx=cv.getContext('2d');
ctx.fillStyle='#0a2018';ctx.fillRect(0,0,360,240);
ctx.strokeStyle='rgba(234,255,246,.18)';ctx.lineWidth=1.5;ctx.strokeRect(8,8,344,224);
ctx.beginPath();ctx.moveTo(180,8);ctx.lineTo(180,232);ctx.stroke();
ctx.beginPath();ctx.arc(180,120,34,0,Math.PI*2);ctx.stroke();ctx.strokeRect(8,70,40,100);ctx.strokeRect(312,70,40,100);
var max=1;m.heat.forEach(function(v){if(v>max)max=v;});
for(var i=0;i<18;i++){var col=i%6,rw=Math.floor(i/6),v=m.heat[i]/max;if(v<=0)continue;
var x=10+col*57,y=10+rw*74,g=ctx.createRadialGradient(x+28,y+37,2,x+28,y+37,40);
var hue=v>.66?'255,61,94':v>.33?'255,201,60':'37,224,122';
g.addColorStop(0,'rgba('+hue+','+(.15+v*.6)+')');g.addColorStop(1,'rgba('+hue+',0)');
ctx.fillStyle=g;ctx.fillRect(x-14,y-14,86,102);}
ctx.fillStyle='rgba(234,255,246,.5)';ctx.font='9px Rubik,sans-serif';ctx.fillText('СВОИ',14,226);ctx.fillText('ЧУЖИЕ',300,226);}
/* ---------- SPECIAL / NATIONAL / NEWS / TROPHIES / DIARY ---------- */
function rSpec(){var t22=rivals().slice(0,22),mp=points(),qual=mp>=(t22[21]?t22[21].pts:0)||S.sm.rt/Math.max(1,S.sm.m)>=7.2;
$('specBody').innerHTML='<div class="card"><div class="ct"><span class="ctl">'+svg('trophy')+'Суперкубок</span></div>'+
'<div class="row"><span class="l">Когда</span><span class="v">Первый матч сезона (июль)</span></div>'+
'<div class="row"><span class="l">Статус</span><span class="v">'+(S.supercup.done?'Сыгран в '+S.supercup.year:'Ожидает')+'</span></div>'+
'<div style="font-size:10.5px;color:var(--mut);margin-top:6px">Победа: +10 морали, +8 репутации, трофей. Гол: +5 тренеру и +5 фанатам.</div></div>'+
'<div class="card"><div class="ct"><span class="ctl">'+svg('star')+'Матч всех звёзд</span></div>'+
'<div class="row"><span class="l">Когда</span><span class="v">Декабрь</span></div>'+
'<div class="row"><span class="l">Отбор</span><span class="v">Топ-22 лиги по рейтингу</span></div>'+
'<div class="row"><span class="l">Ваш рейтинг</span><span class="v" style="color:'+(qual?'var(--grass)':'var(--red)')+'">'+mp+'</span></div>'+
(S.cal.mi===5?(qual&&!S.allstar.done?'<button class="btn bgo bs" style="width:100%;margin-top:8px" data-act="playAllstar">'+svg('star')+'Играть Матч звёзд</button>':'<div class="note" style="margin-top:7px">'+(S.allstar.done?'Уже сыгран в этом сезоне.':'Не прошли отбор — поднимите рейтинг.')+'</div>'):'<div class="note" style="margin-top:7px">Доступно в декабре.</div>')+
'<div style="font-size:10.5px;color:var(--mut);margin-top:6px">+5 популярности, +10 фанатов. MVP → предмет «Звезда шоу».</div></div>'+
'<div class="card"><div class="ct"><span class="ctl">'+svg('crown')+'Прощальный матч</span></div>'+
'<div class="row"><span class="l">Сезонов в клубе</span><span class="v">'+S.clubSeasons+'/5</span></div>'+
'<div class="row"><span class="l">Трофеев с клубом</span><span class="v">'+S.clubTrophies+'/2</span></div>'+
(S.clubSeasons>=5&&S.clubTrophies>=2&&!S.farewell.done?'<button class="btn bgo bs" style="width:100%;margin-top:8px" data-act="playFarewell">'+svg('crown')+'Играть прощальный матч</button>':'<div class="note" style="margin-top:7px">'+(S.farewell.done?'Титул «Легенда» получен.':'Нужно 5+ сезонов и 2+ трофея в одном клубе.')+'</div>')+'</div>'+
'<div class="card"><div class="ct"><span class="ctl">'+svg('game')+'Киберфутбол</span></div><div class="row"><span class="l">Побед</span><span class="v" style="color:var(--gold)">'+S.cyber.wins+'</span></div>'+
'<button class="btn bv bs" style="width:100%;margin-top:8px" data-act="app" data-arg="cyber">'+svg('right')+'Открыть турнир</button></div>';}
function rNat(){ensureNat();var need=S.age<=15?50:S.age<=17?58:S.age<=19?65:S.age<=21?70:76,r=NATR[S.country]||70;
$('natBody').innerHTML='<div class="card" style="text-align:center"><div style="display:flex;justify-content:center;margin-bottom:7px">'+flag(S.country,'xl')+'</div>'+
'<div style="font-family:var(--disp);font-weight:900;font-size:16px">'+CN[S.country]+'</div>'+
'<div style="font-size:11px;color:var(--mut);margin-top:3px">Сила '+r+' · '+(UEFA[S.country]?'УЕФА':'другая конфедерация')+'</div></div>'+
'<div class="card"><div class="ct"><span class="ctl">'+svg('list')+'Статус</span></div>'+
'<div class="row"><span class="l">Нужный OVR</span><span class="v" style="color:'+(ovr()>=need?'var(--grass)':'var(--red)')+'">'+need+' (у вас '+ovr()+')</span></div>'+
'<div class="row"><span class="l">Форма</span><span class="v">'+Math.round(S.form)+'% (нужно >65)</span></div>'+
'<div class="row"><span class="l">Матчей / голов</span><span class="v">'+S.nat.caps+' / '+S.nat.g+'</span></div>'+
'<div class="row"><span class="l">Текущая пауза</span><span class="v">'+(month().type==='pause'?(S.nat.called?'вызов':'нет вызова'):'не пауза')+'</span></div>'+
'<div class="note" style="margin-top:7px">Первый вызов: +2 репутации. Каждый гол за сборную: +1 репутация.</div></div>'+
(month().type==='pause'&&S.nat.called?'<button class="btn bb" data-act="play">'+svg('globe')+'Сыграть матч сборной</button>':'');}
function rNews(){if(!S.news.length)S.news=genNews();
$('newsBody').innerHTML=S.news.map(function(n){return '<div class="news '+(n.leak?'leak':'')+'">'+svg(n.ic||'info')+'<div>'+n.tx+'<div class="dt">День '+n.d+' · '+n.y+'</div></div></div>';}).join('');}
function rTro(){$('troBody').innerHTML='<div class="card"><div class="ct"><span class="ctl">'+svg('trophy')+'Командные трофеи ('+S.trophies.length+')</span></div>'+
(S.trophies.length?S.trophies.map(function(t){return '<span class="tro">'+svg(t.i||'trophy')+esc(t.n)+' · '+t.y+'</span>';}).join(''):'<div style="font-size:11px;color:var(--mut)">Пока нет.</div>')+'</div>'+
'<div class="card"><div class="ct"><span class="ctl">'+svg('medal')+'Индивидуальные награды ('+S.awards.length+')</span></div>'+
(S.awards.length?S.awards.map(function(a){return '<span class="tro">'+svg(a.ico||'medal')+esc(a.n)+' · '+a.y+'</span>';}).join(''):'<div style="font-size:11px;color:var(--mut)">Золотой мяч, Бутса, Golden Boy, Пушкаш — в конце сезона.</div>')+
'<div class="note" style="margin-top:8px">Каждая награда: +3% к зарплате навсегда, +5 репутации при получении.</div></div>'+
'<div class="card"><div class="ct"><span class="ctl">'+svg('star')+'Предметы</span></div>'+
(S.items.length?S.items.map(function(i){return '<span class="tro">'+svg('star')+esc(i)+'</span>';}).join(''):'<div style="font-size:11px;color:var(--mut)">MVP Матча звёзд, доверие штаба, титул легенды.</div>')+'</div>';}
function rDiary(){var ys=[],seen={};S.diary.forEach(function(e){if(!seen[e.y]){seen[e.y]=1;ys.push(e.y);}});ys.sort(function(a,b){return b-a;});
$('diaryYears').innerHTML='<span class="yc '+(S.dy==='all'?'on':'')+'" data-act="dy" data-arg="all">Все</span>'+ys.map(function(y){return '<span class="yc '+(S.dy==y?'on':'')+'" data-act="dy" data-arg="'+y+'">'+y+'</span>';}).join('');
var l=S.diary.filter(function(e){return S.dy==='all'||e.y==S.dy;});
var col={match:'var(--grass)',trophy:'var(--gold)',transfer:'var(--blue)',press:'var(--violet)',event:'var(--amber)',life:'var(--pink)'};
$('diaryList').innerHTML=l.length?l.slice(0,60).map(function(e){return '<div class="diary" style="border-left-color:'+(col[e.t]||'var(--grass)')+'"><div class="dt">День '+e.d+' · '+e.y+' · '+e.age+' лет</div><div class="tx">'+esc(e.tx)+'</div></div>';}).join(''):'<div class="note">Дневник пуст.</div>';}
/* ---------- SAVES ---------- */
function rSaves(){var h='';
for(var i=1;i<=5;i++){var p=readSlot(KEY+'_s'+i);
h+='<div class="slot"><div class="si">'+svg(p?'save':'list')+'</div><div class="sinf"><div class="sn">Слот '+i+(S.slot===i?' · активный':'')+'</div>'+
'<div class="sd">'+(p?esc(p.first)+' '+esc(p.last)+' · '+p.age+' лет · '+esc((CLUBS[p.club]||CLUBS[0]).n)+' · '+p.year:'Пусто')+'</div></div>'+
'<div style="display:flex;flex-direction:column;gap:4px">'+(started?'<button class="btn bg bs" data-act="saveSlot" data-arg="'+i+'">'+svg('save')+'</button>':'')+
(p?'<button class="btn bb bs" data-act="loadSlot" data-arg="'+i+'">'+svg('right')+'</button><button class="btn br bs" data-act="delSlot" data-arg="'+i+'">'+svg('trash')+'</button>':'')+'</div></div>';}
$('slotList').innerHTML=h;
var c=readSlot(KEY+'_cloud');
$('cloudBox').innerHTML='<div class="slot" style="border:none;padding:0;margin:0"><div class="si">'+svg('cloud')+'</div><div class="sinf"><div class="sn">Облачное сохранение</div><div class="sd">'+(c?esc(c.first)+' '+esc(c.last)+' · '+c.year+' · день '+c.day:'Пусто')+'</div></div>'+
'<div style="display:flex;flex-direction:column;gap:4px">'+(started?'<button class="btn bgo bs" data-act="saveCloud">'+svg('cloud')+'</button>':'')+(c?'<button class="btn bb bs" data-act="loadCloud">'+svg('right')+'</button>':'')+'</div></div>';}
function loadFrom(k){var p=readSlot(k);if(!p){toast('Слот пуст','err','x');return;}
var base=newState();for(var key in p)if(p[key]!==undefined&&p[key]!==null)base[key]=p[key];
base.trust=Object.assign({coach:50,fans:40,media:45,mates:50},p.trust||{});
base.hidden=Object.assign({charisma:3,intellect:3,reaction:3,balance:3,composure:3,popularity:5},p.hidden||{});
base.family=Object.assign({mom:70,dad:65,sib:55},p.family||{});
base.study=Object.assign({law:0,mgmt:0,med:0},p.study||{});
base.press=Object.assign({queue:[],monthKey:'',count:0,log:[]},p.press||{});
base.promo=Object.assign({pending:false,declinedAt:-99,done:false},p.promo||{});
base.cal=Object.assign({mi:0,slot:0},p.cal||{});base.sm=Object.assign({m:0,g:0,a:0,rt:0},p.sm||{});
S=base;if(!S.tables||!S.tables.league)buildTables();sanitize();
started=true;paintSound();paintMail();$('volRange').value=Math.round(S.vol*100);
$('diffSel').value=S.diff;$('spdSel').value=String(S.spd);
go('hub');SND.up();toast('Карьера загружена','info','save');}
/* ---------- TUTORIAL / SOUND ---------- */
function openTut(step){S.tutStep=step||0;paintTut();$('tutModal').classList.add('on');SND.click();}
function paintTut(){var t=TUTS[S.tutStep];$('tutIcon').innerHTML=svg(t.i,'xl');$('tutTitle').textContent=t.t;$('tutText').textContent=t.x;
$('tutDots').innerHTML=TUTS.map(function(_,i){return '<i class="'+(i===S.tutStep?'on':'')+'"></i>';}).join('');
$('tutPrev').disabled=S.tutStep===0;
$('tutNext').innerHTML=svg('right')+(S.tutStep===TUTS.length-1?'Понятно!':'Дальше');}
function closeTut(){S.tutSeen=true;save();$('tutModal').classList.remove('on');}
function paintSound(){$('sndBtn').className='tbtn'+(S.sound?'':' off');
$('sndTxt').textContent=S.sound?'Звук':'Тихо';
$('muteBtn2').innerHTML=svg(S.sound?'x':'bolt')+(S.sound?'Выключить звук':'Включить звук');}
/* ---------- ACTIONS ---------- */
var ACT={
go:function(a){SND.click();if(a==='settings')S.setFrom=started?'hub':'menu';go(a);},
setBack:function(){SND.click();go(S.setFrom||'menu');},
new:function(){SND.click();S=newState();started=false;fillCountries();fillCities('RU');go('create');},
resume:function(){loadFrom(readSlot(KEY+'_auto')?KEY+'_auto':KEY+'_cloud');},
exit:function(){if(confirm('Сохранить прогресс перед выходом в меню?')){save();try{localStorage.setItem(KEY+'_cloud',JSON.stringify(S));}catch(e){}toast('Сохранено','info','save');}stopMatch();started=false;go('menu');},
createNext:function(){SND.click();
S.first=$('cF').value.trim()||'Игрок';S.last=$('cL').value.trim()||'Игрок';
S.country=$('cCountry').value;S.city=$('cCity').value;S.pos=$('cPos').value;
var st=$('cStart').value;
if(st==='academy'){S.age=15;S.level='U-15';S.rep=10;}else if(st==='pro'){S.age=17;S.level='U-19';S.rep=20;}else{S.age=22;S.level='Основа';S.rep=30;}
if(S.pos==='ST'){S.stats.shooting=64;S.stats.pace=63;}if(S.pos==='WG'){S.stats.pace=66;S.stats.dribbling=63;}
if(S.pos==='CM'){S.stats.passing=65;S.stats.tactics=58;}if(S.pos==='CB'){S.stats.defending=66;S.stats.physical=63;}
if(S.pos==='GK')S.gk={diving:63,handling:60,kicking:52,reflexes:66,sprintSpeed:48,positioning:61};
if(S.city==='Кемерово'){addStat('physical',5);S.morale=cl(S.morale+5,0,100);}else addStat(pk(['pace','technique','tactics','physical']),2);
save();rFam();$('famRoul').style.display='none';$('famRes').textContent='';go('family');},
famPick:function(a){if(fspin)return;SND.click();S.fam=a;rFam();save();},
famSpin:function(){famSpin();},
famNext:function(){if(!S.fam)return;SND.click();rSetup();go('setup');},
intPick:function(a){SND.click();var i=S.interests.indexOf(a);
if(i>=0)S.interests.splice(i,1);else{if(S.interests.length>=2){toast('Максимум 2 интереса','warn','info');return;}S.interests.push(a);}rSetup();},
agentPick:function(a){SND.click();S.agent=a;rSetup();},
goalPick:function(a){SND.click();S.goal=a;rSetup();},
setupNext:function(){if(S.interests.length!==2||!S.goal)return;SND.click();
S.interests.forEach(function(id){INTERESTS.forEach(function(x){if(x.id===id)for(var k in x.e)addStat(k,x.e[k]);});});
rClubScreen();go('club');},
clubSpin:function(){clubSpin();},
clubOk:function(){clubOk();},
jBack:function(){SND.click();go(S.jFrom==='hub'?'profile':'club');},
jFromHub:function(){SND.click();S.jFrom='hub';go('jersey');},
jDone:function(){jerseyDone();},
train:function(a){doTrain(a);},
skipTrain:function(){S.trust.coach=cl(S.trust.coach-10,0,100);S.rep=cl(S.rep-2,0,100);S.fatigue=cl(S.fatigue-20,0,100);S.day++;
diary('Пропустил тренировку. Тренер недоволен.');SND.bad();toast('Тренер −10, репутация −2','warn','whistle');save();rTrain();},
rec:function(a){recover(a);},
play:function(){play();},
mAbort:function(){if(confirm('Прервать матч? Он не будет засчитан.')){stopMatch();SND.click();go('hub');}},
speed:function(a){SND.click();setSpeed(+a);},
mSkip:function(){if(!M||M.done)return;hideKey();var g=0;while(M&&!M.done&&g++<220){M.min+=3;tick();}if(M&&!M.done)endMatch();},
dive:function(){doDive();},
key:function(a){keyChoose(a);},
varReact:function(a){varReact(a);},
conChoose:function(a){conChoose(a);},
cont:function(){SND.click();cont();},
awards:function(){SND.click();startAwards();},
awNext:function(){SND.click();awNext();},
pressAns:function(a){pressAns(+a);},
pressHold:function(){var key=S.season+'-'+S.cal.mi;if(S.press.monthKey===key)return;S.press.monthKey=key;S.day++;offerPress(ri(2,3));SND.click();rPress();},
pressRefuse:function(){S.press.queue.shift();S.trust.media=cl(S.trust.media-5,0,100);S.pressure=cl(S.pressure+4,0,100);
diary('Отказался от интервью. Пресса −5.');SND.bad();save();if(S.press.queue.length)rPress();else go('hub');},
evAns:function(a){evAns(+a);},
promoYes:function(){S.promo.pending=false;S.promo.done=true;S.level='Основа';S.money+=Math.round(wage()*2);
S.morale=cl(S.morale+15,0,100);S.trust.coach=cl(S.trust.coach+8,0,100);S.rep=cl(S.rep+4,0,100);
diary('Переведён в основной состав!');mail('Вы в основе! Зарплата выросла.','info');SND.up();confetti(50);toast('Вы в основном составе!','info','chart');save();go('hub');},
promoNo:function(){S.promo.pending=false;S.promo.declinedAt=S.tot.m;S.trust.coach=cl(S.trust.coach-5,0,100);
SND.click();toast('Остались в текущем уровне','warn','info');save();go('hub');},
scoutSign:function(){var c=CLUBS[S.scout.club];if(!c)return;
S.preDeal={id:c.id,w:Math.round(c.st*c.st*12*1.4),bonus:Math.round(c.st*c.st*5),years:4};S.scout.pre=true;
mail('Предварительный контракт с «'+c.n+'» подписан. Переход в ближайшее окно.','win');SND.up();confetti(28);toast('Предконтракт с топ-клубом!','info','hand');save();go('hub');},
trRef:function(){S.day++;makeOffers();SND.click();toast('Новые предложения','info','bolt');rTr();},
trAcc:function(a){var o=S.offers[+a];if(!o)return;if(!window_().open){toast('Окно закрыто','err','lock');return;}if(doTransfer(o.id,o.w,o.bonus))go('hub');},
trNeg:function(a){var o=S.offers[+a];if(!o)return;var oc=CLUBS[o.id],lower=Math.round(o.w*.72);
if(ffpOK(oc,lower)){o.w=lower;o.bonus=Math.round(o.bonus*1.2);toast('Клуб снизил зарплату и поднял бонус — проходит по SCR','info','hand');SND.cash();}
else{toast('Клуб не может предложить условия из-за ограничений УЕФА','err','bank');SND.bad();}save();rTr();},
preSet:function(a){var o=S.offers[+a];if(!o)return;S.preDeal={id:o.id,w:o.w,bonus:o.bonus,years:o.years};S.negot={id:o.id};
diary('Предварительно согласовал переход в «'+CLUBS[o.id].n+'».','transfer');SND.click();toast('Сделка ждёт окна','info','hand');save();rTr();},
preAcc:function(){var d=S.preDeal;if(!d)return;if(!window_().open){toast('Окно закрыто','err','lock');return;}if(doTransfer(d.id,d.w,d.bonus))go('hub');},
preNo:function(){S.preDeal=null;S.negot=null;SND.click();save();toast('Сделка отменена','warn','x');
if($('s-transfers').classList.contains('on'))rTr();else rHub();},
reqTransfer:function(){S.transferReq=true;S.trust.coach=cl(S.trust.coach-15,0,100);S.trust.fans=cl(S.trust.fans-8,0,100);makeOffers();
diary('Попросил выставить меня на трансфер. Тренер −15.','transfer');mail('Запрос на трансфер отправлен. Клуб ищет варианты.','info');
SND.click();toast('Запрос отправлен','warn','right');save();rTr();},
reqLoan:function(){S.trust.coach=cl(S.trust.coach-8,0,100);
var pool=CLUBS.filter(function(c){return c.st<club().st&&c.st>club().st-16;}),c=pk(pool.length?pool:CLUBS);
S.offers.unshift({id:c.id,w:Math.round(wage()*.9),bonus:Math.round(wage()*2),years:1});
diary('Попросил аренду. Вариант: «'+c.n+'».','transfer');SND.click();toast('Вариант аренды найден','info','bolt');save();rTr();},
wishAdd:function(){var id=+$('wishSel').value;if(S.wishlist.indexOf(id)<0){S.wishlist.push(id);SND.click();toast('Добавлено в список желаний','info','star');save();rTr();}},
wishDel:function(a){S.wishlist=S.wishlist.filter(function(x){return x!==+a;});SND.click();save();rTr();},
relTab:function(a){SND.click();S.relTab=a;rRel();},
makeFriend:function(){makeFriend();},
frAct:function(a){frAct(a);},
famAct:function(a){famAct(a);},
kidAct:function(a){kidAct(a);},
sibAgent:function(){S.agent='top';S.family.sib=cl(S.family.sib-10,0,100);
if(S.items.indexOf('Семейный агент')<0)S.items.push('Семейный агент');
mail('Брат/сестра стал вашим агентом: +10% к зарплате.','info');SND.up();toast('Семейный агент!','info','hand');save();rRel();},
girlCall:function(){if(S.leisure<=0||!S.girl)return;S.leisure--;S.day++;S.girl.rel=cl(S.girl.rel+3,0,100);S.morale=cl(S.morale+3,0,100);SND.save();toast('+3 отношения','info','phone');save();rRel();},
buyRing:function(){if(S.money<300000)return;S.money-=300000;S.ring=true;SND.cash();toast('Кольцо куплено','info','ring');save();rRel();},
wedding:function(){if(S.money<1000000){toast('Свадьба стоит 1 млн','err','money');return;}
S.money-=1000000;S.girl.married=true;S.girl.rel=cl(S.girl.rel+10,0,100);S.rep=cl(S.rep+2,0,100);
diary('Свадьба!');mail('Свадьба состоялась. Фанаты поздравляют.','info');SND.up();confetti(44);toast('Свадьба!','info','ring');save();rRel();},
kid:function(){if(S.age<18||!S.girl||!S.girl.married||S.kids.length>=5||S.kidYear>0||S.girl.rel<85){toast('Условия не выполнены','err','x');return;}
var g=Math.random()<.5?'m':'f',n=g==='m'?pk(['Иван','Максим','Лев','Марк']):pk(['Мия','София','Анна','Ева']);
S.kids.push({n:n,g:g,y:S.year});S.kidYear=1;S.morale=cl(S.morale+18,0,100);
if(S.items.indexOf('Счастливый отец')<0)S.items.push('Счастливый отец');
diary('Родился ребёнок: '+n+'!');SND.up();confetti(40);toast('Родился ребёнок: '+n+'!','info','baby');save();rRel();},
breakup:function(){if(!confirm('Расстаться?'))return;S.girl=null;S.morale=cl(S.morale-18,0,100);S.pressure=cl(S.pressure+10,0,100);S.rep=cl(S.rep-3,0,100);
diary('Расставание. Пресса пишет о проблемах дома.');SND.bad();save();rRel();},
date:function(a){var d=null;DATES.forEach(function(x){if(x.id===a)d=x;});if(!d||!S.girl)return;
if(S.leisure<=0){toast('Нет очков досуга','warn','target');return;}
if(S.age<d.age){toast('Доступно с '+d.age+' лет','err','lock');return;}
if(S.money<d.cost){toast('Не хватает денег','err','money');return;}
S.leisure--;S.money-=d.cost;S.day++;S.girl.rel=cl(S.girl.rel+d.rel,0,100);S.morale=cl(S.morale+d.mor,0,100);S.pressure=cl(S.pressure-4,0,100);
if(S.girl.type==='Тусовщица'){S.hidden.popularity=cl(S.hidden.popularity+10,0,100);if(Math.random()<.25)scandal('папарацци на вечеринке');}
if(S.girl.type==='Домашняя')S.morale=cl(S.morale+5,0,100);
if(S.girl.type==='Спортивная')addStat('physical',1);
diary(d.nm+' с '+S.girl.name+'.');SND.save();toast('+'+d.rel+' к отношениям','info','heart');save();rRel();},
app:function(a){SND.click();openApp(a);},
swipe:function(a){doSwipe(a);},
swipeReset:function(){swipePool=[];swipeIdx=0;openApp('tinder');},
xAct:function(a){xAct(a);},
ttPost:function(a){ttPost(a);},
chat:function(a){SND.click();openChat(a);},
send:function(a){sendMsg(a);},
cyberHit:function(){cyberHit();},
intDo:function(a){if(S.leisure<=0)return;S.leisure--;S.day++;
INTERESTS.forEach(function(x){if(x.id===a)for(var k in x.e)addStat(k,(x.e[k]<0?-1:1)*Math.max(1,Math.round(Math.abs(x.e[k])/2)));});
if(a==='cyber'&&Math.random()<.35){S.fatigue=cl(S.fatigue+15,0,100);toast('Ночная катка: −выносливость','warn','clock');}else toast('Статы выросли','info','check');
SND.train();save();rIntr();},
recordTrack:function(){if(S.leisure<=0)return;S.leisure--;S.day++;S.items.push('Трек');
S.hidden.popularity=cl(S.hidden.popularity+8,0,100);S.hidden.charisma=cl(S.hidden.charisma+2,0,20);
S.news.unshift({ic:'music',tx:S.first+' '+S.last+' записал трек — фанаты в восторге',d:S.day,y:S.year});
SND.up();confetti(24);toast('Трек записан! +8 популярности','info','music');save();rIntr();},
study:function(a){if(S.leisure<=0||S.study[a]>=5)return;S.leisure--;S.day++;S.study[a]++;S.hidden.intellect=cl(S.hidden.intellect+1,0,20);
var nm='';STUDIES.forEach(function(s){if(s.id===a)nm=s.nm;});
SND.train();toast(nm+' — уровень '+S.study[a],'info','book');save();rIntr();},
playAllstar:function(){if(S.allstar.done)return;startMatch('allstar');},
playFarewell:function(){if(S.farewell.done)return;startMatch('farewell');},
newsRefresh:function(){S.news=genNews();S.day++;SND.click();save();rNews();toast('Лента обновлена','info','book');},
dy:function(a){S.dy=a;SND.click();rDiary();},
mailRead:function(a){var m=S.mail[+a];if(m)m.read=true;save();paintMail();},
mute:function(){S.sound=!S.sound;paintSound();save();if(S.sound)SND.click();},
saveSlot:function(a){S.slot=+a;save(+a);SND.cash();toast('Сохранено в слот '+a,'info','save');rSaves();},
loadSlot:function(a){loadFrom(KEY+'_s'+a);S.slot=+a;save();},
delSlot:function(a){if(confirm('Удалить слот '+a+'?')){try{localStorage.removeItem(KEY+'_s'+a);}catch(e){}if(S.slot===+a)S.slot=0;toast('Слот удалён','warn','trash');rSaves();}},
saveCloud:function(){try{localStorage.setItem(KEY+'_cloud',JSON.stringify(S));}catch(e){}SND.cash();toast('Сохранено в облако','info','cloud');rSaves();},
loadCloud:function(){loadFrom(KEY+'_cloud');},
exp:function(){save();$('expWrap').style.display='block';
try{$('expTa').value=btoa(unescape(encodeURIComponent(JSON.stringify(S))));$('expTa').select();}catch(e){$('expTa').value='';}
SND.cash();toast('Скопируйте код','info','key');},
imp:function(){var v=$('impTa').value.trim();if(!v){toast('Пустое поле','err','x');return;}
try{var p=JSON.parse(decodeURIComponent(escape(atob(v))));
if(p&&p.v===14){localStorage.setItem(KEY+'_auto',JSON.stringify(p));loadFrom(KEY+'_auto');SND.up();toast('Карьера перенесена!','info','save');}
else toast('Неверный код','err','x');}catch(e){toast('Код повреждён','err','x');}},
after:function(a){var nm={coach:'Тренер',director:'Спортивный директор',tv:'Телеэксперт',ambassador:'Посол клуба'}[a];
S.afterCareer=a;mail('Новая жизнь: '+nm+'. Пассивный доход '+money(Math.round(S.money*.02))+' в сезон.','info');
SND.up();confetti(40);toast('Вы — '+nm+'!','info','crown');save();
$('retBody').insertAdjacentHTML('beforeend','<div class="note gnote" style="margin-top:10px">Вы выбрали путь: <b>'+nm+'</b>.</div>');},
reset:function(){if(confirm('Удалить текущую карьеру?')){try{localStorage.removeItem(KEY+'_auto');}catch(e){}
S=newState();started=false;paintSound();fillCountries();fillCities('RU');$('resumeBtn').style.display='none';go('menu');toast('Карьера сброшена','warn','trash');}},
more:function(){SND.click();$('moreModal').classList.add('on');},
moreClose:function(){SND.click();$('moreModal').classList.remove('on');},
tut:function(){openTut(0);},
tutNext:function(){SND.click();if(S.tutStep<TUTS.length-1){S.tutStep++;paintTut();}else closeTut();},
tutPrev:function(){SND.click();if(S.tutStep>0){S.tutStep--;paintTut();}},
tutClose:function(){SND.click();closeTut();}};
document.addEventListener('click',function(e){
var t=e.target.closest?e.target.closest('[data-act]'):null;if(!t||t.disabled)return;
var f=ACT[t.getAttribute('data-act')];if(f){e.preventDefault();try{f(t.getAttribute('data-arg')||'');}catch(err){toast('Действие недоступно','err','warn');}}});
document.addEventListener('change',function(e){
var t=e.target.closest?e.target.closest('[data-chg]'):null;if(!t)return;var k=t.getAttribute('data-chg');
if(k==='jersey'){paintJersey();jerseyInfo();}
if(k==='tbl'){S.tblSel=t.value;rTbl();}
if(k==='cmp'){S.anaCmp=t.value;rAna();}
if(k==='vol'){S.vol=(+t.value)/100;save();SND.click();}
if(k==='diff'){S.diff=t.value;save();}
if(k==='spd'){S.spd=+t.value;save();}});
$('cCountry').addEventListener('change',function(){fillCities(this.value);});
$('cCity').addEventListener('change',cityNote);
$('moreModal').addEventListener('click',function(e){if(e.target===this)this.classList.remove('on');});
document.addEventListener('pointerdown',function(){ac();},{once:true});
window.addEventListener('beforeunload',function(){if(started)save();});
/* ---------- BOOT ---------- */
try{
fillCountries();fillCities('RU');paintSound();paintMail();
if(readSlot(KEY+'_auto')||readSlot(KEY+'_cloud'))$('resumeBtn').style.display='flex';
}catch(err){}
})();
</script>
</body>
</html>
