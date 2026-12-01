# Sayassat — Robotics Engineering Portfolio

A simple, responsive portfolio website built with HTML, CSS, and JavaScript.

## Files and folders

- `index.html` — website content
- `style.css` — light-theme styling
- `script.js` — small page interactions
- `assets/` — project photographs
- `certificates/` — PDF certificates linked from the achievements section

## Publish with GitHub Pages

1. Upload the contents of this folder to the **root** of your GitHub Pages repository.
2. Keep the `assets` and `certificates` folders in the repository; do not upload only the HTML file.
3. In the repository, open **Settings → Pages**.
4. Select **Deploy from a branch**, choose `main` and `/(root)`, then save.

The photo and certificate links use relative paths, so they work when the complete folder structure is uploaded.

## Add more images

Put new image files in `assets/`, then reference them in `index.html`, for example:

```html
<img src="assets/another-project-photo.jpg" alt="Description of the photo">
```

## Add more certificates

Put PDF files in `certificates/`, then add a link:

```html
<a href="certificates/my-certificate.pdf" target="_blank" rel="noreferrer">
  View certificate (PDF)
</a>
```

## Before publishing

Replace the placeholder LinkedIn and email links in `index.html` with your actual details.
