# Our Little Universe ❤️

> **A little universe made with love, by Satyam — for Madam ji.**

A personal, mobile-friendly romantic surprise website built around photographs, voice messages, sweet chapters, a virtual hug, and a New Year finale. The project is a static website: open `index.html` locally or publish the folder with GitHub Pages / Vercel.

---

## 💗 What this project includes

- A chapter-based romantic story and welcome screen.
- A personal love letter.
- A photo memory gallery.
- Cute panda surprise and virtual hug moments.
- Personal voice messages across the story.
- Two background music tracks, selected for different voice moments.
- A Music on / Music off control.
- A New Year celebration with animated fireworks.
- A final voice surprise.

The original page content, chapter sequence, styling, photographs, and surprise flow are retained.

---

## 🎧 Audio library

All audio is bundled locally in `assets/audio/`.

### Voice recordings

| File | Used as |
|---|---|
| `voice-01-welcome.m4a` | Voice 1 — welcome |
| `voice-02-panda.m4a` | Voice 2 — panda surprise |
| `voice-03-phone.m4a` | Voice 3 — stay connected |
| `voice-04-ring.m4a` | Voice 4 — promise / ring moment |
| `voice-05-heart.mp3` | Voice 5 — heart message |
| `voice-06-hug.m4a` | Voice 6 — virtual hug |
| `voice-07-newyear.m4a` | Voice 7 — New Year |
| `voice-08-secret-ending.mp3` | Voice 8 — final surprise |

### Background music

| File | Track |
|---|---|
| `love-mashup-background.mp3` | Romantic love mashup |
| `mann-jogiya-background.mp3` | Mann Jogiya |

### Music playback plan

The site uses one background track at a time, at a soft volume so the spoken voice stays clear.

| Voice | Background music |
|---|---|
| Voice 1 | Romantic love mashup |
| Voice 2 | Romantic love mashup |
| Voice 3 | Romantic love mashup |
| Voice 4 | Mann Jogiya |
| Voice 5 | No background music |
| Voice 6 | Mann Jogiya |
| Voice 7 | Romantic love mashup |
| Voice 8 | No background music |

Music fades down when a voice message is paused or ends. The top-right **Music on / Music off** control lets the visitor mute or enable the background tracks.

**Browser note:** Browsers may block autoplay until the visitor taps a button. Start the experience with a tap if audio does not begin immediately.

---

## 🖼️ Photo gallery assets

All seven supplied photographs are included in `assets/photos/`.

| File | Description |
|---|---|
| `rupa-01.webp` | Rupa photo 1 |
| `rupa-02.webp` | Rupa photo 2 |
| `rupa-03.webp` | Rupa photo 3 |
| `rupa-04.webp` | Rupa photo 4 |
| `rupa-05.webp` | Rupa photo 5 |
| `satyam-01.webp` | Satyam photo 1 |
| `satyam-02.webp` | Satyam photo 2 |

The photographs are included as supplied. Keep the filenames unchanged unless you also update the matching paths in `index.html`.

---

## 📂 Project structure

```text
our-little-universe/
├── index.html
├── README.md
└── assets/
    ├── audio/
    │   ├── love-mashup-background.mp3
    │   ├── mann-jogiya-background.mp3
    │   ├── voice-01-welcome.m4a
    │   ├── voice-02-panda.m4a
    │   ├── voice-03-phone.m4a
    │   ├── voice-04-ring.m4a
    │   ├── voice-05-heart.mp3
    │   ├── voice-06-hug.m4a
    │   ├── voice-07-newyear.m4a
    │   └── voice-08-secret-ending.mp3
    └── photos/
        ├── rupa-01.webp
        ├── rupa-02.webp
        ├── rupa-03.webp
        ├── rupa-04.webp
        ├── rupa-05.webp
        ├── satyam-01.webp
        └── satyam-02.webp
```

---

## 🚀 Publish with GitHub Pages

1. Create a repository on GitHub.
2. Extract the ZIP archive.
3. Open the `our-little-universe` folder.
4. Upload the **contents** of that folder to the repository root. You should see `index.html`, `README.md`, and `assets/` at the top level.
5. In the repository, open **Settings → Pages**.
6. Under **Build and deployment**, choose **Deploy from a branch**.
7. Select branch `main` and folder `/ (root)`, then save.
8. Wait for GitHub Pages to publish and open the URL shown on the Pages settings screen.

## 🚀 Publish with Vercel

1. Import the GitHub repository into Vercel, or upload the project folder.
2. Set the project root to the folder containing `index.html`.
3. No build command is needed for this static website.
4. Deploy and open the generated URL.

---

## ✅ Final testing checklist

Before sharing the surprise link:

- [ ] Open the site on a desktop browser.
- [ ] Open the site on a mobile phone.
- [ ] Navigate through every chapter.
- [ ] Check that all seven photos load.
- [ ] Test Voice 1 through Voice 8.
- [ ] Confirm the correct background track plays behind Voices 1, 2, 3, 4, 6, and 7.
- [ ] Confirm Voices 5 and 8 play without background music.
- [ ] Test the Music on / Music off control.
- [ ] Check the fireworks and final surprise.
- [ ] Confirm the `assets/` folder was uploaded with the website.

---

## ℹ️ Technical notes & privacy

- This is a static, single-device experience. Playback and chapter navigation happen in the visitor's browser.
- Real-time synchronisation between two phones is not included. That would require a hosted realtime backend.
- No build step, npm installation, database, or environment variables are required.
- The audio and photo files are stored as public website assets when deployed. Anyone who can access the public website may also be able to access those files. Share the site only with people you trust.

---

## ❤️ A note from the creator

**Made with love, by Satyam.**

For Madam ji — may every new chapter bring another smile. ❤️
