# NavisCoord: un servidor MCP que convierte las interferencias de Autodesk Navisworks en decisiones de coordinación

**NavisCoord** es un servidor Model Context Protocol (MCP) de código abierto para **Autodesk Navisworks Manage**. Con él, un agente de IA en Claude, ChatGPT o Codex lee las pruebas de interferencias del modelo abierto y devuelve problemas priorizados, causas raíz y un plan de trabajo por especialidad. Lo hace Horizun Group (Miami, USA) para coordinadores BIM y VDC. Licencia MIT. Esta edición gratuita es la 1.1.2, para Navisworks Manage 2024–2026; la edición vigente es NavisCoord Pro.

![NavisCoord lleva las interferencias de Navisworks a decisiones de coordinación en cinco pasos](docs/assets/naviscoord-flow.svg)

**v1.1.2** · 53 herramientas · Windows · Navisworks Manage 2024, 2025 y 2026 · Claude Desktop, Claude Code, ChatGPT Desktop Work y Codex · diciembre de 2026 · [English](README.md)

**[Descargar la 1.1.2](https://github.com/HorizunGroup/naviscoord-mcp/releases/tag/v1.1.2)** · [Instalación](docs/INSTALL.md) · [Inicio rápido](docs/QUICKSTART.es.md) · [NavisCoord Pro](https://horizunhub.com/apps/naviscoord-pro/?utm_source=github&utm_medium=readme&utm_campaign=naviscoord-mcp)

## Qué edición usar: NavisCoord 1.1.2 (gratis) o NavisCoord Pro (vigente)

| | NavisCoord 1.1.2 (este repositorio) | NavisCoord Pro |
|---|---|---|
| Estado, diciembre de 2026 | Disponible y gratis. Congelada: no recibe funciones ni versiones nuevas de Navisworks | Edición vigente, en desarrollo |
| Licencia | MIT, código abierto | Incluida en el plan Pro de Horizun |
| Navisworks Manage | 2024, 2025 y 2026 | 2024, 2025, 2026 y 2027 |
| Herramientas | 53 | 96 |
| Dónde está | [Versión 1.1.2](https://github.com/HorizunGroup/naviscoord-mcp/releases/tag/v1.1.2) · [registro MCP](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.HorizunGroup%2Fnaviscoord-mcp/versions/latest) | [horizunhub.com/apps/naviscoord-pro](https://horizunhub.com/apps/naviscoord-pro/?utm_source=github&utm_medium=readme&utm_campaign=naviscoord-mcp), se instala con [Horizun Suite](https://horizunhub.com/apps/horizun-suite/?utm_source=github&utm_medium=readme&utm_campaign=naviscoord-mcp) |

## Qué le puedes pedir a un agente de IA en Navisworks

> «Analiza el modelo abierto, explica cuáles son los problemas prioritarios y prepara el plan de trabajo. Muéstrame los cambios propuestos antes de aplicarlos».

- «¿Qué hay que atender primero?»: problemas priorizados con puntuaciones explicables y trazabilidad a los cruces originales.
- «¿Son de verdad problemas distintos?»: grupos espaciales acotados y duplicados reunidos.
- «¿Un solo cambio resuelve varios cruces?»: causas raíz propuestas, con la evidencia medida y todos los elementos afectados.
- «¿Qué cambió desde la entrega pasada?»: revisiones guardadas e incidencias nuevas, persistentes y modificadas.
- «Prepara el comité de coordinación»: plan por especialidad, narrativa y PDF con imágenes.
- «Pásalo a Revit y a Power BI»: archivos de entrega con los ids de los elementos y tablas de datos.
- «Aplica el plan revisado»: escrituras dirigidas al documento revisado, con controles de vigencia y relectura.

## Instalar NavisCoord en tres pasos

1. Cierra Navisworks y ejecuta [`Install-NavisCoord.ps1`](Install-NavisCoord.ps1): detecta tu versión, verifica las sumas de la publicación e instala el complemento.
2. Instala el paquete de tu cliente de IA desde las [versiones](https://github.com/HorizunGroup/naviscoord-mcp/releases/latest), siguiendo [estas instrucciones](docs/INSTALL.md).
3. Abre la federación en Navisworks Manage y pide: **«Comprueba NavisCoord e identifica el documento activo antes de analizarlo»**.

| Cliente | Instalación |
|---|---|
| **ChatGPT Desktop (Work)** | Instalador del plugin local; después **Plugins → Personal → NavisCoord → Install** |
| **Codex** | El mismo plugin personal o registro del ejecutable mediante su CLI |
| **Claude Desktop** | Extensión `.mcpb` con el servidor incluido |
| **Claude Code** | Plugin `naviscoord-mcp@horizun-navis` o registro del ejecutable |

El paquete de escritorio incluye su runtime: no necesitas instalar Python ni una clave de API. ChatGPT de escritorio usa el plugin local, sin OpenAI Platform ni túneles ([documentación de OpenAI](https://learn.chatgpt.com/docs/enterprise/plugin-management)).

## Compatibilidad: versiones de Navisworks y clientes de IA

A diciembre de 2026, para NavisCoord 1.1.2:

| | |
|---|---|
| Sistema operativo | Windows |
| Navisworks | Autodesk Navisworks Manage 2024, 2025 o 2026 con licencia. Navisworks 2027 solo lo soporta NavisCoord Pro |
| No sirven | Navisworks Freedom (visor sin API de complementos ni Clash Detective; el instalador lo rechaza) ni Navisworks Simulate (sin Clash Detective) |
| Sin Navisworks | El motor de análisis también procesa exportaciones guardadas |
| Clientes de IA | ChatGPT Desktop (Work), Codex, Claude Desktop y Claude Code |

## Cómo sostiene NavisCoord cada resultado

- El motor exige evidencia para descartar contactos por diseño. No elimina un cruce solo porque un elemento pertenezca a una categoría.
- Una incidencia ausente en otra entrega no se declara resuelta automáticamente.
- Si cambian la geometría, las propiedades o los resultados de las pruebas, el análisis deja de valer para escribir.
- Puedes adaptar disciplinas, tolerancias y criterios con el [perfil de ejemplo](profiles/example-profile.json).

Los resultados apoyan la coordinación; las decisiones de ingeniería se revisan dentro del proyecto.

## Navisworks junto a Revit, Civil 3D, Project y Power BI

Horizun hace un servidor MCP para cada programa, y el agente lleva los archivos de uno al siguiente. Los archivos de entrega de NavisCoord permiten continuar en [Horizun Revit MCP](https://github.com/HorizunGroup/horizun-revit-mcp) y en [Horizun PBI MCP](https://github.com/HorizunGroup/horizun-pbi-mcp). En las ediciones Pro, la ida y vuelta de choques entre Navisworks y Revit está probada en vivo: [ecosistema Horizun](https://horizunhub.com/ecosistema/?utm_source=github&utm_medium=readme&utm_campaign=naviscoord-mcp).

## Seguridad y privacidad

- **Sin telemetría.** Sin analítica, sin cuenta y sin servidor de licencias. NavisCoord no sube el modelo a ningún servicio de Horizun.
- **Solo loopback.** El servidor llega al complemento en `127.0.0.1`, puertos 8781 a 8788, con un token por sesión.
- **Las escrituras se ensayan.** Las herramientas que cambian el documento comprueban su huella y, cuando ofrecen `dry_run`, muestran primero el ensayo.
- **Binarios firmados** desde la 1.1.2, con el certificado de firma de código de HORIZUN GROUP S.A.S.

Las respuestas pueden incluir nombres, propiedades, coordenadas e imágenes del modelo; tu cliente de IA las recibe y se las pasa a su proveedor de modelos, bajo la política de ese proveedor. [Privacidad](docs/PRIVACY.md) · [Modelo de seguridad](docs/SECURITY-MODEL.md) · [Reportar una vulnerabilidad](SECURITY.md)

## Preguntas frecuentes

### ¿Qué es NavisCoord?

NavisCoord es un servidor MCP y un complemento de Navisworks que conectan un asistente de IA con Autodesk Navisworks Manage. El asistente lee las pruebas de interferencias del modelo abierto, reúne los duplicados, ordena los problemas con puntuaciones explicables, propone causas raíz y prepara el plan por especialidad y los informes. Lo hace Horizun Group, con licencia MIT.

### ¿Hay un MCP para Navisworks?

Sí. NavisCoord es un servidor MCP para Autodesk Navisworks Manage. La edición de código abierto, la 1.1.2, tiene 53 herramientas y sirve para Navisworks Manage 2024 a 2026. NavisCoord Pro, la edición vigente, tiene 96 herramientas y agrega Navisworks Manage 2027 (diciembre de 2026). Las dos corren en el computador del coordinador.

### ¿NavisCoord sigue siendo gratis?

Sí. NavisCoord 1.1.2 sigue disponible en este repositorio con licencia MIT, con su instalador, sus binarios firmados y su código. Está congelada: no recibe funciones nuevas ni versiones nuevas de Navisworks. El desarrollo sigue en NavisCoord Pro, que viene en el plan Pro de Horizun y se instala con Horizun Suite.

### ¿Cómo conectar Claude o ChatGPT con Navisworks?

Instala el complemento de NavisCoord con `Install-NavisCoord.ps1` y luego el paquete de tu cliente: la extensión `.mcpb` en Claude Desktop, el plugin en Claude Code y Codex, o el plugin local en ChatGPT Desktop Work. Abre el modelo en Navisworks Manage y pídele al asistente que compruebe NavisCoord e identifique el documento activo.

### ¿La IA puede revisar las interferencias y preparar el comité de coordinación?

Sí. Con NavisCoord, el asistente lee los resultados de Clash Detective, reúne los cruces repetidos, ordena los problemas, explica por qué importa cada uno y arma el plan por especialidad con un informe en PDF con imágenes. El análisis es determinista y corre en tu computador; el asistente lo presenta y lo explica.

### ¿Con qué versiones de Navisworks funciona?

NavisCoord 1.1.2 funciona con Autodesk Navisworks Manage 2024, 2025 y 2026 en Windows. Navisworks Manage 2027 lo soporta NavisCoord Pro. Navisworks Freedom y Navisworks Simulate no sirven porque no tienen Clash Detective, y Freedom tampoco tiene API de complementos.

### ¿Mi modelo sale de mi computador?

NavisCoord no sube el modelo a ninguna parte y no tiene telemetría. El servidor habla con el complemento solo por la dirección local. Lo que devuelve una herramienta, como nombres, propiedades, coordenadas e imágenes, llega al cliente de IA que conectaste y a su proveedor de modelos.

### ¿Quién hace NavisCoord?

Horizun Group, firma de ingeniería digital para construcción con sede en Miami, USA, desde 2018. También hace los servidores MCP de Autodesk Revit, Civil 3D, Microsoft Project y Power BI, todo en [horizunhub.com](https://horizunhub.com/?utm_source=github&utm_medium=readme&utm_campaign=naviscoord-mcp).

## Documentación

| Documento | Qué cubre |
|---|---|
| [Inicio rápido](docs/QUICKSTART.es.md) · [Instalación](docs/INSTALL.md) | Primer uso y cada cliente |
| [Guía de herramientas](docs/TOOLS.md) | Las 53 herramientas |
| [Perfiles](docs/PROFILES.md) | Disciplinas, tolerancias y reglas de tu estándar |
| [Registro de verificación del lanzamiento](docs/RELEASE-1.0-VERIFICATION.md) | Pruebas automatizadas, pruebas en Navisworks y comprobaciones en clientes |
| [Privacidad](docs/PRIVACY.md) · [Modelo de seguridad](docs/SECURITY-MODEL.md) | Qué protege y cómo |

Si te resulta útil, comparte un caso reproducible sin datos confidenciales y añade una estrella al repositorio.

## Licencia y marcas

MIT. Ver [LICENSE](LICENSE) y [NOTICE](NOTICE). Autodesk y Navisworks son marcas registradas de Autodesk, Inc. NavisCoord no está afiliado a Autodesk, OpenAI ni Anthropic, ni cuenta con su respaldo.
