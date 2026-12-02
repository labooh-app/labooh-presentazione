# Labooh 👻

**L'app che uso per organizzare le affissioni pubblicitarie.**
Progetto personale: l'ho ideata e costruita io, con l'aiuto di un'intelligenza artificiale (Claude).

👉 **Presentazione:** [labooh-app.github.io/labooh-presentazione](https://labooh-app.github.io/labooh-presentazione/)

L'app è ad accesso riservato: il codice e i dati di lavoro non sono pubblici.
Vuoi usarla quando apre? Lascia la tua richiesta su [labooh-app.onrender.com](https://labooh-app.onrender.com/) (può metterci un minuto ad aprirsi).

> 🚧 **Cantiere aperto.** La uso ogni giorno e ogni settimana migliora qualcosa.

![Labooh](sito/anteprima-link.png)

**Indice:** [🗓️ Squadre](#squadre) · [🚚 Giri di affissione](#giri-di-affissione) · [🌦️ Meteo](#meteo) · [📍 Posizioni](#posizioni) · [🗺️ Mappe intelligenti](#mappe-intelligenti) · [📋 Espletamento](#espletamento) · [🪧 Parchi impianti](#parchi-impianti) · [🧪 Clienti](#clienti) · [✨ Pagina web](#pagina-web) · [👻 GhostKit](#ghostkit) · [Come l'ho fatta](#come-lho-fatta)

## Il problema

Coordino le affissioni in tutta la Sicilia occidentale: più di 60 campagne ogni 14 giorni, sei squadre, agenti e uffici da tenere insieme. Molte ore se ne andavano tra Excel, telefonate e fogli per le squadre. Invisibile ma sempre al lavoro: Labooh fa questo lavoro in pochi minuti.

## Cosa fa

### Squadre
Dal file della campagna ai fogli per ogni squadra, in PDF ed Excel. Il promemoria è una bacheca con una colonna per squadra, una quattordicina alla volta (aperta, chiusa e archiviata, con il prospetto in Excel), e le mail per le squadre sono pronte per Outlook.

![Squadre](sito/pianificazione.webp)

### Giri di affissione
Organizzo e pianifico i giri di affissione, per ottimizzare l'espletamento e garantire puntualità su tutti i comuni. Scelgo in che giorno andare in ogni comune, le campagne si dividono da sole e posso ritoccarle a mano. Escono i tabulati per ogni giro e il riepilogo di poster e manifesti.

![Giri di affissione](sito/giri.webp)

### Meteo
Il meteo dei giri a colpo d'occhio: per ogni comune un semaforo verde, giallo o rosso sulle 24 ore (si lavora la sera e la mattina presto), per pioggia e raffiche di vento. Il bollettino di 3 o 5 giorni si manda alle squadre come cartolina PDF o pagina interattiva con la cartina, e i siti di fiducia sono a un clic.

![Meteo](meteo.webp)

### Posizioni
Elenco degli impianti con la mappa, in PDF. Trova da sola i punti sbagliati: in mare, fuori dal comune o doppi.

![Posizioni](sito/note-posizioni.webp)

### Mappe intelligenti
Parto dagli spazi liberi e dai luoghi che contano per il cliente: collezioni di punti di interesse (supermercati, farmacie, scuole), raggi e isocrone a piedi o in auto, e una mappa interattiva da mandare.

![Mappe intelligenti](sito/mappa-intelligente.webp)

### Espletamento
Dal file dei tabulati l'elenco degli ordini da seguire, con gli stati a colori: Da iniziare, Incompleto, Inviato incompleto, Inviato. Filtri per agente e soggetto; si condivide con i colleghi: possono solo vedere o anche modificare.

![Espletamento](sito/espletamento.webp)

### Parchi impianti
Il parco sempre aggiornato: chi è libero e chi è occupato, con codice, ubicazione, note e una foto per impianto. I parchi si salvano e si aggiornano; gli spazi liberi vanno al Lab e diventano brochure e mappa per il cliente.

![Parchi impianti](sito/parchi.webp)

### Clienti
Il testo del progetto scritto con l'AI, da rileggere, e la brochure, in sei passi: da stampare (A4, A3, pieghevole) o in PDF da mandare per mail, con mappa interattiva ed Excel.

![Clienti](sito/progetto.webp)

### Pagina web
Al cliente arriva un link a una pagina animata: gli impianti si accendono e disegnano la città, le infografiche si muovono, la mappa interattiva ha un bottone per ogni mezzo e l'elenco delle posizioni si sfoglia e si cerca.

![Pagina web animata](sito/pagina-web.gif)

### GhostKit
Il kit con tutti gli strumenti a portata di mano: agenda (calendario, promemoria che si ripetono, conto alla rovescia, rubrica, anche dentro Google Calendar), attività come su una bacheca con etichette e assegnazioni, note e testi pronti, pause e letture ad alta voce. Agenda e attività si condividono con un collega.

![GhostKit](sito/ghostkit.webp)

## Come l'ho fatta

- Ho deciso cosa serviva e come doveva funzionare.
- Non so programmare: il codice l'ho scritto insieme a Claude, un'intelligenza artificiale, un pezzo alla volta.
- Ho provato ogni versione sul lavoro vero e corretto quello che non andava.

| | |
|---|---|
| App | React e TypeScript, per PC e telefono, tema chiaro e scuro |
| Server | Node.js con Express |
| Database | PostgreSQL su Supabase (server nell'Unione europea) |
| AI | modelli Google Gemini |
| Mappe | MapLibre, OpenFreeMap e OpenStreetMap |
| Calendario | file iCal da aggiungere a Google Calendar |
| Meteo | dati MET Norway (Istituto meteorologico norvegese) |
| Documenti | PDF ed Excel creati nel browser |
| Online | Render, con una versione di prova e una vera |
| Automazioni | GitHub Actions (avviate anche da cron-job.org): sveglia del server e copia di sicurezza del database |
| Account | accesso con approvazione, permessi, privacy e termini d'uso (GDPR) |

Tutto gira su servizi gratuiti. Il codice resta privato.

## Cosa arriva

- …qualche idea che bolle in pentola

---

Contatti: **Filippo Gulisano** · labooh.ai@gmail.com

<sub>Gli esempi nelle immagini (campagne, vie, numeri) sono inventati. Aeronautica Militare, 3bmeteo, ilMeteo e Windy sono nomi e marchi dei rispettivi titolari: Labooh mette solo un collegamento ai loro siti e non è legata a loro. I dati meteo sono di MET Norway.</sub>
