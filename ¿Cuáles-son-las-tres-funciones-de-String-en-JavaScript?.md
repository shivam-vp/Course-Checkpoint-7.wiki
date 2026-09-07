# 3. ¿Cuáles son las tres funciones de String en JavaScript?

## ¿Qué es un String?

Un **String** es un tipo de dato utilizado para representar texto en JavaScript.

Por ejemplo:

```javascript
let nombre = "Shivam";
let ciudad = "San Sebastián";
let mensaje = "Hola, ¿cómo estás?";
```

Todos los valores anteriores son Strings porque contienen texto.

Los Strings pueden escribirse utilizando **comillas simples** (`' '`), **comillas dobles** (`" "`) o **backticks** (`` ` ` ``).

```javascript
let nombre1 = 'Shivam';
let nombre2 = "Shivam";
let nombre3 = `Shivam`;
```

JavaScript proporciona diferentes métodos que permiten trabajar y modificar Strings.

> **Nota:** técnicamente, `toUpperCase()`, `toLowerCase()` e `includes()` son **métodos de String**, no funciones independientes. Sin embargo, es común referirse a ellos como funciones cuando se está aprendiendo.

---

## 3.1 `toUpperCase()`

### ¿Para qué sirve?

El método `toUpperCase()` convierte todos los caracteres de un String a **mayúsculas**.

### Sintaxis

```javascript
texto.toUpperCase();
```

### Ejemplo

```javascript
let nombre = "Shivam";

console.log(nombre.toUpperCase());
```

### Resultado

```text
SHIVAM
```

El método no modifica el String original. Devuelve un nuevo String con los caracteres en mayúsculas.

### ¿Cuándo puede ser útil?

Puede utilizarse, por ejemplo, cuando queremos comparar textos sin preocuparnos por si el usuario escribió mayúsculas o minúsculas.

```javascript
let respuesta = "si";

if (respuesta.toUpperCase() === "SI") {
    console.log("El usuario respondió que sí");
}
```

De esta manera, `"si"`, `"Si"` o `"SI"` podrían convertirse en `"SI"` antes de realizar la comparación.

---

## 3.2 `toLowerCase()`

### ¿Para qué sirve?

El método `toLowerCase()` convierte todos los caracteres de un String a **minúsculas**.

### Sintaxis

```javascript
texto.toLowerCase();
```

### Ejemplo

```javascript
let ciudad = "SAN SEBASTIÁN";

console.log(ciudad.toLowerCase());
```

### Resultado

```text
san sebastián
```

Al igual que `toUpperCase()`, este método no modifica directamente el String original.

### ¿Cuándo puede ser útil?

Es especialmente útil para realizar comparaciones de texto.

Por ejemplo:

```javascript
let respuesta = "SI";

if (respuesta.toLowerCase() === "si") {
    console.log("La respuesta es afirmativa");
}
```

El programa convierte `"SI"` en `"si"` y posteriormente realiza la comparación.

---

## 3.3 `includes()`

### ¿Para qué sirve?

El método `includes()` permite comprobar si un String contiene una determinada palabra o conjunto de caracteres.

Devuelve:

* `true` si encuentra el texto.
* `false` si no lo encuentra.

### Sintaxis

```javascript
texto.includes("texto a buscar");
```

### Ejemplo

```javascript
let mensaje = "Hola, bienvenido a JavaScript";

console.log(mensaje.includes("JavaScript"));
```

### Resultado

```text
true
```

Esto ocurre porque `"JavaScript"` se encuentra dentro del String.

Si buscamos una palabra que no existe:

```javascript
console.log(mensaje.includes("Python"));
```

### Resultado

```text
false
```

### ¿Cuándo puede ser útil?

Puede utilizarse para comprobar si un texto contiene determinada información.

Por ejemplo:

```javascript
let email = "usuario@gmail.com";

if (email.includes("@")) {
    console.log("El correo contiene un @");
}
```

En este caso, `includes()` comprueba si el correo contiene el carácter `@`.
