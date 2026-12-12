<img src="assets/banner.svg" width="100%" alt="Colin K Thomas. Backend and AI engineer. Final-year CS at VIT.">

CS at VIT Chennai, class of 2027 · India · [LinkedIn](https://www.linkedin.com/in/colin-k-thomas)

I build backend systems and AI apps in Python, test them hard and put them online. I like finding out what breaks.

**Open to software internships (backend / AI) from January 2027.**

<table>
<tr>
<td width="50%" valign="top">
<a href="https://robot-fleet-platform.vercel.app"><img src="assets/screens/fleetops.jpg" alt="FleetOps dashboard with fleet status, alarms and robots on the map"></a>

**[FleetOps](https://github.com/colin-110/robot-fleet-platform)**: real-time fleet monitoring and control. FastAPI, MQTT, TimescaleDB, React.

- 0 readings lost when the robot, API and broker were killed with `kill -9` mid-stream
- 1,000 simulated robots on one API process, at 35% of one CPU core
- 55% fewer network messages: robots only send what the server can't predict

**[Open the live fleet →](https://robot-fleet-platform.vercel.app)** <sub>login is pre-filled</sub>
</td>
<td width="50%" valign="top">
<a href="https://lumen-three-nu.vercel.app"><img src="assets/screens/lumen.jpg" alt="Lumen comparing an invoice with a services agreement, with citations"></a>

**[Lumen](https://github.com/colin-110/lumen)**: ask questions about contracts and invoices. Every answer cites its source. FastAPI, Qdrant, PostgreSQL, Celery, AWS.

- Hybrid search (BM25 + vectors, reranked): right passage in the top 10 for 22 of 22 test questions
- Flags any number in an answer that its cited passage doesn't contain, with no extra model call

**[Ask it something →](https://lumen-three-nu.vercel.app)** <sub>login is pre-filled</sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://meeting-summarizer-recorder.vercel.app"><img src="assets/screens/meeting-summarizer.jpg" alt="Meeting Summarizer upload and record page"></a>

**[Meeting Summarizer](https://github.com/colin-110/meeting-summarizer)**: record a meeting in your browser and get a transcript, summary and action items. FastAPI, MongoDB, Redis, LangChain.

- Notes ready 14.8 s after you press Stop, instead of 65.7 s
- Redis job queue where every job ran exactly once with 4 workers racing in tests

**[Record something →](https://meeting-summarizer-recorder.vercel.app)** <sub>no account needed</sub>
</td>
<td width="50%" valign="top">
<a href="https://github.com/colin-110/linux-cru#installation"><img src="https://raw.githubusercontent.com/colin-110/linux-cru/main/docs/images/main-window.png" alt="linuxcru main window with a 96 Hz mode added"></a>

**[linuxcru](https://github.com/colin-110/linux-cru)**: custom refresh rates on Linux. Runs my 60 Hz laptop panel at 96 Hz on Wayland and X11. CI fails below 90% test coverage.

**[Install it →](https://github.com/colin-110/linux-cru#installation)** <sub>one pipx command</sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://drive.google.com/file/d/11Ns9VgLIaBC0U2QHDBuwt0iK0OEf-YCN/view?usp=drive_link"><img src="assets/screens/fkl-relationships.jpg" alt="Relationships tab: facts from an earnings presentation flagged as likely contradictions, each linked to its source page"></a>

**[Fact Knowledge Layer](https://github.com/colin-110/fact-knowledge-layer)**: pulls facts out of PDFs with page-level evidence and catches reports that contradict each other.

**[Watch the demo →](https://drive.google.com/file/d/11Ns9VgLIaBC0U2QHDBuwt0iK0OEf-YCN/view?usp=drive_link)**
</td>
<td width="50%" valign="top">
<a href="https://colin-110-papercut.vercel.app"><img src="assets/screens/papercut.jpg" alt="Papercut photo to PDF converter"></a>

**[Papercut](https://github.com/colin-110/papercut)**: photos to PDF and back, in your browser. Nothing gets uploaded.

**[Convert a photo →](https://colin-110-papercut.vercel.app)** <sub>no account needed</sub>
</td>
</tr>
</table>

### Also

- **Water hyacinth boat**: finds water hyacinth with a camera and collects it from ponds. Designed, built and programmed solo; ₹30,000 college funding. Code private while a patent application is prepared.
- [Job tracker](https://github.com/colin-110/job_tracker): applications by status, with JWT login. Flask, SQLite, React
- [NeetCode sync checker](https://github.com/colin-110/neetcode_leetcode_syncer): Chrome extension for problems ticked on NeetCode but not solved on LeetCode
- [Algal bloom forecasting](https://github.com/colin-110/hab_project_ml) · [Intrusion detection](https://github.com/colin-110/Hybrid_IDS_ml_crypto) · [Self-levelling platform](https://github.com/colin-110/esp32-self-levelling-platform)

### Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-087EA4?style=flat-square&logo=react&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![MQTT](https://img.shields.io/badge/MQTT-660066?style=flat-square&logo=mqtt&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-2E7D6B?style=flat-square&logo=langchain&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-FF9900?style=flat-square)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
