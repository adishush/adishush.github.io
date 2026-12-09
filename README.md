# Adi Shushlev - Portfolio

A portfolio site with a drivable 3D career road as the front page and a classic one-page version behind it. No build step: just upload the files.

## Files

- `index.html` - the 3D tour (Three.js). A road runs through the career in order (Navy pier, Rafael hangar, KLA fab, Gilboa yard, home lab, an empty plot for the next team); each stop opens a case study, the resume or contact details
- `classic.html` - the same content as a normal scrolling page, linked from the 3D tour
- `vendor/three.min.js` - the Three.js library, hosted with the site so nothing loads from other servers
- `fonts/archivo.woff2` - the Archivo font, hosted with the site
- `Adi_Shushlev_CV.pdf` - the CV behind the "Download CV" buttons (public version, no phone number)

## Publish on GitHub Pages

1. On GitHub, create a new **public** repository.
   - Name it `<your-username>.github.io` to get the address `https://<your-username>.github.io`.
   - Any other name works too, and the address becomes `https://<your-username>.github.io/<repo-name>`.
2. Click **Add file > Upload files** and drag in everything from this folder, keeping the `fonts` and `vendor` folders. Commit.
3. Go to **Settings > Pages**. Under "Build and deployment", choose **Deploy from a branch**, branch `main`, folder `/ (root)`, and save.
4. Wait a minute or two, then open the address shown at the top of the Pages settings.

## Updating

- To change text, edit `index.html` on GitHub (pencil icon) and commit. The site updates within a minute or two.
- In the 3D tour, the case studies, resume and contact text live near the top of the script in `index.html` (`CASES`, `RESUME_HTML`, `CONTACT_HTML`). The classic page has its own copy in `classic.html`, so update both.
- If a visitor's browser can't run 3D, the tour sends them to `classic.html` automatically.
- To swap the CV, upload a new PDF with the same name, `Adi_Shushlev_CV.pdf`.
