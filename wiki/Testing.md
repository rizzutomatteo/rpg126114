# Testing

I test usano **JUnit (Jupiter)** ed eseguono con `./gradlew test` (inclusi
in `./gradlew build`). La logica di gioco è interamente nel model e
nell'engine, che non dipendono da JavaFX: si testa tutto senza interfaccia.

## Cosa è coperto

| Area                 | Test                                              | Cosa garantiscono                                                                                                                                                                         |
| -------------------- | ------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Identità delle anime | `AnimaTest`, `PeccatoTest`                        | Contratto `equals`/`hashCode` (riflessività, simmetria tra sottotipi, coerenza), duplicati riconosciuti da un `HashSet`, validazioni, liste non modificabili, memoria dell'`AnimaErrante` |
| Fascicoli            | `FascicoloTest`                                   | Completezza obbligatoria (fedina), `PraticaMalformataException`, ricerca tipizzata, confessioni reticenti                                                                                 |
| Regole               | `RegoleTest`                                      | Casi tabellari per ognuna delle cinque regole, regola espressa come lambda                                                                                                                |
| Regolamento          | `RegolamentoTest`                                 | Combinazione dei pesi, parità risolta per severità, default di smistamento, fascicoli malformati respinti                                                                                 |
| Carriera             | `CarrieraTest`, `ArchivioAnimeTest`               | Promozioni ogni 50 karma, punti abilità, licenziamento, timbri per livello, anti-impostori, ricerche e conteggi                                                                           |
| Valutazione          | `ValutatoreVerdettiTest`                          | Karma di verdetti corretti/sbagliati, moltiplicatore del timbro, premio dell'Intuito, verdetto su anima estranea rifiutato                                                                |
| Engine               | `GeneratoriTest`, `GiornataServiceTest`           | Generatori riproducibili (Random iniettato), lotto senza doppioni, flusso completo della giornata, impostori denunciati e non, operazioni fuori sequenza rifiutate, pensionamento         |
| Concorrenza          | `CodaArriviTest`                                  | Consegna integrale e in ordine, notifiche di arrivo, interruzione e riavvio sicuri, doppio avvio rifiutato                                                                                |
| Persistenza          | `GsonRepositoryPartitaTest`, `CaricatorePoolTest` | Round-trip completo, sottotipi preservati dall'adapter, `equals` dopo il caricamento, salvataggi corrotti segnalati, pool valido e vario                                                  |

## Scelte di testabilità

- **Casualità iniettata**: i generatori ricevono `Random` (e la
  probabilità degli impostori) dal costruttore; nei test un seme fisso o
  una probabilità 0/100 rende ogni scenario deterministico.
- **Tempo controllabile**: l'intervallo della coda degli arrivi è
  regolabile e nei test è azzerato; le attese usano scadenze generose per
  evitare instabilità.
- **File temporanei**: la persistenza è testata con `@TempDir`, mai sul
  salvataggio reale dell'utente.
- **GUI senza test automatici**: una scelta documentata — i controller non
  contengono logica (MVC), quindi il rapporto costo/beneficio dei test UI
  è sfavorevole. La GUI è stata verificata manualmente.
