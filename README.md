# Lynk Us website

One-page website for Lynk Us, Ben's digital advertising, web and branding business.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole website: layout, styles and script in one file |
| `assets/ben.jpg` | Headshot used in the About section |
| `assets/logo-*.svg` | The LL logo in white, navy, and white on navy (also used as the browser tab icon) |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

## Publish it free on GitHub Pages

1. Create a new repository on GitHub (for example `lynk-us`) and upload everything in this folder, keeping the `assets` folder.
2. In the repository, go to **Settings > Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, pick the `main` branch and the `/ (root)` folder, then save.
4. After a minute the site is live at `https://<your-username>.github.io/lynk-us/`.

To use your own domain (for example `lynkus.ca`), add it under **Settings > Pages > Custom domain** and follow GitHub's DNS instructions.

## Before going live

- **Email address:** `hello@lynkus.ca` in `index.html` is a placeholder. Search for it and replace it with your real address.
- **Contact form:** GitHub Pages only hosts static files, so the form can't send messages on its own. The easiest fix is a free form service such as Formspree:
  1. Create a form at formspree.io and copy its endpoint (looks like `https://formspree.io/f/abcdwxyz`).
  2. In `index.html`, change `<form id="f" novalidate>` to `<form id="f" action="https://formspree.io/f/abcdwxyz" method="POST">`.
  3. In the `<script>` at the bottom, delete the block that starts with `f.addEventListener('submit'` so the form submits normally.

## Editing

Open `index.html` in any text editor. Text is plain HTML; colours are set at the top of the `<style>` block (`--bg`, `--ink`, `--acc`).
