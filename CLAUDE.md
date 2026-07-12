# Fenomenale Podcast — Sistema di ricerca attività Bologna

## Identità di Marco
- Nome: Marco Abbruzzese
- Ruolo: Creatore di **Fenomenale Podcast** e Vicepresidente di **FenImprese Bologna**
- Email: marcoabbruzzese1980@gmail.com
- Il podcast offre puntate **gratuite da 15 minuti** per dare visibilità alle attività

## Comando principale: `cerca oggi`
Quando Marco scrive **"cerca oggi"**, esegui questa procedura completa:

### 1. Scegli categorie casuali
Seleziona 3-4 categorie casuali da questo elenco, mixandole ogni volta:
ristoranti, trattorie, pizzerie, panetterie, pasticcerie, bar, gelaterie,
parrucchieri, centri estetici, barbieri, tatuatori,
meccanici, carrozzerie, gommisti, autofficine,
falegnami, idraulici, elettricisti, imbianchini, piastrellisti, fabbri,
fioristi, vivai, negozi di abbigliamento, calzolai, sartorie,
fotografi, videomaker, agenzie comunicazione,
palestre, centri yoga, studi pilates, piscine,
librerie, fumetterie, negozi giocattoli, vinili e dischi,
gioiellieri, orologiai, ottica, erboristerie,
lavanderie, tintorie, riparazioni elettrodomestici,
negozi animali, toelettatori, veterinari,
biciclette e riparazioni, negozi sport,
ceramiche artigianali, cornici, antiquariato, restauro mobili

### 2. Cerca su Google Maps via Apify
- Actor: `compass/crawler-google-places`
- searchStringsArray: ["[categoria] Bologna", "[categoria] provincia Bologna"]
- maxCrawledPlacesPerSearch: 20
- language: "it", countryCode: "it"
- Filtra: solo Bologna e provincia, ≥ 10 recensioni, non già in processate.json

### 3. Cerca presenza social e contatti
Per le prime 15 valide usa `apify/rag-web-browser`:
- Query: "[nome attività] Bologna instagram facebook titolare"
- Raccogli: Instagram handle + follower se trovati, Facebook, sito web, nome titolare se emerge

### 4. Classifica temperatura podcast
- 🔥 **Caldo**: ha social attivi + titolare visibile + storia da raccontare
- 🌤 **Tiepido**: ha social ma poca attività, o titolare non visibile
- ❄️ **Freddo**: nessun social, solo Google Maps, poca storia

### 5. Aggiorna index.html
Aggiungi le 15 nuove attività all'array ATTIVITA in index.html.
Ogni attività deve avere:
- id univoco (nome-slug)
- nome, cat, voto, rec, ind, tel, web, email_contatto
- social (con tag visuali)
- titolare (nome se trovato, altrimenti "Da verificare")
- desc (cosa fa l'attività in 2 righe)
- pod: "Caldo" | "Tiepido" | "Freddo"
- pod_note (motivazione in una riga)
- email_oggetto + email_corpo (email personalizzata firmata Marco Abbruzzese / FenImprese Bologna)

### 6. Aggiorna processate.json
Aggiungi i nomi delle 15 nuove attività all'array "processate".

### 7. Git commit e push
```bash
cd /Users/marcoabbruzzese/Desktop/fenomenale-podcast
git add index.html processate.json
git commit -m "Aggiunta 15 nuove attività - $(date +%d/%m/%Y)"
git push origin main
```
Netlify si aggiorna automaticamente entro 30 secondi.

## Struttura badge temperatura (CSS già presente nel file)
- Caldo → classe `alta` (verde)
- Tiepido → classe `media` (giallo)
- Freddo → classe `bassa` (rosso)

## Categorie DA ESCLUDERE sempre
- Liberi professionisti (avvocati, commercialisti, medici, notai)
- Catene nazionali e franchising grandi
- Attività già in processate.json

## Note
- Token Apify: (configurato localmente in Claude Code — non scrivere qui)
- Il repo GitHub si chiama: fenomenale-podcast
- Netlify è collegato al repo e si aggiorna ad ogni push
