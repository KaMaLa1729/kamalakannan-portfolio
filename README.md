# Kamalakannan A — Personal Portfolio

A responsive, multi-page personal portfolio for an aspiring software developer.

## Pages
- `index.html` — Home and introduction
- `about.html` — About and current learning focus
- `skills.html` — Technical skills
- `projects.html` — Selected projects
- `contact.html` — Contact details and accessible contact form

## Technologies
HTML5, CSS3 and JavaScript.

## Run locally
Open `index.html` in a browser, or run a local server in this folder:

```bash
python -m http.server 8000
```

Visit `http://localhost:8000`.

## Before publishing
1. Review every project description and ensure it accurately reflects your work.
2. Add real project demo URLs and repository links where available.
3. Consider adding a resume PDF after preparing an up-to-date resume.
4. The contact form uses a `mailto:` action, which depends on the visitor having an email application configured. For reliable delivery, connect a secure form backend or form service.
5. Add a canonical URL and social preview image after deploying to your own domain.
6. Run Lighthouse and test with keyboard navigation and a screen reader.

## Accessibility
- Semantic landmarks and descriptive page titles.
- Skip link and labelled main navigation.
- `aria-current="page"` identifies the active page.
- Native form labels, required fields and keyboard-visible focus.
- Responsive layout and reduced-motion preference support.

A perfect Lighthouse score cannot be guaranteed by source code alone; results depend on the deployed site, assets, hosting, content and audit environment.
