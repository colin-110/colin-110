<img src="assets/banner.svg" width="100%" alt="Colin K Thomas. Backend and AI engineer. Final-year CS at VIT.">

I like building systems that keep working when things break, and AI that has to show where its answers come from. Almost everything below has a live demo. Click around and try to break it.

**Now** · looking for a backend / AI internship from January 2027 · building an app for a small meat shop near home, in English and Malayalam

[LinkedIn](https://www.linkedin.com/in/colin-k-thomas) · [LeetCode](https://leetcode.com/u/OKTRBpaERN/)

<table>
<tr>
<td width="50%" valign="top">
<a href="https://robot-fleet-platform.vercel.app"><img src="assets/screens/fleetops.jpg" alt="FleetOps dashboard with fleet status, alarms and robots on the map"></a>

**[FleetOps](https://github.com/colin-110/robot-fleet-platform)**: live fleet monitoring and control.<br>
0 readings lost in `kill -9` crash tests · 1,000 robots on one process · 55% less traffic

<sub>FastAPI · MQTT · TimescaleDB · React</sub>

**[Open the live fleet →](https://robot-fleet-platform.vercel.app)** <sub>login is pre-filled</sub>
</td>
<td width="50%" valign="top">
<a href="https://lumen-three-nu.vercel.app"><img src="assets/screens/lumen.jpg" alt="Lumen comparing an invoice with a services agreement, with citations"></a>

**[Lumen](https://github.com/colin-110/lumen)**: document Q&A where every answer cites its source.<br>
Right passage in the top 10 for 22/22 test questions · flags numbers its source doesn't contain

<sub>FastAPI · Qdrant · PostgreSQL · Celery · AWS</sub>

**[Ask it something →](https://lumen-three-nu.vercel.app)** <sub>login is pre-filled</sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://meeting-summarizer-recorder.vercel.app"><img src="assets/screens/meeting-summarizer.jpg" alt="Meeting Summarizer upload and record page"></a>

**[Meeting Summarizer](https://github.com/colin-110/meeting-summarizer)**: record a meeting, get a transcript, summary and action items.<br>
Notes ready 14.8 s after Stop, down from 65.7 s · every job ran exactly once with 4 racing workers

<sub>FastAPI · MongoDB · Redis · LangChain · Whisper</sub>

**[Record something →](https://meeting-summarizer-recorder.vercel.app)** <sub>no account needed</sub>
</td>
<td width="50%" valign="top">
<a href="https://github.com/colin-110/linux-cru#installation"><img src="https://raw.githubusercontent.com/colin-110/linux-cru/main/docs/images/main-window.png" alt="linuxcru main window with a 96 Hz mode added"></a>

**[linuxcru](https://github.com/colin-110/linux-cru)**: custom refresh rates on Linux.<br>
Runs a 60 Hz laptop panel at 96 Hz on Wayland and X11 · CI fails below 90% coverage

<sub>Python · Qt · pytest</sub>

**[Install it →](https://github.com/colin-110/linux-cru#installation)** <sub>one pipx command</sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://drive.google.com/file/d/11Ns9VgLIaBC0U2QHDBuwt0iK0OEf-YCN/view?usp=drive_link"><img src="assets/screens/fkl-relationships.jpg" alt="Relationships tab: facts from an earnings presentation flagged as likely contradictions, each linked to its source page"></a>

**[Fact Knowledge Layer](https://github.com/colin-110/fact-knowledge-layer)**: pulls facts out of PDFs and catches reports that contradict each other.

<sub>FastAPI · SQLite · Chroma · LLMs</sub>

**[Watch the demo →](https://drive.google.com/file/d/11Ns9VgLIaBC0U2QHDBuwt0iK0OEf-YCN/view?usp=drive_link)**
</td>
<td width="50%" valign="top">
<a href="https://colin-110-papercut.vercel.app"><img src="assets/screens/papercut.jpg" alt="Papercut photo to PDF converter"></a>

**[Papercut](https://github.com/colin-110/papercut)**: photos to PDF and back, in your browser. Nothing gets uploaded.

<sub>React · TypeScript · pdf-lib</sub>

**[Convert a photo →](https://colin-110-papercut.vercel.app)** <sub>no account needed</sub>
</td>
</tr>
</table>

### How they work

Short write-ups inside each repo, on the parts I found hardest:

- [Losing 0 readings when the robot, the server and the broker all get killed](https://github.com/colin-110/robot-fleet-platform#engineering-decisions)
- [Catching numbers an LLM answer made up, without another model call](https://github.com/colin-110/lumen#engineering-decisions)
- [A Redis job queue where every job runs exactly once](https://github.com/colin-110/meeting-summarizer#engineering-decisions)
- [Getting the Linux kernel to accept a custom display EDID](https://github.com/colin-110/linux-cru#how-it-works)

### More projects

**AI / ML** · [Algal bloom forecasting](https://github.com/colin-110/hab_project_ml) (XGBoost on satellite data) · [Hybrid intrusion detection](https://github.com/colin-110/Hybrid_IDS_ml_crypto) (Random Forest + Isolation Forest) · [RL navigation](https://github.com/colin-110/robot_learning_navigation) (Q-learning, in progress)

**Web and tools** · [Job tracker](https://github.com/colin-110/job_tracker) (Flask, JWT, React) · [NeetCode sync checker](https://github.com/colin-110/neetcode_leetcode_syncer) (Chrome extension)

**Hardware** · Water hyacinth boat: a camera-guided boat that eats pond weeds, built solo, ₹30,000 college funding (code private, patent filing in progress) · [Self-levelling platform](https://github.com/colin-110/esp32-self-levelling-platform) · [PID balancing platform](https://github.com/colin-110/mpu6050-servo-pid-controller) · [6-DOF kinematics simulator](https://github.com/colin-110/robot-kinematics-ik-simulator)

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
