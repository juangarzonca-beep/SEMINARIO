# Diseño implementado

## Alcance arquitectónico

El repositorio contiene una unidad de dominio PHP, no la API completa descrita como proyecto futuro en el README. La clase `App\\RegistroVehiculos` encapsula el registro temporal en una propiedad privada. Usa la placa normalizada como llave, lo que permite comprobar unicidad sin recorrer toda la colección. `DatosInvalidosException` comunica entradas rechazadas. `listar()` devuelve los valores en el orden conservado por el arreglo.

## Flujo de registro

1. Normalizar placa con `preg_replace` en modo UTF-8 y `mb_strtoupper`.
2. Rechazar texto no UTF-8, placa vacía o clave ya utilizada.
3. Construir el arreglo del vehículo con estado `disponible`.
4. Guardarlo y devolverlo.

## Límites

La colección vive en memoria y se reinicia al terminar el proceso. Este componente no resuelve concurrencia entre procesos, persistencia, autenticación ni transporte HTTP. La restricción única de PostgreSQL mencionada en el README queda para la etapa de integración.

## Evidencias

- [Código de dominio](../src/RegistroVehiculos.php).
- [Excepción](../src/DatosInvalidosException.php).
- [README y contrato](../README.md).
- [Revisión de seguridad](../revision_seguridad.md).
- [ADR-001](ADR-001.md).
