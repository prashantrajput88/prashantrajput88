<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Prashant — Data Analyst</title>
<style>
:root{
  --bg:#fbfbfd; --bg2:#f5f5f7; --card:#ffffff; --ink:#1d1d1f; --mute:#6e6e73; --line:#d2d2d7; --blue:#0071e3; --blue-ink:#ffffff;
  --nav:rgba(251,251,253,.8); --hero-a:#1d1d1f; --hero-b:#6e6e73;
  box-sizing:border-box; padding-top:env(safe-area-inset-top,0px); padding-bottom:env(safe-area-inset-bottom,0px);
}
@media (prefers-color-scheme:dark){
  :root:not([data-theme="light"]){--bg:#000;--bg2:#111113;--card:#1c1c1e;--ink:#f5f5f7;--mute:#a1a1a6;--line:#38383a;--blue:#2997ff;--blue-ink:#000;--nav:rgba(0,0,0,.72);--hero-a:#f5f5f7;--hero-b:#86868b}
}
:root[data-theme="dark"]{--bg:#000;--bg2:#111113;--card:#1c1c1e;--ink:#f5f5f7;--mute:#a1a1a6;--line:#38383a;--blue:#2997ff;--blue-ink:#000;--nav:rgba(0,0,0,.72);--hero-a:#f5f5f7;--hero-b:#86868b}
html{scroll-behavior:smooth;scroll-padding-top:calc(60px + env(safe-area-inset-top,0px))}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font-family:-apple-system,BlinkMacSystemFont,"SF Pro Display","SF Pro Text","Helvetica Neue",Helvetica,Arial,sans-serif;-webkit-font-smoothing:antialiased;line-height:1.5}
a{color:var(--blue);text-decoration:none}
a:focus-visible,button:focus-visible{outline:3px solid var(--blue);outline-offset:3px;border-radius:8px}
nav{position:sticky;top:env(safe-area-inset-top,0px);z-index:20;height:52px;display:flex;align-items:center;justify-content:space-between;padding:0 max(22px,calc((100% - 1000px)/2));background:var(--nav);backdrop-filter:saturate(180%) blur(20px);-webkit-backdrop-filter:saturate(180%) blur(20px);border-bottom:1px solid var(--line)}
nav strong{font-weight:600;font-size:17px}
nav div{display:flex;gap:24px;font-size:13px}
nav div a{color:var(--mute)} nav div a:hover{color:var(--ink)}
.hero{text-align:center;padding:96px 22px 88px;background:var(--bg)}
.hero p.k{font-size:21px;font-weight:600;margin:0 0 8px;color:var(--mute)}
.hero h1{font-size:clamp(44px,9vw,96px);line-height:1.04;letter-spacing:-.03em;font-weight:700;margin:0 auto;max-width:900px;background:linear-gradient(180deg,var(--hero-a),var(--hero-b));-webkit-background-clip:text;background-clip:text;color:transparent;animation:rise 1s cubic-bezier(.2,.7,.2,1) both}
.hero p.s{font-size:clamp(19px,2.6vw,28px);line-height:1.25;color:var(--mute);max-width:680px;margin:22px auto 0}
.btns{display:flex;gap:14px;justify-content:center;margin-top:32px;flex-wrap:wrap}
.btn{display:inline-block;padding:12px 24px;border-radius:980px;font-size:17px;background:var(--blue);color:var(--blue-ink)}
.btn.ghost{background:transparent;color:var(--blue);box-shadow:inset 0 0 0 1px var(--blue)}
@keyframes rise{from{opacity:0;transform:translateY(24px)}to{opacity:1;transform:none}}
section{padding:88px 22px}
.wrap{max-width:1000px;margin:0 auto}
h2{font-size:clamp(32px,5vw,56px);letter-spacing:-.025em;line-height:1.08;margin:0 0 14px;font-weight:700}
.lead{font-size:21px;color:var(--mute);max-width:640px;margin:0 0 48px}
.alt{background:var(--bg2)}
.facts{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:18px}
.fact{background:var(--card);border-radius:28px;padding:32px}
.fact b{display:block;font-size:28px;letter-spacing:-.02em;line-height:1.15;margin-bottom:6px}
.fact span{color:var(--mute);font-size:17px}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(280px,1fr));gap:18px}
.proj{background:var(--card);border-radius:28px;padding:36px 32px;display:flex;flex-direction:column;min-height:300px}
.proj h3{font-size:28px;letter-spacing:-.02em;margin:0 0 8px}
.proj p{color:var(--mute);margin:0 0 auto;font-size:17px}
.proj small{color:var(--mute);font-size:14px;display:block;margin:28px 0 10px}
.proj a{font-size:17px}
.proj a:hover{text-decoration:underline}
.tools{display:flex;gap:12px;flex-wrap:wrap}
.chip{background:var(--card);border-radius:980px;padding:10px 20px;font-size:17px}
.contact{text-align:center}
.contact .lead{margin:0 auto 32px}
footer{padding:28px 22px;text-align:center;font-size:12px;color:var(--mute);background:var(--bg2);border-top:1px solid var(--line)}
@media (prefers-reduced-motion:reduce){.hero h1{animation:none}html{scroll-behavior:auto}}
@media (max-width:560px){nav div{gap:16px}.hero{padding-top:64px}section{padding:64px 22px}}
</style>
</head>
<body>
<nav>
  <strong>Prashant</strong>
  <div><a href="#about">About</a><a href="#work">Work</a><a href="#tools">Toolkit</a><a href="#contact">Contact</a></div>
</nav>

<header class="hero">
  <p class="k">Data Science &amp; Data Analyst</p>
  <h1>Small, useful work over vague claims.</h1>
  <p class="s">I turn messy data into clear answers, from Gurugram, Haryana.</p>
  <div class="btns">
    <a class="btn" href="#work">See my work</a>
    <a class="btn ghost" href="https://github.com/prashantrajput88">GitHub</a>
  </div>
</header>

<section id="about" class="alt">
  <div class="wrap">
    <h2>About</h2>
    <p class="lead">I analyse data and build models, and I keep the results simple enough to act on.</p>
    <div class="facts">
      <div class="fact"><b>Gurugram</b><span>Haryana, India</span></div>
      <div class="fact"><b>Floor and Furnishing</b><span>Where I work today</span></div>
      <div class="fact"><b>Data Science</b><span>Analysis and machine learning</span></div>
    </div>
  </div>
</section>

<section id="work">
  <div class="wrap">
    <h2>Selected work</h2>
    <p class="lead">Three projects from my GitHub, each one a Jupyter Notebook.</p>
    <div class="grid">
      <article class="proj"><h3>Py-python</h3><p>Python practice and analysis notebooks.</p><small>Jupyter Notebook</small><a href="https://github.com/prashantrajput88/Py-python">View on GitHub</a></article>
      <article class="proj"><h3>statistics</h3><p>Statistics concepts worked through in code.</p><small>Jupyter Notebook</small><a href="https://github.com/prashantrajput88/statistics">View on GitHub</a></article>
      <article class="proj"><h3>ML</h3><p>Machine learning experiments and models.</p><small>Jupyter Notebook</small><a href="https://github.com/prashantrajput88/ML">View on GitHub</a></article>
    </div>
  </div>
</section>

<section id="tools" class="alt">
  <div class="wrap">
    <h2>Toolkit</h2>
    <p class="lead">What I build with.</p>
    <div class="tools"><span class="chip">Jupyter Notebook</span></div>
  </div>
</section>

<section id="contact" class="contact">
  <div class="wrap">
    <h2>Let’s work together.</h2>
    <p class="lead">Open to freelance development and consulting projects.</p>
    <a class="btn" href="https://github.com/prashantrajput88">Visit my GitHub</a>
  </div>
</section>

<footer>© 2026 Prashant. All rights reserved.</footer>
</body>
</html>
