# Organizzazione dei dati e Persistenza

La persistenza usa **Gson** su file JSON, come visto a lezione, con due
flussi distinti e ben separati.

## 1. Contenuti di gioco (sola lettura)

Il pool delle anime vive in `app/src/main/resources/data/anime.json` e
viene letto da `CaricatorePool` con uno stream dalle risorse del progetto.
**Aggiungere anime al gioco non richiede di toccare il codice**: basta
estendere il JSON.

Formato di un'anima:

```json
{
  "tipo": "illustre",
  "dati": {
    "nome": "Goffredo dei Brivido",
    "annoMorte": 1789,
    "titolo": "Marchese",
    "peccati": [{ "descrizione": "Tradimento del casato", "gravita": 9 }],
    "virtu": [{ "descrizione": "Mecenate di pittori", "merito": 5 }],
    "dichiarazioni": [
      "Un Marchese non tradisce: ricolloca le proprie fedelta'."
    ]
  }
}
```

## 2. Salvataggio della carriera (lettura/scrittura)

`GsonRepositoryPartita` serializza l'intera `Partita` (Funzionario,
archivio dei verdetti, giornata corrente) in:

```
~/.pratiche-infernali/salvataggio.json
```

- scritture **bufferizzate** (`BufferedWriter`) e pretty printing;
- il salvataggio avviene **a fine giornata** e quando si spendono punti
  abilità: lo stato a metà giornata è volutamente effimero (un
  licenziamento riporta all'ultimo salvataggio);
- gli errori di I/O o di parsing sono incapsulati in
  `PersistenzaException` con un messaggio chiaro: l'applicazione li mostra
  in un avviso e non termina mai in modo anomalo.

## Il problema del polimorfismo e l'adapter

Gson da solo non sa quale sottoclasse istanziare quando incontra un campo
dichiarato `Anima`. `AnimaAdapter` (registrato con
`GsonBuilder.registerTypeAdapter`) risolve il problema scrivendo un
discriminatore accanto ai dati:

```json
{ "tipo": "errante", "dati": { ... } }
```

In lettura il discriminatore seleziona la classe concreta
(`AnimaComune`, `AnimaIllustre`, `AnimaErrante`); un tipo sconosciuto
produce un errore esplicito. È lo stesso schema dei serializzatori
personalizzati (`JsonSerializer`/`JsonDeserializer`) visti a lezione.

Un test di round-trip garantisce che dopo salva→carica i sottotipi siano
preservati e che il contratto `equals`/`hashCode` continui a funzionare
(quindi anche l'anti-impostori sopravvive al riavvio).

## Cosa NON viene salvato, e perché

La giornata in corso (coda degli arrivi, pratica aperta, colloqui rimasti)
è stato di sessione: ricostruirla a metà avrebbe richiesto di serializzare
anche lo stato del thread produttore. La scelta — documentata e discussa —
è salvare nei **punti di quiete** (fine giornata), dove lo stato è
interamente descritto dalla `Partita`.
