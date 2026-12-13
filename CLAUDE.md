# Reparto

App Android para un repartidor de cosméticos con 20 años de calle. Importa los pedidos de la campaña, los muestra en el orden de reparto, registra entregas y aprende dónde vive cada clienta. Tiene que andar sin internet. La usa una persona que no es técnica, al sol y con una mano.

## Stack
- Node 22, React 19, TypeScript estricto, Vite 8, React Router, Zod 4
- Capacitor **8** en todos los paquetes `@capacitor/*` (no 9: SQLite y ML Kit están publicados para 8)
- SQLite cifrado: `@capacitor-community/sqlite` 8
- Cámara: `@capacitor-mlkit/barcode-scanning` 8 (código de barras), `@capacitor-mlkit/text-recognition` 8 (texto)
- Excel: SheetJS instalado desde `https://cdn.sheetjs.com/` (la versión `xlsx` de npm quedó vieja y con vulnerabilidades)
- Biome (lint y formato), Vitest (tests), GitHub Actions
- Sin backend ni hosting. No agregar servidor sin preguntar.

## Comandos (quedan disponibles al cerrar T1.1 y T1.2)
- Instalar: `npm ci`
- Local: `npm run dev`
- Tests: `npm test`
- Lint y formato: `npm run check`
- Build: `npm run build`
- Migraciones: automáticas al abrir la app (`src/db/migraciones.ts`), numeradas y solo hacia adelante
- Pasar a Android: `npx cap sync android` y después `npx cap open android`
- Auditoría: `npm audit`

## Estructura
- `src/features/<feature>/`: pantalla, lógica y tests juntos (`importar`, `reparto`, `cierre`, `orden`, `escaner`, `tabla`, `avisos`, `backup`)
- `src/db/`: conexión, migraciones y consultas
- `src/dominio/`: funciones puras sin React ni Capacitor (parseo, orden, plata, teléfono)
- `src/ui/`: tokens y componentes compartidos
- `android/`: proyecto nativo de Capacitor
- `PRODUCT.md` y `DESIGN.md`: producto y diseño (no se borran ni se resumen)

## Cómo funciona el negocio
- **Zonas**: 813, 814, 815, 827. **Repartos**: 001 a 007, son recorridos. `000` = sin ubicar.
- **Campaña**: número/año, por ejemplo 17/2026.
- **Cuenta**: identifica a la clienta (revendedora). 7 u 8 dígitos. Siempre texto. Es la clave de todo lo que la app aprende.
- **Orden**: número de caja de esa campaña. No es el orden de visita.
- **Secuencia**: número de parada dentro del reparto.
- **Circuito**: llegan los pedidos → se ordenan a mano y se pasan entre repartidores → se reparte → liquidación → `Tabla` a Buenos Aires → la campaña siguiente llega ordenada.

### Laparto (`.xls`, hoja `Minuta`, encabezado en la fila 1, un pedido por fila)
Columnas: Pedido, Volumenes, F/P, zona, Num Orden, Area, Revendedora, Localidad, Barrio, Referencia, Valor a cobrar, Cuenta, Repartidor, Secuencia.
- No trae calle, número ni campaña. `Valor a cobrar` es el "TOTAL A PAGAR" del remito. Puede ser 0.
- `Referencia` es texto libre y puede tener saltos de línea o estar vacía. Las localidades vienen con errores de tipeo.
- No se sabe qué significa `F/P`: no usarla.

### Sinpiq (`.xls`, hoja `Pag_1`, encabezado en la fila 1, un artículo por fila)
Artículos que van fuera de la caja. Se usan: CANT MATERIAL, COD MATERIAL, MATERIAL, PEDIDO, CUENTA. Se une con Laparto por PEDIDO.

### Remito (papel)
- Código de barras **Code 128**: `AACC` + cuenta. Ejemplo inventado: `26171234567` = año 26, campaña 17, cuenta 1234567. La cuenta tiene 7 u 8 dígitos.
- Texto útil: `DOMICILIO:` y `TELEFONO:`. Ojo: `TELEFONO INDICANTE:` es de otra persona.
- Formas de pago al entregar: efectivo, transferencia, mitad y mitad (efectivo + transferencia), pago parcial (queda debiendo) o el pedido queda con la gerente de zona y la clienta paga después. Alimentan la liquidación (columnas "pago a cuenta", "electrónico" y "recibos"). Detalles a confirmar con el papá.
- Motivos de no entrega: no tiene el pago, rechaza pedido, no responde llamado, no se ubica domicilio, se mudó, no vive en domicilio, intransitable, otros.

### Tabla (`.xls`, hoja `Tabla`, sin encabezado)
Tres columnas: zona (número), cuenta (número), código (texto `RRRSSS`: reparto + parada, ej. `002015`). Solo las cuentas con pedido en esa campaña. Primero las `000000`; después, cada reparto numerado de corrido desde 1.

## Decisiones tomadas
- **La app dice a dónde ir**: muestra la dirección de la próxima parada y la abre en Google Maps. Reparto y parada solo sirven para ordenar.
- **No se le pide nada nuevo a Gigot.** Se trabaja con lo que ya llega: Laparto, Sinpiq y los remitos en papel.
- **No se calcula la ruta.** Se respeta el orden del repartidor.
- **Orden maestro**: cada clienta guarda reparto y posición aunque no pida en una campaña. La primera importación lo carga desde Laparto. Después manda el maestro; si Laparto difiere, se avisa cuántas y se puede elegir "usar el orden del archivo".
- **Pasar una parada**: "solo esta vez" cambia el pedido; "siempre" cambia también el maestro. La `Tabla` sale del maestro.
- **Campaña**: la confirma el usuario al importar.
- **Plata**: siempre en centavos enteros.
- **Ubicación**: se guarda al marcar Entregado, solo si la precisión es de 50 m o menos. Nunca se pisa una ubicación confirmada sin preguntar.
- **Sin ubicación en tiempo real**: el repartidor lleva efectivo.
- **Nombre neutral**: la app se llama "Reparto". "Gigot" no aparece en la interfaz, el id ni el núcleo del código: solo en los lectores de sus archivos (`laparto`, `sinpiq`, remito). Así el núcleo sirve para otras empresas más adelante.
- **Cierre del reparto**: al terminar, la app suma lo cobrado por forma de pago (efectivo, transferencia, mitad y mitad separada en sus dos partes, pago parcial con lo que se debe, lo que queda con la gerente) y los no entregados. Se calcula en `src/dominio/cierre.ts` a partir de los pedidos, nunca se guarda un total aparte.
- **Liviana**: pensada para un Motorola de gama media. Sin mapas, gráficos ni librerías de UI pesadas; una sola tipografía incluida; la única animación es la de entregar. APK de 15 MB como máximo.
- **Lo que lee la cámara siempre se confirma en pantalla antes de guardarse.**

## Flujo de trabajo
- Seguí `PLAN.md`. Cada tarea: 1 a 3 archivos y como máximo unas 300 líneas cambiadas (sin contar tests, código generado ni lockfiles). Si va a pasar de eso, frená antes de empezar y proponé cómo partirla.
- Una tarea no está terminada sin sus tests (caso feliz y casos que fallan) y con tests, lint y build en verde. Lo que no se pudo probar se dice. Al cerrarla, actualizá su estado en `PLAN.md`.
- **Una tarea** ("hacé T1.2"): rama `feat/T1.2-<tema>`; implementá, probá, informá y frená.
- **Un lote** ("hacé T2.1 a T2.3"): una sola rama `feat/lote-N-<tema>`, tareas en orden, un commit local por tarea (`T2.1: <qué hace>`), sin push. Cortá e informá si una tarea falla dos veces, necesita una decisión que no está en el plan, pasa las 300 líneas o hay que tocar algo fuera del plan.
- Antes de tocar código, confirmá la rama con `git branch --show-current`.
- No cambies arquitectura ni sumes librerías sin preguntar. No toques nada fuera de la tarea: si ves algo para mejorar, mencionalo en una línea.
- Fuera de los lotes no hagas commits. El push y el merge siempre los hace Danilo.
- Commits solo a nombre de Danilo: sin `Co-Authored-By`, sin firma de Claude ni links de sesión en el mensaje.
- Nada destructivo sin preguntar.

## Estándar de código
- La solución más simple que resuelva el problema actual. Sin capas ni interfaces "por si acaso".
- Buscá si ya existe y reusá. Sin código muerto, stubs, TODOs ni archivos `_old` o `_v2`.
- Funciones y componentes chicos, nombres claros en español para el dominio. Sin `any`.
- La lógica va en `src/dominio/` como función pura; las pantallas solo la llaman.
- Importar y reordenar van dentro de una transacción. Importar dos veces lo mismo no duplica ni borra entregas.
- Restricciones también en SQLite (primary key, not null, foreign key, unique).

## Seguridad (no negociable)
- **Los Excel, remitos y fotos reales nunca van a git.** Los tests usan datos inventados.
- Base cifrada; clave aleatoria generada en el celular, nunca en el código.
- Bloqueo con huella o PIN del celular al abrir y al volver después de 5 minutos.
- `android:allowBackup="false"`. El backup es propio, cifrado con contraseña (AES-GCM, clave con PBKDF2).
- No se guarda el DNI ni datos de la persona indicante. La imagen del remito se borra después de leerla.
- Permisos mínimos: cámara y ubicación solo con la app en uso.
- Todo archivo importado se valida con Zod y tiene tope de 10 MB. Consultas SQL siempre parametrizadas.
- Nada de datos personales en logs.
- La clave de firma del APK queda fuera de git y con copia: si se pierde, no se puede actualizar la app instalada.

## Identidad visual
- Fuente de verdad: `DESIGN.md` (colores, tipografía, medidas, componentes, movimiento) y `PRODUCT.md` (usuarios, contexto, principios). Si una pantalla contradice esos archivos, gana el archivo; si hay que cambiarlo, se pregunta.
- Idea: **paneles claros, la dirección manda**. Fondo gris muy claro, paneles blancos redondeados, números grandes y un solo acento violeta. Verde y naranja solo para entregado y no entregado.
- Los tokens viven en `src/ui/tokens.css` y salen tal cual de `DESIGN.md`. Nada de colores ni tamaños sueltos.
- Prototipo de referencia (11 pantallas y lámina de marca): https://claude.ai/artifact/HNFm3NVz8hUu3c142Jxc2m
- Capturas del diseño en `docs/diseno/pantallas/` y logo en `docs/diseno/logo/`: la implementación tiene que verse igual.
- Movimiento: criterios de Emil Kowalski (curvas y tiempos en `DESIGN.md`).

## Front
- Nada de degradés, glassmorphism, tarjetas iguales con sombra, emojis como íconos ni texto de relleno.
- Una cosa protagonista por pantalla. Estados vacío, carga, error y éxito diseñados.
- Nunca depender solo del color. Contraste AA como mínimo.
- Textos en español rioplatense, sin tecnicismos: "No pude leer el archivo", no "Parse error".
- Toda acción de reparto se puede deshacer.
- Probar los cambios visuales a 360 px de ancho. Si no se pudo, decirlo.

## Al terminar cada tarea, informar
1. **Archivos tocados**, con `git diff --stat` real.
2. **Qué hace y por qué** se resolvió así, en pocas líneas.
3. **Qué tiene que entender Danilo sí o sí** y qué es rutina. Conceptos nuevos, definidos en una línea.
4. **Impacto en seguridad**, si lo hay.
5. **Qué podría fallar** y cómo probarlo.
6. **Tests agregados** y qué cubre cada uno.
7. Lo que no se pudo probar.

Al final, la guía de revisión para Danilo:
- ¿Entiendo cada archivo que cambió y por qué?
- ¿Hay algo duplicado que ya existía?
- ¿Los nombres se explican solos?
- ¿Qué pasa con datos inválidos o duplicados? ¿Hay un test?
- ¿Lo podría mantener otra persona dentro de 6 meses?

## Infraestructura
- Sin servidor, base remota ni dominio: todo vive en el celular. Costo de hosting: $0.
- Distribución: APK firmado, instalado a mano. Antes de 2027, registrarlo en una cuenta gratuita de distribución limitada de Android (hasta 20 dispositivos).
- Clave de firma: fuera de git, con copia en dos lugares. Si se pierde, no se puede actualizar la app instalada.
- Backup: archivo cifrado que el usuario guarda en Drive o WhatsApp.
- Servicios externos: solo Georef (gratis, sin clave) para ubicar direcciones, con WiFi y sin datos personales.

## Errores frecuentes
