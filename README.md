# Towing Pull Estimator

A small offline web app that estimates the bollard pull needed to tow a vessel, from its displacement, towing speed, size and the weather.

```
BP (t) = [ D^(2/3) × v³ ÷ 7200 + Cmw × B × H ] × K
```

D = displacement (t), v = towing speed (kn), B = beam (m), H = height of the wind-facing area above water (m).
Cmw and K come from the Beaufort force: Bft 4 → 0.0025 and 3; Bft 10–11 → 0.015 and 8; straight-line in between.
Leave beam, height, K or Cmw blank and the app estimates them.

Method: Capt. P. Zahalka, *Bollard Pull*, Association of Hanseatic Marine Underwriters. Use it as a rough guide only.
It was written for ocean tows of ships and ignores current and snatch loads, so keep a good margin for small craft.

## Deploy on GitHub Pages

1. Create a new repository on GitHub (for example `towing-pull`).
2. Upload every file in this folder to the root of the repository, keeping the `icons` folder, and commit.
3. In the repository, go to **Settings → Pages**. Under **Build and deployment**, set **Source** to *Deploy from a branch*, choose `main` and `/ (root)`, then click **Save**.
4. After a minute or two, the app is live at `https://<your-username>.github.io/towing-pull/`.

## Install on a phone or laptop

- **iPhone or iPad:** open the link in Safari, tap **Share**, then **Add to Home Screen**. Open the app once while you're online, and after that it works offline.
- **Android or Chrome:** open the link, then choose **Install app** (or **Add to Home screen**) from the menu.
- **Desktop Chrome or Edge:** click the install icon in the address bar.

## Updating

After you change any file, edit `VERSION` in `sw.js` (for example `towpull-v2`). Installed copies then pick up the change the next time they're opened online.
