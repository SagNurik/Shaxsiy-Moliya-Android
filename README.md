# Shaxsiy moliya — Oflayn Android APK loyihasi

## Tayyor `.apk` faylini qanday olish mumkin?

### 1-usul: GitHub orqali (kompyuterga Android SDK o'rnatmasdan)
1. GitHub'da yangi bo'sh repozitoriy oching.
2. Ushbu `Shaxsiy_Moliya_Android` papkasidagi barcha fayllarni (shu jumladan `.github/workflows/build-apk.yml` ni) GitHub'ga yuklang (`git push`).
3. GitHub'da **Actions → Build Android APK** bo'limiga kiring — taxminan 2 daqiqada tayyorlanadi va **Artifacts → `ShaxsiyMoliya-APK`** ichidan `app-debug.apk` faylini yuklab olib telefoningizga o'rnatasiz.

### 2-usul: Lokal kompyuterda (JDK 17 + Android Command-Line Tools + Gradle o'rnatilgan bo'lsa)
```powershell
gradle assembleDebug
```
Tayyor APK manzili: `app/build/outputs/apk/debug/app-debug.apk`

## Ilovani hoziroq sinab ko'rish
`app/src/main/assets/www/index.html` faylini brauzerda (Edge/Chrome) ochsangiz, barcha bo'limlar darhol ishlaydi.
