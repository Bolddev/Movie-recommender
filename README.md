# 🎬 Smart Movie & Series Recommender

> A client-side, single-file movie and TV-series recommendation engine powered by TMDB.  
> Search titles, build your favorite list, and get smart, personalized recommendations — all in one HTML file with no backend required.

[![GitHub Repo](https://img.shields.io/badge/GitHub-bolddev%2Fmovie--recommender-black?logo=github)](https://github.com/bolddev/movie-recommender)
[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-blue?logo=githubpages)](https://bolddev.github.io/movie-recommender/)
[![TMDB API](https://img.shields.io/badge/Data-TMDB%20API-00a86b?logo=themoviedb)](https://www.themoviedb.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![HTML5](https://img.shields.io/badge/HTML5-single%20file-orange?logo=html5)](index.html)

---

## 📸 Screenshots

<table>
  <tr>
    <td><b>Main interface — Recommendations tab</b></td>
    <td><b>Profile & Stats dashboard</b></td>
  </tr>
  <tr>
    <td><img src="screenshots/1.png" alt="Recommendations interface" width="100%"/></td>
    <td><img src="screenshots/2.png" alt="Profile and statistics" width="100%"/></td>
  </tr>
</table>

---

## 🚀 Live Demo

Try it instantly without installing anything:

👉 **[https://bolddev.github.io/movie-recommender/](https://bolddev.github.io/movie-recommender/)** (GitHub Pages)

Or open `index.html` directly in any modern browser.

---

## 📖 About

**Smart Movie & Series Recommender** is a lightweight, privacy-friendly recommendation app that runs entirely in the browser. It connects to [The Movie Database (TMDB)](https://www.themoviedb.org/) to fetch titles, posters, ratings, genres, cast, crew, and keywords, then runs a content-based recommendation algorithm locally to suggest movies and series that match your taste.

It is distributed as a **single HTML file** (`index.html`) — no build step, no dependencies, no server. Just open it and go.

---

## ✨ Features

- **🔍 Search & add titles** — Search movies and series via TMDB and add them to your favorites list.
- **🎯 Smart recommendations** — Get personalized picks based on your saved favorites using TF-IDF + Cosine Similarity.
- **🎚️ Flexible filters** — Filter by release year range, media type (movie/TV), minimum rating, and multiple genres.
- **❤️ Favorites & watched lists** — Maintain ordered lists of your favorite and watched titles with reorder and remove options.
- **📊 Taste dashboard** — View stats for your library: total titles, movies vs series, average rating/year, top genres, decades, directors, actors, countries, and companies.
- **💾 Profile export/import** — Save your lists as a lightweight JSON profile or a full archive (with poster images embedded as base64) for offline viewing. Load profiles back later.
- **🌐 Bilingual (EN / FA)** — Interface available in English and Persian (RTL-aware).
- **🔑 TMDB API key support** — Use your own TMDB v3 API key (stored only in your browser's localStorage).
- **📱 Responsive design** — Dark-themed, mobile-friendly UI that works on desktop and phones.

---

## 🧠 How the recommendation works

The engine builds a taste profile from your favorite titles and scores candidates using a weighted combination of:

1. **TF-IDF + Cosine Similarity** over genres, keywords, director/creator, cast, production company, and country.
2. **TMDB Recommendations signals** (implicit collaborative filtering).
3. **Quality** (`vote_average`) and **popularity** as auxiliary factors.
4. **Order weighting** — earlier items in your list have more influence.
5. **MMR (Maximal Marginal Relevance)** — keeps the result list diverse instead of repetitive.

All computation happens client-side in your browser.

---

## 🛠️ Tech stack

| Layer | Technology |
|-------|------------|
| Language | HTML5, CSS3, vanilla JavaScript (ES6+) |
| Data source | [TMDB API v3](https://developers.themoviedb.org/3) |
| Styling | Custom CSS (dark theme, responsive grid) |
| Font | [Vazirmatn](https://github.com/rastikerdar/vazirmatn) via CDN |
| Storage | Browser `localStorage` (lists, API key, filters, cache) |
| Build | None — single file, zero dependencies |

---

## 📦 Project structure

```
movie-recommender/
├── index.html          # Single-file application (HTML + CSS + JS)
├── screenshots/
│   ├── 1.png           # Main interface screenshot
│   └── 2.png           # Profile & stats screenshot
├── README.md           # Project documentation (this file)
├── LICENSE             # MIT License
└── CONTRIBUTING.md     # Contribution guidelines
```

---

## 🛠️ Installation & usage

### Option 1 — Use the live demo
Open the [GitHub Pages demo](https://bolddev.github.io/movie-recommender/) and start using it immediately.

### Option 2 — Run locally
1. Clone or download this repository:
   ```bash
   git clone https://github.com/bolddev/movie-recommender.git
   cd movie-recommender
   ```
2. Open `index.html` in your browser:
   ```bash
   # Windows (PowerShell)
   ii index.html
   # macOS
   open index.html
   # Linux
   xdg-open index.html
   ```

### Option 3 — Deploy to GitHub Pages
1. Fork or clone this repo to your account.
2. Go to **Settings → Pages** in your GitHub repository.
3. Set the source to the `main` branch (root `/` or `/docs`).
4. Your site will be published at `https://<your-username>.github.io/movie-recommender/`.

---

## 🔑 Getting a TMDB API key

The app works best with a TMDB API key:

1. Create an account at [themoviedb.org](https://www.themoviedb.org/signup).
2. Go to **Settings → API** and request a developer key (v3).
3. Open the app, go to the **Settings** tab, paste your key, and click **Save**.
4. The key is stored only in your browser's `localStorage` — it is never sent to any server other than TMDB.

---

## 🤝 Contributing

Contributions are welcome! Whether it's a bug fix, new feature, translation, or documentation improvement — feel free to help make this project better.

### How to contribute

1. **Fork** the repository to your account.
2. **Clone** your fork:
   ```bash
   git clone https://github.com/<your-username>/movie-recommender.git
   cd movie-recommender
   ```
3. **Create a branch** for your change:
   ```bash
   git checkout -b feature/your-feature-name
   ```
4. **Make your changes** and test them by opening `index.html`.
5. **Commit** your changes:
   ```bash
   git add .
   git commit -m "feat: describe your change"
   ```
6. **Push** to your fork:
   ```bash
   git push origin feature/your-feature-name
   ```
7. **Open a Pull Request** against the `main` branch of `bolddev/movie-recommender`.

### Contribution ideas
- Add more languages (i18n keys are in `index.html`)
- Improve the recommendation algorithm weights
- Add watchlist / watchlater status
- Export to CSV or other formats
- Dark/light theme toggle
- Accessibility (a11y) improvements

Please read [CONTRIBUTING.md](CONTRIBUTING.md) for more details.

---

## 📄 License

This project is licensed under the **MIT License**. See [LICENSE](LICENSE) for details.

---

## 🙋‍♂️ Author

**bolddev**  
GitHub: [https://github.com/bolddev](https://github.com/bolddev)  
Twitter/X: [https://x.com/aref_baravardeh](https://x.com/aref_baravardeh)

If you find this project useful, please ⭐ star the repository and share it with others.

---

> Made with ❤️ and vanilla JavaScript. Powered by [TMDB](https://www.themoviedb.org/).
