# Accademia Piloti: pubblicarla come web app (PWA)

Questa cartella è un sito statico completo. Non serve nessun build e non c'è niente da installare.

```
index.html               l'app
manifest.webmanifest     nome, icone e colori per l'installazione
sw.js                    service worker: uso offline
icons/                   icone per Android, iPhone e browser
```

## Mettere l'app online con GitHub Pages (gratis)

1. Crea un account su https://github.com se non ne hai uno.
2. Clicca **New repository**. Dagli un nome, per esempio `accademia-piloti`, scegli **Public** e crea il repository.
3. Nella pagina del repository clicca **Add file → Upload files**. Trascina **tutto il contenuto** di questa cartella: index.html, manifest.webmanifest, sw.js e la cartella icons. Poi clicca **Commit changes**.
4. Vai in **Settings → Pages**. In "Build and deployment" scegli **Deploy from a branch**, poi il branch **main** e la cartella **/ (root)**, e clicca **Save**.
5. Dopo uno o due minuti l'app è online all'indirizzo
   `https://TUO-NOME-UTENTE.github.io/accademia-piloti/`

In alternativa puoi usare Netlify (https://app.netlify.com/drop): trascini la cartella nella pagina e ottieni subito un link.

## Installarla sul telefono

- **iPhone/iPad (Safari):** apri il link, tocca Condividi e poi **Aggiungi alla schermata Home**.
- **Android (Chrome):** apri il link e tocca **Installa app** (oppure menu ⋮ → Installa app / Aggiungi a schermata Home).

Dopo la prima apertura con la connessione attiva, l'app funziona anche offline.

## Aggiornare l'app (per esempio dopo un errata del manuale)

1. Modifica `index.html`.
2. In `sw.js` cambia `const VERSION = "v1";` in `"v2"`, poi `"v3"` e così via a ogni aggiornamento.
3. Ricarica i file su GitHub. Gli utenti ricevono la nuova versione alla successiva apertura con la connessione attiva.

I progressi dei giocatori (missioni completate, XP) sono salvati sul loro dispositivo e restano anche dopo gli aggiornamenti.

## Prima di diffonderla

- L'app è un **fan tool non ufficiale**: il disclaimer è già nel piè di pagina. Non aggiungere loghi, artwork o immagini ufficiali.
- Mantienila gratuita e senza pubblicità.
- Verifica se l'editore del gioco ha linee guida per i contenuti dei fan. Se vuoi una diffusione ampia, chiedergli un via libera è la strada più sicura.
