# La idea de estos ejercicios

La idea de estos ejercicios es que os familiaricéis con **Java**.  
Vamos a hacer una serie de retos donde los primeros estarán enfocados en aprender lo **básico**,  
y después avanzaremos poco a poco hacia conceptos **más avanzados**.
Antes de empezar estos ejercicos mira el curso: https://globant.udemy.com/course/curso-de-java-nivel-basico/

Por favor, no hagáis uso de la IA, ya que el fin de estos ejercicios es asentar las bases de Java.

# Retos de Java

Cada reto deberá incluir comentarios explicando la lógica y los pasos que estás siguiendo.

---

## Reto 1: Condicionales

Escribe un programa que muestre por consola los números del 1 al 100 (ambos incluidos), sustituyendo los siguientes:

- Múltiplos de 3 por la palabra `"Fizz"`.
- Múltiplos de 5 por la palabra `"Buzz"`.
- Múltiplos de 3 y de 5 a la vez por la palabra `"FizzBuzz"`.

**Objetivo:**
- Aprender a manejar **condicionales** (`if`, `else if`, `else`).

**Pista:** Usa `num % x == 0` para comprobar múltiplos.

---

## Reto 2: Arrays y Búsqueda

Crea un programa que reciba **dos arrays de enteros** y un booleano, y devuelva un **nuevo array**:

- Si el booleano es `true` → devuelve los elementos **comunes** de ambos arrays.  
- Si el booleano es `false` → devuelve los elementos **no comunes**.  
- No se pueden usar métodos automáticos de Java como `retainAll()` o `containsAll()` para resolverlo.

**Objetivo:**
- Aprender a recorrer **arrays** y comparar elementos manualmente.

**Pista:**  
- Usa bucles `for` anidados para comparar elementos.  
- Construye un array nuevo con `ArrayList<Integer>` o un array fijo si prefieres.

---

## Reto 3: Contar palabras

Crea un programa que lea un **texto** y cuente cuántas veces aparece cada palabra:

- Los signos de puntuación no forman parte de la palabra.  
- Una palabra es la misma aunque aparezca en mayúsculas o minúsculas.  
- No se pueden usar métodos automáticos como `split()` con regex avanzada o `Streams`.

**Objetivo:**
- Practicar **strings**, **bucles** y **condicionales**.

**Pista:**  
- Convierte el texto a minúsculas (`toLowerCase()`).  
- Recorre cada carácter y construye las palabras manualmente.  
- Puedes usar un `HashMap<String, Integer>` para contar las palabras.

---

## Reto 4: Cajero Automático Básico

Crea un programa que simule un **cajero automático** con las acciones principales:

1. Define un objeto `Cuenta` (puede ser una clase) con:
   - `titular` (String)
   - `saldo` (double o int)

2. Crea las funciones/métodos:

- `mostrarSaldo()` → imprime el saldo actual.  
- `depositar(cantidad)` → suma la cantidad al saldo, solo si es positiva.  
- `retirar(cantidad)` → resta la cantidad solo si hay suficiente saldo y es positiva; si no hay saldo suficiente, muestra un mensaje de error.

**Objetivo:**
- Practicar **clases**, **objetos**, **métodos** y **condicionales**.

**Pista:**  
- Antes de retirar, comprueba `saldo >= cantidad`.  
- Antes de depositar, comprueba `cantidad > 0`.  
- Imprime mensajes con `System.out.println()` para cada acción.
