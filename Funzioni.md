# Funzioni

Le funzioni sono blocchi di codice riutilizzabili. JavaScript offre diversi modi di definirle, ognuno con caratteristiche specifiche.

---

## Funzioni Dichiarate (Function Declaration)

```js
function saluta(nome) {
  return `Ciao ${nome}`;
}
```

- Hoisting: la dichiarazione viene "sollevata" in cima allo scope, quindi puoi chiamare `saluta()` anche prima della sua definizione nel codice.

- `this`, `arguments`: all'interno di queste funzioni, `this` e l'`oggetto` arguments sono definiti e dinamici.

## Funzioni Espresse (Function Expression)

```js
const saluta = function(nome) {
  return `Ciao ${nome}`;
};
```

- Valutazione al momento dell’assegnazione: finché il codice non arriva a questa riga, `saluta` non esiste.

- `this` dinamico: il valore di `this` dipende da come chiami la funzione.

- `arguments` disponibile: puoi accedere ai parametri passati tramite l’array-like `arguments`.

## Arrow Functions (Funzioni Freccia)

Le arrow function `(=>)` sono state introdotte in ES6 per rendere il codice più conciso e per avere un binding lessicale di `this`.

```js
const quadrato = x => x * x;
```

- *Return implicito*: senza parentesi graffe, il risultato dell’espressione è restituito automaticamente.

- *Corpo esteso*: con `{}` serve `return` esplicito.

```js
const descrivi = (nome, eta) => {
  const saluto = `Ciao, sono ${nome}`;
  return `${saluto} e ho ${eta} anni.`;
};
```

- *Lexical `this`*: non creano un proprio `this`, ma lo ereditano dal contesto esterno.

- *Nessun `arguments`*: non esiste l’oggetto `arguments`; usa parametri rest `(...args)` se ti servono.

- *Non usabili con `new`*: non possono essere costruttori.

#### Esempi Comparativi:

```js
// Function Expression classica
const persona1 = {
  nome: 'Simone',
  saluta: function() {
    console.log(this.nome);
  }
};
// saluta(): 'Simone'

// Arrow function nel metodo
const persona2 = {
  nome: 'Simone',
  saluta: () => {
    console.log(this.nome);
  }
};
// saluta(): undefined (this non punta a persona2)
```

#### Quando Usare Arrow Function:

- Funzioni brevi e callback: `arr.map(x => x * 2)`

- In componenti React per definire funzioni prive di `this`