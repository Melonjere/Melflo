# Melflo para Android (base de compilación)

Este paquete prepara tu archivo HTML para compilar un APK Android con Capacitor y GitHub Actions.

## Archivos
- `www/index.html`: tu Melflo HTML original.
- `capacitor.config.json`: nombre e identificador Android.
- `.github/workflows/build-apk.yml`: compila un APK de prueba automáticamente.

## Cómo usarlo desde el celular
1. Descarga y descomprime este ZIP.
2. Sube el contenido de esta carpeta a tu repositorio GitHub `Melonjere/Melflo`.
   Deben quedar `package.json`, `capacitor.config.json`, `www/` y `.github/` en la raíz.
3. Abre la pestaña **Actions** del repositorio.
4. Selecciona **Build Melflo APK** y pulsa **Run workflow** (o espera a que termine el flujo al subir los archivos).
5. Cuando termine, abre la ejecución y descarga el artefacto **Melflo-APK**. Dentro estará `app-debug.apk`.

## Importante: funciones disponibles
El HTML conserva las funciones locales de Melflo. El calendario, los registros, las notas, el perfil y el tema usan `localStorage`, por lo que pueden seguir disponibles sin Internet en ese mismo dispositivo.

El archivo original llama a `window.claude` mediante `claude.use("sample")`, `claude.use("user")` y `claude.use("db")`. Esa integración no forma parte de un APK normal de Capacitor. Por eso, el asistente de preguntas y respuestas, la sincronización en la nube y el chat entre parejas no funcionarán en el APK hasta migrarlos a un backend propio (por ejemplo, Firebase/Supabase y un servicio seguro para el asistente). No pongas claves privadas de API dentro del HTML o del APK.

El APK generado aquí es un APK **debug de prueba**, no un lanzamiento firmado para Play Store. El icono personalizado también queda pendiente de incorporar.
