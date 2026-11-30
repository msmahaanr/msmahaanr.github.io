---
title: "Research"
layout: single
permalink: /research/
author_profile: false
---

<style>
  .research-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(400px, 1fr));
    gap: 30px;
    margin-top: 20px;
  }
  
  .research-card {
    background: #ffffff;
    border-radius: 12px;
    overflow: hidden;
    box-shadow: 0 4px 15px rgba(0,0,0,0.05);
    border: 1px solid #eaeaea;
    transition: transform 0.3s ease, box-shadow 0.3s ease;
    display: flex;
    flex-direction: column;
  }
  
  .research-card:hover {
    transform: translateY(-5px);
    box-shadow: 0 8px 25px rgba(0,0,0,0.1);
  }
  
  .research-img-container {
    width: 100%;
    height: 250px;
    background-color: #f8f9fa;
    display: flex;
    align-items: center;
    justify-content: center;
    border-bottom: 1px solid #eaeaea;
    overflow: hidden;
    padding: 15px;
  }
  
  .research-img-container img {
    max-width: 100%;
    max-height: 100%;
    object-fit: contain;
  }
  
  .research-content {
    padding: 25px;
    flex-grow: 1;
  }
  
  .research-title {
    font-size: 1.3em;
    font-weight: bold;
    color: #1a202c;
    margin-bottom: 15px;
    border-bottom: 2px solid #0076df;
    padding-bottom: 10px;
    display: inline-block;
  }
  
  .research-desc {
    font-size: 0.95em;
    color: #4a5568;
    line-height: 1.6;
    text-align: justify;
  }
</style>

<div class="research-grid">

  <!-- Card 1 -->
  <div class="research-card">
    <div class="research-img-container">
      <img src="/images/TADF.png" alt="Organic Emitter Design">
    </div>
    <div class="research-content">
      <div class="research-title">1. Organic Emitter Design</div>
      <div class="research-desc">
        My research focuses on the computational design and mechanistic investigation of multifunctional organic luminophores. I aim to understand and tune the fundamental photophysical mechanisms governing light emission, specifically Room-Temperature Phosphorescence (RTP), Thermally Activated Delayed Fluorescence (TADF), and Hot-Exciton pathways. By exploring how molecular architecture and electronic structure influence excited-state dynamics, I rationally design efficient organic emitters and sensitizers.
      </div>
    </div>
  </div>

  <!-- Card 2 -->
  <div class="research-card">
    <div class="research-img-container">
      <img src="/images/IST.png" alt="Inverted Singlet-Triplet Emitters">
    </div>
    <div class="research-content">
      <div class="research-title">2. Inverted Singlet-Triplet (IST) Emitters</div>
      <div class="research-desc">
        I design novel anti-Hund emitters where the lowest triplet state lies energetically above the lowest singlet state (negative ΔEST). A major challenge in this field is the prohibitive computational cost of accurate excited-state calculations, which typically require wavefunction-based methods unsuitable for high-throughput screening. I specifically investigate cost-effective computational protocols and novel structural frameworks, such as non-alternant hydrocarbon derivatives, to efficiently discover materials that facilitate fast Reverse Intersystem Crossing (RISC) kinetics.
      </div>
    </div>
  </div>

  <!-- Card 3 -->
  <div class="research-card">
    <div class="research-img-container" style="background-color: #e2e8f0;">
      <span style="color: #718096; font-weight: bold;">Image Coming Soon</span>
    </div>
    <div class="research-content">
      <div class="research-title">3. Organic CPL Emitters</div>
      <div class="research-desc">
        My work involves the rational design of chiral organic materials for high-performance circularly polarized luminescence. I focus on maximizing the luminescence dissymmetry factor (g_lum) in MR-TADF systems via chiral perturbation. Additionally, I investigate the integration of Chirality-Induced Spin Selectivity (CISS) to understand and control spin-dependent charge transport and emission for advanced optoelectronic and spintronic applications.
      </div>
    </div>
  </div>

  <!-- Card 4 -->
  <div class="research-card">
    <div class="research-img-container" style="background-color: #e2e8f0;">
      <span style="color: #718096; font-weight: bold;">Image Coming Soon</span>
    </div>
    <div class="research-content">
      <div class="research-title">4. Machine Learning Guided Design</div>
      <div class="research-desc">
        I develop data-driven approaches for the discovery of high-performance optoelectronic materials. By integrating high-throughput quantum chemical calculations with machine learning models, my research accelerates the navigation of vast chemical spaces. I build predictive workflows to efficiently screen and design novel molecules, bypassing traditional trial-and-error approaches and significantly speeding up the material discovery process.
      </div>
    </div>
  </div>

</div>
