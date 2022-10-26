# Intro

Es posible personalizar los estilos cuando visualizamos nuestro teclado en Miguelio VIA, esta configuración se guarda parcialmente en el teclado del mismo modo que se guarda la configuración de teclas.

## Dificultad

En un primer intento por guardar esta configuración se pensó en usar el espacio posterior a la configuración de teclas, por ejemplo si el teclado tiene 4 layers la configuración se guardaría en un quito layer, pero el actual código de via.c de QMK no permite esto.

### Solución propuesta

La mayoría de teclados tienen **posiciones de la matrix sin uso**, por ejemplo en la ultima fila que tienen menos teclas, por ello se decidió utilizar esas posiciones de memoria sin uso **para guardar la configuración de estilos** y que no se pierdan si se conecta a otro ordenador o se reinstala el software.

NOTA: Los teclados octogonales con todas las teclas de 1u serán los menos compatibles.

### Optimización

Para no tener que estar buscando esos puntos de memoria libres cada vez que se conecta un teclado y dado que estos dependerán del layout que se esta utilizando lo que se hace es identificar esa memoria libre y guardarlos en la definición del teclado.

Estas posiciones de memorias están definidas por dos números `[numero_de_fila, numero_de_columna]` y se guardan en el archivo json con las definiciones con el nombre de `freeSpaceMatrix` ejemplo de una PCB 60%:
`"freeSpaceMatrix": [
    [ 1, 1 ], [ 2, 1 ],
    [ 2, 14 ], [ 4, 2 ],
    [ 4, 5 ], [ 4, 7 ],
    [ 4, 9 ]
]`

Se puede observar cómo las posiciones de memoria libres encontradas se deben a la tecla Tab, Caps Lock y teclas de la última fila como la barra espaciadora que son mas grandes y por tanto no se ha necesitado usar esos posiciones de la matrix en el diseño de la PCB.

NOTA: Estas posiciones de memorias quedan libre para cada layer, se utilizan las posiciones desde el primer layer hasta copar las necesidades.

## Data

En una posición de memoria de una key se puede guardar dos números de 8 bits (números entre 0 y 255) se defines los siguientes espacios de memoria para los estilos:


