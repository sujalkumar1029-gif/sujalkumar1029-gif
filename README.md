<p align="center">
  <img src="./assets/hero-gotham.svg" alt="A 3D isometric Gotham City block at night — rain, gold windows, and a bat signal. Sujal Kumar, AI/ML engineer." width="100%"/>
</p>

> **SIGNAL ACQUIRED** — I'm Sujal Kumar, a student AI/ML engineer who ships computer-vision systems and the backends that keep them honest. Open to AI/ML and backend roles.
>
> **The rule:** if it only works in the demo, it doesn't work.

<h2 align="center"><img src="./assets/hdr-brief.svg" alt="01 — The Brief" width="100%"/></h2>

I build the part of AI that has to work when nobody is watching.

A model is easy to impress with. A photograph of a real classroom — overexposed on one side, a face turned forty degrees, two students in the same hoodie — is not. The job starts where the notebook ends: the blur, the retry, the cold container, the user who clicks twice.

Most of what I know came from shipping in public with an AI pair. Not from collecting certificates. The bat signal is decoration. **The discipline is the product.**

| | |
|---|---|
| **Role** | Student AI/ML engineer · backend developer |
| **Focus** | Computer vision that survives production · backend systems that stay boring |
| **Building** | Vision pipelines · agent tooling · infra I don't have to babysit |
| **Open to** | AI/ML roles · backend engineering · internships |
| **Operating mode** | Ship small · measure · document · repeat |
| **Coordinates** | Gotham after dark, usually. Remote and flexible otherwise. |

<h2 align="center"><img src="./assets/hdr-batcomputer.svg" alt="02 — Batcomputer: whoami" width="100%"/></h2>

```console
sujal@batcave:~$ whoami --verbose
sujal_kumar
  role     :: AI/ML engineer, still in training, shipping anyway
  stack    :: computer vision · backend · infrastructure
  default  :: reads the traceback before touching the code

sujal@batcave:~$ cat mission.txt
Build vision systems that hold up outside the demo.
Ship the backend. Measure the model. Document the case.

sujal@batcave:~$ ls ~/cases
smartattend/   pocketdex-mcp/   civic-intelligence-platform/   devflow-ai/

sujal@batcave:~$ git log -1 --format='%s'
ship the loop, not the file
```

<h2 align="center"><img src="./assets/hdr-field-training.svg" alt="03 — Field training: eight protocols" width="100%"/></h2>

**Eight protocols I didn't learn from a course.** I learned them by shipping real repos with an AI pair — one diff, one traceback, one deploy at a time.

<p align="center">
  <img src="./assets/protocol-stack.svg" width="100%" alt="Eight field-training protocols: brief, crime scene, forensics, review, blueprint, trap, rooftop, case file"/>
</p>

The model carries the flashlight. I still have to walk into the alley.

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

<h2 align="center"><img src="./assets/hdr-case-files.svg" alt="04 — Case files" width="100%"/></h2>

Two flagships, two open files. Every one of them taught me something a tutorial couldn't.

### `CASE 001` — SmartAttend

> *One classroom photo. Thirty faces. Don't get it wrong.*

A full-stack facial-recognition attendance platform built with **YOLOv8 + OpenCV + DeepFace/FaceNet + Flask**. Co-owned with [@srj7042](https://github.com/srj7042).

- **Brief** — a teacher takes one wide shot and trusts the roll.
- **Build** — detect → crop → upscale → CLAHE → embed → cosine match, with long jobs streamed to the UI so nothing times out.
- **Break** — blur, backlight, and profiles. Fixed with adaptive unsharp masking, bicubic crops, Haar fallback, and an ensemble top-3 vote.
- **Numbers** — 128-d embeddings in one matrix, a BLAS dot product per roster, cosine similarity ≥ 0.55, greedy one-to-one assignment.
- **Lesson** — the model is 10% of the product. The other 90% is failure handling.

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

- **Lesson** — context is a budget. Spend it on the answer, not the haystack.

[**Repository →**](https://github.com/sujalkumar1029-gif/pocketdex-mcp)

---

### `OPEN CASES`

| Case | What it is | Signal |
|---|---|---|
| **civic-intelligence-platform** | AI + sentiment analysis that turns citizen complaints and social data into civic issue signals. [Repo →](https://github.com/sujalkumar1029-gif/civic-intelligence-platform) | TypeScript · NLP · dashboards |
| **DevFlow-AI** | A multi-agent AI engineering workflow wired into Switch and Mattermost. [Repo →](https://github.com/sujalkumar1029-gif/DevFlow-AI) | Agents · orchestration · integrations |

<p align="center">
  <a href="https://github.com/sujalkumar1029-gif/SmartAttend">
    <img src="./assets/case-smartattend.svg" width="48%" alt="Case 001 — SmartAttend: attendance from a single classroom photo"/>
  </a>
  <a href="https://github.com/sujalkumar1029-gif/pocketdex-mcp">
    <img src="./assets/case-pocketdex.svg" width="48%" alt="Case 002 — PocketDex MCP: a local code index for AI agents"/>
  </a>
</p>

<h2 align="center"><img src="./assets/hdr-utility-belt.svg" alt="05 — The utility belt" width="100%"/></h2>

<p align="center"><b>Tools I've shipped with — not tools I've watched a video about.</b></p>

<p align="center"><b>01 · LANGUAGES</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-000000?style=for-the-badge&logo=python&logoColor=f5c542" alt="Python" height="28"/>
  <img src="https://img.shields.io/badge/Java-000000?style=for-the-badge&logo=openjdk&logoColor=f5c542" alt="Java" height="28"/>
  <img src="https://img.shields.io/badge/C++-000000?style=for-the-badge&logo=cplusplus&logoColor=f5c542" alt="C++" height="28"/>
  <img src="https://img.shields.io/badge/C-000000?style=for-the-badge&logo=c&logoColor=f5c542" alt="C" height="28"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/SQL-000000?style=for-the-badge" alt="SQL" height="28"/>
  <img src="https://img.shields.io/badge/HTML5-000000?style=for-the-badge&logo=html5&logoColor=f5c542" alt="HTML5" height="28"/>
  <img src="https://img.shields.io/badge/CSS3-000000?style=for-the-badge&logo=css3&logoColor=f5c542" alt="CSS3" height="28"/>
</p>

<p align="center"><b>02 · VISION & ML</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/YOLOv8-000000?style=for-the-badge" alt="YOLOv8" height="28"/>
  <img src="https://img.shields.io/badge/OpenCV-000000?style=for-the-badge&logo=opencv&logoColor=f5c542" alt="OpenCV" height="28"/>
  <img src="https://img.shields.io/badge/FaceNet-000000?style=for-the-badge" alt="FaceNet" height="28"/>
  <img src="https://img.shields.io/badge/DeepFace-000000?style=for-the-badge" alt="DeepFace" height="28"/>
  <img src="https://img.shields.io/badge/TensorFlow-000000?style=for-the-badge&logo=tensorflow&logoColor=f5c542" alt="TensorFlow" height="28"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Keras-000000?style=for-the-badge&logo=keras&logoColor=f5c542" alt="Keras" height="28"/>
  <img src="https://img.shields.io/badge/scikit--learn-000000?style=for-the-badge&logo=scikitlearn&logoColor=f5c542" alt="scikit-learn" height="28"/>
  <img src="https://img.shields.io/badge/NumPy-000000?style=for-the-badge&logo=numpy&logoColor=f5c542" alt="NumPy" height="28"/>
  <img src="https://img.shields.io/badge/Pandas-000000?style=for-the-badge&logo=pandas&logoColor=f5c542" alt="Pandas" height="28"/>
</p>

<p align="center"><b>03 · BACKEND & DATA</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=f5c542" alt="Flask" height="28"/>
  <img src="https://img.shields.io/badge/Node.js-000000?style=for-the-badge&logo=nodedotjs&logoColor=f5c542" alt="Node.js" height="28"/>
  <img src="https://img.shields.io/badge/REST_APIs-000000?style=for-the-badge" alt="REST APIs" height="28"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/SQLite-000000?style=for-the-badge&logo=sqlite&logoColor=f5c542" alt="SQLite" height="28"/>
  <img src="https://img.shields.io/badge/MongoDB-000000?style=for-the-badge&logo=mongodb&logoColor=f5c542" alt="MongoDB" height="28"/>
  <img src="https://img.shields.io/badge/MySQL-000000?style=for-the-badge&logo=mysql&logoColor=f5c542" alt="MySQL" height="28"/>
</p>

<p align="center"><b>04 · INFRASTRUCTURE</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/Docker-000000?style=for-the-badge&logo=docker&logoColor=f5c542" alt="Docker" height="28"/>
  <img src="https://img.shields.io/badge/Terraform-000000?style=for-the-badge&logo=terraform&logoColor=f5c542" alt="Terraform" height="28"/>
  <img src="https://img.shields.io/badge/AWS-000000?style=for-the-badge&logo=amazonwebservices&logoColor=f5c542" alt="AWS" height="28"/>
  <img src="https://img.shields.io/badge/Azure-000000?style=for-the-badge&logo=microsoftazure&logoColor=f5c542" alt="Azure" height="28"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Linux-000000?style=for-the-badge&logo=linux&logoColor=f5c542" alt="Linux" height="28"/>
  <img src="https://img.shields.io/badge/Git-000000?style=for-the-badge&logo=git&logoColor=f5c542" alt="Git" height="28"/>
  <img src="https://img.shields.io/badge/GitHub-000000?style=for-the-badge&logo=github&logoColor=f5c542" alt="GitHub" height="28"/>
</p>

<p align="center"><b>05 · FRONTEND</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/React-000000?style=for-the-badge&logo=react&logoColor=f5c542" alt="React" height="28"/>
  <img src="https://img.shields.io/badge/Vite-000000?style=for-the-badge&logo=vite&logoColor=f5c542" alt="Vite" height="28"/>
  <img src="https://img.shields.io/badge/Tailwind_CSS-000000?style=for-the-badge&logo=tailwindcss&logoColor=f5c542" alt="Tailwind CSS" height="28"/>
  <img src="https://img.shields.io/badge/Chart.js-000000?style=for-the-badge&logo=chartdotjs&logoColor=f5c542" alt="Chart.js" height="28"/>
</p>

<p align="center"><b>06 · AI PAIR / DEV TOOLING</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/Cursor-000000?style=for-the-badge" alt="Cursor" height="28"/>
  <img src="https://img.shields.io/badge/Claude-000000?style=for-the-badge" alt="Claude" height="28"/>
  <img src="https://img.shields.io/badge/Codex-000000?style=for-the-badge" alt="Codex" height="28"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Ollama-000000?style=for-the-badge" alt="Ollama" height="28"/>
  <img src="https://img.shields.io/badge/OpenCode-000000?style=for-the-badge" alt="OpenCode" height="28"/>
  <img src="https://img.shields.io/badge/Antigravity-000000?style=for-the-badge" alt="Antigravity" height="28"/>
</p>
<h2 align="center"><img src="./assets/hdr-the-loop.svg" alt="06 — The loop" width="100%"/></h2>

Not the diagram from the slide deck. The one I actually run, including the part where verification fails and pride gets swallowed.

```mermaid
flowchart LR
  A["01 · BRIEF<br/>constraints + acceptance tests"] --> B["02 · REPRO<br/>smallest failing case"]
  B --> C["03 · SPEC<br/>interfaces + edge cases"]
  C --> D["04 · BUILD<br/>agent scaffolds, I harden"]
  D --> E["05 · VERIFY<br/>tests + types + manual run"]
  E --> F["06 · SHIP<br/>container → cloud"]
  F --> G["07 · DOCUMENT<br/>README + known issues"]
  G -.->|"next iteration"| A
  E -.->|"it broke"| B
  classDef s fill:#0b0f16,stroke:#f5c542,color:#ffe9a8,stroke-width:1.5px;
  class A,B,C,D,E,F,G s;
```

| Phase | Artifact | Exit criteria |
|---|---|---|
| `01` Brief | one paragraph + a list of acceptance tests | I can say what "done" means without hand-waving |
| `02` Repro | the smallest failing input | it fails the same way twice |
| `03` Spec | interfaces, data shapes, error paths | the edges are named before the code exists |
| `04` Build | a patch I can explain line by line | no mystery imports, no vibes |
| `05` Verify | tests, types, a manual click-through | a stranger can run it green |
| `06` Ship | container, env vars, a rollback path | it survives a restart |
| `07` Document | run command + known issues | future-me doesn't have to guess |

> **The loop is the résumé.** The stack changes. The loop doesn't.

<h2 align="center"><img src="./assets/hdr-watchtower.svg" alt="07 — The watchtower" width="100%"/></h2>

Not a vanity dashboard. A status board for the next mission.

<p align="center">
  <img src="./assets/watchtower.svg" width="100%" alt="Watchtower telemetry: 04 active cases, vision + backend, open to work, shipping"/>
</p>

| **NOW** | **NEXT** | **NEVER** |
|---|---|---|
| Shipping vision pipelines and agent tooling | Model optimization for constrained hardware | Merging a patch I can't explain |
| Reading tracebacks in the dark | Multi-model serving and deployment patterns | Calling a demo a product |
| Writing runbooks nobody asked for | Terraform + Azure, end to end | Shipping without a rollback |

<p align="center">
  <img src="https://img.shields.io/github/followers/sujalkumar1029-gif?style=for-the-badge&logo=github&logoColor=f5c542&label=FOLLOWERS&labelColor=000000&color=f5c542" alt="GitHub followers"/>
  <img src="https://img.shields.io/github/repos/sujalkumar1029-gif?style=for-the-badge&logo=gitbook&logoColor=f5c542&label=PUBLIC%20REPOS&labelColor=000000&color=f5c542" alt="Public repositories"/>
  <img src="https://img.shields.io/github/commit-activity/y/sujalkumar1029-gif?style=for-the-badge&logo=git&logoColor=f5c542&label=COMMITS%20%2F%20YEAR&labelColor=000000&color=f5c542" alt="Commits per year"/>
  <img src="https://komarev.com/ghpvc/?username=sujalkumar1029-gif&style=for-the-badge&label=PROFILE%20VIEWS&color=f5c542&labelColor=000000" alt="Profile views"/>
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=sujalkumar1029-gif&theme=dark&background=05070b&border=2a2f3a&stroke=f5c542&ring=f5c542&fire=f5c542&currStreakLabel=f5c542&sideLabels=c9d1d9&dates=7d8899&sideNums=c9d1d9" alt="GitHub streak"/>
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

<h2 align="center"><img src="./assets/hdr-signal.svg" alt="08 — Light the signal" width="100%"/></h2>

<p align="center">
  <a href="mailto:sujalkumar1029@gmail.com?subject=BAT-SIGNAL">
    <img src="./assets/signal-cta.svg" width="100%" alt="Light the signal — email sujalkumar1029@gmail.com"/>
  </a>
</p>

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
  <img src="./assets/footer-gotham.svg" width="100%" alt="Built in the dark. Shipped in the open."/>
</p>

<details>
<summary><b>🦇 ACCESS GRANTED — you found the Batcave</b></summary>

<br/>

```text
┌──────────────────────────────────────────────┐
│  ACCESS GRANTED                              │
│  ──────────────────────────────────────────  │
│  CLEARANCE ....... RECRUITER                 │
│  NEXT STEP ....... LIGHT THE SIGNAL          │
│  RESPONSE TIME ... < 24 HOURS                │
│  EXIT ............ keep scrolling, or don't  │
└──────────────────────────────────────────────┘
```

You scrolled to the bottom of a README, at night, on purpose. That is exactly the kind of persistence I want on the team.

**Hiring? Light the signal → [sujalkumar1029@gmail.com](mailto:sujalkumar1029@gmail.com)**

</details>

<!-- signal received. now go build something. -->
