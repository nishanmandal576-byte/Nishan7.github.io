<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="description" content="Nishan Mandal — CSIT student, aspiring software developer and technology enthusiast." />
  <title>Nishan Mandal | Developer Portfolio</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=DM+Mono:wght@400;500&family=Manrope:wght@400;500;600;700;800&display=swap" rel="stylesheet">
  <style>
    :root{--bg:#080b0a;--panel:#101613;--panel2:#141c17;--text:#edf5ef;--muted:#98a69c;--green:#b7ff5a;--line:rgba(183,255,90,.16);--mono:"DM Mono",monospace;--sans:"Manrope",sans-serif}
    *{box-sizing:border-box;margin:0;padding:0}
    html{scroll-behavior:smooth}
    body{background:var(--bg);color:var(--text);font-family:var(--sans);line-height:1.6;overflow-x:hidden}
    a{color:inherit;text-decoration:none}
    .noise{position:fixed;inset:0;pointer-events:none;opacity:.035;z-index:5;background-image:url("data:image/svg+xml,%3Csvg viewBox='0 0 180 180' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='.9' numOctaves='3' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)' opacity='.5'/%3E%3C/svg%3E")}
    .orb{position:absolute;width:480px;height:480px;border-radius:50%;background:#8be83c;filter:blur(170px);opacity:.09;pointer-events:none;top:30px;right:-170px}
    .wrap{width:min(1120px,calc(100% - 48px));margin:auto}
    header{height:82px;display:flex;align-items:center;justify-content:space-between;border-bottom:1px solid rgba(255,255,255,.07);position:relative;z-index:10}
    .logo{font:500 15px var(--mono);letter-spacing:-.5px}.logo span{color:var(--green)}
    nav{display:flex;gap:30px;color:#b4c0b7;font-size:12px}
    nav a:hover,.text-link:hover{color:var(--green)}
    .nav-cta{border:1px solid var(--line);padding:10px 15px;border-radius:4px;color:var(--green);font:11px var(--mono)}
    .hero{min-height:690px;display:grid;grid-template-columns:1.3fr .7fr;align-items:center;gap:40px;position:relative;padding:90px 0 105px}
    .eyebrow{font:11px var(--mono);letter-spacing:2px;text-transform:uppercase;color:var(--green);display:flex;align-items:center;gap:10px}
    .eyebrow:before{content:"";width:25px;height:1px;background:var(--green)}
    h1{font-size:clamp(52px,8vw,92px);line-height:.99;letter-spacing:-6px;margin:25px 0 24px;font-weight:800}
    h1 .accent{color:var(--green)}
    .hero-copy{max-width:560px;color:var(--muted);font-size:15px;line-height:1.9}
    .actions{display:flex;gap:13px;margin-top:34px;flex-wrap:wrap}
    .btn{display:inline-flex;align-items:center;gap:12px;padding:14px 19px;border-radius:4px;font-size:12px;font-weight:800;transition:.2s}
    .btn-primary{background:var(--green);color:#10150d}.btn-primary:hover{transform:translateY(-3px);box-shadow:0 10px 35px #b7ff5a22}
    .btn-ghost{border:1px solid #354039;color:#e4eee6}.btn-ghost:hover{border-color:var(--green);color:var(--green)}
    .hero-card{border:1px solid var(--line);background:linear-gradient(145deg,#172019,#0c110e);padding:24px;border-radius:8px;position:relative;box-shadow:0 25px 80px #0008}
    .hero-card:before{content:"";position:absolute;inset:10px;border:1px solid #ffffff08;border-radius:4px;pointer-events:none}
    .card-top{display:flex;justify-content:space-between;color:var(--muted);font:10px var(--mono);margin-bottom:34px}
    .avatar{height:170px;border-radius:5px;background:radial-gradient(circle at 50% 30%,#314c25,#17251a 55%,#101612);display:grid;place-items:center;font-size:72px;color:var(--green);font-weight:800;letter-spacing:-8px;border:1px solid #ffffff0d}
    .card-name{font-size:22px;font-weight:800;margin-top:20px}.card-role{font:11px var(--mono);color:var(--green);margin-top:3px}
    .card-bottom{display:flex;justify-content:space-between;margin-top:25px;padding-top:18px;border-top:1px solid #ffffff12;color:var(--muted);font:10px var(--mono)}
    .status{display:inline-flex;align-items:center;gap:8px}.dot{height:7px;width:7px;border-radius:50%;background:var(--green);box-shadow:0 0 12px var(--green)}
    .scroll{position:absolute;bottom:30px;left:0;color:#6f7d73;font:10px var(--mono);letter-spacing:2px}
    section{padding:100px 0;border-top:1px solid rgba(255,255,255,.07)}
    .section-head{display:flex;justify-content:space-between;align-items:end;margin-bottom:42px;gap:20px}
    .kicker{font:10px var(--mono);letter-spacing:2px;color:var(--green);margin-bottom:12px}
    h2{font-size:clamp(32px,5vw,48px);line-height:1.1;letter-spacing:-2px}
    .section-note{color:var(--muted);font-size:12px;max-width:280px}
    .about-grid{display:grid;grid-template-columns:1fr 1fr;gap:70px}
    .about-text{color:var(--muted);font-size:14px;line-height:2}
    .about-text strong{color:var(--text)}
    .facts{display:grid;grid-template-columns:1fr 1fr;gap:12px}
    .fact{padding:19px;background:var(--panel);border:1px solid #ffffff0d;border-radius:5px}
    .fact small{font:10px var(--mono);color:var(--green);display:block;margin-bottom:8px}
    .fact b{font-size:13px}
    .skills{display:grid;grid-template-columns:repeat(4,1fr);gap:12px}
    .skill{padding:22px;background:var(--panel);border:1px solid #ffffff0d;border-radius:5px;min-height:125px;transition:.2s}
    .skill:hover{border-color:var(--line);transform:translateY(-4px)}
    .skill .num{font:10px var(--mono);color:var(--green)}
    .skill h3{font-size:15px;margin-top:20px}.skill p{font-size:11px;color:var(--muted);margin-top:4px}
    .projects{display:grid;grid-template-columns:repeat(2,1fr);gap:16px}
    .project{background:var(--panel);border:1px solid #ffffff0d;border-radius:6px;overflow:hidden}
    .project-art{height:185px;padding:20px;display:flex;align-items:end;position:relative;background:linear-gradient(135deg,#1c2b1d,#101713)}
    .project-art:before{content:"";position:absolute;width:160px;height:160px;border:1px solid #b7ff5a33;border-radius:50%;right:30px;top:-40px;box-shadow:0 0 0 20px #b7ff5a08,0 0 0 40px #b7ff5a05}
    .project-art span{font:10px var(--mono);color:var(--green);position:relative;z-index:1;letter-spacing:2px}
    .project:nth-child(2) .project-art{background:linear-gradient(135deg,#1a202d,#11151d)}
    .project:nth-child(2) .project-art:before{border-radius:8px;transform:rotate(25deg)}
    .project:nth-child(3) .project-art{background:linear-gradient(135deg,#2a2117,#17120d)}
    .project:nth-child(4) .project-art{background:linear-gradient(135deg,#19242a,#101719)}
    .project-body{padding:22px}.project-body h3{font-size:17px}.project-body p{font-size:12px;color:var(--muted);margin:8px 0 17px;line-height:1.8}
    .tags{display:flex;gap:7px;flex-wrap:wrap}.tag{font:9px var(--mono);color:#c0d0c4;border:1px solid #ffffff16;padding:5px 8px;border-radius:3px}
    .timeline{border-left:1px solid var(--line);margin-left:6px;padding-left:25px}.timeline-item{position:relative;padding:0 0 28px}.timeline-item:before{content:"";position:absolute;width:9px;height:9px;border-radius:50%;background:var(--green);left:-30px;top:6px;box-shadow:0 0 15px #b7ff5a66}
    .timeline-item small{font:10px var(--mono);color:var(--green)}.timeline-item h3{font-size:16px;margin:6px 0}.timeline-item p{font-size:12px;color:var(--muted)}
    .contact-box{background:linear-gradient(120deg,#172218,#0e1510);border:1px solid var(--line);padding:clamp(28px,6vw,60px);border-radius:8px;display:flex;justify-content:space-between;align-items:center;gap:30px}
    .contact-box h2{max-width:550px}.contact-box p{color:var(--muted);font-size:13px;margin-top:15px}
    footer{padding:28px 0;color:#718076;font:10px var(--mono);display:flex;justify-content:space-between;gap:15px}
    .text-link{color:var(--green);font:11px var(--mono)}
    @media(max-width:760px){.wrap{width:min(100% - 34px,560px)}header{height:70px}nav{display:none}.hero{grid-template-columns:1fr;padding:75px 0 95px;gap:42px;min-height:auto}h1{letter-spacing:-4px}.hero-card{max-width:390px}.scroll{bottom:25px}section{padding:75px 0}.about-grid{grid-template-columns:1fr;gap:30px}.skills{grid-template-columns:repeat(2,1fr)}.projects{grid-template-columns:1fr}.section-head{align-items:start;flex-direction:column}.contact-box{align-items:flex-start;flex-direction:column}footer{flex-direction:column}}
    @media(max-width:390px){.skills{grid-template-columns:1fr 1fr}.fact{padding:14px}h1{font-size:51px}}
  </style>
</head>
<body>
  <div class="noise"></div><div class="orb"></div>
  <div class="wrap">
    <header>
      <a class="logo" href="#home">NISHAN<span>.</span>DEV</a>
      <nav><a href="#about">About</a><a href="#skills">Skills</a><a href="#projects">Projects</a><a href="#journey">Journey</a></nav>
      <a class="nav-cta" href="#contact">LET'S TALK ↗</a>
    </header>

    <main>
      <section class="hero" id="home" style="border:0;padding-top:70px">
        <div>
          <div class="eyebrow">CSIT STUDENT · FUTURE DEVELOPER</div>
          <h1>Building<br>ideas into<br><span class="accent">reality.</span></h1>
          <p class="hero-copy">Hey, I'm Nishan — a computer science student exploring the world of programming, technology and creative problem-solving. I'm learning one line of code at a time.</p>
          <div class="actions">
            <a class="btn btn-primary" href="#projects">EXPLORE MY WORK <span>↗</span></a>
            <a class="btn btn-ghost" href="#contact">GET IN TOUCH</a>
          </div>
        </div>
        <div class="hero-card">
          <div class="card-top"><span>PERSONAL PROFILE / 001</span><span>2026—</span></div>
          <div class="avatar">NM</div>
          <div class="card-name">Nishan Mandal</div>
          <div class="card-role">ASPIRING SOFTWARE DEVELOPER</div>
          <div class="card-bottom"><span class="status"><i class="dot"></i> OPEN TO LEARNING</span><span>NEPAL 🇳🇵</span></div>
        </div>
        <div class="scroll">SCROLL TO EXPLORE ↓</div>
      </section>

      <section id="about">
        <div class="section-head"><div><div class="kicker">01 / WHO I AM</div><h2>A curious mind.<br>A builder in progress.</h2></div><p class="section-note">Learning today. Creating tomorrow. Improving every day.</p></div>
        <div class="about-grid">
          <p class="about-text">I'm a <strong>BSc CSIT student</strong> with a growing interest in software development and modern technology. I'm at the beginning of my developer journey, building strong fundamentals and turning what I learn into practical projects.<br><br>I believe consistency beats shortcuts. My goal is to become a skilled developer, work on meaningful products and keep pushing my limits.</p>
          <div class="facts">
            <div class="fact"><small>01 / EDUCATION</small><b>BSc CSIT</b></div>
            <div class="fact"><small>02 / BASE</small><b>Nepal</b></div>
            <div class="fact"><small>03 / FOCUS</small><b>Programming</b></div>
            <div class="fact"><small>04 / MINDSET</small><b>Always learning</b></div>
          </div>
        </div>
      </section>

      <section id="skills">
        <div class="section-head"><div><div class="kicker">02 / MY TOOLKIT</div><h2>Skills I'm building.</h2></div><p class="section-note">A growing toolkit. I'll keep updating this as I learn and build.</p></div>
        <div class="skills">
          <div class="skill"><span class="num">01 / CORE</span><h3>C Programming</h3><p>Programming fundamentals</p></div>
          <div class="skill"><span class="num">02 / WEB</span><h3>HTML</h3><p>Web page structure</p></div>
          <div class="skill"><span class="num">03 / WEB</span><h3>CSS</h3><p>Styling and layouts</p></div>
          <div class="skill"><span class="num">04 / TOOLS</span><h3>Git & GitHub</h3><p>Version control basics</p></div>
        </div>
      </section>

      <section id="projects">
        <div class="section-head"><div><div class="kicker">03 / SELECTED WORK</div><h2>Things I'm creating.</h2></div><p class="section-note">Replace these sample project cards with your real work as you complete it.</p></div>
        <div class="projects">
          <article class="project"><div class="project-art"><span>PROJECT / 001</span></div><div class="project-body"><h3>Student Result System</h3><p>A beginner C programming project to calculate marks, percentage, grade and student results.</p><div class="tags"><span class="tag">C</span><span class="tag">CONDITIONALS</span><span class="tag">LOGIC</span></div></div></article>
          <article class="project"><div class="project-art"><span>PROJECT / 002</span></div><div class="project-body"><h3>Restaurant Menu Program</h3><p>A menu-driven program where users can browse dishes, select items and calculate a total bill.</p><div class="tags"><span class="tag">C</span><span class="tag">LOOPS</span><span class="tag">SWITCH</span></div></div></article>
          <article class="project"><div class="project-art"><span>PROJECT / 003</span></div><div class="project-body"><h3>Personal Portfolio</h3><p>This responsive portfolio website — a place to present my journey, skills and future projects.</p><div class="tags"><span class="tag">HTML</span><span class="tag">CSS</span><span class="tag">RESPONSIVE</span></div></div></article>
          <article class="project"><div class="project-art"><span>PROJECT / 004</span></div><div class="project-body"><h3>Next project coming soon</h3><p>I'm learning, experimenting and preparing to build more useful projects. Watch this space.</p><div class="tags"><span class="tag">IN PROGRESS</span><span class="tag">BUILDING</span></div></div></article>
        </div>
      </section>

      <section id="journey">
        <div class="section-head"><div><div class="kicker">04 / THE JOURNEY</div><h2>Where it begins.</h2></div><p class="section-note">Every expert was once a beginner.</p></div>
        <div class="timeline">
          <div class="timeline-item"><small>2026 — PRESENT</small><h3>BSc CSIT Student</h3><p>Studying computer science and strengthening programming fundamentals.</p></div>
          <div class="timeline-item"><small>CURRENT FOCUS</small><h3>Learning by building</h3><p>Practising C, learning web development and creating small projects.</p></div>
          <div class="timeline-item"><small>NEXT MILESTONE</small><h3>Become a better developer</h3><p>Build real-world projects, contribute to GitHub and grow through experience.</p></div>
        </div>
      </section>

      <section id="contact">
        <div class="contact-box">
          <div><div class="kicker">05 / HAVE A PROJECT IN MIND?</div><h2>Let's make something<br><span style="color:var(--green)">great together.</span></h2><p>Have an idea, opportunity or just want to connect? My inbox is open.</p></div>
          <a class="btn btn-primary" href="mailto:your-email@example.com">EMAIL ME ↗</a>
        </div>
      </section>
    </main>
    <footer><span>© 2026 NISHAN MANDAL. BUILT WITH CURIOSITY.</span><span>DESIGNED & DEVELOPED BY NISHAN.</span></footer>
  </div>
</body>
</html>