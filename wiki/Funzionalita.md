# Funzionalità

## Menu principale

- **Nuova carriera**: chiede il nome del Funzionario e inizia dalla giornata 1.
- **Manuale del Funzionario**: la guida in gioco che spiega turno,
  fascicolo, colloqui, impostori, timbri, carriera e salvataggio, con i
  numeri presi dalle costanti del motore.
- **Riprendi carriera**: ricarica l'ultima carriera salvata; sotto il
  pulsante compare l'anteprima del salvataggio (Funzionario, giornata,
  anime giudicate). Il pulsante è
  disabilitato se non esiste un salvataggio).
- **Esci**.

## La scrivania (schermata principale)

È lo sportello dove si svolge il gioco.

- **Regolamento sempre visibile**: il pannello "Regolamento del giorno"
  mostra in ogni momento le regole in vigore, ciascuna con la sua
  spiegazione e i suoi parametri, più i timbri disponibili con i
  moltiplicatori: il Funzionario sa sempre con quali criteri sta
  giudicando. All'apertura di ogni giornata una **Circolare di servizio**
  annuncia la regola che entra in vigore.
- **Arrivi in tempo reale**: le anime della giornata non sono tutte
  disponibili subito; il primo arrivo è quasi immediato, i successivi
  giungono a intervalli irregolari (18–32 secondi), consegnati da
  un thread dedicato, mentre il giocatore lavora. Ogni arrivo è segnalato
  da un avviso nella barra di stato e dal contatore della coda. Se lo
  sportello è vuoto la schermata entra in stato di attesa e si riattiva da
  sola al primo arrivo.
- **Fascicolo**: l'elenco dei documenti della pratica. La **Fedina
  Karmica** — sempre presente — è il casellario morale completo: virtù
  registrate, peccati registrati e bilancio karmico risultante, così il
  giocatore può confrontarlo con le soglie del regolamento. Seguono gli
  eventuali Testamento, Confessione e Lettera di Raccomandazione; i
  sole Lettere di Raccomandazione possono avere firme contraffatte,
  segnalate come _fonte dubbia_.
  Selezionando un documento se ne legge il contenuto.
- **Colloquio**: il Funzionario può concedere colloqui all'anima per
  ottenere dichiarazioni aggiuntive. I colloqui giornalieri sono limitati
  dalla statistica **Pazienza**.
- **Denuncia impostore**: l'archivio ricorda ogni anima già giudicata; se
  la stessa persona si ripresenta, denunciarla frutta karma. Una denuncia
  infondata invece costa cara.
- **Verdetto**: scelta della destinazione (Paradiso, Purgatorio, Limbo,
  Inferno) e del **timbro**. I timbri di livello superiore moltiplicano il
  karma del verdetto, nel bene e nel male.
- **Riscontro immediato**: dopo ogni verdetto il gioco mostra la
  destinazione prevista dal regolamento e le motivazioni a verbale di ogni
  regola applicabile: si impara il regolamento giocando.

## Il regolamento progressivo

Ogni giornata introduce un criterio di giudizio in più:

| Giornata | Regola che entra in vigore                                            |
| -------- | --------------------------------------------------------------------- |
| 1        | Bilancio Karmico (virtù contro peccati, con soglie)                   |
| 2        | Contraddizioni (testamenti postumi, peccati capitali taciuti)         |
| 3        | Raccomandazione (le firme autentiche aiutano, quelle false aggravano) |
| 4        | Anzianità (le anime morte prima del 1700 spettano al Limbo)           |
| 5        | Pentimento (chi confessa tutto merita il Purgatorio)                  |

## Trasparenza verso il giocatore

Il giocatore sa sempre che cosa sta facendo:

- la **barra di stato** mostra il karma con la soglia della prossima
  promozione (e quella di licenziamento quando il karma è negativo) e il
  livello con Intuito e Pazienza correnti;
- lo **sportello** intesta ogni pratica con nome e anno di morte
  dell'anima — la stessa identità anagrafica usata dall'archivio, utile
  per la regola dell'anzianità, i testamenti postumi e la caccia agli
  impostori — e le lettere dichiarano l'influenza del firmatario;
- il pannello del regolamento elenca le regole **dalla più recente**,
  ciascuna con una spiegazione breve, e ricorda la regola di decisione
  (vince la regola più recente che si applica) e le procedure d'ufficio
  (denunce, impostori, anime erranti);
- le **motivazioni a verbale** indicano per ogni regola applicabile cosa
  ha rilevato e quale ha deciso;
- le **promozioni a metà giornata** sono annunciate, con i timbri
  appena sbloccati;
- ogni schermata di rendiconto conferma il **salvataggio automatico** e
  quante **anime restano negli archivi**; chiudere la finestra a
  giornata in corso chiede conferma perché i progressi andrebbero persi.

## Rendiconto di fine giornata

Statistiche calcolate sugli esiti della giornata: casi chiusi, percentuale
di verdetti conformi, karma maturato e smistamenti per destinazione, più
la circolare con la regola che entra in vigore domani e il conto delle
anime rimaste negli archivi. Qui si spendono i **punti abilità**
guadagnati con le promozioni (ogni 50 karma), spiegati a schermo:

- **Intuito**: premio karma extra sui verdetti corretti;
- **Pazienza**: un colloquio in più al giorno.

La chiusura della giornata **salva automaticamente** la carriera (e la
schermata lo conferma).

## Archivio

Consultazione di tutti i verdetti emessi in carriera con **ricerca per
nome** istantanea e conteggio degli smistamenti per destinazione.
Raggiungibile dal rendiconto e **anche dalla scrivania** durante il
giudizio — utile quando un nome suona familiare e si sospetta un
impostore.

## Fine carriera

- **Licenziamento**: karma sotto la soglia (−50). La carriera riprende
  dall'ultimo salvataggio.
- **Pensionamento con onore**: il pool delle anime è esaurito; non c'è più
  nessuno da giudicare.
