# AUTO Hassan - Car Rental Website

A responsive, static website concept for AUTO Hassan, showcasing rental vehicles and a simple booking interface.

## Table of Contents

- [Screenshots](#screenshots)
- [Features](#features)
- [Built With](#built-with)
- [Getting Started](#getting-started)
  - [Live Site](#live-site)
- [Project Structure](#project-structure)
- [Current Scope](#current-scope)
- [Customization](#customization)

## Screenshots

The existing desktop and mobile screenshots are kept in `assets/images/`.

### Desktop

![AUTO Hassan desktop screenshot](./assets/images/desktop.png)

### Mobile

![AUTO Hassan mobile screenshot](./assets/images/mobile.png)

## Features

- Responsive layout for desktop, tablet, and mobile screens.
- Vehicle showcase with eight cars and daily prices.
- Booking form with pick-up city, pick-up date, and return date fields.
- Date inputs prevent selecting dates earlier than today; the return date cannot precede the pick-up date.
- Responsive quick-links sidebar with close controls and Escape-key support.
- Locally stored Inter fonts, Font Awesome icons, and vehicle images.
- Semantic page sections, labeled form controls, image descriptions, and visible keyboard-focus styles.

## Built With

- HTML5
- CSS3, including custom properties, Flexbox, Grid, and media queries
- Vanilla JavaScript
- Inter typeface
- Font Awesome

No package manager, framework, or build step is required.

## Getting Started

### Live Site

_Add the deployed website URL here after publishing._

<!-- ### Run locally

Open `index.html` in a browser, or serve the project directory locally. For example, with Python installed:

```bash
python -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000).

Alternatively, open the project folder in Visual Studio Code and use the Live Server extension. -->

## Project Structure

```text
.
├── index.html
├── css/
│   ├── all.min.css
│   ├── leon.css
│   ├── main.css
│   └── normalize.css
├── assets/
│   ├── fonts/
│   └── images/
│       ├── desktop.png
│       ├── mobile.png
│       └── vehicle and logo images
└── webfonts/
```

## Current Scope

This repository contains the front-end interface only. The booking form does not submit to a reservation service, and profile, login, and social links are not connected to back-end features or external accounts.

## Customization

- Update vehicle details and prices in `index.html`.
- Adjust layout, colors, typography, and breakpoints in `css/leon.css` and `css/main.css`.
- Replace or add local images in `assets/images/`.
- Update font declarations in `css/leon.css` if changing the Inter font files.
