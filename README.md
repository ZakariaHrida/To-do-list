<!-- prettier-ignore -->
# 🎩 To Do List — Black & White Minimalist

> A refined, elegant, static To‑Do web app with a strict Black & White aesthetic — polished UI, responsive layout, and lightweight interactions.

![hero](assets/preview.png)

---

🏷️ Built for: quick demos, learning front-end design, and small personal task tracking. All data is stored locally in your browser using `localStorage` (no backend required).

Badges
---

[![Pages](https://img.shields.io/badge/GitHub%20Pages-ready-222222?style=flat&logo=github)](https://github.com/ZakariHrida/to-do-list)
[![License](https://img.shields.io/badge/license-MIT-222222?style=flat)](./LICENSE)

---

✨ Features
- Pure Black & White color palette (pure `#000` / `#fff`) and tasteful grayscale accents
- Responsive layout powered by Flexbox — mobile friendly
- Smooth transitions (≈260ms), rounded corners, and soft shadows for a modern feel
- Drag & drop between columns (Pending / In Progress / Completed)
- Add, delete, and persist tasks in `localStorage`
- Datepicker, powered by jQuery UI (styled to match the theme)

---

Demo 🌐
---

If you enable GitHub Pages for this repo the site will be available at:

`https://ZakariHrida.github.io/to-do-list/`

Or preview locally (see Quick Start below).

---

Screenshots
---

Place a preview image at `assets/preview.png` to replace the hero above. For example:

```
assets/preview.png  # 1200×600 recommended
```

---

Quick Start (Local)
---

1. Open PowerShell and change to the project folder:

```powershell
cd 'C:\Users\zakar\Downloads\to-do-list-master\to-do-list-master'
```

2. Start a quick HTTP server and open the app:

```powershell
python -m http.server 8000; Start-Process 'http://localhost:8000'
```

3. The app will be served at `http://localhost:8000`.

---

Project Layout
---

- `index.html` — main HTML file
- `assets/todo.css` — theme + layout + animations (CSS variables, responsive rules)
- `assets/todo.js` — app logic (localStorage persistence, DnD, add/remove tasks)
- `lib/` — vendor libs (jQuery, jQuery UI, Bootstrap)
- `README.md` — this file

---

Usage Notes & Tips
---

- Add a task from the form in the right column. Tasks are saved locally and will persist across reloads.
- Drag tasks between columns to change their status. Drag a task into the **Drag Here to Delete** area to remove it.
- Pressing Enter in the title field currently will not submit the form — consider converting the Add button to a proper `submit` (recommended). I can do this for you.

Accessibility
---

- The site respects `prefers-reduced-motion` and reduces animations when enabled.
- Form fields include `aria-label` attributes and focus styles; more ARIA/keyboard improvements can be added.

---

Deployment
---

You can deploy this static site with GitHub Pages, Vercel, or Netlify.

- GitHub Pages: set Pages source to `main / (root)` in your repo Settings.
- Vercel: Import the repo and deploy — no build step required.
- Netlify: Create a new site from Git, publish directory `/`.

See the example commands in the repository for step-by-step push/deploy instructions.

---

Contributing
---

Contributions are welcome! Suggested improvements:

- Convert Add to a real form submit and wire a `submit` handler in `assets/todo.js`.
- Replace jQuery UI with a small vanilla datepicker to remove jQuery dependency.
- Add unit tests and a CI workflow (GitHub Actions) for automated checks.

If you'd like help implementing any of these, tell me which one and I will implement it.

---

License
---

This project is provided as-is for demonstration. Add a `LICENSE` file (MIT is common) if you plan to publish.

---

Author
---

ZakariHrida — thanks for the project! Reach out if you'd like me to push the repo for you or walk through deployment.
JumpyTodo – Modern To-Do List App

JumpyTodo is a clean, modern, and responsive to-do list web application built with HTML, CSS, and JavaScript. This project demonstrates the fundamentals of front-end development, including DOM manipulation, event handling, and data persistence, while providing a polished, user-friendly interface. It is designed to help users efficiently manage their tasks, stay organized, and increase productivity.

Features

Add Tasks: Quickly add new tasks to your list with a simple input field.

Mark as Completed: Easily mark tasks as done with a single click.

Delete Tasks: Remove tasks you’ve completed or no longer need.

Local Storage: Your tasks are saved in the browser, so they remain even after refreshing or closing the tab.

Responsive Design: Works seamlessly on desktops, tablets, and mobile devices.

Smooth Animations: Elegant transitions and hover effects for a polished user experience.

Minimal Black & White Theme: A modern, clean, and professional look with grayscale accents.

Screenshots

![alt text](image.png)

Tech Stack

HTML5 – Semantic and structured markup.

CSS3 – Modern styling with smooth animations and responsive design.

JavaScript – Handles all task logic, DOM updates, and local storage functionality.

Getting Started
Prerequisites

Any modern web browser (Chrome, Firefox, Edge, Safari).

Optional: A local server for testing (e.g., Live Server in VS Code) for smoother experience.

Installation

Clone this repository:

git clone https://github.com/yourusername/jumpytodo.git


Open the index.html file in your browser.

Start adding, completing, and deleting tasks immediately.

How It Works

Adding Tasks: Type your task in the input field and press the add button or Enter key.

Marking Tasks as Done: Click the checkbox or task item to mark it completed. Completed tasks are visually distinguished with a strike-through and color change.

Deleting Tasks: Click the delete icon to remove tasks permanently.

Persistence: All tasks are saved in the browser's local storage, ensuring they remain even after closing or refreshing the browser.

Project Structure
JumpyTodo/
├── index.html        # Main HTML file
├── style.css         # Styling for modern black & white theme
├── script.js         # JavaScript logic for task management
└── README.md         # Project documentation

Future Improvements

Add task categories and filters (Today, Upcoming, Completed).

Implement drag-and-drop sorting for tasks.

Add dark/light mode toggle for additional customization.

Enable user accounts and cloud storage to sync tasks across devices.


Why JumpyTodo?

This project is perfect for showcasing your front-end development skills. It combines:

HTML/CSS for clean layouts and modern design

JavaScript for dynamic interactivity

Local storage for persistence

Responsive design for multiple devices

Smooth animations and professional look

It demonstrates your ability to create polished, functional, and user-friendly web applications.