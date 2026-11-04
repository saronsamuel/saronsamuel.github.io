# saronsamuel.com

Personal academic website, plain static HTML/CSS with no build step.

- `index.html`: home page (bio, news, publications, projects, experience, awards)
- `projects/<name>/index.html`: project write-ups
- `assets/css/style.css`: all styles
- `assets/img/prof_pic.jpg`, `assets/pdf/final_cv.pdf`: photo and CV

Pushing to `main` deploys to the `gh-pages` branch via `.github/workflows/deploy.yml`.
To preview locally: `python3 -m http.server` and open http://localhost:8000.
