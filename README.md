# Coltura – Studio di Emilia

App di studio gamificata (stile Duolingo), pensata per iPad. Le materie sono divise in due percorsi:

- **🩺 Medicina**: Malattie infettive (20 capitoli), Dermatologia (13), Radioterapia (11), Diagnostica per immagini (8), Ematologia (16), Oncologia medica (15).
- **🌾 Agraria**: Imprenditore agricolo professionale (14).

Nella scelta delle materie (primo accesso e ⚙︎) le materie sono raggruppate per percorso, con «Scegli tutto» per ciascuno.

## Cosa contiene
- **Studia**: schede per argomento con “Trucco per ricordare” e interruttore *Copri i dettagli*.
- **Flashcard**, **Quiz** a risposta multipla, **Esercizi** (completa la frase, abbinamenti), **Domande aperte** con parole chiave e risposta modello, **Recap** di fine capitolo.
- **Tracking degli errori**: ogni errore finisce in *Da rivedere* finché non viene recuperato.
- **Piano verso l’esame**: si inserisce la data e l’app distribuisce i capitoli nei giorni disponibili, con ripasso finale.
- **Gamification**: XP, 8 livelli, serie di giorni 🔥, forzieri, scudi, traguardi e badge.
- **🎓 Interrogazione col professore**: un professore vocale (agente ElevenLabs) interroga su una materia, più materie, alcuni capitoli o tutto il programma. Si sceglie quante domande e se correggere subito o alla fine; se non sai una risposta ti dà un indizio e poi la risposta corretta. Alla fine fa il resoconto e dà un voto in trentesimi, salvato nello storico.

## Dove finiscono i progressi
Solo nel browser del dispositivo (`localStorage`), nessun server. Da ⚙︎ → *Backup dei progressi* si può copiare un codice o scaricare un file e reimportarlo su un altro dispositivo.

Su iPad: apri il sito in Safari → Condividi → **Aggiungi alla schermata Home**.

## File
| File | Contenuto |
|---|---|
| `index.html` | Pagina e stile |
| `contenuti-infettive.js` | Capitoli di Malattie infettive |
| `contenuti-dermatologia.js` | Capitoli di Dermatologia |
| `contenuti-ematologia.js` | Ematologia: 16 capitoli dagli appunti di Giulia Barone |
| `contenuti-oncologia.js` | Oncologia medica: 15 capitoli dagli appunti di Riccardo Signorelli (prof. Vigneri) |
| `contenuti-agraria.js` | Agraria: 14 capitoli per diventare Imprenditore Agricolo Professionale (IAP), dal materiale Eurotrainer aggiornato a novembre 2026 |
| `app.js` | Logica dell’app |
| `elevenlabs-client.js` | SDK ElevenLabs (incluso nel repo, nessun CDN) |

Per correggere o aggiungere domande basta modificare i file `contenuti-*.js`. Ogni materia ha un campo `stream` (`"med"` di default, `"agr"` per Agraria) che decide in quale percorso compare. Vercel ripubblica da solo a ogni modifica e i progressi restano intatti.

Sito statico: nessuna build necessaria.

L’interrogazione richiede connessione internet e il permesso del microfono; consuma crediti ElevenLabs dell’account che possiede l’agente.
