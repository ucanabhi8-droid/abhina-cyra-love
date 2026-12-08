# Abhina Cyra — Thank You Website 💗

This website uses the Rathinamo MP3 supplied by the user.

## Preview in Termux

```bash
pkg update -y
pkg install python -y
cd /path/to/abhina-cyra-love-website
python -m http.server 8000
```

Open `http://127.0.0.1:8000` in your phone browser. Tap the envelope to open the letter and start Rathinamo, or use the music button to pause/resume it.

## Publish with GitHub Pages

Upload both `index.html` and `rathinamo.mp3` to the repository root. Commit and push:

```bash
git add index.html rathinamo.mp3
git commit -m "Add Rathinamo background song"
git push
```

The music is not autoplayed until a visitor taps the page because mobile browsers require a user gesture before audio playback.
