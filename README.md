[index.html](https://github.com/user-attachments/files/36383688/index.html)
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<title>Alma Chebet Otieno | Creative Strategist</title>
<meta name="claude:search" content="Animated personal portfolio website of Alma Chebet Otieno, a Nairobi-based creative strategist, digital marketer, brand designer and founder. Sections cover about me, what I do, experience, education and skills, with a link to her company Cloudora.">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Sora:wght@600;700;800&family=Dancing+Script:wght@600;700&display=swap" rel="stylesheet">
<style>
:root{
  --merlot:#650D20; --deep:#3A0612; --glow:#A8243B; --soft:#F8E9EC;
  --bg:#FFFFFF; --surface:#FBF6F6; --text:#231A1B; --muted:#6B5C5E; --line:#E9DDDF; --accent:#650D20;
  box-sizing:border-box; padding-top:env(safe-area-inset-top,0px); padding-bottom:env(safe-area-inset-bottom,0px);
}
@media (prefers-color-scheme:dark){
  :root:not([data-theme="light"]){--bg:#150D0E;--surface:#1F1415;--text:#F5ECEC;--muted:#B9A8AA;--line:#3A2A2C;--soft:#2B1A1D;--accent:#EE7F92}
}
:root[data-theme="dark"]{--bg:#150D0E;--surface:#1F1415;--text:#F5ECEC;--muted:#B9A8AA;--line:#3A2A2C;--soft:#2B1A1D;--accent:#EE7F92}
html{scroll-behavior:smooth;scroll-padding-top:70px}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--text);font-family:"DM Sans",system-ui,-apple-system,"Segoe UI",Helvetica,Arial,sans-serif;line-height:1.65;-webkit-font-smoothing:antialiased;overflow-x:hidden}
a{color:inherit}
.wrap{max-width:1040px;margin:0 auto;padding:0 24px;position:relative}
#bar{position:fixed;top:0;left:0;height:3px;width:0;background:linear-gradient(90deg,var(--glow),#fff);z-index:50}
nav{position:sticky;top:0;z-index:40;background:color-mix(in srgb,var(--bg) 85%,transparent);backdrop-filter:blur(10px);border-bottom:1px solid var(--line)}
nav .wrap{display:flex;align-items:center;justify-content:space-between;height:60px}
.logo{font-weight:800;letter-spacing:.04em;text-decoration:none;color:var(--accent)}
nav ul{display:flex;gap:22px;list-style:none;margin:0;padding:0;font-size:14px;font-weight:500}
nav ul a{text-decoration:none;color:var(--muted);transition:color .2s}
nav ul a:hover,nav ul a.on{color:var(--accent)}
.hero{position:relative;overflow:hidden;color:#fff;padding:110px 0 100px;background:linear-gradient(135deg,#7A0F26,#3A0612 70%)}
.blob{position:absolute;border-radius:50%;filter:blur(70px);opacity:.55;animation:float 14s ease-in-out infinite}
.b1{width:420px;height:420px;background:#B02A43;top:-120px;right:-80px}
.b2{width:340px;height:340px;background:#7E1429;bottom:-140px;left:-60px;animation-delay:-5s}
.b3{width:200px;height:200px;background:#D6586E;top:40%;left:55%;opacity:.3;animation-delay:-9s}
@keyframes float{0%,100%{transform:translate(0,0) scale(1)}50%{transform:translate(40px,-30px) scale(1.12)}}
.eyebrow{font-size:13px;font-weight:600;letter-spacing:.16em;text-transform:uppercase;opacity:.8;margin:0 0 16px}
h1{font-size:clamp(42px,8vw,84px);line-height:1.03;margin:0 0 16px;font-weight:800;letter-spacing:-.03em}
.role{font-size:clamp(20px,3.2vw,32px);font-weight:600;margin:0 0 22px;min-height:1.4em}
.role span{border-right:3px solid #fff;padding-right:4px;animation:blink .8s steps(1) infinite}
@keyframes blink{50%{border-color:transparent}}
.lead{font-size:clamp(17px,2.2vw,21px);max-width:620px;margin:0 0 34px;opacity:.92}
.btns{display:flex;flex-wrap:wrap;gap:12px}
.btn{display:inline-block;padding:14px 26px;border-radius:999px;font-weight:600;font-size:15px;text-decoration:none;border:2px solid #fff;transition:transform .2s,box-shadow .2s,background .2s}
.btn:hover{transform:translateY(-3px);box-shadow:0 10px 24px rgba(0,0,0,.3)}
.btn.solid{background:#fff;color:var(--merlot)}
.btn.ghost{color:#fff}.btn.ghost:hover{background:rgba(255,255,255,.14)}
.stats{display:grid;grid-template-columns:repeat(3,1fr);gap:16px;margin-top:56px;max-width:560px}
.stat{border-top:2px solid rgba(255,255,255,.4);padding-top:12px}
.stat b{display:block;font-size:clamp(30px,5vw,44px);font-weight:800;line-height:1}
.stat small{font-size:13px;opacity:.8;letter-spacing:.06em;text-transform:uppercase}
.marquee{background:var(--deep);color:#fff;overflow:hidden;white-space:nowrap;padding:14px 0;font-weight:700;letter-spacing:.1em;font-size:14px}
.marquee div{display:inline-block;animation:slide 26s linear infinite}
.marquee span{margin:0 22px;opacity:.9}.marquee i{color:var(--glow);font-style:normal}
@keyframes slide{to{transform:translateX(-50%)}}
section{padding:88px 0}
section.alt{background:var(--surface)}
h2{font-size:clamp(28px,4vw,40px);margin:0 0 8px;font-weight:800;letter-spacing:-.02em}
h2::after{content:"";display:block;width:56px;height:4px;background:var(--merlot);border-radius:2px;margin-top:12px;transition:width .6s}
.rv.in h2::after,h2.rv.in::after{width:96px}
.sub{color:var(--muted);margin:16px 0 40px;max-width:620px}
.about{display:grid;grid-template-columns:1.4fr 1fr;gap:48px;align-items:start;margin-top:32px}
.about p{margin:0 0 16px}
.facts{background:var(--soft);border-left:4px solid var(--merlot);border-radius:10px;padding:24px}
.facts div{margin-bottom:14px}.facts div:last-child{margin-bottom:0}
.facts b{display:block;font-size:12px;letter-spacing:.12em;text-transform:uppercase;color:var(--accent)}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(240px,1fr));gap:20px}
.card{position:relative;background:var(--bg);border:1px solid var(--line);border-radius:16px;padding:26px;transition:transform .25s,box-shadow .25s,border-color .25s;overflow:hidden}
.card::before{content:"";position:absolute;inset:0;background:radial-gradient(240px circle at var(--mx,50%) var(--my,0%),color-mix(in srgb,var(--glow) 22%,transparent),transparent 70%);opacity:0;transition:opacity .25s}
.card:hover{transform:translateY(-8px);border-color:var(--merlot);box-shadow:0 18px 40px color-mix(in srgb,var(--merlot) 28%,transparent)}
.card:hover::before{opacity:1}
.card>*{position:relative}
.tag{display:inline-block;font-size:12px;font-weight:600;color:var(--accent);background:var(--soft);padding:4px 10px;border-radius:999px;margin-bottom:12px}
.card h3{margin:0 0 8px;font-size:19px}
.card p{margin:0;color:var(--muted);font-size:15px}
.timeline{border-left:3px solid var(--line);margin:32px 0 0 6px;padding-left:28px;position:relative}
.timeline::after{content:"";position:absolute;left:-3px;top:0;width:3px;height:var(--prog,0%);background:var(--merlot)}
.tl{position:relative;margin-bottom:36px}.tl:last-child{margin-bottom:0}
.tl::before{content:"";position:absolute;left:-37px;top:6px;width:14px;height:14px;border-radius:50%;background:var(--bg);border:3px solid var(--merlot);transition:transform .4s,background .4s}
.tl.in::before{background:var(--merlot);transform:scale(1.25)}
.when{font-size:13px;font-weight:600;letter-spacing:.1em;text-transform:uppercase;color:var(--accent)}
.tl h3{margin:4px 0 6px;font-size:20px}.tl p{margin:0;color:var(--muted)}
.cta{position:relative;overflow:hidden;background:linear-gradient(135deg,#7A0F26,#3A0612);color:#fff;text-align:center;padding:96px 0}
.cta h2{color:#fff}.cta h2::after{margin:12px auto 0;background:#fff}
.cta p{max-width:560px;margin:20px auto 32px;opacity:.92}
.cta .btn{animation:pulse 2.4s infinite}
@keyframes pulse{0%{box-shadow:0 0 0 0 rgba(255,255,255,.5)}70%{box-shadow:0 0 0 18px rgba(255,255,255,0)}100%{box-shadow:0 0 0 0 rgba(255,255,255,0)}}
footer{padding:28px 0;text-align:center;font-size:14px;color:var(--muted);border-top:1px solid var(--line)}
.rv{opacity:0;transform:translateY(32px);transition:opacity .7s ease,transform .7s ease;transition-delay:var(--d,0s)}
.rv.in{opacity:1;transform:none}
@media(max-width:760px){.mid{display:none}.about{grid-template-columns:1fr}nav ul{gap:12px;font-size:13px}.hero{padding:72px 0}section{padding:60px 0}}
@media(prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important}.rv{opacity:1;transform:none}}
.chips{display:flex;flex-wrap:wrap;gap:10px}.chip{padding:8px 16px;border:1px solid var(--line);border-radius:999px;font-size:14px;font-weight:500;background:var(--bg);transition:all .2s}.chip:hover{background:var(--merlot);color:#fff;border-color:var(--merlot);transform:translateY(-2px)}.sk{margin-bottom:28px}.sk h3{font-size:15px;letter-spacing:.1em;text-transform:uppercase;color:var(--accent);margin:0 0 12px}.link{color:var(--accent);font-weight:600;text-decoration:none}.link:hover{text-decoration:underline}h1,h2,h3,.logo,.stat b,.btn,.eyebrow{font-family:"Sora","DM Sans",system-ui,-apple-system,"Segoe UI",Helvetica,Arial,sans-serif}h2,h3{letter-spacing:-.015em}h1{font-family:"Dancing Script","Brush Script MT",cursive;font-weight:700;letter-spacing:0;font-size:clamp(44px,8.5vw,96px);line-height:1}.num{display:block;font-family:"Sora","DM Sans",system-ui,sans-serif;font-weight:800;font-size:44px;line-height:1;color:var(--merlot);opacity:.25;margin-bottom:8px}.hi{position:fixed;right:20px;bottom:calc(20px + env(safe-area-inset-bottom,0px));z-index:45;background:var(--merlot);color:#fff;padding:12px 20px;border-radius:999px;font-weight:600;font-size:15px;text-decoration:none;box-shadow:0 10px 28px rgba(58,6,18,.45);transition:transform .2s}.hi:hover{transform:translateY(-3px) scale(1.05)}.hi span{display:inline-block;animation:wave 2.2s ease-in-out infinite;transform-origin:70% 70%}@keyframes wave{0%,60%,100%{transform:rotate(0)}10%,30%{transform:rotate(16deg)}20%,40%{transform:rotate(-10deg)}50%{transform:rotate(8deg)}}::selection{background:var(--merlot);color:#fff}html{scrollbar-color:var(--merlot) var(--bg)}h2::after{width:110px!important;height:14px!important;border-radius:0!important;background:url("data:image/svg+xml,%3Csvg xmlns=%27http://www.w3.org/2000/svg%27 viewBox=%270 0 110 14%27%3E%3Cpath d=%27M2 7 Q12 -1 22 7 T42 7 T62 7 T82 7 T102 7%27 fill=%27none%27 stroke=%27%23A8243B%27 stroke-width=%273%27 stroke-linecap=%27round%27/%3E%3C/svg%3E") no-repeat left center/contain!important;clip-path:inset(0 100% 0 0);transition:clip-path .9s ease .2s}h2.in::after{clip-path:inset(0 0 0 0)}.cta h2::after{background:url("data:image/svg+xml,%3Csvg xmlns=%27http://www.w3.org/2000/svg%27 viewBox=%270 0 110 14%27%3E%3Cpath d=%27M2 7 Q12 -1 22 7 T42 7 T62 7 T82 7 T102 7%27 fill=%27none%27 stroke=%27%23fff%27 stroke-width=%273%27 stroke-linecap=%27round%27/%3E%3C/svg%3E") no-repeat center/contain!important;clip-path:none}.hero::before,.hero::after,.cta::before{content:"✦";position:absolute;z-index:1;pointer-events:none;color:#fff;animation:twinkle 4s ease-in-out infinite}.hero::before{right:12%;top:20%;font-size:48px}.hero::after{left:48%;bottom:12%;font-size:26px;animation-delay:-2s}.cta::before{left:12%;top:24%;font-size:34px}.hero .wrap{z-index:2}@keyframes twinkle{0%,100%{opacity:.15;transform:scale(.8) rotate(0)}50%{opacity:.65;transform:scale(1.2) rotate(20deg)}}.blob{transition:translate .6s ease-out}.btn{transition:transform .2s,box-shadow .2s,background .2s,translate .25s}.chip{transition:transform .3s cubic-bezier(.3,1.8,.5,1),background .2s,color .2s,border-color .2s}.marquee{transform:skewX(var(--sk,0deg));transition:transform .4s ease-out}.tl.in::before{animation:dot 2.6s ease-out infinite}@keyframes dot{0%{box-shadow:0 0 0 0 rgba(168,36,59,.55)}70%,100%{box-shadow:0 0 0 12px rgba(168,36,59,0)}}.cur{position:fixed;left:0;top:0;width:34px;height:34px;margin:-17px 0 0 -17px;border:2px solid #D6586E;border-radius:50%;pointer-events:none;z-index:70;opacity:0;transition:width .25s,height .25s,margin .25s,background .25s,opacity .3s}.cur.big{width:60px;height:60px;margin:-30px 0 0 -30px;background:rgba(214,88,110,.18)}body::before{content:"";position:fixed;inset:0;background:var(--merlot);z-index:100;pointer-events:none;animation:curtain .9s .2s cubic-bezier(.77,0,.18,1) forwards}@keyframes curtain{to{transform:translateY(-100%)}}@media(prefers-reduced-motion:reduce){body::before{display:none}}</style>
</head>
<body>
<div id="bar"></div>
<nav><div class="wrap">
  <a class="logo" href="#top">ALMA <span class="mid">CHEBET </span>OTIENO</a>
  <ul>
    <li><a href="#about">Who I am</a></li><li><a href="#do">What I do</a></li><li><a href="#experience">Experience</a></li><li><a href="#education">Education</a></li><li><a href="#skills">Skills</a></li>
  </ul>
</div></nav>

<header class="hero" id="top">
  <div class="blob b1"></div><div class="blob b2"></div><div class="blob b3"></div>
  <div class="wrap">
    <p class="eyebrow"><span id="gr">Hello</span> 👋 · Creative Strategist · Nairobi, Kenya</p>
    <h1>Hi, I’m<br>Alma Chebet Otieno.</h1>
    <p class="role"><span id="typed">Creative Strategist</span></p>
    <p class="lead">Part strategist, part designer, part founder. I help brands look credible, tell their story and grow, and I make sure they’re remembered for the right reasons.</p>
    <div class="btns">
      <a class="btn solid" href="#experience">See my experience</a>
      <a class="btn ghost" href="#contact">Get in touch</a>
    </div>
    <div class="stats">
      <div class="stat"><b data-n="16" data-s="K+">0</b><small>Campaign views</small></div>
      <div class="stat"><b data-n="5">0</b><small>Products launched</small></div>
      <div class="stat"><b data-n="3">0</b><small>Languages</small></div>
    </div>
  </div>
</header>

<div class="marquee"><div id="mq"></div></div>

<section id="about">
  <div class="wrap">
    <h2 class="rv">Who I am</h2>
    <div class="about">
      <div class="rv" style="--d:.1s">
        <p>I’m a creative strategist based in Nairobi with a Business Management diploma from Strathmore University and experience across freelance consulting, digital marketing, branding and project coordination.</p>
        <p>I design brand identities, marketing assets and websites, run social media and campaigns, and I’ve owned and operated a brand end to end. I also co-founded <a class="link" href="https://www.cloudora.africa" target="_blank" rel="noopener">Cloudora</a>, a B2B software company for African businesses, where I lead marketing and sales.</p>
      </div>
      <aside class="facts rv" style="--d:.25s">
        <div><b>Based in</b>Nairobi, Kenya</div>
        <div><b>Focus</b>Brand strategy, digital marketing, design</div>
        <div><b>Currently</b>Founder &amp; Interim CMO, Cloudora</div>
        <div><b>Languages</b>English and Swahili (fluent), French (conversational)</div>
      </aside>
    </div>
  </div>
</section>

<section class="alt" id="do">
  <div class="wrap">
    <h2 class="rv">What I do</h2>
    <p class="sub rv">From the first brand conversation to the finished asset, I help businesses show up well and grow.</p>
    <div class="grid">
      <div class="card rv"><span class="tag">Strategy</span><h3>Brand &amp; Digital Strategy</h3><p>Brand consultation and diagnosis, then a clear plan for what the brand needs to grow.</p></div>
      <div class="card rv" style="--d:.1s"><span class="tag">Design</span><h3>Brand Identity &amp; Collateral</h3><p>Logos, visual identities, business cards, product catalogues and posters that feel cohesive.</p></div>
      <div class="card rv" style="--d:.2s"><span class="tag">Marketing</span><h3>Social Media &amp; Content</h3><p>Content strategy, photo and video, campaigns and community management.</p></div>
      <div class="card rv" style="--d:.3s"><span class="tag">Web</span><h3>Website Design</h3><p>Intuitive, clean and modern website concepts that reflect the brand.</p></div>
    </div>
  </div>
</section>

<section id="how" style="background:var(--soft)">
  <div class="wrap">
    <h2 class="rv">How I work</h2>
    <p class="sub rv">Three things I bring to every project, whatever the brief.</p>
    <div class="grid">
      <div class="card rv"><span class="num">01</span><h3>People first</h3><p>Good strategy starts with how people actually work, buy and decide, not with the tools.</p></div>
      <div class="card rv" style="--d:.12s"><span class="num">02</span><h3>Relationships over noise</h3><p>I grow brands through visibility, partnerships and word-of-mouth rather than cold outreach.</p></div>
      <div class="card rv" style="--d:.24s"><span class="num">03</span><h3>Cohesive, always</h3><p>Every logo, post and catalogue should feel like it came from the same brand.</p></div>
    </div>
  </div>
</section>

<section id="experience">
  <div class="wrap">
    <h2 class="rv">Experience</h2>
    <div class="timeline" id="tlw">
      <div class="tl rv"><div class="when">2026 – Present</div><h3>Founder &amp; Interim CMO, <a class="link" href="https://www.cloudora.africa" target="_blank" rel="noopener">Cloudora Limited</a></h3><p>Co-founded a Nairobi-based B2B SaaS company building software for African SMEs, with five products. I lead marketing, sales and go-to-market strategy, and work with the technical co-founder on product direction.</p></div>
      <div class="tl rv"><div class="when">January 2025</div><h3>Freelance Digital Marketer &amp; Designer, Revelo Links</h3><p>Designed and developed the product catalogue and business cards, creating cohesive collateral aligned with the brand’s identity.</p></div>
      <div class="tl rv"><div class="when">September 2024</div><h3>Freelance Website Designer, Kouzina Beanery</h3><p>Designed the website concept with intuitive navigation, clean layouts and modern design principles.</p></div>
      <div class="tl rv"><div class="when">July 2024 – July 2025</div><h3>Founder &amp; Social Media Manager, Bahari Swims</h3><p>Owned and ran the brand, covering creative direction, content, customer communication and order fulfilment. Designed the logo and visual identity, and led the #BaddiesWearBahari campaign, which reached over 16,000 views.</p></div>
    </div>
  </div>
</section>

<section class="alt" id="education">
  <div class="wrap">
    <h2 class="rv">Education &amp; certifications</h2>
    <div class="grid" style="margin-top:32px">
      <div class="card rv"><span class="tag">2022 – 2025</span><h3>Strathmore University</h3><p>Diploma in Business Management (Merit). Member of the SDG Hub and community leader for the Women, Reduced Inequalities group in 2023.</p></div>
      <div class="card rv" style="--d:.1s"><span class="tag">In progress</span><h3>Google</h3><p>Foundations of Digital Marketing and E-commerce certificate.</p></div>
      <div class="card rv" style="--d:.2s"><span class="tag">July 2025</span><h3>IBM</h3><p>Introduction to Business Analysis: requirements gathering, data analysis and stakeholder needs.</p></div>
      <div class="card rv" style="--d:.3s"><span class="tag">2021</span><h3>Oshwal Academy Mombasa</h3><p>International Certificate of Education (IGCSE), with a Merit.</p></div>
    </div>
  </div>
</section>

<section id="skills">
  <div class="wrap">
    <h2 class="rv">Skills &amp; tools</h2>
    <div class="rv" style="margin-top:32px">
      <div class="sk"><h3>Strengths</h3><div class="chips"><span class="chip">Strategic thinking</span><span class="chip">Research &amp; reporting</span><span class="chip">Business analysis</span><span class="chip">Project coordination</span><span class="chip">Self-driven</span><span class="chip">Adaptable</span></div></div>
      <div class="sk"><h3>Design &amp; content</h3><div class="chips"><span class="chip">Figma</span><span class="chip">Canva</span><span class="chip">WordPress</span><span class="chip">CapCut</span><span class="chip">Video editing</span></div></div>
      <div class="sk"><h3>Marketing &amp; platforms</h3><div class="chips"><span class="chip">Instagram</span><span class="chip">TikTok</span><span class="chip">Facebook</span><span class="chip">LinkedIn</span><span class="chip">Google Ads Manager</span><span class="chip">WhatsApp Business</span></div></div>
      <div class="sk"><h3>Productivity &amp; AI</h3><div class="chips"><span class="chip">Microsoft Office</span><span class="chip">Google Workspace</span><span class="chip">ClickUp</span><span class="chip">Claude</span><span class="chip">ChatGPT</span><span class="chip">NotebookLM</span></div></div>
    </div>
  </div>
</section>

<div class="cta" id="contact">
  <div class="blob b1" style="opacity:.3"></div>
  <div class="wrap rv">
    <h2>Let’s make something great</h2>
    <p>Got a brand that deserves more attention, or an idea that needs shaping? I’d love to hear about it. And if you’re curious about my startup, take a look at Cloudora.</p>
    <div class="btns" style="justify-content:center">
      <a class="btn solid" href="mailto:chebetalma26@gmail.com">Email me →</a>
      <a class="btn ghost" href="https://www.cloudora.africa" target="_blank" rel="noopener">www.cloudora.africa</a>
    </div>
  </div>
</div>
<a class="hi" href="mailto:chebetalma26@gmail.com" aria-label="Say hi by email"><span>👋</span> Say hi</a>
<footer>© 2026 Alma Chebet Otieno · Nairobi, Kenya</footer>
<script>
(function(){
  var rm=window.matchMedia("(prefers-reduced-motion: reduce)").matches;
  // marquee
  var words=["BRAND STRATEGY","DIGITAL MARKETING","BRAND IDENTITY","SOCIAL MEDIA","WEB DESIGN","CONTENT","BUSINESS ANALYSIS","CLOUDORA"];
  var h=words.map(function(w){return "<span>"+w+"</span><i>✦</i>"}).join("");
  document.getElementById("mq").innerHTML=h+h+h+h;
  // typed roles
  var roles=["Creative Strategist","Digital Marketer","Brand Designer","Founder"],ri=0,ci=0,del=false,el=document.getElementById("typed");
  if(rm){el.textContent=roles[0]}else{(function tick(){
    var w=roles[ri];ci+=del?-1:1;el.textContent=w.slice(0,ci);
    var t=del?35:75;
    if(!del&&ci===w.length){del=true;t=1400}else if(del&&ci===0){del=false;ri=(ri+1)%roles.length;t=300}
    setTimeout(tick,t);
  })()}
  // counters
  document.querySelectorAll("[data-n]").forEach(function(e){
    var n=+e.dataset.n,s=null;
    if(rm){e.textContent=n+(e.dataset.s||"");return}
    function f(ts){s=s||ts;var p=Math.min((ts-s)/1400,1);e.textContent=Math.round(n*(1-Math.pow(1-p,3)))+(e.dataset.s||"");if(p<1)requestAnimationFrame(f)}
    requestAnimationFrame(f);
  });
  // reveal
  var io=new IntersectionObserver(function(es){es.forEach(function(x){if(x.isIntersecting){x.target.classList.add("in");io.unobserve(x.target)}})},{threshold:.15});
  document.querySelectorAll(".rv").forEach(function(e){io.observe(e)});
  // card glow
  document.querySelectorAll(".card").forEach(function(c){c.addEventListener("pointermove",function(e){var r=c.getBoundingClientRect();c.style.setProperty("--mx",(e.clientX-r.left)+"px");c.style.setProperty("--my",(e.clientY-r.top)+"px")})});
  // progress, timeline, active nav
  var bar=document.getElementById("bar"),tl=document.getElementById("tlw"),links=document.querySelectorAll("nav ul a"),secs=[].map.call(links,function(a){return document.querySelector(a.getAttribute("href"))});
  function onScroll(){
    var d=document.documentElement,max=d.scrollHeight-innerHeight;
    bar.style.width=(max>0?scrollY/max*100:0)+"%";
    var r=tl.getBoundingClientRect();
    tl.style.setProperty("--prog",Math.max(0,Math.min(100,(innerHeight*.6-r.top)/r.height*100))+"%");
    var cur=-1;secs.forEach(function(s,i){if(s.getBoundingClientRect().top<innerHeight*.4)cur=i});
    links.forEach(function(a,i){a.classList.toggle("on",i===cur)});
  }
  addEventListener("scroll",onScroll,{passive:true});onScroll();
  var gr=document.getElementById("gr"),gs=["Hello","Jambo","Bonjour","Hola","Habari","Ciao","Sawubona","Olá","Namaste","Hallo","Konnichiwa","Marhaba","你好","Salut"],gi=0;
  if(!rm)setInterval(function(){gi=(gi+1)%gs.length;gr.textContent=gs[gi]},1900);
  function burst(x,y){if(rm)return;for(var i=0;i<14;i++){var p=document.createElement("span");p.textContent="✦";p.style.cssText="position:fixed;left:"+x+"px;top:"+y+"px;z-index:60;pointer-events:none;color:#D6586E;font-size:"+(12+Math.random()*16)+"px;text-shadow:0 0 8px #A8243B";document.body.appendChild(p);var a=Math.random()*6.283,d=60+Math.random()*90;p.animate([{transform:"translate(0,0) scale(1)",opacity:1},{transform:"translate("+Math.cos(a)*d+"px,"+Math.sin(a)*d+"px) scale(.2) rotate(180deg)",opacity:0}],{duration:900,easing:"ease-out"}).onfinish=p.remove.bind(p)}}
  document.querySelectorAll(".logo,.hi").forEach(function(e){e.addEventListener("click",function(ev){burst(ev.clientX,ev.clientY)})});
  if(!rm){
    if(matchMedia("(pointer:fine)").matches){var cu=document.createElement("div");cu.className="cur";document.body.appendChild(cu);var cx=0,cy=0,tx=0,ty=0;addEventListener("pointermove",function(e){tx=e.clientX;ty=e.clientY;cu.style.opacity=1;cu.classList.toggle("big",!!e.target.closest("a,button,.card,.chip"))});document.addEventListener("mouseleave",function(){cu.style.opacity=0});(function f(){cx+=(tx-cx)*.18;cy+=(ty-cy)*.18;cu.style.transform="translate("+cx+"px,"+cy+"px)";requestAnimationFrame(f)})()}
    var hero=document.querySelector(".hero"),bl=hero.querySelectorAll(".blob");
    hero.addEventListener("pointermove",function(e){var r=hero.getBoundingClientRect(),x=(e.clientX-r.left)/r.width-.5,y=(e.clientY-r.top)/r.height-.5;bl.forEach(function(b,i){var k=(i+1)*28;b.style.translate=(-x*k)+"px "+(-y*k)+"px"})});
    document.querySelectorAll(".btn").forEach(function(b){b.addEventListener("pointermove",function(e){var r=b.getBoundingClientRect();b.style.translate=((e.clientX-r.left-r.width/2)*.2)+"px "+((e.clientY-r.top-r.height/2)*.3)+"px"});b.addEventListener("pointerleave",function(){b.style.translate=""})});
    var mqe=document.querySelector(".marquee"),ls=scrollY,sk;
    addEventListener("scroll",function(){var v=scrollY-ls;ls=scrollY;mqe.style.setProperty("--sk",Math.max(-3,Math.min(3,-v*.12))+"deg");clearTimeout(sk);sk=setTimeout(function(){mqe.style.setProperty("--sk","0deg")},120)},{passive:true});
  }
})();
</script>
</body>
</html>
