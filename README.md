# Prabal Saxena — Portfolio

A responsive, buildless static portfolio based on the supplied resume. Content lives in `index.html`, styling in `style.css`, and mobile navigation in `app.js`. No API keys, tracking, or backend required.

## Preview

From this directory, run `python -m http.server 8080` and open http://localhost:8080. Use an HTTP server because the JavaScript uses ES modules.

## GitHub Pages

Repository: https://github.com/PrabalSaxena01/PrabalSaxena01.github.io

GitHub Pages is configured to publish the `main` branch from `/ (root)`. All local asset paths are relative. Future pushes to `main` update the portfolio automatically.

```powershell
git init -b main
git add .
git commit -m "Build resume portfolio"
git remote add origin https://github.com/PrabalSaxena01/PrabalSaxena01.github.io.git
git push -u origin main
```

These commands describe the initial setup. For this existing checkout, use `git add .`, `git commit`, and `git push`. Authentication to GitHub is required; never put access tokens in these files.

## Updating

- Update experience, dates, CGPA, and project descriptions in `index.html`.
- Resume links point to the supplied Google Drive file. Its public sharing settings control visitor access.
- Contact uses the email and social profiles in the resume.
- `profile-photo.jpg` is the profile photo retrieved from the public GitHub profile on 30 November 2026. Replace this file to update the portrait.
- Fonts load from Google Fonts, with a local system-font fallback.
- If moving to another domain, update the absolute `og:image` and canonical URLs in the HTML.

Motion and layout assets are from the installed design-taste-frontend skill. No fictional project screenshots, employment claims, or metrics were added.
