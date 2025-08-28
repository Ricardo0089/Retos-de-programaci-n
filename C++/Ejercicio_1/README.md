Se desea desarrollar un programa en C++ que simule la generación de cupones promocionales para una rifa.
Cada participante deberá ingresar:

Su nombre.
La cantidad de cupones que desea generar.

Por cada cupón:
El programa pedirá un prefijo de exactamente 3 letras.
Se generará un número aleatorio entre 100 y 999.
El cupón quedará conformado por la unión del prefijo y el número aleatorio (por ejemplo: ABC457).

El sistema verificará si el cupón tiene premio:
Si el número es par, el cupón tiene premio.
Si el número es impar, el cupón no tiene premio.

Toda la información deberá almacenarse en una estructura que contenga:
El nombre del participante.
La cantidad de cupones generados.
La lista de cupones junto con el resultado (premiado o no premiado).

Al finalizar, el programa debe mostrar en pantalla:
El nombre del participante.
La cantidad de cupones generados.
Cada cupón generado y si obtuvo premio o no.