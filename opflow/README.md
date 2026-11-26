# OpFlow Website

A responsive, static HTML, CSS and JavaScript awareness website for OpFlow.

## Run locally

Open `index.html` directly in a browser, or serve this folder with:

```powershell
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Project structure

- `index.html` - page structure, navigation and content
- `static/style.css` - page layout, component styles, responsive breakpoints and interactions
- `static/app.js` - mobile navigation, menu state and demo form behavior
- `static/assets/` - logo, application screenshots, mobile screens and industry photography
- `.gitignore` - excludes virtual environments, caches and local log files

## Demo form

The demo form is submitted through Formspree. It validates the name and email fields, prevents duplicate submissions while sending, and displays success or error feedback without reloading the page.

## Page sections

- Operational overview
- Manager dashboard
- Technician field workflow
- Proof and reporting
- Job lifecycle
- Six recommended industries
- Integration and configuration
- Pricing
- Demo request form

## Development notes

- No framework or package installation is required.
- Keep linked assets inside `static/assets/`.
- Use descriptive alternative text for meaningful images.
- Preserve the existing viewport and reduced-motion support when changing animations.
- JavaScript syntax can be checked with `node --check static/app.js`.
