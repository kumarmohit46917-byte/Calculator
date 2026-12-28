# ExactCalc — Windows App (GitHub Actions) + PWA

Ye repository seedha **GitHub Actions** me aapka real **Windows `.exe` App** (bina kisi software install kiye) build kar degi!

## Windows `.exe` Kaise Banayein (GitHub Actions se)
1. Is zip ko unzip karein aur **saari files aur folders** (including `.github/workflows/build-windows.yml`) apne GitHub repo me upload karein.
   - Note: GitHub web upload me `.github` folder direct drag karne par kabhi-kabhi hidden reh jata hai — agar aisa ho to GitHub par **Add file → Create new file** click karke filename me `.github/workflows/build-windows.yml` type karein aur uska content paste karke commit karein.
2. GitHub repo ke **Actions** tab me jayein.
3. **"Build Windows App (.exe)"** par click karein (ya **Run workflow** dabayein).
4. 2–4 minute me build complete hoga — neeche **Artifacts** section se **`ExactCalc-Windows-EXE`** download karein.
5. Zip khol kar **`ExactCalc-Portable.exe`** (direct run) ya **`ExactCalc-Setup.exe`** (desktop shortcut ke saath install) use karein!

## Bonus: Android APK / PWA (PWABuilder)
Isme `manifest.json`, `sw.js`, aur updated **`∞` icons** bhi hain, to aap **Settings → Pages** on karke PWABuilder se Android APK bhi bana sakte hain.
