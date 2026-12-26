<div align="center">

<img src="https://capsule-render.vercel.app/api?type=venom&height=300&color=0:10101C,35:39244F,70:FF684B,100:42E6D0&text=VYRA&fontSize=112&fontColor=FFFFFF&fontAlignY=43&stroke=FF806B&strokeWidth=1.5&desc=MONEY%20IN%20MOTION&descSize=20&descAlignY=69&animation=twinkling" width="100%" alt="VYRA — Money in Motion"/>

<br/>

<img src="https://readme-typing-svg.demolab.com?font=Space+Grotesk&weight=700&size=22&duration=2800&pause=900&color=FF806B&center=true&vCenter=true&width=760&lines=FINANCE%2C+WITH+A+SENSE+OF+MOVEMENT.;A+LIVING+INTERFACE.+NOT+ANOTHER+DASHBOARD.;MEET+VYRA." alt="Animated VYRA introduction"/>

<br/>

### A more expressive way to experience everyday finance.

An immersive fintech interface built around motion, interactive 3D objects, and thoughtful financial tools. Explore your money through a visual language that feels alive — from a kinetic financial core to orbiting group spaces and glass-like savings vaults.

<br/>

<a href="https://vyra-889o.onrender.com/"><img src="https://img.shields.io/badge/OPEN%20LIVE%20DEMO-FF684B?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Open live demo"/></a>
<a href="https://github.com/oishipaul45-engineer/VYRA"><img src="https://img.shields.io/badge/VIEW%20SOURCE-171522?style=for-the-badge&logo=github&logoColor=white" alt="View source"/></a>

<br/><br/>

<img src="https://img.shields.io/badge/React-19-171522?style=flat-square&logo=react&logoColor=61DAFB"/>
<img src="https://img.shields.io/badge/TypeScript-6-171522?style=flat-square&logo=typescript&logoColor=3178C6"/>
<img src="https://img.shields.io/badge/Three.js-3D-171522?style=flat-square&logo=threedotjs&logoColor=white"/>
<img src="https://img.shields.io/badge/FastAPI-Backend-171522?style=flat-square&logo=fastapi&logoColor=009688"/>
<img src="https://img.shields.io/badge/Render-Deployed-171522?style=flat-square&logo=render&logoColor=white"/>

</div>

---

## ✦ The experience

<div align="center">
  <img src="https://raw.githubusercontent.com/oishipaul45-engineer/VYRA/main/src/assets/hero.png" width="88%" alt="VYRA visual asset"/>
  <br/>
  <sub>VYRA — a financial interface designed around depth, colour and motion.</sub>
</div>

VYRA is built on a simple idea: financial tools can be functional without feeling mechanical. Instead of presenting everything as rows of numbers and conventional cards, the experience uses a distinct visual system to make balances, activity, shared expenses and goals easier to explore.

**The visual direction:** deep ink surfaces, warm coral, electric mint, translucent materials, dimensional objects and deliberate motion.

## ✧ Explore the five spaces

<table>
<tr>
<td width="50%" valign="top">

### ◉ HOME — Your living core

A personal financial overview centred around an animated 3D core. Switch between balance, spending and savings views, explore recent activity and reach everyday actions.

</td>
<td width="50%" valign="top">

### ⇄ PAY — Money in motion

A focused payment studio for recording simulated transfers and requests, with transaction history and a 3D payment-card visual.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### ∿ FLOW — Your spending, visualized

Explore transaction activity and spending patterns through a dedicated visual space, designed to make the movement of money easier to understand.

</td>
<td width="50%" valign="top">

### ◎ CIRCLES — Better together

Create shared groups, add members, record expenses and calculate balances. An interactive 3D orbit visual connects the people in each circle.

</td>
</tr>
<tr>
<td colspan="2" valign="top">

### ◈ VAULTS — Make progress visible

Create savings goals, add contributions and watch a dimensional glass vault fill with colourful geometric pieces as your goal progresses.

</td>
</tr>
</table>

## ✧ The 3D layer

3D is part of the product experience, not just decoration.

| Scene | What it does |
|:--|:--|
| **Kinetic V** | A responsive 3D centrepiece that changes with the selected financial view. |
| **Money Core** | A dimensional payment visual used in the Pay experience. |
| **Circles Universe** | Orbiting 3D nodes represent members in a shared expense group. |
| **Vault Capsule** | A glass-like chamber fills with floating pieces as savings progress. |
| **Motion system** | Page transitions and interface feedback bring the spaces together. |

The 3D scenes are built with Three.js through React Three Fiber and Drei. Motion preferences are respected through a reduced-motion setting, and scenes are configured to avoid unnecessary rendering when reduced motion is enabled.

## ✧ Built with

<div align="center">

| Layer | Technology |
|:--|:--|
| Frontend | React 19, TypeScript |
| 3D rendering | Three.js, React Three Fiber, Drei |
| Motion | Motion |
| Icons | Lucide React |
| Build tooling | Vite |
| Backend API | FastAPI, Python |
| Authentication | JWT |
| Persistence | SQLite |
| Deployment | Render |

</div>

## ✧ How the pieces connect

```mermaid
flowchart LR
    U(["You"]) --> WEB["VYRA Interface"]
    WEB --> HOME["Home"]
    WEB --> PAY["Pay"]
    WEB --> FLOW["Flow"]
    WEB --> CIRCLES["Circles"]
    WEB --> VAULTS["Vaults"]

    WEB --> SCENES["Three.js / React Three Fiber"]
    WEB <--> API["FastAPI"]
    API <--> AUTH["JWT Authentication"]
    API <--> DB[("SQLite Workspace")]

    style U fill:#FF684B,color:#fff,stroke:#FF684B
    style WEB fill:#211B2D,color:#fff,stroke:#45E6D0
    style SCENES fill:#211B2D,color:#fff,stroke:#B9A4E8
    style API fill:#211B2D,color:#fff,stroke:#FF806B
    style DB fill:#211B2D,color:#fff,stroke:#45E6D0
```

## 🚀 Try VYRA

<div align="center">

### [vyra-889o.onrender.com](https://vyra-889o.onrender.com/)

**Open the live experience →**

</div>

The public deployment runs in demo mode. Create an account to explore the interface and its account workspace.

> **Demo notice:** Payments, requests, balances and savings activity are simulations. No bank account, UPI rail or real-money settlement is connected. Do not enter real payment credentials or sensitive financial information.

### Deployment notes

VYRA is hosted on Render's free web-service tier. The service may take a short time to wake after inactivity. Its SQLite database is stored on an ephemeral filesystem, so demo accounts and saved workspace data may reset after a restart, redeploy or spin-down.

## 🛠 Run it locally

### 1. Clone the repository

```bash
git clone https://github.com/oishipaul45-engineer/VYRA.git
cd VYRA
```

### 2. Install frontend dependencies

```bash
npm install
```

### 3. Configure the backend

Create `backend/.env` and set a private JWT secret:

```env
VYRA_JWT_SECRET=replace-with-a-private-secret-at-least-32-characters
```

Install the Python dependencies:

```bash
cd backend
python -m pip install -r requirements.txt
```

### 4. Start the API

From the `backend` directory:

```bash
python -m uvicorn app:app --reload --port 8000
```

### 5. Start the frontend

In a second terminal, from the repository root:

```bash
npm run dev
```

Open the local URL printed by Vite.

### Useful commands

| Command | Purpose |
|:--|:--|
| `npm run dev` | Start the Vite development server |
| `npm run build` | Type-check and build the frontend |
| `npm run preview` | Preview the production build |
| `npm run lint` | Run ESLint |

## 🔐 Safety & scope

- VYRA currently demonstrates financial workflows; it is not a banking application.
- Payment and settlement actions are simulated and do not move real money.
- The public Render demo uses temporary SQLite storage.
- Keep `backend/.env`, JWT secrets and local databases out of version control.
- Production banking integrations would require approved providers, security review and applicable regulatory controls.

## ✦ What's next

VYRA's foundation brings together an expressive interface, interactive 3D scenes, account access and simulated financial workflows. The next stage is focused on stronger persistence, deeper insights, and carefully designed integrations that meet the security and compliance requirements of real financial services.

---

<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Space+Grotesk&weight=800&size=25&duration=2600&pause=1100&color=45E6D0&center=true&vCenter=true&width=700&lines=MAKE+MONEY+FEEL+LESS+MECHANICAL.;GIVE+FINANCE+A+NEW+DIMENSION.;VYRA+%E2%80%94+MONEY+IN+MOTION." alt="VYRA animated sign-off"/>

<br/>

**Designed and built by [Oishi Paul](https://github.com/oishipaul45-engineer)**

[**LIVE DEMO**](https://vyra-889o.onrender.com/) · [**SOURCE CODE**](https://github.com/oishipaul45-engineer/VYRA)

<br/>

<img src="https://capsule-render.vercel.app/api?type=waving&height=130&section=footer&color=0:45E6D0,45:6031AB,100:10101C" width="100%" alt="VYRA footer"/>

</div>
