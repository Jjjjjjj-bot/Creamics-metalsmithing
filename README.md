<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>明愛臻藝坊 | Design Studio</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Instrument+Sans:wght@400;500;600&family=Instrument+Serif:ital@0;1&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg: #f7f7f5;
      --text: #111;
      --muted: #666;
      --border: #e5e5e0;
    }

    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      font-family: 'Instrument Sans', system-ui, -apple-system, sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.5;
      -webkit-font-smoothing: antialiased;
      overflow-x: hidden;
    }

    a {
      color: inherit;
      text-decoration: none;
    }

    /* ========== HEADER ========== */
    .header {
      position: fixed;
      top: 0;
      left: 0;
      right: 0;
      z-index: 100;
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 28px 40px;
      mix-blend-mode: difference;
      color: #fff;
    }

    .logo {
      font-family: 'Instrument Serif', serif;
      font-size: 22px;
      font-weight: 400;
      letter-spacing: -0.02em;
      font-style: italic;
    }

    .logo span {
      font-style: normal;
    }

    .menu-btn {
      background: none;
      border: none;
      color: inherit;
      font-family: inherit;
      font-size: 15px;
      font-weight: 500;
      cursor: pointer;
      letter-spacing: 0.02em;
    }

    /* ========== HERO ========== */
    .hero {
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      justify-content: center;
      position: relative;
      padding: 120px 40px 80px;
    }

    .hero-center {
      position: relative;
      max-width: 1100px;
      margin: 0 auto;
      width: 100%;
      text-align: center;
    }

    .plus {
      position: absolute;
      top: -40px;
      left: 50%;
      transform: translateX(-50%);
      font-size: 28px;
      font-weight: 300;
      opacity: 0.5;
      line-height: 1;
    }

    .floating-o {
      position: absolute;
      top: -30px;
      left: 42%;
      transform: translateX(-50%);
      font-size: 140px;
      font-family: 'Instrument Serif', serif;
      font-weight: 400;
      color: rgba(0,0,0,0.06);
      pointer-events: none;
      user-select: none;
      z-index: 0;
      animation: float 8s ease-in-out infinite;
    }

    @keyframes float {
      0%, 100% { transform: translateX(-50%) translateY(0) rotate(-8deg); }
      50% { transform: translateX(-50%) translateY(-18px) rotate(-4deg); }
    }

    .hero-title {
      position: relative;
      z-index: 1;
      font-family: 'Instrument Serif', serif;
      font-size: clamp(64px, 11vw, 140px);
      font-weight: 400;
      line-height: 0.92;
      letter-spacing: -0.03em;
      text-transform: uppercase;
    }

    .hero-title span {
      display: block;
    }

    .hero-left {
      position: absolute;
      left: 40px;
      bottom: 100px;
      font-size: 12px;
      font-weight: 500;
      letter-spacing: 0.08em;
      text-transform: uppercase;
      line-height: 1.6;
      color: var(--muted);
    }

    /* ========== INTRO ========== */
    .intro {
      max-width: 720px;
      margin: 0 auto;
      padding: 40px 40px 100px;
      text-align: center;
    }

    .intro p {
      font-size: 18px;
      line-height: 1.7;
      color: #333;
      margin-bottom: 32px;
    }

    .intro a {
      display: inline-block;
      font-size: 14px;
      font-weight: 500;
      letter-spacing: 0.04em;
      border-bottom: 1px solid var(--text);
      padding-bottom: 2px;
      transition: opacity 0.2s;
    }

    .intro a:hover {
      opacity: 0.6;
    }

    /* ========== WORK ========== */
    .work {
      padding: 0 40px 120px;
      max-width: 1200px;
      margin: 0 auto;
    }

    .work-header {
      display: flex;
      justify-content: space-between;
      align-items: flex-end;
      margin-bottom: 48px;
      padding-bottom: 20px;
      border-bottom: 1px solid var(--border);
    }

    .work-header h2 {
      font-family: 'Instrument Serif', serif;
      font-size: 42px;
      font-weight: 400;
      letter-spacing: -0.02em;
      line-height: 1.1;
    }

    .work-header h2 span {
      display: block;
      font-size: 18px;
      font-family: 'Instrument Sans', sans-serif;
      font-weight: 500;
      letter-spacing: 0.1em;
      text-transform: uppercase;
      color: var(--muted);
      margin-bottom: 6px;
    }

    .work-list {
      display: flex;
      flex-direction: column;
    }

    .work-item {
      display: grid;
      grid-template-columns: 80px 1fr auto;
      gap: 24px;
      align-items: center;
      padding: 32px 0;
      border-bottom: 1px solid var(--border);
      transition: background 0.25s;
      cursor: pointer;
    }

    .work-item:hover {
      background: rgba(0,0,0,0.015);
    }

    .work-num {
      font-family: 'Instrument Serif', serif;
      font-size: 28px;
      color: #aaa;
      font-weight: 400;
    }

    .work-title {
      font-family: 'Instrument Serif', serif;
      font-size: 28px;
      font-weight: 400;
      letter-spacing: -0.02em;
      line-height: 1.2;
    }

    .work-tags {
      font-size: 13px;
      color: var(--muted);
      letter-spacing: 0.02em;
      text-align: right;
      max-width: 320px;
    }

    /* ========== CTA ========== */
    .cta {
      text-align: center;
      padding: 80px 40px 120px;
      border-top: 1px solid var(--border);
    }

    .cta p {
      font-family: 'Instrument Serif', serif;
      font-size: 32px;
      margin-bottom: 28px;
      letter-spacing: -0.02em;
    }

    .cta a {
      display: inline-block;
      font-size: 14px;
      font-weight: 500;
      letter-spacing: 0.06em;
      text-transform: uppercase;
      border: 1px solid var(--text);
      padding: 14px 32px;
      transition: all 0.25s;
    }

    .cta a:hover {
      background: var(--text);
      color: #fff;
    }

    /* ========== FOOTER ========== */
    .footer {
      padding: 60px 40px 40px;
      border-top: 1px solid var(--border);
      display: grid;
      grid-template-columns: 1fr 1fr 1fr;
      gap: 40px;
      font-size: 13px;
      color: var(--muted);
    }

    .footer h4 {
      font-size: 11px;
      font-weight: 600;
      letter-spacing: 0.1em;
      text-transform: uppercase;
      color: var(--text);
      margin-bottom: 16px;
    }

    .footer p, .footer a {
      line-height: 1.7;
      display: block;
    }

    .footer a:hover {
      color: var(--text);
    }

    .footer-bottom {
      grid-column: 1 / -1;
      display: flex;
      justify-content: space-between;
      padding-top: 40px;
      margin-top: 20px;
      border-top: 1px solid var(--border);
      font-size: 12px;
    }

    /* ========== MENU OVERLAY ========== */
    .menu-overlay {
      position: fixed;
      inset: 0;
      background: #111;
      color: #fff;
      z-index: 200;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      opacity: 0;
      visibility: hidden;
      transition: all 0.4s ease;
    }

    .menu-overlay.open {
      opacity: 1;
      visibility: visible;
    }

    .menu-overlay nav {
      display: flex;
      flex-direction: column;
      gap: 20px;
      text-align: center;
    }

    .menu-overlay a {
      font-family: 'Instrument Serif', serif;
      font-size: 48px;
      letter-spacing: -0.02em;
      transition: opacity 0.2s;
    }

    .menu-overlay a:hover {
      opacity: 0.5;
    }

    .menu-close {
      position: absolute;
      top: 28px;
      right: 40px;
      background: none;
      border: none;
      color: #fff;
      font-size: 15px;
      font-family: inherit;
      cursor: pointer;
    }

    /* ========== RESPONSIVE ========== */
    @media (max-width: 900px) {
      .header, .hero, .intro, .work, .cta, .footer {
        padding-left: 24px;
        padding-right: 24px;
      }

      .hero-left {
        left: 24px;
        bottom: 60px;
      }

      .work-item {
        grid-template-columns: 50px 1fr;
        gap: 16px;
      }

      .work-tags {
        grid-column: 2;
        text-align: left;
        margin-top: 4px;
      }

      .footer {
        grid-template-columns: 1fr;
        gap: 32px;
      }

      .floating-o {
        font-size: 90px;
        left: 38%;
      }
    }

    @media (max-width: 600px) {
      .hero-title {
        font-size: 52px;
      }

      .work-title {
        font-size: 22px;
      }

      .menu-overlay a {
        font-size: 36px;
      }
    }
  </style>
</head>
<body>

  <!-- HEADER -->
  <header class="header">
    <a href="#" class="logo">outp<span>ø</span>st</a>
    <button class="menu-btn" id="menuBtn">Menu</button>
  </header>

  <!-- MENU OVERLAY -->
  <div class="menu-overlay" id="menuOverlay">
    <button class="menu-close" id="menuClose">Close</button>
    <nav>
      <a href="#">Home</a>
      <a href="#work">Work</a>
      <a href="#about">About</a>
      <a href="#contact">Contact</a>
      <a href="#">Lab</a>
    </nav>
  </div>

  <!-- HERO -->
  <section class="hero">
    <div class="hero-center">
      <div class="plus">+</div>
      <div class="floating-o">Ø</div>
      <h1 class="hero-title">
        <span>Taking</span>
        <span>Brands</span>
        <span>Further</span>
      </h1>
    </div>
    <div class="hero-left">
      A Digital<br>
      First<br>
      Design Studio
    </div>
  </section>

  <!-- INTRO -->
  <section class="intro" id="about">
    <p>
      Through strategy, innovation and creativity we take your brand on a journey of discovery and transformation creating emotional experiences that leave a lasting impression and drive behaviour.
    </p>
    <a href="#">About us</a>
  </section>

  <!-- WORK -->
  <section class="work" id="work">
    <div class="work-header">
      <h2>
        <span>Our</span>
        Latest Work
      </h2>
    </div>

    <div class="work-list">
      <div class="work-item">
        <div class="work-num">01</div>
        <div>
          <div class="work-title">Primland Residences</div>
        </div>
        <div class="work-tags">3D, Strategy, Digital, UI/UX, Art Direction</div>
      </div>

      <div class="work-item">
        <div class="work-num">02</div>
        <div>
          <div class="work-title">111 West 57th Street</div>
        </div>
        <div class="work-tags">Strategy, Digital, UI/UX, Development</div>
      </div>

      <div class="work-item">
        <div class="work-num">03</div>
        <div>
          <div class="work-title">Above the Clouds</div>
        </div>
        <div class="work-tags">3D, Strategy, Digital, UI/UX, Development, Art Direction</div>
      </div>

      <div class="work-item">
        <div class="work-num">04</div>
        <div>
          <div class="work-title">Explore Primland</div>
        </div>
        <div class="work-tags">3D, Digital, UI/UX, Development, Strategy</div>
      </div>
    </div>
  </section>

  <!-- CTA -->
  <section class="cta" id="contact">
    <p>Ready to take your brand to new and exciting places?</p>
    <a href="mailto:info@outpost.design">Contact</a>
  </section>

  <!-- FOOTER -->
  <footer class="footer">
    <div>
      <h4>Our Address</h4>
      <p>
        The Colony<br>
        Altrincham Road<br>
        Wilmslow, Cheshire<br>
        United Kingdom<br>
        SK9 4LY
      </p>
    </div>
    <div>
      <h4>Get in Touch</h4>
      <a href="mailto:info@outpost.design">info@outpost.design</a>
      <a href="tel:+441260285825">01260 285 825</a>
    </div>
    <div>
      <h4>Connect With Us</h4>
      <a href="#">X</a>
      <a href="#">Instagram</a>
      <a href="#">LinkedIn</a>
      <a href="#">Behance</a>
      <a href="#">Dribbble</a>
    </div>
    <div class="footer-bottom">
      <span>© 2026 Outpost. All rights reserved.</span>
      <a href="#">Terms & Conditions</a>
    </div>
  </footer>

  <script>
    const menuBtn = document.getElementById('menuBtn');
    const menuClose = document.getElementById('menuClose');
    const menuOverlay = document.getElementById('menuOverlay');

    menuBtn.addEventListener('click', () => {
      menuOverlay.classList.add('open');
    });

    menuClose.addEventListener('click', () => {
      menuOverlay.classList.remove('open');
    });

    // Close menu when clicking a link
    menuOverlay.querySelectorAll('a').forEach(link => {
      link.addEventListener('click', () => {
        menuOverlay.classList.remove('open');
      });
    });
  </script>
</body>
</html>
