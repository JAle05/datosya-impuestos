# DatosYa Impuestos · servidor MCP

**Impuestos de herencias, donaciones y compra de vivienda en España para tu asistente de IA.** Reglas y cálculos de 2026 por comunidad autónoma.

*MCP server for Spain's regional taxes: inheritance, gifts and home purchase. [English below](#english).*

- **Servidor MCP:** `https://dn2xnprmu77be.cloudfront.net/impuestos/mcp` (Streamable HTTP)
- **Calculadora web gratuita:** https://dn2xnprmu77be.cloudfront.net/impuestos
- **Registro oficial de MCP:** `io.github.JAle05/datosya-impuestos`
- **Más datos de DatosYa:** [zonas de bajas emisiones](https://github.com/JAle05/datosya-zbe)

Este repositorio contiene la documentación y la ficha del servidor ([server.json](server.json)), no su código fuente.

## Cómo conectarlo

En un asistente que admita conectores MCP remotos, añade uno personalizado:

| Campo | Valor |
|---|---|
| Nombre | DatosYa Impuestos |
| URL | `https://dn2xnprmu77be.cloudfront.net/impuestos/mcp` |
| Inicio de sesión | Ninguno |

En Claude Code:

```bash
claude mcp add --transport http datosya-impuestos https://dn2xnprmu77be.cloudfront.net/impuestos/mcp
```

Después pregunta, por ejemplo: *«¿Qué bonificación tienen los hijos en sucesiones en Madrid?»* o *«¿Qué ITP se paga en Galicia?»*

## Herramientas

| Herramienta | Qué hace | Precio |
|---|---|---|
| `listar_comunidades` | Comunidades con datos y cuál se aplica en cada caso | Gratis |
| `reglas_comunidad` | Reducciones, bonificaciones y tipos de una comunidad | Gratis |
| `calcular_herencia` | Impuesto de sucesiones de un heredero, con desglose, plazos y avisos | 0,05 $ |
| `calcular_donacion` | Impuesto de donaciones de quien recibe la donación | 0,05 $ |
| `calcular_compra_vivienda` | ITP si es de segunda mano, o IVA/IGIC + AJD si es nueva, con los tipos reducidos que correspondan | 0,02 $ |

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
- No incluye las reducciones por empresa familiar o explotación agraria, la plusvalía municipal, el IRPF de la venta ni los gastos de notaría y registro.
- En la compra de vivienda, indica el mayor entre el precio y el valor de referencia del Catastro.

> **Información orientativa.** No sustituye el asesoramiento profesional ni la autoliquidación oficial: confirma el resultado con un gestor o con la Hacienda de tu comunidad.

¿Has visto un error en tu comunidad? Abre una *issue* con el enlace a la fuente oficial. No incluyas datos personales.

## English

Remote MCP server with Spain's 2026 regional rules for inheritance tax, gift tax and home-purchase taxes. Add `https://dn2xnprmu77be.cloudfront.net/impuestos/mcp` as a custom connector; no sign-up.

- **Free:** `listar_comunidades` (list regions), `reglas_comunidad` (rules for a region).
- **Paid per call with x402 (USDC on Base):** `calcular_herencia` (inheritance tax, $0.05), `calcular_donacion` (gift tax, $0.05), `calcular_compra_vivienda` (home-purchase taxes, $0.02).

Covers the 15 common-regime regions, Ceuta and Melilla. Basque Country and Navarre: information only. For guidance only; confirm with a tax adviser or the regional tax office.
