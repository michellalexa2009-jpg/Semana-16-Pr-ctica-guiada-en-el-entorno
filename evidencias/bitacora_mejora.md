# Bitacora de mejora continua

## Datos generales

Nombre del estudiante:
Grupo:
Fecha:
Entorno utilizado:

## Registro de acciones, errores y ajustes

| No. | Accion realizada | Resultado obtenido | Error o mejora detectada | Ajuste aplicado | Evidencia |
|---:|---|---|---|---|---|
| 1 | Abri el proyecto en VS Code | Proyecto abierto | Ninguno | -- | Cap 1 |
| 2 | Verifique Python | Version de python | Ninguno | -- | Cap 2 |
| 3 | Explore el CSV con `01_explorar_datos.py` | CSV abierto correctamente: columnas `fecha, finca, zona, producto, cantidad, unidad, costo_estimado, responsable, observacion` | Ninguno | -- | Cap 3 |
| 4 | Ejecute `main.py` | Error: NameError: name 'DATAFILE' is not defined | La variable `DATAFILE` estaba mal escrita, la correcta es `DATA_FILE` | Se cambio `DATAFILE` por `DATA_FILE` en la funcion `cargar_datos()` | Cap 4 |
| 5 | Corregi error de columnas en `main.py` | Error: KeyError: 'cantidad_total' y 'fincas' | Las columnas `cantidad_total` y `fincas` no existen en el CSV real; las correctas son `cantidad` y `finca` | Se cambio `cantidad_total` por `cantidad` y `fincas` por `finca` en `calcular_resumen()` | Cap Error 1,2,3,4 o Cap Error 5 |
| 6 | Corregi falta de return en `main.py` | Error: reporte se guardaba como `None` | La funcion `construir_reporte()` no tenia `return` al final | Se agrego `return "\n".join(lineas)` al final de la funcion | Cap Error 1,2,3,4 o Cap Error 5 |
| 7 | Genere el reporte final con `main.py` | Archivo `reporte_resultados.txt` generado correctamente en `resultados/` | Ninguno | -- | Reporte |
| 8 | Valide la entrega con `validar_entrega.py` | Validacion exitosa: todos los archivos existen y contienen las secciones requeridas | Ninguno | -- | Entrega validada |

## Mejoras aplicadas

1. **Verificacion previa de columnas:** Se ejecuto `01_explorar_datos.py` antes de modificar los scripts para conocer los nombres reales de las columnas y evitar KeyError.
2. **Creacion automatica de carpetas:** Se agrego `OUTPUT_DIR.mkdir(exist_ok=True)` en `main.py` para asegurar que la carpeta `resultados/` exista antes de guardar archivos.
3. **Validacion final con script dedicado:** Se utilizo `validar_entrega.py` para verificar automaticamente que todos los archivos y secciones requeridas esten presentes antes de la entrega.

## Aprendizaje principal

Aprendi que la entrega final de un proyecto requiere validar que todos los scripts se ejecuten sin errores en el orden correcto y que los archivos de salida se generen correctamente. La mejora continua implica documentar cada error encontrado y su solucion para no repetirlos en futuros proyectos. Tambien aprendi que la validacion no es solo tecnica (que el codigo funcione) sino tambien de contenido (que los resultados tengan sentido y sean utiles para comunicar a la audiencia). Tener un script de validacion como `validar_entrega.py` facilita enormemente la revision final antes de entregar.
