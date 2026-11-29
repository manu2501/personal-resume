# Resume of Manoj Kumar Kothuru

Personal resume website for Manoj Kumar Kothuru, Software Engineer III (Senior Associate) at JPMorganChase.

**Live site:** https://manu2501.github.io/personal-resume/

## Files

- `index.html`: the main interactive resume, in a neo-brutalist design.
- `alternative.html`: a clean layout made for printing and saving as a PDF. When opened as `alternative.html?print=1`, the print dialog opens automatically. The **Save as PDF** button on the main page links here.
- `favicon.ico`: the site icon.

## Usage

There is no build step. Open `index.html` in a browser, or serve the folder locally:

```sh
uv run --no-project python -m http.server
```

Then visit http://localhost:8000.

Pushing to `main` deploys the site through GitHub Pages.

To make a PDF, click **Save as PDF** on the main page and choose "Save as PDF" in the print dialog.

## Updating the resume

The resume content is duplicated in `index.html` and `alternative.html`, so change both files to keep the web and PDF versions the same.

## Dependencies

These load from CDNs, so you need an internet connection:

- [Tailwind CSS](https://tailwindcss.com): the Play CDN (v3) in `index.html` and the static v2 build in `alternative.html`
- [Font Awesome 6](https://fontawesome.com)
- [Google Fonts](https://fonts.google.com): Space Grotesk, Space Mono, Playfair Display, Source Sans Pro and DM Sans

## Contact

- Email: manoj2rox@gmail.com
- [GitHub](https://github.com/manu2501)
- [LinkedIn](https://www.linkedin.com/in/manoj2rox/)
