# Promesas en JavaScript

Las promesas son una forma de manejar operaciones asíncronas en JavaScript. Permiten ejecutar código cuando una operación se completa (o falla), evitando el uso excesivo de callbacks.

## Sintaxis básica

```js
const promesa = new Promise((resolve, reject) => {
  // Operación asíncrona
  if (todoBien) {
    resolve("Éxito");
  } else {
    reject("Error");
  }
});
```

## Consumo de una promesa

```js
promesa
  .then((resultado) => {
    console.log(resultado);
  })
  .catch((error) => {
    console.error(error);
  });
```

## Ejemplo práctico

```js
function esperar(ms) {
  return new Promise((resolve) => setTimeout(resolve, ms));
}

esperar(2000).then(() => {
  console.log("Han pasado 2 segundos");
});
```

## Métodos útiles

- `Promise.all`: Ejecuta varias promesas en paralelo y espera a que todas se resuelvan.
- `Promise.race`: Ejecuta varias promesas y retorna la primera que se resuelva o rechace.

## Recursos

- [MDN Web Docs: Promises](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/Promise)

---

Puedes agregar tus propias anotaciones debajo de esta línea.

---
