# 🧠 BrainNode (StudyMatrix Dashboard)

A full-stack **interactive study organizer and topic-tracking dashboard** built with **React**, **Vite**, **Tailwind CSS**, **Supabase**, and **Netlify Serverless Functions**.

---

## 🚀 Key Features

- 🗂️ **Sortable Topic Cards (`SortableTopicCard.jsx`)** – Organize, reorder, and structure study topics visually through an interactive card-based matrix.
- ☁️ **Supabase Cloud Backend (`supabase/`)** – Persistent database storage and backend integration to sync study topics and progress across sessions.
- ⚡ **Serverless API Layer (`netlify/functions/`)** – Scalable backend logic powered by Netlify Functions without managing dedicated servers.
- 🎨 **Responsive Tailwind UI** – Clean, modern interface styled with Tailwind CSS (`tailwind.config.js`) and PostCSS for smooth desktop and mobile workflows.

---

## 🧩 Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | `React` · `Vite` · `JavaScript (ES6+)` · `TypeScript` |
| **Styling** | `Tailwind CSS` · `PostCSS` · `CSS3` |
| **Backend & Database** | `Supabase` · `Netlify Functions` (Serverless) |

---

## 📂 Project Structure

```text
BrainNode/
├── netlify/functions/     # Serverless backend functions
├── supabase/              # Supabase database configuration & schemas
├── src/                   # Core React components, views & state logic
├── public/                # Static public assets
├── SortableTopicCard.jsx  # Interactive drag/sort study topic card component
├── tailwind.config.js     # Tailwind CSS theme configuration
├── vite.config.js         # Vite bundler configuration
└── package.json           # Dependencies & scripts
