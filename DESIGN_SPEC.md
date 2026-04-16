## CONTEXTO DEL PROYECTO
Esta es una app mobile llamada "Spot" — una app de estampas urbanas donde los usuarios 
fotografían arte callejero, graffiti y elementos urbanos, y los convierten en estampillas 
de colección. El proyecto ya tiene funcionalidades parcialmente implementadas. 
Tu tarea es: (1) adaptar toda la UI a la nueva estética visual descripta abajo, y 
(2) agregar las funcionalidades faltantes que se describen por pantalla.

---

## SISTEMA DE DISEÑO — REGLAS ABSOLUTAS

### Paleta de colores (ÚNICOS colores permitidos)
- `#000000` — fondo principal, botones activos
- `#FFFFFF` — texto sobre fondo negro, fondo de cards/inputs, iconos sobre negro
- `#ADB5BD` — fondo de botones en estado DISABLED cuando el fondo de pantalla es negro
- `#6C757D` — fondo de botones en estado DISABLED cuando el fondo de pantalla es blanco
No usar ningún otro color. Sin gradientes, sin sombras de color, sin tints.

### Tipografía
- **"Splatink"** → SOLO para títulos del header (ej: "Spot", "Mi perfil", "Colecciones")
- **"Streetbomber"** → para TODO el resto del texto (labels de inputs, texto de botones, 
  nombres de colecciones, mensajes vacíos, etc.)
Ambas fuentes deben estar importadas o referenciadas correctamente en el proyecto.
NO usar ninguna otra fuente.

### Estructura general de pantalla
Cada pantalla tiene 3 zonas:
1. **Header** (fondo blanco): logo/título en Splatink, centrado, sin bordes visibles
2. **Cuerpo principal** (fondo negro): ocupa la mayor parte de la pantalla
3. **Footer / barra de navegación** (fondo blanco): botones de navegación circulares negros

### Botones circulares (nav bar y acciones)
- Forma: círculo perfecto
- Estado activo: fondo `#000000`, icono `#FFFFFF`
- Estado inactivo/disabled: fondo `#ADB5BD` (si la pantalla detrás es negra) 
  o `#6C757D` (si la pantalla detrás es blanca)
- El botón activo de la pantalla actual en el nav bar debe estar visualmente destacado 
  (fondo negro sólido vs gris apagado para los inactivos)

### Inputs
- Fondo: `#FFFFFF`
- Texto: `#000000` en fuente Streetbomber
- Borde: 1px sólido `#000000` cuando está enfocado o completo; sin borde o borde sutil 
  cuando está vacío
- Sin border-radius exagerado — usar un radio sutil (aprox 8px)
- Placeholder: texto en Streetbomber, color `#6C757D`

### Estampillas (el componente stamp)
- Fondo: `#FFFFFF`
- Borde dentado (perforado postal) generado con SVG clipPath o CSS mask
- Sin sombra de color — solo drop-shadow sutil en negro con baja opacidad si es necesario
- Proporción aprox 3:4 (más alta que ancha)

---

## PANTALLAS Y FUNCIONALIDADES

### PANTALLA: Registro (3 estados)

**Estado vacío** (`Registro-Sin-llenar.jpg`):
- Header: logo "Spot" en Splatink
- Cuerpo negro con: avatar circular placeholder (gris pixelado, centrado arriba), 
  luego 3 inputs blancos apilados: "Nombre", "Mail", "Ubicación" — todos en Streetbomber
- Footer: 1 botón circular centrado con ícono de "añadir persona" (person_add), 
  en estado DISABLED (`#ADB5BD`) porque no hay datos aún

**Estado en proceso** (`Registro-En-proceso-de-llenar.jpg`):
- Igual al anterior pero el primer input "Nombre" tiene borde activo (1px negro sólido) 
  y muestra el texto escrito. El botón del footer sigue en DISABLED.

**Estado completo** (`Registro-Lleno.jpg`):
- Los 3 inputs están completos con sus datos. 
- El botón del footer pasa a estado ACTIVO (fondo `#000000`).
- Al presionarlo, navega a la pantalla de Perfil.

---

### PANTALLA: Tomar Foto (`Tomar-foto.jpg`)
- Header: logo "Spot" en Splatink
- Cuerpo: ocupa toda el área central con el **feed de la cámara en tiempo real** 
  (usar `getUserMedia` con `facingMode: environment`). 
  Sobre el feed de cámara, centrado, hay un **viewfinder** con forma de dispositivo/marco 
  redondeado oscuro (como un polaroid o cámara analógica). 
  Dentro del viewfinder se ve la estampilla en tiempo real con el efecto aplicado 
  (borde dentado + filtros de impresión sobre la imagen de la cámara).
- Footer: 3 botones circulares:
  - Izquierda: ícono de "álbum/galería" → navega a Colecciones
  - Centro: botón de captura (círculo grande con anillo exterior blanco y centro negro) 
    → toma la foto y genera la estampilla
  - Derecha: ícono de "estampillas/colección" → navega a Colecciones
  - El botón del footer correspondiente a esta pantalla activa está en negro, 
    los otros en `#ADB5BD`

---

### PANTALLA: Mi Perfil (`Perfil.jpg`)
- Header: "Mi perfil" en Splatink
- Cuerpo negro con: avatar circular (placeholder pixelado gris) centrado arriba, 
  luego texto centrado en Streetbomber blanco con 3 datos: Nombre, Ubicación, 
  Cantidad de Stamps (ej: "12 Stamps")
- Footer: 3 botones circulares:
  - Icono de perfil/ID (activo, negro)
  - Icono "+" central
  - Icono de estampillas/colecciones

---

### PANTALLA: Colecciones — Sin colecciones (`Colecciones-Sin-colecciones.jpg`)
- Header: "Colecciones" en Splatink
- Cuerpo negro: centrado, texto "Aun no hay colecciones" en Streetbomber blanco, 
  debajo un botón circular blanco con ícono de "folder+" para crear colección
- Footer: 3 botones (perfil, +, colecciones activo en negro)

---

### PANTALLA: Colecciones — Añadir colección (`Colecciones-Anadir-coleccion.jpg` y `Colecciones-Input-completo.jpg`)
- Al pulsar el botón folder+ o el "+" del footer, el cuerpo cambia a una vista inline 
  (NO modal/popup, sino dentro del mismo cuerpo negro):
  - Título "Añadir colección" en Streetbomber blanco
  - Input blanco con placeholder "Nombre de la colección" (o el texto escrito)
  - 2 botones circulares: ✕ (cancelar) y ✓ (confirmar)
    - ✓ en DISABLED (`#ADB5BD`) si el input está vacío
    - ✓ en ACTIVO (`#000000`) cuando hay texto en el input
  - El botón ✕ siempre está activo en negro
- Los botones del footer se ponen en estado DISABLED mientras se está en este modo

---

### PANTALLA: Colecciones — Lista de colecciones (`Colecciones-Coleccion-agregada.jpg`)
- Una vez creada, cada colección aparece como una **card de estampilla** (con borde dentado) 
  en el cuerpo negro
- La card muestra: la estampilla con efecto (o placeholder blanco si está vacía) 
  + el nombre de la colección debajo en Streetbomber blanco
- Las cards se muestran en una grilla flexible (máximo 2-3 por fila según el espacio)

**Long press sobre una colección** (`Colecciones-Coleccion-si-se-mantiene-pulsada.jpg`):
- La estampilla card se levanta visualmente (ligero scale up + sombra) y muestra 
  2 botones circulares superpuestos sobre ella: ✓ y ✕

**Modo Editar colección** (`Colecciones-Coleccion-en-modo-edicion.jpg`):
- Si se pulsa ✓ (confirmar edición), la card muestra íconos de ✏️ (editar) y 🗑️ (borrar)
  - ✏️ → permite renombrar la colección (vuelve a mostrar el input inline)
  - 🗑️ → elimina la colección con una animación de "despegarse" o fade out

**Modo Borrar colección** (`Colecciones-Coleccion-en-modo-borrar.jpg`):
- Si se pulsa ✕ (durante el long press), aparece un estado de confirmación de borrado 
  mostrando ✓ y ✕ nuevamente para confirmar o cancelar la eliminación

---

### PANTALLA: Dentro de una colección

**1 estampilla** (`Colecciones-Dentro-de-una-coleccion-1-estampilla.jpg`):
- Header: "Colecciones" + botón ← (circular blanco) arriba izquierda para volver
- Nombre de la colección en Streetbomber blanco, centrado
- Grid de estampillas (borde dentado, fondo blanco) en cuerpo negro
- Si la estampilla está vacía/placeholder: muestra ícono de cámara o imagen en el centro

**2, 3, 4 estampillas** (archivos `-2-`, `-3-`, `-4-` estampillas):
- La grilla se va llenando: 2 → fila de 2, 3 → 2+1, 4 → 2+2
- Siempre alineadas a la izquierda, no centradas artificialmente

**Long press sobre una estampilla** (`...-Estampilla-mantenida-en-pulsacion.jpg`):
- La estampilla se levanta (scale up sutil) y muestra 2 botones: ✓ y ✕

**Botón eliminar pulsado** (`...-Boton-de-eliminar-pulsado.jpg`):
- Muestra confirmación de eliminación con ✓ y ✕ sobre la estampilla

**Vista de colección desde lista** (`Colecciones-Coleccion-agregada.jpg` y 
`Colecciones-Coleccion-si-se-mantiene-pulsada.jpg`):
- En la lista de colecciones, el botón ⊕ folder en la parte superior 
  (dentro del cuerpo, no en footer) permite agregar nueva colección
- Botón ← para volver a la lista general

---

## COMPORTAMIENTOS Y ANIMACIONES

- **Long press**: detectar con `touchstart`/`touchend` — si el touch dura más de 400ms, 
  activar el modo de acción contextual
- **Scale up en long press**: `transform: scale(1.08)` con `transition: 200ms ease`
- **Aparición de botones de acción**: fade in + scale desde 0.5 a 1, `duration: 150ms`
- **Grilla de colecciones**: CSS Grid con `grid-template-columns: repeat(auto-fill, minmax(100px, 1fr))` 
  con gap de 12px, alineada a la izquierda
- **Transición entre estados** (vacío → con datos, inactivo → activo): 
  `transition: background-color 200ms ease, opacity 200ms ease`
- **No usar animaciones complejas** — todo debe sentirse rápido y táctil

---

## NOTAS TÉCNICAS

- Las fuentes "Splatink" y "Streetbomber" deben ser importadas localmente 
  (asegurate de tener los archivos .woff/.woff2 en `/assets/fonts/` o similar) 
  o referenciadas si están disponibles como webfonts. Si no están disponibles vía CDN, 
  dejar comentarios `/* FONT: Splatink */` y `/* FONT: Streetbomber */` 
  donde deben aplicarse para que sea fácil reemplazar.
- La pantalla de cámara (`Tomar-foto.jpg`) NO tiene foto real — el fondo es el 
  **live feed de la cámara** usando `navigator.mediaDevices.getUserMedia`. 
  El viewfinder oscuro es un overlay encima del video.
- Todo el estado de la app (colecciones, perfil, estampillas) debe manejarse 
  en memoria (sin localStorage — puede no estar disponible en ciertos entornos).
- El componente de estampilla (borde dentado) ya existe en el proyecto. 
  Reutilizarlo en todos los lugares donde aparece una estampilla.
- La app es mobile-first: ancho de referencia 390px, altura 844px.