# Classi e Responsabilità

Tutte le classi appartengono al package `it.unicam.cs.mpgc.rpg126114`.

## `model.anima`

| Classe               | Responsabilità                                                                                                                |
| -------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| `Anima` _(astratta)_ | Identità e stato morale di un'anima; fissa il contratto di uguaglianza (nome + anno di morte) con `equals`/`hashCode` `final` |
| `AnimaComune`        | Un'anima qualunque, presentazione ordinaria                                                                                   |
| `AnimaIllustre`      | Anima con titolo onorifico; si presenta in pompa magna e attira lettere di raccomandazione                                    |
| `AnimaErrante`       | Anima dalla memoria consumata: ricorda al più una dichiarazione                                                               |
| `Peccato`            | Oggetto valore: una colpa con gravità in scala 1–10 e soglia "capitale"                                                       |
| `Virtu`              | Oggetto valore: un merito in scala 1–10                                                                                       |

## `model.documenti`

| Classe                       | Responsabilità                                                                                           |
| ---------------------------- | -------------------------------------------------------------------------------------------------------- |
| `Documento` _(astratta)_     | Intestazione e attendibilità comuni a ogni documento                                                     |
| `FedinaKarmica`              | Documento d'ufficio (sempre attendibile) con virtù e peccati registrati e il bilancio karmico risultante |
| `Testamento`                 | Ultime volontà con anno di redazione (un anno postumo è una contraddizione)                              |
| `Confessione`                | Peccati ammessi dall'anima; sa dire quali peccati omette                                                 |
| `LetteraRaccomandazione`     | Firma e peso di una raccomandazione, autentica o contraffatta                                            |
| `Fascicolo`                  | Raccoglie anima e documenti; ricerca tipizzata `trova(Class)`; valida la completezza                     |
| `PraticaMalformataException` | Segnala un fascicolo non valido per il giudizio                                                          |

## `model.regole`

| Classe                              | Responsabilità                                                                                                                       |
| ----------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| `Regola` _(interfaccia funzionale)_ | Contratto di un criterio di giudizio: esamina un fascicolo e produce un esito se applicabile — è il punto di estensione del progetto |
| `Esito`                             | Oggetto valore: destinazione suggerita, peso (con i livelli nominati indizio/forte/determinante) e motivazione a verbale             |
| `Verbale`                           | Oggetto valore: destinazione prevista e motivazioni, prodotti da un'unica valutazione delle regole                                   |
| `RegolaBilancioKarmico`             | Confronta il bilancio virtù−peccati con le soglie di beatitudine e dannazione                                                        |
| `RegolaContraddizioni`              | Condanna testamenti postumi e peccati capitali taciuti in confessione                                                                |
| `RegolaRaccomandazione`             | Pesa le firme autentiche verso il Paradiso, punisce quelle contraffatte                                                              |
| `RegolaAnzianita`                   | Smista al Limbo le anime morte prima dell'anno limite                                                                                |
| `RegolaPentimento`                  | Premia con il Purgatorio le confessioni complete                                                                                     |
| `Regolamento`                       | Combina gli esiti delle regole attive: vince il peso totale, a parità la destinazione più severa                                     |

## `model.verdetti`

| Classe                  | Responsabilità                                                      |
| ----------------------- | ------------------------------------------------------------------- |
| `Destinazione` _(enum)_ | Le quattro destinazioni, in ordine di severità crescente            |
| `Timbro` _(enum)_       | I timbri con moltiplicatore di karma e livello di sblocco           |
| `Verdetto`              | Oggetto valore: anima, destinazione, timbro e giornata del giudizio |

## `model.carriera`

| Classe          | Responsabilità                                                                                                                 |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| `Funzionario`   | Karma, livello, promozioni e statistiche potenziabili (Intuito, Pazienza); soglia di licenziamento e timbri disponibili        |
| `ArchivioAnime` | Custodisce le anime giudicate in un `HashSet` (anti-impostori), i verdetti, le ricerche per nome e i conteggi per destinazione |
| `Giornata`      | Stato di una giornata: regolamento in vigore, casi previsti, verdetti e casi chiusi senza verdetto                             |
| `Partita`       | Radice dello stato persistente: Funzionario, archivio e giornata corrente                                                      |

## `engine`

| Classe                  | Responsabilità                                                                                                                              |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| `GeneratoreAnime`       | Distribuisce le anime dal pool senza ripetere le giudicate; inserisce impostori con probabilità configurabile; prepara il lotto giornaliero |
| `GeneratoreFascicoli`   | Compone i fascicoli seminando documenti accessori e contraddizioni                                                                          |
| `CodaArrivi`            | Produttore-consumatore: consegna il lotto su un thread dedicato tramite `BlockingQueue`                                                     |
| `ValutatoreVerdetti`    | Confronta il verdetto con il regolamento e calcola il karma (Intuito e timbro inclusi)                                                      |
| `EsitoValutazione`      | Oggetto valore: esito del confronto con karma e motivazioni                                                                                 |
| `CalendarioRegolamenti` | Stabilisce quali regole entrano in vigore in ogni giornata: la configurazione del regolamento, separata dall'orchestrazione                 |
| `GiornataService`       | Orchestratore della giornata: pratiche, colloqui, denunce, verdetti e chiusura con report, col regolamento chiesto al calendario            |
| `ReportGiornata`        | Rendiconto statistico della giornata calcolato con gli stream                                                                               |

## `persistence`

| Classe                              | Responsabilità                                                                           |
| ----------------------------------- | ---------------------------------------------------------------------------------------- |
| `RepositoryPartita` _(interfaccia)_ | Contratto di salvataggio/caricamento della carriera                                      |
| `GsonRepositoryPartita`             | Implementazione su file JSON con scritture bufferizzate                                  |
| `adapter.AnimaAdapter`              | Serializzatore/deserializzatore Gson con discriminatore di tipo per la gerarchia `Anima` |
| `CaricatorePool`                    | Carica il pool delle anime dalle risorse del progetto                                    |
| `PersistenzaException`              | Errore di persistenza con causa tecnica incapsulata                                      |

## `gui` e `gui.controller`

| Classe                 | Responsabilità                                                                                        |
| ---------------------- | ----------------------------------------------------------------------------------------------------- |
| `PraticheInfernaliApp` | Entry point JavaFX; unico punto che compone le implementazioni concrete                               |
| `ContestoGioco`        | Facciata per i controller: crea/carica la partita, costruisce il servizio, coordina i salvataggi      |
| `SceneRouter`          | Navigazione tra le scene FXML; inietta le dipendenze nei controller                                   |
| `MenuController`       | Nuova carriera, caricamento, uscita                                                                   |
| `ScrivaniaController`  | Presenta fascicolo e coda, raccoglie colloqui/denunce/verdetti; rientra nel thread JavaFX agli arrivi |
| `ReportController`     | Mostra il rendiconto e fa spendere i punti abilità                                                    |
| `ArchivioController`   | Ricerca e consultazione dei verdetti di carriera, dal rendiconto o dalla scrivania                    |
| `ManualeController`    | La guida in gioco: turno, procedure e carriera, con i numeri presi dalle costanti del motore          |
