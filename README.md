# Progettazione e sviluppo web per i report di sostenibilità: il caso Eni

**Project Work — Informatica per le Aziende Digitali (L-31)**  
Università Telematica Pegaso · Corrado Paolo Ballatore · Matricola 0312300773

🌐 **[Visualizza il sito live](https://paolo1022.github.io/pw-sostenibilita/)**

---

## Descrizione

Sito web statico sviluppato come project work universitario, dedicato alla comunicazione del report di sostenibilità **"Eni for 2024 – Just Transition"** di Eni S.p.A.

Il progetto nasce dall'esigenza di rendere accessibile e visivamente efficace un documento complesso di oltre 130 pagine, traducendo i principali KPI e contenuti del report in un'interfaccia digitale chiara e navigabile. È realizzato interamente con **HTML5 semantico e CSS3 puro**, senza l'utilizzo di framework o librerie esterne, in coerenza con i principi di sostenibilità digitale che costituiscono uno dei temi portanti dell'elaborato.

---

## Struttura del progetto

```
pw-sostenibilita/
├── index.html          # Homepage con hero, valori aziendali e presentazione istituzionale
├── chi-siamo.html      # Pagina istituzionale con storia e missione di Eni
├── report.html         # Pagina principale: KPI, dashboard grafici, pilastri tecnologici
├── css/
│   └── style.css       # Foglio di stile unico con design system e variabili CSS
└── public/
    ├── logoEni.svg             # Logo Eni (header)
    ├── logoEniFooter.svg       # Logo Eni (footer)
    ├── favicon.png             # Favicon
    ├── graficolinee.png        # Grafico andamento emissioni 2018-2024
    ├── graficotorta.png        # Grafico mix energetico
    ├── graficobarre.png        # Grafico investimenti per settore
    └── Eni_for_2024.pdf        # Report completo scaricabile
```

---

## Pagine

### `index.html` — Homepage
Punto di accesso al sito. Include un hero a schermo intero con effetto parallasse e animazioni CSS di entrata, una sezione con le tre card dei valori aziendali (Sostenibilità, Innovazione, Comunità) e un teaser istituzionale con link alla pagina Chi siamo.

### `chi-siamo.html` — Chi siamo
Pagina istituzionale che racconta la storia, la presenza globale e la missione di Eni. Layout a due colonne con testo e immagine. Contestualizza l'azienda prima dell'analisi del report.

### `report.html` — Report 2024
Cuore del progetto. Strutturata in cinque sezioni progressive:
1. Introduzione alla strategia di decarbonizzazione
2. Griglia KPI con i quattro indicatori principali del report
3. Dashboard con tre grafici statici (emissioni, mix energetico, investimenti)
4. Approfondimento sui pilastri tecnologici (Enilive, CCS, fusione nucleare, HPC6)
5. Call to action per il download del PDF integrale

---

## Tecnologie utilizzate

| Tecnologia | Utilizzo |
|---|---|
| **HTML5 semantico** | Struttura delle pagine (`header`, `nav`, `main`, `section`, `footer`) |
| **CSS3 puro** | Layout (Grid, Flexbox), animazioni (`@keyframes`), responsive design (media query) |
| **Variabili CSS** | Design system centralizzato nel blocco `:root` (colori, ombre, transizioni) |
| **Google Fonts** | Font Montserrat caricato con `display=swap` |
| **SVG** | Loghi con fallback dinamico via attributo `onerror` |
| **GitHub Pages** | Hosting e deploy automatico via GitHub Actions |

---

## KPI presentati nel sito

Dati estratti dal report ufficiale **"Eni for 2024"**:

| Indicatore | Valore |
|---|---|
| Riduzione emissioni nette Scope 1+2 vs 2018 | **-37%** |
| Spesa in Ricerca & Sviluppo | **€178 milioni** (81,4% in decarbonizzazione) |
| Capacità installata da fonti rinnovabili (Plenitude) | **4,1 GW** |
| Investimenti "lower carbon" | **€2,6 miliardi** (>20% del totale) |

---

## Scelte progettuali principali

**Nessun framework esterno** — La scelta di usare solo HTML5 e CSS3 nativi riduce il peso delle pagine, migliora i tempi di First Contentful Paint (FCP) e garantisce piena manutenibilità del codice nel tempo, in linea con i principi di sostenibilità digitale.

**Design system con variabili CSS** — Tutti i valori cromatici, le ombre e le transizioni sono centralizzati nel blocco `:root`, applicando il principio DRY (Don't Repeat Yourself). I colori istituzionali di Eni (`--eni-blue: #003366`, `--eni-yellow: #FFC20E`) sono disponibili come variabili su tutta l'interfaccia.

**Responsive design** — L'interfaccia si adatta a desktop, tablet (breakpoint 992px) e smartphone (breakpoint 768px) tramite media query CSS senza JavaScript.

**Fallback SVG** — I loghi vengono generati dinamicamente via JavaScript inline tramite l'attributo `onerror`, garantendo la visualizzazione corretta anche in assenza dei file originali.

---

## Come visualizzare il progetto in locale

Non sono necessari strumenti di build. È sufficiente aprire i file HTML in un browser oppure avviare un server locale per testare il download del PDF:

```bash
# Con Python
python3 -m http.server 8000

# Con Node.js (npx)
npx serve .
```

Poi aprire `http://localhost:8000` nel browser.

---

## Disclaimer

Loghi, marchi e informazioni relative a Eni S.p.A. sono utilizzati esclusivamente a scopo didattico. Tutti i diritti sono riservati a [Eni S.p.A.](https://www.eni.com). I dati presentati sono estratti dal report ufficiale "Eni for 2024", disponibile sul sito istituzionale di Eni.

---

*Project Work — A.A. 2025/2026*
