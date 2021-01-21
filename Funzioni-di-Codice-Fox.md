# Codice Fox - Wiki

## Lista delle Funzioni
`Lista aggiornata per la versione v0.7`

### Funzione **`crea`**
La funzione `crea` crea una cartella nella directory desiderata
Sintassi:
```php
// >> CREA <<
// Sintassi Universale
function crea(<nome della cartella + directory (../test oppure ciao/test)>, <permessi (come 0777)>);
// In questo caso creiamo una cartella o in ../test oppure in ciao/test con i permessi a 0777

// Applicazione
// Metodo 1
function crea("test", "0777");

// Metodo 2
$nome = "../test";
$permessi = "0777";
function crea($nome, $permessi);

// Metodo 3
$nome = "test";
$directory = "../ciao/pippo/";
$nome="$directory$nome";
function crea($nome, "0777");
```