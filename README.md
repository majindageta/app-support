# app-support

Pagine statiche di assistenza, privacy e termini delle app. Ogni app ha una cartella e un progetto Netlify indipendenti.

## PetitWeek

I sorgenti in [petitweek/public](petitweek/public/) provengono da `petit-diet`, commit `c32e6c0`, percorso `documents/netlify/`. La cronologia precedente resta in quel repository.

Per l’anteprima dalla radice del repository esegui `python3 -m http.server 8000 --bind 127.0.0.1 --directory petitweek/public`. Apri [assistenza](http://127.0.0.1:8000/), [privacy](http://127.0.0.1:8000/privacy/) e [termini](http://127.0.0.1:8000/terms/). I collegamenti e il CSS usano percorsi dalla radice del sito.

## Configurazione Netlify

Per collegare il progetto esistente [petitweek](https://petitweek.netlify.app/) a GitHub, seleziona il repository `majindageta/app-support`, il branch di produzione `main` e la **Base directory** `petitweek`. Lascia vuoti il comando di build e la Package directory. Il [file di configurazione](petitweek/netlify.toml) indica `public` come directory da pubblicare, relativa alla base.

Il collegamento a GitHub si configura separatamente. Per un deploy manuale usa soltanto `petitweek/public/`. Dopo il deploy verifica le tre pagine pubbliche, il CSS e i collegamenti alle sezioni inglesi.
