<!-- Profile README for ferraz-anes: keep this file in the repo github.com/ferraz-anes/ferraz-anes -->

<h1 align="center">Hey, I'm Ferraz Anes 👋</h1>

<p align="center">
  <a href="https://git.io/typing-svg">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=36BCF7&center=true&vCenter=true&width=620&lines=Data+Science+%26+AI+Enthusiast;Full-Stack+Builder+(Python+%2B+Next.js);Turning+messy+data+into+decisions;Based+in+Algeria+%F0%9F%87%A9%F0%9F%87%BF" alt="Typing SVG" />
  </a>
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=ferraz-anes&label=Profile%20views&color=0e75b6&style=flat" alt="views" />
  <a href="https://linkedin.com/in/ferraz-anes"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:ferrazanes6@gmail.com"><img src="https://img.shields.io/badge/Email-Contact-EA4335?logo=gmail&logoColor=white" alt="Email" /></a>
</p>

---

## 🧭 Quick navigation

[About](#-about-me) · [Tech stack](#-tech-stack) · [Projects](#-featured-projects) · [Learning](#-currently-learning--practising) · [Stats](#-github-stats) · [Contact](#-lets-connect)

---

## 👨‍💻 About me

- 🎯 I build **data & AI solutions** and the **web platforms** around them, from raw data to a deployed app.
- 🇩🇿 Working in **Algeria**, where applied AI for businesses is still a young field, and I want to help change that.
- 🧪 I like **end-to-end projects**: data cleaning → modelling → API → frontend → presentation.
- 🛡️ I care about **safe-by-design systems**: role-based access, audit logs, read-only AI-generated queries, human validation.
- 🗣️ Languages: **Arabic · French · English**

<details>
<summary><b>🎲 Fun facts (click to expand)</b></summary>

<br>

- I'd rather be **guided step by step** and understand each piece than copy a full solution.
- I run **local LLMs** (built from source, no shortcuts) on a modest VM to help with debugging and data work.
- I prototype in the terminal first, UI second.
- I believe a good README is half the project 😉

</details>

---

## 🛠️ Tech stack

<details open>
<summary><b>🐍 Data & AI</b></summary>

<br>

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?logo=powerbi&logoColor=black)
![llama.cpp](https://img.shields.io/badge/llama.cpp-local%20LLMs-444?logo=meta&logoColor=white)

</details>

<details open>
<summary><b>🌐 Web & Backend</b></summary>

<br>

![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?logo=jsonwebtokens&logoColor=white)

</details>

<details open>
<summary><b>🐧 DevOps & Tools</b></summary>

<br>

![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Debian](https://img.shields.io/badge/Debian-A81D33?logo=debian&logoColor=white)
![VMware](https://img.shields.io/badge/VMware-607078?logo=vmware&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white)
![VS Code](https://img.shields.io/badge/VS%20Code-007ACC?logo=visualstudiocode&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?logo=powershell&logoColor=white)

</details>

---

## 🚀 Featured projects

> Click each project to expand its details.

<details>
<summary><b>🏫 ecolez — multi-school management platform</b> &nbsp;<img src="https://img.shields.io/badge/status-in%20progress-yellow" /></summary>

<br>

A platform for **private schools and tutoring schools in Algeria**, with separate spaces for platform admins, schools, parents, students, teachers and staff.

- 🌍 Trilingual interface (**Arabic / French / English**), switchable per user
- 🇩🇿 Data model built around the **Algerian school system** (cycles, branches, trimesters) and local geography (wilayas, dairas, communes)
- 🔑 Parents sign up by email; students log in with a **school-issued code** (no email/password needed for kids)
- 🔗 Secure parent ↔ student linking via school-controlled codes, with parent approval for tutoring enrolment

**Stack:** `Next.js` `TypeScript` `Python` `MySQL` `Docker`

</details>

<details>
<summary><b>🔐 Private community platform — members, roles & chat</b> &nbsp;<img src="https://img.shields.io/badge/repo-private-lightgrey" /> &nbsp;<img src="https://img.shields.io/badge/status-in%20progress-yellow" /></summary>

<br>

A **private, non-public web app** to manage a large community with a strict hierarchy.

- 🪜 Multi-level **role hierarchy**: members can only be added by someone above them in the chain
- 🗂️ Sectors → cells structure, member status history, dues tracking, merchandise, trips
- 💬 Role-based **group chats** (create any group and choose which roles can join)
- 📜 Full **audit log**, designed before any code was written
- 🧱 Hand-designed relational schema (16 tables), built step by step

**Stack:** `FastAPI` `MySQL (Docker)` `DbGate` `Argon2` `JWT`

</details>

<details>
<summary><b>📉 Telco customer churn prediction</b> &nbsp;<img src="https://img.shields.io/badge/status-in%20progress-yellow" /></summary>

<br>

End-to-end ML project: predict which telecom subscribers are likely to churn so operators can act early.

- 📥 Data gathering → 🔍 EDA → 🧹 preprocessing → 🤖 logistic regression → 💾 trained model
- 🖥️ Demo app hosting the model
- 🎞️ Project presentation built as an **interactive web page** (not slides)

**Stack:** `Python` `pandas` `scikit-learn` `Jupyter`

</details>

<details>
<summary><b>🏥 Messy clinic appointments — data-quality pipeline</b></summary>

<br>

A cleaning pipeline for a deliberately messy 1,000-row appointments dataset.

- 📊 Notebook + script that generates an **HTML data-quality report** *before* any cleaning
- 🔒 Raw data stays untouched; every step works on a **copy**, with one script per fix
- ✅ Each fix is verified (row counts and value distributions checked after every step)

**Stack:** `Python` `pandas` `Jupyter`

</details>

<details>
<summary><b>🧠 NL → SQL multi-model agent</b> &nbsp;<img src="https://img.shields.io/badge/status-design-blue" /></summary>

<br>

An AI agent that lets non-technical teams query their business data in plain language.

- 🧩 **Multi-model architecture**: query generation + a separate **security-validation model**
- 🛑 `SELECT`-only direct execution; anything else requires **human validation**
- ✏️ Users choose: edit the generated query, or approve direct execution

**Stack:** `Python` `LLMs` `SQL`

</details>

<details>
<summary><b>🎓 AI mentor for vocational trainees</b> &nbsp;<img src="https://img.shields.io/badge/status-concept-lightgrey" /></summary>

<br>

A platform bridging **classroom and workplace** for trainees who split their week between an institute and a company, tracking skills over time with an **AI mentor** for the on-the-job days.

</details>

<details>
<summary><b>🔥 Firewall objects → Word report tool</b></summary>

<br>

A Python automation script that parses firewall address-object CLI output and appends it to an existing Word table (name, type, value), saving hours of manual documentation.

**Stack:** `Python` `python-docx`

</details>

---

## 📚 Currently learning / practising

| Topic | Focus | Progress |
|-------|-------|----------|
| 📊 **Power BI** | Hard, professional-level business questions on retail data | ![](https://geps.dev/progress/30) |
| 🐧 **Debian (CLI only)** | Administration practice in a VMware VM, SSH from host | ![](https://geps.dev/progress/40) |
| 🤖 **Local LLMs** | Running small models with llama.cpp for coding & data help | ![](https://geps.dev/progress/50) |
| 🐍 **Python for data science** | OOP, regex, file handling, venvs | ![](https://geps.dev/progress/65) |
| ⚛️ **Next.js + TypeScript** | App Router, auth flows, i18n | ![](https://geps.dev/progress/45) |

<sub>Progress bars are just for fun; edit the numbers in the URLs to match reality.</sub>

---

## 📊 GitHub stats

<p align="center">
  <img height="170" src="https://github-readme-stats.vercel.app/api?username=ferraz-anes&show_icons=true&theme=tokyonight&hide_border=true" alt="Stats" />
  <img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=ferraz-anes&layout=compact&theme=tokyonight&hide_border=true" alt="Top languages" />
</p>

<p align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=ferraz-anes&theme=tokyonight&hide_border=true" alt="Streak" />
</p>

---

## 🤝 Let's connect

I'm open to **collaborations, internships and ideas** around data, AI and web platforms in Algeria and beyond.

<p align="center">
  <a href="https://linkedin.com/in/ferraz-anes"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="mailto:ferrazanes6@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" /></a>
  <a href="https://github.com/ferraz-anes?tab=repositories"><img src="https://img.shields.io/badge/All%20Repos-181717?style=for-the-badge&logo=github&logoColor=white" /></a>
</p>

<p align="center"><i>⭐ If something here is useful to you, a star on the repo means a lot.</i></p>
