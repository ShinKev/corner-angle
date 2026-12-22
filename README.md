# Angle de coin / Corner angle

Offline web app (PWA) that calculates the angle of a wall corner using the Law of Cosines
(Al-Kashi's theorem). French and English, mm / cm / pouces (″).

**Measuring:** make a mark on each wall, measure corner → mark A (**a**), corner → mark B (**b**),
then straight across between the two marks (**c**).

`angle = arccos((a² + b² − c²) / (2·a·b))`

**Using the app:** everything fits on one screen, with a built-in keypad (the phone keyboard never
opens). Tap a tile (a, b, c) to choose what you type; **▶ Suivant** moves to the next one, **⌫**
deletes a digit, **C** clears all three for the next corner. **?** shows the measuring steps and the
install button.

## Files

| File | Purpose |
|------|---------|
| `index.html` | The app (HTML, CSS and JS in one file, no dependencies) |
| `manifest.json` | Name, icons and fullscreen mode for installing on Android |
| `sw.js` | Service worker: caches the app so it works offline |
| `icons/` | App icons (192, 512, maskable 512) |

## Publish on GitHub Pages

1. On github.com, create a new **public** repository, e.g. `corner-angle`
   (GitHub Pages on a free account needs a public repo).
2. Upload the contents of this folder to the root of the repo (Add file → Upload files),
   keeping the `icons/` folder.
3. Go to **Settings → Pages**. Under *Build and deployment*, choose **Deploy from a branch**,
   branch **master**, folder **/ (root)**, then **Save**.
4. After a minute, the app is live at `https://<your-username>.github.io/corner-angle/`.

## Install on an Android phone

1. Open the URL above in **Chrome** on the phone (needs internet the first time).
2. Tap **?** → **Installer l'app** in the app, or Chrome menu ⋮ → **Install app / Add to Home screen**.
3. The icon appears on the home screen. From then on it works **without internet**.

## Updating the app

After changing any file, increase the version in `sw.js` (currently `corner-angle-v7` → `corner-angle-v8`)
and upload again. Phones pick up the new version the next time the app is opened with a connection,
and it is active from the following launch.
