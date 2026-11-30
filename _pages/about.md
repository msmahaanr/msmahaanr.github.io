---
title: "Home"
layout: single
permalink: /
author_profile: true
---

<h2 style="color: #1a202c; font-weight: 800; margin-bottom: 20px;">Welcome to the Page</h2>

<p style="font-size: 1.15em; line-height: 1.7; color: #4a5568; text-align: justify; margin-bottom: 40px;">
  <strong style="color: #0076df;">Bridging quantum mechanics and materials science</strong> to understand and design next-generation organic electronics and spintronics. Please explore the <a href="/research/" style="color: #0076df; text-decoration: none; border-bottom: 1px solid #0076df;">Research section</a> for detailed descriptions of the researches.
</p>

<!-- TERMINAL SECTION -->
<div style="background: linear-gradient(135deg, #0f172a 0%, #1e3a8a 100%); color: #e2e8f0; font-family: 'Courier New', Courier, monospace; padding: 25px; border-radius: 10px; margin-bottom: 40px; box-shadow: 0 10px 25px rgba(0,0,0,0.2);">
  <div style="color: #94a3b8; font-size: 0.9em; margin-bottom: 15px; letter-spacing: 1px;">// EXECUTING COMPUTATIONAL WORKFLOW //</div>
  <div style="font-size: 1.1em; margin-bottom: 8px;"><span style="color: #34d399;">></span> INITIALIZING EXCITED-STATE CALCULATIONS...</div>
  <div style="font-size: 1.1em; margin-bottom: 8px;"><span style="color: #34d399;">></span> Methods: DFT | TD-DFT | QM/MM</div>
  <div style="font-size: 1.1em; margin-bottom: 8px;"><span style="color: #34d399;">></span> Focus: TADF | IST | CPL | RTP</div>
  <div style="font-size: 1.1em; color: #60a5fa; font-weight: bold;">> Status: Ready to explore photophysical mechanisms.</div>
</div>

<!-- ROTATING PUBLICATION IMAGES (4-SECOND INTERVAL) WITH CORRESPONDING CITATIONS -->
<div style="width: 100%; height: 420px; background: #f8fafc; border-radius: 12px; overflow: hidden; margin-bottom: 40px; position: relative; border: 1px solid #e2e8f0; box-shadow: 0 4px 15px rgba(0,0,0,0.05);">
  
  <style>
    .gallery-slide {
      position: absolute;
      top: 0; left: 0; width: 100%; height: 100%;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      opacity: 0;
      animation: fadeGallery 28s infinite; 
    }
    
    .gallery-slide img {
      width: 80%;
      height: 70%;
      object-fit: contain;
      margin-bottom: 10px;
    }
    
    .gallery-caption {
      font-size: 0.95em;
      color: #4a5568;
      text-align: center;
      padding: 0 20px;
    }

    /* Timing for 7 images at 4 seconds each = 28s total */
    .gallery-slide:nth-child(1) { animation-delay: 0s; }
    .gallery-slide:nth-child(2) { animation-delay: 4s; }
    .gallery-slide:nth-child(3) { animation-delay: 8s; }
    .gallery-slide:nth-child(4) { animation-delay: 12s; }
    .gallery-slide:nth-child(5) { animation-delay: 16s; }
    .gallery-slide:nth-child(6) { animation-delay: 20s; }
    .gallery-slide:nth-child(7) { animation-delay: 24s; }
    
    @keyframes fadeGallery {
      0% { opacity: 0; }
      3.5% { opacity: 1; }
      10.5% { opacity: 1; }
      14.2% { opacity: 0; }
      100% { opacity: 0; }
    }
  </style>

  <!-- Slide 1 -->
  <div class="gallery-slide">
    <img src="/images/tso-dft.png" alt="Publication Graphic">
    <div class="gallery-caption"><i>The Journal of Physical Chemistry Letters</i> <b>2026</b>, 17 (22), 6233–6244.</div>
  </div>
  
  <!-- Slide 2 -->
  <div class="gallery-slide">
    <img src="/images/toward.png" alt="Publication Graphic">
    <div class="gallery-caption"><i>The Journal of Physical Chemistry C</i> <b>2026</b>, 130 (22), 7812–7825.</div>
  </div>
  
  <!-- Slide 3 -->
  <div class="gallery-slide">
    <img src="/images/msde.png" alt="Publication Graphic">
    <div class="gallery-caption"><i>Molecular Systems Design & Engineering</i> <b>2025</b>, 10 (2), 102–114.</div>
  </div>
  
  <!-- Slide 4 -->
  <div class="gallery-slide">
    <img src="/images/combined.png" alt="Publication Graphic">
    <div class="gallery-caption"><i>The Journal of Physical Chemistry A</i> <b>2024</b>, 128 (13), 2611–2628.</div>
  </div>
  
  <!-- Slide 5 -->
  <div class="gallery-slide">
    <img src="/images/bodipy.png" alt="Publication Graphic">
    <div class="gallery-caption"><i>The Journal of Physical Chemistry C</i> <b>2024</b>, 128 (33), 14085–14099.</div>
  </div>
  
  <!-- Slide 6 -->
  <div class="gallery-slide">
    <img src="/images/converting.png" alt="Publication Graphic">
    <div class="gallery-caption"><i>ChemPhotoChem</i> <b>2024</b>, 8 (4).</div>
  </div>
  
  <!-- Slide 7 -->
  <div class="gallery-slide">
    <img src="/images/btp-toc.png" alt="Publication Graphic">
    <div class="gallery-caption"><i>The Journal of Physical Chemistry A</i> <b>2023</b>, 127 (50), 10570–10582.</div>
  </div>

</div>

<!-- LATEST NEWS -->
<div style="background: #f8fafc; border-radius: 10px; padding: 25px; border-left: 4px solid #0076df; margin-bottom: 30px; box-shadow: 0 4px 15px rgba(0,0,0,0.05);">
  <h3 style="margin-top: 0; color: #1a202c; font-size: 1.2em; margin-bottom: 15px;">📢 Latest News</h3>
  <ul style="list-style-type: none; padding-left: 0; line-height: 1.8; color: #4a5568; font-size: 0.95em; margin-bottom: 0;">
    <li style="margin-bottom: 10px;"><strong style="color: #0076df;">Nov 2026:</strong> Invited Speaker at the 4th Asia-Europe Symposium on Chemistry and Materials (Skoltech, Moscow).</li>
    <li><strong style="color: #0076df;">Oct 2026:</strong> New research on Aza-Hydrocarbons for Inverted Singlet-Triplet Emitters published in <i>The Journal of Physical Chemistry Letters</i>.</li>
  </ul>
</div>

<!-- BHARATHIYAR QUOTES -->
<div style="background: #fffaf0; border-radius: 10px; padding: 30px; border-left: 4px solid #dd6b20; position: relative; box-shadow: 0 4px 15px rgba(0,0,0,0.05);">
  
  <div style="position: absolute; top: 10px; left: 20px; font-size: 5em; color: #fbd38d; font-family: Georgia, serif; line-height: 1; opacity: 0.6;">“</div>

  <div style="text-align: center; position: relative; z-index: 2;">
    
    <div style="font-size: 2.5em; margin-bottom: 10px;">🪶</div>

    <h4 style="color: #dd6b20; margin-top: 0; font-size: 1.3em; margin-bottom: 25px; font-weight: bold;">Mahakavi Bharathiyar</h4>
    
    <p style="font-size: 1.05em; font-weight: bold; color: #2d3748; margin-bottom: 5px;">
      "The dream must come true."
    </p>
    <p style="font-size: 1em; color: #4a5568; margin-top: 0; margin-bottom: 20px; font-family: 'Times New Roman', serif;">
      "கனவு மெய்ப்பட வேண்டும்"
    </p>

    <hr style="border: 0; border-top: 1px dashed #fbd38d; margin: 20px auto; width: 60%;">

    <p style="font-size: 1.05em; font-weight: bold; color: #2d3748; margin-bottom: 5px;">
      "We must accomplish what we set out to do, and we must think good thoughts."
    </p>
    <p style="font-size: 1em; color: #4a5568; margin-top: 0; margin-bottom: 0; font-family: 'Times New Roman', serif;">
      "எண்ணிய முடிதல் வேண்டும், நல்லவை எண்ணல் வேண்டும்"
    </p>
  </div>
</div>
