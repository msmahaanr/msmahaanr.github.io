---
title: "Gallery"
layout: single
permalink: /gallery/
author_profile: false
---

{% raw %}
<style>
  /* Popup image viewer */
  .lightbox-modal {
    display: none; 
    position: fixed; 
    z-index: 99999; 
    left: 0; top: 0; width: 100%; height: 100%; 
    background-color: rgba(0,0,0,0.95); 
    align-items: center; justify-content: center;
  }
  .lightbox-img {
    max-width: 95vw; 
    max-height: 90vh; 
    object-fit: contain;
    border-radius: 5px; 
    box-shadow: 0 0 20px rgba(0,0,0,0.8);
  }
  /* Arrows */
  .lightbox-arrow {
    position: absolute; 
    top: 50%; 
    transform: translateY(-50%); 
    color: white; 
    font-size: 50px; 
    cursor: pointer; 
    user-select: none;
    background: rgba(255,255,255,0.15);
    padding: 10px 30px;
    border-radius: 10px;
    transition: 0.3s;
  }
  .lightbox-arrow:hover {
    background: rgba(255,255,255,0.4);
  }
  .lightbox-prev { left: 20px; }
  .lightbox-next { right: 20px; }
  
  /* X Close Button - pushed down to avoid the top menu */
  .lightbox-close {
    position: absolute; 
    top: 70px; 
    right: 30px; 
    color: white; 
    font-size: 50px; 
    cursor: pointer; 
    font-weight: bold;
    transition: 0.3s;
  }
  .lightbox-close:hover {
    color: #ff4d4d;
  }
</style>

<!-- The Image Viewer (Hidden by default) -->
<div id="lightboxModal" class="lightbox-modal" onclick="if(event.target === this) closeLightbox()">
  <div class="lightbox-close" onclick="closeLightbox()">✕</div>
  <div id="lightboxPrev" class="lightbox-arrow lightbox-prev" onclick="changeLightbox(-1, event)">&#10094;</div>
  <img id="lightboxMainImg" class="lightbox-img" src="">
  <div id="lightboxNext" class="lightbox-arrow lightbox-next" onclick="changeLightbox(1, event)">&#10095;</div>
</div>
{% endraw %}

<div class="full">

<!-- ================= Moscow Visit ================= -->
<div style="display: flex; justify-content: space-between; align-items: flex-start; margin-bottom: 30px;">
  <div style="flex: 1.4; padding-right: 30px;">
    <div class="pub-title" style="font-weight: bold; font-size: 1.1em; margin-bottom: 5px;">Moscow Visit</div>
    <div class="pub-journal" style="margin-bottom: 5px;">Moscow, Russia</div>
    <div style="display: flex; flex-wrap: wrap; gap: 8px; margin-top: 10px;">
      <img src="/images/Moscow Visit_1.jpg" onclick="openLightbox('moscowvisit', 0)" style="width: 80px; height: 80px; object-fit: cover; border-radius: 5px; cursor: pointer; box-shadow: 0 2px 5px rgba(0,0,0,0.1);">
      <img src="/images/Moscow Visit_2.jpg" onclick="openLightbox('moscowvisit', 1)" style="width: 80px; height: 80px; object-fit: cover; border-radius: 5px; cursor: pointer; box-shadow: 0 2px 5px rgba(0,0,0,0.1);">
      <img src="/images/Moscow Visit_3.jpg" onclick="openLightbox('moscowvisit', 2)" style="width: 80px; height: 80px; object-fit: cover; border-radius: 5px; cursor: pointer; box-shadow: 0 2px 5px rgba(0,0,0,0.1);">
      <img src="/images/Moscow Visit_4.jpg" onclick="openLightbox('moscowvisit', 3)" style="width: 80px; height: 80px; object-fit: cover; border-radius: 5px; cursor: pointer; box-shadow: 0 2px 5px rgba(0,0,0,0.1);">
      <img src="/images/Moscow Visit_5.jpg" onclick="openLightbox('moscowvisit', 4)" style="width: 80px; height: 80px; object-fit: cover; border-radius: 5px; cursor: pointer; box-shadow: 0 2px 5px rgba(0,0,0,0.1);">
      <img src="/images/Moscow Visit_6.jpg" onclick="openLightbox('moscowvisit', 5)" style="width: 80px; height: 80px; object-fit: cover; border-radius: 5px; cursor: pointer; box-shadow: 0 2px 5px rgba(0,0,0,0.1);">
      <img src="/images/Moscow Visit_7.jpg" onclick="openLightbox('moscowvisit', 6)" style="width: 80px; height: 80px; object-fit: cover; border-radius: 5px; cursor: pointer; box-shadow: 0 2px 5px rgba(0,0,0,0.1);">
      <img src="/images/Moscow Visit_8.jpg" onclick="openLightbox('moscowvisit', 7)" style="width: 80px; height: 80px; object-fit: cover; border-radius: 5px; cursor: pointer; box-shadow: 0 2px 5px rgba(0,0,0,0.1);">
      <img src="/images/Moscow Visit_9.jpg" onclick="openLightbox('moscowvisit', 8)" style="width: 80px; height: 80px; object-fit: cover; border-radius: 5px; cursor: pointer; box-shadow: 0 2px 5px rgba(0,0,0,0.1);">
      <img src="/images/Moscow Visit_10.jpg" onclick="openLightbox('moscowvisit', 9)" style="width: 80px; height: 80px; object-fit: cover; border-radius: 5px; cursor: pointer; box-shadow: 0 2px 5px rgba(0,0,0,0.1);">
      <img src="/images/Moscow Visit_11.jpg" onclick="openLightbox('moscowvisit', 10)" style="width: 80px; height: 80px; object-fit: cover; border-radius: 5px; cursor: pointer; box-shadow: 0 2px 5px rgba(0,0,0,0.1);">
      <img src="/images/Moscow Visit_12.jpg" onclick="openLightbox('moscowvisit', 11)" style="width: 80px; height: 80px; object-fit: cover; border-radius: 5px; cursor: pointer; box-shadow: 0 2px 5px rgba(0,0,0,0.1);">
      <img src="/images/Moscow Visit_13.jpg" onclick="openLightbox('moscowvisit', 12)" style="width: 80px; height: 80px; object-fit: cover; border-radius: 5px; cursor: pointer; box-shadow: 0 2px 5px rgba(0,0,0,0.1);">
      <img src="/images/Moscow Visit_14.jpg" onclick="openLightbox('moscowvisit', 13)" style="width: 80px; height: 80px; object-fit: cover; border-radius: 5px; cursor: pointer; box-shadow: 0 2px 5px rgba(0,0,0,0.1);">
    </div>
  </div>
  <div style="flex: 0 0 35%;">
    <img src="/images/Moscow Visit_1.jpg" onclick="openLightbox('moscowvisit', 0)" style="width: 100%; height: auto; border-radius: 5px; cursor: pointer; box-shadow: 0 2px 5px rgba(0,0,0,0.1);">
  </div>
</div>
<hr style="border: 0; border-top: 1px solid #e0e0e0; margin: 20px 0;">

<!-- ================= Moscow Conference ================= -->
<div style="display: flex; justify-content: space-between; align-items: flex-start; margin-bottom: 30px;">
  <div style="flex: 1.4; padding-right: 30px;">
    <div class="pub-title" style="font-weight: bold; font-size: 1.1em; margin-bottom: 5px;">4th Asia-Europe Symposium — Invited Talk</div>
    <div class="pub-journal" style="margin-bottom: 5px;"><b>November 16–18, 2026</b> · Skoltech, Moscow</div>
    <div style="display: flex; flex-wrap: wrap; gap: 8px; margin-top: 10px;">
      <img src="/images/4th Asia-Europe Symposium on Chemistry and Materials, Invited Talk, November 16 to 18, 2026 at Skolkovo Institute of Science and Technology (Skoltech), Moscow_1.jpg" onclick="openLightbox('moscowconf', 0)" style="width: 80px; height: 80px; object-fit: cover; border-radius: 5px; cursor: pointer; box-shadow: 0 2px 5px rgba(0,0,0,0.1);">
      <img src="/images/4th Asia-Europe Symposium on Chemistry and Materials, Invited Talk, November 16 to 18, 2026 at Skolkovo Institute of Science and Technology (Skoltech), Moscow_2.jpg" onclick="openLightbox('moscowconf', 1)" style="width: 80px; height: 80px; object-fit: cover; border-radius: 5px; cursor: pointer; box-shadow: 0 2px 5px rgba(0,0,0,0.1);">
      <img src="/images/4th Asia-Europe Symposium on Chemistry and Materials, Invited Talk, November 16 to 18, 2026 at Skolkovo Institute of Science and Technology (Skoltech), Moscow_3.jpg" onclick="openLightbox('moscowconf', 2)" style="width: 80px; height: 80px; object-fit: cover; border-radius: 5px; cursor: pointer; box-shadow: 0 2px 5px rgba(0,0,0,0.1);">
      <img src="/images/4th Asia-Europe Symposium on Chemistry and Materials, Invited Talk, November 16 to 18, 2026 at Skolkovo Institute of Science and Technology (Skoltech), Moscow_4.jpg" onclick="openLightbox('moscowconf', 3)" style="width: 80px; height: 80px; object-fit: cover; border-radius: 5px; cursor: pointer; box-shadow: 0 2px 5px rgba(0,0,0,0.1);">
      <img src="/images/4th Asia-Europe Symposium on Chemistry and Materials, Invited Talk, November 16 to 18, 2026 at Skolkovo Institute of Science and Technology (Skoltech), Moscow_5.jpg" onclick="openLightbox('moscowconf', 4)" style="width: 80px; height: 80px; object-fit: cover; border-radius: 5px; cursor: pointer; box-shadow: 0 2px 5px rgba(0,0,0,0.1);">
      <img src="/images/4th Asia-Europe Symposium on Chemistry and Materials, Invited Talk, November 16 to 18, 2026 at Skolkovo Institute of Science and Technology (Skoltech), Moscow_6.jpg" onclick="openLightbox('moscowconf', 5)" style="width: 80px; height: 80px; object-fit: cover; border-radius: 5px; cursor: pointer; box-shadow: 0 2px 5px rgba(0,0,0,0.1);">
      <img src="/images/4th Asia-Europe Symposium on Chemistry and Materials, Invited Talk, November 16 to 18, 2026 at Skolkovo Institute of Science and Technology (Skoltech), Moscow_7.jpg" onclick="openLightbox('moscowconf', 6)" style="width: 80px; height: 80px; object-fit: cover; border-radius: 5px; cursor: pointer; box-shadow: 0 2px 5px rgba(0,0,0,0.1);">
    </div>
  </div>
  <div style="flex: 0 0 35%;">
    <img src="/images/4th Asia-Europe Symposium on Chemistry and Materials, Invited Talk, November 16 to 18, 2026 at Skolkovo Institute of Science and Technology (Skoltech), Moscow_1.jpg" onclick="openLightbox('moscowconf', 0)" style="width: 100%; height: auto; border-radius: 5px; cursor: pointer; box-shadow: 0 2px 5px rgba(0,0,0,0.1);">
  </div>
</div>
<hr style="border: 0; border-top: 1px solid #e0e0e0; margin: 20px 0;">

<!-- ================= Yangtai Mountain ================= -->
<div style="display: flex; justify-content: space-between; align-items: flex-start; margin-bottom: 30px;">
  <div style="flex: 1.4; padding-right: 30px;">
    <div class="pub-title" style="font-weight: bold; font-size: 1.1em; margin-bottom: 5px;">At Yangtai Mountain</div>
    <div class="pub-journal" style="margin-bottom: 5px;"><b>November 15, 2025</b> · Shenzhen</div>
  </div>
  <div style="flex: 0 0 35%;">
    <img src="/images/At Yangtai Mountain on Nov 15, 2025.jpg" onclick="openLightbox('yangtai', 0)" style="width: 100%; height: auto; border-radius: 5px; cursor: pointer; box-shadow: 0 2px 5px rgba(0,0,0,0.1);">
  </div>
</div>
<hr style="border: 0; border-top: 1px solid #e0e0e0; margin: 20px 0;">

<!-- ================= Shanghai Visit ================= -->
<div style="display: flex; justify-content: space-between; align-items: flex-start; margin-bottom: 30px;">
  <div style="flex: 1.4; padding-right: 30px;">
    <div class="pub-title" style="font-weight: bold; font-size: 1.1em; margin-bottom: 5px;">Shanghai Visit</div>
    <div class="pub-journal" style="margin-bottom: 5px;">Shanghai, China</div>
    <div style="display: flex; flex-wrap: wrap; gap: 8px; margin-top: 10px;">
      <img src="/images/Shanghai visi_1.jpg" onclick="openLightbox('shanghaivisit', 0)" style="width: 80px; height: 80px; object-fit: cover; border-radius: 5px; cursor: pointer; box-shadow: 0 2px 5px rgba(0,0,0,0.1);">
      <img src="/images/Shanghai visi_2.jpg" onclick="openLightbox('shanghaivisit', 1)" style="width: 80px; height: 80px; object-fit: cover; border-radius: 5px; cursor: pointer; box-shadow: 0 2px 5px rgba(0,0,0,0.1);">
      <img src="/images/Shanghai visi_3.jpg" onclick="openLightbox('shanghaivisit', 2)" style="width: 80px; height: 80px; object-fit: cover; border-radius: 5px; cursor: pointer; box-shadow: 0 2px 5px rgba(0,0,0,0.1);">
      <img src="/images/Shanghai visi_4.jpg" onclick="openLightbox('shanghaivisit', 3)" style="width: 80px; height: 80px; object-fit: cover; border-radius: 5px; cursor: pointer; box-shadow: 0 2px 5px rgba(0,0,0,0.1);">
      <img src="/images/Shanghai visi_5.jpg" onclick="openLightbox('shanghaivisit', 4)" style="width: 80px; height: 80px; object-fit: cover; border-radius: 5px; cursor: pointer; box-shadow: 0 2px 5px rgba(0,0,0,0.1);">
    </div>
  </div>
  <div style="flex: 0 0 35%;">
    <img src="/images/Shanghai visi_1.jpg" onclick="openLightbox('shanghaivisit', 0)" style="width: 100%; height: auto; border-radius: 5px; cursor: pointer; box-shadow: 0 2px 5px rgba(0,0,0,0.1);">
  </div>
</div>
<hr style="border: 0; border-top: 1px solid #e0e0e0; margin: 20px 0;">

<!-- ================= Shanghai Conference ================= -->
<div style="display: flex; justify-content: space-between; align-items: flex-start; margin-bottom: 30px;">
  <div style="flex: 1.4; padding-right: 30px;">
    <div class="pub-title" style="font-weight: bold; font-size: 1.1em; margin-bottom: 5px;">15th China-Japan Bilateral Symposium</div>
    <div class="pub-journal" style="margin-bottom: 5px;">Soochow University, Suzhou, China</div>
  </div>
  <div style="flex: 0 0 35%;">
    <img src="/images/15th China-Japan Bilateral Symposium on Electrical Conductivity, Photoconductivity and Related Phenomena in Organic Solids, Soochow University, Suzhou, China.jpg" onclick="openLightbox('shanghaiconf', 0)" style="width: 100%; height: auto; border-radius: 5px; cursor: pointer; box-shadow: 0 2px 5px rgba(0,0,0,0.1);">
  </div>
</div>
<hr style="border: 0; border-top: 1px solid #e0e0e0; margin: 20px 0;">

<!-- ================= Maluan Mountain ================= -->
<div style="display: flex; justify-content: space-between; align-items: flex-start; margin-bottom: 30px;">
  <div style="flex: 1.4; padding-right: 30px;">
    <div class="pub-title" style="font-weight: bold; font-size: 1.1em; margin-bottom: 5px;">At the Maluan Mountain Country Park</div>
    <div class="pub-journal" style="margin-bottom: 5px;"><b>September 12, 2026</b> · Shenzhen</div>
    <div style="display: flex; flex-wrap: wrap; gap: 8px; margin-top: 10px;">
      <img src="/images/At the Maluan Mountain Country Park on Sep 12, 2026_Photo_1.jpg" onclick="openLightbox('maluan', 0)" style="width: 80px; height: 80px; object-fit: cover; border-radius: 5px; cursor: pointer; box-shadow: 0 2px 5px rgba(0,0,0,0.1);">
      <img src="/images/At the Maluan Mountain Country Park on Sep 12, 2026_Photo_2.jpg" onclick="openLightbox('maluan', 1)" style="width: 80px; height: 80px; object-fit: cover; border-radius: 5px; cursor: pointer; box-shadow: 0 2px 5px rgba(0,0,0,0.1);">
      <img src="/images/At the Maluan Mountain Country Park on Sep 12, 2026_Photo_3.jpg" onclick="openLightbox('maluan', 2)" style="width: 80px; height: 80px; object-fit: cover; border-radius: 5px; cursor: pointer; box-shadow: 0 2px 5px rgba(0,0,0,0.1);">
    </div>
  </div>
  <div style="flex: 0 0 35%;">
    <img src="/images/At the Maluan Mountain Country Park on Sep 12, 2026_Photo_1.jpg" onclick="openLightbox('maluan', 0)" style="width: 100%; height: auto; border-radius: 5px; cursor: pointer; box-shadow: 0 2px 5px rgba(0,0,0,0.1);">
  </div>
</div>
<hr style="border: 0; border-top: 1px solid #e0e0e0; margin: 20px 0;">

<!-- ================= CUHK Campus Visit ================= -->
<div style="display: flex; justify-content: space-between; align-items: flex-start; margin-bottom: 30px;">
  <div style="flex: 1.4; padding-right: 30px;">
    <div class="pub-title" style="font-weight: bold; font-size: 1.1em; margin-bottom: 5px;">CUHK(SZ) Campus Visit</div>
    <div class="pub-journal" style="margin-bottom: 5px;">CUHK-Shenzhen</div>
    <div style="display: flex; flex-wrap: wrap; gap: 8px; margin-top: 10px;">
      <img src="/images/campus visit of CUHKSZ_1.jpg" onclick="openLightbox('campusvisit', 0)" style="width: 80px; height: 80px; object-fit: cover; border-radius: 5px; cursor: pointer; box-shadow: 0 2px 5px rgba(0,0,0,0.1);">
      <img src="/images/campus visit of CUHKSZ_2.jpg" onclick="openLightbox('campusvisit', 1)" style="width: 80px; height: 80px; object-fit: cover; border-radius: 5px; cursor: pointer; box-shadow: 0 2px 5px rgba(0,0,0,0.1);">
      <img src="/images/campus visit of CUHKSZ_3.jpg" onclick="openLightbox('campusvisit', 2)" style="width: 80px; height: 80px; object-fit: cover; border-radius: 5px; cursor: pointer; box-shadow: 0 2px 5px rgba(0,0,0,0.1);">
    </div>
  </div>
  <div style="flex: 0 0 35%;">
    <img src="/images/campus visit of CUHKSZ_1.jpg" onclick="openLightbox('campusvisit', 0)" style="width: 100%; height: auto; border-radius: 5px; cursor: pointer; box-shadow: 0 2px 5px rgba(0,0,0,0.1);">
  </div>
</div>
<hr style="border: 0; border-top: 1px solid #e0e0e0; margin: 20px 0;">

<!-- ================= CUHK Library ================= -->
<div style="display: flex; justify-content: space-between; align-items: flex-start; margin-bottom: 30px;">
  <div style="flex: 1.4; padding-right: 30px;">
    <div class="pub-title" style="font-weight: bold; font-size: 1.1em; margin-bottom: 5px;">CUHK(SZ) Library Visit</div>
    <div class="pub-journal" style="margin-bottom: 5px;">CUHK-Shenzhen</div>
    <div style="display: flex; flex-wrap: wrap; gap: 8px; margin-top: 10px;">
      <img src="/images/library_1.jpg" onclick="openLightbox('library', 0)" style="width: 80px; height: 80px; object-fit: cover; border-radius: 5px; cursor: pointer; box-shadow: 0 2px 5px rgba(0,0,0,0.1);">
      <img src="/images/library_2.jpg" onclick="openLightbox('library', 1)" style="width: 80px; height: 80px; object-fit: cover; border-radius: 5px; cursor: pointer; box-shadow: 0 2px 5px rgba(0,0,0,0.1);">
    </div>
  </div>
  <div style="flex: 0 0 35%;">
    <img src="/images/library_1.jpg" onclick="openLightbox('library', 0)" style="width: 100%; height: auto; border-radius: 5px; cursor: pointer; box-shadow: 0 2px 5px rgba(0,0,0,0.1);">
  </div>
</div>
<hr style="border: 0; border-top: 1px solid #e0e0e0; margin: 20px 0;">

<!-- ================= CUHKSZ Campus (Jun 14) ================= -->
<div style="display: flex; justify-content: space-between; align-items: flex-start; margin-bottom: 30px;">
  <div style="flex: 1.4; padding-right: 30px;">
    <div class="pub-title" style="font-weight: bold; font-size: 1.1em; margin-bottom: 5px;">At the CUHKSZ Campus</div>
    <div class="pub-journal" style="margin-bottom: 5px;"><b>June 14, 2025</b> · CUHK-Shenzhen</div>
  </div>
  <div style="flex: 0 0 35%;">
    <img src="/images/At the CUHKSZ campus on jun 14 2025.jpg" onclick="openLightbox('cuhksz2', 0)" style="width: 100%; height: auto; border-radius: 5px; cursor: pointer; box-shadow: 0 2px 5px rgba(0,0,0,0.1);">
  </div>
</div>
<hr style="border: 0; border-top: 1px solid #e0e0e0; margin: 20px 0;">

<!-- ================= CUHK(SZ) Campus (Apr 25) ================= -->
<div style="display: flex; justify-content: space-between; align-items: flex-start; margin-bottom: 30px;">
  <div style="flex: 1.4; padding-right: 30px;">
    <div class="pub-title" style="font-weight: bold; font-size: 1.1em; margin-bottom: 5px;">At the CUHK(SZ) Campus</div>
    <div class="pub-journal" style="margin-bottom: 5px;"><b>April 25, 2025</b> · CUHK-Shenzhen</div>
  </div>
  <div style="flex: 0 0 35%;">
    <img src="/images/At the CUHK(SZ) campus on Apr 25, 2025.jpg" onclick="openLightbox('cuhksz1', 0)" style="width: 100%; height: auto; border-radius: 5px; cursor: pointer; box-shadow: 0 2px 5px rgba(0,0,0,0.1);">
  </div>
</div>
<hr style="border: 0; border-top: 1px solid #e0e0e0; margin: 20px 0;">

<!-- ================= PhD Graduation ================= -->
<div style="display: flex; justify-content: space-between; align-items: flex-start; margin-bottom: 30px;">
  <div style="flex: 1.4; padding-right: 30px;">
    <div class="pub-title" style="font-weight: bold; font-size: 1.1em; margin-bottom: 5px;">PhD Graduation at SRMIST</div>
    <div class="pub-journal" style="margin-bottom: 5px;"><b>January 10, 2025</b> · Chennai</div>
  </div>
  <div style="flex: 0 0 35%;">
    <img src="/images/Phd_10_2025.jpg" onclick="openLightbox('phd', 0)" style="width: 100%; height: auto; border-radius: 5px; cursor: pointer; box-shadow: 0 2px 5px rgba(0,0,0,0.1);">
  </div>
</div>

</div>

{% raw %}
<script>
  var galleryData = {
    'moscowvisit': [
      '/images/Moscow Visit_1.jpg', '/images/Moscow Visit_2.jpg', '/images/Moscow Visit_3.jpg', 
      '/images/Moscow Visit_4.jpg', '/images/Moscow Visit_5.jpg', '/images/Moscow Visit_6.jpg', 
      '/images/Moscow Visit_7.jpg', '/images/Moscow Visit_8.jpg', '/images/Moscow Visit_9.jpg', 
      '/images/Moscow Visit_10.jpg', '/images/Moscow Visit_11.jpg', '/images/Moscow Visit_12.jpg', 
      '/images/Moscow Visit_13.jpg', '/images/Moscow Visit_14.jpg'
    ],
    'moscowconf': [
      '/images/4th Asia-Europe Symposium on Chemistry and Materials, Invited Talk, November 16 to 18, 2026 at Skolkovo Institute of Science and Technology (Skoltech), Moscow_1.jpg',
      '/images/4th Asia-Europe Symposium on Chemistry and Materials, Invited Talk, November 16 to 18, 2026 at Skolkovo Institute of Science and Technology (Skoltech), Moscow_2.jpg',
      '/images/4th Asia-Europe Symposium on Chemistry and Materials, Invited Talk, November 16 to 18, 2026 at Skolkovo Institute of Science and Technology (Skoltech), Moscow_3.jpg',
      '/images/4th Asia-Europe Symposium on Chemistry and Materials, Invited Talk, November 16 to 18, 2026 at Skolkovo Institute of Science and Technology (Skoltech), Moscow_4.jpg',
      '/images/4th Asia-Europe Symposium on Chemistry and Materials, Invited Talk, November 16 to 18, 2026 at Skolkovo Institute of Science and Technology (Skoltech), Moscow_5.jpg',
      '/images/4th Asia-Europe Symposium on Chemistry and Materials, Invited Talk, November 16 to 18, 2026 at Skolkovo Institute of Science and Technology (Skoltech), Moscow_6.jpg',
      '/images/4th Asia-Europe Symposium on Chemistry and Materials, Invited Talk, November 16 to 18, 2026 at Skolkovo Institute of Science and Technology (Skoltech), Moscow_7.jpg'
    ],
    'yangtai': ['/images/At Yangtai Mountain on Nov 15, 2025.jpg'],
    'shanghaivisit': [
      '/images/Shanghai visi_1.jpg', '/images/Shanghai visi_2.jpg', '/images/Shanghai visi_3.jpg', 
      '/images/Shanghai visi_4.jpg', '/images/Shanghai visi_5.jpg'
    ],
    'shanghaiconf': ['/images/15th China-Japan Bilateral Symposium on Electrical Conductivity, Photoconductivity and Related Phenomena in Organic Solids, Soochow University, Suzhou, China.jpg'],
    'maluan': [
      '/images/At the Maluan Mountain Country Park on Sep 12, 2026_Photo_1.jpg',
      '/images/At the Maluan Mountain Country Park on Sep 12, 2026_Photo_2.jpg',
      '/images/At the Maluan Mountain Country Park on Sep 12, 2026_Photo_3.jpg'
    ],
    'campusvisit': [
      '/images/campus visit of CUHKSZ_1.jpg', '/images/campus visit of CUHKSZ_2.jpg', '/images/campus visit of CUHKSZ_3.jpg'
    ],
    'library': ['/images/library_1.jpg', '/images/library_2.jpg'],
    'cuhksz2': ['/images/At the CUHKSZ campus on jun 14 2025.jpg'],
    'cuhksz1': ['/images/At the CUHK(SZ) campus on Apr 25, 2025.jpg'],
    'phd': ['/images/Phd_10_2025.jpg']
  };

  var currentGroup = [];
  var currentIndex = 0;

  function openLightbox(groupName, index) {
    if (!galleryData[groupName]) return;
    currentGroup = galleryData[groupName];
    currentIndex = index;
    document.getElementById('lightboxMainImg').src = currentGroup[currentIndex];
    document.getElementById('lightboxModal').style.display = 'flex';
    
    var prevArrow = document.getElementById('lightboxPrev');
    var nextArrow = document.getElementById('lightboxNext');
    if (currentGroup.length === 1) {
      prevArrow.style.display = 'none';
      nextArrow.style.display = 'none';
    } else {
      prevArrow.style.display = 'block';
      nextArrow.style.display = 'block';
    }
  }

  function closeLightbox() {
    document.getElementById('lightboxModal').style.display = 'none';
  }

  function changeLightbox(direction, event) {
    if(event) event.stopPropagation();
    currentIndex += direction;
    if (currentIndex >= currentGroup.length) currentIndex = 0;
    if (currentIndex < 0) currentIndex = currentGroup.length - 1;
    document.getElementById('lightboxMainImg').src = currentGroup[currentIndex];
  }
</script>
{% endraw %}
