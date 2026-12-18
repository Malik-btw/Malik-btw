<p align="center">
  <img width="100%" alt="Malik Snell: Cloud Engineering and Data Engineering" src="https://capsule-render.vercel.app/api?type=waving&color=0:1e1e2e,100:45475a&height=210&section=header&text=Malik%20Snell&fontSize=48&fontColor=cdd6f4&fontAlignY=36&desc=Data%20Pipelines%20%7C%20Linux%20Systems%20%7C%20Cloud%20Infrastructure&descSize=17&descAlignY=60" />
</p>

<p align="center">
  <strong>I fix broken things, automate the boring parts, and build data pipelines that stay upright.</strong><br />
  Computer Systems @ CSUSB · Data Science Minor · May 2028
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/malik-snell/"><img alt="Connect on LinkedIn" src="https://img.shields.io/badge/LinkedIn-Connect-89b4fa?style=for-the-badge&labelColor=1e1e2e" /></a>
  <a href="mailto:Malik.snell2006@gmail.com"><img alt="Email Malik" src="https://img.shields.io/badge/Email-Say_hi-cba6f7?style=for-the-badge&labelColor=1e1e2e&logo=gmail&logoColor=cdd6f4" /></a>
  <a href="https://github.com/Malik-btw?tab=repositories"><img alt="Browse my projects" src="https://img.shields.io/badge/GitHub-Repos-a6e3a1?style=for-the-badge&labelColor=1e1e2e&logo=github&logoColor=cdd6f4" /></a>
</p>

```text
malik@mint ~ $ cat whoami.txt
name       : Malik Snell (California)
school     : Cal State San Bernardino (Systems Admin + Data Science, May 2028)
day job    : Technical Sales Intern at Johnson Controls (Data Automation & Sales Ops)
side quest : Repairing student phones & laptops (30+ devices so far)
daily box  : Linux Mint, Kitty, btop, Bash, Python
current vow: Anything BUT learning C++
```

## About me

It started with a dead PS4 controller. I wanted to know why it stopped working, cracked it open, and fixed it. That habit turned into repairing 30+ student phones and laptops (mostly iPhone and Google Pixel screens and batteries), running Linux Mint on a dedicated machine, and writing scripts whenever a manual process annoyed me twice.

At **Johnson Controls**, I build Python and Excel tools for a sales team across Riverside and San Diego. Watching coworkers rely on something I put together is what pulled me toward data engineering. I like the plumbing: pulling messy records in, catching bad rows before they poison a dashboard, and keeping the cloud infrastructure affordable.

I also test AI coding tools out in the open. I wrote a [file organizer](#linux-file-organizer) as a deliberate "vibe coding" experiment, then audited every edge case myself. Fast output is fun, but I still want to understand every line before it touches real files.

## What I'm into

- **Data engineering & bad-row defense.** Idempotent runs, SHA-256 manifests, quarantine tables, and SQL checks that catch garbage data early.
- **Linux tinkering.** Daily driving Mint, spinning up Debian and Ubuntu boxes, automating Kitty workspaces with `wmctrl`, and reading `btop` for fun (probably too often).
- **Cloud infrastructure on a student budget.** Terraform IaC, least-privilege IAM, and $10 / $25 / $50 cost guards so a forgotten resource doesn't eat my credits.
- **Hardware teardown & right-to-repair.** Isolating whether a dead laptop or phone has a hardware fault or a software one, then explaining the fix in plain English.
- **Music & audio analytics.** I trained a model on 90,920 Spotify tracks just to see how much artist history beats audio vibe when predicting a hit.
- **Cybersecurity & practical AI.** Mentee at the CSUSB Center for Cyber and AI. Mostly interested in how systems break and how to harden them before someone proves me wrong.

## Projects

### Data & cloud engineering

#### Azure FHIR Streaming & Dead-Letter Queue Pipeline *(local build, pushing soon)*
`Python` · `SQLite` · `Docker` · `Azure Event Hubs` · `Functions v2` · `ADLS Gen2` · `Terraform` · `GitHub Actions`

A local-first streaming engine for hospital bedside telemetry (`Observation` and `Encounter` events). You can run the whole simulation offline with zero cloud credentials, then swap in Azure Event Hubs, Functions v2 (Python 3.12), and ADLS Gen2 when ready.

- Validates physiological bounds (it'll catch and quarantine an impossible `spo2_pct` of `108.5%`) and routes bad or expired late events to a structured DLQ (`dlq_events.jsonl`).
- Deduplicates by `event_id` in SQLite, tracks stream watermarks, aggregates 5-minute tumbling windows, and fires clinical alerts (`HYPOXIA_CRITICAL`, `TACHYCARDIA`, `HYPOTENSION`, `SIRS_RISK`).
- Ships with a `Dockerfile`, `ruff` + `pytest` + `terraform validate` CI, Managed Identity RBAC, and `$10 / $25 / $50` Azure budget alerts.

#### Azure Healthcare Medallion ELT *(local build, pushing soon)*
`Python` · `SQL` · `DuckDB` · `SQLite` · `dbt Core` · `ADLS Gen2` · `Azure Data Factory` · `Terraform`

A Bronze / Silver / Gold + Quarantine pipeline for hospital, encounter, and claim records. Re-running the same date and payload skips duplicate work automatically thanks to SHA-256 checksums in `_manifest.json`.

- Routes contract failures (negative claims, `discharge_date < admission_date`, invalid CMS ratings outside `1..5`) into `quarantine/` with `error_code` and `raw_payload`.
- Builds a dimensional Star Schema (`dim_provider`, `dim_diagnosis`, `dim_date`, `fct_encounters_claims`, `mart_readmission_risk`) in both SQLite/DuckDB and dbt Core.
- Enforces automated row-count reconciliation (`bronze == valid_silver + quarantined`) plus Terraform IaC tuned for a $100 student voucher (est. `~$6` to `$10/mo`, with a one-command destroy script).

#### GCP Network Load Balancer Deployment *(cloud lab, 2026)*
`Google Cloud` · `Compute Engine` · `Debian` · `gcloud` · `SSH`

Deployed 3 Debian Compute Engine VMs behind a Google Cloud network load balancer, configured firewall rules and permissions, and used `curl` to verify request distribution across all 3 instances.

---

### Public repos & experiments

#### [Spotify Track Popularity Predictor](https://github.com/Malik-btw/spotify-popularity-predictive-model)
`Python` · `scikit-learn` · `pandas`

Predicts a song's Spotify popularity (`0` to `100`) using **90,920 real tracks** across **114 genres** after stripping duplicate entries and broken `0ms` tracks.

- Used `HistGradientBoostingRegressor` with `GroupShuffleSplit` so no song ID leaked between training and test sets.
- Hit **9.75 MAE** and **15.54 RMSE** on unseen tracks (guessing the average every time puts RMSE around `22.3`).
- Turns out the artist's track record matters way more than tempo or danceability. I also wrote a plain-English README so non-ML readers can actually follow along.

#### [Linux File Organizer](https://github.com/Malik-btw/File-Organizer-Script-MintOS-)
`Python (stdlib)` · `Linux` · `SHA-256`

A preview-first CLI that sorts loose files in `~/Downloads`, leaves existing project folders alone, and flags duplicate files and matching directories using SHA-256 content hashes.

- Uses same-filesystem hard links (link, verify, then unlink original) instead of copy-and-delete so files won't vanish or blow up disk space on a nearly full drive.
- Never overwrites collisions (`report (2).pdf`), handles compound extensions like `.tar.gz`, and skips symlinks and incomplete downloads.
- Includes an honest writeup of how I used AI during the refactor and what I checked myself before trusting the script.

#### [AI Route Search](https://github.com/Malik-btw/AI-Programming-Project)
`Python` · `heapq` · `Graph Search`

An Intro to AI project implementing uniform-cost search (`find_route.py`) over weighted city maps using a min-heap priority queue and cycle checks per path. Handles unreachable destinations and same-city queries cleanly. (My `readme.txt` in that repo is still a time capsule from my first month on Linux Mint.)

#### Linux Workspace Automation *(2026)*
`Bash` · `Linux Mint` · `Kitty` · `wmctrl`

A Bash script that launches and arranges 4 named Kitty terminal workspaces (failed processes, running processes, project files, and `btop`), detects existing processes to prevent duplicate windows, and controls placement with `wmctrl`.

#### Interactive Data Structure Explorer *(2025)*
`Python`

An interactive Python tool for storing, inserting, deleting, and traversing up to 200 elements. Tested empty-list and full-capacity edge cases to verify predictable behavior at common failure points.

---

### Data automation at Johnson Controls

| Project | What it did |
| --- | --- |
| **Prospect-filtering pipeline** | Cleaned, validated, and classified **569** regional business records with Python and pandas into **110** qualified prospects and **102** matched security-sales accounts. |
| **ZIP-code & territory tools** | Built repeatable Excel and Python tools with automated rep mapping, validation checks, color-coded outputs, and plain-language instructions for nontechnical coworkers. |
| **CRM & vendor data quality** | Reconciled customer records across Salesforce, Power BI, and Mastermind, and built a centralized vendor partner directory. |
| **Account-monitoring prototype** | Separated research and audit steps to flag possible acquisitions, ownership changes, and bankruptcy signals from public info for human review. |

<sub>Internal company code and customer data aren't published here. Everything above is described at a high level.</sub>

## Stack & tools

<p>
  <img alt="Python" src="https://img.shields.io/badge/Python-1e1e2e?style=for-the-badge&logo=python&logoColor=89b4fa" />
  <img alt="SQL" src="https://img.shields.io/badge/SQL-1e1e2e?style=for-the-badge&logo=postgresql&logoColor=89dceb" />
  <img alt="DuckDB" src="https://img.shields.io/badge/DuckDB-1e1e2e?style=for-the-badge&logo=duckdb&logoColor=f9e2af" />
  <img alt="pandas" src="https://img.shields.io/badge/pandas-1e1e2e?style=for-the-badge&logo=pandas&logoColor=cba6f7" />
  <img alt="dbt" src="https://img.shields.io/badge/dbt-1e1e2e?style=for-the-badge&logo=dbt&logoColor=fab387" />
  <img alt="Linux" src="https://img.shields.io/badge/Linux-1e1e2e?style=for-the-badge&logo=linux&logoColor=f9e2af" />
  <img alt="Bash" src="https://img.shields.io/badge/Bash-1e1e2e?style=for-the-badge&logo=gnubash&logoColor=a6e3a1" />
  <img alt="Docker" src="https://img.shields.io/badge/Docker-1e1e2e?style=for-the-badge&logo=docker&logoColor=89b4fa" />
  <img alt="Terraform" src="https://img.shields.io/badge/Terraform-1e1e2e?style=for-the-badge&logo=terraform&logoColor=cba6f7" />
  <img alt="Google Cloud" src="https://img.shields.io/badge/Google_Cloud-1e1e2e?style=for-the-badge&logo=googlecloud&logoColor=89dceb" />
  <img alt="Azure" src="https://img.shields.io/badge/Azure-1e1e2e?style=for-the-badge&logo=microsoftazure&logoColor=89b4fa" />
  <img alt="Git" src="https://img.shields.io/badge/Git-1e1e2e?style=for-the-badge&logo=git&logoColor=fab387" />
</p>

**Data & ML:** Python, pandas, scikit-learn, SQL, DuckDB, SQLite, dbt Core, Excel, Power BI, Tableau, ArcGIS.  
**Cloud & infra:** Google Cloud (Compute Engine, BigQuery, Cloud Storage), Azure (Event Hubs, Functions, ADLS Gen2, Data Factory, Key Vault, SQL), Terraform, Docker, GitHub Actions.  
**Systems & networking:** Linux (Mint, Ubuntu, Debian), Bash, PowerShell, VirtualBox, TCP/IP, DNS, SSH, firewall rules, load balancing.

## Certifications & learning

<table>
  <tr>
    <td align="center" width="50%">
      <a href="https://github.com/user-attachments/assets/b9b80cd5-f4e2-41ff-8baa-9cbf7258214f"><img src="https://github.com/user-attachments/assets/da23aff6-07fa-4c8a-8459-6bef62ba59f4" height="130" alt="Cisco Networking Academy verified Networking Basics badge" /></a><br />
      <strong>Cisco Networking Basics</strong><br />
      <sub>Issued November 30, 2026</sub>
    </td>
    <td align="center" width="50%">
      <a href="https://github.com/user-attachments/assets/8a96e352-6248-4c5a-8c3b-849d9cdff489"><img src="https://github.com/user-attachments/assets/8a96e352-6248-4c5a-8c3b-849d9cdff489" height="130" alt="Google Cloud Introduction to Generative AI completion badge" /></a><br />
      <strong>Google Cloud: Introduction to Generative AI</strong><br />
      <sub>Course completion badge</sub>
    </td>
  </tr>
</table>

| Provider | Completed credentials and training |
| --- | --- |
| **Google Cloud** | Data Analytics Certificate (5-course program); Cloud Computing Fundamentals; [Introduction to Generative AI](https://github.com/user-attachments/assets/8a96e352-6248-4c5a-8c3b-849d9cdff489) |
| **Linux Foundation** | [Introduction to Linux (LFS101)](https://github.com/user-attachments/assets/c5f56d6c-e14d-4681-9fa2-6d8f12dbc926); [Introduction to Kubernetes (LFS158)](https://github.com/user-attachments/assets/b73206f6-61c0-4ecf-aaeb-2f78cfc5f5b6); [Introduction to DevOps and Site Reliability Engineering (LFS162)](https://github.com/user-attachments/assets/5b1776ff-33ef-45b5-b16c-44146c6008f6); [Cybersecurity Essentials (LFC108)](https://github.com/user-attachments/assets/f5949bb3-2cea-4d0b-b2be-0042b2ff8283) |
| **Cisco Networking Academy** | [Networking Basics](https://github.com/user-attachments/assets/b9b80cd5-f4e2-41ff-8baa-9cbf7258214f), verified badge |
| **Esri** | [Spatial Data Science: The New Frontier in Analytics](https://github.com/user-attachments/assets/8c998227-174e-476a-8cb7-549c5e0ace71), 6-week MOOC |
| **PMI** | Kickoff Badge |

<details>
<summary><strong>View more certificate previews</strong></summary>
<br />
<table>
  <tr>
    <td align="center" width="50%"><a href="https://github.com/user-attachments/assets/c5f56d6c-e14d-4681-9fa2-6d8f12dbc926"><img src="https://github.com/user-attachments/assets/c5f56d6c-e14d-4681-9fa2-6d8f12dbc926" width="300" alt="Introduction to Linux certificate" /></a><br /><strong>Introduction to Linux</strong></td>
    <td align="center" width="50%"><a href="https://github.com/user-attachments/assets/b73206f6-61c0-4ecf-aaeb-2f78cfc5f5b6"><img src="https://github.com/user-attachments/assets/b73206f6-61c0-4ecf-aaeb-2f78cfc5f5b6" width="300" alt="Introduction to Kubernetes certificate" /></a><br /><strong>Introduction to Kubernetes</strong></td>
  </tr>
  <tr>
    <td align="center" width="50%"><a href="https://github.com/user-attachments/assets/f5949bb3-2cea-4d0b-b2be-0042b2ff8283"><img src="https://github.com/user-attachments/assets/f5949bb3-2cea-4d0b-b2be-0042b2ff8283" width="300" alt="Cybersecurity Essentials certificate" /></a><br /><strong>Cybersecurity Essentials</strong></td>
    <td align="center" width="50%"><a href="https://github.com/user-attachments/assets/8c998227-174e-476a-8cb7-549c5e0ace71"><img src="https://github.com/user-attachments/assets/8c998227-174e-476a-8cb7-549c5e0ace71" width="300" alt="Spatial Data Science certificate" /></a><br /><strong>Spatial Data Science</strong></td>
  </tr>
  <tr>
    <td align="center" colspan="2"><a href="https://github.com/user-attachments/assets/5b1776ff-33ef-45b5-b16c-44146c6008f6"><img src="https://github.com/user-attachments/assets/5b1776ff-33ef-45b5-b16c-44146c6008f6" width="300" alt="Introduction to DevOps and Site Reliability Engineering certificate" /></a><br /><strong>Introduction to DevOps and Site Reliability Engineering</strong></td>
  </tr>
</table>

Click a preview or course title to view the full-size certificate.

</details>

**Coursework:** Systems Administration I, Operating Systems, Digital Logic, Introduction to Artificial Intelligence, Computer Science II, Introduction to Data Science and Lab, Statistics with Applications, Discrete Mathematics.  
**Campus:** Mentee, CSUSB Center for Cyber and AI.

## Roadmap

- [x] Publish a documented Python automation project
- [x] Build a Python and SQL data pipeline with data-quality checks (local, Medallion ELT)
- [x] Containerize a streaming pipeline with Docker (local, FHIR DLQ)
- [x] Add GitHub Actions CI and Terraform IaC
- [ ] Push both Azure healthcare pipelines to public GitHub repos
- [ ] Deploy an end-to-end pipeline into Google Cloud and BigQuery
- [ ] Hook up live monitoring alerts against deployed cloud runs

## GitHub activity

<p align="center">
  <a href="https://github.com/Malik-btw?tab=overview">
    <img width="49%" alt="Malik-btw GitHub statistics" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=Malik-btw&theme=tokyonight" />
  </a>
  <a href="https://github.com/Malik-btw?tab=repositories">
    <img width="49%" alt="Languages across my public repositories" src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=Malik-btw&theme=tokyonight" />
  </a>
</p>

<p align="center"><sub>Public GitHub activity is only part of the picture. Internship code and local cloud builds aren't all mirrored here yet.</sub></p>

<p align="center">
  <strong>Open to Summer 2027 internships in cloud engineering and data engineering.</strong><br />
  Always happy to talk Linux, broken hardware, or a small script that saved someone an afternoon.
</p>

<p align="center">
  <img width="100%" alt="Footer wave" src="https://capsule-render.vercel.app/api?type=waving&color=0:45475a,100:1e1e2e&height=100&section=footer" />
</p>
