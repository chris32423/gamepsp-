# Cenizas del Trono — PSP

Proyecto homebrew nativo para PSP. La compilación genera `EBOOT.PBP` usando PSPSDK.

## Compatibilidad prevista
- PSP-3004
- Firmware 6.61 con custom firmware PRO-C
- Homebrew en formato `EBOOT.PBP`

El CFW no convierte el código: el proyecto se compila con PSPSDK. No hace falta un conversor de Dark_AleX.

## Generar EBOOT.PBP con GitHub Actions
1. Crea un repositorio en GitHub y sube el contenido de esta carpeta.
2. Abre la pestaña **Actions**.
3. Selecciona **Build PSP EBOOT** y pulsa **Run workflow** (también se ejecuta al hacer `push`).
4. Cuando termine, abre la ejecución y descarga el artefacto **CenizasDelTrono-PSP**.
5. Extrae el artefacto: debe contener `EBOOT.PBP`.

## Instalar en la PSP
Copia el archivo en esta ruta de la Memory Stick:

`/PSP/GAME/CenizasDelTrono/EBOOT.PBP`

Desconecta la PSP del USB y abre **Juego → Memory Stick**.

## Controles
| Botón | Acción |
|---|---|
| Stick analógico | Mover |
| L / R | Girar cámara (en el título, cambiar arma) |
| X | Atacar |
| Cuadrado (mantener) | Escudo |
| Triángulo | Patada |
| Círculo | Grito de guerra |
| Arriba / Abajo | Órdenes a los aliados |
| START | Empezar / reintentar |

## Diagnóstico
Si el juego no arranca, comprueba que el EBOOT está dentro de la carpeta indicada y que el CFW permite ejecutar homebrew. El juego escribe `CENIZAS_LOG.TXT` en la raíz de la Memory Stick cuando puede inicializar el registro.

## Nota de compilación
Este paquete incluye el código fuente y el flujo de GitHub Actions. No incluye un `EBOOT.PBP` precompilado: el binario se obtiene al ejecutar correctamente la compilación con PSPSDK. La compatibilidad final debe comprobarse en la PSP-3004.
