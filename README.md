# Rail Tools

A simple, bilingual (English/Hindi) landing page for railway staff to find and download Android apps.

## Host the website with GitHub Pages

1. Open **Settings → Pages** in this repository.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select the `main` branch and `/ (root)`, then click **Save**.
4. After the deployment completes, GitHub will show the website URL in the Pages settings.

The site is the `index.html` file at the repository root. It is a static website; no server or build step is required.

## Publish app downloads

For each app, create a GitHub Release in this repository and attach the APK using the exact asset filename in `index.html`. The current sample entries expect:

- `route-fare-finder.apk`
- `duty-returns-pdf.apk`

The download buttons point to the latest release assets in this repository. Update the app names, descriptions, versions, sizes, release dates, and notes in the `APPS_DATA` array in `index.html` to match each release. The cards currently contain sample app information; replace it before sharing the site with users.

To show your WhatsApp Channel button, set `WHATSAPP_CHANNEL_URL` in `index.html` to your real channel URL. The button is hidden until a URL is configured.

## Update the site

Edit `index.html` and commit the change to `main`. GitHub Pages will redeploy the site automatically.
