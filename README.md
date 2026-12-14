# King ChiterChat

A free, browser-based coding workspace for **king.chiterchat.com**. The project is a dependency-free static site: edit HTML, CSS, and JavaScript, preview the result, and try a few locally generated starter designs.

## Run locally

Open `index.html` in a modern browser. No build step, package installation, API key, or server is required.

> The assistant interface is a local demo, not a connection to a hosted AI model. Prompts select starter layouts in the browser; no prompt data is sent to a service.

## Deploy with GitHub Pages

The workflow in `.github/workflows/pages.yml` publishes the repository on every push to `main` and on manual runs. In the repository's **Settings → Pages**, choose **GitHub Actions** as the build and deployment source if it is not already selected.

The `CNAME` file configures the custom domain `king.chiterchat.com`. In the DNS provider for `chiterchat.com`, create a CNAME record for host `king` pointing to `pro9-star.github.io`. After DNS propagates and Pages finishes issuing its TLS certificate, the site will be available at `https://king.chiterchat.com`.
