# Sushant Fotedar — personal website (v3)

Five pages: Home + Research, Teaching, CV, My Journey, Gallery. Built with plain HTML, CSS and JavaScript, no build step, package manager, API key or paid service. Natural Earth low-resolution geographic data (public domain) is included locally. All functionality works on a static web host.

## Publish on GitHub Pages
1. Sign in to GitHub and create a public repository named `YOUR-USERNAME.github.io` (replace with your actual username).
2. Extract the ZIP. Upload the **contents** of this folder, including the `assets` folder, to the root of your repository. `index.html` must be at the root, not inside another folder. Commit the changes to `main`. The `.nojekyll` file is included; if hidden by your file explorer, you can create it in GitHub using Add file > Create new file.
3. In the repository go to Settings > Pages > Build and deployment. Choose Deploy from a branch, then `main` and `/ (root)`, and Save.
4. When the Pages deployment finishes, open `https://YOUR-USERNAME.github.io`.

Official instructions: https://docs.github.com/en/pages/quickstart

## Preview locally
Open `index.html` in your browser, or run `python -m http.server 8000` from this folder and open http://localhost:8000.

## Personalise before publishing
- `index.html`: edit biography and research directions; the portrait is stored in `assets/photos/profile.jpg`; supervisor links are in the Supervision section. Research topics are provisional: confirm what is suitable for public release.
- `teaching.html`: review teaching details and public resources; interactive example is original and not official course content.
- `cv.html`: review the public web CV populated from the supplied December 2026 CV. Overlapping employment dates are preserved as supplied; verify them before publication. Print / Save as PDF uses your browser; no final CV PDF is included.
- `assets/journey-data.js`: add verified city-level locations for birthplace, ancestry, residences and education. Keep exact home addresses and private family details out. Current markers include Kashmir (approximate region), Faridabad, Greater Noida, Gurgaon, Mumbai, Paris and Leicester. Educational connections are illustrative, not migration routes. Paris and Greater Noida are marked education only; Gurgaon career only, unless residence is confirmed. Greater Noida is based on Sharda University’s published campus address (https://sharda.ac.in/contact).
- `assets/gallery-data.js`: upload your own images in `assets/photos/`, then add the entries as shown in the example comment. Strip precise GPS metadata and check permission before sharing photos of other people.
- `assets/style.css`: change the colours using the CSS variables at the top. The v3 design uses local system font stacks: Arial/Helvetica headings and Charter/Cambria body copy. No external fonts are loaded.
- Add your public academic email, ORCID, Google Scholar or other professional links once verified.

No analytics, cookies, external fonts, or external runtime libraries. Theme preference is stored locally by your browser. Website is not yet deployed. Review all content before making it public.
