# Corey Winter Works

A personal portfolio for Corey Winter, a front-end developer and creative focused on React development, UX/UI, branding, web design, marketing, and content.

**Live site:** [https://codrey.github.io/CoreyWinterWorks/](https://codrey.github.io/CoreyWinterWorks/)

## Overview

Corey Winter Works is a single-page React portfolio that presents:

- A personal introduction and LinkedIn call-to-action
- A featured eXoWare case study
- Graphic design, web development, and content editing services
- A short professional background
- A contact section linking to LinkedIn

The site uses anchor navigation for fast movement between the About, Works, and Contact sections.

## Tech Stack

- React 16
- React DOM
- Create React App / `react-scripts`
- Firebase SDK
- Font Awesome
- `react-scroll` and `react-scroll-to-component`
- CSS
- GitHub Pages
- Firebase Hosting configuration

## Getting Started

### Prerequisites

- Node.js
- npm

### Installation

```bash
git clone https://github.com/Codrey/CoreyWinterWorks.git
cd CoreyWinterWorks
npm install
```

### Run Locally

```bash
npm start
```

The development server is available at [http://localhost:3000](http://localhost:3000).

## Available Scripts

### `npm start`

Runs the app in development mode.

### `npm test`

Starts the Create React App test runner in interactive watch mode.

### `npm run build`

Creates an optimized production build in the `build` directory.

### `npm run deploy`

Builds the project and publishes the `build` directory to GitHub Pages.

## Project Structure

```text
CoreyWinterWorks/
├── public/             # Static HTML and public assets
├── src/
│   ├── img/            # Photography and UI artwork
│   ├── svg/            # SVG artwork and icons
│   ├── About.js        # Professional background section
│   ├── Contact.js      # Contact section
│   ├── Header.js       # Hero introduction
│   ├── Navigation.js   # Logo and section navigation
│   ├── Services.js     # Services overview
│   ├── Works.js        # Featured project and case study
│   └── index.js        # Application entry point
├── firebase.json       # Firebase Hosting configuration
├── package.json        # Dependencies and npm scripts
└── README.md
```

## Deployment

The repository is configured for GitHub Pages under the `/CoreyWinterWorks/` path and includes Firebase Hosting configuration as an additional deployment option.

To deploy to GitHub Pages:

```bash
npm run deploy
```

To deploy with Firebase CLI:

```bash
firebase deploy
```

## Contact

- [LinkedIn](https://www.linkedin.com/in/coreycodrey)
- [GitHub](https://github.com/Codrey)
