---
name: Reparto
mode: operate
platform: android
---

# Diseño

Fuente de verdad visual. Las capturas de cada pantalla están en `docs/diseno/pantallas/` y la lámina de marca en `docs/diseno/marca.png`: la app tiene que verse igual. Prototipo: https://claude.ai/artifact/HNFm3NVz8hUu3c142Jxc2m

## Idea
**La dirección manda, el camino se ve.** Paneles claros sobre un fondo lavanda muy suave, una tarjeta noche con la parada actual y números enormes. El logo es una R cuya pata es un camino que termina en una parada (un aro); esa misma idea aparece en "Después", donde las próximas paradas van unidas por una línea de puntos. Un solo acento, violeta, marca lo que importa ahora.

## Escena
De día, al sol, parado en la vereda, con una mano. Tema claro. El oscuro queda para después.

## Logo
- Una R de un solo trazo (grosor 26 sobre 256), terminales redondos, con la pata curva rematada en un aro.
- Archivos: `docs/diseno/logo/reparto-simbolo.svg`, `reparto-app-icon.svg` (fondo violeta, R blanca, aro noche) y `reparto-app-icon-512.png`.
- Funciona en 16 px y en una sola tinta. No usar pins de mapa ni cajas.

## Colores

| Token | Valor | Uso |
|---|---|---|
| `--fondo` | `#F4F1FA` | Fondo de todas las pantallas |
| `--panel` | `#FFFFFF` | Paneles y barra de navegación |
| `--borde` | `#E3DDF0` | Divisores y bordes |
| `--tinta` | `#1B1038` | Texto principal y tarjeta de la parada |
| `--tinta-2` | `#5F5675` | Texto secundario |
| `--acento` | `#6C2BD9` | Acción principal, parada actual, progreso |
| `--acento-suave` | `#EDE4FF` | Pestaña activa, íconos, botones secundarios |
| `--acento-tinta` | `#5B21B6` | Texto sobre `--acento-suave` |
| `--sobre-noche` | `#CDB8FF` | Etiquetas y enlaces sobre la tarjeta noche |
| `--entregado` | `#0F7B4F` | Entregado (fondo suave `#DDF3E8`) |
| `--no-entregado` | `#B4510A` | No estaba (fondo suave `#FFEBD6`) |

Sin azul, sin rosa, sin degradés. Verde y naranja solo para entregado y no estaba. Contraste AA a verificar con herramienta al implementar los tokens (el violeta sobre blanco da alrededor de 7:1).

## Tipografía
- **Unbounded** (500 y 700): solo direcciones, números grandes, títulos de pantalla y logotipo. Ancha y con carácter.
- **Figtree** (500 a 800): todo lo demás. Se lee bien al sol.
- Ambas incluidas en la app (subset latino), sin cargar de internet.

| Rol | Tamaño | Fuente |
|---|---|---|
| Altura de la calle (1820) | 44 | Unbounded 700, tracking -0,04em |
| Cifras (total, monto) | 28 a 36 | Unbounded 700 |
| Título de pantalla | 22 | Unbounded 700 |
| Dirección, nombres, botones | 15 a 17 | Figtree 700 a 800 |
| Cuerpo y secundario | 13 a 14 | Figtree 500 a 600 |
| Etiqueta de panel | 12, mayúsculas | Figtree 700 |

Usar `rem`: respeta el tamaño de letra del sistema.

## Forma
- Radios: tarjeta de parada 28, paneles 24, filas 20, botones 16 a 18, chips 999.
- Botones principales de 56 a 64 de alto. Mínimo táctil 44 con separación.
- Márgenes de pantalla 20; separación entre paneles 12 a 14.
- Sin sombras, salvo la parada que se arrastra en Ordenar.

## Navegación
Barra inferior con 4 destinos: **Ahora**, **Recorrido**, **Cierre**, **Más**. Activa: pastilla `--acento-suave`, ícono y texto `--acento`. Las pantallas de Más (Cargar campaña, Escanear, Ordenar, Sin ubicar, Tabla, Avisos, Bloqueo) conservan la barra y respetan el Atrás del sistema. Escanear y Bloqueo son pantalla completa.

## Pantallas (capturas en `docs/diseno/pantallas/`)
1. **Ahora**: marca y "Reparto 827", contador "33 de 105" y barra de progreso. Tarjeta noche con la altura enorme, la calle, la clienta, el monto a cobrar, "Cómo llego" y "Entregado", y "No estaba" debajo. Panel "Después" con las próximas paradas unidas por una línea de puntos.
2. **Recorrido**: filtros Todas / Faltan / Hechas / No estaba y lista con la parada actual con borde violeta y la palabra "Ahora".
3. **Cierre**: total cobrado con barra efectivo / transferencias, entregados y no estaba, "Cómo pagaron" forma por forma (mitad y mitad en sus dos partes, pago parcial con lo que se debe) y botón de WhatsApp.
4. **Más**: lista de accesos con el contador de "Sin ubicar".
5. **Escanear**: cámara y hoja de resultado. Casos: "La conozco", clienta nueva y "no está en la lista, cargá primero la campaña".
6. **Cargar campaña**: pasos, elegir archivo y archivo leído.
7. **Tabla**, 8. **Ordenar** (arrastrar con agarre), 9. **Sin ubicar** (sugerencia "¿Será…?" con Sí o Otra), 10. **Avisos**, 11. **Bloqueo** (abrir con la huella o PIN).

Las pantallas "¿Cómo pagó?" y "¿Qué pasó?" (hojas inferiores) no están en las capturas: mantener la grilla y los motivos definidos en `PRODUCT.md` y `PLAN.md`, con estos colores y letras.

## Movimiento
- Corto y solo para confirmar: al entregar, la parada sale 24 px a la izquierda con fundido (220 ms) y entra la siguiente. Solo `transform` y `opacity`.
- Curva `cubic-bezier(0.23, 1, 0.32, 1)`. Nunca `ease-in`. Presión de botón: escala 0,97 en 120 ms.
- Nada que se repita solo. Con animaciones desactivadas, cambio instantáneo.

## Rendimiento (Motorola de gama media)
- Barras y anillos con CSS, sin librerías de gráficos ni mapas. Íconos SVG en línea.
- Dos fuentes con subset latino. Listas de más de 150 filas: dibujar solo lo visible.
