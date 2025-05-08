## Guía para Entender el Proyecto de Juego
Este proyecto es un juego desarrollado en Python utilizando la biblioteca Pygame. A continuación, se explican los conceptos clave y las instrucciones para comprender mejor la estructura y funcionalidad del proyecto.

### Estructura del Proyecto
El proyecto está organizado en carpetas y archivos que separan las funcionalidades principales del juego. Aquí hay una descripción de las carpetas más importantes:

### 1. Carpeta Principal
[main.py](vscode-file://vscode-app/c:/Users/DELL/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-sandbox/workbench/workbench.html): Archivo principal que inicia el juego. Contiene la lógica para manejar los estados del juego (menú, ajustes, juego, etc.).
[main.spec](vscode-file://vscode-app/c:/Users/DELL/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-sandbox/workbench/workbench.html): Archivo de configuración generado por PyInstaller para empaquetar el juego en un ejecutable.
README.md: Archivo de documentación del proyecto.
## 2. Carpeta
[Index](vscode-file://vscode-app/c:/Users/DELL/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-sandbox/workbench/workbench.html)
Esta carpeta contiene subcarpetas que agrupan funcionalidades específicas del juego.

2.1. [Enemies/](vscode-file://vscode-app/c:/Users/DELL/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-sandbox/workbench/workbench.html)
[enemie.py](vscode-file://vscode-app/c:/Users/DELL/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-sandbox/workbench/workbench.html): Define la clase [Enemy](vscode-file://vscode-app/c:/Users/DELL/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-sandbox/workbench/workbench.html), que maneja el comportamiento de los enemigos, como movimiento, ataques y colisiones.
[style_enemie.py](vscode-file://vscode-app/c:/Users/DELL/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-sandbox/workbench/workbench.html): Contiene estilos y animaciones para los enemigos.
2.2. [Menu/](vscode-file://vscode-app/c:/Users/DELL/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-sandbox/workbench/workbench.html)
[menu_system.py](vscode-file://vscode-app/c:/Users/DELL/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-sandbox/workbench/workbench.html): Implementa el sistema de menús, incluyendo el menú principal y los ajustes. Es responsable de manejar la navegación entre las opciones del juego.
2.3. [Player/](vscode-file://vscode-app/c:/Users/DELL/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-sandbox/workbench/workbench.html)
[player.py](vscode-file://vscode-app/c:/Users/DELL/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-sandbox/workbench/workbench.html): Define la clase [Player](vscode-file://vscode-app/c:/Users/DELL/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-sandbox/workbench/workbench.html), que maneja el movimiento, las acciones (saltar, atacar, etc.) y las colisiones del jugador.
[style_player.py](vscode-file://vscode-app/c:/Users/DELL/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-sandbox/workbench/workbench.html): Contiene estilos y animaciones para el jugador.
2.4. [Utils/](vscode-file://vscode-app/c:/Users/DELL/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-sandbox/workbench/workbench.html)
[collision_helper.py](vscode-file://vscode-app/c:/Users/DELL/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-sandbox/workbench/workbench.html): Proporciona funciones auxiliares para manejar colisiones entre entidades del juego.
2.5. [World/](vscode-file://vscode-app/c:/Users/DELL/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-sandbox/workbench/workbench.html)
level_1.py: Contiene la lógica del primer nivel del juego, incluyendo la generación de plataformas, power-ups y la interacción entre el jugador y los enemigos.
[procedural_levels.py](vscode-file://vscode-app/c:/Users/DELL/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-sandbox/workbench/workbench.html): Genera niveles de forma procedural.
[style_worlds.py](vscode-file://vscode-app/c:/Users/DELL/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-sandbox/workbench/workbench.html): Define estilos y fondos para los niveles.
3. Carpeta [build](vscode-file://vscode-app/c:/Users/DELL/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-sandbox/workbench/workbench.html)
Contiene los archivos generados por PyInstaller al empaquetar el juego en un ejecutable.
EXE-00.toc, [main.pkg](vscode-file://vscode-app/c:/Users/DELL/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-sandbox/workbench/workbench.html), etc.: Archivos intermedios utilizados durante el proceso de empaquetado.
Conceptos Clave
1. Estados del Juego
El juego tiene varios estados, como:

Menú Principal: Navegación entre opciones como "Jugar" y "Ajustes".
Juego: Donde ocurre la acción principal.
Ajustes: Permite cambiar configuraciones como resolución y dificultad.
2. Movimiento del Jugador
El jugador puede moverse usando las teclas de flecha o WASD. También puede realizar acciones como:

Saltar: Con la tecla Espacio o W.
Dash: Con la tecla Shift.
3. Enemigos
Los enemigos tienen comportamientos como:

Patrullar: Movimiento básico.
Perseguir al Jugador: Cuando el jugador está cerca.
Atacar: Si el jugador está dentro del rango de ataque.
4. Power-Ups
Los power-ups otorgan habilidades temporales al jugador o a los enemigos, como:

Velocidad: Incrementa la velocidad de movimiento.
Salto: Mejora la altura del salto.
Escudo: Proporciona invulnerabilidad temporal.
Instrucciones para Entender el Código
Revisar el Archivo Principal ([main.py](vscode-file://vscode-app/c:/Users/DELL/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-sandbox/workbench/workbench.html))

Este archivo inicia el juego y maneja los estados principales.
Busca la función [main()](vscode-file://vscode-app/c:/Users/DELL/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-sandbox/workbench/workbench.html) para entender cómo se inicializan los componentes.
Explorar las Clases Clave

[Player](vscode-file://vscode-app/c:/Users/DELL/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-sandbox/workbench/workbench.html): En [player.py](vscode-file://vscode-app/c:/Users/DELL/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-sandbox/workbench/workbench.html), revisa cómo se manejan las acciones del jugador.
[Enemy](vscode-file://vscode-app/c:/Users/DELL/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-sandbox/workbench/workbench.html): En [enemie.py](vscode-file://vscode-app/c:/Users/DELL/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-sandbox/workbench/workbench.html), observa cómo los enemigos interactúan con el jugador.
Entender la Generación de Niveles

En [procedural_levels.py](vscode-file://vscode-app/c:/Users/DELL/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-sandbox/workbench/workbench.html), revisa cómo se crean las plataformas y los niveles.
Probar el Juego

Ejecuta [main.py](vscode-file://vscode-app/c:/Users/DELL/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-sandbox/workbench/workbench.html) para probar el juego y observar cómo interactúan los componentes.
Empaquetar el Juego

Usa PyInstaller para generar un ejecutable:### 