# CSS + JS Clock

An analog clock that shows your local time. JavaScript sets the angle of each hand every second, and CSS draws and animates the clock. It's built with plain HTML, CSS and JavaScript: no frameworks, no dependencies and no build step.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Dependencies: none](https://img.shields.io/badge/dependencies-none-brightgreen)
[![Live demo](https://img.shields.io/badge/demo-live-00C7B7?logo=netlify&logoColor=white)](https://working-css-js-clock.netlify.app/)

[Live demo](https://working-css-js-clock.netlify.app/) · [Features](#features) · [Getting started](#getting-started) · [How it works](#how-it-works) · [Contributing](#contributing) · [License](#license)

**▶ [Try it live at working-css-js-clock.netlify.app](https://working-css-js-clock.netlify.app/)**. There's nothing to install: open the link to watch it tick.

[![An analog clock with black hands and a white rim over a blurred underwater background](docs/screenshot.png)](https://working-css-js-clock.netlify.app/)

---

## Table of contents

- [Features](#features)
- [Getting started](#getting-started)
- [Project structure](#project-structure)
- [How it works](#how-it-works)
- [Customisation](#customisation)
- [Deployment](#deployment)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [Acknowledgements](#acknowledgements)
- [License](#license)

## Features

- **Live local time:** hour, minute and second hands, updated every second from your device's clock.
- **Smooth hands:** the minute hand moves a little every second, and the hour hand moves a little every minute, like a real clock.
- **Ticking motion:** a custom `cubic-bezier` transition gives the hands a short, springy tick.
- **CSS-only drawing:** the face, rim and hands are plain elements styled with borders, shadows and transforms. No images or canvas.
- **Zero dependencies:** three static files. It runs anywhere that can serve HTML.

## Getting started

### Prerequisites

- A current web browser.
- An internet connection, for the background image (the clock works without it).

### Installation

```bash
git clone https://github.com/vincentmacode/css-js-clock.git
cd css-js-clock
```

There is nothing to install.

### Running locally

Open `index.html` directly in your browser, or serve the folder:

```bash
# Python 3
python3 -m http.server 8000

# or Node.js
npx serve .
```

Then open <http://localhost:8000> for Python, or the URL that `serve` prints.

## Project structure

```text
css-js-clock/
├── index.html        # Markup: the clock, its face and three hands
├── style.css         # Clock drawing, hand sizes and tick animation
├── script.js         # Reads the time and rotates the hands
├── docs/
│   └── screenshot.png
├── LICENSE
└── README.md
```

## How it works

**Drawing the hands.** Each hand is a bar 45% of the face's width, pinned at its right end with `transform-origin: 100%`. The starting `rotate(90deg)` points every hand at 12 o'clock.

**Setting the angle.** `setDate()` in `script.js` runs every second with `setInterval`. It reads the current time and converts it to degrees:

| Hand   | Angle                                                  |
| ------ | ------------------------------------------------------ |
| Second | `seconds / 60 × 360 + 90`                              |
| Minute | `minutes / 60 × 360 + seconds / 60 × 6 + 90`           |
| Hour   | `hours / 12 × 360 + minutes / 60 × 30 + 90`            |

The extra `+ 90` makes up for the hands' starting rotation. The angle is applied as `style.transform = rotate(…deg)`, and the CSS transition animates the move.

## Customisation

- **Background:** change the `background` URL on `html` in `style.css`, or replace it with a solid colour.
- **Hand colours and thickness:** edit `.hand`, `.hour-hand`, `.min-hand` and `.second-hand` in `style.css`.
- **Size:** change the `.clock` `width` and `height` (both `30rem`).
- **Tick feel:** adjust the `transition` duration and `cubic-bezier` values on `.hand`.

## Deployment

The app is deployed on **Netlify** at <https://working-css-js-clock.netlify.app/>.

The app is fully static, so any static host works: GitHub Pages, Netlify, Vercel or Cloudflare Pages.

**To host your own copy on GitHub Pages:**

1. Open the repository's **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select the `main` branch and the `/ (root)` folder, then click **Save**.
4. After a minute or two, the site is live at `https://<your-username>.github.io/css-js-clock/`.

## Roadmap

These are known limitations and ideas for improvement:

- [ ] Call `setDate()` once on load, so the hands don't start at 12 o'clock for up to a second.
- [ ] Stop the second hand from spinning backwards when it passes 12. Its angle drops from 444° to 90°, and the transition animates the long way round.
- [ ] Remove the extra closing `</div>` in `index.html`.
- [ ] Add hour markers or numbers to the face.
- [ ] Add a digital readout and a time-zone option.
- [ ] Bundle a local background image, so the clock looks right offline.

## Contributing

Contributions are welcome.

1. Fork the repository.
2. Create a branch: `git checkout -b feature/your-feature`.
3. Commit your changes with a clear message.
4. Push the branch and open a pull request that describes what changed and why.

Please keep the project dependency-free.

## Acknowledgements

- The project is based on the **CSS + JS Clock** exercise from Wes Bos's [JavaScript30](https://javascript30.com/) course.
- The background photo is loaded at runtime from [Lorem Picsum](https://picsum.photos/) (`unsplash.it`), which serves photos from [Unsplash](https://unsplash.com/). It isn't stored in this repository.

## License

This project is licensed under the [MIT License](LICENSE).
