---
name: Reparto
mode: operate
platform: android
---

# Diseño

## Idea
**Paneles claros, la dirección manda.** Un tablero de trabajo ordenado: fondo gris muy claro, paneles blancos redondeados y números grandes. Cada pantalla tiene una sola cosa protagonista: en Ahora, la altura de la calle; en Cierre, la plata cobrada. Un solo acento, fucsia, marca lo que importa ahora (la parada actual, la acción principal, el dato que hay que mirar).

Referencia de estilo que eligió Danilo: tableros de operaciones con widgets, mucho aire, gráficos simples. Los controles son los de Android de siempre.

## Escena
De día, al sol, parado en la vereda, con una mano. Tema claro: es el que mejor se lee al sol y en una pantalla LCD gasta lo mismo que uno oscuro. El oscuro queda para después.

## Colores

| Token | Valor | Uso |
|---|---|---|
| `--fondo` | `#F2F3F6` | Fondo de todas las pantallas |
| `--panel` | `#FFFFFF` | Paneles, hojas inferiores, barra de navegación |
| `--borde` | `#E4E6EC` | Borde de paneles (1 px) y divisores |
| `--suave` | `#F7F8FA` | Opciones dentro de un panel, campos secundarios |
| `--tinta` | `#16181D` | Texto principal, botón oscuro (Siguiente, Compartir) |
| `--tinta-2` | `#5B6170` | Texto secundario y etiquetas |
| `--acento` | `#D61F63` | Acción principal (Cómo llego, Cargar), parada actual, barras destacadas |
| `--acento-suave` | `#FDE7EF` | Fondo de chips, fila actual, pestaña activa |
| `--acento-tinta` | `#A3164B` | Texto sobre `--acento-suave` |
| `--grafico-suave` | `#F6C3D6` | Barras no destacadas |
| `--entregado` | `#127A43` | Botón Entregado, estado entregado |
| `--entregado-suave` | `#E3F3EA` | Fondo de estado entregado (texto `#0E5E35`) |
| `--no-entregado` | `#B4400A` | Botón No entregado, estado no entregado |
| `--no-entregado-suave` | `#FCEBDD` | Fondo de estado no entregado (texto `#8A3207`) |

Contrastes verificados: todo el texto pasa AA (blanco sobre `--acento` 4,96:1; `--tinta-2` sobre blanco 6,2:1). Sin azul, sin violeta, sin degradés, sin vidrio.

## Tipografía
Una sola familia: **Geist** (400 a 800, variable), incluida en la app. Números tabulares en montos, paradas y horas.

| Rol | Tamaño | Peso | Uso |
|---|---|---|---|
| Altura | 80 / 80, tracking -0,05em | 800 | El número de la casa en Ahora |
| Calle | 30 / 34, tracking -0,02em | 700 | La calle en Ahora |
| Cifra | 46 / 52 | 800 | Total cobrado en Cierre |
| Título | 22 / 28 | 700 | Título de pantalla |
| Destacado | 18 / 24 | 700 | Nombres, filas de lista, botones |
| Cuerpo | 17 / 23 | 400 | Texto general |
| Etiqueta | 15 / 20 | 600 | Etiquetas de panel. Nunca menos de 14 |

En `rem`: respeta el tamaño de letra del sistema.

## Forma y medidas
- Radios: paneles 22 px, botones 16 a 18 px, filas 16 px, chips 999 px.
- Paneles con borde de 1 px y sin sombra (más liviano y más limpio). Sombra solo en la barra flotante de Ordenar.
- Botones principales de 60 a 64 dp de alto. Mínimo táctil 48 dp, con 8 dp de separación.
- Márgenes de pantalla de 12 px; separación entre paneles de 10 px; relleno interno de 16 a 18 px.

## Navegación
Barra inferior de Android con 4 destinos: **Ahora**, **Recorrido**, **Cierre**, **Más**. Pestaña activa con pastilla `--acento-suave`, ícono y texto `--acento-tinta`. Las pantallas de Más (Escanear, Cargar campaña, Tabla, Clientas nuevas, Avisar, Ordenar) tienen flecha para volver y respetan el Atrás del sistema.

## Pantallas
- **Ahora**: arriba "Reparto 004" y un anillo con las paradas hechas. Panel de la parada: chip oscuro "Parada 33", calle, altura enorme, entrecalles, botón "Cómo llego" y botón de WhatsApp. Panel de la clienta: iniciales, nombre, bultos y monto a cobrar. Panel "Después" con las dos que siguen. Abajo: No entregado (contorno naranja) y Entregado (verde).
- **¿Cómo pagó?** (hoja inferior): grilla con "Todo en efectivo" ancho y verde arriba; debajo Transferencia, Mitad y mitad, Pagó una parte y Con la gerente. Mitad y mitad pide los dos montos y completa uno solo. Si la parada no cobra, no aparece.
- **¿Qué pasó?** (hoja inferior): los 8 motivos en grilla de 2 columnas.
- **Recorrido**: buscador, control segmentado Todas / Faltan / Hechas, lista con número en cuadrado (verde con tilde, naranja con cruz, fucsia la actual con la palabra "Ahora").
- **Cierre**: total cobrado; barra efectivo/transferencias con sus montos; "tendrías que tener $X en efectivo"; entregados y no entregados; "Cómo pagaron" forma por forma con cantidad y monto (mitad y mitad muestra sus dos partes, pago parcial muestra lo que se debe); entregas por hora; botón para mandar el cierre por WhatsApp.
- **Escanear**: cámara arriba, panel de resultado abajo con tres casos: "Ya la conozco", "Clienta nueva, revisá" (dirección y teléfono editables) y "No está en la lista" (remito de una campaña sin cargar: lleva a Cargar campaña).

## Movimiento
- Unas 100 paradas por día: el movimiento es corto y solo confirma (criterio de Emil Kowalski).
- Curvas: `--ease-out: cubic-bezier(0.23, 1, 0.32, 1)`; hojas inferiores `cubic-bezier(0.32, 0.72, 0, 1)`. Nunca `ease-in`.
- **Al entregar**: los paneles de la parada salen 24 px a la izquierda con fundido (220 ms) y los de la siguiente entran desde la derecha. Solo `transform` y `opacity`.
- Presión de botones: escala 0,97 en 120 ms. Hojas inferiores: 280 ms. Snackbar con Deshacer, 6 s.
- Nada que se repita solo (sin pulsos, sin cargas animadas infinitas). Con animaciones desactivadas: cambio instantáneo.

## Rendimiento (Motorola de gama media)
- Gráficos con CSS (barras con `div`, anillo con `conic-gradient`), sin librerías de gráficos ni mapas.
- Una fuente variable incluida (unos 70 KB). Íconos SVG en línea, sin paquetes de íconos.
- Listas largas: solo se dibuja lo visible si pasan de 150 filas.

## Prototipo
https://claude.ai/artifact/Xz8Cx5ZSvrAoEYGssgXGEb, página "Diseño completo": Ahora, Cierre, Recorrido, Más, Escanear, Cargar campaña, La Tabla, Ordenar y pasar, Clientas nuevas, Avisar, Abrir la app. Datos inventados.

## Lo que no se hace
- Tarjetas iguales con ícono en círculo como estructura, números 01/02/03, etiquetas chiquitas sobre cada título.
- Texto con degradé, vidrio, sombras duras, bordes de color solo de un lado.
- Emojis como íconos.
- Estados indicados solo por color: siempre ícono y palabra.
- Modales cuando alcanza una hoja inferior.
