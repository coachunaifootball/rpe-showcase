<div align="center">
  <img src="https://therpeapp.com/apple-touch-icon.png" alt="RPE App Logo" height="120" />
</div>

# RPE: Track Your RPE. Prevent Injuries.

> **Track training load in under 10 seconds.** The frictionless athletic workload telemetry platform for athletes and coaches, tracking Session RPE and Acute:Chronic Workload Ratios (ACWR) in real time.

> *Note: This is a public showcase repository. The production source code is proprietary and kept private. The documentation below highlights the sports science methodology, system architecture, and technical implementation.*

---

## ⚡ The Philosophy: Zero-Friction Telemetry & The 10-Second Rule

In competitive football and collegiate sports, the biggest obstacle to effective workload management is **athlete data friction**. When players are forced to fill out complex forms or spreadsheets, compliance inevitably collapses.

**RPE was built to solve this.** Conceived by **Unai Cerezo** (Sports Science / CAFYD) and **Bruno Ramirez** (Engineering & Physics), RPE operates on a single core principle: **The 10-Second Rule**. By replacing text inputs with haptic-enabled sliders and large touch targets, athletes can log their Session RPE ($sRPE = RPE \times \text{Duration}$) in seconds—empowering coaches to optimize periodization, track acute-to-chronic workload ratios, and prevent non-contact injuries without administrative overhead.

---

## 📱 Platform Showcase

| Coach Dashboard | Squad Availability |
| :---: | :---: |
| <img src="https://therpeapp.com/assets/screens/en/dark/coach-dashboard.webp" width="280" alt="Coach Dashboard" /> | <img src="https://therpeapp.com/assets/screens/en/dark/squad-availability.webp" width="280" alt="Squad Availability" /> |
| *Real-time team workload, ACWR zones, and microcycle overview.* | *Instant squad readiness and recovery status at a glance.* |

---

## 🛠️ Sports Science & Architecture

### The Stack
- **Mobile App:** **Flutter** & **Dart** with **Riverpod** state management (Clean Architecture, offline-first).
- **Web Platform:** [therpeapp.com](https://therpeapp.com) powered by **Next.js**, **React**, and **Tailwind CSS**.
- **Cloud Infrastructure:** **Firebase** (Authentication & Cloud Firestore).

### Highlight: "Sports Science on the Edge"
Because training pitches and locker rooms often lack reliable cellular reception, a cloud-dependent app is a point of failure:
1. **Offline Persistence:** Firestore caches reads and queues writes locally, so athletes can log RPE anywhere and sync automatically when back online.
2. **On-Device Computation:** Acute Load, Chronic Load, and ACWR are computed directly on the device for instant feedback and zero-latency coaching decisions.

---

## 🧠 System Topologies

### Client-Cloud Topology

```mermaid
flowchart LR
    subgraph Mobile [Flutter Client]
        UI(View Layer) --> State(Riverpod Notifiers)
        State --> Repos(Repositories)
    end
    
    subgraph Web [Next.js Web]
        React(Pages & Components)
    end
    
    subgraph Cloud [Firebase]
        Auth(Auth)
        DB[(Firestore)]
    end

    Repos <-->|Offline-First| DB
    Repos <--> Auth
```

### Data Model

```mermaid
erDiagram
    USERS ||--o{ RPE_LOGS : "logs"
    TEAMS ||--o{ USERS : "contains"
    TEAMS ||--o{ SESSIONS : "schedules"
    TEAMS ||--o{ RPE_LOGS : "aggregates"

    USERS {
        string uid PK
        string role "Coach/Athlete"
        string currentTeamId
    }
    TEAMS {
        string teamId PK
        string coachId FK
    }
    SESSIONS {
        string sessionId PK
        timestamp date
        string type
    }
    RPE_LOGS {
        string logId PK
        string athleteId FK
        int rpeScore
        int durationMinutes
        int totalLoad "rpeScore * durationMinutes"
    }
```

---

## 🔗 Links

- **Live Platform:** [therpeapp.com](https://therpeapp.com)
- **Instagram:** [@therpeapp](https://www.instagram.com/therpeapp/)
- **Co-Founder:** [Unai Cerezo](https://github.com/coachunaifootball) · [Portfolio](https://coachunaifootball.github.io/Personal-Web-Unai/)

---
*Designed and engineered by Unai Cerezo & Bruno Ramirez.*
