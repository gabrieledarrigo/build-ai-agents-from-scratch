# Regole per il porting di un capitolo

Queste regole descrivono come è stato portato ogni capitolo dalla versione originale (Python, in inglese) a questa edizione (TypeScript, in italiano). Valgono anche per chi aggiunge o modifica un capitolo. I capitoli 2 e 3 sono il modello di riferimento per la struttura e per il codice.

- [Capitolo 2](../chapters/02-grafi-di-workflow-semplici/)
- [Capitolo 3](../chapters/03-archi-condizionali/)
- [Glossario e nomi delle cartelle](./glossario.md)

## 1. Perimetro

- Ogni modifica a un capitolo resta **nella cartella del capitolo**. Il README principale, il workflow di CI, `package.json`, `tsconfig.json` e il glossario si aggiornano a parte.
- La cartella del capitolo ha il nome indicato nel [glossario](./glossario.md).
- Le dipendenze nuove vanno aggiunte solo se c'è un buon motivo. Quelle disponibili sono `@langchain/langgraph`, `@langchain/core`, `@langchain/anthropic`, `zod`, `mathjs` e `typescript`.

## 2. Cosa si traduce e cosa no

- **In italiano**: il README del capitolo e tutto il testo didattico, compreso quello che nell'originale stava nelle celle Markdown dei notebook.
- **In inglese**: tutto il codice, cioè identificatori, nomi dei file `.ts`, commenti, prompt, descrizioni dei tool, schemi e stringhe stampate.
- I termini tecnici che in italiano di solito non si traducono restano in inglese, secondo il [glossario](./glossario.md). Un termine che nel glossario non c'è va scelto con lo stesso criterio e aggiunto al glossario.

## 3. Struttura della cartella

```
chapters/NN-nome-in-italiano/
  README.md
  esempi/
    01-primo-esempio.ts      ← nomi dei file in inglese, in kebab-case
    02-secondo-esempio.ts
    shared-module.ts         ← facoltativo: codice condiviso, senza numero
```

- Ogni file numerato è un esempio eseguibile da solo, con `npx tsx`.
- Un modulo condiviso (come `article-graph.ts` nel capitolo 2) esporta codice e non esegue niente quando viene importato.
- Il contenuto di un notebook si divide in pochi esempi coerenti, non uno per cella. Le celle che si limitano a stampare spiegazioni diventano testo nel README.
- Un capitolo solo concettuale, senza codice, ha solo il `README.md`.

## 4. Regole per il codice

- **Intestazione**: ogni file inizia con un commento JSDoc che spiega cosa mostra l'esempio, con lo schema del grafo se serve, e il comando per eseguirlo.
- **Stato**: `Annotation.Root({...})`, con i tipi ricavati da `typeof X.State` e `typeof X.Update`. Per i messaggi si usa `MessagesAnnotation`, o il suo `spec` se servono altri campi.
- **Schemi**: Zod al posto di Pydantic, sia per gli input dei tool sia per l'output strutturato.
- **Tool**: `tool(fn, { name, description, schema })` da `@langchain/core/tools`.
- **Output strutturato**: `llm.withStructuredOutput(schema, { method: "jsonSchema" })`. Il metodo predefinito si basa su una chiamata a un tool forzata, che i modelli con ragionamento sempre attivo, come `claude-sonnet-5-5`, non supportano.
- **Riconoscere i messaggi**: `AIMessage.isInstance(...)`, `ToolMessage.isInstance(...)` e `BaseMessage.isInstance(...)`. Le funzioni `isAIMessage`, `isToolMessage` e `isBaseMessage` sono deprecate.
- **Modello**: si crea sempre così, in modo che il modello si scelga dal file `.env`:

  ```ts
  const llm = new ChatAnthropic({
    model: process.env.ANTHROPIC_MODEL ?? "claude-sonnet-5-5",
  });
  ```

- **Calcoli**: mai `eval` né `new Function`. Le espressioni matematiche si valutano con `evaluate` di `mathjs`, e la descrizione del tool dice che le potenze si scrivono con `^`. Se l'espressione non è valida, il tool restituisce l'errore come testo, così l'agente può riprovare.
- **Import locali**: con l'estensione `.ts`, per esempio `import { graph } from "./article-graph.ts";`.
- **Asincronia**: top-level `await`, senza funzioni `main()`.
- **Tipi**: `strict` è attivo. Niente `any` e niente `@ts-ignore`; un cast `as` solo se è inevitabile, con un commento che spiega perché.
- **Visualizzazione dei grafi**: niente immagini. Per stampare il grafo si usa `(await graph.getGraphAsync()).drawMermaid()`; nel README i grafi si disegnano con un blocco ` ```mermaid `. Le frecce tratteggiate (`-.->`) indicano gli archi condizionali.
- **Nomi dei nodi**: in `snake_case`, come nell'originale. Le funzioni TypeScript sono in `camelCase`.
- **Stile**: quello dei capitoli 2 e 3. Le `console.log` sono solo quelle che aiutano a capire cosa succede.
- **Modelli e API**: le API attuali delle versioni installate (vedi `package.json`). Se un'API dell'originale Python non ha un equivalente in LangGraph.js, si sceglie l'alternativa più idiomatica e la si spiega nel README.

## 5. Formattazione

Tutti i file, codice e Markdown, sono formattati con [Prettier](https://prettier.io/), con la configurazione predefinita:

```bash
npm run format        # formatta tutto il repository
npm run format:check  # controlla senza modificare (lo fa anche la CI)
```

Per formattare solo un capitolo: `npx prettier --write chapters/NN-nome/`.

## 6. Verifica

- **Type-check**: `npm run typecheck` non deve dare errori.
- **Formattazione**: `npm run format:check` non deve segnalare file.
- **Esecuzione**: gli esempi che non chiamano un modello devono girare e dare l'output atteso. Senza API key, gli esempi che chiamano Claude devono arrivare almeno fino all'errore `Anthropic API key not found`, che indica che il resto del codice si carica senza problemi. La CI controlla entrambe le cose. Con una API key, conviene eseguire anche gli esempi che chiamano Claude.
- **Affermazioni nel README**: ogni affermazione sul comportamento di TypeScript o di LangGraph.js va verificata, con un piccolo esperimento in una cartella temporanea o leggendo il codice in `node_modules`. Un'affermazione che non si riesce a verificare va tolta.

## 7. Il README del capitolo

La struttura è quella dei capitoli 2 e 3:

1. `# Capitolo N: Titolo` e un'introduzione breve
2. `## Obiettivi`: un elenco di verbi all'infinito ("Creare uno `StateGraph`…", "Collegare i nodi con gli archi…")
3. `## Eseguire gli esempi`: i comandi `npx tsx`, se serve una API key, e una tabella con file e contenuto. Per gli esempi che chiamano Claude, il comando è `npx tsx --env-file=.env chapters/...`, e il README spiega di copiare `.env.example` in `.env` e inserire la propria API key.
4. Le sezioni del capitolo, con brevi estratti di codice dagli esempi (non il codice intero) e link ai file
5. `## Riepilogo`, preferibilmente con una tabella
6. `## Prossimi passi`
7. I link `**Capitolo precedente**` e `**Capitolo successivo**`

### Contenuto

- Il README sostituisce sia il README originale sia la prosa del notebook: deve bastare da solo, insieme agli esempi.
- Le parti che spiegano costrutti Python (decoratori, `TypedDict`, Pydantic, `Literal`, docstring) si riscrivono con i loro equivalenti TypeScript. Le spiegazioni che non valgono più non si traducono.
- Gli errori dell'originale, per esempio numeri di capitolo sbagliati, si correggono.
- I link agli altri capitoli usano i nomi delle cartelle del glossario.

### Registro

Il testo non si rivolge al lettore con il "tu". Come nei materiali didattici italiani, si usano tre forme, ognuna per un compito:

| Compito                                | Forma                                                      | Esempio                                                                                                                    |
| -------------------------------------- | ---------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| Spiegazioni, percorsi nel codice       | Prima persona plurale                                      | "Costruiamo un workflow in tre passi", "Come abbiamo visto nel capitolo 3", "Nel capitolo 10 vedremo l'output strutturato" |
| Istruzioni operative, passi, procedure | Infinito                                                   | "Copiare `.env.example` in `.env`", "Prima di collegare un agente a dati reali, leggere la checklist"                      |
| Definizioni, affermazioni generali     | Forma impersonale con "si", o un soggetto in terza persona | "Lo stato si definisce con `Annotation.Root`", "Il nodo restituisce solo i campi che aggiorna"                             |

- Niente terza persona formale rivolta al lettore ("il lettore esegua", "si legga la checklist"): suona burocratica.
- Niente forme impersonali pesanti ("si deve fare in modo che si ottenga…"): in quei casi la prima persona plurale è più chiara.
- Frasi brevi, un concetto per frase, niente toni promozionali.

Esempi di riscrittura:

| Con il "tu"                                      | Senza il "tu"                                            |
| ------------------------------------------------ | -------------------------------------------------------- |
| Alla fine del capitolo saprai:                   | (si toglie: l'elenco sotto `## Obiettivi` basta)         |
| Esegui gli esempi dalla cartella principale.     | Eseguire gli esempi dalla cartella principale.           |
| Puoi passare la path map come elenco.            | La path map si può passare come elenco.                  |
| Nel capitolo 3 hai visto gli archi condizionali. | Nel capitolo 3 abbiamo visto gli archi condizionali.     |
| Se ti serve un tool nuovo, crealo con `tool()`.  | Un tool nuovo si crea con `tool()`.                      |
| Pensalo come un diagramma di flusso.             | Si può pensare a un grafo come a un diagramma di flusso. |
| Nell'output vedrai i messaggi dei nodi.          | Nell'output compaiono i messaggi dei nodi.               |

### Elenchi

- Ogni voce di un elenco, puntato o numerato, inizia con la lettera maiuscola.
- Fa eccezione una voce che inizia con codice tra backtick, come `ToolNode` o `npm install`: il codice resta com'è.

## 8. Resoconto finale

Al termine del lavoro, la descrizione della pull request riporta:

- I file creati, modificati o cancellati
- Le differenze rispetto all'originale: esempi uniti, divisi, aggiunti o tolti, e perché
- Le API Python sostituite con un'alternativa diversa
- I termini nuovi aggiunti al glossario
- Gli errori dell'originale corretti
- L'output del type-check, del controllo della formattazione e degli esempi eseguiti
