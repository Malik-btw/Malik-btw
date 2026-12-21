<p align="center">
  <img width="100%" alt="Malik Snell: Data Engineering, Cloud Pipelines, and Linux Automation" src="./assets/hero-banner.svg" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/malik-snell/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-Connect-cba6f7?style=for-the-badge&labelColor=11111b" /></a>
  <a href="mailto:Malik.Snell2006@gmail.com"><img alt="Email Malik" src="https://img.shields.io/badge/Email-Malik.Snell2006%40gmail.com-f5c2e7?style=for-the-badge&labelColor=11111b&logo=gmail&logoColor=cdd6f4" /></a>
  <a href="https://github.com/Malik-btw?tab=repositories"><img alt="GitHub Repos" src="https://img.shields.io/badge/GitHub-Repos-b4befe?style=for-the-badge&labelColor=11111b&logo=github&logoColor=cdd6f4" /></a>
</p>

<p align="center">
  <strong>Malik Snell</strong> · San Bernardino, CA · <strong>Seeking data engineering &amp; automation roles (Summer 2027)</strong><br />
  B.A. Computer Systems (Systems Admin) &amp; Data Science Minor · CSUSB · Expected May 2028 · Full scholarship recipient · Center for Cyber &amp; AI mentee
</p>

<p align="center">
  <a href="#experience"><img alt="Experience" src="https://img.shields.io/badge/Jump-Experience-cba6f7?style=flat-square&labelColor=11111b" /></a>
  <a href="#projects"><img alt="Projects" src="https://img.shields.io/badge/Jump-Projects-b4befe?style=flat-square&labelColor=11111b" /></a>
  <a href="#skills"><img alt="Skills" src="https://img.shields.io/badge/Jump-Skills-89b4fa?style=flat-square&labelColor=11111b" /></a>
  <a href="#certs"><img alt="Certifications" src="https://img.shields.io/badge/Jump-Certifications-f5c2e7?style=flat-square&labelColor=11111b" /></a>
  <a href="#activity"><img alt="GitHub Activity" src="https://img.shields.io/badge/Jump-Activity-f9e2af?style=flat-square&labelColor=11111b" /></a>
</p>

<p align="center">
  <img src="./assets/terminal.svg" width="100%" alt="Animated Kitty terminal showing Malik Snell's role, school, and Linux setup" />
</p>

<p align="center">
  <img src="./assets/telemetry-strip.svg" width="100%" alt="Key numbers: 90,920 Spotify tracks, 569 to 110 Johnson Controls prospects, 10 credentials, and 6 of 7 roadmap items done" />
</p>

<p align="center">
  <img src="./assets/divider.svg" width="100%" alt="" />
</p>

<h2 id="experience">Experience</h2>

<table>
  <tr>
    <td width="50%" valign="top">
      <img alt="Current role" src="https://img.shields.io/badge/CURRENT-Jun_2026_–_Present-cba6f7?style=flat-square&labelColor=11111b" /><br /><br />
      <strong>Technology Intern</strong><br />
      <sub>San Bernardino County HR Department, SPARK Program · San Bernardino, CA</sub><br /><br />
      <ul>
        <li>Clean and validate 500 to 800 row operational Excel datasets, fixing duplicates, missing values, and formatting issues before building dashboards.</li>
        <li>Analyze media request data by project type and department to help leadership track demand and plan resources.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <img alt="Past role" src="https://img.shields.io/badge/PAST-Jun_2026_–_Oct_2026-b4befe?style=flat-square&labelColor=11111b" /><br /><br />
      <strong>Technical Sales Intern, Data Automation &amp; Sales Operations</strong><br />
      <sub>Johnson Controls · Riverside &amp; San Diego, CA (Hybrid)</sub><br /><br />
      <ul>
        <li>Built a reusable Python and pandas pipeline to standardize and deduplicate 900+ Excel records across sales workbooks.</li>
        <li>Classified 569 business records into 110 qualified prospects and 102 matched security-sales accounts; built Power BI dashboards and territory reports.</li>
        <li>Prototyped a public records monitor to flag acquisitions, ownership changes, and bankruptcies for follow-up.</li>
      </ul>
    </td>
  </tr>
</table>

<p><strong>Coursework:</strong> Systems Administration I, Operating Systems, Artificial Intelligence, Digital Logic, Computer Science II, Data Science &amp; Lab, Statistics, Discrete Math.</p>

<p align="center">
  <img src="./assets/divider.svg" width="100%" alt="" />
</p>

<h2 id="projects">Projects</h2>

<p align="center">
  <img src="./assets/pipeline-flow.svg" width="100%" alt="Architecture showing real-time ER vitals streaming and nightly hospital batch analytics" />
</p>

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/Malik-btw/azure-er-vitals-monitor"><strong>Azure ER Vitals Monitor</strong></a><br />
      <sub><em>Event Streaming &amp; Dead-Letter Queue Pipeline</em></sub><br />
      <img alt="Azure live tested" src="https://img.shields.io/badge/Azure-live_tested-b4befe?style=flat-square&labelColor=11111b" />
      <img alt="Terraform" src="https://img.shields.io/badge/Terraform-f5c2e7?style=flat-square&labelColor=11111b" />
      <img alt="CI passing" src="https://img.shields.io/badge/CI-passing-a6e3a1?style=flat-square&labelColor=11111b" /><br /><br />
      <strong>38 in -&gt; 30 valid, 2 dupes skipped, 6 DLQ, 12 alerts (3.64s)</strong><br />
      <sub>Real-time pipeline for bedside vitals. Flags critical patients and moves broken or late readings to a review queue instead of crashing.</sub>
      <br /><br />
      <details>
        <summary><strong>What's inside &amp; live fixes</strong></summary>
        <ul>
          <li>Event Hubs, Flex Consumption Function App (<code>FC1</code>, Python 3.12, Managed Identity), and ADLS Gen2 provisioned with Terraform.</li>
          <li>Live testing caught 3 bugs unit tests missed: student <code>Y1</code> quota (moved to <code>FC1</code>), Python worker union-type indexing, and raw <code>STRING</code> trigger + ADLS <code>overwrite=True</code>.</li>
          <li>532 requests, 0 server errors, KQL spike alert, and $10 / $25 / $50 budget alerts; destroyed back to $0/day after screenshots.</li>
        </ul>
      </details>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/Malik-btw/azure-hospital-readmission-analytics"><strong>Azure Hospital Readmission Analytics</strong></a><br />
      <sub><em>Batch Medallion Lakehouse</em></sub><br />
      <img alt="Azure live tested" src="https://img.shields.io/badge/Azure-live_tested-b4befe?style=flat-square&labelColor=11111b" />
      <img alt="DuckDB and dbt" src="https://img.shields.io/badge/DuckDB_+_dbt-cba6f7?style=flat-square&labelColor=11111b" />
      <img alt="CI passing" src="https://img.shields.io/badge/CI-passing-a6e3a1?style=flat-square&labelColor=11111b" /><br /><br />
      <strong>16 quality checks · 48 dbt tests · $0.49/$100 live spend</strong><br />
      <sub>Nightly batch pipeline that cleans hospital, visit, and claims CSVs, quarantines bad rows, and scores 30-day readmission risk.</sub>
      <br /><br />
      <details>
        <summary><strong>What's inside &amp; live proof</strong></summary>
        <ul>
          <li>SHA-256 manifests skip exact re-runs so records don't get double-counted; bad rows go to <code>quarantine/</code> with the original payload.</li>
          <li>Star schema in DuckDB and SQLite with <code>HIGH / MEDIUM / LOW</code> readmission risk tiers and row-count reconciliation.</li>
          <li>Terraform built ADLS Gen2 (5 private containers), Key Vault, Azure SQL Basic, and Data Factory in <code>francecentral</code>; torn down to $0/day after screenshots.</li>
        </ul>
      </details>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/Malik-btw/spotify-popularity-predictive-model"><strong>Spotify Track Popularity Predictor</strong></a><br />
      <img alt="Public repo" src="https://img.shields.io/badge/repo-public-cba6f7?style=flat-square&labelColor=11111b" />
      <img alt="scikit-learn" src="https://img.shields.io/badge/scikit--learn-f9e2af?style=flat-square&labelColor=11111b" /><br /><br />
      <strong>9.75 MAE (vs 18.88 baseline) · 15.54 RMSE · R² 0.513</strong><br />
      <sub>Modular Python ML pipeline predicting 0 to 100 popularity across 90,920 tracks and 114 genres.</sub>
      <br /><br />
      <details>
        <summary><strong>Model details</strong></summary>
        <ul>
          <li><code>HistGradientBoostingRegressor</code> with <code>GroupShuffleSplit</code> on song ID so the same track never leaks across train and test.</li>
          <li>Engineered artist, genre, and audio features; artist history mattered most ahead of tempo and danceability.</li>
        </ul>
      </details>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/Malik-btw/File-Organizer-Script-MintOS-"><strong>Linux Mint File Organizer</strong></a><br />
      <img alt="Public repo" src="https://img.shields.io/badge/repo-public-cba6f7?style=flat-square&labelColor=11111b" />
      <img alt="Python stdlib" src="https://img.shields.io/badge/Python_stdlib-89b4fa?style=flat-square&labelColor=11111b" /><br /><br />
      <strong>1+ TB archive · 61 extensions · SHA-256 duplicate checks</strong><br />
      <sub>Python CLI built for Linux Mint with dry-run previews, collision-safe naming, and scheduled runs.</sub>
      <br /><br />
      <details>
        <summary><strong>File-safety details</strong></summary>
        <ul>
          <li>Uses <code>dir_fd</code>, <code>O_NOFOLLOW</code>, and <code>O_NONBLOCK</code> so symlinks and special files are skipped safely.</li>
          <li>Hard-links, verifies, then removes originals; keeps project folders intact and handles compound extensions like <code>.tar.gz</code>.</li>
        </ul>
      </details>
    </td>
  </tr>
</table>

<details>
  <summary><strong>More labs &amp; scripts</strong> <code>4 items</code></summary>
  <br />
  <table>
    <thead>
      <tr><th align="left">Project</th><th align="left">Summary</th></tr>
    </thead>
    <tbody>
      <tr>
        <td><strong>GCP Network Load Balancer (2026)</strong></td>
        <td>3 Debian Compute Engine VMs behind a GCP load balancer with firewall rules, permissions, and <code>curl</code> traffic checks.</td>
      </tr>
      <tr>
        <td><strong>Kitty Workspace Launcher (2026)</strong></td>
        <td>Bash + <code>xdotool</code> script opening 4 tiled Kitty windows: <code>DEV</code>, <code>MONITOR</code> (<code>btop</code>), <code>SRE</code> (health checks), and <code>SHOWCASE</code> (<code>fastfetch</code>).</td>
      </tr>
      <tr>
        <td><a href="https://github.com/Malik-btw/AI-Programming-Project"><strong>AI Route Search</strong></a></td>
        <td>Uniform-cost search (<code>heapq</code>) over weighted city maps with cycle and unreachable-city handling.</td>
      </tr>
      <tr>
        <td><strong>Data Structure Explorer (2025)</strong></td>
        <td>Menu-driven Python tool handling up to 200 elements with empty and full capacity checks.</td>
      </tr>
    </tbody>
  </table>
</details>

<p align="center">
  <img src="./assets/divider.svg" width="100%" alt="" />
</p>

<h2 id="skills">Technical Skills</h2>

<p align="center">
  <a href="https://skillicons.dev">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=python%2Cbash%2Csqlite%2Clinux%2Cdebian%2Cubuntu%2Cdocker%2Cterraform%2Cgcp%2Cazure%2Cgit%2Cgithub&perline=6&theme=dark" />
      <source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?i=python%2Cbash%2Csqlite%2Clinux%2Cdebian%2Cubuntu%2Cdocker%2Cterraform%2Cgcp%2Cazure%2Cgit%2Cgithub&perline=6&theme=light" />
      <img alt="Tech stack: Python, Bash, SQLite, Linux, Debian, Ubuntu, Docker, Terraform, GCP, Azure, Git, GitHub" src="https://skillicons.dev/icons?i=python%2Cbash%2Csqlite%2Clinux%2Cdebian%2Cubuntu%2Cdocker%2Cterraform%2Cgcp%2Cazure%2Cgit%2Cgithub&perline=6&theme=dark" />
    </picture>
  </a>
</p>

<table>
  <thead>
    <tr><th align="left">Area</th><th align="left">Tools</th></tr>
  </thead>
  <tbody>
    <tr><td><strong>Languages</strong></td><td>Python, SQL, Bash, PowerShell</td></tr>
    <tr><td><strong>Data &amp; Analytics</strong></td><td>pandas, dbt Core, DuckDB, SQLite, scikit-learn, BigQuery, data quality, Power BI, Tableau, Excel, ArcGIS</td></tr>
    <tr><td><strong>Cloud &amp; Systems</strong></td><td>Azure (Event Hubs, Functions, ADLS Gen2, Key Vault, Application Insights, Data Factory, SQL), GCP, Linux (Mint, Debian, Ubuntu)</td></tr>
    <tr><td><strong>Engineering Tools</strong></td><td>Terraform, Docker, GitHub Actions, Git, GitHub, SSH, TCP/IP, DNS</td></tr>
  </tbody>
</table>

<p align="center">
  <img src="./assets/divider.svg" width="100%" alt="" />
</p>

<h2 id="certs">Certifications &amp; Training</h2>

<table>
  <tr>
    <td align="center" width="50%">
      <a href="https://github.com/user-attachments/assets/b9b80cd5-f4e2-41ff-8baa-9cbf7258214f"><img src="https://github.com/user-attachments/assets/da23aff6-07fa-4c8a-8459-6bef62ba59f4" height="120" alt="Cisco Networking Basics verified badge" /></a><br />
      <strong>Cisco Networking Basics</strong><br />
      <sub>Verified badge · Nov 30, 2026</sub>
    </td>
    <td align="center" width="50%">
      <a href="https://github.com/user-attachments/assets/b73206f6-61c0-4ecf-aaeb-2f78cfc5f5b6"><img src="https://github.com/user-attachments/assets/b73206f6-61c0-4ecf-aaeb-2f78cfc5f5b6" height="120" alt="Linux Foundation Introduction to Kubernetes LFS158 certificate" /></a><br />
      <strong>Linux Foundation: Kubernetes (LFS158)</strong><br />
      <sub>Completion certificate</sub>
    </td>
  </tr>
</table>

<table>
  <thead>
    <tr><th align="left">Provider</th><th align="left">Completed credentials (10 total)</th></tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Google Cloud</strong></td>
      <td>Data Analytics Certificate (5-course program), Cloud Computing Fundamentals, <a href="https://github.com/user-attachments/assets/8a96e352-6248-4c5a-8c3b-849d9cdff489">Introduction to Generative AI</a></td>
    </tr>
    <tr>
      <td><strong>Linux Foundation</strong></td>
      <td><a href="https://github.com/user-attachments/assets/c5f56d6c-e14d-4681-9fa2-6d8f12dbc926">Linux (LFS101)</a>, <a href="https://github.com/user-attachments/assets/b73206f6-61c0-4ecf-aaeb-2f78cfc5f5b6">Kubernetes (LFS158)</a>, <a href="https://github.com/user-attachments/assets/5b1776ff-33ef-45b5-b16c-44146c6008f6">DevOps &amp; SRE (LFS162)</a>, <a href="https://github.com/user-attachments/assets/f5949bb3-2cea-4d0b-b2be-0042b2ff8283">Cybersecurity (LFC108)</a></td>
    </tr>
    <tr>
      <td><strong>Cisco</strong></td>
      <td><a href="https://github.com/user-attachments/assets/b9b80cd5-f4e2-41ff-8baa-9cbf7258214f">Networking Basics</a> (verified badge)</td>
    </tr>
    <tr>
      <td><strong>Esri &amp; PMI</strong></td>
      <td><a href="https://github.com/user-attachments/assets/8c998227-174e-476a-8cb7-549c5e0ace71">Spatial Data Science MOOC</a> (Esri), Kickoff Badge (PMI)</td>
    </tr>
  </tbody>
</table>

<details>
  <summary><strong>Certificate previews</strong> <code>5 images</code></summary>
  <br />
  <table>
    <tr>
      <td align="center" width="50%"><a href="https://github.com/user-attachments/assets/c5f56d6c-e14d-4681-9fa2-6d8f12dbc926"><img src="https://github.com/user-attachments/assets/c5f56d6c-e14d-4681-9fa2-6d8f12dbc926" width="290" alt="Introduction to Linux certificate" /></a><br /><strong>Linux (LFS101)</strong></td>
      <td align="center" width="50%"><a href="https://github.com/user-attachments/assets/b73206f6-61c0-4ecf-aaeb-2f78cfc5f5b6"><img src="https://github.com/user-attachments/assets/b73206f6-61c0-4ecf-aaeb-2f78cfc5f5b6" width="290" alt="Introduction to Kubernetes certificate" /></a><br /><strong>Kubernetes (LFS158)</strong></td>
    </tr>
    <tr>
      <td align="center" width="50%"><a href="https://github.com/user-attachments/assets/f5949bb3-2cea-4d0b-b2be-0042b2ff8283"><img src="https://github.com/user-attachments/assets/f5949bb3-2cea-4d0b-b2be-0042b2ff8283" width="290" alt="Cybersecurity Essentials certificate" /></a><br /><strong>Cybersecurity (LFC108)</strong></td>
      <td align="center" width="50%"><a href="https://github.com/user-attachments/assets/8c998227-174e-476a-8cb7-549c5e0ace71"><img src="https://github.com/user-attachments/assets/8c998227-174e-476a-8cb7-549c5e0ace71" width="290" alt="Spatial Data Science certificate" /></a><br /><strong>Spatial Data Science</strong></td>
    </tr>
    <tr>
      <td align="center" colspan="2"><a href="https://github.com/user-attachments/assets/5b1776ff-33ef-45b5-b16c-44146c6008f6"><img src="https://github.com/user-attachments/assets/5b1776ff-33ef-45b5-b16c-44146c6008f6" width="290" alt="DevOps and SRE certificate" /></a><br /><strong>DevOps &amp; SRE (LFS162)</strong></td>
    </tr>
  </table>
</details>

<br />

<details>
  <summary><strong>Roadmap: 6 done, 1 next</strong> <code>86%</code></summary>
  <br />
  <ul>
    <li>✅ Publish Linux Mint file organizer CLI</li>
    <li>✅ Build batch hospital analytics pipeline (DuckDB, dbt, 16 quality checks)</li>
    <li>✅ Containerize and live-test ER vitals streaming pipeline on Azure</li>
    <li>✅ Add CI workflows, Terraform configs, and $10 / $25 / $50 budget alerts</li>
    <li>✅ Verify live Azure runs and monitoring alerts, then destroy to $0/day</li>
    <li>✅ Push both Azure healthcare repos publicly</li>
    <li>⬜ Build and deploy a GCP + BigQuery pipeline</li>
  </ul>
</details>

<p align="center">
  <img src="./assets/divider.svg" width="100%" alt="" />
</p>

<h2 id="activity">GitHub Activity</h2>

<p align="center">
  <a href="https://github.com/Malik-btw?tab=overview">
    <img width="100%" alt="Malik-btw GitHub profile details" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=Malik-btw&theme=transparent" />
  </a>
</p>

<p align="center">
  <a href="https://github.com/Malik-btw?tab=overview">
    <img width="49%" alt="Malik-btw GitHub streak stats" src="https://streak-stats.demolab.com?user=Malik-btw&hide_border=true&background=11111B&ring=CBA6F7&fire=F5C2E7&currStreakLabel=CBA6F7&sideLabels=CDD6F4&currStreakNum=CDD6F4&sideNums=CDD6F4&dates=A6ADC8&stroke=313244" />
  </a>
  <a href="https://github.com/Malik-btw?tab=repositories">
    <img width="49%" alt="Languages across public repositories" src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=Malik-btw&theme=transparent" />
  </a>
</p>

<p align="center">
  <img src="./assets/divider.svg" width="100%" alt="" />
</p>

<p align="center">
  <strong>Malik Snell</strong> · San Bernardino, CA · <a href="mailto:Malik.Snell2006@gmail.com">Malik.Snell2006@gmail.com</a> · <a href="https://www.linkedin.com/in/malik-snell/">LinkedIn</a>
</p>
