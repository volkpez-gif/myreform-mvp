# Myreform · MVP (fase 4 del hackatón)

Myreform es una app para empresas de reformas que coordinan gremios. Convierte el mensaje del cliente (un WhatsApp, una nota de voz transcrita o un correo) en un presupuesto por partidas y gremios, deja claro qué precios faltan de los otros gremios y permite corregirlo antes de enviarlo.

**App publicada:** https://claude.ai/artifact/AzsKawRMp6fNghEUxgZDgx (hace falta iniciar sesión en Claude).

## Qué hace

- **Bandeja de solicitudes:** muestra el mensaje original del cliente al lado del presupuesto entendido, con filtros y buscador.
- **Lo que la app ha supuesto:** enseña cada dato que el cliente no dio y que la app ha rellenado.
- **Corregir:** permite editar partidas, cantidades, precios y gremios. La app cuenta los cambios sobre lo que entendió la IA, y esa es la métrica de calidad del MVP.
- **Pedir precio / Apuntar precio:** prepara el WhatsApp para el fontanero o el electricista con sus partidas. Cuando el gremio contesta, se apuntan sus precios y el presupuesto se recalcula.
- **Mi empresa y tarifa:** cada empresa guarda sus datos y sus precios. La IA usa los precios al leer cada mensaje nuevo.
- **Nueva solicitud:** se pega un mensaje y la IA (Claude) lo convierte en partidas.
- **Copiar para WhatsApp:** deja el presupuesto listo para enviar al cliente.
- **Presupuesto para el cliente:** muestra el presupuesto con los datos de la empresa, el número, la validez de 30 días y las condiciones, y lo descarga en PDF (generado en el navegador con jsPDF 4.2.1).

## El mapa: el valor, el camino y las piezas

**El valor.** Lo que retrasa el presupuesto es esperar los precios de los otros gremios. Me lo contaron el carpintero y el albañil en las conversaciones de la fase 2.

**El camino.** Entra el mensaje → la app lo entiende y lo separa por gremios → el profesional lo corrige → sale al cliente.

| Pieza | Por qué esta |
| --- | --- |
| Una sola página HTML con JavaScript, sin framework | Es simple de mantener y no necesita compilar nada |
| Artifact de Claude con base de datos de documentos | Cuesta 0 € al mes y ya trae login, base de datos y hosting |
| Lectura con IA mediante la capacidad `sample` (Claude) | Es la parte difícil. Se llama con la cuenta de quien usa la app, así que no hay llaves en el código |
| Reglas de acceso en la base de datos | La demo la lee todo el que tiene acceso, pero solo la escribe el dueño. Cada usuario tiene su bandeja privada en `data/users/<id>` |

## Seguridad

- No hay ninguna clave ni token en el código.
- Las reglas de la base de datos son estas: `solicitudes` y `config` se leen con acceso de lectura y solo las escribe el dueño, y `data/users/<id>` solo lo ve cada usuario.
- Todo el texto que viene del cliente o de la base de datos se escapa antes de mostrarlo.

## Estructura de datos

- `solicitudes/<id>`: cliente, canal, mensaje, obra, dirección, `partidas[]` (gremio, concepto, cant, ud, precio, origen), `ia[]` (lo que entendió la app), supuestos, estado, corregido, cambios y pedidos por gremio.
- `config/tarifa`: la tarifa y los datos de empresa de la demo (`items`, `empresa`).
- `data/users/<id>/<solicitud>` y `data/users/<id>/tarifa`: la bandeja y la tarifa privadas de cada usuario.

## Datos de ejemplo

Las 6 solicitudes de la demo son inventadas pero realistas. Los precios son una tarifa de referencia estimada, sin fuente oficial, y cada empresa la cambia en **Mi tarifa**.

## Archivos

- `index.html`: la app.
- `docs/presentacion-fase4.html`: la presentación de la fase 4.
