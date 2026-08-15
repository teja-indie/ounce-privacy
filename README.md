# Privacy-policy hosting

Google Play requires a privacy policy at a public, active, non-geofenced,
non-editable HTML URL. A PDF, private repository page, or editable document is
not suitable.

This directory is ready to publish through GitHub Pages without buying a
domain. The app expects this URL:

`https://teja-indie.github.io/ounce-privacy/no-nonsense-pdf-tools/`

## One-time setup

1. Create a **public** GitHub repository named `ounce-privacy` under the
   `teja-indie` account.
2. Copy the contents of this `privacy-site/` directory to the repository root.
3. In that repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, then select
   `main` and `/ (root)`.
5. Wait for the Pages deployment, then open the URL above in a private browser
   window with JavaScript disabled. It should still display normally.
6. Put that exact URL in **Play Console → Policy and programs → App content →
   Privacy policy**.

The policy is also linked inside the app. Keep `PRIVACY_POLICY.md` and this HTML
copy aligned whenever data handling, SDKs, permissions, billing, update checks,
or sharing behavior changes.

The public hosting repository should contain policy documents only. Do not make
the private app repository public merely to obtain a Pages URL.
