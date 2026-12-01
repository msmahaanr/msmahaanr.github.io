---
layout: single
author_profile: false
---

{% assign group = page.group | default: "none" %}
{% assign index = page.index | default: 0 | plus: 0 %}

<!-- 1. Moscow Visit -->
{% if group == "moscowvisit" %}
  {% assign images = "/images/Moscow Visit_1.jpg,/images/Moscow Visit_2.jpg,/images/Moscow Visit_3.jpg,/images/Moscow Visit_4.jpg,/images/Moscow Visit_5.jpg,/images/Moscow Visit_6.jpg,/images/Moscow Visit_7.jpg,/images/Moscow Visit_8.jpg,/images/Moscow Visit_9.jpg,/images/Moscow Visit_10.jpg,/images/Moscow Visit_11.jpg,/images/Moscow Visit_12.jpg,/images/Moscow Visit_13.jpg,/images/Moscow Visit_14.jpg" | split: "," %}
<!-- 2. Moscow Conference -->
{% elsif group == "moscowconf" %}
  {% assign images = "/images/4th Asia-Europe Symposium on Chemistry and Materials, Invited Talk, November 16 to 18, 2026 at Skolkovo Institute of Science and Technology (Skoltech), Moscow_1.jpg,/images/4th Asia-Europe Symposium on Chemistry and Materials, Invited Talk, November 16 to 18, 2026 at Skolkovo Institute of Science and Technology (Skoltech), Moscow_2.jpg,/images/4th Asia-Europe Symposium on Chemistry and Materials, Invited Talk, November 16 to 18, 2026 at Skolkovo Institute of Science and Technology (Skoltech), Moscow_3.jpg,/images/4th Asia-Europe Symposium on Chemistry and Materials, Invited Talk, November 16 to 18, 2026 at Skolkovo Institute of Science and Technology (Skoltech), Moscow_4.jpg,/images/4th Asia-Europe Symposium on Chemistry and Materials, Invited Talk, November 16 to 18, 2026 at Skolkovo Institute of Science and Technology (Skoltech), Moscow_5.jpg,/images/4th Asia-Europe Symposium on Chemistry and Materials, Invited Talk, November 16 to 18, 2026 at Skolkovo Institute of Science and Technology (Skoltech), Moscow_6.jpg,/images/4th Asia-Europe Symposium on Chemistry and Materials, Invited Talk, November 16 to 18, 2026 at Skolkovo Institute of Science and Technology (Skoltech), Moscow_7.jpg" | split: "," %}
<!-- 3. Yangtai -->
{% elsif group == "yangtai" %}
  {% assign images = "/images/At Yangtai Mountain on Nov 15, 2025.jpg" | split: "," %}
<!-- 4. Shanghai Visit -->
{% elsif group == "shanghaivisit" %}
  {% assign images = "/images/Shanghai visi_1.jpg,/images/Shanghai visi_2.jpg,/images/Shanghai visi_3.jpg,/images/Shanghai visi_4.jpg,/images/Shanghai visi_5.jpg" | split: "," %}
<!-- 5. Shanghai Conference -->
{% elsif group == "shanghaiconf" %}
  {% assign images = "/images/15th China-Japan Bilateral Symposium on Electrical Conductivity, Photoconductivity and Related Phenomena in Organic Solids, Soochow University, Suzhou, China.jpg" | split: "," %}
<!-- 6. Maluan -->
{% elsif group == "maluan" %}
  {% assign images = "/images/At the Maluan Mountain Country Park on Sep 12, 2026_Photo_1.jpg,/images/At the Maluan Mountain Country Park on Sep 12, 2026_Photo_2.jpg,/images/At the Maluan Mountain Country Park on Sep 12, 2026_Photo_3.jpg" | split: "," %}
<!-- 7. Campus Visit -->
{% elsif group == "campusvisit" %}
  {% assign images = "/images/campus visit of CUHKSZ_1.jpg,/images/campus visit of CUHKSZ_2.jpg,/images/campus visit of CUHKSZ_3.jpg" | split: "," %}
<!-- 8. Library -->
{% elsif group == "library" %}
  {% assign images = "/images/library_1.jpg,/images/library_2.jpg" | split: "," %}
<!-- 9. CUHKSZ Jun 14 -->
{% elsif group == "cuhksz2" %}
  {% assign images = "/images/At the CUHKSZ campus on jun 14 2025.jpg" | split: "," %}
<!-- 10. CUHK(SZ) Apr 25 -->
{% elsif group == "cuhksz1" %}
  {% assign images = "/images/At the CUHK(SZ) campus on Apr 25, 2025.jpg" | split: "," %}
<!-- 11. PhD -->
{% elsif group == "phd" %}
  {% assign images = "/images/Phd_10_2025.jpg" | split: "," %}
{% endif %}

{% assign total = images.size %}
{% assign prev_index = index | minus: 1 %}
{% if prev_index < 0 %}{% assign prev_index = total | minus: 1 %}{% endif %}
{% assign next_index = index | plus: 1 %}
{% if next_index >= total %}{% assign next_index = 0 %}{% endif %}

{% assign current_image = images[index] %}
{% assign prev_image = images[prev_index] %}
{% assign next_image = images[next_index] %}

<div style="position: fixed; top: 0; left: 0; width: 100vw; height: 100vh; background: rgba(0,0,0,0.95); z-index: 99999; display: flex; align-items: center; justify-content: center;">
  
  <!-- Close (X) Button -->
  <a href="/gallery/" style="position: absolute; top: 20px; right: 40px; color: white; font-size: 50px; text-decoration: none; font-weight: bold; line-height: 1; z-index: 10;">&times;</a>

  <!-- Previous Arrow (Only shows if more than 1 image) -->
  {% if total > 1 %}
  <a href="/gallery-view.html?group={{ group }}&index={{ prev_index }}" style="position: absolute; left: 20px; top: 50%; transform: translateY(-50%); color: white; font-size: 60px; text-decoration: none; background: rgba(255,255,255,0.1); padding: 10px 30px; border-radius: 10px; z-index: 10;">&#10094;</a>
  {% endif %}

  <!-- The Image -->
  <img src="{{ current_image }}" style="max-width: 90vw; max-height: 90vh; border-radius: 5px; box-shadow: 0 0 20px rgba(0,0,0,0.5);">

  <!-- Next Arrow (Only shows if more than 1 image) -->
  {% if total > 1 %}
  <a href="/gallery-view.html?group={{ group }}&index={{ next_index }}" style="position: absolute; right: 20px; top: 50%; transform: translateY(-50%); color: white; font-size: 60px; text-decoration: none; background: rgba(255,255,255,0.1); padding: 10px 30px; border-radius: 10px; z-index: 10;">&#10095;</a>
  {% endif %}

</div>
