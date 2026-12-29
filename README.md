# Asistentec

Asistente de voz con personaje en 3D para Linux, Windows y Android. Toma notas, apunta tareas y recordatorios, redacta actas, lee y envía correo, trabaja con archivos y mira por la cámara. En el ordenador también puede manejar el ratón y el teclado para hacer tareas por ti, siempre con tu permiso.

Puedes ponerle el nombre que quieras y elegir entre cinco personajes: robot, dinosaurio, zorro, panda y pingüina.

## Descargar

Los archivos están en la [última versión publicada](https://github.com/caprietoj/asistentec/releases/latest).

| Sistema | Archivo | Cómo se instala |
| --- | --- | --- |
| Android 8 o posterior | `Asistentec-1.0.0-android.apk` | Ábrelo en el teléfono. Android pedirá permiso para instalar apps desde ese sitio |
| Windows 10 y 11 | `Asistentec-1.0.0-windows-instalador.exe` | Ábrelo y sigue los pasos |
| Linux Mint, Ubuntu, Debian | `Asistentec-1.0.0-linux-amd64.deb` | Doble clic e Instalar |
| Otras distribuciones de Linux | `Asistentec-1.0.0-linux-x86_64.AppImage` | Permite ejecutarlo en sus propiedades y ábrelo. En Ubuntu usa mejor el `.deb` |

**Aviso azul en Windows.** El instalador no lleva una firma de pago, así que Windows puede decir que protegió tu PC. Pulsa **Más información** y luego **Ejecutar de todas formas**.

`HUELLAS.txt` contiene la huella SHA-256 de cada archivo, para comprobar que la descarga es la original.

## Empezar

1. Toca el micrófono y habla, o escribe. Sin conectar nada ya entiende órdenes como «recuérdame llamar a Ana mañana a las 10» o «apunta comprar pan».
2. Para conversar de verdad, conecta una IA en la sección **IA**: con una clave (Gemini, OpenAI, Claude, OpenRouter y otras), con una suscripción (solo en el ordenador) o con un modelo de tu propio equipo.
3. En el ordenador, descarga ahí mismo el oído y las voces naturales para usarlo sin internet.

## Qué cambia en cada sistema

| | Linux | Windows | Android |
| --- | --- | --- | --- |
| Notas, tareas, correo, cámara, seguridad | Sí | Sí | Sí |
| Voz | Voces naturales, descargables en la app | Voces naturales, descargables en la app | Las voces y el oído del teléfono |
| Recordatorios con la app cerrada | No | No | Sí |
| Manejar el ratón, el teclado y las ventanas | Sí, en sesiones X11 | Sí | No |
| Suscripciones sin clave | Sí | Sí | No |
| Conversar sin internet | Sí | Sí | Solo órdenes básicas |

## Privacidad

No hay servidores propios ni recogida de datos. Las notas, el correo y las claves se guardan en tu dispositivo. Lo que dices solo sale de él hacia la IA que tú conectes.
