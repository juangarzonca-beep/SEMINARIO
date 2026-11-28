# Plan de operación y mantenimiento

## Estado operativo

El repositorio no contiene un servicio desplegado ni una API en producción. Por tanto, no hay registros operativos, métricas de uso, alertas o incidentes reales que reportar. El alcance actual es ejecutar y mantener pruebas unitarias de un componente PHP en memoria.

## Verificación antes de integrar cambios

1. Revisar el cambio y confirmar que respeta HU-03.
2. Ejecutar `composer test` localmente.
3. Confirmar en GitHub Actions que el job PHPUnit finalizó correctamente.
4. Revisar las dependencias y no subir archivos `.env` ni credenciales.

## Manejo de fallos en esta versión

Si PHPUnit falla, conservar la salida, identificar qué criterio se rompió y corregir el código o la prueba solo después de comparar el caso con los requisitos. No ocultar fallos con `continue-on-error`.

## Pendientes antes de operación productiva

- Implementar la API y persistencia PostgreSQL, incluyendo unicidad en base de datos.
- Definir y verificar autorización por rol.
- Definir formato y longitud de placa con el cliente.
- Añadir registros estructurados, métricas, alertas y procedimiento de incidentes cuando exista un servicio desplegado.
- Fijar dependencias con `composer.lock` y ejecutar auditoría de dependencias.
