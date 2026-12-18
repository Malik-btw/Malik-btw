<p align="center">
  <img width="100%" alt="Malik Snell: Cloud, Data, and Linux" src="https://capsule-render.vercel.app/api?type=waving&color=0:1e1e2e,100:45475a&height=190&section=header&text=Malik%20Snell&fontSize=50&fontColor=cdd6f4&fontAlignY=38&desc=Cloud%20%2F%20Data%20%2F%20Linux&descSize=17&descAlignY=64&animation=fadeIn" />
</p>

<p align="center">
  <a href="https://github.com/Malik-btw">
    <img alt="Typing intro" src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=18&duration=2600&pause=900&color=89B4FA&center=true&vCenter=true&width=640&height=34&lines=I+fix+broken+things+and+automate+the+boring+parts.;Pipelines+that+catch+bad+rows+before+dashboards+break.;Linux+Mint+%2B+Kitty+%2B+Bash+%2B+Python+%2B+SQL.;Anything+BUT+learning+C%2B%2B." />
  </a>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/malik-snell/"><img alt="Connect on LinkedIn" src="https://img.shields.io/badge/LinkedIn-Connect-89b4fa?style=for-the-badge&labelColor=1e1e2e" /></a>
  <a href="mailto:Malik.snell2006@gmail.com"><img alt="Email Malik" src="https://img.shields.io/badge/Email-Say_hi-cba6f7?style=for-the-badge&labelColor=1e1e2e&logo=gmail&logoColor=cdd6f4" /></a>
  <a href="https://github.com/Malik-btw?tab=repositories"><img alt="Browse my projects" src="https://img.shields.io/badge/GitHub-Repos-a6e3a1?style=for-the-badge&labelColor=1e1e2e&logo=github&logoColor=cdd6f4" /></a>
</p>

<p align="center">
  <a href="#projects"><img alt="Jump to projects" src="https://img.shields.io/badge/Jump_to-Projects-f9e2af?style=flat-square&labelColor=1e1e2e" /></a>
  <a href="#stack"><img alt="Jump to stack" src="https://img.shields.io/badge/Jump_to-Stack-89dceb?style=flat-square&labelColor=1e1e2e" /></a>
  <a href="#certs"><img alt="Jump to certs" src="https://img.shields.io/badge/Jump_to-Certs-fab387?style=flat-square&labelColor=1e1e2e" /></a>
  <a href="#activity"><img alt="Jump to stats" src="https://img.shields.io/badge/Jump_to-Stats-f38ba8?style=flat-square&labelColor=1e1e2e" /></a>
</p>

<p align="center">
  <img src="./assets/terminal.svg" width="820" alt="Animated Kitty terminal displaying Malik Snell's bio" />
</p>

<details>
<summary><strong>Read the short story (PS4 controller to data pipelines)</strong></summary>
<br />
<p>It started with a dead PS4 controller. I cracked it open, figured out why it died, and got it working again. That turned into repairing <strong>30+ student phones and laptops</strong> (iPhone and Google Pixel screens and batteries), daily-driving Linux Mint, and writing scripts whenever a manual task annoyed me twice.</p>
<p>At <strong>Johnson Controls</strong>, I build Python and Excel tools for sales reps across Riverside and San Diego. Seeing coworkers actually use something I built pulled me into data engineering: pull messy records in, catch bad rows early, and keep the cloud bill cheap.</p>
<p>I also test AI coding tools out in the open. My <a href="https://github.com/Malik-btw/File-Organizer-Script-MintOS-">file organizer</a> started as a deliberate "vibe coding" experiment, then I audited every edge case myself before trusting it with real files.</p>
</details>

<details>
<summary><strong>What I'm into (click to expand 6 rabbit holes)</strong></summary>
<br />
<table>
  <tr>
    <td width="50%"><strong>Data &amp; bad-row defense</strong><br /><sub>Idempotent runs, SHA-256 manifests, quarantine tables, and SQL checks that catch garbage rows early.</sub></td>
    <td width="50%"><strong>Linux tinkering</strong><br /><sub>Mint, Debian, Ubuntu, Kitty workspaces with <code>wmctrl</code>, and checking <code>btop</code> way too often.</sub></td>
  </tr>
  <tr>
    <td width="50%"><strong>Cloud on a student budget</strong><br /><sub>Terraform IaC, least-privilege IAM, and $10 / $25 / $50 cost guards so forgotten resources stay quiet.</sub></td>
    <td width="50%"><strong>Hardware &amp; right-to-repair</strong><br /><sub>Isolating hardware vs software faults on dead phones and laptops, then explaining the fix plainly.</sub></td>
  </tr>
  <tr>
    <td width="50%"><strong>Music &amp; audio analytics</strong><br /><sub>Trained a model on 90,920 Spotify tracks to see how much artist history beats audio vibe.</sub></td>
    <td width="50%"><strong>Cybersecurity &amp; practical AI</strong><br /><sub>CSUSB Center for Cyber and AI mentee. Mostly curious how systems break and how to harden them.</sub></td>
  </tr>
</table>
</details>

---

<h2 id="projects">Projects</h2>

<p align="center">
  <img src="./assets/pipeline-flow.svg" width="820" alt="Animated data pipeline showing validation, Silver and Gold marts, and Quarantine DLQ routing" />
</p>

<p align="center"><sub>Every card below expands. Click <strong>Specs &amp; numbers</strong> on any project you want to dig into.</sub></p>

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>Azure FHIR Streaming &amp; DLQ</strong><br />
      <img alt="Local build" src="https://img.shields.io/badge/status-local_build-f9e2af?style=flat-square&labelColor=1e1e2e" />
      <img alt="Python" src="https://img.shields.io/badge/Python-89b4fa?style=flat-square&labelColor=1e1e2e" />
      <img alt="Terraform" src="https://img.shields.io/badge/Terraform-cba6f7?style=flat-square&labelColor=1e1e2e" /><br /><br />
      <sub>Local-first bedside telemetry engine with a Dead-Letter Queue and clinical alerts.</sub>
      <details>
        <summary><strong>Specs &amp; numbers</strong></summary>
        <ul>
          <li>Catches impossible vitals (like <code>spo2_pct=108.5%</code>) and routes expired late events to <code>dlq_events.jsonl</code>.</li>
          <li>SQLite dedup by <code>event_id</code>, watermarks, 5-min tumbling windows, and alerts (<code>HYPOXIA_CRITICAL</code>, <code>SIRS_RISK</code>).</li>
          <li>Docker, GitHub Actions CI, Event Hubs + Functions v2 + ADLS Gen2 adapters, and $10/$25/$50 budget alerts.</li>
        </ul>
      </details>
    </td>
    <td width="50%" valign="top">
      <strong>Azure Healthcare Medallion ELT</strong><br />
      <img alt="Local build" src="https://img.shields.io/badge/status-local_build-f9e2af?style=flat-square&labelColor=1e1e2e" />
      <img alt="DuckDB" src="https://img.shields.io/badge/DuckDB-a6e3a1?style=flat-square&labelColor=1e1e2e" />
      <img alt="dbt" src="https://img.shields.io/badge/dbt-fab387?style=flat-square&labelColor=1e1e2e" /><br /><br />
      <sub>Bronze / Silver / Gold + Quarantine pipeline with SHA-256 idempotency.</sub>
      <details>
        <summary><strong>Specs &amp; numbers</strong></summary>
        <ul>
          <li>Re-runs skip duplicate work automatically via SHA-256 checksums in <code>_manifest.json</code>.</li>
          <li>Bad rows (negative claims, bad dates, invalid CMS ratings) go straight to <code>quarantine/</code> with raw payload.</li>
          <li>Star Schema in SQLite, DuckDB, and dbt Core; row-count check (<code>bronze == valid_silver + quarantined</code>); est. ~$6 to $10/mo on Azure.</li>
        </ul>
      </details>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/Malik-btw/spotify-popularity-predictive-model"><strong>Spotify Track Popularity Predictor</strong></a><br />
      <img alt="Public repo" src="https://img.shields.io/badge/repo-public-a6e3a1?style=flat-square&labelColor=1e1e2e" />
      <img alt="scikit-learn" src="https://img.shields.io/badge/scikit--learn-f9e2af?style=flat-square&labelColor=1e1e2e" /><br /><br />
      <sub>Predicts 0 to 100 Spotify hit scores from 90,920 real songs across 114 genres.</sub>
      <details>
        <summary><strong>Specs &amp; numbers</strong></summary>
        <ul>
          <li><code>HistGradientBoostingRegressor</code> evaluated with <code>GroupShuffleSplit</code> (zero song ID leakage).</li>
          <li><strong>9.75 MAE</strong> and <strong>15.54 RMSE</strong> on unseen tracks vs ~22.3 RMSE guessing the average.</li>
          <li>Artist track record beat tempo and danceability; includes a plain-English README.</li>
        </ul>
      </details>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/Malik-btw/File-Organizer-Script-MintOS-"><strong>Linux File Organizer</strong></a><br />
      <img alt="Public repo" src="https://img.shields.io/badge/repo-public-a6e3a1?style=flat-square&labelColor=1e1e2e" />
      <img alt="SHA-256" src="https://img.shields.io/badge/SHA--256-89dceb?style=flat-square&labelColor=1e1e2e" /><br /><br />
      <sub>Preview-first Python stdlib CLI that sorts <code>~/Downloads</code> safely.</sub>
      <details>
        <summary><strong>Specs &amp; numbers</strong></summary>
        <ul>
          <li>Hard-link, verify, then unlink original (safe on nearly full drives, no copy-and-delete risk).</li>
          <li>Keeps project folders intact, renames collisions (<code>report (2).pdf</code>), handles <code>.tar.gz</code>, skips symlinks.</li>
          <li>Flags duplicate files and matching folders via SHA-256, with an honest AI-audit writeup.</li>
        </ul>
      </details>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong>GCP Network Load Balancer (2026)</strong><br />
      <img alt="Cloud lab" src="https://img.shields.io/badge/type-cloud_lab-89dceb?style=flat-square&labelColor=1e1e2e" />
      <img alt="GCP" src="https://img.shields.io/badge/GCP-89b4fa?style=flat-square&labelColor=1e1e2e" /><br /><br />
      <sub>3 Debian Compute Engine VMs behind a Google Cloud load balancer.</sub>
      <details>
        <summary><strong>Specs &amp; numbers</strong></summary>
        <ul>
          <li>Provisioned with <code>gcloud</code> and SSH across 3 Debian instances.</li>
          <li>Configured firewall rules and permissions, then verified traffic spread using <code>curl</code>.</li>
        </ul>
      </details>
    </td>
    <td width="50%" valign="top">
      <strong>Linux Workspace Automation (2026)</strong><br />
      <img alt="Daily tool" src="https://img.shields.io/badge/type-bash_script-fab387?style=flat-square&labelColor=1e1e2e" />
      <img alt="Kitty" src="https://img.shields.io/badge/Kitty_%2B_wmctrl-cba6f7?style=flat-square&labelColor=1e1e2e" /><br /><br />
      <sub>One command spins up 4 named Kitty terminal workspaces on Mint.</sub>
      <details>
        <summary><strong>Specs &amp; numbers</strong></summary>
        <ul>
          <li>Dedicated tabs for failed processes, running processes, project files, and <code>btop</code>.</li>
          <li>Checks running processes first to avoid duplicate windows and places them via <code>wmctrl</code>.</li>
        </ul>
      </details>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/Malik-btw/AI-Programming-Project"><strong>AI Route Search</strong></a><br />
      <img alt="Public repo" src="https://img.shields.io/badge/repo-public-a6e3a1?style=flat-square&labelColor=1e1e2e" />
      <img alt="Graph search" src="https://img.shields.io/badge/heapq-89b4fa?style=flat-square&labelColor=1e1e2e" /><br /><br />
      <sub>Uniform-cost route finder (<code>find_route.py</code>) over weighted city maps.</sub>
      <details>
        <summary><strong>Specs &amp; numbers</strong></summary>
        <ul>
          <li>Uses a min-heap priority queue with per-path cycle checks and tie-breaking.</li>
          <li>Handles unreachable cities and same-city trips cleanly; early Linux Mint time capsule in <code>readme.txt</code>.</li>
        </ul>
      </details>
    </td>
    <td width="50%" valign="top">
      <strong>Interactive Data Structure Explorer (2025)</strong><br />
      <img alt="Python" src="https://img.shields.io/badge/Python-89b4fa?style=flat-square&labelColor=1e1e2e" /><br /><br />
      <sub>Menu-driven Python tool for testing storage, inserts, deletes, and traversal.</sub>
      <details>
        <summary><strong>Specs &amp; numbers</strong></summary>
        <ul>
          <li>Supports up to 200 elements with interactive command prompts.</li>
          <li>Tested empty-list and full-capacity edge cases for predictable failure handling.</li>
        </ul>
      </details>
    </td>
  </tr>
</table>

<details>
<summary><strong>Johnson Controls internship work (4 internal projects, high-level)</strong></summary>
<br />

| Project | Impact |
| --- | --- |
| **Prospect-filtering pipeline** | Cleaned, validated, and classified **569** regional business records with Python and pandas into **110** qualified prospects and **102** matched security-sales accounts. |
| **ZIP-code &amp; territory tools** | Repeatable Excel and Python tools with automated rep mapping, validation checks, color-coded outputs, and plain-language docs for nontechnical coworkers. |
| **CRM &amp; vendor data quality** | Reconciled customer records across Salesforce, Power BI, and Mastermind; built a centralized vendor partner directory. |
| **Account-monitoring prototype** | Separate research and audit steps flagging possible acquisitions, ownership changes, and bankruptcy signals from public info for human review. |

<sub>Internal company code and customer data stay private. Everything above is high-level.</sub>
</details>

---

<h2 id="stack">Stack</h2>

<p align="center">
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=python,bash,postgres,sqlite,linux,debian,ubuntu,docker,terraform,gcp,azure,git,github,vscode&perline=7&theme=dark" alt="Tech stack icons" />
  </a>
</p>

<details>
<summary><strong>See full tool breakdown (data, cloud, systems, BI)</strong></summary>
<br />
<ul>
  <li><strong>Data &amp; ML:</strong> Python, pandas, scikit-learn, SQL, DuckDB, SQLite, dbt Core, Excel, Power BI, Tableau, ArcGIS.</li>
  <li><strong>Cloud &amp; infra:</strong> Google Cloud (Compute Engine, BigQuery, Cloud Storage), Azure (Event Hubs, Functions, ADLS Gen2, Data Factory, Key Vault, SQL), Terraform, Docker, GitHub Actions.</li>
  <li><strong>Systems &amp; networking:</strong> Linux (Mint, Ubuntu, Debian), Bash, PowerShell, VirtualBox, TCP/IP, DNS, SSH, firewall rules, load balancing.</li>
</ul>
</details>

---

<h2 id="certs">Certifications &amp; learning</h2>

<table>
  <tr>
    <td align="center" width="50%">
      <a href="https://github.com/user-attachments/assets/b9b80cd5-f4e2-41ff-8baa-9cbf7258214f"><img src="https://github.com/user-attachments/assets/da23aff6-07fa-4c8a-8459-6bef62ba59f4" height="125" alt="Cisco Networking Academy verified Networking Basics badge" /></a><br />
      <strong>Cisco Networking Basics</strong><br />
      <sub>Issued November 30, 2026</sub>
    </td>
    <td align="center" width="50%">
      <a href="https://github.com/user-attachments/assets/8a96e352-6248-4c5a-8c3b-849d9cdff489"><img src="https://github.com/user-attachments/assets/8a96e352-6248-4c5a-8c3b-849d9cdff489" height="125" alt="Google Cloud Introduction to Generative AI completion badge" /></a><br />
      <strong>Google Cloud: Introduction to Generative AI</strong><br />
      <sub>Course completion badge</sub>
    </td>
  </tr>
</table>

<details>
<summary><strong>All credentials, coursework &amp; certificate gallery (click to expand)</strong></summary>
<br />

| Provider | Completed credentials and training |
| --- | --- |
| **Google Cloud** | Data Analytics Certificate (5-course program); Cloud Computing Fundamentals; [Introduction to Generative AI](https://github.com/user-attachments/assets/8a96e352-6248-4c5a-8c3b-849d9cdff489) |
| **Linux Foundation** | [Introduction to Linux (LFS101)](https://github.com/user-attachments/assets/c5f56d6c-e14d-4681-9fa2-6d8f12dbc926); [Introduction to Kubernetes (LFS158)](https://github.com/user-attachments/assets/b73206f6-61c0-4ecf-aaeb-2f78cfc5f5b6); [Introduction to DevOps and Site Reliability Engineering (LFS162)](https://github.com/user-attachments/assets/5b1776ff-33ef-45b5-b16c-44146c6008f6); [Cybersecurity Essentials (LFC108)](https://github.com/user-attachments/assets/f5949bb3-2cea-4d0b-b2be-0042b2ff8283) |
| **Cisco Networking Academy** | [Networking Basics](https://github.com/user-attachments/assets/b9b80cd5-f4e2-41ff-8baa-9cbf7258214f), verified badge |
| **Esri** | [Spatial Data Science: The New Frontier in Analytics](https://github.com/user-attachments/assets/8c998227-174e-476a-8cb7-549c5e0ace71), 6-week MOOC |
| **PMI** | Kickoff Badge |

<table>
  <tr>
    <td align="center" width="50%"><a href="https://github.com/user-attachments/assets/c5f56d6c-e14d-4681-9fa2-6d8f12dbc926"><img src="https://github.com/user-attachments/assets/c5f56d6c-e14d-4681-9fa2-6d8f12dbc926" width="290" alt="Introduction to Linux certificate" /></a><br /><strong>Introduction to Linux</strong></td>
    <td align="center" width="50%"><a href="https://github.com/user-attachments/assets/b73206f6-61c0-4ecf-aaeb-2f78cfc5f5b6"><img src="https://github.com/user-attachments/assets/b73206f6-61c0-4ecf-aaeb-2f78cfc5f5b6" width="290" alt="Introduction to Kubernetes certificate" /></a><br /><strong>Introduction to Kubernetes</strong></td>
  </tr>
  <tr>
    <td align="center" width="50%"><a href="https://github.com/user-attachments/assets/f5949bb3-2cea-4d0b-b2be-0042b2ff8283"><img src="https://github.com/user-attachments/assets/f5949bb3-2cea-4d0b-b2be-0042b2ff8283" width="290" alt="Cybersecurity Essentials certificate" /></a><br /><strong>Cybersecurity Essentials</strong></td>
    <td align="center" width="50%"><a href="https://github.com/user-attachments/assets/8c998227-174e-476a-8cb7-549c5e0ace71"><img src="https://github.com/user-attachments/assets/8c998227-174e-476a-8cb7-549c5e0ace71" width="290" alt="Spatial Data Science certificate" /></a><br /><strong>Spatial Data Science</strong></td>
  </tr>
  <tr>
    <td align="center" colspan="2"><a href="https://github.com/user-attachments/assets/5b1776ff-33ef-45b5-b16c-44146c6008f6"><img src="https://github.com/user-attachments/assets/5b1776ff-33ef-45b5-b16c-44146c6008f6" width="290" alt="Introduction to DevOps and Site Reliability Engineering certificate" /></a><br /><strong>Introduction to DevOps and Site Reliability Engineering</strong></td>
  </tr>
</table>

<p><strong>Coursework:</strong> Systems Administration I, Operating Systems, Digital Logic, Introduction to Artificial Intelligence, Computer Science II, Introduction to Data Science and Lab, Statistics with Applications, Discrete Mathematics.</p>
<p><strong>Campus:</strong> Mentee, CSUSB Center for Cyber and AI.</p>
</details>

<details>
<summary><strong>Roadmap (4 done, 3 next)</strong></summary>
<br />

- [x] Publish a documented Python automation project
- [x] Build a Python and SQL pipeline with data-quality checks (local, Medallion ELT)
- [x] Containerize a streaming pipeline with Docker (local, FHIR DLQ)
- [x] Add GitHub Actions CI and Terraform IaC
- [ ] Push both Azure healthcare pipelines to public GitHub repos
- [ ] Deploy an end-to-end pipeline into Google Cloud and BigQuery
- [ ] Hook up live monitoring alerts against deployed cloud runs

</details>

---

<h2 id="activity">GitHub activity</h2>

<p align="center">
  <a href="https://github.com/Malik-btw?tab=overview">
    <img width="100%" alt="Malik-btw GitHub profile details and contribution graph" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=Malik-btw&theme=tokyonight" />
  </a>
</p>

<p align="center">
  <a href="https://github.com/Malik-btw?tab=overview">
    <img width="49%" alt="Malik-btw GitHub streak stats" src="https://streak-stats.demolab.com?user=Malik-btw&theme=tokyonight&hide_border=true&background=1E1E2E" />
  </a>
  <a href="https://github.com/Malik-btw?tab=repositories">
    <img width="49%" alt="Languages across my public repositories" src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=Malik-btw&theme=tokyonight" />
  </a>
</p>

<p align="center"><sub>Internship code and local cloud builds aren't all mirrored on GitHub yet.</sub></p>

<p align="center">
  <strong>Open to Summer 2027 internships in cloud engineering and data engineering.</strong><br />
  Always happy to talk Linux, broken hardware, or a small script that saved someone an afternoon.
</p>

<p align="center">
  <img width="100%" alt="Footer wave" src="https://capsule-render.vercel.app/api?type=waving&color=0:45475a,100:1e1e2e&height=95&section=footer" />
</p>
