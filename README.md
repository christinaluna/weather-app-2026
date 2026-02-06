# Weather Dashboard (React)

A modern dashboard-style weather app built with **React (CRA)** + **Tailwind CSS**, powered by **Open‑Meteo** APIs.

## Features

- **Dashboard-first UI** (no initial “form screen”)
- **Location search w/ autocomplete** (Open‑Meteo Geocoding)
  - Selecting a suggestion **auto-loads** weather results
- **Auto-request geolocation on first load**
  - If location is allowed, weather loads immediately
  - If denied, the app stays in the empty state (“Search for a location…”)
- **°F / °C unit toggle**
  - Fahrenheit is the default
  - Unit changes update **all temperatures instantly and consistently**
- **Hourly forecast pagination**
  - Responsive hours-per-page (mobile vs desktop)
- **Loading skeleton** that matches the dashboard layout
- **Custom SVG icon set** for weather conditions + details
- **SVG background** (`public/images/layered-peaks-haikei.svg`)

## Accessibility

- Search autocomplete uses **combobox/listbox** semantics with keyboard navigation:
  - Arrow keys navigate suggestions
  - Enter selects
  - Escape closes
- Loading state uses `aria-busy` and the empty/error message uses `aria-live`

## Tech Stack

- **React 18** (Create React App)
- **Tailwind CSS**
- **Open‑Meteo APIs**
  - Forecast + Geocoding + Reverse Geocoding

## Getting Started

This project was bootstrapped with [Create React App](https://github.com/facebook/create-react-app).

### Install

```bash
npm install
```

### Run (dev)

```bash
npm start
```

Runs the app in the development mode.<br>
Open [http://localhost:3000](http://localhost:3000) to view it in the browser.

The page will reload if you make edits.<br>
You will also see any lint errors in the console.

### Test

```bash
npm test
```

Launches the test runner in the interactive watch mode.<br>
See the section about [running tests](https://facebook.github.io/create-react-app/docs/running-tests) for more information.

### Build

```bash
npm run build
```

Builds the app for production to the `build` folder.<br>
It correctly bundles React in production mode and optimizes the build for the best performance.

The build is minified and the filenames include the hashes.<br>
Your app is ready to be deployed!

See the section about [deployment](https://facebook.github.io/create-react-app/docs/deployment) for more information.

### `npm run eject`

**Note: this is a one-way operation. Once you `eject`, you can’t go back!**

If you aren’t satisfied with the build tool and configuration choices, you can `eject` at any time. This command will remove the single build dependency from your project.

Instead, it will copy all the configuration files and the transitive dependencies (Webpack, Babel, ESLint, etc) right into your project so you have full control over them. All of the commands except `eject` will still work, but they will point to the copied scripts so you can tweak them. At this point you’re on your own.

You don’t have to ever use `eject`. The curated feature set is suitable for small and middle deployments, and you shouldn’t feel obligated to use this feature. However we understand that this tool wouldn’t be useful if you couldn’t customize it when you are ready for it.

## Learn More

You can learn more in the [Create React App documentation](https://facebook.github.io/create-react-app/docs/getting-started).

To learn React, check out the [React documentation](https://reactjs.org/).

### Code Splitting

This section has moved here: https://facebook.github.io/create-react-app/docs/code-splitting

### Analyzing the Bundle Size

This section has moved here: https://facebook.github.io/create-react-app/docs/analyzing-the-bundle-size

### Making a Progressive Web App

This section has moved here: https://facebook.github.io/create-react-app/docs/making-a-progressive-web-app

### Advanced Configuration

This section has moved here: https://facebook.github.io/create-react-app/docs/advanced-configuration

### Deployment

This section has moved here: https://facebook.github.io/create-react-app/docs/deployment

### `npm run build` fails to minify

This section has moved here: https://facebook.github.io/create-react-app/docs/troubleshooting#npm-run-build-fails-to-minify
