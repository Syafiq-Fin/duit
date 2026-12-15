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

FILL AN ENTRY FROM A MAYBANK / MAE ALERT
iPhone apps can't read another app's notifications, so Duit reads the
alert's text instead. Nothing is saved until you check it and slide.

In Duit: tap +, then "Bank alert", then Paste (or paste into the box and
tap "Fill it in"). It fills the amount, money in or out, who, the date,
and your card if the alert says "ending 1234" and that card's last 4
digits are saved in Duit. Also under More > Bank alert.

One-time iPhone Shortcut so you never have to copy by hand:
 1. Open the Shortcuts app, tap +, name it "Duit alert".
 2. Add action "Take Screenshot".
 3. Add action "Extract Text from Image" (input: Screenshot).
 4. Add action "Copy to Clipboard" (input: Text from Image).
 5. Add action "Show Notification", text:
    "Copied. Open Duit, tap + then Bank alert, then Paste."
 6. Settings > Accessibility > Touch > Back Tap > Double Tap >
    pick "Duit alert".
Use it: when the Maybank/MAE banner shows (or in Notification Centre),
double-tap the back of your iPhone, then open Duit and tap Paste.

If you use Duit in Safari instead of from the Home Screen, you can skip
the paste: replace step 4 with "URL Encode" (Text from Image), then
"Open URLs" with https://syafiq-fin.github.io/duit/#alert= followed by
the URL Encoded Text variable. Don't use this with the Home Screen app:
iPhone keeps Safari's data and the Home Screen app's data separate, so
the entry would land in Safari's copy.
