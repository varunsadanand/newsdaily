[README.md](https://github.com/user-attachments/files/36671194/README.md)
# TechJolt ⚡

Tech and AI news you can understand in one glance.

## 👉 [Open the live website](https://varunsadanand.github.io/newsdaily/)

## Features
- Catchy headlines that open into short, simple explanations
- A source link on every story
- AI tool finder for study, coding, design and chat
- Automatic daily news update at about 6:00 AM IST

## How it works
1. GitHub Actions runs `update.py` every day.
2. The script reads tech news RSS feeds.
3. Gemini picks the stories and writes the headlines and summaries.
4. `index.html` is updated and GitHub Pages shows it.

## Setup
1. Add a repository secret named `GEMINI_API_KEY` (**Settings → Secrets and variables → Actions**).
2. Turn on **Settings → Pages → Deploy from a branch → main / (root)**.
3. Run it once from **Actions → Daily News Update → Run workflow**.

> Headlines and summaries are written by AI and can be wrong. Check the source link.
