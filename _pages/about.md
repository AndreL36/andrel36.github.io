---
layout: single
title: "About Me"
permalink: /
author_profile: true
---

<style>
  /* Modern CSS Card Styling */
  .intro-text {
    font-size: 1.15rem;
    line-height: 1.6;
    color: #2D3748;
    margin-bottom: 2rem;
  }
  .highlight-tag {
    background: #EBF8FF;
    color: #2B6CB0;
    padding: 0.25rem 0.6rem;
    border-radius: 6px;
    font-weight: 600;
  }
  .section-title {
    font-size: 1.6rem;
    font-weight: 700;
    color: #1A202C;
    border-bottom: 2px solid #E2E8F0;
    padding-bottom: 0.5rem;
    margin-top: 2.5rem;
    margin-bottom: 1.25rem;
  }
  .project-card {
    background: #FFFFFF;
    border: 1px solid #E2E8F0;
    border-radius: 12px;
    padding: 1.25rem;
    margin-bottom: 1.25rem;
    box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.05), 0 2px 4px -1px rgba(0, 0, 0, 0.03);
    transition: transform 0.2s, box-shadow 0.2s;
    display: flex;
    gap: 1.25rem;
    align-items: flex-start;
  }
  .project-card:hover {
    transform: translateY(-2px);
    box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.08);
  }
  .project-content {
    flex: 1;
  }
  .project-title {
    font-size: 1.25rem;
    font-weight: 700;
    color: #1A202C;
    margin-top: 0;
    margin-bottom: 0.4rem;
  }
  .project-title a {
    color: #1A202C;
    text-decoration: none;
  }
  .project-title a:hover {
    color: #2B6CB0;
  }
  .project-badge {
    display: inline-block;
    font-size: 0.75rem;
    font-weight: 600;
    padding: 0.15rem 0.5rem;
    border-radius: 4px;
    margin-bottom: 0.5rem;
  }
  .badge-me360 { background: #EBF8FF; color: #2B6CB0; }
  .badge-wip { background: #FEFCBF; color: #744210; }
  .project-summary {
    font-size: 0.95rem;
    color: #4A5568;
    margin-bottom: 0.75rem;
    line-height: 1.45;
  }
  .tag-container {
    display: flex;
    flex-wrap: wrap;
    gap: 0.4rem;
  }
  .tag-pill {
    font-size: 0.75rem;
    background: #EDF2F7;
    color: #4A5568;
    padding: 0.15rem 0.5rem;
    border-radius: 4px;
    font-weight: 500;
  }
  .project-thumb {
    width: 140px;
    height: 95px;
    object-fit: cover;
    border-radius: 8px;
    border: 1px solid #E2E8F0;
    flex-shrink: 0;
  }
  @media (max-width: 640px) {
    .project-card { flex-direction: column; }
    .project-thumb { width: 100%; height: 160px; }
  }

  /* Skills Grid */
  .skills-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
    gap: 1.25rem;
    margin-top: 1rem;
  }
  .skill-category-card {
    background: #F8FAFC;
    border: 1px solid #E2E8F0;
    border-radius: 12px;
    padding: 1.25rem;
  }
  .skill-header {
    font-weight: 700;
    font-size: 1.05rem;
    color: #2D3748;
    margin-bottom: 0.75rem;
    display: flex;
    align-items: center;
    gap: 0.5rem;
  }
  .skill-pills {
    display: flex;
    flex-wrap: wrap;
    gap: 0.4rem;
  }
  .skill-pill {
    font-size: 0.8rem;
    background: #FFFFFF;
    color: #2D3748;
    border: 1px solid #E2E8F0;
    padding: 0.25rem 0.55rem;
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
    <span class="project-badge badge-me360">ME 360 | Mechatronics & Control</span>
    <h3 class="project-title"><a href="/me360/#1-closed-loop-motor-speed-control-unstable-load-transport-cart">Unstable-Load Transport Cart</a></h3>
    <div class="project-summary">Analytical tip-over modeling, SolidWorks Motion simulation, and closed-loop Arduino speed control for an unfastened 1-foot vertical load.</div>
    <div class="tag-container">
      <span class="tag-pill">SolidWorks Motion</span>
      <span class="tag-pill">Arduino UNO</span>
      <span class="tag-pill">PID Speed Control</span>
      <span class="tag-pill">12V DC Gear Motor</span>
      <span class="tag-pill">Prototype Testing</span>
    </div>
  </div>
</div>

<div class="project-card">
  <div class="project-content">
    <span class="project-badge badge-me360">ME 360 | Electromechanical System</span>
    <h3 class="project-title"><a href="/me360/#2-25-dof-automated-checkers-gantry">2.5 DOF Automated Checkers Gantry</a></h3>
    <div class="project-summary">Modular aluminum-extrusion frame, belt-driven X-Y stages, and a 3D-printed rack-and-pinion Z-axis end effector for checkers piece relocation.</div>
    <div class="tag-container">
      <span class="tag-pill">20x20 Extrusion</span>
      <span class="tag-pill">Timing-Belt Drives</span>
      <span class="tag-pill">Stepper Motors</span>
      <span class="tag-pill">3D Printing</span>
      <span class="tag-pill">Arduino</span>
    </div>
  </div>
</div>

<div class="project-card">
  <div class="project-content">
    <span class="project-badge badge-me360">ME 360 | Kinematics & Linkage Synthesis</span>
    <h3 class="project-title"><a href="/me360/#3-iso-shipping-container-door-linkage">ISO Shipping Container Door Linkage</a></h3>
    <div class="project-summary">Two-position kinematic synthesis and collision-free four-bar linkage modeled in SolidWorks for an 8 ft rear door.</div>
    <div class="tag-container">
      <span class="tag-pill">Math Illustrations</span>
      <span class="tag-pill">Four-Bar Linkage</span>
      <span class="tag-pill">SolidWorks Assembly</span>
      <span class="tag-pill">Geometric Synthesis</span>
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
  </div>
</div>

<h2 class="section-title">Skills & Engineering Tools</h2>

<div class="skills-grid">
  <div class="skill-category-card">
    <div class="skill-header">🛠️ CAD & Design</div>
    <div class="skill-pills">
      <span class="skill-pill">SolidWorks (Assemblies & Motion)</span>
      <span class="skill-pill">Fusion 360</span>
      <span class="skill-pill">AutoCAD</span>
      <span class="skill-pill">Modular Joinery</span>
    </div>
  </div>
  
  <div class="skill-category-card">
    <div class="skill-header">🏭 Fabrication & Testing</div>
    <div class="skill-pills">
      <span class="skill-pill">3D Printing</span>
      <span class="skill-pill">Laser Cutting</span>
      <span class="skill-pill">Soldering</span>
      <span class="skill-pill">Shop Tools</span>
      <span class="skill-pill">XRF Non-Destructive Testing</span>
    </div>
  </div>

  <div class="skill-category-card">
    <div class="skill-header">⚙️ Hardware & Electromechanical</div>
    <div class="skill-pills">
      <span class="skill-pill">Stepper Motors</span>
      <span class="skill-pill">12V DC Gear Motors</span>
      <span class="skill-pill">Aluminum Extrusion Frames</span>
      <span class="skill-pill">Timing Belts & Pulleys</span>
      <span class="skill-pill">Rack-and-Pinion</span>
      <span class="skill-pill">Encoders</span>
    </div>
  </div>

  <div class="skill-category-card">
    <div class="skill-header">💻 Software & Controls</div>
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
