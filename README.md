<p align="center">
  <img src="./assets/hero-gotham.svg" alt="Sujal Kumar — AI/ML engineer. A bat signal over a rainy Gotham skyline." width="100%"/>
</p>

> **THE BRIEF** — Student AI/ML engineer. I build computer-vision systems end to end: model → API → container → cloud. I care about the unglamorous part — the part that still works at 3 a.m.
>
> **Currently open to AI/ML and backend roles.**

---

## 🦇 01 · THE BRIEF

I don't collect frameworks. I ship systems that have to survive real inputs — blurry classroom photos, noisy data, a cold server, a user who clicks the wrong thing.

Most of what I know came from breaking things in public: training models, reading tracebacks, arguing with a Dockerfile, and writing the README I wished existed. The bat signal below is the fun part. The discipline underneath is the point.

|  |  |
|---|---|
| **Role** | Student AI/ML engineer · backend developer |
| **Focus** | Computer vision in production · scalable backend systems |
| **Building** | Vision pipelines · agent tooling · infra that doesn't page me at 3 a.m. |
| **Open to** | AI/ML roles · backend architecture · internships |
| **Operating mode** | Ship small · measure · document · repeat |

---

## 🖥️ 02 · BATCOMPUTER // WHOAMI

```console
sujal@batcave:~$ whoami
sujal_kumar

sujal@batcave:~$ cat mission.txt
Build vision systems that hold up outside the demo.
Ship the backend. Measure the model. Document the case.

sujal@batcave:~$ ls ~/cases
smartattend/   pocketdex-mcp/   civic-intelligence-platform/   devflow-ai/

sujal@batcave:~$ git log -1 --format='%s'
ship the loop, not the file
```

---

## 🎓 03 · FIELD TRAINING

**Eight protocols I didn't learn from a course.** I learned them by shipping real repos with an AI pair — one diff, one traceback, one deploy at a time. The model carries the flashlight. I still have to walk into the alley.

| # | Protocol | What it actually means |
|---|---|---|
| `01` | **The Brief** | Turn a vague ask into constraints, interfaces, and acceptance tests. Output quality tracks input quality — every time. |
| `02` | **The Crime Scene** | Reproduce the bug in the smallest possible case before touching code. A guess is not a diagnosis. |
| `03` | **The Forensics** | Read the traceback bottom-up. Find the first wrong state, then ignore the cascade of noise below it. |
| `04` | **The Review** | Treat every generated patch as a pull request. Read it. Question it. Run it. Never merge on vibes. |
| `05` | **The Blueprint** | Let the agent draft the scaffold. Keep ownership of the invariants, the edge cases, and the error paths. |
| `06` | **The Trap** | Write the failing test first, then ask for the implementation that makes it pass. |
| `07` | **The Rooftop** | Dockerfiles, env vars, ports, Terraform plans, cloud consoles. The last mile is where projects become products. |
| `08` | **The Case File** | Document the run command and the known issues. Future-you is a different person — onboard them. |

> **The meta-skill:** knowing which of the eight the moment calls for.

```console
brief → repro → spec → build → verify → ship → document ─┐
  ↑                                                      │
  └────────────────── next iteration ────────────────────┘
```

---

## 📁 04 · CASE FILES

### `CASE 001` — SmartAttend

> *Take one classroom photo. Mark the attendance. Don't get it wrong.*

Full-stack facial-recognition attendance platform built with **YOLOv8 + OpenCV + DeepFace/FaceNet + Flask**. Co-owned with [@srj7042](https://github.com/srj7042).

The interesting problems were all in the edges:

- **Blur and bad lighting** — adaptive unsharp masking, CLAHE on LAB, bicubic crop upscaling, Haar cascade fallback when YOLO finds nothing.
- **Matching at speed** — 128-d FaceNet embeddings stacked into one matrix; a single BLAS dot product scores every enrolled student in milliseconds.
- **Long jobs** — attendance runs through a `ThreadPoolExecutor` with live progress streamed to the UI, so the request never times out.
- **Thresholds that matter** — cosine similarity ≥ 0.55, ensemble top-3 scoring, greedy one-to-one face allocation.

**Stack:** Python · YOLOv8 · OpenCV · DeepFace · FaceNet · Flask · SQLite · Web Workers

[**Repository →**](https://github.com/sujalkumar1029-gif/SmartAttend)

---

### `CASE 002` — PocketDex MCP

> *An agent shouldn't open five files to answer one question.*

A local code index for AI agents, served over **MCP**. One Python file, zero dependencies, no vectors — just SQLite FTS5.

| Query | Context returned | Opening `app.py` alone |
|---|---|---|
| `parse_amount_cents` | ~120 tokens | ~4,442 tokens |
| `badge rules` | ~69 tokens | ~4,442 tokens |
| `sqlite connection` | ~285 tokens | ~4,442 tokens |

Index time 0.06 s · query latency 8–29 ms · one database per project.

[**Repository →**](https://github.com/sujalkumar1029-gif/pocketdex-mcp)

---

### `OPEN CASES`

| Case | What it is |
|---|---|
| **civic-intelligence-platform** | AI + sentiment analysis that turns citizen complaints and social data into civic issue signals. [Repo →](https://github.com/sujalkumar1029-gif/civic-intelligence-platform) |
| **DevFlow-AI** | A multi-agent AI engineering workflow wired into Switch and Mattermost. [Repo →](https://github.com/sujalkumar1029-gif/DevFlow-AI) |

<p align="center">
  <a href="https://github.com/sujalkumar1029-gif/SmartAttend">
    <img src="https://github-readme-stats.vercel.app/api/pin/?username=sujalkumar1029-gif&repo=SmartAttend&theme=dark&bg_color=05070b&title_color=f5c542&icon_color=f5c542&text_color=c9d1d9&border_color=2a2f3a" height="120" alt="SmartAttend repository"/>
  </a>
  <a href="https://github.com/sujalkumar1029-gif/pocketdex-mcp">
    <img src="https://github-readme-stats.vercel.app/api/pin/?username=sujalkumar1029-gif&repo=pocketdex-mcp&theme=dark&bg_color=05070b&title_color=f5c542&icon_color=f5c542&text_color=c9d1d9&border_color=2a2f3a" height="120" alt="PocketDex MCP repository"/>
  </a>
</p>

---

## 🛠️ 05 · THE UTILITY BELT

**Languages**
![Python](https://img.shields.io/badge/Python-000000?style=for-the-badge&logo=python&logoColor=f5c542)
![Java](https://img.shields.io/badge/Java-000000?style=for-the-badge&logo=openjdk&logoColor=f5c542)
![C++](https://img.shields.io/badge/C++-000000?style=for-the-badge&logo=cplusplus&logoColor=f5c542)
![C](https://img.shields.io/badge/C-000000?style=for-the-badge&logo=c&logoColor=f5c542)
![SQL](https://img.shields.io/badge/SQL-000000?style=for-the-badge)
![HTML5](https://img.shields.io/badge/HTML5-000000?style=for-the-badge&logo=html5&logoColor=f5c542)
![CSS3](https://img.shields.io/badge/CSS3-000000?style=for-the-badge&logo=css3&logoColor=f5c542)

**Vision & ML**
![YOLOv8](https://img.shields.io/badge/YOLOv8-000000?style=for-the-badge)
![OpenCV](https://img.shields.io/badge/OpenCV-000000?style=for-the-badge&logo=opencv&logoColor=f5c542)
![FaceNet](https://img.shields.io/badge/FaceNet-000000?style=for-the-badge)
![DeepFace](https://img.shields.io/badge/DeepFace-000000?style=for-the-badge)
![TensorFlow](https://img.shields.io/badge/TensorFlow-000000?style=for-the-badge&logo=tensorflow&logoColor=f5c542)
![Keras](https://img.shields.io/badge/Keras-000000?style=for-the-badge&logo=keras&logoColor=f5c542)
![scikit-learn](https://img.shields.io/badge/scikit--learn-000000?style=for-the-badge&logo=scikitlearn&logoColor=f5c542)
![NumPy](https://img.shields.io/badge/NumPy-000000?style=for-the-badge&logo=numpy&logoColor=f5c542)
![Pandas](https://img.shields.io/badge/Pandas-000000?style=for-the-badge&logo=pandas&logoColor=f5c542)

**Backend & Data**
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=f5c542)
![Node.js](https://img.shields.io/badge/Node.js-000000?style=for-the-badge&logo=nodedotjs&logoColor=f5c542)
![REST APIs](https://img.shields.io/badge/REST_APIs-000000?style=for-the-badge)
![SQLite](https://img.shields.io/badge/SQLite-000000?style=for-the-badge&logo=sqlite&logoColor=f5c542)
![MongoDB](https://img.shields.io/badge/MongoDB-000000?style=for-the-badge&logo=mongodb&logoColor=f5c542)
![MySQL](https://img.shields.io/badge/MySQL-000000?style=for-the-badge&logo=mysql&logoColor=f5c542)

**Infrastructure**
![Docker](https://img.shields.io/badge/Docker-000000?style=for-the-badge&logo=docker&logoColor=f5c542)
![Terraform](https://img.shields.io/badge/Terraform-000000?style=for-the-badge&logo=terraform&logoColor=f5c542)
![AWS](https://img.shields.io/badge/AWS-000000?style=for-the-badge&logo=amazonwebservices&logoColor=f5c542)
![Azure](https://img.shields.io/badge/Azure-000000?style=for-the-badge&logo=microsoftazure&logoColor=f5c542)
![Linux](https://img.shields.io/badge/Linux-000000?style=for-the-badge&logo=linux&logoColor=f5c542)
![Git](https://img.shields.io/badge/Git-000000?style=for-the-badge&logo=git&logoColor=f5c542)
![GitHub](https://img.shields.io/badge/GitHub-000000?style=for-the-badge&logo=github&logoColor=f5c542)

**Frontend**
![React](https://img.shields.io/badge/React-000000?style=for-the-badge&logo=react&logoColor=f5c542)
![Vite](https://img.shields.io/badge/Vite-000000?style=for-the-badge&logo=vite&logoColor=f5c542)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-000000?style=for-the-badge&logo=tailwindcss&logoColor=f5c542)
![Chart.js](https://img.shields.io/badge/Chart.js-000000?style=for-the-badge&logo=chartdotjs&logoColor=f5c542)

**AI pair / dev tooling**
![Cursor](https://img.shields.io/badge/Cursor-000000?style=for-the-badge)
![Claude](https://img.shields.io/badge/Claude-000000?style=for-the-badge)
![Codex](https://img.shields.io/badge/Codex-000000?style=for-the-badge)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=for-the-badge)
![OpenCode](https://img.shields.io/badge/OpenCode-000000?style=for-the-badge)
![Antigravity](https://img.shields.io/badge/Antigravity-000000?style=for-the-badge)

---

## 🕸️ 06 · THE LOOP

How a feature actually ships around here — not the diagram from the slide deck, the one I run:

```mermaid
flowchart LR
  A["01 · BRIEF<br/>constraints + acceptance tests"] --> B["02 · REPRO<br/>smallest failing case"]
  B --> C["03 · SPEC<br/>interfaces + edge cases"]
  C --> D["04 · BUILD<br/>agent scaffolds, I harden"]
  D --> E["05 · VERIFY<br/>tests + types + manual run"]
  E --> F["06 · SHIP<br/>container → cloud"]
  F --> G["07 · DOCUMENT<br/>README + known issues"]
  G -.->|"next iteration"| A
  classDef s fill:#0b0f16,stroke:#f5c542,color:#ffe9a8,stroke-width:1.5px;
  class A,B,C,D,E,F,G s;
```

---

## 📡 07 · SURVEILLANCE

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=sujalkumar1029-gif&show_icons=true&hide_rank=true&theme=dark&bg_color=05070b&title_color=f5c542&text_color=c9d1d9&icon_color=f5c542&border_color=2a2f3a" height="165" alt="GitHub stats"/>
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=sujalkumar1029-gif&layout=compact&langs_count=8&theme=dark&bg_color=05070b&title_color=f5c542&text_color=c9d1d9&border_color=2a2f3a" height="165" alt="Top languages"/>
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=sujalkumar1029-gif&theme=dark&background=05070b&border=2a2f3a&stroke=f5c542&ring=f5c542&fire=f5c542&currStreakLabel=f5c542&sideLabels=c9d1d9&dates=7d8899&sideNums=c9d1d9" alt="GitHub streak"/>
</p>

<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=sujalkumar1029-gif&bg_color=05070b&color=c9d1d9&line=f5c542&point=ffe9a8&area=true&hide_border=true" alt="Contribution activity"/>
</p>

<details>
<summary><b>🦇 OPEN THE BATCAVE — principles, full stack, the long version</b></summary>

<br/>

**Operating principles**

1. Boring beats clever when someone else has to run it at 3 a.m.
2. If it isn't tested, it isn't done.
3. Logs are a feature.
4. Document the sharp edges, not just the happy path.
5. Ship small, ship often, revert fast.

**Full stack** — Python · Java · C++ · C · SQL · HTML5 · CSS3 · YOLOv8 · FaceNet · DeepFace · OpenCV · TensorFlow · Keras · scikit-learn · NumPy · Pandas · Flask · Node.js · REST APIs · React · Vite · Tailwind CSS · Chart.js · SQLite · MongoDB Atlas · MySQL · AWS (EC2) · Microsoft Azure · Terraform · Docker · Git/GitHub · Linux

**AI tooling** — Cursor · Claude · Codex · Ollama · OpenCode · Antigravity

**What I'm sharpening next** — model optimization for constrained hardware · multi-model serving · Terraform + Azure deployment patterns

</details>

---

## 📟 08 · SIGNAL

<p align="center">
  <a href="https://www.linkedin.com/in/sujalkumar1029/">
    <img src="https://img.shields.io/badge/LinkedIn-000000?style=for-the-badge&logo=linkedin&logoColor=f5c542" alt="LinkedIn"/>
  </a>
  <a href="mailto:sujalkumar1029@gmail.com">
    <img src="https://img.shields.io/badge/Email-000000?style=for-the-badge&logo=gmail&logoColor=f5c542" alt="Email"/>
  </a>
  <a href="https://github.com/sujalkumar1029-gif">
    <img src="https://img.shields.io/badge/GitHub-000000?style=for-the-badge&logo=github&logoColor=f5c542" alt="GitHub"/>
  </a>
</p>

<p align="center"><sub>Usually replies within 24 hours. If it's urgent, put <b>BAT-SIGNAL</b> in the subject.</sub></p>

<p align="center">
  <img src="./assets/divider.svg" alt="" width="100%"/>
</p>

<p align="center"><sub>Built in the dark. Shipped in the open.</sub></p>
