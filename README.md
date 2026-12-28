# MIR4VE Timers

Sitio estático para GitHub Pages. La carpeta `mir4ve.github.io` es la raíz que debes publicar. Mantén las carpetas y rutas relativas: `index.html` carga los estilos, módulos y recursos desde ellas.

## Contenido del paquete

- `index.html`: estructura, contenido, metadatos y carga de módulos.
- `css/styles.css` y `css/visual-enhancements.css`: estilos principales y mejoras visuales.
- `js/site-core.js`: temporizadores, alarmas, selección de región, persistencia local y contador de presencia.
- `js/ui-localization.js`: interfaz en español, portugués e inglés.
- `js/reading-mode.js`, `js/floating-event.js` y `js/local-notifications.js`: modo lectura, promoción flotante y notificaciones locales.
- `js/token-*.js`: módulos de precios de tokens.
- `assets/`: fondos, ilustraciones, logotipos e iconos utilizados por la página y los estilos.
- `manifest.webmanifest`, iconos y `service-worker.js`: instalación PWA, iconos y caché offline del shell.
- `firebase.json`, `.firebaserc` y `firebase/database.rules.json`: configuración para publicar las reglas de Realtime Database en `darkomens-official`.

Se conservaron los recursos de ejecución, estilos, imágenes, iconos y metadatos del proyecto. Se excluyeron los metadatos internos de Git (`.git`), que no forman parte del sitio publicado. No se borraron imágenes o módulos por una suposición basada únicamente en su nombre.

## Persistencia de preferencias

Las preferencias se guardan en `localStorage` para el mismo origen del sitio. El servidor seleccionado usa `mir4_timer_server`; las alertas y sus ajustes se mantienen separadas por región. Los cambios del usuario permanecen después de recargar o cerrar el navegador, salvo que el propio usuario o el navegador borren los datos del sitio, o que el navegador bloquee el almacenamiento.

## Contador de conexiones activas (Firebase)

El contador de la cabecera utiliza Firebase Realtime Database y Firebase Anonymous Authentication del proyecto `darkomens-official`.

### Requisitos para reactivarlo

1. En [Firebase Console](https://console.firebase.google.com/project/darkomens-official/overview), confirma que la instancia `darkomens-official-default-rtdb` existe y que su URL coincide con `databaseURL` en `js/site-core.js`.
2. En **Authentication → Sign-in method**, habilita el proveedor **Anonymous**.
3. En **Realtime Database → Rules**, publica el contenido de `firebase/database.rules.json`.
4. Recarga el sitio publicado por HTTPS y revisa la consola del navegador si el indicador continúa mostrando `—`.

Las reglas permiten leer la presencia a usuarios autenticados y limitan las escrituras a las conexiones del UID autenticado. Admiten tanto la estructura actual (`connections/<uid>/<sessionId>`) como la estructura anterior (`connections/<pushId>` con un campo `uid`), y permiten borrar un nodo IP solo cuando ya no contiene conexiones. Para comprobar si quedan hijos utilizan `hasChildren()`, que sí forma parte del lenguaje de reglas de Realtime Database; `numChildren()` pertenece al SDK cliente y no debe usarse dentro del JSON de reglas. No se concede escritura pública sin autenticar.

El código actual registra cada sesión bajo el UID anónimo de Firebase y programa la limpieza mediante `onDisconnect`. Firebase comprueba las reglas tanto al registrar la operación como al ejecutarla cuando se pierde la conexión. La compatibilidad antigua se mantiene para ayudar a retirar conexiones que ya estaban registradas con la versión anterior.

La clave Firebase incluida en el frontend es una clave de identificación pública de la aplicación; no es una credencial de administrador. No añadas claves privadas, secretos de servicio ni credenciales administrativas al repositorio.

### Publicar reglas con Firebase CLI (opcional)

El archivo `.firebaserc` ya selecciona el proyecto `darkomens-official` y `firebase.json` apunta al archivo de reglas. Con Firebase CLI instalado e iniciada la sesión con una cuenta que tenga permisos en el proyecto, ejecuta desde esta carpeta:

```bash
firebase deploy --only database
```

También puedes publicar las reglas manualmente desde la pestaña **Rules** de Realtime Database. Usa un único método como fuente de verdad para evitar que una publicación posterior sobrescriba cambios realizados por el otro método.

### Qué cuenta el indicador

El indicador representa una estimación de **IPs públicas con conexiones activas**, no visitas históricas ni personas identificadas. Varias pestañas o dispositivos detrás de una misma IP cuentan como una sola IP. El hash de la IP es seudónimo, no anonimización absoluta. La consulta de IP pública depende de `api.ipify.org`; si ese servicio, Firebase o la conexión del visitante no están disponibles, el contador puede no registrar esa sesión.

## Notificaciones y PWA

`js/local-notifications.js` muestra notificaciones del navegador solo cuando el usuario ya concedió permiso. `service-worker.js` administra la caché offline del shell; no es un servidor de notificaciones push y no mantiene la página ejecutándose cuando el navegador está cerrado.

## Publicación en GitHub Pages

Publica el contenido de esta carpeta en la rama y directorio configurados en GitHub Pages. No cambies la estructura de carpetas. La configuración Firebase se incluye para desplegar las reglas de la base de datos, pero GitHub Pages no las publica automáticamente.


## Auditoría de limpieza y seguridad

Revisión del paquete: 28 de diciembre de 2026.

- No se encontraron archivos de ejecución huérfanos: los scripts se cargan desde `index.html` y/o el service worker; las hojas de estilo están enlazadas; las imágenes e iconos se referencian desde HTML, CSS o el manifiesto PWA.
- No se encontraron archivos duplicados por contenido. Se retiró únicamente una segunda etiqueta HTML `rel="shortcut icon"` que apuntaba al mismo `favicon.ico`; se conserva la declaración estándar del favicon.
- Se mantienen `README.md`, `.firebaserc`, `firebase.json` y `firebase/database.rules.json`: son documentación y configuración de mantenimiento/despliegue, no dependencias del navegador. `firebase.json` y `.firebaserc` permiten publicar las reglas con Firebase CLI.
- La configuración web de Firebase (incluida `apiKey`, `projectId`, `authDomain` y `databaseURL`) es configuración pública de cliente, no una credencial administrativa. La documentación oficial de Firebase indica que las claves API para servicios Firebase están diseñadas para incluirse en clientes; el acceso real lo controlan Security Rules, IAM y App Check. Nunca añadas claves privadas, archivos de cuentas de servicio ni credenciales administrativas a este repositorio.
- Las reglas de Realtime Database también son visibles en el repositorio. Eso no las hace inseguras por sí mismo: Firebase las ejecuta en el servidor y no dependen de que el contenido de las reglas sea secreto.
- **Privacidad de la presencia:** la regla `.read: auth != null` permite leer el árbol de presencia a cualquier cliente que consiga autenticarse, incluido un usuario anónimo del propio sitio. Por ello, el árbol debe contener solo los datos mínimos del contador. El hash SHA-256 de una IP es seudónimo, no anonimización irreversible; no almacenes allí información personal o sensible.
- App Check puede añadir protección contra clientes no autorizados, pero requiere registrar el dominio/proveedor web y desplegar su SDK antes de activar la aplicación obligatoria. No se ha activado ni modificado en esta limpieza para no interrumpir el contador que ya está funcionando.

### Resultado de la limpieza

No se eliminó ningún archivo de imagen, icono, CSS o JavaScript porque todos tienen una referencia comprobable o una función de mantenimiento/despliegue. Eliminar más archivos basándose solo en su nombre podría romper la página, el modo offline, la instalación PWA o la publicación de reglas Firebase.
