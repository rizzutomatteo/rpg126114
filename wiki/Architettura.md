# Architettura

## Livelli

Il progetto è organizzato in quattro livelli con dipendenze in una sola
direzione (dall'alto verso il basso):

```
gui  (JavaFX: App, SceneRouter, ContestoGioco, controller FXML)
 │
engine  (GiornataService, generatori, CodaArrivi, valutatore, report)
 │
model  (anima, documenti, regole, verdetti, carriera)
 │
persistence  (RepositoryPartita + implementazione Gson, CaricatorePool)
```

- il **model** è dominio puro: nessun import JavaFX o Gson, quindi è
  interamente testabile e riusabile;
- l'**engine** orchestra il model e non conosce la GUI;
- la **persistence** è dietro l'interfaccia `RepositoryPartita`: il resto
  dell'applicazione non sa che il salvataggio è un file JSON;
- la **gui** dipende da engine e model solo attraverso la facciata
  `ContestoGioco` e il `GiornataService`.

## MVC

L'interfaccia segue il pattern **Model-View-Controller** visto a lezione:

| Ruolo      | Dove                                                          |
| ---------- | ------------------------------------------------------------- |
| Model      | `model.*` + `engine.*` (stato e logica, ignari della GUI)     |
| View       | i file FXML in `resources/fxml/` + `css/application.css`      |
| Controller | `gui.controller.*` (traducono eventi in chiamate al servizio) |

I controller **non contengono logica di gioco**: ogni decisione (karma,
regole, impostori, chiusura giornata) vive nell'engine. I controller
ricevono le dipendenze dal costruttore tramite la controller-factory del
`SceneRouter`: niente stato globale.

## Flusso di una giornata

```
avviaGiornata()
  ├─ CalendarioRegolamenti.regolamentoPer(n)   regole progressive
  ├─ GeneratoreAnime.prossime(k)      lotto del giorno, niente doppioni
  └─ CodaArrivi.avvia(lotto)          thread produttore "coda-arrivi"
        ⇣ (primo arrivo ~1,5 s, poi ogni 18–32 s con jitter)
prossimaPratica()  ←──────────────── la GUI preleva quando arriva
  └─ GeneratoreFascicoli.componi()    fedina + documenti (e trappole)
[colloquio() | denunciaImpostore() | emettiVerdetto(dest, timbro)]
  └─ ValutatoreVerdetti.valuta()      confronto con il regolamento
  └─ Funzionario.aggiungiKarma()      promozioni automatiche
  └─ ArchivioAnime.registra()         HashSet anti-impostori
chiudiGiornata()
  ├─ CodaArrivi.ferma()               shutdown ordinato del thread
  ├─ ReportGiornata                   statistiche via stream
  └─ salvataggio automatico (Gson)
```

## Concorrenza

Gli arrivi sono un classico **produttore-consumatore**:

- il lotto della giornata viene **generato prima** di avviare il thread:
  il produttore possiede i propri dati e non condivide stato mutabile con
  il resto dell'applicazione (il modo più sicuro di gestire lo stato
  condiviso è non condividerlo);
- lo scambio avviene solo tramite una `LinkedBlockingQueue` (thread-safe);
- il flag di attività è `volatile` perché letto e scritto da thread diversi;
- il ritmo è "da sportello": primo arrivo rapido, i successivi con attesa
  casuale in un intervallo configurabile (`Random` iniettato nel
  costruttore, come nei generatori, per test riproducibili);
- `ferma()` fa shutdown dell'`ExecutorService` e **attende la
  terminazione**, così la coda è riavviabile in sicurezza il giorno dopo;
- la GUI viene avvisata degli arrivi dal thread produttore e rientra nel
  thread JavaFX con `Platform.runLater`, rispettando la regola per cui
  solo il thread dell'interfaccia può toccare i nodi.

## Principi SOLID nel progetto

| Principio                 | Dove si vede                                                                                                                                                                                                      |
| ------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **S**ingle Responsibility | ogni classe della tabella in [[Classi-e-Responsabilita]] ha una sola ragione di cambiamento (es. `ReportGiornata` calcola, `GsonRepositoryPartita` salva, `ScrivaniaController` presenta)                         |
| **O**pen/Closed           | nuove regole, documenti o anime si aggiungono senza modificare il motore (vedi [[Meccanismi-di-Estensione]])                                                                                                      |
| **L**iskov                | i sottotipi di `Anima` variano presentazione e memoria ma non possono alterare l'identità (`equals`/`hashCode` sono `final` nella classe base)                                                                    |
| **I**nterface Segregation | interfacce minime: `Regola` (un metodo astratto), `RepositoryPartita` (tre metodi)                                                                                                                                |
| **D**ependency Inversion  | `Regolamento` dipende da `Regola`, `ContestoGioco` da `RepositoryPartita`, `GiornataService` riceve tutti i collaboratori dal costruttore; le implementazioni concrete sono scelte solo in `PraticheInfernaliApp` |
