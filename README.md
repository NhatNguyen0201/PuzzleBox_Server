# Puzzle Box website

Static website for GitHub Pages. Includes Home, Privacy Policy, and Terms of Service.

## Before publishing

1. Search the project for `YOUR_SUPPORT_EMAIL`, `YOUR_DEVELOPER_NAME`, `[DEVELOPER / COMPANY NAME]`, `[INSERT DATE]`, and other bracketed placeholders. Replace them with accurate details.
2. Review `privacy.html` against the exact release build and every SDK/permission used (especially AdMob, analytics, crash reporting, consent and advertising personalization). The template is not a substitute for completing the actual Google Play Data safety disclosures.
3. In `index.html`, replace the two `href="#"` Google Play links with the app's public Play Store URL after release.
4. Set your publisher's jurisdiction in `terms.html` and obtain legal review if needed.
5. Ensure the privacy policy is publicly accessible, does not require login, and its URL is entered in Play Console.

## Deploy to GitHub Pages

1. Create a GitHub repository, for example `puzzle-box-website`.
2. Upload all files and folders in this package to the repository root (so `index.html` is at the root).
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
5. Wait for GitHub Pages to publish. Your site will be available at `https://YOUR_GITHUB_USERNAME.github.io/puzzle-box-website/`.

Privacy URL: `https://YOUR_GITHUB_USERNAME.github.io/puzzle-box-website/privacy.html`
Terms URL: `https://YOUR_GITHUB_USERNAME.github.io/puzzle-box-website/terms.html`

No build step or framework is required.
