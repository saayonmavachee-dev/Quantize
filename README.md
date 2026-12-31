<!doctype html>
<html lang="en"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>QUANTIZE</title>
<meta name="claude:search" content="A multi-page toolkit website for quantitative traders and students: run a company checklist, backtest a moving average crossover, read risk statistics, price European options with Black-Scholes and Greeks, and size positions with the Kelly formula. Works with sample or pasted prices.">
<link href="https://fonts.googleapis.com/css2?family=Courier+Prime:wght@400;700&display=swap" rel="stylesheet">
<style>
:root{--bg:#f3f6f4;--card:#fff;--ink:#17231f;--mute:#54665f;--line:#cbd8d2;--a:#0f7a5a;--b:#b0770a;color-scheme:light}
@media(prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#121816;--card:#1c2522;--ink:#e8f0ed;--mute:#9db1a9;--line:#31423c;--a:#3cc493;--b:#f0b44c;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#121816;--card:#1c2522;--ink:#e8f0ed;--mute:#9db1a9;--line:#31423c;--a:#3cc493;--b:#f0b44c;color-scheme:dark}
:root{box-sizing:border-box;padding:env(safe-area-inset-top,0) 0 env(safe-area-inset-bottom,0)}*{box-sizing:inherit}
body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.6 "Courier Prime","Courier New",monospace}
main{padding:24px 16px}#home{max-width:860px;margin:auto}
h1,h2,h3,.brand{font-family:"Special Elite","Courier New",monospace;font-weight:400;line-height:1.25}h1{font-size:2rem;margin:0}h2{font-size:1.4rem;margin:0 0 12px}h3{font-size:1.15rem;margin:28px 0 8px}
section{background:var(--card);border:1px solid var(--line);border-radius:6px;padding:16px;margin-top:20px}
.row{display:flex;flex-wrap:wrap;gap:12px}label{display:grid;font-size:.85rem;color:var(--mute);flex:1 1 120px}
input,select,textarea,button{font:inherit;color:var(--ink);background:var(--bg);border:1px solid var(--line);border-radius:4px;padding:6px 8px;width:100%}
button{width:auto;cursor:pointer}svg{width:100%;height:max(240px,50vh);margin-top:12px}
table{width:100%;border-collapse:collapse;font-variant-numeric:tabular-nums}td,th{padding:4px;border-bottom:1px solid var(--line);text-align:right}td:first-child,th:first-child{text-align:left}
p{color:var(--mute);margin:8px 0}
header{display:flex;flex-wrap:wrap;gap:8px 24px;align-items:center;justify-content:space-between;padding:14px 16px;background:var(--card);border-bottom:1px solid var(--line)}
header a{color:var(--ink);text-decoration:none}.brand{font-size:1.5rem}nav{display:flex;flex-wrap:wrap;gap:4px 18px}nav a{padding:4px 0;border-bottom:2px solid transparent}nav a[aria-current]{border-color:var(--a);color:var(--a)}
.hero{min-height:65vh;display:flex;flex-direction:column;justify-content:center;align-items:center;text-align:center}
.hero h1{font-size:clamp(2.8rem,15vw,8rem);line-height:1.1}.lead{font-size:1.15rem;max-width:32em}
.hero a{color:var(--ink);border:1px solid var(--ink);padding:10px 20px;margin-top:16px;text-decoration:none}
article{max-width:68ch;margin:auto;border-top:1px solid var(--line);padding-top:32px}article p{color:var(--ink)}
.tools{margin-top:32px;border-top:1px solid var(--line)}.tools a{display:grid;grid-template-columns:minmax(120px,200px) 1fr;gap:16px;padding:18px 4px;border-bottom:1px solid var(--line);color:var(--mute);text-decoration:none}.tools h3{margin:0;color:var(--ink)}
.glitch{position:relative;display:inline-block;text-shadow:2px 0 var(--a),-2px 0 var(--b)}h2.glitch{display:table}
.glitch::before,.glitch::after{content:attr(data-text);content:attr(data-text)/"";position:absolute;left:0;top:0;width:100%;pointer-events:none;opacity:0}
.glitch::before{color:var(--a);animation:g 3s steps(1) infinite}.glitch::after{color:var(--b);animation:g 3s steps(1) -1.4s infinite}
@keyframes g{0%,100%{opacity:0}80%{opacity:1;clip-path:inset(10% 0 60% 0);transform:translate(-5px,1px)}86%{opacity:1;clip-path:inset(55% 0 15% 0);transform:translate(5px,-1px)}92%{opacity:1;clip-path:inset(35% 0 40% 0);transform:translate(-3px)}96%{opacity:0}}
@media(prefers-reduced-motion:reduce){.glitch::before,.glitch::after{animation:none}}
.col{display:grid;gap:12px}
.foot{margin-top:32px;font-size:.85rem}
[hidden]{display:none!important}
#gate{position:fixed;inset:0;z-index:20;background:var(--bg);overflow:auto;padding:24px 16px}#gate>div{max-width:380px;margin:6vh auto}#gate section .col button{width:100%}
.keys{display:grid;grid-template-columns:repeat(5,1fr);gap:6px;margin-top:10px}.keys button{width:100%}
#code{min-height:320px;font-size:.9rem;tab-size:2;white-space:pre}pre{white-space:pre-wrap;background:var(--bg);border:1px solid var(--line);padding:10px;min-height:3em}
#grid input{min-width:92px;border:0;border-radius:0}#grid td,#grid th{border:1px solid var(--line);padding:0;text-align:center}.foot{margin-top:32px;font-size:.85rem}
.screen{border:2px solid var(--a);border-radius:8px;padding:10px 14px;background:var(--bg)}#ex{border:0;font-size:1.2rem;padding:4px 0}#res{font-size:1.8rem;color:var(--ink);text-align:right;margin:4px 0;overflow-wrap:anywhere}
.pads{display:flex;flex-wrap:wrap;gap:20px;margin-top:16px;align-items:flex-start}.pads>div{flex:1 1 280px;min-width:0}
.qc .keys{margin:0}.qc button{min-height:44px;border-radius:8px}.keys button{font-size:1.15rem;background:var(--card)}.keys .op{color:var(--a);font-weight:700}.keys .eq{grid-column:span 5;background:var(--a);color:var(--card)}
.tabs,.fns{display:flex;flex-wrap:wrap;gap:6px;margin-bottom:12px}.tabs button[aria-pressed=true],.fns button[aria-pressed=true]{border-color:var(--a);background:var(--a);color:var(--card)}#fm{display:grid;gap:10px}

header{position:sticky;top:env(safe-area-inset-top,0px);z-index:10;display:grid;grid-template-columns:1fr auto;align-items:center;height:68px;padding:0 16px;background:var(--bg);border:0}
#island{position:absolute;top:10px;left:50%;transform:translateX(-50%);width:210px;background:#000;color:#fff;border-radius:26px;overflow:hidden;transition:width .35s cubic-bezier(.3,1.3,.5,1);box-shadow:0 0 0 1px #ffffff26}
#island.open{width:min(360px,calc(100vw - 24px))}
#ib{display:flex;align-items:center;justify-content:space-between;gap:8px;width:100%;height:46px;padding:0 18px;background:none;border:0;color:#fff;border-radius:26px}
#ib i{width:10px;height:10px;border-radius:50%;background:#3cc493}
#ip{display:grid;grid-template-rows:0fr;visibility:hidden;transition:grid-template-rows .3s,visibility .3s}
#ip nav{min-height:0;overflow:hidden;display:grid;grid-template-columns:1fr 1fr;gap:6px;padding:0 10px}
.open #ip{grid-template-rows:1fr;visibility:visible}.open nav{padding-bottom:10px!important}
header nav a{color:#fff;background:#1c1c1e;border:0;border-radius:18px;padding:8px 12px;text-align:center}
header nav a[aria-current]{background:#3cc493;color:#000}
#out{justify-self:end;font-size:.85rem}
@media(max-width:620px){header{height:116px;padding-top:58px}}
@media(prefers-reduced-motion:reduce){#island,#ip{transition:none}}

/* rounded corners everywhere */
section,#gate section{border-radius:24px}
input,select,button,.hero a,#out{border-radius:999px;padding-left:14px;padding-right:14px}
#ib{padding:0 18px}
textarea,pre,.screen,svg{border-radius:18px}
.qc button{border-radius:999px}.keys button{padding-left:0;padding-right:0}
table{border-collapse:separate;border-spacing:0 4px}
td,th{border:0;background:var(--bg);padding:6px 8px}
tr>:first-child{border-radius:14px 0 0 14px}tr>:last-child{border-radius:0 14px 14px 0}
#grid{border-spacing:3px}#grid td,#grid th{border:0;border-radius:10px;padding:0}#grid input{border-radius:10px;padding:6px}
article,.tools{border-top:0}
.tools a{border:0;border-radius:24px;background:var(--card);margin-top:10px;padding:18px}
#lv div div{border-radius:999px}
svg line,svg path,svg polyline{stroke-linecap:round;stroke-linejoin:round}

/* soft colour behind the page so the glass has something to blur */
body{background:radial-gradient(circle at 50% 0,color-mix(in srgb,var(--a) 30%,transparent),transparent 45%),radial-gradient(circle at 15% 55%,color-mix(in srgb,var(--b) 22%,transparent),transparent 40%),radial-gradient(circle at 85% 70%,color-mix(in srgb,var(--a) 22%,transparent),transparent 40%),var(--bg) fixed;min-height:100vh}
header{background:transparent}
#gate{background:radial-gradient(circle at 30% 30%,color-mix(in srgb,var(--a) 35%,transparent),transparent 50%),radial-gradient(circle at 75% 70%,color-mix(in srgb,var(--b) 30%,transparent),transparent 50%),var(--bg)}
#island,.hero a,#li,#su,#out{background:color-mix(in srgb,var(--card) 45%,transparent);-webkit-backdrop-filter:blur(16px) saturate(180%);backdrop-filter:blur(16px) saturate(180%);border:1px solid color-mix(in srgb,var(--ink) 18%,transparent);box-shadow:inset 0 1px 1px #ffffff80,0 8px 24px #0000001f;color:var(--ink)}
#island.open{background:color-mix(in srgb,var(--card) 78%,transparent)}
#ib,header nav a{color:var(--ink)}
header nav a{background:color-mix(in srgb,var(--card) 55%,transparent)}
header nav a[aria-current]{background:var(--a);color:var(--card)}
.hero a:hover,#li:hover,#su:hover,#out:hover,#ib:hover{background-color:color-mix(in srgb,var(--a) 18%,transparent)}
.grp{grid-template-columns:repeat(auto-fit,minmax(200px,1fr));align-items:start}small{font-size:.75rem}
h2.glitch,h3.glitch{text-shadow:none}h2.glitch::before,h2.glitch::after,h3.glitch::before,h3.glitch::after{animation-duration:12s}
#welcome{width:min(400px,calc(100vw - 32px));border-radius:28px;padding:22px;color:var(--ink);border:1px solid var(--line);background:color-mix(in srgb,var(--card) 85%,transparent);-webkit-backdrop-filter:blur(16px);backdrop-filter:blur(16px)}
#welcome::backdrop{background:#0007}#welcome button{width:100%}
#g,#qg,#g2{height:auto;max-width:640px;display:block;margin:12px auto}
#g,#g2{max-width:none;margin:12px 0;touch-action:pan-x pan-y}
header .brand{justify-self:start;padding:2px 14px;border-radius:999px;background:color-mix(in srgb,var(--card) 80%,transparent);-webkit-backdrop-filter:blur(12px);backdrop-filter:blur(12px)}
#g3{display:block;max-width:none;margin:12px 0;touch-action:pan-x pan-y}
#warn{position:fixed;left:12px;right:12px;bottom:calc(12px + env(safe-area-inset-bottom,0px));z-index:30;padding:12px 16px;border-radius:18px;background:var(--card);border:2px solid var(--b)}
.ed{display:flex;border:1px solid var(--line);border-radius:14px;background:var(--bg);overflow:hidden;font-size:.9rem;line-height:1.5}
.ed pre{margin:0;border:0;border-radius:0;background:none;white-space:pre;font:inherit;padding:10px;tab-size:2}
#ln{text-align:right;color:var(--mute);height:320px;overflow:hidden;user-select:none;border-right:1px solid var(--line)}
.ed>div{position:relative;flex:1;min-width:0;height:320px}#hl{position:absolute;inset:0;overflow:hidden;pointer-events:none}
.ed textarea#code{position:absolute;inset:0;height:100%;min-height:0;resize:none;overflow:auto;border:0;border-radius:0;background:transparent;color:transparent;caret-color:var(--ink);padding:10px;font:inherit;white-space:pre}
.ed i{font-style:normal;color:var(--mute)}.ed b{font-weight:400;color:var(--a)}.ed s{text-decoration:none;color:var(--b)}
#g,#g2,#g3{--ink:#e6edf3;--line:#232d3a;--card:#0e131a;--mute:#8b98a8;--a:#3cc493;--b:#f0b44c;background:#0e131a;font-family:"Courier Prime","Courier New",monospace;font-variant-numeric:tabular-nums}
#g2{--card:#101010;--line:#222;--ink:#d8d8d8;--mute:#8a8a8a;background:#101010;border-radius:8px}
/* keep headings clear of the sticky header */
html{scroll-padding-top:calc(68px + env(safe-area-inset-top,0px))}
@media(max-width:620px){html{scroll-padding-top:calc(116px + env(safe-area-inset-top,0px))}}
header{background:var(--bg)}

/* QUANTIZE command dashboard */
#dashboard{max-width:1600px;margin:0 auto;padding:18px;display:grid;gap:14px}
#dashboard .dash-head{display:flex;align-items:flex-end;justify-content:space-between;gap:16px;flex-wrap:wrap;margin:0 0 2px}
#dashboard .eyebrow{font-size:.72rem;letter-spacing:.12em;text-transform:uppercase;color:var(--mute)}
#dashboard h2{margin:0}#dashboard h3{margin:0 0 10px;font-size:1rem}
#dashboard .dash-grid{display:grid;grid-template-columns:repeat(12,minmax(0,1fr));gap:12px}
#dashboard .dash-card{margin:0;padding:14px;min-width:0;border-radius:16px;background:color-mix(in srgb,var(--card) 88%,transparent);border:1px solid var(--line);box-shadow:0 8px 24px #0000000a}
#dashboard .span-3{grid-column:span 3}#dashboard .span-4{grid-column:span 4}#dashboard .span-5{grid-column:span 5}#dashboard .span-6{grid-column:span 6}#dashboard .span-7{grid-column:span 7}#dashboard .span-8{grid-column:span 8}#dashboard .span-12{grid-column:span 12}
#dashboard .metric-label{font-size:.72rem;color:var(--mute);text-transform:uppercase;letter-spacing:.07em}
#dashboard .metric-value{font-size:clamp(1.2rem,2vw,1.85rem);font-weight:700;line-height:1.25;font-variant-numeric:tabular-nums;overflow-wrap:anywhere;margin-top:5px}
#dashboard .metric-note{font-size:.72rem;color:var(--mute);margin-top:5px}
#dashboard .dash-status{display:inline-flex;align-items:center;gap:7px;border:1px solid var(--line);border-radius:999px;padding:5px 9px;font-size:.72rem;color:var(--mute)}
#dashboard .dash-dot{width:7px;height:7px;border-radius:50%;background:var(--b);display:inline-block}
#dashboard .dash-status.ready .dash-dot{background:var(--a)}
#dashboard .dash-chart{width:100%;height:250px;display:block;margin:6px 0 0;overflow:visible}
#dashboard .dash-chart.short{height:190px}
#dashboard .dash-empty{min-height:115px;display:grid;place-content:center;text-align:center;color:var(--mute);font-size:.82rem;border:1px dashed var(--line);border-radius:12px;padding:14px}
#dashboard table{font-size:.78rem}#dashboard td,#dashboard th{padding:7px 9px}
#dashboard .dash-actions{display:flex;gap:8px;flex-wrap:wrap}#dashboard .dash-actions a,#dashboard .dash-actions button{font-size:.78rem;text-decoration:none;padding:7px 11px;border:1px solid var(--line);border-radius:999px;color:var(--ink);background:var(--bg)}
#dashboard .dash-actions a:hover,#dashboard .dash-actions button:hover{border-color:var(--a)}
#dashboard .dash-report{max-height:320px;overflow:auto}
#dashboard .dash-report table{min-width:540px}
#dashboard .dash-foot{font-size:.72rem;color:var(--mute);margin:0}
@media(max-width:900px){#dashboard .span-3,#dashboard .span-4{grid-column:span 6}#dashboard .span-5,#dashboard .span-7,#dashboard .span-8{grid-column:span 12}}
@media(max-width:560px){#dashboard{padding:10px}#dashboard .span-3,#dashboard .span-4,#dashboard .span-5,#dashboard .span-6,#dashboard .span-7,#dashboard .span-8{grid-column:span 12}#dashboard .dash-chart{height:210px}}

/* Typography and compact data-entry refinements */
:root,body,button,input,select,textarea,table,pre,code{font-family:"Courier Prime","Courier New",monospace!important}
h1,h2,h3,.brand{font-family:"Special Elite","Courier Prime","Courier New",monospace!important}
#g,#g2,#g3{font-family:inherit!important}
.paste-import{display:grid;grid-template-columns:minmax(0,1fr) auto;gap:9px;align-items:end;margin:12px 0}
.paste-import label{min-width:0}
.paste-import textarea{min-height:66px;resize:vertical}
.paste-import button{white-space:nowrap;align-self:end}
#dashboard .dash-pie-wrap{display:flex;align-items:center;justify-content:center;gap:18px;min-height:150px;flex-wrap:wrap}
#dashboard .dash-donut{width:124px;height:124px;border-radius:50%;position:relative;flex:0 0 124px}
#dashboard .dash-donut:after{content:attr(data-center);position:absolute;inset:22px;border-radius:50%;background:var(--card);display:grid;place-items:center;font:700 1rem "Courier Prime",monospace;color:var(--ink)}
#dashboard .dash-legend{display:grid;gap:8px;font-size:.78rem}
#dashboard .legend-row{display:flex;align-items:center;gap:8px}
#dashboard .legend-swatch{width:9px;height:9px;border-radius:2px;display:inline-block}
#dashboard .dash-bars{display:grid;gap:10px;padding:8px 2px}
#dashboard .dash-bar-row{display:grid;grid-template-columns:58px minmax(40px,1fr) 70px;gap:8px;align-items:center;font-size:.75rem}
#dashboard .dash-bar-track{height:10px;background:var(--bg);border-radius:99px;overflow:hidden;border:1px solid var(--line)}
#dashboard .dash-bar-fill{height:100%;border-radius:99px;background:var(--a);min-width:2px}
#dashboard .dash-bar-value{text-align:right;font-variant-numeric:tabular-nums}
@media(max-width:620px){.paste-import{grid-template-columns:1fr}.paste-import button{width:100%}}

/* Dashboard chart scale and typography */
#dashboard .dash-card{padding:20px;border-radius:14px}
#dashboard .dash-chart{width:100%!important;height:clamp(420px,56vh,680px)!important;min-height:420px;max-width:none!important;display:block;overflow:visible}
#dashboard .dash-secondary-chart .dash-chart{height:clamp(340px,44vh,520px)!important;min-height:340px}
#dashboard .dash-primary-chart{grid-column:span 12}
#dashboard .dash-primary-chart .dash-chart{height:clamp(480px,64vh,760px)!important;min-height:480px}
#dashboard .dash-empty{min-height:190px;font-size:.9rem}
#dashboard .dash-pie-wrap{min-height:230px;gap:24px}
#dashboard .dash-donut{width:190px;height:190px;flex-basis:190px}
#dashboard .dash-donut:after{inset:34px;font-size:1.2rem}
#dashboard .dash-legend{font-size:.88rem}
#dashboard .dash-bars{gap:14px;padding:14px 2px}
#dashboard .dash-bar-row{grid-template-columns:78px minmax(60px,1fr) 88px;font-size:.84rem;gap:12px}
#dashboard .dash-bar-track{height:15px}
#dashboard .dash-report{max-height:460px}
@media(max-width:900px){#dashboard .dash-primary-chart{grid-column:span 12}}
@media(max-width:620px){#dashboard .dash-chart,#dashboard .dash-secondary-chart .dash-chart{height:340px!important;min-height:340px}#dashboard .dash-primary-chart .dash-chart{height:390px!important;min-height:390px}}


/* Dashboard: large analytical charts */
#dashboard .dash-wide-chart,#dashboard .dash-overlay-card{grid-column:span 12}
#dashboard .dash-wide-chart .dash-chart{height:clamp(560px,72vh,820px)!important;min-height:560px}
#dashboard .dash-overlay-card .dash-chart{height:clamp(620px,78vh,900px)!important;min-height:620px}
#dashboard #d-dd,#dashboard #d-pricechart,#dashboard #d-overlay{width:100%;min-width:0;overflow-x:auto}
#dashboard #d-dd svg,#dashboard #d-pricechart svg,#dashboard #d-overlay svg{width:100%!important;max-width:100%!important;height:clamp(560px,72vh,820px)!important;min-height:560px;display:block}
#dashboard #d-overlay svg{height:clamp(620px,78vh,900px)!important;min-height:620px}
#dashboard .dash-chart text{font-family:"Courier Prime",monospace}
@media(max-width:900px){#dashboard .dash-wide-chart,#dashboard .dash-overlay-card{grid-column:span 12}}
@media(max-width:620px){#dashboard .dash-wide-chart .dash-chart,#dashboard #d-dd svg,#dashboard #d-pricechart svg{height:420px!important;min-height:420px}#dashboard .dash-overlay-card .dash-chart,#dashboard #d-overlay svg{height:460px!important;min-height:460px}}

/* QUANTIZE monochrome system: graphite, silver and ivory only */
:root{--bg:#101010;--card:#191919;--ink:#eeeeec;--mute:#a3a3a3;--line:#383838;--a:#e6e6e3;--b:#858585;color-scheme:dark}
:root[data-theme="dark"],:root[data-theme="light"]{--bg:#101010;--card:#191919;--ink:#eeeeec;--mute:#a3a3a3;--line:#383838;--a:#e6e6e3;--b:#858585;color-scheme:dark}
body{background:radial-gradient(circle at 50% 0,#ffffff0b,transparent 48%),#101010!important;color:var(--ink)}
header,#island,#gate{background:#101010!important;color:var(--ink)}
#island{border:1px solid #444!important;box-shadow:0 10px 32px #0009!important}
#ib i{background:#d8d8d8!important}
header nav a,header nav a[aria-current]{background:#202020!important;color:#ededed!important;border:1px solid #3b3b3b!important}
header nav a[aria-current]{background:#dededb!important;color:#111!important;border-color:#dededb!important}
button:hover,a:hover{border-color:#d0d0d0!important}
.hero a,.screen{border-color:#a7a7a7!important}
.glitch,.glitch::before,.glitch::after{ text-shadow:none!important;animation:none!important;color:inherit!important }
#dashboard .dash-card{background:#171717!important;border-color:#383838!important;box-shadow:0 8px 28px #0005!important}
#dashboard .dash-status.ready .dash-dot,#dashboard .dash-dot{background:#d8d8d8!important}
#dashboard .dash-actions a:hover,#dashboard .dash-actions button:hover{border-color:#eee!important}
#dashboard .dash-bar-fill{background:linear-gradient(90deg,#777,#e5e5e5)!important}
#dashboard .dash-donut{filter:grayscale(1)}
#dashboard .dash-chart{background:transparent}
#g,#g2,#g3{--ink:#e8e8e6!important;--line:#373737!important;--card:#151515!important;--mute:#999!important;--a:#e5e5e2!important;--b:#858585!important;background:#151515!important;color:#eee!important}
#dashboard .dash-chart text{fill:#d9d9d9}
#dashboard .dash-chart .gridline{stroke:#383838}
/* Each dashboard visual gets a dedicated horizontal row and a consistent plot area. */
#dashboard .dash-grid>.dash-card:has(#d-equity),
#dashboard .dash-grid>.dash-card:has(#d-dd),
#dashboard .dash-grid>.dash-card:has(#d-pricechart),
#dashboard .dash-grid>.dash-card:has(#d-overlay),
#dashboard .dash-grid>.dash-card:has(#d-returns),
#dashboard .dash-grid>.dash-card:has(#d-check-pie),
#dashboard .dash-grid>.dash-card:has(#d-greek-bars),
#dashboard .dash-grid>.dash-card:has(#d-kelly-bars){grid-column:1/-1!important;width:100%;min-width:0}
#dashboard .dash-primary-chart .dash-chart,
#dashboard .dash-wide-chart .dash-chart,
#dashboard .dash-overlay-card .dash-chart,
#dashboard #d-returns .dash-chart{height:clamp(360px,48vh,520px)!important;min-height:360px!important;width:100%!important}
#dashboard #d-overlay svg{height:clamp(420px,54vh,600px)!important;min-height:420px!important}
#dashboard #d-returns svg{height:clamp(340px,44vh,480px)!important;min-height:340px!important}
#dashboard #d-check-pie,#dashboard #d-greek-bars,#dashboard #d-kelly-bars{min-height:220px}
#dashboard .dash-card h3{display:flex;align-items:center;gap:10px;letter-spacing:.015em}
#dashboard .dash-card h3:before{content:"";width:3px;height:15px;background:#bdbdbd;display:inline-block;border-radius:2px}
@media(max-width:620px){#dashboard .dash-primary-chart .dash-chart,#dashboard .dash-wide-chart .dash-chart,#dashboard .dash-overlay-card .dash-chart,#dashboard #d-returns svg{height:300px!important;min-height:300px!important}}



/* QUANTIZE Institutional Finance theme: paper, graphite and restrained market accents */
:root{
  --bg:#ECEBE6!important;
  --card:#FFFFFF!important;
  --ink:#252729!important;
  --mute:#707477!important;
  --line:#D4D3CD!important;
  --a:#B66A3C!important; /* burnt orange: primary series / active state */
  --b:#A64D45!important; /* muted red: downside / warnings */
  color-scheme:light!important;
}
:root[data-theme="dark"],:root[data-theme="light"]{
  --bg:#ECEBE6!important;--card:#FFFFFF!important;--ink:#252729!important;
  --mute:#707477!important;--line:#D4D3CD!important;
  --a:#B66A3C!important;--b:#A64D45!important;color-scheme:light!important;
}
html,body{background:#ECEBE6!important;color:#252729!important}
body{background:#ECEBE6!important;font-family:"Courier Prime","Courier New",monospace!important}
header{background:#ECEBE6!important;border-bottom:1px solid #D4D3CD!important}
header .brand{background:transparent!important;color:#252729!important;box-shadow:none!important;border:0!important}
#island{background:#252729!important;color:#F5F4EF!important;border:1px solid #414446!important;box-shadow:0 5px 18px #25272920!important;-webkit-backdrop-filter:none!important;backdrop-filter:none!important}
#ib,#ib i{color:#F5F4EF!important}
#ib i{background:#B66A3C!important}
header nav a,header nav a[aria-current]{background:#343739!important;color:#F5F4EF!important;border:1px solid #4A4D4E!important;border-radius:5px!important}
header nav a[aria-current]{background:#B66A3C!important;color:#FFFFFF!important;border-color:#B66A3C!important}
#gate{background:#ECEBE6!important;color:#252729!important}
section,#gate section{background:#FFFFFF!important;border:1px solid #D4D3CD!important;border-radius:8px!important;box-shadow:0 1px 2px #25272908!important}
input,select,textarea,button,pre,.screen,.ed{background:#F7F6F2!important;color:#252729!important;border:1px solid #C9C8C1!important;border-radius:5px!important;box-shadow:none!important}
button{font-weight:700}
button:hover,a:hover{border-color:#B66A3C!important}
button:focus-visible,input:focus-visible,select:focus-visible,textarea:focus-visible,a:focus-visible{outline:2px solid #B66A3C!important;outline-offset:2px}
.tabs button[aria-pressed=true],.fns button[aria-pressed=true],.keys .eq{background:#B66A3C!important;color:#FFFFFF!important;border-color:#B66A3C!important}
.keys button{background:#FFFFFF!important}
.keys .op,.ed b{color:#B66A3C!important}
.ed s{color:#A64D45!important}
.hero a{background:#252729!important;color:#FFFFFF!important;border:1px solid #252729!important;border-radius:5px!important;box-shadow:none!important}
.hero a:hover{background:#B66A3C!important;border-color:#B66A3C!important}
.glitch,.glitch::before,.glitch::after{color:inherit!important;text-shadow:none!important;animation:none!important}
article,.tools{border-color:#D4D3CD!important}
.tools a{background:#FFFFFF!important;border:1px solid #D4D3CD!important;border-radius:7px!important;box-shadow:none!important}
.tools a:hover{border-color:#B66A3C!important}
#dashboard{background:transparent!important}
#dashboard .dash-card{background:#FFFFFF!important;border:1px solid #D4D3CD!important;border-radius:7px!important;box-shadow:0 1px 3px #2527290A!important}
#dashboard .metric-label,#dashboard .eyebrow,#dashboard .metric-note{color:#707477!important}
#dashboard .metric-value{color:#252729!important}
#dashboard .dash-status{background:#F7F6F2!important;border:1px solid #D4D3CD!important;color:#555A5D!important;border-radius:4px!important}
#dashboard .dash-dot,#dashboard .dash-status.ready .dash-dot{background:#B66A3C!important}
#dashboard .dash-actions a,#dashboard .dash-actions button{background:#F7F6F2!important;color:#252729!important;border:1px solid #D4D3CD!important;border-radius:5px!important}
#dashboard .dash-actions a:hover,#dashboard .dash-actions button:hover{background:#B66A3C!important;color:#FFFFFF!important;border-color:#B66A3C!important}
#dashboard .dash-empty{background:#F7F6F2!important;border:1px dashed #C9C8C1!important;border-radius:6px!important;color:#707477!important}
#dashboard .dash-card h3:before{background:#B66A3C!important;border-radius:0!important}
#dashboard .dash-bar-track{background:#ECEBE6!important;border:1px solid #D4D3CD!important;border-radius:3px!important}
#dashboard .dash-bar-fill{background:#B66A3C!important;border-radius:2px!important}
#dashboard .dash-donut{filter:none!important}
#dashboard .dash-donut:after{background:#FFFFFF!important;color:#252729!important}
#dashboard table td,#dashboard table th{background:#F7F6F2!important;color:#252729!important}
#dashboard table tr>:first-child,#dashboard table tr>:last-child{border-radius:0!important}
#dashboard .dash-chart{background:transparent!important}
#dashboard .dash-chart text{fill:#555A5D!important}
#dashboard .dash-chart .gridline{stroke:#E0DFD9!important}
#g,#g2,#g3{--ink:#252729!important;--line:#E0DFD9!important;--card:#FFFFFF!important;--mute:#707477!important;--a:#B66A3C!important;--b:#A64D45!important;background:#FFFFFF!important;color:#252729!important;border-radius:5px!important}
#g,#g2,#g3{color-scheme:light!important}
svg{color:#252729}
table{font-variant-numeric:tabular-nums}
td,th{color:#252729}
#res{color:#252729!important}
#warn{background:#FFFFFF!important;border:1px solid #A64D45!important;border-radius:6px!important}
#lv div div{border-radius:2px!important}
/* Replace decorative pill styling with compact instrument-panel geometry. */
input,select,button,#out,.hero a{border-radius:5px!important}
#ib{border-radius:5px!important}
header nav a{border-radius:4px!important}
textarea,pre,.screen,.ed{border-radius:5px!important}
#dashboard .dash-card{padding:18px!important}
/* Keep all dashboard chart panels in their own full-width horizontal rows. */
#dashboard .dash-grid>.dash-card:has(#d-equity),
#dashboard .dash-grid>.dash-card:has(#d-dd),
#dashboard .dash-grid>.dash-card:has(#d-pricechart),
#dashboard .dash-grid>.dash-card:has(#d-overlay),
#dashboard .dash-grid>.dash-card:has(#d-returns),
#dashboard .dash-grid>.dash-card:has(#d-check-pie),
#dashboard .dash-grid>.dash-card:has(#d-greek-bars),
#dashboard .dash-grid>.dash-card:has(#d-kelly-bars){grid-column:1/-1!important}
@media(prefers-color-scheme:dark){:root{color-scheme:light!important}}


/* QUANTIZE refinement: monochrome financial interface, typewriter typography, fully rounded geometry */
:root{
 --bg:#eeefed;--card:#fafaf8;--ink:#292b2c;--mute:#707476;--line:#d5d7d5;
 --a:#45494b;--b:#85898a;color-scheme:light;
}
:root[data-theme="dark"]{--bg:#202223;--card:#292c2d;--ink:#f0f0ed;--mute:#aeb1b0;--line:#414546;--a:#d0d1ce;--b:#888c8d;color-scheme:dark}
*,*::before,*::after{font-family:"Courier Prime","Courier New",monospace!important}
h1,h2,h3,.brand{font-family:"Courier Prime","Courier New",monospace!important;font-weight:700;letter-spacing:-.025em}
.glitch,.glitch::before,.glitch::after{text-shadow:none!important;animation:none!important;clip-path:none!important}
.glitch::before,.glitch::after{display:none!important}
.ed b,.ed s,.keys .op,.keys .eq,#res,.screen,#warn{color:var(--ink)!important}
.ed b,.ed s{font-weight:400!important}
body{background:var(--bg)!important;color:var(--ink)}
header{background:transparent!important}
section,#gate section,#dashboard .dash-card,article,.tools a,pre,.screen,.ed,.qc,.hero a,#grid,
#dashboard .dash-empty,.dash-status,.paste-import, .col>div{border-radius:24px!important}
input,select,textarea,button,.hero a,#out,.keys button,.tabs button,.fns button{border-radius:999px!important}
textarea,pre,.ed{border-radius:22px!important}
#grid input,#grid td,#grid th{border-radius:12px!important}
#grid input{border:0!important}
#dashboard .dash-card{border-radius:24px!important;box-shadow:0 3px 14px #00000008!important}
#dashboard .dash-chart,.dash-chart svg{border-radius:18px!important}
#dashboard .dash-empty{border-style:solid!important}
#island{width:250px!important;min-height:52px;background:#292c2d!important;color:#f5f5f2!important;border:1px solid #45494b!important;border-radius:999px!important;box-shadow:0 7px 22px #00000020!important;backdrop-filter:none!important;-webkit-backdrop-filter:none!important}
#island.open{width:min(390px,calc(100vw - 24px))!important;border-radius:26px!important;background:#292c2d!important}
#ib{height:50px!important;display:flex!important;justify-content:center!important;gap:9px!important;color:#f5f5f2!important;border-radius:999px!important;padding:0 17px!important}
#ib i{width:7px!important;height:7px!important;background:#b9bcba!important;flex:0 0 7px}
#il{font-weight:700!important;color:#fff!important;letter-spacing:.025em;white-space:nowrap}
.island-kicker{font-size:.62rem;color:#aeb1b0!important;letter-spacing:.12em}
#ib b{font-size:.8rem;color:#c8cac8!important}
#ip nav{gap:7px!important;padding:0 11px!important}
header nav a,header nav a[aria-current]{background:#383c3d!important;color:#e8e9e6!important;border:1px solid #4b5051!important;border-radius:999px!important;padding:9px 12px!important}
header nav a[aria-current]{background:#f0f0ed!important;color:#292c2d!important;border-color:#f0f0ed!important;font-weight:700}
#out{background:var(--card)!important;color:var(--ink)!important;border:1px solid var(--line)!important}
button:hover,input:focus,select:focus,textarea:focus{border-color:var(--a)!important;outline-color:var(--a)!important}
button,.keys button,.tabs button,.fns button{background:var(--card)!important;color:var(--ink)!important;border:1px solid var(--line)!important}
button:active{background:#e0e1de!important}
#dashboard .dash-actions a,#dashboard .dash-actions button{border-radius:999px!important}
#dashboard .dash-donut:after{border-radius:50%!important}
#dashboard .dash-bar-track{border-radius:999px!important}
#dashboard .dash-bar-fill{border-radius:999px!important;background:#777b7c!important}
#dashboard .legend-swatch{border-radius:999px!important;background:#777b7c!important}
#dashboard .metric-value,#dashboard .metric-label,#dashboard .metric-note{color:var(--ink)!important}
#dashboard .metric-note,#dashboard .metric-label{color:var(--mute)!important}
.ed i,.ed b,.ed s{color:var(--ink)!important}
#ln{border-radius:18px 0 0 18px!important}
.tools a{background:var(--card)!important;border:1px solid var(--line)!important}
.tools h3{color:var(--ink)!important}
.hero a{border-color:var(--line)!important;background:var(--card)!important}
@media(max-width:620px){#island{top:8px!important}header{height:116px!important}}

/* Final navigation and start-page callout contrast fix. */
:root{--espresso:#4b3026;--espresso-hover:#654438;--espresso-paper:#f7f3ed}
#island{
 position:absolute!important;z-index:50!important;top:10px!important;left:50%!important;transform:translateX(-50%)!important;
 display:block!important;width:250px!important;min-height:52px!important;overflow:hidden!important;
 background:var(--espresso)!important;color:var(--espresso-paper)!important;
 border:1px solid var(--espresso)!important;border-radius:999px!important;
 box-shadow:0 6px 18px #2b1b1526!important;opacity:1!important;visibility:visible!important;
}
#island.open{width:min(390px,calc(100vw - 24px))!important;background:var(--espresso)!important;border-radius:25px!important}
#ib{
 display:flex!important;align-items:center!important;justify-content:space-between!important;gap:12px!important;
 width:100%!important;height:50px!important;min-height:50px!important;padding:0 18px!important;
 background:transparent!important;color:var(--espresso-paper)!important;border:0!important;
 border-radius:999px!important;opacity:1!important;visibility:visible!important;
}
#il{
 display:inline-block!important;position:static!important;flex:1 1 auto!important;min-width:0!important;
 color:var(--espresso-paper)!important;background:transparent!important;
 font-family:"Courier Prime","Courier New",monospace!important;font-size:.92rem!important;
 font-weight:700!important;line-height:1.2!important;letter-spacing:.015em!important;
 text-align:center!important;text-indent:0!important;white-space:nowrap!important;
 opacity:1!important;visibility:visible!important;overflow:visible!important;
}
#ib b{display:inline-block!important;flex:0 0 auto!important;color:#e8d9cf!important;font-size:.78rem!important;opacity:1!important;visibility:visible!important}
#ip{background:var(--espresso)!important}
#ip nav{gap:7px!important;padding:0 11px!important}
#ip nav a,#ip nav a[aria-current]{background:#62483d!important;color:#fffaf5!important;border:1px solid #7a5b4e!important;border-radius:999px!important}
#ip nav a[aria-current]{background:var(--espresso-paper)!important;color:var(--espresso)!important;border-color:var(--espresso-paper)!important;font-weight:700!important}
#home .hero a[href="#next-move"]{
 display:inline-flex!important;align-items:center!important;justify-content:center!important;min-height:46px!important;
 padding:10px 22px!important;margin-top:18px!important;background:var(--espresso)!important;
 color:#fffaf5!important;border:1px solid var(--espresso)!important;border-radius:999px!important;
 font-weight:700!important;text-decoration:none!important;box-shadow:0 5px 14px #4b30261f!important;
}
#home .hero a[href="#next-move"]:hover,#home .hero a[href="#next-move"]:focus-visible{
 background:var(--espresso-hover)!important;color:#fffaf5!important;border-color:var(--espresso-hover)!important;
}
#home .hero a[href="#next-move"]:focus-visible{outline:2px solid var(--espresso)!important;outline-offset:3px!important}
@media(max-width:620px){#island{top:8px!important}}



/* Dashboard charts: one near-full-screen analytical surface per graph. */
#dashboard{gap:22px!important}
#dashboard .dash-grid{gap:18px!important}
#dashboard .dash-grid>.dash-card:has(#d-equity),
#dashboard .dash-grid>.dash-card:has(#d-dd),
#dashboard .dash-grid>.dash-card:has(#d-pricechart),
#dashboard .dash-grid>.dash-card:has(#d-overlay),
#dashboard .dash-grid>.dash-card:has(#d-returns),
#dashboard .dash-grid>.dash-card:has(#d-check-pie),
#dashboard .dash-grid>.dash-card:has(#d-greek-bars),
#dashboard .dash-grid>.dash-card:has(#d-kelly-bars){
 grid-column:1/-1!important;width:100%!important;min-width:0!important;
 height:calc(100vh - 104px)!important;height:calc(100svh - 104px)!important;
 min-height:620px!important;box-sizing:border-box!important;
 display:flex!important;flex-direction:column!important;gap:12px!important;
 padding:clamp(18px,2.2vw,30px)!important;overflow:hidden!important;
}
#dashboard .quantize-chart-panel h3{flex:0 0 auto;margin:0!important;font-size:clamp(1rem,1.35vw,1.3rem)!important}
#dashboard .quantize-chart-panel>[id^="d-"]{
 flex:1 1 auto!important;min-height:0!important;width:100%!important;
 height:auto!important;display:flex!important;align-items:stretch!important;
 justify-content:stretch!important;overflow:hidden!important;border-radius:20px!important;
}
#dashboard .quantize-chart-panel>[id^="d-"]>svg.dash-chart{
 display:block!important;flex:1 1 auto!important;width:100%!important;max-width:100%!important;
 height:100%!important;min-height:0!important;max-height:none!important;margin:0!important;
}
#dashboard .quantize-chart-panel>.metric-note{flex:0 0 auto;margin:0!important;line-height:1.45!important}
#dashboard .quantize-chart-panel .dash-empty{width:100%;height:100%;min-height:0!important;place-content:center!important}
#dashboard .quantize-chart-panel:has(#d-check-pie) .dash-pie-wrap{width:100%;height:100%;min-height:0!important;align-content:center;gap:clamp(24px,5vw,70px)!important}
#dashboard .quantize-chart-panel:has(#d-check-pie) .dash-donut{width:clamp(220px,25vw,340px)!important;height:clamp(220px,25vw,340px)!important;flex-basis:clamp(220px,25vw,340px)!important}
#dashboard .quantize-chart-panel:has(#d-check-pie) .dash-donut:after{inset:18%!important;font-size:clamp(1.2rem,2vw,1.8rem)!important}
#dashboard .quantize-chart-panel:has(#d-greek-bars) .dash-bars,
#dashboard .quantize-chart-panel:has(#d-kelly-bars) .dash-bars{width:100%;height:100%;align-content:center;gap:clamp(22px,4vh,42px)!important;padding:clamp(16px,3vw,44px)!important}
#dashboard .quantize-chart-panel .dash-bar-row{grid-template-columns:minmax(100px,15%) minmax(80px,1fr) minmax(90px,13%)!important;gap:clamp(12px,2vw,24px)!important;font-size:clamp(.82rem,1.1vw,1rem)!important}
#dashboard .quantize-chart-panel .dash-bar-track{height:clamp(16px,2.2vh,24px)!important}
#dashboard .dash-chart{touch-action:pan-y;cursor:crosshair}
#dashboard .dash-chart .dash-inspection-line{stroke:#4b3026;stroke-width:2;stroke-dasharray:5 5;opacity:.78}
#dashboard .dash-chart .dash-inspection-dot{fill:#4b3026;stroke:#fffaf5;stroke-width:2;pointer-events:none}
.dash-chart-tooltip{
 position:absolute;z-index:5;left:16px;top:14px;max-width:min(88%,760px);padding:10px 13px;
 border:1px solid #6a4b3d;border-radius:14px;background:#4b3026;color:#fffaf5;
 box-shadow:0 8px 24px #21140f28;font:700 .76rem/1.55 "Courier Prime","Courier New",monospace;
 pointer-events:none;overflow-wrap:anywhere;
}
.dash-chart-tooltip[hidden]{display:none}
html.quantize-scroll-ready #dashboard .quantize-scroll-reveal{
 opacity:.08;transform:translate3d(0,34px,0) scale(.99);
 transition:opacity .62s ease,transform .62s cubic-bezier(.2,.7,.2,1);
 will-change:opacity,transform;
}
html.quantize-scroll-ready #dashboard .quantize-scroll-reveal.is-in-view{opacity:1;transform:translate3d(0,0,0) scale(1)}
@media(max-width:760px){
 #dashboard .dash-grid>.dash-card:has(#d-equity),#dashboard .dash-grid>.dash-card:has(#d-dd),#dashboard .dash-grid>.dash-card:has(#d-pricechart),#dashboard .dash-grid>.dash-card:has(#d-overlay),#dashboard .dash-grid>.dash-card:has(#d-returns),#dashboard .dash-grid>.dash-card:has(#d-check-pie),#dashboard .dash-grid>.dash-card:has(#d-greek-bars),#dashboard .dash-grid>.dash-card:has(#d-kelly-bars){height:calc(100vh - 90px)!important;height:calc(100svh - 90px)!important;min-height:540px!important;padding:16px!important}
 #dashboard .quantize-chart-panel>[id^="d-"]>svg.dash-chart{min-height:0!important}
 #dashboard .quantize-chart-panel .dash-bar-row{grid-template-columns:82px minmax(45px,1fr) 76px!important;gap:8px!important;font-size:.76rem!important}
 .dash-chart-tooltip{left:8px;top:8px;max-width:calc(100% - 16px);font-size:.68rem}
}
@media(prefers-reduced-motion:reduce){
 html.quantize-scroll-ready #dashboard .quantize-scroll-reveal{opacity:1;transform:none;transition:none}
}


/* Dashboard graph proportions: slightly taller panels and larger plotting regions. */
#dashboard .dash-grid>.dash-card:has(#d-equity),
#dashboard .dash-grid>.dash-card:has(#d-dd),
#dashboard .dash-grid>.dash-card:has(#d-pricechart),
#dashboard .dash-grid>.dash-card:has(#d-overlay),
#dashboard .dash-grid>.dash-card:has(#d-returns),
#dashboard .dash-grid>.dash-card:has(#d-check-pie),
#dashboard .dash-grid>.dash-card:has(#d-greek-bars),
#dashboard .dash-grid>.dash-card:has(#d-kelly-bars){
 height:calc(100vh - 64px)!important;height:calc(100svh - 64px)!important;
 min-height:680px!important;
}
#dashboard .quantize-chart-panel>[id^="d-"]{min-height:0!important;flex:1 1 0!important}
#dashboard .quantize-chart-panel>[id^="d-"]>svg.dash-chart{
 width:100%!important;height:100%!important;min-height:0!important;max-height:none!important;
}
@media(max-width:760px){
 #dashboard .dash-grid>.dash-card:has(#d-equity),
 #dashboard .dash-grid>.dash-card:has(#d-dd),
 #dashboard .dash-grid>.dash-card:has(#d-pricechart),
 #dashboard .dash-grid>.dash-card:has(#d-overlay),
 #dashboard .dash-grid>.dash-card:has(#d-returns),
 #dashboard .dash-grid>.dash-card:has(#d-check-pie),
 #dashboard .dash-grid>.dash-card:has(#d-greek-bars),
 #dashboard .dash-grid>.dash-card:has(#d-kelly-bars){
  height:calc(100vh - 80px)!important;height:calc(100svh - 80px)!important;min-height:580px!important;
 }
}
</style></head><body><dialog id="welcome" aria-labelledby="wh"><h2 id="wh">Welcome to QUANTIZE</h2><p>What would you like to do with your values?</p>
<div class="col"><button id="wgo" type="button" autofocus>Continue with ongoing project</button><button id="wsave" type="button">Save as a project and start fresh</button>
<div id="wform" class="col" hidden><label>Project name<input type="text" data-p="welcome"></label><button id="wok" type="button">Save and reset</button></div>
<button id="wremove" type="button">Remove all values</button></div><p id="wmsg" role="status"></p></dialog>
<header><a class="brand" href="#home">QUANTIZE</a><div id="island"><button id="ib" type="button" aria-expanded="false" aria-controls="pages"><span id="il" aria-live="polite">Home</span><b aria-hidden="true">▾</b></button><div id="ip"><nav id="pages" aria-label="Pages"><a href="#home">Home</a><a href="#dashboard">Dashboard</a><a href="#guide">Guide</a><a href="#next-move">Next move</a><a href="#backtest">Backtest</a><a href="#options">Options</a><a href="#position-size">Position size</a><a href="#report">Report</a><a href="#calculator">Calculator</a><a href="#ide">IDE</a><a href="#output">Output</a><a href="#sheet">Spreadsheet</a><a href="#research">Research</a><a href="#projects">Projects</a><a href="#experiment">Experiment</a></nav></div></div></header>
<main>
<div id="home"><div class="hero"><h1><span class="qz-wordmark" role="img" aria-label="QUANTIZE"><span class="qz-word">QUANTIZE</span><svg class="qz-chart" viewBox="0 0 120 24" aria-hidden="true" focusable="false"><line x1="1" y1="19" x2="119" y2="19"></line><polyline points="1,17 18,14 31,16 47,8 61,12 77,5 91,9 106,2 119,4"></polyline><circle cx="106" cy="2" r="2.1"></circle></svg></span></h1><p class="lead">Check the numbers before your next move.</p><a href="#next-move">Start with a company</a></div>
<article><h2>QUANTIZE in five lines</h2><p>QUANTIZE is a learning website for testing investing ideas with numbers.<br>It checks company and price figures you enter against set rules.<br>It shows how a trading rule would have performed on past share prices.<br>It helps you calculate option values and position sizes, and write your own rules in code.<br>It does not predict prices or give investment advice.</p><h2>Reading the machine</h2><h3>What this website is about</h3><p>QUANTIZE is a small workbench for students and traders who want to test an idea with arithmetic before acting on it. Its four main tools cover a company, a trading rule, an option and the size of a position, with a report, calculator, code editor and spreadsheet alongside. It does not fetch market data or predict prices. You supply the numbers, and it shows what follows from them.</p><h3>How it works</h3><p>Every calculation runs in your browser as you type. The values you enter are not sent to a server. They are saved in this browser. The page requests its fonts, and the Python runtime if you run Python.</p><h3>Next move</h3><p>You enter a company’s price, averages, RSI, P/E, revenue growth and debt. Six fixed rules each pass or raise a caution. Five or more passes with the price above its 200-day average suggests a starter position (or holding), three or more suggests waiting or reviewing, and anything else suggests staying out or reducing. It also works out the largest position that fits your loss limit.</p><h3>Backtest</h3><p>The rule holds the asset while the fast moving average is above the slow one, and holds cash otherwise. A trade happens one day after its signal, and each switch pays your trading cost. The results sit beside buy and hold: total and yearly return, volatility, Sharpe ratio and worst fall. Sample prices are random and made up, so paste your own to study a real series.</p><h3>Options</h3><p>The Black-Scholes model prices a European call or put on a stock with no dividends. The Greeks show how that price responds to the share price, volatility, time and interest rates.</p><h3>Position size</h3><p>The Kelly formula is f = p − (1 − p) / R, where p is your chance of winning and R is the win size divided by the loss size. A small error in either can make the stake far too large, which is why half Kelly is shown too.</p><h3>Limits</h3><p>These tools are for learning and research. A backtest can flatter a rule that was tuned to the past, real trading has slippage and taxes, and prices can gap past an exit level. Nothing here is investment advice.</p></article>

<div class="tools"><a href="#next-move"><h3>Next move</h3><span>Run six checks on a company you choose.</span></a><a href="#backtest"><h3>Backtest</h3><span>Compare a moving average rule with buy and hold.</span></a><a href="#options"><h3>Options</h3><span>Price a call or put and see its Greeks.</span></a><a href="#position-size"><h3>Position size</h3><span>Work out a Kelly stake.</span></a></div>
<article style="margin-top:32px"><h2>Who it’s for and why it helps</h2><p>QUANTIZE is made for students learning finance, beginner traders and anyone who wants to check an idea before putting money on it.</p><p>It puts the arithmetic in one place, shows the steps behind a decision and points out the risk along with the reward. That helps people slow down, question a hunch and learn how the numbers work, without sending their entries to a server.</p>
<p style="font-size:.85rem;color:var(--mute);margin-top:24px">Disclaimer: QUANTIZE is a prototype of a self-started quantitative finance web app. It may contain errors, and it is for learning only, not investment advice.</p></article>
<article style="margin-top:32px"><h2>About the founder</h2><p>Hello, I’m Saayon Mavachee, the founder of ‘QUANTIZE’. I got this idea when I was approached by HRT. I am in 9th grade going into 10th grade, and as a 14YO, this was a big thing for me to work on ‘QUANTIZE’. I am studying in KGTI, and started this project in NOV, 2026. And that’s basically it.</p><p>Byee!!!!</p></article></div>


<section id="dashboard" aria-label="Quantize dashboard">
 <div class="dash-head"><div><div class="eyebrow">QUANTIZE / WORKSPACE OVERVIEW</div><h2>Dashboard</h2><p class="dash-foot">A live overview of calculations, charts and saved research. Values come from your current workspace.</p></div><div class="dash-actions"><span id="dash-updated" class="dash-status"><i class="dash-dot"></i><span>Waiting for inputs</span></span><a href="#report">Open full report</a><button type="button" id="dash-refresh">Refresh view</button></div></div>
 <div class="dash-grid">
  <section class="dash-card span-3"><div class="metric-label">Company checks</div><div class="metric-value" id="d-checks">—</div><div class="metric-note" id="d-verdict">Complete Next Move inputs</div></section>
  <section class="dash-card span-3"><div class="metric-label">Strategy total return</div><div class="metric-value" id="d-return">—</div><div class="metric-note" id="d-return-note">Run a valid backtest</div></section>
  <section class="dash-card span-3"><div class="metric-label">Strategy worst fall</div><div class="metric-value" id="d-drawdown">—</div><div class="metric-note">Peak-to-trough drawdown</div></section>
  <section class="dash-card span-3"><div class="metric-label">Option model price</div><div class="metric-value" id="d-option">—</div><div class="metric-note" id="d-option-note">Enter a valid option contract</div></section>
  <section class="dash-card span-12 dash-primary-chart"><h3>Performance / Growth of 1 unit</h3><div id="d-equity" class="dash-empty">A completed backtest will populate the performance chart.</div><div class="metric-note" id="d-equity-note">Strategy compared with buy and hold.</div></section>
  <section class="dash-card span-12 dash-secondary-chart dash-wide-chart"><h3>Drawdown profile</h3><div id="d-dd" class="dash-empty">Drawdown appears after a valid backtest.</div><div class="metric-note">Distance below each series' previous peak. Both strategy and buy-and-hold drawdowns are shown.</div></section>
  <section class="dash-card span-12 dash-secondary-chart dash-wide-chart"><h3>Backtest price / moving averages</h3><div id="d-pricechart" class="dash-empty">A valid price series will populate this chart.</div><div class="metric-note">Closing price, fast and slow moving averages, plus buy/sell markers.</div></section>
  <section class="dash-card span-12 dash-primary-chart dash-overlay-card"><h3>Combined overlay / all backtest series</h3><div id="d-overlay" class="dash-empty">Run a valid backtest to overlay price, moving averages, strategy, buy-and-hold and drawdown in one view.</div><div class="metric-note">All growth and price series are indexed to 100 at the start. Drawdown is mapped as 100 + drawdown percentage, so 100 represents a new peak and values below 100 represent a fall from peak.</div></section>
  <section class="dash-card span-12 dash-wide-chart"><h3>Daily return distribution / strategy vs benchmark</h3><div id="d-returns" class="dash-empty">Run a valid backtest to compare the distribution of daily strategy and buy-and-hold returns.</div><div class="metric-note">Overlaid return histograms use the actual daily percentage changes from the backtest. Wider tails indicate more frequent large daily moves.</div></section>
  <section class="dash-card span-6"><h3>Company price levels</h3><div id="d-levels" class="dash-empty">Complete the Next Move inputs to see price levels.</div><div class="metric-note">Current price compared with the 50-day and 200-day averages.</div></section>
  <section class="dash-card span-6"><h3>Options / Greeks</h3><div id="d-greeks" class="dash-empty">Enter spot, strike, expiry, volatility and rate.</div><div class="metric-note">Black–Scholes model, European option, no dividends.</div></section>
  <section class="dash-card span-6"><h3>Position sizing scenarios</h3><div id="d-kelly" class="dash-empty">Complete the Position Size inputs to see the scenario table.</div><div class="metric-note">Full, half and quarter Kelly based on the entered assumptions.</div></section>
  <section class="dash-card span-6"><h3>Research results</h3><div id="d-research" class="dash-empty">Run a research test to see its latest result summary.</div><div class="metric-note">Uses the most recent Research output available in this session.</div></section>
  <section class="dash-card span-4"><h3>Rule check distribution</h3><div id="d-check-pie" class="dash-empty">Complete Next Move to calculate the six-rule split.</div><div class="metric-note">Passed checks versus checks requiring review.</div></section>
  <section class="dash-card span-4"><h3>Greeks / sensitivity profile</h3><div id="d-greek-bars" class="dash-empty">Enter an option contract to compare Greek magnitudes.</div><div class="metric-note">Relative absolute magnitude, scaled within this contract.</div></section>
  <section class="dash-card span-4"><h3>Kelly scenario comparison</h3><div id="d-kelly-bars" class="dash-empty">Complete Position Size to compare risk fractions.</div><div class="metric-note">Full, half and quarter Kelly scenarios.</div></section>
  <section class="dash-card span-12"><div style="display:flex;justify-content:space-between;gap:12px;align-items:center;flex-wrap:wrap"><h3>Consolidated report</h3><div class="dash-actions"><button type="button" id="dash-csv">Export CSV</button><button type="button" id="dash-pdf">Export PDF</button></div></div><div class="dash-report" id="d-report"><div class="dash-empty">Your current inputs and available results will be assembled here.</div></div></section>
  <p class="dash-foot span-12">Dashboard figures are calculated from the values entered in QUANTIZE. Missing inputs are shown as unavailable, not estimated. Sample backtest prices are synthetic unless you import your own data. Educational use only, not investment advice.</p>
 </div>
</section>

<section id="guide"><h2>How to use QUANTIZE</h2><p>Your values are saved in this browser. Clear all values, at the bottom of each page, resets them. This site is for learning, not investment advice.</p><h3>Next move</h3><p><b>How to use:</b> Choose Company, Price and Your money values, or tap Try an example.</p><p><b>What it does:</b> Checks a company against six fixed rules and suggests a position limit.</p><p><b>How it works:</b> Each rule passes or raises a caution; your loss limit and exit set the size.</p><p><b>Why it helps:</b> It makes you look at trend, valuation, growth, debt and risk together.</p><h3>Backtest</h3><p><b>How to use:</b> Fill in fast days, slow days, cost, slippage and prices (or fill in samples). Results appear once all five are filled.</p><p><b>What it does:</b> Compares a moving average rule with buy and hold.</p><p><b>How it works:</b> The rule holds while the fast average is above the slow one, trading a day after the signal.</p><p><b>Why it helps:</b> You see how an idea behaved, costs and falls included.</p><h3>Options</h3><p><b>How to use:</b> Pick call or put and enter spot, strike, years, volatility and rate.</p><p><b>What it does:</b> Prices a European option and shows its Greeks.</p><p><b>How it works:</b> It uses the Black-Scholes formula with no dividends.</p><p><b>Why it helps:</b> You can see what moves an option’s price and compare it with a quote.</p><h3>Position size</h3><p><b>How to use:</b> Enter your chance of winning, win to loss ratio and capital.</p><p><b>What it does:</b> Suggests how much to risk on one trade.</p><p><b>How it works:</b> It uses the Kelly formula and also shows half and quarter Kelly.</p><p><b>Why it helps:</b> It helps you avoid betting too much on one idea.</p><h3>Report</h3><p><b>How to use:</b> Fill in other pages, then tap Download CSV or PDF.</p><p><b>What it does:</b> Collects your inputs and results.</p><p><b>How it works:</b> It reads what is on the other pages and builds the file in your browser.</p><p><b>Why it helps:</b> You can keep or share your work.</p><h3>Calculator</h3><p><b>How to use:</b> Type a sum or choose a tool, then press =. Fill in the graph boxes to plot.</p><p><b>What it does:</b> Does scientific, statistics, probability and finance sums.</p><p><b>How it works:</b> It works out your expression and stores named variables.</p><p><b>Why it helps:</b> You can check numbers without leaving the site.</p><h3>IDE</h3><p><b>How to use:</b> Pick JavaScript or Python, write code and tap Run code.</p><p><b>What it does:</b> Lets you build your own model.</p><p><b>How it works:</b> The code runs separately in your browser; Python needs internet.</p><p><b>Why it helps:</b> You can learn by coding formulas yourself.</p><h3>Output</h3><p><b>How to use:</b> Run code from the IDE, then read the results here.</p><p><b>What it does:</b> Shows printed output and errors.</p><p><b>How it works:</b> It collects messages from your running code.</p><p><b>Why it helps:</b> It helps you find and fix mistakes.</p><h3>Spreadsheet</h3><p><b>How to use:</b> Type in cells; start a formula with =, such as =SUM(A1:A5).</p><p><b>What it does:</b> Holds small tables and calculations.</p><p><b>How it works:</b> Formulas read other cells and update when you press Enter or click away.</p><p><b>Why it helps:</b> It is quick for organising figures.</p><h3>Research</h3><p><b>How to use:</b> Write or load a strategy, choose your settings and tap Test on all samples.</p><p><b>What it does:</b> Tests your algorithm on many markets.</p><p><b>How it works:</b> Your signal sets a position each day using only past and current prices.</p><p><b>Why it helps:</b> It shows whether a result holds up or was luck.</p><h3>Projects</h3><p><b>How to use:</b> Name your work and save it; open, update or remove it later.</p><p><b>What it does:</b> Keeps several separate copies of your work.</p><p><b>How it works:</b> Each project is stored in this browser.</p><p><b>Why it helps:</b> You can switch between ideas without losing any.</p><h3>Experiment</h3><p><b>How to use:</b> Fill in the four boxes after a test.</p><p><b>What it does:</b> Keeps your write-up and checks key formulas.</p><p><b>How it works:</b> Your text is saved in this browser; the checks compare results with reference values.</p><p><b>Why it helps:</b> It shows what you tried and learned, including failures.</p></section>

<section id="next-move"><h2>Your company’s next move</h2>
<p>Enter every value for the company you are studying.</p>
<div class="paste-import"><label>Paste price data (CSV with Date and Close columns)<textarea id="nmcsvtext" rows="3" placeholder="Date,Close&#10;2026-01-02,102.50&#10;2026-01-05,104.20"></textarea></label><button type="button" id="nm-import">Parse prices into company fields</button></div><p id="nmmsg" role="status"></p><h3>Company</h3><div class="col grp"><label>Company<input id="nm"></label><label>P/E ratio<input id="pe" type="number"></label><label>Industry P/E<input id="ipe" type="number"></label><label>Yearly revenue growth %<input id="gr" type="number"></label><label>Debt ÷ equity<input id="de" type="number" step="0.1"></label></div><h3>Price</h3><div class="col grp"><label>Price now<input id="pr" type="number"></label><label>50-day average<input id="m5" type="number"></label><label>200-day average<input id="m2" type="number"></label><label>RSI (14 days)<input id="rsi" type="number"></label></div><h3>Your money</h3><div class="col grp"><label>Do you own it?<select id="own"><option value="">Choose</option><option>No</option><option>Yes</option></select></label><label>Your capital<input id="cap" type="number"></label><label>Most you’d lose, % of capital<input id="risk" type="number" step="0.5"></label><label>Exit if price falls %<input id="stop" type="number"></label></div><div id="verdict" role="status"></div></section>

<div id="backtest"><section><h2>Backtest a moving average crossover</h2>
<p>Hold the asset while the fast average is above the slow one, otherwise hold cash. Sample prices are made up.</p>
<p class="who"></p><div class="row"><label>Fast days<input id="f" type="number" min="2"></label><label>Slow days<input id="s" type="number" min="3"></label><label>Cost per trade %<input id="c" type="number" min="0" step="0.05"></label><label>Slippage per trade %<input id="slip" type="number" min="0" step="0.05"></label></div>
<p><label>Your own closing prices, oldest first, separated by spaces, new lines or commas (no thousands separators)<textarea id="px" rows="2"></textarea></label></p>
<div class="paste-import"><label>Paste CSV prices with Date and Close columns<textarea id="btcsvtext" rows="3" placeholder="Date,Close&#10;2026-01-02,102.50&#10;2026-01-05,104.20"></textarea></label><button type="button" id="bt-import">Import pasted prices</button></div><input type="hidden" id="pxd">
<button id="new">Fill in sample prices</button>
<p id="msg" role="status"></p>
</section>
<section><h2>Chart</h2><h3>Your company’s price levels</h3><div id="lv"></div><h3>Price and moving averages</h3><p>Highest and lowest points are marked, with each buy and sell.</p><div style="overflow-x:auto"><svg id="g2" viewBox="0 0 400 290" role="img" aria-label="Closing price with moving averages, buy and sell points, highest and lowest" hidden></svg></div><p id="sig"></p><h3>Growth of 1 unit</h3><p id="gt"></p><div style="overflow-x:auto"><svg id="g" viewBox="0 0 800 240" preserveAspectRatio="none" role="img" aria-label="Growth of 1 unit, strategy and buy and hold"></svg></div><p id="gl"></p>
<p><b style="color:var(--a)">Strategy</b> and <b style="color:var(--b)">buy and hold</b>. The graph appears once every value is filled in.</p></section>
<section><h2>Drawdown</h2><p>How far each was below its earlier peak, in %. A long stretch below 0 means a long wait to recover.</p><p id="gd"></p><div style="overflow-x:auto"><svg id="g3" role="img" aria-label="Drawdown of strategy and buy and hold" hidden></svg></div><p id="ddt"></p></section>
<section><h2>Strategy and buy and hold, growth of 1 unit</h2><table id="t"></table><p>Volatility is how much returns swing. Sharpe ratio is return for each unit of that swing; higher is better. Worst fall is the biggest drop from a peak.</p><h3>Recent periods</h3><div style="overflow-x:auto"><table id="per"></table></div><p>Each column ends on the latest price. 1M is 21 trading days, so 1Y is 252. High and low use closing prices. Volatility is shown as a yearly figure. A dash means there is not enough data.</p><h3>Does it hold up over time?</h3><p>The same test split into an earlier and a later half. A rule that works in only one half is less trustworthy.</p><table id="t2"></table></section></div>

<section id="options"><h2>Price a European option</h2>
<div class="row"><label>Type<select id="ty"><option value="">Choose</option><option>Call</option><option>Put</option></select></label><label>Spot<input id="S" type="number"></label><label>Strike<input id="K" type="number"></label><label>Years to expiry<input id="T" type="number" step="0.1"></label><label>Volatility %<input id="v" type="number"></label><label>Interest rate %<input id="r" type="number"></label></div>
<p>Type your own price and Greeks, for example a broker’s quote, to compare them with the model.</p><p id="oe" role="status"></p><div style="overflow-x:auto"><table><tr><th>Measure<th>Your value<th>Model<th>Yours minus model<tr><td>Price<td><input id="u0" type="number" step="any" aria-label="Your price"><td id="m0"><td id="d0"><tr><td>Delta<td><input id="u1" type="number" step="any" aria-label="Your delta"><td id="m1"><td id="d1"><tr><td>Gamma<td><input id="u2" type="number" step="any" aria-label="Your gamma"><td id="m2"><td id="d2"><tr><td>Vega<td><input id="u3" type="number" step="any" aria-label="Your vega"><td id="m3"><td id="d3"><tr><td>Theta<td><input id="u4" type="number" step="any" aria-label="Your theta"><td id="m4"><td id="d4"><tr><td>Rho<td><input id="u5" type="number" step="any" aria-label="Your rho"><td id="m5"><td id="d5"></table></div><p>Delta: price change when the share moves by 1. Gamma: how fast delta changes. Vega: effect of volatility. Theta: effect of one day passing. Rho: effect of interest rates.</p><p>Black-Scholes, no dividends. Vega and rho are per 1 percentage point; theta is per calendar day.</p></section>

<section id="position-size"><h2>Size a position</h2><p>Position sizing decides how much of your money to put at risk on one trade. A good idea sized too large can still ruin an account.</p><p class="who"></p><div class="row"><label>Chance of winning %<input id="w" type="number"></label><label>Win size ÷ loss size<input id="R" type="number" step="0.1"></label><label>Your capital<input id="kc" type="number"></label></div><p id="k" role="status"></p><div style="overflow-x:auto"><table id="kt"></table></div><p id="link"></p><h3>What to enter</h3><p>Chance of winning is the share of similar trades you expect to end in profit. Take it from a long record of your own trades or a tested rule, not from a feeling.</p><p>Win size divided by loss size compares your average winner with your average loser. If winners average 600 and losers 500, enter 1.2.</p><p>Capital is the total money set aside for trading.</p><h3>The formula</h3><p>f = p − (1 − p) / R. Here f is the fraction of capital to risk, p is the chance of winning as a decimal and R is the win to loss ratio.</p><h3>A worked example</h3><p>With p = 0.55 and R = 1.2: f = 0.55 − 0.45 / 1.2 = 0.175. Full Kelly risks 17.5% of capital, or 17,500 out of 100,000. Half Kelly risks 8,750.</p><h3>Money at risk is not position size</h3><p>The Kelly figure here is the amount you lose if the trade fails. If your exit is 8% below the entry, a risk of 8,750 means a position of about 109,375, which is more than 100,000 of capital and would need borrowing. In that case, cut the position.</p><h3>Why many traders use less</h3><p>Your estimates of p and R are uncertain, and overbetting hurts more than underbetting. Full Kelly also brings deep falls in capital. Half or quarter Kelly gives up some growth for a much smoother ride.</p><h3>Before you trade</h3><p>Check that your record is large enough to trust. Count costs, taxes and slippage in your average win and loss. Remember that several open trades can lose together, and that a price gap can jump past your exit.</p></section>
<section id="report"><h2>Your report</h2><p>Built from what you have entered on the other pages, with the results. Download it as a CSV for a spreadsheet, or as a PDF to read or share.</p><p><button id="dc">Download CSV</button> <button id="dp">Download PDF</button></p><div style="overflow-x:auto"><table id="rt"></table></div></section>
<div id="calculator"><section class="qc"><h2>Quant calculator</h2><div class="screen"><input id="ex" aria-label="Expression" autocomplete="off" autocapitalize="off" placeholder="Type a sum, or pick a tool below"><p id="res" role="status">= </p></div>
<div class="pads"><div><div class="keys" id="keys"></div></div><div><div class="tabs" id="ft"></div><div class="fns" id="fn"></div><div id="fm"></div></div></div>
<h3>Stored variables</h3><p id="vars">None yet. Type name = value, for example r = 0.02,-0.01 in square brackets.</p><button id="clr">Clear variables</button></section>
<section><h2>Graph</h2><h3>Plot a function of x</h3><div class="row"><label>y =<input id="gf" placeholder="x^2"></label><label>x from<input id="ga" type="number"></label><label>x to<input id="gb" type="number"></label></div><h3>Or plot lists of values</h3><div class="row"><label>x values<input id="gx" placeholder="1,2,3,4"></label><label>y values<input id="gy" placeholder="2,4,5,8"></label></div><p id="gm" role="status"></p><svg id="qg" viewBox="0 0 800 400" role="img" aria-label="Your graph" hidden></svg></section>
<section><h2>Formula list</h2><p>Rates are decimals (0.05 means 5%). Lists go in square brackets.</p><div style="overflow-x:auto"><table id="fl"></table></div></section></div>
<section id="ide"><h2>Model workbench</h2><p>Write your model in JavaScript or Python. Python needs an internet connection and takes longer the first time. Results and errors open on the Output page.</p><label>Language<select id="lang"><option value="js">JavaScript</option><option value="py">Python</option></select></label><p><label for="code">Code (Ctrl+Enter or ⌘+Enter runs it)</label></p><div class="ed"><pre id="ln" aria-hidden="true"></pre><div><pre id="hl" aria-hidden="true"></pre><textarea id="code" spellcheck="false" wrap="off" autocapitalize="off"></textarea></div></div><br><button id="run">Run code</button></section>
<section id="output"><h2>Output and bugs</h2><p id="st" role="status">Run code from the IDE page to see results here.</p><h3>Output</h3><pre id="so"></pre><h3>Bugs</h3><pre id="se"></pre><p>This reports syntax and runtime errors. It can’t tell whether your formulas or assumptions are right.</p><a href="#ide">Back to the code</a></section>
<section id="sheet"><h2>Spreadsheet</h2><p>Type numbers, text or formulas such as =A1*B1, =SUM(A1:A5), AVERAGE, MIN or MAX. Press Enter or click away to calculate.</p><div style="overflow-x:auto"><table id="grid"></table></div><p><button id="sc">Download CSV</button></p></section>
<section id="research"><h2>Research environment</h2>
<p>Write signal(prices, i) in JavaScript. It sees prices up to today and returns your position: 1 is fully invested, 0 is cash, -1 is short. As on the Backtest page, the trade happens one day after the signal. Helpers: sma(prices, n), mean(list), sd(list), returns(prices).</p>
<div class="row"><label>Start from<select id="rt2"><option value="0">Trend following</option><option value="1">Mean reversion</option><option value="2">Volatility control</option><option value="3">Adjustable average</option></select></label><label>Cost per trade %<input id="rcost" type="number" min="0" step="0.05" value="0.1"></label><label>Slippage per trade %<input id="rslip" type="number" min="0" step="0.05" value="0.05"></label><label>Sample set number<input id="rseed" type="number" value="1"></label></div>
<div class="row"><label>Years of data<select id="ry"><option>1</option><option selected>3</option><option>5</option><option>10</option></select></label><label>Sample sets per market<select id="rn"><option selected>1</option><option>20</option><option>100</option></select></label><label>Period tested<select id="rpart"><option value="all">Whole period</option><option value="build">Build part (first 70%)</option><option value="unseen">Unseen part (last 30%)</option></select></label><label>Settings to try (n), up to 5<input type="text" id="rset" placeholder="10, 20, 50"></label></div>
<p>Settings are passed to your code as a third value, n. Try the “Adjustable average” template. Build your idea on the first 70%, then check the unseen part once.</p>
<div class="paste-import"><label>Paste historical prices (CSV with Date and Close columns, or one price per line)<textarea id="research-csv" rows="3" placeholder="Date,Close&#10;2026-01-02,102.50&#10;2026-01-05,104.20"></textarea></label><button type="button" id="research-import">Parse research prices</button></div><p><label>Where the prices came from (site, company, dates)<input type="text" id="rsrc"></label></p><p><label>Imported prices<textarea id="rdata" rows="2"></textarea></label></p>
<p><button id="rload" type="button">Load template</button></p>
<p><label>Your algorithm<textarea id="rc" rows="10" spellcheck="false" style="font-size:.9rem">function signal(prices, i) {
  if (i < 49) return 0;
  return sma(prices, 20) > sma(prices, 50) ? 1 : 0;
}</textarea></label></p>
<button id="rrun" type="button">Test on all samples</button><p id="rmsg" role="status"></p><div style="overflow-x:auto"><table id="rres"></table></div>
<p>Samples are made up. Prices you import, or paste on the Backtest page, are tested too. Short positions ignore borrowing fees. Change the sample set number to check that a result isn’t luck.</p></section>
<section id="experiment"><h2>My experiment</h2><p>Write about one test honestly. A failed idea is still a useful result.</p><p><label>My idea, and why it might work<textarea id="x1" rows="3"></textarea></label></p><p><label>How I tested it (data, period, costs, settings)<textarea id="x2" rows="3"></textarea></label></p><p><label>What happened, including what failed<textarea id="x3" rows="3"></textarea></label></p><p><label>What I learned and would try next<textarea id="x4" rows="3"></textarea></label></p><h3>Formula checks</h3><p>Each result is calculated by this site now and compared with a standard reference value.</p><div style="overflow-x:auto"><table id="checks"></table></div><h3>Check your own values</h3><p>Choose a formula, enter each value, then enter the answer you worked out yourself. Rates are decimals (0.05 means 5%).</p><p><label>Formula<select data-p="cf"></select></label></p><div class="row" id="cv"></div><p><button type="button" id="cgo">Check my answer</button></p><p id="cres" role="status"></p></section>
<section id="projects"><h2>Your projects</h2><p>A project is a saved copy of all your values, code and spreadsheet. Projects stay in this browser.</p>
<div class="row"><label>Project name<input type="text" data-p="name"></label></div><p><button id="padd" type="button">Save current work as a new project</button></p><p id="pmsg" role="status"></p><div id="plist"></div>
<h3>Back up</h3><p>Clearing browser data deletes your work. Keep a backup file. Importing adds to your projects and replaces nothing.</p><div class="paste-import"><button type="button" id="bex">Export backup</button><label>Paste backup JSON<textarea id="backup-json" rows="3" placeholder="Paste the contents of a QUANTIZE backup JSON here"></textarea></label><button type="button" id="backup-import">Import pasted backup</button></div><p id="bmsg" role="status"></p>
<h3>Compare two projects</h3><div class="row"><label>First<select data-p="ca"></select></label><label>Second<select data-p="cb"></select></label></div><p id="cmsg" role="status"></p><div style="overflow-x:auto"><table id="cmp"></table></div></section>
<p><button id="wipe" type="button">Clear all values</button></p>
<p class="foot">For learning and research. Past results don’t predict future returns, and this isn’t investment advice.</p>
</main><script>
const $=id=>document.getElementById(id),num=id=>+$(id).value;
let sample;
function make(seed=7){let p=100,t=seed>>>0;const rnd=()=>{t=t+0x6D2B79F5|0;let x=Math.imul(t^t>>>15,1|t);x=x+Math.imul(x^x>>>7,61|x)^x;return((x^x>>>14)>>>0)/4294967296};
 sample=Array.from({length:756},()=>p*=Math.exp(.0003+.013*Math.sqrt(-2*Math.log(1-rnd()))*Math.cos(6.2832*rnd())))}
// full-size labelled chart; series: {name,col,data,start}
function bigChart(svg,o){
 const W=Math.max(svg.parentNode.clientWidth||900,760),H=Math.round(Math.min(Math.max(innerHeight*.84,540),800)),L=84,R=86,T=60,B=46;
 const all=o.series.flatMap(q=>q.data),min=Math.min(...all),max=Math.max(...all),pad=(max-min)*.09||Math.abs(max)*.05||1,y0=min-pad,y1=max+pad,x0=o.x0,x1=o.x0+o.n-1;
 const X=v=>L+(v-x0)/(x1-x0||1)*(W-L-R),Y=v=>H-B-(v-y0)/(y1-y0)*(H-T-B);
 const nice=r=>{const m=10**Math.floor(Math.log10(r)),k=r/m;return(k<=1?1:k<=2?2:k<=2.5?2.5:k<=5?5:10)*m};
 const txt=(x,y,t,a="middle",size=13,extra="")=>`<text x="${x}" y="${y}" fill="var(--ink)" font-size="${size}" text-anchor="${a}" ${extra}>${t}</text>`;
 const ys=nice((y1-y0)/9),xs=Math.max(1,Math.round(nice((x1-x0||1)/(o.lab?Math.max(2,Math.floor((W-L-R)/140)):10)))),dec=Math.max(0,Math.min(6,1-Math.floor(Math.log10(ys))));
 let h=txt(L,26,o.title,"start",18,'font-weight="700"'),lx=L;
 o.series.forEach(q=>{h+=`<rect x="${lx}" y="43" width="18" height="6" rx="3" fill="var(${q.col})"/>`+txt(lx+25,51,q.name,"start");lx+=55+q.name.length*7.2});
 for(let v=Math.ceil(y0/ys)*ys;v<=y1;v+=ys)h+=`<line x1="${L}" x2="${W-R}" y1="${Y(v)}" y2="${Y(v)}" stroke="var(--line)"/>`+txt(L-10,Y(v)+4,v.toFixed(dec),"end");
 for(let v=Math.ceil(x0/xs)*xs;v<=x1;v+=xs)h+=`<line y1="${T}" y2="${H-B}" x1="${X(v)}" x2="${X(v)}" stroke="var(--line)"/>`+txt(X(v),H-B+20,o.lab?o.lab(v):v);
 h+=`<line x1="${L}" x2="${L}" y1="${T}" y2="${H-B}" stroke="var(--ink)"/><line x1="${L}" x2="${W-R}" y1="${H-B}" y2="${H-B}" stroke="var(--ink)"/>`;
 h+=txt((L+W-R)/2,H-14,o.xl,"middle",14)+txt(20,(T+H-B)/2,o.yl,"middle",14,`transform="rotate(-90 20 ${(T+H-B)/2})"`);
 if(o.ref!==undefined&&o.ref>=y0&&o.ref<=y1)h+=`<line x1="${L}" x2="${W-R}" y1="${Y(o.ref)}" y2="${Y(o.ref)}" stroke="var(--mute)" stroke-dasharray="6 6"/>`;
 o.series.forEach(q=>h+=`<polyline data-series="${String(q.name).replace(/["&<>]/g,"")}" fill="none" stroke="var(${q.col})" stroke-width="2" points="${q.data.map((v,i)=>`${X(q.start+i)},${Y(v)}`).join(" ")}"/>`);
 (o.marks||[]).forEach(m=>{const x=X(m.day),y=Y(m.price)+(m.buy?15:-15);h+=`<path d="M${x} ${y+(m.buy?-8:8)}l-6 ${m.buy?11:-11}h12z" fill="${m.buy?"#1faf5f":"#e5484d"}"><title>${m.buy?"Buy":"Sell"}: day ${m.day}, price ${m.price.toFixed(2)}</title></path>`+txt(x,y+(m.buy?16:-8),m.buy?"B":"S","middle",11,'font-weight="700"')});
 const d=o.series[0].data;if(!o.noext)[["Highest",Math.max(...d),-10],["Lowest",Math.min(...d),18]].forEach(([n,v,dy])=>{const k=d.indexOf(v)+o.series[0].start,x=X(k);
  h+=`<circle cx="${x}" cy="${Y(v)}" r="4.5" fill="var(--ink)"/>`+txt(x,Y(v)+dy,`${n} ${v.toFixed(2)} (${o.lab?o.lab(k):"day "+k})`,x<L+90?"start":x>W-R-90?"end":"middle",12,'font-weight="700" stroke="var(--card)" stroke-width="4" paint-order="stroke"')});
 let last=-1e9;o.series.map(q=>({q,v:q.data.at(-1)})).sort((a,b)=>b.v-a.v).forEach(({q,v})=>{last=Math.max(Y(v)+4,last+15);h+=`<text x="${W-R+8}" y="${last}" font-size="12" font-weight="700" fill="var(${q.col})">${v.toFixed(2)}</text>`});
 h+=`<line class="cur" y1="${T}" y2="${H-B}" stroke="var(--ink)" stroke-dasharray="3 3" visibility="hidden"/>`;
 svg.setAttribute("viewBox",`0 0 ${W} ${H}`);svg.removeAttribute("preserveAspectRatio");svg.style.cssText=`width:${W}px;height:${H}px;max-width:none`;svg.dataset.inspectXmin=String(L);svg.dataset.inspectXmax=String(W-R);svg.dataset.inspectCount=String(o.n);svg.dataset.inspectSeries=JSON.stringify(o.series.map(q=>({name:q.name,values:q.data,start:q.start||0})));svg.dataset.inspectLabels=JSON.stringify(Array.from({length:o.n},(_,k)=>o.lab?o.lab(o.x0+k):`Day ${o.x0+k}`));svg.innerHTML=h;svg.toggleAttribute("hidden",false);
 const out=o.out,hint="Point at or tap the graph to read exact values.";out.textContent=hint;
 svg.onpointermove=svg.onpointerdown=e=>{const r=svg.getBoundingClientRect(),day=Math.round(x0+((e.clientX-r.left)*W/r.width-L)/(W-L-R)*(x1-x0));if(day<x0||day>x1)return;
  const c=svg.querySelector(".cur");c.setAttribute("x1",X(day));c.setAttribute("x2",X(day));c.setAttribute("visibility","visible");
  out.textContent=`${o.lab?o.lab(day):"Day "+day}: `+o.series.filter(q=>day>=q.start).map(q=>`${q.name} ${q.data[day-q.start].toFixed(2)}`).join(", ")};
}
let chartRange=126,chartStyle="both",chartArgs;const chartOn={st:true,bb:false,rsi:false,macd:true};
// SuperTrend (10, 3): a trailing line below price in an uptrend, above it in a downtrend
function superTrend(c){let atr=0,up,dn,dir=1;return c.map((q,i)=>{const pc=i?c[i-1].c:q.c,tr=Math.max(q.h-q.l,Math.abs(q.h-pc),Math.abs(q.l-pc));atr=i<10?atr+(tr-atr)/(i+1):(atr*9+tr)/10;
 const mid=(q.h+q.l)/2,u=mid+3*atr,d=mid-3*atr,pu=up,pd=dn;up=i&&u>pu&&pc<=pu?pu:u;dn=i&&d<pd&&pc>=pd?pd:d;if(i)dir=q.c>pu?1:q.c<pd?-1:dir;return i<9?null:{v:dir>0?dn:up,dir}})}
// indicators use the whole price series, so a short range still starts with correct values
function indicators(p){
 const ema=(a,n)=>{const k=2/(n+1);let e=a[0];return a.map(x=>e+=k*(x-e))};
 const bb=p.map((_,i)=>{if(i<19)return null;const w=p.slice(i-19,i+1),m=w.reduce((a,b)=>a+b)/20,d=Math.sqrt(w.reduce((t,x)=>t+(x-m)**2,0)/20);return{m,u:m+2*d,l:m-2*d}});
 // RSI, 14 days, Wilder smoothing
 let up=0,dn=0;const rsi=p.map((x,i)=>{if(!i)return null;const ch=x-p[i-1],g=Math.max(ch,0),l=Math.max(-ch,0);if(i<=14){up+=g/14;dn+=l/14}else{up=(up*13+g)/14;dn=(dn*13+l)/14}return i<14?null:up+dn?100*up/(up+dn):50});
 const slow=ema(p,26),line=ema(p,12).map((v,i)=>v-slow[i]),sig=ema(line.slice(25),9);
 return{bb,rsi,macd:p.map((_,i)=>i<33?null:{m:line[i],s:sig[i-25],h:line[i]-sig[i-25]})}}
// real open/high/low from a CSV; otherwise each candle opens at the previous close
function candles(p){let m={};try{const o=JSON.parse($("pxd").value);if(o.px.trim()===$("px").value.trim())m=o}catch(e){}
 const made=!$("px").value.trim()||!!m.sample,real=!!m.o&&m.o.length===p.length;
 const list=p.map((c,i)=>{if(real)return{o:+m.o[i],h:+m.h[i],l:+m.l[i],c,v:m.v?+m.v[i]:0};const o=i?p[i-1]:c,w=made?c*.008:0,q=n=>Math.abs(Math.sin((i+1)*n));return{o,c,h:Math.max(o,c)+w*q(12.9898),l:Math.min(o,c)-w*q(78.233),v:0}});
 return{list,note:real?"":made?"Sample candles: the wicks are made up.":"Closing prices only: each candle opens at the previous close, so there are no wicks. Upload a CSV with Open, High and Low for full candles."}}
function priceChart(p,f,s,marks,D){
 chartArgs=[p,f,s,marks,D];const svg=$("g2"),wrap=svg.parentNode,out=$("gt");
 const UP="#5fb98e",DOWN="#e0714f",FAST="#4c8dff",SLOW="#f5a623";
 let bar=$("rng");if(!bar){bar=document.createElement("div");bar.id="rng";bar.style.cssText="display:flex;gap:6px;flex-wrap:wrap;margin-top:8px";wrap.before(bar)}
 const opts=[["1M",21],["2M",42],["3M",63],["6M",126],["1Y",252],["All",0]].filter(([,n])=>n<p.length);
 if(!opts.some(o=>o[1]===chartRange))chartRange=0;
 bar.innerHTML="";if(opts.length>1)opts.forEach(([t,n])=>{const b=document.createElement("button");b.type="button";b.textContent=t;b.setAttribute("aria-pressed",n===chartRange);b.style.cssText="padding:4px 14px;font-size:.85rem"+(n===chartRange?";outline:2px solid var(--ink)":"");b.onclick=()=>{chartRange=n;priceChart(...chartArgs)};bar.append(b)});
 [["Both","both"],["Candles","candle"],["Line","line"]].forEach(([t,v])=>{const b=document.createElement("button");b.type="button";b.textContent=t;b.setAttribute("aria-pressed",v===chartStyle);b.style.cssText="padding:4px 14px;font-size:.85rem"+(v===chartStyle?";outline:2px solid var(--ink)":"");b.onclick=()=>{chartStyle=v;priceChart(...chartArgs)};bar.append(b)});
 [["SuperTrend","st"],["Bollinger","bb"],["RSI","rsi"],["MACD","macd"]].forEach(([t,v])=>{const b=document.createElement("button");b.type="button";b.textContent=t;b.setAttribute("aria-pressed",chartOn[v]);b.style.cssText="padding:4px 14px;font-size:.85rem"+(chartOn[v]?";outline:2px solid var(--ink)":"");b.onclick=()=>{chartOn[v]=!chartOn[v];priceChart(...chartArgs)};bar.append(b)});
 const from=chartRange?p.length-chartRange:0,d=p.slice(from),N=d.length,K=candles(p),cs=K.list.slice(from),line=chartStyle==="line",vmax=Math.max(...cs.map(q=>q.v)),VH=vmax>0?80:0,I=indicators(p),bb=I.bb.slice(from),rs=I.rsi.slice(from),mc=I.macd.slice(from),PH=chartOn.rsi&&chartOn.macd?130:180,st=superTrend(K.list).slice(from),first=from+1,end=p.length;
 const avg=n=>p.map((_,k)=>k<n-1?null:p.slice(k-n+1,k+1).reduce((a,b)=>a+b)/n).slice(from);
 const lines=[[f,FAST],[s,SLOW]].filter(([n])=>p.length>=n).map(([n,col])=>({name:n+"-day average",col,v:avg(n)}));
 const W=Math.max(wrap.clientWidth||900,300),H0=Math.round(Math.min(Math.max(innerHeight*.84,500),800)),H=H0+(chartOn.rsi?PH:0)+(chartOn.macd?PH:0),L=12,R=74,T=84,B=38;
 const all=d.concat(chartOn.st?st.flatMap(q=>q?[q.v]:[]):[],chartOn.bb?bb.flatMap(q=>q?[q.u,q.l]:[]):[],line?[]:cs.flatMap(q=>[q.h,q.l]),...lines.map(q=>q.v.filter(v=>v!==null))),lo=Math.min(...all),hi=Math.max(...all),pad=(hi-lo)*.1||hi*.02||1,y0=lo-pad,y1=hi+pad,PB=H0-B;
 const X=k=>L+8+k/(N-1||1)*(W-L-R-16),Y=v=>T+(y1-v)/(y1-y0)*(PB-T-VH);
 const change=d[N-1]-d[0],pct=change/d[0]*100,main=change<0?DOWN:UP;
 const txt=(x,y,t,size=13,extra="",fill="var(--ink)")=>`<text x="${x}" y="${y}" font-size="${size}" fill="${fill}" ${extra}>${t}</text>`;
 const raw=(y1-y0)/7,m=10**Math.floor(Math.log10(raw)),step=m*(raw/m<=1?1:raw/m<=2?2:raw/m<=5?5:10),dec=Math.max(0,Math.min(6,1-Math.floor(Math.log10(step))));
 let h=`<defs><linearGradient id="fillp" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="${main}" stop-opacity=".38"/><stop offset="1" stop-color="${main}" stop-opacity="0"/></linearGradient></defs>`;
 const safe=t=>t.replace(/[&<>]/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;"}[c])),name=safe($("nm").value.trim()||(K.note.startsWith("Sample")?"Sample":"Your prices"));
 const legend=k=>{const q=cs[k],i=from+k,ch=i?q.c-p[i-1]:0,col=q.c>=q.o?UP:DOWN,n=v=>`<tspan fill="${col}">${v.toFixed(2)}</tspan>`;return`${name.slice(0,18)} · 1D   O${n(q.o)} H${n(q.h)} L${n(q.l)} C${n(q.c)} <tspan fill="${col}">${ch<0?"−":"+"}${Math.abs(ch).toFixed(2)} (${i?Math.abs(ch/p[i-1]*100).toFixed(2):"0.00"}%)</tspan>`};
 h+=txt(L,24,legend(N-1),13,'class="lg"')+(chartOn.st&&st[N-1]?txt(L,46,`SuperTrend 10 3  <tspan fill="${st[N-1].dir>0?UP:DOWN}">${st[N-1].v.toFixed(2)}</tspan>`,12):"")+txt(L,66,`${change<0?"▼":"▲"} ${Math.abs(pct).toFixed(2)}% over the range shown`,12,"",main);
 let lx=L;[{name:"Close",col:chartStyle==="both"?"var(--ink)":main},...lines].forEach(q=>{h+=`<rect x="${lx}" y="78" width="14" height="4" rx="2" fill="${q.col}"/>`+txt(lx+20,85,q.name,12);lx+=40+q.name.length*7.4});
 for(let v=Math.ceil(y0/step)*step;v<=y1;v+=step)h+=`<line x1="${L}" x2="${W-R}" y1="${Y(v)}" y2="${Y(v)}" stroke="var(--line)" stroke-opacity=".7"/>`+txt(W-R+10,Y(v)+4,v.toFixed(dec),12);
 const ticks=Math.min(N-1,Math.max(1,Math.floor(W/(D?160:130))));let prev=-1;
 for(let t=0;t<=ticks;t++){const k=Math.round((N-1)*t/(ticks||1));if(k===prev)continue;prev=k;h+=`<line x1="${X(k)}" x2="${X(k)}" y1="${T}" y2="${H-B}" stroke="var(--line)"/>`+txt(X(k),H-B+20,dayName(D,first+k),12,`text-anchor="${t===0?"start":t===ticks?"end":"middle"}"`)}
 const pts=d.map((v,k)=>`${X(k)},${Y(v)}`).join(" ");
 const path=(a,f,col,w=1.4,seriesName="Indicator")=>{const q=a.map((v,k)=>v===null?"":`${X(k)},${f(v)}`).join(" ");return`<polyline data-series="${seriesName}" fill="none" stroke="${col}" stroke-width="${w}" points="${q}"/>`};
 if(chartOn.bb){const v=bb.map((q,k)=>q&&[X(k),q]).filter(Boolean);if(v.length>1)h+=`<polygon fill="#7c6cff" fill-opacity=".12" points="${v.map(([x,q])=>`${x},${Y(q.u)}`).join(" ")} ${v.reverse().map(([x,q])=>`${x},${Y(q.l)}`).join(" ")}"/>`;
  h+=path(bb.map(q=>q&&q.u),Y,"#7c6cff",1.4,"Bollinger upper")+path(bb.map(q=>q&&q.l),Y,"#7c6cff",1.4,"Bollinger lower")+txt(W-R,101,"Shaded: Bollinger Bands (20, 2)",11,'text-anchor="end"')}
 if(line)h+=`<polygon points="${X(0)},${PB} ${pts} ${X(N-1)},${PB}" fill="url(#fillp)"/><polyline data-series="Close" points="${pts}" fill="none" stroke="${main}" stroke-width="2.2"/>`;
 const g=Math.max(1,Math.ceil(N/((W-L-R)/5))),bw=Math.max(2,Math.min(18,(W-L-R-16)/(N-1||1)*g*.7));
 for(let j=0;j<N;j+=g){const q=cs.slice(j,j+g),o=q[0].o,c=q.at(-1).c,x=X(j+(q.length-1)/2),col=c>=o?UP:DOWN;
  if(!line)h+=`<line x1="${x}" x2="${x}" y1="${Y(Math.max(...q.map(z=>z.h)))}" y2="${Y(Math.min(...q.map(z=>z.l)))}" stroke="${col}" stroke-width="1.2"/><rect x="${x-bw/2}" y="${Y(Math.max(o,c))}" width="${bw}" height="${Math.max(1,Math.abs(Y(o)-Y(c)))}" fill="${col}"/>`;
  if(VH){const v=q.reduce((t,z)=>t+z.v,0)/q.length/vmax*(VH-8);h+=`<rect x="${x-bw/2}" y="${PB-v}" width="${bw}" height="${v}" fill="${col}" fill-opacity=".4"/>`}}
 if(chartStyle==="both")h+=`<polyline data-series="Close" fill="none" stroke="var(--ink)" stroke-width="1.6" points="${pts}"/>`;if(chartStyle==="candle")h+=`<polyline data-series="Close" fill="none" stroke="transparent" stroke-width="12" points="${pts}"/>`;
 if(g>1&&!line)h+=txt(W-R,85,`Each candle covers ${g} days`,11,'text-anchor="end"');
 lines.forEach(q=>h+=`<polyline data-series="${q.name}" fill="none" stroke="${q.col}" stroke-width="1.6" points="${q.v.map((v,k)=>v===null?"":`${X(k)},${Y(v)}`).join(" ")}"/>`);
 marks.filter(q=>q.day>=first).forEach(q=>{const x=X(q.day-first),z=cs[q.day-first],y=line?Y(q.price)+(q.buy?14:-14):Y(q.buy?z.l:z.h)+(q.buy?14:-14);h+=`<path d="M${x} ${y+(q.buy?-7:7)}l-6 ${q.buy?11:-11}h12z" fill="${q.buy?UP:DOWN}" stroke="var(--card)"><title>${q.buy?"Buy":"Sell"}: ${dayName(D,q.day)}, price ${q.price.toFixed(2)}</title></path>`+txt(x,y+(q.buy?17:-9),q.buy?"B":"S",11,'text-anchor="middle" font-weight="700"')});
 const hs=line?d:cs.map(q=>q.h),ls=line?d:cs.map(q=>q.l);[["High",Math.max(...hs),-10,hs],["Low",Math.min(...ls),19,ls]].forEach(([n,v,dy,a])=>{const x=X(a.indexOf(v));h+=`<circle cx="${x}" cy="${Y(v)}" r="3.5" fill="var(--ink)"/>`+txt(x,Y(v)+dy,`${n} ${v.toFixed(2)}`,12,`font-weight="700" stroke="var(--card)" stroke-width="4" paint-order="stroke" text-anchor="${x<70?"start":x>W-R-70?"end":"middle"}"`)});
 if(chartOn.st){st.forEach((q,k)=>{const a=st[k-1];if(q&&a&&a.dir===q.dir)h+=`<line x1="${X(k-1)}" y1="${Y(a.v)}" x2="${X(k)}" y2="${Y(q.v)}" stroke="${q.dir>0?"#d8d8d8":"#777777"}" stroke-width="2.4"/>`})}
 let top=PB+8;
 const pane=(title,lo,hi,levels,draw)=>{const f=v=>top+20+(hi-v)/(hi-lo||1)*(PH-26);h+=`<line x1="${L}" x2="${W-R}" y1="${top}" y2="${top}" stroke="var(--mute)"/>`+txt(L,top+14,title,12,'font-weight="700"');
  levels.forEach(v=>h+=`<line x1="${L}" x2="${W-R}" y1="${f(v)}" y2="${f(v)}" stroke="var(--line)" stroke-dasharray="4 4"/>`+txt(W-R+10,f(v)+4,+v.toFixed(2),11));draw(f);top+=PH};
 if(chartOn.rsi)pane("RSI (14)",0,100,[30,70],f=>h+=path(rs,f,"#c084fc"));
 if(chartOn.macd){const m=Math.max(1e-9,...mc.flatMap(q=>q?[Math.abs(q.m),Math.abs(q.s),Math.abs(q.h)]:[]));pane("MACD (12, 26, 9): blue MACD, orange signal",-m,m,[0],f=>{mc.forEach((q,k)=>{if(q)h+=`<rect x="${X(k)-Math.max(1,(W-L-R)/N*.3)}" y="${Math.min(f(q.h),f(0))}" width="${Math.max(2,(W-L-R)/N*.6)}" height="${Math.abs(f(q.h)-f(0))}" fill="${q.h>=0?(k&&mc[k-1]&&q.h<mc[k-1].h?"#b8e0d2":"#4f9e8a"):(k&&mc[k-1]&&q.h>mc[k-1].h?"#f2c4c4":"#d9595c")}"/>`});h+=path(mc.map(q=>q&&q.m),f,FAST)+path(mc.map(q=>q&&q.s),f,SLOW)})}
 const tag=(y,v,col)=>`<rect x="${W-R+4}" y="${y-11}" width="${R-6}" height="22" rx="4" fill="${col}"/>`+txt(W-R+4+(R-6)/2,y+4,v,12,'text-anchor="middle" font-weight="700"',"#fff");
 if(chartOn.st&&st[N-1])h+=tag(Y(st[N-1].v),st[N-1].v.toFixed(2),st[N-1].dir>0?"#2f6b2c":"#8a2a20");
 h+=`<line x1="${L}" x2="${W-R}" y1="${Y(d[N-1])}" y2="${Y(d[N-1])}" stroke="${main}" stroke-dasharray="2 4"/>`+tag(Y(d[N-1]),d[N-1].toFixed(2),main);
 h+=`<g class="cur" visibility="hidden"><line class="vx" y1="${T}" y2="${H-B}" stroke="var(--mute)" stroke-dasharray="4 4"/><line class="hz" x1="${L}" x2="${W-R}" stroke="var(--mute)" stroke-dasharray="4 4"/><circle r="5" fill="${main}" stroke="var(--card)" stroke-width="2"/><g class="tg"></g><g class="dt"></g></g>`;
 svg.setAttribute("viewBox",`0 0 ${W} ${H}`);svg.setAttribute("preserveAspectRatio","none");svg.style.cssText=`width:${W}px;height:${H}px;max-width:none`;svg.dataset.inspectXmin=String(L+8);svg.dataset.inspectXmax=String(W-R-8);svg.dataset.inspectCount=String(N);svg.dataset.inspectSeries=JSON.stringify([{name:"Close",values:d},...lines.map(q=>({name:q.name,values:q.v})),...(chartOn.bb?[{name:"Bollinger upper",values:bb.map(q=>q?.u??null)},{name:"Bollinger lower",values:bb.map(q=>q?.l??null)}]:[])]);svg.dataset.inspectLabels=JSON.stringify(Array.from({length:N},(_,k)=>dayName(D,first+k)));svg.innerHTML=h;svg.toggleAttribute("hidden",false);
 out.textContent="Point at or tap the graph to read exact values. "+(line?"":K.note);
 svg.onpointermove=svg.onpointerdown=e=>{const r=svg.getBoundingClientRect(),k=Math.max(0,Math.min(N-1,Math.round(((e.clientX-r.left)*W/r.width-L-8)/(W-L-R-16)*(N-1)))),x=X(k),y=Y(d[k]),q=c=>svg.querySelector(c);
  const py=(e.clientY-r.top)*H/r.height,inPrice=py>=T&&py<=PB-VH,cy=inPrice?py:y,price=y1-(cy-T)/(PB-T-VH)*(y1-y0);
  q(".cur").setAttribute("visibility","visible");q(".vx").setAttribute("x1",x);q(".vx").setAttribute("x2",x);q(".hz").setAttribute("y1",cy);q(".hz").setAttribute("y2",cy);q(".cur circle").setAttribute("cx",x);q(".cur circle").setAttribute("cy",y);
  q(".tg").innerHTML=tag(cy,price.toFixed(2),"#3a3f4b");q(".lg").innerHTML=legend(k);
  const bx=Math.max(L,Math.min(W-R-100,x-50));q(".dt").innerHTML=`<rect x="${bx}" y="${H-B+5}" width="100" height="22" rx="3" fill="#3a3f4b"/>`+txt(bx+50,H-B+20,dayName(D,first+k),12,'text-anchor="middle"',"#fff");
  out.textContent=`${dayName(D,first+k)}: `+(line?`close ${d[k].toFixed(2)}`:`open ${cs[k].o.toFixed(2)}, high ${cs[k].h.toFixed(2)}, low ${cs[k].l.toFixed(2)}, close ${d[k].toFixed(2)}`)+lines.filter(l=>l.v[k]!==null).map(l=>`, ${l.name} ${l.v[k].toFixed(2)}`).join("")+(chartOn.bb&&bb[k]?`, bands ${bb[k].l.toFixed(2)} to ${bb[k].u.toFixed(2)}`:"")+(chartOn.rsi&&rs[k]!==null?`, RSI ${rs[k].toFixed(1)}`:"")+(chartOn.macd&&mc[k]?`, MACD ${mc[k].m.toFixed(2)}, signal ${mc[k].s.toFixed(2)}`:"")};
}
// redraw whenever the space for the graphs changes width
{let width=0,wait;new ResizeObserver(([e])=>{const w=Math.round(e.contentRect.width);if(!w||w===width)return;width=w;clearTimeout(wait);wait=setTimeout(test,60)}).observe($("g2").parentNode)}
function stats(r){let e=1,peak=1,dd=0;r.forEach(x=>{e*=1+x;peak=Math.max(peak,e);dd=Math.min(dd,e/peak-1)});
 const m=r.reduce((a,b)=>a+b,0)/r.length,sd=Math.sqrt(r.reduce((a,b)=>a+(b-m)**2,0)/(r.length-1));
 return[(e-1)*100,(e**(252/r.length)-1)*100,sd*Math.sqrt(252)*100,sd?m/sd*Math.sqrt(252):0,dd*100]}
function frame(x0,x1,y0,y1,xl,yl,keys){
 const px=x=>58+(x-x0)/(x1-x0||1)*325,py=y=>245-(y-y0)/(y1-y0||1)*200,n=v=>+v.toPrecision(3),txt=(x,y,t,a="middle",extra="")=>`<text x="${x}" y="${y}" fill="var(--ink)" font-size="11" text-anchor="${a}" ${extra}>${t}</text>`;
 let s="";for(let i=0;i<=4;i++){const x=x0+(x1-x0)*i/4,y=y0+(y1-y0)*i/4;
  s+=`<line x1="58" x2="383" y1="${py(y)}" y2="${py(y)}" stroke="var(--line)"/><line y1="45" y2="245" x1="${px(x)}" x2="${px(x)}" stroke="var(--line)"/>`+txt(52,py(y)+4,n(y),"end")+txt(px(x),261,n(x))}
 s+=txt(220,282,xl)+txt(14,145,yl,"middle",'transform="rotate(-90 14 145)"');
 keys.forEach(([name,col],i)=>s+=`<rect x="58" y="${3+i*13}" width="14" height="8" rx="4" fill="var(${col})"/>`+txt(78,11+i*13,name,"start"));
 return{s,px,py}}
function extremes(d,G,first){return[["Highest",Math.max(...d),-8],["Lowest",Math.min(...d),15]].map(([name,v,dy])=>{const k=d.indexOf(v),x=G.px(k+first),y=G.py(v);
 return`<circle cx="${x}" cy="${y}" r="3.5" fill="var(--ink)"/><text x="${x}" y="${y+dy}" font-size="10" font-weight="700" fill="var(--ink)" stroke="var(--card)" stroke-width="3" paint-order="stroke" text-anchor="${x<140?"start":x>300?"end":"middle"}">${name} ${v.toFixed(2)} (day ${k+first})</text>`}).join("")}
function periods(p,A,D){
 const P=[["1M",21],["2M",42],["3M",63],["6M",126],["1Y",252]],pc=x=>x.toFixed(2)+"%";
 const d=P.map(([,n])=>{if(p.length<=n)return null;const w=p.slice(-n-1),from=p.length-n-1,at=v=>v.toFixed(2)+(D?" ("+dayName(D,from+w.lastIndexOf(v)+1)+")":"");
  return{hold:stats(w.slice(1).map((v,i)=>v/w[i]-1)),st:A.length>=n?stats(A.slice(-n)):null,hi:at(Math.max(...w)),lo:at(Math.min(...w))}});
 const row=(name,f)=>"<tr><td>"+name+"</td>"+d.map(x=>"<td>"+(x&&f(x)||"–")+"</td>").join("")+"</tr>",st=i=>x=>x.st&&pc(x.st[i]),h=i=>x=>pc(x.hold[i]);
 $("per").innerHTML="<tr><th>Measure</th>"+P.map(x=>"<th>"+x[0]+"</th>").join("")+"</tr>"+row("Strategy return",st(0))+row("Buy and hold return",h(0))+row("Strategy volatility",st(2))+row("Buy and hold volatility",h(2))+row("Strategy worst fall",st(4))+row("Buy and hold worst fall",h(4))+row("Highest close",x=>x.hi)+row("Lowest close",x=>x.lo)}
function run(p,f,s,c){
 const avg=(i,n)=>p.slice(i-n+1,i+1).reduce((a,b)=>a+b)/n,A=[],B=[],marks=[];let pos=0;
 for(let i=s;i<p.length-1;i++){const want=avg(i-1,f)>avg(i-1,s)?1:0,cost=want!==pos?c:0;if(want!==pos)marks.push({buy:!!want,day:i+1,price:p[i]});pos=want;const m=p[i+1]/p[i]-1;A.push((1+pos*m)*(1-cost)-1);B.push(i===s?(1+m)*(1-c)-1:m)}
 return{A,B,marks,now:avg(p.length-1,f)>avg(p.length-1,s)}}
function dates(raw,n){try{const o=JSON.parse($("pxd").value);if(o.px.trim()===raw&&o.d.length===n&&o.d.every(x=>/^[\w\/. -]+$/.test(x)))return o.d}catch(e){}return null}
const dayName=(D,day)=>D?D[day-1]:"Day "+day;
function test(){
 window.quantizeBacktestData=null;
 const raw=$("px").value.trim(),p=raw?raw.split(/[\s,;]+/).map(Number):[],f=num("f"),s=num("s"),c=(Math.max(0,num("c"))+Math.max(0,num("slip")))/100;
 const missing=[["f","fast days"],["s","slow days"],["c","cost per trade"],["slip","slippage per trade"],["px","closing prices"]].filter(([id])=>$(id).value.trim()==="").map(x=>x[1]);
 let note="";if($("rng"))$("rng").innerHTML="";
 $("g").innerHTML=$("t").innerHTML=$("t2").innerHTML=$("gt").textContent=$("gl").textContent="";$("g").toggleAttribute("hidden",true);$("g2").innerHTML=$("sig").textContent=$("g3").innerHTML=$("gd").textContent=$("ddt").textContent="";$("g3").toggleAttribute("hidden",true);const D=dates(raw,p.length);$("g2").toggleAttribute("hidden",true);$("per").innerHTML="";
 if(missing.length)return $("msg").textContent="To see the results, fill in: "+missing.join(", ")+".";
 if(!Number.isInteger(f)||!Number.isInteger(s)||f<2||s<=f)return $("msg").textContent="Use whole numbers: fast days at least 2, and slow days more than fast days.";
 if(p.some(x=>!(x>0)))return $("msg").textContent="Use positive numbers only, without headings or symbols.";
 if(p.length<2)return $("msg").textContent="Enter at least 2 prices to draw a graph.";
 if(p.length<70){periods(p,[],D);priceChart(p,f,s,[],D);return $("msg").textContent=`Price graph drawn from ${p.length} prices. The strategy test, buy and sell points and growth graph need at least 70.`}
 if(p.length<s+20){periods(p,[],D);priceChart(p,f,s,[],D);return $("msg").textContent=`The strategy test needs at least ${s+20} prices with ${s} slow days.`}
 const{A,B,marks,now}=run(p,f,s,c),trades=marks.length;periods(p,A,D);
 const path=r=>r.reduce((a,x)=>(a.push(a.at(-1)*(1+x)),a),[1]),a=path(A),b=path(B),lo=Math.min(...a,...b),hi=Math.max(...a,...b);
 bigChart($("g"),{title:"Growth of 1 unit: strategy against buy and hold",xl:D?"Date":"Trading days tested (0 = start)",lab:D&&(k=>D[s+k]),yl:"Value of 1 unit invested",x0:0,n:a.length,ref:1,series:[{name:"Strategy",col:"--a",data:a,start:0},{name:"Buy and hold",col:"--b",data:b,start:0}],out:$("gl")});
 const h=A.length>>1,tot=r=>stats(r)[0].toFixed(2);
 $("t2").innerHTML="<tr><th>Total return %<th>Strategy<th>Buy and hold"+[["Earlier half",0,h],["Later half",h,A.length]].map(([n,a,b])=>`<tr><td>${n}<td>${tot(A.slice(a,b))}<td>${tot(B.slice(a,b))}`).join("");
 const fall=q=>{let pk=1;return q.map(v=>(v/(pk=Math.max(pk,v))-1)*100)},da=fall(a),db=fall(b);
 window.quantizeBacktestData={prices:p.slice(),fast:f,slow:s,dates:D?D.slice():null,strategy:a.slice(),buyHold:b.slice(),strategyDrawdown:da.slice(),buyHoldDrawdown:db.slice(),startIndex:s+1};
 bigChart($("g3"),{title:"Drawdown from the earlier peak (%)",xl:D?"Date":"Trading days tested",yl:"% below peak",x0:0,n:a.length,ref:0,noext:1,lab:D&&(k=>D[s+k]),series:[{name:"Strategy",col:"--a",data:da,start:0},{name:"Buy and hold",col:"--b",data:db,start:0}],out:$("gd")});
 const longest=q=>{let n=0,m=0;q.forEach(v=>{n=v<-1e-9?n+1:0;m=Math.max(m,n)});return m};
 $("ddt").textContent=`Longest stretch below a peak: strategy ${longest(da)} trading days, buy and hold ${longest(db)}.`;
 priceChart(p,f,s,marks,D);const buys=marks.filter(m=>m.buy).length;
 $("sig").textContent=`▲ B = buy (${buys} times). ▼ S = sell (${marks.length-buys} times). Latest signal: ${now?"hold the asset":"stay in cash"}. These show what the rule did on these prices, not advice to trade.`;
 const x=stats(A),y=stats(B);
 $("t").innerHTML="<tr><th>Measure<th>Strategy<th>Buy and hold"+["Total return %","Yearly return %","Volatility %","Sharpe (zero cash rate)","Worst fall %"].map((n,i)=>`<tr><td>${n}<td>${x[i].toFixed(2)}<td>${y[i].toFixed(2)}`).join("");
 $("msg").textContent=`Prices entered: ${A.length} days tested, ${trades} trades. Trades happen one day after the signal. Using ${f} fast days, ${s} slow days and ${+(c*100).toFixed(4)}% cost including slippage.`+note}
const pdf=x=>Math.exp(-x*x/2)/Math.sqrt(2*Math.PI);
function cdf(x){const t=1/(1+.2316419*Math.abs(x)),q=pdf(x)*t*(.31938153+t*(-.356563782+t*(1.781477937+t*(-1.821255978+t*1.330274429))));return x>0?1-q:q}
function option(){
 const S=num("S"),K=num("K"),T=num("T"),v=num("v")/100,r=num("r")/100,q=$("ty").value==="Call"?1:-1;
 const ok=S>0&&K>0&&T>0&&v>0&&$("ty").value!==""&&$("r").value!=="";$("oe").textContent=ok?"":"Choose a type and fill in every value. Spot, strike, years and volatility must be above zero.";
 if(!ok)return [0,1,2,3,4,5].forEach(i=>$("m"+i).textContent=$("d"+i).textContent="");
 const d=(Math.log(S/K)+(r+v*v/2)*T)/(v*Math.sqrt(T)),e=d-v*Math.sqrt(T),D=K*Math.exp(-r*T),N=cdf(q*e);
 [q*(S*cdf(q*d)-D*N),q*cdf(q*d),pdf(d)/(S*v*Math.sqrt(T)),S*pdf(d)*Math.sqrt(T)/100,(-S*pdf(d)*v/(2*Math.sqrt(T))-q*r*D*N)/365,q*T*D*N/100].forEach((x,i)=>{const u=$("u"+i).value;$("m"+i).textContent=x.toFixed(4);$("d"+i).textContent=u===""?"":(u-x).toFixed(4)})}
function kelly(){const w=num("w")/100,R=num("R"),C=num("kc");$("kt").innerHTML="";
 if(!($("w").value!==""&&w>=0&&w<=1&&R>0&&C>0))return $("k").textContent="Enter a chance from 0 to 100, and a ratio and capital above zero.";
 const k=w-(1-w)/R;
 $("k").textContent=`Break-even chance of winning: ${(100/(1+R)).toFixed(1)}%. Average result per 1 risked: ${(w*R-(1-w)).toFixed(3)}. `+(k>0?"You have a positive edge on these estimates.":"There is no positive edge, so the Kelly size is zero.");
 if(k>0)$("kt").innerHTML="<tr><th>Size<th>Capital at risk %<th>Amount at risk<th>Left after 5 losses in a row"+[["Full Kelly",1],["Half Kelly",.5],["Quarter Kelly",.25]].map(([n,m])=>`<tr><td>${n}<td>${(k*m*100).toFixed(1)}<td>${(C*k*m).toFixed(0)}<td>${(C*(1-k*m)**5).toFixed(0)}`).join("")}
function levels(){const d=[["Price now",num("pr")],["50-day average",num("m5")],["200-day average",num("m2")]];
 if(num("pr")>0&&num("stop")>0&&num("stop")<100)d.push(["Exit price",num("pr")*(1-num("stop")/100)]);
 const top=Math.max(...d.map(x=>x[1])),el=$("lv");el.innerHTML="";
 if(["nm","own","pr","m5","m2","rsi","pe","ipe","gr","de","cap","risk","stop"].some(i=>$(i).value==="")||!d.every(x=>x[1]>0))return el.innerHTML="<p>Fill in every value on the Next move page to draw this.</p>";
 d.forEach(([n,v])=>{el.insertAdjacentHTML("beforeend",`<div>${n}: ${v.toFixed(2)}<div style="height:14px;background:var(--a);width:${v/top*100}%"></div></div>`)})}
function move(){
 levels();const need=["own","pr","m5","m2","rsi","pe","ipe","gr","de","cap","risk","stop"];
 if(need.some(i=>$(i).value==="")||!["pr","m5","m2","ipe","cap","risk","stop"].every(i=>num(i)>0)||num("rsi")<0||num("rsi")>100||num("de")<0)return $("verdict").textContent="Fill in every value with a sensible number to see the result.";
 const checks=[[num("pr")>num("m2"),"Price is above the 200-day average","Price is at or below the 200-day average"],[num("m5")>num("m2"),"50-day average is above the 200-day","50-day average is not above the 200-day"],[num("rsi")<70,"RSI is below 70","RSI is 70 or more, so the rise may be stretched"],[num("pe")>0&&num("pe")<=num("ipe"),"P/E is no higher than the industry","P/E is above the industry, or there are no earnings"],[num("gr")>=8,"Revenue growth is at least 8%","Revenue growth is under 8%"],[num("de")<=1,"Debt is no more than equity","Debt is larger than equity"]];
 const n=checks.filter(c=>c[0]).length,own=$("own").value==="Yes",up=num("pr")>num("m2");
 const call=n>=5&&up?(own?"Hold":"Consider buying a starter position"):n>=3?(own?"Hold and review":"Wait and watch"):(own?"Consider reducing":"Stay out");
 const size=Math.min(num("cap"),num("cap")*num("risk")/num("stop"));
 const out=$("verdict");out.innerHTML=`<h2 style="margin-top:16px"></h2><ul>${checks.map(c=>`<li>${c[0]?"Pass: "+c[1]:"Caution: "+c[2]}`).join("")}</ul><p>With your loss limit, the largest position is ${size.toFixed(0)}, about ${Math.floor(size/num("pr"))} shares, with an exit near ${(num("pr")*(1-num("stop")/100)).toFixed(2)}. A price gap can make the loss larger.</p><p>These are simple fixed rules, not a forecast or advice. Check news and results before acting.</p>`;
 const vh=out.querySelector("h2");vh.className="glitch";vh.textContent=vh.dataset.text=`${$("nm").value||"This company"}: ${call} (${n} of 6 checks pass)`}
document.querySelectorAll("h1,h2,h3,.brand").forEach(h=>{h.classList.add("glitch");h.dataset.text=h.textContent});
document.addEventListener("input",()=>{test();option();kelly();move()});
move();
$("new").onclick=()=>{make(Date.now());[["f",20],["s",50],["c",0.1],["slip",0]].forEach(([i,v])=>{if($(i).value==="")$(i).value=v});$("px").value=sample.map(x=>x.toFixed(2)).join(" ");$("pxd").value=JSON.stringify({px:$("px").value,sample:1});test()};
make();test();option();kelly();
let chartTimer;addEventListener("resize",()=>{clearTimeout(chartTimer);chartTimer=setTimeout(test,150)});addEventListener("hashchange",()=>{if(location.hash==="#backtest")test()});
const pageNames={home:"Home",dashboard:"Dashboard",guide:"Guide","next-move":"Next move",backtest:"Backtest",options:"Options","position-size":"Position size",report:"Report",calculator:"Calculator",ide:"IDE",output:"Output",sheet:"Spreadsheet",research:"Research",projects:"Projects",experiment:"Experiment"};
function route(){
 const views=Object.keys(pageNames),h=views.includes(location.hash.slice(1))?location.hash.slice(1):"home";
 views.forEach(v=>$(v).hidden=v!==h);
 document.querySelectorAll("#pages a").forEach(a=>a.hash==="#"+h?a.setAttribute("aria-current","page"):a.removeAttribute("aria-current"));
 const pageName=pageNames[h]||"Home",labelEl=$("il"),island=$("island"),button=$("ib");
 if(labelEl){labelEl.textContent=pageName;labelEl.setAttribute("data-page",h);labelEl.hidden=false;labelEl.style.display="inline-block";}
 if(island)island.setAttribute("data-page",h);
 if(button){button.setAttribute("aria-label","Current page: "+pageName+". Open page navigation");button.setAttribute("title","Current page: "+pageName);}
 scrollTo(0,0);
}
addEventListener("hashchange",route);route();
const openIsland=o=>{$("island").classList.toggle("open",o);$("ib").setAttribute("aria-expanded",o)};
$("ib").onclick=()=>openIsland(!$("island").classList.contains("open"));
document.addEventListener("click",e=>{if(!$("island").contains(e.target)||e.target.closest("nav a"))openIsland(false)});
addEventListener("keydown",e=>{if(e.key==="Escape"&&$("island").classList.contains("open")){openIsland(false);$("ib").focus()}});
</script><script>
let ownCapital=false;
function share(){
 const name=$("nm").value.trim();document.querySelectorAll(".who").forEach(e=>e.textContent=name?"Company: "+name:"");
 if(!ownCapital&&$("cap").value!==""){$("kc").value=$("cap").value;kelly()}
 const w=num("w")/100,R=num("R"),C=num("kc"),stop=num("stop")/100,k=(w-(1-w)/R)/2;
 $("link").textContent=$("w").value!==""&&w<=1&&R>0&&C>0&&stop>0&&stop<1&&k>0?`With your ${num("stop")}% exit from Next move, half Kelly means a position of about ${Math.min(C,C*k/stop).toFixed(0)}${k>stop?" (limited to your capital, so no borrowing)":""}. This is separate from the loss limit on Next move.`:""}
document.addEventListener("input",e=>{if(e.target&&e.target.id==="kc")ownCapital=e.target.value!=="";share()});
share();
function report(){
 const out=[],add=(s,i,v)=>out.push([s,i,String(v).trim()||"Not entered"]);
 [["Company","#next-move .col label"],["Backtest settings","#backtest .row label"],["Option inputs","#options .row label"],["Position inputs","#position-size .row label"]].forEach(([s,q])=>document.querySelectorAll(q).forEach(l=>add(s,l.firstChild.textContent,l.querySelector("input,select").value)));
 const v=$("verdict"),h=v.querySelector("h2");
 if(h){add("Company result","Verdict",h.textContent);v.querySelectorAll("li").forEach((l,i)=>add("Company result","Check "+(i+1),l.textContent));add("Company result","Position limit",v.querySelector("p").textContent)}
 const table=(s,t)=>{if(!t||t.rows.length<2)return;const head=[...t.rows[0].cells].map(c=>c.textContent);
  [...t.rows].slice(1).forEach(r=>[...r.cells].slice(1).forEach((c,i)=>{const x=c.querySelector("input"),val=x?x.value:c.textContent;if(val!=="")add(s,r.cells[0].textContent+" ("+head[i+1]+")",val)}))};
 if($("t").rows.length){add("Backtest result","Price source",$("msg").textContent);table("Backtest result",$("t"))}
 table("Option result",document.querySelector("#options table"));
 if($("kt").rows.length){add("Position result","Summary",$("k").textContent);table("Position result",$("kt"))}
 return out}
const esc=t=>String(t).replace(/[&<>]/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;"}[c]));
function showReport(){$("rt").innerHTML="<tr><th>Section<th>Item<th>Value"+report().map(r=>`<tr>${r.map(c=>`<td>${esc(c)}`).join("")}`).join("")}
function toCsv(rows){return[["Section","Item","Value"],...rows].map(r=>r.map(c=>`"${(/^[=+@]/.test(c)?"'"+c:c).replace(/"/g,'""')}"`).join(",")).join("\r\n")}
function toPdf(rows){
 const clean=t=>t.replace(/[’‘]/g,"'").replace(/÷/g,"/").replace(/−/g,"-").replace(/₹/g,"Rs ").replace(/[^\x20-\x7e]/g,"?");
 const lines=[["QUANTIZE report",1],[new Date().toDateString(),0]];let last="";
 rows.forEach(([s,i,v])=>{if(s!==last){lines.push(["",0],[s,1]);last=s}
  let t=clean(i+": "+v);while(t.length>82){let c=t.lastIndexOf(" ",82);if(c<20)c=82;lines.push([t.slice(0,c),0]);t="    "+t.slice(c).trim()}lines.push([t,0])});
 lines.push(["",0],["For learning and research. Not investment advice.",0]);
 if(rows.some(r=>/[^\x00-\x7e’‘÷−₹]/.test(r.join(""))))return picturePdf(rows);
 const obj=["<</Type/Catalog/Pages 2 0 R>>","","<</Type/Font/Subtype/Type1/BaseFont/Courier>>","<</Type/Font/Subtype/Type1/BaseFont/Courier-Bold>>"],kids=[];
 for(let n=0;n<lines.length;n+=52){const body=lines.slice(n,n+52).map(([t,b],i)=>`BT /F${b?2:1} 10 Tf 50 ${790-i*14} Td (${t.replace(/[\\()]/g,"\\$&")}) Tj ET`).join("\n");
  kids.push(obj.length+1+" 0 R");obj.push(`<</Type/Page/Parent 2 0 R/MediaBox[0 0 595 842]/Resources<</Font<</F1 3 0 R/F2 4 0 R>>>>/Contents ${obj.length+2} 0 R>>`,`<</Length ${body.length}>>\nstream\n${body}\nendstream`)}
 obj[1]=`<</Type/Pages/Kids[${kids.join(" ")}]/Count ${kids.length}>>`;
 let pdf="%PDF-1.4\n";const at=obj.map((o,i)=>{const x=pdf.length;pdf+=`${i+1} 0 obj\n${o}\nendobj\n`;return x}),x=pdf.length;
 return pdf+`xref\n0 ${obj.length+1}\n0000000000 65535 f \n${at.map(n=>String(n).padStart(10,"0")+" 00000 n \n").join("")}trailer\n<</Size ${obj.length+1}/Root 1 0 R>>\nstartxref\n${x}\n%%EOF`}
function picturePdf(rows){
 const c=document.createElement("canvas"),x=c.getContext("2d"),lines=["QUANTIZE report",new Date().toDateString(),""];c.width=1190;c.height=1684;x.font="22px Courier New, monospace";
 rows.forEach(r=>{let t="";r.join(" | ").split(/\s+/).forEach(w=>{if(t&&x.measureText(t+" "+w).width>1000){lines.push(t);t=w}else t=t?t+" "+w:w});lines.push(t)});
 lines.push("","For learning and research. Not investment advice.");
 const obj=["<</Type/Catalog/Pages 2 0 R>>",""],kids=[];
 for(let n=0;n<lines.length;n+=45){x.fillStyle="#fff";x.fillRect(0,0,1190,1684);x.fillStyle="#000";x.font="22px Courier New, monospace";lines.slice(n,n+45).forEach((t,i)=>x.fillText(t,90,110+i*34));
  const img=atob(c.toDataURL("image/jpeg",.9).split(",")[1]),id=obj.length+1,body="q 595 0 0 842 0 0 cm /I Do Q";kids.push(id+" 0 R");
  obj.push(`<</Type/Page/Parent 2 0 R/MediaBox[0 0 595 842]/Resources<</XObject<</I ${id+2} 0 R>>>>/Contents ${id+1} 0 R>>`,`<</Length ${body.length}>>\nstream\n${body}\nendstream`,`<</Type/XObject/Subtype/Image/Width 1190/Height 1684/ColorSpace/DeviceRGB/BitsPerComponent 8/Filter/DCTDecode/Length ${img.length}>>\nstream\n${img}\nendstream`)}
 obj[1]=`<</Type/Pages/Kids[${kids.join(" ")}]/Count ${kids.length}>>`;
 let s="%PDF-1.4\n";const at=obj.map((o,i)=>{const k=s.length;s+=`${i+1} 0 obj\n${o}\nendobj\n`;return k}),k=s.length;
 s+=`xref\n0 ${obj.length+1}\n0000000000 65535 f \n${at.map(n=>String(n).padStart(10,"0")+" 00000 n \n").join("")}trailer\n<</Size ${obj.length+1}/Root 1 0 R>>\nstartxref\n${k}\n%%EOF`;
 return Uint8Array.from(s,ch=>ch.charCodeAt(0))}
function save(name,text,type){const a=document.createElement("a");a.href=URL.createObjectURL(new Blob([text],{type}));a.download=name;document.body.appendChild(a);a.click();a.remove()}
$("dc").onclick=()=>save("quantize-report.csv","\uFEFF"+toCsv(report()),"text/csv");
$("dp").onclick=()=>save("quantize-report.pdf",toPdf(report()),"application/pdf");
addEventListener("hashchange",showReport);if(location.hash==="#report")showReport();
</script><script>
// storage
const mem={};
const get=(s,k)=>{try{return window[s].getItem(k)}catch(e){return mem[k]||null}},put=(s,k,v)=>{mem[k]=v;try{window[s].setItem(k,v);return true}catch(e){return false}};
const who="guest";

// calculator
let deg=true;
const rad=x=>deg?x*Math.PI/180:x,ang=x=>deg?x*180/Math.PI:x;
const zero=(x,t)=>Math.abs(x)<t?0:x;
const F={sin:x=>zero(Math.sin(rad(x)),1e-12),cos:x=>zero(Math.cos(rad(x)),1e-12),tan:x=>zero(Math.tan(rad(x)),1e-12),asin:x=>ang(Math.asin(x)),acos:x=>ang(Math.acos(x)),atan:x=>ang(Math.atan(x)),ln:Math.log,log:Math.log10,sqrt:Math.sqrt,exp:Math.exp,abs:Math.abs,pi:Math.PI,e:Math.E,
 fact:n=>{if(n<0||n%1||n>170)return NaN;let r=1;while(n>1)r*=n--;return r}};
const list=a=>{if(!Array.isArray(a)||!a.length||!a.every(Number.isFinite))throw 0;return a};
const sum=a=>list(a).reduce((x,y)=>x+y,0),mean=a=>sum(a)/a.length;
const cov=(a,b)=>{if(a.length!==list(b).length||a.length<2)throw 0;const p=mean(a),q=mean(b);return a.reduce((t,x,i)=>t+(x-p)*(b[i]-q),0)/(a.length-1)};
const ncdf=x=>cdf(x);
const ninv=p=>{if(!(p>0&&p<1))throw 0;let l=-9,u=9;for(let i=0;i<60;i++){const m=(l+u)/2;cdf(m)<p?l=m:u=m}return(l+u)/2};
const npv=(r,c)=>{const t=list(c).reduce((t,x,i)=>t+x/(1+r)**i,0);return t};
const irr=c=>{let l=-.99,u=10;const s=Math.sign(npv(l,c));if(s===Math.sign(npv(u,c)))throw 0;for(let i=0;i<100;i++){const m=(l+u)/2;Math.sign(npv(m,c))===s?l=m:u=m}return(l+u)/2};
const bs=(q,S,K,T,r,v)=>{const d=(Math.log(S/K)+(r+v*v/2)*T)/(v*Math.sqrt(T));return q*(S*cdf(q*d)-K*Math.exp(-r*T)*cdf(q*(d-v*Math.sqrt(T))))};
Object.assign(F,{sum,mean,sd:a=>Math.sqrt(cov(a,a)),variance:a=>cov(a,a),corr:(a,b)=>cov(a,b)/Math.sqrt(cov(a,a)*cov(b,b)),slope:(x,y)=>cov(x,y)/cov(x,x),intercept:(x,y)=>mean(y)-cov(x,y)/cov(x,x)*mean(x),
 npdf:x=>pdf(x),ncdf,ninv,npv:(r,c)=>zero(npv(r,c),1e-9),irr,cagr:(a,b,n)=>(b/a)**(1/n)-1,pv:(f,r,n)=>f/(1+r)**n,fv:(p,r,n)=>p*(1+r)**n,bscall:(...a)=>bs(1,...a),bsput:(...a)=>bs(-1,...a)});
const vars={},own=(o,k)=>Object.prototype.hasOwnProperty.call(o,k);
const TOK=/(?:\d+(?:\.\d*)?|\.\d+)(?:e[+-]?\d+)?|[a-z_]\w*|[-+*\/^%()\[\], ]/gi;
function calc(s,extra={}){const env={...F,...vars,...extra};
 if(s.replace(TOK,"")||(s.match(TOK)||[]).some(w=>/^[a-z_]/i.test(w)&&!own(env,w)))throw 0;
 const v=Function(...Object.keys(env),`"use strict";return(${s.replace(/\^/g,"**")})`)(...Object.values(env)),fix=n=>{if(typeof n!=="number"||!Number.isFinite(n))throw 0;return +n.toPrecision(12)};
 return Array.isArray(v)?v.map(fix):fix(v)}
const showVars=()=>$("vars").textContent=Object.entries(vars).map(([k,v])=>k+" = "+(Array.isArray(v)?"["+v.join(", ")+"]":v)).join("; ")||"None yet. Type name = value.";
function solve(){const m=/^\s*([a-z_]\w*)\s*=(.*)$/i.exec($("ex").value);
 try{if(m&&own(F,m[1]))return $("res").textContent=m[1]+" is a built-in name. Choose another.";
  const v=calc(m?m[2]:$("ex").value);if(m){vars[m[1]]=v;showVars();draw()}$("res").textContent=(m?m[1]+" ":"")+"= "+(Array.isArray(v)?"["+v.join(", ")+"]":v)}
 catch(e){$("res").textContent="Check the expression against the formula list below."}}
const mk=(box,text,fn,cls)=>{const b=document.createElement("button");b.type="button";b.textContent=text;b.className=cls||"";b.onclick=()=>fn(b);$(box).appendChild(b);return b};
const type=k=>{const i=$("ex");i.value=k==="Clear"?"":k==="⌫"?i.value.slice(0,-1):i.value+k;if(k==="Clear")$("res").textContent="= "};
"7 8 9 ⌫ Clear 4 5 6 * / 1 2 3 + - 0 . , ( )".split(" ").forEach(k=>mk("keys",k,()=>type(k),/\d|\./.test(k)?"":"op"));
mk("keys","=",()=>solve(),"eq");
const L="list",TOOLS={Scientific:"sin( cos( tan( asin( acos( atan( ln( log( exp( sqrt( abs( fact( ^ % pi e".split(" "),
Statistics:[["Mean","mean",[["Values",L]]],["Standard deviation","sd",[["Values",L]]],["Correlation","corr",[["First list",L],["Second list",L]]],["Regression slope","slope",[["x values",L],["y values",L]]],["Regression intercept","intercept",[["x values",L],["y values",L]]]],
Probability:[["Normal density","npdf",[["z score"]]],["Probability below z","ncdf",[["z score"]]],["z for a probability","ninv",[["Probability, 0 to 1"]]]],
Finance:[["NPV","npv",[["Rate (0.1 = 10%)"],["Cash flows, first one today",L]]],["IRR","irr",[["Cash flows, first one today",L]]],["CAGR","cagr",[["Start value"],["End value"],["Years"]]],["Present value","pv",[["Future value"],["Rate per period"],["Periods"]]],["Future value","fv",[["Amount today"],["Rate per period"],["Periods"]]],
["Call price","bscall",[["Spot"],["Strike"],["Years"],["Rate"],["Volatility (0.2 = 20%)"]]],["Put price","bsput",[["Spot"],["Strike"],["Years"],["Rate"],["Volatility (0.2 = 20%)"]]]]};
const press=(box,b)=>[...$(box).children].forEach(x=>x.setAttribute("aria-pressed",x===b));
function form(name,args){const f=$("fm");f.innerHTML="";const ins=args.map(([label,kind])=>{const l=document.createElement("label");l.textContent=label;const i=document.createElement("input");i.placeholder=kind?"e.g. 2, 4, 6 or a stored name":"";l.appendChild(i);f.appendChild(l);return[i,kind]});
 mk("fm","Calculate",()=>{if(ins.some(([i])=>!i.value.trim()))return $("res").textContent="Fill in every box.";
  $("ex").value=name+"("+ins.map(([i,kind])=>{const v=i.value.trim();return kind&&!v.startsWith("[")&&!own(vars,v)?"["+v+"]":v}).join(",")+")";solve()})}
Object.entries(TOOLS).forEach(([group,items],n)=>{const tab=mk("ft",group,b=>{press("ft",b);$("fn").innerHTML=$("fm").innerHTML="";
 items.forEach(t=>typeof t==="string"?mk("fn",t,()=>type(t)):mk("fn",t[0],x=>{press("fn",x);form(t[1],t[2])}));
 if(group==="Scientific")mk("fn",deg?"Degrees":"Radians",x=>{deg=!deg;x.textContent=deg?"Degrees":"Radians";draw()})});if(!n)tab.click()});
$("ex").onkeydown=e=>{if(e.key==="Enter")solve()};
$("clr").onclick=()=>{for(const k in vars)delete vars[k];showVars();draw()};

$("fl").innerHTML="<tr><th>Write<th>Formula"+[["Statistics"],["mean(a)","Σa / n"],["variance(a)","Σ(a − mean)² / (n − 1)"],["sd(a)","√variance"],["corr(a,b)","cov(a,b) / (sd a × sd b)"],["slope(x,y)","cov(x,y) / variance(x)"],["intercept(x,y)","mean y − slope × mean x"],
["Probability"],["npdf(z)","e^(−z²/2) / √(2π)"],["ncdf(z)","P(Z ≤ z), standard normal"],["ninv(p)","z where ncdf(z) = p"],
["Finance"],["npv(r,[c0,c1])","Σ cᵢ / (1 + r)ⁱ, first flow today"],["irr([c0,c1])","rate where NPV = 0 (from −99% to 1000%)"],["cagr(start,end,years)","(end / start)^(1/years) − 1"],["pv(fv,r,n)","fv / (1 + r)ⁿ"],["fv(pv,r,n)","pv × (1 + r)ⁿ"],["bscall(S,K,T,r,v)","S·N(d1) − K·e^(−rT)·N(d2)"],["bsput(S,K,T,r,v)","K·e^(−rT)·N(−d2) − S·N(−d1)"]]
.map(([a,b])=>b?`<tr><td>${a}<td>${b}`:`<tr><th colspan="2">${a}`).join("");

// graph: drawn only when one set of inputs is complete
function draw(){const g=$("qg"),say=t=>$("gm").textContent=t,has=i=>$(i).value.trim()!=="";g.toggleAttribute("hidden",true);g.innerHTML="";
 const fn=["gf","ga","gb"],ls=["gx","gy"];let pts=[],dots=false,note="";
 try{if(ls.every(has)){const x=list(calc("["+$("gx").value+"]")),y=list(calc("["+$("gy").value+"]"));if(x.length!==y.length||x.length<2)return say("Give the same number of x and y values, at least 2.");pts=x.map((v,i)=>[v,y[i]]);dots=true}
  else if(fn.every(has)&&!ls.some(has)){const a=num("ga"),b=num("gb");if(!(b>a))return say("“x to” must be larger than “x from”.");for(let i=0;i<=300;i++){const x=a+(b-a)*i/300;try{pts.push([x,calc($("gf").value,{x})])}catch(e){pts.push(null)}}}
  else return say("Fill in y, x from and x to, or both lists, to draw the graph.");
  const ok=pts.filter(p=>p&&typeof p[1]==="number");if(ok.length<2)return say("Nothing to plot. Check the expression and range.");
  const X=ok.map(p=>p[0]),Y=ok.map(p=>p[1]),x0=Math.min(...X),x1=Math.max(...X);let y0=Math.min(...Y),y1=Math.max(...Y);if(y0===y1){y0--;y1++}
  const fx=$("gf").value.replace(/&/g,"&amp;").replace(/</g,"&lt;"),{s,px,py}=frame(x0,x1,y0,y1,"x values","y values",dots?[["Your points (x, y)","--a"],["Regression (best fit) line","--b"]]:[["y = "+fx,"--a"]]);
  let out=s;g.setAttribute("viewBox","0 0 400 290");
  if(dots){out+=ok.map(p=>`<circle cx="${px(p[0])}" cy="${py(p[1])}" r="4" fill="var(--a)"/>`+(ok.length<=10?`<text x="${px(p[0])}" y="${py(p[1])-7}" fill="var(--ink)" font-size="10" text-anchor="middle">(${+p[0].toPrecision(3)}, ${+p[1].toPrecision(3)})</text>`:"")).join("");if(x1>x0){const m=F.slope(X,Y),c=F.intercept(X,Y),cl=y=>Math.max(45,Math.min(245,py(y)));out+=`<line x1="${px(x0)}" y1="${cl(m*x0+c)}" x2="${px(x1)}" y2="${cl(m*x1+c)}" stroke="var(--b)" stroke-width="2"/>`;note=`Regression line: y = ${+m.toPrecision(5)}x + ${+c.toPrecision(5)}`}}
  else{let d="",pen="M";pts.forEach(p=>{if(!p){pen="M";return}d+=`${pen}${px(p[0])},${py(p[1])}`;pen="L"});out+=`<path d="${d}" fill="none" stroke="var(--a)" stroke-width="2"/>`}
  g.innerHTML=out;g.toggleAttribute("hidden",false);say(note)}catch(e){say("Use numbers separated by commas, or a valid expression in x.")}}
["gf","ga","gb","gx","gy"].forEach(i=>$(i).addEventListener("input",draw));draw();

// IDE: code runs in a worker so a loop can be stopped
const starter={js:"// Discounted cash flow\nconst cash = [120, 135, 150, 170, 190];\nconst rate = 0.11, growth = 0.04;\nlet value = cash.reduce((s, c, i) => s + c / (1 + rate) ** (i + 1), 0);\nvalue += cash.at(-1) * (1 + growth) / (rate - growth) / (1 + rate) ** cash.length;\nconsole.log('Value:', value.toFixed(2));\n",
py:"# Discounted cash flow\ncash = [120, 135, 150, 170, 190]\nrate, growth = 0.11, 0.04\nvalue = sum(c / (1 + rate) ** (i + 1) for i, c in enumerate(cash))\nvalue += cash[-1] * (1 + growth) / (rate - growth) / (1 + rate) ** len(cash)\nprint(f'Value: {value:.2f}')\n"};
const drafts={...starter};let lang="js",worker,timer;
$("code").value=drafts.js;
$("lang").onchange=()=>{drafts[lang]=$("code").value;lang=$("lang").value;$("code").value=drafts[lang]};
$("code").onkeydown=e=>{if(e.key==="Tab"&&!e.shiftKey){e.preventDefault();e.target.setRangeText("  ",e.target.selectionStart,e.target.selectionEnd,"end");e.target.dispatchEvent(new Event("input",{bubbles:true}))}if(e.key==="Enter"&&(e.ctrlKey||e.metaKey)){e.preventDefault();$("run").click()}};
const jsW=`onmessage=async({data})=>{const show=a=>a.map(x=>typeof x==="object"?JSON.stringify(x):String(x)).join(" ");
for(const k of["log","info","table"])console[k]=(...a)=>postMessage({o:show(a)});console.warn=console.error=(...a)=>postMessage({x:show(a)});
try{const A=(async()=>{}).constructor;await new A(data)()}catch(e){const m=/<anonymous>:(\\d+):(\\d+)|AsyncFunction:(\\d+)/.exec(e.stack||"");postMessage({x:e.name+": "+e.message+(m?" (line "+((m[1]||m[3])-2)+")":"")})}postMessage({done:1})}`;
const pyW=`const u="https://cdn.jsdelivr.net/pyodide/v0.26.4/full/";
onmessage=async({data})=>{try{importScripts(u+"pyodide.js");const py=await loadPyodide({indexURL:u});py.setStdout({batched:o=>postMessage({o})});py.setStderr({batched:x=>postMessage({x})});await py.loadPackagesFromImports(data);await py.runPythonAsync(data)}catch(e){postMessage({x:e.message})}postMessage({done:1})}`;
$("run").onclick=()=>{if(worker)worker.terminate();clearTimeout(timer);const code=$("code").value;$("so").textContent=$("se").textContent="";$("st").textContent="Running…";location.hash="output";
 const end=t=>{clearTimeout(timer);worker.terminate();$("st").textContent=t};
 try{if(lang==="js"){try{new (async()=>{}).constructor(code)}catch(e){if(e instanceof SyntaxError){$("se").textContent="Syntax error: "+e.message;$("st").textContent="The code did not run.";return}}}
  worker=new Worker(URL.createObjectURL(new Blob([lang==="js"?jsW:pyW],{type:"text/javascript"})));
  worker.onmessage=({data:d})=>{if(d.o!==undefined)$("so").textContent+=d.o+"\n";if(d.x!==undefined)$("se").textContent+=d.x+"\n";if(d.done)end($("se").textContent?"Finished with problems. See Bugs below.":"Finished with no errors.")};
  worker.onerror=e=>{$("se").textContent+=e.message;end("The code stopped.")};
  timer=setTimeout(()=>end("Stopped: it ran too long. Check for an endless loop or your connection."),lang==="js"?10000:90000);worker.postMessage(code)}
 catch(e){$("st").textContent="This browser blocked the code runner. Open the file directly in Chrome, Edge or Firefox."}};

// spreadsheet
const cols="ABCDEFGH",cells={};
$("grid").innerHTML="<tr><th>"+[...cols].map(c=>"<th>"+c).join("")+Array.from({length:20},(_,r)=>`<tr><th>${r+1}`+[...cols].map(c=>`<td><input data-c="${c}${r+1}" aria-label="${c}${r+1}">`).join("")).join("");
function val(id,seen){const raw=(cells[id]||"").trim();if(!raw.startsWith("="))return raw===""?0:isNaN(raw)?raw:+raw;
 if(seen.has(id))throw 0;const next=new Set(seen).add(id),n=i=>{const v=val(i,next);if(typeof v!=="number")throw 0;return v};
 let s=raw.slice(1).toUpperCase().replace(/(SUM|AVERAGE|MIN|MAX)\(([A-H])(\d+):([A-H])(\d+)\)/g,(_,fn,a,r1,b,r2)=>{const l=[];for(let c=cols.indexOf(a);c<=cols.indexOf(b);c++)for(let r=+r1;r<=+r2;r++){const v=val(cols[c]+r,next);if((cells[cols[c]+r]||"").trim()!==""&&typeof v==="number")l.push(v)}
  const t=l.reduce((x,y)=>x+y,0);return"("+(fn==="SUM"?t:fn==="AVERAGE"?t/l.length:Math[fn.toLowerCase()](...l))+")"});
 s=s.replace(/[A-H]\d+/g,i=>"("+n(i)+")");s=s.replace(/\b(SQRT|ABS|LN|LOG|EXP)\b/g,w=>w.toLowerCase());return calc(s)}
const shown=id=>{try{return(cells[id]||"").startsWith("=")?val(id,new Set()):cells[id]||""}catch(e){return"#ERROR"}};
const paint=()=>$("grid").querySelectorAll("input").forEach(i=>{if(i!==document.activeElement)i.value=shown(i.dataset.c)});
$("grid").addEventListener("focusin",e=>e.target.value=cells[e.target.dataset.c]||"");
$("grid").addEventListener("input",e=>cells[e.target.dataset.c]=e.target.value);
$("grid").addEventListener("focusout",()=>setTimeout(paint));
$("grid").addEventListener("keydown",e=>{if(e.key==="Enter")e.target.blur()});
$("sc").onclick=()=>save("quantize-sheet.csv","\uFEFF"+Array.from({length:20},(_,r)=>[...cols].map(c=>{let v=String(shown(c+(r+1)));if(/^[=+@]/.test(v))v="'"+v;return`"${v.replace(/"/g,'""')}"`}).join(",")).join("\r\n"),"text/csv");

// saved work, one copy for each user
let stopSaving=false;
const fields=()=>[...document.querySelectorAll("main input[id],main textarea[id],main select[id]")].filter(e=>e.id!=="code"&&e.id!=="lang");
const serialize=()=>{drafts[lang]=$("code").value;return JSON.stringify({f:Object.fromEntries(fields().map(e=>[e.id,e.value])),cells,drafts,lang,vars,ownCapital})};
function warn(bad){let w=$("warn");if(!w){if(!bad)return;w=document.createElement("div");w.id="warn";w.setAttribute("role","alert");w.innerHTML='Your latest changes are not being saved. Browser storage is full or blocked. <button type="button">Download backup</button>';w.querySelector("button").onclick=()=>backup();document.body.append(w)}w.hidden=!bad}
function store(user){const d=serialize();warn(!put("localStorage","qz-data-"+user.toLowerCase(),d));return d}
function saveWork(){if(!stopSaving)store(who)}
function loadWork(){
 const raw=get("localStorage","qz-data-"+who.toLowerCase());if(!raw)return;
 try{const d=JSON.parse(raw);
  fields().forEach(e=>{if(e.id in d.f&&!(d.f[e.id]===""&&["f","s","c"].includes(e.id)))e.value=d.f[e.id]});
  Object.assign(cells,d.cells);Object.assign(drafts,d.drafts);Object.assign(vars,d.vars);
  lang=d.lang;$("lang").value=lang;$("code").value=drafts[lang];ownCapital=d.ownCapital;
  test();option();kelly();move();share();draw();showVars();paint();if(location.hash==="#report")showReport()
 }catch(e){stopSaving=true}}
const pack=d=>JSON.stringify([d.f,d.cells,d.drafts,d.vars]);
const blankWork=pack(JSON.parse(serialize()));
loadWork();
["input","change","click","focusout"].forEach(t=>document.addEventListener(t,()=>setTimeout(saveWork)));
addEventListener("pagehide",saveWork);
</script><script>
[["next-move",{nm:"Example Co",pe:18,ipe:22,gr:12,de:.6,pr:120,m5:112,m2:100,rsi:58,own:"No",cap:100000,risk:2,stop:8}],["options",{ty:"Call",S:100,K:100,T:1,v:20,r:5}],["position-size",{w:55,R:1.2,kc:100000}]].forEach(([page,data])=>{
 const b=document.createElement("button");b.type="button";b.textContent="Try an example (fills empty boxes)";$(page).querySelector("h2").after(b);
 b.onclick=()=>{for(const k in data)if($(k).value==="")$(k).value=data[k];document.dispatchEvent(new Event("input"))}});
for(const[id,t]of Object.entries({pe:"Share price divided by yearly earnings per share",ipe:"Typical P/E for similar companies",gr:"How much sales grew in a year",de:"Borrowed money compared with owners’ money",m5:"Average closing price of the last 50 days",m2:"Average closing price of the last 200 days",rsi:"0 to 100; above 70 suggests a fast rise",v:"How much the share price swings in a year",K:"The price the option lets you buy or sell at",S:"The share price now"})){const s=document.createElement("small");s.textContent=t;$(id).parentNode.append(s)}
</script><script>
const T=[$("rc").defaultValue,
`function signal(prices, i) {
  if (i < 20) return 0;
  const last = prices.slice(-20);
  const z = (prices[i] - mean(last)) / sd(last);
  return z < -1 ? 1 : z > 1 ? -1 : 0;
}`,
`function signal(prices, i) {
  if (i < 30) return 0;
  const vol = sd(returns(prices.slice(-30))) * Math.sqrt(252);
  return Math.min(1, 0.10 / vol);
}`,
`function signal(prices, i, n = 20) {
  if (i < n) return 0;
  return prices[i] > sma(prices, n) ? 1 : 0;
}`];
let armed=false,rw,rtimer;
$("rload").onclick=()=>{if(!T.includes($("rc").value)&&!armed){armed=true;return $("rmsg").textContent="This replaces your code. Tap Load template again to confirm."}
 armed=false;$("rc").value=T[$("rt2").value];$("rmsg").textContent="Template loaded."};
function work(){onmessage=({data:{code,cost,seed,years,runs,part,sets,real}})=>{try{
 const mean=a=>a.reduce((x,y)=>x+y,0)/a.length,sd=a=>{const m=mean(a);return Math.sqrt(a.reduce((t,x)=>t+(x-m)**2,0)/(a.length-1))},sma=(p,n)=>mean(p.slice(-n)),returns=p=>p.slice(1).map((x,i)=>x/p[i]-1);
 const signal=new Function("mean","sd","sma","returns",code+"\nreturn signal")(mean,sd,sma,returns);
 const len=years*252,at=f=>Math.floor(f*len);
 const M=[["Rising",()=>.0006,.01],["Falling",()=>-.0005,.012],["Sideways, mean reverting",(i,x)=>.05*Math.log(100/x),.012],["Very volatile",()=>.0002,.03],["Crash and recovery",i=>i>at(.4)&&i<at(.4)+40?-.012:.0005,.011],["Long flat",()=>0,.004],["Bubble and burst",i=>i<at(.6)?.0015:-.0025,.015],["Sudden gaps",(i,x,r)=>r()<.01?(r()<.5?-.08:.08):.0003,.008],["Calm then volatile",()=>.0003,i=>i<at(.5)?.005:.03],["Slow decline",()=>-.0002,.006]];
 const make=(f,v,s)=>{const r=()=>{s=s+0x6D2B79F5|0;let t=Math.imul(s^s>>>15,1|s);t^=t+Math.imul(t^t>>>7,61|t);return((t^t>>>14)>>>0)/4294967296},p=[100];
  for(let i=1;i<len;i++){const z=Math.sqrt(-2*Math.log(1-r()))*Math.cos(6.283185*r());p.push(p[i-1]*Math.exp(f(i,p[i-1],r)+(typeof v==="function"?v(i):v)*z))}return p};
 const test=(p,n)=>{const cut=Math.floor(p.length*.7),from=part==="unseen"?cut:0,to=part==="build"?cut:p.length-1,hist=p.slice(0,from),r=[];let pos=0,e=1,h=1,peak=1,dd=0,ch=0;
  for(let i=from;i<to;i++){let w=i?signal(hist,i-1,n):0;hist.push(p[i]);if(!Number.isFinite(w))throw new Error("signal must return a number");w=Math.max(-1,Math.min(1,w));
   const m=p[i+1]/p[i]-1,x=(1+w*m)*(1-cost*Math.abs(w-pos))-1;if(w!==pos)ch++;pos=w;r.push(x);e*=1+x;h*=1+m;peak=Math.max(peak,e);dd=Math.min(dd,e/peak-1)}
  const d=sd(r);return{e:(e-1)*100,h:(h-1)*100,s:d?mean(r)/d*Math.sqrt(252):0,dd:dd*100,ch}};
 const mid=a=>{a=[...a].sort((x,y)=>x-y);const k=a.length>>1;return a.length%2?a[k]:(a[k-1]+a[k])/2};
 const all=M.map(([name,f,v],m)=>[name,Array.from({length:runs},(_,k)=>make(f,v,seed*1000003+m*1009+k))]);
 if(real.length>60)all.push(["Your prices",[real]]);
 const rows=[];
 for(const[name,series]of all){postMessage({busy:name});for(const n of sets){const R=series.map(p=>test(p,n)),g=k=>R.map(x=>x[k]),label=n===undefined?[name]:[name,n];
  rows.push(runs===1?[...label,R[0].e.toFixed(1),R[0].h.toFixed(1),R[0].s.toFixed(2),R[0].dd.toFixed(1),R[0].ch]
   :[...label,mid(g("e")).toFixed(1),mid(g("h")).toFixed(1),Math.min(...g("e")).toFixed(1),Math.round(100*R.filter(x=>x.e>x.h).length/R.length),mid(g("s")).toFixed(2),Math.min(...g("dd")).toFixed(1)])}}
 postMessage({rows})
}catch(e){postMessage({err:e.name+": "+e.message})}}}
const importResearchText=async()=>{const raw=$("research-csv").value.trim();if(!raw)return $("rmsg").textContent="Paste price data first.";let why="",note="",v;const r=await readCsv(raw,t=>why=t);if(r)v=r.p;else{const lines=raw.split(/\r?\n/);if(lines.some(l=>/[,;\t]/.test(l.replace(/"[^"]*"/g,""))))return $("rmsg").textContent=why;v=lines.map(l=>Number(l.replace(/[",\s]/g,""))).filter(x=>x>0);note=" No dates found, so check that the oldest price is first."}$("rdata").value=v.join(" ");$("rdata").dispatchEvent(new Event("input",{bubbles:true}));$("rmsg").textContent=v.length>60?"Parsed "+v.length+" prices.":"Need more than 60 prices.";$("rmsg").textContent+=note};$("research-import").onclick=importResearchText;
const nums=id=>$(id).value.trim().split(/[\s,;]+/).map(Number).filter(x=>x>0);
$("rrun").onclick=()=>{if(rw)rw.terminate();clearTimeout(rtimer);$("rres").innerHTML="";const say=t=>$("rmsg").textContent=t;say("Testing…");
 rw=new Worker(URL.createObjectURL(new Blob(["("+work+")()"],{type:"text/javascript"})));
 const end=t=>{clearTimeout(rtimer);rw.terminate();say(t)};rtimer=setTimeout(()=>end("Stopped: it ran too long. Try fewer sample sets or years, or check for an endless loop."),60000);
 const runs=num("rn"),set=nums("rset").slice(0,5);
 rw.onmessage=({data:d})=>{if(d.busy)return say("Testing "+d.busy+"…");if(d.err)return end(d.err);
  const head=["Sample",...(set.length?["n"]:[]),...(runs===1?["Your return %","Buy and hold %","Sharpe","Worst fall %","Position changes"]:["Typical return %","Typical buy and hold %","Worst return %","Beat buy and hold %","Typical Sharpe","Worst fall %"])];
  $("rres").innerHTML="<tr>"+head.map(h=>"<th>"+h).join("")+d.rows.map(r=>"<tr>"+r.map(c=>"<td>"+c).join("")).join("");end("Done. A good idea should hold up on more than one sample.")};
 const own=nums("rdata");rw.postMessage({code:$("rc").value,cost:(num("rcost")+Math.max(0,num("rslip")))/100,seed:num("rseed"),years:num("ry"),runs,part:$("rpart").value,sets:set.length?set:[undefined],real:own.length?own:nums("px")})};
</script><script>
const KEY="qz-data-"+who,list_=()=>{try{return JSON.parse(get("localStorage","qz-projects"))||[]}catch(e){return[]}};
const snapshot=()=>store(who);
const keep=a=>{const s=JSON.stringify(a);put("localStorage","qz-projects",s);let ok=false;try{ok=localStorage.getItem("qz-projects")===s}catch(e){}return ok};
const replaceWork=d=>{stopSaving=true;if(!put("localStorage",KEY,d)){stopSaving=false;return warn(true)}put("sessionStorage","qz-skip","1");location.reload()};
const startNew=name=>{put("sessionStorage","qz-note","Saved “"+name+"” to Projects. Everything is reset for your new project.");location.hash="next-move";replaceWork("")};
{const t=get("sessionStorage","qz-note");if(t){put("sessionStorage","qz-note","");const n=document.createElement("p");n.setAttribute("role","status");n.textContent=t;$("next-move").prepend(n)}}
const twice=(b,fn)=>{const t=b.textContent;b.onclick=()=>{if(b.dataset.armed)return fn();b.dataset.armed=1;b.textContent="Tap again to confirm";setTimeout(()=>{delete b.dataset.armed;b.textContent=t},4000)}};
const note=t=>$("pmsg").textContent=t,pname=document.querySelector('[data-p="name"]');
// open a project on the Next move page; unsaved work is kept as its own project first
function openProject(pr){
 const a=list_(),now=snapshot();let extra="";
 if(now){const mine=pack(JSON.parse(now));
  if(mine!==blankWork&&!a.some(p=>p.data&&pack(JSON.parse(p.data))===mine)){
   const name="Unsaved work "+new Date().toLocaleString();a.push({name,date:new Date().toLocaleDateString(),data:now});
   if(!keep(a))return note("Could not keep your current work, so the project was not opened.");
   extra=" Your unsaved work is in Projects as “"+name+"”."}}
 put("sessionStorage","qz-note","Opened “"+pr.name+"”."+extra);location.hash="next-move";replaceWork(pr.data)}
function showProjects(){const a=list_(),box=$("plist");box.innerHTML=a.length?"":"<p>No projects yet. Name one and save it.</p>";
 a.forEach((pr,i)=>{const d=document.createElement("div"),h=document.createElement("p");d.className="row";d.style.alignItems="center";h.style.flex="1 1 180px";const link=document.createElement("button");link.type="button";link.textContent=pr.name;link.style.cssText="background:none;border:0;padding:0;color:inherit;font:inherit;text-decoration:underline;cursor:pointer;text-align:left";link.onclick=()=>openProject(pr);h.append(link," (saved "+pr.date+")");d.append(h);
  const btn=(t,fn,confirm)=>{const b=document.createElement("button");b.type="button";b.textContent=t;confirm?twice(b,fn):b.onclick=fn;d.append(b)};
  btn("Open",()=>openProject(pr));
  btn("Save changes",()=>{a[i]={name:pr.name,date:new Date().toLocaleDateString(),data:snapshot()};if(keep(a)){showProjects();return note("Saved changes to "+pr.name+". Your work is still here.")}note("Could not save. Browser storage may be full or blocked.")},true);
  btn("Remove",()=>{a.splice(i,1);keep(a);showProjects();note("Removed "+pr.name+".")},true);box.append(d)});fillCompare()}
const pick=k=>document.querySelector(`[data-p="${k}"]`);
function fillCompare(){const a=list_();["ca","cb"].forEach((k,j)=>{const e=pick(k),old=e.value;e.innerHTML="";e.add(new Option("Current work","now"));a.forEach((p,i)=>e.add(new Option(p.name,i)));e.value=[...e.options].some(o=>o.value===old)?old:j&&a.length?"0":"now"});compare()}
function result(v){const d=JSON.parse(v==="now"?serialize():list_()[v].data).f,raw=(d.px||"").trim(),p=raw.split(/[\s,;]+/).map(Number),f=+d.f,s=+d.s,c=(Math.max(0,+d.c)+Math.max(0,+d.slip||0))/100;
 if(!raw||p.length<70||!p.every(x=>x>0))return{err:"needs at least 70 saved prices"};
 if(!Number.isInteger(f)||!Number.isInteger(s)||f<2||s<=f||p.length<s+20)return{err:"has no valid fast and slow days"};
 const q=run(p,f,s,c),x=stats(q.A);return{raw,v:[p.length,f,s,+(c*100).toFixed(4),q.marks.length,...[x[0],stats(q.B)[0],x[1],x[2],x[3],x[4]].map(n=>n.toFixed(2))]}}
function compare(){const t=$("cmp"),say=m=>$("cmsg").textContent=m;t.innerHTML="";
 try{const e=[pick("ca"),pick("cb")],R=e.map(x=>result(x.value)),names=e.map(x=>x.selectedOptions[0].text),bad=R.findIndex(r=>r.err);
  if(bad>=0)return say(names[bad]+" "+R[bad].err+".");
  say(R[0].raw===R[1].raw?"Both use the same prices.":"These use different prices, so the returns are not a like-for-like comparison.");
  t.innerHTML="<tr><th>Measure"+names.map(n=>"<th>"+esc(n)).join("")+["Prices","Fast days","Slow days","Cost %","Trades","Total return %","Buy and hold %","Yearly return %","Volatility %","Sharpe","Worst fall %"].map((n,i)=>`<tr><td>${n}<td>${R[0].v[i]}<td>${R[1].v[i]}`).join("")}
 catch(e){say("One of these projects could not be read.")}}
pick("ca").onchange=pick("cb").onchange=compare;addEventListener("hashchange",()=>{if(location.hash==="#projects")fillCompare()});
function backup(){save("quantize-backup-"+new Date().toISOString().slice(0,10)+".json",JSON.stringify({app:"quantize",work:serialize(),projects:list_()}),"application/json")}
$("bex").onclick=()=>{backup();$("bmsg").textContent="Backup downloaded."};
$("backup-import").onclick=()=>{const say=m=>$("bmsg").textContent=m;try{const b=JSON.parse($("backup-json").value);if(b.app!=="quantize"||!Array.isArray(b.projects))throw 0;
  const a=list_(),have=new Set(a.map(p=>p.name+p.data)),seen=new Set(a.map(p=>pack(JSON.parse(p.data))));let n=0;
  const add=(p,dup)=>{const d=JSON.parse(p.data);if(!d.f||!d.drafts||dup(d))return;a.push({name:String(p.name),date:String(p.date),data:p.data});have.add(p.name+p.data);seen.add(pack(d));n++};
  b.projects.forEach(p=>add(p,()=>have.has(p.name+p.data)));
  add({name:"Work from pasted backup",date:new Date().toLocaleDateString(),data:b.work},d=>pack(d)===blankWork||seen.has(pack(d)));
  if(!keep(a))return say("Could not import. Browser storage is full or blocked.");showProjects();say("Added "+n+(n===1?" project.":" projects."))}
 catch(x){say("That is not a valid QUANTIZE backup JSON.")}};
$("padd").onclick=()=>{const name=pname.value.trim();if(!name)return note("Enter a project name first.");
 const a=list_();if(a.some(p=>p.name===name))return note("A project called "+name+" already exists. Use Save changes on it, or pick another name.");a.push({name,date:new Date().toLocaleDateString(),data:snapshot()});if(keep(a)){pname.value="";showProjects();return note("Saved "+name+". Your work is still here.")}note("Could not save. Browser storage may be full or blocked.")};
twice($("wipe"),()=>replaceWork(""));
showProjects();

// welcome choices, shown only when there is saved work
if(get("sessionStorage","qz-skip"))put("sessionStorage","qz-skip","");else if(list_().length||pack(JSON.parse(serialize()))!==blankWork){
 const w=$("welcome"),say=t=>$("wmsg").textContent=t,nameBox=document.querySelector('[data-p="welcome"]');
 $("wsave").onclick=()=>{$("wform").hidden=false;nameBox.focus()};
 const saveNew=()=>{const name=nameBox.value.trim();if(!name)return say("Enter a name first.");
  const a=list_();a.push({name,date:new Date().toLocaleDateString(),data:snapshot()});
  if(!keep(a))return say("Could not save, so nothing was cleared. Choose Continue instead.");startNew(name)};
 $("wok").onclick=saveNew;nameBox.onkeydown=e=>{if(e.key==="Enter")saveNew()};
 twice($("wremove"),()=>replaceWork(""));$("wgo").onclick=()=>w.close();w.showModal()}
</script><script>
$("checks").innerHTML="<tr><th>Test<th>Expected<th>Site gives<th>Result"+[["Call, S=K=100, 1 year, 5%, 20%",10.4506,bs(1,100,100,1,.05,.2)],["Put, same inputs",5.5735,bs(-1,100,100,1,.05,.2)],["ncdf(1.96)",.975,F.ncdf(1.96)],["NPV at 10% of -100, 110",0,F.npv(.1,[-100,110])],["IRR of -100, 60, 60",.1307,F.irr([-100,60,60])],["Standard deviation of 2,4,4,4,5,5,7,9",2.1381,F.sd([2,4,4,4,5,5,7,9])],["Correlation of 1,2,3 and 2,4,6",1,F.corr([1,2,3],[2,4,6])],["CAGR, 100 to 121 in 2 years",.1,F.cagr(100,121,2)]].map(([n,e,v])=>`<tr><td>${n}<td>${e}<td>${v.toFixed(4)}<td>${Math.abs(v-e)<1e-4?"Pass":"Fail"}`).join("");
</script><script>
{const S="Spot S",K="Strike K",T="Years T",R="Interest rate r",V="Volatility v",L="list";
const C=[["Call price",[S,K,T,R,V],a=>bs(1,...a)],["Put price",[S,K,T,R,V],a=>bs(-1,...a)],["Kelly fraction",["Chance of winning p (0 to 1)","Win size ÷ loss size R"],([p,r])=>p>=0&&p<=1&&r>0?p-(1-p)/r:NaN],["Probability below z",["z score"],([z])=>F.ncdf(z)],["NPV",["Rate r",["Cash flows, first one today",L]],([r,c])=>F.npv(r,c)],["IRR",[["Cash flows, first one today",L]],([c])=>F.irr(c)],["Standard deviation",[["Values",L]],([a])=>F.sd(a)],["Correlation",[["First list",L],["Second list",L]],([a,b])=>F.corr(a,b)],["CAGR",["Start value","End value","Years"],a=>F.cagr(...a)]];
const sel=document.querySelector('[data-p="cf"]'),box=$("cv"),out=t=>$("cres").textContent=t;let ins=[];
C.forEach(([n],i)=>sel.add(new Option(n,i)));
const field=(label,list)=>{const l=document.createElement("label"),i=document.createElement("input");l.textContent=label;i.type="text";i.inputMode=list?"text":"decimal";if(list)i.placeholder="e.g. 2, 4, 6";l.append(i);box.append(l);return[i,list]};
const build=()=>{box.innerHTML="";out("");ins=C[sel.value][1].map(v=>Array.isArray(v)?field(v[0],true):field(v));ins.push(field("Your expected answer"))};
sel.onchange=build;build();
$("cgo").onclick=()=>{const vals=ins.map(([i,list])=>{const a=i.value.split(list?/[\s,;]+/:/$^/).map(x=>x.trim()).filter(Boolean).map(Number);return!a.length||!a.every(Number.isFinite)?null:list?a:a[0]});
 if(vals.includes(null))return out("Fill in every box with numbers.");const mine=vals.pop();
 try{const v=C[sel.value][2](vals);if(!Number.isFinite(v))throw 0;out((Math.abs(v-mine)<=Math.max(1e-4,Math.abs(v)*1e-4)?"Pass":"Fail")+": the site gives "+(+v.toFixed(6))+" and you entered "+mine+".")}catch(e){out("Those values don’t work for this formula. Check them and try again.")}}}
</script><script>
{const c=$("code"),hl=$("hl"),ln=$("ln");
const rx={js:/(\/\/.*|\/\*[\s\S]*?\*\/)|("(?:\\.|[^"\\\n])*"|'(?:\\.|[^'\\\n])*'|`(?:\\.|[^`\\])*`)|\b(const|let|var|function|return|if|else|for|while|of|in|new|class|async|await|try|catch|throw|break|continue|true|false|null|undefined)\b|\b(\d+(?:\.\d+)?)\b/g,
py:/(#.*)|("""[\s\S]*?"""|'''[\s\S]*?'''|"(?:\\.|[^"\\\n])*"|'(?:\\.|[^'\\\n])*')|\b(def|return|if|elif|else|for|while|in|import|from|as|class|try|except|raise|with|lambda|and|or|not|True|False|None|break|continue)\b|\b(\d+(?:\.\d+)?)\b/g};
const sync=()=>{hl.scrollTop=ln.scrollTop=c.scrollTop;hl.scrollLeft=c.scrollLeft};
const draw=()=>{const v=c.value,re=rx[$("lang").value];let h="",at=0;for(const m of v.matchAll(re)){const t=m[1]?"i":m[2]?"s":"b";h+=esc(v.slice(at,m.index))+`<${t}>${esc(m[0])}</${t}>`;at=m.index+m[0].length}
 hl.innerHTML=h+esc(v.slice(at))+"\n\n";ln.textContent=v.split("\n").map((_,i)=>i+1).join("\n")+"\n\n";sync()};
c.addEventListener("input",draw);c.addEventListener("scroll",sync);$("lang").addEventListener("change",draw);draw()}
// CSV with dates for the backtest
async function readCsv(file,say){
 const text=(typeof file==="string"?file:await file.text()).trim(),head=text.split(/\r?\n/)[0],sep=head.includes("\t")?"\t":head.includes(";")?";":",";
 const rows=text.split(/\r?\n/).map(l=>l.split(new RegExp(sep+'(?=(?:[^"]*"[^"]*")*[^"]*$)')).map(x=>x.replace(/"/g,"").trim()));
 const DATE=/^(\d{4}[-\/.]\d{1,2}[-\/.]\d{1,2}|\d{1,2}[-\/. ](\d{1,2}|[A-Za-z]{3,9})[-\/. ]\d{2,4})/;
 // rewrite "Jan 05, 2024" anywhere, and 20240105 in a column headed Date, as 2024-01-05
 const MON="janfebmaraprmayjunjulaugsepoctnovdec",two=x=>String(x).padStart(2,"0"),dateCol=rows[0].findIndex(x=>/date/i.test(x));
 rows.forEach(r=>r.forEach((x,i)=>{let a=/^([A-Za-z]{3})[A-Za-z]*\.?[ -](\d{1,2}),?[ -](\d{4})$/.exec(x);
  if(a){const m=MON.indexOf(a[1].toLowerCase());if(m>=0&&m%3===0)r[i]=`${a[3]}-${two(m/3+1)}-${two(a[2])}`}
  else if(i===dateCol&&(a=/^((?:19|20)\d\d)(0[1-9]|1[0-2])(0[1-9]|[12]\d|3[01])$/.exec(x)))r[i]=`${a[1]}-${a[2]}-${a[3]}`}));
 const names=rows[0].map(x=>x.toLowerCase()),find=re=>names.findIndex(n=>re.test(n));
 let pc=[/^adj.*close/,/^close/,/^(?!prev).*(close|price)/].map(find).find(i=>i>=0);
 const dc=rows.at(-1).findIndex(x=>DATE.test(x));if(pc===undefined&&rows.at(-1).length===2)pc=1-dc;
 if(dc<0||pc===undefined)return say("Could not find a date column and a closing price column. Head them Date and Close."),null;
 const num_=(r,i)=>Number((r[i]||"").replace(/,/g,"")),oc=find(/^open/),hc=find(/^high/),lc=find(/^low/),vc=find(/volume|^vol|traded.*(qty|quantity)/);
 let list=rows.map(r=>({o:num_(r,oc),h:num_(r,hc),l:num_(r,lc),v:num_(r,vc)||0,d:(DATE.exec(r[dc]||"")||[])[0],p:Number((r[pc]||"").replace(/,/g,""))})).filter(x=>x.d&&x.p>0);
 if(list.length<2)return say("Need at least 2 rows with a date and a price."),null;
 const us=list.some(x=>/^\d{1,2}\D(1[3-9]|2\d|3[01])\D/.test(x.d));
 const when=d=>{const a=d.split(/[-\/. ]/),mon="janfebmaraprmayjunjulaugsepoctnovdec".indexOf(a[1].slice(0,3).toLowerCase())/3+1;
  if(a[0].length===4)return Date.UTC(a[0],a[1]-1,a[2]);const y=a[2].length===2?2000+ +a[2]:+a[2];
  return/[a-z]/i.test(a[1])?Date.UTC(y,mon-1,a[0]):us?Date.UTC(y,a[0]-1,a[1]):Date.UTC(y,a[1]-1,a[0])};
 if(when(list[0].d)>when(list.at(-1).d))list.reverse();
 const px=list.map(x=>x.p).join(" ");const m={px,d:list.map(x=>x.d)},adj=/^adj/.test(names[pc]);
 // adjusted closes are on a different scale from raw open/high/low, so scale those to match
 const cc=find(/^close/);
 if(list.every(x=>x.o>0&&x.h>0&&x.l>0)){const src=rows.filter(r=>DATE.test(r[dc]||"")&&num_(r,pc)>0);if(adj&&cc>=0){const k=new Map(src.map(r=>[DATE.exec(r[dc])[0],num_(r,pc)/num_(r,cc)]));list.forEach(x=>{const z=k.get(x.d)||1;x.o*=z;x.h*=z;x.l*=z})}
  for(const key of["o","h","l","v"])m[key]=list.map(x=>+x[key].toFixed(4))}
 return{m,px,p:list.map(x=>x.p),last:list.at(-1).d}}
async function loadCsv(raw,say){
 const r=await readCsv(raw,say);if(!r)return null;
 $("pxd").value=JSON.stringify(r.m);$("px").value=r.px;
 $("px").dispatchEvent(new Event("input",{bubbles:true}));return r}
$("bt-import").onclick=async()=>{const raw=$("btcsvtext").value.trim();if(!raw)return $("msg").textContent="Paste CSV data first.";await loadCsv(raw,t=>$("msg").textContent=t)};
$("nm-import").onclick=async()=>{const raw=$("nmcsvtext").value.trim();if(!raw)return $("nmmsg").textContent="Paste CSV data first.";const say=t=>$("nmmsg").textContent=t;say("");const data=await loadCsv(raw,say);if(!data)return;const p=data.p,avg=n=>p.length<n?"":(p.slice(-n).reduce((a,b)=>a+b)/n).toFixed(2),r=indicators(p).rsi.at(-1);$("pr").value=p.at(-1).toFixed(2);$("m5").value=avg(50);$("m2").value=avg(200);$("rsi").value=r==null?"":r.toFixed(1);$("pr").dispatchEvent(new Event("input",{bubbles:true}));say("Parsed "+p.length+" rows, through "+data.last+"."+(p.length<200?" The 200-day average needs at least 200 rows.":""))};
</script>
<script>
// Dashboard reads existing calculations; it does not create a second calculation engine.
(()=>{
 const $=id=>document.getElementById(id),fmt=(v,d=2)=>Number.isFinite(v)?v.toLocaleString(undefined,{maximumFractionDigits:d,minimumFractionDigits:d}):"—";
 const put=(id,value)=>{const e=$(id);if(e)e.textContent=value};
 const empty=(id,msg)=>{const e=$(id);if(e)e.innerHTML='<div class="dash-empty">'+msg+'</div>'};
 function cloneChart(source,target,short=false){const src=$(source),box=$(target);if(!src||!box||src.hidden||!src.innerHTML.trim()){empty(target,source==="g"?"A completed backtest will populate the performance chart.":source==="g3"?"Drawdown appears after a valid backtest.":"Complete the Backtest inputs to see the price chart.");return}
  const svg=document.createElementNS('http://www.w3.org/2000/svg','svg');svg.setAttribute('viewBox',src.getAttribute('viewBox')||'0 0 800 400');svg.setAttribute('preserveAspectRatio','none');svg.setAttribute('role','img');svg.setAttribute('aria-label',src.getAttribute('aria-label')||'Dashboard chart');svg.classList.add('dash-chart');svg.style.width='100%';svg.style.maxWidth='none';svg.style.display='block';['inspectXmin','inspectXmax','inspectCount','inspectSeries','inspectLabels'].forEach(k=>{if(src.dataset[k]!==undefined)svg.dataset[k]=src.dataset[k]});svg.innerHTML=src.innerHTML;box.replaceChildren(svg);window.quantizeAttachDashboardInspector?.(svg);
 }
 function renderOverlay(){
  const box=$('d-overlay'),d=window.quantizeBacktestData;if(!box)return;
  if(!d||!d.prices||!d.strategy||!d.strategy.length){empty('d-overlay','Run a valid backtest to overlay price, moving averages, strategy, buy-and-hold and drawdown in one view.');return}
  const p=d.prices,n=p.length,start=d.startIndex||1;
  const sma=period=>p.map((_,i)=>i+1<period?null:p.slice(i-period+1,i+1).reduce((a,b)=>a+b,0)/period);
  const fast=sma(d.fast),slow=sma(d.slow);
  const base=p[start-1]||p[0],norm=a=>a.map(v=>v==null?null:v/base*100);
  const series=[
   {name:'Price (indexed)',color:'#f0f0ed',data:norm(p)},
   {name:d.fast+'D average (indexed)',color:'#a8a8a8',data:norm(fast)},
   {name:d.slow+'D average (indexed)',color:'#d0d0d0',data:norm(slow)},
   {name:'Strategy growth',color:'#ffffff',data:Array(start).fill(null).concat(d.strategy.map(v=>v/(d.strategy[0]||1)*100))},
   {name:'Buy & hold growth',color:'#999999',data:Array(start).fill(null).concat(d.buyHold.map(v=>v/(d.buyHold[0]||1)*100))},
   {name:'Strategy drawdown',color:'#bdbdbd',data:Array(start).fill(null).concat(d.strategyDrawdown.map(v=>100+v))},
   {name:'Buy & hold drawdown',color:'#666666',data:Array(start).fill(null).concat(d.buyHoldDrawdown.map(v=>100+v))}
  ];
  const W=1600,H=820,L=92,R=54,T=94,B=58,all=series.flatMap(q=>q.data.filter(Number.isFinite));
  if(!all.length){empty('d-overlay','Combined chart data is not available yet.');return}
  let lo=Math.min(...all),hi=Math.max(...all);if(hi-lo<1){hi+=1;lo-=1}const pad=(hi-lo)*.09;lo-=pad;hi+=pad;
  const X=i=>L+i/(n-1||1)*(W-L-R),Y=v=>H-B-(v-lo)/(hi-lo)*(H-T-B);
  const fmt=v=>Number(v).toFixed(1),dateAt=i=>d.dates?.[i]||('Day '+(i+1));
  let h=`<rect x="${L}" y="${Y(100)}" width="${W-L-R}" height="${H-B-Y(100)}" fill="#ffffff" opacity=".035"/><text x="${L}" y="34" fill="var(--ink)" font-size="24" font-weight="700">Unified backtest view · indexed to 100</text><text x="${L}" y="62" fill="var(--mute)" font-size="15">Price, moving averages, strategy growth, buy &amp; hold and drawdown</text>`;
  const legendY=88;let lx=L;series.forEach(q=>{h+=`<line x1="${lx}" x2="${lx+25}" y1="${legendY}" y2="${legendY}" stroke="${q.color}" stroke-width="4"/>`+`<text x="${lx+33}" y="${legendY+5}" fill="var(--ink)" font-size="13">${q.name}</text>`;lx+=Math.min(370,50+q.name.length*7.1);if(lx>W-260)lx=L});
  const steps=8;for(let i=0;i<=steps;i++){const v=lo+(hi-lo)*i/steps,y=Y(v);h+=`<line x1="${L}" x2="${W-R}" y1="${y}" y2="${y}" stroke="var(--line)" stroke-width="1"/> <text x="${L-14}" y="${y+5}" fill="var(--mute)" font-size="14" text-anchor="end">${fmt(v)}</text>`}
  h+=`<line x1="${L}" x2="${W-R}" y1="${Y(100)}" y2="${Y(100)}" stroke="var(--mute)" stroke-dasharray="7 6" stroke-width="2"/>`;
  const tickCount=10;for(let i=0;i<=tickCount;i++){const k=Math.round((n-1)*i/tickCount),x=X(k);h+=`<line x1="${x}" x2="${x}" y1="${T}" y2="${H-B}" stroke="var(--line)" opacity=".6"/><text x="${x}" y="${H-B+27}" fill="var(--mute)" font-size="13" text-anchor="middle">${dateAt(k)}</text>`}
  series.forEach(q=>{let pts=[],segments=[];q.data.forEach((v,i)=>{if(Number.isFinite(v)){pts.push(`${X(i)},${Y(v)}`)}else if(pts.length){segments.push(pts.join(' '));pts=[]}});if(pts.length)segments.push(pts.join(' '));segments.forEach(points=>h+=`<polyline data-series="${q.name}" points="${points}" fill="none" stroke="${q.color}" stroke-width="${q.name.includes('drawdown')?2.2:3}" stroke-linejoin="round" stroke-linecap="round" opacity="${q.name.includes('drawdown')?'.82':'1'}"/>`)});
  h+=`<text x="${(L+W-R)/2}" y="${H-18}" fill="var(--ink)" font-size="16" text-anchor="middle">Trading day / date</text><text x="24" y="${(T+H-B)/2}" fill="var(--ink)" font-size="16" text-anchor="middle" transform="rotate(-90 24 ${(T+H-B)/2})">Indexed value (100 = starting level)</text>`;
  const svg=document.createElementNS('http://www.w3.org/2000/svg','svg');svg.setAttribute('viewBox',`0 0 ${W} ${H}`);svg.setAttribute('preserveAspectRatio','none');svg.setAttribute('role','img');svg.setAttribute('aria-label','Combined overlay of price, moving averages, strategy growth, buy and hold, and drawdown');svg.classList.add('dash-chart');svg.dataset.inspectXmin=String(L);svg.dataset.inspectXmax=String(W-R);svg.dataset.inspectCount=String(n);svg.dataset.inspectSeries=JSON.stringify(series.map(q=>({name:q.name,values:q.data,start:0})));svg.dataset.inspectLabels=JSON.stringify(Array.from({length:n},(_,i)=>dateAt(i)));svg.innerHTML=h;box.replaceChildren(svg);window.quantizeAttachDashboardInspector?.(svg);
 }
 function renderReturns(){
  const box=$('d-returns'),d=window.quantizeBacktestData;if(!box)return;
  if(!d||!Array.isArray(d.strategy)||!Array.isArray(d.buyHold)||d.strategy.length<3||d.buyHold.length<3){empty('d-returns','Run a valid backtest to compare daily strategy and buy-and-hold returns.');return}
  const daily=a=>a.slice(1).map((v,i)=>{const prev=a[i];return Number.isFinite(v)&&Number.isFinite(prev)&&prev!==0?(v/prev-1)*100:null}).filter(Number.isFinite);
  const A=daily(d.strategy),B=daily(d.buyHold);if(!A.length||!B.length){empty('d-returns','Not enough return observations to build the distribution.');return}
  const all=A.concat(B),lo=Math.min(...all),hi=Math.max(...all),span=Math.max(hi-lo,.01),bins=28,step=span/bins;
  const hist=a=>{const out=Array(bins).fill(0);a.forEach(v=>{let i=Math.min(bins-1,Math.max(0,Math.floor((v-lo)/step)));out[i]++});return out};
  const ha=hist(A),hb=hist(B),max=Math.max(1,...ha,...hb),W=1500,H=520,L=76,R=38,T=42,BOT=52,plotW=W-L-R,plotH=H-T-BOT,bw=plotW/bins;
  let h=`<text x="${L}" y="24" fill="#ededed" font-size="17">Daily percentage returns · ${A.length} strategy observations / ${B.length} benchmark observations</text>`;
  for(let j=0;j<=4;j++){let y=T+plotH*j/4,v=max*(1-j/4);h+=`<line x1="${L}" x2="${W-R}" y1="${y}" y2="${y}" stroke="#383838"/><text x="${L-12}" y="${y+5}" fill="#999" text-anchor="end" font-size="13">${v.toFixed(0)}</text>`}
  for(let i=0;i<bins;i++){const x=L+i*bw+1,wa=Math.max(1,bw*.78),haH=ha[i]/max*plotH,hbH=hb[i]/max*plotH;h+=`<rect x="${x}" y="${T+plotH-haH}" width="${wa}" height="${haH}" fill="#f0f0ed" opacity=".72"><title>Strategy · ${((lo+(i+.5)*step)).toFixed(3)}% return bin · ${ha[i]} observations</title></rect><rect x="${x+wa*.22}" y="${T+plotH-hbH}" width="${wa*.56}" height="${hbH}" fill="#777777" opacity=".88"><title>Buy and hold · ${((lo+(i+.5)*step)).toFixed(3)}% return bin · ${hb[i]} observations</title></rect>`;}
  for(let j=0;j<=4;j++){const v=lo+span*j/4,x=L+plotW*j/4;h+=`<text x="${x}" y="${H-32}" fill="#aaa" text-anchor="middle" font-size="13">${v.toFixed(2)}%</text>`}
  h+=`<line x1="${L}" x2="${W-R}" y1="${T+plotH}" y2="${T+plotH}" stroke="#aaa"/><text x="${(L+W-R)/2}" y="${H-7}" fill="#ddd" text-anchor="middle" font-size="14">Daily return (%)</text><text x="22" y="${T+plotH/2}" fill="#ddd" text-anchor="middle" font-size="14" transform="rotate(-90 22 ${T+plotH/2})">Observation count</text><rect x="${W-330}" y="12" width="13" height="13" fill="#f0f0ed"/><text x="${W-310}" y="24" fill="#ddd" font-size="13">Strategy</text><rect x="${W-205}" y="12" width="13" height="13" fill="#777"/><text x="${W-185}" y="24" fill="#ddd" font-size="13">Buy &amp; hold</text>`;
  const svg=document.createElementNS('http://www.w3.org/2000/svg','svg');svg.setAttribute('viewBox',`0 0 ${W} ${H}`);svg.setAttribute('preserveAspectRatio','none');svg.setAttribute('role','img');svg.setAttribute('aria-label','Overlaid histogram of daily strategy and buy-and-hold returns');svg.classList.add('dash-chart');svg.innerHTML=h;box.replaceChildren(svg);
 }
 function refresh(){
  const now=new Date();const status=$('dash-updated');if(status){status.classList.add('ready');status.lastElementChild.textContent='Updated '+now.toLocaleTimeString([], {hour:'2-digit',minute:'2-digit'});}
  const vh=$('verdict')?.querySelector('h2');const check=vh?.textContent.match(/\((\d+) of 6 checks pass\)/);
  put('d-checks',check?check[1]+'/6':'—');put('d-verdict',vh?vh.textContent:'Complete Next Move inputs');
  const pie=$('d-check-pie'),list=$('verdict')?.querySelectorAll('li');if(pie&&list&&list.length===6){const passed=[...list].filter(li=>/^\s*Pass:/i.test(li.textContent)).length,failed=6-passed,wrap=document.createElement('div');wrap.className='dash-pie-wrap';const donut=document.createElement('div');donut.className='dash-donut';donut.dataset.center=passed+'/6';donut.title=`${passed} checks passed; ${failed} need review.`;donut.style.background=`conic-gradient(var(--a) 0 ${passed/6*100}%,var(--b) ${passed/6*100}% 100%)`;const legend=document.createElement('div');legend.className='dash-legend';legend.innerHTML=`<div class="legend-row"><i class="legend-swatch" style="background:var(--a)"></i>Pass <strong>${passed}</strong></div><div class="legend-row"><i class="legend-swatch" style="background:var(--b)"></i>Review <strong>${failed}</strong></div>`;wrap.append(donut,legend);pie.replaceChildren(wrap)}else empty('d-check-pie','Complete all six Next Move checks to generate the distribution chart.');
  const t=$('t');if(t&&t.rows.length>1){const vals=[...t.rows[1].cells];put('d-return',vals[1]?.textContent.trim()===''?'—':vals[1]?.textContent.trim()+'%');put('d-return-note','Buy and hold: '+(vals[2]?.textContent||'—')+'%');const worst=[...t.rows].find(r=>/Worst fall/i.test(r.cells[0]?.textContent||''));put('d-drawdown',worst?(worst.cells[1]?.textContent||'—')+'%':'—');}else{put('d-return','—');put('d-return-note','Run a valid backtest');put('d-drawdown','—')}
  const opt=$('options');const model=opt?.querySelector('#m0')?.textContent.trim();put('d-option',model||'—');put('d-option-note',model?'Modelled '+($('ty')?.value||'option'):'Enter a valid option contract');
  cloneChart('g','d-equity');cloneChart('g3','d-dd',true);cloneChart('g2','d-pricechart',true);renderOverlay();renderReturns();
  const lv=$('lv'),dlv=$('d-levels');if(lv&&dlv&&lv.textContent.trim()&&!/Fill in every value/.test(lv.textContent)){const c=lv.cloneNode(true);c.removeAttribute('id');c.style.cssText='display:grid;gap:9px;font-size:.8rem';dlv.replaceChildren(c)}else empty('d-levels','Complete all Next Move inputs to see current price levels.');
  const greekNames=['Delta','Gamma','Vega','Theta','Rho'];const greekIds=['m1','m2','m3','m4','m5'];const greekValues=greekIds.map(id=>opt?.querySelector('#'+id)?.textContent.trim()||'');
  const gbox=$('d-greeks');if(gbox){if(greekValues.every(x=>x===''))empty('d-greeks','Enter a valid option contract.');else{const wrap=document.createElement('div');wrap.style.cssText='display:grid;grid-template-columns:repeat(5,minmax(0,1fr));gap:7px';greekNames.forEach((n,i)=>{const c=document.createElement('div');c.style.cssText='background:var(--bg);border:1px solid var(--line);border-radius:10px;padding:9px 6px;min-width:0';const a=document.createElement('div');a.className='metric-label';a.textContent=n;const b=document.createElement('div');b.style.cssText='font-weight:700;font-size:.92rem;overflow-wrap:anywhere';b.textContent=greekValues[i]||'—';c.append(a,b);wrap.append(c)});gbox.replaceChildren(wrap)}}
  const gb=$('d-greek-bars');if(gb){const nums=greekValues.map(v=>{const n=Number(String(v).replace(/[^0-9.+-]/g,''));return Number.isFinite(n)?n:0});if(!greekValues.some(Boolean)){empty('d-greek-bars','Enter an option contract to compare Greek magnitudes.')}else{const max=Math.max(1,...nums.map(Math.abs)),wrap=document.createElement('div');wrap.className='dash-bars';greekNames.forEach((n,i)=>{const row=document.createElement('div');row.className='dash-bar-row';row.title=`${n}: ${fmt(nums[i],4)}`;row.innerHTML=`<span>${n}</span><div class="dash-bar-track"><div class="dash-bar-fill" style="width:${Math.abs(nums[i])/max*100}%"></div></div><span class="dash-bar-value">${fmt(nums[i],4)}</span>`;wrap.append(row)});gb.replaceChildren(wrap)}}
  const kt=$('kt');if(kt&&kt.rows.length>1){const c=kt.cloneNode(true);c.removeAttribute('id');$('d-kelly').replaceChildren(c);const kb=$('d-kelly-bars');if(kb){const rows=[...kt.rows].slice(1).filter(r=>r.cells.length>1).slice(0,3);if(rows.length){const wrap=document.createElement('div');wrap.className='dash-bars';const vals=rows.map(r=>Number((r.cells[1]?.textContent||'').replace(/[^0-9.+-]/g,''))||0),max=Math.max(1,...vals.map(Math.abs));rows.forEach((r,i)=>{const row=document.createElement('div');row.className='dash-bar-row';row.title=`${r.cells[0].textContent.trim()}: ${fmt(vals[i],1)}%`;row.innerHTML=`<span>${r.cells[0].textContent.trim().slice(0,9)}</span><div class="dash-bar-track"><div class="dash-bar-fill" style="width:${Math.abs(vals[i])/max*100}%"></div></div><span class="dash-bar-value">${fmt(vals[i],1)}%</span>`;wrap.append(row)});kb.replaceChildren(wrap)}else empty('d-kelly-bars','No Kelly scenarios are available.')}}else{empty('d-kelly','Complete Position Size inputs to see the scenario table.');empty('d-kelly-bars','Complete Position Size to compare risk fractions.')}
  const rr=$('rres');if(rr&&rr.rows.length>1){const c=rr.cloneNode(true);c.removeAttribute('id');$('d-research').replaceChildren(c)}else empty('d-research','No research results yet. Run a test in Research.');
  if(typeof showReport==='function'){try{showReport();const rt=$('rt');if(rt&&rt.rows.length>1){const c=rt.cloneNode(true);c.removeAttribute('id');$('d-report').replaceChildren(c)}else empty('d-report','No calculated results are available yet.')}catch(e){empty('d-report','Report is not available yet.')}}
 }
 $('dash-refresh')?.addEventListener('click',refresh);$('dash-csv')?.addEventListener('click',()=>{if(typeof report==='function'&&typeof toCsv==='function')save('quantize-dashboard.csv','\uFEFF'+toCsv(report()),'text/csv')});$('dash-pdf')?.addEventListener('click',()=>{if(typeof report==='function'&&typeof toPdf==='function')save('quantize-dashboard.pdf',toPdf(report()),'application/pdf')});
 let queued=false;const schedule=delay=>{if(queued)return;queued=true;setTimeout(()=>{queued=false;refresh()},delay||30)};
 document.addEventListener('input',()=>schedule(35));document.addEventListener('change',()=>schedule(35));document.addEventListener('click',e=>{if(e.target?.id==='rrun'||e.target?.id==='new')schedule(250)});
 addEventListener('hashchange',()=>{if(location.hash==='#dashboard')schedule(60)});addEventListener('resize',()=>schedule(120));
 // Observe the actual calculation outputs. This catches updates from restored projects,
 // buttons and calculations that do not emit a fresh input event.
 const observed=['verdict','lv','g','g2','g3','t','kt','m0','m1','m2','m3','m4','m5','rres','msg','rmsg'];
 const mo=new MutationObserver(()=>schedule(50));observed.forEach(id=>{const node=$(id);if(node)mo.observe(node,{subtree:true,childList:true,characterData:true,attributes:true})});
 window.quantizeDashboardRefresh=refresh;
 setTimeout(refresh,180);
})();
</script>

<script>
(()=>{
 const ns='http://www.w3.org/2000/svg';
 const parsePoints=poly=>{
  const raw=poly.getAttribute('points')||'',nums=(raw.match(/[-+]?(?:\d*\.)?\d+(?:e[-+]?\d+)?/ig)||[]).map(Number),out=[];
  for(let i=0;i+1<nums.length;i+=2)if(Number.isFinite(nums[i])&&Number.isFinite(nums[i+1]))out.push([nums[i],nums[i+1]]);
  return out;
 };
 function attach(svg){
  if(!svg||svg.dataset.dashboardInspectReady==='1')return;
  let series=[];try{series=JSON.parse(svg.dataset.inspectSeries||'[]')}catch(e){}
  const count=Number(svg.dataset.inspectCount||0),xmin=Number(svg.dataset.inspectXmin),xmax=Number(svg.dataset.inspectXmax);
  if(!series.length||!count||!Number.isFinite(xmin)||!Number.isFinite(xmax)||xmax<=xmin)return;
  const labels=(()=>{try{return JSON.parse(svg.dataset.inspectLabels||'[]')}catch(e){return[]}})();
  const geom=new Map([...svg.querySelectorAll('polyline[data-series]')].map(p=>[p.dataset.series,parsePoints(p)]));
  const layer=document.createElementNS(ns,'g');layer.setAttribute('class','dash-inspection-layer');layer.setAttribute('pointer-events','none');
  const line=document.createElementNS(ns,'line');line.setAttribute('class','dash-inspection-line');line.setAttribute('y1','0');line.setAttribute('y2','10000');layer.append(line);
  const dots=new Map();series.forEach(q=>{const dot=document.createElementNS(ns,'circle');dot.setAttribute('class','dash-inspection-dot');dot.setAttribute('r','5');dot.setAttribute('visibility','hidden');layer.append(dot);dots.set(q.name,dot)});
  svg.append(layer);
  const host=svg.parentElement;if(!host)return;
  if(getComputedStyle(host).position==='static')host.style.position='relative';
  const tip=document.createElement('div');tip.className='dash-chart-tooltip';tip.setAttribute('role','status');tip.setAttribute('aria-live','polite');tip.hidden=true;host.append(tip);
  const show=e=>{
   const rect=svg.getBoundingClientRect();if(!rect.width||!rect.height)return;
   const vb=svg.viewBox.baseVal,x=vb.x+(e.clientX-rect.left)/rect.width*vb.width;
   const ratio=Math.max(0,Math.min(1,(x-xmin)/(xmax-xmin))),index=Math.max(0,Math.min(count-1,Math.round(ratio*(count-1))));
   const actualX=xmin+ratio*(xmax-xmin);line.setAttribute('x1',actualX);line.setAttribute('x2',actualX);line.setAttribute('y2',String(vb.height));line.setAttribute('visibility','visible');
   const heading=labels[index]??`Point ${index+1}`,rows=[];let shown=0;
   series.forEach(q=>{
    const ix=index-(q.start||0),v=q.values?.[ix];if(v===null||v===undefined||!Number.isFinite(Number(v)))return;
    const pts=geom.get(q.name)||[];let nearest=null,dist=Infinity;for(const pt of pts){const d=Math.abs(pt[0]-actualX);if(d<dist){dist=d;nearest=pt}}
    const dot=dots.get(q.name);if(dot&&nearest){dot.setAttribute('cx',nearest[0]);dot.setAttribute('cy',nearest[1]);dot.setAttribute('visibility','visible')}
    rows.push(`${q.name}: ${Number(v).toLocaleString(undefined,{maximumFractionDigits:4})}`);shown++;
   });
   dots.forEach((dot,name)=>{if(!series.some(q=>q.name===name&&q.values?.[index-(q.start||0)]!=null))dot.setAttribute('visibility','hidden')});
   tip.textContent=[heading,...rows.slice(0,8)].join('   |   ');tip.hidden=false;
  };
  svg.addEventListener('pointermove',show,{passive:true});svg.addEventListener('pointerdown',show,{passive:true});
  svg.addEventListener('pointerleave',()=>{line.setAttribute('visibility','hidden');dots.forEach(d=>d.setAttribute('visibility','hidden'));tip.hidden=true},{passive:true});
  svg.dataset.dashboardInspectReady='1';
 }
 window.quantizeAttachDashboardInspector=attach;
 const panelSelector='#dashboard .dash-grid>.dash-card:has(#d-equity),#dashboard .dash-grid>.dash-card:has(#d-dd),#dashboard .dash-grid>.dash-card:has(#d-pricechart),#dashboard .dash-grid>.dash-card:has(#d-overlay),#dashboard .dash-grid>.dash-card:has(#d-returns),#dashboard .dash-grid>.dash-card:has(#d-check-pie),#dashboard .dash-grid>.dash-card:has(#d-greek-bars),#dashboard .dash-grid>.dash-card:has(#d-kelly-bars)';
 const panels=[...document.querySelectorAll(panelSelector)];
 if('IntersectionObserver'in window){
  document.documentElement.classList.add('quantize-scroll-ready');
  const io=new IntersectionObserver(entries=>entries.forEach(entry=>entry.target.classList.toggle('is-in-view',entry.isIntersecting)),{root:null,rootMargin:'-10% 0px -10% 0px',threshold:0.06});
  panels.forEach(p=>{p.classList.add('quantize-chart-panel','quantize-scroll-reveal');io.observe(p)});
 }else panels.forEach(p=>p.classList.add('quantize-chart-panel','is-in-view'));
 const inspectAll=()=>document.querySelectorAll('#dashboard svg.dash-chart').forEach(attach);
 inspectAll();
 const mo=new MutationObserver(inspectAll);const grid=document.querySelector('#dashboard .dash-grid');if(grid)mo.observe(grid,{subtree:true,childList:true});
})();
</script>

<style id="quantize-wordmark-system">
.hero h1 .qz-wordmark{--qz-mark:#79543d;position:relative;display:inline-block;isolation:isolate;white-space:nowrap;font-family:"Courier Prime","Courier New",monospace!important;font-weight:800!important;letter-spacing:.055em!important;line-height:1.08;color:inherit;text-decoration:none!important;padding:.10em .13em .08em .10em;border:1px solid color-mix(in srgb,var(--qz-mark) 42%,transparent);border-radius:.22em;background:linear-gradient(135deg,color-mix(in srgb,var(--qz-mark) 5%,transparent),transparent 58%);box-shadow:inset 0 0 0 1px color-mix(in srgb,var(--qz-mark) 9%,transparent)}
.hero h1 .qz-wordmark:before,.hero h1 .hero h1 .qz-wordmark:after{content:"";position:absolute;width:.34em;height:.34em;border-color:var(--qz-mark);opacity:.75;pointer-events:none}
.hero h1 .qz-wordmark:before{left:-.19em;top:-.19em;border-left:1px solid;border-top:1px solid;border-radius:.08em 0 0 0}
.hero h1 .qz-wordmark:after{right:-.19em;bottom:-.19em;border-right:1px solid;border-bottom:1px solid;border-radius:0 0 .08em 0}
.hero h1 .qz-wordmark .qz-chart{position:absolute;z-index:2;left:35%;right:2%;top:-.34em;width:63%;height:.58em;overflow:visible;pointer-events:none;opacity:.92}
.hero h1 .qz-wordmark .qz-chart polyline{fill:none;stroke:var(--qz-mark);stroke-width:1.8;stroke-linecap:round;stroke-linejoin:round;vector-effect:non-scaling-stroke}
.hero h1 .qz-wordmark .qz-chart circle{fill:var(--qz-mark);stroke:var(--qz-mark);stroke-width:1}
.hero h1 .qz-wordmark .qz-chart line{stroke:var(--qz-mark);stroke-width:.65;opacity:.42;stroke-dasharray:1.5 2}
.hero h1 .qz-wordmark .qz-word{position:relative;z-index:1}
.hero h1 .hero h1 .qz-wordmark{font-size:inherit;padding:.12em .16em .10em .12em}
.brand .hero h1 .qz-wordmark{font-size:inherit}
@media(prefers-color-scheme:dark){.hero h1 .qz-wordmark{--qz-mark:#c0a18a}}
</style>
<!-- The custom wordmark is intentionally limited to the main homepage heading. -->

</body></html>

