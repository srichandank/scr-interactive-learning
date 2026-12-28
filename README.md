# SCR Interactive Learning Lab

A beginner-friendly, interactive learning webpage about the Silicon Controlled Rectifier (SCR).

## Features

- 11 topic tabs covering SCR fundamentals, characteristics, triggering, transients, gate drive, semiconductor physics, high-power scaling, protection, and thermal design.
- Plain-language explanations for learners new to power electronics.
- Interactive controls, illustrative waveforms, calculators, and quick quizzes.
- Responsive layout for desktop and mobile browsers.
- Public total page-visit counter and a link to visitor statistics.
- Organized into separate HTML, CSS, and JavaScript files. No build step or external dependencies are required.

## Project structure

```text
scr-interactive-learning/
├── index.html
├── README.md
├── assets/
│   ├── css/
│   │   └── style.css
│   ├── js/
│   │   └── main.js
│   └── images/
└── LICENSE
```

## Run locally

1. Clone or download this repository.
2. Open `index.html` in a modern browser such as Chrome, Edge, or Firefox.

No package installation or build command is needed.

## Publish with GitHub Pages

1. Create a GitHub repository named `scr-interactive-learning`.
2. Upload the contents of this project, keeping the folder structure intact.
3. Open **Settings → Pages** in the repository.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and `/ (root)` folder, then save.
6. GitHub Pages will publish the site; its URL will appear in the Pages settings.

## Visitor counter

The footer includes a public total page-visit badge powered by [Visitor Badge Reloaded](https://vbr.nathanchung.dev/). The counter uses the fixed page ID `scr-interactive-learning`, so its total continues accumulating across deployments as long as that ID is kept unchanged.

- The badge counts page hits; it is not a guaranteed count of distinct people. Repeat visits, bots, cached requests, or temporary service outages can affect the number.
- Select **View visitor statistics** in the webpage footer to open the service's statistics page.
- The counter is provided by a third party. Its availability and data handling are governed by that service, not GitHub.
- To use a different counter provider, replace the badge image URL and statistics link in `index.html`.

## Educational note

The interactive calculations and waveforms are teaching demonstrations. Verify component ratings, protection design, and circuit behavior against the relevant manufacturer datasheet and engineering requirements before using any circuit in hardware.
