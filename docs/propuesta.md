# Propuesta del componente HU-03

## Contexto

El proyecto del seminario desarrolla un componente de la futura aplicación de gestión para una cooperativa de taxis. El alcance de este repositorio es la historia HU-03, registrar vehículos. El README del proyecto describe la aplicación más amplia como una API planeada con Laravel, JWT y PostgreSQL; esos elementos aún no están implementados aquí.

## Necesidad y usuario

La historia define como usuario al administrador, quien necesita registrar placa, marca, modelo y año para mantener la flota en un solo lugar. Este repositorio no contiene evidencia de entrevista con un cliente; la propuesta se limita a la historia y a los criterios publicados en el README.

## Objetivo y resultado esperado

Implementar y probar una clase PHP que registre un vehículo con estado disponible, rechace placas vacías o repetidas y permita listar vehículos en el orden de registro.

## Alcance de esta versión

Incluye la lógica de registro y consulta en memoria, excepción de datos inválidos, pruebas PHPUnit, bitácora de uso de IA y automatización de la suite en GitHub Actions. No incluye API HTTP, persistencia, inicio de sesión, roles ni despliegue productivo.

## Evidencias

- Historia y alcance: [README](../README.md).
- Implementación: [RegistroVehiculos.php](../src/RegistroVehiculos.php).
- Pruebas: [carpeta tests](../tests/).
- Decisiones de IA: [bitacora_ia.md](../bitacora_ia.md).
