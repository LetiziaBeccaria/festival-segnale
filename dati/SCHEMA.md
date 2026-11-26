1. Entità: Evento e Sede.
2. Campi di ciascuna entità, con tipo ed esempio: sono quelli dei due JSON che hai completato.
3. Chiave primaria di ciascuna entità: `id` numerico, univoco nell’entità e stabile.
4. Relazione: una sede può ospitare più eventi; ogni evento si svolge in una sede. `Evento.sede_id` fa riferimento a `Sede.id`.
5. Quantità: sei eventi e tre sedi.
6. Chi aggiorna i dati e come: modifica dei file nella repository e pubblicazione.
7. Che cosa mostra la pagina.

# Schema dei dati

```mermaid
erDiagram
    SEDE ||--o{ EVENTO : ospita

    SEDE {s
        INT id PK
        STRING nome
        STRING indirizzo
    }

    EVENTO {
        INT id PK
        STRING titolo
        DATE data
        TIME orario
        STRING categoria
        STRING descrizione
        STRING immagine
        STRING immagine_alt
        INT sede_id FK
    }

    ## Fonte e aggiornamento dei dati

    Gli eventi e le sedi del sito sono letti dalle schede `eventi` e `sedi` di un foglio Google pubblicato sul web in formato CSV. Per aggiornare questi dati si modifica il foglio Google; non occorre cambiare i file JSON nella repository né fare un commit.

    I file `eventi.json` e `sedi.json` nella cartella `dati/` restano copie di riferimento: il Programma non li legge.

    Il foglio pubblicato è leggibile da chiunque abbia il relativo indirizzo. Inserire soltanto dati pubblici, adatti a comparire su un cartellone.
