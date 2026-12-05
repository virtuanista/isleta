<p align="center"><a href="README.md">Español</a> · <b>English</b></p>

<a href="https://virtuanista.github.io/isleta/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/hero-oscuro.webp">
    <img src="docs/hero-claro.webp" width="100%" alt="Screenshot of Isleta running in the browser">
  </picture>
</a>

<div align="center">

# Isleta

**Build your own little corner of the sea: a cozy game about building and decorating your own island, in the browser.**

[![Play](https://img.shields.io/badge/Play-in_the_browser-2ea44f?style=flat-square)](https://virtuanista.github.io/isleta/)
[![MIT License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](LICENSE)
![Canvas 2D](https://img.shields.io/badge/Canvas_2D-e34c26?style=flat-square&logo=html5&logoColor=white)
![Web Audio](https://img.shields.io/badge/Web_Audio-ff6f00?style=flat-square)
![JavaScript](https://img.shields.io/badge/JavaScript-f7df1e?style=flat-square&logo=javascript&logoColor=black)

</div>

You arrive at an almost empty islet, and Marea, the guardian turtle, helps you turn it into the nicest spot in the sea. You build houses and businesses, plant nature, decorate, change the ground and complete quests to earn coins and attract neighbors. The game is in Spanish.

## Play

- **In the browser:** go to **[virtuanista.github.io/isleta](https://virtuanista.github.io/isleta/)**. It also works on mobile.
- **Offline:** download the repository and double-click `index.html`. Nothing to install.

The game saves itself to the browser's local storage, and you can have several islands.

<table>
  <tr>
    <td width="50%" align="center"><img src="docs/capturas/titulo.jpg" width="100%" alt="Title screen"><br><sub>Title screen</sub></td>
    <td width="50%" align="center"><img src="docs/capturas/partida.jpg" width="100%" alt="First game"><br><sub>First game</sub></td>
  </tr>
</table>

## Controls

Play with the mouse or your finger; the keyboard adds shortcuts. The same list is in the in-game help.

| Action | Control |
| --- | --- |
| Place, collect or inspect | Click or tap |
| Move the camera · paint the ground · collect several coins | Drag |
| Move the camera | WASD or arrow keys · Space + drag while painting |
| Zoom | Wheel, `+` / `-` or the zoom buttons · pinch on mobile |
| Cancel the tool | Right click |
| Rotate the item | R · *Girar* (Rotate) button |
| Hand · Move · Sell | H · M · X (also 1 · 2 · 3) |
| 1×1 / 3×3 brush when painting | B |
| Collect all coins | C |
| Undo | Ctrl + Z |
| Photo mode | P |
| Close / cancel | Esc |

## Features

- **More than 40 items** to build, in 5 categories: homes, businesses, nature, decoration and floors.
- **Tools** to move, rotate, change the ground and remove items.
- **Customize your island**: avatar, name and style: Primavera (Spring), Tropical or Otoño (Autumn).
- **Quests** that guide you and give you coins and experience.
- **Day and night cycle**, music and effects.

## How it works

- **Not a single image or sound file**: the island, buildings and characters are drawn with Canvas 2D in isometric perspective, and the music and effects are synthesized with Web Audio.
- **No dependencies and no build step**: plain HTML, CSS and JavaScript.

| File | Contents |
| --- | --- |
| `js/data.js` | Catalog |
| `js/draw.js` | Drawing |
| `js/game.js` | Engine and saving |
| `js/ui.js` | Interface |
| `js/audio.js` | Sound |
| `js/main.js` | Startup |
| `css/style.css` | Styles |

## Run locally

There is nothing to install or build:

```bash
git clone https://github.com/virtuanista/isleta.git
```

then open `isleta/index.html` in your browser. You can also serve the folder with any static server.

## Credits and license

Original code, art and sound, released under the [MIT](LICENSE) license. The Fredoka typeface (SIL Open Font License) is loaded from Google Fonts.

---

<div align="center">

Made by [Pepe Alvar](https://github.com/virtuanista)

</div>
