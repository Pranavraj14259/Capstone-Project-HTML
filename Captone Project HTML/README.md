# Learnova — Online Learning Platform

A responsive static website created for **Web Dev I Lab Assignment 5: Capstone – Responsive Website Project**.

## Theme
Online Learning Platform.

## Sections and features
- Responsive header with brand name, navigation links, and a skip-to-content link.
- Hero banner with a tagline, calls to action, and a locally stored photograph of students collaborating around a laptop.
- Popular learning categories.
- Featured course cards with images, course descriptions, instructor names, ratings, duration, and sample prices.
- About / benefits section, learner testimonials, and three sample pricing plans.
- Contact enquiry form with associated labels and required fields.
- Footer with navigation and social links.
- Semantic HTML5 elements including `header`, `nav`, `main`, `section`, `article`, `aside`-style content panels, lists, forms, and `footer`.
- CSS Grid and Flexbox layouts, CSS variables, hover transitions, a keyframe animation, and reduced-motion support.

## Project structure

```text
capstone-online-learning/
├── index.html
├── style.css
├── README.md
└── images/
    ├── hero-learning-photo.jpg
    ├── hero-learning.svg (optional illustration asset)
    ├── course-web.svg
    ├── course-design.svg
    ├── course-data.svg
    ├── course-python.svg
    ├── course-marketing.svg
    └── course-cyber.svg
```

## Responsive breakpoints
- Desktop: default layout (above 1024px).
- Tablet / small laptop: `max-width: 1024px` and `max-width: 768px`.
- Mobile: `max-width: 480px`.

At tablet and mobile widths, multi-column layouts reduce to fewer columns and the header navigation moves onto its own row. On narrow phones, course cards and the enquiry form stack vertically.

## Main layout techniques
- Flexbox for the header, navigation, buttons, alignment, and footer.
- CSS Grid for the hero, category cards, course cards, testimonials, pricing cards, and contact layout.
- CSS custom properties in `:root` for colors, fonts, spacing, and shared styling.
- Relative units such as `rem`, `%`, `min()`, `max()`, and `clamp()`.

## How to run locally
1. Download and extract the project ZIP, or keep the project folder as it is.
2. Open the `capstone-online-learning` folder in Visual Studio Code.
3. Open `index.html` in a browser. You can also use the **Live Server** extension in VS Code and choose **Open with Live Server**.
4. Keep the `images` folder beside `index.html`; do not rename or move the image files unless you also update their paths in the HTML.

## Notes
- This is a front-end-only academic demo built with HTML5 and CSS3; it does not use JavaScript.
- The enquiry form validates required fields in the browser, but it does not send or store messages. Connect a form backend before using it for real enquiries.
- Course names, reviews, prices, and learner statistics are sample content for this demonstration.
- Google Fonts are loaded from Google Fonts when an internet connection is available. System fallback fonts are included.

## GitHub submission
Create a repository named according to your faculty's instructions (for example, `capstone-your-name-lab5`) and upload `index.html`, `style.css`, `README.md`, and the complete `images` folder. To publish with GitHub Pages, open the repository's **Settings → Pages**, select the `main` branch and `/ (root)` folder, and save.
