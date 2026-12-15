# Cambios

## 2.2.0

- Icono en la Microsoft Store: el dibujo del icono ocupaba solo el 54 % del lienzo de la baldosa (Square150x150Logo) y se veia mas pequeño que el de otras apps; ahora ocupa cerca del 92 %. Solo afecta a la ficha de la tienda y a la baldosa de Inicio; el icono de la barra de tareas, de la lista de aplicaciones y de los archivos no cambia.
- Pantalla completa, volumen: el icono del parlante solo muestra u oculta su panel flotante (un clic lo oculta y otro, sin mover el mouse, lo vuelve a mostrar); ya no silencia. El silencio se activa con un boton amarillo "Mute" a la derecha del porcentaje (con el sonido silenciado dice "Quitar mute").
- Pantalla completa, velocidad: el icono muestra u oculta su panel. El boton amarillo "1.00x" solo sirve para volver a la velocidad normal; la velocidad actual se muestra como texto a su derecha. Estos cambios solo afectan a la pantalla completa.
- Se quito el clic sobre el video para pausar (evita pausas al ampliar el video): se sigue pausando con la barra espaciadora y con el boton de reproducir. El doble clic sigue entrando y saliendo de pantalla completa.
- Al salir de pantalla completa ya no se ve por un instante un cuadro blanco (la lista) antes de que la ventana recupere su aspecto.

## 2.1

- Ventana principal mas compacta: el tiempo y el estado, el volumen y la ganancia van en una sola fila. Si el tema tiene portada, se mantienen las dos filas junto a ella.
- El ecualizador ya no ocupa sitio todo el tiempo: aparece al pulsar el nuevo boton EQ (junto al de captura de fotograma) y se oculta con otro clic. Su ajuste sigue aplicandose aunque este oculto.
- El limitador suave se quito de la ventana principal y ahora se activa o desactiva en Configuracion > Limitador suave (Desactivado / Activado). La eleccion se recuerda.
- Pantalla completa: el volumen ahora abre un panel flotante encima del parlante (igual que el de velocidad), con el porcentaje, en lugar de desplazar la barra de tiempo. La duracion total ya no se oculta al tocar el volumen.
- Botones con bordes neon mas vivos y diseño de iconos renovado (camara, carpeta, engranaje, nube, informacion y boton EQ), boton de reproducir circular con aro cian -> azul -> magenta, separadores finos en la franja y margenes laterales de 10 px. Los colores de fondo de la aplicacion se mantienen como en la 2.0.
- Forma de onda rediseñada: cuerpo con degradado cian -> azul -> violeta -> rosa a lo largo de la pista, lo ya reproducido atenuado y cabezal blanco con halo. El borde (envolvente de picos) cambia segun el nivel que llega a la salida: verde normal (por debajo de -6 dBFS), naranja elevado (hasta -1 dBFS) y rojo critico o saturado.
- Portada mas grande (108 px) con borde neon degradado. El volumen se muestra solo con el icono del parlante (boton circular) y su deslizador, con relleno degradado cian -> violeta -> magenta y perilla algo mayor, mide como maximo 170 px aunque la ventana crezca.
- El icono de sol / luna (modo claro / oscuro de las listas) se redibujo con degradado y una estrella, y es algo mas grande. La barra flotante de ganancia se abre centrada justo debajo del valor en dB.
- Ganancia a la izquierda y volumen a la derecha en la fila de controles. El boton de velocidad es un 30 % mas pequeño (su panel mide lo mismo).
- Al pasar el mouse sobre la portada aparece, a su derecha, un cuadro con artista, titulo y album; el clic sigue ampliando la portada.
- Al ocultar el ecualizador con el boton EQ, la ventana recupera la altura que tenia antes de abrirlo.
- Clic derecho sobre el video: menu con "Mostrar / Ocultar lista de reproduccion" (la lista flotante sobre el video) e "Informacion de la pista" (de la pista que suena). En pantalla completa no aparece.
- La lista flotante sobre el video lleva una "x" en el extremo derecho de su barra para cerrarla; en modo audio no aparece.
- Video mas fluido, sobre todo en Full HD, ventana maximizada o pantalla completa: temporizador de 1 ms, el cuadro se escala antes de esperar su turno, se pinta sin bitmap intermedio y cada cuadro solo repinta la zona del video. Al volver de minimizado se repintan todos los controles.
- Los avisos de MiauGain y de captura, cuando no hay portada, se muestran junto a "Pico" (o tras el tiempo si el medidor de pico esta activo).

## 2.0.1

- ReplayGain ahora viene desactivado por defecto en las instalaciones nuevas (antes venia en modo Pista). Quien ya eligio una opcion en el menu del engranaje conserva la suya; quien nunca la toco pasa a Desactivado. Se puede activar en Configuracion > ReplayGain > Pista o Album.

## 2.0

- Primera version para Microsoft Store. Reune todas las mejoras de la serie 1.7 (ver abajo) mas los cambios de esta version.
- Clic sobre el video: pausa y, con otro clic, reanuda la reproduccion (en la ventana y en pantalla completa). El doble clic sigue entrando o saliendo de pantalla completa sin dejar el video en pausa.
- Velocidad de reproduccion en pantalla completa: nuevo icono de velocimetro en los controles flotantes, entre el volumen y la captura de fotograma. Al pasar el mouse se abre un deslizador (0.33x a 3x, con iman en 1x) y un clic en el icono vuelve a 1x. El icono se ve dorado cuando la velocidad no es 1x. Usa la misma velocidad que el panel normal.

- La opcion del menu del engranaje "Asociar tipos de archivo" ahora se llama "Hacer de MiauPlayer mi reproductor predeterminado" (en ingles "Make MiauPlayer my default player", en portugues "Tornar o MiauPlayer meu player padrao").
- MiauGain ya no hace esperar a que se analice toda la lista: la pista que suena se mide primero y su ganancia se aplica en cuanto esta lista; despues se siguen midiendo las demas y cada una usa su valor apenas se mide. Si saltas a una pista aun sin medir, pasa al frente de la cola. Esto incluye al activar MiauGain desde una lista guardada que esta cargada (antes sus mediciones no se usaban hasta terminar todo el lote).


## 1.7.58

- MiauSilence ahora es un submenú con dos niveles: "Sensible" (silencio por debajo de -26 dBFS, salta voces muy bajitas al final o inicio) y "Normal" (por debajo de -32 dBFS), además de "Desactivado". Sigue actuando solo al inicio y al final, desde 3 s.

## 1.7.57

- MiauSilence actua desde 3 segundos de silencio (antes 10 s) y elimina todo el silencio continuo (por debajo de -32 dBFS) que haya desde el inicio hacia adelante y desde el final hacia atras, sin limite de duracion. Ya no deja 2 segundos de margen: entra con un fundido de 0,3 s y sale con un fundido de 0,4 s. Los silencios de menos de 3 s no se tocan, ni los del medio de la cancion.

## 1.7.56

- MiauSilence ahora considera silencio todo lo que está por debajo de -32 dBFS (antes -60 dBFS) y su opción del menú dice "saltar silencios a inicio y fin". Solo actúa al inicio y al final de la pista, nunca en partes intermedias de la canción.

## 1.7.55

- MiauGain ahora ofrece dos objetivos: -14 LUFS (suave y limpio) y -12 LUFS (equilibrado). Se elimina el objetivo -8 LUFS. Las listas guardadas con -11, -10 u -8 pasan a usar -12 al abrirse.

## 1.7.54

- Se revierte el cambio de la 1.7.53 (búfer único al minimizar/restaurar): en algunos equipos dejaba la ventana transparente al restaurarla. Vuelve a comportarse como la 1.7.52.

## 1.7.53

- Al restaurar la ventana después de minimizarla ya no deberían verse por un instante los cuadros blancos de los controles: la ventana se pinta en un solo búfer durante la minimización y la restauración.

## 1.7.52

- El aviso al cambiar de lista también funciona cuando la lista cargada es una lista guardada a la que se le agregaron, quitaron o reordenaron pistas sin guardar los cambios: pregunta antes de volver a cargar la lista guardada y perder esos cambios. Si cancelas, la selección vuelve a la lista que tenías.

## 1.7.51

- Si estás escuchando una lista temporal sin guardar (más de una pista) y haces clic en una lista guardada (o la abres con Enter o desde su menú), ahora aparece un aviso para continuar o cancelar, y así no se pierde la lista armada por accidente.

## 1.7.50

- El modo oscuro de las listas es ahora el predeterminado para quien instala MiauPlayer por primera vez (se puede cambiar a claro con el botón de la luna/sol).
- Nueva opción "Restablecer controles" en el menú de opciones (encima de "Acerca de"): deja la velocidad en 1.00x, la ganancia y el ecualizador en 0 dB y desactiva MiauGain (en memoria) y MiauSilence de un solo golpe. No toca los ajustes de MiauGain guardados en una lista guardada.

## 1.7.49

- Modo oscuro de las listas: corregido el fondo blanco que aparecía cuando la lista de reproducción o las listas guardadas estaban vacías.
- Nuevos colores del modo oscuro: barra del título en degradado azul petróleo → morado oscuro, listas casi negras, pista actual en vino y contorno degradado fino.
- El botón de modo oscuro (luna/sol) tiene ahora un borde fino para que se note que es un botón.

## 1.7.48

- Se quita el modo de ocultar la lista. En su lugar, el botón junto a "Playlist" activa el modo oscuro de las listas: la barra del título, la lista de reproducción y las listas guardadas se vuelven oscuras, con el contorno degradado. Vuelve a pulsarlo para regresar al modo claro. La elección se recuerda.

## 1.7.47

- Con la lista oculta, al agrandar o maximizar la ventana el recuadro de la forma de onda crece, pero la onda mantiene su altura normal y queda centrada.

## 1.7.46

- Con la lista de reproducción oculta y sin video, al maximizar o agrandar la ventana la forma de onda crece con ella y se llena toda la pantalla (ya no queda espacio vacío ni se estira solo hacia los lados). Se quita el alto fijo de la 1.7.45.

## 1.7.45

- Con la lista de reproducción oculta y sin video, la ventana ya no se puede estirar hacia abajo: se acabó el espacio vacío bajo la barra de Playlist. Si estaba más alta (por ejemplo al terminar un video), se ajusta sola.

## 1.7.44

- La ventana "Información de la pista" ahora incluye la fila "Sonoridad (LUFS)" con el botón "Medir" (y "Volver a medir"): mide en segundo plano, sin afectar la reproducción, y muestra la sonoridad y el pico real de la pista. Si la lista usa MiauGain, también muestra la ganancia que se aplica y guarda la medición.

## 1.7.43

- La portada ampliada ahora tambien se cierra al hacer clic fuera de la imagen (ademas de la X, Esc, clic derecho o un segundo clic en la miniatura).

## 1.7.42
- Barra de la lista de reproduccion: ahora hay una separacion de 10 px entre el ecualizador y la barra, igual con la lista abierta u oculta (la altura minima de la ventana sube lo mismo).
- Con la lista oculta, el borde degradado (violeta, azul y cian) rodea todo el contorno de la barra.
- Corregido: con la lista abierta, la cabecera estaba un pixel desalineada con el borde izquierdo del panel de listas.

## 1.7.41
- MiauGain: con MiauGain activo, las pistas que se agregan a la lista mientras suena otra se analizan de inmediato en segundo plano (con la prioridad mas baja, sin tocar el audio), de modo que ya tienen su ganancia lista cuando les toca sonar.

## 1.7.40
- MiauGain: los objetivos pasan a ser -14 LUFS (suave y limpio), -11 LUFS (equilibrado) y -8 LUFS (fuerte). En el panel de la lista de reproduccion, MiauGain se activa desde el menu de los 3 puntitos (en memoria); en las listas guardadas sigue en el clic derecho. Si se mueve la perilla de ganancia a mano, el boton dice "Ganancia" hasta que cambie la pista.
- Nuevo: **MiauSilence** (menu de los 3 puntitos, activar o desactivar). Si una pista empieza con 10 s o mas de silencio, solo se oyen 2 s y se salta el resto; si termina con 10 s o mas de silencio, tras 2 s pasa a la siguiente pista. Es un ajuste general: lo respetan tambien las listas guardadas.
- Nuevo: al hacer clic en la portada se muestra en una ventana flotante (maximo 350 x 350 px, sin ampliar las mas pequenas y manteniendo su proporcion), con boton para cerrarla.
- El icono de lista del final de la barra de playlist ahora se mantiene tambien con la lista abierta.

## 1.7.39
- MiauGain ahora funciona de dos maneras. Desde la **lista de reproduccion** (panel izquierdo) normaliza solo en memoria, sin guardar la lista ni escribir ningun fichero; las pistas que se agregan despues se analizan solas. Desde una **lista guardada** (panel derecho, clic derecho) las mediciones se guardan al final del fichero de esa lista (no hace falta cargarla) y se usan cada vez que se cargue.
- Barra de la lista de reproduccion oculta: ahora es oscura, con una linea inferior degradada (violeta, azul y cian); al mostrar la lista recupera sus colores de siempre. El autor y titulo que se desplazan ahora recorren casi toda la barra, desde la flecha hasta justo antes de un nuevo icono de lista al final de la barra, que tambien muestra las listas.

## 1.7.38
- Nuevo: **MiauGain**, normalizacion de volumen por lista. Clic derecho sobre la lista de reproduccion > "MiauGain: normalizar volumen de la lista" y se elige el objetivo: -14 LUFS (suave y limpio), -12 LUFS (equilibrado) o -10 LUFS (fuerte). El programa analiza solo, en segundo plano, la sonoridad y el pico de cada pista (sin modificar ningun archivo) y al reproducir mueve la perilla de ganancia automaticamente, de modo que se ve cuantos dB se suman o se restan. Las pistas nuevas que se agregan a la lista se analizan al guardarla.
- Las mediciones se guardan al final del fichero .txt de la lista, en lineas comentadas que empiezan con `#MIAUGAIN|` (las versiones anteriores y otros programas las ignoran). "Quitar MiauGain de esta lista" lo desactiva.
- En una lista con MiauGain se ignora ReplayGain. El boton de ganancia muestra "MiauGain" mientras esta activo.
- La ganancia ahora va de **-10 a +10 dB** (antes 0 a +10); el 0 queda en el centro de la barra flotante. Al subir, MiauGain nunca deja que el pico pase de 0 dBFS.
- Corregido: la rueda del mouse ya no cambia el volumen sobre la barra de listas ni otras zonas, y en todas las perillas girar hacia arriba las mueve a la derecha (1.7.36 y 1.7.37).

## 1.7.37
- Corregido: al girar la rueda del mouse hacia arriba, las perillas del ecualizador (y la de velocidad) se movian hacia la izquierda. Ahora todas las perillas se comportan igual que la de volumen: rueda hacia arriba = hacia la derecha (sube), hacia abajo = hacia la izquierda (baja).

## 1.7.36
- Corrección: la rueda del mouse ya no cambia el volumen al pasar sobre la barra de "Lista de reproducción", las listas ni otras zonas de la ventana. Ahora solo cambia el volumen sobre la perilla de volumen, sobre el video y en pantalla completa.
- Se mantiene el botón de información (Acerca de) tal como estaba; no se añade botón de restablecer.

## 1.7.34
- Corregido: al usar la rueda del mouse sobre las barras, las perillas circulares dejaban restos dibujados (un circulo tras otro) sobre la barra. Ahora cualquier cambio de valor repinta el control completo.

## 1.7.33
- La barra flotante de ganancia ya no se cierra mientras se mantiene pulsado el mouse al arrastrar la perilla, aunque el puntero salga del area de la barra.
- Con portada, el tiempo de la pista y el estado (Reproduciendo / Pausa) se alinean a la derecha y la portada se muestra mas grande (70 x 70 px), ocupando la fila del tiempo y la del volumen. Sin portada el texto sigue alineado a la izquierda.

## 1.7.32
- Todas las barras (ecualizador, ganancia y velocidad, ademas del volumen) usan ahora la perilla circular con aro degradado: cian-azul en el volumen, violeta-magenta en el ecualizador, coral-rosa en la ganancia y dorado-naranja en la velocidad.
- Todas tienen la misma sensibilidad que el volumen: un clic en cualquier punto del control coloca la perilla ahi mismo y permite arrastrarla. En el ecualizador se mantiene la etiqueta flotante con el valor mientras se arrastra.
- Las marcas bajo las barras se ajustaron al nuevo ancho de la perilla.

## 1.7.31
- Nueva perilla redonda para el volumen: aro degradado cian-azul con centro oscuro y un brillo suave.
- Mayor sensibilidad en el volumen, al estilo del control de volumen de Windows: un clic en cualquier punto del control (aunque sea un poco fuera de la perilla) coloca la perilla ahi mismo y permite arrastrarla de inmediato.

## 1.7.30
- Corregida la barra flotante de ganancia, que no llegaba a mostrarse: ahora se abre siempre y se cierra al hacer clic fuera, con Esc o al mover la ventana.
- El boton "Ganancia" es el que abre la barra flotante y, a su derecha, se muestra la ganancia en tiempo real.
- El boton de silencio (bocina) tiene ahora un borde para que se note que es un boton.
- Ecualizador: se eliminaron los parpadeos de los botones "+0 dB" al mover los deslizadores. Esos botones mantienen siempre el texto "+0 dB" (y siguen restableciendo su banda al pulsarlos); el valor se muestra en una etiqueta flotante solo mientras se pulsa o arrastra el deslizador.
- Menos repintados al mover cualquier control (los textos solo se actualizan si cambian).

## 1.7.29
- Ganancia: se quito el candado y la barra fija. Ahora la fila muestra "Ganancia:" con un boton que indica el valor actual (por ejemplo "+3 dB"); al pulsarlo aparece una barra flotante (de 0 a +10 dB) con un mini boton "+0 dB" al final para volver a cero. Se cierra al hacer clic fuera o con Esc.
- La barra de volumen ya no lleva las lineas (marcas) perpendiculares.
- Con la ganancia reducida a un boton, la fila queda mas compacta y la ventana mantiene su ancho minimo de siempre (600 px).

## 1.7.28
- Rediseno de los controles: volumen y ganancia en una sola fila, con un icono de bocina junto a "Volumen" que silencia al pulsarlo (queda con la linea diagonal roja). El ecualizador muestra el valor en un boton "+0 dB" junto a cada nombre; al pulsarlo esa banda vuelve a 0 dB.
- Ganancia: nuevo candado junto al boton "+0 dB". Arranca bloqueado (candado cerrado) y hay que pulsarlo (candado abierto) para poder mover la ganancia. Solo admite de 0 a +10 dB y su valor se muestra encima del candado.
- El icono del boton de salida de audio ahora son unos auriculares.
- Portada: si el tema tiene imagen de portada en sus etiquetas, se muestra a la izquierda de la fila de volumen.
- Con la lista de reproduccion oculta, la barra muestra "Autor - Titulo" del tema que suena, desplazandose hacia la izquierda hasta el centro de la barra y repitiendose. Si el tema no tiene etiquetas se usa el nombre del archivo. La barra de titulo de la ventana ya no muestra el nombre del tema.
- El indicador de pico se acorto ("Pico: x dBFS  satura!") para que quepa en la nueva fila.

## 1.7.27
- Icono de ocultar/mostrar la lista invertido: flecha hacia arriba con la lista visible y hacia abajo cuando esta oculta.
- Version MSIX: el icono del mosaico de Inicio (150x150) se veia demasiado grande porque la imagen llenaba todo el mosaico; ahora lleva margen y se ve del mismo tamano que en la version .exe.

## 1.7.26
- La ventana se abre directamente en el tamano minimo permitido (ancho y alto los calcula el programa), sin tener que reducirla a mano.
- Barra de la lista de reproduccion renovada: degradado celeste-rosa, sin la raya divisoria dentro de la barra (se mantiene entre las listas). Importar y Exportar pasaron al menu de los tres puntos (⋮).
- Nuevo boton junto a la palabra "Playlist" para ocultar/mostrar la lista actual y las listas guardadas. Al ocultarse, la barra queda con las esquinas completamente redondeadas y la ventana se encoge a su altura minima; al mostrarla recupera su alto. El estado se recuerda al cerrar el programa.
- Iconos mas grandes en la fila del boton de captura (capturar, carpeta de capturas, configuracion, ruta de red y acerca de).

## 1.7.25
- Salida de audio desconectada (auriculares o Bluetooth apagados, dispositivo retirado): la pista que suena se pone en pausa en el mismo punto, se selecciona automaticamente la salida de audio predeterminada de Windows (y se guarda como salida elegida) y se muestra un aviso. Al pulsar Play continua desde donde estaba, sin tener que buscar la salida. Si la salida elegida era la predeterminada, solo reacciona cuando se desconecta el dispositivo que se estaba usando.

## 1.7.24
- Posicion de reproduccion tras cambiar la salida de audio (p. ej. se apaga el Bluetooth y Windows pasa el sonido a los parlantes): el contador del dispositivo podia saltar o no reiniciarse tras un seek, y al pulsar la linea de tiempo la posicion quedaba casi al final de la pista. Ahora la posicion se contrasta con lo escrito menos lo que sigue en cola y, si el contador se aparta mas de 0,4 s, se resincroniza.

## 1.7.23
- Corregido un cierre del programa al capturar un fotograma de videos cuyo ancho no es multiplo de 16 (p. ej. videos verticales de 1080 px de ancho): los buffers de imagen donde swscale convierte el cuadro no tenian margen y la conversion SIMD escribia unos bytes pasado el final (acceso invalido en swscale-10.dll). Ahora todos los buffers de conversion (captura, video en pantalla y reescalado) llevan relleno.

## 1.7.22
- Captura de fotograma reforzada: la conversion y el guardado del PNG se hacen en un hilo aparte (la ventana ya no se congela en videos grandes o verticales), se limita el tamano maximo de la imagen, se corrige una relacion de aspecto anomala y cualquier error de memoria se controla en vez de cerrar el programa. Solo se permite una captura a la vez.
- Registro de fallos: si el programa se cierra por un error, escribe el detalle (codigo, modulo, version) en %LOCALAPPDATA%\MiauPlayer\crash.log para poder diagnosticarlo.

## 1.7.21
- Controles multimedia del sistema (SMTC): MiauPlayer ahora crea una sesion de transporte multimedia de Windows, que es por donde llegan los botones de auriculares Bluetooth (siguiente, anterior, pausa, avance/retroceso), igual que hace Spotify. Antes solo usaba teclas globales, y Windows podia enviar el boton a otra app. Se carga de forma dinamica: si el sistema no lo admite, el programa sigue funcionando como antes con las teclas globales.
- Un mismo comando repetido en menos de 400 ms se ignora, para que un boton no se atienda dos veces por dos vias.

## 1.7.20
- Teclas multimedia (boton siguiente/anterior/pausa del auricular Bluetooth): ya no se sueltan al cambiar de pista ni al detenerse. Antes se desregistraban y volvian a registrar al pasar por "detenido" (y la comprobacion era periodica), y en ese hueco otra app (navegador, etc.) podia quedarse con la tecla. Ahora se registran en cuanto empieza la reproduccion, se mantienen hasta 10 minutos despues de detenerse, y las que otra app tuviera ocupadas se reintentan cada 2 s.

## 1.7.19
- Carga progresiva en vez de cargar la pista entera antes de sonar: la reproduccion empieza en cuanto el demuxer tiene lo que necesita (unos cientos de KB en audio, unos pocos MB en video) y el resto del archivo se va leyendo a memoria en segundo plano mientras suena. Si el indice del archivo esta lejos de lo cargado (p. ej. MP4 con el indice al final) se lee directamente esa zona sin esperar. Aplica a archivos locales de hasta 160 MB; los mayores y las rutas de red se abren como antes.

## 1.7.18
- Menos cortes de audio en equipos lentos: el colchon de audio pasa de 4 a 8 bloques por defecto. En el menu del engranaje, "Bufer de audio" permite elegir Normal (4), Grande (8, recomendado) o Muy grande (16).
- Mejor reproduccion desde Dropbox, pCloud, discos lentos o de red: la pista se lee completa a memoria antes de sonar (archivos de hasta 160 MB), asi la reproduccion y los saltos no dependen de lecturas durante la musica. Ademas se lee por adelantado la pista siguiente para que ya este descargada y en cache.
- Nueva opcion "Acerca de MiauPlayer" en el menu del engranaje: abre la misma ventana de informacion del boton de informacion.

## 1.7.17
- Icono de "Lista nueva" mas sencillo: hoja en blanco con la esquina doblada, sin el signo +.

## 1.7.16
- "Limpiar toda la lista" (menu contextual de la lista): si la lista actual es una lista guardada, ahora muestra una advertencia ("Esta es una lista guardada... Seguro que deseas vaciar la lista?") con "No" como opcion predeterminada. Si la lista no esta guardada, vacia sin preguntar como antes.

## 1.7.15
- Guardar: si la lista actual ya es una lista guardada (cargada desde "Listas guardadas" o guardada antes), el boton Guardar la actualiza directamente, sin preguntar si se desea reemplazarla. Solo se pide el nombre cuando la lista es nueva (y si ese nombre ya existe se sigue preguntando).
- Nuevo boton "Lista nueva" (hoja con +) a la izquierda de Importar: vacia la lista actual para empezar otra desde cero. Las listas guardadas no se tocan. Si la lista actual no estaba guardada pide confirmacion.

## 1.7.14
- Carpeta de las listas de reproduccion configurable: en el menu del engranaje, "Cambiar carpeta de listas..." permite elegir donde se guardan (por ejemplo dentro de Dropbox) y "Usar la carpeta de listas predeterminada" vuelve a la de siempre. Al cambiarla se ofrece copiar las listas actuales (sin pisar las que ya existan en el destino). Si la carpeta elegida no esta disponible (disco desconectado, Dropbox cerrado) se usa la predeterminada y se avisa. El ajuste es por usuario y por equipo.
- Las listas ya guardaban las rutas bajo la carpeta del usuario como %USERPROFILE%\..., asi que funcionan en otro equipo con la misma estructura (p. ej. Dropbox). Ahora tambien se convierten asi las listas que se importan.

## 1.7.13
- Paquete MSIX (Microsoft Store): el menu contextual "Anadir a la lista de MiauPlayer" ahora es un comando de shell (IExplorerCommand, MiauShell.dll) que recibe toda la seleccion de una vez, asi que ya no hay limite de 15 archivos. Si MiauPlayer no esta abierto, lo inicia con la primera pista y envia el resto. El instalador normal no cambia (ya no tenia ese limite). Se conserva un manifiesto de respaldo con los verbos clasicos.
- Paquete MSIX: el empaquetado genera ahora resources.pri (makepri) e incluye mas tamanos de icono sin placa, para que el icono de la barra de tareas ocupe todo el espacio en vez de verse pequeno sobre un cuadro azul.
- Paquete MSIX: el texto "Abrir con MiauPlayer" del menu contextual se traduce segun el idioma de Windows (espanol, ingles, portugues) mediante Strings\<idioma>\Resources.resw. En el instalador normal ya estaba traducido.

## 1.7.12
- Mas espacio para el video: la interfaz es mas compacta en altura (barra de titulo, franja de botones, filas de volumen y ganancia, ecualizador y forma de onda). No se quito ninguna opcion; solo se redujeron alturas de filas, sliders e iconos. La misma presentacion mas baja se ve tambien al reproducir audio. La altura minima de la ventana baja de 600 a 560 y la inicial de 660 a 590.
- Informacion de la pista (clic derecho): ahora muestra el tamano del archivo (y los bytes exactos) y la ruta completa. La ruta se parte en varias lineas, preferentemente tras una barra, para que la ventana no se ensanche.

## 1.7.11
- ReplayGain: MiauPlayer respeta la ganancia de normalizacion que traen las etiquetas del archivo (replaygain_track_gain / replaygain_album_gain y sus picos, en ID3, APE, Vorbis y MP4). Nuevo submenu "ReplayGain" en el engranaje: Desactivado / Pista (por defecto) / Album. Si la ganancia es positiva y el archivo trae pico, no se supera 0 dBFS. La informacion de la pista muestra los valores leidos. Nota: MP3Gain en su modo normal ya modifica el audio del MP3 y se oye sin necesitar esto; la funcion cubre las herramientas que solo escriben etiquetas.

## 1.7.10
- Paquete MSIX (Microsoft Store): el manifiesto declara los verbos "Abrir" y "Anadir a la lista de MiauPlayer" para cada tipo de archivo asociado, para que el menu contextual de Windows ofrezca anadir pistas a la lista, como hace el instalador normal. El verbo "Anadir a la lista" usa MultiSelectModel="Document": con varias pistas seleccionadas, Windows lanza una vez el verbo por cada pista y la instancia unica las va sumando a la lista.

## 1.7.9
- Preparacion para Microsoft Store (MSIX): si el programa corre como paquete MSIX no pregunta por asociar archivos (lo declara el manifiesto), "Asociar tipos de archivo" abre la pagina de apps predeterminadas de Windows y las playlists se guardan en Documentos\MiauPlayer\playlist (la carpeta del paquete es de solo lectura). Sin cambios para el instalador normal.
- Anadido PRIVACY.md (politica de privacidad).

## 1.7.8
- Estirar la ventana con un video: ya no se muestran las listas de reproduccion (ocultas en modo video) encima de los demas controles. Antes, cada cambio de tamano mostraba todos los controles y volvia a ocultar algunos; ahora solo se muestran todos al salir de pantalla completa.

## 1.7.7
- Al terminar el ultimo video de la cola, el ultimo fotograma se queda en pantalla (antes volvia a la vista normal).
- Estirar la ventana: los controles se mueven sin copiar pixeles viejos y, mientras dura el arrastre, la ventana se pinta en un solo bufer (WS_EX_COMPOSITED) para evitar los cuadros blancos, tambien con video.

## 1.7.6
- "Abrir ubicacion del archivo" selecciona la pista tambien la primera vez (usa la API del shell en lugar de lanzar explorer.exe).
- Las marcas verticales del volumen se dibujan encima de la barra; las de la ganancia siguen debajo.

## 1.7.5
- "Informacion de la pista" muestra tambien la profundidad de bits (16, 24, 32...; "no aplica" en formatos con perdida como MP3).
- Los avisos de la opcion de pista ya no llevan icono, asi Windows no reproduce el sonido de alerta.

## 1.7.4
- Clic derecho sobre una pista de la lista: nuevas opciones "Abrir ubicacion del archivo" (abre la carpeta con el archivo seleccionado) e "Informacion de la pista" (tipo de archivo y codecs, bitrate y frecuencia de muestreo).
- Volumen: un clic en la linea va a la marca mas cercana (como la ganancia), en lugar de saltar dos marcas.
- Las marcas verticales del volumen y de la ganancia usan el color de su perilla (blanco y rosado), para diferenciarlas.

## 1.7.3
- Los archivos asociados a MiauPlayer (audio y video) muestran su propio icono (`icono_archivo.ico`, incrustado en el ejecutable) en lugar del icono de la aplicacion.

## 1.7.2
- Corregido un fallo que cerraba el programa al arrancar en la 1.7.1 (desbordamiento de pila al crear la lista de reproduccion).

## 1.7.1
- FFmpeg pasa al build LGPL (`win64-lgpl-shared`), con DLL intercambiables y avisos de licencia.
- Corregido: cuadros blancos en los botones al estirar la ventana.
- Playlist y listas guardadas: se pueden reordenar arrastrando con el mouse (el orden de las guardadas se conserva en `playlist\orden.lst`).
- Rueda del mouse sobre Volumen y Ganancia: hacia arriba sube, hacia abajo baja.
- Ganancia: un clic en la linea va a la marca mas cercana.
- Nuevo menu Configuracion (engranaje): idioma (espanol / English / Portugues) y "Asociar tipos de archivo".
- Instalador: ya no pregunta el idioma (usa el de Windows) y avisa que se cambia en Configuracion.
- Instalacion silenciosa (`/S`): no asocia tipos de archivo; el programa lo ofrece la primera vez que se abre.
