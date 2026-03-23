# Personal Profile Webpage

> Completed as part of **HTML & CSS Bootcamp** — LetsUpgrade Bootcamp Program

A personal profile webpage with header, about section with profile image and bio text, skills section with styled badges, and a contact section with a colored border card. Demonstrates complete page structure, image usage, flexbox layout, and responsive design.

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
| `semantic HTML structure` | header, section, footer tags give the page logical sections |
| `img tag` | Displays profile photo with proper alt text for accessibility |
| `object-fit:cover` | Makes circular profile photo fill without distortion |
| `border-radius:50%` | Makes the profile image a perfect circle |
| `flexbox in about section` | Places image and text side by side with a gap between them |
| `flex-wrap` | Drops image above text on mobile screens when width is too small |
| `skills badges` | Inline-block spans with background color styled as tags |
| `border on card` | Contact section card has a colored border to visually stand out |
| `CSS variables / consistent theme` | Same blue #1a73e8 used consistently across all elements |

---

## Core Code

```javascript
.profile-image-box img { width:130px; height:130px; border-radius:50%; object-fit:cover; border:4px solid #1a73e8; }

.about-section { display:flex; gap:24px; align-items:flex-start; flex-wrap:wrap; }

.skills-list li { background:#e8f0fe; color:#1a73e8; padding:7px 18px; border-radius:20px; font-size:0.88rem; font-weight:bold; }

.contact-card { border:2px solid #1a73e8; border-radius:12px; padding:26px; }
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
06-personal-profile/
├── index.html
├── README.md
└── certificate/
    └── LUEHTMLFEB126257.pdf
```

---
*Built during LetsUpgrade Bootcamp — 5 February 2026*
