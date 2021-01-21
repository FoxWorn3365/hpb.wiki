# Codice Fox - Wiki

## Includere Codice Fox ad una pagina PHP

Per aggiungere la sintassi di **Codice Fox** ad una pagina basta chiamare il file loader.php

**Ricordiamo che bisogna sapere quale è la cartella dove è stato installato FoxOS**

Se la cartella è `/var/www/fcode` basta fare
```php
<?php
// Siamo nella cartella /var/www/faraone/ciao/index.php
// Per salire di cartella basterà usare ../
// Ora noi saliremo di 2 cartelle per andare da fcode
include("../../fcode/loader.php");

// Se invece avessimo installato Codice Fox in /home/codice-fox/ciao/loader.php e il nostro sito è in /var/www/faraone/ciao/index.php basterà fare
// include("../../../../home/codice-fox/ciao/loader.php")
// Si può sempre optare per un collegamento
// Si può creare un collegamento con linux tramite ln -s /home/codice-fox/ciao/loader.php /var/www/faraone/ciao/loader.php

// Ora noi creiamo una cartella di nome laurentana
// Definiamo il nome della cartella in una variabile
$nome = "laurentana";
// Potremmo anche scriverlo direttamente nella funzione
// Definiamo i permessi, 0777 da accesso a tutti coloro che hanno un account sul VPS
// Anche qua lo definiamo in forma di variabile ma potremmo scriverlo direttamente nella funzione
$permessi="0777";
// Chiamiamo la funzione
function crea($nome, $permessi);
// Ricordiamo che la cartella dove è presente il file che esegue un'azione da amministratore (Stiamo creando una cartella) in questo caso "ciao"
// Deve avere i permessi per far scrivere tutti
// Ora abbiamo una nuova cartella chiamata laurentana con i permessi a 0777
?>