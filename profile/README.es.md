# Kiwilaser – Firmware personalizado para cajas arcade Pandora Box

[English](https://github.com/Kiwi-Laser/.github/blob/main/profile/README.md) · **Español** · [中文](https://github.com/Kiwi-Laser/.github/blob/main/profile/README.zh-CN.md) · [Русский](https://github.com/Kiwi-Laser/.github/blob/main/profile/README.ru.md)

<p align="center"><b>Kiwi Laser lo hace un Kiwi que se ha propuesto, con total concentración, mejorar las cajas Pandora con Linux.</b></p>
<p align="center"><a href="https://github.com/Kiwi-Laser/installer/blob/main/WALKTHROUGH.es.md"><b>&#9654; Empiece aquí: guía paso a paso con imágenes (Windows)</b></a></p>

**Kiwilaser es un firmware personalizado (CFW) de código abierto para máquinas arcade Pandora Box con Linux y procesador Rockchip RK3128.**

Arranca desde su propia tarjeta SD o memoria USB, en lugar de su tarjeta original, y trae EmulationStation, RetroArch, emulación arcade y más.
¿Busca un **jailbreak** para Pandora Box? Esto cumple esa función, y nada de su tarjeta original se modifica: vuelva a ponerla y la caja queda como antes.

Compatible con algunos modelos Pandora Saga DX, Pandora Box DX y Pandora Box CX. [Vea la lista completa](#supported-pandoras-box-models).

**[Guía paso a paso](https://github.com/Kiwi-Laser/installer/blob/main/WALKTHROUGH.es.md)** · **[Vídeos de vista previa (scraping)](https://github.com/Kiwi-Laser/installer/blob/main/SCRAPING.es.md)** · **[Copiar juegos por la red](https://github.com/Kiwi-Laser/installer/blob/main/NETWORK-FOLDER.es.md)** · **[Descargar](https://github.com/Kiwi-Laser/installer/releases)** · **[¿Mi caja es compatible?](#supported-pandoras-box-models)** · **[Puertos y emuladores](https://github.com/Kiwi-Laser/catalog)** · **[Velocidad](#measured-speed-on-a-real-box)** · **[Añadir juegos](#how-to-add-games-to-a-pandora-box)** · **[Controles](#controls-no-select-button-or-keyboard-needed)** · **[Mando de Xbox](#xbox-controller)** · **[Ayudar a probar](#testers-wanted)** · **[Preguntas frecuentes](#faq)** · **[Discord](https://discord.gg/cmaTfVmf9S)**

[![El instalador de Kiwilaser en Windows: la primera página](https://raw.githubusercontent.com/Kiwi-Laser/installer/main/screenshots/windows-installer-welcome.png)](https://github.com/Kiwi-Laser/installer/blob/main/WALKTHROUGH.es.md)

> **¡Buscamos probadores del CFW para Pandora Box!** Kiwilaser está ahora en **alfa** y necesita dueños de máquinas arcade Pandora compatibles que ayuden a probar la compatibilidad del hardware y a
> [informar de errores](https://github.com/Kiwi-Laser/installer/issues). Habrá asperezas: guarde bien su tarjeta original.

💬 **¿Preguntas, opiniones, informes de pruebas?** Únase a la comunidad en **[Discord](https://discord.gg/cmaTfVmf9S)**.

## Lo que añade el firmware personalizado

- **EmulationStation** como menú de inicio, con sus juegos ordenados por sistema. Búsqueda, favoritos, últimos jugados, vistas previas en vídeo, y un juego puede arrancar solo al encender.
- **RetroArch 1.22.2** con hasta 128 emuladores, estados guardados y rebobinado, y **MAME 2010** ajustado para esta caja.
- Emuladores independientes para NES, SNES, Mega Drive, Neo Geo y C64, además de OpenBOR.
- **La [Store](https://github.com/Kiwi-Laser/catalog)** (tienda), para una tarjeta ya terminada, con las versiones que consideramos estables:
  - puertos como OpenTyrian, Prince of Persia, OpenJazz, OpenClaw, DOSBox y Amiberry. La mayoría necesita sus propios archivos de juego.
  - un emulador de **Dreamcast**, Reicast, para sus propios juegos. [Velocidad medida](#dreamcast-speed-reicast-emulator).
  - recomps: juegos arcade convertidos en programas propios, construidos en su PC a partir de sus propias ROM. **Killer Instinct a 60 fps sin saltar fotogramas**, Killer Instinct 2 y hasta 96 juegos de CPS-1 y CPS-2.
  - versiones más nuevas de todo lo que hay en la tarjeta.
- Versiones para un **monitor normal** (VGA, HDMI) o para un **televisor CRT / monitor arcade de 15 kHz**. Las versiones CRT no se han probado en un CRT real.
- **Más de 80 sistemas**, desde arcade, NES, SNES, Mega Drive y PlayStation hasta Amiga, C64, DOS y MSX. Elija el emulador para cada juego.
- **Modo TATE** para pantallas giradas, y sonido por un adaptador de audio USB.

<a id="measured-speed-on-a-real-box"></a>
## Velocidad medida en una caja real

Medido en una Pandora Saga DX 5000 a 640x480. Su pantalla se refresca 59,5 veces por segundo, así que 59 a 60 fps es la velocidad completa para la mayoría de los juegos. Las demás cajas compatibles tienen el mismo chip RK3128, pero nadie las ha medido todavía.

| Juego | Cómo funciona | Medido |
|---|---|---|
| Killer Instinct 1 y 2 | recomp | **59,5 fps en los 24 escenarios**, sin salto de fotogramas. Los primeros 15 segundos tras el inicio son más lentos |
| 16 juegos de Capcom, entre ellos Alien vs. Predator, Cadillacs and Dinosaurs, Final Fight, Street Fighter II, The Punisher y X-Men: Children of the Atom | recomp | **59,6 fps**, todas las imágenes dibujadas |
| Super Smash Bros. (Nintendo 64) | puerto | **59,4 a 59,7 fps** en los nueve escenarios, con cuatro luchadores |
| Mario Kart 64 | puerto | **29,8 fps** con uno y con dos jugadores, sin omitir ninguna imagen. Es la velocidad completa: una imagen por cada dos refrescos |
| Marvel vs. Capcom 2 | puerto | **59,3 fps** de media (versión arcade), **59,5 fps** (versión Dreamcast) |
| Street Fighter III: New Generation | puerto | **velocidad completa**, con un pequeño tirón en algunos cambios de escena |
| NBA Jam | puerto y recomp | **54,7 fps**, 0 de 6.600 imágenes omitidas, con un jugador. Es la velocidad completa: la propia placa arcade funciona a 54,7 |
| Metal Slug 1, 2 y 5, The King of Fighters '98, Windjammers | Geolith, el emulador preciso de Neo Geo | **59,2 fps**, ninguna imagen omitida |
| Turrican, The Chaos Engine, Lemmings | Amiberry (Amiga) | **velocidad completa** al jugar |

**MAME 2010** dibuja su imagen en un segundo núcleo del procesador. Su velocidad en bruto, donde 100 % es la velocidad completa: Street Fighter II 381 %, The Simpsons 325 %, Metal Slug 184 %, Mortal Kombat II 168 %, NBA Jam 149 %.

**Sin velocidad completa:** Golden Axe: The Revenge of Death Adder en MAME 2010 (alrededor del 90 %). MAME 2010 conoce unos 8.800 juegos y solo se ha probado una parte pequeña; los juegos en 3D pueden ir lentos, y un juego que no funciona en MAME 0.139 tampoco funciona aquí.

<a id="dreamcast-speed-reicast-emulator"></a>
### Velocidad de Dreamcast (emulador Reicast)

Los juegos de Dreamcast funcionan en Reicast, desde la [Store](https://github.com/Kiwi-Laser/catalog). Necesita sus propios juegos y sus propios archivos de BIOS. Medido en la misma Pandora Saga DX 5000 a 640x480, el 30 de diciembre de 2026:

| Juego | Velocidad (100 % = como en la consola) | Imágenes mostradas por segundo |
|---|---|---|
| Marvel vs. Capcom 2 | **99 a 100 %** | 59 a 60 en un combate |
| Space Channel 5 | **99 a 100 %** en el primer nivel, caídas breves al 94 % | 28 a 30, el juego produce 30 |
| Soulcalibur | **99 a 100 %** | 48 a 55 de 60 en un combate, casi siempre 48 |
| Jet Set Radio | **99 a 100 %** | 29 a 30 al jugar, todo lo que produce el juego |
| Crazy Taxi 2 | **99 a 100 %** | 41 a 60 al conducir, casi siempre unas 51 |
| Sonic Adventure 2 | **98 a 100 %** | 36 a 40 de 60 en el primer nivel |
| Shenmue (disco 1) | **97 a 100 %** en la casa, 83 a 92 % en las escenas más pesadas de la introducción | 24 a 30 en la casa |
| Unreal Tournament | **95 a 100 %** en la mayor parte de una partida, 80 a 90 % en los lugares más pesados | 34 a 60 |

Marvel vs. Capcom 2, Space Channel 5 y Unreal Tournament se midieron con la versión [pandorydx-20261230-2](https://github.com/Poligraf/reicast-emulator/releases/tag/pandorydx-20261230-2), los demás juegos con la versión anterior. Esa versión más nueva hizo más rápidos Space Channel 5 (antes 84 a 92 %) y también Unreal Tournament (antes 52 a 76 % en lugares abiertos).

Al 100 % el juego y su sonido van a la velocidad correcta. Dos cosas lo mantienen ahí por sí solas cuando un juego es pesado: el emulador omite algunas imágenes, nunca dos seguidas, y hace trabajar menos al procesador de la consola, nunca por debajo del 70 % (KEEP FULL SPEED en su menú). Las calles de Shenmue todavía no se han medido. Son pruebas cortas, de menos de un minuto de juego cada una. Los demás juegos no se han medido todavía, y algunos irán más lentos.

## Cómo instalar el firmware personalizado en una Pandora's Box

1. Ponga la tarjeta SD original de su caja y una tarjeta vacía o una memoria USB en un PC.
2. [Descargue el **Kiwilaser Installer**](https://github.com/Kiwi-Laser/installer/releases) para Windows 10/11 o Linux y ejecútelo.
3. Responda unas pocas preguntas. Copia sus juegos y crea la tarjeta nueva.
4. Saque la tarjeta original de la caja, ponga la tarjeta kiwilaser y encienda.

Los puertos, recomps y versiones nuevas pueden venir después, cuando quiera: ponga la tarjeta en su PC, abra el instalador y elija **Store** (también sirve para tarjetas que aún
usan Pandory). Construir recomps en Windows necesita WSL, la parte de Linux de Windows de Microsoft. El instalador la configura; aquí está
[lo que Windows le preguntará y por qué](https://github.com/Kiwi-Laser/installer#what-windows-will-ask-you-and-why) (en inglés).

<a id="how-to-add-games-to-a-pandora-box"></a>
## Cómo añadir juegos a una Pandora Box

El instalador copia los juegos de su tarjeta original. Para añadir los suyos, ponga la tarjeta kiwilaser en su PC, copie los archivos en la carpeta correcta y vuelva a encender la caja. Cree la carpeta si no existe.

También puede dejar la tarjeta en la caja y [copiar juegos desde su PC con Windows por la red](https://github.com/Kiwi-Laser/installer/blob/main/NETWORK-FOLDER.es.md).

| Juegos | Carpeta en la tarjeta |
|---|---|
| Arcade (MAME, FinalBurn) | `roms` o `roms_kiwilaser/arcade` |
| Arcade, juegos de MAME 2010 (0.139) | `mame2010` |
| NES / Famicom | `roms_fc` |
| Super Nintendo (SNES) | `roms_sfc` |
| Mega Drive / Genesis | `roms_md` |
| PlayStation (PS1) | `roms_kiwilaser/psx` |
| Game Boy, Game Boy Color, Game Boy Advance | `roms_kiwilaser/gb`, `gbc`, `gba` |
| Master System, Game Gear | `roms_kiwilaser/mastersystem`, `gamegear` |
| PC Engine / TurboGrafx-16 | `roms_kiwilaser/pce` |
| Neo Geo | `roms_kiwilaser/neogeo` |
| Commodore 64, Amiga | `roms_kiwilaser/c64`, `amiga` |

Algunos sistemas también necesitan un archivo de BIOS, por ejemplo PlayStation, Amiga y Neo Geo. Los archivos de BIOS van en `roms_kiwilaser/bios`; guarde también `neogeo.zip` junto a sus juegos de Neo Geo.

La lista completa, con tipos de archivo y emuladores, está en `kiwilaser/es/README.txt` en la tarjeta y en **Start > HELP** en la caja.

<a id="controls-no-select-button-or-keyboard-needed"></a>
## Controles: no hace falta botón Select ni teclado

En un juego de RetroArch, **mantenga pulsado Start** y luego pulse:

| Botón | Qué hace |
|---|---|
| Start del jugador 2 | abrir o cerrar el menú de RetroArch |
| 1 | guardado rápido |
| 2 | carga rápida |
| 3 | rebobinar, mientras lo mantenga pulsado |
| 4 | salir del juego |
| 5 / 6 | ranura de guardado anterior / siguiente |

En los juegos arcade, Start también mete la moneda. En MAME 2010, los dos botones Start juntos abren el menú propio de MAME.

**En el menú de inicio:** elija un juego, pulse el botón 1 y mantenga Start hasta que se abra **GAME OPTIONS**. Allí elige el emulador para este juego o para todo el sistema, gira la imagen (TATE), añade un favorito o hace que el juego arranque al encender.

<a id="xbox-controller"></a>
### Mando de Xbox con cable USB

Un mando de Xbox funciona sin configurar nada. No necesita el joystick ni los botones de la máquina. **Elija el juego con el mando:** entonces es el jugador 1, y un segundo mando es el jugador 2.

| Mando de Xbox | En un juego | En el menú de inicio |
|---|---|---|
| Cruceta o stick izquierdo | joystick | moverse |
| A | botón 1 | elegir |
| B | botón 2 | volver |
| X | botón 3 | |
| Y | botón 4 | |
| LB | botón 5 | una página arriba |
| RB | botón 6 | una página abajo |
| Start | Start, y la moneda en los juegos arcade | abrir el menú principal |
| Back (View) | Select | |
| **Botón Xbox** | **abrir o cerrar el menú** de RetroArch o MAME 2010 | |
| **Back + Start a la vez** | **salir del juego** | |

En un juego de RetroArch también puede **mantener pulsado Start** y pulsar A (guardado rápido), B (carga rápida), X (rebobinar), LB o RB (ranura de guardado).

- **Necesita EmulationStation v82 o posterior.** Para actualizar: ponga la tarjeta en su PC, abra el instalador, elija **Store** e instale **EmulationStation, the menu**.
- Mandos de Xbox 360, Xbox One, Xbox Series y otros mandos XInput, como muchos de 8BitDo, con cable USB. Bluetooth y el adaptador inalámbrico de Xbox One y Series no funcionan.
- Si elige el juego con los botones de la máquina, los mandos son los jugadores 3 y 4 en los juegos que los tienen.
- Algunos puertos tienen su propio menú y no reaccionan al botón Xbox.

Probado en una Pandora Saga DX 5000 con un mando de Xbox 360. Otros mandos y el botón Xbox en MAME 2010 todavía no están probados.

<a id="testers-wanted"></a>
## Se buscan probadores

Kiwilaser está en **alfa**. Hasta ahora hay una caja confirmada, la Pandora Saga DX 5000. Todos los demás modelos de la tabla de abajo necesitan su primer probador, y puede ser usted.

**Los más buscados:** cualquier Pandora Box DX, CX o EX, los demás Saga DX, placas JAMMA, un televisor CRT o monitor arcade de 15 kHz, y cualquiera que pueda construir recomps en Windows.

1. Cree una tarjeta con el [instalador](https://github.com/Kiwi-Laser/installer/releases). Su tarjeta original solo se lee.
2. Arranque la caja con ella. Pruebe el menú, los botones, el sonido y algunos juegos.
3. En el menú pulse **Start**, elija **SAVE LOG FOR SUPPORT** y espere 10 segundos. Apague y ponga la tarjeta en su PC.
4. Publique el nombre de su caja, lo que funcionó, lo que no, y el archivo `kiwilaser/es/kiwilaser-report.txt` en un [issue](https://github.com/Kiwi-Laser/installer/issues) o en [Discord](https://discord.gg/cmaTfVmf9S).

El informe contiene los nombres de los últimos juegos que jugó y ninguna contraseña. Los issues son públicos. "Simplemente funciona" también es un informe útil: pasa su caja de "debería funcionar" a "funciona".

<a id="supported-pandoras-box-models"></a>
## Modelos de Pandora's Box compatibles

Las tiendas venden estas cajas con muchos nombres, a menudo con un número de juegos como "2800 en 1", "3000 en 1" o "5000 en 1". El nombre y el número no le dicen con seguridad qué hay dentro.
**Para comprobar la suya:** ponga su tarjeta SD en un PC y mire la carpeta `roms`. Si hay `had.zip` junto con `hadc.zip` o `hads.zip`, es el tipo de caja correcto.

Todas son cajas Linux con el chip RK3128 cuya tarjeta SD tiene `had.zip` y `hadc.zip` (o `hads.zip`) en su carpeta `roms`.

| Caja | Placa / fecha del firmware | Estado |
|---|---|---|
| Pandora Saga DX 5000 |  | **Funciona** (probado en una caja real) |
| Pandora Saga DX Plus (v1) |  | **Debería funcionar**, todavía no probado en una caja real |
| Pandora Saga DX Plus (v2) |  | **Debería funcionar**, todavía no probado en una caja real |
| Pandora Saga DX 2 Plus | RK3128 V1.1 | **Debería funcionar**, todavía no probado en una caja real |
| Pandora Saga DX 516 Vertical |  | **Debería funcionar**, todavía no probado en una caja real |
| Pandora Saga DX Special JAMMA |  | **Debería funcionar**, todavía no probado en una caja real |
| Pandora Box DX (v1, 32 GB), también llamada DX 1.1 | K6216, abril de 2020 | **Debería funcionar**, todavía no probado en una caja real. Emulador de C64: necesita su versión del 30-12-2026 o más nueva, que está en la Store |
| Pandora Box DX 1.1 JAMMA |  | **Debería funcionar**, todavía no probado en una caja real |
| Pandora Box DX 1.2 |  | **Debería funcionar**, todavía no probado en una caja real |
| Pandora Box DX 1.3 (32 GB) | K6389, enero de 2021 | **Debería funcionar**, todavía no probado en una caja real |
| Pandora Box DX 1.3 / King of Air 2 (32 GB) | K6392, enero de 2021 | **Debería funcionar**, todavía no probado en una caja real |
| Pandora Box DX 1.3 Console Edition ("mini", 32 GB) | abril de 2021 | **Debería funcionar**, todavía no probado en una caja real |
| Pandora Box DX 1.4 JAMMA (v1, 32 GB) | K6392, julio de 2021 | **Debería funcionar**, todavía no probado en una caja real |
| Pandora Box DX 1.4 JAMMA (v2) |  | **Debería funcionar**, todavía no probado en una caja real |
| Pandora Box DX 1.4 JAMMA (v3) |  | **Debería funcionar**, todavía no probado en una caja real |
| Pandora Box DX 1.4 (v1) |  | **Debería funcionar**, todavía no probado en una caja real |
| Pandora Box DX 1.4 (v2) |  | **Debería funcionar**, todavía no probado en una caja real |
| Pandora Box EX |  | **Debería funcionar**, todavía no probado en una caja real |
| Pandora Box CX 2800 | K6327, julio de 2020 | **Debería funcionar**, todavía no probado en una caja real |
| Pandora Box CX 1.2 |  | **Debería funcionar**, todavía no probado en una caja real |

"Debería funcionar" significa: el instalador reconoce los archivos de la tarjeta de esa caja y puede crear una tarjeta kiwilaser a partir de ellos. Esto solo se comprobó en un PC. Su tarjeta original no se modifica, así que siempre puede volver atrás.
Si tiene una de estas cajas, por favor [cuéntenos](https://github.com/Kiwi-Laser/installer/issues) cómo le fue.

La misma caja puede venderse con otro firmware. El instalador comprueba primero su tarjeta: si no conoce los archivos, no escribe nada y muestra unas
líneas para enviar en un [issue](https://github.com/Kiwi-Laser/installer/issues), para poder añadir la caja.

**No compatibles**

- Cajas Pandora con Android, y no hay planes de añadirlas: 3D Saga, Saga EX2, Pandora Games 3D, 3D WiFi, Treasure 3D, Key 7, Heroes 5, Box 9H, 28S
- Cajas Pandora con Linux y otro sistema: Pandora 5S, 6S, 9, 9D, 11s Pro, 12, X Plus, 60S 3D, Saga 3333, Saga DX 3500, OS Austar L-01

## Qué hay dentro de una Pandora Box DX o Saga DX

Leído de una Pandora Saga DX 5000. Todas las cajas compatibles usan el mismo chip.

| | |
|---|---|
| Chip | Rockchip RK3128: cuatro núcleos ARM Cortex-A7 (32 bits, con NEON) |
| Gráficos | ARM Mali-400, OpenGL ES 2.0. Normalmente funciona a 200 MHz; nuestros puertos 3D más nuevos lo suben a 480 MHz mientras juega |
| Memoria | 256 MB, unos 165 MB libres cuando arranca un juego |
| Sistema | Linux 4.4, glibc 2.26, SDL 2.0.7 |
| Imagen | 640x480 es lo que probamos en la caja. 1280x720 se comprobó sobre todo solo en un PC |

<a id="faq"></a>
## Preguntas frecuentes

### ¿Es esto un jailbreak de Pandora's Box?

Hace lo que la mayoría entiende por eso: deja que la caja ejecute otro software, como RetroArch, EmulationStation y puertos. El nombre habitual es firmware personalizado, o CFW. Nada de su tarjeta original se modifica, porque Kiwilaser arranca desde su propia tarjeta SD o memoria USB.

### ¿Pueden funcionar RetroArch o EmulationStation en una Pandora Box DX?

Sí, si su caja es uno de los [modelos compatibles](#supported-pandoras-box-models). Una tarjeta kiwilaser tiene los dos: EmulationStation es el menú de inicio, y RetroArch trae hasta 128 emuladores.

### ¿Cambiará o dejará inservible mi Pandora's Box?

El instalador solo lee su tarjeta SD original, y Kiwilaser funciona desde una tarjeta o memoria USB aparte. Para volver atrás, ponga otra vez la tarjeta original. Sigue en alfa, así que guarde bien esa tarjeta.

### ¿Puede una Pandora Box ejecutar Killer Instinct a toda velocidad?

Sí. Con el recomp de Killer Instinct de la Store funciona a 60 fps sin saltar fotogramas: medimos 59,5 fps, la frecuencia de refresco de la pantalla, en los 24 escenarios de los dos juegos. Necesita sus propios `kinst.zip` y `kinst.chd`, y el instalador construye el juego en su PC.

### ¿Mi Pandora Box es Linux o Android?

Mire su tarjeta SD en un PC. Si la carpeta `roms` tiene `had.zip` con `hadc.zip` o `hads.zip`, es una caja Linux del tipo para el que se hizo Kiwilaser. Las cajas Android, como la 3D Saga, Saga EX2 y Box 9H, no son compatibles.

### La tarjeta SD de mi Pandora Box está rota. ¿Puede Kiwilaser sustituirla?

No sin los archivos originales. El instalador necesita los archivos de firmware de su propia tarjeta y no los incluye. También sirve una copia de los archivos de la tarjeta en una carpeta de su PC, así que haga esa copia mientras la tarjeta aún funciona.

### ¿La tarjeta o memoria tiene que ser FAT32, y puede ser USB?

Sí a las dos cosas. El instalador puede formatear la tarjeta o memoria por usted, también por encima de 32 GB. Eso la borra. Si arranca desde USB, saque antes la tarjeta SD original: la caja lee la ranura SD antes que USB.

### ¿Funciona en un CRT o en un mueble arcade JAMMA?

Hay versiones para televisores CRT y monitores arcade de 15 kHz, pero nadie las ha probado todavía en un CRT real. Use una tarjeta así solo en un CRT, nunca en un monitor de ordenador, y apague de inmediato si la imagen rueda o se queda negra. Varias placas JAMMA están en la tabla de arriba como "debería funcionar". Los probadores son muy bienvenidos.

### ¿Funciona en una tarjeta que ya usa Pandory?

Sí, en una caja compatible. Si Pandory ya modificó su tarjeta, el instalador no usa los archivos modificados. Toma los archivos originales de su caja de la copia de seguridad de esa tarjeta. La Store también puede actualizar tarjetas que aún usan Pandory.

### La pantalla se queda en negro en el primer arranque. ¿Está rota?

Dele aproximadamente un minuto. En el primer arranque de una tarjeta con muchos juegos, el menú los lee todos. Los siguientes arranques tardan segundos.

### MAME muestra un texto y no continúa. ¿Qué hago?

Es el aviso legal de MAME, que se muestra la primera vez que se inicia cada juego. Mueva la palanca a la izquierda y luego a la derecha.

### ¿Puede un juego arrancar solo al encender?

Sí. Ponga **START AT BOOT** en sí en las GAME OPTIONS de ese juego. Al salir, se abre el menú. Para saltarse el juego una vez, mantenga pulsado Start mientras enciende.

### ¿Tiene RetroAchievements?

Están integrados en RetroArch y desactivados. Los activa en RetroArch en Settings > Achievements. La caja necesita conexión de red para ellos.

### ¿Se incluyen juegos o ROM?

No se incluye ningún juego comercial. Usted usa los juegos de su propia tarjeta y sus propios archivos.

## Sin juegos, sin ROM

Nada de aquí contiene juegos comerciales ni el firmware del fabricante de la caja. Usted usa los archivos de su propia tarjeta. Kiwilaser es un proyecto de la comunidad, no hecho ni respaldado por los fabricantes o vendedores de estas cajas.

## Créditos

El gancho de arranque en los archivos de firmware de la caja se basa en `dxrepack` de Team Pandory, con nuestros propios cambios. Las tarjetas hechas antes de 2027 usan además un lanzador basado en su `dxnative`. ¡Gracias!

## Licencia

El código propio de Kiwilaser tiene la licencia [GNU General Public License v3.0](https://github.com/Kiwi-Laser/installer/blob/main/LICENSE) (GPL-3.0). Los emuladores, puertos y otro software de terceros conservan sus propias licencias.
