# Realtà e media a confronto: le comunità straniere nella stampa italiana

Progetto di gruppo per il corso di **Introduzione alla Programmazione** della laurea magistrale in *Dati, Metodi e Modelli per le Scienze Linguistiche* (Università di Bologna).

**Autrici e autori:** Martina Dicorato, Alessia Fabbri, Jaqueline Mezzalana, Alessandro Scaringello

## Domanda di ricerca

La stampa italiana parla delle comunità straniere in proporzione alla loro presenza reale sul territorio?

Il progetto mette a confronto i dati ISTAT sui cittadini stranieri residenti in Italia (2014–2018) con circa 63.000 articoli del quotidiano *la Repubblica*, concentrandosi sulle cinque comunità più numerose: romena, albanese, marocchina, cinese e ucraina.

## Cosa contiene il notebook

- **Preparazione dei dati:** caricamento e pulizia del corpus, datazione degli articoli a partire dagli URL, integrazione con i dati ISTAT di cittadinanza.
- **Tokenizzazione** e statistiche descrittive sul corpus.
- **Filtri per i falsi positivi:** confronto tra tre approcci (blacklist, whitelist e filtro combinato) per distinguere i riferimenti a persone da casi come "ristorante cinese" o "governo ucraino".
- **Normalizzazione** delle frequenze per milione di token e **indice di rappresentazione** anno per anno.
- **Analisi di genere:** uso delle forme maschili e femminili degli aggettivi di nazionalità rispetto alla composizione reale delle comunità.
- **Sentiment analysis lessicale** e **analisi delle collocazioni** (con stop list costruita sulle frequenze del corpus).
- **Visualizzazioni** con Matplotlib e Seaborn.

## Strumenti

Python · Pandas · NumPy · Matplotlib · Seaborn · espressioni regolari

## Dati

I dati non sono inclusi nel repository. Per eseguire il notebook servono:

- `repubblica.csv`: corpus di articoli de *la Repubblica* (colonne `headline`, `full_text`, `url`);
- `Dati_cittadinanza_2014.csv` … `Dati_cittadinanza_2018.csv`: dati ISTAT sulla popolazione straniera residente per cittadinanza.
