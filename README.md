# DatosYa Impuestos · servidor MCP

**Impuestos de herencias, donaciones y compra de vivienda en España para tu asistente de IA.** Reglas y cálculos de 2026 por comunidad autónoma, herencias completas con informe en PDF y plusvalía municipal de las grandes ciudades.

*MCP server for Spain's regional taxes: inheritance, gifts and home purchase. [English below](#english).*

- **Servidor MCP:** `https://datosya.criter-ia.es/impuestos/mcp` (Streamable HTTP)
- **Calculadora web gratuita:** https://datosya.criter-ia.es/impuestos
- **Registro oficial de MCP:** `io.github.JAle05/datosya-impuestos`
- **Más datos de DatosYa:** [zonas de bajas emisiones](https://github.com/JAle05/datosya-zbe)

Este repositorio contiene la documentación y la ficha del servidor ([server.json](server.json)), no su código fuente.

## Cómo conectarlo

En un asistente que admita conectores MCP remotos, añade uno personalizado:

| Campo | Valor |
|---|---|
| Nombre | DatosYa Impuestos |
| URL | `https://datosya.criter-ia.es/impuestos/mcp` |
| Inicio de sesión | Ninguno |

En Claude Code:

```bash
claude mcp add --transport http datosya-impuestos https://datosya.criter-ia.es/impuestos/mcp
```

Después pregunta, por ejemplo: *«¿Qué bonificación tienen los hijos en sucesiones en Madrid?»* o *«¿Qué ITP se paga en Galicia?»* o *«¿Cuánta plusvalía paga un hijo que hereda un piso en Madrid?»*

## Herramientas

| Herramienta | Qué hace | Precio |
|---|---|---|
| `listar_comunidades` | Comunidades con datos y cuál se aplica en cada caso | Gratis |
| `reglas_comunidad` | Reducciones, bonificaciones y tipos de una comunidad | Gratis |
| `calcular_herencia` | Impuesto de sucesiones de un heredero, con desglose, plazos y avisos | 0,05 $ |
| `calcular_donacion` | Impuesto de donaciones de quien recibe la donación | 0,05 $ |
| `calcular_compra_vivienda` | ITP si es de segunda mano, o IVA/IGIC + AJD si es nueva, con los tipos reducidos que correspondan | 0,02 $ |
| `calcular_herencia_completa` | Herencia entera: reparte el caudal entre varios herederos y calcula el impuesto de cada uno y el total | 0,25 $ |
| `informe_herencia_pdf` | Lo mismo, con un informe en PDF para entregar al cliente y un enlace de descarga válido 7 días | 1 $ |
| `ciudades_plusvalia` | Ciudades con plusvalía municipal, sus tipos y sus bonificaciones por herencia | Gratis |
| `calcular_plusvalia` | Plusvalía municipal de una herencia, donación o venta en Madrid, Barcelona, València, Sevilla, Zaragoza, Málaga y Alicante, con los coeficientes vigentes desde el 1-12-2026 | 0,05 $ |

También hay una API REST con los mismos precios:

| Ruta | Precio |
|---|---|
| `POST /api/v1/impuestos/herencia` | 0,25 $ |
| `POST /api/v1/impuestos/herencia/informe` | 1 $ |
| `POST /api/v1/impuestos/plusvalia` | 0,05 $ |
| `GET /api/v1/impuestos/plusvalia/ciudades` | Gratis |

Documentación completa de la API: https://datosya.criter-ia.es/impuestos/api

## Cómo se paga

Las herramientas de pago usan [x402](https://www.x402.org): USDC en la red Base, por consulta, sin cuenta ni suscripción.

1. El agente llama a la herramienta.
2. El servidor responde que hace falta un pago e indica el importe.
3. El agente firma la autorización con su cartera y repite la llamada.
4. Un facilitador verifica y liquida el pago, y el servidor devuelve la respuesta.

Hace falta un cliente compatible con x402 y una cartera con USDC en Base. Las herramientas gratuitas no necesitan nada de esto.

## Datos y límites

- Fuentes: Ministerio de Hacienda, «Tributación autonómica. Medidas 2026», y la normativa estatal del impuesto.
- Cubre las 15 comunidades de régimen común, Ceuta y Melilla. De País Vasco y Navarra solo da información, sin cálculo.
- Plusvalía municipal: ordenanzas fiscales de 2026 de cada ciudad y coeficientes máximos del Real Decreto-ley 29/2026. De momento, solo las 7 ciudades de la tabla.
- No incluye las reducciones por empresa familiar o explotación agraria, los usufructos, el IRPF de la venta ni los gastos de notaría y registro.
- En la compra de vivienda, indica el mayor entre el precio y el valor de referencia del Catastro.

> **Información orientativa.** No sustituye el asesoramiento profesional ni la autoliquidación oficial: confirma el resultado con un gestor o con la Hacienda de tu comunidad.

¿Has visto un error en tu comunidad? Abre una *issue* con el enlace a la fuente oficial. No incluyas datos personales.

## English

Remote MCP server with Spain's 2026 regional rules for inheritance tax, gift tax and home-purchase taxes, full multi-heir inheritance with a PDF report, and the municipal capital-gains tax (plusvalía) in Spain's largest cities. Add `https://datosya.criter-ia.es/impuestos/mcp` as a custom connector; no sign-up.

- **Free:** `listar_comunidades` (list regions), `reglas_comunidad` (rules for a region), `ciudades_plusvalia` (cities with plusvalía).
- **Paid per call with x402 (USDC on Base):** `calcular_herencia` (inheritance tax, $0.05), `calcular_donacion` (gift tax, $0.05), `calcular_compra_vivienda` (home-purchase taxes, $0.02), `calcular_herencia_completa` (whole estate, several heirs, $0.25), `informe_herencia_pdf` (same with a PDF report, $1), `calcular_plusvalia` (municipal plusvalía in Madrid, Barcelona, Valencia, Seville, Zaragoza, Malaga and Alicante, $0.05).

Covers the 15 common-regime regions, Ceuta and Melilla. Basque Country and Navarre: information only. For guidance only; confirm with a tax adviser or the regional tax office.
