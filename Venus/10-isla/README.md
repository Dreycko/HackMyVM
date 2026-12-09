################
# MISSION 0x10 #
################

## EN ##
The password of the user violet is in the line that begins with a9HFX (these 5 characters are not part of her password.). 

## ES ##
El password de la usuaria violet esta en la linea que empieza por a9HFX (sin ser estos 5 caracteres parte de su password.).

# Explicación del comando: `sed -n '/^a9HFX/p' passy`

Este comando filtra e imprime únicamente las líneas del archivo `passy` que **comienzan** con la cadena exacta `a9HFX`.

## Desglose parte por parte

* **`sed`**  
  Invoca el editor de flujo (*stream editor*) de línea de comandos, usado para buscar, filtrar, transformar o sustituir texto entrada por entrada.

* **`-n`**  
  Suprime la impresión automática por defecto de cada línea procesada. Sin `-n`, `sed` mostraría todas las líneas del archivo además de las coincidencias.

* **`'/^a9HFX/p'`**  
  Es el script o expresión entre comillas simples (las comillas evitan que el shell interprete caracteres especiales antes de pasarlos a `sed`):
  * **`/` ... `/`** — Delimitadores de la expresión regular de búsqueda (*pattern space*).
  * **`^`** — Ancla de inicio de línea: exige que la coincidencia empiece justo al principio de la línea.
  * **`a9HFX`** — Texto literal a buscar (sensible a mayúsculas y minúsculas).
  * **`p`** — Orden de *print* (*imprimir*): muestra en la salida estándar solo las líneas que cumplieron el patrón anterior.

* **`passy`**  
  Nombre (o ruta) del archivo de entrada que `sed` lee línea por línea sin modificarlo en disco.

## Comportamiento en resumen

1. Lee una línea de `passy`.
2. Comprueba si empieza exactamente por `a9HFX`.
3. Si coincide, la imprime (`p`); si no, la ignora sin imprimir nada (`-n`).
4. Repite hasta el final del archivo.

Pass: a9HFXWKINVzNQLKLDVAc
