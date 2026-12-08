SUBSTATION ENERGY AUDIT PRO – COMPLETE PACKAGE
29 Substations | PDF Report | Firebase Cloud Sync scaffold | Offline PWA

FILES
- index.html: app, energy calculations, compact landscape PDF report, login and sync UI
- firebase-config.js: prefilled with the previously shared energy-acount Firebase Web App config
- manifest.webmanifest: installable app details
- sw.js: offline cache (v3)
- icons/: PWA icons

IMPORTANT – CLOUD SYNC ACTIVATION
The package is prepared for Firebase Authentication + Cloud Firestore, but it cannot sync until you connect YOUR Firebase project:
1. Open https://console.firebase.google.com/ and select/create your project.
2. Project settings > General > Your apps > Add app > Web app. Copy the config values.
3. Put the real values into firebase-config.js, replacing every PASTE_/YOUR_ placeholder.
4. Firebase Console > Authentication > Sign-in method > enable Email/Password.
5. Firestore Database > Create database.
6. Firestore Rules (basic owner-only access):
   rules_version = '2';
   service cloud.firestore {
     match /databases/{database}/documents {
       match /users/{userId}/{document=**} {
         allow read, write: if request.auth != null && request.auth.uid == userId;
       }
     }
   }
7. Upload ALL files/folders from this ZIP to the root of your GitHub Pages repository (index.html must be at root).
8. Open the same website on phone and Windows computer. Use the SAME email/password on both.
9. Select a substation. Its local record is uploaded if the cloud record is new; otherwise the cloud record is loaded. Changes then sync while online.

DATA SAFETY
- Existing localStorage key and station records are retained; do not clear browser/site data.
- Before first cloud login, download CSV from each device as a backup.
- Cloud sync is per signed-in account and selected station. The first device to initialize a station seeds an empty cloud record. If a cloud record already exists, it is loaded on the device.
- Simultaneous edits to the same station from two devices are last-write-wins. Avoid editing the same station at the same time.
- Offline entries remain in local storage. The app writes to cloud when online and signed in; check the sync status message after reconnecting.
- Firebase web config is not a password, but Firestore security rules and Authentication must be enabled as above.

PDF
Use Report / PDF, then choose Save as PDF in the print dialog. A4 landscape compact report is used. If a station has many meter rows, the browser may paginate; inspect the PDF before official use.

ENERGY CALCULATION
Energy = (Current reading - Previous reading) × MF. kWh is divided by 1000 to display MWh. MWh is not divided.
The 11 kV balance and 33 kV section accepts one monthly received-energy total in MWh only (for example, 1200 MWh). It compares that value with the sum of 11 kV incomer energy and displays the meter-based difference and percentage. Energy difference is not automatically a confirmed technical line loss.

This is an accounting aid, not a protection or live-grid operation tool.

MASTER METER DATA
- All 29 substations are preloaded from Sheet4 of the supplied workbook.
- Source columns used: Meter No., LCTR, CT CONNECTED, and the original MF(MWH) column.
- The INCOMING SMART METER UPDATED MAY and UPDATED MF columns are intentionally ignored.
- Sheet4 contains 52 incoming groups and 170 outgoing feeder entries.
- Meter metadata is fixed from Sheet4; previous/current readings and dates remain editable.
- Four blank MF entries in Sheet4 remain blank and must be verified before calculating those meters.
- Meter energy unit is set to MWh to match the MF(MWH) source heading.


CLOUD SYNC
- The previously shared energy-acount Firebase Web App config is now included.
- Confirm Email/Password is enabled in Firebase Authentication and Firestore is created.
- Publish owner-only Firestore rules shown above. Then sign in using the same account on each device.


SYNC FIX (v5)
- Removed the repeated OK/Cancel conflict popup.
- When local and cloud records differ after sign-in, the device copy is preserved in localStorage key energySyncConflictBackupV1, and the shared cloud copy is loaded.
- Pending offline edits are still uploaded first.
- Stable comparison ignores JavaScript object-key ordering.
- Service worker cache version was bumped and the app shell now checks for an updated index.html when online.
- Before deploying, keep CSV backups on both devices. After deployment, reload the site once while online so the updated service worker installs.
