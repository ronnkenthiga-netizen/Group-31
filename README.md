<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Group 31 · AI Student Club</title>
<link href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:wght@500;700;800&family=DM+Sans:wght@400;500;700&display=swap" rel="stylesheet">
<style>
:root{
  --bg:#000000; --surface:#0c0f10; --ink:#f2f2f2; --muted:#a8adb3;
  --line:#2a2e33; --accent:#4fd8c8; --accent-ink:#04110f; --warm:#ff9d75;
  color-scheme:dark; box-sizing:border-box;
  padding-top:env(safe-area-inset-top,0px); padding-bottom:env(safe-area-inset-bottom,0px);
}
:root[data-theme="light"]{
  --bg:#f3f6f6; --surface:#ffffff; --ink:#14201f; --muted:#50605f;
  --line:#d3dddc; --accent:#0e9f8e; --accent-ink:#ffffff; --warm:#e5683a;
  color-scheme:light;
}
*{box-sizing:border-box}
html{scroll-behavior:smooth;scroll-padding-top:env(safe-area-inset-top,0px)}
body{margin:0;background:var(--bg);color:var(--ink);font:400 1.05rem/1.6 "DM Sans",system-ui,sans-serif}
h1,h2,h3{font-family:"Bricolage Grotesque","DM Sans",sans-serif;line-height:1.05;margin:0}
a{color:inherit}
:focus-visible{outline:3px solid var(--warm);outline-offset:3px}
.wrap{max-width:1080px;margin:0 auto;padding:0 1.5rem}
#galaxy{position:fixed;inset:0;width:100%;height:100%;z-index:-1;pointer-events:none}
header{display:flex;justify-content:space-between;align-items:center;padding:1.25rem 0}
.logo{font:800 1.2rem "Bricolage Grotesque",sans-serif;text-decoration:none}
nav{display:flex;align-items:center}
nav a{margin-left:1.25rem;text-decoration:none;color:var(--muted);font-weight:500}
nav a:hover{color:var(--ink)}
.tog{margin-left:1.25rem;background:var(--surface);color:var(--ink);border:1px solid var(--line);border-radius:50%;width:2.4rem;height:2.4rem;cursor:pointer;font-size:1.1rem}
#video{padding:.5rem 0 3rem}
.v-stage{position:relative;aspect-ratio:16/9;overflow:hidden;border-radius:22px;background:transparent;color:#f2f2f2;
  container-type:inline-size;font-family:"Bricolage Grotesque","DM Sans",sans-serif}
.v-scene{position:absolute;inset:0;display:flex;flex-direction:column;justify-content:center;padding:0 7cqw;opacity:0;visibility:hidden;transition:opacity .5s}
.v-scene.on{opacity:1;visibility:visible}
.v-big{font-size:12cqw;line-height:.95;font-weight:800;letter-spacing:-.03em}
.v-title{font-size:5.6cqw;margin-bottom:3cqw;font-weight:800;letter-spacing:-.02em;line-height:1.05}
.v-sub{font:400 3cqw "DM Sans",sans-serif;color:#b3b8bd;margin-top:2cqw}
.v-net{position:absolute;right:3cqw;top:50%;transform:translateY(-50%);width:42cqw;height:42cqw}
.v-net line{stroke:#2c5753;stroke-width:1.2;stroke-dasharray:200;stroke-dashoffset:200}
.on .v-net line{animation:vdraw 1.6s ease forwards}
.v-net circle{fill:#4fd8c8;transform-box:fill-box;transform-origin:center;transform:scale(0)}
.on .v-net circle{animation:vpop .5s ease forwards}
.on .v-net circle:nth-of-type(3n){fill:#ff9d75}
.v-in{opacity:0;transform:translateY(3cqw)}
.on .v-in{animation:vrise .7s var(--d,.2s) ease forwards}
.v-row{display:flex;align-items:center;gap:2.2cqw;margin-bottom:2.2cqw;opacity:0;transform:translateX(-6cqw);font-size:3.6cqw;font-weight:700}
.on .v-row{animation:vslide .6s var(--d,.3s) ease forwards}
.v-row small{display:block;font:400 2.2cqw "DM Sans",sans-serif;color:#b3b8bd}
.v-ico{flex:none;width:7cqw;height:7cqw;border-radius:50%;display:grid;place-items:center;background:#4fd8c8;color:#04110f;font-size:2.8cqw;font-weight:800}
.v-row:nth-child(even) .v-ico{background:#ff9d75}
.v-cta{display:inline-block;align-self:flex-start;margin-top:3cqw;background:#4fd8c8;color:#04110f;font-weight:800;font-size:3cqw;padding:1.6cqw 4cqw;border-radius:99cqw;text-decoration:none}
.on .v-cta{animation:vbeat 1s 1.6s 3 ease}
@keyframes vdraw{to{stroke-dashoffset:0}}
@keyframes vpop{to{transform:scale(1)}}
@keyframes vrise{to{opacity:1;transform:none}}
@keyframes vslide{to{opacity:1;transform:none}}
@keyframes vbeat{50%{transform:scale(1.08)}}
.btn{display:inline-block;background:var(--accent);color:var(--accent-ink);padding:.9rem 1.6rem;border-radius:999px;font:700 1rem "DM Sans",sans-serif;text-decoration:none;border:0;cursor:pointer}
.hero{display:grid;grid-template-columns:1.1fr .9fr;gap:2rem;align-items:center;padding:2rem 0 4.5rem}
.hero h1{font-size:clamp(2.6rem,7vw,5rem);font-weight:800;letter-spacing:-.03em}
.hero p{max-width:34ch;color:var(--muted);font-size:1.2rem;margin:1.25rem 0 2rem}
.btn.ghost{background:transparent;color:var(--ink);border:2px solid var(--line);margin-left:.5rem}
.hero .count{font-weight:700;color:var(--accent);margin:1.4rem 0 0;font-size:1rem}
.net{width:100%;aspect-ratio:1;background:var(--surface);border:1px solid var(--line);border-radius:28px;touch-action:none}
.net-cap{font-size:.85rem;color:var(--muted);margin-top:.5rem;text-align:center}
section{padding:4rem 0;border-top:1px solid var(--line)}
#video{border-top:0}
section h2{font-size:clamp(1.9rem,4vw,2.8rem);letter-spacing:-.02em;margin-bottom:1.5rem}
.lead{max-width:62ch;color:var(--muted)}
.proj{display:grid;grid-template-columns:200px 1fr;gap:1.5rem;padding:1.5rem 0;border-bottom:1px solid var(--line)}
.proj:last-child{border-bottom:0}
.tag{font-weight:700;color:var(--warm)}
.proj h3{font-size:1.5rem;margin-bottom:.4rem}
.proj p{margin:0;color:var(--muted);max-width:60ch}
.pt{all:unset;cursor:pointer;font:inherit;color:inherit}
.pt:hover{color:var(--accent)}
.pt::after{content:" +";color:var(--warm)}
.pt[aria-expanded="true"]::after{content:" \2212"}
.pt:focus-visible{outline:3px solid var(--warm);outline-offset:3px}
.more{margin-top:.9rem}
.vote{background:var(--surface);color:var(--ink);border:1.5px solid var(--line);border-radius:99px;padding:.5rem 1.1rem;font:inherit;font-weight:700;cursor:pointer;margin-top:.6rem}
.vote.on{background:var(--accent);color:var(--accent-ink);border-color:var(--accent)}
.steps{list-style:none;margin:0;padding:0;border-left:2px solid var(--line)}
.steps li{position:relative;padding:0 0 1.75rem 1.75rem}
.steps li::before{content:"";position:absolute;left:-7px;top:.45rem;width:12px;height:12px;border-radius:50%;background:var(--accent)}
.steps b{display:block;font-family:"Bricolage Grotesque",sans-serif;font-size:1.2rem}
.steps span{color:var(--muted)}
.team{display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:1rem}
.person{background:var(--surface);border:1px solid var(--line);border-radius:18px;padding:1.1rem;text-align:left;font:inherit;color:inherit;cursor:pointer;width:100%}
.person:hover{border-color:var(--accent)}
.avatar{width:52px;height:52px;border-radius:50%;display:grid;place-items:center;font:800 1.1rem "Bricolage Grotesque",sans-serif;background:var(--accent);color:var(--accent-ink);margin-bottom:.7rem}
.person:nth-child(even) .avatar{background:var(--warm);color:#04110f}
.person b{display:block}.person span{color:var(--muted);font-size:.95rem}
.bio{display:block;margin-top:.7rem;color:var(--muted);font-size:.92rem;font-style:normal}
.bio[hidden]{display:none}
form{display:grid;gap:.9rem;max-width:480px}
label{font-weight:700;font-size:.95rem}
input,select{width:100%;margin-top:.3rem;padding:.8rem 1rem;border-radius:12px;border:1.5px solid var(--line);background:var(--surface);color:var(--ink);font:inherit}
.hint{min-height:1.4rem;color:var(--muted);font-size:.95rem}
.msg{min-height:1.5rem;font-weight:700;color:var(--accent)}
footer{padding:2.5rem 0;color:var(--muted);border-top:1px solid var(--line);font-size:.95rem}
#prog{position:fixed;top:0;left:0;right:0;height:3px;z-index:10;transform:scaleX(0);transform-origin:left;background:linear-gradient(90deg,var(--accent),var(--warm));pointer-events:none}
#glow{position:fixed;top:0;left:0;width:500px;height:500px;border-radius:50%;z-index:-1;pointer-events:none;background:radial-gradient(circle,color-mix(in srgb,var(--accent) 14%,transparent),transparent 65%);will-change:transform;transform:translate(-999px,-999px)}
@media (hover:none){#glow{display:none}}
header{position:sticky;top:env(safe-area-inset-top,0px);z-index:5;margin:0 -1.5rem;padding:1.1rem 1.5rem;-webkit-backdrop-filter:blur(12px);backdrop-filter:blur(12px);background:color-mix(in srgb,var(--bg) 55%,transparent)}
nav a.act{color:var(--ink);box-shadow:0 2px 0 var(--accent)}
.btn{transition:translate .2s ease,scale .15s ease,background .2s}
.btn:hover{scale:1.04}
.btn:active{scale:.96}
.person{transform:perspective(700px) rotateX(var(--rx,0deg)) rotateY(var(--ry,0deg));transition:transform .2s ease,border-color .2s}
input:focus,select:focus{outline:none;border-color:var(--accent);box-shadow:0 0 0 3px color-mix(in srgb,var(--accent) 25%,transparent)}
.rv{opacity:0;translate:0 26px;transition:opacity .7s ease,translate .7s ease,transform .2s ease,border-color .2s}
.rv.in{opacity:1;translate:0 0}
.art,.scene-art{fill:none;stroke:var(--accent);stroke-width:2;stroke-linecap:round;stroke-linejoin:round;display:block;height:auto}
.art{width:100%;max-width:170px;margin-top:1rem}
.scene-art{width:100%;max-width:600px;margin:.5rem 0 2.2rem}
.art .s,.scene-art .s{fill:var(--surface)}
.art .f,.scene-art .f{fill:var(--warm);stroke:none}
.avatar{position:relative;overflow:hidden}
.photo{position:absolute;inset:0;width:100%;height:100%;object-fit:cover}
.group{display:block;width:100%;aspect-ratio:16/7;object-fit:cover;border-radius:22px;margin-bottom:1.5rem;border:1px solid var(--line)}
.meadow{position:relative;margin:1.5rem 0 2.2rem;border-radius:22px;overflow:hidden;border:1px solid var(--line);aspect-ratio:3/2;max-width:720px}
.meadow svg,.meadow img{position:absolute;inset:0;width:100%;height:100%;display:block}
.meadow img{object-fit:cover}
.gallery{display:grid;grid-template-columns:repeat(auto-fit,minmax(240px,1fr));gap:1rem}
.shot{margin:0;overflow:hidden;border-radius:18px;border:1px solid var(--line);background:var(--surface)}
.pic{position:relative;aspect-ratio:3/2;overflow:hidden}
.pic svg,.pic img{position:absolute;inset:0;width:100%;height:100%;display:block}
.pic img{object-fit:cover}
.pic svg{transition:transform .6s ease}
.shot:hover .pic svg{transform:scale(1.06)}
.shot figcaption{padding:.8rem 1rem;color:var(--muted);font-size:.95rem}
@media (max-width:760px){
  .hero{grid-template-columns:1fr;padding-top:1rem}
  .proj{grid-template-columns:1fr;gap:.3rem}
  nav a{margin-left:.8rem;font-size:.92rem}
  nav a.opt{display:none}
}
@media (prefers-reduced-motion:reduce){
  html{scroll-behavior:auto}.v-scene{transition:none}
  .v-in,.v-row,.v-net line,.v-net circle{animation-duration:.01s!important;animation-delay:0s!important}
}
</style>
</head>
<body>

<canvas id="galaxy" aria-hidden="true"></canvas>
<div id="glow" aria-hidden="true"></div>
<div id="prog" aria-hidden="true"></div>

<div class="wrap">

  <header>
    <a class="logo" href="#top">Group 31</a>
    <nav aria-label="Main">
      <a href="#projects">Projects</a><a class="opt" href="#meetings">Meetings</a><a class="opt" href="#team">Team</a><a href="#join">Join</a>
      <button class="tog" id="tog" type="button" aria-label="Switch between dark and light theme">◐</button>
    </nav>
  </header>

  <main id="top">

    <section id="video" aria-label="Introduction video">
      <div class="v-stage" role="img" aria-label="Animated introduction to Group 31 of the AI Student Club">
        <div class="v-scene on">
          <svg class="v-net" id="vnet" viewBox="0 0 100 100" aria-hidden="true"></svg>
          <div class="v-big v-in">Group 31</div>
          <div class="v-sub v-in" style="--d:.9s">AI Student Club</div>
        </div>
        <div class="v-scene">
          <div class="v-title v-in">What we are building</div>
          <div class="v-row" style="--d:.3s"><span class="v-ico">1</span><div>Campus Q&amp;A bot<small>Answers timetable and exam questions</small></div></div>
          <div class="v-row" style="--d:1.1s"><span class="v-ico">2</span><div>Crop disease scanner<small>Spots maize leaf disease from a photo</small></div></div>
          <div class="v-row" style="--d:1.9s"><span class="v-ico">3</span><div>Swahili sentiment model<small>Reads the mood of Swahili and Sheng text</small></div></div>
        </div>
        <div class="v-scene">
          <div class="v-title v-in">Every Thursday, 5:00 pm</div>
          <div class="v-row" style="--d:.3s"><span class="v-ico">1</span><div>Check-in<small>10 min. Share what you tried</small></div></div>
          <div class="v-row" style="--d:1.1s"><span class="v-ico">2</span><div>Mini lesson<small>20 min. One concept explained</small></div></div>
          <div class="v-row" style="--d:1.9s"><span class="v-ico">3</span><div>Build time<small>60 min. Work in pairs</small></div></div>
          <div class="v-row" style="--d:2.7s"><span class="v-ico">4</span><div>Demo<small>10 min. Show it, even if broken</small></div></div>
        </div>
        <div class="v-scene">
          <div class="v-title v-in">Meet the team</div>
          <div class="v-row" style="--d:.3s"><span class="v-ico">TR</span><div>Thiga Ronnken<small>Group lead</small></div></div>
          <div class="v-row" style="--d:1s"><span class="v-ico">HG</span><div>Hillary Gathaiya<small>Machine learning</small></div></div>
          <div class="v-row" style="--d:1.7s"><span class="v-ico">AW</span><div>Alphonsos Weru<small>Web and APIs</small></div></div>
        </div>
        <div class="v-scene">
          <div class="v-big v-in" style="font-size:8.5cqw">Beginners welcome.</div>
          <div class="v-sub v-in" style="--d:.9s">Bring a laptop and a question.</div>
          <a class="v-cta" href="#join">Join Group 31</a>
        </div>
      </div>
    </section>

    <div class="hero">
      <div>
        <h1>We build AI. Together, on Thursdays.</h1>
        <p>Group 31 is a project team inside the AI Student Club. Beginners welcome. Bring a laptop and a question.</p>
        <a class="btn" href="#join">Join Group 31</a><a class="btn ghost" href="#projects">See our projects</a>
        <p class="count" id="count"></p>
      </div>
      <div>
        <canvas id="net" class="net" role="img" aria-label="A small neural network. Move your pointer over it and the connections light up."></canvas>
        <p class="net-cap">Move over the network to send a signal through it.</p>
      </div>
    </div>

    <section id="projects">
      <h2>What we’re building this term</h2>
      <div class="proj"><div><div class="tag">In progress</div><svg class="art" viewBox="0 0 160 110" role="img" aria-label="A friendly robot and chat bubbles"><rect x="14" y="40" width="46" height="40" rx="10" class="s"/><circle cx="29" cy="58" r="4" class="f"/><circle cx="45" cy="58" r="4" class="f"/><path d="M30 70h14M37 40V30"/><circle cx="37" cy="26" r="4" class="f"/><rect x="70" y="14" width="76" height="38" rx="9" class="s"/><path d="M82 52l-6 10 16-10"/><circle cx="90" cy="33" r="3" class="f"/><circle cx="108" cy="33" r="3" class="f"/><circle cx="126" cy="33" r="3" class="f"/><rect x="84" y="68" width="62" height="30" rx="9" class="s"/><path d="M94 79h30M94 88h20"/></svg></div><div><h3><button class="pt" type="button" aria-expanded="false">Campus Q&amp;A bot</button></h3><p>A chatbot that answers questions about timetables, clubs and exam rules using the university’s public pages.</p><div class="more" hidden><p>Built with: Python, a small language model, and web scraping. Good first project if you are new.</p><button class="vote" type="button">I’m interested · <b>0</b></button></div></div></div>
      <div class="proj"><div><div class="tag">In progress</div><svg class="art" viewBox="0 0 160 110" role="img" aria-label="A phone scanning a leaf"><rect x="48" y="6" width="64" height="98" rx="10" class="s"/><path d="M72 13h16"/><path d="M80 88C58 82 54 56 80 32c26 24 22 50 0 56z" class="s"/><path d="M80 88V46"/><circle cx="72" cy="62" r="3" class="f"/><circle cx="88" cy="55" r="2.5" class="f"/><path d="M54 68h52" stroke-dasharray="4 4" style="stroke:var(--warm)"/><path d="M56 26v-6h6M104 26v-6h-6M56 92v6h6M104 92v6h-6"/></svg></div><div><h3><button class="pt" type="button" aria-expanded="false">Crop disease scanner</button></h3><p>An image classifier that spots common maize leaf diseases from a phone photo.</p><div class="more" hidden><p>Built with: Python, image datasets, and a simple neural network. We need people to collect leaf photos too.</p><button class="vote" type="button">I’m interested · <b>0</b></button></div></div></div>
      <div class="proj"><div><div class="tag">Starting soon</div><svg class="art" viewBox="0 0 160 110" role="img" aria-label="A Swahili greeting and three faces showing moods"><rect x="10" y="10" width="140" height="38" rx="10" class="s"/><path d="M30 48l-4 10 14-10"/><text x="22" y="34" style="fill:var(--ink);stroke:none;font:700 15px sans-serif">Habari yako!</text><circle cx="36" cy="84" r="14" class="s"/><circle cx="31" cy="80" r="1.8" class="f"/><circle cx="41" cy="80" r="1.8" class="f"/><path d="M29 87q7 7 14 0"/><circle cx="80" cy="84" r="14" class="s"/><circle cx="75" cy="80" r="1.8" class="f"/><circle cx="85" cy="80" r="1.8" class="f"/><path d="M73 90h14"/><circle cx="124" cy="84" r="14" class="s"/><circle cx="119" cy="80" r="1.8" class="f"/><circle cx="129" cy="80" r="1.8" class="f"/><path d="M117 92q7-7 14 0"/></svg></div><div><h3><button class="pt" type="button" aria-expanded="false">Swahili sentiment model</button></h3><p>Fine-tuning a small language model to read the mood of Swahili and Sheng tweets.</p><div class="more" hidden><p>Built with: Python and language model fine-tuning. Best for members who have trained a model before.</p><button class="vote" type="button">I’m interested · <b>0</b></button></div></div></div>
    </section>

    <section id="meetings">
      <h2>How a meeting works</h2>
      <p class="lead">We meet every Thursday at 5:00 pm in the computer lab. Each session follows the same path.</p>
      <svg class="scene-art" viewBox="0 0 560 220" role="img" aria-label="Three students working on laptops at a table under a network and a light bulb"><path d="M210 24L245 52L280 18L315 50L350 26M245 52L315 50"/><circle cx="210" cy="24" r="5" class="f"/><circle cx="280" cy="18" r="5" class="f"/><circle cx="350" cy="26" r="5" class="f"/><circle cx="245" cy="52" r="5" class="f"/><circle cx="315" cy="50" r="5" class="f"/><circle cx="500" cy="40" r="16" class="s"/><path d="M493 60h14M495 66h10M500 12v-6M524 20l4-4M476 20l-4-4M528 40h6M466 40h-6"/><rect x="60" y="150" width="440" height="14" rx="7" class="s"/><path d="M110 164v40M450 164v40"/><circle cx="162" cy="56" r="14" class="s"/><path d="M134 100a28 28 0 0 1 56 0"/><rect x="130" y="104" width="64" height="44" rx="5" class="s"/><path d="M140 118h30M140 130h20M122 150h80"/><circle cx="292" cy="56" r="14" class="s"/><path d="M264 100a28 28 0 0 1 56 0"/><rect x="260" y="104" width="64" height="44" rx="5" class="s"/><path d="M270 118h30M270 130h20M252 150h80"/><circle cx="422" cy="56" r="14" class="s"/><path d="M394 100a28 28 0 0 1 56 0"/><rect x="390" y="104" width="64" height="44" rx="5" class="s"/><path d="M400 118h30M400 130h20M382 150h80"/></svg>
      <ol class="steps">
        <li><b>Check-in (10 min)</b><span>Share what you tried this week and where you got stuck.</span></li>
        <li><b>Mini lesson (20 min)</b><span>One member explains a concept, such as embeddings or train/test splits.</span></li>
        <li><b>Build time (60 min)</b><span>Work in pairs on a project. Mentors walk around to help.</span></li>
        <li><b>Demo (10 min)</b><span>Show something, even if it’s broken.</span></li>
      </ol>
    </section>

    <section id="gallery">
      <h2>Moments from our sessions</h2>
      <div class="gallery">
        <figure class="shot"><div class="pic"><svg viewBox="0 0 400 260" preserveAspectRatio="xMidYMid slice" role="img" aria-label="Two students coding at monitors in a computer lab"><rect width="400" height="260" fill="#0d2a2e"/><rect x="40" y="30" width="90" height="70" rx="4" fill="#1b5a57"/><path d="M85 30v70M40 65h90" stroke="#0d2a2e" stroke-width="3"/><rect x="290" y="34" width="70" height="50" rx="4" fill="#12403c" stroke="#4fd8c8"/><path d="M302 48l22 14 22-14M302 70l22-8 22 8" stroke="#ff9d75" stroke-width="2" fill="none"/><rect y="205" width="400" height="55" fill="#091a1d"/><rect x="30" y="172" width="150" height="10" fill="#4a3a2e"/><rect x="220" y="172" width="150" height="10" fill="#4a3a2e"/><rect x="60" y="122" width="70" height="46" rx="3" fill="#04110f" stroke="#4fd8c8"/><path d="M68 134h30M68 144h44M68 154h24" stroke="#4fd8c8" stroke-width="2.5" stroke-linecap="round"/><rect x="250" y="122" width="70" height="46" rx="3" fill="#04110f" stroke="#ff9d75"/><path d="M258 134h40M258 144h26M258 154h34" stroke="#ff9d75" stroke-width="2.5" stroke-linecap="round"/><circle cx="95" cy="198" r="13" fill="#d9b08c"/><ellipse cx="95" cy="244" rx="28" ry="26" fill="#4fd8c8"/><circle cx="285" cy="198" r="13" fill="#8d5a3b"/><ellipse cx="285" cy="244" rx="28" ry="26" fill="#ff9d75"/></svg><img src="photos/gallery-1.jpg" alt="Members coding in the computer lab" onerror="this.remove()"></div><figcaption>Build time in the computer lab</figcaption></figure>
        <figure class="shot"><div class="pic"><svg viewBox="0 0 400 260" preserveAspectRatio="xMidYMid slice" role="img" aria-label="A student presenting a chart to an audience"><rect width="400" height="260" fill="#0d2a2e"/><rect x="120" y="28" width="200" height="120" rx="6" fill="#04110f" stroke="#4fd8c8" stroke-width="2"/><rect x="150" y="110" width="24" height="30" fill="#4fd8c8"/><rect x="186" y="90" width="24" height="50" fill="#ff9d75"/><rect x="222" y="70" width="24" height="70" fill="#4fd8c8"/><rect x="258" y="52" width="24" height="88" fill="#ff9d75"/><path d="M140 140H300" stroke="#a8adb3" stroke-width="2"/><rect y="205" width="400" height="55" fill="#091a1d"/><path d="M88 150L118 108" stroke="#ff9d75" stroke-width="7" stroke-linecap="round"/><ellipse cx="70" cy="178" rx="22" ry="34" fill="#ff9d75"/><circle cx="70" cy="124" r="13" fill="#c68f65"/><g fill="#173f3d"><circle cx="60" cy="236" r="16"/><ellipse cx="60" cy="266" rx="30" ry="22"/><circle cx="140" cy="232" r="16"/><ellipse cx="140" cy="262" rx="30" ry="22"/><circle cx="220" cy="236" r="16"/><ellipse cx="220" cy="266" rx="30" ry="22"/><circle cx="300" cy="232" r="16"/><ellipse cx="300" cy="262" rx="30" ry="22"/><circle cx="365" cy="238" r="16"/><ellipse cx="365" cy="268" rx="30" ry="22"/></g></svg><img src="photos/gallery-2.jpg" alt="A member presenting a demo" onerror="this.remove()"></div><figcaption>Demo time: show it, even if it’s broken</figcaption></figure>
        <figure class="shot"><div class="pic"><svg viewBox="0 0 400 260" preserveAspectRatio="xMidYMid slice" role="img" aria-label="Two students brainstorming at a whiteboard covered in sticky notes"><rect width="400" height="260" fill="#0d2a2e"/><rect x="50" y="26" width="300" height="146" rx="6" fill="#e9f2f0"/><rect x="72" y="48" width="38" height="38" fill="#ff9d75"/><rect x="128" y="58" width="38" height="38" fill="#4fd8c8"/><rect x="186" y="46" width="38" height="38" fill="#ffd166"/><rect x="244" y="60" width="38" height="38" fill="#ff9d75"/><rect x="84" y="112" width="38" height="38" fill="#4fd8c8"/><rect x="150" y="116" width="38" height="38" fill="#ff9d75"/><path d="M112 68l14 6M168 76l16-8M226 66l16 8M122 130l26 4" stroke="#14201f" stroke-width="2.5" stroke-linecap="round"/><circle cx="310" cy="58" r="14" fill="#ffe9a8" stroke="#14201f" stroke-width="2"/><path d="M304 76h12" stroke="#14201f" stroke-width="2.5"/><rect y="218" width="400" height="42" fill="#091a1d"/><circle cx="120" cy="196" r="13" fill="#d9b08c"/><ellipse cx="120" cy="246" rx="26" ry="34" fill="#4fd8c8"/><circle cx="280" cy="196" r="13" fill="#8d5a3b"/><ellipse cx="280" cy="246" rx="26" ry="34" fill="#ff9d75"/></svg><img src="photos/gallery-3.jpg" alt="Members brainstorming at a whiteboard" onerror="this.remove()"></div><figcaption>Brainstorming on the whiteboard</figcaption></figure>
        <figure class="shot"><div class="pic"><svg viewBox="0 0 400 260" preserveAspectRatio="xMidYMid slice" role="img" aria-label="Three students working on laptops at night"><rect width="400" height="260" fill="#07161a"/><rect x="250" y="22" width="110" height="84" rx="6" fill="#0e3b3a" stroke="#2a2e33"/><circle cx="320" cy="56" r="14" fill="#f3e9d2"/><g fill="#f2f2f2" opacity=".7"><circle cx="268" cy="40" r="1.5"/><circle cx="290" cy="84" r="1.5"/><circle cx="346" cy="92" r="1.5"/></g><circle cx="70" cy="60" r="26" fill="#04110f" stroke="#4fd8c8" stroke-width="2"/><path d="M70 60V43M70 60l13 7" stroke="#ff9d75" stroke-width="3" stroke-linecap="round"/><ellipse cx="200" cy="172" rx="180" ry="30" fill="#4fd8c8" opacity=".09"/><circle cx="100" cy="100" r="13" fill="#d9b08c"/><ellipse cx="100" cy="150" rx="26" ry="24" fill="#4fd8c8"/><circle cx="200" cy="100" r="13" fill="#8d5a3b"/><ellipse cx="200" cy="150" rx="26" ry="24" fill="#ff9d75"/><circle cx="300" cy="100" r="13" fill="#c68f65"/><ellipse cx="300" cy="150" rx="26" ry="24" fill="#b3b8bd"/><rect x="68" y="130" width="64" height="46" rx="4" fill="#04110f" stroke="#4fd8c8"/><rect x="168" y="130" width="64" height="46" rx="4" fill="#04110f" stroke="#4fd8c8"/><rect x="268" y="130" width="64" height="46" rx="4" fill="#04110f" stroke="#4fd8c8"/><path d="M78 144h30M78 156h20M178 144h34M178 156h22M278 144h26M278 156h34" stroke="#4fd8c8" stroke-width="2.5" stroke-linecap="round"/><rect x="30" y="180" width="340" height="14" rx="7" fill="#4a3a2e"/><path d="M70 194v50M330 194v50" stroke="#4a3a2e" stroke-width="6"/><rect x="134" y="158" width="12" height="22" rx="2" fill="#ff9d75"/><rect x="332" y="166" width="34" height="14" fill="#c68f65"/></svg><img src="photos/gallery-4.jpg" alt="A late-night build session" onerror="this.remove()"></div><figcaption>Late-night build sessions</figcaption></figure>
      </div>
    </section>

    <section id="team">
      <h2>The people</h2>
      <img class="group" src="photos/group31.jpg" alt="Group 31 members at a meeting" onerror="this.remove()">
      <div class="team">
        <button class="person" type="button" aria-expanded="false"><span class="avatar"><img class="photo" src="photos/thiga.jpg" alt="Thiga Ronnken" onerror="this.remove()">TR</span><b>Thiga Ronnken</b><span>Group lead</span><em class="bio" hidden>Keeps the group organised and runs the Thursday check-ins.</em></button>
        <button class="person" type="button" aria-expanded="false"><span class="avatar"><img class="photo" src="photos/hillary.jpg" alt="Hillary Gathaiya" onerror="this.remove()">HG</span><b>Hillary Gathaiya</b><span>Machine learning</span><em class="bio" hidden>Trains the models and teaches the mini lessons.</em></button>
        <button class="person" type="button" aria-expanded="false"><span class="avatar"><img class="photo" src="photos/alphonsos.jpg" alt="Alphonsos Weru" onerror="this.remove()">AW</span><b>Alphonsos Weru</b><span>Web and APIs</span><em class="bio" hidden>Builds the website and connects our models to apps.</em></button>
      </div>
    </section>

    <section id="join">
      <h2>Come to the next meeting</h2>
      <p class="lead">Tell us a bit about you and we’ll send the room and time.</p>
      <div class="meadow"><img src="file:///C:/Users/%F0%9F%96%A5%EF%B8%8FUser%F0%9F%92%BB/Documents/BBIT%202.2/Group31%20meetup.jpeg" alt="Group 31 members laughing and raising red cups together while sitting on a grassy field"></div>
      <form id="f">
        <label>Your name<input name="name" required autocomplete="name"></label>
        <label>Email<input type="email" name="email" required autocomplete="email"></label>
        <label>Experience
          <select name="level"><option>Brand new to AI</option><option>Some Python</option><option>I’ve trained models</option></select>
        </label>
        <div class="hint" id="hint"></div>
        <button class="btn" type="submit">Send my details</button>
        <div class="msg" role="status" id="msg"></div>
      </form>
    </section>
  </main>

  <footer>Group 31 · AI Student Club. Made by students, for students.</footer>
</div>

<script>
(function(){
  var c=document.getElementById('galaxy'),x=c.getContext('2d'),W,H,stars=[];
  var still=matchMedia('(prefers-reduced-motion: reduce)').matches;
  function css(v){return getComputedStyle(document.documentElement).getPropertyValue(v).trim()}
  function size(){
    var d=Math.min(window.devicePixelRatio||1,2);
    W=window.innerWidth;H=window.innerHeight;c.width=W*d;c.height=H*d;x.setTransform(d,0,0,d,0,0);
    stars=[];var n=Math.round(W*H/9000);
    for(var i=0;i<n;i++) stars.push({x:Math.random()*W,y:Math.random()*H,r:Math.random()*1.2+.3,p:Math.random()*6.28,s:Math.random()*.0012+.0008,v:Math.random()*.012+.004});
    if(still) frame(0);
  }
  function blob(cx,cy,r,col,a){
    var g=x.createRadialGradient(cx,cy,0,cx,cy,r);
    g.addColorStop(0,col);g.addColorStop(1,col+'00');
    x.globalAlpha=a;x.fillStyle=g;x.fillRect(0,0,W,H);
  }
  function frame(t){
    x.clearRect(0,0,W,H);
    var acc=css('--accent'),warm=css('--warm'),ink=css('--ink'),R=Math.max(W,H)*.55;
    blob(W*(.25+.08*Math.sin(t/17000)),H*(.3+.08*Math.cos(t/21000)),R,acc,.16);
    blob(W*(.78+.07*Math.cos(t/19000)),H*(.7+.07*Math.sin(t/23000)),R*.8,warm,.08);
    blob(W*(.6+.06*Math.sin(t/25000)),H*(.15+.05*Math.cos(t/18000)),R*.6,acc,.1);
    x.fillStyle=ink;
    for(var i=0;i<stars.length;i++){
      var s=stars[i],y=(s.y+t*s.v*.6)%H;
      x.globalAlpha=.12+.33*(.5+.5*Math.sin(t*s.s+s.p));
      x.beginPath();x.arc(s.x+(window.PX||0)*s.r*22,y+(window.PY||0)*s.r*22,s.r,0,6.283);x.fill();
    }
    x.globalAlpha=1;
    if(!still) requestAnimationFrame(frame);
  }
  window.addEventListener('resize',size);
  size();
  if(!still) requestAnimationFrame(frame);
})();
(function(){
  var DUR=[5000,5500,5500,4000,4500];
  var sc=[].slice.call(document.querySelectorAll('.v-scene')),tm=[];
  var L=[3,5,5,2],pts=[],html='';
  L.forEach(function(n,i){for(var j=0;j<n;j++) pts.push({l:i,x:10+80*i/3,y:100*(j+1)/(n+1)});});
  pts.forEach(function(a){pts.forEach(function(b){if(b.l===a.l+1) html+='<line x1="'+a.x+'" y1="'+a.y+'" x2="'+b.x+'" y2="'+b.y+'" style="animation-delay:'+(a.l*.35)+'s"/>';});});
  pts.forEach(function(p){html+='<circle cx="'+p.x+'" cy="'+p.y+'" r="3.2" style="animation-delay:'+(p.l*.35+.1)+'s"/>';});
  document.getElementById('vnet').innerHTML=html;
  function show(i){sc.forEach(function(s,k){s.classList.remove('on');if(k===i){void s.offsetWidth;s.classList.add('on');}});}
  var total=DUR.reduce(function(a,b){return a+b},0);
  function play(){
    show(0);
    var t=0;
    DUR.forEach(function(d,i){t+=d;if(i<DUR.length-1){(function(n,at){setTimeout(function(){show(n)},at);})(i+1,t);}});
    setTimeout(play,total);
  }
  play();
})();
(function(){
  var c=document.getElementById('net'),x=c.getContext('2d');
  var layers=[3,5,5,2],nodes=[],pointer={x:-999,y:-999},W,H;
  function css(v){return getComputedStyle(document.documentElement).getPropertyValue(v).trim()}
  function layout(){
    var r=c.getBoundingClientRect(),d=window.devicePixelRatio||1;
    W=r.width;H=r.height;c.width=W*d;c.height=H*d;x.setTransform(d,0,0,d,0,0);nodes=[];
    layers.forEach(function(n,i){for(var j=0;j<n;j++) nodes.push({l:i,x:W*(.12+.76*i/(layers.length-1)),y:H*((j+1)/(n+1)),g:0});});
  }
  function draw(){
    x.clearRect(0,0,W,H);
    var line=css('--line'),acc=css('--accent'),warm=css('--warm');
    nodes.forEach(function(a){nodes.forEach(function(b){
      if(b.l===a.l+1){var g=Math.max(a.g,b.g);
        x.strokeStyle=g>.05?acc:line;x.globalAlpha=g>.05?.25+g*.75:1;x.lineWidth=1+g*2;
        x.beginPath();x.moveTo(a.x,a.y);x.lineTo(b.x,b.y);x.stroke();}
    });});
    x.globalAlpha=1;
    nodes.forEach(function(n){
      var dx=n.x-pointer.x,dy=n.y-pointer.y,near=Math.sqrt(dx*dx+dy*dy)<W*.22;
      n.g+=((near?1:0)-n.g)*.12;
      x.fillStyle=n.g>.3?warm:acc;x.beginPath();x.arc(n.x,n.y,8+n.g*5,0,6.283);x.fill();
    });
    requestAnimationFrame(draw);
  }
  c.addEventListener('pointermove',function(e){var r=c.getBoundingClientRect();pointer.x=e.clientX-r.left;pointer.y=e.clientY-r.top;});
  c.addEventListener('pointerleave',function(){pointer.x=pointer.y=-999});
  window.addEventListener('resize',layout);
  layout();draw();
})();
(function(){
  var calm=matchMedia('(prefers-reduced-motion: reduce)').matches;
  var fine=matchMedia('(hover:hover) and (pointer:fine)').matches;
  var prog=document.getElementById('prog');
  function onScroll(){var h=document.documentElement.scrollHeight-innerHeight;prog.style.transform='scaleX('+(h>0?scrollY/h:0)+')';}
  addEventListener('scroll',onScroll,{passive:true});onScroll();
  var links={};
  document.querySelectorAll('nav a[href^="#"]').forEach(function(a){links[a.getAttribute('href').slice(1)]=a;});
  var spy=new IntersectionObserver(function(es){es.forEach(function(e){if(e.isIntersecting){Object.keys(links).forEach(function(k){links[k].classList.toggle('act',k===e.target.id);});}});},{rootMargin:'-40% 0px -55% 0px'});
  Object.keys(links).forEach(function(k){var el=document.getElementById(k);if(el)spy.observe(el);});
  if(calm) return;
  var items=document.querySelectorAll('section h2,.lead,.proj,.steps li,.person,.shot,.hero>div,form');
  var io=new IntersectionObserver(function(es){es.forEach(function(e){if(e.isIntersecting){e.target.classList.add('in');io.unobserve(e.target);setTimeout(function(){e.target.style.transitionDelay='';},1400);}});},{threshold:.15});
  items.forEach(function(el,i){el.classList.add('rv');el.style.transitionDelay=(i%4)*90+'ms';io.observe(el);});
  if(!fine) return;
  var glow=document.getElementById('glow'),gx=innerWidth/2,gy=innerHeight/2,tx=gx,ty=gy,tpx=0,tpy=0;
  window.PX=0;window.PY=0;
  addEventListener('pointermove',function(e){tx=e.clientX;ty=e.clientY;tpx=e.clientX/innerWidth-.5;tpy=e.clientY/innerHeight-.5;},{passive:true});
  (function loop(){
    gx+=(tx-gx)*.12;gy+=(ty-gy)*.12;window.PX+=(tpx-window.PX)*.05;window.PY+=(tpy-window.PY)*.05;
    glow.style.transform='translate('+(gx-250)+'px,'+(gy-250)+'px)';
    requestAnimationFrame(loop);
  })();
  document.querySelectorAll('.person').forEach(function(c){
    c.addEventListener('pointermove',function(e){var r=c.getBoundingClientRect(),px=(e.clientX-r.left)/r.width-.5,py=(e.clientY-r.top)/r.height-.5;c.style.setProperty('--ry',(px*10)+'deg');c.style.setProperty('--rx',(-py*10)+'deg');});
    c.addEventListener('pointerleave',function(){c.style.setProperty('--rx','0deg');c.style.setProperty('--ry','0deg');});
  });
  document.querySelectorAll('.btn').forEach(function(b){
    b.addEventListener('pointermove',function(e){var r=b.getBoundingClientRect();b.style.translate=((e.clientX-r.left-r.width/2)*.2)+'px '+((e.clientY-r.top-r.height/2)*.3)+'px';});
    b.addEventListener('pointerleave',function(){b.style.translate='';});
  });
})();
(function(){
  var root=document.documentElement;
  document.getElementById('tog').addEventListener('click',function(){
    root.setAttribute('data-theme',root.getAttribute('data-theme')==='light'?'dark':'light');
  });
  document.querySelectorAll('.proj').forEach(function(p){
    var t=p.querySelector('.pt'),m=p.querySelector('.more'),v=p.querySelector('.vote'),n=0;
    t.addEventListener('click',function(){var o=t.getAttribute('aria-expanded')==='true';t.setAttribute('aria-expanded',String(!o));m.hidden=o;});
    v.addEventListener('click',function(){var on=v.classList.toggle('on');n+=on?1:-1;v.querySelector('b').textContent=n;});
  });
  document.querySelectorAll('.person').forEach(function(b){
    b.addEventListener('click',function(){var bio=b.querySelector('.bio'),o=!bio.hidden;bio.hidden=o;b.setAttribute('aria-expanded',String(!o));});
  });
  var cEl=document.getElementById('count');
  function tick(){
    var now=new Date(),t=new Date(now);t.setHours(17,0,0,0);
    t.setDate(now.getDate()+((4-now.getDay()+7)%7));
    if(t<=now)t.setDate(t.getDate()+7);
    var s=Math.floor((t-now)/1000),d=Math.floor(s/86400),h=Math.floor(s%86400/3600),m=Math.floor(s%3600/60);
    cEl.textContent='Next meeting in '+d+'d '+h+'h '+m+'m';
  }
  tick();setInterval(tick,30000);
  var tips=['Start with the Campus Q&A bot. You will learn Python alongside others.','Try the Crop disease scanner. It uses Python and images.','The Swahili sentiment model suits you. Bring your training experience.'];
  var sel=document.querySelector('select[name=level]'),hint=document.getElementById('hint');
  function setHint(){hint.textContent='Suggested project: '+tips[sel.selectedIndex];}
  sel.addEventListener('change',setHint);setHint();
  document.getElementById('f').addEventListener('submit',function(e){
    e.preventDefault();
    document.getElementById('msg').textContent='Thanks, '+this.name.value.split(' ')[0]+'. We’ll email you the meeting details.';
    this.reset();setHint();
  });
})();
</script>
</body>
</html>
