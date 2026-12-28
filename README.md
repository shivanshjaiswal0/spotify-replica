# Spotify Web Player Clone

A Spotify-inspired music player built with plain HTML, CSS and JavaScript. It was made as a learning project by following Project 2 (Video 84) of [CodeWithHarry’s Sigma Web Development Course](https://github.com/CodeWithHarry/Sigma-Web-Dev-Course).

> This is an educational project. It is not affiliated with or endorsed by Spotify.

## Features

- Album cards generated from the folders inside `songs/`
- Song list for the selected album
- Play, pause, previous and next controls
- Clickable seek bar with current time and duration
- Volume slider and mute button
- Responsive layout with a slide-in sidebar on smaller screens

## Tech stack

HTML5, CSS3 and vanilla JavaScript (Fetch API and the `Audio` object). No frameworks or build step.

## Project structure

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

## Getting started

1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/<your-repo>.git
   ```
2. Add `.mp3` files to the album folders. Music is not included. `songs/ncs/` needs at least one track because it loads first.
3. Open the project folder (the one containing `index.html`) in VS Code.
4. Start it with the **Live Server** extension.

Opening `index.html` directly will not work. The script reads the server’s directory listing to find albums and songs, and expects the project to be at the server root.

## Adding an album

Create a folder in `songs/` containing your `.mp3` files, a `cover.jpg` and an `info.json`:

```json
{
    "title": "Album title",
    "description": "Short description"
}
```

## Limitations

- It does not work as is on static hosts such as GitHub Pages, which do not provide directory listings.
- Search, Sign up and Log in are visual only.

## Acknowledgements

Based on the tutorial by [CodeWithHarry](https://github.com/CodeWithHarry).
