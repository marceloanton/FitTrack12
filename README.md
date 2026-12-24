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
- Importación de rutinas de entrenador mediante archivos `.fittrack`, con validación y vista previa antes de activarlas.
- Creador visual de rutinas para profesores, con días, ejercicios, series, repeticiones, descansos y notas; descarga del archivo `.fittrack` para enviarlo por correo.
- Rutinas importadas con series, repeticiones, descansos y notas por ejercicio.
- Selector de color de énfasis persistente.
- Pantalla Acerca de con identidad Mranalytics.

 > Los datos se guardan localmente en el dispositivo. No hay sincronización en la nube. Exportá respaldos periódicamente antes de desinstalar la app o borrar sus datos.

## Crear una rutina para enviar

En la sección **Rutina → Crear archivo para un alumno**, completar el nombre del plan, profesor y duración. Agregar días y ejercicios; cada ejercicio permite configurar series, repeticiones, descanso y notas. Al descargar, se genera un archivo `.fittrack` compatible con el importador. El archivo se puede adjuntar a un correo electrónico.

## Importar una rutina de entrenador

1. El profesor prepara un archivo JSON con el formato `fittrack-routine` versión `1` y lo guarda con extensión `.fittrack`.
2. El alumno descarga el adjunto del correo en su teléfono.
3. En FitTrack 12, abre **Rutina → Rutina del profesor → Seleccionar archivo de rutina**.
4. Revisa la vista previa y toca **Importar y activar rutina**.

La aplicación valida el archivo antes de importarlo. Se aceptan hasta cinco días (LUN, MAR, MIÉ, JUE y VIE), hasta 30 ejercicios por día, series, repeticiones, descanso y notas. El archivo debe ser JSON UTF-8 y no puede superar 1 MB.

Plantilla lista para adaptar: [`docs/plantilla-rutina.fittrack`](docs/plantilla-rutina.fittrack).

La importación reemplaza el plan activo, pero no elimina el historial de peso, cintura ni sesiones guardadas. Para volver al plan original, usar **Volver a la rutina original**.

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
