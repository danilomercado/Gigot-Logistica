---
name: Reparto
mode: operate
platform: android
---

# Diseño

Fuente de verdad visual. Las capturas de cada pantalla están en `docs/diseno/pantallas/` y la lámina de marca en `docs/diseno/marca.png`: la app tiene que verse igual.

## Idea
**La dirección manda, el camino se ve.** Una herramienta de trabajo, no una app llamativa: fondo gris claro, paneles blancos, una tarjeta grafito con la parada actual y números enormes. El logo es una R cuya pata es un camino que termina en una parada (un punto); esa misma idea aparece en "Después", donde las próximas paradas van unidas por una línea de puntos. Un solo acento, verde apagado, marca lo que importa ahora.

## Escena
De día, al sol, parado en la vereda, con una mano. Tema claro. El oscuro queda para después.

## Logo
- Una R de un solo trazo (grosor 26 sobre 256), terminales redondos, con la pata curva rematada en un punto.
- Archivos: `docs/diseno/logo/reparto-simbolo.svg`, `reparto-app-icon.svg` (fondo verde, R blanca, punto blanco) y `reparto-app-icon-512.png`.
- Funciona en 16 px y en una sola tinta. No usar pins de mapa ni cajas.

## Colores

| Token | Valor | Uso |
|---|---|---|
| `--fondo` | `#F2F3F1` | Fondo de todas las pantallas |
| `--panel` | `#FFFFFF` | Paneles y barra de navegación |
| `--borde` | `#E2E5E2` | Divisores y bordes |
| `--tinta` | `#171B1D` | Texto principal |
| `--tinta-2` | `#566066` | Texto secundario |
| `--noche` | `#252B2E` | Tarjeta de la parada actual, cabeceras oscuras |
| `--noche-2` | `#394044` | Superficies sobre `--noche` |
| `--acento` | `#2F7D6B` | Acción principal, parada actual, progreso, entregado |
| `--acento-suave` | `#D3E8DD` | Pestaña activa, íconos, botones secundarios, entregado (fondo) |
| `--acento-tinta` | `#1E5A4C` | Texto sobre `--acento-suave` |
| `--sobre-noche` | `#B9D9CC` | Etiquetas y enlaces sobre `--noche` |
| `--ocre` | `#C9962B` | Aviso "sin internet" y no estaba |
| `--ocre-suave` | `#F7EBD2` | No estaba, avisos (fondo) |
| `--ocre-tinta` | `#7A5300` | Texto sobre `--ocre-suave` |
| `--error` | `#B03A2E` | Errores y vuelto |

Sin azul, sin rosa, sin violeta, sin degradés. El verde es la acción y lo hecho; el ocre, lo que requiere atención. Blanco sobre `--acento` da unos 5:1 y `--acento-tinta` sobre `--acento-suave` más de 7:1; verificar con herramienta al implementar los tokens. Nunca depender solo del color: "Entregado" y "No estaba" siempre llevan texto.

## Tipografía
- **Bricolage Grotesque** (700 y 800): solo direcciones, números grandes, títulos de pantalla y logotipo.
- **Hanken Grotesk** (500 a 800): todo lo demás, con números alineados. Se lee bien al sol.
- Ambas incluidas en la app (subset latino), sin cargar de internet.

| Rol | Tamaño | Fuente |
|---|---|---|
| Altura de la calle (1820) | 44 | Bricolage 800, tracking -0,04em |
| Cifras (total, monto) | 28 a 36 | Bricolage 800 |
| Título de pantalla | 22 | Bricolage 800 |
| Dirección, nombres, botones | 15 a 17 | Hanken 700 a 800 |
| Cuerpo y secundario | 13 a 14 | Hanken 500 a 600 |
| Etiqueta de panel | 12, mayúsculas | Hanken 700 |

Usar `rem`: respeta el tamaño de letra del sistema.

## Forma
- Radios: tarjeta de parada 28, paneles 24, filas 20, botones 16 a 18, chips 999.
- Botones principales de 56 a 64 de alto. Mínimo táctil 44 con separación.
- Márgenes de pantalla 20; separación entre paneles 12 a 14.
- Sin sombras, salvo la parada que se arrastra en Ordenar.

## Navegación
Barra inferior con 4 destinos: **Ahora**, **Recorrido**, **Cierre**, **Más**. Activa: pastilla `--acento-suave`, ícono y texto `--acento-tinta`. Las pantallas de Más (Cargar campaña, Escanear, Ordenar, Sin ubicar, Tabla, Avisos, Bloqueo) conservan la barra y respetan el Atrás del sistema. Escanear y Bloqueo son pantalla completa.

## Pantallas (capturas en `docs/diseno/pantallas/`)
1. **Ahora**: marca y "Reparto 827", contador "33 de 105" y barra de progreso. Tarjeta grafito con la altura enorme, la calle, la clienta, el monto a cobrar, "Cómo llego" y "Entregado", y "No estaba" debajo. Panel "Después" con las próximas paradas unidas por una línea de puntos.
2. **Recorrido**: filtros Todas / Faltan / Hechas / No estaba y lista con la parada actual con borde verde y la palabra "Ahora".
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
