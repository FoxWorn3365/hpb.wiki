# Codice Fox - Wiki

## Lista delle Funzioni
`Lista aggiornata per la versione v0.7`

## ATTENZIONE!
Alcune variabili sono contrassegnate con un `*`
In quel caso la variabile rialscia come output un "trovato" oppure "non trovato"
Ecco come fare:
```php
$se = function se("banana", "==", "banana");
if ($se == "trovato") {
   // Metti l'azione da eseguire se banana==banana
   echo "trovatooo!";
} else {
   // Metti l'azione da eseguire se banana!=banana
   echo "nooooo";
}
```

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


### Funzione **`scrivi`**
La funzione `scrivi` crea un file nella directory desiderata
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


### Funzione **`leggi`**
La funzione `leggi` legge un file nella directory desiderata
Sintassi:
```php
// >> LEGGI <<
// Sintassi Universale
$lettore = function crea(<nome file + directory>); ;
// In questo caso leggiamo un file e salviamo il contenuto nella variabile $lettore. Per annunciarlo facciamo echo $lettore

// Applicazione
// Metodo 1
function leggi("test";

// Metodo 2
$nome = "../test";
function leggi($nome;
```


### Funzione **`se`***
La funzione `se` verifica se 2 cose siano vere o false
Sintassi:
```php
// >> SE <<
// Sintassi Universale
function se(<variabile 1>, <segno (==, =, !=, ===, <, <=, >=, >)>, <variabile 2>, <output se è vero>, <output se è falso>);
// Verifichiamo se la variabile uno sta alla variabile 2 quanto lo definisce il segno. Il primo output succede se è vero mentre il secondo se è falso

// Applicazione
// Metodo 1
function se ("banana", "==", "banana", "E' VEROOO", "NON E' VEROOO");

// Metodo 2
$var1 = "banana";
$var2 = "banana";
$segno = "==";
$output1 = "E' VEROOO";
$output2 = "NON E' VEROOO";
function se ($var1, $segno, $var2, $output1, $output2);

// Metodo 3
$var1 = "banana";
$var2 = "banana";
$output1 = "E' VEROOO";
function se($var1, "==", $var2", $output1, "NON E' VEROOO");
```

### Funzione **`vuoto`***
La funzione `vuoto` verifica che una variabile non sia vuota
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