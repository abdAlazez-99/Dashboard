# DarkPan — Modern Admin Dashboard

A sleek, dark-themed responsive admin dashboard built with pure HTML5, CSS3, and custom inline SVG charts—without relying on external JavaScript charting libraries or CSS frameworks. Designed for clarity, fast performance, and clean data visualization.

<p align="center">
  <img src="img/preview.png" alt="DarkPan Admin Dashboard Preview" width="100%">
</p>

## ✨ Features

- **Dark UI Aesthetic** — High-contrast dark interface with bold crimson accents (`#eb1616`) for clear visual hierarchy.
- **Collapsible Sidebar & Top Navbar** — Fixed navigation drawer with user profile status, search bar, messages, and notification dropdowns.
- **KPI Summary Cards** — Clean metric cards tracking Today Sale, Total Sale, Today Revenue, and Total Revenue.
- **Recent Sales Data Table** — Responsive, structured transaction table with status badges and action buttons.
- **Interactive Dashboard Widgets** — Dedicated sections for Recent Messages, Calender/Schedule overview, and a To-Do List task manager.
- **Custom CSS Utility System** — Reusable utility classes and CSS custom properties for consistent spacing, flexbox/grid alignment, and maintainable styling.
- **Fully Responsive Layout** — Adapts seamlessly across desktop, tablet, and mobile viewports.

## 🛠️ Built With

| Technology | Purpose |
|---|---|
| HTML5 | Semantic dashboard structure (`aside`, `header`, `main`, `footer`) |
| CSS3 | Dark theme styling, layout architecture, and transitions |
| CSS Grid & Flexbox | Multi-column widget grids and responsive alignment |
| CSS Variables | Centralized color palette and design tokens |
| Font Awesome | Dashboard navigation and status icons |

## 📁 Project Structure

```text
Dashboard/
├── css/
│   ├── all.min.css        # Font Awesome core stylesheet
│   ├── framework.css      # Custom reusable CSS utility classes
│   └── style.css          # Main dashboard layout, dark theme & responsive styles
│
├── img/                   # User avatars & dashboard visual assets
├── webfonts/              # Font Awesome icon font files
│
├── index.html             # Main semantic HTML5 dashboard entry point
├── README.md              # Project documentation
└── .gitignore             # Git ignored files configuration
