# 7. ¿Qué es la palabra clave `this` en JavaScript?

## ¿Qué es `this`?

`this` es una **palabra clave de JavaScript** que hace referencia al **objeto asociado al contexto en el que se está ejecutando el código**.

Aunque al principio puede parecer complicado, podemos entender `this` como una forma de decir:

> **"El objeto al que pertenece o con el que se está ejecutando este código."**

El valor de `this` **depende de cómo se ejecuta una función**, no simplemente de dónde se encuentra escrita.

---

## 7.1 `this` dentro de un objeto

Uno de los ejemplos más sencillos para entender `this` es utilizarlo dentro de un objeto.

Por ejemplo:

```javascript
const persona = {
    nombre: "Shivam",
    saludar: function() {
        console.log("Hola, soy " + this.nombre);
    }
};

persona.saludar();
```

### Resultado

```text
Hola, soy Shivam
```

En este caso:

```javascript
this.nombre
```

hace referencia a:

```javascript
persona.nombre
```

Por lo tanto, podemos entender `this` como una referencia al objeto `persona`.

Es prácticamente equivalente a escribir:

```javascript
console.log("Hola, soy " + persona.nombre);
```

Sin embargo, utilizar `this` hace que el método pueda trabajar con el objeto que lo está ejecutando.

---

## 7.2 ¿Por qué utilizar `this`?

`this` es especialmente útil cuando tenemos objetos que contienen **propiedades y métodos**.

Por ejemplo:

```javascript
const coche = {
    marca: "Toyota",
    modelo: "Corolla",

    mostrarInformacion: function() {
        console.log("Marca: " + this.marca);
        console.log("Modelo: " + this.modelo);
    }
};

coche.mostrarInformacion();
```

### Resultado

```text
Marca: Toyota
Modelo: Corolla
```

Aquí `this.marca` hace referencia a la propiedad `marca` del objeto `coche`.

De la misma manera:

```javascript
this.modelo
```

hace referencia a:

```javascript
coche.modelo
```

Esto permite que un método pueda acceder fácilmente a las propiedades del mismo objeto.

---

## 7.3 `this` en diferentes objetos

Una de las ventajas de utilizar `this` es que podemos utilizar la misma estructura para diferentes objetos.

Por ejemplo:

```javascript
const persona1 = {
    nombre: "Shivam",

    saludar: function() {
        console.log("Hola, soy " + this.nombre);
    }
};

const persona2 = {
    nombre: "Carlos",

    saludar: function() {
        console.log("Hola, soy " + this.nombre);
    }
};

persona1.saludar();
persona2.saludar();
```

### Resultado

```text
Hola, soy Shivam
Hola, soy Carlos
```

En el primer caso, `this` hace referencia a `persona1`.

En el segundo caso, `this` hace referencia a `persona2`.

Por eso `this.nombre` produce diferentes resultados.

---

# 7.4 `this` en una función normal

Cuando utilizamos una función normal, el valor de `this` depende de **cómo se llama la función**.

Por ejemplo, cuando una función se ejecuta como método de un objeto:

```javascript
const persona = {
    nombre: "Shivam",

    saludar: function() {
        console.log(this.nombre);
    }
};

persona.saludar();
```

`this` hace referencia al objeto `persona`.

Por eso el resultado es:

```text
Shivam
```

Es importante recordar que `this` no significa necesariamente "el objeto donde se escribió la función". Su valor depende del contexto de ejecución.

---

# 7.5 `this` en una función flecha

Las **funciones flecha (arrow functions)** tienen un comportamiento diferente con `this`.

Una función flecha **no crea su propio `this`**. En su lugar, utiliza el `this` del contexto que la rodea.

Por ejemplo:

```javascript
const persona = {
    nombre: "Shivam",

    saludar: () => {
        console.log(this.nombre);
    }
};

persona.saludar();
```

Este ejemplo no funciona de la misma manera que el ejemplo anterior.

Por esta razón, cuando necesitamos que `this` haga referencia al propio objeto dentro de un método, normalmente utilizamos una **función normal**:

```javascript
const persona = {
    nombre: "Shivam",

    saludar: function() {
        console.log(this.nombre);
    }
};
```

---

# 7.6 `this` dentro de clases

`this` también es muy importante cuando trabajamos con **clases** en JavaScript.

Por ejemplo:

```javascript
class Persona {
    constructor(nombre, edad) {
        this.nombre = nombre;
        this.edad = edad;
    }

    saludar() {
        console.log("Hola, soy " + this.nombre);
    }
}

const persona1 = new Persona("Shivam", 25);

persona1.saludar();
```

### Resultado

```text
Hola, soy Shivam
```

En este caso:

```javascript
this.nombre = nombre;
```

significa que estamos guardando el valor recibido en el parámetro `nombre` dentro de la propiedad `nombre` del objeto que se está creando.

Por ejemplo:

```javascript
const persona1 = new Persona("Shivam", 25);
```

crea un objeto que contiene:

```text
nombre: Shivam
edad: 25
```

Por lo tanto:

```javascript
this.nombre
```

hace referencia al nombre de ese objeto.

---

# 7.7 Ejemplo práctico

Podemos utilizar `this` para crear un objeto que represente una cuenta bancaria:

```javascript
const cuenta = {
    titular: "Shivam",
    saldo: 1000,

    mostrarSaldo: function() {
        console.log("El saldo de " + this.titular + " es " + this.saldo + " euros");
    }
};

cuenta.mostrarSaldo();
```

### Resultado

```text
El saldo de Shivam es 1000 euros
```

En este ejemplo:

```javascript
this.titular
```

hace referencia a:

```javascript
cuenta.titular
```

Y:

```javascript
this.saldo
```

hace referencia a:

```javascript
cuenta.saldo
```

---