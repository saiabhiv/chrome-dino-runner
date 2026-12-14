# 🦖 Chrome Offline T-Rex Runner

A lightweight, zero-dependency, single-file replica of the classic Google Chrome offline **T-Rex Dinosaur Runner** game, built with vanilla HTML5 Canvas, CSS, and JavaScript.

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![HTML5](https://img.shields.io/badge/HTML5-Canvas-orange.svg)
![Dependencies](https://img.shields.io/badge/dependencies-none-brightgreen.svg)

## ✨ Features

- **Authentic Retro Aesthetics:** Pixel-art T-Rex, small & large cacti clusters, multi-altitude pterodactyls, scrolling clouds, and the classic Chrome *"No internet"* offline screen layout.
- **Progressive Difficulty:** Game speed gradually increases as your score climbs, with flying pterodactyls appearing after `400` points.
- **Dynamic Day / Night Cycle:** Automatically transitions between light and dark modes (complete with stars and a crescent moon) every `700` points, plus a manual theme toggle.
- **Synthesized Retro Audio:** Built-in Web Audio API sound effects for jumping, 100-point milestones, and collisions—no external `.mp3` or `.wav` files required.
- **Persistent High Score:** Automatically saves your best score and mute preferences in `localStorage`.
- **Cross-Platform Controls:** Full support for desktop keyboards and responsive touch controls on mobile devices.
- **Single-File Architecture:** Everything lives inside `index.html`, making it effortless to host on **GitHub Pages** or run locally offline.

## 🎮 Controls

| Action | Desktop | Mobile / Touch |
| :--- | :--- | :--- |
| **Start / Jump** | `Space` or `↑` | Tap screen or **Jump** button |
| **Duck / Fast-fall** |Hold `↓` | Hold **Duck** button |
| **Restart** | `Space`, `↑`, or `R` | Tap screen |

## 🚀 Getting Started

### Run Locally
1. Clone this repository:
   ```bash
   git clone https://github.com/<your-username>/<your-repo-name>.git
   cd <your-repo-name>
   ```
2. Open `index.html` directly in any modern web browser—no build tools or local server needed.

### Deploy on GitHub Pages
1. Push `index.html` and `README.md` to the `main` branch of your GitHub repository.
2. Navigate to **Settings** → **Pages** in your repository.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Select the `main` branch and `/ (root)` folder, then click **Save**.
5. Your game will be live at `https://<your-username>.github.io/<your-repo-name>/`.

## 📁 Project Structure

```text
├── index.html   # Complete game markup, styles, pixel sprites, audio engine, and game loop
└── README.md    # Project documentation
```

## 📄 License

This project is open-source and available under the [MIT License](https://opensource.org/licenses/MIT).