[![Anup Kumar Jena — Backend and full-stack developer, Bengaluru, India](./assets/night.svg)](https://porfolio-anup.vercel.app/)

<p align="center">
  <a href="https://porfolio-anup.vercel.app/"><img alt="Explore my portfolio" src="https://img.shields.io/badge/PORTFOLIO-6748B7?style=for-the-badge&amp;logo=googlechrome&amp;logoColor=white"></a>
  <a href="https://porfolio-anup.vercel.app/resume.pdf"><img alt="Résumé" src="https://img.shields.io/badge/R%C3%89SUM%C3%89-29204F?style=for-the-badge&amp;logo=readthedocs&amp;logoColor=white"></a>
  <a href="https://www.linkedin.com/in/anup-kumar-jena-4419b2333/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-116979?style=for-the-badge"></a>
  <a href="mailto:jenaanupkumar824@gmail.com"><img alt="Email me" src="https://img.shields.io/badge/EMAIL-29204F?style=for-the-badge&amp;logo=gmail&amp;logoColor=white"></a>
</p>

### Hey, I’m Anup 👋

I like following a signal all the way through a system. Sometimes it starts with a water sensor and ends with a Telegram alert. Sometimes it’s an emergency report that has to hop between phones before it reaches a responder.

I’m studying **Computer Science and Engineering** at Cambridge Institute of Technology, Bengaluru (2023–2027), with a focus on IoT, cybersecurity, and blockchain.

## 🌌 Project gallery

<table>
<tr>
<td width="50%" valign="top">
<h3>📡 <a href="https://github.com/AKJenaX/RSQ">RSQ ↗</a></h3>
<a href="https://github.com/AKJenaX/RSQ"><img width="100%" src="https://raw.githubusercontent.com/AKJenaX/Porfolio/main/src/assets/rsq-command-dashboard.jpeg" alt="Emergency response dashboard"></a>
<p><strong>What if a distress call can’t get through?</strong></p>
<p>Nearby Android phones relay reports when the sender is offline. Triage runs on the phone, and responders get a shared view of incidents.</p>
<sub><b>Kotlin · ONNX Runtime · Firebase</b></sub>
</td>
<td width="50%" valign="top">
<h3>🎨 <a href="https://github.com/AKJenaX/Frame">Frame ↗</a></h3>
<a href="https://github.com/AKJenaX/Frame"><img width="100%" src="https://raw.githubusercontent.com/AKJenaX/Frame/main/docs/screenshots/studio-interface.jpg" alt="Frame creative workspace"></a>
<p><strong>Can you art-direct an image in a chat?</strong></p>
<p>Start with a brief, choose a lighting direction, then bring a result back into the conversation as a visual reference.</p>
<sub><b>TypeScript · React · Express · fal</b></sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<h3>🛡️ <a href="https://github.com/AKJenaX/DcoY">DcoY ↗</a></h3>
<a href="https://github.com/AKJenaX/DcoY"><img width="100%" src="https://raw.githubusercontent.com/AKJenaX/Porfolio/main/src/assets/dcoy-dashboard.png" alt="DcoY security dashboard"></a>
<p><strong>Where did the intruder go next?</strong></p>
<p>DcoY scores unusual activity with Isolation Forest and maps paths through honeypots so investigators can retrace a session.</p>
<sub><b>FastAPI · scikit-learn · Docker</b></sub>
</td>
<td width="50%" valign="top">
<h3>🌱 <a href="https://github.com/AKJenaX/EcoFlow">EcoFlow ↗</a></h3>
<a href="https://github.com/AKJenaX/EcoFlow"><img width="100%" src="https://raw.githubusercontent.com/AKJenaX/Porfolio/main/src/assets/ecoflow-dashboard.png" alt="EcoFlow collection route map"></a>
<p><strong>Why send a truck to an empty bin?</strong></p>
<p>Sensor readings update a live map. When bins fill up, the system recalculates collection routes with OSRM.</p>
<sub><b>Node.js · WebSockets · MySQL</b></sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<h3>🧠 <a href="https://github.com/AKJenaX/TaskMesh">TaskMesh ↗</a></h3>
<a href="https://github.com/AKJenaX/TaskMesh"><img width="100%" src="https://raw.githubusercontent.com/AKJenaX/Porfolio/main/src/assets/taskmesh-dashboard.png" alt="TaskMesh scheduling simulator"></a>
<p><strong>Can a scheduler learn to cut wait times?</strong></p>
<p>I trained an agent to assign jobs across workers and compared its delays with first-in, first-out and shortest-job-first scheduling.</p>
<sub><b>Python · PyTorch · OpenEnv</b></sub>
</td>
<td width="50%" valign="top">
<h3>💧 <a href="https://github.com/AKJenaX/HydroSense">HydroSense ↗</a></h3>
<a href="https://github.com/AKJenaX/HydroSense"><img width="100%" src="https://raw.githubusercontent.com/AKJenaX/Porfolio/main/src/assets/hydrosense-dashboard.jpg" alt="HydroSense water usage dashboard"></a>
<p><strong>How much water is left in the plan?</strong></p>
<p>I led backend development for our four-person team. ESP32 readings feed a live usage meter, with Telegram alerts and Razorpay top-ups.</p>
<sub><b>ESP32 · Node.js · WebSockets</b></sub>
</td>
</tr>
</table>

<details>
<summary><b>🔎 Inside the project · Follow a reading through HydroSense</b></summary>

```mermaid
flowchart LR
    A[ESP32 sensor] --> B[Node.js API]
    B -->|WebSocket| C[Live usage meter]
    B --> D{Usage limit reached?}
    D -->|Yes| E[Telegram alert]
    F[Razorpay top-up] --> G[Updated allowance]
    G --> D
```

At Samsung Innovation Campus, I worked on the part between the sensor and the dashboard. The backend tracks usage against each plan, handles extra water purchases, and sends alerts.

[Explore the HydroSense code →](https://github.com/AKJenaX/HydroSense)

</details>

## ✨ Highlights

| Event | Result |
| :--- | :--- |
| **OpenEnv India 2026** | **Top 800 of 31,000+ teams** · I trained the [TaskMesh](https://github.com/AKJenaX/TaskMesh) agent and connected it to the simulation API. |
| **INNOVEX 2.0** | **2nd prize** for technical innovation |
| **Samsung Innovation Campus** | **Backend lead** on HydroSense · IoT trainee, Aug 2025 – Apr 2026 |

## 🧰 Toolbox

![Python, TypeScript, JavaScript, Java, Kotlin, FastAPI, Node.js, Express, React, Vite, MySQL, MongoDB, PyTorch, Docker, GitHub Actions and Git](https://skillicons.dev/icons?i=python,ts,js,java,kotlin,fastapi,nodejs,express,react,vite,mysql,mongodb,pytorch,docker,githubactions,git&perline=8)

<details>
<summary><b>More tools & certifications</b></summary>

- **Data & ML** · SQL, SQLite, scikit-learn, ONNX Runtime
- **Devices & deployment** · ESP32, Firebase, Vercel, Render
- **Certifications** · Copado Certified AI Professional, IBM AI Literacy

</details>

## 🐍 Contributions

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/AKJenaX/AKJenaX/output/github-snake-dark.svg">
  <img width="100%" alt="Animated snake tracing my GitHub contributions" src="https://raw.githubusercontent.com/AKJenaX/AKJenaX/output/github-snake.svg">
</picture>

## 💬 Daily Dev Quote

<p align="center">
  <img src="https://quotes-github-readme.vercel.app/api?type=horizontal&amp;theme=radical" alt="Random developer quote">
</p>

<p align="center">🌙　<a href="https://porfolio-anup.vercel.app/">Read the project stories</a>　·　<a href="mailto:jenaanupkumar824@gmail.com">Say hello</a></p>
