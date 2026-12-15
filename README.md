<p align="center">
  <img src="./assets/header.svg" width="100%" alt="Yousuf Ibrahim: CSE student, backend developer and competitive programmer" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Bangladesh-0d1117?style=flat-square&logo=googlemaps&logoColor=white" alt="Location: Bangladesh" />
  <img src="https://img.shields.io/badge/CSE%20%40%20IIUC-3rd%20Year-0d1117?style=flat-square&logo=bookstack&logoColor=white" alt="3rd-year CSE at IIUC" />
  <a href="https://codeforces.com/profile/yousuf_25"><img src="https://img.shields.io/badge/Codeforces-yousuf__25-0d1117?style=flat-square&logo=codeforces&logoColor=white" alt="Codeforces" /></a>
  <a href="https://www.linkedin.com/in/yousufibrahim-175735231"><img src="https://img.shields.io/badge/LinkedIn-Connect-0d1117?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
</p>

---

### `$ whoami`

I'm a third-year **Computer Science & Engineering** student at **International Islamic University Chittagong (IIUC)**, working toward becoming a software engineer who can build reliable systems and work on engineering teams anywhere in the world.

Most of my time goes into two things:

- **Solving algorithmic problems in C++**. My [solutions archive](https://github.com/yousuf-2004/competitive-programming) has 800+ accepted solutions from Codeforces, CSES, LeetCode, VJudge and others.
- **Building backends**. REST APIs with TypeScript, Express and PostgreSQL, with attention to auth, data integrity and clean module boundaries.

I'd rather understand *why* a solution works than collect frameworks. Fundamentals first, then tools.

```txt
focus      → DSA · backend engineering · system design
learning   → backend architecture · AI agents & automation
goal       → Codeforces Expert · software engineer, internationally
motto      → Be Consistent; Stay Hungry.
```

---

### Tech Stack

<sub>What I actively build with:</sub>

**Languages**

<p>
  <img src="https://skillicons.dev/icons?i=cpp,cs,ts,js&theme=dark" alt="C++, C#, TypeScript, JavaScript" />
</p>

**Backend & Databases**

<p>
  <img src="https://skillicons.dev/icons?i=nodejs,express,postgres&theme=dark" alt="Node.js, Express, PostgreSQL" />
  &nbsp;
  <img src="https://img.shields.io/badge/Neon-Postgres-0d1117?style=flat-square&logo=postgresql&logoColor=00E599" alt="Neon" />
  <img src="https://img.shields.io/badge/JWT-Auth-0d1117?style=flat-square&logo=jsonwebtokens&logoColor=white" alt="JWT" />
  <img src="https://img.shields.io/badge/RBAC-Authorization-0d1117?style=flat-square&logo=letsencrypt&logoColor=white" alt="RBAC" />
  <img src="https://img.shields.io/badge/REST-APIs-0d1117?style=flat-square&logo=fastapi&logoColor=white" alt="REST APIs" />
</p>

**Frontend**

<p>
  <img src="https://skillicons.dev/icons?i=react,vite,html,css,tailwind&theme=dark" alt="React, Vite, HTML, CSS, Tailwind" />
</p>

**Tools**

<p>
  <img src="https://skillicons.dev/icons?i=git,github,vscode,sublime&theme=dark" alt="Git, GitHub, VS Code, Sublime Text" />
</p>

**CS Fundamentals**

`Data Structures & Algorithms` `Object-Oriented Programming` `SOLID Principles` `DBMS` `Operating Systems` `Problem Solving`

<sub>TypeScript and JavaScript are still areas I'm actively deepening. I use them in real projects but don't consider myself an expert yet.</sub>

---

### Currently Exploring

<sub>Learning in progress, not claimed as expertise:</sub>

<p>
  <img src="https://img.shields.io/badge/System%20Design-learning-161b22?style=flat-square&logo=diagramsdotnet&logoColor=white" alt="System Design" />
  <img src="https://img.shields.io/badge/Backend%20Architecture-learning-161b22?style=flat-square&logo=serverless&logoColor=white" alt="Backend Architecture" />
  <img src="https://img.shields.io/badge/Scalable%20Systems-learning-161b22?style=flat-square&logo=kubernetes&logoColor=white" alt="Scalable Systems" />
  <img src="https://img.shields.io/badge/Python-learning-161b22?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/AI%20Agents-learning-161b22?style=flat-square&logo=openaigym&logoColor=white" alt="AI Agents" />
  <img src="https://img.shields.io/badge/n8n-AI%20Automation-161b22?style=flat-square&logo=n8n&logoColor=white" alt="n8n" />
</p>

---

### Featured Projects

#### EventHive API &nbsp;·&nbsp; event & ticket booking backend

<a href="https://github.com/yousuf-2004/yousuf-2004-Event-Management"><img src="https://img.shields.io/badge/Source-0d1117?style=flat-square&logo=github&logoColor=white" alt="Source" /></a>
<a href="https://event-hive-three-xi.vercel.app/"><img src="https://img.shields.io/badge/Live%20API-0d1117?style=flat-square&logo=vercel&logoColor=white" alt="Live API" /></a>
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
<img src="https://img.shields.io/badge/Express%205-000000?style=flat-square&logo=express&logoColor=white" alt="Express" />
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
<img src="https://img.shields.io/badge/Neon-00E599?style=flat-square&logo=postgresql&logoColor=black" alt="Neon" />

<img src="./assets/eventhive.svg" width="100%" alt="Animation: two attendees book the last seats at once; a PostgreSQL row lock lets one commit and rejects the other" />

**Problem.** Ticket booking breaks in two places. When two people book the last seats at the same moment, code that reads the seat count and then writes it back can sell seats that don't exist. And without proper access control, anyone could edit or delete someone else's event.

**What I built.** A REST backend where organizers publish events and attendees search, book and cancel tickets.

- **No overselling:** each booking and cancellation runs in a PostgreSQL transaction with `SELECT … FOR UPDATE`, so concurrent requests for the same event wait their turn and the seat count stays correct.
- **Auth & RBAC:** bcrypt-hashed passwords and JWT sessions. Middleware enforces the `attendee` / `organizer` roles, and only an event's owner can change or delete it.
- **Business rules in SQL:** native `pg` driver with no ORM, and a relational schema (users → events → bookings). It blocks booking past events, cutting seats below tickets sold, and deleting events with confirmed bookings.
- Modular `auth / event / booking` structure, centralized error handling and a consistent response format.

#### BookHive &nbsp;·&nbsp; full-stack reading companion

<a href="https://github.com/yousuf-2004/bookhive"><img src="https://img.shields.io/badge/Source-0d1117?style=flat-square&logo=github&logoColor=white" alt="Source" /></a>
<img src="https://img.shields.io/badge/React%2019-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React 19" />
<img src="https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite" />
<img src="https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
<img src="https://img.shields.io/badge/Go%20API-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go" />

<img src="./assets/bookhive.svg" width="100%" alt="Animation: books move from the catalogue into Read, Wishlist and Borrowed lists via the Go API" />

**Problem.** Readers lose track of what they've finished, what they want to read next and what they've borrowed. Meanwhile, books they no longer need sit unused on a shelf.

**What I built.** A reading companion with personal shelves and a community space for passing books on.

- **Personal lists:** mark any book as *Read*, *Wishlist* or *Borrowed*, synced to your account, with reading stats charted in Recharts.
- **Community:** share books to lend, sell or donate, filtered by type, condition and genre.
- **Full stack:** a React 19 + React Router 7 SPA with protected routes, backed by a Go (Gin + GORM + SQLite) API with bcrypt and JWT auth.

#### AI Skin Analyzer &nbsp;·&nbsp; team ML project

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
<img src="https://img.shields.io/badge/Deep%20Learning-CNN-161b22?style=flat-square" alt="CNN" />
<img src="https://img.shields.io/badge/ResNet%20%C2%B7%20EfficientNet-161b22?style=flat-square" alt="ResNet, EfficientNet" />

<img src="./assets/skin-analyzer.svg" width="100%" alt="Animation: a skin image goes through preprocessing and CNN layers to a softmax prediction" />

**Problem.** Telling skin conditions apart from a photo takes trained eyes. The project explores whether a neural network can learn to sort skin images into categories automatically.

**What we built.** An image-classification pipeline in Python using convolutional neural networks, built on ResNet and EfficientNet architectures. It was my hands-on introduction to deep learning as part of a team.

#### CCNIT Academy &nbsp;·&nbsp; educational web project

<a href="https://ccnit-academy.vercel.app"><img src="https://img.shields.io/badge/Live%20Site-0d1117?style=flat-square&logo=vercel&logoColor=white" alt="Live Site" /></a>

<img src="./assets/ccnit.svg" width="100%" alt="Animation: visitor journey from landing page to contacting the academy" />

**Problem.** An educational institute needs a public home online where prospective students can see what it offers and how to get in touch.

**What I built.** A web platform for the academy, deployed on Vercel.

---

### Competitive Programming

Competitive programming is how I train thinking under constraints. My long-term target is **Expert on Codeforces**.

<img src="./assets/cp-loop.svg" width="100%" alt="Animation: the read, observe, model, code, test, submit loop, plus the Codeforces rank ladder with Expert as the goal" />

<p>
  <a href="https://codeforces.com/profile/yousuf_25"><img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fcodeforces.com%2Fapi%2Fuser.info%3Fhandles%3Dyousuf_25&query=%24.result%5B0%5D.rating&label=Codeforces%20rating&style=for-the-badge&logo=codeforces&logoColor=white&labelColor=0d1117&color=1f6feb" alt="Codeforces rating (live)" /></a>
  <a href="https://codeforces.com/profile/yousuf_25"><img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fcodeforces.com%2Fapi%2Fuser.info%3Fhandles%3Dyousuf_25&query=%24.result%5B0%5D.maxRating&label=max&style=for-the-badge&labelColor=0d1117&color=30363d" alt="Codeforces max rating (live)" /></a>
  <a href="https://leetcode.com/u/yousuf-2004/"><img src="https://img.shields.io/badge/LeetCode-yousuf--2004-0d1117?style=for-the-badge&logo=leetcode&logoColor=FFA116" alt="LeetCode" /></a>
  <a href="https://vjudge.net/user/C231162"><img src="https://img.shields.io/badge/VJudge-C231162-0d1117?style=for-the-badge&logo=v&logoColor=white" alt="VJudge" /></a>
</p>

<a href="https://leetcode.com/u/yousuf-2004/">
  <img src="https://leetcard.jacoblin.cool/yousuf-2004?theme=dark&font=Inter&ext=heatmap" alt="LeetCode stats" width="420" />
</a>

---

### How I Learn

> **Consistency over motivation.** Showing up daily beats waiting to feel ready.
>
> **Fundamentals before frameworks.** Frameworks change; data structures, databases and OS concepts don't.
>
> **Build to learn.** Real projects expose the gaps that tutorials hide.
>
> **Understand the logic, don't memorize solutions.** If I can't re-derive it, I haven't learned it.
>
> **Become a better engineer, not a longer list of technologies.**

---

### GitHub Activity

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=yousuf-2004&show_icons=true&hide_border=true&bg_color=0d1117&title_color=58a6ff&icon_color=58a6ff&text_color=c9d1d9&count_private=true&include_all_commits=true" alt="GitHub stats" height="165" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=yousuf-2004&layout=compact&hide_border=true&bg_color=0d1117&title_color=58a6ff&text_color=c9d1d9&langs_count=6" alt="Top languages" height="165" />
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=yousuf-2004&hide_border=true&background=0d1117&ring=58a6ff&fire=58a6ff&currStreakLabel=58a6ff&sideLabels=c9d1d9&currStreakNum=c9d1d9&sideNums=c9d1d9&dates=8b949e&stroke=30363d" alt="GitHub streak" />
</p>

---

### Connect

<p>
  <a href="https://www.linkedin.com/in/yousufibrahim-175735231"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:yousufibrahim8710@gmail.com"><img src="https://img.shields.io/badge/Email-0d1117?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://codeforces.com/profile/yousuf_25"><img src="https://img.shields.io/badge/Codeforces-1F8ACB?style=flat-square&logo=codeforces&logoColor=white" alt="Codeforces" /></a>
  <a href="https://leetcode.com/u/yousuf-2004/"><img src="https://img.shields.io/badge/LeetCode-0d1117?style=flat-square&logo=leetcode&logoColor=FFA116" alt="LeetCode" /></a>
</p>

Open to internships, collaboration on backend projects, and conversations about algorithms or system design.

---

<p align="center">
  <b>Be Consistent; Stay Hungry.</b><br/>
  <sub>Every accepted solution is a small proof that tomorrow's problem is solvable too.</sub>
</p>
