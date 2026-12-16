# Jumpstart St. Vincent · Mentor prototype

Interactive prototype of the Jumpstart St. Vincent platform (Mentor view). Static site: one `index.html` plus the logos in `assets/`. Names and data are fictional.

## Publish with GitHub Pages
1. Create a repository and upload the contents of this folder (`index.html`, `assets/`, `.nojekyll`, `README.md`) to the root of the `main` branch.
2. In the repository go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, and save.
4. After a minute the prototype is live at `https://<user>.github.io/<repository>/`.

## Run locally
Open `index.html` in a browser, or serve the folder:

```
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Notes
- Fonts load from Google Fonts; without internet the browser uses a system font.
- No build step and no dependencies.
