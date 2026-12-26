<p align="center"><img src="imagenes/logo.png" width="140" alt="Logo de RadarWOW: un radar verde con las letras WoW"></p>

<h1 align="center">RadarWOW</h1>

<p align="center">Radar, lista de enemigos y marcadores 3D para World of Warcraft 3.3.5a en Windows.</p>

<p align="center"><a href="https://github.com/LoD-Heba/RadarWOW/releases/latest"><img src="imagenes/descargar.png" width="290" alt="Descargar RadarWOW para Windows"></a></p>

<p align="center">
  <a href="#primeros-pasos">Primeros pasos</a> ·
  <a href="#controles">Controles</a> ·
  <a href="#prueba-y-licencia">Prueba y licencia</a> ·
  <a href="#problemas-comunes">Problemas comunes</a> ·
  <a href="https://discord.gg/2H3nn9FWb9">Discord</a>
</p>

![RadarWOW en uso: lista de enemigos a la izquierda, marcadores 3D sobre seis enemigos y radar con el mapa a la derecha](imagenes/portada.jpg)

<p align="center"><sub>Escena de ejemplo con nombres inventados. El radar, la lista y los marcadores son los que dibuja el programa.</sub></p>

## Qué hace

- **Radar** con el mapa de la zona, los jugadores de los dos bandos, minerales, hierbas y los NPC que busques.
- **Marcadores 3D** sobre el propio juego con el nivel, el nombre, la distancia, la vida y la clase de cada enemigo.
- **Lista de enemigos** que pone primero a quien tienes más cerca del punto de mira.
- **Avisos** con sonido cuando aparece un enemigo o alguien te toma de objetivo.
- **Healers, pícaros y Venganza:** reconoce a los healers, recuerda dónde viste a los pícaros y marca a quien ya te mató.

## Descarga

Baja el zip desde la [última versión](https://github.com/LoD-Heba/RadarWOW/releases/latest):

| Archivo | Para qué sirve |
|---|---|
| `RadarWOW_X.X.X_Carpeta.zip` | **Es el recomendado.** Lleva una sola carpeta con todo dentro. |
| `RadarWOW_X.X.X_Compacta_Carpeta.zip` | Lo mismo, con el programa en un único `.exe`. Pesa más. |
| Los dos zips sin «Carpeta» en el nombre | Los usa el radar para actualizarse solo. No hace falta bajarlos. |
| «Source code» | Lo añade GitHub automáticamente y no contiene el programa. |

Necesitas **Windows 10 u 11** y el cliente de **WoW 3.3.5a, build 12340, de 32 bits**. No hay que instalar nada más: .NET ya va incluido.

## Primeros pasos

1. Extrae el zip y deja la carpeta donde quieras.
2. Abre WoW en ventana o en ventana maximizada y entra con tu personaje.
3. Abre `RadarWOW.exe`, elige tu personaje y pulsa **Conectar**. También vale un doble clic.
4. Coloca el radar con `Alt` + arrastrar y abre los ajustes con el engranaje.

Si tu WoW no aparece, pulsa **Buscar ejecutable**, elige el `.exe` del juego y después **Actualizar**. Si juegas con varias cuentas, abre un radar para cada una.

Para mover o quitar el programa basta con mover o borrar su carpeta. Tus ajustes se guardan aparte, en `%LocalAppData%\RadarWOW`.

## Radar

![Tres formas del radar: cuadrado con los atajos desplegados, redondo con minerales, hierbas y un NPC, y compacto con solo los atajos](imagenes/radar.png)

- El mapa sale de los archivos de tu propio juego y siempre tiene el norte arriba.
- Puedes elegir la forma, el tamaño, el zoom y qué jugadores se ven.
- Los minerales y las hierbas se muestran todos o solo los que busques por nombre.
- Los NPC se buscan por nombre, por una parte del nombre o por ID.
- El ojo esconde el mapa y deja solo los atajos. Los marcadores 3D y los avisos siguen funcionando.

## Marcadores 3D

![Partes del marcador: punto amarillo de ausente, nivel y nombre, distancia, vida e icono de clase. Debajo, las variantes de healer, objetivo, fuera de la pantalla, Venganza, aliado y los tres estilos](imagenes/marcador.png)

- Cada jugador lleva el color de su clase, y puedes elegir qué clases muestran su icono.
- La barra de vida solo aparece cuando no la tiene completa: verde, naranja desde la mitad y roja desde un cuarto.
- Si un enemigo queda fuera de la pantalla, una flecha en el borde indica hacia dónde está.
- La cruz blanca del centro es tu punto de mira. Se activa o se quita en **Ajustes > Rastreo > Capa 3D**, igual que la barra de vida.

## Lista de enemigos

![Lista con cinco enemigos: primero los dos más cercanos al punto de mira y después los más próximos al personaje](imagenes/lista.png)

La lista cambia mientras giras la cámara, así que basta con mirar hacia un enemigo para ver sus datos. Si prefieres el orden anterior, que empieza por los healers y por quien te apunta, desmarca **Ordenar por mi punto de mira** en **Ajustes > Interfaz**.

## Más funciones

- **Healers:** los reconoce por su maná y sus hechizos. Si no está claro, no los marca.
- **Pícaros:** recuerda su última posición, marca los porrazos y predice por dónde escapan tras Esfumarse.
- **Venganza:** al morir te pregunta quién fue. Si lo añades, llevará una calavera cada vez que vuelva a aparecer.
- **Sonidos:** puedes usar tus propios `.wav` y limitar cada cuánto se repiten.
- **Recorridos:** dibuja sobre el juego una estela de los enemigos resaltados, de 1 a 10 segundos.
- **Rendimiento:** modos Automático, Ahorro, Calidad y Calidad excelente.

## Controles

| Acción | Cómo se hace |
|---|---|
| Mover el radar o la lista | `Alt` + arrastrar. La tecla se cambia en Ajustes > Interfaz. |
| Acercar o alejar el mapa | Rueda del ratón sobre el radar |
| Ver los atajos | Pasa el puntero por la pestaña de los tres puntos |
| Esconder o mostrar el mapa | Ojo |
| Abrir los ajustes | Engranaje |
| Cerrar | X |

Los clics normales atraviesan el radar y la lista, así que no estorban para jugar.

## Ajustes

![Ventana de ajustes: la sección Capa 3D con los iconos de cada clase y la sección Interfaz con la forma, el tamaño y el rendimiento](imagenes/ajustes.png)

Los cambios se guardan solos.

## Actualizaciones

Al abrirse, el radar comprueba si hay una versión nueva y te la ofrece. Si pulsas **Actualizar ahora**, la descarga, comprueba su firma y la instala. Tu licencia y tus ajustes se conservan.

## Prueba y licencia

La prueba dura **1 hora de uso** conectado con un personaje. El tiempo se acumula aunque cierres el programa. Cuando se acaba:

1. Pulsa **Generar solicitud** en la ventana que aparece, o abre `ObtenerCodigoEquipo.exe`, y guarda el archivo `.rwreq`.
2. Envíaselo a quien te vende la licencia. Si no sabes a quién, pregunta en [Discord](https://discord.gg/2H3nn9FWb9).
3. Copia el archivo `radar.lic` que recibas junto a `RadarWOW.exe` y vuelve a abrirlo.

La licencia se comprueba sin conexión y sigue valiendo en las versiones siguientes.

## Problemas comunes

| Qué pasa | Qué hacer |
|---|---|
| Sale «Windows protegió su PC» | Aparece porque el programa no lleva certificado de editor. Si lo bajaste de esta página, pulsa **Más información** y después **Ejecutar de todas formas**. |
| No se abre en Windows 7 u 8 | No es compatible. Necesita Windows 10 u 11. |
| «Cliente incompatible» | Tu WoW es de otra versión o de 64 bits. El radar solo funciona con el 3.3.5a, build 12340, de 32 bits: en la pantalla de inicio del juego suele poner «3.3.5 (12340)» abajo a la izquierda. |
| «WoW se abrió como administrador» | Cierra RadarWOW y ábrelo con clic derecho > **Ejecutar como administrador**. |
| No aparece WoW | Entra con un personaje y pulsa **Actualizar**. Comprueba que el cliente es el 3.3.5a, build 12340. Si el `.exe` tiene otro nombre, usa **Buscar ejecutable**. |
| Falta una DLL o falla la integridad | Extrae otra vez el zip completo. No mezcles archivos de versiones distintas ni borres `radar.integrity`. |
| No se ven los marcadores 3D | Pon WoW en ventana o en ventana maximizada. Después revisa los filtros en **Ajustes > Rastreo > Capa 3D**. |
| Va lento | Elige el modo **Ahorro** o **Automático** y activa menos resaltados y recorridos. |

¿Sigue sin funcionar? Escribe en [Discord](https://discord.gg/2H3nn9FWb9), cuenta los pasos para repetir el fallo y adjunta el archivo `RadarWOW-error.log`.

## Aviso

RadarWOW solo lee la memoria del cliente de WoW: no la modifica ni cambia los archivos del juego. Aun así, muchos servidores prohíben este tipo de programas y pueden sancionar la cuenta. Revisa las normas del tuyo y úsalo bajo tu responsabilidad.

Es un proyecto independiente, sin relación con Blizzard Entertainment. World of Warcraft es una marca registrada de Blizzard Entertainment, Inc.
