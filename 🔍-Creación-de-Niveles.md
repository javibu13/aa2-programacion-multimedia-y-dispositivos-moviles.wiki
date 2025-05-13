# 🔍 Creación de Niveles

## ⚖️ Herramienta: [Tiled](https://www.mapeditor.org/)

Para crear nuevos niveles debes usar **Tiled**. Comienza desde `sampleLevel.tmx` que contiene:

* Capas necesarias
* Objetos y enemigos
* Rutas relativas preconfiguradas

## 📁 Estructura de carpetas

Ubica tus nuevos mapas en `core/assets/levels/`. Abre el `.tmx` desde Tiled y cuando solicite los `.tsx`, localiza los que están en esa misma carpeta.

## 🖊️ Capas obligatorias

* `foreground`: Elementos que cubren enemigos o trampas
* `exit`: Puerta de salida (`type=exit`)
* `items`: Monedas (`type=coin`) y llave (`type=key`)
* `enemies`: Enemigos (`enemy=fly`, `enemy=tank`, `enemy=fish`)
* `player`: Inicio del jugador (`player=1`)
* `ground`, `decoration`, `death`, `background`

Consulta la documentación detallada de cada enemigo en el README o en la wiki técnica.

## 📄 Activación del nivel

Edita `core/assets/levels/levels.txt` y añade el nombre del nuevo `.tmx` (uno por línea, en orden de juego).
