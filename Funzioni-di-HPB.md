# HPB - Wiki

## Lista delle Funzioni
`Lista aggiornata per la versione v0.7.1`

## ATTENZIONE!
Ricordiamo che **tutte** le funzioni contrassegnate con un `*` rilasciano un output speciale<br>
L'output rilasciato potrebbe essere `trovato` se è vero mentre `non trovato` se è falso<br>
Vediamo qualche esempio:
```php
// Ora noi andremo a guardare la funzione vuoto
// Usiamola in questo modo
if (vuoto("ciao") == "trovato" {
   // Metti qui il codice che vuoi eseguire se la variabile è vuota
   echo "E' VUOTAAAAA";
} else {
   // Metti qui il codice che vuoi eseguire se la variabile non è vuota
   echo "NOOOOOOOOOO";
}
```
Tutte le funzioni contrassegnate con `**` rilasciano il loro esito sotto forma di funzione quindi:<br>
```php
// Usiamo la funzione codifica
echo codifica("ciao!");
```

***
***



### Funzione **`crea`**
La funzione `crea` crea una cartella nella directory desiderata<br>
Sintassi:
```php
// >> CREA <<
// Sintassi Universale
crea(<nome della cartella + directory (../test oppure ciao/test)>, <permessi (come 0777)>);
// In questo caso creiamo una cartella o in ../test oppure in ciao/test con i permessi a 0777

// Applicazione
// Metodo 1
crea("test", "0777");

// Metodo 2
$nome = "../test";
$permessi = "0777";
crea($nome, $permessi);

// Metodo 3
$nome = "test";
$directory = "../ciao/pippo/";
$nome="$directory$nome";
crea($nome, "0777");
```


### Funzione **`scrivi`**
La funzione `scrivi` crea un file nella directory desiderata<br>
Sintassi:
```php
// >> SCRIVI <<
// Sintassi Universale
scrivi(<nome del file + directory>, <il contenuto del file>, <metodo di apertura. usa "w+" per eliminare il testo precedente e invece "a+" per andare a capo senza eliminare niente);

// Applicazione
// Metodo 1
scrivi("test.txt", "Ciao il mio primo file!", "a+");

// Metodo 2
$nome = "../test.txt";
$contenuto = "0777";
$metodo = "w+";
scrivi($nome, $contenuto, $metodo);

// Metodo 3
$nome = "test.txt";
$directory = "../ciao/pippo/";
$nome="$directory$nome";
scrivi($nome, "ciao", "a+");
```


### Funzione **`leggi`** `**`
La funzione `leggi` legge un file nella directory desiderata<br>
Sintassi:
```php
// >> LEGGI <<
// Sintassi Universale
$lettore = leggi(<nome file + directory>); ;
// In questo caso leggiamo un file e salviamo il contenuto nella variabile $lettore. Per annunciarlo facciamo echo $lettore

// Applicazione
// Metodo 1
$lettore = leggi("test");

// Metodo 2
$nome = "../test";
$lettore = leggi($nome);
```


### Funzione **`vuoto`** `*`
La funzione `vuoto` verifica che una variabile non sia vuota
Sintassi:
```php
// >> VUOTO <<
// Sintassi Universale
$vuoto = vuoto(<variabile>);
// In questo caso verifichiamo che una variabile non sia vuota

// Applicazione
// Metodo 1
$vuoto = vuoto($var);
```

### Funzione **`codifica`** e **`decodifica`**

#### Funzione `codifica` `**`
La funzione `codifica` codifica una variabile<br>
Sintassi:
```php
// >> CODIFICA <<
// Sintassi Universale
$codificato = codifica(<variabile o testo da codificare>);

// Applicazione
// Metodo 1
$codificato = codifica("Ciao!");

// Metodo 2
$nome = "AAAAAAAAAAAAAAAAAAAAAAAAAA";
$codificato = codifica($nome);

```

#### Funzione `decodifica` `**`
La funzione `decodifica` decodifica una variabile<br>
Sintassi:
```php
// >> DECODIFICAA <<
// Sintassi Universale
$decodificato = decodifica(<variabile o testo>);

// Applicazione
// Metodo 1
$decodificato = decodifica("AJS7SOAH=");

// Metodo 2
$nome = "AJS7SOAH=";
$decodificato = decodifica($nome);
```

### Funzione **`shell`**
La funzione `shell` invia un comando shell al server<br>
Sintassi:
```php
// >> SHELL <<
// Sintassi Universale
shell(<comando>);

// Applicazione
// Metodo 1
shell("chmod 770 start.sh");

// Metodo 2
$comando = "chmod 770 start.sh");
shell($comando);
```

### Funzione **`sostituisci`** `**`
La funzione `sostituisci` sostituisce un carattere con uno a scelta<br>
Sintassi:
```php
// >> SOSTITUISCI <<
// Sintassi Universale
$sost = sostituisci(<carattere da sostituire>, <carattere che sostituirà il carattere a sostituire>, <variabile o testo>);

// Applicazione
// Metodo 1
$sost = sostituisci("a", "9", "Ciao a tutti!")
// Output: Ci9o 9 tutti!
// Come si può notare ha sostituito la lettera a al numero 9

// Metodo 2
$testo = "Ciao a tutti!";
$sost = sostituisci("a", "9", $testo);
// Output: Ci9o 9 tutti!
// Come si può notare ha sostituito la lettera a al numero 9
```

### Funzione **`reindirizzamento`**
La funzione `reindirizzamento` reindirizza l'utente all'url indicato con il ritardo indicato<br>
Sintassi:
```php
// >> REINDIRIZZAMENTO <<
// Sintassi Universale
reindirizzamento(<url dove reindirizzare l'utente>, <ritardo in secondi>);

// Applicazione
// Metodo 1
reindirizzamento("http://foxcode.ml/code/reindirizzato", "5");
// In questo caso vengo reindirizzato alla pagina http://foxcode.ml/code/reindirizzato con 5 secondi di ritardo
// Se lasciassi vuoto il campo quindi function reindirizzamento("http://foxcode.ml/code/reindirizzato"); mi reindirizzerebbe immediatamente

// Metodo 2
$url = "http://foxcode.ml/code/reindirizzato";
reindirizzamento($url);
```



### Funzione **`esiste`** `*`
La funzione `esiste` verifica che un file oppure una cartella esista<br>
Sintassi:
```php
// >> ESISTE <<
// Sintassi Universale
$esiste = esiste(<nome del file o della cartella includendo la directory>);

// Applicazione
// Metodo 1
$esiste = esiste("../../naopleone/bonaparte/test.txt");

// Metodo 2
$file = "../../napoleone/bonaparte/test.txt";
$esiste = esiste($file);
```

### Funzione **`form`** `**`
La funzione `form` recupera un dato da un form **html**<br>
Sintassi:
```php
// >> FORM <<
// Sintassi Universale
$form = form(<nome del form>);

// Applicazione
// Metodo 1
$form = form("nome");

// Metodo 2
$campo = "nome";
$form = form($campo);
```

### Funzione **`url`** `**`
La funzione `url` recupera una variabile presente nell'URL<br>
Esempio: `https://example.com/esempio/test?ciao=01`<br>
In questo caso questa funzione se noi inseriamo ciao ci tornerà come esito 01 perchè nell'url la variabile `ciao` è definita a `01`<br>
Sintassi:
```php
// >> URL <<
// Sintassi Universale
$url = url(<nome della variabile, nel caso dell'esempio "ciao">);

// Applicazione
// Metodo 1
// ..
// Supponiamo che l'url sia https://giancarlo.com/test?ciao=ciao
$url = url("ciao");
// Output: ciao perchè nell'url è definito ciao=ciao

// Metodo 2
// ..
// Supponiamo che l'url sia https://giancarlo.com/test?ciao=ciao
$uri="ciao"
$url = url($uri);
// Output: ciao perchè nell'url è definito ciao=ciao
```
