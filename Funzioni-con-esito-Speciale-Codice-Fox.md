# Codice Fox - Wiki

## Funzioni con esito Speciale
Alcune funzioni hanno un esito diverso da altre<br>
L'esito può essere **positivo** e quindi viene rilasciato `trovato` e **negativo** e quindi viene rilasciato `non trovato`

### Definiamo le funzioni in una Variabile
E' necessario per recuperare l'esito della funzione definirla in una variabile
```php
<?php
>>> SI
$se = function se("banana", "==", "banana");
>>> NO
?>
```
Ora abbiamo nella variabile `$se` l'esito della funzione `se`. Ora è necessario tradurre l'esito
```php
<?php
// $se ha il valore trovato perchè banana == banana
// Traduciamolo con questo esito:
if ($se == "trovato") {
   // Mettiamo tutto quello che vogliamo fare se banana == banana
   echo "Ciao!";
   } else {
   // Mettiamo tutto quello che vogliamo fare se banana != banana
   echo "Noooo!";
   }
}
?>
```
Ora se la variabile `$se` non è uguale (`!=`) a trovato bisogna inserire quello che si vuole che si esegua al di sotto del 2° commento nell' `if` mentre se effettivamente banana == banana bisogna mettere quello che si vuole che si esegua al di sotto del 1° commento nell' `if`