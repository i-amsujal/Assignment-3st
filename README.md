# Lab 3 – Responsive Personal Portfolio Website (CSS Advanced)

**Web Dev I – Lab Assignment 3** | B.Tech AIML – Sec F
Author: Sujal Choudhary ([i-amsujal](https://github.com/i-amsujal))

## Description
A one-page responsive portfolio built on the Lab 2 project and enhanced with
Flexbox, CSS Grid, media queries (mobile-first), relative units and CSS animations.

## Sections
Header · Hero · About · Skills · Projects · Contact · Footer

## CSS Features Used
- **Flexbox:** header (logo + nav), hero (text left, image right), form fields, footer
- **CSS Grid:** skills cards and project cards (1 / 2 / 3 columns)
- **Media queries:** mobile-first with `min-width` breakpoints
- **Relative units:** `rem`, `em`, `%`, `vw`, `vh`
- **Animations:** colour-changing "Full Stack Developer" text, fade-in sections, slide-in hero, floating profile image
- **Transitions and transforms:** hover effects on nav links, buttons and cards
- Google Font: Poppins; colour theme: navy `#1f3a5f`, amber `#f4a261`, light `#f4f7fb`

## Project Structure
```
portfolio-lab3/
├── index.html
├── style.css
├── images/
│   └── profile.svg
└── README.md
```

## Steps to View Responsive Behaviour
1. Open `index.html` in Chrome or Edge.
2. Press `F12` (or right-click → Inspect) and click the **device toolbar** icon (`Ctrl + Shift + M`).
3. Resize the viewport, or pick a device preset, and check the layout.

### Breakpoints tested
| Screen | Width | Layout |
| --- | --- | --- |
| Mobile | below 600px | Hero image above text, 1-column grids, stacked header and footer |
| Tablet | 600px – 991px | 2-column grids, header and footer in a row |
| Desktop | 992px and above | Hero text left and image right, 3-column grids |

## How to run
Open `index.html` in any browser (internet needed once for the Google Font).
