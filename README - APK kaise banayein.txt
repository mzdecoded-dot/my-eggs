EGG LEDGER - ANDROID APP
by Muhammad Mudassar
==================================================

Is zip mein Egg Ledger ka poora Android project hai: app, logo, aur
ek tayyar "build" file jo GitHub par MUFT mein APK bana deti hai.
(APK seedha yahan nahi ban sakti thi, kyunke iske liye Android build
tools chahiye.)

--------------------------------------------------
TAREEQA 1: GitHub se APK banwayein (computer ya phone browser)
--------------------------------------------------
1. github.com kholein aur muft account banayein (Sign up).
2. Upar "+" > "New repository". Naam: EggLedger. "Private" chun sakte
   hain. "Create repository" dabayein.
3. "uploading an existing file" par click karein.
4. Is zip ko extract karein aur ANDAR ki saari files/folders (app,
   gradle, build.gradle, settings.gradle, gradlew, waghera) wahan
   drag karke chhod dein. Phir "Commit changes" dabayein.
5. ZAROORI: ".github" folder chhupa hua (hidden) hota hai, aksar upload
   nahi hota. Is liye:
   - "Add file" > "Create new file"
   - Naam ki jagah bilkul yeh likhein:  .github/workflows/build-apk.yml
   - Neeche wale box mein is zip ki file
     ".github/workflows/build-apk.yml" ka poora text paste karein
     (yahi text is README ke aakhir mein bhi diya hai).
   - "Commit changes" dabayein.
6. Upar "Actions" tab kholein. "Build Egg Ledger APK" chal raha hoga
   (peela dot). 4-6 minute mein hara tick aa jayega.
7. Us run par click karein. Neeche "Artifacts" mein "EggLedger-APK"
   dabayein. Ek zip download hogi, uske andar EggLedger.apk hai.
8. Phone par EggLedger.apk kholein. Agar poochhe to
   "Install unknown apps" ki ijazat dein. Install. Ho gaya!

Agar build fail ho (laal X): Actions mein run kholein, "Re-run jobs"
dabayein. Phir bhi masla ho to us error ka screenshot Claude ko bhej dein.

--------------------------------------------------
TAREEQA 2: Android Studio (computer par)
--------------------------------------------------
Android Studio install karein > Open > yeh folder chunein >
Build > Build App Bundle(s) / APK(s) > Build APK(s).
APK yahan milegi: app/build/outputs/apk/

--------------------------------------------------
DATA HAMESHA KE LIYE
--------------------------------------------------
- Aap jo bhi likhenge (depositors, eggs, referrals, withdrawals) woh
  phone ke andar app mein save rehta hai. Internet ki zaroorat nahi.
  App band karein, phone restart karein, data wahin rahega.
- Data sirf do soorat mein mitega: app UNINSTALL karne par, ya
  Settings > Apps > Egg Ledger > "Clear data" dabane par. Yeh na karein.
- Naya version: is project mein ek pakki signing key (app/eggledger.keystore)
  hai. Is liye nayi APK purani app ke OOPAR install hogi aur data
  safe rahega. Is key file ko kabhi delete na karein.
- Hifazat ke liye: app mein Themes tab > Backup > "Download backup"
  dabayein. File phone ke Downloads/EggLedger folder mein save hogi.
  Usay WhatsApp ya Google Drive par apne paas rakh lein. Phone kho jaye
  to nayi app mein "Restore from backup" se sab wapas aa jayega.

--------------------------------------------------
LOGO
--------------------------------------------------
logo-512.png = app ka logo (sunehra anda, hisaab ki lines ke saath).
Phone par app isi logo ke saath "Egg Ledger" naam se nazar aayegi.

--------------------------------------------------
.github/workflows/build-apk.yml KA TEXT (step 5 ke liye)
--------------------------------------------------
name: Build Egg Ledger APK
on:
  push:
  workflow_dispatch:
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'
      - uses: android-actions/setup-android@v3
      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.7'
      - name: Build APK
        run: gradle :app:assembleRelease --no-daemon
      - name: Rename APK
        run: cp app/build/outputs/apk/release/app-release.apk EggLedger.apk
      - uses: actions/upload-artifact@v4
        with:
          name: EggLedger-APK
          path: EggLedger.apk
