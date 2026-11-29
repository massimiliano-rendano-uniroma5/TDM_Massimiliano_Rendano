# Analisi Scontrini da Dataset Parquet, Raddrizzamento ed Estrazione OCR (Python 3.15)

Progetto completo in Python 3.15 e Jupyter Notebook per:
1. Leggere una raccolta di foto di scontrini direttamente da un file **`dataset_scontrini.parquet`**.
2. Rilevare automaticamente i bordi di ciascuno scontrino e **raddrizzarlo prospetticamente** con OpenCV.
3. Salvare una copia migliorata ed elaborata di ogni scontrino.
4. Estrarre tramite **Tesseract OCR (`pytesseract`)** i campi **negozio**, **data**, **elenco prodotti**, **prezzo unitario** e **totale scontrino**, esportando il tutto in un file **CSV**
5. Mostrare alcuni campioni delgli scontrini elaborati
6. Valutare con la metrica 


Il Dataset Parquet è stato scaricato da https://huggingface.co/datasets/albertobarnabo/synthetic-receipts-ocr
Occorre estrarre con un tool SQL un subset di record per diminuire la quantità di dati, quindi il peso del file (circa 3 GB) e lavorare con 100 esempi e rendere il notebook eseguibile in tempi accettabili.

---

## Struttura della cartella di progetto

```text
progetto_scontrini/
├── dataset_scontrini.parquet    # Dataset in ingresso già ridotto alle dimensioni volute, con le immagini degli scontrini
├── scontrini_elaborati/         # Creata in automatico: contiene le copie raddrizzate
├── riepilogo_scontrini.csv      # Creato in automatico: tabella finale estratta
├── analisi_scontrini_ocr.ipynb  # Notebook Jupyter principale
├── requirements.txt             # Dipendenze Python 3.15
└── README.md                    # Questo file
```

---

## 1. Installazione del motore Tesseract OCR (prerequisito di sistema)

Python 3.15 utilizza **`pytesseract`**, che si appoggia al motore nativo **Tesseract OCR** con supporto alla lingua italiana (`ita`):

* **Windows (via winget):**
  ```bash
  winget install UB-Mannheim.TesseractOCR
  ```
  *(Nota: durante l'installazione seleziona anche il pacchetto lingua **Italian** negli "Additional language data". Se Tesseract non viene aggiunto al PATH di sistema, puoi indicarne il percorso direttamente nella Cella 2 del notebook).*

* **Ubuntu / Debian:**
  ```bash
  sudo apt update && sudo apt install -y tesseract-ocr tesseract-ocr-ita
  ```

* **macOS (via Homebrew):**
  ```bash
  brew install tesseract tesseract-lang
  ```

---

## 2. Installazione delle librerie Python (Python 3.15)

### Creazione ambiente virtuale se necessario
```bash
python -m venv .venv

# Su Windows:
.venv\Scripts\activate


### Installazione pacchetti
```bash
pip install --upgrade pip
pip install -r requirements.txt
```

---

## 3. Utilizzo

1. Posiziona il tuo file `dataset_scontrini.parquet` nella cartella del progetto (o imposta il percorso corretto nella **Cella 2** del notebook `analisi_scontrini_ocr.ipynb`).
2. Avvia Jupyter:
   ```bash
   jupyter notebook analisi_scontrini_ocr.ipynb
   ```
3. Esegui le celle in sequenza (`Run All`).

---

## Output generati

* **`scontrini_elaborati/`**: immagini PNG raddrizzate e contrastate (CLAHE), nominate con l'ID o l'indice della riga del dataset (es. `proc_scontrino_0000.png`).
* **`riepilogo_scontrini.csv`**: file CSV con separatore `;` e codifica `utf-8-sig` (compatibile con Excel), contenente le colonne:
  * `id_scontrino`
  * `negozio`
  * `data`
  * `prodotto`
  * `totale_scontrino`
* metriche di vlautazione per la qualità delle immagini elaborate in confronto alle immagini ottimizzate presenti nel datset originale  

### Come vengono rilevati i dati
La funzione `estrai_negozio()` analizza le righe dell'intestazione superiore dello scontrino cercando in ordine di priorità:
1. Ragioni sociali esplicite (`S.R.L.`, `SRL`, `S.P.A.`, `SPA`, `S.N.C.`, `S.A.S.`, `COOP` ed equivalenti in inglese).
2. Insegne commerciali note (es. *Conad, Esselunga, Lidl, Carrefour, Eurospin, Aldi, Pam, Despar, Penny, MD, Tigotà, Farmacia, Bar, Ristorante, Pizzeria* ed equivalenti in inglese).
3. La prima riga utile dell'intestazione escludendo diciture fiscali standard (*Documento Commerciale*, *Benvenuti*, *Via/Piazza*, *P.IVA*, *C.F.*, *Tel.*).
4. Per la data viene effettuato un parsing del formato per includere i formati ita - UK - US con tutte le tipologie di separatori ( : - / | ecc.)
5. Per il totale viene ricercato ed escluso il simbolo della valuta ( € $ £ )


