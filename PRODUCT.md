# Product

## Platform
android

## Stack
React 19 + TypeScript + Vite, empaquetado como APK con Capacitor 8. SQLite cifrado en el celular. Sin backend.

## Users
- **El repartidor** (papá de Danilo): 20 años repartiendo para Gigot en las zonas 813, 814, 815 y 827. Usa el celular para WhatsApp y poco más. Trabaja en la calle, al sol, con los remitos en un clipboard en una mano y el celular en la otra, entrando y saliendo de un vehículo. A veces sin señal.
- **La tía**: arma los papeles que van a Buenos Aires (la `Tabla`, rechazos, liquidación). Tampoco es usuaria técnica.
- **El compañero de reparto**: recibe paradas que le pasa el repartidor. Puede no tener la app.

## Product Purpose
Decirle al repartidor **a dónde ir ahora**: la dirección de la próxima parada, en el orden que él ya conoce, con un toque para navegar y un toque para marcarla. Al final del día, decirle **cuánto cobró y cómo**. Después, ahorrar el trabajo a mano: ordenar remitos, pasar paradas y armar la `Tabla`.

## Positioning
No es un ruteador. Respeta el orden que el repartidor armó en 20 años y lo guarda para siempre. Es una herramienta propia de la familia, no oficial de Gigot, y no le pide nada a Gigot.

## Operating Context
- Pantalla vista a pleno sol, de un vistazo, entre parada y parada.
- Una mano libre. Dedos grandes, a veces con guantes o transpirados.
- Sin internet en parte del recorrido. Todo lo de la calle funciona sin señal.
- Carga de campaña y escaneo de remitos: en casa, con tiempo, de noche.
- Lleva efectivo: nada que muestre dónde está en tiempo real.

## Capabilities and Constraints
- Importa `laparto` y `sinpiq` (.xls). Escanea el Code 128 del remito y lee el domicilio impreso.
- Guarda el GPS al entregar. Abre Google Maps para navegar.
- Avisos por WhatsApp los manda la persona; la app solo arma el mensaje.
- Genera la `Tabla` en el formato exacto que espera Buenos Aires.
- Hace el **cierre del reparto**: cuánto cobró en efectivo y por transferencia, cómo pagó cada una, qué se debe y qué quedó con la gerente.
- Tiene que ser liviana: el papá usa un Motorola de gama media.

## Brand Commitments
Se llama **Reparto**. Sin la marca de Gigot: la app no es oficial y el núcleo tiene que servir para otras empresas. Estilo que eligió Danilo: paneles claros tipo tablero de operaciones, acento verde apagado sobre grafito y gris claro, sin azul, rosa ni violeta.

## Evidence on Hand
- Archivos reales de la 813 y la 827 (no se suben a git).
- Fotos de dos remitos: código de barras `AACC` + cuenta, domicilio, entrecalles, teléfono.

## Product Principles
1. **La dirección manda.** Lo más grande de la pantalla es a dónde ir.
2. **Un toque por parada.** Navegar, Entregado o No entregado. Nada más en el camino.
3. **Todo se deshace.** Ningún toque equivocado cuesta caro.
4. **Palabras de él.** "No tiene el pago", "No responde llamado", "Reparto 004". Nada de jerga técnica.
5. **Funciona sin señal.** Si algo necesita internet, lo dice y espera.

## Accessibility & Inclusion
- Usuarios mayores, con poca práctica en celulares: texto base de 18 px, nunca menos de 16 px.
- Contraste alto (AA como mínimo, apuntando a AAA en dirección y montos) para leer al sol.
- Objetivos táctiles de 56 dp en acciones principales, 48 dp como mínimo, 8 dp entre ellos.
- El estado nunca depende solo del color: siempre lleva palabra e ícono.
- Respeta el tamaño de letra del sistema y la opción de quitar animaciones.
