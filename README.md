# Asistentec

Asistente de voz con personaje en 3D para Linux, Windows y Android. Toma notas, apunta tareas y recordatorios, redacta actas, lee y envía correo, trabaja con archivos y mira por la cámara. En el ordenador también puede manejar el ratón y el teclado para hacer tareas por ti, siempre con tu permiso, y recibir órdenes desde tu teléfono.

Puedes ponerle el nombre que quieras y elegir entre cinco personajes: robot, dinosaurio, zorro, panda y pingüina.

## Descargar

Los archivos están en la [última versión publicada](https://github.com/caprietoj/asistentec/releases/latest).

| Sistema | Archivo | Cómo se instala |
| --- | --- | --- |
| Android 8 o posterior | `Asistentec-1.3.1-android.apk` | Ábrelo en el teléfono. Android pedirá permiso para instalar apps desde ese sitio |
| Windows 10 y 11 | `Asistentec-1.3.1-windows-instalador.exe` | Ábrelo y sigue los pasos |
| Linux Mint, Ubuntu, Debian | `Asistentec-1.3.1-linux-amd64.deb` | Doble clic e Instalar |
| Otras distribuciones de Linux | `Asistentec-1.3.1-linux-x86_64.AppImage` | Permite ejecutarlo en sus propiedades y ábrelo. En Ubuntu usa mejor el `.deb` |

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

El ordenador tiene que estar encendido, con Asistentec abierto (vale con la ventana cerrada), y los dos en la misma red: da igual que uno vaya por cable y otro por wifi. Lo que hace allí depende de la IA que hayas conectado en el ordenador. Normalmente no hay que tocar el cortafuegos, porque el ordenador también llama al teléfono. Si aun así no se encuentran, permite la entrada 47624, TCP y UDP.

## Qué cambia en cada sistema

| | Linux | Windows | Android |
| --- | --- | --- | --- |
| Notas, tareas, correo, cámara, seguridad | Sí | Sí | Sí |
| Voz | Voces naturales, descargables en la app | Voces naturales, descargables en la app | Las voces y el oído del teléfono, o un oído propio descargable |
| Recordatorios con la app cerrada | No | No | Sí |
| Manejar el ratón, el teclado y las ventanas | Sí, en sesiones X11 | Sí | No |
| Órdenes desde el teléfono | Las recibe | Las recibe | Las da |
| Entrar con ChatGPT u OpenCode Go, sin clave | Sí | Sí | Sí |
| Entrar con Grok o GitHub Copilot | Con su programa oficial | Con su programa oficial | A través de tu PC |
| Conversar sin internet | Sí | Sí | Solo órdenes básicas |

## Privacidad

No hay servidores propios ni recogida de datos. Las notas, el correo y las claves se guardan en tu dispositivo. Lo que dices solo sale de él hacia la IA que tú conectes.

Entre el teléfono y el ordenador todo va cifrado con una llave que solo tienen ellos dos, sin pasar por internet. Está apagado hasta que lo enciendes, solo entran los teléfonos que unes y puedes quitarlos cuando quieras.
