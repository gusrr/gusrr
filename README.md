# Gustavo Rivas

**Desarrollador full stack.** Hago sistemas completos: base de datos, API, web, app móvil y el servidor donde corren.

*Full-stack developer working with TypeScript, React, Node.js, PostgreSQL and React Native.*

## ERP para una empresa de transporte

Contabilidad, facturación electrónica, viajes, flota, personal y clientes en un solo sistema. La oficina lo usa desde la web y los choferes desde una app móvil.

<p><picture>
  <source media="(prefers-color-scheme: dark)" srcset="erp-oscuro.svg">
  <img src="erp-claro.svg" width="640" alt="La web de la oficina, la app de choferes y un asistente de IA usan una misma API, que se conecta con PostgreSQL, la facturación electrónica y la lectura de documentos con IA">
</picture></p>

| 42.000 | 291 | 66 |
|:---:|:---:|:---:|
| líneas de TypeScript | rutas de API | modelos de datos |

- **No pierde el recorrido si se corta la señal.** La app guarda los puntos de GPS en el teléfono y borra cada uno recién cuando el servidor confirma que lo recibió.
- **El chofer no ve montos comerciales.** La API los quita antes de responder, y hay pruebas que fallan si alguno se escapa.
- **El dinero se prueba.** Totales de factura, descuentos de nómina y períodos contables cerrados se verifican en cada cambio.
- **Menos carga a mano.** Lee comprobantes a partir de una foto y completa los datos del registro.

## Mezcla, una consola de DJ en el navegador

<img src="mezcla.gif" width="880" alt="Mezcla con dos temas sonando sincronizados: formas de onda en movimiento, dos platos girando, mezclador y botones de efectos">

Dos platos con scratch, sincronización, efectos al ritmo, grabación y soporte para controladores MIDI. Está hecha en JavaScript con Web Audio, sin ninguna dependencia.

- **Escucha el tema antes de que lo toques.** Detecta tempo, primer golpe y tonalidad, y marca qué temas combinan entre sí.
- **Cambia la velocidad sin cambiar el tono,** con un algoritmo WSOLA propio que corre en el hilo de audio.
- **Tiene 72 pruebas unitarias y 29 verificaciones en un navegador real,** que miden desde el tempo detectado hasta la deriva entre lo que suena y lo que se ve.

## Cómo trabajo

Programo con asistentes de IA y les exijo las mismas pruebas que al resto del código. Para Mezcla le pedí siete módulos a un modelo que corre en mi computadora: tres pasaron todas las pruebas y los otros cuatro los reemplacé.

| Área | Herramientas |
|---|---|
| **Web** | React, TypeScript, Vite, Tailwind CSS |
| **Servidor** | Node.js, Express, Prisma, PostgreSQL |
| **Móvil** | React Native, Expo |
| **Infraestructura** | Linux, Docker, GitHub Actions, Cloudflare Pages |
| **Automatización e IA** | Python, Bash, MCP, modelos locales con llama.cpp |

<sub>El código de los dos proyectos es privado. Las cifras salen de ese código, revisado en diciembre de 2026.</sub>
