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

<table>
  <tr>
    <td width="100%">
      <details>
        <summary><strong>🧭 About me: how I got into data pipelines &amp; Linux</strong> <code>Click to expand</code><br /><sub>CSUSB Systems Admin + Data Science, Johnson Controls internship, and why I automate boring tasks.</sub></summary>
        <br />
        <p>I like figuring out why systems fail and turning repetitive tasks into scripts. That pulled me into daily-driving Linux Mint, writing Python and Bash utilities whenever a manual task annoyed me twice, and studying Systems Administration alongside Data Science at CSUSB.</p>
        <p>At <strong>Johnson Controls</strong>, I build Python and Excel tools for sales reps across Riverside and San Diego. Seeing coworkers actually use something I built pulled me into data engineering: pull messy records in, catch bad rows early, and keep the cloud bill cheap.</p>
      </details>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td width="100%">
      <details>
        <summary><strong>🎯 What I'm into: 6 technical rabbit holes</strong> <code>Click to expand</code><br /><sub>Bad-row defense, Linux Mint tinkering, student-budget cloud IaC, networking, music data, and security.</sub></summary>
        <br />
        <table>
          <tr>
            <td width="50%"><strong>Data &amp; bad-row defense</strong><br /><sub>Idempotent runs, SHA-256 manifests, quarantine tables, and SQL checks that catch garbage rows early.</sub></td>
            <td width="50%"><strong>Linux tinkering</strong><br /><sub>Mint, Debian, Ubuntu, Kitty workspaces with <code>wmctrl</code>, and checking <code>btop</code> way too often.</sub></td>
          </tr>
          <tr>
            <td width="50%"><strong>Cloud on a student budget</strong><br /><sub>Terraform IaC, least-privilege IAM, and $10 / $25 / $50 cost guards so forgotten resources stay quiet.</sub></td>
            <td width="50%"><strong>Systems &amp; networking</strong><br /><sub>TCP/IP, DNS, SSH, firewall rules, and putting Debian VMs behind a load balancer.</sub></td>
          </tr>
          <tr>
            <td width="50%"><strong>Music &amp; audio analytics</strong><br /><sub>Trained a model on 90,920 Spotify tracks to see how much artist history beats audio vibe.</sub></td>
            <td width="50%"><strong>Cybersecurity &amp; hardening</strong><br /><sub>CSUSB Center for Cyber and AI mentee. Mostly curious how systems break and how to lock them down.</sub></td>
          </tr>
        </table>
      </details>
    </td>
  </tr>
</table>

---

<h2 id="projects">Projects</h2>

<p align="center">
  <img src="./assets/pipeline-flow.svg" width="820" alt="Animated data pipeline showing validation, Silver and Gold marts, and Quarantine DLQ routing" />
</p>

<p align="center"><sub>Every card below expands. Click any bold prompt inside a card to open architecture, metrics, and edge cases.</sub></p>

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>Azure FHIR Streaming &amp; DLQ</strong><br />
      <img alt="Local build" src="https://img.shields.io/badge/status-local_build-f9e2af?style=flat-square&labelColor=1e1e2e" />
      <img alt="Python" src="https://img.shields.io/badge/Python-89b4fa?style=flat-square&labelColor=1e1e2e" />
      <img alt="Terraform" src="https://img.shields.io/badge/Terraform-cba6f7?style=flat-square&labelColor=1e1e2e" /><br /><br />
      <sub>Local-first bedside telemetry engine with a Dead-Letter Queue and clinical alerts.</sub>
      <hr />
      <details>
        <summary><strong>⚙️ How it catches bad vitals &amp; fires alerts</strong> <code>Details</code></summary>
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
      <hr />
      <details>
        <summary><strong>🗂️ Schema layers, SHA-256 checks &amp; Azure cost</strong> <code>Details</code></summary>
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
      <hr />
      <details>
        <summary><strong>📊 Model score, leakage guard &amp; top driver</strong> <code>Details</code></summary>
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
      <hr />
      <details>
        <summary><strong>🛡️ Hard-link safety, collisions &amp; SHA-256 dedup</strong> <code>Details</code></summary>
        <ul>
          <li>Hard-link, verify, then unlink original (safe on nearly full drives, no copy-and-delete risk).</li>
          <li>Keeps project folders intact, renames collisions (<code>report (2).pdf</code>), handles <code>.tar.gz</code>, skips symlinks.</li>
          <li>Flags duplicate files and matching folders using SHA-256 content hashes.</li>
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
      <hr />
      <details>
        <summary><strong>🌐 Multi-VM setup, firewall rules &amp; curl check</strong> <code>Details</code></summary>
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
      <hr />
      <details>
        <summary><strong>🖥️ The 4 Kitty tabs &amp; duplicate-window check</strong> <code>Details</code></summary>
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
      <hr />
      <details>
        <summary><strong>🗺️ Min-heap search, cycles &amp; edge cases</strong> <code>Details</code></summary>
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
      <hr />
      <details>
        <summary><strong>🧪 Operations, capacity &amp; failure testing</strong> <code>Details</code></summary>
        <ul>
          <li>Supports up to 200 elements with interactive command prompts.</li>
          <li>Tested empty-list and full-capacity edge cases for predictable failure handling.</li>
        </ul>
      </details>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td width="100%">
      <details>
        <summary><strong>🏢 Johnson Controls internship: 4 internal automation builds</strong> <code>Click to expand</code><br /><sub>569-record prospect pipeline, territory tools, CRM reconciliation, and an account-monitoring prototype.</sub></summary>
        <br />
        <table>
          <thead>
            <tr>
              <th align="left">Project</th>
              <th align="left">Impact</th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <td><strong>Prospect-filtering pipeline</strong></td>
              <td>Cleaned, validated, and classified <strong>569</strong> regional business records with Python and pandas into <strong>110</strong> qualified prospects and <strong>102</strong> matched security-sales accounts.</td>
            </tr>
            <tr>
              <td><strong>ZIP-code &amp; territory tools</strong></td>
              <td>Repeatable Excel and Python tools with automated rep mapping, validation checks, color-coded outputs, and plain-language docs for nontechnical coworkers.</td>
            </tr>
            <tr>
              <td><strong>CRM &amp; vendor data quality</strong></td>
              <td>Reconciled customer records across Salesforce, Power BI, and Mastermind; built a centralized vendor partner directory.</td>
            </tr>
            <tr>
              <td><strong>Account-monitoring prototype</strong></td>
              <td>Separate research and audit steps flagging possible acquisitions, ownership changes, and bankruptcy signals from public info for human review.</td>
            </tr>
          </tbody>
        </table>
        <br />
        <sub>Internal company code and customer data stay private. Everything above is high-level.</sub>
      </details>
    </td>
  </tr>
</table>

---

<h2 id="stack">Stack</h2>

<p align="center">
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=python,bash,postgres,sqlite,linux,debian,ubuntu,docker,terraform,gcp,azure,git,github,vscode&perline=7&theme=dark" alt="Tech stack icons" />
  </a>
</p>

<table>
  <tr>
    <td width="100%">
      <details>
        <summary><strong>🧰 Full tool breakdown across data, cloud &amp; systems</strong> <code>Click to expand</code><br /><sub>From DuckDB, dbt Core, and scikit-learn to Terraform, Azure, GCP, Bash, and TCP/IP.</sub></summary>
        <br />
        <ul>
          <li><strong>Data &amp; ML:</strong> Python, pandas, scikit-learn, SQL, DuckDB, SQLite, dbt Core, Excel, Power BI, Tableau, ArcGIS.</li>
          <li><strong>Cloud &amp; infra:</strong> Google Cloud (Compute Engine, BigQuery, Cloud Storage), Azure (Event Hubs, Functions, ADLS Gen2, Data Factory, Key Vault, SQL), Terraform, Docker, GitHub Actions.</li>
          <li><strong>Systems &amp; networking:</strong> Linux (Mint, Ubuntu, Debian), Bash, PowerShell, VirtualBox, TCP/IP, DNS, SSH, firewall rules, load balancing.</li>
        </ul>
      </details>
    </td>
  </tr>
</table>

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

<table>
  <tr>
    <td width="100%">
      <details>
        <summary><strong>📜 All 10 credentials, certificate gallery &amp; CSUSB coursework</strong> <code>Click to expand</code><br /><sub>Google Cloud, Linux Foundation (LFS101/158/162, LFC108), Cisco, Esri, PMI, plus 5 certificate previews.</sub></summary>
        <br />
        <table>
          <thead>
            <tr>
              <th align="left">Provider</th>
              <th align="left">Completed credentials and training</th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <td><strong>Google Cloud</strong></td>
              <td>Data Analytics Certificate (5-course program); Cloud Computing Fundamentals; <a href="https://github.com/user-attachments/assets/8a96e352-6248-4c5a-8c3b-849d9cdff489">Introduction to Generative AI</a></td>
            </tr>
            <tr>
              <td><strong>Linux Foundation</strong></td>
              <td><a href="https://github.com/user-attachments/assets/c5f56d6c-e14d-4681-9fa2-6d8f12dbc926">Introduction to Linux (LFS101)</a>; <a href="https://github.com/user-attachments/assets/b73206f6-61c0-4ecf-aaeb-2f78cfc5f5b6">Introduction to Kubernetes (LFS158)</a>; <a href="https://github.com/user-attachments/assets/5b1776ff-33ef-45b5-b16c-44146c6008f6">Introduction to DevOps and Site Reliability Engineering (LFS162)</a>; <a href="https://github.com/user-attachments/assets/f5949bb3-2cea-4d0b-b2be-0042b2ff8283">Cybersecurity Essentials (LFC108)</a></td>
            </tr>
            <tr>
              <td><strong>Cisco Networking Academy</strong></td>
              <td><a href="https://github.com/user-attachments/assets/b9b80cd5-f4e2-41ff-8baa-9cbf7258214f">Networking Basics</a>, verified badge</td>
            </tr>
            <tr>
              <td><strong>Esri</strong></td>
              <td><a href="https://github.com/user-attachments/assets/8c998227-174e-476a-8cb7-549c5e0ace71">Spatial Data Science: The New Frontier in Analytics</a>, 6-week MOOC</td>
            </tr>
            <tr>
              <td><strong>PMI</strong></td>
              <td>Kickoff Badge</td>
            </tr>
          </tbody>
        </table>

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
    </td>
  </tr>
</table>

<table>
  <tr>
    <td width="100%">
      <details>
        <summary><strong>🚀 Build roadmap: 4 shipped, 3 up next</strong> <code>Click to expand</code><br /><sub>See what's already built locally with Docker, CI, and Terraform vs what's deploying next.</sub></summary>
        <br />
        <ul>
          <li>✅ Publish a documented Python automation project</li>
          <li>✅ Build a Python and SQL pipeline with data-quality checks (local, Medallion ELT)</li>
          <li>✅ Containerize a streaming pipeline with Docker (local, FHIR DLQ)</li>
          <li>✅ Add GitHub Actions CI and Terraform IaC</li>
          <li>⬜ Push both Azure healthcare pipelines to public GitHub repos</li>
          <li>⬜ Deploy an end-to-end pipeline into Google Cloud and BigQuery</li>
          <li>⬜ Hook up live monitoring alerts against deployed cloud runs</li>
        </ul>

      </details>
    </td>
  </tr>
</table>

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
  Always happy to talk Linux, data pipelines, or a small script that saved someone an afternoon.
</p>

<p align="center">
  <img width="100%" alt="Footer wave" src="https://capsule-render.vercel.app/api?type=waving&color=0:45475a,100:1e1e2e&height=95&section=footer" />
</p>
