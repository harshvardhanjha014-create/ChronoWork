# ⏳ ChronoWork
### Proof-of-Process Version Control for Academic Workspaces

**ChronoWork** is a proof-of-process version control workspace designed to track the evolution of college assignments, research papers, circuit designs, and technical projects.

Unlike conventional submission systems that primarily preserve the final output, ChronoWork aims to capture the journey behind it — tracking revisions, documenting progress, preserving research provenance, and establishing a verifiable history of work.

> **The goal is simple: Don't just prove what you submitted. Prove how you built it.**

---

## 🚀 The Problem

Academic submissions often focus entirely on the final deliverable, overlooking the process through which it was created.

This creates several problems:

- No structured record of day-to-day academic progress.
- Difficulty tracking revisions and identifying changes between drafts.
- Limited visibility into how assignments evolve over time.
- Research sources and AI-assisted contributions can become difficult to trace.
- No unified workspace for documenting different types of academic work.

## 💡 The Solution: ChronoWork

ChronoWork introduces a unified workspace that aims to make academic progress traceable, organized, and verifiable.

It combines version tracking, revision history, visual documentation, research provenance, and cryptographic verification into a single platform.

---

## ✨ Key Features

### 1. Unified Assignment Workspaces
- Create individual workspaces for different assignments and projects.
- Organize work using categories such as:
  - Research Papers & Reports
  - Circuit Design & Tinkercad Labs
  - Problem Sets
  - Personal Projects
- Switch between multiple workspaces through a centralized dashboard.

### 2. Day-by-Day Revision Tracking
- Maintain chronological checkpoints of academic progress.
- Preserve different stages of an assignment.
- Track how work evolves throughout its development.

### 3. Word Count & Progress Metrics
- Display the current word volume.
- Monitor the number of recorded checkpoints.
- Provide progress-related indicators through the dashboard.

### 4. Cryptographic Integrity
ChronoWork's planned verification architecture incorporates:

- SHA-256 hashing for checkpoint integrity.
- Hash chaining to establish relationships between successive checkpoints.
- Optional Ed25519 server-signed receipts.
- Tamper-evident revision histories.

### 5. Research & AI Provenance
A planned provenance layer designed to document:
- Research sources.
- AI-assisted contributions.
- Supporting references.
- The evolution of academic content.

### 6. Visual Documentation
Support for documenting work through:
- Circuit diagrams.
- Screenshots.
- Research figures.
- Assignment revisions.
- Other relevant project artifacts.

### 7. Customizable Interface
- Dark Mode and Light Mode.
- Persistent theme preferences.
- Browser-based workspace persistence.
- Clean, responsive dashboard interface.

---

## 🖥️ Platform Preview
<img width="1280" height="708" alt="image" src="https://github.com/user-attachments/assets/88182173-9593-483c-ad91-9c19caab9afd" />

<img width="1280" height="658" alt="image" src="https://github.com/user-attachments/assets/338ffb69-6dce-4731-b14d-35c2c7680442" />

<img width="1280" height="709" alt="image" src="https://github.com/user-attachments/assets/8d2d1247-23f9-4c23-bc03-2fda48d1ca8f" />





---

## ⚙️ Tech Stack

| Technology | Purpose |
|---|---|
| HTML5 | Application structure |
| Tailwind CSS | Styling and responsive UI |
| JavaScript (ES6+) | Application logic and interactions |
| LocalStorage API | Persistent browser-side storage |
| SHA-256 | Planned cryptographic integrity layer |
| Ed25519 | Planned server-signed verification receipts |

---

## 📂 Project Structure

```text
ChronoWork/
│
├── index3.html
│
├── screenshots/
│   ├── dashboard.png
│   ├── workspace.png
│   └── progress.png
│
└── README.md
```

---

## 🛠️ Getting Started

### Prerequisites
- A modern web browser.
- An internet connection for loading Tailwind CSS and Google Fonts through their CDNs.

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/harshvardhanjha014-create/ChronoWork.git
```

**2. Navigate to the project directory**

```bash
cd ChronoWork
```

**3. Launch the application**

Open `index3.html` directly in your browser.

Alternatively, use VS Code Live Server to run the application locally.

No backend installation or package manager is currently required.

---

## 🔐 Data Persistence

The current implementation uses browser LocalStorage to preserve:

- Custom assignment workspaces.
- Workspace metadata.
- Initial checkpoint information.
- Theme preferences.

Data is stored locally within the browser and is not synchronized across devices.

The cryptographic verification and server-side receipt architecture are part of the planned development direction.

---

## 🗺️ Development Roadmap

| Feature | Status |
|---|---|
| Dashboard interface | ✅ Implemented |
| Dark / Light Mode | ✅ Implemented |
| Custom workspace creation | ✅ Implemented |
| Workspace categorization | ✅ Implemented |
| LocalStorage persistence | ✅ Implemented |
| Workspace deletion | ✅ Implemented |
| Revision comparison (Word Diff) | 🔄 Planned |
| Actual SHA-256 hash chaining | 🔄 Planned |
| Circuit diagram snapshots | 🔄 Planned |
| Screenshot attachments | 🔄 Planned |
| Research source provenance | 🔄 Planned |
| AI contribution tracking | 🔄 Planned |
| Ed25519 signed receipts | 🔄 Planned |
| Cross-device synchronization | 🔄 Planned |

---

## 🎯 Vision

ChronoWork aims to introduce a more transparent approach to academic submissions.

In an environment where AI-assisted work is becoming increasingly common, the ability to demonstrate the development process behind an assignment can become just as important as the final result.

Rather than treating academic work as a single submission, ChronoWork treats it as an evolving sequence of documented contributions.

**Because the process deserves a version history too.**

Note:Built as a personal proof-of-process prototype using AI-assisted code generation guided by iterative feature design and testing
---

## 👨‍💻 Author

**Harshvardhan Jha**

Computer Science & Engineering  
PES University, Bengaluru

GitHub: [@harshvardhanjha014-create](https://github.com/harshvardhanjha014-create)

---

## 📜 License

This project is currently under development. Licensing and distribution terms will be defined in a future release.
