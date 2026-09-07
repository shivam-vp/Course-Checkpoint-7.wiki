# 6. ¿Cuál es la diferencia entre una declaración de función y una expresión de función?

Antes de explicar la diferencia, debemos entender qué es una función.

## ¿Qué es una función?

Una **función** es un bloque de código que podemos utilizar para realizar una tarea específica.

Una función puede recibir información, realizar una operación y devolver un resultado.

Por ejemplo:

```javascript
function saludar() {
    console.log("Hola");
}

saludar();
```

### Resultado

```text
Hola
```

En JavaScript existen diferentes formas de crear funciones. Dos de ellas son:

* **Declaración de función (Function Declaration)**
* **Expresión de función (Function Expression)**

Aunque ambas permiten crear funciones, tienen algunas diferencias importantes.

---

# 6.1 Declaración de función

Una **declaración de función** consiste en crear una función utilizando la palabra clave `function` seguida del nombre de la función.

### Sintaxis

```javascript
function nombreFuncion() {
    // Código que ejecutará la función
}
```

### Ejemplo

```javascript
function saludar() {
    console.log("Hola, bienvenido");
}

saludar();
```

### Resultado

```text
Hola, bienvenido
```

En este caso:

```javascript
function saludar()
```

es la declaración de la función.

La función tiene el nombre `saludar` y podemos ejecutarla escribiendo:

```javascript
saludar();
```

---

## 6.2 Parámetros en una declaración de función

Las funciones también pueden recibir información mediante **parámetros**.

Por ejemplo:

```javascript
function saludar(nombre) {
    console.log("Hola " + nombre);
}

saludar("Shivam");
```

### Resultado

```text
Hola Shivam
```

En este caso, `nombre` es un parámetro de la función.

Cuando ejecutamos:

```javascript
saludar("Shivam");
```

`"Shivam"` es el valor que recibe el parámetro `nombre`.

---

# 6.3 Expresión de función

Una **expresión de función** consiste en crear una función y asignarla a una variable.

### Sintaxis

```javascript
const nombreVariable = function() {
    // Código que ejecutará la función
};
```

### Ejemplo

```javascript
const saludar = function() {
    console.log("Hola, bienvenido");
};

saludar();
```

### Resultado

```text
Hola, bienvenido
```

En este caso, la función se guarda dentro de la variable `saludar`.

Podemos ejecutar la función utilizando:

```javascript
saludar();
```

---

## 6.4 Expresión de función con parámetros

Al igual que una declaración de función, una expresión de función puede recibir parámetros.

```javascript
const saludar = function(nombre) {
    console.log("Hola " + nombre);
};

saludar("Shivam");
```

### Resultado

```text
Hola Shivam
```

---

# 6.5 Diferencias principales

Aunque las dos formas sirven para crear funciones, existen algunas diferencias importantes.

### Declaración de función

```javascript
function sumar(a, b) {
    return a + b;
}
```

### Expresión de función

```javascript
const sumar = function(a, b) {
    return a + b;
};
```

La principal diferencia visual es que la **declaración de función tiene un nombre directamente después de `function`**, mientras que en la expresión de función la función se asigna a una variable.

Otra diferencia importante es el **hoisting**.

---

## 6.6 ¿Qué es el hoisting?

El **hoisting** es un comportamiento de JavaScript que permite que determinadas declaraciones sean procesadas antes de que el código se ejecute.

Las declaraciones de funciones tienen hoisting, por lo que podemos llamar a una función antes de su declaración:

```javascript
saludar();

function saludar() {
    console.log("Hola");
}
```

### Resultado

```text
Hola
```

JavaScript reconoce la declaración de la función antes de ejecutar la llamada.

En cambio, una expresión de función asignada a una variable no puede utilizarse de la misma manera antes de su inicialización.

Por ejemplo:

```javascript
saludar();

const saludar = function() {
    console.log("Hola");
};
```

Esto produce un error porque `saludar` todavía no ha sido inicializada cuando intentamos utilizarla.

Por eso, normalmente debemos declarar la expresión de función antes de utilizarla:

```javascript
const saludar = function() {
    console.log("Hola");
};

saludar();
```
