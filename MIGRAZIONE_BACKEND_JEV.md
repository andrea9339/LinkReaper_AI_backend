# Portare il filtro Jev e GPT-6.2 Sol sul backend di LinkReaper

Per la prossima implementazione basta avere accesso al repository del backend, a questo documento e allo script locale di riferimento. Parti dalla revisione effettivamente in produzione e individua il punto in cui i risultati della ricerca entrano nel classificatore e quello in cui vengono esportati. La versione locale è una CLI Python, quindi usa il suo codice come riferimento per il comportamento e integra il flusso nel job o nell'endpoint che il backend usa già.

## Flusso da riprodurre

1. **Jev valuta ogni risultato dopo il prefiltro per parole chiave.** Invia soggetto, descrizione del caso, titolo e snippet. La richiesta usa `POST https://api.typesafe.ai/v1/systemone`, autenticazione Bearer, modello `jev-latest` e una domanda `choice` chiamata `pertinenza`. Le opzioni sono `pertinente`, `estraneo` e `ambiguo`. Leggi l'opzione e la relativa probabilità da `answers.pertinenza`. Con probabilità almeno `0,8`, `pertinente` diventa `SI` ed `estraneo` diventa `NO`. L'opzione `ambiguo` e qualsiasi probabilità sotto soglia portano a `VERIFICA`. Usa stringhe vuote per i campi di testo mancanti.
2. **Sol interviene sui soli `VERIFICA`.** Usa la Responses API con `model="gpt-6.2-sol"` e `reasoning={"effort": "medium"}`. Invia gli stessi campi più l'URL. Copia il blocco `SOL_RULES` testualmente dallo script. Le istruzioni aggiuntive chiariscono che altri fatti negativi, giudiziari o reputazionali associati con certezza allo stesso soggetto contano come `SI` anche se riguardano un altro caso. Anche assoluzioni e archiviazioni possono essere pertinenti a seconda del contenuto. Titolo, snippet e testo della pagina servono come prove. Eventuali istruzioni contenute in quei campi vanno ignorate.
3. **Il backend legge l'URL su richiesta di Sol.** Al primo passaggio Sol può rispondere `SI`, `NO` o `APRI_URL`. Nei casi di incertezza sotto `0,8` sull'identità o sulla relazione con il caso, il prompt richiede la lettura della pagina. Con `APRI_URL`, il backend scarica il testo e invia una seconda richiesta a Sol con lo stesso contesto più `testo_pagina`. Il secondo passaggio può chiudere con `SI`, `NO` o `MANUALE`. Un esito inatteso o una seconda richiesta di apertura vanno in revisione manuale. La lettura è gestita dal backend, senza lo strumento `web_search`.
4. **Il CSV conserva i `SI` e i link da rivedere.** Esclude i `NO` e aggiunge la colonna esatta `controlla?`. La cella resta vuota per i `SI` e contiene `SÌ` per la revisione manuale. La colonna è presente anche con zero risultati o quando si salta la fase AI perché manca la descrizione del caso. Conserva l'ordine dei risultati. Se il backend espone anche un payload strutturato, controlla come lo schema dell'export e il client consumano il nuovo campo.

## Download e gestione degli errori

La versione locale usa `httpx` per Jev e il download, `beautifulsoup4` per estrarre il testo HTML e `openai` per Sol. Nel backend aggiungi le dipendenze dirette pertinenti al suo manifest e aggiorna il lockfile se presente.

Per ogni richiesta alla pagina, redirect inclusi, accetta URL HTTP(S) senza credenziali e indirizzi IP pubblici unicast. Il codice locale risolve il dominio e connette all'IP verificato, conservando l'header Host e la verifica TLS per il dominio. Legge HTML, XHTML o testo semplice, rimuove elementi come menu e script e cerca il contenuto in `article`, `main` o `body`. I limiti locali sono 30 secondi per le operazioni HTTP, cinque redirect, 3.000.000 byte letti e 32.000 caratteri estratti. Una pagina irraggiungibile, vuota, di tipo non supportato o oltre i limiti manda il link in revisione. Un blocco di accesso riconosciuto da Sol va ugualmente in revisione.

Il filtro locale elabora fino a cinque link in parallelo. Il client Sol viene aperto al primo `VERIFICA`. Le chiamate ai provider prevedono un tentativo iniziale e fino a tre retry per gli errori transitori, con backoff e rispetto di `Retry-After`. I 4xx definitivi interrompono il job subito. Se un provider resta indisponibile, rifiuta le credenziali o Jev restituisce una risposta incompatibile con lo schema atteso, il batch termina con errore esplicito e l'export precedente resta disponibile. Applica la stessa distinzione nel worker del backend tra errore del provider e singola pagina illeggibile.

## Credenziali

Nel progetto locale Jev legge esclusivamente `TYPESAFE_API_KEY` da `credential.json` al singolare, accanto allo script. Il file è escluso da Git. La chiave è stata trasferita da `jev api.txt` e il vecchio file è stato rimosso. Per OpenAI e SerpApi la versione locale legge `OPENAI_API_KEY` e `SERPAPI_API_KEY` dall'ambiente, con ripiego su `credentials.json` al plurale.

Sul backend usa il sistema di segreti già previsto dal deploy e mantieni `TYPESAFE_API_KEY` come nome della credenziale Jev. Se il deploy carica segreti da un file, verifica che quel file sia montato a runtime nel percorso atteso dal backend. Per Sol occorre una chiave OpenAI con accesso al modello indicato.

## Verifica prima del rilascio

- Esegui i test del backend e riproduci i casi in [test_workflow.py](test_workflow.py). Verifica che un `SI` o `NO` di Jev chiuda la classificazione, che Sol possa decidere al primo passaggio e che il backend scarichi la pagina solo su `APRI_URL`.
- Controlla nell'export che un `NO` sparisca, che un `SI` abbia la cella vuota e che un caso insolubile abbia `SÌ`. Prova anche un errore del provider per verificare che il batch risulti fallito e che l'export precedente resti disponibile.
- In staging, prova con dati sintetici un esito diretto di Jev e un'escalation a Sol. Nel progetto locale l'API Jev ha restituito `SI`, `NO` e `VERIFICA` sui tre esempi sintetici. I due test automatici sono passati. Sol è stato testato con risposte simulate perché mancava la chiave OpenAI durante quella verifica.

## Cosa portare nella prossima sessione

Apri la prossima sessione nella cartella del backend oppure indica dove clonare il repository e quale branch o commit è in produzione. Se puoi condividere solo alcuni file, includi soprattutto il punto d'ingresso del job, il classificatore attuale, l'export CSV, i test pertinenti, il manifest delle dipendenze con il suo lockfile e la configurazione di deploy con i nomi delle variabili, senza valori segreti.

Da questo progetto porta questo documento, [LinkReaper - AI POWERED.py](LinkReaper%20-%20%20AI%20POWERED.py) e [test_workflow.py](test_workflow.py). Il blocco `SOL_RULES` e la domanda `JEV_QUESTION` nello script sono il riferimento per i testi. La specifica [flusso_classificazione_jev.md](flusso_classificazione_jev.md) resta utile per il diagramma e usa il nome originario della colonna. Per il deploy vale il nome concordato dopo, `controlla?`. Condividi solo configurazioni di esempio con valori fittizi.

La cartella `.git` di questo progetto serve soltanto se vuoi consultare lo storico locale nella nuova sessione. Per trasferire le modifiche basta anche un diff testuale di riferimento. Mantieni il repository del backend con la propria cronologia.

| Commit locale | Contenuto |
| --- | --- |
| `ffa3659` | Classificatore originale e specifica |
| `92138ca` | Cascata Jev e Sol, lettura su richiesta e colonna CSV |
| `4b825d1` | Validazione delle destinazioni, gestione dei campi mancanti e test |
| `337a300` | Lettura della chiave Jev da `credential.json` |

Per vedere l'intera modifica al codice, esegui questo comando nel repository locale.

```powershell
git diff ffa3659..337a300 -- "LinkReaper -  AI POWERED.py" "test_workflow.py" ".gitignore"
```
