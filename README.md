# B2B Pre-Send Hold & Triage (Email Suppression Gate)

> **English summary (full README in Italian below)** · [Open the live tester](https://errer441122.github.io/b2b-presend-suppression-gate/?lang=en) · *Split out from [`ecommerce-cx-analytics`](https://github.com/errer441122/ecommerce-cx-analytics) so the B2B n8n operational gate and the Olist CX statistical analysis each have their own focused repository.*
> - **Problem:** Before a B2B email send, marketing cannot see whether a contact's company has an open complaint, a late ERP order, or a revoked consent sitting in separate tools.
> - **How it works:** An importable n8n workflow (plus a zero-install browser tester) runs 8 rules across four exports (recipients, consents, support tickets, ERP orders) and splits the list into *Send*, *Hold* (whole company by VAT/domain) and *Ask a person* — never emailing customers or editing CRM records.
> - **AI guardrail & verification:** Local/OpenAI-compatible AI reads only uncategorised open tickets and **can only hold, never pass**. Verified on 48 dirty edge cases, 90 unit tests, 3,000 randomized 16-recipient sends (48,000 recipients), and n8n 2.48.7 test runs.

**Problema.** La newsletter parte alle 11. Chi la prepara non vede che un cliente in lista ha un reclamo aperto, uno aspetta un ordine in ritardo e uno ha ritirato il permesso: sono tre programmi diversi.

**Entra.** Quattro file: destinatari, permessi, ticket dell'assistenza, ordini del gestionale.

**Succede.** Otto regole: sette fisse (con indicizzazione `O(1)` dei permessi per email), e una in cui l'AI legge i ticket aperti senza categoria. Può fermare qualcuno, non può far passare nessuno.

**Esce.** Tre liste: *Invia*, *Ferma* (motivo, fino a quando, chi decide), *Da decidere* (una domanda precisa per una persona). Ai clienti non parte nessuna email e non si modifica nessun dato.

[![La pagina: cambi un dato e vedi chi si sposta da una lista all'altra](assets/pagina.png)](https://errer441122.github.io/b2b-presend-suppression-gate/)

**[Provalo nel browser](https://errer441122.github.io/b2b-presend-suppression-gate/)** · [Workflow n8n](workflows/prima-dell-invio.n8n.json) · [Le regole, a parole](docs/regole.md) · [Analisi CX Olist (repo separato)](https://github.com/errer441122/ecommerce-cx-analytics)

> **Dati inventati**: 48 destinatari, ognuno un caso sporco. La lettura dell'AI e il workflow n8n sono stati eseguiti davvero (con nodi di trigger/email sostituiti nei test locali, vedi `prove/n8n-2026-11-25.md`). In un'azienda non è ancora stato usato.

## Le otto regole

| Regola | Cosa succede |
| --- | --- |
| **R1 File** | Un file manca, è vuoto o non è di oggi o di ieri: non passa nessuno |
| **R2 Indirizzo** | Non valido, collega o doppione: fermo |
| **R3 Permesso** | Serve un sì con fonte e data. Un no ferma. Un sì rimesso a mano dopo un no lo decide una persona |
| **R4 Stessa azienda** | Partita IVA valida o dominio aziendale. Il solo nome non basta mai |
| **R5 Ordine** | In ritardo: ferma tutta l'azienda fino alla consegna. Consegnato in ritardo: altri 7 giorni |
| **R6 Ticket** | Reclamo aperto: ferma tutta l'azienda. Chiuso da poco: 7 giorni. Richiesta di catalogo: non ferma |
| **R7 Testo da leggere** | Ticket aperto senza categoria: lo legge l'AI. Se è un reclamo ferma, altrimenti propone e decide una persona |
| **R8 Decisione** | Un motivo basta per fermare. Con un dubbio decide una persona. Passa solo chi non ha né motivi né dubbi |

Il perché di ogni regola, e le stesse regole su HubSpot, Salesforce o un foglio: [`docs/regole.md`](docs/regole.md).

## Prove & CI

- **90 unit test (`tests/regole.test.mjs`)**: 48 casi sporchi + 42 test su file mancanti/vecchi, risposte AI malformate/prompt-injection e parità 1:1 tra `docs/regole.js` e i nodi Code del workflow n8n.
- **Fuzz test (`tests/casuali.mjs`)**: 3.000 micro-invii casuali da 16 destinatari (48.000 destinatari totali) — 0 destinatari passati per errore con revoca, reclamo aperto o ordine in ritardo.
- **Valutazione AI su 30 testi difficili (`ai/risultati.json`, `qwen3.5:4b`)**: 12/14 reclami fermati subito, 2/14 passati a revisione umana, 10/10 domande classificate correttamente, 0 falsi blocchi, 0 passati senza revisione.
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
