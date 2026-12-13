# Checklist per la produzione

Gli esempi del corso insegnano i pattern fondamentali. Prima di usare un agente con utenti o sistemi reali, servono questi controlli:

- Un ID di thread univoco e un checkpointer per ogni conversazione, con regole chiare su per quanto tempo conservare i dati e su come cancellarli.
- Limiti di ricorsione e di iterazioni, timeout, tentativi ripetuti con backoff, annullamento, e chiavi di idempotenza per i tool con effetti collaterali.
- L'approvazione di una persona prima di azioni finanziarie, distruttive, di comunicazione verso l'esterno o che cambiano dei permessi.
- La validazione degli input dei tool con schemi e allowlist. Il testo recuperato e l'output dei tool vanno trattati come input non fidato, non come istruzioni.
- Log del modello, della versione del prompt, delle chiamate ai tool, della latenza, dei token usati, del costo, degli errori e del risultato finale, senza segreti né dati personali non necessari.
- La valutazione di ogni modifica su un dataset rappresentativo, che includa errori dei tool, prompt injection e i casi di rifiuto e di approvazione.

Durante lo sviluppo conviene usare tool simulati e dati di test deterministici, ed eseguire i test che chiamano il provider solo con credenziali configurate esplicitamente e un budget limitato.
