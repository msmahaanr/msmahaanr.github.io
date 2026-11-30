---
title: "Contact"
layout: single
permalink: /contact/
author_profile: false
---

<style>
  .contact-container {
    display: flex;
    background: linear-gradient(135deg, #0f172a 0%, #1e3a8a 100%);
    border-radius: 15px;
    overflow: hidden;
    box-shadow: 0 10px 30px rgba(0,0,0,0.2);
    margin-top: 30px;
    color: white;
    align-items: stretch; /* Ensures both sides are the same height */
  }
  
  .contact-left {
    flex: 1;
    padding: 40px 40px 30px 40px; /* Adjusted padding to reduce length */
    display: flex;
    flex-direction: column;
    justify-content: flex-start; /* Aligns content to the top */
  }
  
  .contact-left h2 {
    color: white;
    font-size: 2.2em;
    margin-top: 0;
    margin-bottom: 20px;
    line-height: 1.2;
  }
  
  .contact-left p {
    color: #cbd5e1;
    font-size: 1.05em;
    line-height: 1.6;
    margin-bottom: 20px;
  }
  
  .contact-info {
    display: flex;
    flex-direction: column;
    margin-top: auto; /* Pushes the links to the bottom */
    padding-bottom: 10px;
  }
  
  .contact-info a {
    display: block;
    color: white;
    font-weight: bold;
    text-decoration: none;
    margin-bottom: 15px;
    font-size: 1.1em;
    transition: color 0.3s;
  }
  
  .contact-info a:last-child {
    margin-bottom: 0;
  }
  
  .contact-info a:hover {
    color: #60a5fa;
  }
  
  .contact-right {
    flex: 1.2;
    background-color: white;
    padding: 40px;
    color: #333;
    display: flex;
    flex-direction: column;
  }
  
  .form-group {
    margin-bottom: 20px;
  }
  
  .form-group label {
    display: block;
    font-weight: 600;
    margin-bottom: 8px;
    color: #1e293b;
  }
  
  .form-group input, .form-group textarea {
    width: 100%;
    padding: 12px 15px;
    border: 1px solid #e2e8f0;
    border-radius: 8px;
    font-size: 1em;
    font-family: inherit;
    background-color: #f8fafc;
    transition: border-color 0.3s;
  }
  
  .form-group input:focus, .form-group textarea:focus {
    outline: none;
    border-color: #3b82f6;
    background-color: white;
  }
  
  .form-row {
    display: flex;
    gap: 20px;
  }
  
  .form-row .form-group {
    flex: 1;
  }
  
  .submit-btn {
    background-color: #0076df;
    color: white;
    border: none;
    padding: 15px 30px;
    border-radius: 30px;
    font-size: 1.1em;
    font-weight: bold;
    cursor: pointer;
    width: 100%;
    transition: background-color 0.3s;
    margin-top: 10px;
  }
  
  .submit-btn:hover {
    background-color: #005bb5;
  }
  
  @media (max-width: 768px) {
    .contact-container { flex-direction: column; }
    .form-row { flex-direction: column; gap: 0; }
    .contact-info { margin-top: 30px; }
  }
</style>

<div class="contact-container">
  
  <div class="contact-left">
    <h2>Let's iterate<br>on new ideas.</h2>
    <p>Whether you are exploring novel functional materials, or developing ML-guided molecular design protocols, I am always open to discussing exciting science and potential collaborations.</p>
    
    <div class="contact-info">
      <a href="mailto:msmahaanr333@gmail.com">📧 msmahaanr333@gmail.com</a>
      <a href="https://www.linkedin.com/in/mahaan-r-50b6a8216" target="_blank">💼 LinkedIn</a>
    </div>
  </div>

  <div class="contact-right">
    <form action="https://formspree.io/f/mdegrork" method="POST" style="display: flex; flex-direction: column; height: 100%;">
      
      <div class="form-row">
        <div class="form-group">
          <label>Full name *</label>
          <input type="text" name="name" placeholder="Your name" required>
        </div>
        <div class="form-group">
          <label>Organization</label>
          <input type="text" name="organization" placeholder="Your institution">
        </div>
      </div>

      <div class="form-group">
        <label>Email *</label>
        <input type="email" name="_replyto" placeholder="you@institution.org" required>
      </div>

      <div class="form-group">
        <label>What's on your mind? *</label>
        <textarea name="message" rows="5" placeholder="Proposed collaboration, a question about our recent paper, or just to say hello..." required></textarea>
      </div>

      <button type="submit" class="submit-btn" style="margin-top: auto;">Send Message</button>
      
    </form>
  </div>

</div>
