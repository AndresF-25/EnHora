# EnHora

App Android de recordatorios, escrita en Kotlin con Jetpack Compose. Funciona con datos locales.

> Proyecto desarrollado con asistencia de un agente de IA, bajo mi dirección. Lo uso para aprender Kotlin y desarrollo móvil.

## Funciones
- Recordatorios de una vez, diarios, semanales o en días elegidos, con varias horas por tarea.
- Calendario y resumen del día, con estados: pendiente, hecho o cancelado.
- Avisos con sonido, vibración o en silencio; posponer 5, 15 o 30 minutos.
- Reprogramación de alarmas tras reiniciar el teléfono o cambiar la hora.
- Widget de pantalla de inicio.
- Exportación a CSV.
- Temas claro y oscuro.

## Tecnologías
Kotlin 2.0, Jetpack Compose (Material 3), Room, Coroutines y Flow, ViewModel, AlarmManager, JUnit 4.

## Estructura (`app/src/main/java/com/enhora`)
- `data`: entidades, DAO, repositorio y reglas de repetición.
- `ui`: pantallas Compose y `MainViewModel`.
- `alarm`: programación y receptores de alarmas.
- `notification`: notificaciones y aviso sobre otras apps.
- `widget`: widget de inicio.

## Cómo ejecutar
1. Abrir el proyecto en Android Studio (JDK 17, SDK 35).
2. Sincronizar Gradle y ejecutar en un dispositivo o emulador con Android 8.0 (API 26) o superior.
3. Pruebas unitarias: ejecutar `app/src/test` desde Android Studio.

## Permisos
Notificaciones, alarmas exactas, mostrar sobre otras apps, vibración e inicio del dispositivo.
