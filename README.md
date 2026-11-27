<div align="center">

# ✨ Build With AI

### GDGoC AASTMT Aswan · AI-Assisted Education Assistant

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/docs/Web/JavaScript)
[![Google AI](https://img.shields.io/badge/Google%20AI-4285F4?style=for-the-badge&logo=google&logoColor=white)](https://ai.google.dev/)
[![GDGoC](https://img.shields.io/badge/GDGoC-AASTMT%20Aswan-34A853?style=for-the-badge)](#-acknowledgments)
[![License](https://img.shields.io/badge/License-Not%20specified-lightgrey?style=for-the-badge)](LICENSE)

**A frontend web prototype that explores how generative AI can support communication, information, and daily workflows across an academic community.**

</div>

---

## 📋 Table of Contents

- [Project Overview](#-project-overview)
- [What the Project Demonstrates](#-what-the-project-demonstrates)
- [System Roles](#-system-roles)
- [Key Features](#-key-features)
- [Technologies Used](#-technologies-used)
- [Repository Structure](#-repository-structure)
- [Core Files](#-core-files)
- [Getting Started](#-getting-started)
- [Running the Project](#-running-the-project)
- [VS Code Setup](#-vs-code-setup)
- [How the Frontend Is Organized](#-how-the-frontend-is-organized)
- [Current Data and State](#-current-data-and-state)
- [Possible User Workflows](#-possible-user-workflows)
- [AI-Assisted Development](#-ai-assisted-development)
- [Development Team](#-development-team)
- [Acknowledgments](#-acknowledgments)
- [Limitations](#-limitations)
- [Future Improvements](#-future-improvements)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🎯 Project Overview

**Build With AI** is a web development project created for the **“Build With AI”** event organized by **Google Developer Groups on Campus (GDGoC) at AASTMT Aswan**.

The project demonstrates how developers can use generative AI and modern web technologies to:

- Convert ideas into functional interfaces
- Build reusable frontend components
- Create a structured role-based web experience
- Accelerate frontend prototyping
- Translate requirements into interactive screens
- Reduce repetitive coding and design work

This repository contains a browser-based prototype divided into role-oriented modules:

- Student
- Teacher
- Secretary
- Registration staff
- Dean
- Manager

The repository should be viewed as an educational frontend prototype rather than a complete production-grade academic management platform.

---

## 💡 What the Project Demonstrates

### AI-Assisted Development

Generative AI was used to help:

- Generate interface structures
- Accelerate HTML and JavaScript implementation
- Design reusable components
- Explore application interactions
- Improve the development workflow
- Refine project ideas and prototypes

### Rapid Prototyping

The project moves from concept to a working interface faster by using:

- Plain HTML
- Vanilla JavaScript
- Modular JavaScript files
- Reusable components
- Browser storage
- Direct VS Code workflow

### Interface-Driven Design

The repository separates role-specific experiences while keeping shared frontend logic in reusable files.

---

## 🧑‍🤝‍🧑 System Roles

The application includes separate directories for users associated with an academic institution.

| Role | Directory | Intended purpose |
|---|---|---|
| Student | `assistant/student/` | Student-facing academic information and actions |
| Teacher | `assistant/teacher/` | Teacher-facing academic interactions |
| Secretary | `assistant/secrtary/` | Administrative secretary functionality |
| Registration | `assistant/reg/` | Registration and enrollment-related functionality |
| Dean | `assistant/dean/` | Dean-level institutional view |
| Manager | `assistant/manager/` | Management-level institutional view |

> The exact functionality depends on the files and interactions available in each role directory.

---

## 🧩 Key Features

- Role-oriented navigation
- Reusable JavaScript components
- Centralized state-management logic
- Browser-based operation
- Separate user views
- Frontend-only architecture
- AI-assisted development workflow
- VS Code launch configuration
- HTML and JavaScript implementation
- No mandatory frontend framework

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Page structure |
| CSS3 | Visual presentation |
| JavaScript | Interaction and state handling |
| Browser DOM | Dynamic interface updates |
| Google AI | AI-assisted design and development |
| VS Code | Development environment |

The repository uses approximately:

- **84.9% HTML**
- **15.1% JavaScript**

This makes it suitable for learning and reviewing the structure of a lightweight frontend application.

---

## 📁 Repository Structure

```text
Build-With-AI-Project/
│
├── .vscode/
│   └── launch.json
│       └── VS Code launch configuration
│
├── assistant/
│   ├── components.js
│   │   └── Reusable interface components
│   │
│   ├── stateManager.js
│   │   └── Centralized application state logic
│   │
│   ├── student/
│   │   └── Student role interface
│   │
│   ├── teacher/
│   │   └── Teacher role interface
│   │
│   ├── secrtary/
│   │   └── Secretary role interface
│   │
│   ├── reg/
│   │   └── Registration role interface
│   │
│   ├── dean/
│   │   └── Dean role interface
│   │
│   └── manager/
│       └── Manager role interface
│
├── README.md
└── LICENSE
```

> Some files or directories may change as the project continues to evolve.

---

## 📄 Core Files

### `assistant/components.js`

This file contains reusable JavaScript components.

It likely provides shared:

- Interface building blocks
- UI templates
- Reusable views
- DOM-generation helpers
- Consistent visual components

Keeping components in a separate file makes it easier to reuse interface elements without repeating the same JavaScript for every role.

### `assistant/stateManager.js`

This file contains the largest JavaScript implementation in the repository.

It is responsible for application-level state and likely manages:

- User selections
- Role-specific information
- Interface updates
- Stored application data
- Shared frontend interactions
- Communication between screens

When reviewing or updating the project, this file should be treated as a central runtime component.

### Role directories

Each role directory represents a different interface or workflow.

Examples include:

```text
assistant/student/
assistant/teacher/
assistant/secrtary/
assistant/reg/
assistant/dean/
assistant/manager/
```

They can contain HTML, CSS, JavaScript, assets, or role-specific supporting files.

### `.vscode/launch.json`

This file defines a launch configuration for opening or debugging the project inside Visual Studio Code.

Before running, verify that the launch configuration references the correct HTML entry file.

---

## 🚀 Getting Started

### Requirements

No backend framework is required by the repository structure.

The minimum requirements are:

- A modern web browser
- A code editor
- Optional: VS Code
- Optional: A local web server

Recommended browsers:

- Google Chrome
- Microsoft Edge
- Mozilla Firefox
- Safari

### Clone the Repository

```bash
git clone https://github.com/M7md-salah/Build-With-AI-Project.git
cd Build-With-AI-Project
```

---

## ▶️ Running the Project

### Option 1: Open with VS Code Live Server

1. Open the project in VS Code:

```bash
code .
```

2. Install the **Live Server** extension.
3. Locate the main HTML entry file.
4. Right-click the file.
5. Select **Open with Live Server**.

The browser will open a local address similar to:

```text
http://127.0.0.1:5500/
```

Using a local server is recommended because it produces a cleaner development environment than opening HTML files directly.

### Option 2: Use Python

Run the project from the repository root:

```bash
python -m http.server 5500
```

Open:

```text
http://localhost:5500/
```

This method does not modify the project or require Node.js.

### Option 3: Open an HTML File Directly

A basic HTML page may open using:

```text
File > Open in browser
```

However, direct file access may limit JavaScript modules, browser APIs, or relative asset loading.

---

## 🧩 VS Code Setup

The repository includes:

```text
.vscode/launch.json
```

Open VS Code:

```bash
code .
```

Press:

```text
F5
```

Then select the appropriate launch configuration.

If the launch configuration does not open the expected page:

1. Identify the main HTML entry file.
2. Update `launch.json`.
3. Use a local server.
4. Reopen the project in VS Code.

---

## 🏗️ How the Frontend Is Organized

The project follows a lightweight modular structure:

```text
Role directory
   ↓
HTML interface
   ↓
shared components.js
   ↓
shared stateManager.js
   ↓
browser DOM updates
```

### HTML

HTML defines:

- Page structure
- Buttons
- Sections
- Forms
- Role-specific screens
- Navigation elements

### JavaScript

JavaScript defines:

- User interactions
- Component rendering
- State updates
- Dynamic content
- Shared application behavior

### State

State is central to the prototype:

```text
User action
   ↓
State update
   ↓
Interface re-render
   ↓
Updated browser view
```

The exact state storage mechanism should be confirmed in `stateManager.js`.

---

## 💾 Current Data and State

Because this is primarily an HTML and JavaScript project, it may use:

- Browser memory
- JavaScript objects
- `localStorage`
- `sessionStorage`
- Static arrays
- Mock records

These approaches are useful for a prototype but are not a replacement for a secure backend database.

Before production use, replace mock or browser-only storage with:

- A backend API
- Authentication
- Database storage
- Server-side authorization
- Input validation
- Audit logging

---

## 🔄 Possible User Workflows

Depending on the interfaces implemented, the project may support:

### Student workflow

```text
Open the student view
  ↓
Review academic information
  ↓
Submit or view available actions
  ↓
Receive interface feedback
```

### Secretary workflow

```text
Open the secretary view
  ↓
Manage administrative information
  ↓
Review or update records
  ↓
Display an updated interface
```

### Registration workflow

```text
Open the registration view
  ↓
Enter or review registration data
  ↓
Process the frontend action
  ↓
Return confirmation or validation feedback
```

### Dean or manager workflow

```text
Open the administrative view
  ↓
Review institutional information
  ↓
Navigate role-specific sections
  ↓
Monitor the current displayed state
```

---

## 🤖 AI-Assisted Development

This repository was created as an example of a development process enhanced by generative AI.

AI may have helped with:

- Code scaffolding
- Component creation
- Interface wording
- Layout exploration
- Repetitive JavaScript generation
- Debugging ideas
- Documentation
- Rapid experimentation

AI output should always be reviewed by developers because it may contain:

- Incorrect assumptions
- Unnecessary code
- Security risks
- Accessibility issues
- Incomplete validation
- Missing browser compatibility
- Data inconsistencies

A strong development workflow combines:

```text
AI assistance
  +
Human review
  +
Testing
  +
Security review
  =
Reliable implementation
```

---

## 👨‍💻 Development Team

- **Mohamed Salah Al Dien** — [LinkedIn Profile](https://www.linkedin.com/in/mohamed-salah-aldein-556441262)
- **Adham Hossam**

---

## 🙏 Acknowledgments

Special thanks to:

- **Google Developer Groups on Campus**
- **Arab Academy for Science, Technology and Maritime Transport**
- **GDGoC AASTMT Aswan**
- The Build With AI organizers
- Event mentors and participants
- Everyone who supported the rapid prototyping process

---

## ⚠️ Limitations

This repository may currently have these limitations:

- No confirmed production backend
- No confirmed database
- No confirmed authentication system
- No confirmed authorization system
- Possible use of mock or browser-only data
- Role interfaces may be incomplete
- No automated test suite
- No formal build pipeline
- No package or dependency manager
- No confirmed API integration
- No license currently included
- No deployment instructions for a hosting platform
- Limited documentation for each role interface

The project should be treated as a hackathon or educational prototype unless these areas are implemented.

---

## 🌱 Future Improvements

### Product improvements

- Add a proper backend
- Add PostgreSQL, MongoDB, or another database
- Add authentication
- Add role-based authorization
- Add protected API endpoints
- Add server-side validation
- Add a real AI assistant integration
- Add Arabic and English language support
- Add a responsive mobile layout
- Add dark mode
- Add notifications
- Add data export
- Add search and filtering

### Engineering improvements

- Convert the project to a modern frontend framework
- Add a `package.json`
- Add build scripts
- Add ESLint
- Add Prettier
- Add automated unit tests
- Add browser end-to-end tests
- Add environment variables
- Add API documentation
- Add CI/CD workflows
- Add accessibility testing
- Add deployment configuration

### Documentation improvements

- Add screenshots
- Add a demo link
- Add architecture diagrams
- Add route documentation
- Add component documentation
- Add state-management documentation
- Add role permissions
- Add setup troubleshooting

---

## 🔒 Security Considerations

Do not place sensitive information in browser JavaScript.

Before deployment, verify:

- Authentication is handled securely
- Authorization is checked on the server
- API keys are not committed to JavaScript or Git
- User input is validated
- Stored data cannot be modified through browser access
- External AI API calls are protected
- HTTPS is used
- Personal information is handled according to applicable regulations

---

## 🤝 Contributing

Contributions are welcome.

1. Fork the repository.
2. Create a branch:

```bash
git checkout -b feature/improve-interface
```

3. Make and test your changes.
4. Commit:

```bash
git add .
git commit -m "Improve role-based interface"
```

5. Push:

```bash
git push origin feature/improve-interface
```

6. Open a pull request.

Good contributions should include:

- Clear screenshots
- Browser information
- Steps for testing
- Responsible mobile responsiveness
- Accessible HTML
- No credentials or API keys
- No unrelated generated files

---

## 📜 License

No license file is currently included in this repository.

A license should be added before the project is reused, redistributed, or used commercially.

Recommended questions before choosing a license:

- Will organizations be allowed to modify the project?
- Should commercial use be permitted?
- Will contributors retain attribution?
- Is the project intended to remain open source?

---

<div align="center">

## 🌟 Built to Learn

### AI-powered ideas. Human-led engineering. Future-ready education.

</div>
