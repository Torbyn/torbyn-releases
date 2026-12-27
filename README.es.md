<p align="center"><img src="img/banner-es.png" alt="torbyn-releases. Todavía no hay descargas. La app para Windows se publicará aquí." width="860"></p>

# Descargas de Torbyn

[English](README.md) · **Español** · [torbyn.com](https://torbyn.com) · [Todo Torbyn](https://github.com/Torbyn)

**Sigue a Torbyn:** [Instagram](https://www.instagram.com/torbynai/) · [X](https://x.com/TorbynAi) · [YouTube](https://www.youtube.com/@TorbynAi) · [LinkedIn](https://www.linkedin.com/company/torbyn)

Aquí se publicarán los instaladores de **Torbyn Control**, la app de escritorio para Windows. **Todavía no hay nada que descargar**: la app está en pruebas privadas y no hay fecha.

## Qué puedes usar hoy

| Parte | Qué es |
|---|---|
| [Núcleo abierto](https://github.com/Torbyn/torbyn-core/blob/main/README.es.md) | Una versión de línea de órdenes, para Windows y Claude Code. Versión temprana |
| [Verificador de recibos](https://github.com/Torbyn/torbyn-core/blob/main/verifier/README.es.md) | Comprueba un recibo firmado. Funciona sin conexión |

Puedes pedir acceso anticipado en [torbyn.com](https://torbyn.com).

## Cómo comprobar una descarga

Cada versión dirá el SHA-256 de cada archivo. En PowerShell:

```powershell
Get-FileHash .\el-archivo-que-bajaste.exe
```

Si el resultado es distinto, no abras el archivo. Los primeros instaladores no tendrán certificado de firma de Windows, así que Windows dirá que el editor es desconocido. Las notas de cada versión también lo dirán.

## Ayuda y seguridad

Avisa de los fallos de seguridad [en privado](https://github.com/Torbyn/torbyn-core/security/advisories/new), no en un aviso público. Para pedir ayuda, escribe a <support@torbyn.com>.
