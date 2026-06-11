# Meccanismi di Estensione

Il progetto è costruito per crescere senza modifiche al codice esistente
(Open/Closed). Questa pagina è una guida pratica, caso per caso.

## Aggiungere una regola di giudizio

Una regola è una classe che implementa `Regola` (interfaccia funzionale:
un metodo astratto più la descrizione). Esempio completo — "le anime morte
di lunedì meritano comprensione":

```java
public class RegolaDelLunedi implements Regola {

    @Override
    public Optional<Esito> valuta(Fascicolo fascicolo) {
        if (!eMortaDiLunedi(fascicolo.getAnima())) {
            return Optional.empty();
        }
        return Optional.of(new Esito(Destinazione.PURGATORIO, 1,
                "morire di lunedi' e' gia' una pena"));
    }

    @Override
    public String descrizione() {
        return "Regola del Lunedi'";
    }
}
```

Per attivarla basta aggiungerla nel `CalendarioRegolamenti`
alla giornata desiderata: comparendo in fondo alla lista sarà la più
recente e quindi prioritaria. **Nessun'altra classe va toccata**: il
`Regolamento` applica qualunque insieme di regole, la GUI mostra le
motivazioni di qualunque regola. Nei test, una regola si può esprimere
anche come lambda.

## Aggiungere un tipo di documento

Estendere `Documento` implementando `contenuto()`. Il `Fascicolo` lo
accoglie senza modifiche e la ricerca tipizzata `trova(Class)` funziona
subito; le regole che vogliono usarlo lo cercano con
`fascicolo.trova(NuovoDocumento.class)`. Per farlo comparire nelle
pratiche, si arricchisce `GeneratoreFascicoli`.

## Aggiungere anime al gioco

Solo dati: si estende `resources/data/anime.json` (formato in
[[Dati-e-Persistenza]]). Tipi disponibili: `comune`, `illustre` (richiede
`titolo`), `errante`.

## Aggiungere un sottotipo di anima

Estendere `Anima` (es. `AnimaGemella`): la presentazione e la memoria sono
i punti di variazione previsti; l'identità non è sovrascrivibile per
costruzione. Va poi registrata l'etichetta del nuovo tipo in
`AnimaAdapter` per la persistenza.

## Aggiungere destinazioni o timbri

`Destinazione` e `Timbro` sono enum: una nuova costante (es. `NIRVANA`, o
un timbro di livello 7) è subito riconosciuta da regolamento, valutatore,
archivio e report. Solo la scrivania FXML richiede il pulsante
corrispondente.

## Cambiare backend di persistenza

Tutto il programma dipende dall'interfaccia `RepositoryPartita` (tre
metodi). Un backend alternativo è una nuova implementazione:

- **XML**: `XmlRepositoryPartita` con i parser DOM/SAX visti a lezione
  (il tutorato ha svolto proprio l'esercizio di conversione JSON↔XML);
- **Database/JPA**: `JpaRepositoryPartita` con Hibernate e le entity
  annotate, come nelle slide su JPA — le chiavi primarie naturali di
  `Anima` (nome + anno) già rispettano i requisiti `equals`/`hashCode`
  delle entity.

L'unica riga da cambiare è la composizione in `PraticheInfernaliApp`.

## Nuove interfacce utente (requisito multi-dispositivo)

`model`, `engine` e `persistence` non hanno alcuna dipendenza da JavaFX:
una versione web, mobile o da terminale riusa tutto e sostituisce solo il
package `gui`. Il `GiornataService` è già l'API completa di gioco
(avvia/preleva/colloquio/denuncia/verdetto/chiudi) e la `CodaArrivi`
notifica gli arrivi a qualunque osservatore.
