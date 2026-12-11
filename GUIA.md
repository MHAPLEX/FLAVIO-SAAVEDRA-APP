# BIO RITMO — Guía de publicación (todo gratis)

## 1. Firebase (10 min)
1. https://console.firebase.google.com → **Agregar proyecto** (desactiva Analytics).
2. **Build → Authentication → Comenzar → Email/contraseña → Habilitar**.
3. Pestaña **Users → Add user**: correo `admin@bioritmo.app` + una clave fuerte (es tu cuenta de entrenador).
4. **Build → Firestore Database → Crear base de datos** (modo producción, región `southamerica-east1`).
5. Pestaña **Reglas**: pega todo `firestore.rules` → **Publicar**.
6. ⚙ **Configuración del proyecto → Tus apps → Web (</>)** → registra → copia el objeto de configuración y pégalo en `firebase-config.js` (apiKey, authDomain, projectId, appId).

## 2. GitHub Pages
1. https://github.com → **New repository** (público), ej. `bioritmo`.
2. **Add file → Upload files**: sube TODOS los archivos de esta carpeta (index.html, exercises.js, firebase-config.js, sw.js, manifest.webmanifest, iconos) → Commit.
3. **Settings → Pages → Deploy from a branch → main / (root) → Save**. En 1–2 min tu web queda en `https://TU-USUARIO.github.io/bioritmo/`.
4. Vuelve a Firebase → **Authentication → Settings → Dominios autorizados → Agregar** `TU-USUARIO.github.io`.

## 3. Crear las cuentas
Entra a tu web con usuario `admin` y tu clave → **Clientes → Crear 10 cuentas**. Copia la lista (usuario y clave) y mándala por WhatsApp. Las claves solo se muestran una vez. Luego usa **Renombrar** y **Paquete** en cada cliente.

## 4. Instalar en iPhone (cada cliente)
Abrir el link en **Safari** → botón Compartir → **Añadir a pantalla de inicio** → Añadir.

## Uso diario
- **Horarios:** elige la fecha y marca cada hora (Disponible / Ocupado + cliente / Almuerzo / Turno general). Por defecto, L–V 6–10 am sale como turno general. 8–9 pm se muestra como último del día.
- **Planes:** elige cliente → por día elige foco → *Generar* o agrega ejercicios → *Guardar plan*.
- **Solicitudes:** aprueba o rechaza; al aprobar, los horarios se mueven solos.
- **Sesiones:** botón +1 al terminar cada entrenamiento.

## Notas
- Si un cliente olvida su clave: en Firebase → Authentication borra su usuario y créalo de nuevo desde la app (con otro usuario o el mismo).
- Cambios con 24 h de anticipación (lo valida el servidor); cancelar se permite siempre como aviso.
- Las claves de `firebase-config.js` son públicas por diseño; la seguridad está en las reglas de Firestore.

## Actualización: datos del cliente, historial y cancelaciones
- Tras subir los archivos nuevos, **vuelve a publicar `firestore.rules`** en Firebase (Reglas → pegar → Publicar); sin eso las funciones nuevas darán error de permisos.
- Cancelar el mismo día descuenta ½ sesión (se aplica cuando tú apruebas la solicitud). Cancelar con anticipación no descuenta.
- Para registrar tus sesiones usa Clientes → ✓ Sesión de hoy (queda en el historial).

## Actualización: abonos, nutrición, ranking y fichas de ejercicio
- Vuelve a publicar `firestore.rules` (hay colecciones nuevas: ejercicios, config, ranking, agua, comidas).
- Clientes → al final: **Datos de pago** (WhatsApp, Yape, BCP, CCI y la imagen del QR) → Guardar. Se guardan en Firebase, no en el código público.
- En Planes, toca ⓘ junto a un ejercicio para pegar su link de YouTube y editar la explicación (vale para todos los clientes).
