<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Anil Kumar | Data Engineer Portfolio</title>
  <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
  <style>
    :root {
      --bg: #0f172a;
      --surface: #1e293b;
      --surface-light: #334155;
      --text: #f8fafc;
      --text-muted: #94a3b8;
      --accent: #38bdf8;
      --accent-secondary: #f97316;
      --border: rgba(148, 163, 184, 0.18);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Inter, sans-serif;
      background-color: var(--bg);
      color: var(--text);
      line-height: 1.65;
    }

    a {
      color: inherit;
      text-decoration: none;
    }

    .container {
      max-width: 1120px;
      margin: 0 auto;
      padding: 0 1.5rem;
    }

    /* Navigation */
    header {
      position: sticky;
      top: 0;
      z-index: 100;
      background: rgba(15, 23, 42, 0.85);
      backdrop-filter: blur(12px);
      border-bottom: 1px solid var(--border);
    }

    nav {
      display: flex;
      justify-content: space-between;
      align-items: center;
      height: 70px;
    }

    .logo {
      font-weight: 800;
      font-size: 1.15rem;
      letter-spacing: 0.5px;
    }

    .logo span {
      color: var(--accent);
    }

    .nav-links {
      display: flex;
      gap: 1.75rem;
      font-size: 0.95rem;
      color: var(--text-muted);
    }

    .nav-links a:hover {
      color: var(--accent);
    }

    /* Hero */
    .hero {
      padding: 5rem 0 4rem;
      display: grid;
      grid-template-columns: 1.2fr 0.8fr;
      gap: 3rem;
      align-items: center;
    }

    .badge {
      display: inline-block;
      background: rgba(56, 189, 248, 0.12);
      color: var(--accent);
      border: 1px solid rgba(56, 189, 248, 0.3);
      padding: 0.35rem 0.9rem;
      border-radius: 999px;
      font-size: 0.85rem;
      font-weight: 600;
      margin-bottom: 1.25rem;
    }

    h1 {
      font-size: clamp(2.2rem, 4.5vw, 3.4rem);
      line-height: 1.15;
      margin-bottom: 1.2rem;
    }

    h1 span {
      color: var(--accent);
    }

    .hero p {
      color: var(--text-muted);
      font-size: 1.05rem;
      max-width: 560px;
      margin-bottom: 2rem;
    }

    .btn-group {
      display: flex;
      flex-wrap: wrap;
      gap: 1rem;
      margin-bottom: 2rem;
    }

    .btn {
      padding: 0.75rem 1.4rem;
      border-radius: 8px;
      font-weight: 600;
      font-size: 0.95rem;
      transition: transform 0.15s ease, opacity 0.15s ease;
    }

    .btn:hover {
      transform: translateY(-2px);
    }

    .btn-primary {
      background: var(--accent);
      color: #0f172a;
    }

    .btn-outline {
      border: 1px solid var(--border);
      color: var(--text);
    }

    .hero-tags {
      display: flex;
      flex-wrap: wrap;
      gap: 0.6rem;
    }

    .tag {
      background: var(--surface);
      border: 1px solid var(--border);
      color: var(--text-muted);
      padding: 0.3rem 0.75rem;
      border-radius: 6px;
      font-size: 0.82rem;
    }

    .hero-card {
      background: linear-gradient(145deg, var(--surface), #162032);
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 2rem;
      text-align: center;
    }

    .hero-card .icons {
      font-size: 2.2rem;
      margin-bottom: 1rem;
      letter-spacing: 0.5rem;
    }

    .hero-card h3 {
      margin-bottom: 0.4rem;
      font-size: 1.3rem;
    }

    .hero-card p {
      font-size: 0.9rem;
      color: var(--accent);
      margin-bottom: 1.5rem;
    }

    .feature-pills {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 0.75rem;
    }

    .pill {
      background: rgba(15, 23, 42, 0.6);
      border: 1px solid var(--border);
      padding: 0.6rem;
      border-radius: 8px;
      font-size: 0.85rem;
      color: var(--text);
    }

    /* Sections */
    section {
      padding: 4.5rem 0;
      border-top: 1px solid var(--border);
    }

    .section-title {
      font-size: 2rem;
      margin-bottom: 0.5rem;
    }

    .section-subtitle {
      color: var(--text-muted);
      margin-bottom: 2.5rem;
    }

    /* Architecture Flow */
    .arch-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
      gap: 1rem;
      align-items: center;
    }

    .arch-step {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 1.25rem;
      text-align: center;
    }

    .arch-step strong {
      display: block;
      color: var(--accent);
      margin-bottom: 0.3rem;
      font-size: 1rem;
    }

    .arch-step span {
      font-size: 0.85rem;
      color: var(--text-muted);
    }

    /* Project Cards */
    .card-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(290px, 1fr));
      gap: 1.25rem;
      margin-bottom: 2rem;
    }

    .card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 1.5rem;
    }

    .card h3 {
      font-size: 1.1rem;
      margin-bottom: 0.75rem;
      color: var(--text);
    }

    .card p, .card li {
      color: var(--text-muted);
      font-size: 0.94rem;
    }

    .card ul {
      padding-left: 1.2rem;
      display: grid;
      gap: 0.35rem;
    }

    /* Chart Card */
    .chart-card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 1.75rem;
      margin-top: 1.5rem;
    }

    .chart-header {
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      flex-wrap: wrap;
      gap: 1rem;
      margin-bottom: 1.25rem;
    }

    .chart-header h3 {
      font-size: 1.25rem;
      margin-bottom: 0.25rem;
    }

    .chart-header p {
      font-size: 0.88rem;
      color: var(--text-muted);
    }

    .chart-wrapper {
      position: relative;
      height: 360px;
      width: 100%;
    }

    /* Skills */
    .skills-wrap {
      display: flex;
      flex-wrap: wrap;
      gap: 0.75rem;
    }

    .skill-badge {
      background: var(--surface);
      border: 1px solid var(--border);
      padding: 0.55rem 1.1rem;
      border-radius: 8px;
      font-size: 0.92rem;
      font-weight: 500;
    }

    /* Contact */
    .contact-box {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 2.5rem;
      text-align: center;
    }

    .contact-box p {
      color: var(--text-muted);
      max-width: 560px;
      margin: 0.75rem auto 1.75rem;
    }

    .contact-box .btn-group {
      justify-content: center;
      margin-bottom: 1rem;
    }

    .note {
      font-size: 0.82rem;
      color: var(--text-muted);
      opacity: 0.75;
    }

    footer {
      border-top: 1px solid var(--border);
      padding: 2rem 0;
      text-align: center;
      font-size: 0.85rem;
      color: var(--text-muted);
    }

    @media (max-width: 820px) {
      .hero {
        grid-template-columns: 1fr;
        padding-top: 3.5rem;
      }
      .nav-links {
        display: none;
      }
      .chart-wrapper {
        height: 290px;
      }
    }
  </style>
</head>
<body>

  <!-- Header -->
  <header>
    <div class="container">
      <nav>
        <div class="logo">AK<span>.</span> DATA ENGINEERING</div>
        <div class="nav-links">
          <a href="#about">About</a>
          <a href="#architecture">Architecture</a>
          <a href="#project">Project</a>
          <a href="#skills">Skills</a>
          <a href="#contact">Contact</a>
        </div>
      </nav>
    </div>
  </header>

  <!-- Hero -->
  <main class="container">
    <section id="about" class="hero" style="border-top: none;">
      <div>
        <div class="badge">Data Engineer • Cloud &amp; Big Data</div>
        <h1>Building reliable <span>data pipelines</span> at scale.</h1>
        <p>
          I'm Anil Kumar, a Data Engineer focused on building maintainable ETL/ELT workflows,
          transforming raw data into trusted analytics datasets, and solving data quality and
          pipeline reliability challenges.
        </p>
        <div class="btn-group">
          <a href="#project" class="btn btn-primary">Explore Project ↓</a>
          <a href="#contact" class="btn btn-outline">Connect with me</a>
        </div>
        <div class="hero-tags">
          <span class="tag">Python</span>
          <span class="tag">SQL</span>
          <span class="tag">PySpark</span>
          <span class="tag">AWS</span>
          <span class="tag">Databricks</span>
          <span class="tag">Delta Lake</span>
        </div>
      </div>

      <div class="hero-card">
        <div class="icons">☁️ ⚙️ 📊</div>
        <h3>Cloud Data Platform</h3>
        <p>Ingest • Transform • Validate • Serve</p>
        <div class="feature-pills">
          <div class="pill">Scalable ETL</div>
          <div class="pill">Incremental Loads</div>
          <div class="pill">Data Quality</div>
          <div class="pill">Analytics Ready</div>
        </div>
      </div>
    </section>

    <!-- Architecture -->
    <section id="architecture">
      <h2 class="section-title">End-to-End Data Architecture</h2>
      <p class="section-subtitle">A sample portfolio architecture using AWS and Databricks.</p>
      <div class="arch-grid">
        <div class="arch-step">
          <strong>Data Sources</strong>
          <span>CSV · JSON · DB</span>
        </div>
        <div class="arch-step">
          <strong>Amazon S3</strong>
          <span>Raw / landing zone</span>
        </div>
        <div class="arch-step">
          <strong>AWS Glue</strong>
          <span>Catalog · Ingestion</span>
        </div>
        <div class="arch-step">
          <strong>Databricks</strong>
          <span>PySpark transforms</span>
        </div>
        <div class="arch-step">
          <strong>Delta Lake</strong>
          <span>Bronze · Silver · Gold</span>
        </div>
        <div class="arch-step">
          <strong>Redshift / BI</strong>
          <span>Analytics · Power BI</span>
        </div>
      </div>
    </section>

    <!-- Featured Project -->
    <section id="project">
      <h2 class="section-title">Featured Project</h2>
      <p class="section-subtitle">E-Commerce Data Engineering Pipeline — portfolio case study</p>

      <div class="card-grid">
        <div class="card">
          <h3>📥 Business Problem</h3>
          <p>
            Customer, product, order, and transaction data arrive in different formats.
            Reporting needs consistent, validated, analytics-ready data with repeatable daily processing.
          </p>
        </div>

        <div class="card">
          <h3>⚠️ Challenges</h3>
          <ul>
            <li>Duplicates and inconsistent records</li>
            <li>Full refreshes waste compute</li>
            <li>Schema changes and late data</li>
            <li>Pipeline failures are hard to trace</li>
          </ul>
        </div>

        <div class="card">
          <h3>✅ Solution Approach</h3>
          <ul>
            <li>Land raw data in S3</li>
            <li>Transform with Databricks &amp; PySpark</li>
            <li>Validate, deduplicate, and load incrementally</li>
            <li>Store curated data in Delta tables</li>
            <li>Schedule and monitor workflows</li>
          </ul>
        </div>

        <div class="card">
          <h3>🧱 Data Modeling</h3>
          <ul>
            <li>Fact Orders</li>
            <li>Fact Transactions</li>
            <li>Dim Customer</li>
            <li>Dim Product</li>
            <li>Dim Date</li>
          </ul>
        </div>

        <div class="card">
          <h3>⚙️ Engineering Practices</h3>
          <ul>
            <li>Idempotent and incremental loads</li>
            <li>Schema and data quality checks</li>
            <li>Retry, logging, and failure handling</li>
            <li>Partitioning and Spark optimization</li>
            <li>Git-based code versioning</li>
          </ul>
        </div>

        <div class="card">
          <h3>📈 Expected Outcomes</h3>
          <p>
            More dependable datasets, reduced repetitive processing, simpler troubleshooting,
            and faster access to trusted data for reporting. Results should be measured with
            actual project metrics before publishing quantified claims.
          </p>
        </div>
      </div>

      <!-- Bar + Line Combo Chart -->
      <div class="chart-card">
        <div class="chart-header">
          <div>
            <h3>Pipeline Performance Overview (Sample Metrics)</h3>
            <p>Daily ETL throughput (bars) vs. incremental job runtime in minutes (line).</p>
          </div>
          <span class="badge" style="margin-bottom: 0;">Bar + Line Chart</span>
        </div>
        <div class="chart-wrapper">
          <canvas id="pipelineChart"></canvas>
        </div>
      </div>
    </section>

    <!-- Skills -->
    <section id="skills">
      <h2 class="section-title">Technical Skills</h2>
      <p class="section-subtitle">Tools and concepts used across data engineering workflows.</p>
      <div class="skills-wrap">
        <span class="skill-badge">Python</span>
        <span class="skill-badge">SQL</span>
        <span class="skill-badge">PySpark</span>
        <span class="skill-badge">Apache Spark</span>
        <span class="skill-badge">AWS S3</span>
        <span class="skill-badge">AWS Glue</span>
        <span class="skill-badge">AWS Lambda</span>
        <span class="skill-badge">Amazon Redshift</span>
        <span class="skill-badge">Databricks</span>
        <span class="skill-badge">Delta Lake</span>
        <span class="skill-badge">Apache Airflow</span>
        <span class="skill-badge">ETL / ELT</span>
        <span class="skill-badge">Data Modeling</span>
        <span class="skill-badge">Git &amp; GitHub</span>
        <span class="skill-badge">Power BI</span>
      </div>
    </section>

    <!-- Contact -->
    <section id="contact">
      <div class="contact-box">
        <h2 class="section-title">Let's Connect</h2>
        <p>
          Open to connecting with Data Engineers, cloud data professionals, and teams building modern data platforms.
        </p>
        <div class="btn-group">
          <a href="https://linkedin.com/in/your-profile" target="_blank" rel="noopener" class="btn btn-primary">LinkedIn Profile</a>
          <a href="https://github.com/mranilkumar6" target="_blank" rel="noopener" class="btn btn-outline">GitHub Projects</a>
        </div>
        <p class="note">Replace the LinkedIn link with your personal profile URL before publishing.</p>
      </div>
    </section>
  </main>

  <footer>
    <div class="container">
      © 2026 Anil Kumar · Data Engineering Portfolio
    </div>
  </footer>

  <!-- Chart.js Script -->
  <script>
    const ctx = document.getElementById('pipelineChart').getContext('2d');

    new Chart(ctx, {
      data: {
        labels: ['Mon', 'Tue', 'Wed', 'Thu', 'Fri', 'Sat', 'Sun'],
        datasets: [
          {
            type: 'bar',
            label: 'Records Processed (K)',
            data: [120, 145, 160, 185, 210, 195, 230],
            backgroundColor: 'rgba(56, 189, 248, 0.7)',
            borderColor: 'rgba(56, 189, 248, 1)',
            borderWidth: 1,
            borderRadius: 6,
            yAxisID: 'y'
          },
          {
            type: 'line',
            label: 'Processing Time (min)',
            data: [14, 15, 13, 12, 11, 10, 11],
            borderColor: '#f97316',
            backgroundColor: '#f97316',
            borderWidth: 2.5,
            tension: 0.35,
            pointRadius: 4,
            pointHoverRadius: 6,
            yAxisID: 'y1'
          }
        ]
      },
      options: {
        responsive: true,
        maintainAspectRatio: false,
        interaction: {
          mode: 'index',
          intersect: false
        },
        plugins: {
          legend: {
            position: 'top',
            labels: {
              color: '#cbd5e1',
              padding: 16
            }
          }
        },
        scales: {
          x: {
            ticks: { color: '#94a3b8' },
            grid: { color: 'rgba(148, 163, 184, 0.12)' }
          },
          y: {
            type: 'linear',
            position: 'left',
            title: {
              display: true,
              text: 'Records (Thousands)',
              color: '#38bdf8'
            },
            ticks: { color: '#94a3b8' },
            grid: { color: 'rgba(148, 163, 184, 0.12)' }
          },
          y1: {
            type: 'linear',
            position: 'right',
            title: {
              display: true,
              text: 'Runtime (Minutes)',
              color: '#f97316'
            },
            ticks: { color: '#f97316' },
            grid: { drawOnChartArea: false }
          }
        }
      }
    });
  </script>
</body>
</html>
