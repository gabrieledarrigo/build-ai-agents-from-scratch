# Capitolo 7: Pattern avanzati di ToolNode

Nel [capitolo 6](../06-tool-calling-automatico/) abbiamo usato `ToolNode` per eseguire in automatico i tool chiamati dal modello. In questo capitolo guardiamo dentro `ToolNode` e vediamo come usarlo in agenti più complessi.

Vedremo cosa fa `ToolNode` passo per passo, come si comporta quando un tool fallisce e quando conviene scrivere un nodo personalizzato al suo posto.

**Prima di questo capitolo, completare il capitolo 6.**

## Obiettivi

- Spiegare cosa fa `ToolNode` quando riceve un messaggio con delle chiamate ai tool
- Capire come `ToolNode` gestisce gli errori, e cosa cambia con l'opzione `handleToolErrors`
- Dividere i tool in categorie, con un `ToolNode` per ogni categoria
- Scrivere un nodo personalizzato che esegue i tool, con log e gestione degli errori
- Costruire agenti che concatenano più chiamate ai tool per completare un compito

## Eseguire gli esempi

Dalla cartella principale del repository, dopo aver eseguito `npm install`.

I primi tre esempi non chiamano nessun modello, quindi non serve una API key:

```bash
npx tsx chapters/07-pattern-avanzati-di-toolnode/esempi/01-toolnode-internals.ts
npx tsx chapters/07-pattern-avanzati-di-toolnode/esempi/02-toolnode-errors.ts
npx tsx chapters/07-pattern-avanzati-di-toolnode/esempi/03-custom-tool-node.ts
```

Gli altri tre chiamano Claude. Copiare `.env.example` in `.env`, inserire la propria API key e poi eseguire:

```bash
npx tsx --env-file=.env chapters/07-pattern-avanzati-di-toolnode/esempi/04-multiple-toolnodes.ts
npx tsx --env-file=.env chapters/07-pattern-avanzati-di-toolnode/esempi/05-error-handling-agent.ts
npx tsx --env-file=.env chapters/07-pattern-avanzati-di-toolnode/esempi/06-data-analysis-agent.ts
```

| File                                                              | Contenuto                                                                                  |
| ----------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| [01-toolnode-internals.ts](./esempi/01-toolnode-internals.ts)     | Esegue le stesse chiamate ai tool a mano e con `ToolNode`, e confronta il risultato        |
| [02-toolnode-errors.ts](./esempi/02-toolnode-errors.ts)           | Mostra cosa restituisce `ToolNode` quando un tool fallisce, con e senza `handleToolErrors` |
| [03-custom-tool-node.ts](./esempi/03-custom-tool-node.ts)         | Esegue in un grafo il nodo personalizzato di `safe-tool-node.ts`                           |
| [04-multiple-toolnodes.ts](./esempi/04-multiple-toolnodes.ts)     | Un assistente di ricerca con due `ToolNode`, uno per categoria di tool (chiama Claude)     |
| [05-error-handling-agent.ts](./esempi/05-error-handling-agent.ts) | Un agente che usa il nodo personalizzato e spiega gli errori dei tool (chiama Claude)      |
| [06-data-analysis-agent.ts](./esempi/06-data-analysis-agent.ts)   | Un agente di analisi dei dati che concatena più tool (chiama Claude)                       |
| [error-prone-tools.ts](./esempi/error-prone-tools.ts)             | Due tool che possono fallire. Gli esempi 2, 3 e 5 lo importano                             |
| [safe-tool-node.ts](./esempi/safe-tool-node.ts)                   | Il nodo personalizzato che esegue i tool. Gli esempi 3 e 5 lo importano                    |

## Come funziona ToolNode

Quando creiamo `new ToolNode([...])` e lo aggiungiamo al grafo come nodo, a ogni esecuzione `ToolNode`:

1. Riceve lo stato, con la lista dei messaggi
2. Cerca l'ultimo `AIMessage`, cioè l'ultima risposta del modello
3. Legge le chiamate ai tool (`tool_calls`) contenute in quel messaggio
4. Per ogni chiamata, trova il tool con lo stesso nome e lo invoca con gli argomenti forniti dal modello
5. Mette il risultato di ogni tool in un `ToolMessage`, collegato alla chiamata dal campo `tool_call_id`
6. Restituisce `{ messages: [...] }` con tutti i `ToolMessage`, che il _reducer_ di `MessagesAnnotation` aggiunge allo stato

### Lo stesso lavoro, fatto a mano

Per vederlo, [01-toolnode-internals.ts](./esempi/01-toolnode-internals.ts) scrive a mano una funzione che fa la stessa cosa, come nel [capitolo 5](../05-tool-calling-di-base/):

```ts
async function manualToolExecution(
  state: State,
): Promise<{ messages: ToolMessage[] }> {
  const lastMessage = state.messages.at(-1);
  if (
    !lastMessage ||
    !AIMessage.isInstance(lastMessage) ||
    !lastMessage.tool_calls?.length
  ) {
    return { messages: [] };
  }

  const toolsByName = new Map<string, StructuredToolInterface>([
    [getWeather.name, getWeather],
  ]);

  const toolMessages: ToolMessage[] = [];
  for (const toolCall of lastMessage.tool_calls) {
    const selectedTool = toolsByName.get(toolCall.name);
    if (!selectedTool) {
      throw new Error(`Unknown tool: ${toolCall.name}`);
    }
    const result = await selectedTool.invoke(toolCall.args);
    toolMessages.push(
      new ToolMessage({
        content: typeof result === "string" ? result : JSON.stringify(result),
        name: toolCall.name,
        tool_call_id: toolCall.id ?? "",
      }),
    );
  }
  return { messages: toolMessages };
}
```

`AIMessage.isInstance(lastMessage)` è un _type guard_: se restituisce `true`, TypeScript sa che `lastMessage` è un `AIMessage` e permette di leggere `tool_calls`.

Con `ToolNode` tutto questo diventa una riga:

```ts
const toolNode = new ToolNode([getWeather]);
```

L'esempio non chiama nessun modello. Costruisce a mano l'`AIMessage` che il modello restituirebbe, con due chiamate a `get_weather`, e lo passa a entrambe le versioni:

```ts
const aiMessage = new AIMessage({
  content: "",
  tool_calls: [
    {
      name: "get_weather",
      args: { city: "Rome" },
      id: "call_1",
      type: "tool_call",
    },
    {
      name: "get_weather",
      args: { city: "Milan" },
      id: "call_2",
      type: "tool_call",
    },
  ],
});
```

Le due versioni producono gli stessi `ToolMessage`. Questo trucco, costruire a mano l'`AIMessage`, è utile anche per testare i nodi senza spendere chiamate al modello.

### Dettagli che la versione manuale non copre

Leggendo il codice di `ToolNode` in `node_modules/@langchain/langgraph`, si scopre che fa anche altre cose:

- **Esegue le chiamate in parallelo**, con `Promise.all`: se il modello chiede due tool lenti, si aspetta una volta sola
- **Cerca l'ultimo `AIMessage`**, anche se dopo ci sono altri messaggi, e salta le chiamate che hanno già un `ToolMessage` di risposta
- **Converte in testo i risultati** che non sono stringhe, con `JSON.stringify`
- **Gestisce gli errori**, come vediamo tra poco

## Gestione degli errori in ToolNode

I tool possono fallire: problemi di rete, argomenti non validi, limiti di una API. Il file [error-prone-tools.ts](./esempi/error-prone-tools.ts) definisce due tool che falliscono di proposito:

- `divide_numbers` lancia un errore se il denominatore è 0
- `fetch_data` lancia un `ConnectionError` se la sorgente è `"unavailable"`

`ConnectionError` è una classe di errore definita nel file stesso, perché in JavaScript non esiste già:

```ts
class ConnectionError extends Error {
  override name = "ConnectionError";
}
```

### Il comportamento predefinito

`ToolNode` gestisce gli errori già di suo: l'opzione `handleToolErrors` vale `true` se non viene impostata. Quando un tool lancia un errore, `ToolNode` lo cattura e restituisce un `ToolMessage` con `status: "error"` e questo contenuto:

```
Error: Cannot divide by zero!
 Please fix your mistakes.
```

Il modello legge il messaggio di errore e può riprovare in un altro modo. Il grafo non si interrompe.

[02-toolnode-errors.ts](./esempi/02-toolnode-errors.ts) passa a `ToolNode` quattro chiamate. Una va a buon fine e tre falliscono in modi diversi, e tutte e tre diventano un `ToolMessage` di errore:

| Chiamata                   | Cosa succede                               | Contenuto del `ToolMessage`                                             |
| -------------------------- | ------------------------------------------ | ----------------------------------------------------------------------- |
| `divide_numbers(10, 4)`    | Va a buon fine                             | `2.5`                                                                   |
| `divide_numbers(10, 0)`    | Il tool lancia un errore                   | `Error: Cannot divide by zero!`                                         |
| `divide_numbers("ten", 2)` | Gli argomenti non rispettano lo schema Zod | `Error: Received tool input did not match expected schema` e i dettagli |
| `send_email(...)`          | Il tool non esiste                         | `Error: Tool "send_email" not found.`                                   |

Il messaggio contiene solo `error.message`: il nome della classe di errore, per esempio `ConnectionError`, si perde.

### Disattivare la gestione degli errori

Con `handleToolErrors: false`, `ToolNode` non cattura più gli errori: l'errore esce dal nodo e interrompe l'esecuzione del grafo.

```ts
const strictToolNode = new ToolNode(errorProneTools, {
  handleToolErrors: false,
});
```

Serve quando è preferibile che un errore fermi tutto, per esempio durante i test o quando un errore del tool indica un bug da correggere e non un problema da far gestire al modello.

In LangGraph.js `handleToolErrors` accetta solo `true` o `false`. Per scegliere il testo del messaggio di errore, quali errori catturare o cosa registrare nei log, serve un nodo personalizzato, come vediamo nel pattern 2.

## Pattern 1: più ToolNode, uno per categoria

A volte conviene dividere i tool in categorie, con un `ToolNode` per ognuna. Per esempio per:

- Separare le operazioni di sola lettura da quelle che modificano dei dati
- Separare le operazioni costose da quelle economiche
- Organizzare i tool per dominio (dati, comunicazione, ricerca…)

Con nodi separati si può poi trattare ogni categoria in modo diverso: aggiungere un controllo prima delle scritture, contare le chiamate costose, e così via.

### Esempio: un assistente di ricerca

In [04-multiple-toolnodes.ts](./esempi/04-multiple-toolnodes.ts) l'assistente ha due categorie di tool, tutti simulati:

- **Ricerca**: `web_search` e `get_article`
- **Analisi**: `summarize_text` ed `extract_facts`

```mermaid
graph LR
  START([START]) --> chatbot
  chatbot -.-> search_tools --> chatbot
  chatbot -.-> analysis_tools --> chatbot
  chatbot -.-> END([END])
```

Il modello vede tutti i tool. La divisione in categorie conta solo per il grafo:

```ts
const searchTools = [webSearch, getArticle];
const analysisTools = [summarizeText, extractFacts];

const llmWithTools = llm.bindTools([...searchTools, ...analysisTools]);
```

### La funzione di routing

Il punto chiave è la funzione di routing: guarda quali tool ha chiamato il modello e sceglie il `ToolNode` giusto.

```ts
function routeTools(
  state: State,
): "search_tools" | "analysis_tools" | typeof END {
  const lastMessage = state.messages.at(-1);
  if (
    !lastMessage ||
    !AIMessage.isInstance(lastMessage) ||
    !lastMessage.tool_calls?.length
  ) {
    return END;
  }

  const toolNames = lastMessage.tool_calls.map((toolCall) => toolCall.name);
  if (toolNames.some((name) => searchToolNames.has(name))) {
    return "search_tools";
  }
  if (toolNames.some((name) => analysisToolNames.has(name))) {
    return "analysis_tools";
  }
  return END;
}
```

### Il grafo

Ci sono due `ToolNode`, ed entrambi tornano al `chatbot`:

```ts
const researchGraph = new StateGraph(MessagesAnnotation)
  .addNode("chatbot", chatbot)
  .addNode("search_tools", new ToolNode(searchTools))
  .addNode("analysis_tools", new ToolNode(analysisTools))
  .addEdge(START, "chatbot")
  .addConditionalEdges("chatbot", routeTools, [
    "search_tools",
    "analysis_tools",
    END,
  ])
  .addEdge("search_tools", "chatbot")
  .addEdge("analysis_tools", "chatbot")
  .compile();
```

All'assistente chiediamo di cercare informazioni sul quantum computing e poi di riassumerle. Di solito il modello chiama prima `web_search`, legge i risultati e poi chiama `summarize_text`: il grafo passa prima da `search_tools` e poi da `analysis_tools`.

### Un limite da conoscere

Un modello può chiamare più tool nella stessa risposta, anche di categorie diverse. In quel caso `routeTools` sceglie `search_tools`, che esegue i tool di ricerca e risponde alle chiamate di analisi con un errore: `Tool "summarize_text" not found.` Il grafo non si rompe: il modello legge l'errore e di solito richiama il tool al giro successivo, che passa da `analysis_tools`. Costa però una chiamata in più al modello.

Se le categorie si mescolano spesso, conviene chiedersi se serva davvero dividerle in più nodi.

## Pattern 2: un nodo personalizzato per eseguire i tool

`ToolNode` copre i casi più comuni. Quando serve più controllo, si può scrivere un nodo personalizzato, come la funzione manuale vista sopra, ma con la logica necessaria. Per esempio per:

- Registrare ogni chiamata nei log e monitorare l'uso dei tool
- Limitare il numero di chiamate (rate limiting)
- Controllare chi può usare quali tool
- Modificare i risultati prima di restituirli al modello
- Formattare gli errori in modo personalizzato

### Il nodo sicuro

[safe-tool-node.ts](./esempi/safe-tool-node.ts) esporta `createSafeToolNode`, una funzione che riceve i tool e restituisce il nodo. Il nodo scrive nei log ogni chiamata e cattura ogni errore con `try`/`catch`:

```ts
try {
  const selectedTool = toolsByName.get(toolCall.name);
  if (!selectedTool) {
    throw new Error(
      `Unknown tool "${toolCall.name}". Available tools: ${[...toolsByName.keys()].join(", ")}`,
    );
  }

  const result = await selectedTool.invoke(toolCall.args);
  const content = typeof result === "string" ? result : JSON.stringify(result);
  toolMessages.push(
    new ToolMessage({
      content,
      name: toolCall.name,
      tool_call_id: toolCall.id ?? "",
    }),
  );
} catch (error) {
  // Turn the error into a ToolMessage: the LLM reads it and can try another approach.
  const reason =
    error instanceof Error ? `${error.name}: ${error.message}` : String(error);
  const content = `Error executing ${toolCall.name}: ${reason}`;
  toolMessages.push(
    new ToolMessage({
      content,
      name: toolCall.name,
      tool_call_id: toolCall.id ?? "",
      status: "error",
    }),
  );
}
```

Rispetto a `ToolNode`, questo nodo:

- Scrive nei log ogni chiamata, con gli argomenti, e ogni risultato
- Tiene il nome della classe di errore (`ConnectionError: Failed to connect to unavailable`)
- Quando il tool non esiste, elenca al modello i tool disponibili

In TypeScript `catch` riceve un valore di tipo `unknown`, perché in JavaScript si può lanciare qualunque valore, non solo un `Error`. Per questo il codice controlla `error instanceof Error` prima di leggere `name` e `message`.

Una differenza da tenere a mente: questo nodo esegue le chiamate una alla volta, con un ciclo `for`, mentre `ToolNode` le esegue in parallelo.

### Provarlo senza modello

[03-custom-tool-node.ts](./esempi/03-custom-tool-node.ts) mette il nodo in un grafo minimo, `START → tools → END`, e gli passa un `AIMessage` costruito a mano con quattro chiamate: una va a buon fine, le altre tre falliscono. Nell'output compaiono i log del nodo e, alla fine, i `ToolMessage` nello stato:

```
tool: Data from sales_db: [sample data]
tool: Error executing fetch_data: ConnectionError: Failed to connect to unavailable
tool: Error executing divide_numbers: Error: Cannot divide by zero!
tool: Error executing multiply_numbers: Error: Unknown tool "multiply_numbers". Available tools: divide_numbers, fetch_data
```

### L'agente con il nodo sicuro

In [05-error-handling-agent.ts](./esempi/05-error-handling-agent.ts) il nodo sicuro prende il posto di `ToolNode` in un agente:

```mermaid
graph LR
  START([START]) --> chatbot
  chatbot -.-> tools --> chatbot
  chatbot -.-> END([END])
```

```ts
const errorGraph = new StateGraph(MessagesAnnotation)
  .addNode("chatbot", chatbot)
  .addNode("tools", createSafeToolNode(errorProneTools))
  .addEdge(START, "chatbot")
  .addConditionalEdges("chatbot", toolsCondition, ["tools", END])
  .addEdge("tools", "chatbot")
  .compile();
```

`toolsCondition`, da `@langchain/langgraph/prebuilt`, è una funzione di routing già pronta: restituisce `"tools"` se l'ultimo messaggio contiene chiamate ai tool, altrimenti `END`. Funziona solo se il nodo dei tool si chiama proprio `"tools"`.

Chiediamo all'agente di dividere 10 per 0 e di dire cosa è successo. Il tool fallisce, il modello riceve il messaggio di errore e lo spiega nella risposta finale, invece di far fallire tutto il grafo.

## Pattern 3: un agente che concatena più tool

Molti compiti richiedono più chiamate ai tool in sequenza, in cui il risultato di un tool serve per decidere la chiamata successiva. Non serve scrivere niente di speciale: è il ciclo tra `chatbot` e `tools` a gestirlo.

1. Il modello chiama il tool A
2. Il tool A viene eseguito, e il suo risultato si aggiunge ai messaggi
3. Si torna al modello, che legge il risultato
4. Il modello chiama il tool B, in base al risultato di A
5. Si continua così finché il compito non è completo

### Esempio: un agente di analisi dei dati

In [06-data-analysis-agent.ts](./esempi/06-data-analysis-agent.ts) l'agente ha quattro tool, che restituiscono dati simulati:

| Tool                   | Cosa fa                                                               |
| ---------------------- | --------------------------------------------------------------------- |
| `load_csv_data`        | Carica un file CSV e ne descrive le colonne                           |
| `calculate_statistics` | Calcola media, mediana e altre statistiche di una colonna             |
| `group_by_category`    | Raggruppa i dati per categoria e aggrega i valori di un'altra colonna |
| `create_visualization` | Crea un grafico (a barre, a linee o a dispersione)                    |

Gli schemi Zod limitano i valori ammessi e descrivono ogni argomento al modello. Per esempio `group_by_category` usa `z.enum` per i metodi di aggregazione, con `mean` come valore predefinito:

```ts
schema: z.object({
  categoryColumn: z.string().describe("Column to group by"),
  valueColumn: z.string().describe("Column to aggregate"),
  aggregation: z.enum(["mean", "sum", "count"]).default("mean").describe("Aggregation method"),
}),
```

Il grafo ha la stessa forma dell'esempio precedente, ma con un normale `ToolNode`. Chiediamo all'agente di caricare `sales_2024.csv`, analizzare gli acquisti per categoria e creare un grafico a barre. Per farlo, il modello chiama di solito `load_csv_data`, poi `group_by_category` e infine `create_visualization`, leggendo ogni volta il risultato prima di decidere il passo successivo.

## ToolNode o nodo personalizzato?

| Approccio                                                      | Quando usarlo                                                            | Cosa si ottiene                                                 |
| -------------------------------------------------------------- | ------------------------------------------------------------------------ | --------------------------------------------------------------- |
| Esecuzione manuale ([capitolo 5](../05-tool-calling-di-base/)) | Per capire come funziona il tool calling                                 | Controllo totale, ma molto codice ripetitivo                    |
| `ToolNode` ([capitolo 6](../06-tool-calling-automatico/))      | Nella maggior parte dei casi                                             | Una riga di codice, esecuzione in parallelo, errori già gestiti |
| Nodo personalizzato                                            | Quando servono log, controlli o errori formattati in modo personalizzato | La logica che serve, al prezzo di più codice da mantenere       |

## Buone pratiche

1. **Organizzare i tool in modo logico**: raggruppare quelli che fanno cose simili.
2. **Gestire gli errori**: un tool che fallisce non deve far fallire tutto l'agente. Con `ToolNode` succede già; nei nodi personalizzati usare `try`/`catch`.
3. **Registrare le chiamate nei log**: aiutano a capire cosa ha fatto l'agente.
4. **Validare gli input**: descrivere gli argomenti dei tool con schemi Zod.
5. **Testare i tool da soli**, prima di metterli in un grafo. Un `AIMessage` costruito a mano permette di testare anche i nodi.
6. **Scrivere descrizioni chiare**: aiutano il modello a scegliere il tool giusto.
7. **Monitorare l'uso dei tool**: tenere traccia di quali tool vengono chiamati e quanto spesso.

## Riepilogo

| Concetto            | In breve                                                                                         | Nel codice                                                        |
| ------------------- | ------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------- |
| `ToolNode`          | Esegue le chiamate ai tool dell'ultimo `AIMessage` e restituisce i `ToolMessage`                 | `new ToolNode(tools)`                                             |
| `handleToolErrors`  | Se vale `true` (il valore predefinito), gli errori diventano `ToolMessage` con `status: "error"` | `new ToolNode(tools, { handleToolErrors: false })`                |
| Più `ToolNode`      | Un nodo per categoria di tool, scelto da una funzione di routing                                 | `.addNode("search_tools", new ToolNode(searchTools))`             |
| Nodo personalizzato | Una funzione che legge `tool_calls`, invoca i tool e crea i `ToolMessage`                        | `createSafeToolNode(tools)`                                       |
| `toolsCondition`    | Funzione di routing pronta: `"tools"` o `END`                                                    | `.addConditionalEdges("chatbot", toolsCondition, ["tools", END])` |
| Catene di tool      | Il ciclo tra modello e tool permette più chiamate in sequenza                                    | `.addEdge("tools", "chatbot")`                                    |

## Prossimi passi

Finora abbiamo visto:

- **Capitoli 1-4**: i concetti di base e come chiamare un LLM in un grafo
- **Capitoli 5 e 6**: il tool calling, prima a mano e poi automatico
- **Capitolo 7**: i pattern avanzati con `ToolNode`

Nel prossimo capitolo vedremo `Command`, un modo diverso di fare routing: un nodo restituisce insieme l'aggiornamento dello stato e il nome del nodo successivo.

---

**Capitolo precedente**: [Capitolo 6 - Tool calling automatico](../06-tool-calling-automatico/)
**Capitolo successivo**: [Capitolo 8 - Routing con Command](../08-routing-con-command/): un altro modo per decidere la strada da prendere.
