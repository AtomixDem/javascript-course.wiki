## `let`, `const` e `var`

- `let`: permette di dichiarare variabili il cui valore può cambiare. Ha uno scope di blocco, cioè è visibile solo all'interno delle parentesi graffe in cui è dichiarata.

- `const`: usata per dichiarare costanti. Il valore non può essere riassegnato e ha anch'essa uno scope di blocco.

- `var`: metodo tradizionale per dichiarare variabili, ma ha uno scope di funzione. Può causare problemi di visibilità del codice, quindi viene sconsigliato nell'uso moderno.

```js
let nome = "Simone";
const eta = 18;
var scuola = "Superiore";
```

### Tipi di Dati Primitivi

- `string`: sequenze di caratteri, es. "ciao"

- `number`: numeri interi o decimali, es. 42, 3.14

- `boolean`: vero o falso (`true` o `false`)

- `undefined`: valore non assegnato

- `null`: valore intenzionalmente vuoto

- `symbol`: identificatore unico e immutabile

- `bigint`: numeri interi molto grandi

### Differenze tra `var` e `let`

Per comprendere appieno la differenza tra var e let, bisogna capire due concetti fondamentali di JavaScript: scope e hoisting.

#### Scope (Ambito di visibilità):

- Lo scope è il contesto in cui una variabile è visibile o accessibile nel codice. Può essere di funzione, di blocco o globale.

- `var` ha scope di funzione, il che significa che è accessibile in tutta la funzione in cui è dichiarata, anche se è definita dentro un blocco come un `if` o un `for`.

- `let` ha scope di blocco, quindi è accessibile solo dentro il blocco `{}` in cui è stata dichiarata.

```js
function esempio() {
  if (true) {
    var x = 10;
    let y = 20;
  }
  console.log(x); // 10
  console.log(y); // ReferenceError: y is not defined
}
```

#### Hoisting (Sollevamento):

- L'hoisting è il comportamento per cui le dichiarazioni delle variabili vengono "spostate" in cima al loro scope durante la fase di compilazione.

- Con `var`, la variabile viene sollevata e inizializzata con `undefined`. Può essere usata prima della sua dichiarazione (ma il valore sarà `undefined`).

- Con `let`, la variabile viene anch'essa sollevata, ma non viene inizializzata. Cercare di accedervi prima della dichiarazione causa un errore (`ReferenceError`).

```js
console.log(a); // undefined
var a = 5;

console.log(b); // ReferenceError
let b = 10;
```

#### Riassegnazione:

Entrambe (var e let) permettono la riassegnazione di valori.

> In sintesi: usa `let` e `const` al posto di `var` per evitare errori legati allo scope e all'hoisting, seguendo le best practice di JavaScript moderno.