# as2343472-byte.github.in
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>RideTribe – Connect. Ride. Explore.</title>
<link rel="preconnect" href="https://fonts.googleapis.com"/>
<link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet"/>
<style>
  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  :root {
    --black:   #111010;
    --charcoal:#1C1E22;
    --amber:   #E8711A;
    --amber-lt:#F5933A;
    --green:   #2A4D1E;
    --cream:   #F6F1EA;
    --slate:   #3D4A5C;
    --muted:   #7A8491;
    --white:   #FFFFFF;
    --card-bg: #F9F6F2;
  }

  html { scroll-behavior: smooth; }

  body {
    font-family: 'Inter', sans-serif;
    background: var(--white);
    color: var(--charcoal);
    overflow-x: hidden;
  }

  /* ── NAVBAR ── */
  nav {
    position: fixed; top: 0; left: 0; right: 0; z-index: 100;
    display: flex; align-items: center; justify-content: space-between;
    padding: 0 5%; height: 68px;
    background: rgba(17,16,16,0.92);
    backdrop-filter: blur(12px);
    border-bottom: 1px solid rgba(255,255,255,0.06);
  }

  .logo {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 2rem; letter-spacing: 2px; color: var(--white);
  }
  .logo span { color: var(--amber); }

  .nav-links { display: flex; gap: 2rem; list-style: none; }
  .nav-links a {
    color: rgba(255,255,255,0.75); text-decoration: none;
    font-size: 0.85rem; font-weight: 500; letter-spacing: 0.5px;
    transition: color 0.2s;
  }
  .nav-links a:hover { color: var(--amber); }

  .nav-cta {
    background: var(--amber); color: var(--white);
    border: none; padding: 10px 22px;
    font-family: 'Inter', sans-serif; font-size: 0.85rem; font-weight: 600;
    cursor: pointer; letter-spacing: 0.5px;
    transition: background 0.2s;
  }
  .nav-cta:hover { background: var(--amber-lt); }

  /* ── HERO ── */
  #hero {
    min-height: 100vh;
    background: var(--black);
    display: flex; align-items: center;
    position: relative; overflow: hidden;
    padding: 0 5%;
  }

  .hero-bg {
    position: absolute; inset: 0;
    background:
      radial-gradient(ellipse 80% 60% at 70% 50%, rgba(232,113,26,0.12) 0%, transparent 70%),
      radial-gradient(ellipse 50% 80% at 20% 80%, rgba(42,77,30,0.18) 0%, transparent 60%);
  }

  /* road SVG */
  .road-svg {
    position: absolute; right: 0; top: 0; bottom: 0;
    width: 55%; height: 100%; opacity: 0.18;
  }
  .road-path {
    stroke: var(--amber); stroke-width: 2.5;
    fill: none; stroke-dasharray: 2000; stroke-dashoffset: 2000;
    animation: drawRoad 2.8s ease forwards 0.5s;
  }
  @keyframes drawRoad {
    to { stroke-dashoffset: 0; }
  }

  .hero-content {
    position: relative; z-index: 2;
    max-width: 600px;
  }

  .hero-eyebrow {
    display: inline-flex; align-items: center; gap: 8px;
    background: rgba(232,113,26,0.15); border: 1px solid rgba(232,113,26,0.3);
    color: var(--amber); font-size: 0.72rem; font-weight: 600;
    letter-spacing: 2px; text-transform: uppercase;
    padding: 6px 14px; margin-bottom: 1.5rem;
  }
  .dot { width: 6px; height: 6px; border-radius: 50%; background: var(--amber); animation: pulse 1.6s infinite; }
  @keyframes pulse { 0%,100% { opacity:1; } 50% { opacity:0.3; } }

  .hero h1 {
    font-family: 'Bebas Neue', sans-serif;
    font-size: clamp(3.5rem, 8vw, 6.5rem);
    line-height: 0.95; letter-spacing: 1px;
    color: var(--white);
    margin-bottom: 1.5rem;
  }
  .hero h1 .accent { color: var(--amber); }

  .hero p {
    color: rgba(255,255,255,0.65);
    font-size: 1.05rem; line-height: 1.75;
    max-width: 480px; margin-bottom: 2.5rem;
  }

  .hero-btns { display: flex; gap: 1rem; flex-wrap: wrap; }

  .btn-primary {
    background: var(--amber); color: var(--white);
    padding: 14px 32px; border: none; cursor: pointer;
    font-family: 'Inter', sans-serif; font-size: 0.9rem; font-weight: 700;
    letter-spacing: 0.5px; transition: background 0.2s, transform 0.15s;
  }
  .btn-primary:hover { background: var(--amber-lt); transform: translateY(-1px); }

  .btn-outline {
    background: transparent; color: var(--white);
    padding: 14px 32px; border: 1px solid rgba(255,255,255,0.3); cursor: pointer;
    font-family: 'Inter', sans-serif; font-size: 0.9rem; font-weight: 600;
    letter-spacing: 0.5px; transition: border-color 0.2s, color 0.2s;
  }
  .btn-outline:hover { border-color: var(--amber); color: var(--amber); }

  /* ── STATS STRIP ── */
  #stats {
    background: var(--amber);
    padding: 1.4rem 5%;
    display: grid; grid-template-columns: repeat(4,1fr);
    gap: 1rem;
  }

  .stat {
    text-align: center; color: var(--white);
    border-right: 1px solid rgba(255,255,255,0.2);
  }
  .stat:last-child { border-right: none; }

  .stat-number {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 2.4rem; letter-spacing: 1px; display: block;
  }
  .stat-label {
    font-size: 0.72rem; text-transform: uppercase; letter-spacing: 1.5px;
    opacity: 0.85; font-weight: 600;
  }

  /* ── SECTION COMMON ── */
  section { padding: 6rem 5%; }

  .section-tag {
    font-size: 0.72rem; text-transform: uppercase; letter-spacing: 2px;
    font-weight: 700; color: var(--amber); margin-bottom: 0.75rem;
  }

  .section-title {
    font-family: 'Bebas Neue', sans-serif;
    font-size: clamp(2.2rem, 4vw, 3.4rem);
    line-height: 1; letter-spacing: 1px;
    color: var(--charcoal); margin-bottom: 1rem;
  }

  .section-sub {
    color: var(--muted); font-size: 1rem; line-height: 1.7;
    max-width: 520px; margin-bottom: 3rem;
  }

  /* ── FEATURES ── */
  #features { background: var(--cream); }

  .features-header { max-width: 600px; margin-bottom: 3.5rem; }

  .features-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 2px;
  }

  .feature-card {
    background: var(--white);
    padding: 2.4rem 2rem;
    transition: background 0.25s;
    position: relative; overflow: hidden;
  }
  .feature-card::after {
    content: '';
    position: absolute; bottom: 0; left: 0;
    width: 0; height: 3px; background: var(--amber);
    transition: width 0.35s;
  }
  .feature-card:hover::after { width: 100%; }
  .feature-card:hover { background: var(--card-bg); }

  .feat-icon {
    width: 48px; height: 48px; margin-bottom: 1.4rem;
    display: flex; align-items: center; justify-content: center;
    background: rgba(232,113,26,0.1);
    border-radius: 2px;
  }
  .feat-icon svg { width: 24px; height: 24px; stroke: var(--amber); }

  .feature-card h3 {
    font-size: 1.05rem; font-weight: 700; margin-bottom: 0.6rem;
    color: var(--charcoal);
  }
  .feature-card p {
    font-size: 0.88rem; line-height: 1.65; color: var(--muted);
  }

  /* ── HOW IT WORKS ── */
  #how {
    background: var(--charcoal);
    position: relative; overflow: hidden;
  }
  #how::before {
    content: 'RIDE';
    position: absolute; right: -2rem; top: 50%; transform: translateY(-50%);
    font-family: 'Bebas Neue', sans-serif; font-size: 20rem; line-height: 1;
    color: rgba(255,255,255,0.03); pointer-events: none;
  }

  #how .section-title { color: var(--white); }
  #how .section-sub { color: rgba(255,255,255,0.5); }

  .steps {
    display: grid; grid-template-columns: repeat(3, 1fr);
    gap: 3rem; position: relative; z-index: 1;
  }

  .step { position: relative; }

  .step-num {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 5rem; line-height: 1;
    color: rgba(232,113,26,0.2); margin-bottom: 0.5rem;
    display: block;
  }

  .step h3 {
    font-size: 1.1rem; font-weight: 700; color: var(--white);
    margin-bottom: 0.75rem;
  }
  .step p { font-size: 0.9rem; line-height: 1.7; color: rgba(255,255,255,0.5); }

  .step-connector {
    position: absolute; top: 2.5rem; right: -1.5rem;
    width: 3rem; height: 1px; background: rgba(232,113,26,0.3);
  }
  .step:last-child .step-connector { display: none; }

  /* ── DESTINATIONS ── */
  #destinations { background: var(--white); }

  .dest-grid {
    display: grid;
    grid-template-columns: 2fr 1fr 1fr;
    grid-template-rows: 240px 240px;
    gap: 12px;
  }

  .dest-card {
    position: relative; overflow: hidden; cursor: pointer;
  }
  .dest-card.big { grid-row: 1 / 3; }

  .dest-bg {
    width: 100%; height: 100%;
    background-size: cover; background-position: center;
    transition: transform 0.5s;
  }
  .dest-card:hover .dest-bg { transform: scale(1.06); }

  /* SVG placeholder backgrounds */
  .bg-mountain {
    background: linear-gradient(160deg, #1a2a1a 0%, #2d4a1e 30%, #4a6b35 60%, #7a9c52 80%, #b5c98a 100%);
  }
  .bg-highway {
    background: linear-gradient(180deg, #87CEEB 0%, #98b8d4 40%, #555 50%, #444 55%, #888 60%, #6a7a5a 70%, #4a5a3a 100%);
  }
  .bg-coastal {
    background: linear-gradient(160deg, #1a3a5c 0%, #2a6a8c 40%, #3a9abc 70%, #c4a882 85%, #8a7a6a 100%);
  }
  .bg-desert {
    background: linear-gradient(160deg, #8B5E3C 0%, #C4874E 40%, #E8B87A 70%, #F5D4A0 85%, #87CEEB 100%);
  }
  .bg-forest {
    background: linear-gradient(180deg, #1a3a1a 0%, #2d5a2d 30%, #4a7a4a 60%, #6aaa6a 80%);
  }

  .dest-overlay {
    position: absolute; inset: 0;
    background: linear-gradient(to top, rgba(0,0,0,0.75) 0%, transparent 55%);
    padding: 1.5rem;
    display: flex; flex-direction: column; justify-content: flex-end;
  }

  .dest-tag {
    background: var(--amber); color: var(--white);
    font-size: 0.62rem; font-weight: 700; letter-spacing: 1.5px;
    text-transform: uppercase; padding: 3px 8px;
    width: fit-content; margin-bottom: 0.5rem;
  }

  .dest-name {
    color: var(--white); font-size: 1.15rem; font-weight: 700; margin-bottom: 0.25rem;
  }
  .dest-card.big .dest-name { font-size: 1.5rem; }

  .dest-meta {
    color: rgba(255,255,255,0.7); font-size: 0.78rem;
    display: flex; gap: 1rem; align-items: center;
  }

  /* ── BUDGET / PLANNER ── */
  #planner { background: var(--cream); }

  .planner-inner {
    display: grid; grid-template-columns: 1fr 1fr; gap: 5rem; align-items: center;
  }

  .budget-card {
    background: var(--charcoal); padding: 2.5rem;
    position: relative;
  }

  .budget-card::before {
    content: ''; position: absolute;
    top: 0; left: 0; right: 0; height: 3px;
    background: var(--amber);
  }

  .budget-row {
    display: flex; justify-content: space-between; align-items: center;
    padding: 1rem 0; border-bottom: 1px solid rgba(255,255,255,0.07);
    font-size: 0.88rem;
  }
  .budget-row:last-child { border-bottom: none; }
  .budget-label { color: rgba(255,255,255,0.6); }
  .budget-value { color: var(--white); font-weight: 600; font-family: 'Inter', monospace; }
  .budget-value.total { color: var(--amber); font-size: 1.1rem; }

  .budget-title {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 1.3rem; letter-spacing: 1px; color: var(--white);
    margin-bottom: 1.5rem; display: flex; align-items: center; gap: 0.75rem;
  }

  .route-badge {
    background: rgba(232,113,26,0.15);
    border: 1px solid rgba(232,113,26,0.3);
    color: var(--amber); font-size: 0.62rem; font-weight: 700;
    letter-spacing: 1px; text-transform: uppercase;
    padding: 3px 8px; font-family: 'Inter', monospace;
  }

  /* ── COMMUNITY ── */
  #community { background: var(--white); }

  .community-grid {
    display: grid; grid-template-columns: repeat(3,1fr); gap: 1.5rem;
  }

  .community-card {
    border: 1px solid #EAEAEA;
    padding: 2rem; transition: border-color 0.2s, box-shadow 0.2s;
  }
  .community-card:hover {
    border-color: var(--amber);
    box-shadow: 0 8px 32px rgba(232,113,26,0.1);
  }

  .comm-avatar-row {
    display: flex; margin-bottom: 1.25rem;
  }
  .comm-avatar {
    width: 36px; height: 36px; border-radius: 50%;
    border: 2px solid var(--white); margin-right: -10px;
    display: flex; align-items: center; justify-content: center;
    font-size: 0.8rem; font-weight: 700; color: var(--white);
  }

  .comm-name { font-weight: 700; font-size: 1rem; margin-bottom: 0.35rem; }
  .comm-desc { font-size: 0.84rem; color: var(--muted); line-height: 1.6; margin-bottom: 1.25rem; }

  .comm-meta {
    display: flex; gap: 1.25rem;
    font-size: 0.75rem; color: var(--muted); font-weight: 500;
  }
  .comm-meta span { display: flex; align-items: center; gap: 4px; }

  /* ── SAFETY ── */
  #safety {
    background: var(--green);
    padding: 4rem 5%;
    display: flex; align-items: center; gap: 5%;
    flex-wrap: wrap;
  }

  .safety-left { flex: 1; min-width: 260px; }
  .safety-left .section-title { color: var(--white); font-size: 2.4rem; }
  .safety-left p { color: rgba(255,255,255,0.65); font-size: 0.95rem; line-height: 1.7; margin-top: 1rem; }

  .safety-right {
    flex: 2; min-width: 300px;
    display: grid; grid-template-columns: 1fr 1fr; gap: 1rem;
  }

  .safety-item {
    background: rgba(255,255,255,0.07);
    border: 1px solid rgba(255,255,255,0.1);
    padding: 1.4rem;
    display: flex; gap: 0.9rem; align-items: flex-start;
  }
  .safety-item svg { width: 20px; height: 20px; stroke: #7FCF6B; flex-shrink: 0; margin-top: 2px; }
  .safety-item h4 { font-size: 0.9rem; font-weight: 700; color: var(--white); margin-bottom: 0.2rem; }
  .safety-item p { font-size: 0.78rem; color: rgba(255,255,255,0.5); line-height: 1.55; }

  /* ── CTA ── */
  #cta {
    background: var(--black); text-align: center;
    padding: 7rem 5%;
    position: relative; overflow: hidden;
  }
  #cta::before {
    content: '';
    position: absolute; inset: 0;
    background: radial-gradient(ellipse 70% 70% at 50% 50%, rgba(232,113,26,0.1) 0%, transparent 70%);
  }

  #cta .section-title { color: var(--white); font-size: clamp(2.5rem, 5vw, 4rem); margin: 0 auto 1rem; position: relative; z-index: 1; }
  #cta p { color: rgba(255,255,255,0.55); max-width: 480px; margin: 0 auto 2.5rem; position: relative; z-index: 1; }
  #cta .hero-btns { justify-content: center; position: relative; z-index: 1; }

  /* ── FOOTER ── */
  footer {
    background: #0A0A0A;
    padding: 3rem 5% 2rem;
    border-top: 1px solid rgba(255,255,255,0.06);
  }

  .footer-top {
    display: flex; justify-content: space-between; align-items: flex-start;
    flex-wrap: wrap; gap: 2rem; margin-bottom: 2.5rem;
  }

  .footer-brand { max-width: 280px; }
  .footer-brand .logo { font-size: 1.8rem; display: block; margin-bottom: 0.75rem; }
  .footer-brand p { color: rgba(255,255,255,0.4); font-size: 0.82rem; line-height: 1.65; }

  .footer-links h4 {
    color: var(--white); font-size: 0.78rem; text-transform: uppercase;
    letter-spacing: 1.5px; font-weight: 700; margin-bottom: 1rem;
  }
  .footer-links ul { list-style: none; }
  .footer-links li { margin-bottom: 0.6rem; }
  .footer-links a { color: rgba(255,255,255,0.4); font-size: 0.83rem; text-decoration: none; transition: color 0.2s; }
  .footer-links a:hover { color: var(--amber); }

  .footer-bottom {
    border-top: 1px solid rgba(255,255,255,0.06); padding-top: 1.5rem;
    display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 1rem;
  }
  .footer-bottom p { color: rgba(255,255,255,0.3); font-size: 0.78rem; }

  .social-row { display: flex; gap: 0.75rem; }
  .social-btn {
    width: 34px; height: 34px; border: 1px solid rgba(255,255,255,0.1);
    display: flex; align-items: center; justify-content: center;
    cursor: pointer; transition: border-color 0.2s;
  }
  .social-btn:hover { border-color: var(--amber); }
  .social-btn svg { width: 14px; height: 14px; stroke: rgba(255,255,255,0.5); }

  /* ── RESPONSIVE ── */
  @media(max-width: 900px) {
    .features-grid { grid-template-columns: 1fr 1fr; }
    .steps { grid-template-columns: 1fr; gap: 2.5rem; }
    .step-connector { display: none; }
    .dest-grid { grid-template-columns: 1fr 1fr; grid-template-rows: auto; }
    .dest-card.big { grid-row: auto; }
    .planner-inner { grid-template-columns: 1fr; gap: 2.5rem; }
    .community-grid { grid-template-columns: 1fr; }
    #stats { grid-template-columns: 2fr 2fr; }
    .safety-right { grid-template-columns: 1fr; }
  }

  @media(max-width: 600px) {
    .features-grid { grid-template-columns: 1fr; }
    nav .nav-links { display: none; }
    .dest-grid { grid-template-columns: 1fr; }
    #stats { grid-template-columns: 1fr 1fr; }
    .footer-top { flex-direction: column; }
  }
</style>
</head>
<body>

<!-- NAV -->
<nav>
  <div class="logo">Ride<span>Tribe</span></div>
  <ul class="nav-links">
    <li><a href="#features">Features</a></li>
    <li><a href="#destinations">Destinations</a></li>
    <li><a href="#community">Communities</a></li>
    <li><a href="#planner">Trip Planner</a></li>
    <li><a href="#safety">Safety</a></li>
  </ul>
  <button class="nav-cta">Join Free</button>
</nav>

<!-- HERO -->
<section id="hero">
  <div class="hero-bg"></div>

  <!-- animated road lines -->
  <svg class="road-svg" viewBox="0 0 600 900" preserveAspectRatio="none" aria-hidden="true">
    <!-- winding road path -->
    <path class="road-path" d="M 580 900 C 560 800, 500 780, 480 700
      C 460 620, 520 600, 510 520
      C 500 440, 400 420, 380 340
      C 360 260, 440 220, 420 150
      C 400 80, 300 60, 280 0" stroke-width="3"/>
    <!-- secondary thinner path -->
    <path class="road-path" d="M 560 900 C 540 800, 480 780, 460 700
      C 440 620, 500 600, 490 520
      C 480 440, 380 420, 360 340
      C 340 260, 420 220, 400 150
      C 380 80, 280 60, 260 0" stroke-width="1" stroke-opacity="0.5" style="animation-delay:0.8s"/>
    <!-- waypoint dots -->
    <circle cx="480" cy="700" r="5" fill="#E8711A" opacity="0" style="animation: fadeIn 0.3s ease forwards 2s">
      <animate attributeName="opacity" values="0;1" dur="0.3s" begin="2s" fill="freeze"/>
    </circle>
    <circle cx="380" cy="340" r="5" fill="#E8711A" opacity="0">
      <animate attributeName="opacity" values="0;1" dur="0.3s" begin="2.4s" fill="freeze"/>
    </circle>
    <circle cx="280" cy="0" r="5" fill="#E8711A" opacity="0">
      <animate attributeName="opacity" values="0;1" dur="0.3s" begin="2.8s" fill="freeze"/>
    </circle>
  </svg>

  <div class="hero-content">
    <div class="hero-eyebrow">
      <span class="dot"></span>
      India's Biker Community Platform
    </div>
    <h1>WHERE EVERY<br/><span class="accent">ROAD</span><br/>TELLS A STORY</h1>
    <p>Connect with riders who share your passion. Plan epic bike trips, discover breathtaking routes, find safe stays, and split every rupee with your tribe.</p>
    <div class="hero-btns">
      <button class="btn-primary">Start Riding Together →</button>
      <button class="btn-outline">Explore Routes</button>
    </div>
  </div>
</section>

<!-- STATS -->
<div id="stats">
  <div class="stat">
    <span class="stat-number">48K+</span>
    <span class="stat-label">Active Riders</span>
  </div>
  <div class="stat">
    <span class="stat-number">1,200+</span>
    <span class="stat-label">Communities</span>
  </div>
  <div class="stat">
    <span class="stat-number">860+</span>
    <span class="stat-label">Mapped Routes</span>
  </div>
  <div class="stat">
    <span class="stat-number">320+</span>
    <span class="stat-label">Verified Stays</span>
  </div>
</div>

<!-- FEATURES -->
<section id="features">
  <div class="features-header">
    <div class="section-tag">Everything You Need</div>
    <h2 class="section-title">BUILT FOR RIDERS<br/>BY RIDERS</h2>
    <p class="section-sub">From planning a weekend Ghat ride to a 3-week Himalayan expedition — RideTribe gives you every tool for the journey ahead.</p>
  </div>

  <div class="features-grid">

    <div class="feature-card">
      <div class="feat-icon">
        <svg viewBox="0 0 24 24" fill="none" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">
          <path d="M17 21v-2a4 4 0 00-4-4H5a4 4 0 00-4 4v2"/><circle cx="9" cy="7" r="4"/>
          <path d="M23 21v-2a4 4 0 00-3-3.87"/><path d="M16 3.13a4 4 0 010 7.75"/>
        </svg>
      </div>
      <h3>Rider Communities</h3>
      <p>Create or join groups based on your region, bike model, or riding style. Plan group rides, vote on routes, and share trip reports.</p>
    </div>

    <div class="feature-card">
      <div class="feat-icon">
        <svg viewBox="0 0 24 24" fill="none" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">
          <circle cx="11" cy="11" r="8"/><line x1="21" y1="21" x2="16.65" y2="16.65"/>
          <line x1="11" y1="8" x2="11" y2="14"/><line x1="8" y1="11" x2="14" y2="11"/>
        </svg>
      </div>
      <h3>Viewpoints & Scenic Spots</h3>
      <p>Discover community-tagged viewpoints, photo spots, and off-the-map gems along your planned route — rated by real riders.</p>
    </div>

    <div class="feature-card">
      <div class="feat-icon">
        <svg viewBox="0 0 24 24" fill="none" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">
          <path d="M3 9l9-7 9 7v11a2 2 0 01-2 2H5a2 2 0 01-2-2z"/>
          <polyline points="9 22 9 12 15 12 15 22"/>
        </svg>
      </div>
      <h3>Hotels & Homestays</h3>
      <p>Find biker-friendly hotels, homestays, and dhabas — filtered by budget, road access, and rider reviews. Book directly within the app.</p>
    </div>

    <div class="feature-card">
      <div class="feat-icon">
        <svg viewBox="0 0 24 24" fill="none" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">
          <path d="M12 22s-8-4.5-8-11.8A8 8 0 0112 2a8 8 0 018 8.2c0 7.3-8 11.8-8 11.8z"/>
          <circle cx="12" cy="10" r="3"/>
        </svg>
      </div>
      <h3>Route Planning & Maps</h3>
      <p>Draw your route, pin fuel stops, highlight altitude zones, and get turn-by-turn guidance that works even in low-signal mountain areas.</p>
    </div>

    <div class="feature-card">
      <div class="feat-icon">
        <svg viewBox="0 0 24 24" fill="none" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">
          <polygon points="12 2 15.09 8.26 22 9.27 17 14.14 18.18 21.02 12 17.77 5.82 21.02 7 14.14 2 9.27 8.91 8.26 12 2"/>
        </svg>
      </div>
      <h3>Night Camping Spots</h3>
      <p>Access a curated database of verified safe camping sites — with fire facilities, water sources, and community safety scores.</p>
    </div>

    <div class="feature-card">
      <div class="feat-icon">
        <svg viewBox="0 0 24 24" fill="none" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">
          <line x1="12" y1="1" x2="12" y2="23"/><path d="M17 5H9.5a3.5 3.5 0 000 7h5a3.5 3.5 0 010 7H6"/>
        </svg>
      </div>
      <h3>Trip Budget Planner</h3>
      <p>Estimate fuel, tolls, food, stays, and emergency costs before you leave. Split expenses among the group — no more WhatsApp math.</p>
    </div>

  </div>
</section>

<!-- HOW IT WORKS -->
<section id="how">
  <div class="section-tag">Simple as Kickstarting</div>
  <h2 class="section-title" style="color:var(--white)">HOW RIDETRIBE<br/>WORKS</h2>
  <p class="section-sub">From zero to rolling with your tribe in three steps.</p>

  <div class="steps">

    <div class="step">
      <span class="step-num">01</span>
      <div class="step-connector"></div>
      <h3>Create Your Rider Profile</h3>
      <p>Tell us about your bike, your riding experience, and the kind of trips you love — solo touring, weekend group rides, or long-haul Himalayan expeditions.</p>
    </div>

    <div class="step">
      <span class="step-num">02</span>
      <div class="step-connector"></div>
      <h3>Join or Start a Community</h3>
      <p>Browse communities by city, route, or bike type. Create your own group for an upcoming trip and invite riders directly. Vote on routes, dates, and stops together.</p>
    </div>

    <div class="step">
      <span class="step-num">03</span>
      <h3>Plan, Ride & Share</h3>
      <p>Use the trip planner to finalize routes, stays, and budgets. Ride together. Share live location. Post your journey for the community when you're back.</p>
    </div>

  </div>
</section>

<!-- DESTINATIONS -->
<section id="destinations">
  <div class="section-tag">Popular Routes</div>
  <h2 class="section-title">HANDPICKED BY<br/>OUR RIDERS</h2>
  <p class="section-sub">Thousands of routes documented. Here's what riders are loving this season.</p>

  <div class="dest-grid">

    <div class="dest-card big">
      <div class="dest-bg bg-mountain" style="height:100%;"></div>
      <div class="dest-overlay">
        <span class="dest-tag">⭐ Most Popular</span>
        <div class="dest-name">Manali–Leh Highway</div>
        <div class="dest-meta">
          <span>📍 Himachal → Ladakh</span>
          <span>🛣 472 km</span>
          <span>👥 2.4K riders</span>
        </div>
      </div>
    </div>

    <div class="dest-card">
      <div class="dest-bg bg-coastal" style="height:100%;"></div>
      <div class="dest-overlay">
        <span class="dest-tag">Scenic</span>
        <div class="dest-name">Coastal Karnataka</div>
        <div class="dest-meta"><span>📍 Goa → Udupi</span><span>🛣 240 km</span></div>
      </div>
    </div>

    <div class="dest-card">
      <div class="dest-bg bg-highway" style="height:100%;"></div>
      <div class="dest-overlay">
        <span class="dest-tag">Weekend Ride</span>
        <div class="dest-name">Pune–Nashik Ghats</div>
        <div class="dest-meta"><span>📍 Maharashtra</span><span>🛣 210 km</span></div>
      </div>
    </div>

    <div class="dest-card">
      <div class="dest-bg bg-forest" style="height:100%;"></div>
      <div class="dest-overlay">
        <span class="dest-tag">Adventure</span>
        <div class="dest-name">Coorg Forest Loop</div>
        <div class="dest-meta"><span>📍 Karnataka</span><span>🛣 310 km</span></div>
      </div>
    </div>

    <div class="dest-card">
      <div class="dest-bg bg-desert" style="height:100%;"></div>
      <div class="dest-overlay">
        <span class="dest-tag">Expedition</span>
        <div class="dest-name">Jaisalmer Desert Run</div>
        <div class="dest-meta"><span>📍 Rajasthan</span><span>🛣 530 km</span></div>
      </div>
    </div>

  </div>
</section>

<!-- BUDGET PLANNER -->
<section id="planner">
  <div class="planner-inner">
    <div>
      <div class="section-tag">Smart Trip Planner</div>
      <h2 class="section-title">KNOW YOUR<br/>BUDGET<br/>BEFORE YOU RIDE</h2>
      <p class="section-sub">Enter your route, group size, and preferences. RideTribe calculates fuel, toll, food, accommodation, and safety buffer — then splits it fairly across your group.</p>
      <button class="btn-primary" style="margin-top:1rem">Try the Planner →</button>
    </div>

    <div class="budget-card">
      <div class="budget-title">
        Manali → Leh Expedition
        <span class="route-badge">8 Days</span>
      </div>
      <div class="budget-row">
        <span class="budget-label">⛽ Fuel (800 km)</span>
        <span class="budget-value">₹ 4,200</span>
      </div>
      <div class="budget-row">
        <span class="budget-label">🏨 Stays (8 nights)</span>
        <span class="budget-value">₹ 6,400</span>
      </div>
      <div class="budget-row">
        <span class="budget-label">🍽 Food (3 meals/day)</span>
        <span class="budget-value">₹ 3,600</span>
      </div>
      <div class="budget-row">
        <span class="budget-label">🛣 Tolls & Permits</span>
        <span class="budget-value">₹ 1,100</span>
      </div>
      <div class="budget-row">
        <span class="budget-label">🏕 Camping (2 nights)</span>
        <span class="budget-value">₹ 400</span>
      </div>
      <div class="budget-row">
        <span class="budget-label">🆘 Emergency Buffer</span>
        <span class="budget-value">₹ 2,000</span>
      </div>
      <div class="budget-row">
        <span class="budget-label" style="color:rgba(255,255,255,0.9);font-weight:700">Total per rider (4 people)</span>
        <span class="budget-value total">₹ 17,700</span>
      </div>
    </div>
  </div>
</section>

<!-- COMMUNITIES -->
<section id="community">
  <div class="section-tag">Active Groups</div>
  <h2 class="section-title">FIND YOUR TRIBE</h2>
  <p class="section-sub">Thousands of communities ready to ride. Join one or start your own in under 60 seconds.</p>

  <div class="community-grid">

    <div class="community-card">
      <div class="comm-avatar-row">
        <div class="comm-avatar" style="background:#E8711A">R</div>
        <div class="comm-avatar" style="background:#2A4D1E">S</div>
        <div class="comm-avatar" style="background:#3D4A5C">M</div>
        <div class="comm-avatar" style="background:#7A8491">+</div>
      </div>
      <div class="comm-name">Himalayan Riders Guild</div>
      <div class="comm-desc">Planning Spiti Valley and Zanskar rides every season. 3 expeditions per year, beginners welcome with experienced mentors.</div>
      <div class="comm-meta">
        <span>👥 1,240 members</span>
        <span>🛣 12 upcoming trips</span>
      </div>
    </div>

    <div class="community-card">
      <div class="comm-avatar-row">
        <div class="comm-avatar" style="background:#C0392B">A</div>
        <div class="comm-avatar" style="background:#8E44AD">P</div>
        <div class="comm-avatar" style="background:#2980B9">K</div>
        <div class="comm-avatar" style="background:#E8711A">+</div>
      </div>
      <div class="comm-name">Coastal Road Warriors</div>
      <div class="comm-desc">West and East coast rides — Konkan Highway, Goa loops, and down to Kanyakumari. Monthly group rides, all bikes welcome.</div>
      <div class="comm-meta">
        <span>👥 876 members</span>
        <span>🛣 7 upcoming trips</span>
      </div>
    </div>

    <div class="community-card">
      <div class="comm-avatar-row">
        <div class="comm-avatar" style="background:#27AE60">D</div>
        <div class="comm-avatar" style="background:#F39C12">T</div>
        <div class="comm-avatar" style="background:#E8711A">V</div>
        <div class="comm-avatar" style="background:#2A4D1E">+</div>
      </div>
      <div class="comm-name">Weekend Warriors — Pune</div>
      <div class="comm-desc">Satara, Tamhini, Bhimashankar — every Saturday morning from FC Road. 8 AM, no waiting. All experience levels.</div>
      <div class="comm-meta">
        <span>👥 532 members</span>
        <span>🛣 4 upcoming trips</span>
      </div>
    </div>

  </div>
</section>

<!-- SAFETY -->
<section id="safety">
  <div class="safety-left">
    <div class="section-tag" style="color:#7FCF6B">Your Safety First</div>
    <h2 class="section-title" style="color:var(--white);font-size:2.4rem">RIDE SAFE.<br/>EVERY TIME.</h2>
    <p>We verify stays, flag dangerous road patches in real time, and keep emergency contacts one tap away — because every rider deserves to come home.</p>
  </div>

  <div class="safety-right">
    <div class="safety-item">
      <svg viewBox="0 0 24 24" fill="none" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
        <path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"/>
      </svg>
      <div>
        <h4>Verified Safe Stays</h4>
        <p>Every listed stay is verified by the RideTribe team and rated by riders for safety, road access, and hospitality.</p>
      </div>
    </div>
    <div class="safety-item">
      <svg viewBox="0 0 24 24" fill="none" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
        <circle cx="12" cy="12" r="10"/><line x1="12" y1="8" x2="12" y2="12"/>
        <line x1="12" y1="16" x2="12.01" y2="16"/>
      </svg>
      <div>
        <h4>Live Road Alerts</h4>
        <p>Community-reported landslides, closures, fuel shortages, and bad patches — pushed to your device before you hit the section.</p>
      </div>
    </div>
    <div class="safety-item">
      <svg viewBox="0 0 24 24" fill="none" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
        <path d="M22 16.92v3a2 2 0 01-2.18 2 19.79 19.79 0 01-8.63-3.07A19.5 19.5 0 013.07 9.81a19.79 19.79 0 01-3.07-8.68A2 2 0 012 .02h3a2 2 0 012 1.72c.127.96.361 1.903.7 2.81a2 2 0 01-.45 2.11L6.09 7.91a16 16 0 006 6l1.27-1.27a2 2 0 012.11-.45c.907.339 1.85.573 2.81.7A2 2 0 0122 14.92z"/>
      </svg>
      <div>
        <h4>Emergency SOS</h4>
        <p>One-tap SOS shares your GPS location with emergency contacts and nearest riders in the community who can help.</p>
      </div>
    </div>
    <div class="safety-item">
      <svg viewBox="0 0 24 24" fill="none" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
        <path d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"/>
        <path d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"/>
      </svg>
      <div>
        <h4>Live Location Sharing</h4>
        <p>Share your real-time location with your group during the ride. Auto-alerts if you stop for too long at an unexpected spot.</p>
      </div>
    </div>
  </div>
</section>

<!-- CTA -->
<section id="cta">
  <h2 class="section-title">YOUR NEXT ADVENTURE<br/>STARTS HERE</h2>
  <p>Join 48,000+ riders who've already found their tribe. Free forever for riders — no credit card needed.</p>
  <div class="hero-btns">
    <button class="btn-primary">Create Your Free Account →</button>
    <button class="btn-outline">Browse Communities</button>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <div class="footer-top">
    <div class="footer-brand">
      <span class="logo">Ride<span>Tribe</span></span>
      <p>India's home for passionate bikers. Connect, plan, and ride with people who live for the road.</p>
    </div>
    <div class="footer-links">
      <h4>Explore</h4>
      <ul>
        <li><a href="#">Find Communities</a></li>
        <li><a href="#">Discover Routes</a></li>
        <li><a href="#">Verified Stays</a></li>
        <li><a href="#">Camping Spots</a></li>
      </ul>
    </div>
    <div class="footer-links">
      <h4>Plan</h4>
      <ul>
        <li><a href="#">Trip Budget Tool</a></li>
        <li><a href="#">Route Builder</a></li>
        <li><a href="#">Fuel Calculator</a></li>
        <li><a href="#">Safety Checklist</a></li>
      </ul>
    </div>
    <div class="footer-links">
      <h4>Company</h4>
      <ul>
        <li><a href="#">About Us</a></li>
        <li><a href="#">Safety</a></li>
        <li><a href="#">Partner with Us</a></li>
        <li><a href="#">Contact</a></li>
      </ul>
    </div>
  </div>

  <div class="footer-bottom">
    <p>© 2025 RideTribe. Built for the road. Ride responsibly.</p>
    <div class="social-row">
      <div class="social-btn">
        <svg viewBox="0 0 24 24" fill="none" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
          <path d="M23 3a10.9 10.9 0 01-3.14 1.53 4.48 4.48 0 00-7.86 3v1A10.66 10.66 0 013 4s-4 9 5 13a11.64 11.64 0 01-7 2c9 5 20 0 20-11.5a4.5 4.5 0 00-.08-.83A7.72 7.72 0 0023 3z"/>
        </svg>
      </div>
      <div class="social-btn">
        <svg viewBox="0 0 24 24" fill="none" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
          <rect x="2" y="2" width="20" height="20" rx="5" ry="5"/>
          <path d="M16 11.37A4 4 0 1112.63 8 4 4 0 0116 11.37z"/>
          <line x1="17.5" y1="6.5" x2="17.51" y2="6.5"/>
        </svg>
      </div>
      <div class="social-btn">
        <svg viewBox="0 0 24 24" fill="none" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
          <path d="M22.54 6.42a2.78 2.78 0 00-1.95-1.96C18.88 4 12 4 12 4s-6.88 0-8.59.46A2.78 2.78 0 001.46 6.42 29 29 0 001 12a29 29 0 00.46 5.58 2.78 2.78 0 001.95 1.95C5.12 20 12 20 12 20s6.88 0 8.59-.47a2.78 2.78 0 001.95-1.95A29 29 0 0023 12a29 29 0 00-.46-5.58z"/>
          <polygon points="9.75 15.02 15.5 12 9.75 8.98 9.75 15.02"/>
        </svg>
      </div>
    </div>
  </div>
</footer>

</body>
</html>