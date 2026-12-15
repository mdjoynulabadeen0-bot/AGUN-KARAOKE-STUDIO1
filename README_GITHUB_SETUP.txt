AGUN KARAOKE STUDIO — GitHub Pages / PWA upload

Upload the following three files to the ROOT of a NEW GitHub repository:
1. index.html
2. manifest.webmanifest
3. sw.js

GitHub setup:
- Create a new repository (Public is simplest for GitHub Pages).
- Upload these three files directly to the repository root (not inside a folder).
- Open Settings > Pages.
- Under Build and deployment, choose Deploy from a branch.
- Select branch: main; folder: /(root); Save.
- Wait for the Pages deployment to finish, then open the URL shown in Settings > Pages.

Important:
- Keep all three files together in the repository root.
- Use the Pages HTTPS URL; service workers/PWA require HTTPS (GitHub Pages provides HTTPS).
- The app's existing external libraries and icon URL still require internet access.
- Do not upload the ZIP itself as the website entry point; extract it and upload the three files.
