# Schema dei dati

Il sito legge le sedi e gli eventi da Supabase. La pagina `info.html` mostra le sedi; `programma.html` mostra gli eventi.

## Tabelle

```mermaid
erDiagram
    SEDI ||--o{ EVENTI : ospita

    SEDI {
        INT8 id PK
        TEXT nome
        TEXT indirizzo
        TEXT luogo
        TEXT immagine
        TEXT immagine_alt
        FLOAT8 latitudine
        FLOAT8 longitudine
    }

    EVENTI {
        INT8 id PK
        TEXT titolo
        TEXT data
        TEXT orario
        TEXT categoria
        TEXT descrizione
        TEXT immagine
        TEXT immagine_alt
        INT8 sede_id FK
    }
```

`EVENTI.sede_id` fa riferimento a `SEDI.id`. Una sede può ospitare più eventi; ogni evento è associato a una sede.

## Esempi di formato

- `id`: numero intero univoco e stabile, per esempio `1`.
- `nome`, `titolo`, `indirizzo`, `luogo`, `categoria`, `descrizione`: testo.
- `data`: testo, per esempio nel formato `12 giugno`.
- `orario`: testo, per esempio `10:30`.
- `immagine` e `immagine_alt`: testo; il primo contiene il percorso dell’immagine, il secondo una descrizione dell’immagine.
- `latitudine` e `longitudine`: numeri decimali.

## Quantità dei dati

Il database contiene sei eventi e tre sedi.

## Accesso e aggiornamento

Le tabelle `sedi` ed `eventi` hanno la Row Level Security (RLS) attiva. Gli utenti possono leggere i dati (`SELECT`); non possono modificarli tramite il sito.

Per cambiare i dati, una persona autorizzata aggiorna le righe nelle tabelle Supabase. Il sito legge i dati aggiornati direttamente da Supabase.