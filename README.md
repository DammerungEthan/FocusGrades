# Focus Grades

<p align="center">
  <img src="assets/focus-grades-icon.png" alt="Icono de Focus Grades" width="112" />
</p>

Focus Grades es una aplicación móvil para registrar calificaciones por asignatura, consultar el promedio acumulado y calcular qué nota necesitas para aprobar.

[Funciones](#funciones) · [Instalación](#instalación) · [Respaldos y migración a v2](#respaldos-y-migración-a-v2) · [Compilar APK localmente](#compilar-apk-localmente) · [Licencia](#licencia)

## Funciones

- Registra asignaturas y evaluaciones con su nota y porcentaje.
- Elige una escala de 0–5, 0–10 o 0–100 y configura la nota mínima para aprobar.
- Consulta el promedio acumulado, el porcentaje evaluado y pendiente, la nota necesaria y el estado de la meta.
- Simula una evaluación sin modificar las notas guardadas.
- Personaliza el tema, el color de acento y la precisión decimal.
- Exporta y restaura respaldos JSON, comparte las notas en CSV y genera informes de texto.
- Consulta actualizaciones publicadas en GitHub y agrega materias de demostración.

## Tecnologías

React Native, Expo SDK 58 y JavaScript. Los datos se guardan localmente con AsyncStorage.

## Instalación

Necesitas Node.js y npm. Para trabajar desde una copia local, clona el repositorio e instala las dependencias.

```sh
git clone https://github.com/DammerungEthan/FocusGrades.git
cd FocusGrades
npm ci
```

Inicia Expo desde la raíz del proyecto.

```sh
npx expo start
```

Escanea el código QR con Expo Go en Android, si tu versión de Expo Go es compatible con el SDK del proyecto. Mantén la terminal abierta durante el desarrollo. Si la conexión por red local falla, prueba `npx expo start --tunnel`.

## Respaldos y migración a v2

Antes de desinstalar la versión anterior, abre **Configuración → Copia de seguridad → Exportar JSON** y guarda el archivo fuera del teléfono.

La versión 2.0.0 usa una clave de firma nueva. Si Android impide instalarla sobre la versión anterior:

1. Comprueba que tienes el respaldo JSON guardado.
2. Desinstala la versión anterior e instala la v2.
3. Abre **Configuración → Copia de seguridad → Restaurar JSON** y selecciona el archivo.

La restauración reemplaza los datos locales actuales. Para las siguientes actualizaciones, conserva el identificador `com.dammerungethan.focusgrades` y el mismo certificado de firma de v2.

## Compilar APK localmente

Necesitas Android SDK, Java y las dependencias del proyecto. La compilación de publicación también requiere la configuración privada `android/keystore.properties` y su keystore. El archivo Gradle exige esa configuración incluso al evaluar otras tareas de compilación.

Desde la raíz, en un entorno compatible con Bash:

```sh
npm run build:android:local
```

El script usa `JAVA_HOME` y `ANDROID_HOME` si están definidos. De lo contrario, busca Java y el SDK en las rutas predeterminadas de Android Studio bajo `$HOME/Android`. La primera compilación puede descargar Gradle y componentes del SDK.

El APK se guarda en `dist/Focus-Grades-v2.0.0.apk` para la versión 2.0.0. El nombre se genera a partir de la versión de `app.json`.

### Privacidad de la firma

Mantén el keystore y sus contraseñas en privado. `android/app/release.keystore` y `android/keystore.properties` están ignorados por Git. Conserva una copia segura del keystore de publicación y evita regenerarlo para las actualizaciones de v2.

## Publicar una versión

1. Actualiza la versión en `app.json`, `package.json`, `package-lock.json` y `android/app/build.gradle`. Incrementa también `versionCode` en `app.json` y `android/app/build.gradle`.
2. Compila el APK con la firma de publicación.
3. Crea un Release en GitHub con una etiqueta que coincida con la versión, por ejemplo `v2.0.0`, añade las notas y adjunta el APK.

En las notas del primer Release de v2, advierte que los usuarios deben exportar su respaldo JSON antes de desinstalar la versión anterior. La app consulta los Releases públicos y abre la descarga del APK; Android solicita confirmar la instalación.

## Contribuir

Puedes abrir un issue para describir un problema o proponer una mejora. Para cambios de documentación, crea una rama en tu fork, edita el README y abre un pull request explicando qué mejoraste.

## Licencia

[MIT](LICENSE) · Creada por [DammerungEthan](https://github.com/DammerungEthan).
