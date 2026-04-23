<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>MERL SharePoint</title>

  <!-- Optional icon library (safe for iframe embedding if IT allows CDN) -->
  https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css

  <style>
    body {
      margin: 0;
      font-family: "Segoe UI", Arial, sans-serif;
      background-color: #f4f6f9;
      color: #1a1a1a;
    }

    .page {
      display: flex;
      min-height: 100vh;
    }

    /* ===== Sidebar ===== */
    .sidebar {
      width: 260px;
      background-color: #ffffff;
      border-right: 1px solid #ddd;
      padding: 24px;
    }

    .sidebar h3 {
      font-size: 16px;
      margin-bottom: 12px;
    }

    .sidebar ul {
      list-style: none;
      padding: 0;
    }

    .sidebar li {
      margin-bottom: 10px;
    }

    .sidebar a {
      text-decoration: none;
      color: #005a9e;
      font-size: 14px;
    }

    /* ===== Main Content ===== */
    .content {
      flex: 1;
      padding: 32px;
    }

    .banner {
      background-color: #005a9e;
      color: #ffffff;
      padding: 20px;
      border-radius: 6px;
      margin-bottom: 32px;
    }

    .banner h1 {
      margin: 0 0 6px 0;
      font-size: 26px;
    }

    /* ===== Accordion ===== */
    .accordion {
      max-width: 1000px;
    }

    .accordion-item {
      background-color: #ffffff;
      border-radius: 8px;
      margin-bottom: 16px;
      box-shadow: 0 2px 6px rgba(0,0,0,0.1);
      overflow: hidden;
    }

    .accordion-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 18px 20px;
      cursor: pointer;
      background-color: #ffffff;
    }

    .accordion-header:hover {
      background-color: #f0f4f8;
    }

    .accordion-title {
      display: flex;
      align-items: center;
      gap: 12px;
    }

    .accordion-title i {
      font-size: 20px;
      color: #005a9e;
      min-width: 24px;
    }

    .accordion-title h2 {
      font-size: 18px;
      margin: 0;
    }

    .accordion-toggle {
      font-size: 16px;
      color: #005a9e;
      transition: transform 0.2s ease;
    }

    .accordion-item input {
      display: none;
    }

    .accordion-content {
      max-height: 0;
      overflow: hidden;
      transition: max-height 0.3s ease;
      padding: 0 20px;
    }

    .accordion-content p {
      margin-top: 12px;
      font-size: 14px;
      color: #555;
    }

    .accordion-content ul {
      margin: 12px 0 20px 18px;
      font-size: 14px;
    }

    .accordion-item input:checked ~ .accordion-content {
      max-height: 500px;
    }

    .accordion-item input:checked ~ .accordion-header .accordion-toggle {
      transform: rotate(180deg);
    }

    footer {
      margin-top: 40px;
      font-size: 12px;
      color: #777;
    }
  </style>
</head>

<body>
  <div class="page">

    <!-- Sidebar -->
    <aside class="sidebar">
      <h3>Quick Links</h3>
      <ul>
        <li><a href="#">Help & FAQs</a></li>
        <li><a href="#">MERL Team Contacts</a></li>
        <li><a href="#">Templates</a></li>
        <li><a href="#">Archive</a></li>
      </ul>
    </aside>

    <!-- Main Content -->
    <main class="content">

      <div class="banner">
        <h1>MERL Project Lifecycle</h1>
        <p>Guidance, tools, and documentation across the full project cycle.</p>
      </div>

      <section class="accordion">

        <!-- Stage 1 -->
        <div class="accordion-item">
          <input type="checkbox" id="stage1">
          <label class="accordion-header" for="stage1">
            <div class="accordion-title">
              <i class="fas fa-brain"></i>
              <h2>Stage 1: Proposal Development</h2>
            </div>
            <i class="fas fa-chevron-down accordion-toggle"></i>
          </label>
          <div class="accordion-content">
            <p>Early planning, assessments, and proposal development support.</p>
            <ul>
              <li>Proposals</li>
              <li>Rapid Assessment Template</li>
              <li>Project Cycle Management Guidance</li>
            </ul>
          </div>
        </div>

        <!-- Stage 2 -->
        <div class="accordion-item">
          <input type="checkbox" id="stage2">
          <label class="accordion-header" for="stage2">
            <div class="accordion-title">
              <i class="fas fa-dollar-sign"></i>
              <h2>Stage 2: Funding Approval</h2>
            </div>
            <i class="fas fa-chevron-down accordion-toggle"></i>
          </label>
          <div class="accordion-content">
            <p>Grant approvals, ERPx processes, and readiness steps.</p>
            <ul>
              <li>ERPx Guidance</li>
              <li>Grant Application Support</li>
              <li>Decision Criteria</li>
            </ul>
          </div>
        </div>

        <!-- Stage 3 -->
        <div class="accordion-item">
          <input type="checkbox" id="stage3">
          <label class="accordion-header" for="stage3">
            <div class="accordion-title">
              <i class="fas fa-diagram-project"></i>
              <h2>Stage 3: Project Setup</h2>
            </div>
            <i class="fas fa-chevron-down accordion-toggle"></i>
          </label>
          <div class="accordion-content">
            <p>Defining projects, indicators, and MERL system configuration.</p>
            <ul>
              <li>Blackbaud Project Setup</li>
              <li>Indicator Guidebook</li>
              <li>Technical Assistance Records</li>
            </ul>
          </div>
        </div>

        <!-- Stage 4 -->
        <div class="accordion-item">
          <input type="checkbox" id="stage4">
          <label class="accordion-header" for="stage4">
            <div class="accordion-title">
              <i class="fas fa-clipboard-check"></i>
              <h2>Stage 4: Implementation</h2>
            </div>
            <i class="fas fa-chevron-down accordion-toggle"></i>
          </label>
          <div class="accordion-content">
            <p>Ongoing activity tracking, reporting, and quality assurance.</p>
            <ul>
              <li>SCOPE Activity App</li>
              <li>SOPs & FAQs</li>
              <li>Implementation Guidance</li>
            </ul>
          </div>
        </div>

        <!-- Stage 5 -->
        <div class="accordion-item">
          <input type="checkbox" id="stage5">
          <label class="accordion-header" for="stage5">
            <div class="accordion-title">
              <i class="fas fa-chart-line"></i>
              <h2>Stage 5: Understanding Impact</h2>
            </div>
            <i class="fas fa-chevron-down accordion-toggle"></i>
          </label>
          <div class="accordion-content">
            <p>Reviewing outputs, outcomes, learning, and evaluation results.</p>
            <ul>
              <li>Dashboards & Data Views</li>
              <li>UMA & Data Requests</li>
              <li>Evaluation Resources</li>
            </ul>
          </div>
        </div>

      </section>

      <footer>
        © MERL Team — Internal Use Only
      </footer>

    </main>
  </div>
</body>
</html>
