<div align="center">

<img src="docs/diseno/logo/reparto-app-icon-512.png" width="96" alt="Logo de Reparto: una R cuya pata es un camino que termina en una parada">

# Reparto

**La app que le dice al repartidor a dónde ir ahora, cuánto cobrar y cómo le pagaron.**

Android · funciona sin internet · pensada para usarse al sol y con una mano

<br>

<img src="docs/diseno/pantallas/01-ahora.png" width="200" alt="Pantalla Ahora: la dirección de la parada 33, Buenos Aires 1820, con el monto a cobrar y los botones Cómo llego y Entregado">
&nbsp;
<img src="docs/diseno/pantallas/03-cierre.png" width="200" alt="Pantalla Cierre: total cobrado en el día separado en efectivo y transferencias, y el detalle por forma de pago">
&nbsp;
<img src="docs/diseno/pantallas/02-recorrido.png" width="200" alt="Pantalla Recorrido: la lista de paradas en orden, con las entregadas, la que no estaba y la actual marcada con la palabra Ahora">

</div>

---

## Por qué existe

Mi viejo reparte cosméticos por catálogo desde hace 20 años. Cada campaña llegan cientos de pedidos en Excel y una pila de remitos en papel, que él ordena a mano según un recorrido que tiene en la cabeza. El Excel no trae la dirección, el remito sí; el orden de visita vive en su memoria; y al final del día la plata se cuenta a mano, mezclando efectivo, transferencias, pagos a medias y pedidos que quedan con la gerente.

**Reparto** junta todo eso en el celular: sabe en qué orden va cada clienta, dónde vive, cuánto tiene que cobrar y, al terminar, cuánto cobró y cómo.

## Qué hace

| | |
|---|---|
| **Ahora** | La próxima parada en una tarjeta oscura: la altura enorme, la calle, la clienta y lo que hay que cobrar, con las siguientes paradas debajo. "Cómo llego" abre Google Maps. Un toque para Entregado o No entregado, siempre con Deshacer. |
| **¿Cómo pagó?** | Efectivo, transferencia, mitad y mitad, pagó una parte o queda con la gerente. Los montos se guardan en centavos y siempre suman el total. |
| **Cierre** | El conteo del día: efectivo que tiene que haber en mano, transferencias, cuánto se debe, qué quedó con la gerente y qué vuelve sin entregar. Se manda por WhatsApp en un toque. |
| **Recorrido** | Todas las paradas en el orden del repartidor, con su estado. Se pueden reordenar y pasar a un compañero "solo esta vez" o "para siempre". |
| **Escanear remitos** | Apuntás la cámara al remito: lee el código de barras y la dirección impresa. La primera vez se confirma; las campañas siguientes la app ya sabe dónde vive cada clienta. |
| **La Tabla** | Arma el archivo de orden que se manda a la empresa para que la campaña siguiente llegue ordenada. |

<div align="center">
<img src="docs/diseno/pantallas/05-escanear.png" width="200" alt="Pantalla Escanear: la cámara sobre el código del remito y el resultado, una clienta ya conocida">
&nbsp;
<img src="docs/diseno/pantallas/08-ordenar.png" width="200" alt="Pantalla Ordenar: paradas que se arrastran para cambiar el orden">
&nbsp;
<img src="docs/diseno/pantallas/04-mas.png" width="200" alt="Pantalla Más: cargar campaña, escanear, ordenar, sin ubicar, tabla, avisos, bloqueo y ayuda">
</div>

## Cómo está pensada

- **La dirección manda.** Es lo más grande de la pantalla, porque es lo que se busca parado en la vereda.
- **Sin señal, igual anda.** Todo lo que se usa en la calle vive en el celular. Internet solo hace falta para ubicar direcciones en casa, con WiFi.
- **Respeta el orden de 20 años.** No calcula rutas: guarda el recorrido del repartidor y lo mantiene campaña tras campaña.
- **Nada se pierde por un toque equivocado.** Toda acción de reparto se puede deshacer.
- **Liviana.** Hecha para un Motorola de gama media: sin mapas ni librerías pesadas, dos tipografías y una sola animación.
- **Privada.** Los datos de las clientas quedan cifrados en el celular, detrás de la huella. No hay servidor, y el repartidor lleva efectivo, así que la app nunca comparte su ubicación.

## El diseño

<div align="center">
<img src="docs/diseno/marca.png" width="720" alt="Lámina de marca: logo, paleta grafito y verde, y tipografías Bricolage Grotesque y Hanken Grotesk">
</div>

- **Logo:** una R de un solo trazo. La pata es el camino y termina en un aro, que es la parada. Funciona en 16 px y en una sola tinta. Archivos en [`docs/diseno/logo/`](docs/diseno/logo).
- **Colores:** grafito `#252B2E` para la parada actual, un solo acento verde `#2F7D6B` para la acción principal y lo entregado, sobre un fondo gris claro `#F2F3F1` con paneles blancos. Ocre solo para "no estaba" y avisos. Sin degradés: se ve como una herramienta de trabajo, no como una app llamativa.
- **Letras:** Bricolage Grotesque para direcciones y plata (1820, $48.350) y Hanken Grotesk para todo lo demás, pensada para leerse al sol.
- **Camino:** la línea de puntos que une las próximas paradas repite la idea del logo.

Las 11 pantallas están en [`docs/diseno/pantallas/`](docs/diseno/pantallas) y [`DESIGN.md`](DESIGN.md) explica cada decisión.

## Stack

- **App:** React 19 · TypeScript · Vite · React Router · Zod
- **Android:** Capacitor 8
- **Datos:** SQLite cifrado en el dispositivo, backup propio con AES-GCM
- **Cámara:** ML Kit (código de barras y texto), sin conexión
- **Excel:** SheetJS
- **Calidad:** Biome · Vitest · GitHub Actions
- **Hosting:** ninguno. Costo: $0.

## Estado

En desarrollo. El diseño está cerrado y el plan, partido en tareas chicas, está en [`PLAN.md`](PLAN.md).

| Documento | Qué tiene |
|---|---|
| [`PRODUCT.md`](PRODUCT.md) | Para quién es, en qué contexto se usa y sus principios |
| [`DESIGN.md`](DESIGN.md) | Logo, colores, tipografía, pantallas y movimiento |
| [`CLAUDE.md`](CLAUDE.md) | Cómo funciona el negocio, decisiones y reglas de trabajo |
| [`PLAN.md`](PLAN.md) | Fases y tareas |

Las capturas son del diseño (carpeta `docs/diseno/`) y todos los nombres, direcciones y montos son inventados. Los archivos reales de la empresa nunca entran al repositorio.

---

<div align="center">
Hecho por <a href="https://github.com/danilomercado">Danilo Mercado</a>, para mi viejo.
</div>
