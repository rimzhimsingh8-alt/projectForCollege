# StudyFlow – Smart Student Productivity Dashboard

<p align="center">

**Plan Smarter. Focus Better. Achieve More.**

A modern student productivity platform designed to simplify academic planning, task management, time tracking, and performance monitoring.

[![Live Demo](https://img.shields.io/badge/Live-Demo-blue?style=for-the-badge)](https://studentperformace99.vercel.app)
[![React](https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-5-646CFF?style=for-the-badge&logo=vite)](https://vite.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-CSS-38B2AC?style=for-the-badge&logo=tailwindcss)](https://tailwindcss.com/)

</p>

---

## 📌 Overview

StudyFlow is a centralized academic productivity dashboard that helps students organize their daily activities, manage deadlines, maintain study consistency, and analyze their productivity.

It combines task management, intelligent scheduling, Pomodoro-based focus sessions, academic tracking, and gamified achievements into one responsive platform.

## ✨ Key Features

- **Dashboard:** Monitor tasks, study hours, progress, and upcoming activities.
- **Task Management:** Create, organize, prioritize, and track academic tasks.
- **Smart Study Planner:** Schedule study sessions and prevent overlapping time slots.
- **Pomodoro Timer:** Improve concentration through structured focus and break intervals.
- **Assignment & Exam Tracker:** Manage deadlines with countdowns and status indicators.
- **Notes Management:** Store, organize, pin, and search study notes.
- **Productivity Analytics:** Visualize study patterns and subject-wise performance.
- **Gamification:** Earn XP, maintain streaks, and unlock achievement badges.
- **Study Assistant:** Generate study schedules, break down tasks, and receive priority recommendations.

## 🔄 System Workflow

The following flowchart illustrates the overall application workflow.

```mermaid
flowchart TD
    A([Start]) --> B[Open StudyFlow]
    B --> C[Dashboard]
    C --> D{Select Module}

    D --> E[Task Management]
    D --> F[Study Planner]
    D --> G[Pomodoro Timer]
    D --> H[Assignments & Exams]
    D --> I[Notes Management]
    D --> J[Study Assistant]

    E --> K[Update Application Data]
    F --> K
    G --> K
    H --> K
    I --> K
    J --> K

    K --> L[Save Data in LocalStorage]
    L --> M[Update Analytics & Progress]
    M --> N[XP, Streaks & Achievements]
    N --> C
```

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| React.js | Component-based user interface |
| Vite | Development server and build tool |
| Tailwind CSS | Responsive styling |
| React Router | Application navigation |
| Recharts | Productivity visualizations |
| Lucide React | Interface icons |
| LocalStorage | Client-side data persistence |
| JavaScript | Application logic |

## 🏗️ Application Architecture

```text
StudyFlow/
│
├── public/
├── src/
│   ├── components/     # Reusable UI components
│   ├── context/        # Application state and contexts
│   ├── data/           # Sample data and achievements
│   ├── pages/          # Main application modules
│   ├── utils/          # Helper functions and storage
│   ├── App.jsx         # Main application routing
│   └── main.jsx        # Application entry point
│
├── index.html
├── package.json
├── tailwind.config.js
└── vite.config.js
```

## 🚀 Getting Started

Follow these steps to run StudyFlow locally.

**1. Clone the repository**

```bash
git clone https://github.com/rimzhimsingh8-alt/projectForCollege.git
```

**2. Navigate to the project**

```bash
cd projectForCollege
```

**3. Install dependencies**

```bash
npm install
```

**4. Start the development server**

```bash
npm run dev
```

Open the local URL displayed in your terminal.

**5. Create a production build**

```bash
npm run build
```

## 🔮 Future Enhancements

- AI-powered personalized study recommendations using an LLM.
- Cloud-based database and user authentication.
- Cross-device synchronization.
- Calendar integration and automated reminders.
- Advanced academic performance insights.

## 🌐 Live Application

Explore StudyFlow:

https://studentperformace99.vercel.app

## 👩‍💻 Author

**Rimzhim Singh**

- GitHub: https://github.com/rimzhimsingh8-alt
- LinkedIn: https://linkedin.com/in/rimzhimsingh8-alt

---

<p align="center">
  **StudyFlow – Make Every Study Session Count!**
</p>
