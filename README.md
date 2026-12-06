# 🎄 Giochini Natalizi

Quattro mini-giochi HTML5 a tema Natale che si giocano **con le mani davanti alla webcam**, senza tastiera, mouse o installazioni di alcun tipo. Ogni gioco è un singolo file HTML: lo apri nel browser, dai il permesso alla webcam e si gioca.

I controlli sono gestiti dal riconoscimento delle mani di [MediaPipe Hand Landmarker](https://ai.google.dev/edge/mediapipe/solutions/vision/hand_landmarker), eseguito direttamente nel browser (niente immagini inviate online: tutto rimane sul tuo computer).

---

## 🎮 I giochi

### 🎅 Acchiappa i Regali

Guida la slitta di Babbo Natale per acchiappare regali, caramelle, stelle, orsetti, biscotti e campanelle che cadono dal cielo. Attenzione al carbone 🪨: costa una vita!

- **Come si gioca:** muovi il palmo davanti alla webcam per spostare la slitta sullo schermo.
- **Obiettivo:** raccogli più regali possibile, evitando il carbone.
- **Punteggio e vite:** 3 vite (❤️), la velocità di caduta aumenta con il punteggio. Game over a zero vite; fai un *pinch* 🤏 (pollice + indice) per ricominciare.
- **File:** `acchiapparegali.html`

### ❄️ Battaglia a Palle di Neve

Una vera battaglia a palle di neve nel salotto: compatta la neve col pugno, poi scatta il braccio e apri la mano per lanciare!

- **Come si gioca:** chiudi la mano a **pugno** ✊ per compattare la palla di neve (più tieni, più è carica), poi fai uno **scatto** verso il bersaglio e **apri la mano** 🖐️ per lanciarla.
- **Bersagli:** pupazzi ⚽ ⛄ (5 punti), elfi 🧝 (10 punti), renne 🦌 (20 punti). Non colpire Babbo Natale 🎅: -15 punti!
- **Punteggio:** round da 60 secondi, con combo 🔥, statistiche di precisione 🎯 e record personale salvato nel browser.
- **File:** `battagliapalladineve.html`

### 🛷 La Notte delle Consegne

Pilota la slitta di Babbo Natale nella notte di Natale: sorvola il paese, consegna il regalo giusto su ogni camino e raccogli gli elfi in coda.

- **Come si gioca:** tieni le **mani aperte** come se impugnassi un volante — **inclinale** per salire e scendere, **allargale** per accelerare. **Chiudi il pugno** ✊ per sganciare il regalo sul camino (regalo giusto = punti, sbagliato = nulla di buono).
- **Extra:** raccogli gli elfi 🧝 sui tetti (più ne hai, più punti fai — ma se urti un ostacolo ne perdi uno) e le carote 🥕 per caricare il turbo, poi **scrolla le mani verso il basso** per frustare le renne!
- **Fallback tastiera:** frecce per muoversi, Spazio per sganciare, Shift per il turbo.
- **Punteggio:** partita da 90 secondi, con consegne, bonus elfi e record personale.
- **File:** `lanottedelleconsegne.html`

### 🍪 Taglia i Biscotti 2.0

Fruit Ninja… ma di biscotti natalizi! Le dita indici diventano lame da pasticcere.

- **Come si gioca:** usa **una o due mani** — ogni dito indice ☝️✌️ è una lama. Fai scivolare il dito sui biscotti che volano per tagliarli a fette.
- **Modalità:**
  - **Classica** — 60 secondi, 3 vite: evita gli ornamenti di vetro ⚠️!
  - **Zen** — 90 secondi, niente ornamenti, niente vite: solo relax 🧘
- **Power-up:** il biscotto di ghiaccio ❄️ rallenta il tempo, il pacco regalo 🎁 scatena la frenesia (pioggia di biscotti!).
- **Punteggio:** combo 🔥 per tagli consecutivi, statistiche di fine partita e record salvati nel browser per ogni modalità.
- **File:** `tagliabiscotti.html`

---

## 🕹️ Come giocare

1. Scarica il file `.html` del gioco che preferisci.
2. Aprilo con un doppio clic in un browser moderno (Chrome, Edge o Firefox).
3. Consenti l'accesso alla webcam quando richiesto e premi **▶ Avvia la webcam**.
4. Gioca con le mani davanti alla camera — in ogni gioco è visibile una miniatura con i punti della mano tracciati, per verificare che il rilevamento funzioni.

> 💡 Se il browser blocca la webcam aprendo il file direttamente, puoi servire la cartella con un server statico locale, ad esempio:
>
> ```bash
> # con Python
> python -m http.server 8000
> # oppure con Node.js
> npx serve .
> ```
>
> poi apri `http://localhost:8000/<nome-del-gioco>.html`.

**Nota:** al primo avvio i giochi scaricano da internet il modello di riconoscimento delle mani (MediaPipe), quindi serve una connessione attiva. Le immagini della webcam restano sul dispositivo: nessun dato viene caricato online.

---

## 📁 Struttura del repository

```
.
├── acchiapparegali.html        # 🎅 Acchiappa i Regali — raccogli i regali con la slitta
├── battagliapalladineve.html   # ❄️ Battaglia a Palle di Neve — lancia palle di neve a mano aperta
├── lanottedelleconsegne.html   # 🛷 La Notte delle Consegne — pilota la slitta e consegna i regali
├── tagliabiscotti.html         # 🍪 Taglia i Biscotti 2.0 — fruit ninja di biscotti natalizi
└── README.md
```

---

## 🛠️ Tecnologie

- **HTML5 + CSS3** — layout responsive 16:9, nessun framework CSS
- **JavaScript vanilla (ES Modules)** — nessuna dipendenza da installare, nessun build step
- **Canvas 2D API** — rendering del gioco, sprite disegnati via codice, effetti particellari
- **MediaPipe Tasks Vision (Hand Landmarker)** — tracciamento delle mani via webcam, eseguito interamente nel browser
- **Web Audio API** — effetti sonori generati via codice
- **WebGL (delegato GPU)** per l'inferenza del modello, quando disponibile

---

## 📄 Licenza

Distribuito sotto licenza [MIT](LICENSE).

```
MIT License

Copyright (c) 2026

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---

## 🤝 Contribuire

Idee per un nuovo giochino, un bug incontrato con la tua webcam, un suggerimento sui controlli? Le pull request e le issue sono benvenute: ogni gioco è autonomo in un singolo file HTML, quindi è facile leggerlo, modificarlo e sperimentare.

Buon Natale e buon divertimento! 🎁🎅❄️
