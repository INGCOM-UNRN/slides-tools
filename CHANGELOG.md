# Changelog

Todos los cambios notables de este proyecto se documentan en este archivo.
Formato basado en [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/);
versiones según [SemVer](https://semver.org/lang/es/).

## [2027-A.0] - 2026-12-02

### Agregado

- **daemon**: indicar el origen de cada comando reenviado a la extensión (`54257ff`)
- **cli**: atajos de teclado globales, bandeja y registro rotativo (Ola 24) (`566fb7c`)
- **conexion**: reconexión con espera exponencial en la extensión y en el cliente (QoL #608) (`0b979da`)

### Cambiado

- **cli**: tomar el contrato de línea de comandos y los textos en español de yutani (N-ECO-14) (`2bb0dd9`)

### Corregido

- **extension**: ejecutar los comandos en modo presentación y mostrar el estado en la vista del orador (`9dd88a2`)
- **daemon**: explicar en el log los rechazos de emparejamiento y no bloquear por tokens vencidos (`73c894a`)
- **mock-slides**: confirmar comandos como extensión y actualizar notas en todo salto (`f3320de`)
- **mensajes**: unificar términos con el apunte en los textos docentes (Ola 43) (`9648cf1`)
- **extension**: CSP explícito para que Firefox no convierta ws:// en wss:// (1.3.1) (`390b8ea`)
- **seguridad**: la extensión se empareja, el PIN no va en el saludo y nada de páginas web (N-SLIDE-02…04) (`97510d1`)

### Documentación

- agregar especificación del cliente Android (`cdeea00`)
- **readme**: actualizar información de contacto (`9527b09`)
- seguridad del emparejamiento, atajos, bandeja y registro; los comandos locales sin --pin (Ola 24) (`5baa3c1`)
- **readme**: limitaciones, códigos de salida y salida JSON (N-ECO-09) (`ce0def8`)
- **manual**: instalar desde git y no desde la ruta local del docente (N-ECO-21) (`736a35e`)
- **readme**: referencia generada de requisitos por sistema y comandos (N-ECO-09) (`b173888`)

### Mantenimiento

- **workflows**: actualizar actions a versiones con Node.js 24 (`ce6b501`)
- **deps**: actualizar pin de yutani a 6e42d7ab (`b89faf0`)
- **deps**: apuntar repositorios y dependencias a la organización INGCOM-UNRN (`b48aed7`)
- **atajos**: revisar --notificar por los parámetros, no por el texto de --help (`6ea5649`)
- **extension**: versión 1.3.0, alineada con el paquete (`aabe514`)
- **deps**: subir cast-tools-common a ae23dd3 (seguridad, atajos, bandeja y registro de la Ola 24) (`1dc4c66`)
- **mypy**: tipos del paquete sin errores y exigidos en el CI (`2c81d5a`)
- **ruff**: reglas B (bugbear, sin B008) corregidas y exigidas en el CI (`624cb49`)
- **deps**: sube yutani a cf49348 (problemas de YAML en español) y alinea fijaciones (`0e5feba`)
- **deps**: subir yutani a 31f79c9 (taxonomía común de hallazgos) (`ae31cbf`)
- **pyproject**: apuntar las URLs al repositorio real (N-ECO-11) (`b020008`)
- **deps**: subir yutani a 4b99a42 (N-ECO-14) (`18737c6`)

## [1.3.2] - 2026-11-20

### Corregido

- Los comandos no llegaban a la presentación: al presentar desde el editor, Slides dibuja la presentación en un iframe y la extensión despachaba las teclas en el documento principal. Ahora las envía al iframe visible de la presentación (o al documento en `/present`).
- El script de la vista del orador también corría en la pestaña principal, informaba «diapositiva 1/1» cada segundo y contestaba los comandos del cronómetro antes que la vista del orador.
- Los comandos iban a la pestaña activa de cada ventana: con dos presentaciones abiertas avanzaban las dos. Ahora van a la que está presentando, y los del cronómetro a la vista del orador.
- Ante un PIN rechazado la extensión reintentaba sola con el mismo PIN y en unos 15 s bloqueaba su propia IP; además podía quedar con dos conexiones abiertas al guardar el PIN.
- Un token de reconexión vencido contaba como intento fallido y bloqueaba al dispositivo cuando se tecleaba el PIN correcto.
- `mock-slides` confirmaba los comandos como daemon y cada uno esperaba los 2,5 s del tiempo límite; tampoco actualizaba las notas al saltar a una diapositiva.

### Agregado

- Barra de la vista del orador con el estado de la conexión (emparejado, PIN rechazado, bloqueado o reintento) y el último comando: cuál, de qué dispositivo, hace cuánto y cómo terminó.
- El daemon indica en `origin` quién envió cada comando reenviado a la extensión.
- El log del daemon explica cada rechazo de emparejamiento y cuánto falta para que termine un bloqueo; el error incluye `retryAfter`.

## [1.3.1] - 2026-10-28

### Corregido

- La extensión no se conectaba al daemon en Firefox: sin `content_security_policy`, Firefox aplica a las extensiones Manifest V3 un CSP con `upgrade-insecure-requests` que convierte `ws://127.0.0.1:8766` en `wss://`, y el daemon no habla TLS (sólo registraba «connection closed»). El manifest declara el CSP sin esa directiva. Reproducido y verificado con Firefox 158.


### Seguridad

- Cualquier conexión que dijera `source: extension` quedaba emparejada sin PIN y podía manejar la presentación desde la red: la extensión se empareja con el PIN como cualquier cliente (o es local).
- El saludo llevaba el PIN a cualquiera que se conectara: ahora sólo a conexiones emparejadas o locales.
- Cualquier página web abierta en el navegador podía conectarse al daemon en 127.0.0.1: ahora responde 403.
- PIN comparado en tiempo constante.

### Agregado

- Token de reconexión en `PAIRING_SUCCESS` (8 h, en memoria) que reemplaza al PIN en `PAIR_REQUEST`.
- `slide-tools atajos`: atajos de teclado globales (GNOME) para avanzar, retroceder, pantalla en negro y temporizador; `--notificar` en esos comandos.
- `slide-tools bandeja`: indicador de estado en la bandeja del sistema o notificaciones.
- Registro rotativo en `~/.local/state/p1/cast.log`.
- Variable `SLIDE_TOOLS_PIN` para un daemon de otro equipo.

### Cambiado

- Una conexión desde el mismo equipo sin origen web no necesita PIN (antes la CLI local lo pedía con `--pin`).

## [1.3.0] - 2026-09-28

Primera versión con registro de cambios; lo anterior está en el historial de git.

### Agregado

- **cli**: cumplir el contrato de línea de comandos de LINEAMIENTOS §3.2 (N-ECO-04) (`68a595e`)

### Corregido

- **seguridad**: PIN de emparejamiento de 6 dígitos con secrets (N-MEET-02) (`595b420`)

### Documentación

- agregar el texto de la licencia GPL-3.0-or-later que declara pyproject (N-ECO-06) (`c0c986b`)
- incorporar manual de uso integral y referencia tecnica (slide-tools) (`333b53e`)

### Mantenimiento

- **calidad**: verificar errores de Python y dependencias vulnerables (N-ECO-08, N-ECO-13) (`5544e09`)
- **deps**: declarar cast-tools-common como dependencia en lugar de cargarla por sys.path (N-SLIDE-01) (`5ad11ba`)
