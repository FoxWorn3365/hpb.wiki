# HPB - Wiki


## Sintassi del codice


### Codice Principale
**HPB** è un codice basato su **PHP** quindi riprenderemo anche la sintassi di PHP
<br>
Come deve essere un file basico
```php
<?php
echo "file basico!";
?>
```
Visto che **HPB** si basa su PHP sarà necessario aprire la parte di codice con `<?php` e chiuderla con `?>`

<br><br>
### Variabili
Come PHP, **HPB** ha bisogno anche di variabili per funzionare.<br>
Vediamo come le impostiamo
```php
<?php
$ciao="ciao";
// Ho definito la variabile ciao. Ora il valore della variabile ciao sarà ciao

$ciao='Mi chiamo' .$nome. ', piacere di fare la tua conoscenza!';
// Oppure
$ciao="Mi chiamo $nome, piacere di fare la tua conoscienza!";
// Cosa cambia?
// Nel primo esmepio abbiamo definito la variabile ciao con l'apostrofo (') e quindi per inserire una variabile
// sarà necessario fare 'contenuto' .$variabile. 'altro contenuto'
// Invece, nel 2° esempio la variabile era inclusa nel testo perchè definito con le 2 virgolette (") quindi si
// può includere una variabile come "contenuto $variabile altro contenuto"

// /!\ Errori frequenti:
$ciao = 'Mi chiamo $nome, piacere di fare la tua conoscenza!';
// Oppure
$ciao = "Mi chiamo " .$nome. ", piacere di fare la tua conoscenza!";
?>
```