# Schiaccia-Noce: versione installabile

## Cosa c'è nel pacchetto
- `index.html`: il gioco
- `manifest.webmanifest`, `sw.js`, `icons/`: rendono il gioco installabile e giocabile offline
- `patrick-hand.woff2`: il font, incluso per funzionare senza rete

## Via 1: app dal browser (PWA), la più rapida
Serve un indirizzo **https**: il gioco non si installa aprendo il file dal telefono.
1. Carica tutta la cartella su un hosting gratuito. Il più semplice è Netlify Drop (app.netlify.com/drop): trascini la cartella e ottieni un indirizzo https. In alternativa GitHub Pages o Cloudflare Pages.
2. Apri l'indirizzo con Chrome su Android.
3. Menu ⋮ → **Installa app** (o **Aggiungi a schermata Home**).
4. L'icona avvia il gioco a schermo intero, in orizzontale, anche offline dopo la prima apertura.

Quando aggiorni il gioco, cambia il numero in `V='schiaccia-noce-v1'` dentro `sw.js`, altrimenti i telefoni restano con la vecchia versione.

## Via 2: file APK con Capacitor
Servono Node.js 24 o superiore e Android Studio.
```bash
mkdir schiaccia-app && cd schiaccia-app
npm init -y
npm install @capacitor/core @capacitor/android
npm install -D @capacitor/cli
npx cap init "Schiaccia-Noce" com.tuonome.schiaccianoce --web-dir www
mkdir www
# copia in www: index.html, manifest.webmanifest, patrick-hand.woff2, icons/ (sw.js non serve)
npx cap add android
npx cap sync
npx cap open android
```
In Android Studio:
1. Apri `android/app/src/main/AndroidManifest.xml` e nel tag `<activity ...>` aggiungi `android:screenOrientation="sensorLandscape"`.
2. Collega il telefono (debug USB attivo) e premi Run: il gioco si installa.
3. Per un APK da condividere: Build → Generate Signed App Bundle / APK.
4. Sostituisci le icone predefinite: tasto destro su `app` → New → Image Asset.

Per il Play Store serve un account sviluppatore Google Play e il formato AAB. Gli account personali nuovi richiedono un test chiuso con almeno 12 tester per 14 giorni prima della pubblicazione.

## Aggiornare il gioco su GitHub
1. Nel repository, apri la cartella e usa *Add file → Upload files*: carica tutti i file di questo pacchetto sostituendo quelli esistenti (anche `sw.js`).
2. Attendi un minuto che GitHub Pages pubblichi la nuova versione.
3. Sul telefono apri il gioco e chiudilo completamente due volte: la nuova versione si scarica da sola. Se vedi ancora quella vecchia, cancella i dati del sito dalle impostazioni di Chrome o reinstalla l'app.
