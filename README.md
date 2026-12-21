# IVUS Platform — CDCI Simulations

**From Pixels to Plaque** · IVUS segmentation and review platform  
Center for Digital Cardiovascular Innovation · Created by Raphael Arenas Pecora, MD

The app runs in the browser. Frame images, DICOM files and curves stay on the device that opens the page, unless you sign in to the **☁ Lab cloud** and share a case: then they are stored in the lab's own Firebase project, readable only by the emails on the lab list. This repository holds only the app itself, never case data.

---

## Put it online with GitHub Pages (one time, about 10 minutes)

1. Create a free account at **github.com** (or sign in).
2. Top right **+** → **New repository**.
   - Name: `ivus-studio`
   - Choose **Public** (free GitHub Pages needs a public repository; only the app code is in it, never patient data).
   - Click **Create repository**.
3. On the new repository page click **uploading an existing file**.
4. Drag in **everything in this folder**: `index.html`, `manifest.webmanifest`, `sw.js`, `.nojekyll`, `README.md` and the `icons` folder.  
   (On a Mac, press Cmd+Shift+. in Finder to see `.nojekyll`; it is optional.)
5. Click **Commit changes**.
6. Go to **Settings** → **Pages** (left menu).
   - Source: **Deploy from a branch**
   - Branch: **main**, folder **/ (root)** → **Save**.
7. After 1–2 minutes the page shows your address, for example  
   `https://YOUR-USERNAME.github.io/ivus-studio/`  
   Open it on any computer — that is IVUS Platform online.

### Updating to a new version
Repository → **Add file → Upload files** → drop the new `index.html` (and anything else that changed) → **Commit changes**. The site updates in a minute or two; open the app once online to refresh the offline copy.

---

## Install on iPhone / iPad (home-screen app)

1. Open your GitHub Pages address in **Safari**.
2. Tap **Share** (square with arrow) → **Add to Home Screen** → **Add**.
3. The IVUS Platform icon (beating CDCI heart) is now on your home screen and opens full screen like an app. It also opens without internet once it has been opened online.

**Using it on iPhone**
- **Review mode** opens by default on the phone: swipe left / right to change frame, pinch to zoom, double-tap to fit, tap **Review ✓** to mark a frame reviewed, **ⓘ** for areas, notes and layers.
- **✎ Edit** switches to all segmentation tools (best on iPad): tap to add points, drag handles with a finger, **long-press = delete a point** (same as right-click), double-tap closes a drawn curve.
- Loading a case: copy the case's frame images (and the DICOM, and/or an exported JSON) to the iPhone **Files** app (iCloud Drive, Box, OneDrive…). In IVUS Platform tap **Select frame images…** → open the folder → **Select → Select All** → **Open**.
- Work is auto-saved on that device. Use **Export JSON** to move work between iPhone and computer (Import on the other side).

## On a computer
Open the address in Chrome or Edge. Everything works as in the desktop file, including **Continue last case** (choose *Allow on every visit* when asked), split view with the DICOM, the Review PDF and the JSON / CSV exports.

---
Before using it with patient images, check that your institution's IT / IRB policy allows web-hosted analysis tools (the data itself stays on the device).
