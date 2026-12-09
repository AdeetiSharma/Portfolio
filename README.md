# Aditi Sharma · Portfolio

Personal portfolio of Aditi Sharma, software engineer in St. John's, Newfoundland.

**Live site:** https://aditi-sharma-portfolio.netlify.app

## What's here

- `index.html`: the whole site in one file (HTML, CSS and JavaScript). Animations use GSAP from a CDN.
- `resume.pdf`: the résumé linked from the site.

The site has two modes. **Quick view** is the default: a scannable page with project cards. **Story view** is a scroll-driven story in six chapters, following a paper plane.

## Run locally

```bash
python -m http.server 8080
# then open http://localhost:8080
```

## Deploy

The site is hosted on Netlify:

```bash
npx netlify-cli deploy --prod --dir .
```
