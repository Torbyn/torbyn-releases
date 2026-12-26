# Descargas de Torbyn

[English](README.md) · **Español**

Aquí se publicarán los instaladores de **Torbyn Control**, la app de escritorio para Windows. Si un archivo no está en la [página de versiones](https://github.com/Torbyn/torbyn-releases/releases) de este repositorio, no es una descarga oficial.

## ¿Ya está disponible la app?

**Todavía no.** Está en pruebas privadas. Antes de la primera descarga pública hay que publicar unos términos y una política de privacidad que coincidan con lo que hace la app. Todavía no hay fecha.

Mientras tanto, hay dos cosas disponibles y abiertas:

- [El núcleo abierto](https://github.com/Torbyn/torbyn-core/blob/main/README.es.md), una versión de línea de órdenes para Windows y Claude Code.
- [El verificador de recibos](https://github.com/Torbyn/torbyn-core/tree/main/verifier).

Puedes pedir acceso anticipado en [torbyn.com](https://torbyn.com).

## Cómo comprobar una descarga

Cada versión dirá el SHA-256 de cada archivo. En PowerShell:

```powershell
Get-FileHash .\el-archivo-que-bajaste.exe
```

Si el resultado es distinto, no abras el archivo. Los primeros instaladores no tendrán certificado de firma de Windows, así que Windows dirá que el editor es desconocido. Las notas de cada versión también lo dirán.

## Seguridad

Avisa de los problemas [en privado](https://github.com/Torbyn/torbyn-core/security/advisories/new). No abras un aviso público.
