# Portfolio Website - Assignment 2

**Name:** Mayank
**Course:** B.Tech AIML - Section F
**Project:** One-Page Portfolio Website (Semantic HTML)

## About the Project
A one-page personal portfolio built with semantic HTML (Lab 1) and styled with
an external stylesheet, `style.css` (Lab 2). It has a hero section, About,
Projects, Skills and Contact sections, with internal navigation and
accessibility features.

## Folder Structure
```
portfolio-project/
├── index.html
├── style.css
├── README.md
└── images/
    └── profile.jpg
```

## Features
- Semantic tags: `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<figure>`, `<footer>`
- "Skip to main content" link for accessibility
- Internal navigation links: Home, About, Projects, Skills, Contact
- Hero section with title and short introduction
- Profile image with descriptive `alt` text
- Three projects listed using `<article>` elements
- Skills table with learning levels
- Contact form (Name, Email, Message) with `label`, `placeholder` and `required`
- "Back to top" link in the footer
- Clean, indented code with lowercase file names and no spaces

### CSS Features (Assignment 2)
- External stylesheet linked in `<head>`; all styling is in `style.css` only
- Element, class and ID selectors
- Color theme with HEX values (deep blue `#1e3a8a`, amber `#f59e0b`, light `#f1f5f9`)
- Google Font: Poppins
- Box model: padding, margin, borders and shadows on sections
- Styled navigation bar with hover effects (sticky, `position: sticky`)
- Positioning: `fixed` Back-to-Top button, `absolute` badge on the profile image inside a `relative` container, `static` default flow
- Skills table with borders, alternating row colors and centered layout
- Buttons with background color, padding, `border-radius` and hover effects
- `<hr>` separators and box shadow on the profile image
- Smooth scrolling and a responsive layout for small screens

## How to Run
1. Download or unzip the `portfolio-project` folder.
2. Open `index.html` in any web browser (double-click it).
3. Click the menu links, check the image, and try the contact form.

## Self-Check
- [x] All navigation links scroll to the correct sections
- [x] Image has alt text
- [x] Form fields are labeled and required
- [x] Code is properly indented
- [x] All sections are styled and the table and form are centered
- [x] Hover effects and smooth scrolling work

## Notes
The Google Font needs an internet connection; Arial is used as the fallback.
The contact form uses `action="#"`, so it does not send data anywhere. A
backend can be connected in a future lab.
