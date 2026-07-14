# 🔗 Social Links Profile

A sleek, responsive social links profile card — built as a solution to the [Frontend Mentor Social Links Profile challenge](https://www.frontendmentor.io/challenges/social-links-profile-UG32l9m6dQ). Displays a user's avatar, name, location, and bio, along with styled, interactive links to their social media profiles.

![preview](./preview.jpg)

**🔴 Live Demo:** [codextalha.github.io/Social-link-profile](https://codextalha.github.io/Social-link-profile/)

---

## 📋 Table of Contents

- [Features](#-features)
- [Built With](#-built-with)
- [Getting Started](#-getting-started)
- [Project Structure](#-project-structure)
- [What I Learned](#-what-i-learned)
- [Author](#-author)

---

## ✨ Features

- Clean, dark-themed profile card with avatar, name, location, and bio
- Five styled social links (GitHub, Frontend Mentor, LinkedIn, Twitter, Instagram)
- Hover and focus states on all interactive elements
- Fully responsive — adapts from mobile to desktop
- Built with semantic, accessible HTML

## 🛠 Built With

- **Semantic HTML5**
- **CSS3** — Custom Properties, Flexbox
- Responsive design with media queries
- Google Fonts (Inter)

## 🚀 Getting Started

No build tools or dependencies required — it's a static HTML/CSS project.

1. **Clone the repository**
   ```bash
   git clone https://github.com/CodexTalha/Social-link-profile.git
   ```
2. **Open the project folder**
   ```bash
   cd Social-link-profile
   ```
3. **Open `index.html`** in your browser (or use the VS Code "Live Server" extension for auto-reload).

## 📁 Project Structure

```
Social-link-profile/
├── index.html          # Main HTML markup
├── style.css           # Styling (Flexbox, custom properties, media queries)
├── avatar-jessica.jpeg  # Profile avatar image
├── design/             # Original design reference images
├── assets/
│   ├── fonts/           # Local font files
│   └── images/          # Icons and other images
└── README.md
```

## 💡 What I Learned

Styling the social link buttons was tricky at first — getting the width, padding, and hover states to feel consistent took some trial and error. Working through it helped me get a much better handle on **Flexbox** for laying out both the card itself and the list of links inside it.

```css
.links a {
  display: block;
  width: 270px;
  font-family: 'Inter', sans-serif;
  font-size: 14px;
  font-weight: 600;
  color: hsl(0, 0%, 100%);
  text-decoration: none;
  padding: 14px 0;
  background-color: hsl(0, 0%, 20%);
  border-radius: 8px;
  text-align: center;
}
```

## 👤 Author

- Frontend Mentor — [@CodexTalha](https://www.frontendmentor.io/profile/CodexTalha)
- GitHub — [@CodexTalha](https://github.com/CodexTalha)
