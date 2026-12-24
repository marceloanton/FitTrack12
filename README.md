# FitTrack 12

Aplicación Android de entrenamiento, nutrición y seguimiento personal.

**Producto:** FitTrack 12  
**Desarrollado por:** Mranalytics  
**Plataforma:** React + TypeScript + Vite + Capacitor (Android).

## Funcionalidades actuales

- Rutina semanal de 5 días.
- Cálculo automático de la semana del programa a partir de una fecha de inicio elegida.
- Marcado local de ejercicios.
- Guías textuales y esquemas SVG animados orientativos.
- Guía nutricional general con valores de referencia estáticos.
- Registro local de peso, cintura y notas, con validación de valores y decimales con coma o punto.
- Exportación e importación de respaldo JSON para sesiones, registros y fecha de inicio.
- Pantalla Acerca de con identidad Mranalytics.

> Los datos actuales se guardan en el almacenamiento local del navegador/WebView del dispositivo. La versión actual no ofrece sincronización, exportación ni restauración desde la interfaz. Antes de desinstalar o borrar los datos de la app, asumí que los registros locales pueden perderse.

## Requisitos

- Node.js 22 (el workflow de Android usa Node 22).
- npm.
- Para desarrollo Android local: Android SDK y Java 21, además de Capacitor.

## Desarrollo web

```bash
npm install
npm run dev
```

## Validar compilación web

```bash
npm run build
```

## Android

El proyecto usa Capacitor. Para inicializar Android si todavía no existe la carpeta nativa:

```bash
npx cap add android
```

Después de compilar la app web, sincronizar los recursos:

```bash
npx cap sync android
```

## APK firmada y releases

El workflow `.github/workflows/android.yml` se ejecuta:
- Manualmente mediante `workflow_dispatch`.
- Al publicar un tag que empiece con `v` (por ejemplo, `v1.0.14`).

El workflow genera una APK release firmada, verifica la firma y la adjunta a GitHub Actions como artefacto. Cuando se ejecuta con un tag, también publica una GitHub Release con `FitTrack12.apk`.

**Importante:** la firma de publicación depende de los cuatro secretos `ANDROID_*` configurados en GitHub. No regenerar ni reemplazar el keystore permanente ni modificar sus contraseñas sin un plan explícito de migración: las actualizaciones deben conservar la misma firma para instalarse sobre la versión existente.

## Documentación del producto

- [Auditoría UX y plan de optimización](docs/UX_AUDIT.md): hallazgos del código actual, prioridades, fases y criterios de aceptación.

## Identidad

FitTrack 12 es el producto. **Mranalytics** es su desarrollador y debe conservarse en la interfaz, documentación y publicaciones.
