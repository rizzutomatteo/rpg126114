# Dichiarazione dettagliata sull'uso di strumenti di AI

Come previsto dalla specifica del progetto, questa pagina dichiara nel
dettaglio quali strumenti di intelligenza artificiale sono stati usati e
con quale scopo.

## Strumento

- **Claude (Anthropic)**, usato tramite l'ambiente **Claude Code**.

## Scopi e ambiti di utilizzo

| Ambito          | Uso dell'AI                                                                                                                                                                                                   |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Ideazione       | Brainstorming sul concept del gioco e scelta dell'idea ("Pratiche Infernali") in funzione dei contenuti del corso; analisi delle slide e del materiale del corso per allineare il progetto a quanto insegnato |
| Progettazione   | Definizione dell'architettura a livelli, del pattern MVC, delle responsabilità delle classi e dei punti di estensione                                                                                         |
| Implementazione | Generazione del codice Java (model, engine, persistenza, GUI JavaFX) e dei file FXML/CSS, in sessioni iterative con compilazione e test a ogni passo                                                          |
| Test            | Scrittura dei test JUnit; un difetto reale (un `NullPointerException` da `List.of().contains(null)` nella validazione del `Regolamento`) è stato individuato dai test ed è stato corretto                     |
| Contenuti       | Scrittura del pool delle anime (`anime.json`) e dei testi di gioco                                                                                                                                            |
| Documentazione  | Stesura del README, di questa Wiki e dei messaggi di commit                                                                                                                                                   |

## Supervisione dello studente

Lo studente ha definito i requisiti e i vincoli (coerenza con la traccia e
con i contenuti del corso), ha guidato le scelte di design ad alto livello,
ha eseguito build, test e l'applicazione in locale e ha rivisto e studiato
il codice prodotto, di cui si assume la responsabilità in sede di
discussione.

## Verificabilità

Ogni componente è coperto da test eseguibili con `./gradlew test`; il
progetto compila ed esegue con i soli comandi richiesti dalla consegna.
