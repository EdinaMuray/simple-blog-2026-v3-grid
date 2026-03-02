# Personal Blog — HTML & CSS Project

A multi-page static website built using pure HTML5 and CSS3.

Originally based on a 2020 bootcamp assignment, this project was rebuilt from scratch with a stronger focus on clean structure, maintainable CSS architecture, and accessibility fundamentals.

---

## 📄 Pages

- Home
- Blog
- About
- Contact

Each page has its own dedicated CSS file, with shared global rules in `main.css`.

---

## ✨ Features
  
- Float and Grid based layout  
- Component-based CSS structure  
- Clean semantic HTML5 markup   
- Accessible forms with proper labels and focus states  

---

## 🧱 Architecture Approach

The CSS follows a layered structure:

1. **Global base styles** (reset, typography, layout utilities)
2. **Reusable components**
3. **Modifiers**
4. **Responsive adjustments**

### File Structure

css/
├── main.css (global styles, layout, navigation, footer)
├── home.css
├── blog.css
├── about.css
└── contact.css


Clear separation rules:

- Global utilities remain inside `main.css`
- Page-specific components exist only in their respective CSS files
- No style leakage between pages

---

## 📏 Spacing System

The layout uses a consistent EM-based rhythm:

- 0.75em  
- 1.5em  
- 2.25em  
- 3em  

Paragraph spacing is defined globally and overridden only when necessary.

---

## ♿ Accessibility Considerations

- `:focus-visible` for keyboard navigation  
- Visible focus outlines  
- Proper `alt` attributes on images  
- Semantic HTML structure (`header`, `main`, `section`, `article`, `aside`)  
- Accessible form labels and focus states  

---

## 🛠️ Technologies Used

- **HTML5**
- **CSS3**  
- Flex - Grid based layout  
- No frameworks  
- No JavaScript  
- No build tools  

---

## 🚀 How to Run Locally

1. Clone the repository:

git clone https://github.com/
<your-username>/personal-blog


2. Open `index.html` in your browser.

No installation or build process required.

---

## 🎯 What This Project Demonstrates

- Strong understanding of semantic HTML  
- Manual layout construction using flex and grid 
- Clean CSS organization and separation of concerns  
- Spacing system discipline  
- Accessibility awareness  
- Ability to refactor and iterate toward cleaner architecture
- Building a simple website from scratch
- Organizing multi-page projects   

---

## 📄 Notes
This project is a modernized version of a 2020 bootcamp assignment, rebuilt from scratch for cleaner structure and readability.

---

## 📌 Project Status

Actively refined through multiple internal iterations, focusing on improving structure, spacing consistency, and maintainability.

This project represents a deliberate exercise in writing clean, structured CSS without relying on modern layout abstractions.