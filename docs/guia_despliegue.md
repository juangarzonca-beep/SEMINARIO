# Guía de instalación y ejecución de pruebas

## Estado del producto

Esta versión ejecuta una clase PHP en memoria. No expone un servidor web ni contiene una API lista para desplegar. Esta guía permite preparar dependencias y verificar la entrega académica; no describe un despliegue productivo.

## Requisitos

- PHP 8.1 o superior.
- Extensión `mbstring`.
- Composer 2.

## Instalación y verificación en Windows PowerShell

```powershell
git clone https://github.com/juangarzonca-beep/SEMINARIO.git
cd SEMINARIO
composer install
composer test
```

En la prueba local reportada, PHPUnit terminó con 18 pruebas y 35 aserciones aprobadas. El [workflow de GitHub Actions](../.github/workflows/ci.yml) automatiza instalación y pruebas en PHP 8.3.

## Uso mínimo

```powershell
php -r 'require "vendor/autoload.php"; $r = new App\RegistroVehiculos(); print_r($r->registrar("TXY123", "Renault", "Logan", 2020));'
```

## Almacenamiento y configuración

No se necesita `.env` para esta clase. La lista se guarda en memoria y se pierde al cerrar el proceso. No se debe presentar esta versión como API o servicio persistente.
