<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Our Love Story — For Shamillah</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,400;0,600;0,700;1,400;1,600&family=Great+Vibes&family=Plus+Jakarta+Sans:wght@400;500;600&display=swap" rel="stylesheet" />
  <style>
    :root {
      --bg-cream: #fff9f7;
      --bg-blush: #fdeef0;
      --bg-rose-soft: #f9dfe3;
      --surface: #ffffff;
      --ink: #381822;
      --ink-muted: #7a4b59;
      --rose: #d94e73;
      --rose-dark: #b33658;
      --gold: #c69252;
      --border: rgba(217, 78, 115, 0.16);
      --shadow: 0 14px 36px rgba(130, 35, 62, 0.08);
      --shadow-lg: 0 22px 50px rgba(130, 35, 62, 0.14);
      --radius: 22px;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      font-family: 'Plus Jakarta Sans', -apple-system, BlinkMacSystemFont, sans-serif;
      background: linear-gradient(180deg, var(--bg-cream) 0%, var(--bg-blush) 48%, var(--bg-cream) 100%);
      color: var(--ink);
      line-height: 1.65;
      overflow-x: hidden;
      min-height: 100vh;
    }

    h1, h2, h3, .serif {
      font-family: 'Cormorant Garamond', Georgia, serif;
    }

    .script {
      font-family: 'Great Vibes', cursive;
    }

    /* Floating Hearts Background */
    .hearts-layer {
      position: fixed;
      inset: 0;
      pointer-events: none;
      z-index: 0;
      overflow: hidden;
    }

    .floating-heart {
      position: absolute;
      bottom: -40px;
      color: rgba(217, 78, 115, 0.22);
      animation: floatUp linear forwards;
      user-select: none;
    }

    @keyframes floatUp {
      0% {
        transform: translateY(0) translateX(0) rotate(0deg) scale(0.85);
        opacity: 0;
      }
      12% {
        opacity: 0.85;
      }
      88% {
        opacity: 0.75;
      }
      100% {
        transform: translateY(-110vh) translateX(var(--drift, 24px)) rotate(28deg) scale(1.15);
        opacity: 0;
      }
    }

    /* Navigation */
    nav {
      position: sticky;
      top: 0;
      z-index: 40;
      backdrop-filter: blur(14px);
      background: rgba(255, 249, 247, 0.82);
      border-bottom: 1px solid var(--border);
    }

    .nav-inner {
      max-width: 1040px;
      margin: 0 auto;
      padding: 0.85rem 1.25rem;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 1rem;
    }

    .brand {
      font-family: 'Great Vibes', cursive;
      font-size: 1.85rem;
      color: var(--rose-dark);
      text-decoration: none;
      line-height: 1;
    }

    .nav-links {
      display: flex;
      flex-wrap: wrap;
      gap: 0.35rem;
      list-style: none;
    }

    .nav-links a {
      text-decoration: none;
      color: var(--ink-muted);
      font-size: 0.88rem;
      font-weight: 500;
      padding: 0.4rem 0.75rem;
      border-radius: 999px;
      transition: all 0.2s ease;
    }

    .nav-links a:hover {
      color: var(--rose-dark);
      background: var(--bg-rose-soft);
    }

    /* Container & Sections */
    .container {
      position: relative;
      z-index: 1;
      max-width: 1000px;
      margin: 0 auto;
      padding: 0 1.25rem;
    }

    section {
      padding: 4.5rem 0;
    }

    .section-head {
      text-align: center;
      max-width: 620px;
      margin: 0 auto 2.75rem;
    }

    .eyebrow {
      display: inline-block;
      font-size: 0.78rem;
      font-weight: 600;
      letter-spacing: 0.14em;
      text-transform: uppercase;
      color: var(--gold);
      margin-bottom: 0.4rem;
    }

    .section-head h2 {
      font-size: clamp(2.1rem, 4.5vw, 3rem);
      font-weight: 700;
      color: var(--ink);
      line-height: 1.15;
      margin-bottom: 0.65rem;
    }

    .section-head p {
      color: var(--ink-muted);
      font-size: 0.98rem;
    }

    /* Buttons */
    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 0.45rem;
      padding: 0.8rem 1.55rem;
      border-radius: 999px;
      font-family: inherit;
      font-size: 0.94rem;
      font-weight: 600;
      border: none;
      cursor: pointer;
      text-decoration: none;
      transition: transform 0.2s ease, box-shadow 0.2s ease, background 0.2s ease;
    }

    .btn-primary {
      background: linear-gradient(135deg, var(--rose), var(--rose-dark));
      color: #fff;
      box-shadow: 0 10px 24px rgba(179, 54, 88, 0.28);
    }

    .btn-primary:hover {
      transform: translateY(-2px);
      box-shadow: 0 14px 28px rgba(179, 54, 88, 0.36);
    }

    .btn-secondary {
      background: var(--surface);
      color: var(--rose-dark);
      border: 1px solid rgba(217, 78, 115, 0.28);
      box-shadow: var(--shadow);
    }

    .btn-secondary:hover {
      background: var(--bg-rose-soft);
      transform: translateY(-2px);
    }

    .btn-sm {
      padding: 0.48rem 0.95rem;
      font-size: 0.83rem;
    }

    /* Hero */
    .hero {
      padding: 4.5rem 0 3.5rem;
      text-align: center;
    }

    .hero-card {
      background: rgba(255, 255, 255, 0.78);
      backdrop-filter: blur(12px);
      border: 1px solid var(--border);
      border-radius: 32px;
      padding: clamp(2.25rem, 6vw, 4.25rem) clamp(1.4rem, 4vw, 3rem);
      box-shadow: var(--shadow-lg);
      max-width: 820px;
      margin: 0 auto;
    }

    .hero-badge {
      display: inline-flex;
      align-items: center;
      gap: 0.45rem;
      background: var(--bg-rose-soft);
      color: var(--rose-dark);
      padding: 0.38rem 0.95rem;
      border-radius: 999px;
      font-size: 0.82rem;
      font-weight: 600;
      margin-bottom: 1.15rem;
    }

    .hero h1 {
      font-size: clamp(2.6rem, 6.5vw, 4.4rem);
      line-height: 1.08;
      font-weight: 700;
      color: var(--ink);
      margin-bottom: 0.45rem;
    }

    .hero .name-highlight {
      font-family: 'Great Vibes', cursive;
      font-size: clamp(3.3rem, 8vw, 5.2rem);
      color: var(--rose);
      font-weight: 400;
      display: block;
      line-height: 1.1;
      margin: 0.15rem 0 0.75rem;
    }

    .hero-subtitle {
      max-width: 560px;
      margin: 0 auto 2rem;
      color: var(--ink-muted);
      font-size: 1.04rem;
    }

    .hero-actions {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 0.85rem;
    }

    /* Timeline */
    .timeline-toolbar {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 0.75rem;
      margin-bottom: 2.25rem;
    }

    .timeline {
      position: relative;
      max-width: 760px;
      margin: 0 auto;
      padding-left: 2rem;
    }

    .timeline::before {
      content: '';
      position: absolute;
      left: 0.55rem;
      top: 0.4rem;
      bottom: 0.4rem;
      width: 2px;
      background: linear-gradient(180deg, var(--rose), var(--gold), var(--rose));
      border-radius: 2px;
    }

    .milestone {
      position: relative;
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 1.45rem 1.55rem;
      margin-bottom: 1.5rem;
      box-shadow: var(--shadow);
      transition: transform 0.25s ease, box-shadow 0.25s ease;
    }

    .milestone:hover {
      transform: translateY(-3px);
      box-shadow: var(--shadow-lg);
    }

    .milestone::before {
      content: '♥';
      position: absolute;
      left: -1.95rem;
      top: 1.45rem;
      width: 1.9rem;
      height: 1.9rem;
      border-radius: 50%;
      background: var(--surface);
      border: 2px solid var(--rose);
      color: var(--rose);
      display: grid;
      place-items: center;
      font-size: 0.82rem;
      box-shadow: 0 4px 12px rgba(217, 78, 115, 0.2);
    }

    .milestone-top {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 0.5rem;
      margin-bottom: 0.4rem;
    }

    .milestone-date {
      font-size: 0.8rem;
      font-weight: 600;
      color: var(--gold);
      letter-spacing: 0.06em;
      text-transform: uppercase;
    }

    .milestone-actions {
      display: flex;
      gap: 0.4rem;
    }

    .icon-btn {
      background: var(--bg-cream);
      border: 1px solid var(--border);
      color: var(--ink-muted);
      border-radius: 8px;
      padding: 0.28rem 0.6rem;
      font-size: 0.78rem;
      font-weight: 600;
      cursor: pointer;
      transition: all 0.18s ease;
    }

    .icon-btn:hover {
      background: var(--bg-rose-soft);
      color: var(--rose-dark);
    }

    .icon-btn.delete:hover {
      background: #ffe3e8;
      color: #a61b3b;
    }

    .milestone h3 {
      font-size: 1.55rem;
      color: var(--ink);
      margin-bottom: 0.35rem;
    }

    .milestone p {
      color: var(--ink-muted);
      font-size: 0.96rem;
    }

    /* Love Letter */
    .letter-card {
      max-width: 740px;
      margin: 0 auto;
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 28px;
      padding: clamp(1.75rem, 5vw, 3.25rem);
      box-shadow: var(--shadow-lg);
      position: relative;
    }

    .letter-card::before {
      content: '“';
      position: absolute;
      top: 0.4rem;
      left: 1.4rem;
      font-family: 'Cormorant Garamond', serif;
      font-size: 5rem;
      color: rgba(217, 78, 115, 0.14);
      line-height: 1;
      pointer-events: none;
    }

    .letter-greeting {
      font-family: 'Great Vibes', cursive;
      font-size: 2.35rem;
      color: var(--rose-dark);
      margin-bottom: 1rem;
    }

    .letter-body {
      font-family: 'Cormorant Garamond', serif;
      font-size: clamp(1.22rem, 2.4vw, 1.42rem);
      line-height: 1.78;
      color: var(--ink);
      min-height: 210px;
      white-space: pre-line;
    }

    .cursor {
      display: inline-block;
      width: 2px;
      height: 1.15em;
      background: var(--rose);
      margin-left: 2px;
      vertical-align: text-bottom;
      animation: blink 0.85s infinite;
    }

    @keyframes blink {
      0%, 49% { opacity: 1; }
      50%, 100% { opacity: 0; }
    }

    .letter-footer {
      margin-top: 1.75rem;
      padding-top: 1.25rem;
      border-top: 1px solid var(--border);
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 1rem;
    }

    .letter-sign {
      font-family: 'Great Vibes', cursive;
      font-size: 1.95rem;
      color: var(--rose);
    }

    .letter-controls {
      display: flex;
      gap: 0.6rem;
    }

    /* Reasons I Love You */
    .generator-box {
      max-width: 660px;
      margin: 0 auto 2.5rem;
      background: linear-gradient(135deg, #fff, var(--bg-blush));
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 1.65rem;
      text-align: center;
      box-shadow: var(--shadow);
    }

    .generated-quote {
      font-family: 'Cormorant Garamond', serif;
      font-style: italic;
      font-size: clamp(1.3rem, 2.8vw, 1.65rem);
      color: var(--ink);
      margin-bottom: 1.1rem;
      min-height: 3.4rem;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .reasons-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 1.25rem;
    }

    .flip-card {
      perspective: 1000px;
      height: 210px;
      cursor: pointer;
    }

    .flip-inner {
      position: relative;
      width: 100%;
      height: 100%;
      transition: transform 0.65s cubic-bezier(0.22, 1, 0.36, 1);
      transform-style: preserve-3d;
    }

    .flip-card.flipped .flip-inner {
      transform: rotateY(180deg);
    }

    .flip-face {
      position: absolute;
      inset: 0;
      backface-visibility: hidden;
      -webkit-backface-visibility: hidden;
      border-radius: var(--radius);
      padding: 1.5rem;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      text-align: center;
      border: 1px solid var(--border);
      box-shadow: var(--shadow);
    }

    .flip-front {
      background: var(--surface);
    }

    .flip-num {
      font-size: 0.78rem;
      font-weight: 700;
      letter-spacing: 0.12em;
      text-transform: uppercase;
      color: var(--gold);
      margin-bottom: 0.45rem;
    }

    .flip-front h3 {
      font-size: 1.55rem;
      color: var(--rose-dark);
      margin-bottom: 0.4rem;
    }

    .flip-hint {
      font-size: 0.78rem;
      color: var(--ink-muted);
    }

    .flip-back {
      background: linear-gradient(145deg, var(--rose), var(--rose-dark));
      color: #fff;
      transform: rotateY(180deg);
    }

    .flip-back p {
      font-family: 'Cormorant Garamond', serif;
      font-size: 1.28rem;
      line-height: 1.45;
    }

    /* Proposal Finale */
    .proposal-section {
      padding-bottom: 5.5rem;
    }

    .proposal-box {
      max-width: 720px;
      margin: 0 auto;
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 32px;
      padding: clamp(2.2rem, 6vw, 3.75rem) 1.5rem;
      text-align: center;
      box-shadow: var(--shadow-lg);
      position: relative;
      overflow: hidden;
    }

    .proposal-box h2 {
      font-size: clamp(2.2rem, 5vw, 3.3rem);
      color: var(--ink);
      margin-bottom: 0.65rem;
    }

    .proposal-box p {
      color: var(--ink-muted);
      max-width: 480px;
      margin: 0 auto 2rem;
    }

    .play-arena {
      position: relative;
      min-height: 140px;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: center;
      gap: 1.1rem;
    }

    #yesBtn {
      transition: transform 0.25s ease, padding 0.25s ease, font-size 0.25s ease, box-shadow 0.25s ease;
      z-index: 2;
    }

    #noBtn {
      background: var(--bg-cream);
      color: var(--ink-muted);
      border: 1px solid rgba(122, 75, 89, 0.25);
      transition: transform 0.16s ease;
      z-index: 3;
    }

    .celebration-msg {
      display: none;
      margin-top: 1.5rem;
      padding: 1.35rem;
      border-radius: 18px;
      background: var(--bg-blush);
      border: 1px solid var(--border);
      animation: popIn 0.45s ease;
    }

    .celebration-msg.show {
      display: block;
    }

    .celebration-msg h3 {
      font-family: 'Great Vibes', cursive;
      font-size: 2.5rem;
      color: var(--rose-dark);
      margin-bottom: 0.25rem;
    }

    @keyframes popIn {
      0% { transform: scale(0.9); opacity: 0; }
      100% { transform: scale(1); opacity: 1; }
    }

    /* Confetti Canvas */
    #confettiCanvas {
      position: fixed;
      inset: 0;
      pointer-events: none;
      z-index: 60;
    }

    /* Modal */
    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(44, 14, 24, 0.45);
      backdrop-filter: blur(4px);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 1rem;
      z-index: 50;
    }

    .modal-backdrop.open {
      display: flex;
    }

    .modal {
      width: 100%;
      max-width: 460px;
      background: var(--surface);
      border-radius: 24px;
      padding: 1.75rem;
      box-shadow: var(--shadow-lg);
      border: 1px solid var(--border);
    }

    .modal h3 {
      font-size: 1.85rem;
      color: var(--ink);
      margin-bottom: 1rem;
    }

    .field {
      margin-bottom: 1rem;
    }

    .field label {
      display: block;
      font-size: 0.84rem;
      font-weight: 600;
      color: var(--ink-muted);
      margin-bottom: 0.35rem;
    }

    .field input,
    .field textarea {
      width: 100%;
      padding: 0.7rem 0.9rem;
      border-radius: 12px;
      border: 1px solid rgba(217, 78, 115, 0.25);
      font-family: inherit;
      font-size: 0.94rem;
      color: var(--ink);
      background: var(--bg-cream);
    }

    .field input:focus,
    .field textarea:focus {
      outline: 2px solid rgba(217, 78, 115, 0.35);
      background: #fff;
    }

    .modal-actions {
      display: flex;
      justify-content: flex-end;
      gap: 0.65rem;
      margin-top: 1.25rem;
    }

    footer {
      text-align: center;
      padding: 2rem 1rem 2.75rem;
      color: var(--ink-muted);
      font-size: 0.88rem;
      border-top: 1px solid var(--border);
      background: rgba(255, 255, 255, 0.55);
    }

    @media (max-width: 640px) {
      .nav-links {
        display: none;
      }
      section {
        padding: 3.4rem 0;
      }
    }
  </style>
</head>
<body>
  <canvas id="confettiCanvas"></canvas>
  <div class="hearts-layer" id="heartsLayer" aria-hidden="true"></div>

  <nav>
    <div class="nav-inner">
      <a href="#top" class="brand">Us &amp; Shamillah</a>
      <ul class="nav-links">
        <li><a href="#timeline">Timeline</a></li>
        <li><a href="#letter">Love Letter</a></li>
        <li><a href="#reasons">Reasons</a></li>
        <li><a href="#proposal">Forever</a></li>
      </ul>
    </div>
  </nav>

  <header class="hero" id="top">
    <div class="container">
      <div class="hero-card">
        <div class="hero-badge">♥ A Little Corner of the Internet</div>
        <h1>Every Moment With You</h1>
        <span class="name-highlight">Shamillah</span>
        <p class="hero-subtitle">
          A collection of our favorite memories, quiet laughs, and all the little reasons my heart chooses you every single day.
        </p>
        <div class="hero-actions">
          <a href="#timeline" class="btn btn-primary">Explore Our Story</a>
          <a href="#letter" class="btn btn-secondary">Read My Letter</a>
        </div>
      </div>
    </div>
  </header>

  <main>
    <!-- Timeline Section -->
    <section id="timeline">
      <div class="container">
        <div class="section-head">
          <span class="eyebrow">Chapter by Chapter</span>
          <h2>Our Love Timeline</h2>
          <p>Add, edit, or delete memories anytime—your changes save automatically in this browser.</p>
        </div>

        <div class="timeline-toolbar">
          <button type="button" class="btn btn-primary btn-sm" id="addMilestoneBtn">+ Add Memory</button>
          <button type="button" class="btn btn-secondary btn-sm" id="resetTimelineBtn">Reset Default Memories</button>
        </div>

        <div class="timeline" id="timelineList"></div>
      </div>
    </section>

    <!-- Love Letter Section -->
    <section id="letter">
      <div class="container">
        <div class="section-head">
          <span class="eyebrow">Straight From the Heart</span>
          <h2>A Letter for Shamillah</h2>
          <p>Words I never get tired of meaning.</p>
        </div>

        <div class="letter-card">
          <div class="letter-greeting">My Dearest Shamillah,</div>
          <div class="letter-body" id="letterText"></div>
          <div class="letter-footer">
            <div class="letter-sign">Forever yours ♥</div>
            <div class="letter-controls">
              <button type="button" class="btn btn-secondary btn-sm" id="replayLetterBtn">Replay</button>
              <button type="button" class="btn btn-primary btn-sm" id="revealLetterBtn">Reveal All</button>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Reasons I Love You Section -->
    <section id="reasons">
      <div class="container">
        <div class="section-head">
          <span class="eyebrow">Countless Little Things</span>
          <h2>Reasons I Love You</h2>
          <p>Tap a card to flip it over, or generate a random love note below.</p>
        </div>

        <div class="generator-box">
          <div class="generated-quote" id="randomNoteDisplay">
            “Click below for a random reason Shamillah makes life brighter.”
          </div>
          <button type="button" class="btn btn-primary btn-sm" id="generateNoteBtn">♥ Random Love Note</button>
        </div>

        <div class="reasons-grid" id="reasonsGrid"></div>
      </div>
    </section>

    <!-- Proposal Finale Section -->
    <section class="proposal-section" id="proposal">
      <div class="container">
        <div class="proposal-box">
          <span class="eyebrow">One Big Question</span>
          <h2>Shamillah, Will You Be Mine Forever?</h2>
          <p>Through every busy day, late talk, and new adventure—I want you right beside me.</p>

          <div class="play-arena" id="playArena">
            <button type="button" class="btn btn-primary" id="yesBtn">Yes, Forever! ♥</button>
            <button type="button" class="btn btn-secondary" id="noBtn">No</button>
          </div>

          <div class="celebration-msg" id="celebrationMsg">
            <h3>You Just Made Me the Happiest!</h3>
            <p>Here is to us, Shamillah—today, tomorrow, and always.</p>
          </div>
        </div>
      </div>
    </section>
  </main>

  <footer>
    Made with love for <strong>Shamillah</strong> • Edit the HTML directly to personalize every word.
  </footer>

  <!-- Add/Edit Milestone Modal -->
  <div class="modal-backdrop" id="milestoneModal" role="dialog" aria-modal="true" aria-labelledby="modalTitle">
    <div class="modal">
      <h3 id="modalTitle">Add a Memory</h3>
      <form id="milestoneForm">
        <input type="hidden" id="milestoneId" />
        <div class="field">
          <label for="milestoneDate">Date or Season</label>
          <input type="text" id="milestoneDate" placeholder="e.g., October 2026 or A Rainy Afternoon" required />
        </div>
        <div class="field">
          <label for="milestoneTitle">Title</label>
          <input type="text" id="milestoneTitle" placeholder="e.g., The Day Everything Changed" required />
        </div>
        <div class="field">
          <label for="milestoneDesc">Story / Note</label>
          <textarea id="milestoneDesc" rows="3" placeholder="Write what made this moment special..." required></textarea>
        </div>
        <div class="modal-actions">
          <button type="button" class="btn btn-secondary btn-sm" id="cancelModalBtn">Cancel</button>
          <button type="submit" class="btn btn-primary btn-sm">Save Memory</button>
        </div>
      </form>
    </div>
  </div>

  <script>
    // 1. Floating Hearts Generator
    (function spawnHearts() {
      const layer = document.getElementById('heartsLayer');
      const glyphs = ['♥', '♡', '❤', '❥'];

      function createHeart() {
        const el = document.createElement('span');
        el.className = 'floating-heart';
        el.textContent = glyphs[Math.floor(Math.random() * glyphs.length)];
        el.style.left = Math.random() * 100 + 'vw';
        el.style.fontSize = (14 + Math.random() * 18) + 'px';
        el.style.setProperty('--drift', ((Math.random() - 0.5) * 90) + 'px');
        const duration = 7 + Math.random() * 6;
        el.style.animationDuration = duration + 's';
        layer.appendChild(el);

        setTimeout(() => el.remove(), duration * 1000 + 200);
      }

      for (let i = 0; i < 8; i++) {
        setTimeout(createHeart, i * 450);
      }
      setInterval(createHeart, 1100);
    })();

    // 2. Editable Love Timeline (localStorage)
    const STORAGE_KEY = 'shamillah_love_timeline_v1';
    const DEFAULT_MILESTONES = [
      {
        id: 'm1',
        date: 'Chapter One',
        title: 'First Spark',
        desc: 'The moment your name and presence started feeling different from everyone else.'
      },
      {
        id: 'm2',
        date: 'Chapter Two',
        title: 'Endless Conversations',
        desc: 'How talking to you makes hours slip by unnoticed and turns ordinary days into favorites.'
      },
      {
        id: 'm3',
        date: 'Chapter Three',
        title: 'My Favorite Comfort',
        desc: 'Knowing I have Shamillah in my corner brings a calm, warm smile I cannot fake.'
      },
      {
        id: 'm4',
        date: 'Today & Beyond',
        title: 'Building Our Future',
        desc: 'Every new memory with you is proof that the best chapters are still ahead of us.'
      }
    ];

    function loadMilestones() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (!raw) return [...DEFAULT_MILESTONES];
        const parsed = JSON.parse(raw);
        return Array.isArray(parsed) && parsed.length ? parsed : [...DEFAULT_MILESTONES];
      } catch {
        return [...DEFAULT_MILESTONES];
      }
    }

    let milestones = loadMilestones();
    const timelineList = document.getElementById('timelineList');
    const modal = document.getElementById('milestoneModal');
    const modalTitle = document.getElementById('modalTitle');
    const milestoneForm = document.getElementById('milestoneForm');
    const idInput = document.getElementById('milestoneId');
    const dateInput = document.getElementById('milestoneDate');
    const titleInput = document.getElementById('milestoneTitle');
    const descInput = document.getElementById('milestoneDesc');

    function saveMilestones() {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(milestones));
    }

    function escapeHtml(str) {
      return str
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;');
    }

    function renderTimeline() {
      timelineList.innerHTML = milestones
        .map(
          (item) => `
          <article class="milestone" data-id="${escapeHtml(item.id)}">
            <div class="milestone-top">
              <span class="milestone-date">${escapeHtml(item.date)}</span>
              <div class="milestone-actions">
                <button type="button" class="icon-btn edit-btn">Edit</button>
                <button type="button" class="icon-btn delete delete-btn">Delete</button>
              </div>
            </div>
            <h3>${escapeHtml(item.title)}</h3>
            <p>${escapeHtml(item.desc)}</p>
          </article>
        `
        )
        .join('');
    }

    function openModal(item = null) {
      if (item) {
        modalTitle.textContent = 'Edit Memory';
        idInput.value = item.id;
        dateInput.value = item.date;
        titleInput.value = item.title;
        descInput.value = item.desc;
      } else {
        modalTitle.textContent = 'Add a Memory';
        idInput.value = '';
        milestoneForm.reset();
      }
      modal.classList.add('open');
      dateInput.focus();
    }

    function closeModal() {
      modal.classList.remove('open');
    }

    document.getElementById('addMilestoneBtn').addEventListener('click', () => openModal());
    document.getElementById('cancelModalBtn').addEventListener('click', closeModal);
    modal.addEventListener('click', (e) => {
      if (e.target === modal) closeModal();
    });

    document.getElementById('resetTimelineBtn').addEventListener('click', () => {
      milestones = [...DEFAULT_MILESTONES];
      saveMilestones();
      renderTimeline();
    });

    timelineList.addEventListener('click', (e) => {
      const card = e.target.closest('.milestone');
      if (!card) return;
      const id = card.dataset.id;
      const item = milestones.find((m) => m.id === id);

      if (e.target.classList.contains('edit-btn') && item) {
        openModal(item);
      } else if (e.target.classList.contains('delete-btn')) {
        milestones = milestones.filter((m) => m.id !== id);
        saveMilestones();
        renderTimeline();
      }
    });

    milestoneForm.addEventListener('submit', (e) => {
      e.preventDefault();
      const dateVal = dateInput.value.trim();
      const titleVal = titleInput.value.trim();
      const descVal = descInput.value.trim();
      if (!dateVal || !titleVal || !descVal) return;

      if (idInput.value) {
        milestones = milestones.map((m) =>
          m.id === idInput.value ? { ...m, date: dateVal, title: titleVal, desc: descVal } : m
        );
      } else {
        milestones.push({
          id: 'm_' + Date.now(),
          date: dateVal,
          title: titleVal,
          desc: descVal
        });
      }
      saveMilestones();
      renderTimeline();
      closeModal();
    });

    renderTimeline();

    // 3. Typewriter Love Letter
    const LETTER_CONTENT =
      "From the moment you became part of my world, Shamillah, even the quietest days started carrying a warmth I can't quite put into words.\n\n" +
      "I love the way you light up a room, the kindness you carry, and how effortlessly you make me want to be a better person. Whether we are sharing big dreams or simple everyday moments, being with you feels like coming home.\n\n" +
      "Thank you for every smile, every laugh, and every memory we have made so far. I can't wait for all the ones still waiting for us.";

    const letterEl = document.getElementById('letterText');
    let typingTimer = null;
    let letterStarted = false;

    function startTyping() {
      clearInterval(typingTimer);
      letterEl.innerHTML = '<span class="cursor"></span>';
      let idx = 0;

      typingTimer = setInterval(() => {
        idx++;
        const currentText = LETTER_CONTENT.slice(0, idx);
        letterEl.innerHTML = escapeHtml(currentText) + '<span class="cursor"></span>';
        if (idx >= LETTER_CONTENT.length) {
          clearInterval(typingTimer);
          letterEl.innerHTML = escapeHtml(LETTER_CONTENT);
        }
      }, 24);
    }

    function revealAllLetter() {
      clearInterval(typingTimer);
      letterEl.innerHTML = escapeHtml(LETTER_CONTENT);
    }

    document.getElementById('replayLetterBtn').addEventListener('click', startTyping);
    document.getElementById('revealLetterBtn').addEventListener('click', revealAllLetter);

    const letterObserver = new IntersectionObserver(
      (entries) => {
        entries.forEach((entry) => {
          if (entry.isIntersecting && !letterStarted) {
            letterStarted = true;
            startTyping();
          }
        });
      },
      { threshold: 0.25 }
    );
    letterObserver.observe(document.querySelector('.letter-card'));

    // 4. Reasons I Love You (Generator + 3D Flip Cards)
    const EXTRA_NOTES = [
      'Shamillah, your smile has a way of turning a heavy day around in seconds.',
      'I love how genuine your heart is and how deeply you care.',
      'Even a simple hello from you makes my whole mood brighter.',
      'You bring grace, warmth, and joy into everything you touch.',
      'Talking to you is still my favorite part of the day.',
      'With you, Shamillah, the future looks softer and brighter.'
    ];

    const FLIP_CARDS = [
      { title: 'Your Smile', back: 'One look at your smile and any stress I brought with me fades away.' },
      { title: 'Your Heart', back: 'Your kindness and sincerity make you unforgettable, Shamillah.' },
      { title: 'Our Laughs', back: 'The inside jokes and spontaneous laughter we share are priceless.' },
      { title: 'Your Presence', back: 'Just knowing you are there gives me peace and encouragement.' },
      { title: 'Your Spirit', back: 'The way you shine naturally without ever trying to be anyone else.' },
      { title: 'Our Future', back: 'Every dream feels bigger and closer when I picture it with you.' }
    ];

    const randomNoteDisplay = document.getElementById('randomNoteDisplay');
    let lastNoteIdx = -1;

    document.getElementById('generateNoteBtn').addEventListener('click', () => {
      let idx;
      do {
        idx = Math.floor(Math.random() * EXTRA_NOTES.length);
      } while (idx === lastNoteIdx && EXTRA_NOTES.length > 1);
      lastNoteIdx = idx;
      randomNoteDisplay.textContent = '“' + EXTRA_NOTES[idx] + '”';
    });

    const reasonsGrid = document.getElementById('reasonsGrid');
    reasonsGrid.innerHTML = FLIP_CARDS.map(
      (card, i) => `
      <div class="flip-card" tabindex="0" role="button" aria-label="Flip reason ${i + 1}: ${escapeHtml(card.title)}">
        <div class="flip-inner">
          <div class="flip-face flip-front">
            <span class="flip-num">Reason 0${i + 1}</span>
            <h3>${escapeHtml(card.title)}</h3>
            <span class="flip-hint">Tap to reveal</span>
          </div>
          <div class="flip-face flip-back">
            <p>${escapeHtml(card.back)}</p>
          </div>
        </div>
      </div>
    `
    ).join('');

    reasonsGrid.addEventListener('click', (e) => {
      const card = e.target.closest('.flip-card');
      if (card) card.classList.toggle('flipped');
    });

    reasonsGrid.addEventListener('keydown', (e) => {
      if (e.key === 'Enter' || e.key === ' ') {
        const card = e.target.closest('.flip-card');
        if (card) {
          e.preventDefault();
          card.classList.toggle('flipped');
        }
      }
    });

    // 5. Playful Proposal + Confetti
    const yesBtn = document.getElementById('yesBtn');
    const noBtn = document.getElementById('noBtn');
    const playArena = document.getElementById('playArena');
    const celebrationMsg = document.getElementById('celebrationMsg');
    let yesScale = 1;

    function dodgeNoButton() {
      const arenaRect = playArena.getBoundingClientRect();
      const btnRect = noBtn.getBoundingClientRect();
      const maxX = Math.max(20, (arenaRect.width - btnRect.width) / 2 - 12);
      const maxY = Math.max(12, (arenaRect.height - btnRect.height) / 2);

      const randX = (Math.random() * 2 - 1) * maxX;
      const randY = (Math.random() * 2 - 1) * maxY;
      noBtn.style.transform = `translate(${randX.toFixed(0)}px, ${randY.toFixed(0)}px)`;

      yesScale = Math.min(1.45, yesScale + 0.06);
      yesBtn.style.transform = `scale(${yesScale.toFixed(2)})`;
    }

    noBtn.addEventListener('mouseenter', dodgeNoButton);
    noBtn.addEventListener('touchstart', (e) => {
      e.preventDefault();
      dodgeNoButton();
    }, { passive: false });
    noBtn.addEventListener('click', (e) => {
      e.preventDefault();
      dodgeNoButton();
    });

    // Confetti engine
    const canvas = document.getElementById('confettiCanvas');
    const ctx = canvas.getContext('2d');
    let particles = [];
    let animId = null;

    function resizeCanvas() {
      canvas.width = window.innerWidth;
      canvas.height = window.innerHeight;
    }
    resizeCanvas();
    window.addEventListener('resize', resizeCanvas);

    function launchConfetti() {
      const colors = ['#d94e73', '#ff85a1', '#c69252', '#ffd166', '#f72585', '#ffffff'];
      particles = Array.from({ length: 140 }, () => ({
        x: Math.random() * canvas.width,
        y: -20 - Math.random() * canvas.height * 0.4,
        w: 7 + Math.random() * 7,
        h: 4 + Math.random() * 6,
        vx: (Math.random() - 0.5) * 4,
        vy: 2.5 + Math.random() * 4.5,
        rot: Math.random() * Math.PI * 2,
        vRot: (Math.random() - 0.5) * 0.2,
        color: colors[Math.floor(Math.random() * colors.length)]
      }));

      if (animId) cancelAnimationFrame(animId);

      function step() {
        ctx.clearRect(0, 0, canvas.width, canvas.height);
        particles.forEach((p) => {
          p.x += p.vx;
          p.y += p.vy;
          p.rot += p.vRot;
          ctx.save();
          ctx.translate(p.x, p.y);
          ctx.rotate(p.rot);
          ctx.fillStyle = p.color;
          ctx.fillRect(-p.w / 2, -p.h / 2, p.w, p.h);
          ctx.restore();
        });
        particles = particles.filter((p) => p.y < canvas.height + 30);
        if (particles.length > 0) {
          animId = requestAnimationFrame(step);
        } else {
          ctx.clearRect(0, 0, canvas.width, canvas.height);
        }
      }
      step();
    }

    yesBtn.addEventListener('click', () => {
      celebrationMsg.classList.add('show');
      noBtn.style.display = 'none';
      yesBtn.style.transform = 'scale(1.05)';
      launchConfetti();
    });
  </script>
</body>
</html>
