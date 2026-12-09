################
# MISSION 0x11 #
################

## EN ##
The password of the user lucy is in the line that ends with 0JuAZ (these last 5 characters are not part of her password) 

## ES ##
El password de la usuaria lucy se encuentra en la linea que acaba por 0JuAZ (sin ser estos ultimos 5 caracteres parte de su password)

# Explicación del comando: `sed -n '/0JuAZ$/p' end`

Este comando filtra e imprime únicamente las líneas del archivo `end` que **terminan** con la cadena exacta `0JuAZ`.

## Desglose parte por parte

* **`sed`**  
  Invoca el editor de flujo (*stream editor*) de línea de comandos, utilizado para buscar, filtrar y procesar texto línea por línea.

* **`-n`**  
  Suprime la impresión automática de todas las líneas. Sin `-n`, `sed` mostraría el archivo completo además de las líneas que coincidan con el filtro.

* **`'/KLDVAc$/p'`**  
  Es la instrucción entre comillas simples (las comillas simples evitan que el shell interprete `$` como una variable de entorno antes de enviarlo a `sed`):
  * **`/` ... `/`** — Delimitadores de la expresión regular de búsqueda.
  * **`0JuAZ`** — Texto literal a buscar (distingue entre mayúsculas y minúsculas).
  * **`$`** — Ancla de fin de línea: exige que `0JuAZ` esté justo al final de la línea, sin caracteres adicionales detrás.
  * **`p`** — Orden de *print* (*imprimir*): muestra en pantalla únicamente las líneas que cumplen la condición.

* **`end`**  
  Nombre o ruta del archivo de entrada que `sed` lee sin modificar su contenido original.

## Comportamiento en resumen

1. Lee una línea del archivo `end`.
2. Verifica si los últimos caracteres de esa línea coinciden exactamente con `KLDVAc`.
3. Si coincide, imprime la línea (`p`); si no, la descarta en silencio (`-n`).
4. Repite el proceso hasta llegar al final del archivo.

## Nota importante sobre las comillas

Es fundamental mantener las **comillas simples** (`'...'`). Si se usaran comillas dobles (`"..."`), el shell intentaría expandir `$` como una variable en lugar de pasárselo literalmente a `sed`.

pass: OCmMUjebG53giud0JuAZ
