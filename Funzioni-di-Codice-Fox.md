# Codice Fox - Wiki

## Lista delle Funzioni
`Lista aggiornata per la versione v0.7`

## ATTENZIONE!
Alcune variabili sono contrassegnate con un `*`<br>
In questo caso la funzione rilascia come output una variabile con 2 possibili valori: `trovato` e `non trovato`<br>
Ecco come fare:
```php
// RICORDO CHE
>>> SI
$se = function se("banana", "==", "banana");
>>> NO
function se("banana", "==", "banana");

//...

$se = function se("banana", "==", "banana");
if ($se == "trovato") {
   // Metti l'azione da eseguire se banana==banana
   echo "trovatooo!";
} else {
   // Metti l'azione da eseguire se banana!=banana
   echo "nooooo";
}
```
***
Altre funzioni sono contrassengate con due `**`<br>
Questo s'ignifica che l'output viene rilasciato sottoforma di variabile<br>
Quindi bisogna fare:
```php
>>> SI
$risultato = function codifica("Ciao");
>>> NO
function codifica("Ciao");
```

### Funzione **`crea`**
La funzione `crea` crea una cartella nella directory desiderata<br>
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


### Funzione **`scrivi`**
La funzione `scrivi` crea un file nella directory desiderata<br>
Sintassi:
```php
// >> SCRIVI <<
// Sintassi Universale
function scrivi(<nome del file + directory>, <il contenuto del file>, <metodo di apertura. usa "w+" per eliminare il testo precedente e invece "a+" per andare a capo senza eliminare niente);

// Applicazione
// Metodo 1
function scrivi("test.txt", "Ciao il mio primo file!", "a+");

// Metodo 2
$nome = "../test.txt";
$contenuto = "0777";
$metodo = "w+";
function scrivi($nome, $contenuto, $metodo);

// Metodo 3
$nome = "test.txt";
$directory = "../ciao/pippo/";
$nome="$directory$nome";
function crea($nome, "ciao", "a+");
```


### Funzione **`leggi`** `**`
La funzione `leggi` legge un file nella directory desiderata<br>
Sintassi:
```php
// >> LEGGI <<
// Sintassi Universale
$lettore = function crea(<nome file + directory>); ;
// In questo caso leggiamo un file e salviamo il contenuto nella variabile $lettore. Per annunciarlo facciamo echo $lettore

// Applicazione
// Metodo 1
$lettore = function leggi("test");

// Metodo 2
$nome = "../test";
$lettore = function leggi($nome);
```


### Funzione **`se`** `*`
La funzione `se` verifica se 2 cose siano vere o false<br>
Sintassi:
```php
// >> SE <<
// Sintassi Universale
function se(<variabile 1>, <segno (==, =, !=, ===, <, <=, >=, >)>, <variabile 2>);
// Verifichiamo se la variabile uno sta alla variabile 2 quanto lo definisce il segno. Il primo output succede se è vero mentre il secondo se è falso

// Applicazione
// Metodo 1
function se("banana", "==", "banana");

// Metodo 2
$var1 = "banana";
$var2 = "banana";
$segno = "==";
function se($var1, $segno, $var2);

// Metodo 3
$var1 = "banana";
$var2 = "banana";
function se($var1, "==", $var2");
```

### Funzione **`vuoto`** `*`
La funzione `vuoto` verifica che una variabile non sia vuota
Sintassi:
```php
// >> VUOTO <<
// Sintassi Universale
function vuoto(<variabile>);
// In questo caso verifichiamo che una variabile non sia vuota

// Applicazione
// Metodo 1
function vuoto($var);
```

### Funzione **`codifica`** e **`decodifica`**

#### Funzione `codifica` `**`
La funzione `codifica` codifica una variabile<br>
Sintassi:
```php
// >> CODIFICA <<
// Sintassi Universale
function codifica(<variabile o testo da codificare>);

// Applicazione
// Metodo 1
function codifica("Ciao!");

// Metodo 2
$nome = "AAAAAAAAAAAAAAAAAAAAAAAAAA";
function codifica($nome);

```

#### Funzione `decodifica` `**`
La funzione `decodifica` decodifica una variabile<br>
Sintassi:
```php
// >> DECODIFICAA <<
// Sintassi Universale
function decodifica(<variabile o testo>);

// Applicazione
// Metodo 1
function decodifica("AJS7SOAH=");

// Metodo 2
$nome = "AJS7SOAH=";
function decodifica($nome);
```

### Funzione **`shell`**
La funzione `shell` invia un comando shell al server<br>
Sintassi:
```php
// >> SHELL <<
// Sintassi Universale
function shell(<comando>);

// Applicazione
// Metodo 1
function shell("chmod 777 start.sh");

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

### Funzione **`sostituisci`** `**`
La funzione `sostituisci` sostituisce un carattere con uno a scelta<br>
Sintassi:
```php
// >> SOSTITUISCI <<
// Sintassi Universale
$sost = function sostituisci(<carattere da sostituire>, <carattere che sostituirà il carattere a sostituire>, <variabile o testo>);

// Applicazione
// Metodo 1
$sost = function sostituisci("a", "9", "Ciao a tutti!")
// Output: Ci9o 9 tutti!
// Come si può notare ha sostituito la lettera a al numero 9

// Metodo 2
$testo = "Ciao a tutti!";
$sost = function sostituisci("a", "9", $testo);
// Output: Ci9o 9 tutti!
// Come si può notare ha sostituito la lettera a al numero 9
```

### Funzione **`reindirizzamento`**
La funzione `reindirizzamento` reindirizza l'utente all'url indicato con il ritardo indicato<br>
Sintassi:
```php
// >> REINDIRIZZAMENTO <<
// Sintassi Universale
function reindirizzamento(<url dove reindirizzare l'utente>, <ritardo in secondi>);

// Applicazione
// Metodo 1
function reindirizzamento("http://foxcode.ml/code/reindirizzato", "5");
// In questo caso vengo reindirizzato alla pagina http://foxcode.ml/code/reindirizzato con 5 secondi di ritardo
// Se lasciassi vuoto il campo quindi function reindirizzamento("http://foxcode.ml/code/reindirizzato"); mi reindirizzerebbe immediatamente

// Metodo 2
$url = "http://foxcode.ml/code/reindirizzato";
function reindirizzamento($url);
```

### Funzione **`trova`** `*`
La funzione `trova` trova un carattere oppure una parola in una variabile<br>
Ricordiamo che la funzione `trova` è case sensitive quindi non disingue MAIUSCOLE da minuscole<br>
Sintassi:
```php
// >> TROVA <<
// Sintassi Universale
$trova = function trova(<carattere da trovare>, <stringa o variabile>);

// Applicazione
// Metodo 1
$trova = function trova("ciao", "Ciao a tutti");

// Metodo 2
$nome = "Banana";
$testo = "Mi piacciono nel BaNaNe gialle;
$trova = function trova($nome, $testo);
```

### Funzione **`esiste`** `*`
La funzione `esiste` verifica che un file oppure una cartella esista<br>
Sintassi:
```php
// >> ESISTE <<
// Sintassi Universale
$esiste = function esiste(<nome del file o della cartella includendo la directory>);

// Applicazione
// Metodo 1
$esiste = function esiste("../../naopleone/bonaparte/test.txt");

// Metodo 2
$file = "../../napoleone/bonaparte/test.txt";
$esiste = function esiste($file);
```
