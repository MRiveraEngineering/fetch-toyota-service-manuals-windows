# Toyota Service Manuals - Windows Edition

**Maintained by MRiveraEngineering | v1.1.0-beta.1 | GPL-3.0**

## English

Experimental Windows adaptation of the original project by iamtheyammer.

### Improvements
- Updated dependencies and migrated from Yarn to NPM.
- Restored default TLS certificate validation.
- Removed unnecessary development dependencies.
- Adapted Chromium installation for Windows.
- Verified TypeScript compilation and local PDF generation.
- Verified basic HTTPS, cookie handling and XML processing.
- NPM audit reported zero known vulnerabilities on December 12, 2026.

### Tested environment
- Windows 10 x64
- Node.js 26.13.0
- NPM 11.20.0
- Playwright 1.66.0

### Windows setup
Run the following commands from PowerShell:

    npm.cmd ci --ignore-scripts
    npm.cmd run playwright-setup
    npx.cmd --no-install tsc --noEmit

### Important limitations
This is an experimental beta. End-to-end Toyota TIS compatibility has not been verified. A clean dependency audit does not guarantee complete security. Use only with appropriate authorization and in accordance with applicable Toyota terms. No proprietary Toyota documents are distributed with this project.

## Espanol

Adaptacion experimental para Windows del proyecto original de iamtheyammer.

### Mejoras
- Dependencias actualizadas y migracion de Yarn a NPM.
- Validacion TLS restaurada por defecto.
- Instalacion de Chromium adaptada a Windows.
- Compilacion TypeScript y generacion local de PDF verificadas.
- Pruebas basicas de HTTPS, cookies y XML superadas.
- Auditoria NPM sin vulnerabilidades conocidas al 12 de diciembre de 2026.

### Limitaciones
Version beta experimental. La compatibilidad integral con Toyota TIS no ha sido verificada. Utilizar exclusivamente con las autorizaciones correspondientes. Este proyecto no distribuye documentacion propietaria de Toyota.

## Credits / Creditos

Original author: iamtheyammer.
Windows adaptation: MRiveraEngineering.
License: GNU General Public License v3.0.

---

## Original project documentation

Original source and historical documentation: https://github.com/iamtheyammer/fetch-toyota-service-manuals

Do not disable TLS certificate validation. Do not expose credentials or session cookies.
