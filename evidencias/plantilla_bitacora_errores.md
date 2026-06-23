# Bitacora tecnica de errores

## Datos del estudiante

Nombre: SALOMÉ BEDOYA ARENAS
Grupo: Jornada noche
Fecha: 23/06/2026
Entorno utilizado: IDE o editor: Visual Studio Code
Versión de Python: 3.14.0
Sistema operativo: Windows

## Registro de errores corregidos

| Nº | Error encontrado                       | Mensaje mostrado por Python | Linea o bloque | Causa identificada                       | Solucion aplicada                                 | Como verifique que funciono                 |
| -: | -------------------------------------- | --------------------------- | -------------- | ---------------------------------------- | ------------------------------------------------- | ------------------------------------------- |
|  1 | Ruta incorrecta del CSV                | FileNotFoundError           | Bloque 1       | Nombre de archivo incorrecto             | Se cambió produccion.csv por produccion_rural.csv | El archivo fue leído correctamente          |
|  2 | Variable inexistente al retornar datos | NameError                   | Bloque 2       | Se retornaba registros en lugar de filas | Se cambió return registros por return filas       | Los registros se cargaron correctamente     |
|  3 | Conversión numérica sin validación     | ValueError                  | Bloque 3       | No se manejaban valores inválidos        | Se agregó try/except                              | La limpieza procesó los datos sin fallar    |
|  4 | Formato de fecha incorrecto            | Validación fallida          | Bloque 4       | El CSV usa AAAA-MM-DD                    | Se corrigió el formato de fecha                   | Las fechas fueron reconocidas correctamente |
|  5 | Nombre incorrecto de columna           | KeyError                    | Bloque 5       | Se usaba cantida en lugar de cantidad    | Se corrigió el nombre                             | La limpieza se ejecutó correctamente        |
|  6 | Regla lógica incorrecta de validación  | Error lógico                | Bloque 5       | Se aceptaban cantidades inválidas        | Se ajustaron las condiciones                      | Se detectaron registros inválidos           |
|  7 | Acumulación incorrecta de cantidades   | Error lógico                | Bloque 6       | Se reemplazaba el valor acumulado        | Se utilizó +=                                     | Los totales por producto fueron correctos   |
|  8 | Variable inexistente en retorno        | NameError                   | Bloque 7       | Se retornaba finca_mas_alta              | Se cambió por finca_mayor                         | Se identificó correctamente la finca        |
|  9 | Carpeta de salida incorrecta           | Error de escritura          | Bloque 8       | No se aseguraba la existencia de output  | Se creó la carpeta automáticamente                | El reporte fue generado                     |
| 10 | Nombre incorrecto de función           | NameError                   | Bloque 9       | Se llamó analizar_productos              | Se cambió por analizar_por_producto               | El programa ejecutó completamente           |


## Reflexion tecnica

1. ¿Cual fue el error mas dificil de corregir?
    El error más difícil de corregir fue identificar todos los errores lógicos del programa, ya que algunos no generaban mensajes en la terminal, pero producían resultados incorrectos. Fue necesario revisar cuidadosamente cada función y comparar su comportamiento con los objetivos del proyecto.

2. ¿Que aprendiste sobre lectura de errores en la terminal?
    |Aprendí que los mensajes de error proporcionan información importante sobre el problema, como el archivo, la línea donde ocurrió y el tipo de error. Leer la traza completa permite encontrar más rápidamente la causa y aplicar una solución adecuada.

3. ¿Por que es importante probar despues de cada cambio?
    Porque permite verificar que la corrección realizada realmente solucionó el problema sin generar nuevos errores. Además, facilita identificar qué modificación causó un comportamiento inesperado en el programa

4. ¿Que ventaja tiene organizar el proyecto en carpetas?
    Organizar el proyecto en carpetas facilita la ubicación de archivos, mejora el orden del trabajo, permite separar datos, código y documentación, y hace más sencillo el mantenimiento y la colaboración en proyectos más grandes.
