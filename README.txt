DIGITAL INFOTECH COMPUTER INSTITUTE – WEBSITE PACKAGE

CONTENTS
- index.html: institute website
- assets/gallery-01.jpg through gallery-09.jpg: nine photos supplied by the institute

LOCAL PREVIEW
1. Extract the ZIP.
2. Open index.html in Chrome.
3. Keep the assets folder beside index.html.

GALLERY
- All nine supplied photos are included.
- Tap/click any photo to view it larger; close with X, outside click, or Escape.

IMPORTANT EXAM SECURITY LIMITATION
The current examination in this package is a FRONT-END PRACTICE DEMO. Questions and answer keys are included in browser JavaScript, and scoring occurs in the browser. Local progress saving only helps restore a practice session on the same browser/device; it is NOT secure server-side autosave and cannot prevent cheating or tampering. Do not use this version for official/high-stakes exams.

NEXT REQUIRED SERVER SETUP FOR A SECURE EXAM
A trusted backend must hold the answer key, issue exam sessions, validate time and attempts, and grade submissions server-side. That backend is not deployed or connected in this ZIP. A Firebase/Google Apps Script project and its owner-side deployment/configuration are still required. Never publish admin credentials or service-account keys in index.html.

HOSTING
The static site can be hosted on Firebase Hosting free tier subject to Google's current quotas and terms. Backend features and usage limits must be checked before launch; free hosting does not automatically make every backend feature free.

BACKEND SOURCE (NOT YET DEPLOYED)
- backend_apps_script/Code.gs: Google Apps Script API source for server-side exam grading, login, student records, notices and enquiries.
- backend_apps_script/README_SETUP_HI.txt: Hindi setup and deployment steps.
- The website frontend is NOT yet connected to this backend. Do not use current browser-based exam for official exams.


CENTER CODE GATE (added)
Before opening any practice paper, the website asks for the Center Code. The configured code is Dici@123. The code is checked in browser-side JavaScript, so it is a basic access prompt only; it is NOT secure against someone inspecting the website source. For real protection, validate the code on a deployed backend (Apps Script/Firebase) before issuing exam questions.

IMPORTANT: This is a source package, not a live deployed secure examination system.
Read FINAL_STATUS_HI.txt and backend_apps_script/README_SETUP_HI.txt before publishing.
