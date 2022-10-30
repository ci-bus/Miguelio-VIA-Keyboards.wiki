# Definiciones para la creación de un archivo de soporte json

En este apartado se muestra como crear un archivo json con el que podamos agregar soporte a nuestros teclados con firmware QMK y VIA_ENABLE activo

## Información básica
1. Los teclados tienen una matriz y cada posición corresponde a una tecla, esto se define con dos números, fila y columna
2. No todas las posiciones de la matriz deben tener una tecla, algunas pueden quedar sin uso
3. Por cada tecla se especifica la posición de la matriz
4. Las posiciones físicas de la tecla `y, x` no siempre equivalen a la posición de la matriz `matrix: [fila, columna]`
5. Los valores vendorId y productId se pueden encontrar en el archivo qmk_firmware/keyboards/tu_teclado/config.h
6. La primera posición de la tecla y la matriz empieza por el número 0
7. Por defecto el tamaños de las teclas es de 1 unidad en anchura y altura
8. La anchura de la tecla se cambia con la letra `w`
9. La altura de la tecla se cambia con la letra `h`
10. Se pueden especificar propiedades [transform de CSS](https://www.w3schools.com/CSSREF/css3_pr_transform.php) con la letra `t`
11. Estas definiciones son similares a las utilizadas por VIA [Link aquí](https://www.caniusevia.com/docs/simple)

### Ejemplo básico para un trackpad de 3 filas y 2 columnas

` ---- ----
| 1  | 2  |
 ---- ----
| 3  | 4  |
 ---- ----
| Enter   |
 ---------`

```json
{
  "name": "Miguelio Pad",
  "vendorId": "0x5241",
  "productId": "0x0001",
  "matrix_size": {
    "rows": 3,
    "cols": 2
  },
  "layouts": {
    "ALL": [
      {
        "y": 0,
        "x": 0,
        "matrix": [0, 0]
      },
      {
        "y": 0,
        "x": 1,
        "matrix": [0, 1]
      },
      {
        "y": 1,
        "x": 0,
        "matrix": [1, 0]
      },
      {
        "y": 1,
        "x": 1,
        "matrix": [1, 1]
      },
      {
        "y": 2,
        "x": 0,
        "w": 2,
        "matrix": [2, 0]
      }
    ]
  }
}
```

NOTA: Fíjese, queda libre la posición de la matriz `[2, 1]`, esto se debe a que la tercera fila tiene una tecla el doble de grande.

