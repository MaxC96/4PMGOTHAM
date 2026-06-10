# Gotham Solutions Group CMS Site

This version keeps the site as a fast static website, but moves major business content into:

`content/site-content.json`

## Easiest local editing

Open `content/site-content.json` and update:
- Company name
- Headlines
- Services
- Reviews
- Results
- About text
- Contact text

Then refresh the website.

## CMS admin editor

This package also includes a Decap CMS admin area:

`/admin/index.html`

To use the visual CMS editor:
1. Upload this site to GitHub.
2. Deploy it with Netlify.
3. Enable Netlify Identity.
4. Enable Git Gateway.
5. Visit `yourdomain.com/admin`.

After setup, you can edit site content in a browser without touching code.

## Important

The CMS editor requires deployment with Netlify Identity/Git Gateway or another configured Decap CMS backend. The site itself still works locally as a static site.
