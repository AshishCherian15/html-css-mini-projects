# Survey Form

> Completed as part of **Survey Form Essentials: HTML & CSS Mini Project** — LetsUpgrade Bootcamp Program

A static user feedback survey form built with HTML and CSS. Collects full name, email, age, gender (radio buttons), topics of interest (checkboxes), and a comments textarea. Demonstrates proper use of all HTML form elements with clean styling and focus states.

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
| `<form> tag` | Wraps all input elements as a single form unit |
| `<label> + for attribute` | Links label text to its input field for accessibility |
| `input type=text` | Single line text input for name field |
| `input type=email` | Email input - browser validates @ format automatically |
| `input type=number` | Number input with min/max attributes for age |
| `input type=radio` | Radio buttons for gender - only one can be selected at a time |
| `input type=checkbox` | Checkboxes for topics - multiple can be selected |
| `<textarea>` | Multi-line text input for comments/feedback |
| `:focus CSS state` | Changes border color when user clicks on an input field |
| `accent-color` | Colors radio buttons and checkboxes to match theme |

---

## Core Code

```javascript
<form>
  <label for="name">Full Name</label>
  <input type="text" id="name" name="name" placeholder="e.g. Ravi Kumar" />

  <label for="email">Email</label>
  <input type="email" id="email" name="email" />

  <!-- Radio buttons - same name = only one selectable -->
  <input type="radio" name="gender" value="male" /> Male
  <input type="radio" name="gender" value="female" /> Female

  <!-- Checkboxes - multiple selectable -->
  <input type="checkbox" name="topic" value="webdev" /> Web Development
</form>
```

---

## Certificate

| Field | Details |
|---|---|
| Bootcamp | Survey Form Essentials: HTML & CSS Mini Project |
| Completed by | Ashish Cherian |
| Date | 9 February 2026 |
| Certificate No | LUESFFEB12678 |
| Verify | [www.letsupgrade.in/verify](https://www.letsupgrade.in/verify) |
| In collaboration with | NSDC, ITM Edutech, GDG MAD |

---

## Project Structure

```
04-survey-form/
├── index.html
├── README.md
└── certificate/
    └── LUESFFEB12678.pdf
```

---
*Built during LetsUpgrade Bootcamp — 9 February 2026*
