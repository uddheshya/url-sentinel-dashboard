# URL Sentinel website — GitHub Pages upload

This folder contains the ready-to-publish website entry file, `index.html`. It is self-contained: the styles, scripts, saved evaluation data, profile image, and downloadable CSV files are embedded in it. GitHub Pages can serve it as a static website; the Python local server is not needed online.

## Publish once

1. Sign in to GitHub as `uddheshya` and create a **public** repository named `url-sentinel-dashboard`.
2. Upload the files in this folder to the repository's top level. Make sure `index.html` is at the top level.
3. Open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, select branch **main** and folder **/(root)**, then save.
4. Wait for the Pages deployment to finish in the repository's **Actions** tab. The expected address is `https://uddheshya.github.io/url-sentinel-dashboard/`.

After publication, the same link should work from any laptop with internet access. To update the website later, replace `index.html` in the repository and commit the change; Pages will publish the new version. The address depends on keeping the GitHub account and repository available, so no free host can promise literal permanence.

## What the site does

It is a static presentation of the bundled, saved model-evaluation outputs. It does not run a model on new URLs or scan live websites. The site includes the profile photo and phone number shown in the page; anyone who can access the public site can see them.
