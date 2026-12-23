
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>OUTLINE® — Independent Streetwear</title>
<meta name="description" content="OUTLINE® Independent Streetwear. Crea tu propia línea.">
<link rel="icon" href="IMAGENES/LOGO%20NREGRO@2x.png">
<link rel="preconnect" href="https://fonts.googleapis.com"><link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Archivo:wdth,wght@62..125,400..900&display=swap" rel="stylesheet">
<script>document.documentElement.classList.add('js');try{var t=localStorage.getItem('outline-theme')||(matchMedia('(prefers-color-scheme:dark)').matches?'dark':'light');if(t==='dark')document.documentElement.dataset.theme='dark'}catch(e){}</script>
<style>
:root{--arena:#F0EEE8;--alt:#E6E8E4;--negro:#0F1110;--accent:#A00005;--accent-hi:#E83B36;--accent-ink:#FFFFFF;--gris:#6D736F;--txt:#4F5551;--linea:rgba(15,17,16,.14);--grid-line:rgba(15,17,16,.13);--grid-dot:rgba(15,17,16,.42);--stroke:rgba(15,17,16,.28);--tape-bg:#0F1110;--tape-tx:#F0EEE8;--btn:#0F1110;--btn-tx:#F0EEE8;--logo:none;--tape-logo:invert(1) brightness(1.15);--ease:cubic-bezier(.16,1,.3,1);--fit:cover}
[data-theme=dark]{--arena:#0B0D0C;--alt:#121614;--negro:#F0EEE8;--accent:#E0443E;--accent-hi:#FF665E;--accent-ink:#FFFFFF;--gris:#97A19C;--txt:#C4CCC8;--linea:rgba(240,238,232,.15);--grid-line:rgba(240,238,232,.16);--grid-dot:rgba(240,238,232,.75);--stroke:rgba(240,238,232,.30);--tape-bg:#F0EEE8;--tape-tx:#0B0D0C;--btn:#F0EEE8;--btn-tx:#0B0D0C;--logo:invert(1) brightness(1.1);--tape-logo:none}
*{margin:0;padding:0;box-sizing:border-box}
html{scroll-behavior:smooth;scroll-padding-top:80px}
body{background:var(--arena);color:var(--negro);font-family:Archivo,Helvetica,Arial,sans-serif;overflow-x:hidden;-webkit-font-smoothing:antialiased}
a{color:inherit;text-decoration:none}img{max-width:100%;display:block}button{font:inherit;color:inherit;background:none;border:0;cursor:pointer}
:focus-visible{outline:2px solid var(--accent);outline-offset:3px}
.lb{font-size:12px;font-weight:600;letter-spacing:.04em}
#bar{position:fixed;top:0;left:0;right:0;height:2px;background:var(--accent);transform-origin:0;transform:scaleX(0);z-index:100}
header{position:sticky;top:0;z-index:50;height:72px;padding:0 4%;display:flex;align-items:center;justify-content:space-between;gap:12px;background:color-mix(in srgb,var(--arena) 82%,transparent);backdrop-filter:blur(16px) saturate(160%);-webkit-backdrop-filter:blur(16px) saturate(160%);border-bottom:1px solid var(--linea);transition:transform .5s var(--ease)}
header.hide{transform:translateY(-100%)}
.brand{display:flex;align-items:center;gap:10px}.brand img{filter:var(--logo)}.b-i{width:32px;height:32px;object-fit:contain}.b-w{width:120px;object-fit:contain}
nav{display:flex;gap:30px}
nav a{position:relative;font-size:13px;font-weight:600;padding:6px 0}
nav a:after{content:"";position:absolute;left:0;bottom:0;height:1px;width:100%;background:var(--accent);transform:scaleX(0);transform-origin:right;transition:transform .5s var(--ease)}
nav a:hover:after,nav a.on:after{transform:scaleX(1);transform-origin:left}
.tg{display:flex;align-items:center;gap:8px;padding:8px 14px;border:1px solid var(--linea);border-radius:99px;font-size:12px;font-weight:600;transition:border-color .3s}
.tg:hover{border-color:var(--negro)}
.tg i{width:10px;height:10px;border-radius:50%;background:var(--negro);transition:background .3s,transform .5s var(--ease)}
[data-theme=dark] .tg i{background:var(--accent);transform:scale(1.15)}
/* HERO */
.hero{position:relative;margin:12px 2vw 0;height:clamp(600px,calc(100svh - 92px),900px);border:1px solid var(--linea);border-radius:20px;overflow:hidden;isolation:isolate;display:flex;flex-direction:column;justify-content:space-between;padding:22px 2.5%;background:radial-gradient(60% 65% at 62% 52%,color-mix(in srgb,var(--accent-hi) 42%,transparent),transparent 72%),radial-gradient(45% 45% at 30% 80%,color-mix(in srgb,var(--accent) 20%,transparent),transparent 70%),var(--arena)}
.glow{position:absolute;inset:-10%;z-index:0;background:radial-gradient(26% 36% at calc(50% + var(--gx,0%)) calc(54% + var(--gy,0%)),color-mix(in srgb,var(--accent-hi) 50%,transparent),transparent 70%),radial-gradient(38% 55% at 52% 54%,color-mix(in srgb,var(--accent-hi) 38%,transparent),transparent 70%),linear-gradient(180deg,transparent 0%,color-mix(in srgb,var(--accent) 12%,transparent) 100%);pointer-events:none}
.grid-lines{position:absolute;inset:0;z-index:1;pointer-events:none;background-image:linear-gradient(to right,var(--grid-line) 1px,transparent 1px),linear-gradient(to bottom,var(--grid-line) 1px,transparent 1px);background-size:20% 25%}
.grid-marks{position:absolute;inset:0;z-index:1;pointer-events:none}
.grid-marks i{position:absolute;width:7px;height:7px;border-radius:50%;background:var(--grid-dot);transform:translate(-50%,-50%);box-shadow:0 0 10px var(--accent-hi)}
.grid-marks .m1{left:20%;top:25%}.grid-marks .m2{left:80%;top:25%}.grid-marks .m3{left:20%;top:75%}.grid-marks .m4{left:80%;top:75%}
.hero-bg{position:absolute;inset:0;z-index:0;overflow:hidden;border-radius:inherit;pointer-events:none}.hero-bg:after{content:"";position:absolute;inset:0;z-index:2;pointer-events:none;background:radial-gradient(290px circle at var(--cursor-x,50%) var(--cursor-y,50%),color-mix(in srgb,var(--accent-hi) 38%,transparent),color-mix(in srgb,var(--accent) 15%,transparent) 38%,transparent 72%);mix-blend-mode:screen;opacity:.95;transition:opacity .35s ease}.hero:not(:hover) .hero-bg:after{opacity:.55}
.badge img{position:absolute;inset:0;margin:auto;width:34px;height:34px;object-fit:contain;filter:var(--logo)}
.hero-chevrons{position:absolute;top:18px;right:2.5%;z-index:5;font-size:18px;font-weight:900;letter-spacing:-3px;color:var(--negro);opacity:.85}
.hero-top,.hero-bot{position:relative;z-index:5;display:flex;justify-content:space-between;gap:16px}
.hero-top .meta{padding-right:42px}
.stage{position:absolute;inset:0;display:grid;place-items:end center}
.title{position:absolute;inset:0;z-index:1;font-family:Helvetica,Arial,sans-serif;font-weight:800;font-size:clamp(68px,18.5vw,270px);line-height:.84;letter-spacing:-.06em;text-transform:uppercase;user-select:none;pointer-events:none}
.tl{position:absolute;inset:0;display:flex;flex-direction:column;align-items:center;justify-content:center;text-align:center}
.t-out{color:transparent;-webkit-text-stroke:1.5px var(--stroke)}
.t-fill{color:var(--accent-hi);-webkit-mask-image:radial-gradient(circle var(--mr,0px) at var(--mx,-999px) var(--my,-999px),#000 0 42%,transparent 78%);mask-image:radial-gradient(circle var(--mr,0px) at var(--mx,-999px) var(--my,-999px),#000 0 42%,transparent 78%);-webkit-mask-repeat:no-repeat;mask-repeat:no-repeat}
.ln{display:block;overflow:hidden;padding:.12em .05em .02em;margin:-.06em 0}
.wd{display:inline-block;white-space:nowrap}
.ch{display:inline-block;transform:translateY(110%)}
.go .ch{transform:none;transition:transform 1.1s var(--ease) calc(var(--i)*45ms + .12s)}
.cut{position:relative;z-index:2;width:min(66%,900px);height:78%;margin-bottom:48px}
.cut:after{content:"";position:absolute;z-index:-1;left:10%;right:10%;bottom:-4px;height:22px;background:radial-gradient(closest-side,rgba(15,17,16,.24),transparent);filter:blur(5px)}
.cut img{width:100%;height:100%;object-fit:contain;opacity:0;transform:translateY(48px) scale(.96);filter:blur(10px);transition:opacity 1.3s var(--ease) .45s,transform 1.3s var(--ease) .45s,filter 1.3s var(--ease) .45s}
.go .cut img{opacity:1;transform:none;filter:none;animation:fl 7s ease-in-out 2s infinite}
@keyframes fl{50%{transform:translateY(-10px)}}
.copy{position:absolute;z-index:5;left:2.5%;bottom:58px;max-width:270px}
.copy .eb{color:var(--accent);margin-bottom:8px;font-weight:700}
[data-theme=light] .copy .eb{color:#8F0005}
.copy p:not(.eb){font-size:14px;line-height:1.58;font-weight:500}
.pill{display:inline-flex;align-items:center;gap:14px;margin-top:18px;padding:5px 5px 5px 22px;border-radius:99px;background:var(--btn);color:var(--btn-tx);font-size:13px;font-weight:700;transition:background .3s,color .3s}
.pill b{display:grid;place-items:center;width:34px;height:34px;border-radius:50%;background:var(--btn-tx);color:var(--btn);transition:transform .5s var(--ease)}
.pill:hover{background:var(--accent-hi);color:var(--accent-ink)}.pill:hover b{background:var(--accent-ink);color:var(--accent-hi);transform:rotate(-45deg)}
.side{position:absolute;z-index:5;right:2.5%;top:36%;writing-mode:vertical-rl}
.badge{position:absolute;z-index:5;right:2.5%;bottom:52px;width:104px;height:104px}
.badge svg{width:100%;animation:sp 16s linear infinite}@keyframes sp{to{transform:rotate(360deg)}}
/* CINTA */
.tape{margin-top:12px;overflow:hidden;background:var(--tape-bg);color:var(--tape-tx);padding:15px 0}
.tt{display:flex;width:max-content;will-change:transform}
.grp{display:flex;align-items:center;gap:40px;padding-right:40px;flex-shrink:0}
.grp span{font-size:13px;font-weight:800;letter-spacing:.14em;white-space:nowrap}
.grp img{width:22px;height:22px;object-fit:contain;filter:var(--tape-logo)}
/* SECCIONES */
.sec{padding:clamp(56px,8vw,100px) 5%}
/* Colección: prolonga la retícula y el foco rojo interactivo del hero */
.shop{position:relative;isolation:isolate;overflow:hidden;--shop-x:50%;--shop-y:38%}
.shop:before{content:"";position:absolute;inset:0;z-index:-1;pointer-events:none;background-image:linear-gradient(to right,var(--grid-line) 1px,transparent 1px),linear-gradient(to bottom,var(--grid-line) 1px,transparent 1px);background-size:20% 150px;opacity:.72;mask-image:linear-gradient(to bottom,transparent 0%,#000 12%,#000 82%,transparent 100%)}
.shop:after{content:"";position:absolute;inset:0;z-index:-1;pointer-events:none;background:radial-gradient(340px circle at var(--shop-x) var(--shop-y),color-mix(in srgb,var(--accent-hi) 27%,transparent),transparent 72%),radial-gradient(58% 48% at 50% 40%,color-mix(in srgb,var(--accent) 8%,transparent),transparent 76%);transition:opacity .25s}
.shop>.sh,.shop>.prods{position:relative;z-index:1}
.shop .prod{background:color-mix(in srgb,var(--arena) 94%,transparent);backdrop-filter:blur(5px);-webkit-backdrop-filter:blur(5px)}
.man{position:relative;isolation:isolate;display:grid;grid-template-columns:1fr 3fr;gap:40px;border-bottom:1px solid var(--linea)}
.man .lb{color:var(--gris)}
.mside{position:sticky;top:110px;align-self:start;display:grid;gap:14px;justify-items:start}
.mark{display:grid;place-items:center;width:clamp(88px,9vw,124px);aspect-ratio:1;border:1px solid var(--linea);border-radius:28px;background:color-mix(in srgb,var(--accent) 16%,var(--arena))}
.mark img{width:54%;height:54%;object-fit:contain;filter:var(--logo);transition:transform 1s var(--ease)}
.mark:hover img{transform:rotate(90deg)}
.cap{line-height:1.55}
.man h2{font-size:clamp(30px,5vw,68px);line-height:1.02;font-weight:700;font-stretch:108%;letter-spacing:-.04em;text-transform:uppercase}
.js .w{opacity:.16}.w{display:inline-block;transition:transform .45s var(--ease),color .3s}.w:hover{transform:translateY(-6px) skewX(-6deg);color:#A00005}[data-theme=dark] .w:hover{color:var(--accent-hi)}.hl{color:#A00005}[data-theme=dark] .hl{color:var(--accent-hi)}
.man>div p{margin-top:22px;max-width:560px;font-size:15px;line-height:1.7;color:var(--txt)}
.grid3{display:grid;grid-template-columns:repeat(3,1fr);gap:16px}
.card{transform:perspective(900px) rotateX(var(--rx,0deg)) rotateY(var(--ry,0deg));transition:transform .5s var(--ease);overflow:hidden;padding:26px 24px 30px;border:1px solid var(--linea);border-radius:20px;background:radial-gradient(280px circle at var(--px,50%) var(--py,-60%),color-mix(in srgb,var(--accent-hi) 26%,transparent),transparent 70%)}
.card:before{content:"";display:block;height:2px;width:0;margin-bottom:22px;background:var(--accent);transition:width .8s var(--ease)}.card:hover:before{width:100%}
.card h3{font-size:28px;font-stretch:112%;margin-bottom:10px;letter-spacing:-.03em}
.card p{font-size:14px;line-height:1.65;color:var(--txt);max-width:300px}
/* TIENDA */
.shop{background:var(--alt)}
.sh{display:flex;justify-content:space-between;align-items:flex-end;gap:20px;margin-bottom:32px}
.sh h2{font-size:clamp(38px,7vw,96px);font-stretch:120%;font-weight:800;letter-spacing:-.05em;line-height:.9;text-transform:uppercase}
.sh p{color:var(--gris)}
.prods{display:grid;grid-template-columns:repeat(4,1fr);gap:16px;align-items:start;perspective:1200px}
.prod{display:flex;flex-direction:column;padding:8px;border-radius:24px;background:var(--arena);border:1px solid var(--linea);transition:box-shadow .6s var(--ease),border-color .4s}
.prod.open{border-color:color-mix(in srgb,var(--accent) 70%,var(--linea));box-shadow:0 22px 50px -24px rgba(0,0,0,.38)}
.pi{aspect-ratio:3/4;border-radius:17px;overflow:hidden;background:var(--alt);transform:rotateX(var(--rx,0deg)) rotateY(var(--ry,0deg));transition:transform .5s var(--ease)}
.pi img{width:100%;height:100%;object-fit:var(--fit);transform:scale(1.06);translate:0 var(--py,0px);transition:transform .8s var(--ease)}
.prod:hover .pi img{transform:scale(1.11)}
.pinfo{display:flex;justify-content:space-between;align-items:flex-start;gap:10px;padding:14px 6px 0}
.pn{font-size:14px;font-weight:700;line-height:1.25}.pc{font-size:12px;color:var(--gris);margin-top:4px}
.pp{font-size:15px;font-weight:800;white-space:nowrap}.pp small{font-size:10px;font-weight:600;color:var(--gris);margin-left:3px}
.comp{align-self:flex-start;margin:10px 6px 12px;padding:5px 10px;border-radius:99px;background:color-mix(in srgb,var(--accent) 24%,transparent);font-size:11px;font-weight:600;line-height:1.3}
.more{display:flex;justify-content:space-between;align-items:center;width:100%;padding:11px 6px;border-top:1px solid var(--linea);font-size:13px;font-weight:600;text-align:left}
.more i{position:relative;flex:none;width:26px;height:26px;border-radius:50%;background:color-mix(in srgb,var(--accent) 38%,transparent);transition:transform .6s var(--ease)}
.more i:before{content:"";position:absolute;inset:0;margin:auto;width:7px;height:7px;border:solid var(--negro);border-width:0 2px 2px 0;transform:translateY(-1.5px) rotate(45deg)}
.open .more i{transform:rotate(180deg)}
.det{display:grid;grid-template-rows:0fr;transition:grid-template-rows .65s var(--ease)}
.open .det{grid-template-rows:1fr}
.dw{min-height:0;overflow:hidden;opacity:0;visibility:hidden;transition:opacity .35s,visibility 0s .65s}
.open .dw{opacity:1;visibility:visible;transition:opacity .5s .12s,visibility 0s}
.di{padding:6px 6px 14px}
.seg{position:relative;display:grid;grid-template-columns:repeat(3,1fr);padding:3px;border-radius:12px;background:color-mix(in srgb,var(--negro) 8%,transparent)}
.thumb{position:absolute;top:3px;bottom:3px;left:3px;width:calc((100% - 6px)/3);border-radius:9px;background:var(--arena);box-shadow:0 1px 5px rgba(0,0,0,.2);transform:translateX(calc(var(--i,0)*100%));transition:transform .5s var(--ease)}
.seg button{position:relative;z-index:1;padding:7px 2px;font-size:12px;font-weight:600;color:var(--gris);transition:color .3s}
.seg button[aria-selected=true]{color:var(--negro)}
.tp{display:none;padding-top:14px;font-size:13px;line-height:1.65;color:var(--txt)}
.tp.on{display:block;animation:fi .5s var(--ease)}
@keyframes fi{from{opacity:0;transform:translateY(6px)}}
.tp ul{list-style:none;display:grid;gap:11px}
.tp li b{display:block;margin-bottom:2px;font-size:12px;color:var(--negro)}
.tp.cu li{position:relative;padding-left:16px}
.tp.cu li:before{content:"";position:absolute;left:0;top:.62em;width:6px;height:6px;border-radius:50%;background:var(--accent)}
.buy{margin-top:4px;text-align:center;padding:14px;border-radius:99px;background:var(--btn);color:var(--btn-tx);font-size:13px;font-weight:700;transition:background .3s,color .3s}
.buy:hover{background:var(--accent-hi);color:var(--accent-ink)}
/* CIERRE CON VIDEO */
.close{position:relative;isolation:isolate;overflow:hidden;min-height:clamp(440px,62vw,680px);margin:0 2vw 28px;padding:clamp(54px,8vw,100px) 5%;border:1px solid var(--linea);border-radius:22px;text-align:center;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:18px;color:#fff;background:#230507}
.close-video{position:absolute;inset:0;z-index:-2;width:100%;height:100%;object-fit:cover;object-position:center 48%;}
.close-shade{position:absolute;inset:0;z-index:-1;background:transparent;pointer-events:none}
.close .draw{position:relative;z-index:1;flex:none;margin:0;opacity:.9}
.close-brand{position:relative;z-index:1;display:flex;align-items:center;justify-content:center;gap:14px;margin-bottom:8px;filter:drop-shadow(0 5px 18px rgba(0,0,0,.35))}
.close-brand img{object-fit:contain;filter:brightness(0) invert(1)}
.close-brand .close-symbol{width:clamp(34px,5vw,54px);height:clamp(34px,5vw,54px)}
.close-brand .close-wordmark{width:clamp(130px,19vw,220px);max-height:44px}
.close-kicker{position:relative;z-index:1;font-size:11px;font-weight:700;letter-spacing:.24em;text-transform:uppercase;color:rgba(255,255,255,.82)}
.close .draw path{stroke:#FF625B}
.close h2{position:relative;z-index:1;color:#fff;text-shadow:0 8px 35px rgba(0,0,0,.42)}
.close h2 span{color:transparent;-webkit-text-stroke:2px #FF625B;text-shadow:none}
.close h2:hover span{color:#FF625B}
.close .pill{position:relative;z-index:1;background:#A00005;color:#fff;box-shadow:0 8px 30px rgba(80,0,4,.32)}
.close .pill b{background:#fff;color:#A00005}
.close .pill:hover{background:#E83B36;color:#fff}
.close .pill:hover b{background:#fff;color:#A00005}
.draw{width:100%;height:80px;margin-bottom:14px;overflow:visible}
.draw path{fill:none;stroke:var(--accent);stroke-width:2;stroke-dasharray:1;stroke-dashoffset:1;vector-effect:non-scaling-stroke}
.close h2{font-size:clamp(36px,8.4vw,116px);font-stretch:120%;font-weight:800;letter-spacing:-.055em;line-height:.92;text-transform:uppercase}
.close h2 span{display:block;color:transparent;-webkit-text-stroke:2px #FF625B;transition:color .5s}
.close h2:hover span{color:var(--accent)}
footer{border-top:1px solid var(--linea);padding:24px 5%;display:flex;justify-content:space-between;align-items:center;gap:20px;flex-wrap:wrap}
.fb{font-size:20px;font-weight:900;letter-spacing:-.04em}.fl{display:flex;gap:22px}.fl a:hover{color:#A00005}
[data-theme=dark] .fl a:hover{color:var(--accent-hi)}
.js .rv{opacity:0;transform:translateY(24px);transition:opacity 1s var(--ease),transform 1s var(--ease);transition-delay:calc(var(--d,0)*100ms)}
.js .rv.in{opacity:1;transform:none}
.prod.rv{transition:opacity 1s var(--ease),transform 1s var(--ease),box-shadow .6s var(--ease),border-color .4s;transition-delay:calc(var(--d,0)*90ms),calc(var(--d,0)*90ms),0s,0s}
.prod[hidden]{display:none}
.ent{animation:pin .7s var(--ease) calc(var(--k,0)*60ms) backwards}
@keyframes pin{from{opacity:0;transform:translateY(18px)}}
.pi{cursor:zoom-in}
.chips{display:flex;gap:8px;flex-wrap:wrap}
.chips button{padding:9px 16px;border:1px solid var(--linea);border-radius:99px;font-size:12px;font-weight:600;transition:background .3s,color .3s,border-color .3s,transform .3s}
.chips button:hover{border-color:var(--negro)}
.chips button[aria-pressed=true]{background:var(--btn);color:var(--btn-tx);border-color:transparent}
.curtain{position:fixed;inset:0;z-index:200;background:var(--tape-bg);display:grid;place-items:center;clip-path:inset(0 0 100% 0);pointer-events:none}
.js .curtain{clip-path:inset(0);animation:cv 0s 6s forwards}
@keyframes cv{to{clip-path:inset(0 0 100% 0)}}
.curtain img{width:56px;height:56px;object-fit:contain;filter:var(--tape-logo)}
.hr{display:flex;align-items:center;gap:8px}
.burger{display:none;width:40px;height:40px;border:1px solid var(--linea);border-radius:50%;place-items:center;align-content:center;gap:5px}
.burger i{display:block;width:16px;height:1.5px;background:var(--negro);transition:transform .5s var(--ease)}
.menu-open .burger i:first-child{transform:translateY(3.25px) rotate(45deg)}
.menu-open .burger i:last-child{transform:translateY(-3.25px) rotate(-45deg)}
.menu{position:fixed;inset:0;z-index:45;display:none;flex-direction:column;justify-content:center;gap:4px;padding:90px 8% 40px;background:var(--arena);clip-path:inset(0 0 100% 0);visibility:hidden;transition:clip-path .7s var(--ease),visibility 0s .7s}
.menu a{font-size:clamp(40px,12vw,72px);font-stretch:118%;font-weight:800;letter-spacing:-.04em;text-transform:uppercase;line-height:1.05;opacity:0;transform:translateY(30px);transition:opacity .6s,transform .8s var(--ease),color .3s}
.menu a.on{color:#A00005}[data-theme=dark] .menu a.on{color:var(--accent-hi)}
.menu p{margin-top:22px;color:var(--gris)}
.menu-open .menu{clip-path:inset(0);visibility:visible;transition:clip-path .7s var(--ease),visibility 0s}
.menu-open .menu a{opacity:1;transform:none;transition-delay:calc(var(--i)*70ms + .25s)}
.menu-open header{transform:none!important}.menu-open .top{opacity:0;pointer-events:none}
html.lock{overflow:hidden}
.top{position:fixed;right:clamp(12px,2vw,24px);bottom:clamp(12px,2vw,24px);z-index:60;display:flex;align-items:center;gap:10px;padding:5px 5px 5px 16px;border:1px solid var(--linea);border-radius:99px;background:color-mix(in srgb,var(--arena) 78%,transparent);backdrop-filter:blur(14px);-webkit-backdrop-filter:blur(14px);font-size:12px;font-weight:600;opacity:0;transform:translateY(16px);pointer-events:none;transition:opacity .5s var(--ease),transform .5s var(--ease)}
.top.on{opacity:1;transform:none;pointer-events:auto}
.top b{display:grid;place-items:center;width:30px;height:30px;border-radius:50%;background:var(--btn);color:var(--btn-tx)}
.chips button:active,.buy:active,.top:active{transform:scale(.97)}
#viewer{border:0;padding:0;width:100vw;max-width:none;height:100dvh;max-height:none;overflow:hidden;background:color-mix(in srgb,var(--arena) 94%,transparent);color:var(--negro);backdrop-filter:blur(18px);-webkit-backdrop-filter:blur(18px);opacity:0;transition:opacity .45s var(--ease)}
#viewer.show{opacity:1}#viewer::backdrop{background:rgba(0,0,0,.25)}
.vbox{position:relative;height:100%;display:grid;grid-template-rows:minmax(0,1fr) auto;gap:16px;padding:clamp(16px,3vw,36px)}
.vimg{display:grid;place-items:center;min-height:0;touch-action:pan-y;user-select:none}
.vimg img{max-width:100%;max-height:100%;object-fit:contain;border-radius:20px;transform:scale(.94);opacity:0;transition:transform .8s var(--ease),opacity .6s}
#viewer.show .vimg img{transform:none;opacity:1}
.vx,.vpv,.vnx{position:absolute;z-index:3;width:44px;height:44px;border-radius:50%;border:1px solid var(--linea);background:color-mix(in srgb,var(--arena) 70%,transparent);backdrop-filter:blur(10px);font-size:22px;line-height:1;display:grid;place-items:center;transition:background .3s,color .3s}
.vx{top:clamp(16px,3vw,36px);right:clamp(16px,3vw,36px)}
.vpv,.vnx{top:50%;margin-top:-22px}.vpv{left:clamp(10px,2vw,28px)}.vnx{right:clamp(10px,2vw,28px)}
.vx:hover,.vpv:hover,.vnx:hover{background:var(--accent-hi);color:var(--accent-ink)}
.vcap{display:flex;align-items:center;justify-content:space-between;gap:16px;flex-wrap:wrap}.vcap .buy{padding:14px 26px;margin:0}
.vn1{font-size:clamp(15px,2vw,20px);font-weight:800;letter-spacing:-.02em}.vn2{color:var(--gris);margin-top:4px}
@media(max-width:1024px){.cut{width:min(74%,780px);height:70%}.copy{max-width:210px}}
::view-transition-old(root),::view-transition-new(root){animation:none;mix-blend-mode:normal}
::view-transition-new(root){z-index:2}
.tf *{transition:background-color .4s,color .4s,border-color .4s,filter .4s!important}
@media(max-width:1000px){.prods{grid-template-columns:repeat(2,1fr)}}@media(max-width:900px){.grid3{grid-template-columns:1fr}.man{grid-template-columns:1fr;gap:18px}.mside{position:static}.mark{width:84px}.meta{display:none}}
@media(max-width:768px){
header{height:62px}nav{display:none}.burger{display:grid}.menu{display:flex}.b-w{width:90px}
.hero{height:auto;min-height:660px;margin:8px 8px 0;padding:18px 16px}
.grid-lines{background-size:33.33% 25%}.grid-marks{display:none}
.stage{position:relative;inset:auto;flex:1;min-height:420px}
.title{font-size:clamp(54px,20vw,110px)}
.cut{width:100%;height:390px;margin-bottom:4px}
.copy{position:relative;left:0;bottom:auto;max-width:none;margin-top:18px}
.side,.badge,.hero-chevrons{display:none}.hero-bot{margin-top:14px}
.sh{flex-direction:column;align-items:flex-start;gap:8px}footer{flex-direction:column;text-align:center}}
@media(max-width:600px){.close{min-height:480px;padding:64px 6%}.close-brand{gap:10px}.close-brand .close-wordmark{width:142px}.close h2{font-size:clamp(34px,10vw,58px)}.shop:before{background-size:33.33% 130px}.prods{display:flex;overflow-x:auto;scroll-snap-type:x mandatory;gap:12px;margin:0 -5vw;padding:4px 5vw 14px;scrollbar-width:none;perspective:none}.prods::-webkit-scrollbar{display:none}.prod{flex:0 0 84%;scroll-snap-align:center}.prods .prod.rv{opacity:1;transform:none}.chips{flex-wrap:nowrap;overflow-x:auto;max-width:100%;scrollbar-width:none}.chips button{flex:none}}
@media(max-width:480px){.tg span{display:none}}
@media(prefers-reduced-motion:reduce){*,*:before,*:after{animation:none!important;transition:none!important}.ch,.cut img{transform:none!important;opacity:1!important;filter:none!important}.js .rv{opacity:1;transform:none}.curtain{display:none}}


/* AJUSTE EDITORIAL OUTLINE — escala del landing y cierre audiovisual */
@media(min-width:769px){
  .cut{width:min(82%,1120px);height:91%;margin-bottom:12px}
}
@media(min-width:1025px){
  .cut{width:min(84%,1180px);height:94%;margin-bottom:4px}
}
@media(max-width:1024px) and (min-width:769px){
  .cut{width:min(80%,900px);height:84%;margin-bottom:10px}
}
@media(max-width:768px){
  .cut{width:min(112%,620px);height:440px;margin-bottom:0;}
  .stage{min-height:455px;overflow:visible}
}
@media(max-width:600px){
  .hero{min-height:700px}
  .cut{width:min(116%,560px);height:420px;margin-left:-8%;}
  .stage{min-height:430px;}
}

.close{
  min-height:clamp(520px,72vw,790px);
  margin:0 2vw 28px;
  padding:clamp(24px,3.2vw,48px) clamp(22px,4vw,64px);
  border-radius:8px;
  background:#080808;
  color:#fff;
  display:flex;
  align-items:stretch;
  justify-content:space-between;
  text-align:left;
  gap:0;
}
.close-video{
  z-index:-2;
  object-fit:cover;
  object-position:center center;
  filter:none!important;
}
.close-shade{
  z-index:-1;
  background:transparent;
  pointer-events:none;
}
.close-topline,.close-bottomline{
  position:relative;
  z-index:2;
  display:flex;
  align-items:center;
  justify-content:space-between;
  gap:18px;
  width:100%;
  color:#fff;
  font-family:Helvetica,Arial,sans-serif;
  font-size:10px;
  font-weight:700;
  letter-spacing:.2em;
  text-transform:uppercase;
}
.close-topline{align-self:flex-start;}
.close-center{
  position:relative;
  z-index:2;
  display:flex;
  flex:1;
  flex-direction:column;
  align-items:center;
  justify-content:center;
  gap:18px;
  padding:36px 0;
}
.close-brand{
  display:flex;
  flex-direction:column;
  align-items:center;
  justify-content:center;
  gap:14px;
  margin:0;
  filter:drop-shadow(0 2px 12px rgba(0,0,0,.18));
}
.close-brand img{object-fit:contain;filter:brightness(0) invert(1);}
.close-brand .close-symbol{width:clamp(48px,6vw,82px);height:clamp(48px,6vw,82px);}
.close-brand .close-wordmark{width:clamp(220px,34vw,430px);max-height:110px;}
.close-kicker{
  margin:0;
  color:rgba(255,255,255,.94);
  font-family:Helvetica,Arial,sans-serif;
  font-size:clamp(10px,1vw,13px);
  font-weight:500;
  letter-spacing:.34em;
  line-height:1.5;
  text-align:center;
}
.close-bottomline{align-self:flex-end;}
.close-bottomline p{margin:0;color:#fff;font-size:10px;letter-spacing:.2em;}
.close-contact{
  display:inline-flex;
  align-items:center;
  gap:12px;
  color:#fff;
  text-decoration:none;
  border-bottom:1px solid rgba(255,255,255,.72);
  padding:0 0 7px;
  transition:opacity .25s ease;
}
.close-contact:hover{opacity:.68;}
.close-contact span{font-size:15px;line-height:1;}
@media(max-width:600px){
  .close{min-height:560px;padding:22px 18px;border-radius:6px;}
  .close-topline,.close-bottomline{font-size:8px;letter-spacing:.12em;gap:10px;}
  .close-topline span:last-child{text-align:right;}
  .close-brand{gap:12px;}
  .close-brand .close-symbol{width:54px;height:54px;}
  .close-brand .close-wordmark{width:min(76vw,300px);max-height:76px;}
  .close-kicker{font-size:9px;letter-spacing:.22em;}
  .close-bottomline p{max-width:62%;font-size:8px;line-height:1.6;}
}

</style>
</head>
<body>
<div id="bar"></div>
<div class="curtain" id="curtain" aria-hidden="true"><img src="IMAGENES/LOGO%20NREGRO@2x.png" alt=""></div>
<header>
  <a href="#home" class="brand"><img src="IMAGENES/LOGO%20NREGRO@2x.png" alt="" class="b-i"><img src="IMAGENES/LOGOTIPO%20NEGRO@2x.png" alt="OUTLINE" class="b-w"></a>
  <nav><a href="#home">Inicio</a><a href="#productos">Productos</a><a href="#nosotros">Nosotros</a><a href="#contact">Contacto</a></nav>
  <div class="hr"><button class="tg" id="tg" type="button" aria-label="Cambiar entre modo claro y oscuro"><i></i><span id="tl">Oscuro</span></button><button class="burger" id="burger" type="button" aria-label="Abrir menú" aria-expanded="false" aria-controls="menu"><i></i><i></i></button></div>
</header>
<div class="menu" id="menu"><a href="#home" style="--i:0">Inicio</a><a href="#productos" style="--i:1">Productos</a><a href="#nosotros" style="--i:2">Nosotros</a><a href="#contact" style="--i:3">Contacto</a><p class="lb">Independent Streetwear — 2026</p></div>

<main>
<section class="hero" id="home">
  <div class="hero-bg"><div class="glow" data-d="18"></div><div class="grid-lines" aria-hidden="true"></div><div class="grid-marks" aria-hidden="true"><i class="m1"></i><i class="m2"></i><i class="m3"></i><i class="m4"></i></div></div>
  <div class="hero-chevrons" aria-hidden="true">»»</div>
  <div class="hero-top lb"><span>Independent Streetwear</span><span class="meta">Colección 001 — 2026</span></div>
  <div class="stage">
    <h1 class="title" data-d="12" data-s=".1" aria-label="OUTLINE">
      <span class="tl t-out" data-t="OUTLINE" aria-hidden="true"></span>
      <span class="tl t-fill" data-t="OUTLINE" aria-hidden="true"></span>
    </h1>
    <div class="cut" data-d="34" data-s="-.06"><img src="IMAGENES/prendas-outline.png" alt="Prendas de la colección OUTLINE" fetchpriority="high"></div>
  </div>
  <div class="copy rv" style="--d:6">
    <p class="eb lb">Nuevo capítulo · Drop 001</p>
    <p>No hay una sola forma. No estamos aquí para seguir una línea, sino para construir la nuestra.</p>
    <a href="#productos" class="pill mag">Ver colección <b>→</b></a>
  </div>
  <div class="side lb">Beyond the outline</div>
  <div class="badge"><svg viewBox="0 0 120 120" aria-hidden="true"><defs><path id="c" d="M60,60 m-44,0 a44,44 0 1,1 88,0 a44,44 0 1,1 -88,0"/></defs><text font-size="9.5" font-weight="700" fill="currentColor"><textPath href="#c" textLength="270" lengthAdjust="spacing">OUTLINE® • CREA TU PROPIA LÍNEA • </textPath></text></svg><img src="IMAGENES/LOGO%20NREGRO@2x.png" alt=""></div>
  <div class="hero-bot lb"><span>Define quién eres</span><span class="meta">OUTLINE® — Est. 2026</span></div>
</section>

<div class="tape" aria-hidden="true"><div class="tt">
  <div class="grp">
    <img src="IMAGENES/LOGO%20NREGRO@2x.png" alt=""><span>OUTLINE®</span>
    <img src="IMAGENES/LOGO%20NREGRO@2x.png" alt=""><span>CREA TU PROPIA LÍNEA</span>
    <img src="IMAGENES/LOGO%20NREGRO@2x.png" alt=""><span>DROP 001</span>
    <img src="IMAGENES/LOGO%20NREGRO@2x.png" alt=""><span>CONCEPTOS DE VIDA</span>
  </div>
</div></div>

<section class="sec shop" id="productos">
  <div class="sh rv">
    <div><h2>Colección 001</h2><p class="lb">Drop 001 · 08 piezas para explorar</p></div>
    <div class="chips" id="chips"><button type="button" data-t="all" aria-pressed="true">Todo</button><button type="button" data-t="Buzos" aria-pressed="false">Buzos</button><button type="button" data-t="Hoodies" aria-pressed="false">Hoodies</button><button type="button" data-t="Camisetas" aria-pressed="false">Camisetas</button></div>
  </div>
  <div class="prods" id="prods"></div>
</section>

<section class="sec man" id="nosotros">
  <aside class="mside rv"><div class="mark"><img src="IMAGENES/LOGO%20NREGRO@2x.png" alt="OUTLINE®"></div><p class="lb">Nuestra filosofía</p><p class="cap lb">Independent Streetwear<br>Est. 2026</p></aside>
  <div>
    <h2 class="words">No estamos aquí para seguir. <span class="hl">Creamos nuestra propia línea.</span></h2>
    <p class="rv">OUTLINE nace como una propuesta independiente de indumentaria urbana, hecha para quienes prefieren construir su identidad antes que copiar moldes. Como parte de nuestra originalidad, <strong>cada prenda lleva un concepto de vida distinto</strong>: descubre el tuyo en cada drop.</p>
  </div>
</section>

<section class="sec" style="border-bottom:1px solid var(--linea)">
  <div class="grid3 rv">
    <article class="card"><h3>Sé tú.</h3><p>Tu identidad no se copia. Se construye, se explora y se muestra sin pedir permiso.</p></article>
    <article class="card"><h3>Rompe las reglas.</h3><p>No existe una sola forma de crear, vestir o existir. Toma tus propias decisiones.</p></article>
    <article class="card"><h3>Conceptos de vida.</h3><p>Cada pieza cuenta una historia y una forma de ver el mundo. Descubre el significado detrás de cada una.</p></article>
  </div>
</section>

<section class="sec close" id="close" aria-label="OUTLINE — Independent Streetwear">
  <video class="close-video" autoplay muted loop playsinline preload="metadata" aria-hidden="true">
    <source src="VIDEOS/product_ad_reel_02.mp4" type="video/mp4">
  </video>
  <div class="close-shade" aria-hidden="true"></div>
  <div class="close-topline lb"><span>INDEPENDENT STREETWEAR</span><span>EST. 2026&nbsp; / &nbsp;SOACHA, COLOMBIA</span></div>
  <div class="close-center">
    <div class="close-brand" aria-label="OUTLINE">
      <img class="close-symbol" src="IMAGENES/LOGO%20NREGRO@2x.png" alt="">
      <img class="close-wordmark" src="IMAGENES/LOGOTIPO%20NEGRO@2x.png" alt="OUTLINE">
    </div>
    <p class="close-kicker">WE CREATE OUR OWN LINE.</p>
  </div>
  <div class="close-bottomline lb">
    <p>NO HAY UNA SOLA FORMA DE VIVIR.</p>
    <a class="close-contact wa" target="_blank" rel="noopener noreferrer">CONTACTO <span>↗</span></a>
  </div>
</section>
</main>

<footer id="contact">
  <span class="fb">OUTLINE®</span>
  <span class="lb">Independent Streetwear — 2026</span>
  <div class="fl lb">
    <a href="#productos">Productos</a>
    <a class="wa" target="_blank" rel="noopener noreferrer">WhatsApp</a>
    <a href="https://www.instagram.com/ins_andress/" target="_blank" rel="noopener noreferrer">@ins_andress</a>
    <a href="#home">Subir</a>
  </div>
</footer>

<button class="top" id="top" type="button" aria-label="Volver al inicio"><span id="where">Inicio</span><b>↑</b></button>

<dialog id="viewer" aria-label="Vista ampliada del producto"><div class="vbox">
  <button class="vx" type="button" aria-label="Cerrar">×</button>
  <div class="vimg"><img alt=""></div>
  <button class="vpv" type="button" aria-label="Anterior">‹</button><button class="vnx" type="button" aria-label="Siguiente">›</button>
  <div class="vcap"><div><p class="vn1"></p><p class="vn2 lb"></p></div><span class="vct lb"></span><a class="buy" target="_blank" rel="noopener noreferrer">Pedir por WhatsApp</a></div>
</div></dialog>

<script>
(()=>{
const $=(s,c=document)=>c.querySelector(s),$$=(s,c=document)=>[...c.querySelectorAll(s)];
const root=document.documentElement,reduce=matchMedia('(prefers-reduced-motion:reduce)').matches;
const WHATSAPP='573176880996';
const clamp=(v,a,b)=>Math.min(b,Math.max(a,v));

/* ====== PRODUCTOS ======
   n: nombre · c: color · p: precio · img: archivo (sin extensión)
   s: composición corta · d: descripción · f: detalles [título, texto] · k: cuidados */
const PRODUCTS=[
{n:'Buzo Polo Oversize "Copenhagen Denmark"',c:'Rojo terracota',p:85000,img:'producto-01',t:'Buzos',s:'56% algodón peinado · 44% poliéster · 3% elastano',
 d:'Eleva tu estilo diario con este buzo de corte relajado en un vibrante rojo terracota. Combina la comodidad de una sudadera clásica con un cuello tipo polo abierto en V. En el pecho luce un estampado tipográfico de inspiración universitaria con la leyenda "Copenhagen Denmark" en contraste blanco/crema.',
 f:[['Diseño','Cuello camisero/polo con abertura en V, hombros caídos, puños y pretina acanalados (rib) para un ajuste perfecto.'],['Estilo','Urbano / Casual / Streetwear.'],['Tela','56% algodón peinado y 44% poliéster, con 3% de elastano: flexibilidad, suavidad al tacto y no pierde su forma con el uso.']],
 k:['Lavar a máquina con agua fría y colores similares.','No usar blanqueador.','Secar a la sombra para conservar la intensidad del color.']},
{n:'Buzo Half-Zip Oversize "Underground Collage"',c:'Blanco hueso',p:88000,img:'producto-02',t:'Buzos',s:'65% poliéster · 35% algodón',
 d:'Una pieza streetwear auténtica y llena de carácter. Silueta oversize en blanco hueso, con cuello alto y media cremallera metálica para llevar abierto o cerrado. El frente presenta un collage de alto impacto: fotografías en blanco y negro estilo polaroid, tipografía editorial, ilustraciones botánicas, un emblema ecuestre con estrellas y detalles caligráficos en rojo bajo la leyenda "Underground".',
 f:[['Diseño','Cuello alto con media cremallera metálica, hombros caídos, puños y pretina en tejido acanalado (rib).'],['Estilo','Streetwear / Urbano / Gráfico vintage.'],['Tela','65% poliéster y 35% algodón: durabilidad, retención del color y caída estructurada sin perder suavidad.']],
 k:['Lavar al revés en ciclo suave con agua fría para proteger el estampado.','No usar blanqueador ni secadora.','Planchar a baja temperatura evitando el contacto directo con los gráficos.']},
{n:'Buzo Half-Zip Oversize "Faith Dragon"',c:'Negro lavado',p:89900,img:'producto-03',t:'Buzos',s:'65% poliéster · 35% algodón',
 d:'Impón presencia con una estética streetwear oscura y sofisticada. Corte oversize en negro lavado, con cuello tipo polo y media cremallera metálica. En el frente resalta un estampado en blanco/crema con un dragón serpenteante, tipografía caligráfica "Faith", destellos estelares y detalles editoriales.',
 f:[['Diseño','Cuello polo con media cremallera metálica, hombros caídos, puños y pretina acanalados (rib).'],['Estilo','Streetwear / Urbano / Dark vintage.'],['Tela','65% poliéster y 35% algodón: caída firme, gran durabilidad y suavidad sobre la piel.']],
 k:['Lavar al revés en ciclo suave con agua fría para conservar el acabado lavado.','No usar blanqueador ni secadora.','Secar a la sombra y planchar a baja temperatura sin tocar el diseño.']},
{n:'Buzo Half-Zip Oversize "Faith Red Dragon"',c:'Blanco hueso',p:88000,img:'producto-04',t:'Buzos',s:'65% poliéster · 35% algodón',
 d:'Lleva el streetwear al siguiente nivel con una combinación gráfica audaz. Corte oversize en blanco hueso, con cuello alto y media cremallera metálica. Su estampado fusiona un imponente dragón rojo vibrante, un escorpión en contraste oscuro, la tipografía "Faith" en negro desgastado con destello estelar y un emblema ecuestre rodeado de estrellas en el pecho.',
 f:[['Diseño','Cuello alto con media cremallera metálica, hombros caídos, puños y pretina acanalados (rib).'],['Estilo','Streetwear / Urbano / Gráfico statement.'],['Tela','65% poliéster y 35% algodón: caída firme, excelente durabilidad del estampado y suavidad al tacto.']],
 k:['Lavar al revés en ciclo suave con agua fría para proteger el estampado y mantener el blanco impecable.','No usar blanqueador ni secadora.','Secar a la sombra y planchar a baja temperatura sin tocar los gráficos.']},
{n:'Buzo Polo Oversize "London City"',c:'Azul cielo',p:85000,img:'producto-05',t:'Buzos',s:'56% algodón peinado · 44% poliéster · 3% elastano',
 d:'Un básico limpio con aire europeo para tu rotación diaria. Silueta oversize en azul cielo, con cuello polo abierto en V que combina con jeans rectos o pantalones cargo. En el pecho lleva dos detalles discretos en contraste oscuro: la tipografía "London City – United Kingdom / Timeless Attitude" y un escudo con caballo.',
 f:[['Diseño','Cuello polo sin botones, manga caída con costura raglán, puños y pretina acanalados (rib) que sostienen la forma.'],['Estilo','Casual / Streetwear limpio / Preppy moderno.'],['Tela','56% algodón peinado y 44% poliéster, con 3% de elastano: suave, flexible y con buena recuperación tras el uso.']],
 k:['Lavar a máquina con agua fría y prendas de tonos similares.','Evitar blanqueadores y secadora.','Secar a la sombra para conservar el azul y los estampados.']},
{n:'Hoodie Zip-Up Oversize "Colombia" Alto Relieve',c:'Café oscuro',p:88000,img:'producto-06',t:'Hoodies',s:'99% poliéster · 1% elastano',
 d:'Una pieza esencial que combina versatilidad, textura y diseño limpio con identidad propia. Hoodie abierto oversize en café oscuro, con cierre frontal completo y capota amplia de doble cuerpo. Su protagonista es la tipografía "Colombia" en crema/hueso a lo largo de la manga izquierda, con acabado en alto relieve que aporta volumen y textura.',
 f:[['Diseño','Cremallera completa en tono oscuro, capota estructurada, bolsillos tipo canguro, hombros caídos, puños y pretina acanalados (rib).'],['Estampado','Tipografía caligráfica "Colombia" en la manga izquierda, en alto relieve de alta durabilidad.'],['Estilo','Streetwear / Urbano / Minimalista con carácter.'],['Tela','99% poliéster y 1% elastano: ligera, resistente a las arrugas, de secado rápido y con la elasticidad justa.']],
 k:['Lavar al revés con agua fría en ciclo delicado para proteger el alto relieve.','No usar blanqueador ni secadora.','Secar a la sombra y no planchar directamente sobre el estampado.']},
{n:'Camiseta Oversize "It Is Finished"',c:'Negro',p:50000,img:'producto-07',t:'Camisetas',s:'80% algodón · 15% poliéster · 5% spandex',
 d:'Camiseta streetwear con mensaje potente y diseño de doble vista. Silueta oversize / boxy fit en negro profundo: frente minimalista con destellos estelares blancos y, en la espalda, un estampado protagonista con la frase "It is FINISHED.", acompañada de "Debt paid in full forever" y "The ultimate victory".',
 f:[['Diseño','Corte oversize con hombros caídos, mangas amplias al codo y cuello redondo acanalado (rib) grueso.'],['Estampado','Gráfico frontal minimalista y estampado de gran formato en la espalda, en blanco de alta definición.'],['Estilo','Streetwear / Urbano / Gráfico statement.'],['Tela','80% algodón, 15% poliéster y 5% spandex: fresca, suave, con excelente caída y elasticidad que evita deformaciones.']],
 k:['Lavar al revés con agua fría y colores oscuros similares.','No usar blanqueador ni secadora.','Secar a la sombra y planchar al revés a baja temperatura, sin tocar el estampado.']},
{n:'Camiseta Boxy Fit "Cybersigilism & Kanji"',c:'Negro lavado',p:50000,img:'producto-08',t:'Camisetas',s:'80% algodón · 15% poliéster · 5% spandex',
 d:'Silueta cuadrada y moderna (boxy fit) con acabado lavado estilo vintage. El frente lleva un gráfico abstracto tipo cybersigilism en blanco, microtipografía editorial y un símbolo ® en el borde inferior izquierdo. En la espalda, una columna vertical de caracteres orientales (凡事發生皆有其理, "Todo sucede por una razón").',
 f:[['Diseño','Boxy fit: más ancha de pecho y ligeramente más corta, hombros caídos, mangas amplias y cuello redondo acanalado (rib) grueso.'],['Estampado','Gráfico frontal cybersigilism y caligrafía vertical en la espalda, en blanco de alta definición.'],['Estilo','Streetwear / Dark vintage / Urbano contemporáneo.'],['Tela','80% algodón, 15% poliéster y 5% spandex: fresca, suave y estructurada, mantiene su corte con el uso.']],
 k:['Lavar al revés con agua fría y colores oscuros similares para conservar el lavado.','No usar blanqueador ni secadora.','Secar a la sombra y planchar al revés a baja temperatura, sin tocar los gráficos.']}
];
const fmt=n=>'$'+n.toLocaleString('es-CO'),esc=s=>s.replace(/"/g,'&quot;');
$('#prods').innerHTML=PRODUCTS.map((x,i)=>`
<article class="prod rv" data-t="${x.t}" data-i="${i}" style="--d:${i%4}">
  <div class="pi" role="button" tabindex="0" aria-label="Ampliar ${esc(x.n)}"><img src="IMAGENES/PRODUCTOS/${x.img}.png" alt="${esc(x.n)} — ${x.c}" loading="lazy" onerror="this.onerror=null;this.src=this.src.replace('.png','.jpg')"></div>
  <div class="pinfo"><div><h3 class="pn">${x.n}</h3><p class="pc">${x.c}</p></div><span class="pp">${fmt(x.p)}<small>COP</small></span></div>
  <p class="comp">${x.s}</p>
  <button class="more" type="button" aria-expanded="false" aria-controls="d${i}"><span>Ver más detalles</span><i></i></button>
  <div class="det" id="d${i}"><div class="dw"><div class="di">
    <div class="seg" role="tablist"><span class="thumb"></span><button type="button" role="tab" aria-selected="true">Descripción</button><button type="button" role="tab" aria-selected="false">Detalles</button><button type="button" role="tab" aria-selected="false">Cuidados</button></div>
    <div class="tp on">${x.d}</div>
    <div class="tp"><ul>${x.f.map(f=>`<li><b>${f[0]}</b>${f[1]}</li>`).join('')}</ul></div>
    <div class="tp cu"><ul>${x.k.map(k=>`<li>${k}</li>`).join('')}</ul></div>
  </div></div></div>
  <a class="buy" target="_blank" rel="noopener noreferrer" href="https://wa.me/${WHATSAPP}?text=${encodeURIComponent(`Hola OUTLINE® 👋 Quiero pedir: ${x.n} – ${x.c} (${fmt(x.p)} COP)`)}">Pedir por WhatsApp</a>
</article>`).join('');

/* Desplegar / contraer (solo una ficha abierta a la vez) */
$$('.prod').forEach(card=>{
  const btn=$('.more',card),lbl=$('span',btn);
  btn.addEventListener('click',()=>{
    const open=!card.classList.contains('open');
    $$('.prod.open').forEach(o=>{o.classList.remove('open');$('.more',o).setAttribute('aria-expanded','false');$('.more span',o).textContent='Ver más detalles'});
    if(open){card.classList.add('open');btn.setAttribute('aria-expanded','true');lbl.textContent='Ver menos'}
  });
  const tabs=$$('.seg button',card),panes=$$('.tp',card),seg=$('.seg',card);
  tabs.forEach((t,i)=>t.addEventListener('click',()=>{
    seg.style.setProperty('--i',i);
    tabs.forEach((b,j)=>b.setAttribute('aria-selected',j===i));
    panes.forEach((p,j)=>p.classList.toggle('on',j===i));
  }));
});

/* ===== Entrada, transiciones, menú, filtros y visor ===== */
const sleep=ms=>new Promise(r=>setTimeout(r,ms));
const curtain=$('#curtain'),cards=$$('.prod'),topBtn=$('#top'),pimgs=$$('.pi img'),EASE='cubic-bezier(.76,0,.24,1)';
const labels={home:'Inicio',productos:'Productos',nosotros:'Nosotros',contact:'Contacto'},where=$('#where');
const setActive=id=>{$$('nav a,.menu a').forEach(a=>a.classList.toggle('on',a.getAttribute('href')==='#'+id));where.textContent=labels[id]||where.textContent};

(async()=>{
  if(reduce){curtain.style.clipPath='inset(0 0 100% 0)';$('.hero').classList.add('go');return}
  await Promise.race([new Promise(r=>document.readyState==='complete'?r():addEventListener('load',r)),sleep(2200)]);
  await sleep(250);$('.hero').classList.add('go');
  curtain.animate([{clipPath:'inset(0 0 0 0)'},{clipPath:'inset(0 0 100% 0)'}],{duration:900,delay:120,easing:EASE,fill:'forwards'});
})();

let busy=false;
async function go(sel){
  const t=$(sel);if(!t)return;
  root.classList.remove('menu-open','lock');$('#burger').setAttribute('aria-expanded','false');
  if(reduce){t.scrollIntoView({behavior:'auto'});return}
  if(busy)return;busy=true;
  await curtain.animate([{clipPath:'inset(100% 0 0 0)'},{clipPath:'inset(0 0 0 0)'}],{duration:480,easing:EASE,fill:'forwards'}).finished;
  t.scrollIntoView({behavior:'instant',block:'start'});lastY=scrollY;head.classList.remove('hide');
  await sleep(120);
  await curtain.animate([{clipPath:'inset(0 0 0 0)'},{clipPath:'inset(0 0 100% 0)'}],{duration:620,easing:EASE,fill:'forwards'}).finished;
  history.replaceState(null,'',sel==='#home'?location.pathname:sel);busy=false;
}
$$('a[href^="#"]').forEach(a=>a.addEventListener('click',e=>{e.preventDefault();go(a.getAttribute('href'))}));
topBtn.addEventListener('click',()=>go('#home'));
$('#burger').addEventListener('click',e=>{const o=root.classList.toggle('menu-open');root.classList.toggle('lock',o);e.currentTarget.setAttribute('aria-expanded',o)});
matchMedia('(min-width:769px)').addEventListener('change',e=>{if(e.matches)root.classList.remove('menu-open','lock')});

/* Filtros de la colección */
$('#chips').addEventListener('click',e=>{
  const b=e.target.closest('button');if(!b)return;
  $$('#chips button').forEach(x=>x.setAttribute('aria-pressed',x===b));
  $$('.prod.open .more').forEach(m=>m.click());
  let k=0;
  cards.forEach(p=>{const ok=b.dataset.t==='all'||p.dataset.t===b.dataset.t;p.hidden=!ok;if(ok){p.classList.add('in');p.style.setProperty('--k',k++);p.classList.remove('ent');void p.offsetWidth;p.classList.add('ent')}});
});

/* Visor de producto: flechas, teclado y deslizar con el dedo */
const V=$('#viewer'),vimg=$('.vimg img',V),vlist=()=>cards.filter(c=>!c.hidden);
let vc=null;
function vfill(c){
  vc=c;const x=PRODUCTS[+c.dataset.i],l=vlist();
  vimg.src=$('.pi img',c).src;vimg.alt=x.n;
  $('.vn1',V).textContent=x.n;$('.vn2',V).textContent=x.c+' · '+fmt(x.p)+' COP';
  $('.vct',V).textContent=String(l.indexOf(c)+1).padStart(2,'0')+' / '+String(l.length).padStart(2,'0');
  $('.buy',V).href=$('.buy',c).href;
}
function vopen(c){vfill(c);V.showModal();root.classList.add('lock');requestAnimationFrame(()=>V.classList.add('show'))}
function vclose(){V.classList.remove('show');setTimeout(()=>{V.close();root.classList.remove('lock')},reduce?0:380)}
async function vstep(d){
  const l=vlist(),n=l[(l.indexOf(vc)+d+l.length)%l.length];
  vimg.style.opacity=0;vimg.style.transform=`translateX(${-d*40}px)`;
  await sleep(reduce?0:220);vfill(n);vimg.style.transform=`translateX(${d*40}px)`;
  await sleep(40);vimg.style.opacity='';vimg.style.transform='';
}
cards.forEach(c=>{const p=$('.pi',c);p.addEventListener('click',()=>vopen(c));p.addEventListener('keydown',e=>{if(e.key==='Enter'||e.key===' '){e.preventDefault();vopen(c)}})});
V.addEventListener('cancel',e=>{e.preventDefault();vclose()});
V.addEventListener('click',e=>{if(e.target.closest('.vx')||e.target===V||e.target.classList.contains('vbox'))vclose()});
$('.vpv',V).addEventListener('click',()=>vstep(-1));$('.vnx',V).addEventListener('click',()=>vstep(1));
V.addEventListener('keydown',e=>{if(e.key==='ArrowRight')vstep(1);if(e.key==='ArrowLeft')vstep(-1)});
let sx=null;const vz=$('.vimg',V);
vz.addEventListener('pointerdown',e=>{sx=e.clientX});
vz.addEventListener('pointerup',e=>{if(sx!==null&&Math.abs(e.clientX-sx)>50)vstep(e.clientX<sx?1:-1);sx=null});

/* Tema claro/oscuro con transición circular */
const lab=$('#tl');
const setTheme=t=>{t==='dark'?root.dataset.theme='dark':delete root.dataset.theme;lab.textContent=t==='dark'?'Claro':'Oscuro'};
setTheme(root.dataset.theme==='dark'?'dark':'light');
$('#tg').addEventListener('click',e=>{
  const next=root.dataset.theme==='dark'?'light':'dark';
  try{localStorage.setItem('outline-theme',next)}catch(_){}
  if(!document.startViewTransition||reduce){root.classList.add('tf');setTheme(next);setTimeout(()=>root.classList.remove('tf'),450);return}
  const r=e.currentTarget.getBoundingClientRect(),x=e.clientX||r.left+r.width/2,y=e.clientY||r.top+r.height/2;
  const rad=Math.hypot(Math.max(x,innerWidth-x),Math.max(y,innerHeight-y));
  document.startViewTransition(()=>setTheme(next)).ready.then(()=>root.animate({clipPath:[`circle(0px at ${x}px ${y}px)`,`circle(${rad}px at ${x}px ${y}px)`]},{duration:750,easing:'cubic-bezier(.65,0,.35,1)',pseudoElement:'::view-transition-new(root)'}));
});

/* Título del hero: letra por letra */
$$('.tl').forEach(el=>{let i=0;el.innerHTML=el.dataset.t.split('|').map(l=>`<span class="ln">${l.split(' ').map(w=>`<span class="wd">${[...w].map(c=>`<span class="ch" style="--i:${i++}">${c}</span>`).join('')}</span>`).join('')}</span>`).join('')});

/* Manifiesto: palabras que se encienden con el scroll */
const wordsEl=$('.words');
(function sp(n){[...n.childNodes].forEach(c=>{if(c.nodeType===3){const f=document.createDocumentFragment();c.textContent.split(/(\s+)/).forEach(p=>{if(!p.trim()){f.append(p);return}const s=document.createElement('span');s.className='w';s.textContent=p;f.append(s)});c.replaceWith(f)}else sp(c)})})(wordsEl);
const words=$$('.w',wordsEl);

$$('.wa').forEach(a=>a.href=`https://wa.me/${WHATSAPP}`);

/* Aparición suave */
const io=new IntersectionObserver(es=>es.forEach(e=>{if(e.isIntersecting){e.target.classList.add('in');io.unobserve(e.target)}}),{threshold:.2});
$$('.rv').forEach(el=>io.observe(el));

/* Menú activo */
const so=new IntersectionObserver(es=>es.forEach(e=>{if(e.isIntersecting)setActive(e.target.id)}),{rootMargin:'-45% 0px -50% 0px'});
['home','productos','nosotros','contact'].forEach(id=>{const s=document.getElementById(id);s&&so.observe(s)});

/* Interacciones: spotlight, tilt, imán */
$$('.card').forEach(c=>{
  c.addEventListener('pointermove',e=>{const r=c.getBoundingClientRect();c.style.setProperty('--px',e.clientX-r.left+'px');c.style.setProperty('--py',e.clientY-r.top+'px');if(e.pointerType==='mouse'){c.style.setProperty('--ry',((e.clientX-r.left)/r.width-.5)*6+'deg');c.style.setProperty('--rx',(.5-(e.clientY-r.top)/r.height)*6+'deg')}});
  c.addEventListener('pointerleave',()=>{c.style.setProperty('--rx','0deg');c.style.setProperty('--ry','0deg')});
});
$$('.pi').forEach(p=>{
  p.addEventListener('pointermove',e=>{if(e.pointerType!=='mouse')return;const r=p.getBoundingClientRect();p.style.setProperty('--ry',((e.clientX-r.left)/r.width-.5)*10+'deg');p.style.setProperty('--rx',(.5-(e.clientY-r.top)/r.height)*10+'deg')});
  p.addEventListener('pointerleave',()=>{p.style.setProperty('--rx','0deg');p.style.setProperty('--ry','0deg')});
});
$$('.mag').forEach(m=>{
  m.addEventListener('pointermove',e=>{if(e.pointerType!=='mouse')return;const r=m.getBoundingClientRect();m.style.transform=`translate(${(e.clientX-r.left-r.width/2)*.2}px,${(e.clientY-r.top-r.height/2)*.3}px)`});
  m.addEventListener('pointerleave',()=>{m.style.transition='transform .6s var(--ease)';m.style.transform='';setTimeout(()=>m.style.transition='',600)});
});

/* Hero: parallax con el mouse + letras que se llenan al pasar el cursor */
const hero=$('.hero'),title=$('.title'),pars=$$('[data-d]'),shop=$('.shop');
shop.addEventListener('pointermove',e=>{if(e.pointerType!=='mouse')return;const r=shop.getBoundingClientRect();shop.style.setProperty('--shop-x',(e.clientX-r.left)+'px');shop.style.setProperty('--shop-y',(e.clientY-r.top)+'px')});
shop.addEventListener('pointerleave',()=>{shop.style.setProperty('--shop-x','50%');shop.style.setProperty('--shop-y','38%')});
let tx=0,ty=0,cx=0,cy=0,mr=0,tmr=0,hov=false;
hero.addEventListener('pointermove',e=>{
  if(e.pointerType!=='mouse')return;
  const r=hero.getBoundingClientRect(),q=title.getBoundingClientRect();
  tx=(e.clientX-r.left)/r.width-.5;ty=(e.clientY-r.top)/r.height-.5;tmr=285;hov=true;
  hero.style.setProperty('--cursor-x',(e.clientX-r.left)+'px');hero.style.setProperty('--cursor-y',(e.clientY-r.top)+'px');
  title.style.setProperty('--mx',e.clientX-q.left+'px');title.style.setProperty('--my',e.clientY-q.top+'px');
});
hero.addEventListener('pointerleave',()=>{tx=ty=0;hov=false;hero.style.setProperty('--cursor-x','50%');hero.style.setProperty('--cursor-y','50%')});

/* Cinta con velocidad ligada al scroll */
const tt=$('.tt'),g0=$('.grp');
let gw=1,tapeX=0,dir=1,vel=0,lastY=scrollY,last=performance.now();
const measure=()=>{gw=g0.offsetWidth;while(tt.scrollWidth<innerWidth+gw*2)tt.append(g0.cloneNode(true))};
measure();addEventListener('resize',measure);addEventListener('load',measure);document.fonts&&document.fonts.ready.then(measure);

/* Bucle de animación */
const bar=$('#bar'),head=$('header'),draw=$('.draw path'),close=$('#close');

function frame(now){
  const dt=Math.min((now-last)/1000,.05);last=now;
  const y=scrollY,dy=y-lastY;lastY=y;vel+=(dy-vel)*.1;if(Math.abs(dy)>.5)dir=Math.sign(dy);
  cx+=(tx-cx)*.07;cy+=(ty-cy)*.07;mr+=(tmr-mr)*.14;
  if(y<innerHeight*1.2){pars.forEach(el=>{const d=+el.dataset.d,s=+(el.dataset.s||0);el.style.transform=`translate3d(${-cx*d}px,${-cy*d+y*s}px,0)`});if(!hov){const q=title.getBoundingClientRect(),t=now/1000;title.style.setProperty('--mx',q.width*(.5+.44*Math.sin(t*.55))+'px');title.style.setProperty('--my',q.height*(.5+.1*Math.sin(t*.9))+'px');tmr=215}hero.style.setProperty('--gx',cx*80+'%');hero.style.setProperty('--gy',cy*80+'%');title.style.setProperty('--mr',mr+'px')}
  tapeX-=dir*(70+Math.abs(vel)*22)*dt;if(tapeX<=-gw)tapeX+=gw;if(tapeX>0)tapeX-=gw;
  tt.style.transform=`translate3d(${tapeX}px,0,0) skewX(${clamp(-vel*.5,-9,9)}deg)`;
  bar.style.transform=`scaleX(${y/Math.max(1,root.scrollHeight-innerHeight)})`;
  if(dy>4&&y>200)head.classList.add('hide');else if(dy<-4||y<120)head.classList.remove('hide');
  const wr=wordsEl.getBoundingClientRect(),vh=innerHeight;
  const p=clamp((vh*.85-wr.top)/(vh*.3+wr.height),0,1)*words.length;
  words.forEach((w,i)=>w.style.opacity=.16+.84*clamp(p-i,0,1));
  const cr=close.getBoundingClientRect();draw.style.strokeDashoffset=1-clamp((vh-cr.top)/(vh*.85),0,1);
  pimgs.forEach(im=>{const r=im.parentNode.getBoundingClientRect();if(r.bottom>0&&r.top<vh)im.style.setProperty('--py',((r.top+r.height/2-vh/2)/vh*-14).toFixed(1)+'px')});
  topBtn.classList.toggle('on',y>vh*.6);if(vh+y>=root.scrollHeight-6)setActive('contact');
  requestAnimationFrame(frame);
}
if(reduce){words.forEach(w=>w.style.opacity=1);draw.style.strokeDashoffset=0}else requestAnimationFrame(frame);
})();
</script>
</body>
</html>
