---
title: "Home"
layout: single
permalink: /
author_profile: true
---

<h2 style="color: #1a202c; font-weight: 800; margin-bottom: 20px;">Welcome to the Page</h2>

<p style="font-size: 1.15em; line-height: 1.7; color: #4a5568; text-align: justify; margin-bottom: 30px;">
  <strong style="color: #0076df;">Bridging quantum mechanics and materials science</strong> to understand and design next-generation organic electronics and spintronics. Please explore the <a href="/research/" style="color: #0076df; text-decoration: none; border-bottom: 1px solid #0076df;">Research section</a> for detailed descriptions of the researches.
</p>

<!-- ROTATING PUBLICATION IMAGES (4-SECOND INTERVAL) -->
<div style="width: 100%; height: 400px; background: #f8fafc; border-radius: 12px; overflow: hidden; margin-bottom: 40px; position: relative; border: 1px solid #e2e8f0; display: flex; flex-direction: column; align-items: center; justify-content: center;">
  
  <style>
    .home-gallery-container {
      position: relative;
      width: 100%;
      height: 300px;
      display: flex;
      align-items: center;
      justify-content: center;
    }
    .home-gallery-container img {
      position: absolute;
      width: 80%;
      height: 85%;
      object-fit: contain;
      opacity: 0;
      animation: fadeGallery 28s infinite; /* 7 images * 4 seconds = 28s */
    }
    
    /* Timing for 4 seconds per image */
    .home-gallery-container img:nth-child(1) { animation-delay: 0s; }
    .home-gallery-container img:nth-child(2) { animation-delay: 4s; }
    .home-gallery-container img:nth-child(3) { animation-delay: 8s; }
    .home-gallery-container img:nth-child(4) { animation-delay: 12s; }
    .home-gallery-container img:nth-child(5) { animation-delay: 16s; }
    .home-gallery-container img:nth-child(6) { animation-delay: 20s; }
    .home-gallery-container img:nth-child(7) { animation-delay: 24s; }
    
    @keyframes fadeGallery {
      0% { opacity: 0; }
      3.5% { opacity: 1; }
      10.5% { opacity: 1; }
      14.2% { opacity: 0; }
      100% { opacity: 0; }
    }

    .home-gallery-caption {
      position: absolute;
      bottom: 20px;
      width: 100%;
      text-align: center;
      color: #4a5568;
      font-size: 0.95em;
      font-weight: 500;
      z-index: 10;
    }
  </style>

  <div class="home-gallery-container">
    <img src="/images/tso-dft.png" alt="Publication Graphic">
    <img src="/images/toward.png" alt="Publication Graphic">
    <img src="/images/msde.png" alt="Publication Graphic">
    <img src="/images/combined.png" alt="Publication Graphic">
    <img src="/images/bodipy.png" alt="Publication Graphic">
    <img src="/images/converting.png" alt="Publication Graphic">
    <img src="/images/btp-toc.png" alt="Publication Graphic">
  </div>
  
  <div class="home-gallery-caption">
    <i>The Journal of Physical Chemistry C</i> <b>2026</b>, 130 (22), 7812–7825.
  </div>

</div>

<hr style="border: 0; border-top: 1px solid #eaeaea; margin: 40px 0;">

<!-- LATEST NEWS -->
<div style="background: #f8fafc; border-radius: 10px; padding: 25px; border-left: 4px solid #0076df; margin-bottom: 30px;">
  <h3 style="margin-top: 0; color: #1a202c; font-size: 1.2em; margin-bottom: 15px;">📢 Latest News</h3>
  <ul style="list-style-type: none; padding-left: 0; line-height: 1.8; color: #4a5568; font-size: 0.95em; margin-bottom: 0;">
    <li style="margin-bottom: 10px;"><strong style="color: #0076df;">Nov 2026:</strong> Invited Speaker at the 4th Asia-Europe Symposium on Chemistry and Materials (Skoltech, Moscow).</li>
    <li><strong style="color: #0076df;">Oct 2026:</strong> New research on Aza-Hydrocarbons for Inverted Singlet-Triplet Emitters published in <i>The Journal of Physical Chemistry Letters</i>.</li>
  </ul>
</div>

<!-- BHARATHIYAR QUOTES - UNIFIED WITH QUOTE ICON -->
<div style="background: #fffaf0; border-radius: 10px; padding: 30px; border-left: 4px solid #dd6b20; position: relative;">
  
  <!-- Large Quote Mark Icon -->
  <div style="position: absolute; top: 10px; left: 20px; font-size: 5em; color: #fbd38d; font-family: Georgia, serif; line-height: 1; opacity: 0.6;">“</div>

  <div style="text-align: center; position: relative; z-index: 2;">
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
