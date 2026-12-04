# Estrazione Dati da Scontrini con OpenCV e Tesseract OCR

Pipeline end-to-end in Python per l'estrazione automatica di informazioni strutturate (negozio, data, elenco articoli e totale) da immagini di scontrini multilingua (**Italiano, Inglese, Francese, Tedesco**) archiviate in un dataset `.parquet`.

---

## Caratteristiche Principali

* **Pre-elaborazione Immagine (Computer Vision):**
  * Rilevamento automatico dei bordi del foglio tramite filtro bilaterale e Canny, con controlli geometrici per evitare ritagli parziali su scontrini tagliati o su sfondi chiari.
  * Correzione prospettica e raddrizzamento fine dell'inclinazione (*skew*) tramite massimizzazione della varianza del profilo di proiezione orizzontale.
  * Normalizzazione fotografica tramite equalizzazione adattiva del contrasto (**CLAHE**) e recupero dei caratteri sbiaditi.
* **Motore OCR Multilingua:**
  * Estrazione delle parole con coordinate spaziali tramite `pytesseract` (`ita+eng+fra+deu`).
  * Ricostruzione adattiva delle righe mediante media mobile delle coordinate verticali.
  * Strategia multi-PSM (`--psm 6` con fallback automatico su `--psm 4` in base a un punteggio di qualità dell'estrazione).
* **Parsing Euristico e Riparazione Dati:**
  * **Negozio:** individuazione dell'insegna nelle prime righe filtrando indirizzi, diciture fiscali e saluti.
  * **Data:** supporto a formati numerici e testuali multilingua, gestione del formato locale (`MM/DD/YYYY` vs `DD/MM/YYYY`) e algoritmo combinatorio di riparazione per cifre scambiate dall'OCR (incluso lo zero puntinato dei font termici).
  * **Prodotti e Totale:** estrazione dei prezzi a fine riga e sistema a votazione per la quadratura contabile tra somma degli articoli, subtotale, tasse e totale dichiarato.
* **Esecuzione Parallela:** elaborazione multi-thread tramite `ThreadPoolExecutor`.

---

## Requisiti di Sistema e Installazione

### 1. Tesseract OCR (Dipendenza di Sistema)
Prima di eseguire il notebook, installa il motore **Tesseract OCR** e i pacchetti lingua per italiano, inglese, francese e tedesco:

* **Ubuntu / Debian / Google Colab:**
  ```bash
  sudo apt-get update
  sudo apt-get install -y tesseract-ocr tesseract-ocr-ita tesseract-ocr-eng tesseract-ocr-fra tesseract-ocr-deu
  ```
* **macOS (Homebrew):**
  ```bash
  brew install tesseract tesseract-lang
  ```
* **Windows:**
  1. Scarica e installa Tesseract da [UB-Mannheim Tesseract](https://github.com/UB-Mannheim/tesseract/wiki).
  2. Durante l'installazione seleziona i pacchetti lingua aggiuntivi **Italian**, **French** e **German** (o copia i file `.traineddata` nella cartella `tessdata`).

### 2. Dipendenze Python
Installa le librerie Python necessarie tramite il file `requirements.txt`:

```bash
pip install -r requirements.txt
```

---

## Utilizzo

1. Posiziona il file `dataset_scontrini.parquet` nella stessa cartella del notebook `analisi_scontrini_ocr.ipynb`.
2. Apri il notebook in Jupyter / VS Code / Google Colab ed esegui le celle in sequenza:
   * **Celle 1-2:** configurazione ambiente, verifica lingue Tesseract e caricamento del dataset.
   * **Cella 3:** funzioni di pulizia geometrica e contrasto delle immagini.
   * **Cella 4:** motore OCR, ricostruzione righe ed euristiche di parsing.
   * **Cella 5:** elaborazione parallela dell'intero dataset ed esportazione dei file.
   * **Celle 6-8:** diagnostica visiva, calcolo delle metriche di accuratezza e debug per singolo scontrino (`IDX_SCONTRINO`).

---

## Output Generati

Al termine dell'esecuzione vengono creati nella directory di lavoro:

| File / Cartella | Descrizione |
| :--- | :--- |
| `scontrini_elaborati/*.png` | Immagini raddrizzate e normalizzate pronte per l'OCR. |
| `riepilogo_scontrini.csv` | Tabella esplosa a livello di singolo articolo (`id_scontrino`, `negozio`, `data`, `prodotto`, `totale_scontrino`). |
| `riepilogo_per_scontrino.csv` | Log diagnostico con una riga per scontrino (stato data, metodo totale, quadratura contabile `check_somma`, PSM scelto, gradi di skew). |
