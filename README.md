# app-support

Pagine statiche di assistenza, privacy e termini delle app. Ogni app ha una cartella e un progetto Netlify indipendenti.

## PetitWeek

I sorgenti in [petitweek/public](petitweek/public/) provengono da `petit-diet`, commit `c32e6c0`, percorso `documents/netlify/`. La cronologia precedente resta in quel repository.

Per l’anteprima dalla radice del repository esegui `python3 -m http.server 8000 --bind 127.0.0.1 --directory petitweek/public`. Apri [assistenza](http://127.0.0.1:8000/), [privacy](http://127.0.0.1:8000/privacy/) e [termini](http://127.0.0.1:8000/terms/). I collegamenti e il CSS usano percorsi dalla radice del sito.

## Configurazione Netlify

Per collegare il progetto esistente [petitweek](https://petitweek.netlify.app/) a GitHub, seleziona il repository `majindageta/app-support`, il branch di produzione `main` e la **Base directory** `petitweek`. Lascia vuoti il comando di build e la Package directory. Il [file di configurazione](petitweek/netlify.toml) indica `public` come directory da pubblicare, relativa alla base.

Il collegamento a GitHub si configura separatamente. Per un deploy manuale usa soltanto `petitweek/public/`. Dopo il deploy verifica le tre pagine pubbliche, il CSS e i collegamenti alle sezioni inglesi.

## Shoe Tracker per iPhone e Android

Per Android, la [pagina privacy e assistenza](shoestracker/public/android/privacy/index.html) usa `/android/privacy/#titolo-it` e `/android/privacy/#titolo-en` per la privacy, `/android/privacy/#support-it` e `/android/privacy/#support-en` per l’assistenza. Dopo il deploy verifica il dominio HTTPS e usa gli URL pubblici in Google Play Console e nell’app.

Per iPhone il sito contiene le pagine di [assistenza](shoestracker/public/index.html) e [privacy](shoestracker/public/privacy/index.html) in italiano e inglese. La pagina di assistenza collega la licenza standard dell’App Store.

Per l’anteprima esegui `python3 -m http.server 8000 --bind 127.0.0.1 --directory shoestracker/public` dalla radice del repository. Apri [assistenza](http://127.0.0.1:8000/#titolo-it) e [privacy](http://127.0.0.1:8000/privacy/#titolo-it). L’ancora `#titolo-en` porta alla sezione inglese di entrambe le pagine.

Crea un progetto Netlify dedicato a Shoe Tracker. Per un deploy manuale carica `shoestracker/public/`. Se colleghi GitHub, scegli `majindageta/app-support` e il branch di produzione `main`, imposta **Base directory** a `shoestracker` e lascia vuoti il comando di build e la Package directory. Il [file di configurazione](shoestracker/netlify.toml) imposta la directory pubblicata su `public`, quindi viene servita `shoestracker/public/`. [Configurazione dei monorepo su Netlify](https://docs.netlify.com/build/configure-builds/monorepos/)

Dopo il deploy, verifica le pagine e il CSS sul dominio assegnato da Netlify. In App Store Connect usa `/#titolo-it` per **Support URL** e `/privacy/#titolo-it` per **Privacy Policy URL**, preceduti dal dominio HTTPS del sito. Per la versione inglese usa `#titolo-en`. [Campi App Store Connect](https://developer.apple.com/app-store/review/)
