# Dark-Mode-React

A single-page React example that switches a Material-UI theme between light and dark mode.

## Features

- Switch that toggles the Material-UI palette between light and dark
- Grid of six cards with an image, title and description, which follow the active theme

## Built with

- React (Create React App)
- Material-UI

## Project structure

- `src/App.js`: theme creation, dark mode state and the switch
- `src/components/Card.js`: card data and grid
- `src/components/SingleCard.js`: one card
- `src/Images/`: card images

## Getting started

```bash
npm install
npm start
```

The development server runs on http://localhost:3000. `npm run build` creates a production build in `build/`.

## Status and limitations

- Learning project from 2020. It uses older library versions, and its version of `react-scripts` predates Node.js 17, so an older Node.js release may be needed.
- The chosen mode is kept in component state only and is lost on reload.
- The card text is placeholder content, and the "Share" and "Learn More" buttons have no action.
