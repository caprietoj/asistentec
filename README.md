# Asistentec

Asistente de voz con personaje en 3D para Linux, Windows y Android. Toma notas, apunta tareas y recordatorios, redacta actas, lee y envía correo, trabaja con archivos y mira por la cámara. En el ordenador también puede manejar el ratón y el teclado para hacer tareas por ti, y recibir órdenes desde tu teléfono, que además puede encenderlo.

Puedes ponerle el nombre que quieras y elegir entre cinco personajes: robot, dinosaurio, zorro, panda y pingüina.

## Descargar

Los archivos están en la [última versión publicada](https://github.com/caprietoj/asistentec/releases/latest).

| Sistema | Archivo | Cómo se instala |
| --- | --- | --- |
| Android 8 o posterior | `Asistentec-1.4.2-android.apk` | Ábrelo en el teléfono. Android pedirá permiso para instalar apps desde ese sitio |
| Windows 10 y 11 | `Asistentec-1.4.2-windows-instalador.exe` | Ábrelo y sigue los pasos |
| Linux Mint, Ubuntu, Debian | `Asistentec-1.4.2-linux-amd64.deb` | Doble clic e Instalar |
| Otras distribuciones de Linux | `Asistentec-1.4.2-linux-x86_64.AppImage` | Permite ejecutarlo en sus propiedades y ábrelo. En Ubuntu usa mejor el `.deb` |

**Aviso azul en Windows.** El instalador no lleva una firma de pago, así que Windows puede decir que protegió tu PC. Pulsa **Más información** y luego **Ejecutar de todas formas**.

`HUELLAS.txt` contiene la huella SHA-256 de cada archivo, para comprobar que la descarga es la original.

## Empezar

1. Toca el micrófono y habla, o escribe. Sin conectar nada ya entiende órdenes como «recuérdame llamar a Ana mañana a las 10» o «apunta comprar pan».
2. Para conversar de verdad, conecta una IA en la sección **IA**: con una clave (Gemini, OpenAI, Claude, OpenRouter y otras), con tu suscripción de ChatGPT u OpenCode Go, iniciando sesión en el navegador, o con un modelo de tu propio equipo.
3. Si en el teléfono el micrófono no te entiende, la app te ofrece descargar su propio oído, que funciona sin internet en español y en inglés. En el ordenador, descarga ahí mismo el oído y las voces naturales para usarlo sin internet.

## Encargos largos

Puedes pedirle varias cosas de una vez. Primero hace un plan, que ves en pantalla, y sigue los pasos en orden hasta el final. Si uno necesita permiso, espera tu respuesta y continúa por donde iba. Si la IA falla un momento, lo vuelve a intentar.

Puedes pararlo cuando quieras. Si algo queda a medias, el botón **Seguir con lo que falta** retoma el encargo sin repetir lo ya hecho.

## Órdenes desde el teléfono

Con Asistentec en el ordenador y en el teléfono, puedes hablarle al del ordenador desde el teléfono: abrir programas, buscar archivos, mandar correos o usar una web por ti. Ves en el teléfono lo que va haciendo, das ahí los permisos y puedes pararlo.

1. En el ordenador, abre **Teléfono**, enciende **Recibir órdenes de mi teléfono** y pulsa **Unir un teléfono**.
2. En el teléfono, abre **Mi PC** y escanea el código.
3. En el inicio del teléfono, elige **Mi PC** y habla.

Asistentec tiene que estar abierto en el ordenador (vale con la ventana cerrada), y los dos en la misma red: da igual que uno vaya por cable y otro por wifi. Lo que hace allí depende de la IA que hayas conectado en el ordenador. Normalmente no hay que tocar el cortafuegos, porque el ordenador también llama al teléfono. Si aun así no se encuentran, permite la entrada 47624, TCP y UDP.

### Si el ordenador está apagado o suspendido

Al darle una orden, el teléfono lo enciende, espera a que esté listo y la hace. Hay que prepararlo una vez en el ordenador, en **Teléfono**, con **Encender este ordenador a distancia**.

- Necesita que el ordenador esté conectado al router **por cable** y que el teléfono esté en casa.
- Después de activarlo, abre Asistentec en el teléfono con el ordenador encendido y toca **Mi PC**. Así aprende a despertarlo.
- **Suspendido** suele funcionar tal cual. **Apagado del todo** hay que activar también «Wake on LAN» en la BIOS, que no todos los equipos tienen, y al arrancar pedirá tu contraseña salvo que tengas puesto el inicio de sesión automático.
- **Sesión bloqueada.** En Linux, **Abrir la sesión para mis órdenes** la abre cuando una orden necesita la pantalla, o cuando le dices «desbloquea el PC». Lo que abre para una orden lo vuelve a bloquear dos minutos después de terminar, si nadie usa el ratón. Viene apagado: con él, quien tenga tu teléfono desbloqueado puede abrir el ordenador. Windows no deja que ninguna app lo haga.
- **Descansar.** Hay tarjetas de red que no saben despertar al ordenador. Con **Descansar** (ordenadores con Linux), que está en **Mi PC** en el teléfono y en **Teléfono** o el icono de la bandeja en el ordenador, se bloquea la sesión y se apaga la pantalla, pero el teléfono lo encuentra siempre. Gasta algo más que suspendido.

## Permisos

Antes de enviar un correo, cambiar un archivo, abrir una página o usar el ratón, te pregunta. Si prefieres que no lo haga, enciende **Hacerlo todo sin pedirme permiso** en **Ajustes**. Vale también para las órdenes del teléfono.

Con esa opción encendida, un error de la IA o una página malintencionada pueden acabar en algo que no querías. Siempre puedes pararlo moviendo el ratón o con Ctrl + Alt + P, y las contraseñas las sigues escribiendo tú.

## Qué cambia en cada sistema

| | Linux | Windows | Android |
| --- | --- | --- | --- |
| Notas, tareas, correo, cámara, seguridad | Sí | Sí | Sí |
| Voz | Voces naturales, descargables en la app | Voces naturales, descargables en la app | Las voces y el oído del teléfono, o un oído propio descargable |
| Recordatorios con la app cerrada | No | No | Sí |
| Manejar el ratón, el teclado y las ventanas | Sí, en sesiones X11 | Sí | No |
| Órdenes desde el teléfono | Las recibe | Las recibe | Las da |
| Encender el ordenador desde el teléfono | Sí, por cable | Sí, por cable | Lo enciende |
| Abrir la sesión bloqueada para una orden | Sí, si lo activas | Windows no lo permite | |
| Entrar con ChatGPT u OpenCode Go, sin clave | Sí | Sí | Sí |
| Entrar con Grok o GitHub Copilot | Con su programa oficial | Con su programa oficial | A través de tu PC |
| Conversar sin internet | Sí | Sí | Solo órdenes básicas |

## Privacidad

No hay servidores propios ni recogida de datos. Las notas, el correo y las claves se guardan en tu dispositivo. Lo que dices solo sale de él hacia la IA que tú conectes.

Entre el teléfono y el ordenador todo va cifrado con una llave que solo tienen ellos dos, sin pasar por internet. Está apagado hasta que lo enciendes, solo entran los teléfonos que unes y puedes quitarlos cuando quieras.
