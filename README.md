# Shrishti — Professional Portfolio

A responsive, dependency-free static portfolio with a premium dark-tech visual system, selective glassmorphism, electric-blue accents and native CSS/JavaScript interactions.

## Included
- Responsive desktop, tablet and mobile layouts
- Sticky glass navigation with active-section tracking
- Animated hero and scroll-triggered reveals
- Categorized technical skills without invented proficiency scores
- SkillCraft Technology internship experience
- Four expandable project case studies
- Research and explorations section
- Interactive nine-stage learning roadmap
- ISRO IIRS certification section
- Contact form that prepares an email in the visitor's email application
- Reduced-motion support, keyboard focus styles, semantic sections and SEO/Open Graph metadata

## Run locally
Open `index.html` in a browser, or run a local static server:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deploy with GitHub Pages
1. Create a public GitHub repository named `shrishti-portfolio`.
2. Upload `index.html`, `styles.css`, `app.js`, and `README.md` to the repository root.
3. In repository Settings → Pages, select **Deploy from a branch**.
4. Select `main` and `/ (root)`, then Save.
5. Wait for the Pages deployment and verify the public URL.

## Deploy with Vercel
1. Push these files to a GitHub repository.
2. Import the repository into Vercel.
3. Select **Other** as the framework preset if asked.
4. Leave the build command empty and set the output directory to `.`.
5. Deploy and verify the public URL.

## Personal details to add before public submission
- Add the exact LinkedIn URL in `index.html` where the LinkedIn placeholder appears.
- Add the contact recipient in `app.js` by setting `CONTACT_EMAIL`.
- Replace the S monogram in the hero with a professional photograph when ready.
- Add verified repository links and genuine project screenshots when available.

No fabricated model metrics, awards or publication claims are included.

## Automated GitHub Pages deployment

A workflow is included at `.github/workflows/deploy.yml`. After pushing the project to the `main` branch:

1. Open repository **Settings → Pages**.
2. Under **Build and deployment**, choose **GitHub Actions** as the source.
3. Open the **Actions** tab and confirm that `Deploy portfolio to GitHub Pages` completes successfully.
4. Open the published Pages URL shown in the workflow deployment environment and test it.
