<!doctype html>
<html lang="en"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>QUANTIZE</title>
<meta name="claude:search" content="A multi-page toolkit website for quantitative traders and students: run a company checklist, backtest a moving average crossover, read risk statistics, price European options with Black-Scholes and Greeks, and size positions with the Kelly formula. Works with sample or pasted prices.">
<link href="https://fonts.googleapis.com/css2?family=Courier+Prime:wght@400;700&family=Special+Elite&display=swap" rel="stylesheet">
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
#g,#g2,#g3{--ink:#e6edf3;--line:#232d3a;--card:#0e131a;--mute:#8b98a8;--a:#3cc493;--b:#f0b44c;background:#0e131a;font-family:system-ui,sans-serif;font-variant-numeric:tabular-nums}
#g2{--card:#101010;--line:#222;--ink:#d8d8d8;--mute:#8a8a8a;background:#101010;border-radius:8px}
/* keep headings clear of the sticky header */
html{scroll-padding-top:calc(68px + env(safe-area-inset-top,0px))}
@media(max-width:620px){html{scroll-padding-top:calc(116px + env(safe-area-inset-top,0px))}}
header{background:var(--bg)}
</style></head><body><dialog id="welcome" aria-labelledby="wh"><h2 id="wh">Welcome to QUANTIZE</h2><p>What would you like to do with your values?</p>
<div class="col"><button id="wgo" type="button" autofocus>Continue with ongoing project</button><button id="wsave" type="button">Save as a project and start fresh</button>
<div id="wform" class="col" hidden><label>Project name<input type="text" data-p="welcome"></label><button id="wok" type="button">Save and reset</button></div>
<button id="wremove" type="button">Remove all values</button></div><p id="wmsg" role="status"></p></dialog>
<header><a class="brand" href="#home">QUANTIZE</a><div id="island"><button id="ib" type="button" aria-expanded="false" aria-controls="pages"><i></i><span id="il">Home</span><b>▾</b></button><div id="ip"><nav id="pages" aria-label="Pages"><a href="#home">Home</a><a href="#guide">Guide</a><a href="#next-move">Next move</a><a href="#backtest">Backtest</a><a href="#options">Options</a><a href="#position-size">Position size</a><a href="#report">Report</a><a href="#calculator">Calculator</a><a href="#ide">IDE</a><a href="#output">Output</a><a href="#sheet">Spreadsheet</a><a href="#research">Research</a><a href="#projects">Projects</a><a href="#experiment">Experiment</a></nav></div></div></header>
<main>
<div id="home"><div class="hero"><h1>QUANTIZE</h1><p class="lead">Check the numbers before your next move.</p><a href="#next-move">Start with a company</a></div>
<article><h2>Reading the machine</h2><h3>What this website is about</h3><p>QUANTIZE is a small workbench for students and traders who want to test an idea with arithmetic before acting on it. Its four main tools cover a company, a trading rule, an option and the size of a position, with a report, calculator, code editor and spreadsheet alongside. It does not fetch market data or predict prices. You supply the numbers, and it shows what follows from them.</p><h3>How it works</h3><p>Every calculation runs in your browser as you type. The values you enter are not sent to a server. They are saved in this browser. The page requests its fonts, and the Python runtime if you run Python.</p><h3>Next move</h3><p>You enter a company’s price, averages, RSI, P/E, revenue growth and debt. Six fixed rules each pass or raise a caution. Five or more passes with the price above its 200-day average suggests a starter position (or holding), three or more suggests waiting or reviewing, and anything else suggests staying out or reducing. It also works out the largest position that fits your loss limit.</p><h3>Backtest</h3><p>The rule holds the asset while the fast moving average is above the slow one, and holds cash otherwise. A trade happens one day after its signal, and each switch pays your trading cost. The results sit beside buy and hold: total and yearly return, volatility, Sharpe ratio and worst fall. Paste or upload your own prices to run it.</p><h3>Options</h3><p>The Black-Scholes model prices a European call or put on a stock with no dividends. The Greeks show how that price responds to the share price, volatility, time and interest rates.</p><h3>Position size</h3><p>The Kelly formula is f = p − (1 − p) / R, where p is your chance of winning and R is the win size divided by the loss size. A small error in either can make the stake far too large, which is why half Kelly is shown too.</p><h3>Limits</h3><p>These tools are for learning and research. A backtest can flatter a rule that was tuned to the past, real trading has slippage and taxes, and prices can gap past an exit level. Nothing here is investment advice.</p></article>
<article style="margin-top:32px"><h2>Start here</h2><p>1. <a href="#next-move">Check a company</a>. 2. <a href="#research">Test a rule</a>. 3. <a href="#experiment">Write down what you learned</a>.</p></article>
<div class="tools"><a href="#next-move"><h3>Next move</h3><span>Run six checks on a company you choose.</span></a><a href="#backtest"><h3>Backtest</h3><span>Compare a moving average rule with buy and hold.</span></a><a href="#options"><h3>Options</h3><span>Price a call or put and see its Greeks.</span></a><a href="#position-size"><h3>Position size</h3><span>Work out a Kelly stake.</span></a></div>
<article style="margin-top:32px"><h2>Who it’s for and why it helps</h2><p>QUANTIZE is made for students learning finance, beginner traders and anyone who wants to check an idea before putting money on it.</p><p>It puts the arithmetic in one place, shows the steps behind a decision and points out the risk along with the reward. That helps people slow down, question a hunch and learn how the numbers work, without sending their entries to a server.</p>
<p style="font-size:.85rem;color:var(--mute);margin-top:24px">Disclaimer: QUANTIZE is a prototype of a self-started quantitative finance web app. It may contain errors, and it is for learning only, not investment advice.</p></article>
<article style="margin-top:32px"><h2>About the founder</h2><p>Hello, I’m Saayon, the founder of QUANTIZE. I built it as a self-started project to learn quantitative finance and to help others check their numbers before acting.</p></article></div>

<section id="guide"><h2>How to use QUANTIZE</h2><p>Your values are saved in this browser. Clear all values, at the bottom of each page, resets them. This site is for learning, not investment advice.</p><h3>Next move</h3><p><b>How to use:</b> Choose Company, Price and Your money values, or tap Try an example.</p><p><b>What it does:</b> Checks a company against six fixed rules and suggests a position limit.</p><p><b>How it works:</b> Each rule passes or raises a caution; your loss limit and exit set the size.</p><p><b>Why it helps:</b> It makes you look at trend, valuation, growth, debt and risk together.</p><p><a href="#next-move">Open Next move</a></p><h3>Backtest</h3><p><b>How to use:</b> Set fast days, slow days and cost, then paste prices or upload a CSV.</p><p><b>What it does:</b> Compares a moving average rule with buy and hold.</p><p><b>How it works:</b> The rule holds while the fast average is above the slow one, trading a day after the signal.</p><p><b>Why it helps:</b> You see how an idea behaved, costs and falls included.</p><p><a href="#backtest">Open Backtest</a></p><h3>Options</h3><p><b>How to use:</b> Pick call or put and enter spot, strike, years, volatility and rate.</p><p><b>What it does:</b> Prices a European option and shows its Greeks.</p><p><b>How it works:</b> It uses the Black-Scholes formula with no dividends.</p><p><b>Why it helps:</b> You can see what moves an option’s price and compare it with a quote.</p><p><a href="#options">Open Options</a></p><h3>Position size</h3><p><b>How to use:</b> Enter your chance of winning, win to loss ratio and capital.</p><p><b>What it does:</b> Suggests how much to risk on one trade.</p><p><b>How it works:</b> It uses the Kelly formula and also shows half and quarter Kelly.</p><p><b>Why it helps:</b> It helps you avoid betting too much on one idea.</p><p><a href="#position-size">Open Position size</a></p><h3>Report</h3><p><b>How to use:</b> Fill in other pages, then tap Download CSV or PDF.</p><p><b>What it does:</b> Collects your inputs and results.</p><p><b>How it works:</b> It reads what is on the other pages and builds the file in your browser.</p><p><b>Why it helps:</b> You can keep or share your work.</p><p><a href="#report">Open Report</a></p><h3>Calculator</h3><p><b>How to use:</b> Type a sum or choose a tool, then press =. Fill in the graph boxes to plot.</p><p><b>What it does:</b> Does scientific, statistics, probability and finance sums.</p><p><b>How it works:</b> It works out your expression and stores named variables.</p><p><b>Why it helps:</b> You can check numbers without leaving the site.</p><p><a href="#calculator">Open Calculator</a></p><h3>IDE</h3><p><b>How to use:</b> Pick JavaScript or Python, write code and tap Run code.</p><p><b>What it does:</b> Lets you build your own model.</p><p><b>How it works:</b> The code runs separately in your browser; Python needs internet.</p><p><b>Why it helps:</b> You can learn by coding formulas yourself.</p><p><a href="#ide">Open IDE</a></p><h3>Output</h3><p><b>How to use:</b> Run code from the IDE, then read the results here.</p><p><b>What it does:</b> Shows printed output and errors.</p><p><b>How it works:</b> It collects messages from your running code.</p><p><b>Why it helps:</b> It helps you find and fix mistakes.</p><p><a href="#output">Open Output</a></p><h3>Spreadsheet</h3><p><b>How to use:</b> Type in cells; start a formula with =, such as =SUM(A1:A5).</p><p><b>What it does:</b> Holds small tables and calculations.</p><p><b>How it works:</b> Formulas read other cells and update when you press Enter or click away.</p><p><b>Why it helps:</b> It is quick for organising figures.</p><p><a href="#sheet">Open Spreadsheet</a></p><h3>Research</h3><p><b>How to use:</b> Write or load a strategy, choose your settings and tap Test on all samples.</p><p><b>What it does:</b> Tests your algorithm on many markets.</p><p><b>How it works:</b> Your signal sets a position each day using only past and current prices.</p><p><b>Why it helps:</b> It shows whether a result holds up or was luck.</p><p><a href="#research">Open Research</a></p><h3>Projects</h3><p><b>How to use:</b> Name your work and save it; open, update or remove it later.</p><p><b>What it does:</b> Keeps several separate copies of your work.</p><p><b>How it works:</b> Each project is stored in this browser.</p><p><b>Why it helps:</b> You can switch between ideas without losing any.</p><p><a href="#projects">Open Projects</a></p><h3>Experiment</h3><p><b>How to use:</b> Fill in the four boxes after a test.</p><p><b>What it does:</b> Keeps your write-up and checks key formulas.</p><p><b>How it works:</b> Your text is saved in this browser; the checks compare results with reference values.</p><p><b>Why it helps:</b> It shows what you tried and learned, including failures.</p><p><a href="#experiment">Open Experiment</a></p></section>

<section id="next-move"><h2>Your company’s next move</h2>
<p>Enter every value for the company you are studying.</p>
<p><label>Fill in the price boxes from a CSV file with Date and Close columns<input type="file" data-p="nmcsv" accept=".csv,.txt"></label></p><p id="nmmsg" role="status"></p><h3>Company</h3><div class="col grp"><label>Company<input id="nm"></label><label>P/E ratio<input id="pe" type="number"></label><label>Industry P/E<input id="ipe" type="number"></label><label>Yearly revenue growth %<input id="gr" type="number"></label><label>Debt ÷ equity<input id="de" type="number" step="0.1"></label></div><h3>Price</h3><div class="col grp"><label>Price now<input id="pr" type="number"></label><label>50-day average<input id="m5" type="number"></label><label>200-day average<input id="m2" type="number"></label><label>RSI (14 days)<input id="rsi" type="number"></label></div><h3>Your money</h3><div class="col grp"><label>Do you own it?<select id="own"><option value="">Choose</option><option>No</option><option>Yes</option></select></label><label>Your capital<input id="cap" type="number"></label><label>Most you’d lose, % of capital<input id="risk" type="number" step="0.5"></label><label>Exit if price falls %<input id="stop" type="number" max="99"></label></div><div id="verdict" role="status"></div><p><a href="#backtest">See the graph on the Backtest page</a></p></section>

<div id="backtest"><section><h2>Backtest a moving average crossover</h2>
<p>Hold the asset while the fast average is above the slow one, otherwise hold cash.</p>
<p class="who"></p><div class="row"><label>Fast days<input id="f" type="number" min="2" value="20"></label><label>Slow days<input id="s" type="number" min="3" value="50"></label><label>Cost per trade %<input id="c" type="number" min="0" step="0.05" value="0.1"></label><label>Slippage per trade %<input id="slip" type="number" min="0" step="0.05"></label></div>
<p><label>Your own closing prices, oldest first, separated by spaces, new lines or commas (no thousands separators)<textarea id="px" rows="2"></textarea></label></p>
<p><label>Or upload a CSV with a date and a closing price column<input type="file" data-p="btcsv" accept=".csv,.txt"></label></p><input type="hidden" id="pxd">
<p id="msg" role="status"></p>
</section>
<section><h2>Chart</h2><h3>Your company’s price levels</h3><div id="lv"></div><h3>Price and moving averages</h3><p>Highest and lowest points are marked, with each buy and sell.</p><div style="overflow-x:auto"><svg id="g2" viewBox="0 0 400 290" role="img" aria-label="Closing price with moving averages, buy and sell points, highest and lowest" hidden></svg></div><p id="sig"></p><h3>Growth of 1 unit</h3><p id="gt"></p><div style="overflow-x:auto"><svg id="g" viewBox="0 0 800 240" preserveAspectRatio="none" role="img" aria-label="Growth of 1 unit, strategy and buy and hold"></svg></div><p id="gl"></p>
<p><b style="color:var(--a)">Strategy</b> and <b style="color:var(--b)">buy and hold</b>. The graph appears once every value is filled in.</p></section>
<section><h2>Drawdown</h2><p>How far each was below its earlier peak, in %. A long stretch below 0 means a long wait to recover.</p><p id="gd"></p><div style="overflow-x:auto"><svg id="g3" role="img" aria-label="Drawdown of strategy and buy and hold" hidden></svg></div><p id="ddt"></p></section>
<section><h2>Strategy and buy and hold, growth of 1 unit</h2><table id="t"></table><p>Volatility is how much returns swing. Sharpe ratio is return for each unit of that swing; higher is better. Worst fall is the biggest drop from a peak.</p><h3>Does it hold up over time?</h3><p>The same test split into an earlier and a later half. A rule that works in only one half is less trustworthy.</p><table id="t2"></table></section></div>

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
<p>Write signal(prices, i) in JavaScript. It sees prices up to today and returns your position for the next day: 1 is fully invested, 0 is cash, -1 is short. Helpers: sma(prices, n), mean(list), sd(list), returns(prices).</p>
<div class="row"><label>Start from<select id="rt2"><option value="0">Trend following</option><option value="1">Mean reversion</option><option value="2">Volatility control</option><option value="3">Adjustable average</option></select></label><label>Cost per trade %<input id="rcost" type="number" min="0" step="0.05" value="0.1"></label><label>Slippage per trade %<input id="rslip" type="number" min="0" step="0.05" value="0.05"></label><label>Sample set number<input id="rseed" type="number" value="1"></label></div>
<div class="row"><label>Years of data<select id="ry"><option>1</option><option selected>3</option><option>5</option><option>10</option></select></label><label>Sample sets per market<select id="rn"><option selected>1</option><option>20</option><option>100</option></select></label><label>Period tested<select id="rpart"><option value="all">Whole period</option><option value="build">Build part (first 70%)</option><option value="unseen">Unseen part (last 30%)</option></select></label><label>Settings to try (n), up to 5<input type="text" id="rset" placeholder="10, 20, 50"></label></div>
<p>Settings are passed to your code as a third value, n. Try the “Adjustable average” template. Build your idea on the first 70%, then check the unseen part once.</p>
<p><label>Real prices from a CSV file (oldest first)<input type="file" data-p="csv" accept=".csv,.txt"></label></p><p><label>Where the prices came from (site, company, dates)<input type="text" id="rsrc"></label></p><p><label>Imported prices<textarea id="rdata" rows="2"></textarea></label></p>
<p><button id="rload" type="button">Load template</button></p>
<p><label>Your algorithm<textarea id="rc" rows="10" spellcheck="false" style="font-size:.9rem">function signal(prices, i) {
  if (i < 50) return 0;
  return sma(prices, 20) > sma(prices, 50) ? 1 : 0;
}</textarea></label></p>
<button id="rrun" type="button">Test on all samples</button><p id="rmsg" role="status"></p><div style="overflow-x:auto"><table id="rres"></table></div>
<p>Samples are made up. Prices you import, or paste on the Backtest page, are tested too. Short positions ignore borrowing fees. Change the sample set number to check that a result isn’t luck.</p></section>
<section id="experiment"><h2>My experiment</h2><p>Write about one test honestly. A failed idea is still a useful result.</p><p><label>My idea, and why it might work<textarea id="x1" rows="3"></textarea></label></p><p><label>How I tested it (data, period, costs, settings)<textarea id="x2" rows="3"></textarea></label></p><p><label>What happened, including what failed<textarea id="x3" rows="3"></textarea></label></p><p><label>What I learned and would try next<textarea id="x4" rows="3"></textarea></label></p><h3>Formula checks</h3><p>Each result is calculated by this site now and compared with a standard reference value.</p><div style="overflow-x:auto"><table id="checks"></table></div><h3>Check your own values</h3><p>Choose a formula, enter each value, then enter the answer you worked out yourself. Rates are decimals (0.05 means 5%).</p><p><label>Formula<select data-p="cf"></select></label></p><div class="row" id="cv"></div><p><button type="button" id="cgo">Check my answer</button></p><p id="cres" role="status"></p></section>
<section id="projects"><h2>Your projects</h2><p>A project is a saved copy of all your values, code and spreadsheet. Projects stay in this browser.</p>
<div class="row"><label>Project name<input type="text" data-p="name"></label></div><p><button id="padd" type="button">Save current work as a new project</button></p><p id="pmsg" role="status"></p><div id="plist"></div>
<h3>Back up</h3><p>Clearing browser data deletes your work. Keep a backup file. Importing adds to your projects and replaces nothing.</p><p><button type="button" id="bex">Export backup</button></p><p><label>Import a backup file<input type="file" data-p="bim" accept=".json"></label></p><p id="bmsg" role="status"></p>
<h3>Compare two projects</h3><div class="row"><label>First<select data-p="ca"></select></label><label>Second<select data-p="cb"></select></label></div><p id="cmsg" role="status"></p><div style="overflow-x:auto"><table id="cmp"></table></div></section>
<p><button id="wipe" type="button">Clear all values</button></p>
<p class="foot">For learning and research. Past results don’t predict future returns, and this isn’t investment advice.</p>
</main><script>
const $=id=>document.getElementById(id),num=id=>+$(id).value;
// full-size labelled chart; series: {name,col,data,start}
function bigChart(svg,o){
 const W=Math.max(svg.parentNode.clientWidth||900,760),H=Math.round(Math.min(Math.max(innerHeight*.8,500),760)),L=84,R=86,T=78,B=62;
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
 o.series.forEach(q=>h+=`<polyline fill="none" stroke="var(${q.col})" stroke-width="2" points="${q.data.map((v,i)=>`${X(q.start+i)},${Y(v)}`).join(" ")}"/>`);
 (o.marks||[]).forEach(m=>{const x=X(m.day),y=Y(m.price)+(m.buy?15:-15);h+=`<path d="M${x} ${y+(m.buy?-8:8)}l-6 ${m.buy?11:-11}h12z" fill="${m.buy?"#1faf5f":"#e5484d"}"><title>${m.buy?"Buy":"Sell"}: day ${m.day}, price ${m.price.toFixed(2)}</title></path>`+txt(x,y+(m.buy?16:-8),m.buy?"B":"S","middle",11,'font-weight="700"')});
 const d=o.series[0].data;if(!o.noext)[["Highest",Math.max(...d),-10],["Lowest",Math.min(...d),18]].forEach(([n,v,dy])=>{const k=d.indexOf(v)+o.series[0].start,x=X(k);
  h+=`<circle cx="${x}" cy="${Y(v)}" r="4.5" fill="var(--ink)"/>`+txt(x,Y(v)+dy,`${n} ${v.toFixed(2)} (${o.lab?o.lab(k):"day "+k})`,x<L+90?"start":x>W-R-90?"end":"middle",12,'font-weight="700" stroke="var(--card)" stroke-width="4" paint-order="stroke"')});
 let last=-1e9;o.series.map(q=>({q,v:q.data.at(-1)})).sort((a,b)=>b.v-a.v).forEach(({q,v})=>{last=Math.max(Y(v)+4,last+15);h+=`<text x="${W-R+8}" y="${last}" font-size="12" font-weight="700" fill="var(${q.col})">${v.toFixed(2)}</text>`});
 h+=`<line class="cur" y1="${T}" y2="${H-B}" stroke="var(--ink)" stroke-dasharray="3 3" visibility="hidden"/>`;
 svg.setAttribute("viewBox",`0 0 ${W} ${H}`);svg.removeAttribute("preserveAspectRatio");svg.style.cssText=`width:${W}px;height:${H}px;max-width:none`;svg.innerHTML=h;svg.toggleAttribute("hidden",false);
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
 const opts=[["1M",21],["3M",63],["6M",126],["1Y",252],["All",0]].filter(([,n])=>n<p.length);
 if(!opts.some(o=>o[1]===chartRange))chartRange=0;
 bar.innerHTML="";if(opts.length>1)opts.forEach(([t,n])=>{const b=document.createElement("button");b.type="button";b.textContent=t;b.setAttribute("aria-pressed",n===chartRange);b.style.cssText="padding:4px 14px;font-size:.85rem"+(n===chartRange?";outline:2px solid var(--ink)":"");b.onclick=()=>{chartRange=n;priceChart(...chartArgs)};bar.append(b)});
 [["Both","both"],["Candles","candle"],["Line","line"]].forEach(([t,v])=>{const b=document.createElement("button");b.type="button";b.textContent=t;b.setAttribute("aria-pressed",v===chartStyle);b.style.cssText="padding:4px 14px;font-size:.85rem"+(v===chartStyle?";outline:2px solid var(--ink)":"");b.onclick=()=>{chartStyle=v;priceChart(...chartArgs)};bar.append(b)});
 [["SuperTrend","st"],["Bollinger","bb"],["RSI","rsi"],["MACD","macd"]].forEach(([t,v])=>{const b=document.createElement("button");b.type="button";b.textContent=t;b.setAttribute("aria-pressed",chartOn[v]);b.style.cssText="padding:4px 14px;font-size:.85rem"+(chartOn[v]?";outline:2px solid var(--ink)":"");b.onclick=()=>{chartOn[v]=!chartOn[v];priceChart(...chartArgs)};bar.append(b)});
 const from=chartRange?p.length-chartRange:0,d=p.slice(from),N=d.length,K=candles(p),cs=K.list.slice(from),line=chartStyle==="line",vmax=Math.max(...cs.map(q=>q.v)),VH=vmax>0?80:0,I=indicators(p),bb=I.bb.slice(from),rs=I.rsi.slice(from),mc=I.macd.slice(from),PH=chartOn.rsi&&chartOn.macd?130:180,st=superTrend(K.list).slice(from),first=from+1,end=p.length;
 const avg=n=>p.map((_,k)=>k<n-1?null:p.slice(k-n+1,k+1).reduce((a,b)=>a+b)/n).slice(from);
 const lines=[[f,FAST],[s,SLOW]].filter(([n])=>p.length>=n).map(([n,col])=>({name:n+"-day average",col,v:avg(n)}));
 const W=Math.max(wrap.clientWidth||900,300),H0=Math.round(Math.min(Math.max(innerHeight*.8,440),760)),H=H0+(chartOn.rsi?PH:0)+(chartOn.macd?PH:0),L=12,R=74,T=104,B=46;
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
 const path=(a,f,col,w=1.4)=>{const q=a.map((v,k)=>v===null?"":`${X(k)},${f(v)}`).join(" ");return`<polyline fill="none" stroke="${col}" stroke-width="${w}" points="${q}"/>`};
 if(chartOn.bb){const v=bb.map((q,k)=>q&&[X(k),q]).filter(Boolean);if(v.length>1)h+=`<polygon fill="#7c6cff" fill-opacity=".12" points="${v.map(([x,q])=>`${x},${Y(q.u)}`).join(" ")} ${v.reverse().map(([x,q])=>`${x},${Y(q.l)}`).join(" ")}"/>`;
  h+=path(bb.map(q=>q&&q.u),Y,"#7c6cff")+path(bb.map(q=>q&&q.l),Y,"#7c6cff")+txt(W-R,101,"Shaded: Bollinger Bands (20, 2)",11,'text-anchor="end"')}
 if(line)h+=`<polygon points="${X(0)},${PB} ${pts} ${X(N-1)},${PB}" fill="url(#fillp)"/><polyline points="${pts}" fill="none" stroke="${main}" stroke-width="2.2"/>`;
 const g=Math.max(1,Math.ceil(N/((W-L-R)/5))),bw=Math.max(2,Math.min(18,(W-L-R-16)/(N-1||1)*g*.7));
 for(let j=0;j<N;j+=g){const q=cs.slice(j,j+g),o=q[0].o,c=q.at(-1).c,x=X(j+(q.length-1)/2),col=c>=o?UP:DOWN;
  if(!line)h+=`<line x1="${x}" x2="${x}" y1="${Y(Math.max(...q.map(z=>z.h)))}" y2="${Y(Math.min(...q.map(z=>z.l)))}" stroke="${col}" stroke-width="1.2"/><rect x="${x-bw/2}" y="${Y(Math.max(o,c))}" width="${bw}" height="${Math.max(1,Math.abs(Y(o)-Y(c)))}" fill="${col}"/>`;
  if(VH){const v=q.reduce((t,z)=>t+z.v,0)/q.length/vmax*(VH-8);h+=`<rect x="${x-bw/2}" y="${PB-v}" width="${bw}" height="${v}" fill="${col}" fill-opacity=".4"/>`}}
 if(chartStyle==="both")h+=`<polyline fill="none" stroke="var(--ink)" stroke-width="1.6" points="${pts}"/>`;
 if(g>1&&!line)h+=txt(W-R,85,`Each candle covers ${g} days`,11,'text-anchor="end"');
 lines.forEach(q=>h+=`<polyline fill="none" stroke="${q.col}" stroke-width="1.6" points="${q.v.map((v,k)=>v===null?"":`${X(k)},${Y(v)}`).join(" ")}"/>`);
 marks.filter(q=>q.day>=first).forEach(q=>{const x=X(q.day-first),z=cs[q.day-first],y=line?Y(q.price)+(q.buy?14:-14):Y(q.buy?z.l:z.h)+(q.buy?14:-14);h+=`<path d="M${x} ${y+(q.buy?-7:7)}l-6 ${q.buy?11:-11}h12z" fill="${q.buy?UP:DOWN}" stroke="var(--card)"><title>${q.buy?"Buy":"Sell"}: ${dayName(D,q.day)}, price ${q.price.toFixed(2)}</title></path>`+txt(x,y+(q.buy?17:-9),q.buy?"B":"S",11,'text-anchor="middle" font-weight="700"')});
 const hs=line?d:cs.map(q=>q.h),ls=line?d:cs.map(q=>q.l);[["High",Math.max(...hs),-10,hs],["Low",Math.min(...ls),19,ls]].forEach(([n,v,dy,a])=>{const x=X(a.indexOf(v));h+=`<circle cx="${x}" cy="${Y(v)}" r="3.5" fill="var(--ink)"/>`+txt(x,Y(v)+dy,`${n} ${v.toFixed(2)}`,12,`font-weight="700" stroke="var(--card)" stroke-width="4" paint-order="stroke" text-anchor="${x<70?"start":x>W-R-70?"end":"middle"}"`)});
 if(chartOn.st){st.forEach((q,k)=>{const a=st[k-1];if(q&&a&&a.dir===q.dir)h+=`<line x1="${X(k-1)}" y1="${Y(a.v)}" x2="${X(k)}" y2="${Y(q.v)}" stroke="${q.dir>0?"#3f8f3a":"#9b2c22"}" stroke-width="2.4"/>`})}
 let top=PB+8;
 const pane=(title,lo,hi,levels,draw)=>{const f=v=>top+20+(hi-v)/(hi-lo||1)*(PH-26);h+=`<line x1="${L}" x2="${W-R}" y1="${top}" y2="${top}" stroke="var(--mute)"/>`+txt(L,top+14,title,12,'font-weight="700"');
  levels.forEach(v=>h+=`<line x1="${L}" x2="${W-R}" y1="${f(v)}" y2="${f(v)}" stroke="var(--line)" stroke-dasharray="4 4"/>`+txt(W-R+10,f(v)+4,+v.toFixed(2),11));draw(f);top+=PH};
 if(chartOn.rsi)pane("RSI (14)",0,100,[30,70],f=>h+=path(rs,f,"#c084fc"));
 if(chartOn.macd){const m=Math.max(1e-9,...mc.flatMap(q=>q?[Math.abs(q.m),Math.abs(q.s),Math.abs(q.h)]:[]));pane("MACD (12, 26, 9): blue MACD, orange signal",-m,m,[0],f=>{mc.forEach((q,k)=>{if(q)h+=`<rect x="${X(k)-Math.max(1,(W-L-R)/N*.3)}" y="${Math.min(f(q.h),f(0))}" width="${Math.max(2,(W-L-R)/N*.6)}" height="${Math.abs(f(q.h)-f(0))}" fill="${q.h>=0?(k&&mc[k-1]&&q.h<mc[k-1].h?"#b8e0d2":"#4f9e8a"):(k&&mc[k-1]&&q.h>mc[k-1].h?"#f2c4c4":"#d9595c")}"/>`});h+=path(mc.map(q=>q&&q.m),f,FAST)+path(mc.map(q=>q&&q.s),f,SLOW)})}
 const tag=(y,v,col)=>`<rect x="${W-R+4}" y="${y-11}" width="${R-6}" height="22" rx="4" fill="${col}"/>`+txt(W-R+4+(R-6)/2,y+4,v,12,'text-anchor="middle" font-weight="700"',"#fff");
 if(chartOn.st&&st[N-1])h+=tag(Y(st[N-1].v),st[N-1].v.toFixed(2),st[N-1].dir>0?"#2f6b2c":"#8a2a20");
 h+=`<line x1="${L}" x2="${W-R}" y1="${Y(d[N-1])}" y2="${Y(d[N-1])}" stroke="${main}" stroke-dasharray="2 4"/>`+tag(Y(d[N-1]),d[N-1].toFixed(2),main);
 h+=`<g class="cur" visibility="hidden"><line class="vx" y1="${T}" y2="${H-B}" stroke="var(--mute)" stroke-dasharray="4 4"/><line class="hz" x1="${L}" x2="${W-R}" stroke="var(--mute)" stroke-dasharray="4 4"/><circle r="5" fill="${main}" stroke="var(--card)" stroke-width="2"/><g class="tg"></g><g class="dt"></g></g>`;
 svg.setAttribute("viewBox",`0 0 ${W} ${H}`);svg.style.cssText=`width:${W}px;height:${H}px;max-width:none`;svg.innerHTML=h;svg.toggleAttribute("hidden",false);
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
function run(p,f,s,c){
 const avg=(i,n)=>p.slice(i-n+1,i+1).reduce((a,b)=>a+b)/n,A=[],B=[],marks=[];let pos=0;
 for(let i=s;i<p.length-1;i++){const want=avg(i-1,f)>avg(i-1,s)?1:0,cost=want!==pos?c:0;if(want!==pos)marks.push({buy:!!want,day:i+1,price:p[i]});pos=want;const m=p[i+1]/p[i]-1;A.push((1+pos*m)*(1-cost)-1);B.push(i===s?(1+m)*(1-c)-1:m)}
 return{A,B,marks,now:avg(p.length-1,f)>avg(p.length-1,s)}}
function dates(raw,n){try{const o=JSON.parse($("pxd").value);if(o.px.trim()===raw&&o.d.length===n&&o.d.every(x=>/^[\w\/. -]+$/.test(x)))return o.d}catch(e){}return null}
const dayName=(D,day)=>D?D[day-1]:"Day "+day;
function test(){
 try{const o=JSON.parse($("pxd").value);if(o.sample&&o.px.trim()===$("px").value.trim())$("px").value=$("pxd").value=""}catch(e){}
 const raw=$("px").value.trim(),p=raw?raw.split(/[\s,;]+/).map(Number):[];let f=num("f"),s=num("s"),note="";const c=(Math.max(0,num("c"))+Math.max(0,num("slip")))/100;
 if(!Number.isInteger(f)||!Number.isInteger(s)||f<2||s<=f||p.length<s+20){f=20;s=50;note=" Showing 20 fast and 50 slow days until your settings are valid (slow must be more than fast, with at least slow + 20 prices)."}
  $("g").innerHTML=$("t").innerHTML=$("t2").innerHTML=$("gt").textContent=$("gl").textContent="";$("g").toggleAttribute("hidden",true);$("g2").innerHTML=$("sig").textContent=$("g3").innerHTML=$("gd").textContent=$("ddt").textContent="";$("g3").toggleAttribute("hidden",true);const D=dates(raw,p.length);$("g2").toggleAttribute("hidden",true);
 if(p.some(x=>!(x>0)))return $("msg").textContent="Use positive numbers only, without headings or symbols.";
 if(p.length<2)return $("msg").textContent="Paste at least 2 closing prices or upload a CSV to draw a graph.";
 if(p.length<70){priceChart(p,f,s,[],D);return $("msg").textContent=`Price graph drawn from ${p.length} prices. The strategy test, buy and sell points and growth graph need at least 70.`}
 const{A,B,marks,now}=run(p,f,s,c),trades=marks.length;
 const path=r=>r.reduce((a,x)=>(a.push(a.at(-1)*(1+x)),a),[1]),a=path(A),b=path(B),lo=Math.min(...a,...b),hi=Math.max(...a,...b);
 bigChart($("g"),{title:"Growth of 1 unit: strategy against buy and hold",xl:D?"Date":"Trading days tested (0 = start)",lab:D&&(k=>D[s+k]),yl:"Value of 1 unit invested",x0:0,n:a.length,ref:1,series:[{name:"Strategy",col:"--a",data:a,start:0},{name:"Buy and hold",col:"--b",data:b,start:0}],out:$("gl")});
 const h=A.length>>1,tot=r=>stats(r)[0].toFixed(2);
 $("t2").innerHTML="<tr><th>Total return %<th>Strategy<th>Buy and hold"+[["Earlier half",0,h],["Later half",h,A.length]].map(([n,a,b])=>`<tr><td>${n}<td>${tot(A.slice(a,b))}<td>${tot(B.slice(a,b))}`).join("");
 const fall=q=>{let pk=1;return q.map(v=>(v/(pk=Math.max(pk,v))-1)*100)},da=fall(a),db=fall(b);
 bigChart($("g3"),{title:"Drawdown from the earlier peak (%)",xl:D?"Date":"Trading days tested",yl:"% below peak",x0:0,n:a.length,ref:0,noext:1,lab:D&&(k=>D[s+k]),series:[{name:"Strategy",col:"--a",data:da,start:0},{name:"Buy and hold",col:"--b",data:db,start:0}],out:$("gd")});
 const longest=q=>{let n=0,m=0;q.forEach(v=>{n=v<-1e-9?n+1:0;m=Math.max(m,n)});return m};
 $("ddt").textContent=`Longest stretch below a peak: strategy ${longest(da)} trading days, buy and hold ${longest(db)}.`;
 priceChart(p,f,s,marks,D);const buys=marks.filter(m=>m.buy).length;
 $("sig").textContent=`▲ B = buy (${buys} times). ▼ S = sell (${marks.length-buys} times). Latest signal: ${now?"hold the asset":"stay in cash"}. These show what the rule did on these prices, not advice to trade.`;
 const x=stats(A),y=stats(B);
 $("t").innerHTML="<tr><th>Measure<th>Strategy<th>Buy and hold"+["Total return %","Yearly return %","Volatility %","Sharpe (zero cash rate)","Worst fall %"].map((n,i)=>`<tr><td>${n}<td>${x[i].toFixed(2)}<td>${y[i].toFixed(2)}`).join("");
 $("msg").textContent=`Your prices: ${A.length} days tested, ${trades} trades. Trades happen one day after the signal. Using ${f} fast days, ${s} slow days and ${+(c*100).toFixed(4)}% cost including slippage.`+note}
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
 if(need.some(i=>$(i).value==="")||!["pr","m5","m2","ipe","cap","risk","stop"].every(i=>num(i)>0)||num("rsi")<0||num("rsi")>100||num("de")<0||num("stop")>=100)return $("verdict").textContent="Fill in every value with a sensible number to see the result. The exit fall must be below 100%.";
 const checks=[[num("pr")>num("m2"),"Price is above the 200-day average","Price is at or below the 200-day average"],[num("m5")>num("m2"),"50-day average is above the 200-day","50-day average is not above the 200-day"],[num("rsi")<70,"RSI is below 70","RSI is 70 or more, so the rise may be stretched"],[num("pe")>0&&num("pe")<=num("ipe"),"P/E is no higher than the industry","P/E is above the industry, or there are no earnings"],[num("gr")>=8,"Revenue growth is at least 8%","Revenue growth is under 8%"],[num("de")<=1,"Debt is no more than equity","Debt is larger than equity"]];
 const n=checks.filter(c=>c[0]).length,own=$("own").value==="Yes",up=num("pr")>num("m2");
 const call=n>=5&&up?(own?"Hold":"Consider buying a starter position"):n>=3?(own?"Hold and review":"Wait and watch"):(own?"Consider reducing":"Stay out");
 const size=Math.min(num("cap"),num("cap")*num("risk")/num("stop"));
 const out=$("verdict");out.innerHTML=`<h2 style="margin-top:16px"></h2><ul>${checks.map(c=>`<li>${c[0]?"Pass: "+c[1]:"Caution: "+c[2]}`).join("")}</ul><p>With your loss limit, the largest position is ${size.toFixed(0)}, about ${Math.floor(size/num("pr"))} shares, with an exit near ${(num("pr")*(1-num("stop")/100)).toFixed(2)}. A price gap can make the loss larger.</p><p>These are simple fixed rules, not a forecast or advice. Check news and results before acting.</p>`;
 const vh=out.querySelector("h2");vh.className="glitch";vh.textContent=vh.dataset.text=`${$("nm").value||"This company"}: ${call} (${n} of 6 checks pass)`}
document.querySelectorAll("h1,h2,h3,.brand").forEach(h=>{h.classList.add("glitch");h.dataset.text=h.textContent});
document.addEventListener("input",()=>{test();option();kelly();move()});
move();
test();option();kelly();
let chartTimer;addEventListener("resize",()=>{clearTimeout(chartTimer);chartTimer=setTimeout(test,150)});addEventListener("hashchange",()=>{if(location.hash==="#backtest")test()});
function route(){const views=["home","guide","next-move","backtest","options","position-size","report","calculator","ide","output","sheet","research","projects","experiment"],h=views.includes(location.hash.slice(1))?location.hash.slice(1):"home";
 views.forEach(v=>$(v).hidden=v!==h);document.querySelectorAll("nav a").forEach(a=>a.hash==="#"+h?a.setAttribute("aria-current","page"):a.removeAttribute("aria-current"));scrollTo(0,0)}
addEventListener("hashchange",route);route();
const openIsland=o=>{$("island").classList.toggle("open",o);$("ib").setAttribute("aria-expanded",o)};
const label=()=>{const a=document.querySelector("nav a[aria-current]");$("il").textContent=a?a.textContent:"Home";openIsland(false)};
addEventListener("hashchange",label);label();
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
 if($("t").rows.length){const sec="Backtest result";add(sec,"Price source",$("msg").textContent);table(sec,$("t"))}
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
 const c=document.createElement("canvas"),x=c.getContext("2d"),lines=["QUANTIZE report",new Date().toDateString(),""];c.width=1190;c.height=1684;x.font="22px sans-serif";
 rows.forEach(r=>{let t="";r.join(" | ").split(/\s+/).forEach(w=>{if(t&&x.measureText(t+" "+w).width>1000){lines.push(t);t=w}else t=t?t+" "+w:w});lines.push(t)});
 lines.push("","For learning and research. Not investment advice.");
 const obj=["<</Type/Catalog/Pages 2 0 R>>",""],kids=[];
 for(let n=0;n<lines.length;n+=45){x.fillStyle="#fff";x.fillRect(0,0,1190,1684);x.fillStyle="#000";x.font="22px sans-serif";lines.slice(n,n+45).forEach((t,i)=>x.fillText(t,90,110+i*34));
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
 const v=Function(...Object.keys(env),`"use strict";return(${s.replace(/((?:\d+(?:\.\d*)?|\.\d+)(?:e[+-]?\d+)?)%/g,"($1/100)").replace(/\)%/g,")/100").replace(/(?<=(?:^|[(\[,+\-])\s*)-/g,"(0-1)*").replace(/\^/g,"**")})`)(...Object.values(env)),fix=n=>{if(typeof n!=="number"||!Number.isFinite(n))throw 0;return +n.toPrecision(12)};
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
const T=[$("rc").value,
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
  for(let i=from;i<to;i++){hist.push(p[i]);let w=signal(hist,i,n);if(!Number.isFinite(w))throw new Error("signal must return a number");w=Math.max(-1,Math.min(1,w));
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
document.querySelector('[data-p="csv"]').onchange=async e=>{const file=e.target.files[0];if(!file)return;
 const rows=(await file.text()).trim().split(/\r?\n/).map(l=>(l.match(/("[^"]*"|[^,;\t]+)/g)||[]).map(c=>c.replace(/["\s]/g,"")));
 let col=rows[0].findIndex(c=>/^(adj)?close/i.test(c));if(col<0)col=rows.at(-1).length-1;
 const v=rows.map(r=>Number((r[col]||"").replace(/,/g,""))).filter(x=>x>0);$("rdata").value=v.join(" ");$("rdata").dispatchEvent(new Event("input",{bubbles:true}));
 $("rmsg").textContent=v.length>60?"Imported "+v.length+" prices.":"Need more than 60 prices in the file."};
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
  btn("Replace with current work",()=>{a[i]={name:pr.name,date:new Date().toLocaleDateString(),data:snapshot()};if(keep(a)){showProjects();return note("Saved your current work to "+pr.name+".")}note("Could not save. Browser storage may be full or blocked.")},true);
  btn("Remove",()=>{a.splice(i,1);keep(a);showProjects();note("Removed "+pr.name+".")},true);box.append(d)});fillCompare()}
const pick=k=>document.querySelector(`[data-p="${k}"]`);
function fillCompare(){const a=list_();["ca","cb"].forEach((k,j)=>{const e=pick(k),old=e.value;e.innerHTML="";e.add(new Option("Current work","now"));a.forEach((p,i)=>e.add(new Option(p.name,i)));e.value=[...e.options].some(o=>o.value===old)?old:j&&a.length?"0":"now"});compare()}
function result(v){const d=JSON.parse(v==="now"?serialize():list_()[v].data).f;let raw=(d.px||"").trim();try{const o=JSON.parse(d.pxd);if(o.sample&&o.px.trim()===raw)raw=""}catch(e){}const p=raw.split(/[\s,;]+/).map(Number),f=+d.f,s=+d.s,c=(Math.max(0,+d.c)+Math.max(0,+d.slip||0))/100;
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
pick("bim").onchange=async e=>{const say=m=>$("bmsg").textContent=m,file=e.target.files[0];if(!file)return;
 try{const b=JSON.parse(await file.text());if(b.app!=="quantize"||!Array.isArray(b.projects))throw 0;
  const a=list_(),have=new Set(a.map(p=>p.name+p.data)),seen=new Set(a.map(p=>pack(JSON.parse(p.data))));let n=0;
  const add=(p,dup)=>{const d=JSON.parse(p.data);if(!d.f||!d.drafts||dup(d))return;a.push({name:String(p.name),date:String(p.date),data:p.data});have.add(p.name+p.data);seen.add(pack(d));n++};
  b.projects.forEach(p=>add(p,()=>have.has(p.name+p.data)));
  add({name:"Work from backup "+file.name,date:new Date().toLocaleDateString(),data:b.work},d=>pack(d)===blankWork||seen.has(pack(d)));
  if(!keep(a))return say("Could not import. Browser storage is full or blocked.");showProjects();say("Added "+n+(n===1?" project.":" projects."))}
 catch(x){say("That file is not a QUANTIZE backup.")}e.target.value=""};
$("padd").onclick=()=>{const name=pname.value.trim();if(!name)return note("Enter a project name first.");
 const a=list_();a.push({name,date:new Date().toLocaleDateString(),data:snapshot()});if(keep(a))return startNew(name);note("Could not save. Browser storage may be full or blocked.")};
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
async function loadCsv(file,say){
 const text=(await file.text()).trim(),head=text.split(/\r?\n/)[0],sep=head.includes("\t")?"\t":head.includes(";")?";":",";
 const rows=text.split(/\r?\n/).map(l=>l.split(new RegExp(sep+'(?=(?:[^"]*"[^"]*")*[^"]*$)')).map(x=>x.replace(/"/g,"").trim()));
 const DATE=/^(\d{4}[-\/.]\d{1,2}[-\/.]\d{1,2}|\d{1,2}[-\/. ](\d{1,2}|[A-Za-z]{3,9})[-\/. ]\d{2,4})/;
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
 $("pxd").value=JSON.stringify(m);$("px").value=px;
 [["f",20],["s",50],["c",0.1]].forEach(([i,v])=>{if($(i).value==="")$(i).value=v});
 $("px").dispatchEvent(new Event("input",{bubbles:true}));return{p:list.map(x=>x.p),last:list.at(-1).d}}
document.querySelector('[data-p="btcsv"]').onchange=async e=>{const file=e.target.files[0];if(!file)return;await loadCsv(file,t=>$("msg").textContent=t);e.target.value=""};
document.querySelector('[data-p="nmcsv"]').onchange=async e=>{const file=e.target.files[0];if(!file)return;const say=t=>$("nmmsg").textContent=t;say("");
 const data=await loadCsv(file,say);e.target.value="";if(!data)return;
 const p=data.p,avg=n=>p.length<n?"":(p.slice(-n).reduce((a,b)=>a+b)/n).toFixed(2),r=indicators(p).rsi.at(-1);
 $("pr").value=p.at(-1).toFixed(2);$("m5").value=avg(50);$("m2").value=avg(200);$("rsi").value=r==null?"":r.toFixed(1);
 $("pr").dispatchEvent(new Event("input",{bubbles:true}));
 say("Filled from "+p.length+" rows, up to "+data.last+". These prices are on the Backtest page too."+(p.length<200?" The 200-day average needs at least 200 rows"+(p.length<50?", and the 50-day needs 50":"")+".":""))};
</script></body></html>
