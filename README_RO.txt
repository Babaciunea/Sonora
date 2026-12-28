SONORA 2.0 — proiect Android (Capacitor)

Acest proiect împachetează interfața Sonora existentă într-o aplicație Android.
Designul și funcțiile web au fost păstrate; nu include versuri.

VARIANTA RECOMANDATĂ: GENERARE APK PRIN GITHUB ACTIONS
1. Încarcă TOT conținutul acestui folder într-un repository GitHub nou.
2. Verifică să existe folderul .github/workflows/build-apk.yml.
3. Deschide fila Actions din repository.
4. Alege workflow-ul „Build Sonora APK” și apasă „Run workflow”.
5. Când execuția se termină cu succes, intră în execuția respectivă.
6. Descarcă artifact-ul „Sonora-debug-APK” și extrage app-debug.apk.
7. Transferă APK-ul pe telefon și instalează-l.

VARIANTA CU ANDROID STUDIO PE PC
Cerințe: Node.js 22, JDK 21 și Android Studio cu Android SDK.
În terminal, în folderul proiectului, rulează:
  npm install
  npx cap add android
  npx cap sync android
  npx cap open android
Apoi în Android Studio: Build > Build Bundle(s) / APK(s) > Build APK(s).
APK-ul debug va fi în android/app/build/outputs/apk/debug/app-debug.apk.

PENTRU ACTUALIZĂRI
Înlocuiește fișierele din www, apoi rulează npx cap sync android înainte de rebuild.

NOTĂ IMPORTANTĂ DESPRE OFFLINE ȘI FIȘIERE AUDIO
Fișierele aplicației sunt incluse local în APK. Totuși, accesul la muzica aleasă
prin selectorul de fișiere, persistența bibliotecii și redarea în fundal trebuie
testate pe telefonul real. Această primă împachetare nu adaugă încă integrare
nativă Android pentru acces extins la fișiere sau controale media de sistem.
