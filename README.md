<img width="535" height="296" alt="image" src="https://github.com/user-attachments/assets/f332a41d-1009-475e-8357-16fc717d47bc" />


# ⚡ VFODeck CW Decoder DSP++ Lab

🌐 **English** | [🇮🇹 Italiano](#-italiano)


A lightweight, single-file, zero-latency **Advanced CW (Morse Code) Decoder** built entirely with vanilla HTML5, CSS3, and the Web Audio API. Engineered as a high-sensitivity, real-time decoding engine for weak signals, QSB fading, and off-frequency QSO responses on **Windows, Mac, Linux, Android, and iOS/iPadOS** with no installation, external models, or libraries required.

---

## ✨ Key Features

### 1. DSP++ Audio Engine (`🧠 DSP++ Enhancer ON/OFF`)
* **4th-Order Cascaded Bandpass Filter (`2x Biquad`, `Q = 5.5`):** Steep out-of-band skirts to reject adjacent QRM while maintaining a wide `±90 Hz` flat passband (`~610–790 Hz` around a `700 Hz` center) so off-pitch callers and respondents are decoded cleanly without constant ZIN/SPOT retuning.
* **RMS Envelope Detector + Schmitt Trigger Hysteresis:** Computes window RMS energy instead of single-sample peaks to reject brief static clicks (QRN) and uses dual engage/release thresholds (visualized by the white and violet markers on the level meter) to prevent deep QSB fading from splitting dashes (`DAH`) into dots (`DIT`).
* **Adaptive Hand-Key / Bug Timing:** Continuously measures both incoming `DIT` and `DAH` durations (`DAH/DIT Ratio` & `Split Threshold` live telemetry) to adapt to irregular manual keying and varying weights.
* **Instant A/B Comparison:** Toggle **🧠 DSP++ Enhancer** ON or OFF on the fly to compare the 4th-order RMS/Hysteresis engine directly against standard 2nd-order linear peak DSP.

### 2. Weak Signal Preamp & Smart RX Controls
* **📶 Weak DX (AMP):** Dedicated one-click weak-signal boost that lowers the minimum Auto-Threshold floor (`noiseFloor + 5`), tightens hysteresis, and scales RMS sensitivity to pull weak DX stations out of band noise without affecting normal strong-signal performance.
* **⚡ Auto-Threshold & 🔄 Auto-WPM (RX):** Asymmetric Peak-Hold dynamic squelch paired with a median-filtered speed tracker (`8–42 WPM`) and anti-click noise rejection.
* **🎯 Pitch-Test & 🔊 Local Sidetone:** Built-in `400–900 Hz` tone scanner for quick centering, plus optional clean local sidetone regeneration in headphones.

### 3. Intelligent QSO Dictionary & Real-Time Color Highlighting (`📖 QSO Dict ON/OFF`)
* **Smart Word & Callsign Separation:** Automatically splits merged QSO phrases, trailing `K` / `DE` / `TU` / `73` after callsigns (e.g., `PA3CWNK` → `PA3CWN K`), `CQDX` → `CQ DX`, and concatenated RST reports (`TUURRST5NN` → `TU UR RST 5NN`).
* **Real-Time Syntax Highlighting (Plain-Text `.txt` Export Preserved):**
  * 🟡 **Gold Yellow:** Amateur radio callsigns (`I1ABC`, `VK2ARZ`, `W1AW/P`).
  * 🟠 **Coral Orange:** RST signal reports (`599`, `5NN`, `579`).
  * 🔵 **Sky Blue:** Q-codes (`QTH`, `QRZ`, `QSL`, `QSB`, `QSY`, etc.) and CW abbreviations/prosigns (`CQ`, `DX`, `TEST`, `DE`, `TU`, `73`, `PSE`, `K`, `NAME`, `OP`, etc.).
  * 🟢 **Phosphor Green:** General text and bracketed prosigns (`<AR>`, `<KN>`, `<BK>`).

### 4. Live RBN Spots & Persistent Settings
* **📡 RBN Integration:** Band selector (`All Bands`, `160m`–`10m`) that opens a side-by-side window on the **Reverse Beacon Network** pre-filtered for CW spots on your chosen band over the last 15 minutes.
* **Auto-Save & Log Export:** Automatically saves RX gain, filter Hz, WPM, threshold, and language (`IT / EN`) in `localStorage`, with one-click `.txt` log export.

---

## 🚀 How to Use (PC, Mac, Tablet & Smartphone)

### 1. Run Locally (Recommended – Works Offline)
1. Download `index.html` (or grab the latest versioned `.html` file from the **Releases** section on the right).
2. Double-click the file to open it directly in your browser (**Chrome, Edge, Safari, Firefox, Brave**) on **Windows, Mac, Linux, or Android**. No installation or internet connection required.

### 2. Try Online (Instant Live Demo)
Launch the decoder directly in your browser without downloading anything:
👉**https://vfodeck.github.io/ADIF-to-Cabrillo-EDI/**

---

## 📄 License
Released under the **MIT License** for the amateur radio community. Free to use, modify, and share. **73!**

---
---

# 🇮🇹 Italiano


Un **Decoder CW (Codice Morse) Avanzato** leggero, a singolo file e a latenza zero, sviluppato interamente in HTML5, CSS3 e Web Audio API. Progettato per offrire elevata sensibilità e pulizia su segnali deboli, evanescenza (QSB) e risponditori leggermente spostati di frequenza su **Windows, Mac, Linux, Android e iOS/iPadOS** senza alcuna installazione, modello esterno o libreria aggiuntiva.

---

## ✨ Caratteristiche Principali

### 1. Motore Audio DSP++ (`🧠 DSP++ Enhancer ON/OFF`)
* **Filtro Passa-Banda a 4° Ordine in Cascata (`2x Biquad`, `Q = 5.5`):** Fianchi ripidi per attenuare il QRM adiacente mantenendo una banda passante piatta di circa `±90 Hz` (`~610–790 Hz` attorno ai `700 Hz`), consentendo di decodificare anche i corrispondenti che rispondono leggermente spostati di nota senza dover continuamente premere ZIN/SPOT.
* **Rilevatore di Inviluppo RMS + Isteresi (Schmitt Trigger Anti-QSB):** Calcola l'energia media RMS al posto del singolo picco per respingere i click statici brevi (QRN) e utilizza una doppia soglia di aggancio/rilascio (indicata dalle sbarrette bianca e violetta sulla barra del segnale) per evitare che il fading QSB spezzi le linee (`DAH`) in punti (`DIT`).
* **Soglia Adattiva per Tasto Verticale / Bug:** Misura in tempo reale la durata media sia dei punti sia delle linee (`DAH/DIT Ratio` e `Split Threshold` nella barra telemetrica) adattandosi a manipolazioni manuali e pesi irregolari.
* **Confronto Istantaneo A/B:** Attiva o disattiva al volo **🧠 DSP++ Enhancer** per confrontare direttamente il motore a 4° ordine con RMS/Isteresi rispetto al DSP lineare standard a 2° ordine.

### 2. Preamplificatore Segnali Deboli & Controlli RX
* **📶 Weak DX (AMP):** Tasto rapido dedicato ai segnali DX molto deboli che abbassa la soglia minima dell'Auto-Threshold (`noiseFloor + 5`), stringe l'isteresi e aumenta la sensibilità RMS per estrarre segnali al limite del rumore senza alterare la resa sui segnali normali.
* **⚡ Auto-Threshold & 🔄 Auto-WPM (RX):** Squelch dinamico asimmetrico (*Peak-Hold*) abbinato a un misuratore di velocità con filtro mediano (`8–42 WPM`) e protezione anti-click.
* **🎯 Pitch-Test & 🔊 Sidetone Locale:** Scanner `400–900 Hz` per centrare rapidamente la nota CW e rigenerazione opzionale di un tono pulito in cuffia.

### 3. Dizionario QSO Intelligente ed Evidenziazione a Colori (`📖 QSO Dict ON/OFF`)
* **Separazione Automatica Parole e Nominativi:** Stacca automaticamente frasi QSO attaccate, comandi finale dopo i nominativi (`PA3CWNK` → `PA3CWN K`), `CQDX` → `CQ DX` e rapporti RST incollati (`TUURRST5NN` → `TU UR RST 5NN`).
* **Evidenziazione a Colori in Tempo Reale (Export `.txt` sempre pulito):**
  * 🟡 **Giallo Oro:** Nominativi radioamatoriali (`I1ABC`, `VK2ARZ`, `W1AW/P`).
  * 🟠 **Arancione Corallo:** Rapporti RST (`599`, `5NN`, `579`).
  * 🔵 **Azzurro Cielo:** Codici Q (`QTH`, `QRZ`, `QSL`, `QSB`, `QSY`, ecc.) e abbreviazioni/comandi CW (`CQ`, `DX`, `TEST`, `DE`, `TU`, `73`, `PSE`, `K`, `NAME`, `OP`, ecc.).
  * 🟢 **Verde Fosforo:** Testo normale e prosigns tra parentesi angolari (`<AR>`, `<KN>`, `<BK>`).

### 4. Spot RBN Live e Salvataggio Impostazioni
* **📡 Integrazione RBN:** Selettore banda (`All Bands`, `160m`–`10m`) che apre una finestra affiancata sul **Reverse Beacon Network** filtrata sugli spot CW della banda scelta negli ultimi 15 minuti.
* **Auto-Save ed Esportazione Log:** Salva automaticamente guadagno RX, frequenza Hz, WPM, threshold e lingua (`IT / EN`) in `localStorage`, con esportazione rapida del log in `.txt`.

---

## 🚀 Come Utilizzarlo (PC, Mac, Tablet e Smartphone)

### 1. Uso in Locale (Consigliato – Funziona anche Offline)
1. Scarica il file `index.html` (oppure l'ultima versione numerata dalla sezione **Releases** a destra).
2. Fai doppio clic sul file per aprirlo direttamente nel tuo browser (**Chrome, Edge, Safari, Firefox, Brave**) su **Windows, Mac, Linux o Android**. Non richiede installazione né connessione Internet.

### 2. Prova Online (Demo Immediata)
Avvia il decoder direttamente dal browser senza scaricare nulla:
👉**https://vfodeck.github.io/ADIF-to-Cabrillo-EDI/**

---

## 📄 Licenza
Rilasciato sotto **Licenza MIT** per la comunità radioamatoriale. Libero da usare, modificare e condividere. **73!**
