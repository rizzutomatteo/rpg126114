# Pratiche Infernali

> _Ufficio Smistamento Anime — Sportello Unico del Purgatorio_

**Pratiche Infernali** è un gioco di ruolo "burocratico" sviluppato in Java
per il corso di **Metodologie di Programmazione / Modellazione e Gestione
della Conoscenza** (UNICAM, A.A. 2025/26).

Il giocatore veste il ruolo di un **Funzionario del Purgatorio**: ogni
giornata lavorativa le anime arrivano in coda allo sportello, ognuna con il
suo fascicolo di documenti (non sempre attendibili, non sempre coerenti).
Applicando il **regolamento del giorno** — che si arricchisce di regole con
il passare delle giornate — il Funzionario decide il destino di ciascuna:
Paradiso, Purgatorio, Limbo o Inferno. Verdetti conformi al regolamento
fruttano karma, promozioni e timbri sempre più potenti; verdetti sbagliati
avvicinano il licenziamento.

Il gioco però **non è il fine: è il contesto**. Questo progetto usa lo
scenario RPG per mostrare un sistema software progettato secondo i principi
e gli strumenti del corso: OOP, SOLID, collezioni, stream, eccezioni,
concorrenza, persistenza con Gson, JUnit, Gradle e Git.

## Indice della Wiki

| Pagina                       | Contenuto                                             |
| ---------------------------- | ----------------------------------------------------- |
| [[Funzionalita]]             | Cosa fa il gioco, schermata per schermata             |
| [[Architettura]]             | Livelli, MVC e flusso di una giornata                 |
| [[Classi-e-Responsabilita]]  | Ogni classe e interfaccia con la sua responsabilità   |
| [[Dati-e-Persistenza]]       | Organizzazione dei dati e salvataggio JSON            |
| [[Meccanismi-di-Estensione]] | Come si aggiungono nuove funzionalità                 |
| [[Testing]]                  | Strategia e copertura dei test                        |
| [[Dichiarazione-AI]]         | Dichiarazione dettagliata sull'uso di strumenti di AI |

## Esecuzione

```bash
./gradlew build   # compilazione e test
./gradlew run     # avvio dell'applicazione
```

Non serve installare nulla a parte un JDK 17 o superiore per avviare il
wrapper: la toolchain Gradle scarica da sola il JDK richiesto dal progetto.
