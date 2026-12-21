CRED Y VACUNAS MIRONES — PAQUETE PARA NETLIFY

CONTENIDO
- index.html: página principal.
- logo.jpg, logo-sm.jpg, mascot.png: imágenes utilizadas por la página.
- netlify/functions/chat.mjs: función del asistente de IA (ruta /api/chat); las claves se mantienen en el servidor.
- netlify.toml y package.json: configuración de publicación y dependencia del SDK de Gemini.

PRUEBA LOCAL ANTES DE PUBLICAR
1. Puedes abrir index.html en tu navegador para revisar el diseño y probar las respuestas frecuentes preparadas.
2. Las preguntas abiertas requieren publicar el proyecto completo en Netlify. La función usa primero el AI Gateway de Netlify (sin clave) y, si falla, la clave propia guardada como GEMINAPY.

DESPLIEGUE RECOMENDADO
1. Descomprime esta carpeta en tu computadora.
2. Sube la carpeta completa a un repositorio de GitHub (no solo el HTML).
3. En Netlify, importa ese repositorio como un sitio nuevo. La configuración de publicación ya está en netlify.toml.
4. En Netlify abre: Site configuration > Environment variables (el nombre puede variar ligeramente según la interfaz).
5. Opcional (respaldo): agrega GEMINAPY con tu clave privada de Google AI Studio. No uses el nombre GEMINI_API_KEY, porque desactivaría el AI Gateway de Netlify. No la pegues en index.html ni la compartas públicamente.
6. Opcional: agrega GEMINI_MODEL si quieres usar otro modelo disponible en tu proyecto de Google AI Studio. Si no, se usa el valor predeterminado que está en chat.mjs.
7. Vuelve a desplegar el sitio después de guardar la variable.
8. La ruta /api/chat queda conectada por netlify.toml al desplegar el proyecto completo. Nunca pegues una clave dentro del HTML.
9. Las preguntas frecuentes comunes se responden localmente. Las preguntas abiertas no reconocidas pasan a la API, con caché de respuestas repetidas y un límite por conversación para ayudar a controlar el consumo.

IMPORTANTE
- La API key es secreta: nunca la pegues en index.html ni la publiques. Guárdala solo como variable de entorno GEMINAPY en Netlify.
- Abrir index.html localmente permite revisar el diseño y respuestas frecuentes, pero las preguntas abiertas necesitan Netlify Functions.
- No cambies la ruta /api/chat del HTML sin actualizar la regla de netlify.toml.
- El código actual no guarda las conversaciones en una base de datos.
- La información de vacunas, CRED, horarios, enlaces, ubicación y formulario se conserva tal como venía en los archivos originales. Antes de publicar, confirma con el establecimiento/MINSA que el contenido de salud y los datos de atención estén vigentes.


MEJORA DEL ASISTENTE
- Las consultas por edad muestran las vacunas correspondientes y una invitación breve a acudir al Centro de Salud Mirones para revisar el carné.
- Las preguntas abiertas que no coinciden con una respuesta frecuente se envían a la API del asistente; las consultas frecuentes siguen respondiéndose sin llamada a Gemini.
