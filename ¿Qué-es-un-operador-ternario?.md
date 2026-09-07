# 5. ¿Qué es un operador ternario?

## ¿Qué es?

El **operador ternario** es una forma corta de escribir un condicional `if...else`.

Se llama "ternario" porque utiliza **tres elementos**:

1. Una condición.
2. El resultado si la condición es verdadera.
3. El resultado si la condición es falsa.

Es especialmente útil cuando queremos realizar una decisión sencilla y asignar un valor dependiendo del resultado de una condición.

---

## 5.1 Sintaxis

La sintaxis del operador ternario es:

```javascript
condición ? valorSiVerdadero : valorSiFalso;
```

El funcionamiento es el siguiente:

* Si la `condición` es verdadera (`true`), se utiliza `valorSiVerdadero`.
* Si la `condición` es falsa (`false`), se utiliza `valorSiFalso`.

Podemos entenderlo de la siguiente manera:

```text
¿Se cumple la condición?
       /        \
     Sí          No
     |            |
Valor verdadero  Valor falso
```

---

## 5.2 Ejemplo básico

Supongamos que queremos comprobar si una persona es mayor de edad:

```javascript
let edad = 20;

let resultado = edad >= 18 ? "Mayor de edad" : "Menor de edad";

console.log(resultado);
```

### Resultado

```text
Mayor de edad
```

La condición:

```javascript
edad >= 18
```

es verdadera porque `20` es mayor o igual que `18`.

Por lo tanto, JavaScript utiliza:

```javascript
"Mayor de edad"
```

Si cambiamos la edad:

```javascript
let edad = 15;

let resultado = edad >= 18 ? "Mayor de edad" : "Menor de edad";

console.log(resultado);
```

### Resultado

```text
Menor de edad
```

En este caso, la condición es falsa y JavaScript utiliza `"Menor de edad"`.

---

## 5.3 Diferencia entre `if...else` y operador ternario

El mismo ejemplo que hemos visto anteriormente puede escribirse utilizando `if...else`:

```javascript
let edad = 20;
let resultado;

if (edad >= 18) {
    resultado = "Mayor de edad";
} else {
    resultado = "Menor de edad";
}

console.log(resultado);
```

Utilizando un operador ternario podemos escribirlo de una forma más corta:

```javascript
let edad = 20;

let resultado = edad >= 18 ? "Mayor de edad" : "Menor de edad";

console.log(resultado);
```

Ambos ejemplos producen el mismo resultado.

### ¿Cuándo utilizar cada uno?

El operador ternario es recomendable cuando tenemos una **condición sencilla**.

Por ejemplo:

```javascript
let edad = 20;

let acceso = edad >= 18 ? "Permitido" : "Denegado";
```

Sin embargo, cuando tenemos condiciones más complejas o varias instrucciones que ejecutar, es más recomendable utilizar `if...else`.
