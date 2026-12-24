# Auditoría UX y plan de optimización — FitTrack 12

**Producto:** FitTrack 12  
**Desarrollador:** Mranalytics  
**Fecha:** 2026-12-24  
**Alcance:** revisión estática del código actual en `src/App.tsx`, `src/style.css`, `package.json` y del workflow Android. No equivale todavía a una prueba visual en dispositivo ni a una validación funcional completa.

## 1. Objetivo de producto

FitTrack 12 debe permitir que una persona entienda rápidamente qué le toca hacer, registre su actividad sin fricción y vea su evolución durante 12 semanas. La interfaz debe priorizar claridad, accesibilidad, confianza y continuidad de los datos.

Principios de experiencia:
- **Una acción principal por pantalla:** que el usuario identifique qué hacer a continuación.
- **Lenguaje cotidiano:** instrucciones breves, concretas y consistentes en español rioplatense.
- **Progreso comprensible:** mostrar sesiones y semanas reales, no contadores ambiguos.
- **Datos bajo control:** explicar dónde se guardan y ofrecer una forma segura de exportarlos/restaurarlos.
- **Diseño móvil primero:** controles cómodos para usar en el gimnasio, con una mano y con poca atención.
- **Transparencia:** distinguir orientación general de recomendaciones personalizadas o profesionales.
- **Marca:** mantener “FitTrack 12” como producto y “Mranalytics” como desarrollador.

## 2. Hallazgos del código actual

### Prioridad crítica — lógica y confianza

1. **El contador de progreso no representa sesiones.** Actualmente cuenta ejercicios marcados (`done.length`) y lo compara con 60, aunque el rótulo dice “Entrenamientos registrados”. Debe definirse y mostrarse por separado: ejercicios completados, sesiones completadas y avance del plan.
2. **Las marcas de ejercicios no están asociadas a una fecha o sesión.** Se guardan en una lista global de nombres. Al completar un ejercicio, puede quedar marcado indefinidamente y el mismo nombre puede repetirse en días distintos. El registro debe identificarse por fecha + día/sesión + ejercicio.
3. **El día domingo cae en el entrenamiento del lunes.** El índice actual usa el primer día como fallback; conviene mostrar descanso/recuperación y permitir consultar el plan semanal.
4. **La semana 1–12 es manual y no está vinculada a una fecha de inicio.** El selector cambia el número mostrado, pero no calcula la semana transcurrida ni adapta el plan. Debe decidirse si el plan empieza con una fecha de inicio o si el usuario elige la semana manualmente.
5. **Riesgo de pérdida de datos.** Los registros se guardan únicamente en `localStorage`; no hay exportación, importación ni copia de seguridad visible. Debe diseñarse una exportación JSON y una restauración validada antes de incorporar sincronización en la nube.
6. **Validación numérica incompleta.** Los campos usan `Number()`; valores con coma decimal habituales en Argentina pueden convertirse en cero. También se aceptan registros con un campo vacío convertido a cero. Validar y normalizar decimales, rangos y campos realmente informados.

### Prioridad alta — claridad de uso

7. **La pantalla “Hoy” no ofrece un estado de descanso.** En días sin rutina debe explicar que descansar también forma parte del plan y ofrecer acceso al calendario semanal.
8. **La navegación tiene cinco pestañas en una barra compacta.** En teléfonos angostos, “Nutrición” y “Acerca de” pueden quedar apretadas. Probar en anchos pequeños; permitir desplazamiento horizontal o una navegación más clara sin ocultar destinos.
9. **La rutina no muestra claramente el estado de cada sesión.** Añadir resumen por día (pendiente / en curso / completada) y una acción evidente para empezar o continuar.
10. **El historial es difícil de interpretar.** Las fechas se guardan como texto localizado, sin orden cronológico robusto, y no hay edición/eliminación. Guardar fechas ISO y presentar fecha localizada; permitir corregir o borrar registros con confirmación.
11. **La guía visual puede crear expectativas incorrectas.** El SVG actual es un esquema animado genérico, no una demostración anatómica del ejercicio. Mantener el aviso visible y no presentarlo como video o técnica exacta. Mejorar cada movimiento solo con material validado.
12. **Las guías no cubren de forma específica todos los ejercicios.** Varios movimientos caen en una explicación genérica o comparten reglas. Revisar cada ejercicio y evitar instrucciones que no correspondan al equipo o variante.
13. **La nutrición muestra cifras fijas (2.400 kcal y macros) sin datos personales ni cálculo.** Presentarlas como ejemplo ilustrativo o reemplazarlas por una guía sin objetivos numéricos hasta tener un flujo de configuración responsable. No sugerir que son objetivos personalizados.
14. **Los textos de la rutina y nutrición son estáticos.** Añadir contexto de nivel, alternativas y criterios sencillos de progresión, sin prometer resultados.

### Prioridad media — calidad y accesibilidad

15. **Accesibilidad de controles.** Revisar foco visible, etiquetas accesibles, tamaño táctil, contraste, navegación por teclado/lector de pantalla y estados de checkbox. El input de ejercicio está visualmente oculto; asegurar que siga siendo accesible.
16. **Modal de ejercicio.** Añadir cierre con Escape, control de foco y retorno al botón que lo abrió; probar en pantallas pequeñas y con lector de pantalla.
17. **Movimiento reducido.** Ya existe una regla `prefers-reduced-motion` para la animación; verificarla en dispositivo y respetarla en cualquier animación nueva.
18. **Dependencia de Google Fonts.** Hay una importación remota. Asegurar que la app siga siendo legible sin conexión y considerar fuentes del sistema o empaquetadas.
19. **Versionado visible.** La versión “1.0.13” está escrita directamente en la pantalla Acerca de; evitar que quede desactualizada tras cada release.

## 3. Implementación inicial — fecha de inicio del plan

Se incorporó en la pantalla **Rutina** un campo de fecha de inicio. La semana del programa se calcula automáticamente en bloques de siete días desde esa fecha y se conserva en el almacenamiento local con la clave `ft-start-date`. El encabezado muestra la semana calculada, un estado previo al inicio o el plan completado. El selector manual de semana fue retirado.

**Alcance y limitaciones de esta primera implementación:**
- La fecha se guarda localmente en el dispositivo; todavía no se sincroniza ni se incluye en una copia de seguridad.
- El cálculo es temporal (siete días consecutivos desde la fecha elegida), no semanas de calendario de lunes a domingo.
- La rutina semanal y sus ejercicios todavía son iguales en las 12 semanas; el número de semana no modifica automáticamente cargas, repeticiones ni ejercicios.
- Cambiar o quitar la fecha de inicio reinicia el cálculo del período, pero no borra los registros anteriores.
- La implementación requiere validación mediante `npm run build` y pruebas en Android antes de publicar una release.

## 4. Orden recomendado de trabajo

### Fase 0 — Base y diagnóstico
- [ ] Ejecutar `npm install` y `npm run build` en PC.
- [ ] Levantar `npm run dev` y revisar las cinco secciones en vista móvil y escritorio.
- [ ] Probar al menos anchos de 320, 360, 390 y 430 px.
- [ ] Registrar capturas y defectos reproducibles antes de cambiar componentes.
- [ ] Confirmar el comportamiento real de persistencia en Android.

### Fase 1 — Corregir la experiencia central
- [ ] Rediseñar el modelo de progreso: fecha, sesión, ejercicios y estado.
- [ ] Resolver domingo/descanso y navegación entre días.
- [x] Vincular el plan de 12 semanas a una fecha de inicio elegida y calcular la semana automáticamente.
- [ ] Validar peso y cintura con coma o punto decimal, límites y mensajes claros.
- [ ] Permitir editar y eliminar registros.
- [ ] Corregir los textos del contador para que describan exactamente lo que miden.

### Fase 2 — Protección y continuidad de datos
- [x] Añadir exportación de datos en JSON.
- [x] Añadir importación JSON con validación estructural y confirmación antes de reemplazar datos.
- [ ] Documentar qué datos quedan en el dispositivo y qué sucede al borrar datos o desinstalar.
- [ ] Evaluar sincronización solo después de definir privacidad, autenticación y recuperación.

### Fase 3 — UX y accesibilidad
- [ ] Simplificar la navegación móvil y los estados vacíos.
- [ ] Añadir calendario/resumen semanal y estados de sesión.
- [ ] Mejorar accesibilidad del modal y controles.
- [ ] Revisar contenido de cada guía de ejercicio.
- [ ] Reformular nutrición para evitar objetivos fijos presentados como personalizados.
- [ ] Resolver versionado y funcionamiento sin conexión.

### Fase 4 — Validación y release
- [ ] Ejecutar build web y build Android firmado.
- [ ] Instalar la APK sobre la versión ya instalada para comprobar continuidad de firma y datos.
- [ ] Probar registro, cierre/reapertura, rotación/cambio de pantalla y modo sin conexión.
- [ ] Publicar una release solo después de revisar el checklist de aceptación.

## 5. Criterios de aceptación UX

- En menos de unos segundos se entiende qué corresponde hacer hoy, incluso si es descanso.
- Marcar un ejercicio no altera el historial de otros días.
- El avance distingue claramente ejercicios, sesiones y semanas.
- Los datos ingresados se conservan al cerrar y volver a abrir la app.
- Los valores decimales aceptan coma y punto, y nunca se guardan silenciosamente como cero por un error de formato.
- El usuario puede exportar sus datos y entiende cómo recuperarlos.
- Cada botón tiene una etiqueta clara, un área táctil cómoda y un estado de foco visible.
- La app sigue siendo usable sin conexión y con movimiento reducido.
- La nutrición y el entrenamiento dejan claros sus límites orientativos.

## 6. Decisiones pendientes — no asumir

- ¿El plan de 12 semanas debe comenzar en una fecha elegida por el usuario o permitir elegir semana manualmente?
- ¿El calendario debe permitir mover sesiones entre días?
- ¿La app debe seguir siendo completamente local o se quiere sincronización entre dispositivos?
- ¿Qué perfil inicial se va a configurar (objetivo, experiencia y disponibilidad)? No convertir cifras genéricas en recomendaciones personales sin ese flujo.
- ¿Se incluirán videos/fotos reales de ejercicios? El esquema SVG actual no sustituye ese material.

## 7. Método de trabajo en el repositorio

Cada mejora debe:
1. Tener un objetivo y un problema observable.
2. Actualizar esta auditoría o el documento funcional correspondiente.
3. Incluir pruebas manuales o automatizadas y su resultado.
4. Mantener la identidad **FitTrack 12 — Desarrollado por Mranalytics**.
5. No modificar la firma permanente, el keystore ni los secretos de GitHub Actions.
6. No publicar una versión nueva hasta que el build y las pruebas de aceptación estén verificados.

## 8. Estado de esta auditoría

Esta es una revisión estática inicial del código. Los puntos identificados son oportunidades o riesgos observables en la implementación; todavía no se afirma que todos se hayan reproducido en un teléfono. Las tareas deben cerrarse con evidencia de prueba y commits pequeños.
