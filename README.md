# SIAC Fuel Management - Android App

Yeh app seedha live server `https://siacwastemanagement.com/fuel/` ko kholti hai
(UI/UX bilkul wohi, login/data wohi server). Camera, GPS aur photo upload support hai.

## GitHub se APK banane ke steps
1. github.com par new repository banayein (e.g. `siac-fuel-app`).
2. Is zip ko extract karein, phir sari files/folders (including `.github` folder) repository mein upload karein.
3. Repository ke **Actions** tab mein jayen -> "Build Android APK" khud chalega
   (ya "Run workflow" dabayein). 3-6 minute lagte hain.
4. Green tick aane par us run par click karein -> neeche **Artifacts** mein `SIAC-Fuel-APK` download karein.
5. Zip khol kar `app-debug.apk` phone mein install karein.
