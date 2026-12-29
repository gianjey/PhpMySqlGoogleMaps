# PhpMySqlGoogleMaps

**English** | [Italiano](README.it.md)

Shows on a Google Maps map the markers read from a MySQL table, with PHP in between.

It follows Google's guide "Using MySQL and PHP with Google Maps", with the database access rewritten with PDO. The project is three PHP files and one SQL script.

![From the database to the markers on the map](docs/img/schema.png)

## How it works

1. The `markers` table of the `googlemaps` database holds one marker per row: name, address, latitude, longitude and type (`restaurant` or `bar`).
2. `markers_xml.php` reads the table and returns it as XML, one `marker` element per row.
3. `index.php` is the page with the map. Its JavaScript downloads `/markers_xml.php` and creates a marker for each element.
4. On the map, centred on Sydney, restaurants have the label **R** and bars **B**. A click on a marker opens a box with name and address.

With the data of `markers.sql` the response of `markers_xml.php` has this form:

```xml
<?xml version="1.0"?>
<markers>
  <marker id="1" name="Love.Fish" address="580 Darling Street, Rozelle, NSW" lat="-33.861034" lng="151.171936" type="restaurant"/>
  <marker id="2" name="Young Henrys" address="76 Wilford Street, Newtown, NSW" lat="-33.898113" lng="151.174469" type="bar"/>
  ...
</markers>
```

## Installation

You need PHP with the `pdo_mysql` extension, MySQL or MariaDB and a Google Maps API key (Maps JavaScript API).

### 1. Database

`markers.sql` creates the `googlemaps` database, the `markers` table and eight sample markers in Sydney, four restaurants and four bars.

The script does not contain the `USE googlemaps` statement: run as it is, it creates the table in the database selected at that moment, or stops if there is none. Before running it, add this line right after `CREATE DATABASE`:

```sql
USE `googlemaps`;
```

Then:

```
mysql -u root < markers.sql
```

### 2. Database connection

The access data is in `phpsqlajax_dbinfo.php`. The values in the file are those of a local installation: server `127.0.0.1`, user `root`, empty password. Change them if your database uses others.

### 3. Google Maps key

At the bottom of `index.php` replace `YOUR_API_KEY` with your own key:

```html
<script async defer
    src="https://maps.googleapis.com/maps/api/js?key=YOUR_API_KEY&callback=initMap">
</script>
```

Without a valid key the map is not loaded.

### 4. Run

The page asks for the data at the address `/markers_xml.php`, so the project must be in the root of the site. With the server built into PHP:

```
php -S localhost:8000
```

Then open `http://localhost:8000/index.php`.

If the project is in a subfolder, change the address passed to `downloadUrl` in `index.php`.

## Adding markers

Insert rows in the table:

```sql
INSERT INTO markers (name, address, lat, lng, type)
VALUES ('Name of the place', 'Address', -33.870000, 151.200000, 'bar');
```

For a new type, add its label to the `customLabel` object in `index.php`. Types with no label appear with the plain marker.

## Structure

| File | Content |
| --- | --- |
| `index.php` | Page with the map and the JavaScript that creates the markers |
| `markers_xml.php` | Reads the `markers` table and returns it as XML |
| `phpsqlajax_dbinfo.php` | Database connection with PDO |
| `markers.sql` | Database, table and sample data (the header of the file is dated 23 January 2018) |
| `favicon.ico` | Icon of the site |
| `nbproject/` | NetBeans project files (PHP 5.6) |
| `docs/img/schema.png` | The image shown above |

## Tests

The project was not run to write this documentation: the computer used had neither PHP nor MySQL, and the map needs a personal Google Maps key. The description comes from reading the code, and the XML example is derived from the data of `markers.sql`. For the same reason there is no picture of the map.
