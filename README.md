<div align="center">

<img src="./assets/banner.svg" width="100%" alt="Jayesh Patil — terminal banner" />

<br/>

<a href="https://www.linkedin.com/in/YOUR-LINKEDIN/">
  <img src="https://img.shields.io/badge/LinkedIn-0a192f?style=flat-square&logo=linkedin&logoColor=64ffda" />
</a>
<a href="mailto:YOUR-EMAIL@example.com">
  <img src="https://img.shields.io/badge/Email-0a192f?style=flat-square&logo=gmail&logoColor=64ffda" />
</a>
<a href="https://your-portfolio-link.com">
  <img src="https://img.shields.io/badge/Portfolio-0a192f?style=flat-square&logo=firefox&logoColor=64ffda" />
</a>

</div>

<br/>

## `01` About

I'm a BCA graduate from Dhule, Maharashtra, spending this year turning theory into infrastructure I've actually broken and fixed myself. I started on the web side — MERN stack, Node, Express — and I'm now building toward Cloud & DevOps, because I like the layer of the stack where things either stay up or they don't.

Right now that means:

- Learning **Linux internals**, not just commands — filesystems, permissions, processes
- Working through **AWS core services** toward the CLF-C02 and SAA-C03 certifications
- Writing **Bash automation** that has to survive edge cases, not just the happy path
- Documenting everything in public, including the parts that didn't work the first time

I'm not chasing a wall of badges. Everything below is either shipped, in progress, or an honest "not yet."

<br/>

## `02` Currently Building

**Automated EC2 Backup System** — a Bash + cron + AWS CLI pipeline that snapshots EC2 volumes to S3 on a schedule, with IAM scoped to least privilege and cleanup logic so it doesn't quietly run up a bill. In progress, built in public, phase by phase.

```
Phase 1  Requirements & architecture         ✅
Phase 2  IAM role & least-privilege policy    ✅
Phase 3  S3 bucket + lifecycle rules          ✅
Phase 4  Core backup script (bash)            🔄
Phase 5  Cron scheduling                      ⬜
Phase 6  Error handling & logging             ⬜
Phase 7  Retention & cleanup logic            ⬜
Phase 8  Alerting (SNS)                       ⬜
Phase 9  Documentation                        ⬜
Phase 10 Cost + security review               ⬜
```

<br/>

## `03` Skills

**Cloud**

![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazon-aws&logoColor=64ffda)

**Operating Systems**

![Linux](https://img.shields.io/badge/Linux-0a192f?style=flat-square&logo=linux&logoColor=64ffda)
![Ubuntu](https://img.shields.io/badge/Ubuntu-0a192f?style=flat-square&logo=ubuntu&logoColor=64ffda)

**Version Control**

![Git](https://img.shields.io/badge/Git-0a192f?style=flat-square&logo=git&logoColor=64ffda)
![GitHub](https://img.shields.io/badge/GitHub-0a192f?style=flat-square&logo=github&logoColor=64ffda)

**Containers** *(learning)*

![Docker](https://img.shields.io/badge/Docker-0a192f?style=flat-square&logo=docker&logoColor=64ffda)
![Kubernetes](https://img.shields.io/badge/Kubernetes-0a192f?style=flat-square&logo=kubernetes&logoColor=64ffda)

**Languages & Scripting**

![Bash](https://img.shields.io/badge/Bash-0a192f?style=flat-square&logo=gnubash&logoColor=64ffda)
![JavaScript](https://img.shields.io/badge/JavaScript-0a192f?style=flat-square&logo=javascript&logoColor=64ffda)
![Node.js](https://img.shields.io/badge/Node.js-0a192f?style=flat-square&logo=node.js&logoColor=64ffda)

**Networking**

![SSH](https://img.shields.io/badge/SSH-0a192f?style=flat-square&logo=openssh&logoColor=64ffda)
![DNS/TCP-IP](https://img.shields.io/badge/TCP--IP%20%7C%20DNS-0a192f?style=flat-square&logo=cisco&logoColor=64ffda)

**Tools**

![VS Code](https://img.shields.io/badge/VS%20Code-0a192f?style=flat-square&logo=visualstudiocode&logoColor=64ffda)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-0a192f?style=flat-square&logo=githubactions&logoColor=64ffda)

<br/>

## `04` Roadmap

```mermaid
flowchart TD
    A[Linux Fundamentals] --> B[Networking Basics]
    B --> C[AWS Core Services]
    C --> D[Shell Scripting & Automation]
    D --> E[Git & GitHub Workflows]
    E --> F[Docker]
    F --> G[Kubernetes]
    G --> H[Terraform]
    H --> I[CI/CD — GitHub Actions / Jenkins]
    I --> J[Monitoring & Observability]
    J --> K((Cloud / DevOps Engineer))

    style A fill:#0a192f,stroke:#64ffda,color:#ccd6f6
    style B fill:#0a192f,stroke:#64ffda,color:#ccd6f6
    style C fill:#0a192f,stroke:#64ffda,color:#ccd6f6
    style D fill:#0a192f,stroke:#64ffda,color:#ccd6f6
    style E fill:#0a192f,stroke:#64ffda,color:#ccd6f6
    style F fill:#112240,stroke:#8892b0,color:#8892b0
    style G fill:#112240,stroke:#8892b0,color:#8892b0
    style H fill:#112240,stroke:#8892b0,color:#8892b0
    style I fill:#112240,stroke:#8892b0,color:#8892b0
    style J fill:#112240,stroke:#8892b0,color:#8892b0
    style K fill:#64ffda,stroke:#0a192f,color:#0a192f
```

*Filled nodes = in progress or completed. Outlined nodes = ahead on the path. Rendered automatically by GitHub — no image dependency, and it updates by editing text, not redrawing a diagram.*

<br/>

## `05` Featured Projects

<table>
<tr>
<td width="50%" valign="top">

### Smart Task Manager

A task management app built to practice full-stack fundamentals end to end.

**Stack:** MERN (MongoDB, Express, React, Node.js)

**Features**
- CRUD task operations with persistent storage
- User-scoped task lists
- REST API design

**Next up**
- Auth (JWT)
- Deployment pipeline (this repo will likely be the first thing the CI/CD phase of the roadmap targets)

[`Repository →`](https://github.com/JayeshP031/REPLACE-WITH-REPO-NAME) · `Live demo: not yet deployed`

</td>
<td width="50%" valign="top">

### Automated EC2 Backup System

Infra-focused resume project — scheduled EC2 → S3 backups with least-privilege IAM.

**Stack:** Bash, AWS CLI, cron, S3, IAM

**Features**
- Scripted, repeatable backup process (no manual snapshots)
- IAM policy scoped to only what the script needs
- Lifecycle rules to control S3 storage cost

**Next up**
- SNS alerting on failure
- Log retention + cleanup automation

[`Repository →`](https://github.com/JayeshP031/REPLACE-WITH-REPO-NAME) · `Status: in progress`

</td>
</tr>
</table>

> Two projects, both real, both linked to actual code — not ten placeholder cards. More get added here as they ship, not as they're planned.

<br/>

## `06` GitHub Activity

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=JayeshP031&show_icons=true&hide_border=true&bg_color=0a192f&title_color=64ffda&icon_color=64ffda&text_color=8892b0" />
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=JayeshP031&layout=compact&hide_border=true&bg_color=0a192f&title_color=64ffda&text_color=8892b0" />

<img src="https://github-readme-streak-stats.herokuapp.com/?user=JayeshP031&hide_border=true&background=0a192f&ring=64ffda&fire=64ffda&currStreakLabel=64ffda&stroke=112240&sideLabels=8892b0&currStreakNum=ccd6f6&sideNums=ccd6f6&dates=8892b0" />

</div>

<br/>

## `07` Certifications

<table>
<tr>
<th>Certification</th><th>Status</th>
</tr>
<tr><td>AWS Certified Cloud Practitioner (CLF-C02)</td><td>🔄 Studying — Month 2 target</td></tr>
<tr><td>AWS Certified Solutions Architect – Associate (SAA-C03)</td><td>⬜ Planned</td></tr>
<tr><td>Linux (LFCS or equivalent)</td><td>⬜ Planned</td></tr>
<tr><td>HashiCorp Terraform Associate</td><td>⬜ Planned</td></tr>
</table>

*No certifications yet — and the profile says so, rather than papering over it with a badge wall. A "studying" status with a real target date reads as more credible to anyone technical than an empty badge row.*

<br/>

## `08` Goals for 2026

- [x] Linux fundamentals — filesystem, permissions, shell
- [ ] AWS Certified Cloud Practitioner
- [ ] AWS Certified Solutions Architect – Associate
- [ ] Ship the EC2 Backup System end to end
- [ ] Docker — containerize an existing project
- [ ] Kubernetes fundamentals
- [ ] Terraform — one project provisioned as code
- [ ] GitHub Actions — CI/CD on at least two repos
- [ ] One open-source contribution (real PR, not a typo fix)
- [ ] Land a first Cloud / DevOps role

<br/>

## `09` Connect

<div align="center">

[![GitHub](https://img.shields.io/badge/GitHub-0a192f?style=for-the-badge&logo=github&logoColor=64ffda)](https://github.com/JayeshP031)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0a192f?style=for-the-badge&logo=linkedin&logoColor=64ffda)](https://www.linkedin.com/in/jayesh-patil-772332288/)

[![Email](https://img.shields.io/badge/Email-0a192f?style=for-the-badge&logo=gmail&logoColor=64ffda)](mailto:jayesh.patil0118@gmail.com)

[![Portfolio](https://img.shields.io/badge/Portfolio-0a192f?style=for-the-badge&logo=firefox&logoColor=64ffda)](https://jayeshp031.github.io)

</div>

<br/>

<div align="center">
<sub>Built and maintained by <a href="https://github.com/JayeshP031">@JayeshP031</a> — last structural update: see commit history, not a badge.</sub>
</div>
