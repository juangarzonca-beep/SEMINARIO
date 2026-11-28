# Plan de pruebas de HU-03

## Objetivo

Comprobar que `registrar()` aplica la regla de placa obligatoria y única, normaliza entradas y conserva el estado del registro ante errores; comprobar además que `listar()` conserva contenido y orden.

## Alcance

Pruebas unitarias PHPUnit para la clase PHP en memoria. No cubre HTTP, base de datos, autenticación, concurrencia de producción, interfaz ni rendimiento.

## Técnicas y casos

- Particiones válidas: placa nueva, escritura en minúsculas, datos descriptivos vacíos (no hay regla que los prohíba).
- Particiones inválidas: placa vacía o formada solo por espacios/caracteres de control, bytes no UTF-8.
- Duplicidad: repetición exacta y duplicado después de normalizar mayúsculas, espacios Unicode o caracteres invisibles.
- Integridad: al fallar no se guarda ni se sobrescribe el vehículo previo.
- Límites de consulta: cero registros y dos registros en orden de inserción.

## Ejecución

Desde la raíz del repositorio:

```powershell
composer install
composer test
```

La ejecución local reportada por el estudiante usó Windows, PHP 8.3.36, Composer 2.11.2 y `mbstring`, con resultado **18 tests, 35 assertions, OK**. GitHub Actions ejecutó el workflow en PHP 8.3 y terminó con estado Success en 14 segundos, commit `97efd36`.

## Prueba de mutación

El registro de la semana 7 documenta tres mutaciones temporales. La inversión de la condición que permite placas nuevas produjo 12 errores y 5 fallos en la salida compartida. Para las otras dos mutaciones, el estudiante confirmó que las pruebas detectaron los efectos previstos; no se reportan conteos no proporcionados.

## Referencias

- [Suite PHPUnit](../tests/).
- [Registro de pruebas y mutaciones](../registro_pruebas.md).
- [Workflow CI](../.github/workflows/ci.yml).
