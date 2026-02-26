# Bateria-de-ejercicios-java

## Juego del Tres en Raya

Los tres primeros archivos forman un juego de Tres en Raya por consola con interfaz gráfica para mostrar el ganador.

### Jugador.java

Clase que representa a un jugador del juego.

**Atributos:**
- `nombre` — nombre del jugador
- `simbolo` — carácter que usa en el tablero (`X` o `0`)

**Métodos:**
- `getNombre()` / `setNombre()` — getter y setter del nombre
- `getSimbolo()` / `setSimbolo()` — getter y setter del símbolo
- `Ganador()` — muestra una ventana emergente (`JOptionPane`) indicando que el jugador ha ganado

### `Tablero.java`

Clase que representa el tablero de juego 3x3.

**Atributos:**
- `Tablero[][]` — matriz de caracteres inicializada con los números del `1` al `9`, que indican las posiciones disponibles

**Métodos:**
- `mostrar()` — imprime el estado actual del tablero en consola
- `marcar(int pos, char simbolo)` — coloca el símbolo del jugador en la posición indicada (1-9) usando un `switch`
- `comprobarGanador(char player)` — revisa todas las combinaciones ganadoras posibles (3 filas, 3 columnas y 2 diagonales) y devuelve `true` si alguna se cumple

### `Main.java` — Tres en Raya

Clase principal que controla el flujo del juego.

**Funcionamiento:**
1. Solicita los nombres de los dos jugadores por consola
2. Crea instancias de `Jugador` (con símbolos `X` y `0`) y de `Tablero`
3. Entra en un bucle donde alterna los turnos:
   - Muestra el tablero
   - Comprueba si hay ganador del turno anterior
   - Pide al jugador activo que introduzca una posición (1-9)
   - Marca esa posición en el tablero
4. Cuando se detecta un ganador, llama a `Ganador()` y termina la partida

## 🔤 Palíndromo

### `Main.java` — Palíndromo

Programa sencillo que determina si una palabra es un palíndromo.

**Funcionamiento:**
1. Lee una palabra introducida por el usuario
2. La convierte a un array de caracteres
3. Construye la cadena invertida recorriendo el array al revés
4. Compara la cadena original con la invertida e imprime el resultado

**Ejemplo:**
```
Entrada:  "radar"
Salida:   "radar es palindromo"

Entrada:  "casa"
Salida:   "No es palindromo"
```

## 📁 Lectura y Escritura de Ficheros

### `Main.java` — Ficheros

Programa que demuestra el uso básico de lectura y escritura de archivos de texto en Java.

**Funcionamiento:**
1. Crea (o sobreescribe) un archivo llamado `demo.txt`
2. Escribe la cadena `"Hola mundo;)"` usando `BufferedWriter`
3. Lee el archivo línea a línea con `BufferedReader` e imprime su contenido en consola
4. Maneja posibles errores con un bloque `try-catch`

---

## 📚 Diccionario por Letra Inicial

### `Main.java` — Diccionario

Programa que organiza una lista de palabras en un diccionario agrupado por su letra inicial.

**Funcionamiento:**
1. Define un array con 50 palabras en español
2. Recorre cada palabra y extrae su primera letra en mayúscula
3. Usa un `HashMap<String, List<String>>` donde la clave es la letra y el valor es la lista de palabras que comienzan por ella
4. Si la clave no existe aún, la crea con una nueva lista vacía
5. Finalmente imprime el diccionario completo

**Ejemplo de salida parcial:**
```
{A=[Arbol, Astronomía, Algoritmo, Abaco, Alianza], B=[Barco, Biología, ...], ...}
```
