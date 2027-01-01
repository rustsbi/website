# RustSBI website

Run `npm ci` and `npm run serve` to preview the site. Run `npm run build` to generate
the static site in `dist/`.

## Publishing

A push to `main` or a manual run on `main` builds the site once. The workflow deploys
the Pages artifact to GitHub Pages, then downloads that same artifact and publishes
it to the `rustsbi-website` project on Alibaba Cloud ESA Pages. GitHub Pages must
finish successfully before the ESA job can start.

Keep the GitHub Pages source set to **GitHub Actions**. The ESA job uses GitHub OIDC
and the repository variables `ESA_OIDC_PROVIDER_ARN` and `ESA_ROLE_ARN` to obtain
temporary credentials. The workflow does not change DNS or custom domains.

If only ESA fails, use **Re-run failed jobs** on the latest deployment while its
artifact is available (seven days). After it expires, run the workflow on `main`
to publish a fresh build to both services.
