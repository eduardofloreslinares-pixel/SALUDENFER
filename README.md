# Salud+ 3.0 · iPhone

SwiftUI para iOS 26 o posterior. Xcode 26. Compilación 21. El proyecto y el esquema conservan el nombre Enfermedades y el identificador com.eflores.enfermedades.

## Compilar desde GitHub

El código está en `Enfermedades-iOS.zip`. El workflow **Compilar Enfermedades** ejecuta los checks incluidos y genera el artefacto **Enfermedades-IPA**, sin firma y sin HealthKit. Conserva la misma cuenta/equipo de firma y el mismo identificador de la app para actualizar encima. Guarda un respaldo antes de actualizar y no desinstales la versión anterior.

## Datos y compatibilidad

La base de código disponible corresponde a la compilación 11. El identificador se cotejó con el Info.plist de la compilación 14. No se ha probado una migración desde esa instalación. Si dispones de un respaldo anterior, consérvalo antes de actualizar.

La app abre directamente en Enfermedades. Se eliminó Inicio y se retiraron la integración con Apple Salud, sus permisos y la sincronización con Mi Central. Salud+ no elimina copias previas de esos servicios ni descarga automáticamente datos que solo estén allí. Para esta versión los dos diarios son locales. Los archivos protegidos se guardan en Application Support y se excluyen del respaldo del sistema, igual que en el proyecto original.

Se conservan las rutas Enfermedades/journal.json y ActividadSexual/journal.json. Los nuevos campos de toma y configuración son opcionales. El historial de medicamentos también lee las fechas locales de ResumenSalud/paroxetina.json si el archivo existe. Las menciones antiguas de medicamentos se mantienen en la línea temporal sin contarlas automáticamente como tomas.

## Enfermedades

- Crea una tarjeta con +. Escribe el medicamento y, si quieres, la dosis o presentación. Puedes cambiar o quitar la asignación entrando en la tarjeta y pulsando el control de la pastilla.
- Un toque abre el detalle. Una pulsación de 0,6 segundos registra una toma local. Si falta la asignación se abre la configuración sin crear una toma. VoiceOver dispone de acciones para abrir, configurar y registrar.
- Al guardar, aparece la confirmación con hora y **Deshacer** durante ocho segundos. Después puedes editar o eliminar el registro en la línea temporal. Si los datos cambiaron, Deshacer no borra la entrada modificada.
- Se bloquea una segunda pulsación para el mismo nombre de medicamento en la misma tarjeta durante 60 segundos. Es una protección de interfaz frente a duplicados. No calcula horarios ni dosis.
- Una toma no cambia la gravedad ni reabre episodios curados. El resumen superior muestra las tomas de hoy y abre el historial. Al adjuntar manualmente un medicamento, activa **Registrar como tomado** solo si corresponde.
- La búsqueda acepta el nombre del medicamento configurado o de la enfermedad. Los filtros separan tarjetas en curso, con medicación y curadas.

## Actividad sexual

La tarjeta de color muestra encuentros, gasto en soles y calificación media del mes. El gráfico semanal sirve para seleccionar una fecha. Pulsa el mismo día otra vez para soltar el filtro. La búsqueda y el filtro por práctica se aplican a la lista de encuentros. Se mantienen perfiles, fotos, calendario, notas y datos de protección.

## Verificación

Ejecuta bash Checks/run.sh para verificar registros y deshacer, rechazos por duplicado, cambios de medicación, orden temporal, persistencia y evolución. El flujo también verifica la ausencia de permisos y del enlace al framework retirado. Antes de distribuir, prueba desplazamiento, pulsación larga, VoiceOver, Reducir movimiento y reapertura tras cerrar en un iPhone. La compilación completa requiere Xcode.
