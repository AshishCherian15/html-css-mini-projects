# Landing Page

> Completed as part of **HTML & CSS Bootcamp** — LetsUpgrade Bootcamp Program

A simple product landing page built with pure HTML and CSS. Includes a header with title and tagline, a navigation bar with working link styles, a hero section with a call-to-action button, a features section with 3 feature cards, and a footer. Demonstrates complete page structure and flexbox layout.

---

## Live Demo

[Add your live demo link here — deploy on Vercel or GitHub Pages]

---

## Screenshots

| View 1 | View 2 |
|---|---|
| ![Screenshot 1](screenshots/1.png) | ![Screenshot 2](screenshots/2.png) |

---

## Tech Used

- HTML5
- CSS3

---

## How to Run

1. Download `index.html`
2. Open in VS Code
3. Right-click and select **Open with Live Server**

---

## Key Concepts

| Concept | Purpose |
|---|---|
| `HTML page structure` | header, nav, section, footer semantic tags for clean layout |
| `CSS flexbox` | Used in nav bar and feature cards for side-by-side alignment |
| `flex-wrap` | Allows feature cards to stack vertically on smaller screens |
| `CSS hover` | Navbar links and hero button change style on hover |
| `max-width + margin:auto` | Centers the content and limits width on large screens |
| `CSS color theme` | Consistent blue #1a73e8 used across all interactive elements |
| `padding + margin` | Spacing between sections so page does not look cramped |
| `responsive design` | Media query makes sections stack on mobile screens |

---

## Core Code

```javascript
nav { display:flex; justify-content:center; gap:30px; background:#1558b0; padding:12px; }
nav a { color:white; text-decoration:none; font-weight:bold; transition:background 0.3s; }
nav a:hover { background:rgba(255,255,255,0.2); border-radius:4px; }

.features-grid { display:flex; justify-content:center; gap:24px; flex-wrap:wrap; }

.hero-btn { background:#1a73e8; color:white; padding:13px 32px; border-radius:8px; text-decoration:none; }
.hero-btn:hover { background:#1558b0; transform:scale(1.05); }
```

---

## Certificate

| Field | Details |
|---|---|
| Bootcamp | HTML & CSS Bootcamp |
| Completed by | Ashish Cherian |
| Date | 5 February 2026 |
| Certificate No | LUEHTMLFEB126257 |
| Verify | [www.letsupgrade.in/verify](https://www.letsupgrade.in/verify) |
| In collaboration with | NSDC, ITM Edutech, GDG MAD |

---

## Project Structure

```
03-landing-page/
├── index.html
├── README.md
└── certificate/
    └── LUEHTMLFEB126257.pdf
```

---
*Built during LetsUpgrade Bootcamp — 5 February 2026*
