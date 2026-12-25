> العربية: [README.md](./README.md "null")

# Safferni (سفرني)

A showcase travel website for exploring and booking tours across the Arab world, built with **HTML5**, **SCSS**, **Bootstrap 5 (RTL)**, **Swiper**, and **Webpack 5**.

## Pages Overview

* **`index.html`**: Home page (hero section, services, tours showcase powered by Swiper, and contact section with Google Maps).

* **`pageEygpt.html`**: Egypt Pyramids tour page with a responsive image gallery (Swiper).

* **`pageTurkey.html`**: Istanbul, Turkey tour page (featured landmarks + responsive image gallery).

* **`login.html`**: Login page with form field validation.

* **`register.html`**: New account registration page.

## Technologies & Libraries

* **Bundling & Build**: Webpack 5, webpack-dev-server, PostCSS, Sass, rtlcss-loader

* **Styling & UI**: Bootstrap 5.3 (full Arabic `RTL` support), SCSS, FontAwesome 7

* **Sliders & Interactivity**: Swiper 14, jQuery 4, Vanilla JavaScript

* **Fonts**: Cairo (`Cairo-Regular.ttf`, `Cairo-Bold.ttf`)

## Prerequisites

* [Node.js](https://nodejs.org/ "null") (LTS version recommended)

* `npm` package manager

## Running & Building the Project

1. **Install dependencies**:

```
npm install

```

2. **Start the development server**:

```
npm run serve

```

The site will automatically run on port `9000` (`http://localhost:9000`).

3. **Build for production**:

```
npm run build

```

The final production-ready files will be generated inside the `dist/` directory.

## Project Structure

```
safferni/
├── .gitignore
├── package.json
├── postcss.config.js
├── webpack.config.js
└── src/
    ├── index.html
    ├── pageEygpt.html
    ├── pageTurkey.html
    ├── login.html
    ├── register.html
    ├── index.js
    ├── swiper.js
    ├── fonts/
    │   ├── Cairo-Regular.ttf
    │   └── Cairo-Bold.ttf
    ├── images/
    └── styles/
        ├── _variables.scss
        ├── _mixins.scss
        ├── rtlboot.scss
        ├── styles.scss
        ├── home.scss
        ├── pageEygpt.scss
        ├── pageTurkey.scss
        ├── login.scss
        └── register.scss

```

## Note

This project was built as a practical application within the **Front-End User Interface Development Track — Hsoub Academy**, with full implementation of the UI, code organization, and build configuration (`Webpack 5`, `Sass`, `Bootstrap 5 RTL`, and `Swiper`).

## Developer

* **Zakaria Najjar** — [GitHub Repository](https://github.com/Zak-najjar/safferni "null")