# LOGÍVERA — Despliegue para producción (≈ 20 minutos)

Tres archivos:

| Archivo | Qué es |
|---|---|
| `logivera-v3.html` | La aplicación completa (monolito) |
| `firestore.rules` | Reglas de seguridad para pegar en Firebase |
| `README-DESPLIEGUE.md` | Esta guía |

Sin configurar nada, el HTML funciona en **modo demo local** (datos solo en ese navegador). Para uso real multiusuario hay que conectar Firebase. Eso responde tu pregunta: sí, lo que faltaba era **Firebase Auth** (el login con Gmail) y **Firestore** (la base de datos compartida en tiempo real). Ya están integrados en el archivo; solo falta tu proyecto y pegar la configuración.

---

## PARTE 1 — Crear el proyecto Firebase (10 min)

1. Entra en **https://console.firebase.google.com** con `carlosreyesrivera12@gmail.com` → **Agregar proyecto** → nombre `logivera` → desactiva Analytics → Crear.

2. **Authentication** (menú Compilación) → Comenzar → pestaña **Sign-in method** → **Google** → Habilitar → elige tu correo de soporte → Guardar.
   *Esto ES "configurar Gmail": el login con cuentas de Google.*

3. **Firestore Database** → Crear base de datos → **modo producción** → ubicación `eur3 (Europa)` → Habilitar.

4. En Firestore → pestaña **Reglas** → borra lo que hay, pega el contenido completo de `firestore.rules` → **Publicar**.

5. ⚙ (arriba a la izquierda) → **Configuración del proyecto** → baja a "Tus apps" → icono **`</>`** (Web) → apodo `logivera-web` → Registrar app → copia el bloque `firebaseConfig` que te muestra.

## PARTE 2 — Pegar la configuración en el HTML (2 min)

Abre `logivera-v3.html` con cualquier editor de texto. Cerca de la línea 15 del bloque `<script>` final verás:

```js
const FIREBASE_CONFIG = null; /* ← PEGA AQUÍ TU firebaseConfig ... */
```

Sustitúyelo por tu configuración real:

```js
const FIREBASE_CONFIG = {
  apiKey: "AIza....",
  authDomain: "logivera.firebaseapp.com",
  projectId: "logivera",
  storageBucket: "logivera.appspot.com",
  messagingSenderId: "1234567890",
  appId: "1:1234567890:web:abc123"
};
```

Guarda. (La apiKey de Firebase web no es secreta: la seguridad real está en las reglas que pegaste.)

## PARTE 3 — Subir a GitHub Pages (5 min)

1. Crea un repo en GitHub (puede ser privado el código, pero Pages lo hará público; si quieres URL no listada, usa un nombre raro).
2. Sube `logivera-v3.html` renombrado a **`index.html`** (y los otros dos archivos si quieres).
3. Repo → **Settings → Pages** → Source: `main` / root → Save. En 1-2 min tendrás `https://TUUSUARIO.github.io/REPO/`.
4. Vuelve a Firebase → **Authentication → Settings → Dominios autorizados** → **Agregar dominio** → `TUUSUARIO.github.io`.
   *Sin este paso el popup de Google se bloquea.*

## PARTE 4 — Primer uso (3 min)

1. Abre la URL. El chip dirá **NUBE CONECTADA · TIEMPO REAL**.
2. **Entrar con Google** con `carlosreyesrivera12@gmail.com` → entras como 👑 Súper Admin.
3. Te ofrecerá **cargar el catálogo inicial** (6 productos demo, vehículos, clientes de ejemplo) — acéptalo y edita los productos con tus datos reales, o empieza vacío y créalos.
4. Pestaña **Usuarios** → invita a tus empleados (su Gmail + rol) y a tus clientes/barras (su email). Cuando ellos abran la URL y entren con Google, el sistema los reconoce: empleados ven sus pestañas según permisos; clientes ven solo su portal de pedidos.

## Qué garantiza el modo nube

- **Mismo stock para todos, al instante**: cualquier cambio (pedido, escaneo, entrega) se refleja en todos los móviles/ordenadores conectados en 1-2 segundos.
- **Anti-sobreventa real entre usuarios simultáneos**: las reservas usan transacciones de Firestore; si dos barras piden a la vez las últimas cajas, solo una lo consigue y la otra recibe "sin stock suficiente".
- **Permisos en el servidor**: las reglas impiden que un cliente lea pedidos de otros, toque el almacén o se dé permisos, aunque manipule el HTML.
- **Auditoría inmutable**: nadie puede editar ni borrar registros de auditoría, ni siquiera el admin.
- **Funciona sin cobertura puntual**: persistencia offline activada; al recuperar red, sincroniza.

## Límites honestos para mañana

- Las **imágenes** de producto/pallet se guardan comprimidas dentro de Firestore (límite 1 MB por documento — suficiente para fotos de referencia, no para galerías). Si más adelante quieres fotos grandes, el paso es Firebase Storage.
- El plan gratuito de Firebase (Spark) cubre de sobra una operación de 40 barras: 50.000 lecturas/día y 20.000 escrituras/día.
- La optimización de rutas es por prioridad+zona; un optimizador real por distancia/tráfico es fase siguiente.
