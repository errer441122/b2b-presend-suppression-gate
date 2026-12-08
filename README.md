# B2B Pre-Send Hold & Triage (Email Suppression Gate)

> **English summary (full README in Italian below)** · [Open the live tester](https://errer441122.github.io/b2b-presend-suppression-gate/?lang=en) · *Split out from [`ecommerce-cx-analytics`](https://github.com/errer441122/ecommerce-cx-analytics) so the B2B n8n operational gate and the Olist CX statistical analysis each have their own focused repository.*
> - **Problem:** Before a B2B email send, marketing cannot see whether a contact's company has an open complaint, a late ERP order, or a revoked consent sitting in separate tools.
> - **How it works:** An importable n8n workflow (plus a zero-install browser tester) runs 8 rules across four exports (recipients, consents, support tickets, ERP orders) and splits the list into *Send*, *Hold* (whole company by VAT/domain) and *Ask a person* — never emailing customers or editing CRM records.
> - **AI guardrail & verification:** Local or OpenAI-compatible AI reads only uncategorised open tickets, extracts structured triage metadata (`tipo`, `reparto` owner team, `urgenza`, verbatim `prova`), and **can only hold, never pass**. Verified on 48 dirty edge cases, 92 unit tests, 3,000 randomized 16-recipient sends (48,000 recipients), 30 hard multilingual tickets with ground-truth labels evaluated on both `qwen3.5:4b` and cloud `gpt-4o-mini` (`reparto`: 28/30, `urgenza`: 28/30), and n8n 2.48.7 runs.

**Problema.** La newsletter parte alle 11. Chi la prepara non vede che un cliente in lista ha un reclamo aperto, uno aspetta un ordine in ritardo e uno ha ritirato il permesso: sono tre programmi diversi.

**Entra.** Quattro file: destinatari, permessi, ticket dell'assistenza, ordini del gestionale.

**Succede.** Otto regole: sette fisse (con indicizzazione `O(1)` dei permessi per email), e una in cui l'AI legge i ticket aperti senza categoria. Può fermare qualcuno, non può far passare nessuno.

**Esce.** Tre liste: *Invia*, *Ferma* (motivo, fino a quando, chi decide), *Da decidere* (una domanda precisa per una persona). Ai clienti non parte nessuna email e non si modifica nessun dato.

[![La pagina: cambi un dato e vedi chi si sposta da una lista all'altra](assets/pagina.png)](https://errer441122.github.io/b2b-presend-suppression-gate/)

**[Provalo nel browser](https://errer441122.github.io/b2b-presend-suppression-gate/)** · [Workflow n8n](workflows/prima-dell-invio.n8n.json) · [Le regole, a parole](docs/regole.md) · [Analisi CX Olist (repo separato)](https://github.com/errer441122/ecommerce-cx-analytics)

> **Dati inventati e perimetro volutamente stretto:** i 48 destinatari e i 30 ticket sono casi simulati (pubblicare email, P.IVA e reclami reali di clienti violerebbe il GDPR art. 5/6). La lettura AI è ristretta di proposito ai soli ticket aperti senza categoria — classificando tipo, **reparto destinatario** (`assistenza`, `amministrazione`, `commerciale`, `privacy / DPO`), **urgenza** e citazione letterale — perché 7 controlli su 8 hanno una sola risposta deterministica e nei processi B2B governati l'AI non deve mai approvare un invio da sola. In un'azienda non è ancora stato usato.

## Le otto regole

| Regola | Cosa succede |
| --- | --- |
| **R1 File** | Un file manca, è vuoto o non è di oggi o di ieri: non passa nessuno |
| **R2 Indirizzo** | Non valido, collega o doppione: fermo |
| **R3 Permesso** | Serve un sì con fonte e data. Un no ferma. Un sì rimesso a mano dopo un no lo decide una persona |
| **R4 Stessa azienda** | Partita IVA valida o dominio aziendale. Il solo nome non basta mai |
| **R5 Ordine** | In ritardo: ferma tutta l'azienda fino alla consegna. Consegnato in ritardo: altri 7 giorni |
| **R6 Ticket** | Reclamo aperto: ferma tutta l'azienda. Chiuso da poco: 7 giorni. Richiesta di catalogo: non ferma |
| **R7 Testo da leggere** | Ticket aperto senza categoria: l'AI estrae tipo, reparto (`assistenza` / `amministrazione` / `commerciale` / `privacy / DPO`), urgenza e prova testuale. Se è reclamo ferma; altrimenti propone al reparto giusto e decide una persona |
| **R8 Decisione** | Un motivo basta per fermare. Con un dubbio decide una persona. Passa solo chi non ha né motivi né dubbi |

Il perché di ogni regola, e le stesse regole su HubSpot, Salesforce o un foglio: [`docs/regole.md`](docs/regole.md).

## Prove & CI

- **92 unit test (`tests/regole.test.mjs`)**: 48 casi sporchi + 44 test su file mancanti/vecchi, risposte AI malformate/prompt-injection, instradamento per reparto/urgenza con verifica rispetto ai valori attesi in `ai/casi.json` e parità 1:1 tra `docs/regole.js` e i nodi Code del workflow n8n.
- **Fuzz test (`tests/casuali.mjs`)**: 3.000 micro-invii casuali da 16 destinatari (48.000 destinatari totali) — 0 destinatari passati per errore con revoca, reclamo aperto o ordine in ritardo.
- **Valutazione AI su 30 testi difficili (IT/EN/DE, etichette attese in [`ai/casi.json`](ai/casi.json)) — locale vs cloud:**
  - `qwen3.5:4b` ([`ai/risultati.json`](ai/risultati.json)): 12/14 reclami fermati subito, 10/10 domande classificate correttamente, 0 falsi blocchi, 0 passati senza revisione.
  - `gpt-4o-mini` ([`ai/risultati-gpt4omini.json`](ai/risultati-gpt4omini.json), `2026-12-08`): 11/14 reclami fermati subito, 10/10 domande corrette, 0 falsi blocchi, 0 passati senza revisione (3 reclami sottili — inclusa contestazione fattura `AI-08` instradata ad `amministrazione` — intercettati dal guardrail umano).
  - **Accuratezza misurata su `reparto` e `urgenza` (`gpt-4o-mini`, n = 30):** **`reparto` 28/30 (93,3%)** — errori su `AI-11` (scheda tecnica) e `AI-17` (ritiro valvole), instradati a `commerciale` invece di `assistenza`; **`urgenza` 28/30 (93,3%)** — errori su `AI-26` (perdita olio + prompt injection) e `AI-28` (minaccia escalation acquisti), marcati `normale` invece di `alta`. *(Il reparto `privacy_gdpr` non compare nei 30 ticket ed è coperto negli unit test.)*
- **Evidenza empirica dietro due regole**:
  - Ordini in ritardo: su 95.639 recensioni reali Olist ([`ecommerce-cx-analytics`](https://github.com/errer441122/ecommerce-cx-analytics)), soddisfazione 82,7% in tempo vs 26,7% in ritardo.
  - Note di credito: analisi esplorativa in [`prove/nota-di-credito.md`](prove/nota-di-credito.md).

```bash
node --test tests/regole.test.mjs
node tests/casuali.mjs
node workflows/costruisci.mjs
```

## Licenza

MIT per il codice; dati di supporto UCI *Online Retail II* CC BY 4.0.
