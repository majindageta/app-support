# Istruzioni per app-support

Leggi il README e controlla branch, stato e diff prima di modificare i file. Scrivi in italiano e preserva il lavoro preesistente.

- Ogni cartella di app contiene il proprio `netlify.toml` e una directory `public/` autonoma. Inserisci in `public/` soltanto file destinati alla pubblicazione. Tieni fuori bozze, segreti e documentazione interna.
- Mantieni HTML e CSS statici, accessibili e leggibili su schermi piccoli. Conserva percorsi e ancore usati dalle app e dagli store. Per PetitWeek mantieni allineate le sezioni italiane e inglesi.
- Verifica le dichiarazioni su dati, servizi e abbonamenti rispetto alla versione dell’app interessata. Segnala le informazioni mancanti. Non introdurre tracciamento o servizi esterni senza richiesta.
- Servi la singola cartella `public/` come radice. Controlla pagine, risorse, collegamenti e ancore in entrambe le lingue. Se cambia la configurazione verifica anche la directory pubblicata.
- Controlla il diff e lo staging. Usa Conventional Commits in italiano e includi solo i file pertinenti. Push, deploy e modifiche ai servizi remoti richiedono una richiesta esplicita.
