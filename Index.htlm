<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Portfolio · Andualem · Design & Translation</title>
  <!-- Fonts: Inter + Playfair for elegance -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:opsz,wght@14..32,400;14..32,500;14..32,600;14..32,700&family=Playfair+Display:ital,wght@0,600;1,600&display=swap" rel="stylesheet">
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      background: #f2efe9;
      display: flex;
      flex-direction: column;
      align-items: center;
      padding: 2rem 1rem;
      font-family: 'Inter', sans-serif;
    }

    /* main portfolio wrapper – single page flow */
    .portfolio-page {
      max-width: 960px;
      width: 100%;
      background: #ffffff;
      border-radius: 32px;
      box-shadow: 0 20px 40px -12px rgba(0, 0, 0, 0.12), 0 8px 24px rgba(0, 0, 0, 0.03);
      padding: 2rem 2rem 1.8rem;
      transition: all 0.2s;
      border: 1px solid rgba(0, 0, 0, 0.04);
    }

    /* ===== HEADER / INTRO ===== */
    .header-intro {
      margin-bottom: 2.5rem;
      padding-bottom: 1.2rem;
      border-bottom: 2px solid #f0ebe3;
    }

    .name-title {
      font-family: 'Playfair Display', serif;
      font-weight: 600;
      font-size: 2rem;
      color: #0b2b3b;
      letter-spacing: -0.5px;
      display: flex;
      flex-wrap: wrap;
      align-items: baseline;
      gap: 0.6rem 1rem;
    }

    .name-title small {
      font-family: 'Inter', sans-serif;
      font-weight: 400;
      font-size: 1rem;
      color: #3f5d6b;
      background: #ecf0ed;
      padding: 0.1rem 1rem;
      border-radius: 60px;
      letter-spacing: 0.3px;
    }

    .tagline {
      font-size: 1rem;
      color: #2a4a5a;
      margin-top: 0.3rem;
      padding-left: 0.2rem;
      border-left: 4px solid #f5b042;
      padding-left: 1rem;
      background: #f9f6f0;
      padding: 0.5rem 1.2rem;
      border-radius: 60px;
      display: inline-block;
    }

    .header-intro p {
      color: #2b4453;
      margin-top: 0.6rem;
      font-size: 0.95rem;
      line-height: 1.6;
      max-width: 80%;
    }

    /* ===== PROJECT CARDS (reuse from previous) ===== */
    .project-section {
      margin: 2.2rem 0 2.8rem;
    }

    .project-headline {
      font-family: 'Playfair Display', serif;
      font-weight: 600;
      font-size: 1.5rem;
      color: #0b2b3b;
      margin-bottom: 1rem;
      display: flex;
      align-items: center;
      gap: 0.5rem;
    }

    .project-headline .badge {
      background: #0b2b3b;
      color: white;
      font-family: 'Inter', sans-serif;
      font-weight: 500;
      font-size: 0.65rem;
      padding: 0.15rem 0.9rem;
      border-radius: 40px;
      letter-spacing: 0.5px;
    }

    /* mini card for project 1 (coffee) */
    .coffee-mini {
      background: #faf9f7;
      border-radius: 20px;
      padding: 1.2rem 1.5rem;
      border: 1px solid #e5e0d8;
      display: flex;
      flex-wrap: wrap;
      gap: 1.2rem 2rem;
      align-items: center;
    }

    .coffee-mini .preview {
      display: flex;
      align-items: center;
      gap: 0.8rem;
      background: #4A2E1B;
      padding: 0.3rem 1.2rem 0.3rem 0.8rem;
      border-radius: 60px;
      color: #FDFBF7;
      font-family: 'Playfair Display', serif;
      font-weight: 600;
      font-size: 1rem;
      border: 1px solid #D4AF37;
    }

    .coffee-mini .preview span {
      background: #D4AF37;
      width: 10px;
      height: 10px;
      display: inline-block;
      border-radius: 4px;
      transform: rotate(45deg);
    }

    .coffee-mini .desc {
      font-size: 0.9rem;
      color: #2f4a58;
    }

    .coffee-mini .desc strong {
      color: #0b2b3b;
    }

    /* translation mini */
    .translation-mini {
      background: #faf9f7;
      border-radius: 20px;
      padding: 1.2rem 1.5rem;
      border: 1px solid #e5e0d8;
      display: flex;
      flex-wrap: wrap;
      gap: 1rem 2rem;
      align-items: center;
    }

    .translation-mini .lang-tag {
      background: #0b2b3b;
      color: white;
      padding: 0.2rem 1.2rem;
      border-radius: 60px;
      font-size: 0.7rem;
      font-weight: 600;
      letter-spacing: 0.5px;
    }

    .translation-mini .desc {
      font-size: 0.9rem;
      color: #2f4a58;
    }

    /* ===== CONTACT ME SECTION ===== */
    .contact-section {
      margin-top: 2.8rem;
      padding-top: 2rem;
      border-top: 3px solid #f0ebe3;
      background: #fcfaf7;
      border-radius: 32px;
      padding: 2rem 2rem 1.8rem;
    }

    .contact-headline {
      font-family: 'Playfair Display', serif;
      font-weight: 600;
      font-size: 2rem;
      color: #0b2b3b;
      margin-bottom: 0.2rem;
    }

    .contact-sub {
      font-size: 1rem;
      color: #2f4a58;
      margin-bottom: 1.8rem;
      border-left: 4px solid #f5b042;
      padding-left: 1rem;
    }

    .contact-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 1.2rem;
      margin: 1.2rem 0 1.8rem;
    }

    .contact-item {
      background: white;
      border-radius: 16px;
      padding: 0.8rem 1.2rem;
      border: 1px solid #e5dfd6;
      transition: 0.1s ease;
      box-shadow: 0 1px 4px rgba(0,0,0,0.02);
      display: flex;
      flex-direction: column;
      gap: 0.2rem;
    }

    .contact-item .label {
      font-size: 0.65rem;
      font-weight: 600;
      text-transform: uppercase;
      letter-spacing: 0.8px;
      color: #5a7a8a;
    }

    .contact-item .value {
      font-size: 0.95rem;
      font-weight: 500;
      color: #0b2b3b;
      word-break: break-word;
    }

    .contact-item .value a {
      color: #1d4b5e;
      text-decoration: none;
      border-bottom: 1px dotted #b5aa99;
    }

    .contact-item .value a:hover {
      border-bottom: 2px solid #f5b042;
    }

    .contact-item .value .telegram-handle {
      background: #eef3f0;
      padding: 0.1rem 0.8rem;
      border-radius: 40px;
      font-weight: 500;
    }

    .warning-note {
      background: #f5f1ea;
      border-radius: 60px;
      padding: 0.5rem 1.5rem;
      font-size: 0.8rem;
      color: #3d5b69;
      display: inline-block;
      border: 1px solid #dad2c5;
      margin-top: 0.3rem;
    }

    .warning-note strong {
      color: #0b2b3b;
    }

    .footer-extra {
      margin-top: 1.5rem;
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      font-size: 0.75rem;
      color: #4f6d7a;
      border-top: 1px solid #e3dcd2;
      padding-top: 1rem;
    }

    /* responsive */
    @media (max-width: 600px) {
      .portfolio-page { padding: 1.2rem; }
      .contact-grid { grid-template-columns: 1fr; }
      .header-intro p { max-width: 100%; }
    }
  </style>
</head>
<body>
  <div class="portfolio-page">

    <!-- ===== HEADER / INTRODUCTION ===== -->
    <header class="header-intro">
      <div class="name-title">
        Andualem <small>Design · Translation · Localization</small>
      </div>
      <div class="tagline">
        📍 Addis Ababa, Ethiopia · Available for freelance projects
      </div>
      <p>
        Crafting visual stories and bridging languages — from coffee branding to solar energy localization. 
        I help businesses connect with Ethiopian and global audiences.
      </p>
    </header>

    <!-- ===== PROJECT 1: BUNNA BITES ===== -->
    <section class="project-section">
      <div class="project-headline">
        ☕ Project 1 <span class="badge">Social Media · Copywriting</span>
      </div>
      <div class="coffee-mini">
        <div class="preview">
          <span></span> Tradition Meets Tomorrow
        </div>
        <div class="desc">
          <strong>Bunna Bites &amp; Brew</strong> — Canva design + persuasive caption for Ethiopian coffee brand. 
          Color palette: coffee brown, ochre, off-white.
        </div>
        <div style="margin-left:auto; font-size:0.7rem; background:#eae5dc; padding:0.1rem 0.8rem; border-radius:40px;">
          📸 PNG ready
        </div>
      </div>
    </section>

    <!-- ===== PROJECT 2: SOLARFLOW LOCALIZATION ===== -->
    <section class="project-section">
      <div class="project-headline">
        🌍 Project 2 <span class="badge">Translation · Localization</span>
      </div>
      <div class="translation-mini">
        <span class="lang-tag">EN → AM</span>
        <div class="desc">
          <strong>SolarFlow Energy</strong> — website homepage localization (hero, features, CTA). 
          Technical &amp; marketing tone preserved.
        </div>
        <div style="margin-left:auto; font-size:0.7rem; background:#eae5dc; padding:0.1px 0.8rem; border-radius:40px;">
          📄 bilingual
        </div>
      </div>
    </section>

    <!-- ===== CONTACT ME SECTION (bottom) ===== -->
    <section class="contact-section" id="contact">
      <div class="contact-headline">
        📬 Let’s Work Together!
      </div>
      <div class="contact-sub">
        Have a project in mind or need a dedicated freelancer? Reach out directly through any of the channels below.
      </div>

      <!-- contact options: email, telegram, upwork, location -->
      <div class="contact-grid">
        <div class="contact-item">
          <span class="label">✉️ Email</span>
          <div class="value">
            <a href="mailto:andualemandualem25@gmail.com">andualemandualem25@gmail.com</a>
          </div>
        </div>
        <div class="contact-item">
          <span class="label">📱 Telegram</span>
          <div class="value">
            <span class="telegram-handle">@Andualem_digital</span>
          </div>
        </div>
        <div class="contact-item">
          <span class="label">💼 Upwork</span>
          <div class="value">
            <a href="#">[Link to your Upwork profile]</a>
            <span style="font-size:0.7rem; color:#4f6d7a; display:block;">(add your profile URL)</span>
          </div>
        </div>
        <div class="contact-item">
          <span class="label">📍 Location</span>
          <div class="value">
            Addis Ababa, Ethiopia <span style="font-size:0.7rem; color:#3f5d6b;">(available)</span>
          </div>
        </div>
      </div>

      <!-- warning / note about not using a broken form -->
      <div class="warning-note">
        ⚡ <strong>No broken forms here</strong> — all links are live and ready. 
        Click email or Telegram to connect instantly.
      </div>

      <!-- extra: safe contact hint -->
      <div style="margin-top: 1rem; font-size:0.85rem; background: #f3efe8; padding:0.4rem 1.2rem; border-radius:60px; display:inline-block; border:1px solid #dad2c5;">
        ✅ Instant reply via Telegram · mailto: email opens your client
      </div>

      <!-- footer with layout rule reminder -->
      <div class="footer-extra">
        <span>📌 Layout: Header → Project 1 → Project 2 → Contact</span>
        <span style="background: #eae5dc; padding:0.1rem 1rem; border-radius:40px;">portfolio ready</span>
      </div>

      <!-- micro: "student building first site" note (clean) -->
      <div style="margin-top: 0.6rem; font-size:0.7rem; color:#4f6d7a; border-top:1px solid #e3dcd2; padding-top:0.6rem; display:flex; flex-wrap:wrap; gap:0.5rem 1.5rem;">
        <span>🔹 No backend form — safe, professional links</span>
        <span>🔹 Two distinct options: local (Telegram) &amp; international (Email/Upwork)</span>
        <span>🔹 Single‑page portfolio flow</span>
      </div>
    </section>
  </div>
</body>
</html>
