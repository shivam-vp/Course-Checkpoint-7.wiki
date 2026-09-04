## 2. ¿Cuáles son algunos tipos de datos de JavaScript?

Un **tipo de dato** indica qué clase de información estamos almacenando.

Por ejemplo, no es lo mismo almacenar:

```text
"Shivam"
```

que:

```text
25
```

El primero es texto y el segundo es un número.

JavaScript tiene diferentes tipos de datos.

Los principales tipos de datos primitivos son:

* `String`
* `Number`
* `BigInt`
* `Boolean`
* `Undefined`
* `Null`
* `Symbol`

Además, JavaScript tiene tipos de datos que son objetos, como:

* `Object`
* `Array`
* `Function`

A continuación veremos los más importantes para comenzar.

---

## 2.1 String

Un `String` representa una cadena de texto.

Por ejemplo:

```javascript
let nombre = "Shivam";
```

También podemos utilizar comillas simples:

```javascript
let ciudad = 'San Sebastián';
```

O backticks:

```javascript
let mensaje = `Hola, mundo`;
```

### ¿Para qué se utiliza?

Los `String` se utilizan para almacenar información textual:

```javascript
let nombre = "Shivam";
let ciudad = "San Sebastián";
let pais = "España";
```

También podemos combinar texto y variables utilizando **template literals**:

```javascript
let nombre = "Shivam";
let edad = 25;

let mensaje = `Hola, soy ${nombre} y tengo ${edad} años.`;

console.log(mensaje);
```

Resultado:

```text
Hola, soy Shivam y tengo 25 años.
```

---

## 2.2 Number

`Number` se utiliza para representar números.

Por ejemplo:

```javascript
let edad = 25;
let precio = 19.99;
let temperatura = -5;
```

JavaScript utiliza el mismo tipo `Number` tanto para números enteros como decimales.

```javascript
let entero = 10;
let decimal = 10.5;
```

Ambos son de tipo:

```text
Number
```

Podemos realizar operaciones matemáticas:

```javascript
let numero1 = 10;
let numero2 = 5;

let suma = numero1 + numero2;
let resta = numero1 - numero2;
let multiplicacion = numero1 * numero2;
let division = numero1 / numero2;
```

---

## 2.3 Boolean

Un `Boolean` solamente puede tener dos valores:

```javascript
true
```

o:

```javascript
false
```

Es decir:

```text
true  → verdadero
false → falso
```

Por ejemplo:

```javascript
let esMayorDeEdad = true;
let tienePermiso = false;
```

Los booleanos son muy importantes para tomar decisiones en nuestros programas.

Por ejemplo:

```javascript
let edad = 20;

if (edad >= 18) {
    console.log("Es mayor de edad");
}
```

La condición:

```javascript
edad >= 18
```

produce un resultado booleano:

```text
true
```

Por eso se ejecuta el código dentro del `if`.

---

## 2.4 Undefined

`undefined` significa que una variable existe, pero todavía no tiene un valor asignado.

Por ejemplo:

```javascript
let nombre;

console.log(nombre);
```

Resultado:

```text
undefined
```

La variable `nombre` ha sido creada, pero no le hemos asignado ningún valor.

Podemos asignarle posteriormente un valor:

```javascript
let nombre;

nombre = "Shivam";

console.log(nombre);
```

Ahora contiene:

```text
Shivam
```

---

## 2.5 Null

`null` representa intencionadamente la ausencia de un valor.

Por ejemplo:

```javascript
let usuario = null;
```

Aquí estamos indicando explícitamente que actualmente no tenemos un usuario.

Una diferencia sencilla entre `undefined` y `null` es:

```javascript
let usuario1;
let usuario2 = null;
```

Podemos interpretarlo como:

```text
usuario1 → no se le ha asignado ningún valor
usuario2 → hemos indicado intencionadamente que no tiene valor
```

Aunque ambos representan una ausencia de valor, tienen significados diferentes.

---

## 2.6 BigInt

`BigInt` permite trabajar con números enteros extremadamente grandes, más allá del rango seguro habitual de `Number`.

Por ejemplo:

```javascript
let numeroGrande = 9007199254740993n;
```

La `n` al final indica que se trata de un `BigInt`.

```javascript
let a = 10000000000000000n;
let b = 20000000000000000n;

let resultado = a + b;

console.log(resultado);
```

Se utiliza principalmente cuando necesitamos trabajar con números enteros muy grandes y necesitamos mantener precisión.

Para programas normales, `Number` suele ser suficiente.

---

## 2.7 Object

Un `Object` permite agrupar diferentes datos relacionados utilizando propiedades.

Por ejemplo:

```javascript
let persona = {
    nombre: "Shivam",
    edad: 25,
    ciudad: "San Sebastián"
};
```

Ahora tenemos un objeto llamado `persona`.

Podemos acceder a sus propiedades:

```javascript
console.log(persona.nombre);
```

Resultado:

```text
Shivam
```

También:

```javascript
console.log(persona.edad);
```

Resultado:

```text
25
```

Los objetos son fundamentales en JavaScript porque permiten representar entidades complejas.

Por ejemplo:

```javascript
let producto = {
    nombre: "Ordenador",
    precio: 800,
    disponible: true
};
```

Podemos imaginar el objeto como una ficha que contiene información relacionada.

---

## 2.8 Array

Un `Array` permite almacenar varios valores dentro de una misma estructura.

Por ejemplo:

```javascript
let frutas = ["Manzana", "Plátano", "Naranja"];
```

Podemos acceder a los elementos mediante su posición, llamada **índice**.

> **Importante:** los índices empiezan en `0`.

```javascript
console.log(frutas[0]);
```

Resultado:

```text
Manzana
```

```javascript
console.log(frutas[1]);
```

Resultado:

```text
Plátano
```

```javascript
console.log(frutas[2]);
```

Resultado:

```text
Naranja
```

También podemos modificar un elemento:

```javascript
frutas[0] = "Pera";
```

Ahora el array es:

```text
["Pera", "Plátano", "Naranja"]
```

Los arrays son muy utilizados cuando necesitamos trabajar con listas de información.

Por ejemplo:

```javascript
let alumnos = [
    "Ana",
    "Carlos",
    "María",
    "Pedro"
];
```

---

## 2.9 Function

Una función es un bloque de código que podemos ejecutar cuando lo necesitamos.

Por ejemplo:

```javascript
function saludar() {
    console.log("Hola");
}
```

Para ejecutar la función:

```javascript
saludar();
```

También puede recibir información:

```javascript
function saludar(nombre) {
    console.log(`Hola ${nombre}`);
}
```

Podemos utilizarla así:

```javascript
saludar("Shivam");
```

Resultado:

```text
Hola Shivam
```

Las funciones permiten evitar repetir código y organizar mejor nuestros programas.


