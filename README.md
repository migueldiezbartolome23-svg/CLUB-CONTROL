# ClubControl

Aplicación web del C.D. San Pedro para gestionar el club: resultados de todos los equipos, reserva de campo, vestuarios y usuarios con permisos. Los padres entran sin usuario y solo ven lo que cada entrenador deja visible.

## Qué incluye

- **Equipos:** últimos resultados del club y página de cada equipo (fútbol 7 hasta Alevín, fútbol 11 de Infantil a Aficionado).
- **Campo:** horario semanal de entrenamientos con Campo 1 y Campo 2. Los entrenadores dejan libre un día y otros lo piden. El coordinador acepta o rechaza. Quien consigue el hueco se lleva campo y vestuario juntos.
- **Vestuarios de partidos:** el coordinador calcula una propuesta para los próximos 14 días. Fútbol 11 va a L11 y V11, fútbol 7 a L7 y V7. Si están ocupados pasa a la otra pareja y, solo si no queda otra, se comparte.
- **Usuarios:** el administrador da de alta a entrenadores y coordinador con email y contraseña.
- **Padres:** acceso libre con el enlace de la app. Cada entrenador elige qué se ve de su equipo: resultados y calendario, minutos jugados, estadísticas.

## Roles

| Rol | Puede |
| --- | --- |
| Administrador | Todo, incluido crear equipos y usuarios |
| Coordinador de fútbol 11 | Aceptar peticiones de campo, repartir vestuarios, editar cualquier equipo |
| Entrenador | Meter partidos y resultados de sus equipos, elegir qué ven los padres, dejar libre y pedir campo |
| Padres (sin usuario) | Ver lo que el entrenador haya activado |

## Archivos

- `index.html`: la aplicación completa.
- `version.txt`: número de versión. La app lo consulta y se recarga sola cuando cambia.
- `reglas_firebase.json`: reglas de seguridad de Realtime Database.
- `escudo.png`: escudo del club para la cabecera (lo añades tú).

## Puesta en marcha

1. En [Firebase](https://console.firebase.google.com) crea un proyecto nuevo, por ejemplo "ClubControl".
2. **Realtime Database:** crear base de datos en `europe-west1`, modo bloqueado.
3. **Authentication:** activa el acceso con email y contraseña.
4. **Configuración del proyecto:** añade una app web y copia su configuración. Pégala en `index.html`, en el bloque `FIREBASE_CONFIG`, sustituyendo los `PEGA_AQUI`.
5. **Reglas de Realtime Database:** pega el contenido de `reglas_firebase.json` y publica.
6. **Primer administrador:** en Authentication crea un usuario con el email `migueldiezbartolome23@gmail.com`. Ese correo es administrador de forma automática al entrar por primera vez; no hace falta crear nada más en la base de datos.
7. Sube los archivos a un repositorio de GitHub y activa GitHub Pages.
8. Entra en la app, pestaña Acceso, inicia sesión y pulsa "Crear los equipos del club".
9. En Usuarios da de alta a los entrenadores (con sus equipos) y al coordinador.

## Uso diario

- **Pasar el enlace a los padres:** en Equipos, botón "Copiar enlace".
- **Dejar un entreno libre:** Campo, Mis entrenamientos, elige el día y pulsa "Dejar libre".
- **Pedir un hueco:** Campo, Huecos libres, elige tu equipo y pulsa "Pedir".
- **Vestuarios de partidos:** el coordinador entra en Vestuarios, calcula, ajusta si hace falta y guarda.
- **Cambiar qué ven los padres:** página del equipo, apartado "Qué ven los padres".

## Actualizar la aplicación

1. Cambia `index.html`.
2. Cambia el texto de `version.txt` y la constante `APP_VERSION` de `index.html` para que coincidan.
3. Sube los dos archivos. Las personas que abran la app recibirán la versión nueva solas.

## Notas

- El horario semanal de entrenamientos está dentro de `index.html` (`CLUB_BASE_TXT`). Si cambia la temporada, hay que editarlo ahí.
- La duración de partido que se usa para ocupar vestuarios depende de la categoría (de 50 a 90 minutos), más 45 minutos antes y 35 después.
- Quitar el acceso a una persona desde Usuarios le retira todos los permisos, pero su cuenta de email sigue existiendo en Firebase Authentication.
