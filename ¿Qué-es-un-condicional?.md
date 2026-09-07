# 4. ¿Qué es un condicional?

## ¿Qué es?

Un **condicional** es una estructura de programación que permite que un programa **tome decisiones** dependiendo de si una condición se cumple o no.

En la vida cotidiana tomamos decisiones constantemente:

* Si está lloviendo, llevo un paraguas.
* Si no está lloviendo, no llevo un paraguas.

En programación ocurre algo similar.

Por ejemplo:

* Si la edad es mayor o igual a 18, la persona es mayor de edad.
* Si no, la persona es menor de edad.

Los condicionales son importantes porque permiten que un programa tenga **diferentes comportamientos dependiendo de los datos que recibe**.

---

## 4.1 `if`

El condicional más básico de JavaScript es `if`.

### Sintaxis

```javascript
if (condición) {
    // Código que se ejecutará
}
```

JavaScript comprueba la condición.

* Si la condición es `true`, ejecuta el código.
* Si la condición es `false`, no ejecuta el código.

### Ejemplo

```javascript
let edad = 20;

if (edad >= 18) {
    console.log("Eres mayor de edad");
}
```

### Resultado

```text
Eres mayor de edad
```

La condición:

```javascript
edad >= 18
```

es verdadera porque `20` es mayor o igual que `18`.

---

## 4.2 `else`

`else` se utiliza para indicar qué debe ocurrir cuando la condición del `if` es falsa.

### Sintaxis

```javascript
if (condición) {
    // Código si la condición es verdadera
} else {
    // Código si la condición es falsa
}
```

### Ejemplo

```javascript
let edad = 16;

if (edad >= 18) {
    console.log("Eres mayor de edad");
} else {
    console.log("Eres menor de edad");
}
```

### Resultado

```text
Eres menor de edad
```

Como `16 >= 18` es falso, JavaScript ejecuta el bloque `else`.

---

## 4.3 `else if`

Cuando necesitamos comprobar **más de una condición**, podemos utilizar `else if`.

### Sintaxis

```javascript
if (condición1) {
    // Código
} else if (condición2) {
    // Código
} else {
    // Código
}
```

### Ejemplo

Podemos utilizarlo para determinar la calificación de un estudiante:

```javascript
let nota = 75;

if (nota >= 90) {
    console.log("Excelente");
} else if (nota >= 70) {
    console.log("Aprobado");
} else {
    console.log("Suspendido");
}
```

### Resultado

```text
Aprobado
```

JavaScript comprueba las condiciones **de arriba hacia abajo**.

Primero comprueba:

```javascript
nota >= 90
```

Es falso.

Después comprueba:

```javascript
nota >= 70
```

Es verdadero, por lo que ejecuta:

```javascript
console.log("Aprobado");
```

---

## 4.4 Ejemplo práctico

Imaginemos un sistema que comprueba si una persona puede entrar a un sitio web dependiendo de su edad:

```javascript
let edad = 21;

if (edad >= 18) {
    console.log("Puedes acceder");
} else {
    console.log("No puedes acceder");
}
```

Si `edad` es `21`, el programa muestra:

```text
Puedes acceder
```

Si cambiamos la edad:

```javascript
let edad = 15;

if (edad >= 18) {
    console.log("Puedes acceder");
} else {
    console.log("No puedes acceder");
}
```

Ahora muestra:

```text
No puedes acceder
```

Esto demuestra la utilidad de los condicionales: **el mismo programa puede producir diferentes resultados dependiendo de los datos que recibe**.
