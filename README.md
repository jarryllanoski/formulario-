# 🏭 Fábrica Total — Formulario de Pedido

Formulario cinematográfico de pedidos para **Total Tools**, con los personajes **Heavy** (Jefe de Producción) y **Delfi** (Logística). Vanilla HTML/CSS/JS + GSAP. Sin build, sin PC: se sube tal cual a GitHub Pages.

## 📁 Estructura (súbelo todo igual)

```
index.html
libs/
  gsap.min.js        ← GSAP incrustado (funciona sin internet)
assets/
  heavy.webp  delfi.webp  heavy-bye.webp  delfi-hola.webp  logo.webp
  drill.webp  cine1.webp  cine2.webp
  p1..p6.webp        ← máquinas de cada paso
  t1..t8.webp        ← estados de seguimiento
```

## 🚀 Subir a GitHub Pages (desde el celular)

1. Entra a tu repo → botón **Add file → Upload files**.
2. Arrastra `index.html`, y las carpetas `libs/` y `assets/` completas.
3. **Commit**.
4. En **Settings → Pages**, elige la rama y `/root`. Listo.

> Importante: mantén las carpetas `libs/` y `assets/` con esos mismos nombres.

## ✏️ Qué puedes editar tú (todo en `index.html`)

Busca el bloque `const CONFIG` cerca del `<script>`:

```js
const CONFIG = {
  WHATSAPP: '51933724178',      // ← número que recibe los pedidos
  FIREBASE: {
    projectId: '',              // ← déjalo vacío para NO guardar en Firebase
    apiKey: '',
    collection: 'pedidos_fabrica'
  }
};
```

- **WhatsApp**: al terminar, el botón arma un mensaje con todos los datos del pedido y abre el chat.
- **Mensajes de Heavy**: objeto `const HEAVY = {...}` — un texto por paso.
- **Mensajes de Delfi / estados**: array `const STATES = [...]`.
- **Pasos del formulario**: array `const STEPS = [...]` (etiquetas, validaciones, imágenes).

## 🔥 Firebase (opcional)

Si pones `projectId` y `apiKey`, cada pedido se guarda en Firestore vía REST (mismo patrón que usas en Total Tools, compatible con Brave). Si lo dejas vacío, el pedido igual sale por WhatsApp.

## 🎬 Qué incluye

- Fondo de fábrica con piso metálico en perspectiva, LEDs, humo, pantallas holográficas y partículas (chispas + brasas) en canvas puro.
- Cinta transportadora como barra de progreso (la carga viaja de 0 % a 100 %).
- 7 pasos, cada uno con su máquina y mensaje único de Heavy.
- Cinemática de "INICIAR FABRICACIÓN" con letterbox y cámara.
- Relevo animado Heavy → Delfi (giro de cámara).
- Seguimiento con 8 estados y confeti al entregar.
- Sonido industrial generado por WebAudio (sin archivos). Botón 🔊 para silenciar.
- Responsive PC / tablet / celular. Respeta "reducir movimiento".

## ⚠️ Nota sobre los personajes

Heavy y Delfi se recortaron de tu imagen de referencia. Si tienes los **PNG originales con fondo transparente**, reemplaza `assets/heavy.webp`, `assets/delfi.webp`, etc. (mismo nombre) para máxima nitidez.
