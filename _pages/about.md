---
title: "Home"
layout: single
permalink: /
author_profile: true
---

<h2 style="color: #1a202c; font-weight: 800; margin-bottom: 20px;">Welcome to the Page</h2>

<p style="font-size: 1.15em; line-height: 1.7; color: #4a5568; text-align: justify; margin-bottom: 30px;">
  <strong style="color: #0076df;">Bridging quantum mechanics and materials science</strong> to understand and design next-generation organic electronics and spintronics. Please explore the <a href="/research/" style="color: #0076df; text-decoration: none; border-bottom: 1px solid #0076df;">Research section</a> for detailed descriptions of current projects.
</p>

<!-- ROTATING PUBLICATION IMAGES -->
<div style="width: 100%; height: 300px; background: #f8fafc; border-radius: 12px; overflow: hidden; margin-bottom: 40px; position: relative; border: 1px solid #e2e8f0; display: flex; align-items: center; justify-content: center;">
  <style>
    .home-gallery img {
      position: absolute;
      width: 80%;
      height: 80%;
      object-fit: contain;
      opacity: 0;
      animation: fadeGallery 15s infinite;
    }
    .home-gallery img:nth-child(1) { animation-delay: 0s; }
    .home-gallery img:nth-child(2) { animation-delay: 5s; }
    .home-gallery img:nth-child(3) { animation-delay: 10s; }
    
    @keyframes fadeGallery {
      0% { opacity: 0; }
      10% { opacity: 1; }
      33% { opacity: 1; }
      43% { opacity: 0; }
      100% { opacity: 0; }
    }
  </style>
  <div class="home-gallery" style="width: 100%; height: 100%; position: relative; display: flex; align-items: center; justify-content: center;">
    <!-- REPLACE THESE src PATHS WITH YOUR ACTUAL PUBLICATION IMAGES -->
    <img src="/images/PLACEHOLDER_IMAGE_1.png" alt="Publication Graphic 1">
    <img src="/images/bodipy.png" alt="Publication Graphic 2">
    <img src="/images/btp-toc.png" alt="Publication Graphic 3">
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

<!-- BHARATHIYAR QUOTES - UNIFIED -->
<div style="background: #fffaf0; border-radius: 10px; padding: 30px; border-left: 4px solid #dd6b20; text-align: center;">
  <h4 style="color: #dd6b20; margin-top: 0; font-size: 1.3em; margin-bottom: 20px;">Mahakavi Bharathiyar</h4>
  
  <p style="font-size: 1.05em; font-weight: bold; color: #2d3748; margin-bottom: 5px;">
    "I want all my dreams to come true, And I want to make them mine soon."
  </p>
  <p style="font-size: 1em; color: #4a5568; margin-top: 0; margin-bottom: 20px; font-family: 'Times New Roman', serif;">
    "கனவு மெய்ப்பட வேண்டும், கைவசமாவது விரைவில் வேண்டும்"
  </p>

  <hr style="border: 0; border-top: 1px dashed #fbd38d; margin: 20px auto; width: 60%;">

  <p style="font-size: 1.05em; font-weight: bold; color: #2d3748; margin-bottom: 5px;">
    "Let all thoughts be accomplished, And only goodness be thought of."
  </p>
  <p style="font-size: 1em; color: #4a5568; margin-top: 0; margin-bottom: 0; font-family: 'Times New Roman', serif;">
    "எண்ணிய முடிதல் வேண்டும், நல்லவை எண்ணல் வேண்டும்"
  </p>
</div>
