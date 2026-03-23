# Product Card

> Completed as part of **Product Card Essentials Mini Project Workshop** — LetsUpgrade Bootcamp Program

A product card UI component - the kind you see on every e-commerce website like Amazon and Flipkart. Displays product image, title, description, price, rating and an Add to Cart button. Demonstrates visual hierarchy, spacing, hover effects, and card layout using pure HTML and CSS.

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
| `CSS box-shadow` | Gives the card a subtle shadow to make it float above background |
| `border-radius` | Rounds the card corners for a modern look |
| `object-fit: cover` | Makes product image fill its container without stretching |
| `CSS hover state` | Changes button color and lifts card on mouse hover |
| `flexbox` | Centers the card on the page vertically and horizontally |
| `CSS transition` | Smoothly animates hover effects on button and card |
| `visual hierarchy` | Larger font for name, prominent color for price, subtle text for description |
| `padding` | Creates breathing room inside the card so content is not cramped |
| `max-width` | Limits card width so it does not stretch too wide on large screens |

---

## Core Code

```javascript
.card { background:#fff; border-radius:12px; box-shadow:0 4px 16px rgba(0,0,0,0.12); overflow:hidden; transition:transform 0.3s ease; }
.card:hover { transform:translateY(-6px); }

.card img { width:100%; height:220px; object-fit:cover; }

.btn { background:#1a73e8; color:white; padding:12px; border-radius:8px; border:none; cursor:pointer; transition:background 0.3s; }
.btn:hover { background:#1558b0; transform:scale(1.03); }
```

---

## Certificate

| Field | Details |
|---|---|
| Bootcamp | Product Card Essentials Mini Project Workshop |
| Completed by | Ashish Cherian |
| Date | 20 February 2026 |
| Certificate No | LUEPCFEB12635 |
| Verify | [www.letsupgrade.in/verify](https://www.letsupgrade.in/verify) |
| In collaboration with | NSDC, ITM Edutech, GDG MAD |

---

## Project Structure

```
02-product-card/
├── index.html
├── README.md
└── certificate/
    └── LUEPCFEB12635.pdf
```

---
*Built during LetsUpgrade Bootcamp — 20 February 2026*
