---
layout: single
title: "About Me"
permalink: /
author_profile: true
---

<style>
  /* === COLOR CONTROLS === */
  :root {
    --bg-page: #0F172A;
    --bg-nav: #0B1120;
    --bg-card: #1E293B;
    --border-card: #334155;
    --text-primary: #F8FAFC;
    --text-secondary: #CBD5E1;
    --text-muted: #94A3B8;
    --accent-blue: #38BDF8;
    --accent-blue-hover: #7DD3FC;
    --badge-me360-bg: rgba(56, 189, 248, 0.14);
    --badge-me360-text: #7DD3FC;
    --badge-wip-bg: rgba(250, 204, 21, 0.14);
    --badge-wip-text: #FDE047;
    --tag-bg: #0F172A;
    --card-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.35);
    --card-hover-shadow: 0 10px 20px -3px rgba(0, 0, 0, 0.5), 0 0 0 1px rgba(56, 189, 248, 0.35);
  }

  /* Page & Sidebar Background */
  html, body, #main, .initial-content {
    background-color: var(--bg-page) !important;
    color: var(--text-secondary) !important;
  }
  .page__title {
    display: none !important;
  }
  .page__content {
    color: var(--text-secondary) !important;
  }
  .author__name {
    color: var(--text-primary) !important;
  }
  .author__bio, .author__urls a {
    color: var(--text-secondary) !important;
  }

  /* === NAVBAR FIX: Single Aligned Horizontal Row === */
  .masthead {
    background-color: var(--bg-nav) !important;
    border-bottom: 1px solid var(--border-card) !important;
  }
  .masthead__inner-wrap {
    background-color: transparent !important;
    padding: 0.75rem 1.5rem !important;
  }
  .greedy-nav {
    background: transparent !important;
    display: flex !important;
    align-items: center !important;
    min-height: auto !important;
  }
  .greedy-nav .visible-links {
    display: flex !important;
    align-items: center !important;
    gap: 1.75rem !important;
    width: 100% !important;
    background: transparent !important;
  }
  .greedy-nav .visible-links li {
    display: flex !important;
    align-items: center !important;
    margin: 0 !important;
    padding: 0 !important;
    background: transparent !important;
  }
  .greedy-nav .visible-links li.masthead__menu-item--lg {
    margin-right: auto !important;
  }
  .greedy-nav .visible-links a {
    margin: 0 !important;
    padding: 0.25rem 0 !important;
    line-height: 1.2 !important;
    color: var(--text-primary) !important;
  }
  .greedy-nav .visible-links a:hover {
    color: var(--accent-blue) !important;
  }
  #theme-toggle {
    display: none !important;
  }
  .page__footer {
    background-color: var(--bg-nav) !important;
    border-top: 1px solid var(--border-card) !important;
  }

  /* Intro */
  .intro-text {
    font-size: 1.1rem;
    line-height: 1.7;
    color: var(--text-secondary);
    margin-bottom: 2rem;
  }
  .highlight-tag {
    display: inline-block;
    white-space: nowrap;
    background: rgba(56, 189, 248, 0.15);
    color: #7DD3FC;
    border: 1px solid rgba(56, 189, 248, 0.4);
    padding: 0.08rem 0.55rem;
    border-radius: 6px;
    font-weight: 600;
    line-height: 1.45;
  }

  /* Section Headings */
  .section-title {
    font-size: 1.45rem;
    font-weight: 700;
    color: var(--text-primary);
    border-bottom: 1px solid var(--border-card);
    padding-bottom: 0.5rem;
    margin-top: 2.25rem;
    margin-bottom: 1.25rem;
  }

  /* Project Cards */
  .project-card {
    background: var(--bg-card);
    border: 1px solid var(--border-card);
    border-radius: 12px;
    padding: 1.35rem;
    margin-bottom: 1.25rem;
    box-shadow: var(--card-shadow);
    transition: transform 0.2s ease, box-shadow 0.2s ease;
    display: flex;
    gap: 1.25rem;
    align-items: flex-start;
  }
  .project-card:hover {
    transform: translateY(-2px);
    box-shadow: var(--card-hover-shadow);
  }
  .project-content {
    flex: 1;
    display: flex;
    flex-direction: column;
  }
  .project-badge {
    align-self: flex-start;
    font-size: 0.72rem;
    font-weight: 600;
    padding: 0.2rem 0.55rem;
    border-radius: 4px;
    margin-bottom: 0.6rem;
    letter-spacing: 0.02em;
  }
  .badge-me360 { background: var(--badge-me360-bg); color: var(--badge-me360-text); }
  .badge-wip { background: var(--badge-wip-bg); color: var(--badge-wip-text); }

  .project-title {
    font-size: 1.2rem;
    font-weight: 700;
    color: var(--text-primary);
    margin-top: 0;
    margin-bottom: 0.45rem;
  }
  .project-summary {
    font-size: 0.94rem;
    color: var(--text-secondary);
    margin-bottom: 0.85rem;
    line-height: 1.5;
  }
  .tag-container {
    display: flex;
    flex-wrap: wrap;
    gap: 0.45rem;
    margin-bottom: 0.9rem;
  }
  .tag-pill {
    font-size: 0.74rem;
    background: var(--tag-bg);
    color: var(--text-muted);
    padding: 0.18rem 0.55rem;
    border-radius: 4px;
    font-weight: 500;
    border: 1px solid var(--border-card);
  }
  .project-link {
    font-size: 0.88rem;
    font-weight: 600;
    color: var(--accent-blue) !important;
    text-decoration: none !important;
    display: inline-flex;
    align-items: center;
    gap: 0.25rem;
    transition: color 0.15s ease;
  }
  .project-link:hover {
    color: var(--accent-blue-hover) !important;
    text-decoration: underline !important;
  }
  .project-status {
    font-size: 0.84rem;
    font-weight: 500;
    color: var(--text-muted);
  }

  /* Skills Grid */
  .skills-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(230px, 1fr));
    gap: 1.15rem;
    margin-top: 1rem;
  }
  .skill-category-card {
    background: var(--bg-card);
    border: 1px solid var(--border-card);
    border-radius: 12px;
    padding: 1.2rem;
    box-shadow: var(--card-shadow);
  }
  .skill-header {
    font-weight: 700;
    font-size: 1rem;
    color: var(--text-primary);
    margin-bottom: 0.8rem;
  }
  .skill-pills {
    display: flex;
    flex-wrap: wrap;
    gap: 0.45rem;
  }
  .skill-pill {
    font-size: 0.78rem;
    background: var(--tag-bg);
    color: var(--text-secondary);
    border: 1px solid var(--border-card);
    padding: 0.24rem 0.55rem;
    border-radius: 6px;
    font-weight: 500;
  }
</style>

<div class="intro-text">
  Hi, I’m <strong>Andre Lam</strong> — a junior Mechanical Engineering student at Boston University (Class of 2028) looking for a <span class="highlight-tag">Summer 2027 Internship</span> in mechanical design, manufacturing, or test engineering.
</div>

<h2 class="section-title">Featured Work</h2>

<div class="project-card">
  <div class="project-content">
    <span class="project-badge badge-me360">ME 360 | Mechatronics &amp; Control</span>
    <h3 class="project-title">1. Unstable-Load Transport Cart</h3>
    <div class="project-summary">Analytical tip-over modeling, SolidWorks Motion simulation, and closed-loop Arduino speed control for an unfastened 1-foot vertical load.</div>
    <div class="tag-container">
      <span class="tag-pill">SolidWorks Motion</span>
      <span class="tag-pill">Arduino UNO</span>
      <span class="tag-pill">PID Speed Control</span>
      <span class="tag-pill">12V DC Gear Motor</span>
      <span class="tag-pill">Prototype Testing</span>
    </div>
    <div>
      <a href="/me360/#cart" class="project-link">View Full Project &amp; Video &rarr;</a>
    </div>
  </div>
</div>

<div class="project-card">
  <div class="project-content">
    <span class="project-badge badge-me360">ME 360 | Electromechanical System</span>
    <h3 class="project-title">2. 2.5 DOF Automated Checkers Gantry</h3>
    <div class="project-summary">Modular aluminum-extrusion frame, belt-driven X-Y stages, and a 3D-printed rack-and-pinion Z-axis end effector for checkers piece relocation.</div>
    <div class="tag-container">
      <span class="tag-pill">20x20 Extrusion</span>
      <span class="tag-pill">Timing-Belt Drives</span>
      <span class="tag-pill">Stepper Motors</span>
      <span class="tag-pill">3D Printing</span>
      <span class="tag-pill">Arduino</span>
    </div>
    <div>
      <a href="/me360/#gantry" class="project-link">View Full Project &amp; Video &rarr;</a>
    </div>
  </div>
</div>

<div class="project-card">
  <div class="project-content">
    <span class="project-badge badge-me360">ME 360 | Kinematics &amp; Linkage Synthesis</span>
    <h3 class="project-title">3. ISO Shipping Container Door Linkage</h3>
    <div class="project-summary">Two-position kinematic synthesis and collision-free four-bar linkage modeled in SolidWorks for an 8 ft rear door.</div>
    <div class="tag-container">
      <span class="tag-pill">Four-Bar Linkage</span>
      <span class="tag-pill">SolidWorks Assembly</span>
      <span class="tag-pill">Geometric Synthesis</span>
      <span class="tag-pill">CAD Motion</span>
    </div>
    <div>
      <a href="/me360/#linkage" class="project-link">View Full Project &amp; Simulation &rarr;</a>
    </div>
  </div>
</div>

<div class="project-card">
  <div class="project-content">
    <span class="project-badge badge-wip">Personal Project | In Progress</span>
    <h3 class="project-title">Custom FPV Drone Prototype</h3>
    <div class="project-summary">Designing and building a custom FPV quadcopter and handheld controller from scratch with two teammates. Assembled 3D-printed frame and brushless drivetrain; currently troubleshooting the wireless controller link.</div>
    <div class="tag-container">
      <span class="tag-pill">3D-Printed Frame</span>
      <span class="tag-pill">Brushless Motors</span>
      <span class="tag-pill">ExpressLRS</span>
      <span class="tag-pill">ESP32</span>
      <span class="tag-pill">Bench Testing</span>
    </div>
    <div class="project-status">In Progress (Started Summer 2025) &middot; Bench Testing</div>
  </div>
</div>

<h2 class="section-title">Skills &amp; Engineering Tools</h2>

<div class="skills-grid">
  <div class="skill-category-card">
    <div class="skill-header">CAD &amp; Design</div>
    <div class="skill-pills">
      <span class="skill-pill">SolidWorks (Assemblies &amp; Motion)</span>
      <span class="skill-pill">Fusion 360</span>
      <span class="skill-pill">AutoCAD</span>
      <span class="skill-pill">Modular Joinery</span>
    </div>
  </div>

  <div class="skill-category-card">
    <div class="skill-header">Fabrication &amp; Testing</div>
    <div class="skill-pills">
      <span class="skill-pill">3D Printing</span>
      <span class="skill-pill">Laser Cutting</span>
      <span class="skill-pill">Soldering</span>
      <span class="skill-pill">Shop Tools</span>
      <span class="skill-pill">XRF Non-Destructive Testing</span>
    </div>
  </div>

  <div class="skill-category-card">
    <div class="skill-header">Hardware &amp; Electromechanical</div>
    <div class="skill-pills">
      <span class="skill-pill">Stepper Motors</span>
      <span class="skill-pill">12V DC Gear Motors</span>
      <span class="skill-pill">Aluminum Extrusion Frames</span>
      <span class="skill-pill">Timing Belts &amp; Pulleys</span>
      <span class="skill-pill">Rack-and-Pinion</span>
      <span class="skill-pill">Encoders</span>
    </div>
  </div>

  <div class="skill-category-card">
    <div class="skill-header">Software &amp; Controls</div>
    <div class="skill-pills">
      <span class="skill-pill">Arduino (Motion Profiles)</span>
      <span class="skill-pill">MATLAB</span>
      <span class="skill-pill">Python</span>
      <span class="skill-pill">Excel</span>
      <span class="skill-pill">Technical Reporting</span>
    </div>
  </div>
</div>

<h2 class="section-title">Contact</h2>
Based between Boston, MA and New York City, NY — feel free to reach out through the email or GitHub links in the sidebar.
