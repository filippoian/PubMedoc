# Pub Médoc

Sito del Pub Médoc, birreria, pinseria e paninoteca: menu in italiano e inglese e richiesta di prenotazione su WhatsApp.

**Online:** [pubmedocmenu.com](https://pubmedocmenu.com)

## Cosa contiene

- Menu diviso per categorie, con prezzi e descrizioni in due lingue
- Modulo di prenotazione che prepara il messaggio per WhatsApp
- Versione inglese su `/en`, informativa privacy su `/privacy` e `/en/privacy`
- Installabile sul telefono, con sitemap e dati per i motori di ricerca

## Avvio in locale

Serve Node.js 20.19 o successivo.

```sh
npm install
npm run dev        # http://localhost:5173
npm run build      # versione di produzione in dist/
npm run lint
```

## Modificare i contenuti

| Cosa | Dove |
|---|---|
| Piatti, birre, prezzi | `src/data/menu.js` (`description` in italiano, `descriptionEn` in inglese) |
| Testi e nomi delle categorie | `src/data/translations.js` |
| Titoli e descrizioni per i motori di ricerca | `src/components/SeoHead.jsx` |
| Pagine indicizzate | `public/sitemap.xml` |

## Pubblicazione

Vercel pubblica il sito a ogni push su `main`. Indirizzi e intestazioni di sicurezza sono in `vercel.json`.

## Tecnologie

React 19, Vite, Tailwind CSS 4, Framer Motion, GSAP e React Router.
