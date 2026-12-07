
# Understanding the Code · Costa Veloz

Imagina una máquina recreativa. Alguien tiene que leer el volante, mover los coches, contar los segundos, dibujar la carretera y poner la música. En Costa Veloz esos trabajos están repartidos entre archivos de Python.

## El mapa del proyecto

| Lugar | Qué hace |
| --- | --- |
| `main.py` | Abre la ventana y coordina las pantallas, los controles y la partida. |
| `config.py` | Guarda los reglajes, como la velocidad máxima y el tiempo de salida. |
| `requirements.txt` | Lista las bibliotecas necesarias. Pygame maneja la ventana, los mandos y el sonido. NumPy ayuda a fabricar el audio. |
| `engine/` | Contiene las herramientas para dibujar, proyectar, mover y reproducir sonido. |
| `game/` | Guarda las reglas de la carrera, el coche, el tráfico y las rutas. |
| `ui/` | Dibuja los menús, la radio, el marcador y los finales. |
| `tracks/` | Contiene los 15 circuitos en archivos JSON. |
| `assets/` | Contiene las imágenes, las letras hechas con píxeles, la música y los efectos. |
| `tools/` | Contiene el editor y los programas que fabrican los recursos. |
| `tests/` | Comprueba que las piezas funcionan juntas. |

Los archivos `__init__.py` permiten importar las piezas de una carpeta desde otros archivos. Por ejemplo, `from game.player import Player` busca `Player` dentro de `game/player.py`.

## 1. Qué ocurre cuando arrancas

En `main.py`, `main()` lee las opciones y crea `Game`. `Game.run()` repite tres tareas: leer órdenes, calcular qué pasa y dibujarlo. El juego calcula el movimiento en pasos de **1/120 de segundo** y busca mostrar hasta **60 imágenes por segundo**. Así, dibujar más imágenes no hace que el coche avance más deprisa.

La imagen se dibuja a **320 × 224 píxeles** y se agranda para la ventana. El escalado por vecino más cercano conserva los cuadrados visibles, como si agrandaras un mosaico.

`game/states.py` enumera las pantallas posibles. `Game.action()` interpreta cada pulsación según dónde estés. Enter abre la radio desde el título, empieza la cuenta atrás desde la radio y confirma las iniciales en la pantalla de récords.

```text
Título > Radio > Cuenta atrás > Carrera > Meta o Game Over > Récords
                                   |
                                 Pausa
```

## 2. Cómo se construye la carretera

Piensa en una vía de tren de juguete. Un **tramo** es una instrucción como «coloca veinte piezas que giran suavemente». Un **segmento** es una de esas piezas cortas ya colocadas.

- `tracks/stage_01.json` a `stage_15.json` guardan las instrucciones para construir cada escenario. Incluyen curvas, desniveles, carriles, decoración y salidas.
- `engine/segment.py` define las fichas que usa el constructor. `Section` describe un tramo, `Segment` una pieza, `Palette` sus colores y `Prop` un objeto como una señal.
- `game/stage.py` lee y valida el JSON con `Stage`. `Leg` convierte las instrucciones en piezas colocadas y prepara los objetos y túneles.
- `engine/road.py` calcula los bordes, los carriles y los puntos entre piezas. Si una pieza está a una altura de 10 y la siguiente a 20, a mitad de camino la altura es 15. Ese cálculo se llama **interpolación**.
- `game/world.py` conserva la etapa anterior, la actual y las dos salidas posibles. Cuando atraviesas el final de una bifurcación, `World.advance()` mira a qué lado quedó tu coche y continúa por allí.

El motor usa tres números para colocar las cosas. **X** representa izquierda o derecha, **Y** representa altura y **Z** representa distancia hacia delante. Una **semilla** es un número que permite repetir las mismas decisiones al azar, como dónde colocar los árboles, cada vez que se reconstruye la pista.

## 3. Cómo se dibuja la profundidad

En una carretera real, un coche alejado parece pequeño y los bordes del asfalto se juntan cerca del horizonte. El juego imita esa sensación con dibujos planos, una técnica llamada **pseudo-3D**.

1. `engine/camera.py` pone una cámara imaginaria detrás y por encima del coche. Ajusta la dirección y el horizonte según el terreno.
2. `engine/projection.py` convierte posiciones del mundo en puntos de la pantalla. Si algo está al doble de distancia, su escala queda aproximadamente a la mitad.
3. `engine/renderer.py` proyecta y une los extremos de los segmentos para dibujar asfalto, arcenes y carriles. También añade las orillas, las paredes y techos de túneles, y oculta lo que queda detrás de una cresta.
4. Los coches, las señales y las palmeras son **sprites**, pequeñas imágenes que se dibujan según su distancia. Los objetos cercanos pueden tapar a los lejanos.
5. Nubes, montañas y paisaje cercano se desplazan a velocidades distintas. Ese efecto se llama **paralaje** y ayuda a ver qué está más lejos.
6. `engine/sprites.py` guarda imágenes y tamaños reutilizables en una **caché**. También monta las palabras a partir de una imagen con letras.

## 4. Qué mueve los coches

- `engine/input.py` traduce pulsaciones y movimientos del mando a órdenes como acelerar, frenar y girar. También decide cuándo un movimiento del stick es tan pequeño que equivale a soltarlo.
- `engine/physics.py` cambia la velocidad y calcula el desplazamiento lateral. LOW acelera bien desde parado; HIGH permite alcanzar una velocidad mayor. En grava hay menos agarre y más pérdida de velocidad.
- `game/player.py` guarda dónde está tu coche, cuánto corre, su marcha y si está conduciendo, girando tras un choque, volcando o recuperándose. También actualiza el humo y el polvo.
- `game/traffic.py` da a cada vehículo su velocidad y su carril. El tráfico busca huecos, cambia de carril y detecta adelantamientos y contactos. Los vehículos se agrupan por segmento para dibujarlos.
- `engine/collision.py` comprueba dos cosas para detectar un toque: si los coches se acercaron lo suficiente hacia delante y si se solaparon de lado. También comprueba lo que ocurrió entre dos pasos, para no saltarse un choque.
- `config.py` reúne reglajes como el agarre de la grava, la fuerza del freno y la duración de la recuperación.

## 5. Quién lleva el reloj y los puntos

`game/progression.py` contiene `Race`. Su método `update()` coordina el coche, el tráfico, el tiempo, los puntos y la cámara. Empiezas con 51 segundos de carrera tras la cuenta atrás. Los cuatro pórticos CHECK dan 37, 36, 36 y 36 segundos, respectivamente, y cada uno cuenta una sola vez.

`game/scoring.py` suma puntos por distancia, por adelantamientos válidos y por mantener un buen ritmo sobre el asfalto. La carrera también concede puntos por los puestos de control y la llegada. `DemoDriver`, en `game/progression.py`, conduce en la demostración y sirve a las pruebas para elegir rutas.

## 6. Lo que ves y lo que oyes

| Archivo | Qué controla |
| --- | --- |
| `ui/hud.py` | Tiempo, puntuación, etapa, velocidad, marcha y avisos en carrera. |
| `ui/menu.py` | Pantalla de título, mensajes, iniciales y tabla de récords. |
| `ui/radio.py` | Frecuencia y selección de emisoras. |
| `ui/endings.py` | La animación de cada meta, con efectos como pétalos o fuegos artificiales. |
| `ui/leaderboard.py` | Guarda hasta ocho récords en `records.json`, con iniciales, puntos, ruta y tiempo. |
| `engine/audio.py` | Reproduce la música y los efectos. Mezcla sonidos para que el motor cambie de tono al acelerar. |

## 7. Cómo se fabrican y prueban las piezas

- `tools/generate_assets.py` fabrica en PNG los coches, los objetos, los fondos y el abecedario.
- `tools/generate_music.py` calcula ondas y las mezcla en archivos WAV. De aquí salen melodías, percusión, avisos y efectos de motor y choques.
- `tools/make_tracks.py` escribe los 15 JSON de fábrica. Volver a ejecutarlo reemplaza esos circuitos.
- `tools/track_editor.py` contiene `Document`, que carga, valida y guarda el JSON, y `Editor`, que muestra la pista con el mismo dibujante que el juego.
- `tests/test_world.py` comprueba la perspectiva, las bifurcaciones, los túneles y la repetición de la decoración.
- `tests/test_game.py` comprueba física, colisiones, tráfico, cronómetro, una carrera completa y récords.
- `tests/test_integration.py` comprueba cómo cooperan el editor, la radio, las pantallas y el guardado de iniciales.

## 8. Sigue una pulsación de principio a fin

Pulsa **↑**. `Input.driving()` lee la tecla. `Game.fixed()` entrega la orden a `Race.update()`. `Player.update()` calcula una velocidad nueva y mueve el coche hacia delante. La cámara sigue esa posición, el dibujante pinta la nueva imagen, el HUD cambia el número y el motor cambia de tono.

Para tu primer experimento, abre una copia de un circuito en el editor. Cambia la curvatura de un tramo recto de `0.0` a `0.25` y recórrelo con **Espacio** en la vista previa. El número empieza en el JSON y acaba en un giro que puedes ver en pantalla.

[Manual de instrucciones](ManualDeInstrucciones.md)
END_CODE

cat > documentacion/ManualDeInstrucciones.md <<'END_MANUAL'
# Manual de instrucciones · Costa Veloz

Tu objetivo es atravesar **cinco etapas antes de que se agote el tiempo**. Adelanta al tráfico, cruza los pórticos **CHECK** para ganar segundos y elige una salida en cada bifurcación.

## Abrir el juego en el Mac

Desde la carpeta `retro_racer`, donde están `main.py` y `requirements.txt`, ejecuta:

```bash
uv run --no-project --managed-python --python 3.13 --with-requirements requirements.txt python main.py
```

Si Terminal muestra `command not found: uv`, ejecuta `brew install uv` y vuelve a pegar el comando. La primera vez, `uv` puede descargar Python 3.13 e instalar las dependencias. Usa la misma línea para jugar otro día.

Si usas otro equipo con Python 3.13 y un entorno virtual preparado, instala las dependencias y ejecuta `main.py` con el Python de ese entorno. En versiones de macOS o Linux que usan `.venv`:

```bash
python3.13 -m venv .venv &&
./.venv/bin/python -m pip install -r requirements.txt &&
./.venv/bin/python main.py
```

En Windows con `py`, crea el entorno con `py -3.13 -m venv .venv` y usa `.\.venv\Scripts\python.exe` en lugar de `./.venv/bin/python`.

## Tu primera partida

1. Pulsa **Enter** en el título. Elige con **←** o **→** entre **Brisa FM**, **Neon FM** y **Clave AM**.
2. Pulsa **Enter** para iniciar la cuenta atrás. Cuando salgas, mantén **↑**.
3. Arranca en **LOW** y pulsa **Espacio** cerca de **145 km/h** para pasar a **HIGH**. Si un choque te deja muy lento, vuelve a **LOW** para acelerar desde abajo.
4. Adelanta cuando veas un hueco. Frena antes de una curva cerrada y vuelve al asfalto si te sales a la hierba.
5. Cruza el **CHECK** para sumar segundos. En la bifurcación, gira hacia la salida que prefieras y mantente en ella hasta que cambie la etapa.
6. Al terminar, pulsa **Enter**. Si consigues un récord, escribe tres iniciales o cámbialas con las flechas y pulsa **Enter** para guardarlas.

Si esperas unos doce segundos en el título, empieza una demostración. Pulsa **Enter** para iniciar tu partida.

## Controles

| Acción | Teclado | Mando con mapeo SDL |
| --- | --- | --- |
| Girar | ← / → | Stick izquierdo o cruceta |
| Acelerar | ↑ | Gatillo derecho o A |
| Frenar | ↓ | Gatillo izquierdo o B |
| Cambiar marcha | Espacio | X |
| Arrancar o confirmar | Enter | A o Start |
| Pausar o reanudar | Esc | Start |
| Volver en menús | Esc | B o Back |
| Activar o silenciar la música | M | Y |
| Pantalla completa | F11 | |
| Ver datos de rendimiento | F3 | |
| Activar líneas CRT | C | |
| Ver récords desde el título | R | |

En mandos USB sin mapeo SDL, prueba con el primer eje o la cruceta para girar, el segundo eje o los dos primeros botones para acelerar y frenar, y el tercer botón para cambiar de marcha.

## Qué dice el marcador

- **TIME** son los segundos que quedan. Empiezas con 51 segundos de carrera.
- **SCORE** son los puntos. Sumas al recorrer distancia, adelantar, mantener un buen ritmo sobre asfalto y pasar los puestos de control.
- **STAGE** indica la etapa actual y las letras de las etapas visitadas.
- **SPEED** muestra la velocidad en km/h.
- **GEAR** muestra si estás en LOW o HIGH.

Empiezas en **A, Bahía Coral**. Las salidas son A → B/C, B → D/E, C → E/F, D → G/H, E → H/I, F → I/J, G → K/L, H → L/M, I → M/N y J → N/O. Las últimas cinco letras corresponden a las cinco metas.

En Mac, los ocho récords se guardan en `~/Library/Application Support/Costa Veloz/records.json`.

## Abrir el editor en el Mac

Desde `retro_racer`, ejecuta:

```bash
uv run --no-project --managed-python --python 3.13 --with-requirements requirements.txt python -m tools.track_editor tracks/stage_01.json
```

- **Tramos** permite cambiar longitud, curva, desnivel, anchura, carriles y decoración.
- **Escenario** controla tema, tráfico, semilla y bifurcaciones.
- **Paleta** cambia los colores. **Objetos** coloca señales, túneles, puentes y otros elementos.
- Haz clic en un valor, edítalo y pulsa **Enter**. **Esc** cancela la edición de ese campo.
- Haz clic en la línea de tiempo para ir a un punto. **Espacio** recorre la carretera, las flechas mueven la cámara y **T** muestra el tráfico.
- Usa **⌘+O** para abrir, **⌘+S** para guardar y **⌘+Mayús+S** para guardar una copia. En Windows y Linux, usa **Ctrl** en lugar de **⌘**.

Guarda primero una copia fuera de `tracks/` si quieres experimentar. Para usar tu diseño en una partida normal, guarda una copia de seguridad del original y sustituye el `stage_XX.json` correspondiente dentro de `tracks/`. Conserva un solo archivo por identificador de etapa.

## Si aparece un error

| Mensaje | Qué hacer |
| --- | --- |
| `externally-managed-environment` | Usa el comando `uv run` del principio. Homebrew reserva la instalación global para sus propios paquetes. |
| `ensurepip` falla o falta `bin/activate` | Usa `uv run`. Este comando prepara el entorno sin esos pasos manuales. |
| `No module named 'pygame'` | Ejecuta el juego con la línea completa de `uv run` para que las dependencias y el juego usen el mismo Python. |
| Falta `main.py` o `requirements.txt` | Comprueba con `ls` que estás en la carpeta `retro_racer` del proyecto descomprimido. |
| No suena la música | Pulsa **M** y comprueba la salida de audio del equipo. |

[Guía del código](UnderstandingTheCode.md)
END_MANUAL

open documentacion
)
