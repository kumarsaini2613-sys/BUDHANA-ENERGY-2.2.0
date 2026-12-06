SUBSTATION ENERGY AUDIT PRO – COMPLETE PACKAGE
29 Substations | PDF Report | Firebase Cloud Sync scaffold | Offline PWA

FILES
- index.html: app, energy calculations, compact landscape PDF report, login and sync UI
- firebase-config.js: paste your Firebase Web App config here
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
The 11 kV balance and 33 kV line balance are shown separately. Energy difference is meter-based balance, not automatically a confirmed technical line loss.

This is an accounting aid, not a protection or live-grid operation tool.


PRELOADED SUBSTATION MASTER DATA
All 29 substations are preloaded from the OLD MF values in Sheet1 of the supplied workbook. UPDATED MAY / UPDATED MF columns are intentionally not used. Meter number, MF(MWH), LCTR and CT CONNECTED are included where provided. Reading values start at 0 and must be entered by the operator. Blank source fields remain blank. Data is saved per device; use CSV backup. Firebase config must be completed separately for cloud sync.
