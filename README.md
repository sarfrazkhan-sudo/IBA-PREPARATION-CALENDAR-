# IBA Prep: 120-Day Calendar (PWA)

IBA Sukkur entry test study calendar (15 Nov 2026 to 14 Mar 2027): English + Maths + IQ every day.
Tick off each day, progress is saved on your device, and the app works fully offline.

## Files
| File | Purpose |
|---|---|
| `index.html` | The calendar app |
| `manifest.json` | PWA manifest (name, icons, colours) |
| `sw.js` | Service worker (offline support) |
| `icons/` | Logo (SVG + PNG sizes + maskable icons) |
| `IBA_Schedule_All_Subjects.pdf` | Full schedule PDF (also cached offline) |
| `.nojekyll` | Tells GitHub Pages to serve files as they are |

## Publish on GitHub Pages
1. Create a new repository on GitHub and upload **all** these files (keep the `icons` folder).
2. Go to **Settings > Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
3. After a minute your app is live at `https://YOUR-USERNAME.github.io/REPO-NAME/`.

## Make an Android app with PWABuilder
1. Open https://www.pwabuilder.com and paste your GitHub Pages link.
2. Check that manifest and service worker show green ticks.
3. Click **Package for stores** and choose Android (or Windows / iOS).

## Updating the app
After you change any file, open `sw.js` and change `VERSION` (for example `iba-prep-v2`) so installed apps download the new files.
