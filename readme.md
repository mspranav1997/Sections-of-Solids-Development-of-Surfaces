# Sections of Solids & Development of Surfaces

An interactive Engineering Graphics web application designed for students and educators to visualize cutting planes in 3D, construct orthographic projections, derive true shapes via auxiliary planes (`X1Y1`), and unfold lateral surface developments.

**Developed by Pranav MS, CAPE College, Punnapra**

---

## ✨ Key Features

- **Orthographic Projections & True Shape:**
  - Automatically generates **Front View**, **Top View**, and section plane traces (**VT** / **HT**).
  - Projects perpendicular auxiliary lines across a parallel **X1Y1** reference line to construct the true shape with standard 45° forest-green hatching.
  - Supports a **5-Stage Construction Stepper** (`Stage 1/5` to `Stage 5/5`) so students can follow the drawing construction step-by-step.
- **Development of Surfaces:**
  - Unfolds lateral surfaces without distortion using parallel-line development (prisms & cylinders) and radial-line development (pyramids & cones).
  - Includes an option to attach the base polygon and supports specialized textbook cases such as the shortest path of an insect on a cone.
- **Interactive 3D Viewport:**
  - Built with Three.js to display the retained solid, semi-transparent cutting plane, highlighted cut surface, and ghosted removed portion.
  - Supports orbit (left-drag), pan (right-drag / `Shift` + drag), and zoom (scroll wheel).
- **Textbook Problem Bank (`Q1`–`Q12`):**
  - Preloaded with 12 standard university Engineering Graphics problems covering square, pentagonal, and hexagonal prisms/pyramids, cones, and cylinders.
- **Self-Check & Export:**
  - Real-time engineering verification panel displaying scale (`1:X`), true axis height, ground contact points, and True Shape dimensions (`L` & `W`).
  - Export drawing sheets directly as high-resolution **PNG** images or print-ready **PDF** sheets (`ALL DIMENSIONS ARE IN MM`).

---

## 🚀 Quick Start

1. **Live Web App (GitHub Pages):**
   Once GitHub Pages is enabled on this repository, open the published `https://<your-username>.github.io/<repo-name>/` URL in any modern browser.
2. **Run Locally:**
   Download or clone this repository and double-click `index.html` to open it directly in Chrome, Edge, Firefox, or Safari—no build tools or local server required.

---

## 📁 Repository Structure

```text
├── index.html                        # Main single-file web application
├── student_manual_interactive.html   # Interactive student guide & self-check quiz
├── README.md                         # Project documentation
└── LICENSE                           # MIT Open-Source License
```

---

## 🛠️ Technologies Used

- **HTML5 & CSS3** (Responsive layout & print-ready A4/sheet formatting)
- **Vanilla JavaScript (ES6+)** (3D half-space clipping, kinematic resting transformations, and SVG orthographic/development engine)
- **Three.js (`r128`)** (Interactive 3D WebGL solid & section plane visualization)

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.