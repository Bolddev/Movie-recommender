# Contributing to Smart Movie & Series Recommender

Thank you for considering a contribution! This project is a single-file, client-side movie/series recommendation app powered by TMDB. Everyone is welcome to contribute.

## How to contribute

1. Fork the repository to your own GitHub account.
2. Clone your fork locally:
   ```bash
   git clone https://github.com/<your-username>/movie-recommender.git
   cd movie-recommender
   ```
3. Create a feature branch:
   ```bash
   git checkout -b feature/your-feature-name
   ```
4. Make your changes. The app lives entirely in `index.html`.
5. Test by opening `index.html` in a browser.
6. Commit with a clear message:
   ```bash
   git add .
   git commit -m "feat: short description of your change"
   ```
7. Push to your fork:
   ```bash
   git push origin feature/your-feature-name
   ```
8. Open a Pull Request against `bolddev/movie-recommender:main`.

## Good first contributions

- Add new languages to the i18n dictionary in `index.html`.
- Improve the recommendation algorithm weights or scoring.
- Add new filters or UI enhancements.
- Fix bugs and typos.
- Improve documentation or screenshots.
- Add accessibility (a11y) improvements.

## Code style

- Follow the existing formatting in `index.html`.
- Keep the app a single, dependency-free HTML file where possible.
- Add English comments/labels for new user-facing strings.
- Test in a modern browser before submitting.

## License

By contributing, you agree that your contributions will be licensed under the MIT License.
