# Midwest Jesuit Mentorship Network — Static Site

This repository contains a simple static website for a nonprofit based in Illinois that supports Jesuit universities with student mentorship and academic guidance.

Preview locally:

```bash
# from the repo root
cd docs
# Python 3 simple server
python3 -m http.server 8000
# open http://localhost:8000 in your browser
```

Deployment / GitHub Pages

- The site lives in `docs/` so GitHub Pages can serve it from the `main` branch.
- A GitHub Actions workflow is provided at `.github/workflows/publish.yml` which uploads `docs/` and deploys using the official Pages actions.

To publish: push to `main` (or run the workflow manually via the Actions tab).
