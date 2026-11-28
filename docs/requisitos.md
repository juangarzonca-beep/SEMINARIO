# Requisitos de la funcionalidad HU-03

## Historia de usuario

Como administrador, quiero registrar un vehículo con su placa, marca, modelo y año para tener la flota completa en un solo lugar.

## Criterios de aceptación registrados

1. Si la placa no existe, registrar placa, marca, modelo y año devuelve el vehículo con estado «disponible».
2. Si la placa está vacía o ya existe, rechazar el registro con el mensaje «La placa es obligatoria y no puede repetirse» y conservar el estado anterior.
3. El método de consulta devuelve la lista en el orden de registro.

Los dos primeros criterios están transcritos en el README; el tercero se documenta como contrato de `listar()` en el mismo archivo y en el código.

## Reglas implementadas

- La placa se limpia de espacios y caracteres Unicode invisibles en los bordes y se convierte a mayúsculas.
- Se rechaza la placa que queda vacía, no es UTF-8 válida o ya existe después de normalizarse.
- Los vehículos nuevos comienzan disponibles.
- Marca, modelo y año se conservan sin restricciones adicionales, porque la historia disponible no define validaciones para esos campos.

## Supuestos y preguntas abiertas

La comparación sin distinguir mayúsculas está documentada en el README como supuesto que se debe confirmar con el cliente. El formato y la longitud permitidos para las placas siguen sin especificación. No se encontró en el repositorio una entrevista o aprobación del cliente que resuelva estas preguntas.

## Trazabilidad

- Código: [RegistroVehiculos.php](../src/RegistroVehiculos.php).
- Pruebas: [tests](../tests/) y [registro_pruebas.md](../registro_pruebas.md).
- Registro de decisiones asistidas por IA: [bitacora_ia.md](../bitacora_ia.md).
