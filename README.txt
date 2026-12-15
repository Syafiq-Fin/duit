DUIT TRACKER - your own copy
============================
This folder is the whole app. It does not need Claude, a server or an account.
Your entries are saved on the phone itself (in the browser's storage for this app).

PUT IT ON YOUR IPHONE (free, about 10 minutes, once)
1. Make a free account at github.com (skip if you have one).
2. Tap + (top right) > New repository. Name it: duit. Set it to Public. Tap Create.
3. On your computer, on the new repo page, click "uploading an existing file". Drag in every file from
   this folder (index.html, sw.js, manifest.webmanifest and the 4 png icons). Commit.
4. Settings > Pages. Under "Build and deployment" choose Deploy from a branch,
   branch: main, folder: / (root). Save. Wait 1-2 minutes.
5. On your iPhone open Safari and go to https://YOUR-GITHUB-NAME.github.io/duit/
6. Tap Share > Add to Home Screen > Add. Open it from the home screen from now on.

GOOD TO KNOW
- The code is public on GitHub. Your money data is NOT. It never leaves your phone.
- Back up: Settings > Back up everything saves one .json file (entries, accounts,
  trips, receipt photos). Keep it in Files or iCloud Drive. Do this every week or two,
  and before you change phones or delete the app.
- Restore: Settings > Restore from backup, pick the .json file.
- Moving from the Claude version: open Duit tracker in Claude > Settings >
  Back up everything, then restore that file here.
- Receipt "Read it for me" needs Claude, so this copy only attaches the photo.
- To update the app later: upload the new index.html over the old one, and change
  VERSION in sw.js (e.g. duit-v2-2) so phones pick up the new version.
