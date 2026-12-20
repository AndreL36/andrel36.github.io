---
layout: single
title: "About Me"
permalink: /
author_profile: true
---

<style>
  /* Native Dark Mode theme overrides */
  :root {
    --bg-page: #0F172A;
    --bg-card: #1E293B;
    --border-card: #334155;
    --text-primary: #F8FAFC;
    --text-secondary: #CBD5E1;
    --text-muted: #94A3B8;
    --accent-blue: #38BDF8;
    --accent-blue-hover: #7DD3FC;
    --badge-me360-bg: #1E3A8A;
    --badge-me360-text: #60A5FA;
    --badge-wip-bg: #78350F;
    --badge-wip-text: #FDE047;
    --tag-bg: #0F172A;
    --tag-text: #94A3B8;
    --card-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.3), 0 2px 4px -1px rgba(0, 0, 0, 0.2);
    --card-hover-shadow: 0 10px 20px -3px rgba(0, 0, 0, 0.45), 0 0 0 1px #38BDF830;
  }

  /* Force dark background for content area if template attempts light fallback */
  .page__content {
    color: var(--text-secondary) !important;
  }

  .intro-text {
    font-size: 1.15rem;
    line-height: 1.6;
    color: var(--text-secondary);
    margin-bottom: 2rem;
  }
  .highlight-tag {
    background: #0284C7;
    color: #F8FAFC;
    border: 1px solid #38BDF8;
    padding: 0.25rem 0.6rem;
    border-radius: 6px;
    font-weight: 600;
  }
  .section-title {
    font-size: 1.55rem;
    font-weight: 700;
    color: var(--text-primary);
    border-bottom: 2px solid var(--border-card);
    padding-bottom: 0.5rem;
    margin-top: 2.5rem;
    margin-bottom: 1.25rem;
  }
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
    font-size: 0.75rem;
    font-weight: 600;
    padding: 0.2rem 0.55rem;
    border-radius: 4px;
    margin-bottom: 0.6rem;
    letter-spacing: 0.02em;
  }
  .badge-me360 { background: var(--badge-me360-bg); color: var(--badge-me360-text); }
  .badge-wip { background: var(--badge-wip-bg); color: var(--badge-wip-text); }
  
  .project-title {
    font-size: 1.25rem;
    font-weight: 700;
    margin-top: 0;
    margin-bottom: 0.45rem;
  }
  .project-title a {
    color: var(--text-primary) !important;
    text-decoration: none !important;
    transition: color 0.15s ease;
  }
  .project-title a:hover {
    color: var(--accent-blue) !important;
  }
  .project-summary {
    font-size: 0.95rem;
    color: var(--text-secondary);
    margin-bottom: 0.85rem;
    line-height: 1.5;
  }
  .tag-container {
    display: flex;
    flex-wrap: wrap;
    gap: 0.45rem;
    margin-bottom: 0.85rem;
  }
  .tag-pill {
    font-size: 0.75rem;
    background: var(--tag-bg);
    color: var(--tag-text);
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
    margin-top: 0.25rem;
  }
  .project-link:hover {
    color: var(--accent-blue-hover) !important;
    text-decoration: underline !important;
  }
  .project-thumb {
    width: 140px;
    height: 95px;
    object-fit: cover;
    border-radius: 8px;
    border: 1px solid var(--border-card);
    flex-shrink: 0;
    align-self: center;
  }
  @media (max-width: 640px) {
    .project-card { flex-direction: column; }
    .project-thumb { width: 100%; height: 160px; order: -1; }
  }

  /* Skills Grid */
  .skills-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
    gap: 1.25rem;
    margin-top: 1rem;
  }
  .skill-category-card {
    background: var(--bg-card);
    border: 1px solid var(--border-card);
    border-radius: 12px;
    padding: 1.25rem;
    box-shadow: var(--card-shadow);
  }
  .skill-header {
    font-weight: 700;
    font-size: 1.05rem;
    color: var(--text-primary);
    margin-bottom: 0.85rem;
    display: flex;
    align-items: center;
    gap: 0.5rem;
  }
  .skill-pills {
    display: flex;
    flex-wrap: wrap;
    gap: 0.45rem;
  }
  .skill-pill {
    font-size: 0.8rem;
    background: var(--tag-bg);
    color: var(--text-secondary);
    border: 1px solid var(--border-card);
    padding: 0.25rem 0.55rem;
    border-radius: 6px;
    font-weight: 500;
  }
</style>

<div class="intro-text">
  Hi, I’m <strong>Andre Lam</strong> — a junior Mechanical Engineering student at Boston University (Class of 2028) looking for a <span class="highlight-tag">Summer 2027 Internship</span> in mechanical design, manufacturing, or test engineering.
</div>

<h2 class="section-title">Featured Work</h2>

<!-- Project 1 Card -->
<div class="project-card">
  <div class="project-content">
    <span class="project-badge badge-me360">ME 360 | Mechatronics & Control</span>
    <h3 class="project-title"><a href="/me360/#1-closed-loop-motor-speed-control-unstable-load-transport-cart">1. Unstable-Load Transport Cart</a></h3>
    <div class="project-summary">Analytical tip-over modeling, SolidWorks Motion simulation, and closed-loop Arduino speed control for an unfastened 1-foot vertical load.</div>
    <div class="tag-container">
      <span class="tag-pill">SolidWorks Motion</span>
      <span class="tag-pill">Arduino UNO</span>
      <span class="tag-pill">PID Speed Control</span>
      <span class="tag-pill">12V DC Gear Motor</span>
      <span class="tag-pill">Prototype Testing</span>
    </div>
    <div>
      <a href="/me360/#1-closed-loop-motor-speed-control-unstable-load-transport-cart" class="project-link">View Full Project & Video &rarr;</a>
    </div>
  </div>
</div>

<!-- Project 2 Card -->
<div class="project-card">
  <div class="project-content">
    <span class="project-badge badge-me360">ME 360 | Electromechanical System</span>
    <h3 class="project-title"><a href="/me360/#2-25-dof-automated-checkers-gantry">2. 2.5 DOF Automated Checkers Gantry</a></h3>
    <div class="project-summary">Modular aluminum-extrusion frame, belt-driven X-Y stages, and a 3D-printed rack-and-pinion Z-axis end effector for checkers piece relocation.</div>
    <div class="tag-container">
      <span class="tag-pill">20x20 Extrusion</span>
      <span class="tag-pill">Timing-Belt Drives</span>
      <span class="tag-pill">Stepper Motors</span>
      <span class="tag-pill">3D Printing</span>
      <span class="tag-pill">Arduino</span>
    </div>
    <div>
      <a href="/me360/#2-25-dof-automated-checkers-gantry" class="project-link">View Full Project & Video &rarr;</a>
    </div>
  </div>
</div>

<!-- Project 3 Card -->
<div class="project-card">
  <div class="project-content">
    <span class="project-badge badge-me360">ME 360 | Kinematics & Linkage Synthesis</span>
    <h3 class="project-title"><a href="/me360/#3-iso-shipping-container-door-linkage">3. ISO Shipping Container Door Linkage</a></h3>
    <div class="project-summary">Two-position kinematic synthesis and collision-free four-bar linkage modeled in SolidWorks for an 8 ft rear door.</div>
    <div class="tag-container">
      <span class="tag-pill">Math Illustrations</span>
      <span class="tag-pill">Four-Bar Linkage</span>
      <span class="tag-pill">SolidWorks Assembly</span>
      <span class="tag-pill">Geometric Synthesis</span>
    </div>
    <div>
      <a href="/me360/#3-iso-shipping-container-door-linkage" class="project-link">View Full Project & Simulation &rarr;</a>
    </div>
  </div>
</div>

<!-- Project 4 Card (WIP FPV Drone) -->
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
    <span class="project-link">In Progress (Started Summer 2025) &middot; Bench Testing &rarr;</span>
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
