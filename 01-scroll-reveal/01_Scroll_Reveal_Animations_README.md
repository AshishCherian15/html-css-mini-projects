# Scroll Reveal Animations

> Completed as part of **Scroll Reveal Animations Essentials Mini Project Workshop** — LetsUpgrade Bootcamp Program

A scroll reveal animations webpage where elements are hidden initially and animate into view as the user scrolls down. Uses the Intersection Observer API to detect when each element enters the viewport, then triggers a CSS fade-in and slide-up animation. Each element animates only once.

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
- JavaScript (Vanilla)

---

## How to Run

1. Download `index.html`
2. Open in VS Code
3. Right-click and select **Open with Live Server**

---

## Key Concepts

| Concept | Purpose |
|---|---|
| `CSS opacity` | Controls visibility: 0 = hidden, 1 = visible |
| `transform translateY` | Pushes element down initially, resets to 0 on reveal |
| `CSS transition` | Makes opacity and position changes animate smoothly |
| `Intersection Observer API` | Watches elements and fires callback when they enter viewport |
| `isIntersecting` | Boolean: true when element is on screen, false when not |
| `classList.add()` | Adds 'active' class to trigger CSS animation state |
| `observer.observe()` | Registers element with observer to start watching it |
| `observer.unobserve()` | Stops watching after animation plays - ensures one-time effect |
| `querySelectorAll()` | Selects all .reveal elements and returns them as NodeList |
| `forEach()` | Loops through all elements to register each with observer |

---

## Core Code

```javascript
/* Hidden state */
.reveal { opacity:0; transform:translateY(40px); transition:0.8s ease-out; }
/* Active state - added by JS */
.reveal.active { opacity:1; transform:translateY(0px); }

const reveals = document.querySelectorAll('.reveal');
const observer = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      entry.target.classList.add('active');
      observer.unobserve(entry.target);
    }
  });
});
reveals.forEach(el => observer.observe(el));
```

---

## Certificate

| Field | Details |
|---|---|
| Bootcamp | Scroll Reveal Animations Essentials Mini Project Workshop |
| Completed by | Ashish Cherian |
| Date | 12 February 2026 |
| Certificate No | LUESRAFEB12633 |
| Verify | [www.letsupgrade.in/verify](https://www.letsupgrade.in/verify) |
| In collaboration with | NSDC, ITM Edutech, GDG MAD |

---

## Project Structure

```
01-scroll-reveal/
├── index.html
├── README.md
└── certificate/
    └── LUESRAFEB12633.pdf
```

---
*Built during LetsUpgrade Bootcamp — 12 February 2026*
