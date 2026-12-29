# PhpMySqlGoogleMaps

[English](README.md) | **Italiano**

Mostra su una mappa di Google Maps i segnaposto letti da una tabella MySQL, con PHP che fa da tramite.

Segue la guida di Google "Using MySQL and PHP with Google Maps", con l'accesso al database riscritto con PDO. Il progetto è fatto di tre file PHP e di uno script SQL.

![Dal database ai segnaposto sulla mappa](docs/img/schema.png)

## Come funziona

1. La tabella `markers` del database `googlemaps` contiene un segnaposto per riga: nome, indirizzo, latitudine, longitudine e tipo (`restaurant` o `bar`).
2. `markers_xml.php` legge la tabella e la restituisce in XML, un elemento `marker` per riga.
3. `index.php` è la pagina con la mappa. Il suo JavaScript scarica `/markers_xml.php` e crea un segnaposto per ogni elemento.
4. Sulla mappa, centrata su Sydney, i ristoranti hanno l'etichetta **R** e i bar **B**. Cliccando un segnaposto si apre un riquadro con nome e indirizzo.

Con i dati di `markers.sql` la risposta di `markers_xml.php` ha questa forma:

```xml
<?xml version="1.0"?>
<markers>
  <marker id="1" name="Love.Fish" address="580 Darling Street, Rozelle, NSW" lat="-33.861034" lng="151.171936" type="restaurant"/>
  <marker id="2" name="Young Henrys" address="76 Wilford Street, Newtown, NSW" lat="-33.898113" lng="151.174469" type="bar"/>
  ...
</markers>
```

## Installazione

Servono PHP con l'estensione `pdo_mysql`, MySQL o MariaDB e una chiave delle API di Google Maps (Maps JavaScript API).

### 1. Database

`markers.sql` crea il database `googlemaps`, la tabella `markers` e otto segnaposto di esempio a Sydney, quattro ristoranti e quattro bar.

Lo script non contiene l'istruzione `USE googlemaps`: eseguito così com'è, crea la tabella nel database selezionato in quel momento, oppure si ferma se non ce n'è uno. Prima di eseguirlo, aggiungere questa riga subito dopo `CREATE DATABASE`:

```sql
USE `googlemaps`;
```

Poi:

```
mysql -u root < markers.sql
```

### 2. Collegamento al database

I dati di accesso sono in `phpsqlajax_dbinfo.php`. I valori presenti sono quelli di un'installazione locale: server `127.0.0.1`, utente `root`, password vuota. Vanno cambiati se il proprio database ne usa altri.

### 3. Chiave di Google Maps

In fondo a `index.php` sostituire `YOUR_API_KEY` con la propria chiave:

```html
<script async defer
    src="https://maps.googleapis.com/maps/api/js?key=YOUR_API_KEY&callback=initMap">
</script>
```

Senza una chiave valida la mappa non viene caricata.

### 4. Avvio

La pagina chiede i dati all'indirizzo `/markers_xml.php`, quindi il progetto deve stare nella radice del sito. Con il server incluso in PHP:

```
php -S localhost:8000
```

Poi aprire `http://localhost:8000/index.php`.

Se il progetto sta in una sottocartella, cambiare l'indirizzo passato a `downloadUrl` in `index.php`.

## Aggiungere segnaposto

Basta inserire righe nella tabella:

```sql
INSERT INTO markers (name, address, lat, lng, type)
VALUES ('Nome del locale', 'Indirizzo', -33.870000, 151.200000, 'bar');
```

Per un nuovo tipo, aggiungere la sua etichetta all'oggetto `customLabel` in `index.php`. I tipi senza etichetta compaiono con il segnaposto normale.

## Struttura

| File | Contenuto |
| --- | --- |
| `index.php` | Pagina con la mappa e il JavaScript che crea i segnaposto |
| `markers_xml.php` | Legge la tabella `markers` e la restituisce in XML |
| `phpsqlajax_dbinfo.php` | Collegamento al database con PDO |
| `markers.sql` | Database, tabella e dati di esempio (l'intestazione del file porta la data 23 gennaio 2018) |
| `favicon.ico` | Icona del sito |
| `nbproject/` | File del progetto NetBeans (PHP 5.6) |
| `docs/img/schema.png` | L'immagine mostrata sopra |

## Prove

Il progetto non è stato eseguito per scrivere questa documentazione: sul computer usato mancavano PHP e MySQL, e la mappa richiede una chiave personale di Google Maps. La descrizione viene dalla lettura del codice, e l'esempio di XML è ricavato dai dati di `markers.sql`. Per lo stesso motivo non c'è un'immagine della mappa.
