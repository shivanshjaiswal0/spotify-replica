<div align="center">

<img src="banner.svg" alt="Spotify-inspired web music player" width="100%">

# 🎧 Spotify Web Player Clone

**Your playlists, built from scratch with no frameworks.**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Responsive](https://img.shields.io/badge/Responsive-1fdf64?style=for-the-badge)

[Features](#-features) • [Getting started](#-getting-started) • [Add an album](#-adding-an-album) • [Structure](#-project-structure)

</div>

> [!NOTE]
> An educational project based on [CodeWithHarry’s Sigma Web Development Course](https://github.com/CodeWithHarry/Sigma-Web-Dev-Course) (Video 84). Not affiliated with or endorsed by Spotify.

<!-- Add a screenshot: save it as screenshot.png, then remove these comment markers
<div align="center"><img src="screenshot.png" alt="App screenshot" width="90%"></div>
-->

---

## ✨ Features

| | Feature | Description |
|---|---|---|
| 💿 | **Album cards** | Generated from the folders in `songs/` |
| ▶️ | **Playback controls** | Play, pause, previous and next |
| ⏱️ | **Seek bar** | Click to jump, with live time display |
| 🔊 | **Volume** | Slider and mute button |
| 📱 | **Responsive** | Slide-in sidebar on smaller screens |

## 🛠️ Tech stack

HTML5, CSS3 and vanilla JavaScript (Fetch API and the `Audio` object). No frameworks or build step.

## 📁 Project structure

```
├── index.html
├── favicon.ico
├── css/
│   ├── style.css
│   └── utility.css
├── js/
│   └── script.js
├── img/              # Icons and images
└── songs/
    └── <album>/
        ├── cover.jpg
        ├── info.json
        └── *.mp3     # Add your own files
```

## 🚀 Getting started

1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/<your-repo>.git
   ```
2. Add `.mp3` files to the album folders. Music is not included. `songs/ncs/` needs at least one track because it loads first.
3. Open the project folder (the one containing `index.html`) in VS Code.
4. Start it with the **Live Server** extension.

Opening `index.html` directly will not work. The script reads the server’s directory listing to find albums and songs, and expects the project to be at the server root.

## ➕ Adding an album

Create a folder in `songs/` containing your `.mp3` files, a `cover.jpg` and an `info.json`:

```json
{
    "title": "Album title",
    "description": "Short description"
}
```

## ⚠️ Limitations

- It does not work as is on static hosts such as GitHub Pages, which do not provide directory listings.
- Search, Sign up and Log in are visual only.

## 🙏 Acknowledgements

Based on the tutorial by [CodeWithHarry](https://github.com/CodeWithHarry).
