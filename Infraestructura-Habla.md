Welcome to theInfraestructura de Habla

**Documento técnico** · actualizado el 27 de noviembre de 2026  
**Producción:** [habla-vercel-eight.vercel.app](https://habla-vercel-eight.vercel.app/)  
**Repositorio:** [nithklok-ntk/habla](https://github.com/nithklok-ntk/habla)  
**Versión de referencia:** `v1.0.0` · commit `caf58f08910a20a068d1f408dc4de92207fa54d5`

## 1. Resumen

Habla es una aplicación web estática para aprender idiomas, con cuatro áreas: **Practicar**, **Prueba tu nivel**, **Aprender** y **Mi progreso**. Vercel sirve las páginas, recursos estáticos y funciones API. El navegador controla la interfaz, el audio local, los avatares y el almacenamiento del progreso. No hay una base de datos de usuarios ni un backend persistente para guardar el historial entre dispositivos.

```mermaid
flowchart LR
  U[Persona usuaria] --> V[Vercel: páginas y recursos estáticos]
  V --> I[index.html: menú]
  V --> A[app.html: aplicación]
  A --> S[JavaScript del navegador]
  S --> L[(localStorage del navegador)]
  S --> P[Piper local: voces]
  S --> W[Whisper local: respaldo ASR]
  S --> G[/api/gemini]
  S --> T[/api/transcribe]
  S --> TL[/api/transcribe-live]
  G --> GE[Gemini]
  G --> OR[OpenRouter]
  T --> GE
  TL --> GE
  S -. audio en vivo con token efímero .-> GE
```

## 2. Aplicación web

- **`index.html`** es el menú de entrada y ofrece enlaces a las cuatro secciones. Incluye el acceso de instalación de la PWA y comienza a preparar la voz local seleccionada.
- **`app.html`** contiene la interfaz de la aplicación, selección de idioma, vistas, estilos base y carga de módulos JavaScript. La navegación entre secciones se refleja en la URL para que cada sección pueda abrirse y recargarse directamente.
- **Diseño adaptable:** hojas CSS dedicadas a escritorio, móvil y navegación ilustrada. La interfaz admite instalación como PWA mediante `habla.webmanifest` y `manifest.webmanifest`; `app-install.js` gestiona el flujo de instalación disponible en el navegador y sistema operativo.
- **Recursos estáticos:** `assets/` contiene logotipos, ilustraciones, avatares, estados gráficos del menú e imágenes de lecciones. `audio/` contiene clips de ejemplo. `audio-manifest.json` relaciona las frases de las lecciones con los audios disponibles; `pronunciation-map.json` aporta guías fonéticas.

La aplicación no requiere un framework o un proceso de compilación: es HTML, CSS y JavaScript servido como archivos estáticos. Las API se implementan como funciones serverless de Vercel en `api/`.

## 3. Servicios y funciones API

| Ruta | Función | Proveedor / datos enviados |
|---|---|---|
| `POST /api/gemini` | Conversación con Charlotte, recomendación de tema, dudas, explicación del último mensaje y evaluación/feedback de Arthas. También expone `GET` de estado y modelos configurados. | Envía texto e instrucciones al proveedor elegido. Gemini se intenta primero; OpenRouter se usa como respaldo en condiciones definidas por el servidor. |
| `POST /api/transcribe` | Transcripción por lotes de una grabación WAV mono de hasta 30 segundos. `GET` informa el modelo y si la clave está configurada. | Envía el audio a `gemini-3.5-transcribe` usando la clave de Gemini. |
| `POST /api/transcribe-live` | Solicita una credencial efímera limitada para abrir una sesión de transcripción en vivo. `GET` informa el estado de configuración. | La función guarda la clave de Gemini en el servidor y entrega un token temporal. El navegador transmite audio en vivo directamente al endpoint WebSocket de Gemini con ese token; el token tiene duración corta y una sola sesión. |
| `POST /api/voice` | Endpoint retirado; responde `410` e indica que se use voz local. | No genera audio ni llama a un proveedor de voz. |

Las funciones rechazan métodos u orígenes no permitidos y limitan los tipos/tamaños de solicitudes. `api/gemini.js` valida las tareas y mensajes, limita la conversación a 15 respuestas y aplica un límite de solicitudes por IP en memoria de la función. Como el estado en memoria de una función serverless no es almacenamiento global persistente, ese límite es una protección básica, no una cuota fiable por cuenta o usuario.

## 4. Flujo de IA y uso de cuota

### Conversación y ayuda

El navegador envía a `/api/gemini` una tarea y el contexto de texto necesario. El servidor usa `GEMINI_MODEL` o, si no está definida, `gemini-3.5-flash-lite`. Si Gemini falla en casos reconocidos, el servidor puede cambiar a OpenRouter, que usa `OPENROUTER_MODEL` o `openrouter/free`. El servidor informa cuál proveedor respondió. Cuando la nube no puede continuar, la interfaz dispone de modo local/guiado según la función y el módulo del cliente.

Las tareas aceptadas incluyen conversación, feedback final, explicación de Charlotte y dudas con Arthas. El audio de la respuesta hablada no se manda al endpoint de conversación: primero se transcribe y después el texto revisado se envía al conversar. La opción de recomendación de tema puede generar una solicitud; seleccionar un tema manualmente evita esa consulta de recomendación.

### Transcripción

La captura de voz usa el micrófono del dispositivo. El cliente abre la transcripción en vivo de Gemini y muestra segmentos parciales en pantalla. La sesión de audio se limita a 30 segundos. Si Live no está disponible antes de enviar audio, el cliente puede intentar `/api/transcribe` con la grabación completa. Si Gemini no está disponible o se alcanzó un límite, Whisper Base/Tiny se prepara y ejecuta localmente. Para evitar enviar dos veces la misma grabación, el flujo no inicia una transcripción por lotes después de que ya intentó mandar audio a Live.

La preparación del token de Live consume una solicitud de autenticación; la sesión de transcripción usa el servicio de Gemini y su cuota. La transcripción por lotes también usa cuota propia del modelo. Whisper local no llama a Gemini ni a OpenRouter.

### Voz

Piper genera la voz de Charlotte y Arthas en el dispositivo mediante un Web Worker y modelos descargados bajo demanda, guardados por el motor local/navegador. El código no usa Gemini TTS para estas voces. Los archivos del motor y los modelos de voz pueden descargarse de los distribuidores/CDN indicados en `VOICE-MODEL-NOTICES.md`; el tamaño y disponibilidad dependen del idioma y el proveedor del recurso. Las voces y modelos no están incluidos en el repositorio.

La pronunciación de los ejemplos de Aprender se reproduce con archivos de audio estáticos registrados en `audio-manifest.json`; esos botones no llaman a una IA.

## 5. Avatares y módulos del navegador

`avatar-engine.js` y `avatar-motion.js` montan los avatares ilustrados 2.5D de Charlotte y Arthas, sus ajustes de calidad y reacciones. Las animaciones se procesan en el navegador; la sincronización de boca se apoya en el audio local reproducido. No usan un servicio remoto de generación de modelos o animación ni consumen cuota de Gemini/OpenRouter. Los recursos de referencia que no están enlazados desde la interfaz de producción no forman parte del runtime publicado.

Otros módulos principales:

- `practice-flow.js`: estado de conversación, grabación, transcripción, reacciones, sugerencias e historial.
- `local-voice.js` y `local-voice-worker.js`: preparación y generación de voz con Piper.
- `local-microphone.js` y `local-microphone-worklet.js`: captura y procesamiento de muestras de audio.
- `gemini-live-transcription.js`, `gemini-transcription.js`, `local-transcription.js` y `local-transcription-worker.js`: transcripción en nube y alternativa Whisper local.
- `placement-test.js`, `placement-test-bank.js` y `placement-test-rotation.js`: banco, selección rotativa y evaluación del test de nivel.
- `learn-foundations.js`, `learn-applied.js`, `lesson-enhancements.js` y `lesson-example-expansion.js`: contenido y presentación de lecciones.
- `learn-mobile.js`, `learn-mobile.css`, `learn-desktop.css` y `desktop-language-picker.js`: adaptación de la experiencia de aprendizaje a pantalla y dispositivo.

## 6. Datos y persistencia

El progreso vive en `localStorage` del navegador. Entre las claves actuales se encuentran:

| Clave | Contenido |
|---|---|
| `hablaConversations_v1` | Historial y feedback final de conversaciones completadas. |
| `habla-level-test-history-v1` y `habla-level-test-v2:<idioma>` | Historial y último resultado de las pruebas de nivel. |
| `hablaLessonHistory_v1` y `hablaLessons_<idioma>` | Eventos y lecciones completadas por idioma. |
| `hablaStudyLanguage` | Idioma de aprendizaje seleccionado. |
| `hablaPhonetics` | Preferencia de la guía fonética. |

Por ello, los datos no se sincronizan entre navegador, dispositivos o perfiles; borrar los datos del sitio puede eliminarlos. La app no dispone actualmente de inicio de sesión ni de almacenamiento remoto de progreso. Los modelos descargados del navegador pueden tener su propio caché administrado por el motor de voz o el navegador.

## 7. Configuración y seguridad

Las claves del servidor se configuran en **Vercel → Project → Settings → Environment Variables** y no deben escribirse en HTML, JavaScript público ni en Git:

- `GEMINI_API_KEY` — conversaciones y transcripción Gemini.
- `OPENROUTER_API_KEY` — proveedor alternativo para tareas de IA.
- `GEMINI_MODEL` — opcional; valor predeterminado `gemini-3.5-flash-lite`.
- `OPENROUTER_MODEL` — opcional; valor predeterminado `openrouter/free`.

`.gitignore` y `.vercelignore` excluyen `.env*`; también excluyen dependencias y algunos directorios auxiliares. Las respuestas API sensibles usan encabezados de no almacenamiento en caché. Las claves no deben compartirse en capturas ni registrarse en el cliente. Los proveedores pueden cambiar sus modelos, límites, condiciones y precios; la aplicación no controla esas políticas y el nombre `free` no garantiza disponibilidad ilimitada ni ausencia de cambios futuros.

## 8. Despliegue y publicación

`vercel.json` define las funciones API, su duración máxima y encabezados de caché. Las páginas principales evitan caché para que las actualizaciones sean visibles; los audios MP3 usan caché público de un año e inmutable. Los archivos estáticos se publican junto con las funciones.

El repositorio conectado a Vercel usa `main`; los cambios confirmados y subidos a esa rama son la fuente habitual del despliegue de producción. Las variables de entorno se administran en Vercel y no viajan en el repositorio. La etiqueta de GitHub `v1.0.0` señala el commit oficial de esta versión. Una etiqueta de release por sí sola no equivale a un cambio de código ni requiere un despliegue distinto si apunta al mismo commit de producción.

Para trabajar localmente, clona el repositorio, instala Vercel CLI si hace falta, configura secretos de desarrollo fuera de Git y usa `vercel dev` para probar las rutas serverless junto con el sitio. Abrir únicamente `index.html` como archivo local permite inspeccionar parte de la interfaz, pero no reproduce las funciones `/api/*` ni todas las capacidades de micrófono, voz y PWA que requieren un origen seguro.

## 9. Mapa resumido del repositorio

```text
.
├── index.html                  # Menú de inicio
├── app.html                    # Aplicación y vistas
├── api/                        # Funciones serverless de Vercel
├── assets/                     # Logos, ilustraciones y avatares
├── audio/                      # Audios estáticos de lecciones
├── *.js                        # Lógica modular del cliente
├── *.css                       # Estilos por áreas y dispositivos
├── audio-manifest.json         # Índice de clips de lecciones
├── pronunciation-map.json      # Referencias de pronunciación
├── habla.webmanifest           # Metadatos PWA
├── manifest.webmanifest        # Manifiesto complementario
├── vercel.json                 # Funciones y cabeceras de hosting
└── GEMINI_SETUP.md             # Configuración de proveedores y límites
```

## 10. Límites conocidos

- El historial está asociado al navegador y no tiene respaldo en servidor.
- La conversación y transcripción en nube dependen de conectividad, claves, cuotas y disponibilidad del proveedor.
- La transcripción Live utiliza un token temporal y una conexión directa del navegador a Gemini; los errores o límites pueden activar alternativas locales.
- Piper y Whisper requieren descargar recursos al dispositivo. El espacio, tiempo de descarga y rendimiento dependen del dispositivo, navegador, idioma y red.
- Los nombres, precios, modelos y cuotas de terceros pueden cambiar; hay que verificar sus paneles oficiales antes de presupuestar uso.
- La limitación en memoria de las funciones serverless no sustituye autenticación, cuotas por cuenta ni un sistema persistente de abuso.
 ProPresets wiki!
