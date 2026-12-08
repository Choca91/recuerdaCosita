# Recuerda Cosita

App web para hacer el check list de las compras de mercadería del mes, con colores pastel y **lista compartida**: cada persona entra con su cuenta y todos ven y marcan la misma lista en tiempo real, desde cualquier dispositivo.

## Funciones
- Cuentas con correo y contraseña (Firebase Authentication), con recuperación de contraseña.
- Lista compartida: una persona la crea y comparte su código de 6 caracteres; las demás se unen con ese código (hasta 6 personas).
- Sincronización en tiempo real entre dispositivos (Cloud Firestore).
- Tres categorías: Frutas y verduras, Abarrotes, Carnes y congelados.
- Agregar productos con cantidad, marcarlos como comprados y eliminarlos.
- Tickets de regaloneo: 1 por producto marcado, +3 al completar una categoría y +5 al completar toda la lista.
- Premios fijos: La derecha (10), La izquierda (10), Espalda (20), Baile (30), Baile + disfraz (50). El historial muestra quién canjeó cada uno.
- "Empezar mes nuevo": desmarca todo y guarda los tickets no canjeados.
- Deshacer al eliminar, canjear o empezar mes nuevo.
- Ícono propio y manifiesto para agregarla a la pantalla de inicio del celular.

## Configuración (una sola vez)

1. Entra a <https://console.firebase.google.com> y crea un proyecto (puedes desactivar Google Analytics).
2. **Authentication** → Comenzar → pestaña *Sign-in method* → activa **Correo electrónico/contraseña**.
3. **Authentication → Settings → Authorized domains** → agrega `choca91.github.io`.
4. **Firestore Database** → Crear base de datos → modo producción → elige una ubicación (por ejemplo `southamerica-east1`).
5. En Firestore, pestaña **Reglas**: borra lo que hay, pega el contenido de [`firestore.rules`](firestore.rules) y presiona **Publicar**.
6. **Configuración del proyecto** (engranaje) → *Tus apps* → ícono web `</>` → registra la app (sin Hosting) → copia el objeto `firebaseConfig`.
7. Pega esos valores en [`firebase-config.js`](firebase-config.js) y guarda el cambio en GitHub.
8. En GitHub: **Settings → Pages** → rama `main`, carpeta `/ (root)` → Save. La app queda en `https://choca91.github.io/recuerdaCosita/`.

## Uso
1. Cada persona crea su cuenta con su correo.
2. La primera toca **Crear una lista nueva** y copia el código que aparece arriba.
3. La otra persona toca **Unirme** y escribe ese código.

Para probarla en tu computador, sírvela con un servidor local (por ejemplo `python -m http.server`) y abre `http://localhost:8000`; `localhost` ya viene autorizado en Firebase.
