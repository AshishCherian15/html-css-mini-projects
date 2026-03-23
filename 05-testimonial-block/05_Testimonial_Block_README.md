# Testimonial Block

> Completed as part of **Testimonial Block Essentials Mini Project in HTML & CSS** — LetsUpgrade Bootcamp Program

A testimonial section for a website with 5 testimonial cards displayed in a responsive flex grid. Each card has a quote mark, testimonial text, star rating, and user info with avatar (initials circle), name, and role. Cards lift on hover and stack vertically on mobile.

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
| `flexbox flex-wrap` | Arranges cards side by side on desktop, wraps to vertical on mobile |
| `flex:1 1 280px` | Each card takes equal space but shrinks below 280px minimum width |
| `CSS hover + transform` | Cards lift up 5px on hover with box-shadow deepening |
| `border-top colored` | Each card has a unique accent color border on top |
| `avatar initials` | CSS circle div with centered text shows user initials as placeholder for photo |
| `nth-child selector` | CSS targets every alternate card to give different accent colors |
| `box-shadow` | Gives cards depth and elevation above the background |
| `star rating` | Unicode star characters styled in gold color for visual rating |

---

## Core Code

```javascript
.testimonials-container { display:flex; flex-wrap:wrap; gap:22px; justify-content:center; }

.card { flex:1 1 280px; max-width:320px; border-top:4px solid #1a73e8; }
.card:hover { transform:translateY(-5px); box-shadow:0 10px 24px rgba(0,0,0,0.13); }

.card:nth-child(2) { border-top-color:#27ae60; }
.card:nth-child(3) { border-top-color:#e67e22; }

.avatar { width:46px; height:46px; border-radius:50%; display:flex; align-items:center; justify-content:center; }
```

---

## Certificate

| Field | Details |
|---|---|
| Bootcamp | Testimonial Block Essentials Mini Project in HTML & CSS |
| Completed by | Ashish Cherian |
| Date | 4 February 2026 |
| Certificate No | LUETBFEB12662 |
| Verify | [www.letsupgrade.in/verify](https://www.letsupgrade.in/verify) |
| In collaboration with | NSDC, ITM Edutech, GDG MAD |

---

## Project Structure

```
05-testimonial-section/
├── index.html
├── README.md
└── certificate/
    └── LUETBFEB12662.pdf
```

---
*Built during LetsUpgrade Bootcamp — 4 February 2026*
