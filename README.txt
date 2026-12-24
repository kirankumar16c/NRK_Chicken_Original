NRK CHICKEN BILLING & POS — prototype v1

WHAT IS INCLUDED
- Android-friendly responsive billing interface
- Product catalogue, per-item price/GST and stock
- Weight-based billing (kg, grams, pieces)
- GST invoice calculations (rates configurable per product)
- Existing PhonePe QR image upload/display
- PhonePe CSV import with exact-amount suggestions; user confirmation required
- Print bills and share bill text using Android share sheet / WhatsApp
- Daily and all-time summaries, CSV export and JSON backup/restore
- Local browser storage and offline cache after first load

HOW TO USE ON ANDROID
1. Host this folder on an HTTPS web host (or run locally for testing).
2. Open the hosted URL in Chrome on Android.
3. Chrome menu > Install app / Add to Home screen.
4. Configure shop details and products; upload your existing PhonePe QR image.
5. Create bills. For PhonePe, import an exported transaction CSV and verify in PhonePe Business before confirming a match.

APK STATUS
This delivery is a Progressive Web App (PWA), installable from Android Chrome. It is not a signed APK. An Android SDK/Gradle build environment and signing key are needed to generate a native APK; neither was available in this build environment.

PHONEPE AUTOMATIC MATCHING LIMITATION
A static QR image does not expose payment events to an app. Genuine live auto-matching needs PhonePe merchant-approved API/webhook access, merchant onboarding/credentials, and a secure backend. Never put API secrets in this browser app. The current CSV import is an interim reconciliation workflow and never auto-marks a bill paid without human confirmation.

GST NOTE
Tax rates are configurable. Confirm HSN and applicable GST treatment with your accountant before issuing tax invoices. Add GSTIN and address in settings if registered.

DATA
Data is stored in localStorage on this device/browser. Export a backup regularly. Clearing browser data can erase records. This prototype is not yet a multi-device/cloud sync product and has not been certified for statutory e-invoicing.
