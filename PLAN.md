# Plan

Reglas, formatos y decisiones: ver `CLAUDE.md`.

**La app sirve en la calle al terminar la Fase 2.** La primera campaña se usa en paralelo con los remitos, sin dejar el papel.

## Fase 1: base

### T1.1 Proyecto base y controles
- Objetivo: proyecto React + TypeScript que compila, con lint, tests y CI.
- Archivos: `.gitignore`, configuración de Vite/Biome/Vitest, `.github/workflows/ci.yml`.
- Detalle: el `.gitignore` ya está en el repo: revisarlo y no sacarle reglas. Los archivos reales de Gigot nunca se copian al repo.
- Seguridad: antes del primer commit, `git status` no muestra ningún Excel ni foto.
- Criterios de aceptación: `npm run check`, `npm test` y `npm run build` pasan local y en CI.
- Tests: uno mínimo que renderiza la app.
- Estado: pendiente

### T1.2 APK en el celular
- Objetivo: la app vacía instalada en el celular del papá.
- Archivos: `capacitor.config.ts`, `android/`, `AndroidManifest.xml`.
- Detalle: Capacitor 8. Id `com.danilo.reparto`: no usar la marca Gigot, porque la app no es oficial.
- Seguridad: `allowBackup="false"`. Sin permisos todavía.
- Criterios de aceptación: abre en el celular en modo avión.
- Tests: prueba manual; anotar modelo y versión de Android en este archivo.
- Estado: pendiente

### T1.3 Base de datos cifrada
- Objetivo: SQLite cifrado con las tablas iniciales.
- Archivos: `src/db/conexion.ts`, `src/db/migraciones.ts`.
- Detalle: tablas: `clienta` (cuenta PK texto, zona, nombre, localidad, barrio, referencia, domicilio, telefono, lat, lng, precision_m, reparto, posicion), `campania` (id, zona, numero, anio, activa; unique zona+numero+anio), `pedido` (numero, campania_id, cuenta, orden, bultos, centavos, reparto, posicion, estado, motivo, entregado_en, pago_forma, pago_efectivo_cent, pago_transf_cent, debe_cent; PK campania_id+numero). `pago_forma`: efectivo, transferencia, mixto, parcial, gerente, `item_suelto` (campania_id, pedido, codigo, descripcion, cantidad; PK campania_id+pedido+codigo).
- Seguridad: clave aleatoria generada en el primer inicio y guardada en el almacenamiento seguro del plugin.
- Criterios de aceptación: los datos siguen después de cerrar la app; el archivo no se abre con un visor de SQLite común.
- Tests: migrar dos veces no rompe; cuenta duplicada falla; pedido sin clienta falla.
- Estado: pendiente

### T1.4 Bloqueo de la app
- Objetivo: pide huella o PIN del celular.
- Archivos: `src/features/bloqueo/`, `src/App.tsx`.
- Detalle: `@aparajita/capacitor-biometric-auth`, versión compatible con Capacitor 8. Al abrir y al volver después de 5 minutos.
- Seguridad: sin desbloqueo no se muestra ningún dato. Si el celular no tiene bloqueo, se explica cómo activarlo.
- Criterios de aceptación: cancelar la huella no deja entrar.
- Tests: menos y más de 5 minutos en segundo plano; cancelado; celular sin bloqueo.
- Estado: pendiente

### T1.5 Tokens y tipografía
- Objetivo: el sistema visual de `DESIGN.md` listo para usar en todas las pantallas.
- Archivos: `src/ui/tokens.css`, `src/ui/fuentes.css`, `public/fuentes/`.
- Detalle: todos los tokens de `DESIGN.md` como variables CSS (solo tema claro por ahora). Hanken Grotesk (500 a 800) y Bricolage Grotesque (700 y 800) incluida en la app, sin cargar de internet. Tamaños en `rem` para respetar la letra del sistema. Selección de texto y foco con `--acento`. Clases base: `.panel`, `.chip`, `.etiqueta`.
- Seguridad: ninguna.
- Criterios de aceptación: una pantalla de muestra con cada token y cada tamaño se lee bien al sol en el celular, en modo avión.
- Tests: prueba manual en el celular; captura.
- Estado: pendiente

### T1.6 Navegación
- Objetivo: la estructura de la app con la barra inferior.
- Archivos: `src/App.tsx`, `src/ui/BarraInferior.tsx`, rutas.
- Detalle: 4 destinos según `DESIGN.md`: Ahora, Recorrido, Cierre, Más, con pantallas vacías por ahora. Las pantallas que salen de Más tienen flecha para volver. El Atrás del sistema funciona siempre (`@capacitor/app`).
- Seguridad: ninguna.
- Criterios de aceptación: se navega entre las 4 pestañas y el Atrás del celular vuelve bien.
- Tests: cada pestaña marca la activa; Atrás desde una pantalla de Más vuelve a Más.
- Estado: pendiente

## Fase 2: saber a dónde ir

### T2.1 Leer Laparto
- Objetivo: función pura que convierte el Excel en pedidos validados.
- Archivos: `src/dominio/laparto.ts` y su test.
- Detalle: buscar columnas por nombre, no por posición. Cuenta, reparto y secuencia como texto. Plata en centavos. Las filas malas se informan con su número y no frenan al resto. SheetJS desde su CDN oficial.
- Seguridad: tope de 10 MB, validación con Zod.
- Criterios de aceptación: lee el archivo real de la 813: 751 pedidos, 86 sin ubicar (prueba local, sin subir el archivo).
- Tests: archivo correcto; falta una columna; cuenta vacía; monto 0; referencia con salto de línea; no es un Excel.
- Estado: pendiente

### T2.2 Leer Sinpiq
- Objetivo: función pura que agrupa los artículos sueltos por pedido.
- Archivos: `src/dominio/sinpiq.ts` y su test.
- Detalle: sumar cantidades si se repite pedido + código.
- Seguridad: igual que T2.1.
- Criterios de aceptación: el archivo real de la 813 da 877 filas y 373 cuentas (prueba local).
- Tests: correcto; repetidos; columna faltante; cantidad inválida.
- Estado: pendiente

### T2.3 Guardar la importación
- Objetivo: guarda campaña, clientas, pedidos y sueltos.
- Archivos: `src/features/importar/guardar.ts` y su test.
- Detalle: una sola transacción. Primera vez: el maestro se carga desde Laparto. Después manda el maestro y se devuelve cuántas difieren. Reimportar actualiza montos sin borrar entregas, domicilio, teléfono ni ubicación. Sueltos sin pedido: se informan.
- Seguridad: consultas parametrizadas.
- Criterios de aceptación: importar dos veces deja lo mismo.
- Tests: primera vez; reimportar con entregas hechas; clienta que salteó una campaña conserva su lugar; error a mitad de camino no guarda nada.
- Estado: pendiente

### T2.4 Pantalla de importar
- Objetivo: elegir los archivos y confirmar.
- Archivos: `src/features/importar/PantallaImportar.tsx`, ruta.
- Detalle: pide Laparto (obligatorio), Sinpiq (opcional) y campaña. Antes de guardar muestra zona, pedidos, sin ubicar, filas con error y diferencias de orden.
- Seguridad: solo lee los archivos elegidos.
- Criterios de aceptación: el papá importa una campaña sin ayuda, en modo avión.
- Tests: muestra el resumen; archivo inválido da un mensaje claro; cancelar no guarda.
- Estado: pendiente

### T2.5 Interpretar el remito
- Objetivo: funciones puras que sacan la cuenta del código de barras, y el domicilio y el teléfono del texto.
- Archivos: `src/dominio/codigoRemito.ts`, `src/dominio/textoRemito.ts` y sus tests.
- Detalle: la cuenta sale del código de barras, nunca del texto. Ignorar `TELEFONO INDICANTE`.
- Seguridad: no devolver DNI ni datos de la persona indicante.
- Criterios de aceptación: un dato dudoso queda vacío, no inventado.
- Tests: cuenta de 7 y de 8 dígitos; código ajeno; remito completo; sin teléfono; texto mal leído; indicante ignorado.
- Estado: pendiente

### T2.6a Leer un remito apuntando la cámara
- Objetivo: apuntar al remito y obtener cuenta, domicilio y teléfono, sin tocar ningún botón.
- Archivos: `src/features/escaner/camara.ts`, `src/features/escaner/leerCuadro.ts`.
- Detalle: cámara en vivo con `getUserMedia`. Cada medio segundo se pasa un cuadro a ML Kit para buscar el Code 128; al encontrarlo, se lee el texto de ese mismo cuadro. Modelos incluidos en la app, no los que se descargan de Google Play Services. El código de barras trae solo la cuenta: la dirección sale del texto.
- Seguridad: permiso de cámara solo con la app en uso. El cuadro temporal se borra siempre, también si hay error.
- Criterios de aceptación: en modo avión, con 20 remitos reales, cuenta bien en 20 y domicilio bien en 16 o más. Si no llega, o si la cámara en vivo anda lenta en ese celular, frenar y consultar.
- Tests: código ajeno; sin código; texto vacío; el temporal se borra.
- Estado: pendiente

### T2.6b Pantalla de escaneo
- Objetivo: una sola pantalla para cargar direcciones y para ordenar la pila.
- Archivos: `src/features/escaner/PantallaEscaner.tsx`, `src/features/escaner/guardar.ts`.
- Detalle: según la pantalla "Escanear" del prototipo. Tres casos: clienta con domicilio guardado (vibra, muestra dirección, clienta, reparto y parada, y sigue sola); clienta nueva (muestra lo leído para confirmar, corregir o escribir a mano); remito de una campaña que no está cargada ("No está en la lista", lleva a Cargar campaña, porque el nombre y el monto salen de Laparto). Muestra cuántas faltan.
- Seguridad: no guardar DNI ni imágenes.
- Criterios de aceptación: 20 remitos ya conocidos seguidos, en modo avión y sin tocar la pantalla.
- Tests: conocida; nueva; otra campaña; cuenta que no está; corregir antes de guardar; cancelar no guarda.
- Estado: pendiente

### T2.7 Ubicar direcciones con Georef
- Objetivo: con WiFi, antes de salir, convierte cada domicilio en un punto del mapa para poder navegar sin internet.
- Archivos: `src/features/ubicar/georef.ts`, `PantallaUbicar.tsx`.
- Detalle: verificar cuota y formato vigentes antes de empezar. Es una ubicación aproximada: la del GPS al entregar siempre la reemplaza. Citar la fuente en la app.
- Seguridad: enviar solo calle y localidad; nunca nombre, cuenta ni teléfono.
- Criterios de aceptación: sin internet, avisa y no rompe nada. Muestra cuántas quedaron sin punto para corregirlas a mano. Medir el acierto con 20 domicilios que el papá conozca.
- Tests: encontrada; varias opciones; ninguna; servicio caído.
- Estado: pendiente

### T2.8 Recorrido
- Objetivo: paradas en orden, con avance.
- Archivos: `src/features/reparto/PantallaRecorrido.tsx`.
- Detalle: según la pantalla "Recorrido" del prototipo. Elegir zona y reparto. Control segmentado Todas / Faltan / Hechas. Cada fila: número en cuadrado con su estado (tilde verde, "No estaba" en ocre, verde lleno con "Ahora"), dirección, nombre y monto, o el motivo si no se entregó. Buscador por calle, nombre o cuenta. Monto 0: "No cobra". Tocar una fila la abre en Ahora.
- Seguridad: ninguna extra.
- Criterios de aceptación: fluida con 150 paradas a 360 px de ancho.
- Tests: orden correcto; búsqueda sin acentos; reparto vacío; monto 0.
- Estado: pendiente

### T2.9a Pantalla Ahora
- Objetivo: la parada actual con todo lo necesario para ir y cobrar.
- Archivos: `src/features/reparto/PantallaAhora.tsx`, `src/features/reparto/estado.ts`.
- Detalle: según la pantalla "Ahora" del prototipo. Anillo con paradas hechas; panel con chip de parada, calle, altura enorme, entrecalles, "Cómo llego" y WhatsApp; panel de clienta con bultos, sueltos y monto; panel "Después" con las dos siguientes. Botones Entregado y No entregado (los 8 motivos). Al marcar, transición de `DESIGN.md`, pasa a la siguiente y aparece Deshacer.
- Seguridad: ninguna extra.
- Criterios de aceptación: marcar una entrega sin cobro lleva un toque; el estado sigue después de cerrar la app.
- Tests: entregar; no entregar exige motivo; deshacer; última parada; reparto terminado lleva a Cierre.
- Estado: pendiente

### T2.9b ¿Cómo pagó?
- Objetivo: registrar la forma de pago de cada entrega.
- Archivos: `src/features/reparto/HojaPago.tsx`, `src/dominio/pago.ts` y su test.
- Detalle: grilla de `DESIGN.md`: Todo en efectivo, Transferencia, Mitad y mitad, Pagó una parte, Con la gerente. `pago.ts` arma el registro en centavos: mitad y mitad guarda las dos partes (completa una sola y suman el total); pago parcial guarda lo pagado y lo que se debe; gerente guarda el monto y 0 cobrado. Si la parada no cobra, no se abre.
- Seguridad: ninguna extra.
- Criterios de aceptación: con cobro, entregar lleva dos toques (Entregado y la forma de pago).
- Tests: cada forma; mitad y mitad que no suma el total; parcial mayor al total; monto con coma o punto; centavos.
- Estado: pendiente

### T2.9c Cierre del reparto
- Objetivo: el conteo del día por forma de pago.
- Archivos: `src/dominio/cierre.ts` y su test, `src/features/cierre/PantallaCierre.tsx`.
- Detalle: según la pantalla "Cierre" del prototipo. `cierre.ts` recibe los pedidos del reparto y devuelve: total cobrado, efectivo en mano (efectivo + parte en efectivo de mitad y mitad + pagos parciales), transferencias (transferencia + parte por banco de mitad y mitad), por cada forma cantidad y monto, lo que deben los parciales, lo que queda con la gerente, no entregados con su monto y entregas por hora. Nada se guarda aparte: se calcula siempre de los pedidos. Botón para mandar un resumen en texto por WhatsApp (sin nombres de clientas).
- Seguridad: el resumen de WhatsApp lleva solo totales.
- Criterios de aceptación: con la primera campaña real, el efectivo que dice la app coincide con la plata contada.
- Tests: reparto vacío; todo efectivo; mezcla de las 5 formas; deshacer una entrega cambia el cierre; la suma de formas da el total; centavos sin redondeo.
- Estado: pendiente

### T2.10 Guardar ubicación y navegar
- Objetivo: al entregar guarda el GPS; Navegar abre Google Maps.
- Archivos: `src/features/reparto/ubicacion.ts`, `PantallaParada.tsx`.
- Detalle: precisión de 50 m o menos, espera máxima de 10 s y sin frenar la entrega. Si ya hay ubicación a más de 100 m, pregunta. Navegar usa coordenadas; si no hay, domicilio + localidad; si tampoco, el botón explica qué falta.
- Seguridad: permiso solo con la app en uso.
- Criterios de aceptación: en modo avión guarda el punto; con la zona descargada, Maps navega en auto a ese punto.
- Tests: sin permiso; baja precisión; demora; ubicación distinta; sin datos para navegar.
- Estado: pendiente

### T2.11 Backup cifrado
- Objetivo: exportar y restaurar todo.
- Archivos: `src/features/backup/cifrado.ts`, `PantallaBackup.tsx`.
- Detalle: archivo compartible por WhatsApp o Drive. Recordatorio si pasaron 7 días. Restaurar reemplaza todo y pide confirmación.
- Seguridad: AES-GCM con PBKDF2. Avisar que sin la contraseña no se recupera.
- Criterios de aceptación: restaurado en otro celular con los mismos datos. **Obligatorio antes de usar la app en serio.**
- Tests: ida y vuelta; contraseña mala; archivo alterado; una restauración fallida no borra nada.
- Estado: pendiente

## Fase 3: ordenar y Tabla

### T3.1 Lógica de orden
- Objetivo: mover, insertar y pasar paradas.
- Archivos: `src/dominio/orden.ts` y su test.
- Detalle: funciones puras. Posiciones enteras, renumeradas en cada cambio. "Solo esta vez" o "siempre", según CLAUDE.md.
- Seguridad: ninguna extra.
- Criterios de aceptación: nunca quedan dos paradas con la misma posición.
- Tests: mover al principio, al medio y al final; pasar varias; solo esta vez no toca el maestro.
- Estado: pendiente

### T3.2 Reordenar y pasar
- Objetivo: arrastrar paradas y pasarlas a otro reparto.
- Archivos: `src/features/orden/PantallaOrden.tsx`, `src/features/orden/guardar.ts`.
- Detalle: arrastre con `@dnd-kit` y opción "Mover después de la parada…" para saltos largos. Selección múltiple para pasar.
- Seguridad: ninguna extra.
- Criterios de aceptación: pasar 10 paradas lleva menos de 30 segundos.
- Tests: guardado en transacción; deshacer; selección vacía.
- Estado: pendiente

### T3.3 Ubicar las nuevas
- Objetivo: bandeja de paradas `000`.
- Archivos: `src/features/orden/PantallaSinUbicar.tsx`, `src/dominio/sugerencia.ts`.
- Detalle: sugiere el reparto y la parada de la clienta con el mismo barrio y localidad, sin acentos ni mayúsculas. El usuario siempre confirma.
- Seguridad: ninguna extra.
- Criterios de aceptación: las sin ubicar de la 813 se acomodan sin papel.
- Tests: barrio conocido; desconocido; barrio en dos repartos; barrio vacío.
- Estado: pendiente

### T3.4 Generar la Tabla
- Objetivo: exportar el `.xls` para Buenos Aires.
- Archivos: `src/dominio/tabla.ts`, `src/features/tabla/PantallaTabla.tsx`.
- Detalle: formato exacto de CLAUDE.md, en `.xls` (BIFF8). Nombre `Tabla-<zona>-<campaña><año>.xls`.
- Seguridad: se comparte solo cuando el usuario lo toca.
- Criterios de aceptación: **no se manda a Buenos Aires hasta que una Tabla coincida con la hecha a mano para la misma campaña.**
- Tests: numeración corrida; `000000` primero; tipos de celda; más de 999 paradas da error; releer el archivo da lo mismo.
- Estado: pendiente

## Fase 4: avisos y compañero

### T4.1 Avisos por WhatsApp
- Objetivo: mensaje listo para "mañana paso" y "estoy cerca".
- Archivos: `src/dominio/telefono.ts`, `src/features/avisos/PantallaAvisos.tsx`.
- Detalle: abre WhatsApp con el texto escrito; el usuario toca enviar. Usar también el teléfono que venga en la referencia, previa confirmación. Lista para avisar al reparto de mañana de a una.
- Seguridad: el aviso incluye el monto solo en el chat de esa clienta.
- Criterios de aceptación: avisar a 20 clientas en menos de 5 minutos.
- Tests: 10 dígitos; con 0 y 15; con 54 y 549; número incompleto.
- Estado: pendiente

### T4.2 Pasar paradas al compañero
- Objetivo: mandar y abrir una lista de paradas como archivo.
- Archivos: `src/features/compartir/`.
- Detalle: mismo cifrado que el backup. Abrir dos veces el mismo archivo no duplica.
- Seguridad: contraseña acordada entre los dos.
- Criterios de aceptación: lista enviada por WhatsApp y abierta en otro celular.
- Tests: ida y vuelta; repetido; contraseña mala; otra campaña.
- Estado: pendiente

## Fase 5: cierre

### T5.0 Prueba de peso y batería
- Objetivo: confirmar que la app es liviana en el celular del papá.
- Archivos: ninguno de código; resultados en este archivo.
- Detalle: medir tamaño del APK (15 MB como máximo), tiempo de apertura (menos de 2 s), y batería en un día de reparto real comparada con un día sin la app.
- Seguridad: ninguna.
- Criterios de aceptación: los tres números anotados acá y dentro del límite.
- Tests: medición manual.
- Estado: pendiente

### T5.1 Revisión de seguridad y APK firmado
- Objetivo: versión estable instalada.
- Archivos: configuración de firma, `AndroidManifest.xml`.
- Detalle: registrar la app en una cuenta de distribución limitada de Android antes de que la exigencia llegue a Argentina (2027).
- Seguridad: revisar historial de git sin datos reales, permisos, logs, `npm audit` y copia de la clave de firma.
- Criterios de aceptación: actualizar la app instalada sin perder datos.
- Tests: prueba manual de actualización y restauración.
- Estado: pendiente

## Después
- Planilla de rechazos y liquidación (`Impreso`, `Resultado`, `Liquida`). Un error ahí cuesta plata: se planifica aparte, con la app ya probada.
- Mapa propio sin internet.
- Modo oscuro (solo si el celular tiene pantalla OLED).
- Versión paga por mes para otros repartidores de catálogo: necesita cuentas, servidor, un lector por empresa y cumplir la ley de datos personales. Se evalúa recién cuando la app funcione bien para el papá.

## Riesgos y decisiones abiertas
- Lectura del domicilio con la cámara: si en el celular real no llega a 16 de 20, se cae a carga manual (T2.6a lo mide).
- Georef no encuentra pasillos, FONAVI ni calles numeradas: esas se corrigen a mano o con el GPS al entregar.
- La `Tabla` no se manda hasta que coincida con una hecha a mano.
- Formas de pago: confirmar con el papá cómo anota hoy "queda con la gerente" y el pago parcial, y si la tía los necesita separados en la liquidación.
- Celular del papá: Motorola, modelo y versión de Android todavía sin anotar (T1.2). Define si la cámara en vivo de T2.6a anda fluida.

## Para confirmar con el papá
- ¿Entre las `000` hay clientas viejas que saltearon una campaña?
- ¿La `Tabla` refleja también los pases de "solo esta vez"? Hoy se asume que no. Confirmar antes de T3.4.
- Si otros repartidores van a usar la app, consultar antes con Gigot: son datos de sus clientas.
