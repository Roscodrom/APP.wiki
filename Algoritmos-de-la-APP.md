# Puntuaciones:

## Letras
### Numero de apariciones de cada letra
```json
{
     "A": 704546, "B": 92345, "C": 199104, "Ç": 5790, "D": 167505, "E": 835981, 
     "F": 72646, "G": 119614, "H": 8796, "I": 494096, "J": 43249, "K": 1, 
     "L": 244760, "L·L": 7164, "M": 220176, "N": 359153, "O": 279655, "P": 124514, 
     "Q": 35036, "R": 482963, "S": 693041, "T": 284233, "U": 239653, 
     "V": 86931, "W": 1, "X": 44186, "NY": 13115, "Z": 23619
}
```
Teniendo en cuenta la cantidad de apariciones para cada letra se ha obtado por la
siguiente estructura para las puntuaciones:
* 1 punto: E, A, I, R, S, N, O, T, L, U
* 2 puntos: C, D, M
* 3 puntos: B, G, P
* 4 puntos: F, V
* 8 puntos: H, J, Q, Z
* 10 puntos: Ç, L·L, NY, X

### Algoritmo para el calculo de puntuacion:
> puntuacion_palabra = sumatorio_puntuacion_letras * (longitud_palabra // 2)

# Apariciones de letras en el rosco
* Vocales: 2553931
* Consonantes: 3910645
* Media de letras por palabra: 10.141214306430548
* Total de letras: 28
* Palabra mas larga: DODECASIL·LABIQUES

Con estos datos se ha tomado la decision de que el rosco tenga siempre 8 letras.

Vocales:
* 2 fijas.
* 40% de probabilidades para la tercera.
* 20% de probabilidades para la cuarta.
* 10% de probabilidades para la quinta.

Consonantes:
* 3 fijas.
* 60% de probabilidades para la cuarta.
* 80% de probabilidades para la quinta.
* 90% de probabilidades para la sexta.
