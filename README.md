# Static Portfolio (AWS S3 + CI/CD)

A lightweight, zero-dependency static portfolio website built with pure **HTML**, **CSS**, and **JavaScript**. Designed for hosting on **Amazon S3** and testing automated **CI/CD deployment pipelines**.

## Features

- **100% Static** — No frameworks, bundlers, or build steps required.
- **Responsive Layout** — Adapts cleanly across desktop and mobile screens.
- **Dark / Light Theme** — Persisted in `localStorage` with system preference fallback.
- **Interactive UI** — Project category filters, scroll-reveal animations, copy-to-clipboard email button, and client-side contact form validation.
- **CI/CD Friendly** — Includes a visible build version badge (`v1.0.0`) in `index.html` to verify pipeline deployments at a glance, plus a custom `error.html` for S3 404 handling.

## Project Structure

```text
.
├── index.html   # Main portfolio page
├── error.html   # Custom 404 error document for S3 static hosting
├── styles.css   # Styling, themes, and responsive layout
├── script.js    # Theme toggle, filtering, and interactive behavior
└── README.md    # Project documentation
```

## Local Preview

Open `index.html` directly in your browser, or run a quick local static server:

```bash
# Using Python
python -m http.server 8000

# Or using Node.js
npx serve .
```

## Deploying to Amazon S3

1. Create an S3 bucket and enable **Static website hosting**.
2. Set:
   - **Index document:** `index.html`
   - **Error document:** `error.html`
3. Configure bucket policy (or CloudFront OAC) to serve the files.
4. Sync files manually or from your CI/CD pipeline:

```bash
aws s3 sync . s3://YOUR-BUCKET-NAME --delete \
  --exclude ".git/*" \
  --exclude ".github/*" \
  --exclude "README.md"
```

## Testing CI/CD Changes

To quickly confirm a pipeline run deployed successfully, bump the version badge in `index.html`:

```html
<code id="build-version">v1.0.1</code>
```

Commit and push to trigger your pipeline, then refresh the S3 website URL to verify the updated version.
