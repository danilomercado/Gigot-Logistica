---
name: Reparto Gigot
mode: operate
platform: android
---

# Diseño

## Idea
**El remito en el tablero.** El repartidor trabaja con un clipboard: el remito de arriba es la parada que toca. La app es eso: un tablero azul birome y, encima, una hoja blanca con la dirección enorme. Cuando entrega, la hoja se va y aparece la siguiente, como cuando da vuelta el remito.

El mundo pone solo cuatro cosas: tipografía, colores, densidad y ese gesto. Los controles son los de Android de siempre.

## Escena
De día, al sol, parado en la vereda con el clipboard en la otra mano. Por eso el tema claro es el principal: hoja blanca y tinta casi negra, el máximo contraste posible. El oscuro existe para cargar remitos de noche.

## Colores
Estrategia: **tablero comprometido**. El azul cubre el fondo y la barra superior; las hojas son blancas; el color de estado solo aparece donde significa algo.

| Token | Claro | Oscuro | Uso |
|---|---|---|---|
| `--tablero` | `#1F3A93` | `#0E1A40` | Fondo detrás de las hojas, barra superior |
| `--tablero-tinta` | `#FFFFFF` | `#E6EBF7` | Texto sobre el tablero |
| `--hoja` | `#FFFFFF` | `#1A2134` | Superficie de cada parada |
| `--tinta` | `#14171F` | `#F2F4F8` | Texto principal |
| `--tinta-2` | `#4A5160` | `#B4BCCC` | Texto secundario (nunca gris sobre color) |
| `--linea` | `#D3D9E4` | `#2E3850` | Bordes y divisores |
| `--birome` | `#1F3A93` | `#8FA8FF` | Acción principal (Navegar), selección |
| `--carton` | `#EAD6B2` | `#3A2F1E` | Panel de la caja: bultos y artículos sueltos |
| `--carton-tinta` | `#4E3A1C` | `#F0DDBA` | Texto sobre cartón |
| `--entregado` | `#127A43` | `#5BD196` | Estado entregado |
| `--no-entregado` | `#A65308` | `#F2A65A` | Estado no entregado |
| `--error` | `#B3261E` | `#FF8A80` | Errores |

Sin violeta, sin degradés, sin vidrio.

## Tipografía
Una sola familia: **Atkinson Hyperlegible Next** (400, 600, 800), incluida en la app. Está hecha para que cada letra se distinga con poca visión: sirve al sol y para gente mayor. Números tabulares en montos y paradas.

| Rol | Tamaño | Peso | Uso |
|---|---|---|---|
| Dirección | 40 / 44 | 800 | La calle y el número de la parada actual |
| Título | 26 / 30 | 800 | Títulos de pantalla, monto a cobrar |
| Destacado | 20 / 26 | 600 | Nombre de la clienta, botones |
| Cuerpo | 18 / 26 | 400 | Texto general |
| Chico | 16 / 22 | 600 | Etiquetas. Nunca menos de 16 |

En `sp`/`rem`: respeta el tamaño de letra del sistema.

## Forma y medidas
- Radio: hojas 20 px, botones 16 px, chips 999 px.
- Botón principal: 56 dp de alto, ancho completo. Mínimo táctil: 48 dp, con 8 dp de separación.
- Acciones principales abajo, al alcance del pulgar.
- Espaciado en pasos de 4: 8, 12, 16, 24, 32.
- Sombra solo en la hoja sobre el tablero: `0 8px 24px rgb(0 0 0 / .18)`.

## Componentes
- **Hoja de parada**: el clip arriba (barra corta, solo decoración funcional: marca cuál es la hoja actual), dirección, entrecalles, localidad · barrio, nombre, monto, panel de cartón con bultos y sueltos.
- **Botones**: relleno birome (Navegar), relleno verde (Entregado), contorno ámbar (No entregado), texto (acciones secundarias).
- **Hoja inferior** (bottom sheet) para elegir motivo de no entrega: 8 botones grandes con las palabras del remito.
- **Hoja "¿Cómo pagó?"**: "Todo en efectivo" grande y primero; después Transferencia, Mitad y mitad, Pagó una parte y Queda con la gerente. Si la parada no cobra, no aparece.
- **Snackbar** para confirmar con **Deshacer**, 6 segundos.
- **Filas de lista**: número de parada, dirección en 20 px, nombre, estado con ícono y palabra.
- **Íconos**: Material Symbols Rounded, trazo 2, tamaño 24 o 28.

## Movimiento
- Se marcan unas 100 paradas por día: el movimiento es corto y solo confirma. Criterio de Emil Kowalski: lo que se repite mucho casi no se anima.
- Curvas: `--ease-out: cubic-bezier(0.23, 1, 0.32, 1)` para todo lo que entra o sale; `--ease-hoja: cubic-bezier(0.32, 0.72, 0, 1)` para hojas inferiores. Nunca `ease-in`.
- **El gesto propio**: al confirmar la entrega, la hoja sube un poco y se va (220 ms, `--ease-out`, solo `transform` y `opacity`) con el sello "Entregado". La siguiente ya está debajo. Con animaciones desactivadas: fundido de 150 ms.
- Presión de botones: escala 0,98 en 120 ms. Hojas inferiores: 280 ms. Snackbar: transición, no keyframes, para que se pueda interrumpir.
- Nada de entradas animadas, rebotes ni `scale(0)`.

## Prototipo
Pantallas navegables: https://claude.ai/artifact/Xz8Cx5ZSvrAoEYGssgXGEb (Hoy, Parada, Lista, Escanear, Cargar campaña, Tabla). Datos inventados.

## Lo que no se hace
- Tarjetas iguales con ícono en círculo, etiquetas chiquitas sobre títulos, números 01/02/03.
- Texto con degradé, vidrio, sombras duras.
- Emojis como íconos.
- Estados indicados solo por color.
- Ventanas emergentes (modales) cuando alcanza una hoja inferior o algo en la misma pantalla.
