# 🏙️ City Focus Media - Digital Marketing Agency Website

Welcome to the official repository for **City Focus Media**. This is a high-performance, visually striking landing page designed for a modern digital marketing agency. Built with **Tailwind CSS**, it features a bold **Red + White** color scheme, smooth interactions, and conversion-focused layouts.

##  Key Features

-   **🎨 Premium Red & White Theme:** A unique, high-contrast color palette (`#d90429` Primary) that stands out without being overwhelming.
-   **📱 Fully Responsive:** Perfectly optimized for mobile, tablet, and desktop devices using Tailwind's utility-first grid system.
-   **⚡ High-Converting Contact Section:** Split-layout design featuring a dynamic image card with an integrated "Call Now" overlay and a clean, accessible lead generation form.
-   **❓ Interactive FAQ Accordion:** Smooth, JavaScript-powered expand/collapse functionality with custom red accent borders and icon rotation animations.
-   **🚀 Modern Typography:** Uses 'Inter' font family for clean, professional readability across all sections.
-   **🖼️ Optimized Assets:** High-quality Unsplash placeholders ready to be replaced with your actual agency portfolio images.

## 🛠️ Tech Stack

| Technology | Purpose |
| :--- | :--- |
| **HTML5** | Semantic structure and accessibility |
| **Tailwind CSS** | Utility-first styling, responsive design, and theming |
| **JavaScript (Vanilla)** | Lightweight accordion logic and DOM manipulation |
| **Font Awesome** | Professional icons for UI elements and social links |
| **Google Fonts** | Inter font family for modern typography |

## 🚀 Getting Started

### Prerequisites
-   A modern web browser (Chrome, Firefox, Safari, Edge)
-   Basic understanding of HTML/CSS/JS (optional, for customization)

### Installation & Setup

1.  **Clone or Download** this repository to your local machine.
2.  Open the `index.html` file in your preferred code editor (VS Code recommended).
3.  Ensure you have an active internet connection to load:
    -   Tailwind CSS CDN
    -   Font Awesome Icons
    -   Google Fonts
    -   Unsplash Placeholder Images

### Running Locally
Simply open `index.html` in your browser. No build step or Node.js required for the basic version!

> ** Pro Tip:** For production, consider setting up a proper Tailwind build process using PostCSS to purge unused CSS and improve performance.

## 🎨 Customization Guide

### Changing Colors
All primary colors are defined using Tailwind arbitrary values. To change the brand red:
1.  Search for `[#d90429]` in your HTML files.
2.  Replace with your desired hex code (e.g., `[#ef233c]` for a brighter red).
3.  Update the hover states `[#ef233c]` accordingly.

### Updating Content
-   **Images:** Replace Unsplash URLs in `<img>` tags with your own assets.
-   **Phone Numbers:** Update the numbers in the "Call Us Now" overlay card.
-   **FAQ:** Edit the text inside `.accordion-body` divs to match your actual services.
-   **Form Fields:** Add/remove inputs in the contact form as needed.

## 📂 Project Structure

```text
city-focus-media/
├── index.html          # Main landing page with all sections
├── README.md           # Project documentation
└── assets/             # (Optional) Local images, logos, fonts
    ├── images/
    └── icons/